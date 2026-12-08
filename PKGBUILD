# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-mojo-service-manager
pkgver=0.0.1.r16178
pkgrel=1
pkgdesc='ChromeOS Mojo Service Manager daemon'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/mojo_service_manager'
license=('BSD-3-Clause')
depends=('abseil-cpp' 'cros-libbrillo' 'cros-libchrome' 'cros-vboot-reference')
makedepends=('cros-common-mk' 'cros-system-api' 'gn' 'ninja' 'clang' 'lld' 'llvm' 'compiler-rt' 'git' 'pkgconf' 'python' 'cros-dbus-client-headers' 'cros-protofiles' )
options=('!lto' 'staticlibs')
source=(
  'git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
  '0001-peercred-fallback.patch'
  '0003-seccomp-constants-arch.patch'
  '0004-fix-fake-lib-install-path.patch'
  'cros-mojo-service-manager.service'
  'arch_default.json'
)
sha256sums=(
  'SKIP'
  '321db9b4a0f3928262f63c9f530239d75ada46f55d8da5234ebe6b89a17540a8'
  '23f45fb794a243b1dbd6fce254559ebe5e3886081b4b007e9885144c383156d3'
  'a5216e730d57da758776c448f4fd676b9dd1a0830cb4ecf08d74bd908cbd2fd8'
  '9e8a7741b64fc4aa1ebb9e15e27cc9fdc9fd838fa36a0a2c2c47296d0b2227d5'
  '6347f171d563a626b2a240410e0c3268d4529dad727105906a03bdff61a85dcf'
)

_src_root() {
  local local_src="${CROS_LOCAL_SRC:-}"
  if [[ -n "${local_src}" && -d "${local_src}/tree/src/platform2" ]]; then
    printf '%s\n' "${local_src}/tree/src/platform2"
  elif [[ -n "${local_src}" && -d "${local_src}/src/platform2" ]]; then
    printf '%s\n' "${local_src}/src/platform2"
  elif [[ -n "${local_src}" && -d "${local_src}/platform2" ]]; then
    printf '%s\n' "${local_src}/platform2"
  else
    printf '%s\n' "${srcdir}/platform2"
  fi
}

prepare() {
  local src_dir
  src_dir="$(_src_root)"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    -cf - \
    LICENSE \
    mojo_service_manager \
    common-mk \
    .gn | tar -C "${srcdir}/work" -xf -

  cd "${srcdir}/work/mojo_service_manager"
  patch -Np1 -i "${srcdir}/0001-peercred-fallback.patch"
  patch -Np1 -i "${srcdir}/0004-fix-fake-lib-install-path.patch"

  rm -rf "${srcdir}/cros-common-mk-patched"
  cp -a /usr/share/cros-common-mk "${srcdir}/cros-common-mk-patched"
  patch -Np1 -d "${srcdir}/cros-common-mk-patched" -i "${srcdir}/0003-seccomp-constants-arch.patch"
}

build() {
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export NM=llvm-nm
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  # libc++ no longer includes <cstring>/<cstdint> transitively.
  export CXXFLAGS="${CXXFLAGS:-} -include cstring -include cstdint"
  export CROS_COMMON_MK_DIR="${srcdir}/cros-common-mk-patched"

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg mojo_service_manager \
    --src "${srcdir}/work/mojo_service_manager" \
    --out "${srcdir}/out" \
    --action deviterate
}

package() {
  platform2-arch-build \
    --pkg mojo_service_manager \
    --src "${srcdir}/work/mojo_service_manager" \
    --out "${srcdir}/out" \
    --action install | cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge

  install -Dm644 "${srcdir}/cros-mojo-service-manager.service" \
    "${pkgdir}/usr/lib/systemd/system/cros-mojo-service-manager.service"
  install -Dm644 "${srcdir}/arch_default.json" \
    "${pkgdir}/etc/mojo_service_manager/policy/arch_default.json"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
