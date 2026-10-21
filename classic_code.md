## 快排
```C
// ref: https://www.cnblogs.com/shoshana-kong/p/17510332.html

int partion (int a[], int left, int right)
{
    int piv = a[left];
    int l   = left;
    int r   = right;

    while (l < r) {
        // 左边是支点，只能先右边开始 r--
        while (l < r && a[r] >= piv)  r--;
        while (l < r && a[l] <= piv)  l++;

        if (l < r) {
            int tmp = a[l];
            a[l]    = a[r];
            a[r]    = tmp;
        }
    }

    // 防止覆盖、将支点放在准确位置：
    //   ①、先 l 位置值 copy 到 left 最左位置；
    //   ①、再将支点值放到准确 l 位置；
    a[left] = a[l];
    a[l]    = piv;

    return l;
}


void quick_sort (int a[], int left, int right)
{
    if (left < right) {
        int piv = partion (a, left, right);
        quick_sort (a, left, piv - 1);
        quick_sort (a, piv + 1, right);
    }

    return;
}
```
## 105. 从前序与中序遍历序列构造二叉树
```java
class Solution {
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        Map<Integer, Integer> inorderPosMap = new HashMap<>();

        for (int i = 0; i < inorder.length; ++i) {
            inorderPosMap.put(inorder[i], i);
        }

        return doBuild(preorder, new int[]{0}, inorder, 0, inorder.length - 1, inorderPosMap);
    }

    TreeNode doBuild (int[] preorder, int[]preIdx, int[] inorder, int left, int right, Map<Integer, Integer> inorderPosMap) 
    {
        // 且记只能用中序边界判定，而不是用前序，中序收敛快
        if (left > right) {
            return null;
        }

        int val         = preorder[preIdx[0]++];
        TreeNode n      = new TreeNode(val);

        int inorderIdx  = inorderPosMap.get(val);

        n.left  = doBuild(preorder, preIdx, inorder, left, inorderIdx - 1, inorderPosMap);
        n.right = doBuild(preorder, preIdx, inorder, inorderIdx + 1, right, inorderPosMap);

        return n;
    }
}
```

## 215. 数组中的第K个最大元素
```java
class Solution {
    private int partion (int[] a, int left, int right) {
        int piv = a[left];
        int   l = left;
        int   r = right;

        while (l < r) {
            while (l < r && a[r] <= piv) r--;
            while (l < r && a[l] >= piv) l++;

            if (l < r) {
                int tmp = a[l];
                a[l] = a[r];
                a[r] = tmp;
            }
        }

        a[left] = a[l];
        a[l] = piv;

        return l;
    }

    private int findKthLargest (int a[], int left, int right, int k) {
        if (left == right) {
            return a[left];
        }

        int piv = partion(a, left, right);

        if (k - 1 == piv) {
            return a[piv];
        } else if (k - 1 < piv) {
            return  findKthLargest(a, left, piv - 1, k);
        } else {
            return findKthLargest(a, piv + 1, right, k);
        }
    }

    public int findKthLargest(int[] nums, int k) {
        if (k > nums.length) {
            return -1;
        }

        return findKthLargest(nums, 0, nums.length - 1, k);
    }
}
```


## 704 二分查找



| 阶段 | 题目 | 学到什么 |
| :--- | :--- | :--- |
| **基础** | [LC 704. 二分查找](https://leetcode.cn/problems/binary-search/) | 掌握标准二分模板：`while (l <= r)`、`mid` 防溢出写法、收缩边界逻辑 |
| **旋转数组入门** | [LC 33. 搜索旋转排序数组](https://leetcode.cn/problems/search-in-rotated-sorted-array/) | 学“判断哪半有序”：先比较 `nums[l] <= nums[m]`，再决定在有序半区还是无序半区搜索 |
| | [LC 153. 寻找旋转数组最小值](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/) | 学“与右端点比较”：`nums[m] > nums[r]` 则最小值在右，否则在左（含 `m`） |
| **重复元素进阶** | [LC 81. 搜索旋转数组 II](https://leetcode.cn/problems/search-in-rotated-sorted-array-ii/) | 学“三指针相等时收缩”：`nums[l] == nums[m] == nums[r]` 时无法判断有序性，只能 `l++` `r--` |
| | [LC 154. 寻找旋转数组最小值 II](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array-ii/) | 学“相等时收缩右边界”：`nums[m] == nums[r]` 时 `r--`，因为该位置不可能是唯一最小值 |
| **边界扩展** | [LC 34. 查找元素第一个和最后位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/) | 学“两次二分找边界”：分别找第一个 `>= target` 和第一个 `>= target+1` 的位置 |



```C
int binary_search(int arr[], int len, int target) {
    if (arr == NULL || len <= 0) {
        return -1;
    }
    
    int left = 0;
     // 注意：是len - 1
    int right = len - 1;

    //  注意：是 <= 而不是 <，因1个元素也需要比较
    while (left <= right) {
        // 防溢出
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }

    return -1;
}
```

## 74. 搜索二维矩阵
```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int m = matrix.length;
        int n = matrix[0].length;
        int l = 0;
        int r = m * n - 1;

        while (l <= r) {
            int midIdx   = l + (r - l) / 2;
            // 注意中间值下标定位：行为除 n,列为模 n
            int midValue = matrix[midIdx / n][midIdx % n];

            if (target == midValue) {
                return true;
            } else if (target > midValue) {
                l = midIdx + 1;
            } else {
                r = midIdx - 1;
            }
        }

        return false;
    }
}
```

## 153. 寻找旋转排序数组中的最小值（不含重复元素）
```java
class Solution {
    public int findMin(int[] nums) {
        int l = 0;
        int r = nums.length - 1;

        // 如果数组没有旋转或者只有一个元素
        if (nums[l] <= nums[r]) {
            return nums[l];
        }
        // 旋转后的数组由两个有序部分组成，且最小值是第
        // 二个有序部分的第一个元素。
        while (l < r) {
            int m = (l + r) / 2;

            if (nums[m] > nums[r]) {
                l = m + 1;
            } else {
                r = m;
            }
        }

        return nums[l];
    }
}
```
## 154. 寻找旋转排序数组中的最小值 II（含重复元素）
```java
class Solution {
    public int findMin(int[] nums) {
        int l = 0, r = nums.length - 1;
        
        while (l < r) {
            int m = l + (r - l) / 2;
            
            if (nums[m] > nums[r]) {
                // 最小值在右半部分
                l = m + 1;
            } else if (nums[m] < nums[r]) {
                // 最小值在左半部分（包括m）
                r = m;
            } else {
                // 无法确定，保守缩小右边界
                r--;
            }
        }
        
        return nums[l];
    }
}
```

## 33. 搜索旋转排序数组
```java
class Solution {
    public int search(int[] nums, int target) {
        int l = 0;
        int r = nums.length - 1;

        while (l <= r) {
            int m = l + ((r - l) / 2);

            if (nums[m] == target) {
                return m;
            }

            if (nums[l] <= nums[m]) {
                if (nums[l] <= target && target < nums[m]) {
                    r = m - 1;
                } else {
                    l = m + 1;
                }
            } else {
                if (nums[m] < target && target <= nums[r]) {
                    l = m + 1;
                } else {
                    r = m - 1;
                }
            }
        }

        return -1;
    }
}
```

## 206. 反转链表
```C
struct ListNode* reverseList(struct ListNode* head) {
    struct ListNode* cur = head;
    struct ListNode* pre = NULL;

    while (cur != NULL) {
        struct ListNode* next = cur->next;

        cur->next = pre;
        pre = cur;
        cur = next;
    }

    return pre;
}
```
## 二叉树遍历

### 144. 二叉树的前序遍历
```java
class Solution {
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        if (null == root) {
            return res;
        }

        Stack<TreeNode> s = new Stack<>();
        s.push(root);

        while (!s.isEmpty()) {
            // 若 List 当栈，pop()==> l.remove(l.size() - 1)
            TreeNode node = s.pop();
            res.add(node.val);

            // 【注】：右子节点先入栈，以保证左子节点先出栈，
            //       最终顺序 “根->左->右”
            if (node.right != null) {
                s.push(node.right);
            }

            if (node.left != null) {
                s.push(node.left);
            }
        }

        return res;
    }
}
```

### 94. 二叉树的中序遍历
```java
class Solution {
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        Stack<TreeNode> s = new Stack<>();
        TreeNode node = root;

        while (node != null || !s.isEmpty()) {
            // 当前节点不为空，将左儿子一直压栈
            while (node != null) {
                s.push(node);
                node = node.left;
            }

            node = s.pop();
            res.add(node.val);
            // node 赋值，而不是压栈
            node = node.right;
        }

        return res;
    }
}
```

### 145. 二叉树的后序遍历
```java
class Solution {
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> res = new ArrayList<>();

        if (null == root) {
            return res;
        }

        Stack<TreeNode> s = new Stack<>();

        s.push (root);

        while (!s.isEmpty()) {
            TreeNode n = s.pop();

            if  (n.left != null) {
                s.push(n.left);
            }

            if (n.right != null) {
                s.push(n.right);
            }
            // 总是在头部插入
            res.add(0, n.val);
        }

        return res;
    }
}
```

## 42. 接雨水
### C 实现
```c
int trap(int* height, int heightSize) {
    int max_l = 0;
    int max_r = 0;
    // 溢出
    long area  = 0;

    for (int l = 0, r = heightSize - 1; l < heightSize && r >= 0; l++, r--) {
        max_l = max_l > height[l] ? max_l : height[l];
        max_r = max_r > height[r] ? max_r : height[r];

        area = area - height[l] + max_l + max_r;
    }

    return area - heightSize * max_l;
}
```
### java 实现
```java
class Solution {
    public int trap(int[] height) {
        int l = 0;
        int r = height.length - 1;
        int area = 0;
        int maxL = 0;
        int maxR = 0;

        for (; l < height.length && r >= 0; l++, r--) {
            maxL = Math.max(maxL, height[l]);
            maxR = Math.max(maxR, height[r]);

            area += ((maxL + maxR) - height[l]);
        }

        return area - height.length * maxL;
    }
}
```
