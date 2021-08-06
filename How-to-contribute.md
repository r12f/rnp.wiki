# How to contribute

Thanks a lot in being interested in this project and all contributions are welcomed!

## Issue tracking

We use Github issues to track and discuss all the issues: <https://github.com/r12f/rnp/issues>.

Before making the pull request, it is always great to open an issue there to discuss. We appreciate your changes and time very much, so it will be great to have everyone on the same page before actually doing the work.

## Pull request

To submit changes to the repo, please make a pull request for review. And after a pull request is submitted, unless it is a pure documentation change, the automatic build will kick in and validate the changes. Please make sure it passes.

## How to build

Just like the rest of Rust project, simply use `cargo` to build it.

```bash
cargo build
```

To build release version:

```bash
cargo build --release
```

To build other targets, such as ARM64 on windows, we can use `--target` to specify the target (of course, in this specific case, we need to install the msvc ARM64 toolchain from visual studio).

```bash
cargo build --target=aarch64-pc-windows-msvc --release
```
