include $(TOPDIR)/rules.mk

PKG_NAME:=vproxyz
PKG_VERSION:=0.2.0
PKG_RELEASE:=1
PKG_LICENSE:=MIT

include $(INCLUDE_DIR)/package.mk

VPROXYZ_BIN:=$(CURDIR)/files/vproxyz

define Package/vproxyz
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Lightweight eBPF tc + TPROXY forwarding daemon
  DEPENDS:=@ARCH_64BIT +kmod-nft-tproxy
endef

define Package/vproxyz/description
  Generic, config-driven transparent TCP/UDP forwarding daemon using
  Linux tc eBPF LPM_TRIE classification and IP_TRANSPARENT TPROXY.
endef

define Package/vproxyz/conffiles
/etc/vproxyz/config.json
/etc/vproxyz/rules/
endef

define Build/Prepare
endef

define Build/Compile
	test -f "$(VPROXYZ_BIN)" || { \
		echo "Missing $(VPROXYZ_BIN). Build it first from vproxy: GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -ldflags '-s -w' -o $(VPROXYZ_BIN) ./cmd/vproxyz"; \
		exit 1; \
	}
endef

define Package/vproxyz/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(VPROXYZ_BIN) $(1)/usr/bin/vproxyz

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/vproxyz.init $(1)/etc/init.d/vproxyz

	$(INSTALL_DIR) $(1)/etc/vproxyz/rules
	$(INSTALL_DATA) ./files/config.json $(1)/etc/vproxyz/config.json
endef

$(eval $(call BuildPackage,vproxyz))
