# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=artcraft-launcher-bin
_pkgname=artcraft-launcher
pkgver=0.21.3
pkgrel=1
pkgdesc='Install, update and launch the Craft App Suite (prebuilt binary)'
arch=('x86_64')
url='https://github.com/storytold/craft-launcher'
license=('MIT' 'Apache-2.0')
depends=(
  'gcc-libs'
  'glibc'
  'hicolor-icon-theme'
  'libxkbcommon'
  'libxkbcommon-x11'
  'vulkan-icd-loader'
)
optdepends=(
  'alsa-lib: sound support'
  'pipewire-alsa: audio playback and recording via PipeWire'
  'pulseaudio: audio playback and recording via PulseAudio'
  'wayland: native Wayland display support'
  'libx11: X11 and XWayland display support'
  'vulkan-driver: GPU rendering through Vulkan'
  'xdg-desktop-portal: native desktop integration and file dialogs'
)
provides=("${_pkgname}=${pkgver}")
conflicts=("${_pkgname}" "${_pkgname}-git" "${_pkgname}-appimage")
options=('!strip' '!debug')
source=(
  "${_pkgname}-${pkgver}-linux-x86_64.tar.gz::https://github.com/storytold/craft-launcher/releases/download/v0.21.3/artcraft-launcher-0.21.3-linux-x86_64.tar.gz"
)
sha256sums=(
  'dba2dc439b95410501832dac1277a22f1694c333d80a975289e5750be225dec9'
)

package() {
  cd "${srcdir}/${_pkgname}-${pkgver}-linux-x86_64"
  install -Dm0755 -t "${pkgdir}/usr/bin/" "bin/${_pkgname}" bin/craft-ai-mcp
  cp -a --no-preserve=ownership share "${pkgdir}/usr/"
  if [[ -d "${pkgdir}/usr/share/doc/${_pkgname}" ]]; then
    install -dm0755 "${pkgdir}/usr/share/licenses/${pkgname}"
    for f in LICENSE-APACHE LICENSE-MIT NOTICE; do
      if [[ -f "${pkgdir}/usr/share/doc/${_pkgname}/${f}" ]]; then
        mv "${pkgdir}/usr/share/doc/${_pkgname}/${f}" "${pkgdir}/usr/share/licenses/${pkgname}/"
      fi
    done
  fi
}
