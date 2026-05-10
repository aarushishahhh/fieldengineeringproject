## Cursor Cloud specific instructions

Cytopia is a C++17 isometric city-building game built with CMake + Conan 2 + SDL2.

### Build & Run

Standard build procedure (from project root, after update script has run):

```bash
export CC=gcc CXX=g++ PATH="$HOME/.local/bin:$PATH"
conan install . -s build_type=Release -b missing -pr:b=default -c 'tools.cmake.cmaketoolchain:generator=Ninja'
cmake --preset conan-release -DBUILD_TEST=ON
ninja
```

### Testing

Run tests headless (no display required):

```bash
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ctest -j2 --output-on-failure
```

### Running the game

The game binary is at `bin/Cytopia`. It requires a display:

```bash
DISPLAY=:1 ./bin/Cytopia
```

### Linting

Use `clang-format` with the repo's `.clang-format` config:

```bash
clang-format --dry-run -Werror src/**/*.cxx src/**/*.hxx
```

### Non-obvious notes

- The default `cc`/`c++` alternatives on Cloud VMs point to Clang, which cannot link `libstdc++`. The update script switches them to GCC. If you see linker errors about `-lstdc++`, verify `c++ --version` shows GCC.
- Conan requires a custom remote (`overte`) and a pre-built `mpg123` package to avoid a broken upstream build. The update script handles this.
- The Conan profile is set to `compiler=gcc`, `compiler.version=13`, `build_type=Release`. Changing compiler settings requires re-running `conan install` with `-b missing`.
- Generated Conan/CMake files (`CMakePresets.json`, `conan_toolchain.cmake`, `*.cmake` in project root) are build artifacts and should not be committed.
