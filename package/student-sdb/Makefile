include $(TOPDIR)/rules.mk

PKG_NAME:=student-sdb
PKG_RELEASE:=1

PKG_BUILD_DIR := $(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/student-sdb
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Student SDB Project
endef

define Package/student-sdb/description
 A student SDB project compiled for OpenWrt.
endef

define Build/Prepare
	$(INSTALL_DIR) $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
	$(MAKE) -C $(PKG_BUILD_DIR) CC="$(TARGET_CC)" CFLAGS="$(TARGET_CFLAGS)"
endef

define Package/student-sdb/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/student-sdb $(1)/usr/bin/
endef

$(eval $(call BuildPackage,student-sdb))
