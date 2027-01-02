# 编译与打包流程（审核方自行编译用）

所有模拟器都是**裸机 Canopus 原生模块**（thumb-freestanding-eabi / Cortex-M33），
不用 Rust、不用 Android NDK，纯 C/C++ 交叉编译后由 `canopus-pack.py` 打成 `.canopus`。

## 工具链

| 组件 | 用途 | 说明 |
|---|---|---|
| `zig` (0.14+) | 交叉编译器 | 直接用 `zig cc` / `zig c++` 当 freestanding 编译器，无需装 ARM GCC |
| `canopus-sdk` | 打包与门禁 | `tools/elf_trim.py`（裁剪 ELF 形状）、`tools/load_gate.py`（加载门禁）、`pack/canopus-pack.py`（打包/校验） |
| Python 3.10+ | 跑脚本 | 无第三方依赖 |

`SDK` 与 `ZIG` 都可以用环境变量指到任意位置，脚本里默认是作者本机路径。

## 目标固件

`xiaomi-band-9-pro-3.1.190`，固件哈希：

```
3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f
```

这个哈希是硬校验，包里的 `firmware_sha256` 必须与设备一致，否则安装直接被拒。

## 通用收尾（每个模块都一样）

```bash
python3 $SDK/tools/elf_trim.py module.o module.elf --shape --wire-entry
PYTHONPATH=$SDK/tools python3 $SDK/tools/load_gate.py module.elf     # 加载门禁
python3 $SDK/pack/canopus-pack.py build     --module-id <ID> --version <VER> --version-code <VC>     --target xiaomi-band-9-pro-3.1.190=module.elf     --firmware-sha256 xiaomi-band-9-pro-3.1.190=3e264bc267431ec71843cc7c2e4acd928b9280ea39ee1cd888636adcebabf82f     --resources <资源目录> -o out.canopus
python3 $SDK/pack/canopus-pack.py verify out.canopus
python3 $SDK/pack/canopus-pack.py inspect out.canopus
```

`--resources` 只在包内带资源时才需要（例如 GBA 的分页 ROM 缓冲、Java 的按键图 `btn_java.bin`）。
全部模拟器都是 **norom** 包：不带任何 ROM，游戏由用户自己放。


## ARCADE（arc 0.4.16 / vc416）

源码：`source/arc-0.4.16-source.zip` → `arcprobe.c`、`dyn68k.c`（68k 动态翻译）、`neogeo.c`、`romstream.c`、桌面门禁测试、
`build_device.sh`、`btn_arc.bin`（按键图）。

```bash
cd arc-0.4.16-source
SDK=/path/to/canopus-sdk ZIG=/path/to/zig VC=416 ./build_device.sh
```

脚本顺序（很重要）：

1. `pack_mslug.py --orig-dir /tmp/arc_orig` 先重建 `/tmp/arc_res/common/arc0.bin`、`arc1.bin`（容器资源），
   再把 `btn_arc.bin` 复制进 `common/`——顺序反了按键图会被清掉；
2. 桌面门禁（`desktop_*_test.c`，用 gcc 编 x86 版跑真实 Metal Slug 数据，核对画面/精灵/内存读数）；
3. `zig cc -Os` 编译 + `ld.lld` 链接 + `fix_full.py` + `elf_trim.py` + `canopus-pack.py build`。

打包注意：发布版 `--module-id arc`（脚本里历史值是 `arcprobe`，按发布值改）、`--version 0.4.16 --version-code 416`、
`--resources /tmp/arc_res`。包**不含 ROM**，只读用户放在私有目录 `/data/canopus/m.arc/` 的 `ARCZ` 容器（SimulatorSync 插件从 `.zip` 转换）。

源码快照抓于 2026-12-31，代码内含 0.4.11→0.4.15 的修复记录，0.4.16 是在其上的版本号与小幅调整。
