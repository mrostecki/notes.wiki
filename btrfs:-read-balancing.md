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

### misc-next

With the standard PID read policy.

### read-policy