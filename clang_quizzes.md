## 经典宏函数
```C
#define MIN(a, b) ((a) < (b) ? (a) : (b))
#define MAX(a, b) ((a) > (b) ? (a) : (b))

#define SWAP(a, b) do { \
    typeof(a) temp = a; \
    a = b; \
    b = temp; \
} while(0)


#define my_offsetof(type, member) ((size_t) &((type *)0)->member)

#define my_container_of(ptr, type, member) ({          \
    const typeof( ((type *)0)->member ) *__mptr = (ptr);    \
    (type *)( (char *)__mptr - my_offsetof(type,member) );})

// 方法二：极简写法
#define container_of_simple(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))


// 1. 将宏参数转换为字符串 (Stringification)
#define STR(x) #x
// 用法：STR(hello) -> "hello"
// 用法：STR(1 + 2) -> "1 + 2" (注意：不会计算结果)

// 2. 将两个宏参数连接成一个标识符 (Token Pasting)
#define CONCAT(a, b) a##b
// 用法：int CONCAT(val, _1) = 10; -> int val_1 = 10;

// 3. 进阶：间接字符串化（需要两层宏）
#define XSTR(x) STR(x)
#define VERSION 2
// STR(VERSION) -> "VERSION" (错误，不会展开 VERSION)
// XSTR(VERSION) -> "2" (正确，先展开 VERSION 为 2，再字符串化)


// 经典实现（利用负数组长度报错）
#define BUILD_BUG_ON(condition) ((void)sizeof(char[1 - 2*!!(condition)]))

// 用法示例：
// 如果 int 不是 4 字节，编译直接报错
BUILD_BUG_ON(sizeof(int) != 4); 



// 基础用法
#define LOG(fmt, ...) printf("[LOG] " fmt "\n", ##__VA_ARGS__)
// 注意：##__VA_ARGS__ 是 GCC 扩展，当 __VA_ARGS__ 为空时，## 会自动吃掉前面的逗号

// 更严谨的写法（C99 标准）
#define LOG_SAFE(fmt, ...) printf("[LOG] " fmt "\n", __VA_ARGS__)

// 用法：
LOG("User %s logged in", "Alice");
LOG("System started"); // 如果没有 ##，这里会编译报错（多了一个逗号）


// 基础版
#define ARRAY_SIZE(arr) (sizeof(arr) / sizeof((arr)[0]))

// 内核安全版（加入编译期检查，如果传入指针则编译报错）
#define ARRAY_SIZE_SAFE(arr) ({ \
    const size_t __len = sizeof(arr) / sizeof((arr)[0]); \
    /* 检查 arr 是否为指针，如果是则报错 */ \
    BUILD_BUG_ON(__builtin_types_compatible_p(typeof(arr), typeof(&(arr)[0]))); \
    __len; \
})
```


## lc8: atoi

```C
int myAtoi(char* s) {
    char* cur = s;
    
    while (*cur != '\0') {
        if (' ' == *cur || '\n' == *cur || '\r' == *cur || '\t' == *cur) {
            cur++;
        } else {
            break;
        }
    }

    if ('\0' == *cur) {
        return 0;
    }

    int sign = 1;
    
    if ('+' == *cur || '-' == *cur) {
        if ('-' == *cur) {
            sign = -1;
        }

        cur++;
    }

    int res = 0;

    while (*cur != '\0') {
 
        if (*cur < '0' || *cur > '9') {
            break;
        }

        int d = *cur - '0';

        if (res > INT_MAX / 10 || (INT_MAX / 10 == res && d > 7)) {
            return -1 == sign ? INT_MIN : INT_MAX;
        }

        res = 10 * res + d;
        cur++;
    }

    return sign * res;
}
```


## strlen
```C
#include <stddef.h>

size_t my_strlen(const char *str) {
    if (str == NULL) return 0; 
    const char *s = str;
    while (*s) {
        s++;
    }
    return (size_t)(s - str);
}
```

## strcpy
```C
char* my_strcpy(char *dest, const char *src) {
    if (dest == NULL || src == NULL) return dest;
    char *ret = dest;
    while ((*dest++ = *src++) != '\0'); 
    return ret;
}
```


## strncpy
```C
char* my_strncpy(char *dest, const char *src, size_t n) {
    if (dest == NULL || src == NULL) return dest;
    char *ret = dest;
    size_t i = 0;
    
    // 拷贝字符，直到遇到 '\0' 或者达到 n 个字符
    while (i < n && src[i] != '\0') {
        dest[i] = src[i];
        i++;
    }
    
    // 如果 src 拷贝完了但还没到 n，剩余部分补 '\0'
    while (i < n) {
        dest[i++] = '\0';
    }
    
    return ret;
}
```

## memcmp
```C
int my_memcmp(const void *s1, const void *s2, size_t n) {
    if (s1 == NULL || s2 == NULL) return 0;
    const unsigned char *p1 = (const unsigned char *)s1;
    const unsigned char *p2 = (const unsigned char *)s2;
    
    while (n--) {
        if (*p1 != *p2) {
            return *p1 - *p2;
        }
        p1++;
        p2++;
    }
    return 0;
}
```
## memcpy
```c
void* my_memcpy(void *dest, const void *src, size_t n) {
    if (dest == NULL || src == NULL) return NULL;
    
    // 必须转为 char* 才能按字节步进
    char *d = (char *)dest;
    const char *s = (const char *)src;
    
    while (n--) {
        *d++ = *s++;
    }
    return dest;
}
```

## strcmp
```C
int my_strcmp(const char *s1, const char *s2) {
    if (s1 == NULL || s2 == NULL) return 0;
    
    // 逐个比较，直到遇到 '\0' 或者字符不相等
    while (*s1 && (*s1 == *s2)) {
        s1++;
        s2++;
    }
    // 比较最后的字符（可能是 '\0'，也可能是不相等的字符）
    // 强制转换为 unsigned char 避免符号位问题（视具体平台char是否有符号而定）
    return *(const unsigned char*)s1 - *(const unsigned char*)s2;
}
```

## memmove
```C
void* my_memmove(void *dest, const void *src, size_t n) {
    if (dest == NULL || src == NULL) return NULL;
    
    char *d = (char *)dest;
    const char *s = (const char *)src;
    
    // 判断是否重叠且 dest 在 src 后面
    // 如果 dest < src，或者完全不重叠（dest >= src + n），都可以正向拷贝
    if (d < s || d >= s + n) {
        while (n--) {
            *d++ = *s++;
        }
    } else {
        // dest > src 且有重叠，必须倒序拷贝
        d += n;
        s += n;
        while (n--) {
            *--d = *--s;
        }
    }
    return dest;
}
```

## strstr
```C
char* my_strstr(const char *haystack, const char *needle) {
    if (!*needle) return (char *)haystack; // 空串返回主串
    
    for (; *haystack; haystack++) {
        const char *h = haystack;
        const char *n = needle;
        
        // 匹配子串
        while (*h && *n && *h == *n) {
            h++;
            n++;
        }
        
        // 如果 needle 遍历完了，说明找到了
        if (!*n) {
            return (char *)haystack;
        }
    }
    return NULL;
}
```
