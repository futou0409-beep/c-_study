# 03 · C++ 面向对象编程（OOP）

> **本章覆盖路线知识点**：
> - 类与对象、属性与行为、访问权限、属性私有化（封装）
> - 构造函数、析构函数、拷贝构造函数（浅拷贝 vs 深拷贝）、初始化列表
> - 静态成员变量与静态成员函数、`this` 指针、`const` 修饰成员、`mutable`
> - 三种友元：全局函数作友元、类作友元、成员函数作友元
> - 六大运算符重载：加号 `+`、左移 `<<`、递增 `++`、赋值 `=`、关系 `==/!=`、函数调用 `()`
> - 继承：语法、三种继承方式、构造/析构顺序、同名属性与函数访问、多继承与菱形继承
> - 多态：语法、虚函数、纯虚函数、抽象类、虚析构与纯虚析构

---

## 1. 封装：类、对象与访问权限

- **类 (`class`)**：对一类事物的抽象蓝图，包含**属性（成员变量）**和**行为（成员函数）**。
- **对象**：类的具体实例化结果。
- **三种访问权限**：
  - `public`：类内、类外、子类均可访问。
  - `protected`：类内和子类可访问，类外不可访问。
  - `private`（`class` 默认）：仅类内可访问。
- **属性私有化**：将成员变量设为 `private`，通过 `public` 的 `get`/`set` 接口暴露控制逻辑，保证数据合法性。

```cpp
class BankAccount {
private:
    double balance_ = 0.0; // 属性私有化
public:
    void deposit(double amount) {
        if (amount > 0) balance_ += amount;
    }
    double getBalance() const { return balance_; }
};
```

---

## 2. 对象的生命周期：构造、析构、拷贝与初始化列表

### 2.1 三大核心函数与初始化列表
- **构造函数**：对象创建时自动调用，与类同名，无返回值，可重载。
- **初始化列表**：`Person(string n, int a) : name(n), age(a) {}`，**比在函数体内赋值更高效**（尤其对于类成员、`const` 成员和引用成员，必须用初始化列表）。
- **析构函数**：`~Person()`，对象销毁前自动调用，无参数、无返回值，不能重载，负责释放堆区资源。
- **拷贝构造函数**：`Person(const Person& other)`，用已有对象初始化新对象时调用。
  > **浅拷贝 vs 深拷贝**：默认拷贝构造只做逐字节复制（浅拷贝）。如果类里有指针指向堆内存，浅拷贝会导致两个对象指向同一块内存，析构时**重复释放崩溃（Double Free）**！此时必须手写**深拷贝**（重新 `new` 一块内存并拷贝数据）。

```cpp
#include <iostream>
#include <cstring>
using namespace std;

class Buffer {
private:
    int size_;
    int* data_;
public:
    // 普通构造 + 初始化列表
    Buffer(int size) : size_(size), data_(new int[size]{}) {
        cout << "构造函数\n";
    }

    // 拷贝构造（深拷贝）
    Buffer(const Buffer& other) : size_(other.size_), data_(new int[other.size_]) {
        memcpy(data_, other.data_, sizeof(int) * size_);
        cout << "深拷贝构造函数\n";
    }

    // 析构函数
    ~Buffer() {
        delete[] data_;
        data_ = nullptr;
        cout << "析构函数\n";
    }
};
```

---

## 3. `static`、`this`、`const` 成员与 `mutable`

| 特性 | 核心说明 | 常见陷阱 / 注意事项 |
| :--- | :--- | :--- |
| **静态成员变量** | 被所有对象共享；**类内声明，类外初始化**（如 `int Student::count = 0;`；C++17 可用 `inline static` 类内初始化） | 不属于某个具体对象，不计入 `sizeof(Obj)` |
| **静态成员函数** | 属于类，可通过 `ClassName::func()` 直接调用 | **没有 `this` 指针**，只能访问静态成员 |
| **`this` 指针** | 隐含在每个非静态成员函数中的指针，指向**当前调用该函数的对象** | 常用于解决形参与成员变量同名冲突，以及 `return *this;` 实现链式调用 |
| **`const` 修饰成员函数** | 写在参数列表后：`int get() const;` 称为**常函数**，承诺不修改成员变量 | **常对象**（`const Obj a;`）只能调用常函数 |
| **`mutable`** | 修饰成员变量，允许它在 **`const` 常函数内依然被修改** | 常用于统计调用次数、缓存或互斥锁成员 |

```cpp
class Counter {
private:
    int value_ = 0;
    mutable int readCount_ = 0; // 即使在 const 函数中也能修改
    static int totalObjects_;   // 静态成员变量声明
public:
    Counter(int v) : value_(v) { ++totalObjects_; }

    Counter& add(int x) {
        this->value_ += x;
        return *this; // 返回自身引用，支持链式调用 c.add(1).add(2)
    }

    int getValue() const {
        ++readCount_; // 合法，因为 readCount_ 是 mutable
        return value_;
    }

    static int getTotalObjects() { return totalObjects_; }
};

int Counter::totalObjects_ = 0; // 类外初始化
```

---

## 4. 友元（`friend`）的三种形式

友元允许外部函数或类突破 `private` 封装，直接访问私有成员（**单向且不可传递**，适度使用，避免破坏封装）：

1. **全局函数作友元**
2. **类作友元**
3. **成员函数作友元**（需注意前置声明顺序）

```cpp
class Building; // 前置声明

class GoodFriend {
public:
    void visitBedroom(const Building& b); // 仅声明为成员函数作友元
};

class BestFriendClass {
public:
    void inspectAll(const Building& b);
};

class Building {
    // 1. 全局函数作友元
    friend void globalVisit(const Building& b);
    // 2. 整个类作友元
    friend class BestFriendClass;
    // 3. 特定成员函数作友元
    friend void GoodFriend::visitBedroom(const Building& b);

private:
    string bedroom_ = "Master Bedroom";
};

void globalVisit(const Building& b) {
    cout << "全局友元访问: " << b.bedroom_ << "\n";
}
void GoodFriend::visitBedroom(const Building& b) {
    cout << "成员函数友元访问: " << b.bedroom_ << "\n";
}
void BestFriendClass::inspectAll(const Building& b) {
    cout << "友元类访问: " << b.bedroom_ << "\n";
}
```

---

## 5. 运算符重载（Operator Overloading）

让自定义类像内置类型一样支持 `+`、`<<`、`++`、`=`、`==`、`()` 等运算。

```cpp
#include <iostream>
using namespace std;

class Complex {
    // 2. 左移运算符重载（只能写为全局友元，因为左操作数是 ostream& cout）
    friend ostream& operator<<(ostream& os, const Complex& c);
private:
    double real_, imag_;
public:
    Complex(double r = 0, double i = 0) : real_(r), imag_(i) {}

    // 1. 加号重载（成员函数）
    Complex operator+(const Complex& rhs) const {
        return Complex(real_ + rhs.real_, imag_ + rhs.imag_);
    }

    // 3a. 前置递增 ++c（返回引用，效率高）
    Complex& operator++() {
        ++real_;
        return *this;
    }

    // 3b. 后置递增 c++（用 int 占位参数区分，返回值）
    Complex operator++(int) {
        Complex old = *this;
        ++real_;
        return old;
    }

    // 4. 赋值运算符重载 =（注意自赋值检查与返回 *this）
    Complex& operator=(const Complex& rhs) {
        if (this != &rhs) {
            real_ = rhs.real_;
            imag_ = rhs.imag_;
        }
        return *this;
    }

    // 5. 关系运算符重载 == / !=
    bool operator==(const Complex& rhs) const {
        return real_ == rhs.real_ && imag_ == rhs.imag_;
    }
    bool operator!=(const Complex& rhs) const {
        return !(*this == rhs);
    }

    // 6. 函数调用运算符重载 ()（让对象变成“仿函数 / Functor”）
    double operator()(double scale) const {
        return (real_ + imag_) * scale;
    }
};

ostream& operator<<(ostream& os, const Complex& c) {
    os << c.real_ << " + " << c.imag_ << "i";
    return os; // 返回 ostream& 以支持链式输出 cout << c1 << c2
}
```

---

## 6. 继承（Inheritance）

### 6.1 继承语法与三种继承方式
`class Sub : 继承方式 Base { ... };`

| 父类成员权限 | `public` 继承（最常用） | `protected` 继承 | `private` 继承 |
| :--- | :--- | :--- | :--- |
| `public` | 仍为 `public` | 变为 `protected` | 变为 `private` |
| `protected` | 仍为 `protected` | 变为 `protected` | 变为 `private` |
| `private` | **不可访问**（仍被继承占内存，只是隐藏） | **不可访问** | **不可访问** |

### 6.2 构造析构顺序 & 同名成员访问
- **构造顺序**：先构造父类，再构造成员对象，最后构造子类。
- **析构顺序**：**完全相反**（先析构子类，再析构成员，最后析构父类）。
- **同名属性/函数访问**：子类会**隐藏**父类同名成员（注意：只要函数名相同，父类所有重载版本都会被隐藏）。访问父类同名成员需加作用域：`subObj.Base::x` 或 `subObj.Base::func()`。

### 6.3 多继承与菱形继承
C++ 允许一个子类继承多个父类：`class C : public A, public B {};`。
- 如果两个父类有同名成员，必须加作用域区分：`c.A::val`。
- **菱形继承问题**（`D` 继承 `B` 和 `C`，而 `B`、`C` 都继承 `A`）：会导致 `D` 中存在两份 `A` 的数据，产生二义性和浪费。解决方案是使用**虚继承**：`class B : virtual public A {};`、`class C : virtual public A {};`。

---

## 7. 多态（Polymorphism）

**静态多态**（编译期确定）：函数重载、模板、运算符重载。
**动态多态**（运行期确定）：**父类指针或引用指向子类对象**，根据实际对象类型调用对应的重写函数。

### 7.1 虚函数、纯虚函数与抽象类
动态多态成立的三个条件：
1. 有继承关系；
2. 父类函数声明为 `virtual` 虚函数，子类**重写（`override`）**该函数（函数名、参数、返回值完全一致）；
3. 通过**父类指针或引用**调用该函数。

- **纯虚函数**：`virtual void speak() = 0;`
- **抽象类**：包含纯虚函数的类叫抽象类，**无法实例化对象**，子类必须重写全部纯虚函数才能实例化（常作为接口规范）。

### 7.2 虚析构与纯虚析构（面试必考！）
> **问题**：如果用父类指针 `Base* p = new Derived();` 并在最后执行 `delete p;`，若父类析构函数**不是虚函数**，则只会调用父类析构，**子类析构函数不会执行**，造成子类堆内存泄漏！
> **解决**：只要一个类可能被继承作为基类，就应该把它的析构函数声明为 `virtual ~Base() = default;`。
> **纯虚析构**：`virtual ~Base() = 0;` 可以让类成为抽象类，但注意**纯虚析构必须提供类外实现**（`Base::~Base() {}`），因为子类析构最终还是会调用父类析构。

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual double area() const = 0; // 纯虚函数 -> Shape 是抽象类
    virtual ~Shape() = default;      // 虚析构，保证 delete 基类指针时子类正确析构
};

class Circle : public Shape {
    double r_;
public:
    Circle(double r) : r_(r) {}
    double area() const override { return 3.14159 * r_ * r_; }
    ~Circle() override { cout << "Circle 析构\n"; }
};

int main() {
    Shape* s = new Circle(2.0);
    cout << "面积: " << s->area() << "\n";
    delete s; // 正确先调 ~Circle()，再调 ~Shape()
    return 0;
}
```

---

## 本章课后必做练习

1. **手写简易 `MyString` 类**：内部用 `char*` 管理动态字符数组，完整实现：普通构造、拷贝构造（深拷贝）、移动/析构函数、`operator=`（注意自赋值）、`operator+`、`operator<<`、`operator==`。
2. **多态实战：图形计算器**：定义一个抽象基类 `Shape`（含纯虚函数 `area()` 和 `perimeter()` 及虚析构），派生出 `Rectangle` 和 `Circle`，在 `main` 中用 `Shape*` 数组统一管理并计算总面积。
