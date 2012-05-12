## In-memory Libraries

Sometimes the library you wish to bind to has already been loaded into memory. To prevent re-load the same library:

    ffi_lib [FFI::CURRENT_PROCESS, 'foo']

## Alternate Names

When loading a library with alternate file names:

    ffi_lib ['foo', 'foo-1.2']

## Linux Packages

When you install `libfoo` on a Debian or RedHat based Linux system, it will install `libfoo.so.1` but will not install `libfoo.so`. Linux package maintainers will put the `libfoo.so` file into a development package (`libfoo-dev` on Debian or `libfoo-devel` on RedHat). To prevent users from having to install both the library package _and_ the development package:

    ffi_lib ['foo', 'libfoo.so.1']