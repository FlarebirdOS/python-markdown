pkgname=python-markdown
pkgver=3.9.0
pkgrel=1
pkgdesc="Python implementation of John Gruber's Markdown"
arch=('x86_64')
url="https://python-markdown.github.io"
license=('BSD-3-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/Python-Markdown/markdown/releases/download/${pkgver}/${pkgname#*-}-${pkgver%.*}.tar.gz)
sha256sums=(d2900fe1782bd33bdbbd56859defef70c2e78fc46668f8eb9df3128138f2cb6a)

build() {
    cd ${pkgname#*-}-${pkgver%.*}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver%.*}

    python3 -m installer --destdir=${pkgdir} dist/*.whl
}
