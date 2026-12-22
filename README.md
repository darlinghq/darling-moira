# darling-moira

A copy of the CPU core of [Moira](https://github.com/dirkwhoffmann/Moira), a Motorola 68000 to 68040 emulator by Dirk W. Hoffmann. [Darling](https://github.com/darlinghq/darling) uses it to run 68k code from classic Mac OS applications.

This repository has upstream's `Moira` directory and `LICENSE`, without changes, from commit [6fe859828f40](https://github.com/dirkwhoffmann/Moira/commit/6fe859828f40fcc7d307d731ef4028fa2eb94edb). Upstream's tests, examples and manual are left out to keep the checkout of Darling small, so the layout in [Moira/README.md](Moira/README.md) describes the upstream repository and not this one.

## Building and testing

This repository is built as part of Darling, where it's the `src/external/moira` submodule. Darling's `src/startup/mldr/emu/m68k` builds it into `libdarling-m68k.so`, but only when Darling is configured with [PowerPC support](https://docs.darlinghq.org/build-instructions.html#powerpc-ppc-programs). See the [build instructions](https://docs.darlinghq.org/build-instructions.html).

The tests of the 68k engine are in Darling. Run them from the directory of such a build:

```sh
ctest -R '^mldr_m68k_' --output-on-failure
```

## Contributing

Send changes to the emulator itself to [upstream](https://github.com/dirkwhoffmann/Moira). For how Darling uses it, see [Contributing](https://docs.darlinghq.org/contributing/index.html).

## License

Moira is under the MIT License. See [LICENSE](LICENSE). Its floating-point code includes parts of Berkeley SoftFloat, which have their own BSD-3-Clause notices.
