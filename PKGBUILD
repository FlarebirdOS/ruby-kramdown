pkgname=ruby-kramdown
pkgver=2.5.1
pkgrel=1
pkgdesc="Fast, pure Ruby Markdown superset converter, using a strict syntax definition"
arch=('x86_64')
url="https://kramdown.gettalong.org"
license=('MIT')
depends=('ruby')
makedepends=()
options=('!emptydirs')
source=(https://github.com/gettalong/kramdown/archive/REL_${pkgver//./_}/${pkgname#*-}-REL_${pkgver//./_}.tar.gz)
sha256sums=(4da8cdac0ce0adf97d78d521159b7d07d2b42bf80e740b231f24cf5f02148d38)

prepare() {
    cd ${pkgname#*-}-REL_${pkgver//./_}

    rake gemspec

    sed -r 's|~>|>=|g' -i ${pkgname#*-}.gemspec
}

build() {
    cd ${pkgname#*-}-REL_${pkgver//./_}

    gem build ${pkgname#*-}.gemspec
}

package() {
    cd ${pkgname#*-}-REL_${pkgver//./_}

    local _gemdir="$(gem env gemdir)"
    
    gem install --ignore-dependencies --no-user-install -i ${pkgdir}${_gemdir} -n ${pkgdir}/usr/bin ${pkgname#*-}-${pkgver}.gem

    install -d ${pkgdir}/usr/share/man/man1
    mv ${pkgdir}/${_gemdir}/gems/kramdown-${pkgver}/man/man1/kramdown.1 ${pkgdir}/usr/share/man/man1
    rm ${pkgdir}/${_gemdir}/cache/${pkgname#*-}-${pkgver}.gem
    rm -r ${pkgdir}/${_gemdir}/gems/kramdown-${pkgver}/test

}

