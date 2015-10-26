## Performance (v0.2.1)

The input consists of several BWT files from the ReadServer project. Each of the files contains unique (error-corrected, trimmed) reads ending with the bases in the file name.

|File         |     AA|     TT|     AT|     TA|
|-------------|:-----:|:-----:|:-----:|:-----:|
|Size         |438 Gbp|436 Gbp|278 Gbp|359 Gbp|
|Sequences    |  4.69G|  4.67G|  2.98G|  3.84G|
|SGA format   |39.9 GB|40.0 GB|26.9 GB|33.5 GB|
|SGA + index  |48.3 GB|48.4 GB|32.6 GB|40.6 GB|
|Native format|38.5 GB|38.7 GB|26.6 GB|32.7 GB|

|Files          |     AA|   AA + TT| AATT + AT|AATTAT + TA|
|---------------|:-----:|:--------:|:--------:|:---------:|
|Size           |438 Gbp|   874 Gbp|  1.15 Tbp|   1.51 Tbp|
|Sequences      |  4.69G|     9.37G|     12.3G|      16.2G|
|Native format  |38.5 GB|   71.3 GB|   91.5 GB|     117 GB|
|Time (step)    |      –|    12.4 h|    10.0 h|     12.5 h|
|Speed (step)   |      –|9.79 Mbp/s|7.74 Mbp/s| 7.97 Mbp/s|
|Memory (step)  |      –|    150 GB|    171 GB|     202 GB|
|Disk (step)    |      –|    267 GB|    220 GB|     289 GB|
|Time (total)   |      –|    12.4 h|    22.3 h|     34.9 h|
|Speed (average)|      –|9.79 Mbp/s|8.88 Mbp/s| 8.55 Mbp/s|
|Memory (peak)  |      –|    150 GB|    171 GB|     202 GB|
|Disk (peak)    |      –|    267 GB|    267 GB|     289 GB|

The experiments were run on a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory. The parameters were 32 **threads**, 128 **sequence blocks**, 128-megabyte **run buffers**, 512-megabyte **thread buffers**, and 5 **merge buffers**. The measured times include disk I/O and index verification.

Some observations:
* Larger `input2` files increase merging speed, while larger `input1` files decrease it. (A larger `input2` file also means that there is more work to do.)
* Memory usage is nondeterministic. The peak seems to be around **2.5 GB/thread** in addition to the input BWTs.
* Disk usage depends primarily on the size of `input2`, but also on the size of `input1`. A good approximation is **5–7 bits/base** in `input2`.
