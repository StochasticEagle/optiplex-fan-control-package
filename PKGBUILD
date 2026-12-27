# Maintainer: Aaron Stone <https://gitlab.com/StochasticEagle>
pkgname=optiplex-fan-control
pkgver=2.0.0
pkgrel=1
pkgdesc="Fan control daemon for Dell OptiPlex SFF series"
arch=('i686' 'x86_64')
url="https://gitlab.com/StochasticEagle/optiplex-fan-control"
source=("$pkgname-$pkgver.tar.gz::$url/-/archive/v$pkgver/$pkgname-v$pkgver.tar.gz")
license=('0BSD')
depends=('bash' 'msr-tools' 'lm_sensors' 'glibc')
install=optiplex-fan-control.install
sha256sums=('d04c669e8c4e2503aa217bc4650e794c8eab1fad8074247b33113dffef8ad4fe')

build() {
  # Use a wildcard to enter the directory created by the GitLab archive
  cd "$srcdir/$pkgname-v$pkgver"
  make
}

package() {
  cd "$srcdir/$pkgname-v$pkgver"

  # 1. Install Binaries to /usr/bin
  install -Dm755 optiplex-fan-daemon "$pkgdir/usr/bin/optiplex-fan-daemon"

  # 2. Configuration (User Editable in /etc)
  install -Dm644 optiplex-fan-config "$pkgdir/etc/optiplex-fan-config"

  # 3. Systemd Service
  install -Dm644 optiplex-fan.service "$pkgdir/usr/lib/systemd/system/optiplex-fan.service"
}
