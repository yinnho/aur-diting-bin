# Maintainer: yinnho <https://github.com/yinnho>
pkgname=diting-bin
pkgver=0.23.0
pkgrel=1
pkgdesc="Self-hosted Firecrawl & Playwright alternative in one Rust 1.101 + V8 15.8 binary (zero Chromium): HTTP API, CDP, W3C WebDriver BiDi, Firecrawl v1/v2, 16-tool MCP stdio, native WebMCP, 21-engine meta-search"
arch=('x86_64')
url="https://diting.aginx.net/"
license=('Apache-2.0')
depends=('glibc' 'gcc-libs' 'fontconfig')
provides=('diting')
conflicts=('diting')
source=("https://github.com/yinnho/diting/releases/download/v${pkgver}/diting-${pkgver}-x86_64-unknown-linux-gnu.tar.gz")
sha256sums=('12f8888fe4d99127971a49d85876bc074b61052c0ff2f0530f0a6f7a2370c8a8')

package() {
  cd "${srcdir}/diting-${pkgver}-x86_64-unknown-linux-gnu"
  install -Dm755 diting "${pkgdir}/usr/bin/diting"
  install -d "${pkgdir}/usr/share/diting/config"
  install -Dm644 config/*.json "${pkgdir}/usr/share/diting/config/"
}
