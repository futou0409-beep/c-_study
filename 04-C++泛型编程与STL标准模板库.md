# 04 · C++ 泛型编程与 STL 标准模板库

> **本章覆盖路线知识点**：
> - 泛型编程：函数模板、类模板
> - 顺序容器：`vector`、`string`、`deque`、`list`
> - 容器适配器：`stack`、`queue`、`priority_queue`
> - 有序关联容器：`set`（`multiset`）、`map`（`multimap`）
> - 无序哈希容器：`unordered_set`、`unordered_map`
> - 补充必备：常用 `<algorithm>` 算法与迭代器失效避坑

---

## 1. 泛型编程：函数模板与类模板

**泛型编程**的核心思想是把“类型”也当作参数，一份代码适配多种数据类型。

### 1.1 函数模板
```cpp
#include <iostream>
using namespace std;

template <typename T>
T myMax(const T& a, const T& b) {
    return (a > b) ? a : b;
}

int main() {
    cout << myMax(3, 5) << "\n";           // 自动类型推导: int -> 5
    cout << myMax<double>(3.5, 2) << "\n"; // 显式指定类型（允许隐式转换）-> 3.5
    return 0;
}
```
> **注意**：普通函数可以发生隐式类型转换；函数模板自动推导时**不会**做隐式转换（如 `myMax(3, 2.5)` 会编译报错，除非显式指定 `myMax<double>`）。

### 1.2 类模板
```cpp
template <typename K, typename V>
class PairBox {
public:
    K key;
    V value;
    PairBox(K k, V v) : key(k), value(v) {}
    void print() const { cout << key << ": " << value << "\n"; }
};

// 使用类模板必须显式指定类型（C++17 起支持 CTAD 自动推导）
PairBox<string, int> box("Alice", 98);
```
> **提示**：类模板的成员函数如果写在类外，**通常和类定义放在同一个 `.h` / `.hpp` 文件中**，否则容易出现链接错误。

---

## 2. STL 核心容器全览（复杂度与场景对照表）

| 容器 | 底层结构 | 随机访问 | 头插/尾插 | 中间插删 | 查找 | 是否有序 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `vector` | 动态连续数组 | $O(1)$ | 头 $O(N)$ / 尾均摊 $O(1)$ | $O(N)$ | $O(N)$ | 按插入顺序 |
| `deque` | 分段连续数组 | $O(1)$ | **头尾均 $O(1)$** | $O(N)$ | $O(N)$ | 按插入顺序 |
| `list` | 双向链表 | 不支持 | **头尾均 $O(1)$** | **$O(1)$**（已知迭代器） | $O(N)$ | 按插入顺序 |
| `stack` / `queue` | 默认封装 `deque` | 不支持 | 仅栈顶/队尾 $O(1)$ | 不支持 | 不支持 | LIFO / FIFO |
| `priority_queue` | 二叉堆（基于 `vector`） | 不支持 | 插入 $O(\log N)$ | 仅弹出堆顶 $O(\log N)$ | 取极值 $O(1)$ | 堆序（默认大顶堆） |
| `set` / `map` | 红黑树（平衡 BST） | 不支持 | 插入 $O(\log N)$ | 删除 $O(\log N)$ | **$O(\log N)$** | **自动升序** |
| `unordered_set` / `unordered_map` | 哈希表（拉链法） | 不支持 | 平均 $O(1)$ | 平均 $O(1)$ | **平均 $O(1)$** | 无序 |

---

## 3. 顺序容器详解：`vector`、`string`、`deque`、`list`

### 3.1 `vector`（刷题与工程使用率第一）
```cpp
#include <vector>
vector<int> v1;                  // 空数组
vector<int> v2(5, 10);           // 5 个 10
vector<vector<int>> mat(3, vector<int>(4, 0)); // 3x4 全 0 二维数组

v1.push_back(1);
v1.emplace_back(2);              // 原地构造，通常比 push_back 略快
v1.pop_back();                   // 尾删
v1.reserve(1000);                // 预分配容量，避免频繁扩容拷贝
v1.resize(10, -1);               // 改变实际元素个数为 10，多余补 -1
```

### 3.2 `string`（字符串神器）
```cpp
#include <string>
string s = "hello world";
s += "!";                        // 拼接
string sub = s.substr(6, 5);     // 从下标 6 开始截取 5 个字符 -> "world"
size_t pos = s.find("world");    // 查找，找不到返回 string::npos
if (pos != string::npos) { /* 找到了 */ }
int num = stoi("12345");         // 字符串转 int（还有 stoll, stod）
string str = to_string(3.14);    // 数值转字符串
```

### 3.3 `deque`（双端队列）与 `list`（双向链表）
- **`deque`**：支持 `push_front` / `pop_front` / `push_back` / `pop_back` 且支持 `d[i]` 下标访问，是单调队列和滑动窗口的手写/底层常客。
- **`list`**：任意位置插入删除 $O(1)$，但不支持 `[]` 下标访问，遍历需用迭代器，且注意自带 `l.sort()`（因为全局 `std::sort` 需要随机访问迭代器）。

---

## 4. 容器适配器：`stack`、`queue`、`priority_queue`

```cpp
#include <stack>
#include <queue>

// 1. 栈 (LIFO)
stack<int> st;
st.push(10); st.push(20);
int topVal = st.top(); // 20
st.pop();

// 2. 队列 (FIFO)
queue<int> q;
q.push(1); q.push(2);
int frontVal = q.front(); // 1
q.pop();

// 3. 优先队列（默认大顶堆：最大值在堆顶）
priority_queue<int> maxHeap;
// 小顶堆写法（极其常用！如 Dijkstra 最短路）：
priority_queue<int, vector<int>, greater<int>> minHeap;

// 自定义结构体排序（注意：优先队列的比较逻辑与 sort 相反！）
struct Node {
    int id, dist;
    bool operator<(const Node& other) const {
        return dist > other.dist; // dist 小的优先级高（小顶堆）
    }
};
priority_queue<Node> pq;
```

---

## 5. 关联容器：`set`、`map`、`unordered_set`、`unordered_map`

### 5.1 有序容器 `set` 与 `map`（红黑树）
- `set<T>`：集合，**自动去重 + 升序排列**。支持 `s.lower_bound(x)`（二分找第一个 $\ge x$ 的元素）。
- `multiset<T>`：允许重复元素的有序集合。注意 **`ms.erase(val)` 会删除所有等于 `val` 的元素**；只删一个请用 `ms.erase(ms.find(val))`！
- `map<K, V>`：键值对映射，按键自动升序。
  > **避坑**：用 `mp[key]` 查询不存在的键时，**会自动插入一个默认值的键值对**！只想判断是否存在请用 `mp.count(key)` 或 `mp.find(key) != mp.end()`。

```cpp
#include <map>
#include <set>

map<string, int> scores;
scores["Alice"] = 95;
scores.emplace("Bob", 88);

// C++17 结构化绑定遍历 map（优雅！）
for (const auto& [name, score] : scores) {
    cout << name << " -> " << score << "\n";
}
```

### 5.2 无序容器 `unordered_set` 与 `unordered_map`（哈希表）
- 用法与 `set`/`map` 几乎一致，平均查找/插入复杂度 **$O(1)$**，但**元素无序**，且不支持 `lower_bound`。
- **竞赛避坑**：在 CodeForces 等比赛中，标准 `unordered_map` 可能被特殊数据卡成 $O(N)$（哈希碰撞攻击），竞赛遇到卡常时可自定义哈希函数或改用 `map`。
- **自定义结构体作 key**：`set`/`map` 需要定义 `<` 运算符；`unordered_set`/`unordered_map` 需要定义 `==` 运算符和哈希仿函数。

---

## 6. 常用 `<algorithm>` 算法与迭代器避坑

### 6.1 刷题必备标准算法
```cpp
#include <algorithm>
#include <numeric> // accumulate, iota

vector<int> a = {3, 1, 4, 1, 5, 9};

// 1. 排序（升序 / 降序 / 自定义）
sort(a.begin(), a.end());
sort(a.begin(), a.end(), greater<int>());
sort(a.begin(), a.end(), [](int x, int y) { return x > y; }); // Lambda 表达式

// 2. 去重经典三连（先排序，再 unique 把重复项移到末尾，最后 erase）
sort(a.begin(), a.end());
a.erase(unique(a.begin(), a.end()), a.end());

// 3. 有序数组二分查找（必须先有序！）
bool exists = binary_search(a.begin(), a.end(), 4);
auto it1 = lower_bound(a.begin(), a.end(), 4); // 第一个 >= 4 的迭代器
auto it2 = upper_bound(a.begin(), a.end(), 4); // 第一个 > 4 的迭代器

// 4. 反转、全排列、求和
reverse(a.begin(), a.end());
int sum = accumulate(a.begin(), a.end(), 0); // 初始值如果是 long long 写 0LL！
// next_permutation(a.begin(), a.end());     // 生成下一个字典序排列
```

### 6.2 迭代器失效避坑（面试高频！）
在遍历容器时直接调用 `erase` 会导致当前迭代器失效。**正确删除姿势**：
```cpp
// 删除 vector 或 map 中所有偶数的安全写法：
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) {
        it = v.erase(it); // erase 返回下一个有效元素的迭代器
    } else {
        ++it;
    }
}
```

---

## 本章课后必做练习

1. **词频统计器**：读取一段英文句子，使用 `unordered_map<string, int>` 统计每个单词出现的次数，再把结果放进 `vector<pair<string, int>>`，使用 `sort` + Lambda 按出现次数从高到低排序输出。
2. **模板动态数组**：用类模板实现一个简化的 `MyVector<T>`，支持 `push_back`、`pop_back`、`operator[]`、`size()` 与自动 2 倍扩容。
3. **Top-K 问题**：给定 $N$ 个整数，使用 `priority_queue`（小顶堆）在 $O(N \log K)$ 时间内找出前 $K$ 大的数。
