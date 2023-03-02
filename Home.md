# 更新 TeX Live

## Windows
1. 下载 [update-tlmgr-latest.exe](https://mirror.ctan.org/systems/texlive/tlnet/update-tlmgr-latest.exe), 并安装
2. 设置让程序自动选择[镜像源](https://ctan.org/mirrors/)
```bash
tlmgr option repository ctan
```
3. 升级`tlmgr`自身
```bash
tlmgr update --self
```
4. 升级所有宏包
```bash
tlmgr update --all
```
> 升级过程之中出现异常运行（更新失败解决方式）`tlmgr update --reinstall-forcibly-removed --all`

## Unix
[Upgrade](https://tug.org/texlive/upgrade.html)

## 参考
- [full tlmgr documentation](https://tug.org/texlive/doc/tlmgr.html)