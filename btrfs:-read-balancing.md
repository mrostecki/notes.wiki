# Read balancing

The idea is to introduce new read policy which would utilize mirrors better that the PID policy. We have many different ideas to test. This page contains those which I tried and worked the best.

Each implementation is stored in a different branch and benchmarked by:

* fio - https://gitlab.com/vadorovsky/playground/-/blob/master/fio/buffered/singlethread/seqread.fio
* dstat

Benchmarks are done on two raid1 arrays:

* raid1c3 consisting of 1 SATA SSD (`/dev/sdd`) and two HDDs (`/dev/sdb`, `/dev/sdc`)

```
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

* raid1 consisting of two HDDs

```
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
```

## Implementations

The common part of all the implementations is sorting devices in the BTRFS filesystem by the following criteria:

* non-rotational/rotational (nonrot first)
* queue depth
* optimal I/O size

### read-balancing-roundrobin

1. For each disk:
  * Check if it's non-rotational. If it's rotational, stop the step 1).
  * If number of inflight requests lower than queue depth, return the current disk and stop searching. If not found and divisor is greater than 1, decrease the divisor and repeat. If not found and divisor is 1, continue with the point 2).
2. For each disk:
  * Check if it's rotational.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching.
3. Otherwise, return the next mirror (the last used + 1 % number of mirrors).

### read-balancing-roundrobin-timeslice

* https://gitlab.com/vadorovsky/btrfs-devel/-/tree/read-balancing-roundrobin-timeslice
* https://github.com/mrostecki/btrfs-devel/tree/read-balancing-roundrobin-timeslice

Same as `read-balancing-roundrobin`, but the selected mirror is used for the given slice of time, to avoid too frequent switches. By default, the timeslice is 100ms.

#### SSD + 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=474MiB/s (497MB/s), 474MiB/s-474MiB/s (497MB/s-497MB/s), io=50.0GiB (53.7GB), run=107934-107934msec
```

##### dstat

```
hal9k:~ # dstat -tdD sdb,sdc,sdd
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ
25-01 23:24:34|   0     0 :   0     0 : 490M    0 
25-01 23:24:35| 448k    0 :  16k    0 : 361M    0 
25-01 23:24:36|   0     0 :   0     0 : 511M    0 
25-01 23:24:37|   0     0 :   0     0 : 512M    0 
25-01 23:24:38|   0     0 :   0     0 : 520M    0 
25-01 23:24:39|   0     0 :   0     0 : 516M    0 
25-01 23:24:40|   0     0 :   0     0 : 502M    0 
25-01 23:24:41|   0     0 :   0     0 : 509M    0 
25-01 23:24:42|   0     0 :   0     0 : 512M    0 
25-01 23:24:43| 448k    0 :   0     0 : 500M    0 
25-01 23:24:44|   0     0 :  16k    0 : 385M    0 
25-01 23:24:45| 103M    0 : 128k    0 : 272M    0 
25-01 23:24:46| 212M    0 : 256k    0 :  35M    0 
25-01 23:24:47|1856k    0 :   0     0 : 515M    0 
25-01 23:24:48|   0     0 :   0     0 : 516M    0 
25-01 23:24:49|   0     0 :   0     0 : 517M    0 
25-01 23:24:50|   0     0 :   0     0 : 523M    0 
25-01 23:24:51|   0     0 :   0     0 : 516M    0 
25-01 23:24:52|   0     0 :   0     0 : 516M    0 
25-01 23:24:53|   0     0 :   0     0 : 519M    0 
25-01 23:24:54|4928k    0 :  16k    0 : 359M    0 
25-01 23:24:55|   0     0 :   0     0 : 511M    0 
25-01 23:24:56|   0     0 :   0     0 : 522M    0 
25-01 23:24:57|   0     0 :   0     0 : 521M    0 
25-01 23:24:58| 832k    0 :   0     0 : 482M    0 
25-01 23:24:59|   0     0 :  16k    0 : 401M    0 
25-01 23:25:00|   0     0 :   0     0 : 507M    0 
25-01 23:25:01|   0     0 :   0     0 : 519M    0 
25-01 23:25:02|  10M    0 :  32k    0 : 347M    0 
25-01 23:25:03| 115M    0 :  96k    0 : 257M    0 
25-01 23:25:04|  43M 1260k: 352k 1260k: 347M 1256k
25-01 23:25:05|  72M    0 :  80k    0 : 355M    0 
25-01 23:25:06|   0     0 :   0     0 : 520M    0 
25-01 23:25:07|   0     0 :   0     0 : 505M    0 
25-01 23:25:08|   0     0 :   0     0 : 500M    0 
25-01 23:25:09|   0     0 :   0     0 : 504M    0 
25-01 23:25:10|2432k    0 :  16k    0 : 355M    0 
25-01 23:25:11|   0     0 :   0     0 : 494M    0 
25-01 23:25:12|   0     0 :   0     0 : 513M    0 
25-01 23:25:13|   0     0 :   0     0 : 491M    0 
25-01 23:25:14|  11M    0 :  16k    0 : 367M    0 
25-01 23:25:15|   0     0 :   0     0 : 523M    0 
25-01 23:25:16|   0     0 :   0     0 : 511M    0 
25-01 23:25:17|   0     0 :   0     0 : 521M    0 
25-01 23:25:18|   0     0 :   0     0 : 519M    0 
25-01 23:25:19|   0     0 :   0     0 : 518M    0 
25-01 23:25:20|   0     0 :   0     0 : 514M    0 
25-01 23:25:21|   0     0 :   0     0 : 511M    0 
25-01 23:25:22|   0     0 :   0     0 : 507M    0 
25-01 23:25:23|   0     0 :   0     0 : 518M    0 
25-01 23:25:24| 128k    0 :   0     0 : 479M    0 
25-01 23:25:25|   0     0 :  16k    0 : 391M    0 
25-01 23:25:26|   0     0 :   0     0 : 514M    0 
25-01 23:25:27|   0     0 :   0     0 : 523M    0 
25-01 23:25:28|   0     0 :   0     0 : 516M    0 
25-01 23:25:29|   0     0 :   0     0 : 516M    0 
25-01 23:25:30|   0     0 :   0     0 : 522M    0 
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ
25-01 23:25:31|   0     0 :   0     0 : 514M    0 
25-01 23:25:32|   0     0 :   0     0 : 518M    0 
25-01 23:25:33| 704k    0 :   0     0 : 375M    0 
25-01 23:25:34|   0     0 :  16k    0 : 494M    0 
25-01 23:25:35|  56M    0 :  64k    0 : 398M    0 
25-01 23:25:36|2752k    0 :  16k    0 : 521M    0 
25-01 23:25:37|5440k    0 :   0     0 : 511M    0 
25-01 23:25:38|  56M    0 :  80k    0 : 408M    0 
25-01 23:25:39|   0     0 :   0     0 : 520M    0 
25-01 23:25:40|   0     0 :   0     0 : 507M    0 
25-01 23:25:41| 576k    0 :   0     0 : 469M    0 
25-01 23:25:42|  53M    0 : 128k    0 : 296M    0 
25-01 23:25:43|  19M    0 :   0     0 : 468M    0 
25-01 23:25:44|  96M    0 : 144k    0 : 306M    0 
25-01 23:25:45|   0     0 :   0     0 : 518M    0 
25-01 23:25:46|   0     0 :   0     0 : 511M    0 
25-01 23:25:47|  10M    0 :   0     0 : 479M    0 
25-01 23:25:48|   0     0 :  16k    0 : 393M    0 
25-01 23:25:49|   0     0 :   0     0 : 515M    0 
25-01 23:25:50|   0     0 :   0     0 : 517M    0 
25-01 23:25:51|   0     0 :  16k    0 : 363M    0 
25-01 23:25:52|  88M    0 : 112k    0 : 322M    0 
25-01 23:25:53|   0     0 :   0     0 : 510M    0 
25-01 23:25:54|   0     0 :   0     0 : 511M    0 
25-01 23:25:55|2304k    0 :  16k    0 : 362M    0 
25-01 23:25:56|   0     0 :   0     0 : 516M    0 
25-01 23:25:57|   0     0 :   0     0 : 521M    0 
25-01 23:25:58|2496k    0 :  16k    0 : 309M    0 
25-01 23:25:59|   0     0 :   0     0 : 521M    0 
25-01 23:26:00|   0     0 :   0     0 : 519M    0 
25-01 23:26:01|   0     0 :   0     0 : 515M    0 
25-01 23:26:02|   0     0 :   0     0 : 505M    0 
25-01 23:26:03|   0     0 :   0     0 : 521M    0 
25-01 23:26:04|   0     0 :   0     0 : 520M    0 
25-01 23:26:05|2304k    0 :  16k    0 : 360M    0 
25-01 23:26:06|  80M    0 :  96k    0 : 342M    0 
25-01 23:26:07|   0     0 :   0     0 : 515M    0 
25-01 23:26:08|   0     0 :   0     0 : 512M    0 
25-01 23:26:09|5632k    0 :  16k    0 : 364M    0 
25-01 23:26:10|   0     0 :   0     0 : 515M    0 
25-01 23:26:11| 173M    0 : 208k    0 : 113M    0 
25-01 23:26:12|  67M    0 :  64k    0 : 373M    0 
25-01 23:26:13|   0     0 :   0     0 : 516M    0 
25-01 23:26:14|   0     0 :   0     0 : 518M    0 
25-01 23:26:15|8192k    0 :  16k    0 : 509M    0 
25-01 23:26:16|  64M    0 :  64k    0 : 383M    0 
25-01 23:26:17|   0     0 :   0     0 : 510M    0 
25-01 23:26:18|   0     0 :   0     0 : 510M    0 
25-01 23:26:19|3712k    0 :  16k    0 : 363M    0 
25-01 23:26:20|   0     0 :   0     0 : 501M    0 
25-01 23:26:21|   0     0 :   0     0 : 500M
```

### read-balanding-load

### read-balancing-load-timeslice
