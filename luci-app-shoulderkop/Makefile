include $(TOPDIR)/rules.mk

LUCI_NAME:=luci-app-shoulderkop
LUCI_TITLE:=Shoulderkop — subscription for Podkop
LUCI_DESCRIPTION:=LuCI page for shoulderkop: paste a subscription URL \
and let it fill podkop sections.
# qrencode — картинка QR для импорта подписки с телефона (пакет из фида).
# Без него страница покажет приглашение текстом, сам импорт работает.
LUCI_DEPENDS:=+shoulderkop +qrencode
LUCI_PKGARCH:=all

PKG_MAINTAINER:=shoulderkop
PKG_LICENSE:=MIT
PKG_VERSION:=0.6.1
PKG_RELEASE:=1

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature