# Maintainer: yinnho <https://github.com/yinnho>
pkgname=diting-bin
pkgver=0.16.4
pkgrel=1
pkgdesc="Self-hosted Firecrawl & Playwright alternative in one Rust + V8 binary (zero Chromium): HTTP API, CDP, Firecrawl v1/v2, 15-tool MCP stdio, native WebMCP, 21-engine meta-search"
arch=('x86_64')
url="https://diting.aginx.net/"
license=('Apache-2.0')
depends=('glibc' 'gcc-libs' 'fontconfig')
provides=('diting')
conflicts=('diting')
source=("https://github.com/yinnho/diting/releases/download/v${pkgver}/diting-${pkgver}-x86_64-unknown-linux-gnu.tar.gz")
sha256sums=('b3b30dbbf188e8d737d2966112d2d565efbba114499976ee3e0b6b41d1ef3e7f')

package() {
  cd "${srcdir}/diting-${pkgver}-x86_64-unknown-linux-gnu"
  install -Dm755 diting "${pkgdir}/usr/bin/diting"
  install -d "${pkgdir}/usr/share/diting/config"
  install -Dm644 config/*.json "${pkgdir}/usr/share/diting/config/"
}
