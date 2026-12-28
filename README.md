# docs

User documentation for [octo-lib](https://github.com/octobit-dev/octo-lib), the pixel art engine behind OctoBit Studio. It will hold getting-started guides and recipes for the Rust crates, the npm package `@octobit-dev/lib`, the Python package `octobit` and the `octo` command line tool. A website will be built from these files later.

There is nothing to read here yet. Until then, start with the [octo-lib README](https://github.com/octobit-dev/octo-lib#readme) and the API reference on [docs.rs](https://docs.rs/octobit-core).

## Layout

The website will use [Astro](https://astro.build) with [Starlight](https://starlight.astro.build).

- `src/content/docs/`: the pages, in `start/`, `recipes/`, `concepts/` and `reference/`
- `src/components/`: parts of pages, such as a live demo
- `src/styles/`: colors and fonts
- `examples/`: the code shown in recipes, kept apart so CI can run it
- `scripts/`: programs that make the images with octo-lib
- `public/`: finished images

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
