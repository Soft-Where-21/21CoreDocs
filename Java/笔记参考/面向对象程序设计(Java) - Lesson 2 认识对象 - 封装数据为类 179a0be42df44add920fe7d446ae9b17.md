# 面向对象程序设计(Java) - Lesson 2: 认识对象 - 封装数据为类

---

## 🎯 核心概念

### 1️⃣ 一个工具：抽象（Abstract）

**抽象**是指摒弃细节，提取共性，由复杂到简洁的过程。

- 抽象的过程就是分析的过程
- 从具体对象中提取共同特征形成类

---

### 2️⃣ 两个概念

### 💡 对象（Object）

- **定义**：客观存在的实体
- **特征**：
    1. 对象的标识（名称）唯一
    2. 对象的状态（属性、数据区）
    3. 对象的行为（方法、功能）
- **万物皆对象**：在日常生活中，对象是我们认识世界的基本单元

### 🎨 类（Class）

- **定义**：具有相同性质的对象的抽象体
- **作用**：类是模子，确定对象将会拥有的特征（属性）和行为（方法）
- **关系**：类是对象的类型，对象是类的实例（instance）
- **类是一种抽象的复合数据类型**

---

### 3️⃣ 三个特性

1. **封装（Encapsulation）**
2. **继承（Inheritance）**
3. **多态（Polymorphism）**

---

### 4️⃣ 四个步骤（面向对象开发流程）

1. **分析（Analysis）**
    - 找出系统中的对象
    - 抽象出类
    - 确定它们所属的不同主题
    - 分析它们之间的关系
2. **设计（Design）**
    - 对每个类应该封装的数据及其操作进行详细设计和描述
3. **实现（Implementation）**
    - 采用某种编程语言编码（Coding）实现各个类
4. **测试（Test）**
    - 由类创建对象，验证其功能和性能是否满足需求

---

## 🔍 深入理解

### 对象的组成

### 属性（Attribute / Instance Variable / Data Field）

- 对象具有的各种特征
- 每个对象的每个属性都拥有特定值
- 例如：人的姓名、年龄、体重等

### 方法（Method）

- 对象执行的操作
- 方法指定操作对象数据的方式
- 在得到操作请求时指定如何做的算法

---

### 类与对象的关系

<aside>
💡

**核心关系**：类和对象之间是抽象和具体的关系

- 类是创建对象的模板
- 对象是类的具体实例
- 类（class）是总称，对象（object）是个体
</aside>

**类比理解**：

- 球状冰淇淋模子 → 各种口味的球状冰淇淋
- 汽车设计图纸 → 具体的汽车

---

## 💻 代码示例

### 案例1：把大象装进冰箱

**问题分析**：

1. 对象：大象、冰箱
2. 步骤：
    - 打开冰箱门
    - 将大象装进去
    - 关闭冰箱门

**大象类（Elephant）**：

```java
public class Elephant {
    private int weight;
    private float height;
    private String sex;
    
    public Elephant(int weight, float height, String sex) {
        this.weight = weight;
        this.height = height;
        [this.sex](http://this.sex) = sex;
    }
    // getter和setter方法...
}
```

**冰箱类（Refrigerator）**：

```java
public class Refrigerator {
    private String brand;
    private String model;
    private String color;
    
    void openDoor() {
        System.out.println("open the door");
    }
    
    void store(Elephant dx) {
        System.out.println("store elephants:" + dx.toString());
    }
    
    void closeDoor() {
        System.out.println("close the door");
    }
}
```

**使用示例**：

```java
Elephant dx = new Elephant(1000, 1.80f, "female");
Refrigerator bx = new Refrigerator("haier", "QueenSize", "white");
bx.openDoor();
[bx.store](http://bx.store)(dx);
bx.closeDoor();
```

---

### 案例2：狗逮耗子

**Mouse类**：

```java
public class Mouse {
    private String name;
    private double height;
    private double weight;
    
    public void scream() {
        System.out.println("我被狗咬到了，好痛啊！");
    }
}
```

**Dog类**：

```java
public class Dog {
    private int furcolor;
    private float height;
    private float weight;
    
    public void CatchMouse(Mouse m) {
        m.scream();  // 调用老鼠的scream方法
    }
}
```

**测试**：

```java
Dog d = new Dog();
Mouse m = new Mouse();
d.CatchMouse(m);  // 狗去抓老鼠
```

---

## 🔗 类之间的关系

### 1. 关联关系（Association）

- **定义**：类A与类B的实例之间存在特定的对应关系
- **类型**：
    - 一对一关联：家庭教师 ↔ 学生
    - 一对多关联：球队 ↔ 队员
    - 多对多关联：球队 ↔ 队员（可加入多个球队）

**示例**：客户和订单

```java
public class Customer {
    private Set<Order> orders = new HashSet<Order>();
    // ...
}

public class Order {
    private Customer customer;
    // ...
}
```

---

### 2. 依赖关系（Dependency）

- **定义**：类A访问类B提供的服务
- **特点**：在UML中用带虚线的箭头表示
- **例子**：Panel依赖Shape的draw()方法

---

### 3. 聚集关系（Aggregation）

- **定义**：整体与部分之间的关系
- **特点**：在UML中用带实线的菱形箭头表示
- **例子**：台灯和灯泡、电脑和硬件组件

```java
public class ReadingLamp {
    private Bulb bulb;
    private Circuit circuit;
    // ...
}
```

---

### 4. 泛化关系（Generalization）

- **定义**：类之间的继承关系
- **例子**：Shape ← Circle, Line, Rectangle

---

### 5. 实现关系（Realization）

- **定义**：类与接口之间的关系
- **特点**：在UML中用带虚线的三角形箭头表示

---

## 🎨 面向对象 vs 面向过程

### 面向对象的优势

1. **更符合人的思维习惯**
    - 面向过程：执行者（自己做事情）
    - 面向对象：指挥者（指挥对象做事情）
2. **将复杂问题简单化**
    - 通过对象的组合和协作完成复杂功能
3. **可重用性和可扩展性**
    - 属性和方法封装在一起
    - 更容易实现代码重用
4. **像搭积木一样构建系统**
    - 方便地进行组装、拆卸和重用

---

## 📋 类的设计原则

1. **取有意义的名字**
2. **尽量将数据设计为私有属性**
3. **尽量对变量进行初始化**
4. **类的功能尽量单一**（类是细粒度的）

<aside>
⚠️

**设计原则**：从编程需求出发，不需要的不考虑，所有的属性和方法，都是在编程中所需要用到的。

**口诀**：是你的，打死也要。不是你的，打死也不要。

</aside>

---

## 🌟 核心思想总结

### 面向对象的核心概念

- **万物皆对象**：现实世界中任何实体都可以看作是对象
- **程序由类组成**：对相同类型的对象进行分类、抽象后形成类
- **封装数据和行为**：将数据及对数据的操作放在一起，作为一个不可分割的整体
- **对象通过消息协作**：对象之间通过消息（方法）相互作用，完成系统功能

### 面向对象编程的重点

> 如果将对象比作汽车，那么类就是汽车的设计图纸。所以**面向对象程序设计的重点是类的设计，而不是对象的设计**。
> 

---

## 💪 实践练习

### 思考题

1. **列举现实生活中的例子**：
    - 依赖关系：人依赖食物、电视机依赖电、鱼依赖水
    - 聚集关系：电脑由显示器、主机和键盘聚集而成
    - 关联关系：公司和员工、银行和客户、老公和老婆
2. **封装和接口的例子**：
    - 封装：电脑主机的组件被封装在机箱内
    - 接口：电脑的键盘按键、USB插口

---

## 📚 重要知识点回顾

### 1234记忆法

- **1个工具**：抽象（Abstract）
- **2个概念**：对象（Object）、类（Class）
- **3个特性**：封装、继承、多态
- **4个步骤**：分析、设计、实现、测试

### 面向对象编程的目标

<aside>
🎯

运用面向对象思维来构建**可维护、可重用和可扩展**的软件系统

</aside>

---

## 📝 学习建议

1. **多实践案例分析**：从现实生活中寻找对象和类的例子
2. **理解抽象过程**：学会从具体到抽象的思维方式
3. **掌握类的设计**：重点关注类的设计而不是对象的设计
4. **建立对象思维**：培养指挥者而非执行者的思维模式

---

*整理自：申雪萍老师《Lesson2: 认识对象：封装数据为类》课件*