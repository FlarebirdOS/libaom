pkgname=(
    libaom
    libaom-docs
)
pkgbase=libaom
pkgver=3.13.1
pkgrel=1
pkgdesc="Alliance for Open Media video codec"
arch=('x86_64')
url="https://aomedia.org"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'doxygen'
    'ninja'
    'yasm'
)
source=(https://storage.googleapis.com/aom-releases/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(19e45a5a7192d690565229983dad900e76b513a02306c12053fb9a262cbeca7d)

build() {
    cd ${pkgbase}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=1
        -D ENABLE_TESTS=0
    )

    CFLAGS="${CFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=0}"
    CXXFLAGS="${CXXFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=0}"

    cmake "${cmake_args[@]}"

    ninja -C flarebird-build

}

package_libaom() {
    cd ${pkgbase}-${pkgver}

    DESTDIR=${pkgdir} ninja -C flarebird-build install
}

package_libaom-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    cd ${pkgbase}-${pkgver}

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}
    cp -r flarebird-build/docs/html ${pkgdir}/usr/share/doc/${pkgbase}-${pkgver}
}
