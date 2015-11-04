## Performance (v0.3)

The input consists of several BWT files from the Read Server project. Each of the files contains unique (error-corrected, trimmed) reads ending with the bases in the file name. See [the paper](http://arxiv.org/abs/1511.00898) for more experiments.

|File         |     AA|     TT|     AT|     TA|  Merged|
|-------------|:-----:|:-----:|:-----:|:-----:|:------:|
|Size         |438 Gbp|436 Gbp|278 Gbp|359 Gbp|1.51 Tbp|
|Sequences    |  4.69G|  4.67G|  2.98G|  3.84G|   16.2G|
|SGA format   |39.9 GB|40.0 GB|26.9 GB|33.5 GB|  126 GB|
|SGA + index  |48.3 GB|48.4 GB|32.6 GB|40.6 GB|  152 GB|
|Native format|38.5 GB|38.7 GB|26.6 GB|32.7 GB|  117 GB|

|Parameters          |  Time|     Speed|Memory|  Disk|
|--------------------|:----:|:--------:|:----:|:----:|
|`-r 128 -b 256 -m 5`|35.7 h|8.27 Mbp/s|145 GB|306 GB|
|`-r 128 -b 256 -m 6`|31.4 h|9.40 Mbp/s|155 GB|288 GB|
|`-r 128 -b 512 -m 4`|34.3 h|8.60 Mbp/s|152 GB|306 GB|
|`-r 128 -b 512 -m 5`|32.4 h|9.10 Mbp/s|162 GB|289 GB|
|`-r 256 -b 256 -m 5`|35.4 h|8.34 Mbp/s|149 GB|306 GB|
|`-r 256 -b 256 -m 6`|33.5 h|8.80 Mbp/s|158 GB|287 GB|
|`-r 256 -b 512 -m 4`|33.8 h|8.74 Mbp/s|155 GB|305 GB|
|`-r 256 -b 512 -m 5`|31.4 h|9.40 Mbp/s|166 GB|288 GB|

The experiments were run on a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory, using a 0.5 TB local disk for the temporary files. `-r X -b Y -m Z` indicates X-megabyte **run buffers**, Y-megabyte **thread buffers**, and Z **merge buffers**. The measured times include disk I/O and index verification.

Some observations:
* Speed depends mostly on the number of temporary files. Having less files (`b256m6` or `b512m5`) leads to faster merging times. Run buffers should be smaller than thread buffers.
* Memory overhead is roughly **20-40 GB** on top of the BWTs to be merged, depending on the parameters. (The total size of the last pair of BWTs was 124 GB.)
* Memory usage is nondeterministic. The variance is quite low when the temporary files are written to local disk.
* Disk usage is **5–8 bits/bp** in the second (smaller) BWT. Increasing the size of the first (larger) BWT tends to increase the total size of the temporary files.
