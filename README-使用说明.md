# FLEX → dylib 自动编译方案（修订版）

本包用于在 GitHub 仓库里，通过 GitHub Actions 把 FLEX 源码自动编译成 `.dylib`。

---

## 一、上一版报错的原因

报错：

```
==> Error: Your chosen SDK, "iPhoneOS16.5.sdk", does not appear to exist.
make: *** [before-all] Error 1
```

**根本原因：Theos 自身不附带 iOS SDK。** 而旧工程 Makefile 里写的是
`TARGET = iphone:clang:16.5:14.0`，指定要用 16.5 版 SDK，但运行器上
`$THEOS/sdks` 是空的，找不到 `iPhoneOS16.5.sdk`，于是在 `make clean`
的 `before-all` 阶段就直接报错退出。

**修复办法：在工作流里自动下载并安装该 SDK**（新版第 5 步）。SDK 由
官方仓库 `theos/sdks` 的发布包提供，已实测直链可用（约 17.4 MB）。

---

## 二、这一版一共修了 6 个问题

| # | 问题 | 说明 | 修法 |
|---|---|---|---|
| 1 | **SDK 不存在（当前报错）** | Theos 不带 SDK，Makefile 却指定了 16.5 | 工作流自动下载 `iPhoneOS16.5.sdk` 到 `$THEOS/sdks` |
| 2 | `control` 文件内容写错 | 旧版把插件过滤器 plist 当成了 `control`，而 `control` 必须是 Debian 控制文件 | 改成标准 control；过滤器移到 `layout/` 目录 |
| 3 | 源码收集不全 | 旧版用 `wildcard`，最多只匹配 3 层目录，FLEX 最深有 5 层 | 改用 `find` 全量递归收集 |
| 4 | 头文件找不到 | Theos 编译 `.m` 时**不会**自动搜索子目录，FLEX 内部大量跨目录 `#import` | 为 FLEX 下每个子目录都加 `-I` |
| 5 | `FLEX/Headers/` 会拖垮编译 | 该目录里全是**符号链接**，参与编译会出错 | 从源码列表和搜索路径中排除 |
| 6 | 依赖不全 | 缺 ImageIO / WebKit / Security / SceneKit 框架、z / sqlite3 库 | 按 `FLEX.podspec` 补全 |

> 关于第 3、5 点，是实际核对 FLEX 5.22.10 源码后确认的：`Classes/` 下共
> **171 个 `.m` + 3 个 `.mm` + 1 个 `.c`**，无 Swift、无 xib；`Classes/Headers/`
> 里的 `.h` 全部是指向 `Classes/*.h` 的符号链接。

---

## 三、目录结构

```
.flex-dylib-kit/
├── .github/
│   └── workflows/
│       └── build.yml          # 自动编译工作流（含 SDK 安装）
├── theos_project/             # Theos 工程
│   ├── Makefile               # 编译规则（已修好）
│   ├── control                # Debian 控制文件
│   ├── Tweak.xm               # 入口：启动 1.5 秒后弹出 FLEX 面板
│   ├── layout/
│   │   └── Library/MobileSubstrate/DynamicLibraries/
│   │       └── FLEXLoader.plist   # 插件加载过滤器
│   └── FLEX/                  # ← 你要把 FLEX 源码放这里（当前为空）
└── README-使用说明.md
```

---

## 四、使用步骤

### 1. 清空 / 整理仓库
把仓库里旧的那套 `.github/` 和 `theos_project/` 删掉，避免和新版混在一起。

### 2. 上传本包
把本包里的 `.github/` 和 `theos_project/` 两个文件夹上传到仓库根目录。

### 3. 放入 FLEX 源码（关键，漏了就编不出来）
在本地解压 `FLEX-5.22.10.zip`，把其中 `Classes/` 目录下的**全部内容**
（`FLEX.h`、`FLEX-Core.h`、`Core/`、`Manager/`、`Utility/`、`Headers/` …… 所有
文件和子文件夹）原样上传到仓库的 `theos_project/FLEX/` 下。

上传完成后，路径应该长这样：

```
theos_project/FLEX/FLEX.h
theos_project/FLEX/Manager/FLEXManager.m
theos_project/FLEX/Utility/Runtime/flex_fishhook.c
...
```

### 4. 触发编译
进入仓库 **Actions** 页面 → 左侧选 `Auto Build FLEX dylib` → 右侧 **Run workflow**。
等几分钟，编译完成后在该次任务页面底部下载 `FLEX-dylib` 产物，里面就是
`FLEXLoader.dylib`（第 7 步成功的话还会有 `.deb`）。

---

## 五、注意事项

- **SDK 版本要成对改**：Makefile 里的 `TARGET = iphone:clang:16.5:14.0` 和
  工作流第 5 步下载的 `iPhoneOS16.5.sdk.tar.xz` 必须一致。想换别的 SDK，
  两处一起改（例如都改成 `15.6`）。
- **签名**：Actions 产出的 dylib 默认未签名，注入设备前需要自己补签名
  （`ldid -S xxx.dylib` 或 `codesign -f -s - xxx.dylib`）。
- **架构**：默认 `arm64 arm64e`，对接 iOS 14 及以上。要改就改 Makefile 里的 `ARCHS`。
- **安装路径**：默认按「有根（rootful）」打包，装到
  `/Library/MobileSubstrate/DynamicLibraries/`。如果你的越狱是无根（rootless，
  如 Dopamine / palera1n），在 Makefile 里加一行 `THEOS_PACKAGE_SCHEME = rootless`。
- **本方案未在真实 macOS 上跑通验证**：本环境没有 macOS 与 Xcode，以上配置是
  依据 Theos 官方源码规则（`rules.mk` 对 `.m/.mm/.c` 的处理、`common.mk` 里
  `THEOS_SDKS_PATH := $(THEOS)/sdks`）和 FLEX 官方 podspec 逐条核对写成的。
  如果还有报错，把 Actions 日志发我继续定位。
