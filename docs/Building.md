# Building Firewall Builder 6.0.2

All supported Qt 6 builds use the common source tree on `master`. For reproducible release builds, check out the corresponding release tag when published. The web-go project is not part of this build matrix.

## Supported platforms

| Target | Build environment | Package |
| --- | --- | --- |
| Debian 13 AMD64 | Debian trixie container, x86-64 | fwbuilder-6.0.2-debian13-amd64.deb |
| Debian 13 ARM64 | Debian trixie container, native ARM64 | fwbuilder-6.0.2-debian13-arm64.deb |
| Ubuntu 24.04 ARM64 | Native Ubuntu 24.04 ARM64 | fwbuilder-6.0.2-ubuntu24.04-arm64.deb |
| Ubuntu 26.04 ARM64 | Ubuntu 26.04 ARM64 container, Qt 6.10.x | fwbuilder-6.0.2-ubuntu26.04-arm64.deb |
| Windows AMD64 | Visual Studio 2022, Qt 6.8.3, x64-windows | ZIP and NSIS installer |
| Windows ARM64 | Visual Studio 2022, Qt 6.8.3 cross-compiled ARM64, arm64-windows | ZIP and NSIS installer |
| macOS ARM64 | Apple Silicon, native Homebrew Qt 6 | FirewallBuilder-6.0.2-qt6-arm64.dmg |

## Get the source

```bash
git clone https://github.com/neotel-at/fwbuilder.git
cd fwbuilder
git switch master
# Alternatively: git switch master
```

## GitHub Actions (Linux and Windows)

Open [Actions](https://github.com/neotel-at/fwbuilder/actions), select the desired workflow, choose Run workflow and select master (or the release tag if available). Download the resulting artifacts from the completed run. The Windows workflow builds both architectures in parallel. Linux push triggers use source/build-related path filters; Windows runs on pushes to master. macOS is manual only and normally built locally.

With authenticated GitHub CLI, from the checkout:

```bash
for workflow in debian13-qt6.yml debian13-qt6-arm64.yml ubuntu-2404-arm64.yml ubuntu-2604-arm64.yml windows-qt6.yml; do
  gh workflow run "$workflow" --ref master
done
gh run list --branch master
# After completion:
gh run download RUN_ID
```

## Debian 13 (AMD64 and ARM64)

Use a native Debian 13 environment matching the target architecture. Run as root for dependency installation (or use sudo).

```bash
apt-get update
apt-get install -y --no-install-recommends \
  ca-certificates git cmake ninja-build build-essential pkg-config \
  qt6-base-dev qt6-base-dev-tools qt6-tools-dev-tools \
  libxml2-dev libxslt1-dev libssl-dev libsnmp-dev \
  libpcre2-dev zlib1g-dev liblzma-dev libudev-dev fakeroot file binutils
```

From the source directory as a regular build user:

```bash
ARCH=$(dpkg --print-architecture)
# ARCH must be amd64 or arm64.
cmake -S . -B build-debian13 -G Ninja \
  -DUseQt6=ON -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_CXX_STANDARD=17 -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build-debian13 --parallel 2
cd build-debian13
cpack -G DEB \
  -D CPACK_PACKAGE_NAME=fwbuilder \
  -D CPACK_PACKAGE_FILE_NAME="fwbuilder-6.0.2-debian13-${ARCH}" \
  -D CPACK_DEBIAN_PACKAGE_MAINTAINER="Firewall Builder contributors" \
  -D CPACK_DEBIAN_PACKAGE_SHLIBDEPS=ON \
  -D CPACK_DEBIAN_PACKAGE_ARCHITECTURE="$ARCH"
```

CI references: [AMD64](../.github/workflows/debian13-qt6.yml), [ARM64](../.github/workflows/debian13-qt6-arm64.yml). ARM64 CI also installs the package in a clean Debian container and checks ELF architecture and shared libraries.

## Ubuntu 24.04 ARM64

Build on native ARM64 Ubuntu 24.04:

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake ninja-build pkg-config qt6-base-dev qt6-base-dev-tools \
  libxml2-dev libxslt1-dev zlib1g-dev libssl-dev libsnmp-dev dpkg-dev file
cmake -S . -B build-linux -G Ninja -DUseQt6=ON \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build-linux --parallel 2
```

For the release DEB, use the [Ubuntu 24.04 workflow](../.github/workflows/ubuntu-2404-arm64.yml), which stages the installation using DESTDIR, generates package metadata and dependencies using dpkg-shlibdeps, and verifies installation in a clean Ubuntu 24.04 container. The expected dependencies include libxml2 and libqt6core6t64. The commands above compile the source but do not produce the release DEB by themselves.

## Ubuntu 26.04 ARM64

Use the repository packaging script inside an ARM64 Ubuntu 26.04 container, on a host with Docker and ARM64 execution support:

```bash
docker run --rm --platform linux/arm64 \
  -v "$PWD:/workspace" -w /workspace ubuntu:26.04 \
  bash .github/scripts/build-ubuntu26-arm64-deb.sh
```

The script installs dependencies, builds and stages the application, generates the DEB and checks native Qt 6.10.x and libxml2-16 dependencies. Do not reuse the Ubuntu 24.04 package for Ubuntu 26.04. The script writes the package into the mounted checkout; container-generated files may be owned by root.

See [workflow](../.github/workflows/ubuntu-2604-arm64.yml) and [packaging script](../.github/scripts/build-ubuntu26-arm64-deb.sh).

## Install and verify Linux packages

On the matching distribution and architecture:

```bash
dpkg-deb -f ./PACKAGE.deb Architecture Depends
sudo apt install ./PACKAGE.deb
file /usr/bin/fwbuilder
ldd /usr/bin/fwbuilder
fwbuilder
```

Replace PACKAGE.deb with the actual filename. Check that ldd reports no missing libraries. Launch the GUI from a graphical session.

## Windows AMD64 and ARM64

The recommended release build is the [Windows workflow](../.github/workflows/windows-qt6.yml). It uses Visual Studio 2022, CMake, Qt 6.8.3 and vcpkg.

| Setting | AMD64 | ARM64 |
| --- | --- | --- |
| Qt architecture | win64_msvc2022_64 | win64_msvc2022_arm64_cross_compiled |
| CMake architecture | x64 | ARM64 |
| vcpkg triplet | x64-windows | arm64-windows |

For a local compile, install Visual Studio 2022 C++ tools (including ARM64 tools for that target), CMake, matching Qt and vcpkg. In PowerShell, with QT_ROOT_DIR and VCPKG_INSTALLATION_ROOT pointing to the installations:

```powershell
$arch = 'x64' # or ARM64
$triplet = 'x64-windows' # or arm64-windows
$env:CMAKE_PREFIX_PATH = $env:QT_ROOT_DIR
& "$env:VCPKG_INSTALLATION_ROOT/vcpkg.exe" install "libxml2:$triplet" "libxslt:$triplet" "openssl:$triplet" "zlib:$triplet" "liblzma:$triplet"
cmake -S . -B build-win -G "Visual Studio 17 2022" -A $arch -DUseQt6=ON "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake" "-DVCPKG_TARGET_TRIPLET=$triplet"
cmake --build build-win --config Release --parallel 2
cmake --install build-win --config Release
```

Use a fresh build directory when changing architecture. These local commands are a compilation guide, not the complete release packaging procedure. For packaging, follow the workflow's Stage portable distribution and Build NSIS installer steps.

- AMD64 uses windeployqt.
- ARM64 copies Qt runtime DLLs and plugins from the ARM64 target Qt installation; do not deploy x64 Qt DLLs into ARM64 packages.
- Bundle vcpkg runtime DLLs; zlib may be named z.dll or libz.dll. Do not rename the DLL.
- Verify all staged EXE/DLL PE machine types before packaging.
- NSIS produces the installer using [windows-qt6.nsi](../packaging/windows-qt6.nsi).

Artifacts: fwbuilder-6.0.2-win-amd64.zip, fwbuilder-6.0.2-win-amd64-setup.exe, fwbuilder-6.0.2-win-arm64.zip and fwbuilder-6.0.2-win-arm64-setup.exe.

## macOS ARM64 (local)

Requirements: Apple Silicon Mac, Xcode Command Line Tools, native ARM64 Homebrew at /opt/homebrew. The script installs missing Homebrew dependencies (cmake, ninja, pkgconf, libxml2, libxslt, net-snmp, openssl@3, brotli, qtbase and qttools).

```bash
xcode-select --install # only if not already installed
./build-macos-arm64.sh --qt6 --dmg
```

Output:

```text
build-arm64-qt6/release/FirewallBuilder-6.0.2-qt6-arm64.dmg
```

Other script modes: --configure-only, --build, --install. The script locates macdeployqt, bundles Qt and transitive dylib dependencies (including Brotli), and signs the application ad hoc. Ad-hoc signing is not Developer ID signing or notarization. Test the DMG on a separate Apple Silicon Mac without Homebrew dependencies before public distribution.

See [build-macos-arm64.sh](../build-macos-arm64.sh). GitHub macOS CI is optional and manually triggered only.

## Release maintenance

- Update [cmake/VERSION.cmake](../cmake/VERSION.cmake) and the version-specific package names and metadata in the workflows, Ubuntu 26 packaging script, macOS script and NSIS installer. Version strings are not yet fully centralized.
- Build all six CI targets and the local macOS target from the intended release source.
- Verify packages on matching clean target systems, including GUI startup.
- Merge validated changes into master and create/push an annotated release tag.
- Download CI artifacts and retain the local DMG; tagging alone does not publish a GitHub Release or attach artifacts.

## Troubleshooting

- Wrong Qt or architecture: use a clean build directory and matching native dependencies.
- Ubuntu 26: check pkg-config --modversion Qt6Core and the generated libxml2-16 dependency.
- Windows 0xc000007b: check EXE/DLL architecture and ARM64 Qt plugin deployment.
- Windows zlib packaging: check for both z.dll and libz.dll in the staged runtime.
- macOS deployment: check native Homebrew, macdeployqt discovery and bundled dylibs.
