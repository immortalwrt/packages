# SPDX-License-Identifier: MIT
include $(TOPDIR)/rules.mk

PKG_NAME:=ikev2-manager-core
PKG_VERSION:=4.0.0
PKG_RELEASE:=2

PKG_SOURCE:=openwrt-ipsec-vpn-manager-$(PKG_VERSION)-r1.tar.gz
PKG_SOURCE_URL:=https://github.com/lisiimage/openwrt-ipsec-vpn-manager/archive/
PKG_SOURCE_URL_FILE:=v$(PKG_VERSION)-r1.tar.gz
PKG_HASH:=23d48c81a88fa849920637a04a32f4b9e2eb0a59f27967a2156d29f05287e20f
PKG_BUILD_DIR:=$(BUILD_DIR)/openwrt-ipsec-vpn-manager-$(PKG_VERSION)-r1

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
