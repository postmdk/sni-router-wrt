include $(TOPDIR)/rules.mk

PKG_NAME:=sni-router
PKG_VERSION:=0.1.0
PKG_RELEASE:=2

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/postmdk/sni-nfqueue-router.git
PKG_SOURCE_VERSION:=809ffa48af7566c08f9b6f9b1b73fe39545aec8f
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=libnetfilter-queue
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/sni-router
  SECTION:=net
  CATEGORY:=Network
  TITLE:=NFQUEUE L7 SNI/Host policy-based router helper
  URL:=https://github.com/postmdk/sni-nfqueue-router
  DEPENDS:=+libstdcpp +libnetfilter-queue +libnfnetlink +kmod-nft-queue +kmod-nfnetlink-queue +nftables +ip-full
endef

define Package/sni-router/description
  Inspects initial TCP packets via NFQUEUE, extracts TLS SNI or HTTP Host,
  matches against a domain list, and sets netfilter packet marks for nftables/PBR.
endef

MAKE_FLAGS += \
	CXX="$(TARGET_CXX)" \
	CXXFLAGS="$(TARGET_CXXFLAGS) -std=c++17 -Wall -Wextra -Wpedantic" \
	CPPFLAGS="$(TARGET_CPPFLAGS) -I$(STAGING_DIR)/usr/include" \
	LDFLAGS="$(TARGET_LDFLAGS) -L$(STAGING_DIR)/usr/lib"

define Package/sni-router/conffiles
	/etc/config/sni-router
	/etc/sni-router/domains.list
endef

define Package/sni-router/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/sni_router $(1)/usr/bin/sni_router

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/sni-router.init $(1)/etc/init.d/sni-router

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/sni-router.config $(1)/etc/config/sni-router

	$(INSTALL_DIR) $(1)/etc/sni-router
	$(INSTALL_CONF) ./files/domains.list $(1)/etc/sni-router/domains.list
endef

$(eval $(call BuildPackage,sni-router))
