# Updating ZXing-C++

The native dependency is the `upstream/zxing-cpp` submodule. It is pinned to
[ZXing-C++ v3.2.2](https://github.com/zxing-cpp/zxing-cpp/releases/tag/v3.2.2),
which includes the PDF417 regression fix previously pinned on top of v3.2.1.

After changing the gitlink, initialize the nested Zint submodule and rebuild
with the version in `.emscripten-version`:

```sh
git submodule update --init --recursive
pnpm install --frozen-lockfile
pnpm build
pnpm test
```

Commit generated changes under `wasm-out/` and `dist/` together with the
gitlink: installing this package from Git uses the checked-in artifacts.
