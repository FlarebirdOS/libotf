pkgname=libotf
pkgver=0.9.16
pkgrel=1
pkgdesc="OpenType Font library"
arch=('x86_64')
url="https://www.nongnu.org/m17n/"
license=('LGPL-2.1-or-later')
depends=(
    'freetype2'
    'libxaw'
)
source=(https://download.savannah.gnu.org/releases/m17n/${pkgname}-${pkgver}.tar.gz
    replace-freetype-config.patch)
sha256sums=(68db0ca3cda2d46a663a92ec26e6eb5adc392ea5191bcda74268f0aefa78066b
    edd0f86332f4d809dfb0ab66da547c946e5d79a907a7eaddc4d2166c78205668)


prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/replace-freetype-config.patch

    autoreconf -fiv

    autoreconf -i
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
