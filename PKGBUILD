# Maintainer: yinnho <https://github.com/yinnho>
pkgname=diting-bin
pkgver=0.16.3
pkgrel=1
pkgdesc="Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary (zero Chromium): HTTP API, CDP, Firecrawl v1/v2, 15-tool MCP stdio, native WebMCP, 21-engine meta-search"
arch=('x86_64')
url="https://diting.aginx.net/"
license=('Apache-2.0')
depends=('glibc' 'gcc-libs' 'fontconfig')
provides=('diting')
conflicts=('diting')
source=("https://github.com/yinnho/diting/releases/download/v${pkgver}/diting-${pkgver}-x86_64-unknown-linux-gnu.tar.gz")
sha256sums=('58e8a5e5226342a1436e3cbb7f1afa67ab194b42fce09064e81939873c3bdac0')

package() {
  cd "${srcdir}/diting-${pkgver}-x86_64-unknown-linux-gnu"
  install -Dm755 diting "${pkgdir}/usr/bin/diting"
  install -d "${pkgdir}/usr/share/diting/config"
  install -Dm644 config/*.json "${pkgdir}/usr/share/diting/config/"
}
