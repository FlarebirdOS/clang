pkgname=clang
pkgver=21.1.0
pkgrel=1
pkgdesc="C language family frontend for LLVM"
arch=('x86_64')
url="https://clang.llvm.org/"
license=('Apache-2.0 WITH LLVM-exception')
depends=(
    'compiler-rt'
    'gcc'
    'llvm-libs'
)
makedepends=(
    'cmake'
    'llvm'
    'ninja'
    'python-myst-parser'
    'python-sphinx'
)
options=('!emptydirs')
source=(https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/clang-${pkgver}.src.tar.xz
    https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/clang-tools-extra-${pkgver}.src.tar.xz
    https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/llvm-${pkgver}.src.tar.xz
    https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/cmake-${pkgver}.src.tar.xz
    https://github.com/llvm/llvm-project/releases/download/llvmorg-${pkgver}/third-party-${pkgver}.src.tar.xz
    0001-Revert-clang-driver-When-fveclib-ArmPL-flag-is-in-us.patch
    enable-fstack-protector-strong-by-default.patch)
sha256sums=(4c8d148d4c5931c65116d1a5fdebd9d9579c3d135f36551b1cad53e220986cb2
    d9a39be773f551e88b95180de5261e7020553557052f1d332ca99675acd7f42f
    0582ee18cb6e93f4e370cb4aa1e79465ba1100408053e1ff8294cef7fb230bd8
    528347c84c3571d9d387b825ef8b07c7ad93e9437243c32173838439c3b6028f
    60b3d8c2d1d8d43a705f467299144d232b8061a10541eaa3b0d6eaa2049a462f
    faabaedb22a8932036202d4f29c385b594c914dd15a2d750c739384aaedd3959
    ef319e65f927718e1d3b1a23c480d686b1d292e2a0bf27229540964f9734117a)

# Utilizing LLVM_DISTRIBUTION_COMPONENTS to avoid
# installing static libraries; inspired by Gentoo
_get_distribution_components() {
    local target
    cmake --build flarebird-build -t targets | grep -Po 'install-\K.*(?=-stripped:)' | while read -r target; do
        case ${target} in
            clang-libraries|distribution)
                continue
                ;;
            clang|clangd|clang-*)
                ;;
            clang*|findAllSymbols)
                continue
                ;;
        esac
        echo ${target}
    done
}

prepare() {
    rename -v -- "-${pkgver}.src" '' {cmake,third-party}-${pkgver}.src

    cd clang-${pkgver}.src

    mv ${srcdir}/clang-tools-extra-${pkgver}.src tools/extra

    patch -Np2 -i ${srcdir}/enable-fstack-protector-strong-by-default.patch

    patch -Np1 -i ${srcdir}/0001-Revert-clang-driver-When-fveclib-ArmPL-flag-is-in-us.patch

    # Fix hardcoded test path
    sed -i 's/clang-tools-extra/tools\/extra/g' tools/extra/test/clang-doc/enum.cpp
    sed -i 's/clang-tools-extra/tools\/extra/g' tools/extra/test/clang-doc/namespace.cpp
}

build() {
    cd clang-${pkgver}.src

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D LLVM_LIBDIR_SUFFIX=64
        -D CMAKE_INSTALL_DOCDIR=share/doc
        -D CMAKE_SKIP_RPATH=ON
        -D CLANG_DEFAULT_PIE_ON_LINUX=ON
        -D CLANG_LINK_CLANG_DYLIB=ON
        -D ENABLE_LINKER_BUILD_ID=ON
        -D LLVM_BUILD_DOCS=ON
        -D LLVM_BUILD_TESTS=ON
        -D LLVM_ENABLE_RTTI=ON
        -D LLVM_ENABLE_SPHINX=ON
        -D LLVM_EXTERNAL_LIT=/usr/bin/lit
        -D LLVM_INCLUDE_DOCS=ON
        -D LLVM_LINK_LLVM_DYLIB=ON
        -D LLVM_MAIN_SRC_DIR="${srcdir}/llvm-${pkgver}.src"
        -D SPHINX_WARNINGS_AS_ERRORS=OFF
        -D CLANG_CONFIG_FILE_SYSTEM_DIR=/etc/clang
        -D CLANG_VENDOR="Flarebird Clang ${pkgver}"
    )

    # Build only minimal debug info to reduce size
    CFLAGS=${CFLAGS/-g /-g1 }
    CXXFLAGS=${CXXFLAGS/-g /-g1 }

    cmake "${cmake_args[@]}"

    local distribution_components=$(`_get_distribution_components | paste -sd\;`)

    test -n ${distribution_components}
    cmake_args+=(-DLLVM_DISTRIBUTION_COMPONENTS=${distribution_components})

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

_python_optimize() {
    python3 -m compileall "$@"
    python3 -O -m compileall "$@"
    python3 -OO -m compileall "$@"
}

package() {
    cd clang-${pkgver}.src

    DESTDIR=${pkgdir} cmake --install flarebird-build

    # Remove documentation sources
    rm -r ${pkgdir}/usr/share/doc/clang{,-tools}/html/{_sources,.buildinfo}

    # Move scanbuild-py into site-packages and install Python bindings
    local site_packages=$(python3 -c "import site; print(site.getsitepackages()[0])")

    install -d ${pkgdir}/${site_packages}

    mv ${pkgdir}/usr/lib/{libear,libscanbuild} ${pkgdir}/${site_packages}/
    cp -a bindings/python/clang ${pkgdir}/${site_packages}/

    # Compile Python scripts
    _python_optimize ${pkgdir}/usr/share ${pkgdir}/${site_packages}

    # Move bash completion
    local bash_completion_destdir=${pkgdir}/usr/share/bash-completion/completions
    install -d ${bash_completion_destdir}
    mv ${pkgdir}/usr/share/clang/bash-autocomplete.sh ${bash_completion_destdir}/clang

    ln -sv clang   ${pkgdir}/usr/bin/${CHOST}-clang
    ln -sv clang++ ${pkgdir}/usr/bin/${CHOST}-clang++

    install -d ${pkgdir}/etc/clang
    for i in clang clang++; do
        echo -fstack-protector-strong > ${pkgdir}/etc/clang/$i.cfg
    done
}
