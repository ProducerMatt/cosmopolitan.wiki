Welcome to the cosmopolitan wiki!

## Tools

### Games

- o//examples/nesemu1.com
- o//examples/hangman.com
- o//tool/viz/life.com
- o//tool/viz/deathstar.com

### Languages

#### `o//third_party/python/python.com`

The `third_party/python` folder in the repo contains a copy of the CPython
3.6.14 source code, with several patches to improve performance and make use of
all the goodies offered by Cosmopolitan Libc, which include: loading pure-python
packages from within the executable, backports from Python 3.7, tab-completions
in the REPL (read-eval-print-loop) via `bestline`, size optimization tricks and
more!

![Screenshot from 2023-09-04 21-12-11](https://github.com/jart/cosmopolitan/assets/41098605/21d75248-9b56-48a4-961b-f5bc582c4ad8)

##### How to build `python.com`?

```sh
git clone https://github.com/jart/cosmopolitan
cd cosmopolitan
make o//third_party/python/python.com   # this will build python.com only
make o//third_party/python              # this will run CPython stdlib tests as well
./o/third_party/python/python.com
```
As part of the repo, `python.com` can be built as a `Makefile` target. The
configuration and build requirements for `python.com` are specified in
`o//third_party/python/python.mk` -- no need to run `./configure`.

##### Features

* The files comprising the CPython 3.6.14 standard library are stored within the
  executable itself, which you can view by:

  ```sh
  unzip -vl python.com 
  ```

  to add your own files to `python.com`, just:

  ```sh
  mkdir ./.python
  cp /your/package.py ./.python
  zip -r ./python.com ./.python
  ```

  now you can import your own package within `python.com`.

* `.args` support: if you wanted `python.com` to run a specific script on
  startup instead of opening the REPL, you can create a file called `.args` and
  add it to `python.com`. This is very useful if you want to rename `python.com`
  into your own executable and perform only some specific behavior. See the
  example below:

![Screenshot from 2023-09-04 21-46-02](https://github.com/jart/cosmopolitan/assets/41098605/db0733f6-0f32-4c4b-b603-9e13c650c49f)

  The `.args` file should have one argument per line. These arguments are
  inserted before other CLI arguments.  The `...` indicates that arguments from
  the command line should be accepted.

* `python.com` has been modified to use `bestline`, enhancing the REPL
  experience across operating systems:

![Screenshot from 2023-09-04 21-19-52](https://github.com/jart/cosmopolitan/assets/41098605/c24bdf77-57c4-4a0a-94b0-185b85f58160)

  see the `copy` typed, and the `right` being suggested in the background?
  That's `bestline` in action. It helps a ton when typing in the REPL.

* `python.com` provides a special module called `cosmo`, which provides access
  to some low-level utilities from the Cosmopolitan Libc library. For example,
  you could:

```python
import cosmo 

# view number of CPU cycles
# since the program started
print(cosmo.rdtsc() - cosmo.kStartTsc)

def foo(a, b):
  return a+b

# trace C function calls in a block
# (needs python.com.dbg, output logged to stderr)
with cosmo.ftrace() as f:
    foo(2,3)
```

##### References

Reading through some of the issues/PRs related to the development of
`python.com` in the Cosmopolitan Libc repo would help understand how `python.com` came
to be: 
- https://github.com/jart/cosmopolitan/pull/425 
- https://github.com/jart/cosmopolitan/pull/285 
- https://github.com/jart/cosmopolitan/issues/141

--------

- o//third_party/quickjs/qjs.com
- o//third_party/make/make.com
- o//third_party/lua/lua.com
- o//third_party/sqlite3/sqlite3.com
- o//third_party/awk/awk.com
- o//third_party/sed/sed.com
- o//third_party/tidy/tidy.com
- o//tool/lambda/tromp.com
- o//tool/plinko/plinko.com

### Compilers

- o//third_party/chibicc/chibicc.com
- o//third_party/quickjs/qjsc.com
- o//third_party/python/pyobj.com
- o//third_party/lua/luac.com

### Security

- o//tool/build/pledge.com
- o//tool/build/mktemper.com
- o//tool/build/sha256sum.com
- o//tool/build/unveil.com
- o//examples/getrandom.com

### Build Tools

- o//tool/build/apelink.com
- o//tool/build/ar.com
- o//tool/build/assimilate.com
- o//tool/build/compile.com
- o//tool/build/mkdeps.com
- o//tool/build/pecheck.com
- o//third_party/ctags/ctags.com
- o//tool/build/zipobj.com
- o//tool/build/zipcopy.com
- o//tool/build/runit.com
- o//tool/build/runitd.com
- o//tool/build/fixupobj.com
- o//tool/build/package.com
- o//tool/build/march-native.com
- o//tool/build/elf2pe.com
- o//tool/build/freebsd2sysv.com
- o//tool/build/objbincopy.com
- o//tool/build/rollup.com

### Terminal

- o//examples/script.com
- o//examples/ttyinfo.com

### Editors

- o//examples/kilo.com

### Shells

- o//examples/cosh.com
- o//tool/build/cocmd.com
- o//examples/picol.com
- o//examples/unbourne.com (no windows yet)

### Network

- o//tool/net/redbean.com
- o//tool/net/redbean-demo.com
- o//tool/net/redbean-original.com
- o//tool/net/redbean-static.com
- o//tool/net/redbean-unsecure.com
- o//tool/curl/curl.com
- o//examples/nc.com
- o//examples/whois.com
- o//examples/wall.com
- o//third_party/finger/finger.com
- o//tool/net/dig.com

### IPv4.Games

- o//net/turfwar/turfwar.com
- o//net/turfwar/turfbean.com
- o//net/turfwar/blackhole.com
- o//net/turfwar/blackholed.com

### Machine Learning

- o//third_party/ggml/llama.com
- o//third_party/ggml/quantize.com
- o//third_party/ggml/perplexity.com
- o//third_party/radpajama/radpajama.com
- o//third_party/radpajama/radpajama-chat.com
- o//third_party/radpajama/radpajama-copy.com
- o//third_party/radpajama/radpajama-quantize.com

### Graphics

- o//tool/viz/printimage.com
- o//tool/viz/printvideo.com
- o//tool/viz/derasterize.com
- o//tool/viz/printansi.com
- o//examples/img.com

### Shell Scripting

- o//third_party/tr/tr.com
- o//examples/seq.com
- o//tool/build/chmod.com
- o//tool/build/touch.com
- o//tool/build/mv.com
- o//tool/build/cp.com
- o//tool/build/pwd.com
- o//tool/build/rm.com
- o//tool/build/dd.com
- o//tool/build/echo.com
- o//tool/build/false.com
- o//tool/build/summy.com
- o//tool/build/mkdir.com
- o//tool/build/printf.com
- o//examples/nanosleep.com
- o//tool/decode/base64.com

### Binary Analysis

- o//tool/viz/memzoom.com
- o//tool/decode/ent.com
- o//tool/decode/elf.com
- o//tool/decode/pe2.com
- o//tool/decode/macho.com
- o//tool/decode/ar.com
- o//tool/decode/zip.com
- o//tool/viz/bf.com
- o//tool/viz/bing.com
- o//tool/viz/fold.com
- o//tool/decode/x86opinfo.com
- o//tool/viz/unbing.com

### Informational Tools

- o//examples/printargs.com
- o//examples/stackexplorer.com
- o//tool/viz/cpuid.com (x86 only)
- o//tool/viz/printpeb.com (windows only)
- o//tool/viz/virtualquery.com (windows only)
- o//examples/rlimit.com
- o//examples/rusage.com
- o//examples/getcpucount.com
- o//examples/loadavg.com
- o//examples/date.com
- o//tool/viz/maxmind.com
- o//examples/stat.com
- o//examples/statfs.com
- o//examples/sysconf.com
- o//examples/sysinfo.com
- o//examples/uname.com

### System Tools

- o//examples/reboot.com
- o//examples/shutdown.com
- o//tool/build/dropcache.com

### Compression Tools

- o//third_party/zstd/zstd.com
- o//tool/build/gzip.com
- o//third_party/zip/zip.com
- o//third_party/unzip/unzip.com
- o//third_party/zip/zipnote.com
- o//third_party/zip/zipcloak.com
- o//third_party/zip/zipsplit.com
- o//third_party/bzip2/bzip2.com
- o//third_party/bzip2/bzip2recover.com
- o//third_party/lz4cli/lz4cli.com
- o//third_party/smallz4/smallz4.com
- o//third_party/smallz4/smallz4cat.com
- o//third_party/xxhash/xxhsum.com
- o//examples/compress.com
- o//examples/decompress.com

### Unclassified

- o//examples/time.com
- o//examples/tls.com
- o//examples/ucontext-sigfpe-recovery.com
- o//examples/vga.com
- o//examples/vga2.com
- o//examples/vqsort.com
- o//examples/walk.com
- o//third_party/python/Parser/asdl_c.com
- o//third_party/python/freeze.com
- o//third_party/python/hello.com
- o//third_party/python/pycomp.com
- o//third_party/python/pystone.com
- o//third_party/python/repl.com
- o//third_party/quickjs/unicode_gen.com
- o//tool/build/bigmul.com
- o//tool/build/deltaify.com
- o//tool/build/fastdiff.com
- o//tool/build/helpop.com
- o//tool/build/lz4toasm.com
- o//tool/build/symtab.com
- o//tool/build/unbuffer.com
- o//tool/build/unbundle.com
- o//tool/build/x86combos.com
- o//tool/decode/hex.com
- o//tool/decode/mkcombos.com
- o//tool/decode/mkwides.com
- o//tool/decode/unhex.com
- o//tool/decode/word.com
- o//tool/lambda/asc2bin.com
- o//tool/lambda/blcdump.com
- o//tool/lambda/bru2bin.com
- o//tool/lambda/lam2bin.com
- o//tool/lambda/lambda.com
- o//tool/net/wb.com
- o//tool/viz/ascii2utf8.com
- o//tool/viz/basicidea.com
- o//tool/viz/bd.com
- o//tool/viz/bin2asm.com
- o//tool/viz/comma.com
- o//tool/viz/double2int.com
- o//tool/viz/dumphexc.com
- o//tool/viz/echoctl.com
- o//tool/viz/fixconsole.com
- o//tool/viz/fliphex.com
- o//tool/viz/fontspace.com
- o//tool/viz/generatetortureimage.com
- o//tool/viz/getglyph.com
- o//tool/viz/od16.com
- o//tool/viz/printdos2errno.com
- o//tool/viz/tailf.com
