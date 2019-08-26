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
##shutil模块可是看成os模块的扩展
### 创建和删除文件夹
```python
#引入模块
import os
#获取当前绝对路径
path = os.path.abspath('.')
#使用路径拼接，避免不同系统下'/'的区别
newpath = os.path.join(path, 'python')
#拆除路径，以下结果为('/Users/michael/testdir', 'file.txt')
os.path.split('/Users/michael/testdir/file.txt')
#得到文件扩展名，以下结果为('/path/to/file', '.txt')
os.path.splitext('/path/to/file.txt')
#新建文件夹
os.mkdir(newpath)
#删除文件夹
os.rmdir(newpath)
# 对文件重命名:
os.rename('test.txt', 'test.py')
# 删掉文件:
os.remove('test.py')
# 文件大小
os.path.getsize(url)
```