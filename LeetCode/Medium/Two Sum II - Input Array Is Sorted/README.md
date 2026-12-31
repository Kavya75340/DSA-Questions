# Two Sum II - Input Array Is Sorted

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | java |
| **Solved On** | December 31, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| **Runtime** | 2 ms |
| **Memory** | 48.1 MB |

## Approach

Two Pointer moves opposite direction

## Problem Description

<p>You are given a <strong>1-indexed</strong> array of integers <code>numbers</code> that is already <strong>sorted in non-decreasing order</strong>.</p>

<p>Find <strong>two</strong> numbers such that they add up to a specific <code>target</code> number. Let these two numbers be <code>numbers[index<sub>1</sub>]</code> and <code>numbers[index<sub>2</sub>]</code> where <code>1 &lt;= index<sub>1</sub> &lt; index<sub>2</sub> &lt;= numbers.length</code>.</p>

<p>Return the indices of the two numbers <code>index<sub>1</sub></code> and <code>index<sub>2</sub></code> as an integer array <code>[index<sub>1</sub>, index<sub>2</sub>]</code> of length 2.</p>

<p>The tests are generated such that there is <strong>exactly one solution</strong>. You <strong>may not</strong> use the same element twice.</p>

<p>Your solution must use only constant extra space.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> numbers = [<u>2</u>,<u>7</u>,11,15], target = 9
<strong>Output:</strong> [1,2]
<strong>Explanation:</strong> The sum of 2 and 7 is 9. Therefore, index<sub>1</sub> = 1, index<sub>2</sub> = 2. We return [1, 2].
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre><strong>Input:</strong> numbers = [<u>2</u>,3,<u>4</u>], target = 6
<strong>Output:</strong> [1,3]
<strong>Explanation:</strong> The sum of 2 and 4 is 6. Therefore index<sub>1</sub> = 1, index<sub>2</sub> = 3. We return [1, 3].
</pre>

<p><strong class="example">Example 3:</strong></p>

<pre><strong>Input:</strong> numbers = [<u>-1</u>,<u>0</u>], target = -1
<strong>Output:</strong> [1,2]
<strong>Explanation:</strong> The sum of -1 and 0 is -1. Therefore index<sub>1</sub> = 1, index<sub>2</sub> = 2. We return [1, 2].
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>2 &lt;= numbers.length &lt;= 3 * 10<sup>4</sup></code></li>
	<li><code>-1000 &lt;= numbers[i] &lt;= 1000</code></li>
	<li><code>numbers</code> is sorted in <strong>non-decreasing order</strong>.</li>
	<li><code>-1000 &lt;= target &lt;= 1000</code></li>
	<li>The tests are generated such that there is <strong>exactly one solution</strong>.</li>
</ul>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: Two Pointers | Visual Explanation JAVA
**Author**: [@ciote](https://leetcode.com/ciote/)
**Upvotes**: 441 👍
**Link**: [View Original Post](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/solutions/2128501/)

---

### Logic:
The approach to this question differs to that of the classic Two Sum problem in that we have some direction with how we want to search for our target.

Since the array is sorted, we can make some general observations:
* Smaller sums would come from the left half of the array
* Larger sums would come from the right half of the array

Therefore, using two pointers starting at the end points of the array, we can choose to increase or decrease our current sum however we like. Pay attention to the example below:

![image](https://assets.leetcode.com/users/images/d0fa6c55-4e51-4c81-9fca-9a98df8fe949_1654734113.3015687.jpeg)

The basic idea is that:
> If our current sum is too small, move closer to the right.
> If our current sum is too large, move closer to the left.

That\'s really all there is to it! Since the array is sorted and we\'re guarranteed that there exists an answer, we have everything we need to start coding :)
___
### How would I come up with this during an interview?
In an interview, whenever you\'re given a question where the input array is sorted, here are some super useful things to consider:
* Binary Search
* Two (or three) pointers
* A sliding window 
* Traversing from the right

Make sure to write down a couple examples and try experimenting with these approaches. Even understanding that these approaches may aid in finding an answer with a sorted array, you\'re showing your interviewer that you have a good understanding of the array datastructure. Be mindful of negative values and duplicates as you\'re experimenting! 

___
### Code:
If you have any questions, suggestions or improvements, feel free to let me know. Thanks for reading!
```java
public int[] twoSum(int[] nums, int target) {
	int l = 0, r = nums.length - 1;
	
	while (nums[l] + nums[r] != target) {
		if (nums[l] + nums[r] < target) l++;
		else r--;
	}

	return new int[] {l+1, r+1};
}
```
**Time Complexity:** `O(n)` 
**Space Complexity:** `O(1)`

</details>
