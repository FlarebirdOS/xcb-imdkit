pkgname=xcb-imdkit
pkgver=1.0.9
pkgrel=1
pkgdesc="Input method development support for xcb"
arch=('x86_64')
url="https://github.com/fcitx/xcb-imdkit"
license=('LGPL-2.1-only')
depends=(
    'xcb-util'
    'xcb-util-keysyms'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'git'
    'ninja'
    'uthash'
    'xorgproto'
)
source=(git+ssh://git@github.com/fcitx/xcb-imdkit.git#tag=${pkgver})
sha256sums=(1168eb2faef7686c00480e9e25a963dd4ab1a2a080eacbdd5c114d734b6f6006)

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
