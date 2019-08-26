# 输入输出
``` shell
name = input('输入')
print('输出')
```

# 判断
`if elif else`

# 定义函数
### 使用def关键字

### 使用pass关键字做占位符,当程序没有写完整时也可以跑起来

### 切片 L[1:2] 从索引1开始取2个元素

### lambda关键字定义匿名函数
``` python
lambda x: x * x
#相当于
def f(x):
    return x * x
```
# python标准注释
``` python
#!/usr/bin/env python
# -*- coding: utf-8 -*
```

### 读取文件
``` python
#当文件不存在时会报错，需要判断文件是存在
f = open(url, 'r') #'r'标识标识读，还有第3个参数encoding指定编码格式
f.read()#读
f.write('Hello, girl')#写
f.close()#关闭

python内置方法简化后，不需要手动关闭了
with open('/path/to/file', 'r') as f:
    print(f.read())
```