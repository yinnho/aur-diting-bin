# Maintainer: yinnho <https://github.com/yinnho>
pkgname=diting-bin
pkgver=0.20.0
pkgrel=1
pkgdesc="Self-hosted Firecrawl & Playwright alternative in one Rust 1.101 + V8 15.8 binary (zero Chromium): HTTP API, CDP, W3C WebDriver BiDi, Firecrawl v1/v2, 16-tool MCP stdio, native WebMCP, 21-engine meta-search"
arch=('x86_64')
url="https://diting.aginx.net/"
license=('Apache-2.0')
depends=('glibc' 'gcc-libs' 'fontconfig')
provides=('diting')
conflicts=('diting')
source=("https://github.com/yinnho/diting/releases/download/v${pkgver}/diting-${pkgver}-x86_64-unknown-linux-gnu.tar.gz")
sha256sums=('d75fdfe140d1e9cff0677b05e0968f742e219a30e54dca9b54f86bfeff7e7872')

package() {
  cd "${srcdir}/diting-${pkgver}-x86_64-unknown-linux-gnu"
  install -Dm755 diting "${pkgdir}/usr/bin/diting"
  install -d "${pkgdir}/usr/share/diting/config"
  install -Dm644 config/*.json "${pkgdir}/usr/share/diting/config/"
}
