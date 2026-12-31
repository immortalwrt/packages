# SPDX-License-Identifier: MIT
include $(TOPDIR)/rules.mk

PKG_NAME:=ikev2-manager-core
PKG_VERSION:=4.0.2
PKG_RELEASE:=7

PKG_SOURCE:=openwrt-ipsec-vpn-manager-4.0.2-r7.tar.gz
PKG_SOURCE_URL:=https://github.com/lisiimage/openwrt-ipsec-vpn-manager/archive/
PKG_SOURCE_URL_FILE:=v4.0.2-r7.tar.gz
PKG_HASH:=0c217bd31900f028d27b5c560224690e6dd00dbef1cb1f9941bde98d7a2cbbdf
PKG_BUILD_DIR:=$(BUILD_DIR)/openwrt-ipsec-vpn-manager-4.0.2-r7

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Lisiimage <lisiimage@gmail.com>

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/ikev2-manager-core
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=VPN
  TITLE:=IPsec VPN Manager native helpers
  URL:=https://github.com/lisiimage/openwrt-ipsec-vpn-manager
  DEPENDS:=+libopenssl
endef

define Package/ikev2-manager-core/description
  On-demand helpers for certificate management, encrypted archives and
  managed PPP session termination. No background service is installed.
endef

MAKE_PATH:=src

define Package/ikev2-manager-core/install
	$(INSTALL_DIR) $(1)/usr/libexec/ike-manager
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/ike-archive $(1)/usr/libexec/ike-manager/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/ike-crypto $(1)/usr/libexec/ike-manager/
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/ppp-disconnect $(1)/usr/libexec/ike-manager/
endef

$(eval $(call BuildPackage,ikev2-manager-core))
