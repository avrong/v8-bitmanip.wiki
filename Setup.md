Use Ubuntu Linux on `x86` machine for development.

## Building V8

Install Git, [depot_tools](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up). Add `depot_tools` to `$PATH`, usually in `~/.bashrc`. Apply it using `source ~/.bashrc`.

Create a new directory for project and navigate to it:
```bash
mkdir v8
cd v8
```

Run script to initialize repository and download dependencies:
```bash
gclient root
gclient config --spec 'solutions = [
  {
    "name": "v8-bitmanip",
    "url": "https://github.com/avrong/v8-bitmanip.git",
    "deps_file": "DEPS",
    "managed": False,
    "custom_deps": {},
  },
]
'
gclient sync --with_branch_heads
cd v8-bitmanip
git submodule foreach 'git config -f $toplevel/.git/config submodule.$name.ignore all'
git config --add remote.origin.fetch '+refs/tags/*:refs/tags/*'
git config diff.ignoreSubmodules dirty
```

Enter the cloned repository, if you're not in it yet:
```bash
cd v8-bitmanip
```

Install additional build dependencies:
```bash
./build/install-build-deps.sh
```

Build project (for selected architecture):
```bash
tools/dev/gm.py x64.release
tools/dev/gm.py arm64.release
```

Running:
```bash
./out/x64.release/d8
./out/arm64.release/d8
```

```
sudo apt install pkg-setup
```

## RISC-V Toolchain

Install RISC-V toolchain:
```
sudo apt install gawk texinfo zlib1g-dev
git clone https://github.com/riscv/riscv-gnu-toolchain
cd riscv-gnu-toolchain
git submodule update --init --recursive
./configure --prefix=/opt/riscv
sudo make linux -j8
```

Add to PATH:
```bash
export PATH="/opt/riscv/bin:$PATH"
```