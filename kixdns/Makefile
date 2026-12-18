# Copyright (C) 2026
# This is free software, licensed under the GNU General Public License v3.

include $(TOPDIR)/rules.mk

PKG_NAME:=kixdns
PKG_VERSION:=0.2.1
PKG_RELEASE:=1

# CI places a static musl binary here so the SDK only needs to package it.
# Source builds remain the fallback for normal OpenWrt feed users.
KIXDNS_PREBUILT:=$(CURDIR)/prebuilt/kixdns
KIXDNS_USE_PREBUILT:=$(if $(wildcard $(KIXDNS_PREBUILT)),1)

ifeq ($(KIXDNS_USE_PREBUILT),)
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/olicesx/kixdns.git
PKG_SOURCE_DATE:=2026-12-16
PKG_SOURCE_VERSION:=186f525ea24f5b9873383cb29c1a54f1c356c135
PKG_MIRROR_HASH:=b066a086ff343e3f4938b2819c721629dd4403b324f14e15dc88873a16572ddd

# Use the core rust-values.mk when present: its RUST_ARCH_DEPENDS has no
# @!USE_RUST_TOOLCHAIN restriction, so the package stays visible with either
# the prebuilt or the source-built Rust toolchain. Capture the values now,
# because the feeds rust-values.mk included later by rust-package.mk redefines them.
ifneq ($(wildcard $(TOPDIR)/include/rust-values.mk),)
include $(TOPDIR)/include/rust-values.mk
KIXDNS_RUST_DEPENDS:=$(RUST_ARCH_DEPENDS)
PKG_BUILD_DEPENDS:=$(RUST_PKG_BUILD_DEPENDS)
else
KIXDNS_RUST_DEPENDS=$(RUST_ARCH_DEPENDS)
PKG_BUILD_DEPENDS:=rust/host
endif
endif

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

ifeq ($(KIXDNS_USE_PREBUILT),)
# Prefer the core rust-package.mk: only its CARGO_PKG_CONFIG_VARS carries the
# rustc target wrapper (-Zdylib-lto, immediate-abort, location-detail) that
# matches how the shipped libstd-rust was built. The feeds one drops it, and
# the final link then fails with "panic_abort does not have the panic
# strategy abort".
ifneq ($(wildcard $(INCLUDE_DIR)/rust-package.mk),)
include $(INCLUDE_DIR)/rust-package.mk
# The core toolchain links std dynamically (libstd-<hash>.so), which is
# shipped by libstd-rust; without this dependency the packaging step fails
# with "missing dependencies for the following libraries".
KIXDNS_LIBSTD_DEPENDS:=+libstd-rust
else
include $(TOPDIR)/feeds/packages/lang/rust/rust-package.mk
endif

# aws-lc-sys runs C compiler probes during its build script. Force those probes
# onto OpenWrt's target compiler instead of rust-package.mk's host CC.
KIXDNS_AWS_LC_CC_ENV:=AWS_LC_SYS_CC_$(subst -,_,$(RUSTC_TARGET_ARCH))
CARGO_PKG_VARS += $(KIXDNS_AWS_LC_CC_ENV)=$(TARGET_CC_NOCACHE)

# rust-package.mk builds with --offline and the git source has no vendor
# directory, so fetch the crates up front.
define Build/Prepare
	$(call Build/Prepare/Default)
	cd $(PKG_BUILD_DIR) && $(CARGO_PKG_VARS) $(CARGO) fetch --locked
endef
else
# No source archive or Rust toolchain is needed when CI supplied the binary.
define Build/Prepare
	rm -rf $(PKG_BUILD_DIR)
	$(INSTALL_DIR) $(PKG_BUILD_DIR)
endef

define Build/Compile
	$(INSTALL_DIR) $(PKG_INSTALL_DIR)/bin
	$(INSTALL_BIN) $(KIXDNS_PREBUILT) $(PKG_INSTALL_DIR)/bin/kixdns
endef
endif

define Package/kixdns
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=IP Addresses and Names
  TITLE:=High-performance non-recursive DNS forwarding server
  URL:=https://github.com/olicesx/kixdns
  DEPENDS:=$(if $(KIXDNS_USE_PREBUILT),,$(KIXDNS_RUST_DEPENDS) $(KIXDNS_LIBSTD_DEPENDS))
endef

define Package/kixdns/description
  KixDNS is a high-performance, non-recursive DNS forwarding server written
  in Rust, with hot-reloadable pipeline configuration, advanced routing
  rules, GeoIP/GeoSite matching and DoH/DoT/DoQ upstream support.
endef

define Package/kixdns/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/kixdns $(1)/usr/bin/kixdns
endef

$(eval $(call BuildPackage,kixdns))
