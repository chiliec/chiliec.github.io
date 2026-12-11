---
title: "Four focus and keyboard bugs in reka-ui, and the assumption behind each"
date: 2026-11-22 18:40:00
tags: [vue, accessibility, typescript, frontend, open-source]
categories:
---
[reka-ui](https://github.com/unovue/reka-ui) is a library of unstyled, accessible components for Vue, formerly Radix Vue. Between late September and mid November I had four fixes merged there for bugs a mouse user would never see: a drawer that ignored its focus target, a label that could not point at a popover trigger, a splitter handle that ignored the keyboard, and a radio group where focus and selection ended up on different items. Each one came from an assumption that holds in the common case. <!-- more -->

A fifth fix, for month picker cell names, is in [an earlier post](/post/Six-upstream-fixes-in-nine-days/).

## Drawer: `instanceof` asks which window

A drawer takes `initialFocus` and `finalFocus` props: the element to focus when it opens and when it closes. The code checked the prop like this:

~~~ts
if (props.finalFocus instanceof HTMLElement)
  return props.finalFocus
~~~

Every window has its own `HTMLElement` constructor. An element created inside an iframe or a popup window is an instance of that window's `HTMLElement`, and `instanceof` against the parent window's constructor is false. So a drawer given a perfectly good element from an iframe ignored it and focused the first tabbable element or the trigger. Nothing was logged.

The issue suggested reusing a helper the Toast component already had, which checked `nodeType` and so did not care about windows. [My change](https://github.com/unovue/reka-ui/pull/2972) moved it to the shared folder, made it safe for `null`, and used it in both Drawer checks. The test creates a button inside an iframe's document and passes it as the focus target. Before the change the iframe's active element was `<body>`.

The maintainer then pushed a commit on top that I think is the better version. It keeps `instanceof`, but asks the element's own window:

~~~ts
const ownerWindow = (node as Node).ownerDocument?.defaultView ?? window
return node instanceof HTMLElement || node instanceof ownerWindow.HTMLElement
~~~

A `nodeType` check accepts any element, including SVG. This one accepts exactly what the type says.

## Popover: the id you passed was replaced

To label a form control, a `<label for="x">` needs the control to have `id="x"`. `PopoverTrigger` rendered a generated id unconditionally:

~~~ts
rootContext.triggerId ||= useId(undefined, 'reka-popover-trigger')
~~~

and bound it in the template, so an `id` passed by the consumer was overwritten. A date picker or a combobox built on Popover could not be labelled from outside. The select component in the same library already let a consumer id win.

[The first version of the fix](https://github.com/unovue/reka-ui/pull/3060) was small: if the consumer passes an id, it becomes the trigger id, and the popover content's `aria-labelledby` points at it. Then the cases started.

- With `asChild`, the trigger renders the consumer's own element, and an `id` on that child wins over the one passed down. The component cannot see this until it has rendered, so after mount it reads the id the element really has.
- An id can change after mount, without the component being recreated. The id is re-read before and after each update.
- A tab trigger's id is stored under the tab's `value`. If the value changes, the custom id has to move to the new key, and unmounting has to remove the key the trigger owns now, not the one it started with.

In the middle of this the maintainer took the idea further than I had. Popover was one of several components with the same line, and they pushed a commit that moved the logic into a shared `useTriggerId` and applied it to dropdown menus, submenus, menubars, accordions, tabs and navigation menus. My last commit added the two after-mount cases on top of that, with a test for each of the eight trigger families that changes the id after mount. All eight failed before it.

One case is left open on purpose. A server-rendered `asChild` child id cannot be known before the content renders without walking the slot's virtual nodes during setup. After hydration the mounted sync corrects it. The change went from a one-line idea to 406 lines and took 16 days.

## Splitter: an effect that had nothing left to wait for

A splitter's resize handle can be moved with the arrow keys, Home and End. A handle that appeared after the group was already on the page, for example behind `v-if`, could only be dragged.

The keyboard listener was attached in a `watchEffect` that looked up the handle's element by id and returned early if it was not found. The effect's dependencies were `disabled`, the resize handler and the group's element.

On first mount this works by luck of ordering. The group's element ref is assigned after the handle's setup, the ref changes, the effect runs again and finds the handle.

A handle mounted later runs the effect during its own setup, before its element is in the DOM. The lookup finds nothing. The group's element is already set and will not change. No dependency changes again, so the effect never re-runs and the listener is never attached.

[The fix](https://github.com/unovue/reka-ui/pull/3129) passes the handle's own element ref into the effect, so the effect depends on it and runs again once the element exists.

The maintainer's review found that I had fixed half of it. Two more effects, at the group level, also look up handles in the DOM, and they wire Enter-to-collapse and the `aria-valuenow`, `aria-valuemin`, `aria-valuemax` and `aria-controls` attributes. If only the handle is toggled and the panels stay, arrow keys now worked and Enter did not. The review also pointed out that looking the handle up by id could attach the listener to the wrong element, since an id only has to be unique within a group and a nested group can reuse it.

The second round dropped the id lookup and used the element ref directly:

~~~ts
const handleElement = element.value
if (disabled.value || resizeHandler.value === null || _panelGroupElement === null || !handleElement)
  return
~~~

It also made the group effects re-run when a handle mounts or unmounts. The maintainer then replaced my register and unregister pair with a single counter that handles bump, which brought the bundle size check back under its limit, and added a real-browser test that tabs to a remounted handle and resizes it.

## RadioGroup: three events in the wrong order

In a radio group, an arrow key moves focus to the next radio and selects it. The roving focus code moves the focus. The radio item then has to notice that focus arrived because of an arrow key, and not because of Tab, and select itself. It did that with a flag:

~~~ts
useEventListener('keydown', (event) => {
  if (ARROW_KEYS.includes(event.key))
    isArrowKeyPressed.value = true
})
useEventListener('keyup', () => {
  isArrowKeyPressed.value = false
})

function handleFocus() {
  setTimeout(() => {
    if (isArrowKeyPressed.value)
      currentElement.value?.click()
  }, 0)
}
~~~

The flag is read in a timeout. On a quick tap the key is already up by then. The flag is false, the newly focused radio is not selected, and the group shows focus on one item and the selection on another.

[The fix](https://github.com/unovue/reka-ui/pull/3269) reads the flag when focus arrives, not later, and delays the keyup reset until after focus has moved. The automated review asked two fair questions about the delayed click. What if focus has already left the item by then? What if the radio is inside a closed shadow root, where `document.activeElement` is the host and not the radio? The callback now checks that the item is still connected, enabled and focused, and reads focus from the radio's own root:

~~~ts
const root = element.getRootNode() as Document | ShadowRoot
if (root.activeElement === element)
  element.click()
~~~

All of that passed in jsdom. Then I ran it in Chromium with real key presses and found that my change had broken the ordinary case: hold an arrow key, release it, and focus moved without selecting.

The reason is how microtasks run during event dispatch. The roving focus code moves focus in `nextTick`, which is a microtask. When a test calls `dispatchEvent`, the listeners run inside the test's own call, and microtasks wait until it returns. When the browser dispatches a real key press, the call stack is empty after each listener, so microtasks run between listeners. The focus move therefore ran before the document's bubbling `keydown` listener had set the flag. Since my change read the flag at that moment, it read `false`.

The listener now runs in the capture phase, which comes before any listener on the item itself. The PR added a browser test file with real key presses: a held key, a burst of fast taps, Tab not selecting, and a closed shadow root. Each test fails without its part of the fix.

## The four assumptions

- **There is one window.** `instanceof` is a question about a constructor, and each window has its own.
- **The id is ours to set.** An id is how the rest of the page refers to an element. A component that generates one needs to step back when it is given one.
- **Children mount with their parent.** A reactive effect re-runs when something it read changes. If the thing it is waiting for is not among the things it read, it waits forever.
- **Events arrive the way the test sends them.** Synthetic events and real key presses differ in when microtasks run. A keyboard fix that has only been tested with `dispatchEvent` has not been tested with a keyboard.

Three of the four bugs were silent. The component fell back to a reasonable default, and a mouse user saw nothing wrong. They were found by people using an iframe, a label, a `v-if` and a fast finger, and reported with enough detail to reproduce. On the two larger fixes the maintainer's commits are a real part of the result, and the final code is better than what I first sent.
