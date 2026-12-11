---
title: "Seven fixes in a shader cross-compiler, and what the maintainer found one step past five of them"
date: 2026-12-11 23:50:00
tags: [compilers, python, open-source, code-review]
categories:
---
[crosstl](https://github.com/CrossGL/crosstl) translates GPU code between languages: GLSL, HLSL, Metal, WGSL and SPIR-V for shaders, OpenCL C, CUDA and HIP for compute, with its own language, CrossGL, in the middle. Between late October and early December seven of my fixes were merged into it. Two went in as written. In the other five the maintainer pushed commits on top of mine, and each time the commit fixed a case one step past where I had stopped. This post is about those steps. <!-- more -->

## Refused, wrong, supported

The project measures itself with a coverage tool that runs each language feature through a translation and then through the real compiler for the target: glslang, DXC, naga, spirv-val, Apple's `metal`. Each feature ends in one of three states. *Supported* means the output compiles. *Refused* means crosstl raised a typed error and wrote nothing. *Wrong* means it wrote output that fails, for example because the target compiler rejects it.

The distinction matters for every fix below. A translator that refuses is honest about its limits. One that writes wrong output has passed the problem to whoever runs the result. Most of my seven fixes moved a feature from wrong or refused to supported. The maintainer's additions were mostly about not creating a new wrong on the way.

## Two that went in as written

**A typedef in front of a vector literal.** OpenCL C builds a vector with a cast-like form: `(float2)(x, 2.0f)`. With `typedef float2 duo;`, the same thing written `(duo)(x, 3.0f)` was read as a cast applied to a comma expression. CrossGL received `vec2<f32>((x , 3.0f))`, and a comma expression keeps only its last operand. Metal output became `float2({x, 3.0})`, which does not compile, and DirectX output was refused. The importer only recognised the constructor when the name in parentheses was literally a vector type. [The fix](https://github.com/CrossGL/crosstl/pull/3321) records what each typedef points to and resolves the chain before the test.

**Integer literals in GLSL ES.** Desktop GLSL converts `x + 1` to float arithmetic when `x` is a float. GLSL ES converts nothing implicitly. The function that decides whether a literal may stay as written answered "yes, int to float is implicit" before it looked at which profile it was writing for. [The fix](https://github.com/CrossGL/crosstl/pull/5215) moves the ES check first.

## A pointer into local memory, and a pointer in local memory

In OpenCL C, `__local` marks memory shared by a work-group. This declares a pointer into such memory:

~~~c
__local float *t = tile;
~~~

It was imported as a new work-group variable named `t`, of pointer type, with no value. The initializer was gone, and `t` no longer pointed at `tile`. The importer saw `__local` on a declaration and treated it like `__local float tile[64];`, which really is a work-group variable.

[My fix](https://github.com/CrossGL/crosstl/pull/3695): if the declared type is a pointer, the qualifier describes what it points to, so strip it and import an ordinary local with its initializer. My test for "is a pointer" was that the type contains `*`.

The maintainer's commit handled this declaration:

~~~c
__local float * __local t;
~~~

The second `__local`, after the star, applies to `t` itself. This is one pointer, stored in shared memory, seen by the whole work-group. My check matched it, because the type contains a star, and turned it into a private variable per work-item. Before my change it had been imported correctly. The check now also requires that no `__local` follows the last `*`.

In C a qualifier's position relative to the star decides what it qualifies. I know that rule for `const`. I did not apply it to an address-space qualifier.

## An argument that disappeared

A struct with a struct member can be built with a nested brace list: `N(1u, {3u, 4u})`. GLSL, HLSL and Metal output built the inner member with its own type. SPIR-V and WGSL output built it as an array, which their validators reject.

[My fix](https://github.com/CrossGL/crosstl/pull/4333) gave each constructor argument the type of the member in the same position. In the WGSL generator I paired arguments with members using `zip`.

`zip` stops at the shorter list. The maintainer tried a constructor with one argument too many, `N(1u, {3u, 4u}, 5u)` for a two-member struct. With my change the output was `N(1u, I(3u, 4u))`. The `5u` was dropped, and naga accepted the result. Before my change the extra argument stayed in the call and naga rejected it.

So my fix had turned an invalid program into a valid one by deleting part of it. His commit takes the typed path only when the argument count equals the member count. Otherwise the call goes through unchanged and the target compiler reports the error. I had just spent [a whole post](/post/Parsed-without-an-error-and-wrong-six-fixes-in-five-libraries/) on bugs of exactly this shape in other people's code.

## Numbering that depended on source order

HIP is AMD's counterpart to CUDA. Both have `__constant__` globals, and both are imported with numbered resource bindings. The HIP importer handed out numbers as it walked the file. A constant declared after a kernel got the next number, which the kernel had already given to one of its parameters. Metal output refused the collision. The same file saved as `.cu` translated, because the CUDA importer keeps globals in a separate list and numbers them first.

[The fix](https://github.com/CrossGL/crosstl/pull/3621) numbers all constants in a pass before any kernel.

The maintainer's commit was small. My new lookup read a map that only the top-level `generate()` method created. Visiting a node on a converter that had not been through `generate()` now raised an `AttributeError` where it used to return a number. He initialised the map in the constructor, next to the other state that `generate()` resets.

What he did after that is the part I want to copy. He ran the fix against constants before kernels, after kernels, interleaved, unused, initialised, in structs and in namespaces. Four of those probes failed for reasons that had nothing to do with my change and also failed on main. He filed four separate issues and merged the fix. The review of one small fix produced four bug reports.

## The same fix, landed twice

`gl_BaseVertex`, `gl_BaseInstance` and `gl_DrawID` are core GLSL only from version 4.60. Before that they exist through an extension and carry an `ARB` suffix. crosstl wrote the unsuffixed names under its default `#version 450`, and glslang rejected them.

While [my pull request](https://github.com/CrossGL/crosstl/pull/3787) was in review, the same fix landed on main from another one, for the vertex stage, with a module of the same name as mine. The maintainer merged main into my branch, kept main's module, deleted my duplicate helpers and tests, and kept the two things mine still added. One was mine: I had applied the spelling in every stage, and `gl_DrawID` is also read in mesh and task shaders. The other was his: my change did not reach entry-point parameters such as `int base @ gl_BaseVertex`, because their names come from a different function, and he extended it to them.

Dropping the pull request as a duplicate would have been the cheaper review.

## A skip that was too wide

HLSL has generic types whose argument is a constant, not a type: `FeedbackTexture2D<SAMPLER_FEEDBACK_MIN_MIP>`. A new check for undeclared types read every generic argument as a type name and raised an error for these.

[My fix](https://github.com/CrossGL/crosstl/pull/2805) excluded all generic arguments from the check. What was merged is narrower. The maintainer replaced the blanket skip with an allowlist of the two sampler feedback kinds, and added a refusal for targets other than Direct3D. Half of the original issue had already been fixed on main by another change, so the blanket skip was dropped when main was merged in. I think the narrower version is right: a check that skips everything it does not understand stops being a check.

## One step past

The five additions have the same shape. My change handled the case in the issue and the cases I thought of next to it. Each addition was the neighbouring case I did not try:

| My fix | One step past |
|---|---|
| `__local` before the star | `__local` after the star |
| a brace list for a member | one argument too many |
| constants after a kernel | a converter that never ran `generate()` |
| draw parameters read directly | draw parameters as entry parameters |
| skip generic arguments | skip only the two that are values |

Two of them were regressions I introduced: the pointer that became private and the argument that vanished. Both would have been caught by a rule I now apply before opening a pull request in a translator: for every input the old code rejected or handled, check that the new code does not do something quieter with it. Supported is the goal. Refused is acceptable. The one to avoid is a new wrong that compiles.
