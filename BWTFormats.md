## BWT file formats

Many different BWT file formats exist. Some of them are mutually incompatible, while others are essentially different encodings of the same information. There are two main sources of incompatibility:

* **Alphabet:** Many bioinformatics tools use the alphabet `$ACGTN` (in that order). Tools written by computer scientists often assume that the alphabet is sorted, e.g. `$ACGNT`. Because the alphabetic order between characters `N` and `T` is different, the BWTs are incompatible.
* **Endmarkers:** Some BWTs contain explicit endmarkers (usually denoted by `$`) at the end of each sequence, while others handle the end of sequence implicitly. The endmarker is usually the first character in the alphabet, but it can also be the last character.

The native format of BWT-merge uses numeric values 0-5 as its internal alphabet. By default, these **comp values** are interpreted as `$ACGTN`. Other alphabets of size at most 6 can also be supported, as long as the endmarker is the first character in the alphabet. The following formats are currently supported.

|Format         |Alphabet|Details
|:-------------:|:------:|-------
|`native`       |any     |run-length encoded; includes rank/select support
|`plain_default`|default |array of characters
|`plain_sorted` |sorted  |array of characters
|`rfm`          |sorted  |[Relative FM-index](https://github.com/jltsiren/relative-fm): `int_vector_buffer<8>` of comp values
|`ropebwt`      |default |[RopeBWT](https://github.com/lh3/ropebwt): byte array with 3 bits for the character and 5 bits for the length of the run
|`sdsl`         |sorted  |[SDSL](https://github.com/simongog/sdsl-lite): `int_vector_buffer<8>` of characters
|`sga`          |default |[SGA](https://github.com/jts/sga): byte array with 3 bits for the character and 5 bits for the length of the run

## Native format

FIXME

## Adding new formats

FIXME