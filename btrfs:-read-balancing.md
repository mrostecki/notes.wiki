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

## Benchmarks

The following benchmarks are done on a raid1c3 array consisting of:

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

### misc-next

With the standard PID read policy.

**1 job**

**8 jobs**

fio seqread

```
Run status group 0 (all jobs):
   READ: bw=540MiB/s (566MB/s), 48.4MiB/s-107MiB/s (50.8MB/s-112MB/s), io=475GiB (510GB), run=900001-900022msec

Run status group 0 (all jobs):
   READ: bw=458MiB/s (480MB/s), 28.7MiB/s-109MiB/s (30.1MB/s-114MB/s), io=403GiB (432GB), run=900001-900019msec

Run status group 0 (all jobs):
   READ: bw=481MiB/s (505MB/s), 35.5MiB/s-101MiB/s (37.2MB/s-106MB/s), io=423GiB (454GB), run=900001-900023msec
```

dstat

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
```

### read-balancing-sorted-6

**8 jobs**

fio seqread

```
Run status group 0 (all jobs):
   READ: bw=213MiB/s (224MB/s), 15.0MiB/s-37.0MiB/s (16.7MB/s-38.8MB/s), io=187GiB (201GB), run=900001-900031msec

Run status group 0 (all jobs):
   READ: bw=215MiB/s (225MB/s), 20.7MiB/s-32.7MiB/s (21.7MB/s-34.3MB/s), io=189GiB (203GB), run=900001-900106msec

Run status group 0 (all jobs):
   READ: bw=212MiB/s (223MB/s), 24.8MiB/s-27.9MiB/s (26.0MB/s-29.2MB/s), io=187GiB (200GB), run=900001-900063msec
```

dstat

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
19-01 17:27:32|  12M    0 :1092k    0 : 224M    0
19-01 17:27:33|  10M    0 :1612k    0 : 221M    0
19-01 17:27:34|3392k    0 : 964k    0 : 224M    0
19-01 17:27:35|9360k    0 :1184k    0 : 231M    0
19-01 17:27:36|8360k    0 :1748k    0 : 215M    0
19-01 17:27:37|  13M    0 :1720k    0 : 240M    0
19-01 17:27:38|5536k    0 :1332k    0 : 218M    0
19-01 17:27:39|4756k    0 :1688k    0 : 211M    0
19-01 17:27:40|9416k    0 :1804k    0 : 204M    0
19-01 17:27:41|6704k    0 :1604k    0 : 217M    0
19-01 17:27:42|  12M    0 :1348k    0 : 223M    0
19-01 17:27:43|3916k    0 :1160k    0 : 210M    0
19-01 17:27:44|5180k    0 :2180k    0 : 195M    0
```