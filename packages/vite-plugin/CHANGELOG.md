# @bignum/vite-plugin

## 1.0.0

### Major Changes

- Drop support for Node.js versions earlier than 22. ([#186](https://github.com/ota-meshi/bignum/pull/186))

- Use Babel 8 internally to compile templates. ([#173](https://github.com/ota-meshi/bignum/pull/173))

### Patch Changes

- Updated dependencies [[`29c397a`](https://github.com/ota-meshi/bignum/commit/29c397a0abc6f847dfb286a5203797eb2b47e289), [`f86990d`](https://github.com/ota-meshi/bignum/commit/f86990d1ef94bb625c72a98ff73dee2d1f538b3e)]:
  - @bignum/babel-plugin@4.0.0

## 0.1.0

### Minor Changes

- feat: add a dedicated Vite plugin for pre-compiling BigNum template literals ([#154](https://github.com/ota-meshi/bignum/pull/154))

  Add `@bignum/vite-plugin` so Vite projects can enable the optimization with `plugins: [bignum()]`, with support tested against Vite 5, 6, 7, and 8.

### Patch Changes

- Updated dependencies [[`ddef043`](https://github.com/ota-meshi/bignum/commit/ddef043ca4101a9ed541845ff883543ab55ce6f5), [`1d5f93f`](https://github.com/ota-meshi/bignum/commit/1d5f93f4a0c0035781d840ba71ce0a7c94d97990)]:
  - @bignum/babel-plugin@3.0.0
