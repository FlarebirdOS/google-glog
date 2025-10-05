pkgname=google-glog
pkgver=0.7.1
pkgrel=1
pkgdesc="Logging library for C++"
arch=('x86_64')
license=('BSD-3-Clause')
url="https://github.com/google/glog"
depends=(
    'gcc-libs'
    'gflags'
    'glibc'
)
makedepends=('cmake')
source=(https://github.com/google/glog/archive/v$pkgver/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(00e4a87e87b7e7612f519a41e491f16623b12423620006f59f5688bfd8d13b08)

build() {
    cd ${pkgname#*-}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D WITH_PKGCONFIG=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname#*-}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
