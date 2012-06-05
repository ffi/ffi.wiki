Consider the following ruby code. 

```ruby
string1 = "Hello world"
string2 = File.open("data.txt", "r").read
string3 = File.open("image.jpg","rb").read
```

Every string variable has a class of String yet the data stored in string3 is binary image data rather than text data. 

At the Ruby level we not not care about this because Ruby abstracts that all away however when using FFI how to pass this data to and from C libraries suddenly becomes very important. 

## Passing binary data

If a ruby string contains binary data then you cannot use the following 

```ruby
  attach_function :example_function, [:string], :int
```

The reason being that FFI converts a ruby string into a C-Style null terminated string, this will cause trouble if your binary data contains a null byte (and chances are that it will).

When dealing with binary data most C code will use memory buffers. The following example shows how a file would be read into memory for use in a "convert" function in a C program.

```c
  char                *inputName = "cat.jpg";
  FILE                *inputFile = 0;
  unsigned char       *picBuf = 0;
  unsigned int        picBufSize = 0;
  int                 result = 0;

  // Open the file handle for reading binary
  inputFile = fopen(inputName, "rb")

  // Get the filesize
  fseek(inputFile, 0, SEEK_END);
  picBufSize = ftell(inputFile);
  
  // Return to the beginning of the file and set the buffer size
  fseek(inputFile, 0, SEEK_SET);
  picBuf = new unsigned char[picBufSize]

  // Read the data and close the file
  fread(picBuf, 1, picBufSize, inputFile)
  fclose(inputFile);

  // Now do something with the picBuf
  // The signature for this function is int convert(void *picBuf, unsigned int picBufSize);
  result = convert(picBuf, picBufSize)
```

If we want to use the convert function from FFI then we will need to pass in the binary data directly. To do this we need to do the following

```ruby
module ExampleLib
  extend FFI::Library
  ffi_lib "example_lib.so" 

  attach_function, :convert, [:pointer, :uint], :int
end
```

We need to pass in a pointer to the beginning of the memory and the size of the allocation.

```ruby
module ExampleLib
  extend FFI::Library
  ffi_lib "example_lib.so" 

  attach_function, :convert, [:pointer, :uint], :int

  # Convert an image
  #
  # data contains the binary data to be converted.
  self.def convert_image(data)
    memBuf = FFI::MemoryPointer.new(:char, data.size) # Create a memory pointer sized to the data
    memBuf.put_bytes(0, data)                         # Insert the actual data
    convert(memBuf, data.size)                        # Call the actual C function
  end
end

data = File.open("cat.jpg","rb").read
ExampleLib.convert_image(data)
```

Note that because this is binary data `put_bytes` must be used.