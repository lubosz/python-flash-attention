# Maintainer: Lubosz Sarnecki <lubosz@gmail.com>
# Contributor: Daniel Bershatsky <bepshatsky@yandex.ru>
pkgname=python-flash-attention-rocm
_pkgname=flash-attention
pkgver=2.8.3
pkgrel=1
pkgdesc='Fast and memory-efficient exact attention'
arch=('x86_64')
url='https://github.com/Dao-AILab/flash-attention'
license=('Apache-2.0')
groups=()
depends=('python-einops' 'python-pytorch-rocm')
makedepends=('ninja' 'python-build' 'python-installer' 'python-packaging'
             'python-psutil' 'python-setuptools' 'python-wheel')
optdepends=()
composable_kernel_commit_full=e8709c24f403173ad21a2da907d1347957e324fb
composable_kernel_commit=${composable_kernel_commit_full:0:8}
source=("$_pkgname-$pkgver.tar.gz::https://github.com/HazyResearch/$_pkgname/archive/refs/tags/v$pkgver.tar.gz"
        "composable_kernel-${composable_kernel_commit}.tar.gz::https://github.com/ROCm/composable_kernel/archive/${composable_kernel_commit_full}.tar.gz"
        '0001-setup.py-Add-DGLOG_USE_GLOG_EXPORT-flag.patch'
        '0002-setup.py-Remove-ninja-from-setup_requires.patch')
sha256sums=('61cd5e91507ad7f04dc7c207d8bc8bfb1e43b56b806e51febbc27faeaee208ba'
            '864d36d962144d3e7896427fef8261189e2623df866c43e481bdd26a86460f45'
            '3ebe511837ed96ec1447cac932acac6f9cfd742e5f0330891d7ebb1ed390b83d'
            'd4cb7adf04b757213192e08c0ca3338339768115b1adc2856d625d633915b069')


prepare() {
    ln -sf composable_kernel-$composable_kernel_commit_full composable_kernel-$composable_kernel_commit

    rm -rfv $_pkgname-$pkgver/csrc/composable_kernel
    ln -sf ../../composable_kernel-$composable_kernel_commit_full $_pkgname-$pkgver/csrc/composable_kernel

    cd $_pkgname-$pkgver
    patch -p 1 -i "${srcdir}/0001-setup.py-Add-DGLOG_USE_GLOG_EXPORT-flag.patch"
    patch -p 1 -i "${srcdir}/0002-setup.py-Remove-ninja-from-setup_requires.patch"
}

build() {
    # By doing this the build will only consume below 40GB of system memory.
    export MAX_JOBS=4

    # Force building FA locally for ROCM (Composable Kernel).
    export BUILD_TARGET="rocm"
    export FLASH_ATTENTION_TRITON_AMD_ENABLE=FALSE
    export FLASH_ATTENTION_SKIP_CK_BUILD=FALSE
    export FLASH_ATTENTION_FORCE_BUILD=TRUE

    cd $_pkgname-$pkgver
    python setup.py build_ext
    python -m build -nw
}

package() {
  cd $_pkgname-$pkgver
  install -Dm 644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  python -m installer --compile-bytecode=1 --destdir=$pkgdir \
    dist/flash_attn-$pkgver-*.whl
}
