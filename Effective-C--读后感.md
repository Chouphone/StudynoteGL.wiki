### Effective C++ 理解：

**C++其实是一个预言联邦**：  面向过程`C`  + 面向对象`C++` + 范型编程`C++` + STL容器

1.**用Const inline enum(class enum)来代替宏定义Define**， 在工程中define的作用区域往往不可控制，因为它并不是语言的一部分。注意：对于一般的常量， 尽量不要直接硬编码，应该在代码的初始位置给出。

2.**尽可能使用const**：const除了用来声明常数，用来声明函数，参数，成员函数也是十分实用的。

- STL迭代器：const_iterator 类型，引用无法改变值。
- const int * p 与int* const p：第一部分指的是*p所指内容是不可被改变的，后者则是指针本身是常量。
- 传参数：对于C++，最高效的传参方式是*pass by reference-to-const*的方式，对于只是传值的参数，应该这么传，不应该*pass by value*。
- 成员函数`const f(x) const{...}`，一个良好的封装设计应该分开写函数，与读函数const能够一定程度上控制用户产生不必要的调用错误。
  - 很多人忽视：对于C++只是常量性不同的两个成员函数是可以重载的。利用这点可是让const与非const参数的同一函数作出不同的行为。

3.**确定对象使用前已经被初始化了**：C++的默认初始化规则十分的诡异，难于记忆，最好的方法就是在生成对象的时候就对对象初始化。

- 构造函数：考虑这种情况，在private申明的初始化`a = '0';b = '1';`是不可能被执行的。因为这部分属于默认初始化，一旦你定义了自定义的member initialization list，默认初始化函数就会被禁用。所以你需要在自定义的构造函数中指出member initialization list。

  ```C++
  class A{
    public:
    A(char o)//constructor.
      ...;
    private:
    char a = '0';
    char b = '1';
  };

  //-----part2---------
  A::A(char o)
  	:a(o),
  	b()//this is a member initialization list
  {
    
  }
  ```

- 构造函数：基于上述问题，在构造函数中要对所有成员进行初始化。**但是初始化和赋值是两回事！！！**。初始化发生的更早，你应该使用member initialization list去初始化。member initialization list应该包含所有的成员避免行为不明确的坑。

  - 如果我的类有许多的构造函数，member initialization list又过于庞大怎么办？：灵活一点，又不是不能把一部分成员做成赋值。
  - 注意成员之间的初始化依赖（一般来说，这样封装很少见），如果出现了一个成员初始化需要另一个成员先初始化，C++总是按照申明顺序初始化的。
  - 尽量用函数内static替换非函数内static（这个我也不是很懂为啥）。

4.**明白C++会产生哪些默认函数**：

```C++
class empty { };//你写下的是这个类
//实际上编译器看来是这样的
class empty{
  empty();//default构造函数，在你没有声明任何其它构造函数的时候出现。
  empty(const empty& rhs){};//copy 构造函数
  ~empty()//默认析构函数
  
  empty& operator=(const Empty& rhs){};//copy assignment 操作符
  
};
```

这些default函数做了啥 ？

- 构造和析构函数：调用base class和non-static成员的构造函数和析构函数。注意：编译器产生的析构函数是non-virtual的，除非bass class声明有virtual的析构函数。
- copy构造和copy运算：单纯的把non-static的成员进行拷贝。如果non-static成员存在不能copy的（const, reference…），编译器会拒绝产生默认的copy函数。

5.**如果不想使用编译器自动产生的函数，就应该明确拒绝**

​	在第四点中，如果我们不想使用编译器默认产生的函数怎么办？如果你只是想自定义方法的话，那么自己写一个就行了。如果你想对象之间不能copy怎么办？那就把函数写到private，并且不实现它。那么这个类的对象间就不能互相copy了(iostream就是这么做的)。

6.**为多态base class声明virtual析构函数**

​	看下面这个例子：

```C++
class A{
  public:
  A();
  ~A();//non-virtual的析构函数
  virtual void work();
  private:
  ...
    ...
  
};
class AA : public A{...};

void main(void){
  A *p = new AA;
  ...
  delete p;//产生局部销毁问题。
}
```

​	当base class带有non-static的析构函数的话，且有一个derived class(AA)对象经过base class(A)的指针被删除的时候，只会调用base class的析构函数，derived的成分就不会被消除。造成诡异的局部销毁问题。

​	当然如果一个类不打算作为base class使用，让其带有virtual函数实际上是一个十分愚蠢的行为。带virtual的class往往体积更大（因为要产生虚函数表）。	