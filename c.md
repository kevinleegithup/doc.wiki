https://19q3.gitbooks.io/c-/content/stl%E7%9B%B8%E5%85%B3%E5%90%84%E7%A7%8D%E9%97%AE%E9%A2%98.html

makefile
http://blog.csdn.net/haoel/article/details/2886

浮点数的实现
http://blog.csdn.net/todd911/article/details/14224249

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