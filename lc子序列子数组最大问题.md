## 153. 寻找旋转排序数组中的最小值
```java
class Solution {
    public int findMin(int[] nums) {
        int l = 0;
        int r = nums.length - 1;

        // 不可 l = r, 因为此时只有一个元素，就是结果，应该返回而不是还进入循环
        while (l < r) {
            int m = l + (r - l) / 2;
            // 中间值大于最右边值（前半部分有序），逻辑最好写，否则需要很多判断
            if (nums[m] > nums[r]) {
                l = m + 1;  // nums[m] > nums[r]， 所以 m 不可能是全局最小（至少比 nums[r] 大）
            } else {
                r = m;      // m 可能最小
            }
        }

        return nums[l];
    }
}
```

## 300. 最长递增子序列
* 动态规划
  ```java
    class Solution {
        public int lengthOfLIS(int[] nums) {
            int dp[] = new int[nums.length];
            Arrays.fill(dp, 1);
            int res = 1;
    
            for (int r = 1; r < nums.length; ++r) {
                for (int l = 0; l < r; ++l) {
                    if (nums[l] < nums[r]) {
                        // 递推公式在这里只能说明找到一个大于nums[l]的数nums[r]
                        // 故在 dp[l] 基础上 + 1 （而不是 dp[r - 1] + 1）
                        // 只有在问题强依赖长度时才会出现，比如：
                        //      最大子数组和（连续）
                        //      回文子串（连续）
                        //      完全平方数（数值连续）
                        // 它们的共同特点是：状态只和长度 / 连续区间有关，而不是和具体元素有关。
    
                        dp[r] = Math.max(dp[r], dp[l] + 1);
                    }
                }
                res = Math.max(res, dp[r]);
            }
    
            return res;
        }
    }
  ```
* 贪心 + 二分搜索
  ```java
  class Solution {
    public int lengthOfLIS(int[] nums) {
        // 维护一个 tails 数组，tails[i] 表示长度为 i+1 的递
        // 增子序列的最小末尾值;
        // 对于每个数字，使用二分查找确定它在 tails 数组中的位置
        // 如果数字大于所有 tails 中的值，则扩展最长子序列
        // 否则替换第一个比它大的元素，保持 tails 数组的性质
        int[] tails = new int[nums.length];
        int size = 0;
        
        for (int num : nums) {
            int left = 0, right = size;
            // 二分查找插入位置
            while (left < right) {
                int mid = left + (right - left) / 2;
                if (tails[mid] < num) {
                    left = mid + 1;
                } else {
                    right = mid;
                }
            }
            
            tails[left] = num;
            if (left == size) size++;
        }
        
        return size;
    }
  }
  ```

## 128. 最长连续序列
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> s = new HashSet<>();
        int res = 0;

        for (int n: nums) {
            s.add(n);
        }

        // 注意： 遍历 set 能跳过重复元素，性能更好
        for (int n: s) {
            // n 左邻在set中，不是起始序列开头，则跳过
            if (s.contains(n - 1)) {
                continue;
            }

            // 只看以 n 开头的序列
            int curLen = 1;
            int cur    = n;
            while (s.contains(cur + 1)) {
                curLen++;
                cur++;
            }

            res = Math.max(res, curLen);
        }

        return res;
    }
}
```
## 3. 无重复字符的最长子串
```java
class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> map = new HashMap<>(); 
        int res = 0;
        int l = 0; // 窗口左边界

        for (int r = 0; r < s.length(); r++) {
            char c = s.charAt(r);
            if (map.containsKey(c)) {
                // 关键优化：直接跳到重复字符的下一个位置，避免逐字符移动
                l = Math.max(l, map.get(c) + 1);
            }
            map.put(c, r); // 更新字符的最新位置
            res = Math.max(res, r - l + 1); // 更新最大长度
        }
        return res;
    }
}
```

## 1143. 最长公共子序列
> 注意和 lc#72 编辑距离很像，除了递推公式
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int c = text1.length();
        int r = text2.length();

        // 默认跟空串的公共子串长度是 0，来递推下一个，不需要像编辑距离那样两个 for 初始化 dp
        int dp[][] = new int[r + 1][c + 1];

        for (int i = 0; i < r; ++i) {
            for (int j = 0; j < c; ++j) {
                 // text1 对应的 c 是列，故使用 j 下标
                if (text1.charAt(j) == text2.charAt(i)) {
                    dp[i + 1][j + 1] = dp[i][j] + 1;
                } else {
                    dp[i + 1][j + 1] = Math.max(dp[i][j + 1], dp[i + 1][j]);
                }
            }
        }

        return dp[r][c];
    }
}
```

## 5. 最长回文子串
```java
class Solution {
    public String longestPalindrome(String s) {
        int len = s.length();
        boolean[][] dp = new boolean[len][len];
        int res   = 0;
        int left  = 0;
        int right = 0;

        // 左向前跑、右向后跑 
        for (int l = len - 1; l >= 0; --l) {
            for (int r = l; r < len; ++r) {
                // 递推公式：获取左右两边同时向中心缩小1，对应dp的值
                // 长度 3 时，内部只有 1 个字符，不需要看 dp[l+1][r-1]（因为 l+1 > r-1，访问会越界）
                if ((s.charAt(l) == s.charAt(r)) && (r - l < 3 || dp[l + 1][r - 1])) {
                    dp[l][r] = true;

                    if (r - l > res) {
                        left  = l;
                        right = r;

                        res = right - left;
                    }
                }
            }
        }

        return s.substring(left, right + 1);
    }
}
```


## 72. 编辑距离
> 注意和 lc#1143 最长公共子串很相似
```java
class Solution {
    public int minDistance(String word1, String word2) {
        int c = word1.length();
        int r = word2.length();
        int dp[][] = new int[r + 1][c + 1];

        for (int i = 0; i <= c; ++i) {
            dp[0][i] = i;
        }

        for (int j = 0; j <= r; ++j) {
            dp[j][0] = j;
        }

        for (int i = 1; i <= r; ++i) {
            for (int j = 1; j <= c; ++j) {
                // 记住上面的 word1 对应的是列，故 word1 用的下标是 j
                if (word1.charAt(j - 1) == word2.charAt(i - 1)) {
                    dp[i][j] = dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.min(Math.min(dp[i][j - 1], dp[i - 1][j]), dp[i - 1][j - 1]) + 1;
                }
            }
        }

        return dp[r][c];
    }
}
```

## 53. 最大子数组和
* Kadane算法（最优）
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int max = nums[0];
        int res = nums[0];

        for (int i = 1; i < nums.length; ++i) {
            max = Math.max(nums[i], max + nums[i]);

            res = Math.max(res, max);
        }

        return res;
    }
}
```
* Kadane算法变种
```c
int max(int a, int b) {
    return a > b ? a : b;
}

int maxSubArray(int* nums, int numsSize) {
    int res = nums[0];
    int sum = 0;

    for (int i = 0; i < numsSize; ++i) {

        if (sum > 0) {
            sum += nums[i];
        } else {
            sum = nums[i];
        }

        res = max (res, sum);
    }

    return res;
}
```
## 152. 乘积最大子数组
```java
class Solution {
    public int maxProduct(int[] nums) {
        int res = nums[0];
        int max = 1;
        int min = 1;

        for (int n: nums) {
            int cur_max = max;

            max = Math.max(Math.max(max * n,     min * n), n);
            min = Math.min(Math.min(cur_max * n, min * n), n);

            res = Math.max(max, res);
        }
        
        return res;
    }
}
```

---
## 560. 和为 K 的子数组
```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        // prefixSum 存储前缀和为 sum 的次数， 设 k = sum - x 成立，
        // 则 sum - k 在前缀和 map 存在，存在则累加次数
        Map<Integer, Integer> prefixSum = new HashMap<>(){{
            // 注意： 为保证算法正确, 永远有1个空数组，其和为0
            put(0, 1);
        }};
        int res = 0;
        int sum = 0;

        for (int n: nums) {
            sum += n;

            if (prefixSum.containsKey(sum - k)) {
                res += prefixSum.get(sum - k);
            } 
 
            prefixSum.put(sum, prefixSum.getOrDefault(sum, 0) + 1);
        }

        return res;
    }
}
```
