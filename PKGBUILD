# Maintainer: Lubosz Sarnecki <lubosz@gmail.com>
# Contributor: Daniel Bershatsky <bepshatsky@yandex.ru>
pkgname=python-flash-attention-rocm
_pkgname=flash-attention
pkgver=2.8.3
pkgrel=1
pkgdesc='Fast and memory-efficient exact attentiontriton. ROCm Triton backend.'
arch=('any')
url='https://github.com/Dao-AILab/flash-attention'
license=('Apache-2.0')
groups=()
depends=('python-einops' 'python-pytorch-rocm' 'python-triton' 'python-tqdm')
makedepends=('ninja' 'python-build' 'python-installer' 'python-packaging'
             'python-psutil' 'python-setuptools' 'python-wheel')
optdepends=()
install='python-flash-attention-rocm.install'
source=("$_pkgname-$pkgver.tar.gz::https://github.com/HazyResearch/$_pkgname/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('61cd5e91507ad7f04dc7c207d8bc8bfb1e43b56b806e51febbc27faeaee208ba')

build() {
    # Use ROCm Triton backend.
    export BUILD_TARGET="rocm"
    export FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE

    # Skip Composable Kernel build, it only works on a few flagship ROCm arches.
    export FLASH_ATTENTION_SKIP_CK_BUILD=TRUE

    cd $_pkgname-$pkgver
    python -m build --wheel --no-isolation --skip-dependency-check
}

package() {
  export FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE
  cd $_pkgname-$pkgver
  install -Dm 644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  python -m installer --compile-bytecode=1 --destdir=$pkgdir dist/flash_attn-$pkgver-*.whl
}
