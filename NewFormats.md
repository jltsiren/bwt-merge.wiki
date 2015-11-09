BWT-merge reads and writes many different BWT formats. This document describes how to add support to a hypothetical `FooFormat`.

* The header has three fields:
  * `uint64_t bases` is the number of **characters** in the BWT.
  * `uint64_t sequences` is the number of **sequences** in the BWT.
  * `uint64_t bytes` is the **number of bytes** in the data section.
* The data section is **run-length encoded**. The low 3 bits of each byte contain a **comp value**, while the 5 high-order bits are **the length of the run**.

## formats.h

Each BWT format is represented as a `struct` with the following **interface**:

```
struct FooFormat
{
  static void read(std::ifstream& in, BlockArray& data, sdsl::int_vector<64>& counts);
  static void write(std::ofstream& out, const BlockArray& data, const NativeHeader& info);
  inline static AlphabeticOrder order() { return AO_SORTED; }

  const static std::string name;
  const static std::string tag;
};
```

* `read()` **reads** the BWT from a file in `FooFormat`.
  * `in` is the **input stream**. It may change from `std::ifstream&` to `std::istream&` in the future.
  * The BWT must be written in the **native format** into `data`. Any existing contents of `data` must be discarded.
  * The **number of occurrences** of each comp value `c` in the BWT must be written into `counts[c]`. `read()` must create a new array first.
* `write()` **writes** the BWT to a file in `FooFormat`.
  * `out` is the **output stream**. It may change from `std::ofstream&` to `std::ostream&` in the future.
  * `data` contains the BWT in the **native format**.
  * `info` is the **header** of the BWT in the native format.
* `order()` returns the **alphabetic order** used in the format. Possible orders are `AO_DEFAULT` and `AO_SORTED`. If the format supports both orders, separate `struct`s must be created for them.
* `name` is the **human-readable name** of the format.
* `tag` is the **short name** of the format used as e.g. a command line argument.

It is also a good habit to add a short description of the format in the comment section before the format interfaces.

## formats.cpp

Define `name` and `tag` near the **names and tags** of other formats.

```
const std::string FooFormat::name = "Foo format";
const std::string FooFormat::tag = "foo";
```

Define the **I/O interface**:

```
void
FooFormat::read(std::ifstream& in, BlockArray& data, sdsl::int_vector<64>& counts)
{
  // Initialize the structures.
  data.clear();
  counts = sdsl::int_vector<64>(6, 0);

  // Read the header.
  uint64_t bases = 0, sequences = 0, bytes = 0;
  sdsl::read_member(bases, in);
  sdsl::read_member(sequences, in);
  sdsl::read_member(bytes, in);

  // Read the data. Low 3 bits of each byte represent the comp value and high 5 bits the run length.
  RunBuffer run_buffer;
  uint8_t* buffer = new uint8_t[MEGABYTE];
  for(size_type offset = 0; offset < bytes; offset += MEGABYTE)
  {
    size_type buffer_size = std::min(MEGABYTE, bytes - offset);
    in.read((char*)buffer, buffer_size);
    for(size_type i = 0; i < buffer_size; i++)
    {
      if(run_buffer.add(buffer[i] & 0x7, buffer[i] >> 3))
      {
        Run::write(data, run_buffer.run);
        counts[run_buffer.run.first] += run_buffer.run.second;
      }
    }
  }
  run_buffer.flush();
  Run::write(data, run_buffer.run);
  counts[run_buffer.run.first] += run_buffer.run.second;
  delete[] buffer; buffer = 0; 
}

void
FooFormat::write(std::ofstream& out, const BlockArray& data, const NativeHeader& info)
{
  PlainData<IntVectorBuffer<comp_type>>::write(out, data, Alphabet(RFMData::SIGMA), info);
}
```

## fmi.cpp

## Wiki

