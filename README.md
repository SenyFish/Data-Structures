<a id="readme-top"></a>

<div align="center">
  <a href="https://github.com/SenyFish/Data-Structures">
    <img src="docs/readme/icon.svg" alt="数据结构与算法图标" width="80" height="80">
  </a>
  <h1>数据结构与算法</h1>
  <p>
    按章节整理的 C++ 练习，从链表到贪心<br>
    <strong>先猜输出，再跑代码。</strong>
  </p>
  <p>
    <a href="#运行第一个示例"><img alt="示例使用 C++17" height="21" src="https://img.shields.io/badge/C%2B%2B-17-1757B8?style=for-the-badge&amp;labelColor=102435"></a>
    <a href="#章节索引"><img alt="8 个章节" height="21" src="https://img.shields.io/badge/%E7%AB%A0%E8%8A%82-8-007965?style=for-the-badge&amp;labelColor=102435"></a>
    <a href="#章节索引"><img alt="22 个源文件" height="21" src="https://img.shields.io/badge/%E6%BA%90%E6%96%87%E4%BB%B6-22-92500B?style=for-the-badge&amp;labelColor=102435"></a>
  </p>
  <p>
    <a href="#运行第一个示例"><strong>从冒泡排序开始 »</strong></a>
    <br>
    <a href="#章节索引">章节索引</a> ·
    <a href="#栈和队列">栈和队列</a> ·
    <a href="#二分查找">二分查找</a> ·
    <a href="https://github.com/SenyFish/Data-Structures/issues">反馈</a>
  </p>
</div>

<p align="center">
  <a href="第%205%20章%20%20%20栈与队列/栈.png"><img src="第%205%20章%20%20%20栈与队列/栈.png" alt="依次把 5 和 4 压入栈，连续两次出栈时先取出 4，再取出 5" width="78%"></a>
  <br>
  <sub>先压入 5，再压入 4。连续弹出两次，顺序正好反过来。图引自《Hello 算法》。</sub>
</p>

<details>
  <summary>目录</summary>
  <ol>
    <li><a href="#运行第一个示例">运行第一个示例</a></li>
    <li><a href="#章节索引">章节索引</a></li>
    <li><a href="#栈和队列">栈和队列</a></li>
    <li><a href="#二分查找">二分查找</a></li>
    <li><a href="#反馈与致谢">反馈与致谢</a></li>
  </ol>
</details>

## 运行第一个示例

准备 Git 和支持 C++17 的编译器。每个 `.cpp` 文件都有自己的 `main()`，一次只编译一个文件。下面用 G++ 运行[冒泡排序][bubble]。

```sh
git clone https://github.com/SenyFish/Data-Structures.git
cd Data-Structures
g++ -std=c++17 "第 11 章  排序/冒泡排序.cpp" -o bubble.exe
./bubble.exe
```

程序里已经写好了六个数，运行时无须输入。

| 排序前 | 排序后 |
| --- | --- |
| `908 213 33 12 34 32` | `12 32 33 34 213 908` |

跟着第一轮循环看 `908` 的位置。它比右边每个数都大，连续交换五次后落在最右端。下一轮可以少比较一对，这就是内层循环上界写成 `n - j` 的原因。

> [!TIP]
> 目录名中的空格要保留。第 11 章的「章」和「排序」之间有两个空格，第 10 章的「章」和「搜索」之间有三个。复制整行命令或用 Tab 补全路径即可。

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

## 章节索引

点章节名打开目录，点右栏的链接查看源文件。

| 章节 | 源文件数 | 先看哪里 |
| --- | ---: | --- |
| [第 4 章 · 数组与链表][ch04] | 5 | 对照[链表][list]和[优化后的链表][list-opt]，留意查找位置分别从 0 和 1 开始计数 |
| [第 5 章 · 栈与队列][ch05] | 2 | 比较[栈][stack]和[队列][queue]在哪一端添加和移除节点 |
| [第 7 章 · 树][ch07] | 2 | [二叉树遍历][tree]默认调用中序遍历，依次访问 2、1、3 |
| [第 9 章 · 图][ch09] | 2 | 在[邻接矩阵][matrix]中跟踪一条边对两处矩阵元素的影响 |
| [第 10 章 · 搜索][ch10] | 3 | 用[迭代二分查找][binary]追踪左右边界 |
| [第 11 章 · 排序][ch11] | 4 | 在[冒泡排序][bubble]中观察每轮归位的最大值 |
| [第 13 章 · 回溯][ch13] | 1 | [全排列][permutation]目前只有程序入口，递归逻辑待补 |
| [第 15 章 · 贪心][ch15] | 3 | 比较[硬币找零][coin]、[最大容量][capacity]和[分数背包][knapsack]每一步的选择依据 |

<details>
  <summary>其他练习和未完成的部分</summary>

- [列表][array]中 `main()` 操作的是 `vector`，自定义的 `MyList` 可以单独阅读。[递归链表][recursive-list]演示了如何递归创建并打印节点，[双向链表][double-list]中后续节点的 `prev` 仍待补齐。
- [二叉树][tree-init]从根节点 `10` 开始，入口按左、右、右的固定路径访问节点。可以依次输入 `3 5 7`，其他输入若未建出这条路径，程序可能访问空指针。
- [递归二分查找][recursive]直接调用了 `main()`，[二分查找插入点][insert-point]中返回类型为 `int` 的函数有一处空返回，[插入排序][insertion]中有未声明的变量和缺失的分号。这三个文件未通过 G++ 13.1 的 `-std=c++17 -pedantic-errors -fsyntax-only` 检查。
- [归并排序][merge]和[快速排序][quick]的入口目前只初始化数组。[全排列][permutation]直接返回，运行这些文件不会打印算法结果。
- [图的广度优先遍历][bfs]还没有记录已访问的顶点，输出可能包含重复项。

</details>

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

## 栈和队列

给两个程序都输入 `1 2 3 4`。栈会压入 `9` 再弹出，队列会加入 `6` 再移除队首。哪个会恢复原状？

```sh
g++ -std=c++17 "第 5 章   栈与队列/栈.cpp" -o stack.exe
g++ -std=c++17 "第 5 章   栈与队列/队列.cpp" -o queue.exe
echo "1 2 3 4" | ./stack.exe
echo "1 2 3 4" | ./queue.exe
```

| 操作 | 栈（左端为栈顶） | 队列（左端为队首） |
| --- | --- | --- |
| 初始化 | `1 2 3 4` | `1 2 3 4` |
| 添加一个数 | **9** 1 2 3 4 | 1 2 3 4 **6** |
| 移除一个数 | `1 2 3 4` | `2 3 4 6` |

栈的 `push` 和 `pop` 都操作链表头，刚放入的 `9` 最先出来。队列的 `Push` 在链表尾添加节点，`Pop` 移除头节点，所以先出来的是 `1`。队列程序最后单独打印的 `6` 是队尾的值。

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

## 二分查找

[迭代版][binary]在有序数组 `1 3 6 8 12 15 23 26 31 35` 中查找一个整数。分别试一次命中和一次未命中。

```sh
g++ -std=c++17 "第 10 章   搜索/二分查找-迭代实现.cpp" -o search.exe
echo 23 | ./search.exe
echo 24 | ./search.exe
```

| 输入 | 依次比较的值 | 程序输出 |
| --- | --- | --- |
| `23` | 12 → 26 → 15 → 23 | `索引为:6` |
| `24` | 12 → 26 → 15 → 23 | `没找到` |

两次查找的最后一次比较都落在下标 `6`。查找 `24` 时，左边界移到 `7`，右边界仍为 `6`，搜索区间就空了。

## 反馈与致谢

发现问题时，可以在 [Issues][issues] 里附上文件路径、编译命令、输入和实际输出。

- 栈操作示意图出自 [Krahets《Hello 算法》· 栈][hello-stack]，原图按 [CC BY-NC-SA 4.0][hello-license] 授权。
- README 采用 [Best-README-Template][template] 的结构。

<p align="right"><a href="#readme-top">返回顶部 ↑</a></p>

[ch04]: 第%204%20章%20%20%20数组与链表
[ch05]: 第%205%20章%20%20%20栈与队列
[ch07]: 第%207%20章%20%20%20树
[ch09]: 第%209%20章%20%20%20图
[ch10]: 第%2010%20章%20%20%20搜索
[ch11]: 第%2011%20章%20%20排序
[ch13]: 第%2013%20章%20回溯
[ch15]: 第%2015%20章%20贪心
[array]: 第%204%20章%20%20%20数组与链表/列表.cpp
[recursive-list]: 第%204%20章%20%20%20数组与链表/链表-递归实现.cpp
[double-list]: 第%204%20章%20%20%20数组与链表/双向链表.cpp
[tree-init]: 第%207%20章%20%20%20树/二叉树.cpp
[list]: 第%204%20章%20%20%20数组与链表/链表.cpp
[list-opt]: 第%204%20章%20%20%20数组与链表/优化后的链表.cpp
[stack]: 第%205%20章%20%20%20栈与队列/栈.cpp
[queue]: 第%205%20章%20%20%20栈与队列/队列.cpp
[tree]: 第%207%20章%20%20%20树/二叉树遍历.cpp
[matrix]: 第%209%20章%20%20%20图/图的邻接矩阵.cpp
[bfs]: 第%209%20章%20%20%20图/图的广度优先遍历.cpp
[binary]: 第%2010%20章%20%20%20搜索/二分查找-迭代实现.cpp
[recursive]: 第%2010%20章%20%20%20搜索/二分查找-递归实现.cpp
[insert-point]: 第%2010%20章%20%20%20搜索/二分查找插入点.cpp
[bubble]: 第%2011%20章%20%20排序/冒泡排序.cpp
[merge]: 第%2011%20章%20%20排序/归并排序.cpp
[quick]: 第%2011%20章%20%20排序/快速排序.cpp
[insertion]: 第%2011%20章%20%20排序/插入排序.cpp
[permutation]: 第%2013%20章%20回溯/全排列.cpp
[coin]: 第%2015%20章%20贪心/硬币找零.cpp
[capacity]: 第%2015%20章%20贪心/最大容量问题.cpp
[knapsack]: 第%2015%20章%20贪心/分数背包问题.cpp
[issues]: https://github.com/SenyFish/Data-Structures/issues
[hello-stack]: https://github.com/krahets/hello-algo/blob/main/docs/chapter_stack_and_queue/stack.md
[hello-license]: https://github.com/krahets/hello-algo/blob/main/LICENSE
[template]: https://github.com/othneildrew/Best-README-Template
