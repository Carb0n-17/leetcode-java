# Approach: One-pass Hash Table

## Algorithm

While we are iterating and inserting elements into the hash table, we also look back to check if current element's complement already exists in the hash table. If it exists, we have found a solution and return the indices immediately.

## Implementation

```java []
class Solution {

    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int c = target - nums[i];
            if (map.containsKey(c)) {
                return new int[]{map.get(c), i};
            }
            map.put(nums[i], i);
        }
        return new int[]{};
    }
}
```

## Complexity

- Time complexity: $$O(n)$$.

    We traverse the list containing $$n$$ elements only onece. Each lookup in the table costs only $$O(1)$$ time.

- Space complexity: $$O(n)$$.

    The extra space required depends on the number of items stored in the hash table, which stores at most $$n$$ elements.
