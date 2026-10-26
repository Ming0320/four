# ============================================================
#  FLEX -> dylib（Theos Tweak 工程）
#
#  用法：把 FLEX 源码里 Classes/ 目录下的全部内容，原样放进本目录的 FLEX/ 下，
#        也就是最终要能看到：
#          theos_project/FLEX/FLEX.h
#          theos_project/FLEX/Manager/FLEXManager.m
#          theos_project/FLEX/Utility/...
#        然后执行 make 即可产出 .theos/obj/debug/FLEXLoader.dylib
# ============================================================

ARCHS = arm64 arm64e
# 这里固定的 16.5 必须和 GitHub Actions 里安装的 SDK 版本一致
TARGET = iphone:clang:16.5:14.0
INSTALL_TARGET_PROCESSES = SpringBoard

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = FLEXLoader

# --- 自动收集 FLEX 源码 ---
# 1) 排除 FLEX/Headers/：该目录里全是符号链接，参与编译会出错
# 2) 用 find 全量递归收集，FLEX 目录最深有 5 层，通配符会漏
FLEX_SRCS = $(shell find FLEX -type f \( -name "*.m" -o -name "*.mm" -o -name "*.c" \) -not -path "FLEX/Headers/*" 2>/dev/null)
FLEX_DIRS = $(shell find FLEX -type d -not -path "FLEX/Headers*" 2>/dev/null)

FLEXLoader_FILES = Tweak.xm $(FLEX_SRCS)

# --- 头文件搜索路径 ---
# Theos 编译 .m 时不会自动搜索子目录，而 FLEX 内部大量跨目录 #import，
# 所以把 FLEX 下每一个子目录都加进搜索路径。
FLEXLoader_CFLAGS = -fobjc-arc \
	-Wno-deprecated-declarations \
	-Wno-unsupported-availability-guard \
	-Wno-unused-variable \
	-Wno-gnu-folding-constant \
	-Wno-vla \
	$(addprefix -I,$(FLEX_DIRS)) -I.

# --- 依赖（依据 FLEX.podspec）---
FLEXLoader_FRAMEWORKS = Foundation UIKit CoreGraphics QuartzCore ImageIO WebKit Security SceneKit
FLEXLoader_LIBRARIES = z sqlite3

include $(THEOS_MAKE_PATH)/tweak.mk
