# Read balancing

The idea is to introduce a new read policy which would utilize mirrors better that the PID policy.

Rough heuristic criteria that could be used to determine the best mirror:

* non-rotational/rotational
* queue depth
  * checking if number of inflight requests is lower than queue depth
* optimal I/O size
* mean I/O request processing time (TODO! I still have to include that in my code and try to benchmark it)

## Implementations

### read-balancing-sorted-6

This branch consists of two implementation parts:

* Sorting stripes in chunks during `read_one_chunk` according to:
  * nonrot/rot
  * queue depth
  * optimal I/O size

The second part is the policy which selects the mirror with the following steps:

1. For each disk:
  * Check if it's non-rotational. If it's rotational, stop the step 1).
  * Divide the queue length by the divisor.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching. If not found and divisor is greater than 1, decrease the divisor and repeat. If not found and divisor is 1, continue with the point 2).
2. For each disk:
  * Check if it's rotational.
  * Divide the queue length by the divisor.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching.
    If not found and divisor is greater than 1, decrease the divisor and repeat.
    If not found and divisor is 1, continue with the point 3).
3. Return the next mirror (the last used + 1 % number of mirrors).

### read-balancing-sorted-7

This branch consists of two implementation parts:

* Sorting stripes in chunks during `read_one_chunk` according to:
  * nonrot/rot
  * queue depth
  * optimal I/O size

The second part is the policy which selects the mirror with the following steps:

1. For each disk:
  * Check if it's non-rotational. If it's rotational, stop the step 1).
  * Multiply the queue length by 6.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching.
2. For each disk:
  * Check if it's rotational.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching.
3. Return the next mirror (the last used + 1 % number of mirrors).

## Benchmarks

### Environment

#### Disks, machine

Benchmarks are done on a raid1c3 array consisting of:

```
# fdisk -l
Disk /dev/sda: 476.96 GiB, 512110190592 bytes, 1000215216 sectors
Disk model: SAMSUNG SSD PM87
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 254C3474-6C15-4286-BF1B-B0EFC3602057

Device       Start        End   Sectors   Size Type
/dev/sda1     2048    1050623   1048576   512M EFI System
/dev/sda2  1050624 1000215182 999164559 476.4G Linux filesystem


Disk /dev/sdb: 1.84 TiB, 2000398934016 bytes, 3907029168 sectors
Disk model: ST2000DM008-2FR1
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes


Disk /dev/sdc: 465.78 GiB, 500107862016 bytes, 976773168 sectors
Disk model: HGST HTS545050A7
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes


Disk /dev/sdd: 238.49 GiB, 256060514304 bytes, 500118192 sectors
Disk model: Crucial_CT256M55
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
```

The machine is Dell Precision 5820 and has:

* Intel Xeon W-2125 4 GHz (4 cores, 8 threads)
* 32 GB RAM

#### fio

fio tests run with the following parameters

#### Buffered I/0

##### seqread

```
[global]
name=btrfs-raid1-seqread
filename=btrfs-raid1-seqread
rw=read
bs=64k
direct=0
numjobs=8
time_based=1
runtime=900

[file1]
size=50G
ioengine=libaio
```

##### randread

```
[global]
name=btrfs-raid1-randread
filename=btrfs-raid1-randread
rw=randread
bs=64k
direct=0
numjobs=8
time_based=1
runtime=9000

[file1]
size=50G
ioengine=libaio
```

#### Direct I/O

##### seqread

```
[global]
name=btrfs-raid1-seqread
filename=btrfs-raid1-seqread
rw=read
bs=64k
direct=1
numjobs=8
time_based=1
runtime=900

[file1]
size=50G
ioengine=libaio
```

##### randread

```
[global]
name=btrfs-raid1-randread
filename=btrfs-raid1-randread
rw=randread
bs=64k
direct=1
numjobs=8
time_based=1
runtime=9000

[file1]
size=50G
ioengine=libaio
```

### misc-next

With the standard PID read policy.

#### Buffered I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=1346MiB/s (1411MB/s), 168MiB/s-168MiB/s (176MB/s-176MB/s), io=1200GiB (1288GB), run=913019-913027msec
```

##### dstat (seqread)

```
----system---- --dsk/sdb-- --dsk/sdc-- --dsk/sdd--
     time     | read  writ: read  writ: read  writ
19-01 21:37:30|  34k    0 :  34k    0 :  37k    0 
19-01 21:37:31|   0     0 :   0     0 :   0     0 
19-01 21:37:32|   0     0 :   0     0 :   0     0 
19-01 21:37:33|  40M    0 :  58M    0 :  34M    0 
19-01 21:37:34|  48M    0 :  80M    0 :  44M    0 
19-01 21:37:35|  76M    0 :  63M    0 :  27M    0 
19-01 21:37:36|  61M    0 :  69M    0 :  44M    0 
19-01 21:37:37|  72M    0 :  63M    0 :  30M    0 
19-01 21:37:38|  55M    0 :  78M    0 :8340k    0 
19-01 21:37:39|  36M    0 :  81M    0 :  40M    0 
19-01 21:37:40|  89M    0 :  59M    0 :  33M    0 
19-01 21:37:41|  62M    0 :  73M    0 :  30M    0 
19-01 21:37:42|  55M    0 :  66M    0 :  34M    0 
19-01 21:37:43|  62M    0 :  65M    0 :  63M    0 
19-01 21:37:44|  81M    0 :  69M    0 :  72M    0 
19-01 21:37:45|  71M    0 :  64M    0 :  34M    0 
19-01 21:37:46|  64M    0 :  75M    0 :  44M    0 
19-01 21:37:47|  89M    0 :  59M    0 :  33M    0 
19-01 21:37:48|  31M    0 :  79M    0 :  16M    0 
19-01 21:37:49|  60M    0 :  60M    0 :  35M    0 
19-01 21:37:50| 116M    0 :  53M    0 :  41M    0 
19-01 21:37:51| 100M    0 :  55M    0 :  28M    0 
19-01 21:37:52|  59M    0 :  73M    0 :  37M    0 
19-01 21:37:53|  51M    0 :  73M    0 :  46M    0 
19-01 21:37:54|  88M    0 :  52M    0 :  46M    0 
19-01 21:37:55|  99M    0 :  67M    0 :  10M    0 
19-01 21:37:56|  99M    0 :  62M    0 :  49M    0 
19-01 21:37:57|  67M    0 :  53M    0 :  78M    0 
19-01 21:37:58|  44M    0 :  83M    0 :  57M    0
```

#### Direct I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=540MiB/s (566MB/s), 48.4MiB/s-107MiB/s (50.8MB/s-112MB/s), io=475GiB (510GB), run=900001-900022msec

Run status group 0 (all jobs):
   READ: bw=458MiB/s (480MB/s), 28.7MiB/s-109MiB/s (30.1MB/s-114MB/s), io=403GiB (432GB), run=900001-900019msec

Run status group 0 (all jobs):
   READ: bw=481MiB/s (505MB/s), 35.5MiB/s-101MiB/s (37.2MB/s-106MB/s), io=423GiB (454GB), run=900001-900023msec
```

##### dstat (seqread)

```
----system---- --dsk/sdb-- --dsk/sdc-- --dsk/sdd--
     time     | read  writ: read  writ: read  writ
19-01 15:12:02| 115M    0 :  74M    0 : 224M    0
19-01 15:12:03| 134M    0 :  98M    0 : 183M    0
19-01 15:12:04| 124M    0 :  93M    0 : 174M    0
19-01 15:12:05| 129M    0 :  99M    0 : 202M    0
19-01 15:12:06| 139M    0 :  97M    0 : 260M    0
19-01 15:12:07| 142M    0 : 101M    0 : 255M    0
19-01 15:12:08| 146M    0 : 102M    0 : 216M    0
19-01 15:12:09| 142M    0 :  99M    0 : 198M    0
19-01 15:12:10| 143M    0 : 101M    0 : 186M    0
19-01 15:12:11| 109M    0 :  98M    0 : 169M    0
19-01 15:12:12| 117M    0 :  98M    0 : 168M    0
19-01 15:12:13| 145M    0 :  98M    0 : 197M    0
19-01 15:12:14| 151M    0 :  99M    0 : 192M    0
19-01 15:12:15| 144M    0 :  99M    0 : 188M    0
19-01 15:12:16| 146M    0 : 100M    0 : 186M    0
19-01 15:12:17| 146M    0 : 103M    0 : 188M    0
19-01 15:12:18| 146M    0 : 100M    0 : 195M    0
19-01 15:12:19| 150M    0 : 100M    0 : 190M    0
19-01 15:12:20| 152M    0 : 100M    0 : 197M    0
19-01 15:12:21| 145M    0 :  98M    0 : 188M    0
[...]
```

### read-balancing-sorted-6

#### Buffered I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=1107MiB/s (1160MB/s), 138MiB/s-138MiB/s (145MB/s-145MB/s), io=973GiB (1044GB), run=900021-900028msec
```

##### dstat (seqread)

```
----system---- --dsk/sdb-- --dsk/sdc-- --dsk/sdd--
     time     | read  writ: read  writ: read  writ
19-01 20:58:35| 907k  126B: 339k  126B:  29M  126B
19-01 20:58:36|  58M    0 :  32M    0 :  61M    0 
19-01 20:58:37|  51M    0 :  32M    0 :  65M    0 
19-01 20:58:38|  49M    0 :  33M    0 :  65M    0 
19-01 20:58:39|  59M    0 :  31M    0 :  59M    0 
19-01 20:58:40|  51M    0 :  34M    0 :  65M    0 
19-01 20:58:41|  62M    0 :  32M    0 :  62M    0 
19-01 20:58:42|  61M    0 :  32M    0 :  62M    0 
19-01 20:58:43|  54M    0 :  32M    0 :  57M    0 
19-01 20:58:44|  56M    0 :  33M    0 :  66M    0 
19-01 20:58:45|  50M    0 :  33M    0 :  61M    0 
19-01 20:58:46|  54M    0 :  35M    0 :  61M    0 
19-01 20:58:47|  53M    0 :  32M    0 :  59M    0 
19-01 20:58:48|  59M    0 :  34M    0 :  62M    0 
19-01 20:58:49|  58M    0 :  30M    0 :  62M    0 
19-01 20:58:50|  57M    0 :  33M    0 :  63M    0 
19-01 20:58:51|  56M    0 :  33M    0 :  62M    0 
19-01 20:58:52|  55M    0 :  33M    0 :  61M    0 
19-01 20:58:53|  48M    0 :  36M    0 :  66M    0 
19-01 20:58:54|  54M    0 :  32M    0 :  59M    0 
19-01 20:58:55|  48M    0 :  33M    0 :  58M    0 
19-01 20:58:56|  57M    0 :  33M    0 :  64M    0 
19-01 20:58:57|  52M    0 :  32M    0 :  68M    0 
19-01 20:58:58|  56M 1340k:  28M 1336k:  57M 1336k
19-01 20:58:59|  45M    0 :  30M 4096B:  59M    0 
[...]
19-01 21:06:58|  25M    0 :  20M    0 :  68M    0 
19-01 21:06:59|  25M    0 :  15M    0 :  70M    0 
19-01 21:07:00|  24M    0 :  17M    0 :  69M    0 
19-01 21:07:01|  21M    0 :  14M    0 :  54M    0 
19-01 21:07:02|  26M    0 :  16M    0 :  68M    0 
19-01 21:07:03|  24M    0 :  16M    0 :  65M    0 
19-01 21:07:04|  23M    0 :  17M    0 :  56M    0 
19-01 21:07:05|  22M    0 :  15M    0 :  61M    0 
19-01 21:07:06|  21M    0 :  14M    0 :  58M    0 
19-01 21:07:07|  15M    0 :  14M    0 :  63M    0 
19-01 21:07:08|  30M    0 :  19M    0 :  64M    0 
19-01 21:07:09|  40M    0 :  31M    0 :  67M    0 
19-01 21:07:10|  41M    0 :  28M    0 :  61M    0 
19-01 21:07:11|  35M    0 :  29M    0 :  52M    0 
19-01 21:07:12|  20M    0 :  15M    0 :  53M    0 
19-01 21:07:13|  28M    0 :  14M    0 :  66M    0 
19-01 21:07:14|  28M    0 :  15M    0 :  67M    0 
```

#### Direct I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=213MiB/s (224MB/s), 15.0MiB/s-37.0MiB/s (16.7MB/s-38.8MB/s), io=187GiB (201GB), run=900001-900031msec

Run status group 0 (all jobs):
   READ: bw=215MiB/s (225MB/s), 20.7MiB/s-32.7MiB/s (21.7MB/s-34.3MB/s), io=189GiB (203GB), run=900001-900106msec

Run status group 0 (all jobs):
   READ: bw=212MiB/s (223MB/s), 24.8MiB/s-27.9MiB/s (26.0MB/s-29.2MB/s), io=187GiB (200GB), run=900001-900063msec
```

##### dstat (seqread)

```
----system---- --dsk/sdb-- --dsk/sdc-- --dsk/sdd--
     time     | read  writ: read  writ: read  writ
19-01 17:26:46|  16k    0 :8011B    0 :9933B    0
19-01 17:26:47|   0     0 :   0     0 :   0     0
19-01 17:26:48|1616k    0 :2532k    0 :9488k    0
19-01 17:26:49|  14M    0 :  22M    0 : 175M    0
19-01 17:26:50|6876k    0 :  12M    0 : 168M    0
19-01 17:26:51|8932k    0 :  12M    0 : 187M    0
19-01 17:26:52|8312k    0 :3568k    0 : 197M    0
19-01 17:26:53|2076k    0 : 968k    0 : 204M    0
19-01 17:26:54|9332k    0 :3660k    0 : 170M    0
19-01 17:26:55|9316k    0 :3576k    0 : 197M    0
19-01 17:26:56|3860k    0 : 948k    0 : 197M    0
19-01 17:26:57|4420k    0 :1204k    0 : 185M    0
19-01 17:26:58|9952k    0 :1676k    0 : 212M    0
19-01 17:26:59|3988k    0 :1472k    0 : 210M    0
19-01 17:27:00|2784k    0 :1076k    0 : 189M    0
19-01 17:27:01|  14M    0 :3032k    0 : 204M    0
19-01 17:27:02|  32M    0 :  16M    0 : 216M    0
19-01 17:27:03|  14M    0 :3432k    0 : 171M    0
19-01 17:27:04|  10M    0 :3212k    0 : 201M    0
19-01 17:27:05|4456k    0 :1424k    0 : 194M    0
19-01 17:27:06|3900k 1596k:1708k 1596k: 181M 1592k
19-01 17:27:07|8428k    0 :2448k    0 : 216M    0
19-01 17:27:08|  12M    0 :3336k    0 : 217M    0
19-01 17:27:09|6872k    0 :2476k    0 : 189M    0
19-01 17:27:10|1692k    0 : 944k    0 : 235M    0
19-01 17:27:11|2256k    0 : 872k    0 : 249M    0
19-01 17:27:12|7920k    0 :1480k    0 : 211M    0
19-01 17:27:13|  10M    0 :3576k    0 : 192M    0
19-01 17:27:14|9140k    0 :2708k    0 : 207M    0
19-01 17:27:15|  10M    0 :2016k    0 : 225M    0
19-01 17:27:16|6984k    0 :1820k    0 : 228M    0
19-01 17:27:17|5848k    0 :1624k    0 : 225M    0
19-01 17:27:18|9096k    0 :1244k    0 : 230M    0
19-01 17:27:19|2188k    0 :1000k    0 : 214M    0
19-01 17:27:20|5028k    0 :1460k    0 : 212M    0
19-01 17:27:21|3988k    0 :1676k    0 : 203M    0
19-01 17:27:22|3372k    0 :1488k    0 : 210M    0
19-01 17:27:23|3216k    0 :1408k    0 : 199M    0
19-01 17:27:24|7388k    0 :2204k    0 : 195M    0
19-01 17:27:25|7048k    0 :1724k    0 : 202M    0
19-01 17:27:26|5484k    0 :1544k    0 : 224M    0
19-01 17:27:27|1668k    0 : 792k    0 : 227M    0
19-01 17:27:28|4116k    0 : 948k    0 : 224M    0
19-01 17:27:29|4092k    0 : 900k    0 : 212M    0
19-01 17:27:30|5204k    0 :1036k    0 : 217M    0
19-01 17:27:31|3960k    0 : 996k    0 : 234M    0
[...]
```

### read-balancing-sorted-7

#### Buffered I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=3620MiB/s (3796MB/s), 452MiB/s-452MiB/s (474MB/s-474MB/s), io=3182GiB (3416GB), run=900003-900012msec
```

##### dstat (seqread)

```
21-01 13:21:10|  11M    0 :  26M    0 : 498M    0
21-01 13:21:11|  13M    0 :  26M    0 : 501M    0
21-01 13:21:12|  12M    0 :  30M    0 : 496M    0
21-01 13:21:13|  10M    0 :  29M    0 : 501M    0
21-01 13:21:14|  12M    0 :  24M    0 : 496M    0
21-01 13:21:15|9180k    0 :  26M    0 : 505M    0
21-01 13:21:16|  11M    0 :  24M    0 : 477M    0
21-01 13:21:17|7204k    0 :  23M    0 : 502M    0
21-01 13:21:18|  12M    0 :  23M    0 : 493M    0
21-01 13:21:19|  11M    0 :  25M    0 : 465M    0
21-01 13:21:20|  16M    0 :  28M    0 : 513M    0
21-01 13:21:21|9276k    0 :  30M    0 : 492M    0
21-01 13:21:22|7228k    0 :  20M    0 : 487M    0
21-01 13:21:23|  10M    0 :  21M    0 : 483M    0
21-01 13:21:24|6264k    0 :  20M    0 : 494M    0
21-01 13:21:25|  13M    0 :  18M    0 : 506M    0
21-01 13:21:26|4428k    0 :  14M    0 : 500M    0
21-01 13:21:27|  15M    0 :  33M    0 : 478M    0
21-01 13:21:28|  10M    0 :  22M    0 : 499M    0
21-01 13:21:29|  14M    0 :  26M    0 : 477M    0
21-01 13:21:30|  12M    0 :  21M    0 : 503M    0
21-01 13:21:31|  22M    0 :  32M    0 : 494M    0
21-01 13:21:32|7844k    0 :  25M    0 : 481M    0 
```

Full log: https://paste.opensuse.org/5966640

### latency policy (in review)

Anand Jain's patch series https://patchwork.kernel.org/project/linux-btrfs/patch/64bb4905dc4b77e9fa22d8ba2635a36d15a33469.1610324448.git.anand.jain@oracle.com/

#### Buffered I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=3560MiB/s (3733MB/s), 445MiB/s-445MiB/s (467MB/s-467MB/s), io=3129GiB (3360GB), run=900003-900013msec
```

##### dstat (seqread)

```
----system---- --dsk/sdb-- --dsk/sdc-- --dsk/sdd--
     time     | read  writ: read  writ: read  writ
20-01 00:35:42|  33k    0 :  13k    0 :  22k    0 
20-01 00:35:43|   0     0 :   0     0 :   0     0 
20-01 00:35:44|   0     0 :   0     0 :  63M    0 
20-01 00:35:45|  32M    0 :   0     0 : 410M    0 
20-01 00:35:46|  31M    0 :   0     0 : 453M    0 
20-01 00:35:47|1636k    0 :   0     0 : 514M    0 
20-01 00:35:48|  15M    0 :   0     0 : 476M    0 
20-01 00:35:49|   0     0 :   0     0 : 517M    0 
20-01 00:35:50|   0     0 :   0     0 : 509M    0 
20-01 00:35:51|   0     0 :   0     0 : 515M    0 
20-01 00:35:52|   0     0 :   0     0 : 515M    0 
20-01 00:35:53|   0     0 :   0     0 : 516M    0 
20-01 00:35:54|   0     0 :   0     0 : 521M    0 
20-01 00:35:55|   0     0 :   0     0 : 517M    0 
20-01 00:35:56|   0     0 :   0     0 : 514M    0
[...]
20-01 00:37:22|   0     0 :   0     0 : 517M    0 
20-01 00:37:23|   0     0 :   0     0 : 507M    0 
20-01 00:37:24|   0     0 :   0     0 : 518M    0 
20-01 00:37:25|   0     0 :   0     0 :  22M    0 
20-01 00:37:26|   0     0 :   0     0 :   0     0 
20-01 00:37:27|   0     0 :   0     0 :   0     0 
20-01 00:37:28|   0     0 :   0     0 :   0     0 
20-01 00:37:29|   0     0 :   0     0 :   0     0 
20-01 00:37:30|   0     0 :   0     0 :   0     0 
20-01 00:37:31|   0     0 :   0     0 :   0     0 
20-01 00:37:32|   0     0 :   0     0 :   0     0 
20-01 00:37:33|   0     0 :   0     0 :   0     0 
20-01 00:37:34|   0     0 :   0     0 :   0     0 
20-01 00:37:35|   0     0 :   0     0 :   0     0 
20-01 00:37:36|   0     0 :   0     0 :   0     0 
20-01 00:37:37|   0     0 :   0     0 :   0     0 
20-01 00:37:38|   0     0 :   0     0 :   0     0 
20-01 00:37:39|   0     0 :   0     0 :   0     0 
20-01 00:37:40|   0     0 :   0     0 :   0     0 
20-01 00:37:41|   0     0 :   0     0 :   0     0 
20-01 00:37:42|   0     0 :   0     0 :   0     0 
20-01 00:37:43|   0     0 :   0     0 :   0     0 
20-01 00:37:44|   0     0 :   0     0 :   0     0 
20-01 00:37:45|   0     0 :   0     0 :   0     0 
20-01 00:37:46|   0     0 :   0     0 :  55M    0 
20-01 00:37:47|   0     0 :   0     0 : 516M    0 
20-01 00:37:48|   0     0 :   0     0 : 515M    0 
20-01 00:37:49|   0     0 :   0     0 : 516M    0 
20-01 00:37:50|   0     0 :   0     0 : 520M    0 
20-01 00:37:51|   0     0 :   0     0 : 520M    0 
20-01 00:37:52|   0     0 :   0     0 : 514M    0 
20-01 00:37:53|   0     0 :   0     0 : 515M    0
```

full log: https://susepaste.org/16928336

#### Direct I/O

##### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=520MiB/s (545MB/s), 64.9MiB/s-65.0MiB/s (68.1MB/s-68.2MB/s), io=457GiB (490GB), run=900001-900001msec
```

## zfs

For comparison, here are the same benchmarks done for zfs.

### Buffered I/O

#### fio (seqread)

```
Run status group 0 (all jobs):
   READ: bw=3613MiB/s (3789MB/s), 452MiB/s-452MiB/s (474MB/s-474MB/s), io=3176GiB (3410GB), run=900001-900001msec
```

#### dstat (seqread)

```
20-01 18:01:54|2048k  380k:2816k  380k: 298M  380k
20-01 18:01:55|2944k    0 :3584k    0 : 457M    0 
20-01 18:01:56|4096k    0 :4608k    0 : 461M    0 
20-01 18:01:57|4736k    0 :4352k    0 : 457M    0 
20-01 18:01:58|3200k    0 :3328k    0 : 466M    0 
20-01 18:01:59|3584k  384k:5632k  384k: 391M  384k
20-01 18:02:00|2688k    0 :4352k    0 : 461M    0 
20-01 18:02:01|4096k    0 :4608k    0 : 456M    0 
20-01 18:02:02|3072k    0 :3712k    0 : 462M    0 
20-01 18:02:03|4096k    0 :4608k    0 : 452M    0 
20-01 18:02:04|3328k  408k:4480k  408k: 394M  408k
20-01 18:02:05|4096k    0 :4608k    0 : 454M    0 
20-01 18:02:06|3200k    0 :3456k    0 : 460M    0 
20-01 18:02:07|3840k    0 :4864k    0 : 456M    0 
20-01 18:02:08|4096k    0 :4480k    0 : 452M    0 
20-01 18:02:09|3200k  372k:4352k  372k: 391M  372k
20-01 18:02:10|3328k    0 :3456k    0 : 462M    0 
20-01 18:02:11|4224k    0 :5120k    0 : 459M    0 
20-01 18:02:12|4096k    0 :4864k    0 : 458M    0 
20-01 18:02:13|3072k    0 :3456k    0 : 465M    0 
20-01 18:02:14|3200k  372k:4480k  372k: 428M  372k
20-01 18:02:15|4096k    0 :3840k    0 : 463M    0 
20-01 18:02:16|3200k    0 :4096k    0 : 462M    0 
20-01 18:02:17|4480k    0 :4864k    0 : 455M    0 
20-01 18:02:18|3584k    0 :3712k    0 : 465M    0 
20-01 18:02:19|2560k  348k:2560k  348k: 383M  348k
```

Full log: https://paste.opensuse.org/47187403