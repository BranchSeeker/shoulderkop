include $(TOPDIR)/rules.mk

PKG_NAME:=shoulderkop
PKG_VERSION:=0.6.1
PKG_RELEASE:=1

PKG_LICENSE:=MIT
PKG_MAINTAINER:=shoulderkop

include $(INCLUDE_DIR)/package.mk

# uhttpd нужен для приёма подписки с телефона (отдельный инстанс на LAN-адресе,
# init.d/shoulderkop-pair). qrencode намеренно не в DEPENDS: без него QR не
# рисуется, но импорт работает, а LuCI показывает приглашение текстом.
define Package/shoulderkop
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Subscription manager for podkop
  DEPENDS:=+ucode +ucode-mod-fs +ucode-mod-uci +curl +ca-bundle +uhttpd
  PKGARCH:=all
endef

define Package/shoulderkop/description
  Shoulderkop downloads an Xray-JSON subscription (Remnawave/Happ) or a list of
  vless:// links, converts nodes to sing-box outbounds and fills podkop sections
  skop_yt and skop_eu automatically. Traffic of the configured community lists
  goes through the tunnel, everything else goes directly.

  The subscription can also be imported from the phone: the page shows a QR
  (fast4g://pair), the Fast4G app posts the link to the router, and the usual
  update runs in the background.

  Needs podkop > 0.7.24 at runtime (not a build dependency: podkop is not in the
  official feeds). Nodes with the xhttp transport require
  sing-box > 1.14.1-extended-2.7.2.
endef

define Package/shoulderkop/conffiles
/etc/config/shoulderkop
endef

define Package/shoulderkop/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	# reinstal поверх удалённого пакета: apk оставляет защищённый /etc/init.d/*.apk-new
	[ -f /etc/init.d/shoulderkop.apk-new ] && mv -f /etc/init.d/shoulderkop.apk-new /etc/init.d/shoulderkop
	[ -f /etc/init.d/shoulderkop-pair.apk-new ] && mv -f /etc/init.d/shoulderkop-pair.apk-new /etc/init.d/shoulderkop-pair
	/etc/init.d/shoulderkop enable >/dev/null 2>&1
	/etc/init.d/shoulderkop restart >/dev/null 2>&1
	# приём подписки с телефона: CGI на LAN-адресе роутера
	chmod 755 /usr/share/shoulderkop/pair/pair >/dev/null 2>&1
	/etc/init.d/shoulderkop-pair enable >/dev/null 2>&1
	/etc/init.d/shoulderkop-pair restart >/dev/null 2>&1
}
exit 0
endef

define Package/shoulderkop/prerm
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	# reinstal поверх удалённого пакета: apk оставляет защищённый /etc/init.d/*.apk-new
	[ -f /etc/init.d/shoulderkop.apk-new ] && mv -f /etc/init.d/shoulderkop.apk-new /etc/init.d/shoulderkop
	[ -f /etc/init.d/shoulderkop-pair.apk-new ] && mv -f /etc/init.d/shoulderkop-pair.apk-new /etc/init.d/shoulderkop-pair
	/usr/bin/shoulderkop schedule off >/dev/null 2>&1
	/etc/init.d/shoulderkop-pair stop >/dev/null 2>&1
	/etc/init.d/shoulderkop-pair disable >/dev/null 2>&1
	/etc/init.d/shoulderkop disable >/dev/null 2>&1
	rm -f /etc/init.d/shoulderkop-pair
	rm -f /etc/init.d/shoulderkop
}
exit 0
endef

define Build/Compile
endef

define Package/shoulderkop/install
	$(INSTALL_DIR) \
		$(1)/etc/config \
		$(1)/etc/init.d \
		$(1)/etc/hotplug.d/iface \
		$(1)/usr/bin \
		$(1)/usr/lib/shoulderkop \
		$(1)/usr/share/shoulderkop/pair

	$(INSTALL_CONF) ./files/etc/config/shoulderkop $(1)/etc/config/shoulderkop
	$(INSTALL_BIN)  ./files/etc/init.d/shoulderkop $(1)/etc/init.d/shoulderkop
	$(INSTALL_BIN)  ./files/etc/init.d/shoulderkop-pair $(1)/etc/init.d/shoulderkop-pair
	$(INSTALL_BIN)  ./files/usr/bin/shoulderkop $(1)/usr/bin/shoulderkop
	$(INSTALL_BIN)  ./files/etc/hotplug.d/iface/99-shoulderkop $(1)/etc/hotplug.d/iface/99-shoulderkop
	$(INSTALL_BIN)  ./files/usr/share/shoulderkop/pair/pair $(1)/usr/share/shoulderkop/pair/pair
	$(INSTALL_DATA) ./files/usr/lib/shoulderkop/*.uc $(1)/usr/lib/shoulderkop/
	echo "$(PKG_VERSION)-r$(PKG_RELEASE)" > $(1)/usr/lib/shoulderkop/version
endef

$(eval $(call BuildPackage,shoulderkop))
