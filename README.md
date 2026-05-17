# CPP_Playground

A repo to test modern cpp build system.

### Dev Environment Setup

You need the following software installed

```
Python3 with conan installed
Clang
CMake
```

### Build Command

Run the following command to build

Install dependencies

```
conan install . \
    --output-folder=build \
    --build=missing \
    -s compiler.cppstd=17
```

Configure CMake

```
cd build

CC=clang cmake .. \
    -DCMAKE_TOOLCHAIN_FILE=conan_toolchain.cmake \
    -DCMAKE_BUILD_TYPE=Release
```

Build

```
cmake --build .
```

### Run Command

Run the program using the following command

```
./build/cpp_playground
```
