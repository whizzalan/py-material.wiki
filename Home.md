Welcome to the py-material wiki!

## Q:six 套件安裝不起來

```
Installing collected packages: six
Found existing installation: six 1.4.1
DEPRECATION: Uninstalling a distutils installed project (six) has been deprecated and will be removed in a future version. This is due to the fact that uninstalling a distutils project will only partially uninstall the project.
Uninstalling six-1.4.1:
```
A: 安裝時針對不行的套件採用ignore
```python=
sudo pip install --ignore-installed six wit
```

## Q: pandas sudo 裝不起來

不用sudo 遇到 `OSError: [Errno 13] Permission denied: '/Library/Python/2.7/site-packages/pandas'`
使用sudo 遇到下面問題
```
The directory '/Users/gc186025/Library/Caches/pip/http' or its parent directory is not owned by the current user and the cache has been disabled. Please check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
The directory '/Users/gc186025/Library/Caches/pip' or its parent directory is not owned by the current user and caching wheels has been disabled. check the permissions and owner of that directory. If executing pip with sudo, you may want sudo's -H flag.
```

```python=
pip install pandas --user
# 但執行python 仍然少套件, 檢查有套件
pip freeze | grep dateutil
pip install pyhton-dateutil numpy pytz --user
```

>>> import pandas
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/Users/gc186025/Library/Python/2.7/lib/python/site-packages/pandas/__init__.py", line 19, in <module>
    "Missing required dependencies {0}".format(missing_dependencies))
ImportError: Missing required dependencies ['numpy', 'pytz', 'dateutil']
