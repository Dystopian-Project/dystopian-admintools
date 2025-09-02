# Maintainer: DCx7C5 <dcxdevelopment@protonmail.com>
# Contributor: DCx7C5 <dcxdevelopment@protonmail.com>
# Project: Dystopian Project

pkgbase=dystopian-admintools
pkgver=0.1.0
pkgrel=1
pkgdesc="A meta package for dystopian-themed admin tools"
arch=('any')
url="https://github.com/Dystopian-Project/dystopian-admintools"
license=('MIT')
makedepends=(
    'git'
    'gnupg'
    'systemd'
    'efitools'
)

depends=('wget' 'curl')
provides=('dystopian-admintools')
conflicts=('dystopian-admintools')
install="${pkgbase}.install"

_srcname=${pkgbase}-${pkgver%.*}
_srctag=v${pkgver%.*}-${pkgver##*.}

# Sources (fill as needed)
source=(
    "$pkgbase-"
)
sha256sums=(

)
b2sums=(

)

#
# Top-level package
#

_package() {
    install -d "${pkgdir}/usr/share/doc/dystopian-admintools" \
               "${pkgdir}/usr/lib/dystopian-admintools" \
               "${pkgdir}/usr/bin"

    install -m 644 README.md "${pkgdir}/usr/share/doc/dystopian-admintools/README.md"
    install -m 640 lib/variables.sh "${pkgdir}/usr/lib/dystopian-admintools/variables.sh"
    install -m 640 lib/helper.sh "${pkgdir}/usr/lib/dystopian-admintools/helper.sh"
}

#
# Subpackage implementations
#

_package-hosts() {
    pkgdesc="Hosts management utilities for centralized host lists"
    depends=('dystopian-admintools' 'dystopian-crypto')
    provides=('dystopian-hosts')
    conflicts=('dystopian-hosts')
    install="${pkgbase}.install"

    install -d "${pkgdir}/usr/bin" "${pkgdir}/usr/lib/dystopian-admintools"

    install -m 750 bin/dystopian-hosts "${pkgdir}/usr/bin/dystopian-hosts"

    install -m 640 lib/hosts.sh "${pkgdir}/usr/lib/dystopian-admintools/hosts.sh"
    install -m 640 lib/hosts-db.sh "${pkgdir}/usr/lib/dystopian-admintools/hosts-db.sh"

    install -d -m 750 "${pkgdir}/etc/dystopian-hosts"
    install -m 600 conf/hosts-db.json "${pkgdir}/etc/dystopian-hosts/hosts-db.json"
}

_package-aurtool() {
    pkgdesc="Manage AUR-related versioning and packaging tasks."
    depends=('dystopian-admintools')
    provides=('dystopian-aurtool')
    conflicts=('dystopian-aurtool')
    install="${pkgbase}.install"

    install -d "${pkgdir}/usr/bin" "${pkgdir}/usr/lib/dystopian-admintools"

    install -m 750 bin/dystopian-aurtool "${pkgdir}/usr/bin/dystopian-aurtool"

    install -m 640 lib/aurtool.sh "${pkgdir}/usr/lib/dystopian-admintools/aurtool.sh"
    install -m 640 lib/aurtool-db.sh "${pkgdir}/usr/lib/dystopian-admintools/aurtool-db.sh"

    install -d -m 750 "${pkgdir}/etc/dystopian-aurtool"
    install -m 600 conf/aurtool-db.json "${pkgdir}/etc/dystopian-aurtool/aurtool-db.json"
}

# Split packages (actual package names)
pkgname=(
  "$pkgbase"
  "$pkgbase-hosts"
  "$pkgbase-aurtool"
)

for _p in "${pkgname[@]}"; do
  eval "package_$_p() {
    $(declare -f "_package${_p#$pkgbase}")
    _package${_p#$pkgbase}
  }"
done


# vim:set ts=8 sts=2 sw=2 et:
