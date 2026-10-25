## Using three libraries

Passed an argument list of library names ffi_lib will try and load *all* the libraries or fail.

```ruby
require 'ffi'

module MultiLibrary
  extend FFI::Library
  ffi_lib 'one', 'two', 'three'
end
```

## Using one of three alternate libraries

Passed an array of library names ffi_lib will use the first library it successfully loads (from left to right) or fail if none can be loaded.

```ruby
require 'ffi'

module NCurses
  extend FFI::Library
  ffi_lib ['ncurses', FFI::LibraryPath.new('ncurses', abi_number: 5), 'XCurses']
end
```

See below for a description of `FFI::LibraryPath`.

## Using three libraries and one of two alternate libraries

Unless libraries *one*, *two*, and *three* and one of either *var1* or *var2* can all be loaded the ffi_lib method will fail.

```ruby
require 'ffi'

module MultiLibrary
  extend FFI::Library
  ffi_lib 'one', 'two', 'three', ['var1', 'var2']
end
```

## Library vs. development packages

When you install `libfoo` on a Debian or RedHat based Linux system, it will install `libfoo.so.5` but will not install `libfoo.so`. Linux package maintainers will put the `libfoo.so` file into a development package (`libfoo-dev` on Debian or `libfoo-devel` on RedHat). To prevent users from having to install both the library package _and_ the development package:

```ruby
ffi_lib FFI::LibraryPath.new('foo', abi_number: 5)
```

This searches for the following library files:
  * `libfoo.5.dylib` on Macos
  * `libfoo.so.5` on Linux, BSD, etc.
  * `foo-5.dll` on Windows
  * `cygfoo-5.dll` on Cygwin

## In-memory Libraries

When the library you need to bind against has already been loaded into memory, use `FFI::CURRENT_PROCESS`:

```ruby
ffi_lib [FFI::CURRENT_PROCESS, 'c']
```

## Function Visibility

Some libraries are compiled such that they depend on functions existing in the global namespace. This makes things problematic for FFI when attaching the functions. However, you can instruct FFI to load the library and make all symbols visible globally within the process.

```ruby
ffi_lib_flags :now, :global
ffi_lib 'foo'
```