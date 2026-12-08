# Bash script to build and package the portable PostgreSQL binaries for Linux

## Introduction

This script will build the specified PostgreSQL version for the target triple and package it
 into the tarball. A minimum set of options is selected: openssl and libedit.
 

No existing dependencies are required; the script will download and build them automatically. All dependencies are linked
 statically. Executables are created with `$ORIGIN/../lib` rpath and so are portable.

## Usage

If you have a cross compiler installed for the target triple run the build-postgresql.sh as follows:

```bash
./build-postgresql.sh <triple> <version>
```

Where `triple` can be either a target triple or a "host" indicating the current build host.

If `zig` compiler is installed it is also possible to use "zig cc" cross compiler to build for specific
target and GLIBC version. To reduce the executables size, pass `-fno-sanitize=all` option to the compiler.
 
Examples:

```bash
# Build for aarch64 target using cross compiler
./build-postgresql.sh aarch64-unknown-linux-gnu 19.0

# Build for host target using the installed compiler
./build-postgresql.sh host 19.0

# Build for specific GLIBC version using "zig cc"
CFLAGS="-mevex512 -O2 -fno-sanitize=all" \
CC="zig cc --target=x86_64-linux-gnu.2.17" \
./build-postgresql.sh x86_64-unknown-linux-gnu 19.0
```

## Packaging

Resulting tarball is generated under `dist/<triple>` directory.
