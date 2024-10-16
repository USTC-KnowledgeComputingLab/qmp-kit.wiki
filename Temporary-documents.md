The project is under developments and the documents are empty currently, so I add some temporary documents here in Chinese first.

# 这个qmb是啥

这个是求解量子多体问题的一些函数集合

# 安装

可以直接 `pip install qmb` ， 也可以自己编译，比如clone下来后 `pip install -e .` 或者 `pip install .` 。使用 `pip install -e .` (-e 表示可编辑) 时，在仓库修改python代码后不需要重新安装。

本仓库含有c++代码，修改c++代码的话，即使 `pip install -e .` 一般来说也需要重新安装。为了方便开发，qmb文件夹下有个 `Makefile` 文件， 在此目录下 `make` 的话，可以更新c++编译后的链接库。

# 使用

安装后，会安装一个可执行程序 `qmb` 于 PATH 中，可以直接运行，（这个命令行界面是tyro实现的，强烈安利！）。

为了运行VMC，可以通过 `qmb vmc ...` 实现，具体可以看 `qmb vmc --help` ，结果如下
```
usage: qmb vmc [-h] [VMC OPTIONS] MODEL NETWORK

╭─ positional arguments ────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ MODEL             The model name (required)                                                                               │
│ NETWORK           The network name (required)                                                                             │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ options ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ -h, --help        show this help message and exit                                                                         │
│ --sampling-count INT, -n INT                                                                                              │
│                   sampling count (default: 4000)                                                                          │
│ --learning-rate FLOAT, -r FLOAT                                                                                           │
│                   learning rate for the local optimizer (default: 1e-3 for Adam, 1 for LBFGS)                             │
│ --local-step INT, -s INT                                                                                                  │
│                   step count for the local optimizer (default: 1000)                                                      │
│ --include-outside, --no-include-outside, -o                                                                               │
│                   calculate all psi(s)') (default: False)                                                                 │
│ --deviation, --no-deviation, -d                                                                                           │
│                   Use deviation instead of energy (default: False)                                                        │
│ --fix-outside, --no-fix-outside, -f                                                                                       │
│                   Fix outside phase when optimizing outside deviation (default: False)                                    │
│ --use-lbfgs, --no-use-lbfgs, -2                                                                                           │
│                   Use LBFGS instead of Adam (default: False)                                                              │
│ --omit-deviation, --no-omit-deviation, -i                                                                                 │
│                   Do not calculate deviation when optimizing energy (default: False)                                      │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ common options ──────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --physics-args STR, -P STR                                                                                                │
│                   Arguments for physical model (repeatable)                                                               │
│ --network-args STR, -N STR                                                                                                │
│                   Arguments for network (repeatable)                                                                      │
│ --job-name {None}|STR, -J {None}|STR                                                                                      │
│                   The job name used in checkpoint and log, leave empty to use the preset job name given by the model and  │
│                   network (default: None)                                                                                 │
│ --checkpoint-path PATH, -C PATH                                                                                           │
│                   The checkpoint path (default: checkpoints)                                                              │
│ --log-path PATH, -L PATH                                                                                                  │
│                   The log path (default: logs)                                                                            │
│ --random-seed {None}|INT, -S {None}|INT                                                                                   │
│                   The manual random seed, leave empty for set seed automatically (default: None)                          │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

