---
title: c_925_Long_Pressed_Name
date: '2019-01-14T22:18:48+08:00'
draft: false
url: /2019/01/14/c-925-Long-Pressed-Name/
summary: c 925 Long Pressed Name
tags:
- Leetcode
- String
- Two_Pointers
categories:
- Algorithm
---

![](https://ws4.sinaimg.cn/large/006tNc79ly1fzf3mf5ynej30xq0u0agd.jpg)

```cpp
#include <iostream>
using namespace std;

class Solution {
public:
    bool isLongPressedName(string name, string typed) {
        if (!name.length() && !typed.length()) {
            return true;
        } else if (!name.length() || !typed.length()) {
            return false;
        }
        int idx = 0;
        for (int i = 0; i < typed.length(); i++) {
            if (typed[i] == name[idx]) {
                idx++;
            } else if (idx != 0 && typed[i] == name[idx - 1]) {
                continue;
            } else {
                return false;
            }
        }
        return idx == name.length();
    }
};

int main() {
    string name = "alex", typed = "aallexx";
    Solution solution;
    bool is_pressed = solution.isLongPressedName(name, typed);
    cout << is_pressed << endl;
    return 0;
}
```
