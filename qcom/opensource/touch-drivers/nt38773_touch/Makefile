# SPDX-License-Identifier: GPL-2.0
KBUILD_OPTIONS := TOUCHFEATURE_ROOT=$(KERNEL_SRC)/$(M)/..
EXTRA_SYMBOLS := $(abspath $(O)/$(M)/../xiaomi/Module.symvers)
EXTRA_SYMBOLS += $(abspath $(O)/../kernel_device_modules-6.12/Module.symvers)

define build_kernel_modules
	$(MAKE) -C $(KERNEL_SRC) M=$(M) modules $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(1)"
endef

define install_kernel_modules
	$(MAKE) M=$(M) -C $(KERNEL_SRC) modules_install
endef

define clean_kernel_modules
	$(MAKE) -C $(KERNEL_SRC) M=$(M) clean
endef

all:
	$(call build_kernel_modules,$(EXTRA_SYMBOLS))

modules_install:
	$(call install_kernel_modules,$(EXTRA_SYMBOLS))

clean:
	$(call clean_kernel_modules,$(EXTRA_SYMBOLS))
