```PYTHON
import os
_files = []
path = os.path.abspath('.')
newpath = os.path.join(path, 'python')
theList = ['.png', '.jpg']

def searchFile(newpath):
    flist = os.listdir(newpath)
    for x in range(0, len(flist)):
        xpath = os.path.join(newpath,flist[x])
        # print(x,xpath)
        if os.path.isdir(xpath):
            searchFile(xpath)
        if os.path.isfile(xpath) and (os.path.splitext(xpath)[1] in theList) and os.path.getsize(xpath) > 40000:
            _files.append(xpath)
    return _files

getfs = searchFile(newpath)
print(getfs)

```