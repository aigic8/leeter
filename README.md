# Leet Code

## Binary Search

- for the condition, you should always use `l <= r`
- for changing the `m`, usually think about if l and r would be the answer if
  they are not a direct match, if not, then do `l = m+1` or `r = m-1`
- a good way testing is manually writing a list of different cases and going
  through them by hand
- watch for m becoming `-1`, it can happen when using floor on a negative number
  (`-1 // 2` in python and `Math.floor` in js)
- if the question is asking for a last item smaller than a certain threshold we
  use the following case for checking:
  - `if (items[m] < threshold && (m+1 === items.length || items[m+1] >= threshold)`
  - the conditions might change a bit but the the usual for happy case is
    usually very similar

### Interesting Questions

- [Array Snapshots](https://leetcode.com/problems/snapshot-array/submissions/2028551455/?envType=study-plan-v2&envId=binary-search)
