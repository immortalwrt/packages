# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2025 ImmortalWrt.org

include $(TOPDIR)/rules.mk

PKG_NAME:=rust-bindgen
PKG_VERSION:=0.72.1
PKG_RELEASE:=2

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-vendor.tar.zst
PKG_SOURCE_URL:=@OPENWRT
PKG_SOURCE_PROTO:=cargo-vendor-github
PKG_VENDOR_REPO:=rust-lang/rust-bindgen
PKG_VENDOR_TAG:=v$(PKG_VERSION)
PKG_VENDOR_HASH:=4ffb17061b2d71f19c5062d2e17e64107248f484f9775c0b7d30a16a8238dfd1
PKG_HASH:=1ef001604bbca1bad7455df179c470239c944392fe44c3f172baf7981938606e

PKG_MAINTAINER:=Tianling Shen <cnsztl@immortalwrt.org>
PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE

HOST_BUILD_PARALLEL:=1
PKG_HOST_ONLY:=1

include $(INCLUDE_DIR)/host-build.mk
include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/rust-host-build.mk

define Package/bindgen-cli
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Rust
  TITLE:=Automatically generates Rust FFI bindings to C (and some C++) libraries
  URL:=https://github.com/rust-lang/rust-bindgen
  DEPENDS:=$(RUST_ARCH_DEPENDS)
  BUILDONLY:=1
endef

define Package/bindgen-cli/description
  bindgen automatically generates Rust FFI bindings to C
  (and some C++) libraries.
endef

HOST_MAKE_PATH:=bindgen-cli

$(eval $(call RustBinHostBuild))
$(eval $(call HostBuild))
$(eval $(call BuildPackage,bindgen-cli))
