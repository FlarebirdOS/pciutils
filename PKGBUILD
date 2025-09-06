pkgname=pciutils
pkgver=3.14.0
pkgrel=1
pkgdesc="PCI bus configuration space access library and tools"
arch=('x86_64')
url="https://mj.ucw.cz/sw/pciutils"
license=('GPL-2.0-only')
groups=('base')
depends=(
    'glibc'
    'hwdata'
    'kmod'
)
source=(https://mj.ucw.cz/download/linux/pci/${pkgname}-${pkgver}.tar.gz)
sha256sums=(e31c79722dbbe9d2906b92996ce295268e54d4342fefe3ff476caa613e51be2a)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -r '/INSTALL/{/PCI_IDS|update-pciids /d; s/update-pciids.8//}' \
        -i Makefile
}

build() {
    cd ${pkgname}-${pkgver}

    make OPT="${CFLAGS}"            \
         CC="${CHOST}-gcc"          \
         PREFIX=/usr                \
         LIBDIR=/usr/lib64          \
         SHAREDIR=/usr/share/hwdata \
         SHARED=yes

}

package() {
    cd ${pkgname}-${pkgver}

    make PREFIX=/usr                \
         LIBDIR=/usr/lib64          \
         SHAREDIR=/usr/share/hwdata \
         SHARED=yes                 \
         DESTDIR=${pkgdir}          \
         install install-lib

    chmod -v 755 ${pkgdir}/usr/lib64/libpci.so 
}

