# 整数线性规划学习笔记 13：指派问题与匈牙利算法

> 作者：李航（@flgkd）
>
> 注：标题中标有 ⭐ 的部分为关键概念和重要总结。

## 1. 前言

本篇讨论**指派问题**和**匈牙利算法**，以及它们与二分图匹配、组合优化和整数规划的联系。

本篇主要参考 Sun 和 Li 的《Integer Programming》[1]。带权匈牙利方法的概述还参考了 [8,9]，无权二分图匹配部分则参考了 [10,11,12]。**第 3—5 节的全部 11 幅图均根据 Pecco 的知乎文章 [11] 改编并重绘**，这几节中的三个图建模例子也来自该文。

首先需要区分两类指派模型：

1. **经典指派问题**，也称**一对一指派问题**；
2. **广义指派问题（GAP）**。

经典指派问题要求执行者与任务一一对应。在两侧数量相等的情形下，每个执行者恰好接收一个任务，每个任务也恰好指派给一个执行者。

在标准广义指派问题中，每项作业仍然只指派给一台机器或一个执行者，但不再要求每个执行者只能接收一项作业。只要不超过资源容量，一台机器或一个执行者就可以接收多项作业。

这一区别在计算上有一个重要后果：

> **经典指派问题可以在多项式时间内求解，而广义指派问题是 NP-hard 的。**

另一个区别同样重要：

> **经典带权指派问题是最小成本或最大权完美匹配问题。无权二分图最大基数匹配问题与它有关，但两者不是同一个优化问题。**

之所以要区分，是因为实际使用中，**匈牙利算法**这个名称有两种含义。在运筹学中，它通常指求解带权指派问题的 Kuhn-Munkres 方法 [2,3,9,14]。在一些算法竞赛资料中，求解无权二分图最大匹配的 DFS 增广路算法也被非正式地称为匈牙利算法 [10,11]。本篇会讨论这两种思路，同时在概念上加以区分。

---

## 2. 经典指派问题⭐⭐⭐

### 2.1 问题描述

假设有 $n$ 台机器和 $n$ 项生产任务。

若机器 $i$ 执行任务 $j$，产生的收益为 $c_{ij}$。定义

$$
x_{ij}=1
$$

表示将机器 $i$ 指派给任务 $j$；而

$$
x_{ij}=0
$$

对应于未作该指派的情况。

最大收益指派问题可以写为

$$
\max \quad \sum_{i=1}^{n}\sum_{j=1}^{n}c_{ij}x_{ij}.
$$

每项任务必须恰好指派给一台机器：

$$
\sum_{i=1}^{n}x_{ij}=1,\quad j=1,\ldots,n.
$$

每台机器必须恰好接收一项任务：

$$
\sum_{j=1}^{n}x_{ij}=1,\quad i=1,\ldots,n.
$$

决策变量为二元变量：

$$
x_{ij}\in\{0,1\},\quad i,j=1,\ldots,n.
$$

这就是标准的两侧数量相等的**一对一指派模型** [1-3]。

原始资料也给出了等价的最小成本形式。若 $c_{ij}$ 表示将人员或机器 $i$ 指派给作业 $j$ 的成本，则目标变为

$$
\min \quad \sum_{i=1}^{n}\sum_{j=1}^{n}c_{ij}x_{ij}
$$

指派约束保持不变。

### 2.2 带权二分图完美匹配解释

构造一个二分图，其两个顶点集为：

$$
X=\{X_1,\ldots,X_n\}
$$

以及

$$
Y=\{Y_1,\ldots,Y_n\}.
$$

左侧顶点表示机器或工人，右侧顶点表示作业。

边 $(X_i,Y_j)$ 表示可以将机器 $i$ 指派给任务 $j$。边上可以带有成本或收益 $c_{ij}$。

经典指派问题的一个可行解，要求两侧的每个顶点都恰好选中一条关联边。因此，它是一个**完美匹配**。

若边上表示成本，该问题就是**二分图中的最小成本完美匹配**。

若边上表示收益，该问题就是**二分图中的最大权完美匹配** [13,14]。

这比简单地把经典指派问题称为“最大匹配问题”更准确。最大基数匹配只最大化匹配对的**数量**，不考虑边的成本或收益。

### 2.3 为什么经典指派问题比一般 ILP 更容易求解⭐⭐⭐

虽然经典指派问题包含二元变量，但它的线性规划松弛具有特殊的整数性结构。

如果将

$$
x_{ij}\in\{0,1\}
$$

替换为

$$
x_{ij}\ge0,
$$

此时，约束本身已经隐含 $x_{ij}\le1$。根据 Birkhoff-von Neumann 定理，所得两侧数量相等的指派多胞体的极点恰好就是置换矩阵 [14]。因此，求解 LP 松弛就已经能够得到整数最优解。

这也是经典指派问题虽然可以自然地建模为二元整数规划，却仍能在多项式时间内求解的原因之一。

这个例子也有助于理解“**整数线性规划是 NP-hard 的**”这句话的含义。

这句话**不**意味着每一个写成 ILP 形式的优化问题本身都是 NP-hard 的。许多特殊类型的 ILP 具有额外结构，可以在多项式时间内求解。经典指派问题就是一个很明确的反例：它可以写成二元 ILP，但存在多项式时间精确算法。

正确的复杂性结论针对的是数值数据采用通常的有限二进制编码时的**一般 ILP 问题**。一般 ILP 是 NP-hard 的，意思是：若有一个多项式时间算法能够将任意 ILP 实例求解到全局最优，那么它也能在多项式时间内求解 NP-hard 问题。因此，除非 $P=NP$，否则不存在能够求解所有 ILP 实例的多项式时间算法。

所以，其逻辑关系为：

```text
一般 ILP
→ NP-hard

某个可以写成 ILP 的具体问题
→ 可能是 NP-hard 的
→ 也可能属于可以在多项式时间内求解的特殊类别
```

经典指派问题属于后一类。

关于 NP-hard 性、特殊情形，以及一般问题类别与具有结构的特定子类之间的区别，更详细的讨论见：

- [计算复杂性理论](10-computational-complexity-theory.md)

### 2.4 求解带权指派的匈牙利方法⭐⭐⭐

Kuhn 于 1955 年提出了求解指派问题的匈牙利方法 [2]，Munkres 后来进一步完善了算法处理，并确立了它的强多项式性质 [3]。现代改进版本对于稠密情形可以实现 $O(n^3)$ 的复杂度 [14]。

对于方形最小成本矩阵 $C=(c_{ij})$，经典的矩阵解释在思路上按以下步骤进行：

1. 将每一行的所有元素减去该行的最小值；
2. 将每一列的所有元素减去该列的最小值；
3. 寻找一组对应于完整指派的独立零元素；
4. 如果还不能形成完整指派，就用最少的水平线和竖直线覆盖所有零元素；
5. 调整未被覆盖和被重复覆盖的元素，产生更多零元素；
6. 重复上述过程，直到可以选出 $n$ 个独立零元素。

行、列约简保持各个完整指派之间的相对成本不变，而产生新零元素的步骤会逐步显现出一个最优完美匹配 [2,3,8]。

标准的现代最小成本匈牙利算法实现，其运行时间为

$$
O(n^3)
$$

（对于 $n\times n$ 成本矩阵）[14]。

因此，对于经典指派问题，匈牙利算法可以**在多项式时间内找到全局最优解**。

从整数规划的角度看，这一点需要特别强调。经典指派模型可以自然地用二元变量表示，因此它是一个 ILP 模型。尽管如此，多项式时间匈牙利算法的存在直接说明：

> **可以写成 ILP，并不意味着该优化问题就是 NP-hard 的。**

NP-hard 的是**一般 ILP 问题**，并非每一个恰好可以表示为 ILP 的结构化优化问题。

等价地说，一般 ILP 的 NP-hard 性意味着：除非 $P=NP$，否则不存在一个适用于任意 ILP 实例的多项式时间精确算法。这并不妨碍经典指派问题等特定 ILP 子类拥有多项式时间精确算法。

因此，指派问题及匈牙利算法可以作为下面这个错误说法的一个有用反例：

> “所有写成 ILP 的问题都是 NP-hard 的。”

关于一般意义上的复杂性区别，再次参见：

- [计算复杂性理论](10-computational-complexity-theory.md)

下面的 Python 实现返回最小成本和一个最优指派：

```python
def hungarian_min_cost(cost):
    n = len(cost)
    m = len(cost[0])

    if n > m:
        raise ValueError("This implementation assumes n <= m.")

    u = [0] * (n + 1)
    v = [0] * (m + 1)
    p = [0] * (m + 1)
    way = [0] * (m + 1)

    for i in range(1, n + 1):
        p[0] = i
        j0 = 0
        minv = [float("inf")] * (m + 1)
        used = [False] * (m + 1)

        while True:
            used[j0] = True
            i0 = p[j0]
            delta = float("inf")
            j1 = 0

            for j in range(1, m + 1):
                if used[j]:
                    continue

                cur = cost[i0 - 1][j - 1] - u[i0] - v[j]

                if cur < minv[j]:
                    minv[j] = cur
                    way[j] = j0

                if minv[j] < delta:
                    delta = minv[j]
                    j1 = j

            for j in range(m + 1):
                if used[j]:
                    u[p[j]] += delta
                    v[j] -= delta
                else:
                    minv[j] -= delta

            j0 = j1

            if p[j0] == 0:
                break

        while True:
            j1 = way[j0]
            p[j0] = p[j1]
            j0 = j1

            if j0 == 0:
                break

    assignment = [-1] * n
    for j in range(1, m + 1):
        if p[j] != 0:
            assignment[p[j] - 1] = j - 1

    min_cost = -v[0]
    return min_cost, assignment
```

对于两侧数量相等的最大收益问题，可以将每个收益 $c_{ij}$ 替换为 $M-c_{ij}$，从而转化为成本。由于每个可行指派恰好使用 $n$ 个元素，转化后的目标与原目标之间只涉及常数 $nM$。因此，任意固定的 $M$ 都能得到等价的优化问题；如果希望转化后的成本非负，取 $M=\max_{i,j}c_{ij}$ 比较方便。

---

## 3. 二分图匹配与增广路算法⭐⭐⭐

原始资料通过二分图匹配来讲解指派问题。这种方式特别有助于理解可行性、完美匹配、最小顶点覆盖，以及若干图建模应用。

### 3.1 二分图

如果图 $G=(V,E)$ 的顶点集可以划分为两个不相交的集合

$$
V=X\cup Y,\quad X\cap Y=\varnothing,
$$

并且每条边的一个端点在 $X$ 中、另一个端点在 $Y$ 中，那么该图就是**二分图**。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig1.png" alt="二分图" width="250">
</p>

<p align="center">
  顶点集为 X 和 Y 的二分图。根据 [11] 改编并重绘。
</p>

### 3.2 匹配、最大匹配与完美匹配

**匹配**是一个边集，其中任意两条边都没有公共端点。

**最大匹配**是边数最多的匹配。

**完美匹配**是覆盖所有顶点的匹配。

对于满足

$$
|X|=|Y|=n,
$$

的两侧顶点数相等的二分图，一个完美匹配恰好有 $n$ 条边。

下图采用配对来解释。男生和女生构成两个顶点集，一条边表示一对允许的配对。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig2.png" alt="二分图配对图" width="250">
</p>

<p align="center">
  二分图配对图。根据 [11] 改编并重绘。
</p>

最大匹配问题要问的是：

> 在每个人最多参与一对配对的条件下，最多能选出多少对彼此可以配对的人？

从数学上看，这恰好就是二分图中的最大基数匹配问题。

### 3.3 增广路

基于 DFS 的二分图匹配算法，其核心思想是**增广路**。

假设当前已有一个匹配 $M$。

增广路是一条满足以下条件的路径：

- 从一个未匹配顶点出发；
- 在一个未匹配顶点结束；
- 不属于 $M$ 的边和属于 $M$ 的边交替出现。

将这条路径上每条边的匹配与未匹配状态反转后，匹配的大小恰好增加一。

Berge 增广路定理给出了反向判据：一个匹配是最大匹配，当且仅当不存在相对于该匹配的增广路 [14]。这也是所有增广路搜索都失败后可以停止的依据。

这就是常见的“给当前已经匹配的顶点再找一个配对对象”这一解释背后的逻辑。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig3.png" alt="二分图匹配的候选边" width="250">
</p>

<p align="center">
  二分图匹配例子中的候选边。根据 [11] 改编并重绘。
</p>

从思路上看，可以考虑下面这个过程：

1. 尝试将 $B_1$ 与一个可用的邻接顶点匹配；
2. 当 $B_2$ 需要的顶点已被 $B_1$ 占用时，递归地为 $B_1$ 寻找另一个邻接顶点；
3. 如果重新安排成功，就将腾出的顶点分配给 $B_2$；
4. 对其余左侧顶点继续这一过程。

下图展示了这种重新安排的思路。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig4.png" alt="沿增广路重新匹配" width="500">
</p>

<p align="center">
  沿增广路重新匹配的一步。根据 [11] 改编并重绘。
</p>

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig5.png" alt="进一步更新匹配" width="500">
</p>

<p align="center">
  同一例子中匹配的进一步更新。根据 [11] 改编并重绘。
</p>

图 3—5 中的具体过程有助于更清楚地理解递归：

- 先将 $B_1$ 与 $G_2$ 匹配；
- 当 $B_2$ 也需要 $G_2$ 时，递归地尝试将 $B_1$ 移到另一个可用的邻接顶点；
- 由于 $B_1$ 也可以使用 $G_4$，因此将 $B_1$ 改为与 $G_4$ 匹配，再将 $B_2$ 与 $G_2$ 匹配；
- 随后可以将 $B_3$ 与 $G_1$ 匹配；
- 最后，$B_4$ 只能使用 $G_4$。为了腾出 $G_4$，就需要让 $B_1$ 回到 $G_2$，但 $G_2$ 已被 $B_2$ 占用，而它没有其他可选的邻接顶点。

因此，从 $B_4$ 出发的增广路无法到达未匹配的右侧顶点，匹配也就无法继续扩大。本例的最大匹配大小为 **3**。

不同的搜索顺序可能得到不同的最大匹配，但最大基数相同。

具体的绘图顺序并不重要。不变的性质是：每次成功找到增广路后，匹配的基数都会增加一。

### 3.4 基于 DFS 的二分图最大匹配

下面的 Python 版本对应于原始资料中的递归 C++ 实现。

```python
def maximum_bipartite_matching(adj, n_right):
    match_right = [-1] * n_right

    def augment(u, visited):
        for v in adj[u]:
            if visited[v]:
                continue

            visited[v] = True

            if match_right[v] == -1 or augment(match_right[v], visited):
                match_right[v] = u
                return True

        return False

    matching_size = 0

    for u in range(len(adj)):
        visited = [False] * n_right

        if augment(u, visited):
            matching_size += 1

    return matching_size, match_right
```

其中：

- `adj[u]` 存储左侧顶点 $u$ 的右侧邻接顶点；
- `match_right[v]` 存储当前与右侧顶点 $v$ 匹配的左侧顶点；
- `visited[v]` 防止在一次增广搜索中重复探索同一个右侧顶点。

如果要处理 $|X|$ 个左侧顶点，并且每次增广搜索最多扫描所有边，则运行时间为

$$
O(|X||E|).
$$

使用更一般的图记号时，这一复杂度通常写为 $O(VE)$。

这个算法求解的是**无权二分图最大基数匹配**。不要将它与第 2.4 节复杂度为 $O(n^3)$ 的带权匈牙利方法混淆。

---

## 4. 二分图中的最小顶点覆盖⭐⭐⭐

### 4.1 定义

**顶点覆盖**是一个顶点集合，使每条边至少有一个端点在这个集合中。

**最小顶点覆盖**就是包含顶点数最少的顶点覆盖。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig6.png" alt="交替可达性与顶点覆盖" width="500">
</p>

<p align="center">
  利用交替可达性构造最小顶点覆盖。根据 [11] 改编并重绘。
</p>

### 4.2 König 定理⭐⭐⭐

对于任意二分图，

> **最大匹配的大小等于最小顶点覆盖的大小。**

这就是 **König 定理** [12,14]。

如果最大匹配的大小为

$$
\nu(G),
$$

最小顶点覆盖的大小为

$$
\tau(G),
$$

那么，对于二分图，有

$$
\nu(G)=\tau(G).
$$

### 4.3 由最大匹配构造最小顶点覆盖

找到最大匹配后，可以利用交替可达性构造一个最小顶点覆盖。

设 $U$ 为左侧顶点集。

1. 从所有**未匹配的左侧顶点**出发。
2. 从左侧顶点沿**未匹配边**走到右侧。
3. 从右侧顶点沿它的**匹配边**返回左侧。
4. 继续这一过程，直到无法到达新的顶点。

设：

- $Z_X$ 表示到达的左侧顶点；
- $Z_Y$ 表示到达的右侧顶点。

则一个最小顶点覆盖为

$$
(X\setminus Z_X)\cup Z_Y.
$$

对于前面的例子，考虑最大匹配 $\{(B_1,G_4),(B_2,G_2),(B_3,G_1)\}$。未匹配的左侧顶点是 $B_4$。从 $B_4$ 沿交替路径出发，依次到达 $G_4$、$B_1$、$G_2$ 和 $B_2$。因此，到达的左侧顶点为 $\{B_4,B_1,B_2\}$，到达的右侧顶点为 $\{G_4,G_2\}$。

所以，得到的最小顶点覆盖为

$$
\{B_3,G_2,G_4\}.
$$

它的大小为 $3$，恰好等于最大匹配的大小，与 König 定理的结论一致。

这个结果很有用，因为计算最大匹配时的增广路搜索过程还可以用来恢复出最小顶点覆盖。

---

## 5. 二分图匹配的应用⭐⭐⭐

原始资料给出了一些问题，它们乍看不像指派或匹配问题，但经过适当的二分图转换后就变得简单了。

### 5.1 矩阵游戏：行与列的置换

一个代表性题目是**洛谷 P1129 [ZJOI2007] 矩阵游戏**。

考虑一个 $n\times n$ 二元矩阵。

允许的操作为：

- 交换任意两行；
- 交换任意两列。

目标是判断能否通过行、列置换，使主对角线上的所有元素都等于 $1$。

构造一个二分图：

- 左侧顶点 $X_i$ 表示第 $i$ 行；
- 右侧顶点 $Y_j$ 表示第 $j$ 列；
- 如果矩阵元素 $(i,j)$ 等于 $1$，则添加边 $(X_i,Y_j)$。

问题就变为：

> 能否在每一行中选出一个 $1$，并在每一列中也选出一个 $1$？

这恰好就是**完美匹配**是否存在的问题。

行、列交换只是在重新标记行顶点和列顶点，并不会改变底层二分图的邻接结构。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig7.png" alt="矩阵游戏的置换解释" width="500">
</p>

<p align="center">
  行或列的置换可以理解为对二分图某一侧的顶点重新标记。根据 [11] 改编并重绘。
</p>

因此，矩阵游戏可行，当且仅当该二分图的匹配大小为 $n$。

这还与组合数学中的**相异代表系（SDR）**直接相关。对每一行 $i$，设 $S_i$ 为该行中元素为 $1$ 的列所组成的集合。从每行选出一个 $1$，且所选的列互不相同，恰好等价于从每个集合 $S_i$ 中选出一个互不相同的代表元素。用图的语言来说，这就是完美匹配。

下面的 Python 实现对应于原始 C++ 代码：

```python
import sys


def maximum_matching_from_matrix(matrix):
    n = len(matrix)
    match_right = [-1] * n

    def augment(row, visited):
        for col in range(n):
            if matrix[row][col] == 0 or visited[col]:
                continue

            visited[col] = True

            if match_right[col] == -1 or augment(match_right[col], visited):
                match_right[col] = row
                return True

        return False

    matching_size = 0

    for row in range(n):
        visited = [False] * n

        if augment(row, visited):
            matching_size += 1

    return matching_size


def solve():
    data = sys.stdin.read().strip().split()

    if not data:
        return

    it = iter(map(int, data))
    t = next(it)
    answers = []

    for _ in range(t):
        n = next(it)
        matrix = [[next(it) for _ in range(n)] for _ in range(n)]

        if maximum_matching_from_matrix(matrix) == n:
            answers.append("Yes")
        else:
            answers.append("No")

    print("\n".join(answers))


if __name__ == "__main__":
    solve()
```

### 5.2 按压行、列与最小顶点覆盖

一个代表性题目是 **vijos1204，CoVH 之柯南开锁**。

另一个例子使用一个矩形网格，其中一些格子最初处于凸起状态。

一次操作可以按下一整行或一整列。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig8.png" alt="凸起格子的网格表示" width="250">
</p>

<p align="center">
  带有选定格子的网格。根据 [11] 改编并重绘。
</p>

构造一个二分图：

- 每一行对应一个左侧顶点；
- 每一列对应一个右侧顶点；
- 每个凸起格子 $(i,j)$ 对应一条边 $(X_i,Y_j)$。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig9.png" alt="网格的二分图表示" width="250">
</p>

<p align="center">
  行列网格的二分图表示。根据 [11] 改编并重绘。
</p>

按下第 $i$ 行，相当于移除所有与行顶点 $X_i$ 关联的边。

按下第 $j$ 列，相当于移除所有与列顶点 $Y_j$ 关联的边。

因此，要用最少的行、列按压操作处理所有凸起格子，恰好就是一个**最小顶点覆盖**问题。

根据 König 定理，

$$
\text{最少按压次数}=\text{最大匹配大小}.
$$

### 5.3 将骨牌覆盖建模为最大匹配

一个代表性题目是 **TYVJ P1035，棋盘覆盖**。

考虑一个删去了部分格子的 $n\times n$ 棋盘。

一个 $1\times2$ 骨牌可以覆盖两个水平或竖直相邻的格子。

按棋盘的黑白交替方式为格子着色。

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig10.png" alt="棋盘着色" width="250">
</p>

<p align="center">
  棋盘的黑白交替着色。根据 [11] 改编并重绘。
</p>

每一对水平或竖直相邻的格子颜色都不同。因此，每个骨牌始终覆盖：

- 第一类颜色中的一个格子；
- 第二类颜色中的一个格子。

删除不可用的格子后：

<p align="center">
  <img src="../figures/chapter-13/chapter-13-fig11.png" alt="删去部分格子后的棋盘" width="250">
</p>

<p align="center">
  删去部分格子后的棋盘。根据 [11] 改编并重绘。
</p>

构造一个二分图：

- 一侧包含剩余的某一种颜色的所有格子；
- 另一侧包含剩余的另一种颜色的所有格子；
- 如果两个顶点对应的格子水平或竖直相邻，就将它们连边。

每条选中的匹配边对应一个骨牌，并且任意两条匹配边都不会共用同一个格子。

由于每个网格单元最多有四个水平或竖直相邻的格子，所得二分图是稀疏的。因此，对于较大的棋盘，使用邻接表比存储稠密邻接矩阵更合适。

因此，

$$
\text{互不重叠的骨牌的最大数量}=\text{最大匹配大小}.
$$

如果题目要求的是**被覆盖格子的数量**而非骨牌数量，那么答案就是匹配大小的两倍。

一种 Python 实现如下：

```python
import sys


def max_dominoes(n, removed):
    blocked = [[False] * n for _ in range(n)]

    for r, c in removed:
        blocked[r][c] = True

    left_id = {}
    right_id = {}

    for r in range(n):
        for c in range(n):
            if blocked[r][c]:
                continue

            if (r + c) % 2 == 0:
                left_id[(r, c)] = len(left_id)
            else:
                right_id[(r, c)] = len(right_id)

    adj = [[] for _ in range(len(left_id))]
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    for (r, c), u in left_id.items():
        for dr, dc in directions:
            nr = r + dr
            nc = c + dc

            if (nr, nc) in right_id:
                adj[u].append(right_id[(nr, nc)])

    match_right = [-1] * len(right_id)

    def augment(u, visited):
        for v in adj[u]:
            if visited[v]:
                continue

            visited[v] = True

            if match_right[v] == -1 or augment(match_right[v], visited):
                match_right[v] = u
                return True

        return False

    matching_size = 0

    for u in range(len(adj)):
        visited = [False] * len(right_id)

        if augment(u, visited):
            matching_size += 1

    return matching_size


def solve():
    data = sys.stdin.read().strip().split()

    if not data:
        return

    it = iter(map(int, data))
    n = next(it)
    m = next(it)

    removed = []

    for _ in range(m):
        x = next(it) - 1
        y = next(it) - 1
        removed.append((x, y))

    print(max_dominoes(n, removed))


if __name__ == "__main__":
    solve()
```

---

## 6. 广义指派问题（GAP）⭐⭐⭐

### 6.1 带容量约束的最小成本模型

广义指派问题用容量约束替代了经典指派问题的一对一结构。

假设有：

- $m$ 台机器；
- $n$ 项作业；
- 机器 $i$ 的可用资源容量为 $b_i$；
- 机器 $i$ 执行作业 $j$ 时的资源消耗为 $a_{ij}$；
- 机器 $i$ 执行作业 $j$ 时的成本为 $c_{ij}$。

定义

$$
x_{ij}=1
$$

表示将作业 $j$ 指派给机器 $i$；而

$$
x_{ij}=0
$$

对应于未作该指派的情况。

[1,4] 中的最小成本 GAP 模型为

$$
\min \quad \sum_{i=1}^{m}\sum_{j=1}^{n}c_{ij}x_{ij}.
$$

每台机器都必须满足其容量限制：

$$
\sum_{j=1}^{n}a_{ij}x_{ij}\le b_i,\quad i=1,\ldots,m.
$$

每项作业必须恰好指派给一台机器：

$$
\sum_{i=1}^{m}x_{ij}=1,\quad j=1,\ldots,n.
$$

变量为二元变量：

$$
x_{ij}\in\{0,1\},\quad i=1,\ldots,m,\quad j=1,\ldots,n.
$$

这与经典指派模型有本质区别，因为只要不超过容量，一台机器就可以接收多项作业。

### 6.2 最大收益变体

另一种常见模型将机器视为箱子，将作业视为物品 [5,7]。

设：

- $t_i$ 为箱子 $i$ 的容量；
- $w_{ij}$ 为将物品 $j$ 分配给箱子 $i$ 时占用的重量；
- $p_{ij}$ 为该分配带来的收益。

则允许不分配部分物品的最大收益 GAP 可以写为

$$
\max \quad \sum_{i=1}^{m}\sum_{j=1}^{n}p_{ij}x_{ij}.
$$

容量约束：

$$
\sum_{j=1}^{n}w_{ij}x_{ij}\le t_i,\quad i=1,\ldots,m.
$$

每个物品至多分配给一个箱子：

$$
\sum_{i=1}^{m}x_{ij}\le1,\quad j=1,\ldots,n.
$$

二元限制：

$$
x_{ij}\in\{0,1\},\quad i=1,\ldots,m,\quad j=1,\ldots,n.
$$

如果要求分配所有物品，则将不等式替换为

$$
\sum_{i=1}^{m}x_{ij}=1.
$$

因此，**GAP** 这个名称用于一些密切相关的最小化和最大化模型。具体的分配要求应始终明确说明。

### 6.3 为什么 GAP 难以求解

广义指派问题是 NP-hard 的 [4,5,7]。

经典指派问题只有一对一匹配约束。GAP 还引入了与机器相关的资源消耗以及容量限制。

这些容量约束将许多指派决策耦合在一起，破坏了使经典指派问题能够在多项式时间内求解的简单完美匹配结构。

这体现了一条更普遍的规律：

> **看似很小的建模变化，也可能彻底改变计算复杂性。**

### 6.4 近似算法

由于 GAP 是 NP-hard 的，近似算法和启发式算法对于大规模实例很重要。

对于最大化 GAP，基于 LP 的近似方法可以给出较强的常数因子保证。具体而言，Fleischer、Goemans、Mirrokni 和 Sviridenko 针对标准最大化 GAP 给出了 $1-1/e$ 近似算法 [5]。

原始资料还介绍了 Cohen、Katzir 和 Raz [6] 的剩余收益框架，针对的是不要求分配所有物品的版本。

假设单个背包问题有一个 $\alpha$ 近似算法 `ALG`，其中 $\alpha\ge1$，并对最大化问题采用如下约定：

$$
\text{OPT}\le\alpha\cdot\text{ALG}.
$$

他们的框架可以为 GAP 得到

$$
1+\alpha
$$

近似 [6]。特别地，在这个组合算法框架中，使用近似比为 $1+\varepsilon$ 的背包 FPTAS，可以得到 $2+\varepsilon$ 近似。

### 6.5 剩余收益贪心框架

设 $T[i]$ 表示当前暂时分配给物品 $i$ 的箱子。

取

$$
T[i]=-1
$$

表示物品 $i$ 当前尚未分配。

在处理箱子 $j$ 的迭代中，定义剩余收益 $P_j[i]$。

如果物品 $i$ 当前尚未分配，则

$$
P_j[i]=p_{ij}.
$$

如果物品 $i$ 当前已分配给箱子 $k$，则

$$
P_j[i]=p_{ij}-p_{ik}.
$$

因此，剩余收益衡量的是将物品 $i$ 移到当前箱子所带来的净改善。

框架如下：

```text
对每个物品 i，初始化 T[i] = -1。

对每个箱子 j：
    1. 构造剩余收益函数 P_j。
    2. 对箱子 j 调用背包近似算法 ALG。
    3. 设 S_j 为选中的物品集合。
    4. 对 S_j 中的每个物品 i，令 T[i] = j。
```

后续迭代可能改变暂时的分配结果，因为只要能够带来足够的剩余收益，就可以将物品重新分配到另一个箱子。

这一方法揭示了 GAP 与第 12 篇所讨论的背包问题之间直接的算法联系。

---

## 7. 经典指派与广义指派的比较⭐⭐⭐

| 性质 | 经典指派问题 | 广义指派问题 |
| :---: | :--- | :--- |
| 基本结构 | 一对一指派 | 带容量约束的指派 |
| 每个执行者接收的作业数 | 两侧数量相等的模型中恰好为一项 | 可以有多项 |
| 作业指派要求 | 每项作业恰好对应一个执行者 | 根据具体变体，恰好对应一个或至多对应一个 |
| 主要图解释 | 带权二分图完美匹配 | 类似多背包的指派 |
| 标准精确方法 | 匈牙利 / Kuhn-Munkres 方法 | MILP、分支定界、分支割、分解等 |
| 典型复杂性 | 多项式 | NP-hard |

这不仅仅是术语上的区别。底层组合结构从完美匹配多胞体变成了带容量约束的装填与指派模型。

---

## 8. 要点总结⭐⭐⭐

1. 经典指派问题是一对一的资源分配问题。
2. 它自然的二元模型等价于二分图中的带权完美匹配问题。
3. 带权匈牙利 / Kuhn-Munkres 方法可以在多项式时间内求得经典指派问题的全局最优解，通常的复杂度为 $O(n^3)$。
4. 对于“所有能够建模为 ILP 的优化问题都是 NP-hard 的”这一说法，经典指派问题是一个重要反例。
5. 一般 ILP 是 NP-hard 的，但具有特殊结构的 ILP 子类仍可能存在多项式时间精确算法。
6. 无权二分图最大基数匹配与带权指派有关，但不能混为一谈。
7. DFS 增广路算法不断寻找能够使匹配大小增加一的交替路径。
8. König 定理指出，在二分图中，最大匹配的大小等于最小顶点覆盖的大小。
9. 矩阵置换、行列覆盖和骨牌放置问题都可以转化为二分图匹配或顶点覆盖问题。
10. GAP 引入容量约束，允许一台机器或一个箱子接收多项作业或多个物品。
11. GAP 是 NP-hard 的，因此精确 MILP 方法、近似算法和启发式算法都很重要。
12. 背包算法与 GAP 的近似方法有直接联系。

---

## 参考文献

1. Sun, Xiaoling, and Duan Li. *Integer Programming*. Beijing: Science Press, 2010. ISBN: 978-7-03-029380-0.（孙小玲、李端：《整数规划》，北京：科学出版社，2010年，ISBN：978-7-03-029380-0）
2. Kuhn, H. W. “The Hungarian Method for the Assignment Problem.” *Naval Research Logistics Quarterly* 2(1-2), 1955, 83-97. DOI: 10.1002/nav.3800020109.
3. Munkres, James. “Algorithms for the Assignment and Transportation Problems.” *Journal of the Society for Industrial and Applied Mathematics* 5(1), 1957, 32-38. DOI: 10.1137/0105003.
4. Shmoys, David B., and Éva Tardos. “An Approximation Algorithm for the Generalized Assignment Problem.” *Mathematical Programming* 62, 1993, 461-474. DOI: 10.1007/BF01585178.
5. Fleischer, Lisa, Michel X. Goemans, Vahab S. Mirrokni, and Maxim Sviridenko. “Tight Approximation Algorithms for Maximum General Assignment Problems.” *Proceedings of the Seventeenth Annual ACM-SIAM Symposium on Discrete Algorithms (SODA)*, 2006, 611-620. DOI: 10.1145/1109557.1109624.
6. Cohen, Reuven, Liran Katzir, and Danny Raz. “An Efficient Approximation for the Generalized Assignment Problem.” *Information Processing Letters* 100(4), 2006, 162-166. DOI: 10.1016/j.ipl.2006.06.003.
7. “Generalized Assignment Problem.” *Wikipedia*. https://en.wikipedia.org/wiki/Generalized_assignment_problem.
8. “Assignment Problem: Meaning, Methods and Variations | Operations Research.” *Engineering Notes*. https://www.engineeringenotes.com/project-management-2/operations-research/assignment-problem-meaning-methods-and-variations-operations-research/15652.
9. SimyHsu. “Hungarian Algorithm.” *CSDN Blog*. https://blog.csdn.net/u014754127/article/details/78086014.（SimyHsu：《Hungarian Algorithm匈牙利算法》，CSDN博客）
10. Yinshi Mowen Qiancheng. “Bipartite Matching — Hungarian Algorithm (Time Complexity O(nm)).” *CSDN Blog*. https://blog.csdn.net/weixin_40477002/article/details/122799390.（银时莫问前程：《二分图匹配——匈牙利算法（时间复杂度O(nm)）》，CSDN博客）
11. Pecco. “Algorithm Study Notes (5): Hungarian Algorithm.” *Zhihu Column*. https://zhuanlan.zhihu.com/p/96229700.（Pecco：《算法学习笔记(5)：匈牙利算法》，知乎专栏）
12. Matrix67. “König's Theorem for Maximum Matching in Bipartite Graphs and Its Proof.” *Matrix67 Blog*. http://www.matrix67.com/blog/archives/116.（Matrix67：《二分图最大匹配的König定理及其证明》，Matrix67博客）
13. “Assignment Problem.” *Wikipedia*. https://en.wikipedia.org/wiki/Assignment_problem.
14. Burkard, Rainer E., Mauro Dell'Amico, and Silvano Martello. *Assignment Problems*. Philadelphia: Society for Industrial and Applied Mathematics (SIAM), 2009. ISBN: 978-0-89871-663-4. DOI: 10.1137/1.9781611972238.

---

## 建议后续阅读

接下来最相关的内容是：

1. **网络流与最小费用流**  
   二分图匹配和指派都可以用网络流模型来表述，为理解增广路、容量和指派成本提供一个更广泛的框架。

2. **全幺模性与整数多面体**  
   有助于理解为什么经典指派问题的 LP 松弛本身就具有整数极点。

3. **广义指派算法**  
   进一步学习 GAP 的精确分支定界方法、拉格朗日松弛、局部搜索和近似算法。

4. **匹配理论**  
   将本篇的思想扩展到 Hall 定理、带权匹配、非二分图匹配、花算法以及更深入的结构性结论。
