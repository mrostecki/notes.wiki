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

## The current performance

The current `misc-next` branch has the following benchmark results.

### SSD + 2 HDDs

#### fio

```
Run status group 0 (all jobs):
   READ: bw=221MiB/s (232MB/s), 221MiB/s-221MiB/s (232MB/s-232MB/s), io=50.0GiB (53.7GB), run=231853-231853msec
```

#### dstat

```
# dstat -tdD sdb,sdc,sdd
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ
26-01 10:19:58|   0     0 :   0     0 : 257M    0 
26-01 10:19:59|   0     0 :   0     0 : 512M    0 
26-01 10:20:00| 218M    0 :   0     0 : 256k    0 
26-01 10:20:01| 217M    0 :   0     0 : 240k    0 
26-01 10:20:02| 221M    0 :   0     0 : 256k    0 
26-01 10:20:03| 221M    0 :   0     0 : 256k    0 
26-01 10:20:04| 220M    0 :   0     0 : 256k    0 
26-01 10:20:05| 218M    0 :   0     0 : 272k    0 
26-01 10:20:06| 221M    0 :   0     0 : 256k    0 
```

It usually sticks to one disk at time (and the choice of the disk is random).

Full log: https://paste.opensuse.org/34260809

### 2 HHDs

#### fio

```
Run status group 0 (all jobs):
   READ: bw=105MiB/s (110MB/s), 105MiB/s-105MiB/s (110MB/s-110MB/s), io=50.0GiB (53.7GB), run=489739-489739msec
```

#### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 10:41:04|   0     0 :  15M    0
26-01 10:41:05|   0     0 : 101M    0
26-01 10:41:06|   0     0 :  99M    0
26-01 10:41:07|   0     0 : 105M    0
26-01 10:41:08|   0     0 : 108M    0
26-01 10:41:09|   0     0 : 104M    0
26-01 10:41:10|   0     0 : 108M    0
26-01 10:41:11|   0     0 : 106M    0
26-01 10:41:12|   0  4076k:  86M 4076k
26-01 10:41:13|   0     0 : 110M    0 
[...]
```

It usually sticks to one disk at time (and the choice of the disk is random).

Full log: https://paste.opensuse.org/95696765

## Implementations

The common part of all the implementations is sorting devices in the BTRFS filesystem by the following criteria:

* non-rotational/rotational (nonrot first)
* queue depth
* optimal I/O size

### read-balancing-roundrobin

* https://gitlab.com/vadorovsky/btrfs-devel/-/tree/read-balancing-roundrobin
* https://github.com/mrostecki/btrfs-devel/tree/read-balancing-roundrobin

1. For each disk:
  * Check if it's non-rotational. If it's rotational, stop the step 1).
  * If number of inflight requests lower than queue depth, return the current disk and stop searching. If not found and divisor is greater than 1, decrease the divisor and repeat. If not found and divisor is 1, continue with the point 2).
2. For each disk:
  * Check if it's rotational.
  * If number of inflight requests lower than queue depth, return the current disk and stop searching.
3. Otherwise, return the next mirror (the last used + 1 % number of mirrors).

#### SSD + 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=179MiB/s (188MB/s), 179MiB/s-179MiB/s (188MB/s-188MB/s), io=50.0GiB (53.7GB), run=285538-285538msec
```

##### dstat

```
# dstat -tdD sdb,sdc,sdd
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ
26-01 01:00:29|2048k    0 :1024k    0 :6432k    0 
26-01 01:00:30|  63M    0 :  36M    0 :  73M    0 
26-01 01:00:31|  63M    0 :  36M    0 :  86M    0 
26-01 01:00:32|  66M    0 :  34M    0 :  75M    0 
26-01 01:00:33|  64M    0 :  34M    0 :  75M    0 
26-01 01:00:34|  70M    0 :  37M    0 :  79M    0 
26-01 01:00:35|  77M    0 :  39M    0 :  85M    0 
26-01 01:00:36|  66M    0 :  38M    0 :  82M    0 
26-01 01:00:37|  58M    0 :  38M    0 :  87M    0 
26-01 01:00:38|  65M    0 :  39M    0 :  89M    0 
26-01 01:00:39|  57M    0 :  37M    0 :  76M    0 
26-01 01:00:40|  60M    0 :  40M    0 :  85M    0 
```

It's not utilizing the SSD properly. It seems like it's caused by too frequent switch of devices.

Full log: https://paste.opensuse.org/98022599

#### 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=128MiB/s (134MB/s), 128MiB/s-128MiB/s (134MB/s-134MB/s), io=50.0GiB (53.7GB), run=401069-401069msec
```

##### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 11:07:32|  57M    0 :  32M    0 
26-01 11:07:33|  77M    0 :  40M    0 
26-01 11:07:34|  94M    0 :  41M    0 
26-01 11:07:35|  85M    0 :  40M    0 
26-01 11:07:36|  86M    0 :  41M    0 
26-01 11:07:37|  83M    0 :  41M    0 
26-01 11:07:38|  78M    0 :  41M    0 
26-01 11:07:39|  87M    0 :  39M    0 
26-01 11:07:40|  98M    0 :  43M    0 
26-01 11:07:41| 101M    0 :  44M    0 
26-01 11:07:42|  93M    0 :  42M    0 
26-01 11:07:43|  91M    0 :  41M    0 
[...]
```

Full log: https://paste.opensuse.org/98808561

### read-balancing-roundrobin-timeslice

* https://gitlab.com/vadorovsky/btrfs-devel/-/tree/read-balancing-roundrobin-timeslice
* https://github.com/mrostecki/btrfs-devel/tree/read-balancing-roundrobin-timeslice

Same as `read-balancing-roundrobin`, but the selected mirror is used for the given slice of time, to avoid too frequent switches. By default, the timeslice is 100ms. It can be configured in `/sys/fs/btrfs/[fsid]/read_policies/roundrobin/duration`.

#### SSD + 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=474MiB/s (497MB/s), 474MiB/s-474MiB/s (497MB/s-497MB/s), io=50.0GiB (53.7GB), run=107934-107934msec
```

##### dstat

```
# dstat -tdD sdb,sdc,sdd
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
[...]
```

It sticks to the SSD disk the whole time.

Full log: https://paste.opensuse.org/27919783

#### 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=110MiB/s (115MB/s), 110MiB/s-110MiB/s (115MB/s-115MB/s), io=50.0GiB (53.7GB), run=466908-466908msec
```

##### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 12:17:31|   0     0 :  16k    0 
26-01 12:17:32|   0     0 :  95M    0 
26-01 12:17:33|6288k    0 :  93M    0 
26-01 12:17:34|   0     0 :  93M    0 
26-01 12:17:35|  24M    0 :  98M    0 
26-01 12:17:36|8208k    0 :  91M    0 
26-01 12:17:37|   0     0 :  98M    0 
26-01 12:17:38|8208k    0 :  92M    0 
26-01 12:17:39|  25M    0 :  89M    0 
26-01 12:17:40|8208k    0 :  97M    0 
26-01 12:17:41|  16M    0 :  96M    0 
26-01 12:17:42|  25M    0 :  95M    0 
26-01 12:17:43|  33M    0 :  93M    0 
26-01 12:17:44|  83M    0 :  68M    0 
26-01 12:17:45|  44M    0 :  91M    0 
26-01 12:17:46|   0     0 :  92M    0 
```

It sticks mostly to the faster HDD. What's worrying me there is that it does not utilize the first HDD properly.

Full log: https://paste.opensuse.org/28136912

### read-balancing-load

* https://gitlab.com/vadorovsky/btrfs-devel/-/tree/read-balancing-load
* https://github.com/mrostecki/btrfs-devel/tree/read-balancing-load

This implementation iterates over all mirrors and picks the one which has the lowest number of inflight I/O requests.

#### SSD + 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=149MiB/s (156MB/s), 149MiB/s-149MiB/s (156MB/s-156MB/s), io=50.0GiB (53.7GB), run=344034-344034mse
```

##### dstat

```
# dstat -tdD sdb,sdc,sdd
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ
26-01 00:42:03|  11M    0 :2352k    0 :9725B    0 
26-01 00:42:04|   0     0 :   0     0 :   0     0 
26-01 00:42:05|   0     0 :   0     0 :   0     0 
26-01 00:42:06|  18M    0 :8896k    0 :  24M    0 
26-01 00:42:07|  51M    0 :  28M    0 :  66M    0 
26-01 00:42:08|  49M    0 :  29M    0 :  69M    0 
26-01 00:42:09|  59M    0 :  30M    0 :  71M    0 
26-01 00:42:10|  59M    0 :  30M    0 :  69M    0 
26-01 00:42:11|  58M    0 :  30M    0 :  71M    0 
26-01 00:42:12|  51M    0 :  29M    0 :  64M    0 
26-01 00:42:13|  56M    0 :  30M    0 :  62M    0 
26-01 00:42:14|  56M    0 :  30M    0 :  68M    0 
26-01 00:42:15|  52M    0 :  29M    0 :  69M    0 
[...]
```

It's not utilizing the SSD properly. It seems like it's caused by too frequent switch of devices.

Full log: https://paste.opensuse.org/43524575

#### 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=142MiB/s (149MB/s), 142MiB/s-142MiB/s (149MB/s-149MB/s), io=50.0GiB (53.7GB), run=361521-361521msec
```

#### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 13:03:16|  73M    0 :  31M    0 
26-01 13:03:17|  97M    0 :  41M    0 
26-01 13:03:18|  96M    0 :  43M    0 
26-01 13:03:19| 106M    0 :  43M    0 
26-01 13:03:20| 104M    0 :  43M    0 
26-01 13:03:21|  85M    0 :  41M    0 
26-01 13:03:22| 102M    0 :  43M    0 
26-01 13:03:23| 116M    0 :  47M    0 
26-01 13:03:24| 109M    0 :  46M    0 
26-01 13:03:25| 104M    0 :  44M    0 
[...]
```

Seems to fully utilize the first disk and spread some load to the second one.

Full log: https://paste.opensuse.org/34835601

### read-balancing-load-timeslice

* https://gitlab.com/vadorovsky/btrfs-devel/-/tree/read-balancing-load-timeslice
* https://github.com/mrostecki/btrfs-devel/tree/read-balancing-load-timeslice

Same as `read-balancing-load`, but the selected mirror is used for the given slice of time, to avoid too frequent switches. By default, the timeslice is 100ms. It can be configured in `/sys/fs/btrfs/[fsid]/read_policies/load/duration`.

#### SSD + 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=473MiB/s (496MB/s), 473MiB/s-473MiB/s (496MB/s-496MB/s), io=50.0GiB (53.7GB), run=108195-108195msec
```

##### dstat

```
# dstat -tdD sdb,sdc,sdd
----system---- --dsk/sdb-----dsk/sdc-----dsk/sdd--
     time     | read  writ: read  writ: read  writ 
26-01 00:23:10|   0     0 :   0     0 :  47M    0 
26-01 00:23:11|   0     0 :  16M    0 : 400M    0 
26-01 00:23:12|3840k    0 :  17M    0 : 288M    0 
26-01 00:23:13|  73M    0 : 112k    0 : 376M    0 
26-01 00:23:14|  75M    0 :  80k    0 : 365M    0 
26-01 00:23:15|  32M    0 :  32k    0 : 450M    0 
26-01 00:23:16|  64M    0 :  80k    0 : 384M    0 
26-01 00:23:17|  96M    0 : 112k    0 : 324M    0 
26-01 00:23:18|  32M    0 :  48k    0 : 436M    0 
26-01 00:23:19|  50M    0 :  64k    0 : 422M    0 
[...]
26-01 00:23:55|  87M    0 :  96k    0 : 356M    0 
26-01 00:23:56|   0     0 :   0     0 : 517M    0 
26-01 00:23:57|   0     0 :   0     0 : 514M    0 
26-01 00:23:58|  81M    0 : 128k    0 : 356M    0 
```

Reads mostly from the SSD, but spreads a bit of the load to HDDs as well.

Full log: https://paste.opensuse.org/69605941

#### 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=114MiB/s (119MB/s), 114MiB/s-114MiB/s (119MB/s-119MB/s), io=50.0GiB (53.7GB), run=449619-449619msec
```

##### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 13:25:31|  25M    0 :2912k    0
26-01 13:25:32|  27M    0 :  88M    0
26-01 13:25:33|  24M    0 :  88M    0
26-01 13:25:34|  48M    0 :  93M    0
26-01 13:25:35|   0     0 :  93M    0
26-01 13:25:36|  56M    0 :  86M    0
26-01 13:25:37|  25M    0 :  91M    0
26-01 13:25:38|  64M    0 :  79M    0
26-01 13:25:39|  24M    0 :  95M    0
26-01 13:25:40|   0     0 :  96M    0 
[...]
```

Seems to mostly utilize the second disk (not fully though) and spread some load to the first one.

Full log: https://paste.opensuse.org/6892157

### Anand Jain's latency policy

#### 2 HDDs

##### fio

```
Run status group 0 (all jobs):
   READ: bw=217MiB/s (227MB/s), 217MiB/s-217MiB/s (227MB/s-227MB/s), io=50.0GiB (53.7GB), run=236351-236351msec
```

##### dstat

```
# dstat -tdD sdb,sdc
----system---- --dsk/sdb-----dsk/sdc--
     time     | read  writ: read  writ
26-01 14:38:53| 560k    0 :6007B    0 
26-01 14:38:54|   0     0 :   0     0 
26-01 14:38:55|   0     0 :   0     0 
26-01 14:38:56|   0     0 :   0     0 
26-01 14:38:57|   0     0 :   0     0 
26-01 14:38:58| 153M    0 :   0     0 
26-01 14:38:59| 174M    0 :  22M    0 
26-01 14:39:00| 187M    0 :  18M    0 
26-01 14:39:01| 173M    0 :  13M    0 
26-01 14:39:02| 221M    0 :   0     0 
26-01 14:39:03| 221M    0 :   0     0 
26-01 14:39:04| 218M    0 :   0     0 
26-01 14:39:05| 217M    0 :   0     0 
26-01 14:39:06| 216M    0 :   0     0 
26-01 14:39:07| 138M    0 :9040k    0 
26-01 14:39:08| 217M    0 :   0     0 
```

Sticks to only one HDD, but utilizes it fully.