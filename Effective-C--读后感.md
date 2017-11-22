Effective C++ 理解：

1.用Const inline enum(class enum)来代替宏定义Define， 在工程中define的作用区域往往不可控制，因为它并不是语言的一部分。注意：对于一般的常量， 尽量不要直接硬编码，应该在代码的初始位置给出。

2.尽可能使用const：const除了用来声明常数，用来声明函数，参数，成员函数也是十分实用的。

- STL迭代器：const_iterator 类型，引用无法改变值。
- const int * p 与int* const p：第一部分指的是*p所指内容是不可被改变的，后者则是指针本身是常量。
- 传参数：对于C++，最高效的传参方式是pass by reference-to-const的方式，对于只是传值的参数，应该这么传，不应该pass by value。
- 成员函数const f(x) const{...}，一个良好的封装设计应该分开写函数，与读函数const能够一定程度上控制用户产生不必要的调用错误。
- 
