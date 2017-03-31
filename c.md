https://19q3.gitbooks.io/c-/content/stl%E7%9B%B8%E5%85%B3%E5%90%84%E7%A7%8D%E9%97%AE%E9%A2%98.html

makefile
http://blog.csdn.net/haoel/article/details/2886

浮点数的实现
http://blog.csdn.net/todd911/article/details/14224249

C++对象模型及测试
http://www.jianshu.com/p/060efa58875d?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io

# c++ primer
## 第一章
##### unix $? 程序的返回值
##### iostream istream ostream cin cout cerr clog
##### std::endl 操作符manipulator 结束当前行 同时将设备关联的buffer刷到设备
##### while(std::cin>>value) 将istream作为条件时，检测流的状态。当遇到end of file或无效输入（不符合类型），则无效状态
##### unix ctrl+D  windows ctrl+Z 文件结束符
## 第二章
##### long在windows中是4字节的。float4字节 float double分别有7和16个有效位   
           符号-指数-尾数
           1    8    23
           1    11   52
##### 初始化!=赋值  赋值包括删除和替代  在对象里面更清晰
##### 函数体外的变量初始化为0，函数体内的内置类型不被初始化
##### 程序允许分多个逻辑模块编写，c++语言支持分离式编译 
##### C++是静态类型语言 编译阶段检查类型 
##### 类型不一致的指针不能隐身转换
##### int *p;  int &r2=*p;
##### int *p1, p2  ;  p1是指针 p2不是
##### int *p;  int* &r2=p ; 指向指针的引用
##### const int i=get_size(); 运行时初始化 const int j=42; 编译时初始化
##### const变量默认只在定义文件有效，多个文件相同定义其实是定义了多个独立变量。加上extern才能共享
##### const int &r2=42；常量引用
##### double dval=3.14; const int &r2=dval ; 等价于  double dval=3.14; const int temp=dval： const int &r2=temp ;发生了隐式转换，但是因为是const的可以。但是非const的引用就不可以，引用不要绑定到临时变量上。

## 第三章
##### 头文件不应该保护using声明
##### string str=str2;等价于 string str(str2) 拷贝初始化。
##### string str; std::cin>>str; string对象会自动忽略开头的空白（换行符、\t）,从第一个字符开始直到下一个空白为止。
##### getline是包括空白的 得到的string并不包括换行符
##### string::size_type标准库类型和机器无关的特性：无符号整数
##### vector是模板
       std::vector<int> v(10);
       std::vector<int> v3(10,1);
       std::vector<int> v2{10};错误：在 C++98 中‘v2’必须由构造函数而不是‘{...}’初始化
##### vector<int>::size_type 而不是 vector::size_type
##### 迭代器提供了对对象的间接访问 *iter返回所指元素的引用

## 第四章
##### 
