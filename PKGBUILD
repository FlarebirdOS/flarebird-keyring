pkgname=flarebird-keyring
pkgver=$(date -u --iso | sed 's@-@@g')
pkgrel=1
pkgdesc="Flarebird keyring"
arch=('x86_64')
url="https://flarebirdos.github.io"
license=('GPL-3.0-or-later')
groups=('base')
install=${pkgname}.install
source=(flarebird.gpg
    flarebird-revoked
    flarebird-trusted)
sha256sums=(528b93aaeb1ed9e7eba1a3096808b100c4472c295d4f4eb36ac1fbd12bbe82ca
    e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    1e3b78149db103a9f2012381452ab83bee883bba391b3d7f379a7dc584ec7188)
validpgpkeys=(1045B302F387B97D916D63F425B733CC69E51A25)

package() {

    install -D -m0644 -t ${pkgdir}/usr/share/pacman/keyrings/ flarebird{.gpg,-trusted,-revoked}
}
