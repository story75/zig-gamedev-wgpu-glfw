# Minimal WGPU GLFW example

This is basically a copy of the [Zig gamedev textured_quad_wgpu](https://github.com/zig-gamedev/zig-gamedev/tree/main/samples/textured_quad_wgpu) example.

Noteable changes:
- contains a build.zig.zon to fix [issue #16 of zgpu](https://github.com/zig-gamedev/zgpu/issues/16)
- remove zgui to trim down the example (the mip maps are generated, but only use the first level)
- boiled everything down to a single main function
- uses file embedding for the shader and test image

Only tested for macos_aarch64 with Zig 0.14.1, but should work cross-platform according to zig-gamedev.

## Usage

```
zig build run
```

## Why

Hacking on the zig-gamedev examples to learn Zig.