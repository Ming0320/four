ARCHS = arm64 arm64e
TARGET = iphone:clang:16.5:14.0
INSTALL_TARGET_PROCESSES = SpringBoard

include $(THEOS)/makefiles/common.mk

TWEAK_NAME = FLEXLoader

FLEXLoader_FILES = Tweak.xm $(wildcard FLEX/*.m FLEX/**/*.m FLEX/**/**/*.m)
FLEXLoader_FRAMEWORKS = UIKit Foundation CoreGraphics
FLEXLoader_PRIVATE_FRAMEWORKS =
FLEXLoader_CFLAGS = -fobjc-arc -Wno-deprecated-declarations -Wno-unused-variable

include $(THEOS_MAKE_PATH)/tweak.mk
