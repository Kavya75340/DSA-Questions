# Minimum Size Subarray Sum

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | December 30, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| **Runtime** | 1 ms |
| **Memory** | 69.1 MB |

## Approach

Variable Window Shrink and growing the window 

##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: Accepted clean Java O(n) solution (two pointers)
**Author**: [@jeantimex](https://leetcode.com/jeantimex/)
**Upvotes**: 685 👍
**Link**: [View Original Post](https://leetcode.com/problems/minimum-size-subarray-sum/solutions/59078/)

---

    public int minSubArrayLen(int s, int[] a) {
      if (a == null || a.length == 0)
        return 0;
      
      int i = 0, j = 0, sum = 0, min = Integer.MAX_VALUE;
      
      while (j < a.length) {
        sum += a[j++];
        
        while (sum >= s) {
          min = Math.min(min, j - i);
          sum -= a[i++];
        }
      }
      
      return min == Integer.MAX_VALUE ? 0 : min;
    }

</details>
