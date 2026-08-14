# Installation

Angdoom comes from the upstream repository: https://github.com/tetron/angdoom

`angdoom` links against **libggi**, used by `vectorize.c` only to draw a debug visualization of sector
boundaries after the WAD has already been written to disk. Ubuntu 22.04 (and current Debian/Ubuntu in
general) no longer ships `libggi-dev` — the GGI project was dropped from the repos years ago — so it has to
be built from source. `libggi` itself depends on `libgii` (input handling), which must be built and
installed first.

The steps below install both into `~/.local`, with no `sudo` required and nothing touching system paths.

## 1. Download the sources

Both packages are still hosted on SourceForge (last released 2007, but they still build fine on modern
gcc/glibc):

```sh
mkdir -p ~/src/ggi-build && cd ~/src/ggi-build
curl -fL -o libgii-1.0.2.src.tar.gz  "http://prdownloads.sourceforge.net/ggi/libgii-1.0.2.src.tar.gz?download"
curl -fL -o libggi-2.2.2.src.tar.gz "http://prdownloads.sourceforge.net/ggi/libggi-2.2.2.src.tar.gz?download"
tar xzf libgii-1.0.2.src.tar.gz
tar xzf libggi-2.2.2.src.tar.gz
```

## 2. Build and install libgii (must come first)

```sh
cd ~/src/ggi-build/libgii-1.0.2
./configure --prefix="$HOME/.local"
make -j"$(nproc)"
make install
```

## 3. Build and install libggi

libggi's `configure` needs to be told where to find the libgii we just installed, both for its own headers
(`CPPFLAGS`/`PKG_CONFIG_PATH`) and for linking (`LDFLAGS` with an rpath so the resulting binaries find
`libgii.so`/`libgg.so` at runtime without needing `LD_LIBRARY_PATH`):

```sh
cd ~/src/ggi-build/libggi-2.2.2
PKG_CONFIG_PATH="$HOME/.local/lib/pkgconfig" \
CPPFLAGS="-I$HOME/.local/include" \
LDFLAGS="-L$HOME/.local/lib -Wl,-rpath,$HOME/.local/lib" \
./configure --prefix="$HOME/.local" --with-gii-prefix="$HOME/.local"

make -j"$(nproc)"
make install
```

Both builds only produce compiler warnings (unused variables, `const`-qualifier casts) — no errors expected.

## 4. Build angdoom against it

Since `libggi` isn't in a system search path, `angdoom`'s own `Makefile` (which just does
`gcc $(CFLAGS) -o angdoom $(OBJS) -lggi`) needs the include/lib/rpath flags passed in via `CFLAGS` on the
`make` command line:

```sh
cd /path/to/angdoom
make CFLAGS="-g -I$HOME/.local/include -L$HOME/.local/lib -Wl,-rpath,$HOME/.local/lib"
```

This produces `./angdoom`, dynamically linked against `~/.local/lib/libggi.so.2` (and transitively
`libgii`/`libgg`) via the embedded rpath — no environment variables needed at run time.

Verify the link is resolved correctly:

```sh
ldd ./angdoom | grep -E 'ggi|gii|libgg'
```

should show `libggi.so.2`, `libgii.so.1`, and `libgg.so.1` all resolving under `~/.local/lib`.

## Uninstalling

Everything lives under `~/.local`, so removing it is just:

```sh
rm -rf ~/.local/include/ggi ~/.local/lib/libgg* ~/.local/lib/libgii* ~/.local/lib/libggi* \
       ~/.local/lib/pkgconfig/{gg,gii,ggi}*.pc ~/.local/share/ggi ~/.local/etc/ggi
```

(plus `~/src/ggi-build` if you don't want to keep the source/build trees around).
