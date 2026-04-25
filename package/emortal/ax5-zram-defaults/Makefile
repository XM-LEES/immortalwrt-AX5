# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=ax5-zram-defaults
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/ax5-zram-defaults
  SECTION:=utils
  CATEGORY:=Base system
  TITLE:=AX5 experimental zram defaults
  DEPENDS:=+zram-swap
  PKGARCH:=all
endef

define Build/Compile
endef

define Package/ax5-zram-defaults/install
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/99-ax5-zram-defaults $(1)/etc/uci-defaults/
endef

$(eval $(call BuildPackage,ax5-zram-defaults))
