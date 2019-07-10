# 1. 头文件保护
#ifndef #define #endif头文件保护符

在编译的过程中，每一个.cpp文件被看成一个单独的文件来编译成单独的编译单元，#ifndef 保证类的头文件在同一个.cpp文件中被多次引用后不会出现重定义问题。

** 注意：只是防止在同一个.cpp文件中被多次引用。**

class file1
{
};
 
// file2.h
#include "file1.h"
class file2
{
};
 
// file3.h
#include "file1.h"
#include "file2.h"

file3.h展开来是这样的：

// file1.h展开的内容
class file1
{
};
// file2.h展开的内容
class file1
{
};
class file2
{
};

这时候就会出现重定义了，如果在每个文件加上#ifndef头文件保护符：



// file1.h
#ifndef _FILE1_H_
#define _FILE1_H_
 
class file1
{
};
 
#endif // !_FILE1_H_

// file2.h
#ifndef _FILE2_H_
#define _FILE2_H_
 
#include "file1.h"
class file2
{
};
 
#endif // !_FILE2_H_

// file3.h
#ifndef _FILE3_H_
#define _FILE3_H_
 
#include "file1.h"
#include "file2.h"
 
#endif // !_FILE3_H_

这时候展开file3.h时，因为_FILE1_H_只会被定义一次，所以就不会出现重定义错误。

# 2. 变量的声明和定义

