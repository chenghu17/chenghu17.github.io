---
title: "LeetCode 刷题总结：按题型梳理常见解法（AI 辅助整理）"
date: 2026-12-27T12:00:00+08:00
draft: false
summary: "基于旧博客 2018–2019 年 240 余篇 LeetCode 刷题笔记，由 AI 辅助汇总整理的题型分类、常用套路与复盘建议。"
description: "基于旧站 LeetCode 刷题笔记，由 AI 辅助生成的题型总结与解题方法梳理。"
tags: ["LeetCode", "算法", "刷题总结"]
categories: ["算法"]
ShowToc: true
TocOpen: true
---

> **AI 辅助生成说明**
>
> 本文由 **AI 基于旧博客 2018 年 4 月至 2019 年 3 月期间的 LeetCode 刷题笔记自动汇总、归纳生成**，并非逐题搬运原始题解，内容可能存在遗漏、错误或表述不准确之处，仅供个人复习参考；请以原题描述和自己的原始笔记为准。原始 Markdown 题解已从博客正文移出，统一保存在仓库根目录的 [`leetcode/`](https://github.com/chenghu17/chenghu17.github.io/tree/master/leetcode) 目录中。

## 一、整体回顾

这段刷题记录从 2018 年 4 月持续到 2019 年 3 月，覆盖了 240 余道 LeetCode 题目，旧笔记主要使用 C++ 记录，部分题目也补充了 Python 实现。整体路线大致是：

**数组 / 字符串基础 → 链表、栈、队列 → 二叉树与 BST → DFS / BFS 与回溯 → 二分、贪心、动态规划 → 数学与位运算。**

按旧笔记里的标签统计（一题可属于多个标签）：

| 题型 | 题目数（约） | 代表题目 |
| --- | ---: | --- |
| 数组（Array） | 66 | Two Sum、Remove Duplicates、Move Zeroes、Maximum Subarray |
| 树（Tree / BST） | 44 / 8 | 二叉树遍历、Path Sum、Validate BST、Kth Smallest in BST |
| 字符串（String） | 31 | Valid Palindrome、Add Binary、Reverse Words in a String III |
| 数学（Math） | 30 | Add Digits、Power of Two、Excel Sheet Column Title |
| 哈希表（HashTable） | 23 | Valid Anagram、Group Anagrams、First Unique Character |
| DFS / BFS | 16 / 9 | Number of Islands、Flood Fill、层序遍历 |
| 二分查找（Binary Search） | 14 | Binary Search、First Bad Version、Search in Rotated Sorted Array |
| 链表（Linked List） | 12 | Reverse Linked List、Linked List Cycle、Merge Two Sorted Lists |
| 动态规划（DP） | 10 | Climbing Stairs、House Robber、Coin Change、LIS |
| 双指针（Two Pointers） | 9 | Two Sum II、Sort Colors、Squares of a Sorted Array |
| 栈 / 队列 | 8 / 1 | Valid Parentheses、Min Stack、Next Greater Element I |
| 其他 | — | 回溯、贪心、堆、位运算、图等 |

下面按题型梳理旧笔记中反复出现的核心思路和代表题。

## 二、数组与双指针

**核心套路**

- 有序数组优先考虑**对撞双指针**；原地删除/移动元素考虑**快慢指针**。
- 子数组/子串问题考虑**滑动窗口**或**前缀和**。
- 需要“看过的数”/补数时，用哈希表把查找降到 $O(1)$。
- 连续子数组最大和可以用 **Kadane 算法**（一次遍历维护当前和与全局最大值）。

**代表题**

- 双指针：Two Sum II、Remove Duplicates from Sorted Array、Remove Element、Move Zeroes、Sort Colors、Squares of a Sorted Array。
- 滑动窗口/前缀和：Minimum Size Subarray Sum、Permutation in String、Range Sum Query（Immutable / 2D）。
- 其他高频：Two Sum（哈希）、Maximum Subarray、Rotate Array、Merge Sorted Array、Pascal's Triangle、Can Place Flowers、Non-decreasing Array、Third Maximum Number。

**旧笔记中的易错点**：循环边界、指针移动时机、原地修改时的数组长度变化，以及 `vector` 下标越界/空指针访问。做题时先用小样例手动走一遍指针，再写代码。

## 三、哈希表与集合

**核心套路**

- “判断是否出现过”“找补数”“统计频次”优先想 `unordered_map` / `unordered_set`。
- 字母异位词等问题可用**排序后的字符串**或**26 字母计数数组**作为 key。
- 子串异位词/排列问题常与**滑动窗口 + 计数**结合。
- 集合/映射问题注意处理重复元素和下标映射。

**代表题**

Two Sum、Contains Duplicate I/II、Intersection of Two Arrays I/II、Valid Anagram、Group Anagrams、First Unique Character in a String、Find All Anagrams in a String、Isomorphic Strings、Word Pattern、Happy Number、Longest Harmonious Subsequence、Set Mismatch、Longest Palindrome、Distribute Candies。

## 四、字符串

**核心套路**

- 回文问题用**首尾双指针**，允许删一个字符时枚举左右两种跳过方式（Valid Palindrome II）。
- 模拟加法/二进制加法：从末尾对齐，处理进位。
- 反转类问题注意按单词反转与整串反转的区别。
- 子串匹配先写暴力，再考虑 KMP 等优化；旧笔记中多数题数据规模较小，直接模拟即可。

**代表题**

Reverse Integer、Palindrome Number、Add Binary、Add Strings、Count and Say、Longest Common Prefix、Reverse Vowels of a String、Length of Last Word、String Compression、Repeated Substring Pattern、Reverse String II、Reverse Words in a String III、Rotate String、Backspace String Compare、Implement strStr、Fizz Buzz。

## 五、链表

**核心套路**

- 涉及头结点可能变化的题，使用**虚拟头结点（dummy）**简化边界。
- 快慢指针解决：找中点、判断环、找环入口、删除倒数第 N 个结点、判断回文链表。
- 反转链表是基础模板，其他题多为“反转 + 截断 + 合并”的组合。
- 改指针前先保存 `next`，画图确认每一步连接关系。

**代表题**

Reverse Linked List、Merge Two Sorted Lists、Remove Duplicates from Sorted List、Remove Linked List Elements、Linked List Cycle、Intersection of Two Linked Lists、Palindrome Linked List、Remove Nth Node From End of List、Add Two Numbers、Insertion Sort List、Design Linked List、Delete Node in a Linked List。

## 六、栈、队列与单调栈

**核心套路**

- 括号匹配、撤销操作、字符串处理后向消除等，使用栈保存“待配对/待处理”的状态。
- 用两个栈实现队列、用两个队列实现栈，属于经典设计题。
- **单调栈**用于找“下一个更大/更小元素”：栈中保持单调，遇到破坏单调性的元素时弹栈并记录答案。

**代表题**

Valid Parentheses、Min Stack、Implement Stack using Queues、Implement Queue using Stacks、Baseball Game、Asteroid Collision、Next Greater Element I、Number of Recent Calls。

## 七、二叉树与二叉搜索树

**核心套路**

- 递归三问：**递归函数的参数与返回值是什么？终止条件是什么？单层递归做什么？**
- 四种遍历：前序、中序、后序（递归栈/显式栈）和层序遍历（BFS + 队列）。
- 路径类问题常用“前缀和/回溯”（Path Sum III）；自底向上返回信息时注意合并左右子树结果。
- **BST 的中序遍历是有序序列**，看到 BST 的排序、第 k 小、最小差值、验证合法性，优先想中序遍历。
- BST 的插入、删除、修剪、查找都可以利用“左小右大”剪枝。

**代表题**

- 基础遍历与性质：Binary Tree Preorder/Inorder/Postorder Traversal、Level Order Traversal I/II、Maximum/Minimum Depth、Same Tree、Symmetric Tree、Balanced Binary Tree、Diameter of Binary Tree、Maximum Depth of N-ary Tree、Leaf-Similar Trees。
- 路径类：Path Sum I/II/III、Binary Tree Paths。
- BST：Validate Binary Search Tree、Search/Insert/Delete in BST、Kth Smallest Element in a BST、Convert BST to Greater Tree、Lowest Common Ancestor of a BST、Trim a BST、Minimum Distance/Absolute Difference in BST、Convert Sorted Array to BST、Two Sum IV。

**旧笔记中的提醒**：递归题先写清终止条件；BST 验证不能只比较左右孩子，要利用上下界或中序序列；删除 BST 节点要考虑左右子树都存在的情况。

## 八、图的搜索：DFS 与 BFS

**核心套路**

- 网格类问题（岛屿、连通块、洪水填充）使用 DFS/BFS 遍历相邻格子，并用 `visited` 或原地修改避免重复访问。
- BFS 用队列保证“按层/按最短步数”扩展；DFS 用递归或栈。
- 有向图/路径重建类问题注意**建图**、排序邻接表以及回溯删除边（Reconstruct Itinerary 的 Hierholzer 思路）。

**代表题**

Number of Islands、Max Area of Island、Island Perimeter、Flood Fill、Reconstruct Itinerary；树的 BFS 层序遍历题也可复用同一套队列模板。

## 九、回溯

**核心套路**

- 通用模板：**做选择 → 递归 → 撤销选择**。
- 何时终止、每层枚举的候选集合、如何剪枝去重，是写回溯的三个关键点。
- 棋盘/网格搜索可以复用 DFS + 原地标记，返回后恢复状态。

**代表题**

Letter Case Permutation、Binary Watch、Word Search。

## 十、二分查找

**核心套路**

- 标准模板：在有序区间 `[left, right]` 上不断缩小区间，注意 `mid` 计算和边界收敛，避免死循环。
- 不止用于“在数组里找值”，也可**对答案二分**（如 Koko Eating Bananas 的速度、Heaters 的半径）。
- 旋转有序数组、峰值、第一个错误版本、开方等问题都是在有序/单调性上做二分。

**代表题**

Binary Search、Search Insert Position、First Bad Version、Sqrt(x)、Valid Perfect Square、Guess Number Higher or Lower、Find Smallest Letter Greater Than Target、Peak Index in a Mountain Array、Search in Rotated Sorted Array、Koko Eating Bananas、Heaters、Minimum Size Subarray Sum。

## 十一、动态规划

**核心套路**

- 五步法：**定义状态 → 状态转移方程 → 初始化 → 遍历顺序 → 能否空间压缩**。
- 常见模型：一维递推（爬楼梯、打家劫舍）、子序列/子串（LIS、最长回文）、网格路径、区间问题、背包/零钱兑换。
- 前缀和可以看作预处理型 DP，用于快速区间求和。

**代表题**

Climbing Stairs、Min Cost Climbing Stairs、House Robber I/II、Maximum Subarray、Coin Change、Longest Increasing Subsequence、Longest Palindromic Substring、Palindromic Substrings、Minimum Falling Path Sum、Range Sum Query I/II。

## 十二、贪心

**核心套路**

- 贪心一般先排序，再按某种局部最优规则依次决策；书写前先尝试证明“局部最优不会影响全局最优”。
- 覆盖范围类问题维护“当前能到达的最远位置”（Jump Game）。
- 分配问题排序后双指针匹配（Assign Cookies）。

**代表题**

Best Time to Buy and Sell Stock II、Jump Game、Assign Cookies、Lemonade Change、Is Subsequence。

## 十三、排序、堆与分治

**核心套路**

- 快排的 partition 思想可用于三色排序（Sort Colors）、第 K 大元素（Quickselect）。
- 堆用于动态维护 Top K：最小堆维护最大的 K 个数，最大堆维护最小的 K 个数。
- 分治 + 排序可用于最接近原点的 K 个点（K Closest Points to Origin）。
- 链表排序可以使用插入排序或归并排序。

**代表题**

Sort Colors、Wiggle Sort II、Insertion Sort List、Kth Largest Element in an Array、Kth Largest Element in a Stream、K Closest Points to Origin、Squares of a Sorted Array。

## 十四、数学、位运算与其他

**核心套路**

- 数字变换类问题先找规律/不变量，例如 Add Digits 的数位根、Nim Game 的取模规律。
- 质数、阶乘末尾零、幂次判断、丑数、完美数等题注意整除和边界。
- 位运算常见技巧：`x & (x - 1)` 去掉最低位的 1、异或抵消成对元素（Single Number）、用异或求两数之和（Sum of Two Integers，处理进位）。
- 进制转换（Excel Sheet Column Title/Number）按除法取余，注意从 0/1 开始的下标偏移。

**代表题**

Single Number、Missing Number、Sum of Two Integers、Power of Two、Power of Three、Binary Watch、Add Digits、Ugly Number、Perfect Number、Count Primes、Factorial Trailing Zeroes、Excel Sheet Column Number/Title、Add Binary、Rectangle Overlap、Nim Game、Isomorphic Strings 等。

## 十五、刷题与复盘建议

1. **先想清楚再写代码**：旧笔记里几乎每篇都会先写“题目要求什么、我的第一反应是什么”，再进入实现；哪怕写成注释也很有帮助。
2. **从暴力解出发**：先保证正确，再根据数据范围判断能否接受，最后考虑用哈希、双指针、二分或 DP 优化。
3. **记录踩坑与错误**：诸如 TLE、空指针越界、下标写错、边界条件遗漏等，都是最有价值的复习材料。
4. **一题多解**：同一题尝试 C++ 和 Python，或对比不同时间/空间复杂度解法。
5. **按标签专项复习**：先集中刷同类题（如一周树/一周 DP），更容易抽象出模板。
6. **定期回看**：二刷时遮住代码，只凭题目标题复述思路和复杂度，再动手实现。

---

> **再次说明**：本文为 **AI 辅助整理/生成** 的刷题总结，仅基于历史笔记做归纳，不代表每题的最优解，也可能存在错误；原始逐题 Markdown 已移至仓库根目录 [`leetcode/`](https://github.com/chenghu17/chenghu17.github.io/tree/master/leetcode)，供后续自行整理。
