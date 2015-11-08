## Current version

* ...

## Releases

### v0.3 (2015-11-04)

* The first actual release.
* File formats:
  * Support for the [RopeBWT](https://github.com/lh3/ropebwt) format (very similar to the SGA format).
  * Faster writing in the SGA format.
* `bwt_merge`: Several improvements:
  * Multiple input files in different formats.
  * Faster RA/BWT merging.
  * Multithreaded verification.
  * Adjustable temp directory.
  * Better default parameters.
* Technical:
  * Switched from OpenMP to C++11 threads.
  * Switched from `new` / `malloc()` to `mmap()`, reducing multithreaded memory usage by tens of gigabytes. 
  * `BlockArray` uses now 8 MB blocks instead of 1 MB blocks, changing the native file format.
  * More space-efficient rank/select construction for the BWT.

### v0.2.1 (2015-09-28)

* Minor performance update.
* Faster construction of the rank array and the rank/select structures.

### v0.2 (2015-09-25)

* The second pre-release.
* The native BWT format has a header.
* `bwt_inspect` (former `sga_inspect`): Recognizes files in the native format.
* `bwt_convert`: Converts between multiple BWT formats.
* `bwt_merge`: Optimizations, adjustable merge parameters.

### v0.1 (2015-09-16)

* The first pre-release.
* `sga_inspect` for inspecting BWT files in the SGA format.
* `bwt_convert` for converting BWT files from the SGA format to the native format.
* `bwt_merge` for merging BWT files in the native format.

## Future work

* Option to load the BWT into a single array to speed up queries.
* New query: extract a sequence based on the lexicographic rank of a suffix.
* More formats: [RopeBWT2](https://github.com/lh3/ropebwt2), [BEETL](https://github.com/BEETL/BEETL)
* RA/BWT merging using more than two threads.
* `bwt_convert`, `bwt_merge`: Input from stdin / output to stdout.
* `bwt_merge`: Different options for where the sequences from `input2` are inserted:
  * after the sequences from `input1` (current behavior)
  * in reverse lexicographic order
  * by position in the reference
* `bwt_merge`: Option to remove duplicate sequences.
* `bwt_merge`: Option to write intermediate merge results to temporary files.
  * the latest result to avoid restarting after crashes
  * all intermediate results
* `bwt_merge`: Option to use different merge parameters for each merge.
* `bwt_convert`: Build rank/select only when necessary.
* `bwt_convert`: Convert between formats without loading the BWT to memory.
