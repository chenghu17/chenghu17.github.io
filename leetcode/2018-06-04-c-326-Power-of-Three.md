---
title: c_326_Power_of_Three
date: '2018-06-04T20:04:42+08:00'
draft: false
url: /2018/06/04/c-326-Power-of-Three/
summary: 这个题目要求判断n是否能否被3的乘方进行表示 和231题方法一模一样，不做过多解释，似乎存在位运算使得执行效率更高
tags:
- Math
- Leetcode
categories:
- Algorithm
---

![](https://ws2.sinaimg.cn/large/006tNc79ly1fzf5664eizj31bu0rstbd.jpg)

//  
// Created by Mr.Hu on 2018/6/4.  
//  
// leetcode 326 power of three  
//  
// 这个题目要求判断n是否能否被3的乘方进行表示  
// 和231题方法一模一样，不做过多解释，似乎存在位运算使得执行效率更高  
//

```cpp
#include <iostream>
using namespace std;

class Solution {
public:
    bool isPowerOfThree(int n) {
        if (n <= 0) {
            return false;
        }
        while (n != 1) {
            if (n % 3 == 0) {
                n /= 3;
            } else {
                return false;
            }
        }
        return true;
    }
};

int main() {
    int n = 9;
    Solution solution;
    bool isornot = solution.isPowerOfThree(n);
    cout << isornot << endl;
    return 0;
}
```
