# Updating ZXing-C++

The native dependency is the `upstream/zxing-cpp` submodule. The current
pin is ZXing-C++ 3.2.1 plus the upstream
[PDF417 regression fix](https://github.com/zxing-cpp/zxing-cpp/commit/035b45d08a54843deaf1122f932df4f08360e2af).
Do not reset the submodule to the 3.2.1 tag alone:
[upstream issue #1205](https://github.com/zxing-cpp/zxing-cpp/issues/1205)
describes an exception during ordinary scanning of damaged PDF417 symbols.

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
