---
title: "A lookAt that was only right along one axis"
date: 2026-10-14 19:55:00
tags: [rust, math, open-source, testing]
categories:
---
[Lune](https://github.com/lune-org/lune) is a standalone runtime for Luau, the Lua dialect Roblox uses. It reimplements Roblox's data types in Rust so that scripts can run outside the game engine. One of those types is `CFrame`, a position plus a rotation. A user reported that `CFrame.lookAt` gave a different rotation from the one Roblox Studio gives. [The fix](https://github.com/lune-org/lune/pull/419) changed five lines. The interesting part is how a function with two mistakes in it passed its tests, and that my own explanation of that in the pull request was not quite right either. <!-- more -->

## What lookAt should build

`lookAt(from, to, up)` returns a frame located at `from` and rotated to face `to`. A rotation is three perpendicular unit vectors: which way is right, which way is up, which way is back. Roblox frames look down their negative Z axis, so the third vector points away from the target.

Given the look direction `dir` and a rough `up`:

~~~text
right = dir × up
up'   = right × dir
back  = -dir
~~~

Those three, in that order, are the columns of the rotation matrix.

## What the code built

~~~rust
fn look_at(from: Vec3, to: Vec3, up: Vec3) -> Mat4 {
    let dir = (to - from).normalize();
    let xaxis = up.cross(dir).normalize();
    let yaxis = dir.cross(xaxis).normalize();

    Mat4::from_cols(
        Vec3::new(xaxis.x, yaxis.x, dir.x).extend(0.0),
        Vec3::new(xaxis.y, yaxis.y, dir.y).extend(0.0),
        Vec3::new(xaxis.z, yaxis.z, dir.z).extend(0.0),
        from.extend(1.0),
    )
}
~~~

Two things are off.

The function is called `from_cols`, and each argument is one column. But the vectors passed in are built from the x components of all three axes, then the y components, then the z components. Those are rows. The matrix is the transpose of the intended one.

And the third axis is `dir`, not `-dir`. The frame faces backwards, and the cross products are ordered for that backwards convention.

The fix passes the axes as the columns they are:

~~~rust
let xaxis = dir.cross(up).normalize();
let yaxis = xaxis.cross(dir).normalize();

Mat4::from_cols(
    xaxis.extend(0.0),
    yaxis.extend(0.0),
    (-dir).extend(0.0),
    from.extend(1.0),
)
~~~

It is shorter than the code it replaces. `CFrame.lookAt`, `CFrame.lookAlong` and `CFrame.new(pos, lookAt)` all go through this function, so all three were wrong and all three are fixed.

## Why the tests passed

There were tests. Three assertions, and all three passed:

~~~lua
assertEq(CFrame.fromOrientation(0, math.rad(90), 0), CFrame.lookAt(Vector3.zero, -Vector3.xAxis))
assertEq(CFrame.fromOrientation(0, -math.rad(90), 0), CFrame.lookAt(Vector3.zero, Vector3.xAxis))
~~~

The third is the first one again from a different starting point.

In the pull request I wrote that the existing tests "only covered rotations purely around the Y axis, where the two mistakes happen to cancel out". While writing this post I checked that sentence by computing both versions of the function for a handful of directions. It is too generous to the old code.

| Looking along | Old and new agree? |
|---|---|
| −X | yes |
| +X | yes |
| −Z | no |
| +Z | no |
| X and Z equally | no |

The mistakes cancel only when looking straight along the X axis, in either direction. Those are the two directions the tests used. Looking down −Z, which should give the identity rotation, the old code returned a frame turned 180 degrees. That is also a rotation purely around Y, and it was wrong.

So the accurate statement is narrower than the one I put in the pull request: the tests checked the one axis where a transposed, flipped matrix equals the correct one. A single assertion looking along Z would have failed.

## The new tests

The issue included a concrete case with the output from Roblox Studio. I used a direction and an up vector with no zeros and no symmetry:

~~~lua
local lookFrom = Vector3.new(3.25, -7.5, 11.75)
local lookDir = Vector3.new(2.1, 1.3, -4.7)
local lookUp = Vector3.new(-0.2, 1, 0.35)
local lookRight = lookDir:Cross(lookUp).Unit
assertEq(
    CFrame.lookAt(lookFrom, lookFrom + lookDir, lookUp),
    CFrame.fromMatrix(lookFrom, lookRight, lookRight:Cross(lookDir).Unit)
)
~~~

The expected value is built with `CFrame.fromMatrix` from the basis vectors, an independent path through the library that does not call `look_at`. A second assertion does the same for `lookAlong`, and a third checks the property a user actually cares about:

~~~lua
assert(CFrame.lookAt(lookFrom, lookFrom + lookDir, lookUp).LookVector:FuzzyEq(lookDir.Unit, 1e-4))
~~~

If you look at something, your look vector points at it. For this input the look vector comes out as `0.39552, 0.24485, -0.88522`, the same numbers the issue quoted from Studio.

Before the fix the test fails on the first component of the matrix: expected 0.9087, got −0.9087.

## Choosing test inputs for geometry

Axis-aligned inputs are the natural first test for any 3D function. The expected answer can be worked out in your head, and the assertion reads well. They are also the inputs where the most bugs hide:

- A transposed rotation matrix equals the original when the rotation is by 0 or 180 degrees, and differs only by direction of turn otherwise. With the right second mistake, even that difference disappears.
- A wrong sign on one axis is invisible when that component is zero.
- Swapped cross product operands flip a vector that, by symmetry, may get flipped back by the next step.

What catches these is one input where every component is non-zero and different from the others, plus an up vector that is not the world's up. It costs nothing extra to write. The expected value should come from a different code path or from the reference implementation, and here both were available: `fromMatrix` inside the library, and Studio's output in the issue.

## Review

The reporter thanked me in the thread. The maintainer merged the change fifteen days after it was opened, without requesting changes.

The correction in this post is to my description, not to the code. The pull request's reasoning for why the bug existed was fine. Its reasoning for why nobody had noticed was a plausible sentence I had not verified. Checking it took one short script.
