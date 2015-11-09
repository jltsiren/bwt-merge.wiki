BWT-merge reads and writes many different BWT formats. This document describes how to add support to `FooFormat`.

## formats.h

Each BWT format is represented as a `struct` with the following interface:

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

It is also a good habit to add a short description of the format in the comment section before the format `struct`s.

## formats.cpp

## fmi.cpp

## Wiki

