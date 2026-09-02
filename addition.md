## 如何从一个数组输出随机数组（洗牌算法）
> Fisher-Yates Shuffle
```C
#include <stdlib.h>
#include <time.h>

// 洗牌函数
void shuffle(int* arr, int n) {
    // 设置随机种子（只需一次）
    srand(time(NULL));
    
    // 从最后一个元素开始向前遍历
    for (int i = n - 1; i > 0; i--) {
        // 在 [0, i] 范围内随机选一个下标
        int j = rand() % (i + 1);
        
        // 交换 arr[i] 和 arr[j]
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
}
```

## 如何随机生成不重复的 10 个 100 以内的数字？
```C
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

void swap(int* a, int* b) {
    int t = *a;
    *a = *b;
    *b = t;
}

void shuffle(int* arr, int n) {
    for (int i = n - 1; i > 0; i--) {
        int j = rand() % (i + 1);
        swap(&arr[i], &arr[j]);
    }
}

int* getRandomNumbers(int n, int max) {
    int* arr = (int*)malloc((max - 1) * sizeof(int));
    for (int i = 0; i < max - 1; i++) {
        arr[i] = i + 1;
    }
    
    shuffle(arr, max - 1);
    
    int* result = (int*)malloc(n * sizeof(int));
    for (int i = 0; i < n; i++) {
        result[i] = arr[i];
    }
    
    free(arr);
    return result;
}

int main() {
    srand(time(NULL));
    int* nums = getRandomNumbers(10, 100);
    for (int i = 0; i < 10; i++) {
        printf("%d ", nums[i]);
    }
    printf("\n");
    free(nums);
    return 0;
}
```

## 给定一个 foo 函数，60%的概率返回0，40%的概率返回1，如何利用 foo 函数实现一个 50% 返回 0 的函数？
```C
int newFoo() {
    while (true) {
        int a = foo();
        int b = foo();
        if (a == 0 && b == 1) return 0;
        if (a == 1 && b == 0) return 1;
        // 其他情况 (00, 11) 丢弃重试
    }
}
```

## 数字转换为中文 (例如 1008 = 一千零八)  
### java 递归
>  不支持 万、亿
```java
class Solution {
    public String numberToChinese(int num) {
        if (num == 0) return "零";
        if (num < 0) return "负" + numberToChinese(-num);
        
        String[] units = {"", "十", "百", "千"};
        String[] digits = {"零", "一", "二", "三", "四", "五", "六", "七", "八", "九"};
        
        StringBuilder sb = new StringBuilder();
        boolean hasZero = false;
        
        for (int i = 0; i < 4 && num > 0; i++) {
            int digit = num % 10;
            if (digit == 0) {
                hasZero = true;
            } else {
                if (hasZero) {
                    sb.insert(0, "零");
                    hasZero = false;
                }
                sb.insert(0, digits[digit] + units[i]);
            }
            num /= 10;
        }
        
        return sb.toString();
    }
}
```

### C 
> 不支持 万、亿 （递归）
```C
char* numToChineseSimple(int num, char* result) {
    if (num == 0) {
        strcpy(result, "零");
        return result;
    }
    
    char* digits[] = {"", "一", "二", "三", "四", "五", "六", "七", "八", "九"};
    char* units[] = {"", "十", "百", "千"};
    
    int factor = 1000;
    int idx = 0;
    int hasZero = 0;
    char buffer[100] = "";
    
    while (factor > 0) {
        int digit = num / factor;
        num %= factor;
        factor /= 10;
        
        if (digit == 0) {
            hasZero = 1;
        } else {
            if (hasZero) strcat(buffer, "零");
            strcat(buffer, digits[digit]);
            strcat(buffer, units[3 - idx]);
            hasZero = 0;
        }
        idx++;
    }
    
    strcpy(result, buffer);
    return result;
}
```


> 不支持 万、亿 （非递归）
```C
#include <stdio.h>
#include <string.h>

char* numToChinese(int num, char* result) {
    if (num < 0 || num > 9999) {
        strcpy(result, "超出范围");
        return result;
    }
    
    // 数字对应的中文
    char* digits[] = {"零", "一", "二", "三", "四", "五", "六", "七", "八", "九"};
    char* units[] = {"", "十", "百", "千"};
    
    // 特殊情况：0
    if (num == 0) {
        strcpy(result, "零");
        return result;
    }
    
    // 逐位提取
    int parts[4] = {0};  // 千、百、十、个
    int temp = num;
    for (int i = 3; i >= 0; i--) {
        parts[i] = temp % 10;
        temp /= 10;
    }
    
    char buffer[100] = "";
    int hasZero = 0;  // 标记是否遇到零
    
    for (int i = 0; i < 4; i++) {
        int digit = parts[i];
        int pos = 3 - i;  // 千=3, 百=2, 十=1, 个=0
        
        if (digit == 0) {
            hasZero = 1;  // 标记遇到了零
        } else {
            // 如果之前有零，先补一个“零”
            if (hasZero && !(pos == 0 && digit == 0)) {
                strcat(buffer, "零");
            }
            strcat(buffer, digits[digit]);
            if (pos > 0) {
                strcat(buffer, units[pos]);
            }
            hasZero = 0;
        }
    }
    
    strcpy(result, buffer);
    return result;
}

int main() {
    char result[100];
    int test[] = {0, 5, 10, 15, 100, 108, 1000, 1008, 1010, 1100, 1234, 9999};
    
    for (int i = 0; i < sizeof(test)/sizeof(test[0]); i++) {
        printf("%d = %s\n", test[i], numToChinese(test[i], result));
    }
    return 0;
}
```


> 支持万、亿
```C
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

// 中文数字
char* digits[] = {"零", "一", "二", "三", "四", "五", "六", "七", "八", "九"};
// 中文进位单位（从个位开始）
char* units[] = {"", "十", "百", "千", "万", "十", "百", "千", "亿", "十", "百", "千", "万亿"};

/**
 * 将数字转换为中文
 * @param num 要转换的数字（支持 0 ~ 2^31-1 范围内）
 * @param res 输出的中文结果缓冲区（需要足够大）
 */
void numberToChinese(long long num, char* res) {
    if (num == 0) {
        strcpy(res, "零");
        return;
    }

    // 处理负数
    if (num < 0) {
        strcpy(res, "负");
        numberToChinese(-num, res + strlen(res));
        return;
    }

    char temp[256] = "";         // 存放当前部分的结果
    int unitIndex = 0;           // 单位索引（0=个位）
    int zeroFlag = 0;            // 标记是否需要补零

    while (num > 0) {
        int digit = num % 10;    // 取当前位数字

        // 当前位不是 0 或 需要补零（连续零的处理）
        if (digit != 0) {
            // 如果之前有零标记，先补零
            if (zeroFlag) {
                strcat(temp, "零");
                zeroFlag = 0;
            }
            strcat(temp, digits[digit]);
            strcat(temp, units[unitIndex]);
        } else {
            // 当前位是 0，标记需要补零
            zeroFlag = 1;
        }

        num /= 10;
        unitIndex++;

        // 处理万、亿等大单位（每隔4位重置）
        if (unitIndex % 4 == 0) {
            zeroFlag = 0;
        }
    }

    // 反转字符串（因为我们是低位到高位拼接的）
    int len = strlen(temp);
    for (int i = 0; i < len / 2; i++) {
        char c = temp[i];
        temp[i] = temp[len - 1 - i];
        temp[len - 1 - i] = c;
    }

    strcpy(res, temp);
}

int main() {
    char result[256];

    // 测试用例
    numberToChinese(1008, result);
    printf("1008 = %s\n", result); // 输出：一千零八

    numberToChinese(12345, result);
    printf("12345 = %s\n", result); // 一万二千三百四十五

    numberToChinese(100000000, result);
    printf("100000000 = %s\n", result); // 一亿

    return 0;
}
```
## josn 深度

```java
    int maxDepth(Object o) {
        if (null == o) {
          return 1;
        }

        if (o instanceof String || o instanceof Number || o instanceof Boolean) {
            return 1;
        }

        int max = 0;

        if (o instanceof List) {
            for (Object e: (List<?>)o) {
                max = Math.max(max, maxDepth(e));
            }

            return 1 + max;
        }

        if (o instanceof Map) {
            for (Object e: ((Map<?, ?>) o).values()) {
                max = Math.max(max, maxDepth(e));
            }

            return 1 + max;
        }

        return 1;
    }

    int maxDepthIt (Object o) {
        if (null == o) {
           return 1;
        }

        Queue<Object> q = new LinkedList<Object>(){{
            offer(o);
        }};

        int res = 0;

        while (!q.isEmpty()) {
            int size = q.size();
            res++;

            for (int i = 0; i < size; ++i) {
                Object e = q.poll();

                if (e instanceof List) {
                    q.addAll((List<?>) e);
                }

                if (e instanceof Map) {
                    q.addAll(((Map<?,?>) e).values());
                }
            }
        }

        return res;
    }
```
