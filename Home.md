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