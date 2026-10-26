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

# ------------------------------------------------------------
#  ★ 关键修复：让 Theos 不要再把「警告」当成「错误」
#
#  Theos 的 makefiles/common.mk 第 238~241 行是这样的：
#
#      ifneq ($(GO_EASY_ON_ME),$(_THEOS_TRUE))
#          _THEOS_INTERNAL_LOGOSFLAGS += -c warnings=error
#          _THEOS_INTERNAL_CFLAGS    += -Werror
#      endif
#
#  也就是说：只要 GO_EASY_ON_ME 不等于 1，Theos 就会自动加上 -Werror，
#  于是任何一条小警告都会让编译中断。FLEX 是第三方成熟库，里面有一些
#  「扩展语法 / 设了但没用到的变量」之类的小警告，逐个 -Wno-xxx 屏蔽会
#  一直打地鼠（-Wgnu-folding-constant、-Wunused-but-set-variable …），
#  所以这里直接从源头把 -Werror 关掉。
#
#  注意：这一行必须写在 include $(THEOS)/makefiles/common.mk 之前才生效，
#        而且值必须是 1（Theos 内部 _THEOS_TRUE 就是 1，这里不做布尔转换）。
# ------------------------------------------------------------
GO_EASY_ON_ME = 1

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
#
# 下面的 -Wno-error 是兜底：Theos 的编译命令里，
#   实例级 CFLAGS 排在 -Werror 之后（instance/rules.mk 的 ALL_PFLAGS），
# 所以即使某个 Theos 版本忽略了上面的 GO_EASY_ON_ME，这里也能把 -Werror 抵消掉。
FLEXLoader_CFLAGS = -fobjc-arc \
	-Wno-error \
	-Wno-deprecated-declarations \
	-Wno-unsupported-availability-guard \
	$(addprefix -I,$(FLEX_DIRS)) -I.

# --- 依赖（依据 FLEX.podspec）---
FLEXLoader_FRAMEWORKS = Foundation UIKit CoreGraphics QuartzCore ImageIO WebKit Security SceneKit
FLEXLoader_LIBRARIES = z sqlite3

include $(THEOS_MAKE_PATH)/tweak.mk
