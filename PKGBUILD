# Maintainer: DonStar <88221313+donstar124@users.noreply.github.com>
pkgname=via-proxy
pkgver=0.5
pkgrel=1
pkgdesc='Run commands with proxy environment variables from a simple config file'
arch=('any')
license=('MIT')
depends=('bash' 'gawk' 'openbsd-netcat')
source=('via.sh')
sha256sums=('e00724b89f6d84e4ca570857b1df8d99bfafd6b00a213e73d99b508dffeaccc1')

package() {
  install -Dm755 via.sh "$pkgdir/usr/bin/via"
}
