KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/*Module.symvers) $(wildcard $(obj)/../mm-drivers/*Module.symvers) $(wildcard $(obj)/../mmrm-driver/*Module.symvers)
# Kalama-specific build inputs are local to this subsystem.
export MODNAME := audio_dlkm
export AUDIO_ROOT := $(src)
export CONFIG_ARCH_KALAMA := y
export BOARD_PLATFORM := kalama
ccflags-y += -include linux/platform_device.h -include linux/of_platform.h -include linux/pinctrl/consumer.h
ccflags-y += -I$(src)/include -I$(src)/include/uapi/audio
ccflags-y += -include $(src)/config/kalamaautoconf.h -include $(src)/oplus/config/opluskalamaautoconf.h
subdir-ccflags-y += -include linux/platform_device.h -include linux/of_platform.h -include linux/pinctrl/consumer.h
subdir-ccflags-y += -I$(src)/include -I$(src)/include/uapi/audio
subdir-ccflags-y += -include $(src)/config/kalamaautoconf.h -include $(src)/oplus/config/opluskalamaautoconf.h
PD_ROOT := $(abspath $(src)/../platform-drivers)
# SPDX-License-Identifier: GPL-2.0
LINUXINCLUDE := -I$(PD_ROOT)/include/conn_compat/override_inc -I$(PD_ROOT)/include/conn_compat/override_inc/uapi -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
K618_COMMON_FLAGS := -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -include $(PD_ROOT)/include/conn_compat/conn_mm_compat.h \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(PD_ROOT)/include/conn_compat/internal_inc \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers 
ccflags-y += $(K618_COMMON_FLAGS)
subdir-ccflags-y += $(K618_COMMON_FLAGS)

obj-y := dsp/ ipc/ soc/ asoc/ asoc/codecs/ asoc/codecs/lpass-cdc/ asoc/codecs/bolero/ asoc/codecs/wsa884x/ asoc/codecs/wcd937x/ asoc/codecs/wcd938x/ asoc/codecs/wcd939x/ asoc/codecs/wsa883x/
#ifdef OPLUS_ARCH_EXTENDS
#Add for oplus audio extends driver
# oplus audio built by Subagent 1
#endif /* OPLUS_ARCH_EXTENDS */

obj-y += usb_audio_qmi/
