# node-cmake-build

Build Node.js with CMake.

This project converts the Node.js GYP build system into modern CMake. It
produces a complete set of CMakeLists.txt and .cmake files from any Node.js
source tree, letting you build Node.js the same way you build everything else
in your CMake project.

It has been tested against Node.js 24 LTS (v24.14.1) on Linux x86_64. It
supports macOS and Windows through GYP's platform emulation layer, and
generates architecture-guarded targets for ARM cross-compilation.

Node.js does not officially support CMake. The GYP build files that ship with
Node.js are the source of truth, and this project reads them directly. There
is no hand-maintained CMake and nothing to keep in sync. When a new version of
Node.js ships, you rerun the two scripts and get updated CMake.

The primary use case is embedding Node.js as a library inside a larger CMake
project. If your application already uses CMake and you want to link against
libnode, this is how you do it. The generated CMake produces a shared library
(libnode.so), the node executable, the V8 snapshot tools, and all supporting
libraries including V8, OpenSSL, ICU, libuv, and the rest of the Node.js
dependency tree.

There is no other actively maintained tool that does this. The Node.js project
has explored moving to GN (driven by V8 and Electron) but GYP remains the
primary build system as of Node.js 24. GYP's own CMake generator is archived
and was never reliable for building Node.js. The v8-cmake project builds V8
standalone but not Node.js, and ships with the optimizing compiler disabled by
default.


# How it works

The build is a two-step process. The first step runs during Node's configure
phase and hooks into GYP as a custom generator. It captures the fully expanded
target definitions that GYP produces, including all platform-specific sources,
compiler flags, include directories, defines, actions, and dependencies. It
serializes this to a JSON file called gyp_analysis.json.

The second step reads that JSON and generates CMake. It creates one .cmake file
per GYP target, a CMakeLists.txt in each source directory, and a root
CMakeLists.txt that ties everything together. Each target is wrapped in
platform and architecture guards so a single set of CMake files can build on
multiple platforms.

This two-step design means the analysis can run on each target platform
separately, and the generation step can combine them into one set of CMake
files that works everywhere.


# Requirements

Python 3.9 or later (required by Node.js and gyp-next).

CMake 3.16 or later.

A C/C++ toolchain that supports C++20 (GCC 10+, Clang 12+, MSVC 2019 16.10+,
or Xcode 13+).

Ninja is recommended but any CMake generator will work.


# Usage

Clone this repository and the Node.js source tree side by side.

```
git clone https://github.com/user/node-cmake-build
git clone --depth 1 --branch v24.14.1 https://github.com/nodejs/node
cd node
```

Run configure to generate config.gypi, then run the analysis step.

```
./configure --shared --with-intl=full-icu --openssl-no-asm
PYTHONPATH=tools/gyp/pylib:tools/v8_gypfiles \
    python3 tools/gyp_node.py -f ../node-cmake-build/analyse.py
```

Remove any existing CMake files that ship with Node.js dependencies, then
generate new ones.

```
git ls-files "**.cmake" "**/CMakeLists.txt" | xargs rm -f
PYTHONPATH=tools/gyp/pylib python3 ../node-cmake-build/generate.py
```

Build with CMake and Ninja.

```
cd ..
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=20 -GNinja ../node
ninja
```

Test the result.

```
$ LD_LIBRARY_PATH=. ./node --version
v24.14.1

$ LD_LIBRARY_PATH=. ./node -e "console.log(process.versions)"
{
  node: '24.14.1',
  v8: '13.6.233.17-node.44',
  openssl: '3.5.5',
  icu: '78.2',
  uv: '1.51.0',
  zlib: '1.3.1-e00f703',
  ares: '1.34.6',
  nghttp2: '1.68.0',
  napi: '10',
  llhttp: '9.3.0',
  sqlite: '3.51.2'
}

$ ls -lh build/
node                  16K   (executable, loads libnode)
liblibnode.so         112M  (shared library)
node_mksnapshot       925K  (V8 snapshot tool)
embedtest             42M   (embedding test binary)
tools/v8_gypfiles/
  mksnapshot          92M   (V8 snapshot generator)
  libv8_base_without_compiler.a
  libv8_compiler.a
  libv8_snapshot.a
  libv8_libplatform.a
  libv8_libbase.a
  libabseil.a
  ... (13 V8 libraries)
deps/
  libada.a  libbrotli.a  libcares.a  libcrdtp.a  libhistogram.a
  libllhttp.a  libmerve.a  libnbytes.a  libncrypto.a  libnghttp2.a
  libopenssl.a  libopenssl-fipsmodule.so  libsimdjson.a  libsqlite.a
  liblibuv.a  libuvwasi.a  libzlib.a  libzstd.a
  ... (22 dependency libraries)
```


# Embedding in your project

The generated CMake produces a shared library target called libnode. To use
Node.js as a library in your own CMake project, point CMake at the generated
Node.js source tree as a subdirectory or use the built artifacts directly.

The generated CMake also builds node_mksnapshot, which creates V8 startup
snapshots, and the node executable itself, which is a thin wrapper around
libnode.


# Limitations

The generated CMake faithfully reproduces what GYP defines. If a GYP file has
a bug or an incomplete conditional, the generated CMake will too. The
configure flags you pass to Node.js control what ends up in the GYP output and
therefore in the CMake.

The analysis step must run on each target platform separately if you want
multi-platform CMake output. Running it once on Linux produces CMake that
builds on Linux. To add macOS or Windows support, run the analysis step on
those platforms too and the generator will combine them.


# License

MIT
