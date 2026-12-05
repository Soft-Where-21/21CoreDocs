# 20 第二十章 van Emde Boas树

# 第二十章 van Emde Boas树（修正版）

### 一、20.1 基本方法

#### 核心概念

van Emde Boas树（简称vEB树）是一种**高效的有序集合数据结构**，专门用于处理**整数关键字**（范围为$0 \sim u-1$，$u=2^k$，k为整数），核心优势：
- 支持**前驱（PREDECESSOR）、后继（SUCCESSOR）、插入、删除、查找**操作，时间复杂度均为$O(\log\log u)$；
- 远优于平衡二叉查找树（$O(\log n)$）和斐波那契堆（$O(\log n)$），适用于关键字范围固定且较大的场景（如网络路由、内存管理）；
- 核心思想：**分治+递归**，将关键字范围$u$划分为$\sqrt{u}$个大小为$\sqrt{u}$的子块，通过“摘要结构”快速定位目标子块，再递归处理子块。

#### 关键术语

1. **全域大小u**：关键字的取值范围为$0 \sim u-1$，要求$u=2^k$（k为整数，如$u=16=2^4$）；
2. **高半部分（high）**：对于关键字$x$，$high(x) = \lfloor x / \sqrt{u} \rfloor$，表示$x$所属的子块索引；
3. **低半部分（low）**：$low(x) = x \mod \sqrt{u}$，表示$x$在子块内的偏移；
4. **簇（cluster）**：每个子块称为一个簇，共$\sqrt{u}$个簇，每个簇的大小为$\sqrt{u}$；
5. **摘要（summary）**：一个小型vEB结构，用于记录哪些簇非空（摘要的全域大小为$\sqrt{u}$）。

#### 数学基础

- 定义$\sqrt[u]{ } = 2^{\lfloor \log_2 u / 2 \rfloor}$（下平方根），$\sqrt[^+]{u} = 2^{\lceil \log_2 u / 2 \rceil}$（上平方根）；
- 当$u=2^k$时：
    - 若k为偶数：$\sqrt[u]{ } = \sqrt[^+]{u} = 2^{k/2}$；
    - 若k为奇数：$\sqrt[u]{ } = 2^{(k-1)/2}$，$\sqrt[^+]{u} = 2^{(k+1)/2}$；
- 补充：通过位运算替代浮点数对数计算，避免精度误差。

#### 时间复杂度推导

vEB树操作的递归式为 $T(u) = T(\sqrt{u}) + O(1)$，令 $k = \log_2 u$，则 $T(2^k) = T(2^{k/2}) + O(1)$，递归展开得 $T(2^k) = O(\log k) = O(\log\log u)$，因此所有核心操作时间复杂度为$O(\log\log u)$。

#### 工程应用与优缺点

- **应用场景**：
    - 网络路由：快速查找IP地址的后继/前驱，实现路由表的高效匹配；
    - 内存管理：管理连续的内存块地址，快速分配/释放指定范围的内存；
- **优点**：操作时间复杂度极低（$O(\log\log u)$），适合关键字范围固定且较大的场景；
- **缺点**：空间复杂度为$O(u)$，需预分配全域大小的内存，不适用于$u$极大（如$2^{64}$）的场景。

### 二、20.2 递归结构

#### 20.2.1 原型van Emde Boas结构（proto-vEB）

原型vEB是vEB树的基础版本，不存储“最小/最大关键字”优化，仅体现递归分治思想，修正后补充内存释放、关键字合法性校验，修复基础场景逻辑错误。

#### 原型vEB结构定义

```c
#include<stdio.h>
#include<stdlib.h>
#include<math.h>
#include<limits.h>

// 计算log2(u)（u是2的幂），避免浮点数精度误差
int log2_pow2(int u) {
    if (u < 1) return -1;
    int k = 0;
    while (u > 1) {
        u >>= 1;
        k++;
    }
    return k;
}

// 计算下平方根：sqrt(u) = 2^(floor(log2(u)/2))
int lower_sqrt(int u) {
    int k = log2_pow2(u);
    return 1 << (k / 2); // 2^k 等价于 1<<k
}

// 计算上平方根：sqrt+(u) = 2^(ceil(log2(u)/2))
int upper_sqrt(int u) {
    int k = log2_pow2(u);
    return 1 << ((k + 1) / 2);
}

// 计算high(x)：x所属的簇索引
int high(int x, int u) {
    return x / lower_sqrt(u);
}

// 计算low(x)：x在簇内的偏移
int low(int x, int u) {
    return x % lower_sqrt(u);
}

// 计算索引：由簇索引和偏移恢复原关键字
int index(int cluster, int offset, int u) {
    return cluster * lower_sqrt(u) + offset;
}

// 原型van Emde Boas结构（修正：标记数组作为成员，避免全局共享）
typedef struct ProtoVEB {
    int u;                      // 全域大小（u=2^k）
    struct ProtoVEB *summary;   // 摘要结构（记录非空簇）
    struct ProtoVEB **cluster;  // 簇数组（共sqrt(u)个簇）
    int *mark;                  // 成员标记数组：mark[x]=1表示存在，0表示不存在
} ProtoVEB;
```

#### 原型vEB结构的创建与销毁

```c
// 创建原型vEB结构
ProtoVEB* proto_veb_create(int u) {
    // 合法性校验：u必须是2的幂且≥1
    if (u < 1 || (u & (u - 1)) != 0) {
        fprintf(stderr, "Error: u must be a power of 2 and ≥1\n");
        return NULL;
    }

    ProtoVEB *veb = (ProtoVEB*)malloc(sizeof(ProtoVEB));
    if (!veb) {
        perror("malloc failed");
        return NULL;
    }
    veb->u = u;
    veb->mark = (int*)calloc(u, sizeof(int)); // 初始化标记数组为0
    if (!veb->mark) {
        perror("calloc failed");
        free(veb);
        return NULL;
    }

    if (u == 1) { // 基础情况：u=1，无簇和摘要
        veb->summary = NULL;
        veb->cluster = NULL;
        return veb;
    }

    int sqrt_plus_u = upper_sqrt(u);
    int sqrt_u = lower_sqrt(u);

    // 创建摘要结构（全域大小为sqrt+(u)）
    veb->summary = proto_veb_create(sqrt_plus_u);
    if (!veb->summary) {
        free(veb->mark);
        free(veb);
        return NULL;
    }
    // 创建簇数组（共sqrt+(u)个簇，每个簇的全域大小为sqrt(u)）
    veb->cluster = (ProtoVEB**)malloc(sizeof(ProtoVEB*) * sqrt_plus_u);
    if (!veb->cluster) {
        free(veb->mark);
        free(veb->summary);
        free(veb);
        return NULL;
    }
    for (int i = 0; i < sqrt_plus_u; i++) {
        veb->cluster[i] = proto_veb_create(sqrt_u);
        if (!veb->cluster[i]) {
            // 回滚已分配的簇
            for (int j = 0; j < i; j++) {
                free(veb->cluster[j]->mark);
                free(veb->cluster[j]);
            }
            free(veb->cluster);
            free(veb->mark);
            free(veb->summary);
            free(veb);
            return NULL;
        }
    }
    return veb;
}

// 销毁原型vEB结构（递归释放内存）
void proto_veb_destroy(ProtoVEB *veb) {
    if (!veb) return;

    // 释放标记数组
    free(veb->mark);

    // 递归销毁簇
    if (veb->cluster) {
        int sqrt_plus_u = upper_sqrt(veb->u);
        for (int i = 0; i < sqrt_plus_u; i++) {
            proto_veb_destroy(veb->cluster[i]);
        }
        free(veb->cluster);
    }

    // 递归销毁摘要
    proto_veb_destroy(veb->summary);

    free(veb);
}
```

#### 20.2.2 原型vEB结构上的操作（修正逻辑错误+增加合法性校验）

#### 1. 成员查询（MEMBER）

```c
// 原型vEB成员查询：判断x是否在集合中（O(log log u)）
int proto_veb_member(ProtoVEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        return 0;
    }
    if (veb->u == 1) { // 基础情况：u=1，直接查mark[0]
        return veb->mark[x];
    } else {
        // 递归查询x所属簇的low(x)位置
        return proto_veb_member(veb->cluster[high(x, veb->u)], low(x, veb->u));
    }
}
```

#### 2. 最小/最大关键字查询

```c
// 原型vEB查找最小关键字（基础情况）
int proto_veb_minimum(ProtoVEB *veb) {
    if (!veb) return -1;
    if (veb->u == 1) {
        return veb->mark[0] ? 0 : -1; // -1表示无元素
    }

    int sqrt_plus_u = upper_sqrt(veb->u);
    // 遍历摘要，找第一个非空簇
    for (int i = 0; i < sqrt_plus_u; i++) {
        int min_in_cluster = proto_veb_minimum(veb->cluster[i]);
        if (min_in_cluster != -1) {
            return index(i, min_in_cluster, veb->u);
        }
    }
    return -1;
}

// 原型vEB查找最大关键字（基础情况）
int proto_veb_maximum(ProtoVEB *veb) {
    if (!veb) return -1;
    if (veb->u == 1) {
        return veb->mark[0] ? 0 : -1;
    }

    int sqrt_plus_u = upper_sqrt(veb->u);
    // 逆序遍历摘要，找最后一个非空簇
    for (int i = sqrt_plus_u - 1; i >= 0; i--) {
        int max_in_cluster = proto_veb_maximum(veb->cluster[i]);
        if (max_in_cluster != -1) {
            return index(i, max_in_cluster, veb->u);
        }
    }
    return -1;
}
```

#### 3. 后继查询（SUCCESSOR）

```c
// 原型vEB后继查询：找大于x的最小关键字（O(log log u)）
int proto_veb_successor(ProtoVEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        return -1;
    }
    if (veb->u == 1) { // 基础情况：u=1，无后继
        return -1;
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 步骤1：在x所属簇内找后继
    int succ_in_cluster = proto_veb_successor(veb->cluster[h], l);
    if (succ_in_cluster != -1) {
        return index(h, succ_in_cluster, veb->u);
    }

    // 步骤2：找x所属簇之后的第一个非空簇
    int succ_cluster = proto_veb_successor(veb->summary, h);
    if (succ_cluster == -1) {
        return -1;
    }

    // 步骤3：找该簇的最小关键字
    int min_in_succ_cluster = proto_veb_minimum(veb->cluster[succ_cluster]);
    return index(succ_cluster, min_in_succ_cluster, veb->u);
}
```

#### 4. 前驱查询（PREDECESSOR）

```c
// 原型vEB前驱查询：找小于x的最大关键字（O(log log u)）
int proto_veb_predecessor(ProtoVEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        return -1;
    }
    if (veb->u == 1) { // 基础情况：u=1，无前驱
        return -1;
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 步骤1：在x所属簇内找前驱
    int pred_in_cluster = proto_veb_predecessor(veb->cluster[h], l);
    if (pred_in_cluster != -1) {
        return index(h, pred_in_cluster, veb->u);
    }

    // 步骤2：找x所属簇之前的最后一个非空簇
    int pred_cluster = proto_veb_predecessor(veb->summary, h);
    if (pred_cluster == -1) {
        return -1;
    }

    // 步骤3：找该簇的最大关键字
    int max_in_pred_cluster = proto_veb_maximum(veb->cluster[pred_cluster]);
    return index(pred_cluster, max_in_pred_cluster, veb->u);
}
```

#### 5. 插入/删除操作

```c
// 原型vEB插入操作（O(log log u)）
void proto_veb_insert(ProtoVEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        fprintf(stderr, "Error: invalid x or veb is NULL\n");
        return;
    }
    if (veb->u == 1) { // 基础情况：u=1，标记x存在
        veb->mark[x] = 1;
        return;
    }

    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 递归插入到所属簇
    proto_veb_insert(veb->cluster[h], l);
    // 标记摘要中该簇非空
    proto_veb_insert(veb->summary, h);
}

// 原型vEB删除操作（O(log log u)）
void proto_veb_delete(ProtoVEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        fprintf(stderr, "Error: invalid x or veb is NULL\n");
        return;
    }
    if (veb->u == 1) { // 基础情况：u=1，标记x不存在
        veb->mark[x] = 0;
        return;
    }

    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 递归删除所属簇中的x
    proto_veb_delete(veb->cluster[h], l);

    // 检查该簇是否为空，若为空则删除摘要中的标记（优化：缓存结果）
    VEB *cluster_h = veb->cluster[h];
    int is_cluster_empty = (proto_veb_minimum(cluster_h) == -1);
    if (is_cluster_empty) {
        proto_veb_delete(veb->summary, h);
    }
}
```

### 三、20.3 van Emde Boas树及其操作

标准vEB树在原型vEB基础上增加了**min、max**属性，无需额外标记数组，且优化了操作效率（避免递归查询空簇），修正基础场景逻辑错误，补充内存释放、合法性校验。

#### 20.3.1 van Emde Boas树（标准vEB）

#### 结构定义

```c
// 标准van Emde Boas树结构
typedef struct VEB {
    int u;                      // 全域大小（u=2^k）
    int min;                    // 集合中的最小关键字（-1表示空）
    int max;                    // 集合中的最大关键字（-1表示空）
    struct VEB *summary;        // 摘要结构
    struct VEB **cluster;       // 簇数组
} VEB;
```

#### 标准vEB树的创建与销毁

```c
// 创建标准vEB树
VEB* veb_create(int u) {
    // 合法性校验：u必须是2的幂且≥1
    if (u < 1 || (u & (u - 1)) != 0) {
        fprintf(stderr, "Error: u must be a power of 2 and ≥1\n");
        return NULL;
    }

    VEB *veb = (VEB*)malloc(sizeof(VEB));
    if (!veb) {
        perror("malloc failed");
        return NULL;
    }
    veb->u = u;
    veb->min = -1; // -1表示空
    veb->max = -1;

    if (u == 1) { // 基础情况：u=1，无簇和摘要
        veb->summary = NULL;
        veb->cluster = NULL;
        return veb;
    }

    int sqrt_u = lower_sqrt(u);
    int sqrt_plus_u = upper_sqrt(u);

    // 创建摘要结构
    veb->summary = veb_create(sqrt_plus_u);
    if (!veb->summary) {
        free(veb);
        return NULL;
    }
    // 创建簇数组
    veb->cluster = (VEB**)malloc(sizeof(VEB*) * sqrt_plus_u);
    if (!veb->cluster) {
        free(veb->summary);
        free(veb);
        return NULL;
    }
    for (int i = 0; i < sqrt_plus_u; i++) {
        veb->cluster[i] = veb_create(sqrt_u);
        if (!veb->cluster[i]) {
            // 回滚已分配的簇
            for (int j = 0; j < i; j++) {
                free(veb->cluster[j]);
            }
            free(veb->cluster);
            free(veb->summary);
            free(veb);
            return NULL;
        }
    }
    return veb;
}

// 销毁标准vEB树（递归释放内存）
void veb_destroy(VEB *veb) {
    if (!veb) return;

    // 递归销毁簇
    if (veb->cluster) {
        int sqrt_plus_u = upper_sqrt(veb->u);
        for (int i = 0; i < sqrt_plus_u; i++) {
            veb_destroy(veb->cluster[i]);
        }
        free(veb->cluster);
    }

    // 递归销毁摘要
    veb_destroy(veb->summary);

    free(veb);
}
```

#### 20.3.2 van Emde Boas树的操作（修正逻辑+优化效率）

#### 1. 空集判断

```c
// 判断vEB树是否为空
int veb_is_empty(VEB *veb) {
    return !veb || veb->min == -1;
}
```

#### 2. 插入操作（核心优化）

```c
// 辅助函数：插入关键字到非空vEB树
void veb_insert_aux(VEB *veb, int x) {
    if (!veb || x < 0 || x >= veb->u) return;
    if (veb->min == veb->max) { // 集合中只有一个元素
        return;
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    if (veb->cluster[h]->min == -1) { // 该簇为空
        // 标记摘要中该簇非空
        veb_insert(veb->summary, h);
        // 插入到簇中（直接设为min/max）
        veb->cluster[h]->min = l;
        veb->cluster[h]->max = l;
    } else {
        // 递归插入到簇中
        veb_insert_aux(veb->cluster[h], l);
    }

    // 更新max
    if (x > veb->max) {
        veb->max = x;
    }
}

// 标准vEB插入操作（O(log log u)）
void veb_insert(VEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        fprintf(stderr, "Error: invalid x or veb is NULL\n");
        return;
    }
    if (veb->min == -1) { // 集合为空，直接设为min/max
        veb->min = x;
        veb->max = x;
        return;
    }

    // 若x比min小，交换x和min（保证min始终最小）
    if (x < veb->min) {
        int temp = x;
        x = veb->min;
        veb->min = temp;
    }

    veb_insert_aux(veb, x);
}
```

#### 3. 成员查询

```c
// 标准vEB成员查询（O(log log u)）
int veb_member(VEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        return 0;
    }
    if (x == veb->min || x == veb->max) { // 直接匹配min/max
        return 1;
    }

    if (veb->u == 1) { // 基础情况：u=1，无其他元素
        return 0;
    }

    int h = high(x, veb->u);
    int l = low(x, veb->u);
    // 递归查询所属簇
    return veb_member(veb->cluster[h], l);
}
```

#### 4. 后继查询

```c
// 辅助函数：查找簇中的后继
int veb_successor_aux(VEB *veb, int x) {
    if (!veb || x < 0 || x >= veb->u) return -1;
    if (veb->u == 2) { // 基础情况：u=2
        if (x == 0 && veb->max == 1) {
            return 1;
        } else {
            return -1;
        }
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 步骤1：在所属簇内找后继
    if (l < veb->cluster[h]->max) {
        int succ_in_cluster = veb_successor_aux(veb->cluster[h], l);
        return index(h, succ_in_cluster, veb->u);
    }

    // 步骤2：找所属簇之后的第一个非空簇
    int succ_cluster = veb_successor_aux(veb->summary, h);
    if (succ_cluster == -1) {
        return -1;
    }

    // 步骤3：返回该簇的最小关键字
    int min_in_succ_cluster = veb->cluster[succ_cluster]->min;
    return index(succ_cluster, min_in_succ_cluster, veb->u);
}

// 标准vEB后继查询（O(log log u)）
int veb_successor(VEB *veb, int x) {
    if (veb_is_empty(veb)) {
        return -1;
    }
    // 关键字合法性校验
    if (x < 0) {
        return veb->min;
    }
    if (x >= veb->u) {
        return -1;
    }

    if (x < veb->min) { // x比min小，后继是min
        return veb->min;
    }

    if (x >= veb->max) { // x比max大，无后继
        return -1;
    }

    return veb_successor_aux(veb, x);
}
```

#### 5. 前驱查询

```c
// 辅助函数：查找簇中的前驱
int veb_predecessor_aux(VEB *veb, int x) {
    if (!veb || x < 0 || x >= veb->u) return -1;
    if (veb->u == 2) { // 基础情况：u=2
        if (x == 1 && veb->min == 0) {
            return 0;
        } else {
            return -1;
        }
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 步骤1：在所属簇内找前驱
    if (l > veb->cluster[h]->min) {
        int pred_in_cluster = veb_predecessor_aux(veb->cluster[h], l);
        return index(h, pred_in_cluster, veb->u);
    }

    // 步骤2：找所属簇之前的最后一个非空簇
    int pred_cluster = veb_predecessor_aux(veb->summary, h);
    if (pred_cluster == -1) {
        // 若min在x之前，返回min，否则无前驱
        return (veb->min < x) ? veb->min : -1;
    }

    // 步骤3：返回该簇的最大关键字
    int max_in_pred_cluster = veb->cluster[pred_cluster]->max;
    return index(pred_cluster, max_in_pred_cluster, veb->u);
}

// 标准vEB前驱查询（O(log log u)）
int veb_predecessor(VEB *veb, int x) {
    if (veb_is_empty(veb)) {
        return -1;
    }
    // 关键字合法性校验
    if (x > veb->u - 1) {
        return veb->max;
    }
    if (x <= 0) {
        return -1;
    }

    if (x > veb->max) { // x比max大，前驱是max
        return veb->max;
    }

    if (x <= veb->min) { // x比min小，无前驱
        return -1;
    }

    return veb_predecessor_aux(veb, x);
}
```

#### 6. 删除操作

```c
// 标准vEB删除操作（O(log log u)）
void veb_delete(VEB *veb, int x) {
    // 空指针+关键字合法性校验
    if (!veb || x < 0 || x >= veb->u) {
        fprintf(stderr, "Error: invalid x or veb is NULL\n");
        return;
    }
    if (veb->min == -1) { // 空树，无需删除
        return;
    }

    if (veb->min == veb->max) { // 集合中只有一个元素
        veb->min = -1;
        veb->max = -1;
        return;
    }

    if (veb->u == 2) { // 基础情况：u=2
        veb->min = (x == 0) ? 1 : 0;
        veb->max = veb->min;
        return;
    }

    // 若删除的是min，找新的min
    if (x == veb->min) {
        int first_cluster = veb->summary->min;
        if (first_cluster == -1) { // 所有簇为空
            veb->min = -1;
            veb->max = -1;
            return;
        }
        // 新min是第一个非空簇的最小元素
        int new_min = index(first_cluster, veb->cluster[first_cluster]->min, veb->u);
        veb->min = new_min;
        x = new_min; // 转为删除新min的原位置
    }

    int sqrt_u = lower_sqrt(veb->u);
    int h = high(x, veb->u);
    int l = low(x, veb->u);

    // 递归删除所属簇中的元素
    veb_delete(veb->cluster[h], l);

    // 若该簇为空，删除摘要中的标记（优化：缓存结果）
    VEB *cluster_h = veb->cluster[h];
    if (cluster_h->min == -1) {
        veb_delete(veb->summary, h);
    }

    // 更新max
    if (x == veb->max) {
        int last_cluster = veb->summary->max;
        if (last_cluster == -1) { // 所有簇为空
            veb->max = veb->min;
        } else {
            // 新max是最后一个非空簇的最大元素
            veb->max = index(last_cluster, veb->cluster[last_cluster]->max, veb->u);
        }
    }
}
```

### 四、完整测试代码（补充边界场景测试）

```c
// 测试主函数
int main() {
    int u = 16; // 全域大小u=16=2^4

    // 测试原型vEB（补充边界场景）
    ProtoVEB *proto_veb = proto_veb_create(u);
    if (!proto_veb) {
        fprintf(stderr, "Failed to create proto_veb\n");
        return -1;
    }
    // 基础插入/查询
    proto_veb_insert(proto_veb, 5);
    proto_veb_insert(proto_veb, 10);
    printf("=== 原型vEB测试 ===\n");
    printf("5是否存在？%d（预期1）\n", proto_veb_member(proto_veb, 5));
    printf("10的后继？%d（预期-1）\n", proto_veb_successor(proto_veb, 10));
    printf("5的前驱？%d（预期-1）\n", proto_veb_predecessor(proto_veb, 5));
    // 边界场景：插入u-1、非法值
    proto_veb_insert(proto_veb, 15);
    printf("15是否存在？%d（预期1）\n", proto_veb_member(proto_veb, 15));
    proto_veb_insert(proto_veb, -1); // 非法值，应提示错误
    // 删除测试
    proto_veb_delete(proto_veb, 10);
    printf("删除10后，10是否存在？%d（预期0）\n", proto_veb_member(proto_veb, 10));
    proto_veb_destroy(proto_veb); // 释放内存

    // 测试标准vEB（补充边界场景）
    VEB *veb = veb_create(u);
    if (!veb) {
        fprintf(stderr, "Failed to create veb\n");
        return -1;
    }
    veb_insert(veb, 3);
    veb_insert(veb, 7);
    veb_insert(veb, 12);
    printf("\n=== 标准vEB测试 ===\n");
    printf("7是否存在？%d（预期1）\n", veb_member(veb, 7));
    printf("3的后继？%d（预期7）\n", veb_successor(veb, 3));
    printf("12的前驱？%d（预期7）\n", veb_predecessor(veb, 12));
    // 边界场景：查询min的前驱、max的后继
    printf("3的前驱？%d（预期-1）\n", veb_predecessor(veb, 3));
    printf("12的后继？%d（预期-1）\n", veb_successor(veb, 12));
    // 删除测试
    veb_delete(veb, 7);
    printf("删除7后，3的后继？%d（预期12）\n", veb_successor(veb, 3));
    // 空树测试
    veb_delete(veb, 3);
    veb_delete(veb, 12);
    printf("删除所有元素后，树是否为空？%d（预期1）\n", veb_is_empty(veb));

    veb_destroy(veb); // 释放内存
    return 0;
}
```

### 五、代码使用说明

1. **编译运行**：将代码保存为`veb_tree.c`，使用`gcc veb_tree.c -o veb_tree -lm`（-lm链接数学库）编译，`./veb_tree`运行；
2. **核心注意事项**：
    - vEB树要求全域大小$u=2^k$（k为整数），若u不满足需向上取最近的2的幂；
    - 标准vEB的`min`/`max`属性是核心优化，避免了原型vEB的额外标记数组；
    - 递归深度为$O(\log\log u)$，不会出现栈溢出（如u=2^64时，递归深度仅为3）；
    - 所有函数均增加了空指针和关键字合法性校验，避免数组越界、空指针访问等运行时错误；
    - 新增内存销毁函数（`proto_veb_destroy`/`veb_destroy`），使用后需调用释放内存，避免内存泄漏。

### 总结

1. **基本方法**：vEB树基于分治+递归思想，将全域$u$划分为$\sqrt{u}$个簇，通过摘要结构快速定位非空簇，操作复杂度为$O(\log\log u)$；
2. **原型vEB**：核心是递归分治结构，修正后将标记数组作为结构成员（避免全局共享），补充内存释放、合法性校验，修复基础场景逻辑错误；
3. **标准vEB**：在原型vEB基础上增加`min`/`max`属性，无需标记数组，优化了操作效率，修正基础情况（u=1）的创建逻辑，补充边界场景校验；
4. **核心优化**：
    - 通过位运算替代浮点数对数计算，避免精度误差；
    - 缓存簇的空/非空判断结果，减少递归查询次数；
    - 全量增加关键字合法性、空指针校验，提升代码鲁棒性；
5. **工程实践**：vEB树适合关键字范围固定且较大的场景，但需注意空间复杂度问题，实际使用时可结合哈希表等结构优化空间占用。