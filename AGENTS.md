# Agents

## Cursor Cloud specific instructions

### Overview

Cytopia is a C++17 isometric city-building game using SDL2, built with CMake + Conan 2 + Ninja. It is a standalone desktop application with no backend services, databases, or APIs.

### Build & Run

Standard build workflow (see also README and CI at `.github/workflows/build-game.yml`):

```bash
conan install . -s build_type=Release -b missing -pr:b=default \
  -c tools.cmake.cmaketoolchain:generator="Ninja"
cmake --preset conan-release -DBUILD_TEST=ON
ninja
```

The binary is output to `bin/Cytopia`. Run it with `DISPLAY=:1 ./bin/Cytopia` when a virtual display is available.

### Testing

Run tests headlessly using dummy SDL drivers:

```bash
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ctest -j2 --output-on-failure
```

All 54 Catch2 tests run via CTest.

### Linting / Formatting

- **Code formatting**: `clang-format -style=file` on `src/**/*.{cxx,hxx}` (see `tools/format-files.sh`)
- **JSON validation**: `node tools/CI/check-jsons.js` (validates TileData and UIData JSON against file existence)
- No separate linter; the compiler with `-Wall -Werror` flags serves as the code quality gate.

### Gotchas

- The default `c++` compiler on this VM points to `clang++`, which fails to link with `-lstdc++`. You **must** use `CC=gcc CXX=g++` (set in `~/.bashrc`) or update the Conan profile to use GCC. The Conan profile at `~/.conan2/profiles/default` is configured for `compiler=gcc`.
- Before the first Conan install, the CI adds a custom remote (`overte`) and pre-builds `mpg123/1.31.2` to work around a broken upstream package. This is already done in the cached Conan state (`~/.conan2/`).
- Conan `global.conf` has `tools.system.package_manager:mode = install` and `tools.system.package_manager:sudo = True` to allow automatic system package installation during dependency resolution.
- The Conan install generates `CMakePresets.json` at the workspace root. This file is gitignored and should not be committed.
