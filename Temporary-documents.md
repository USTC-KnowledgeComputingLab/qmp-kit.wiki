The project is under developments and the documents are empty currently, so I add some temporary documents here in Chinese first.

# 这个qmb是啥

这个是求解量子多体问题的一些函数集合

# 安装

可以直接 `pip install qmb` ， 也可以自己编译，比如clone下来后 `pip install -e .` 或者 `pip install .` 。使用 `pip install -e .` (-e 表示可编辑) 时，在仓库修改python代码后不需要重新安装。

本仓库含有c++代码，修改c++代码的话，即使 `pip install -e .` 一般来说也需要重新安装。为了方便开发，qmb文件夹下有个 `Makefile` 文件， 在此目录下 `make` 的话，可以更新c++编译后的链接库。