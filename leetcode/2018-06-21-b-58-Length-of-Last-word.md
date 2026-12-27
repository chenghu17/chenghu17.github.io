---
title: b_58_Length_of_Last_word
date: '2018-06-21T17:18:38+08:00'
draft: false
url: /2018/06/21/b-58-Length-of-Last-word/
summary: 题目说明字符串由大小写字母以及空格组成，空格将每个word划分开，求最后一个word的长度 解这个题目的想法是：首先得到字符串的长度，从字符串的最后一位往前判读，当前位置会出现两种情况，如果当前位置不为空格，
tags:
- Leetcode
- String
categories:
- Algorithm
---

![](https://ws2.sinaimg.cn/large/006tNc79ly1fzf4422v4nj313k0d0wgc.jpg)

//  
// Created by Mr.Hu on 2018/6/21.  
//  
// leetcode 58 length of last word  
//  
// 题目说明字符串由大小写字母以及空格组成，空格将每个word划分开，求最后一个word的长度  
//  
// 解这个题目的想法是：首先得到字符串的长度，从字符串的最后一位往前判读，当前位置会出现两种情况，如果当前位置不为空格，  
// 则最后一个word的length++，如果当前位置为空格，则需要判断之前是否已经存在word，即是不是连续的空格，  
// 所以判断当前result>0? 如果为true，则说明这个空格将最后一个word与前面的word分开，如果为false，则说明此时还是最后连续的多个word；  
// 继续判断前一个位置的情况  
// 最后返回result的累加结果即可。  
//

```cpp
#include <iostream>
using namespace std;

class Solution {
public:
    int lengthOfLastWord(string s) {
        int length = s.size();
        int result = 0;
        for (int i = length - 1; i >= 0; --i) {
            if (s[i] == ' ') {
                if (result > 0) {
                    break;
                } else {
                    continue;
                }
            }
            ++result;
        }
        return result;
    }
};

int main() {
    string s = "helloworld";
    Solution solution;
    int result = solution.lengthOfLastWord(s);
    cout << result << endl;
    return 0;
}
```

python代码如下：

```python
class Solution:
    def lengthOfLastWord(self, s):
        """
        :type s: str
        :rtype: int
        """
        length = len(s)
        result = 0
        while length >= 1:
            if s[length - 1] == ' ':
                if result > 0:
                    break
                else:
                    length -= 1
                    continue
            result += 1
            length -= 1
        return result
```
