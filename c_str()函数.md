标准库的string类提供了3个成员函数来从一个string得到char* 类型的字符数组：c_str()、data()、copy(p,n)。

c_str()是Borland封装的String类中的一个函数，它返回当前字符串的首字符地址。换种说法，c_str()函数返回一个指向正规char*类型字符串的指针常量，内容与本string串相同。这是为了与C语言兼容，在C语言中没有string类型，故必须通过string类对象的成员函数c_str()把string对象转换成C中的字符串样式。

c_str()的原型是：const char*c_str() const;c_str()生成一个const char*指针，指向以空字符终止的数组。（data()与c_str()类似，但是返回的数组不以空字符终止。）

一定要使用strcpy()等函数来操作c_str()返回的指针。例如下面这样写就是错误的：
`char* c; `
`string s="1234"; `
`c = s.c_str();`
上述代码中，c最后指向的内容是垃圾，因为s对象被析构，其内容被处理，同时编译器将会报错。

**正确的内容如下所示：**
`char *cstr,*p;`
`string str ("Please split this phrase into tokens");`
`cstr = new char [str.size()+1];`
`strcpy (cstr, str.c_str());`







