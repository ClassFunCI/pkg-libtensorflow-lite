# Maintainer: strongtz

pkgname=libtensorflow-lite
pkgver=2.20.0
pkgrel=1
pkgdesc='TensorFlow Lite shared library with GPU, XNNPACK and RUY support'
arch=('aarch64')
url='https://github.com/tensorflow/tensorflow'
license=('Apache-2.0')
depends=('gcc-libs' 'abseil-cpp-20250127')
makedepends=('cmake' 'git' 'opencl-headers' 'python')
source=("${pkgname}::git+https://github.com/tensorflow/tensorflow.git#tag=v${pkgver}"
        'tensorflowlite_c.pc')
sha256sums=('SKIP'
            'SKIP')

_tf_major=${pkgver%%.*}
_tf_rest=${pkgver#*.}
_tf_minor=${_tf_rest%%.*}
_tf_patch=${_tf_rest#*.}

prepare() {
  cd "${pkgname}"

  # Force tensorflow-lite to be built as SHARED, while keeping all
  # FetchContent dependencies as static libraries.
  sed -i 's/^add_library(tensorflow-lite$/add_library(tensorflow-lite SHARED/' \
    tensorflow/lite/CMakeLists.txt

  # Remove TFL_STATIC_LIBRARY_BUILD define so that C API symbols get
  # __attribute__((visibility("default"))) for proper .so exports.
  sed -i '/if (NOT BUILD_SHARED_LIBS)/,/endif()/d' \
    tensorflow/lite/CMakeLists.txt
}

build() {
  cmake -S "${pkgname}/tensorflow/lite" -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
    -DCMAKE_CXX_FLAGS="-DTF_MAJOR_VERSION=${_tf_major} -DTF_MINOR_VERSION=${_tf_minor} -DTF_PATCH_VERSION=${_tf_patch} -DTF_VERSION_SUFFIX='\"\"'" \
    -DTFLITE_ENABLE_XNNPACK=ON \
    -DTFLITE_ENABLE_NNAPI=OFF \
    -DTFLITE_ENABLE_RUY=ON \
    -DTFLITE_ENABLE_LABEL_IMAGE=OFF \
    -DTFLITE_ENABLE_GPU=ON \
    -DTFLITE_ENABLE_INSTALL=OFF

  cmake --build build -j"$(nproc)"
}

package() {
  # Install shared library
  install -Dm755 build/libtensorflow-lite.so \
    "${pkgdir}/usr/lib/libtensorflow-lite.so"

  # Link libtensorflowlite_c.so
  ln -s /usr/lib/libtensorflow-lite.so \
    "${pkgdir}/usr/lib/libtensorflowlite_c.so"

  # Install headers (TFLite and its dependencies)
  cd "${pkgname}"
  local _header_dirs=(
    tensorflow/lite
    tensorflow/compiler/mlir/lite
    tensorflow/core
    tensorflow/c
  )
  for _dir in "${_header_dirs[@]}"; do
    [ -d "$_dir" ] || continue
    find "$_dir" -name '*.h' -not -path '*test*' | while read -r hdr; do
      install -Dm644 "${hdr}" "${pkgdir}/usr/include/${hdr}"
    done
  done

  # Install vendored dependency headers to a private directory so they
  # don't collide with system packages (e.g. flatbuffers, abseil, eigen).
  # pkg-config Cflags puts this path first so consumers pick them up.
  local _vendordir="${pkgdir}/usr/lib/libtensorflow-lite/include"
  cd "${srcdir}/build"
  find flatbuffers/include/flatbuffers -name '*.h' | while read -r hdr; do
    install -Dm644 "${hdr}" "${_vendordir}/${hdr#flatbuffers/include/}"
  done
  find abseil-cpp/absl -name '*.h' -not -path '*test*' | while read -r hdr; do
    install -Dm644 "${hdr}" "${_vendordir}/${hdr#abseil-cpp/}"
  done
  find eigen/Eigen -type f ! -name 'CMakeLists.txt' | while read -r hdr; do
    install -Dm644 "${hdr}" "${_vendordir}/${hdr#eigen/}"
  done
  find eigen/unsupported/Eigen -type f ! -name 'CMakeLists.txt' | while read -r hdr; do
    install -Dm644 "${hdr}" "${_vendordir}/${hdr#eigen/}"
  done

  # License
  install -Dm644 "${srcdir}/${pkgname}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"

  # pkg-config
  install -Dm644 "${srcdir}/tensorflowlite_c.pc" \
    "${pkgdir}/usr/lib/pkgconfig/tensorflowlite_c.pc"

  # hack for misssing symbol
  if ! grep -q 'LTS 20250127.1' "${srcdir}/${pkgname}/third_party/xla/third_party/absl/workspace.bzl"; then
    error 'Unknown abseil version, please repatch'
    return 1
  fi

  patchelf \
    --add-needed /usr/lib/libabsl_log_internal_message.so.2501.0.0 \
    "${pkgdir}/usr/lib/libtensorflow-lite.so"
}
