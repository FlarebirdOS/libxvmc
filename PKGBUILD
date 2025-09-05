pkgname=libxvmc
pkgver=1.0.14
pkgrel=1
pkgdesc="X11 Video Motion Compensation extension library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/xorg/lib/libxvmc"
license=('LicenseRef-libxvmc')
depends=(
    'glibc'
    'libx11'
    'libxext'
    'libxv'
    'xorgproto'
)
source=(https://www.x.org/pub/individual/lib/libXvMC-${pkgver}.tar.xz)
sha256sums=(e4be9eb6b6bafdbbf81f47f7163047215376e45e2dc786d0ea6181c930725ed9)

build() {
    cd libXvMC-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXvMC-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXvMC-${pkgver}

    make DESTDIR=${pkgdir} install
}

