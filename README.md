## CMFA Smart

Android GUI for [Clash.Meta](https://github.com/MetaCubeX/Clash.Meta), built on top of
[ClashMetaForAndroid](https://github.com/MetaCubeX/ClashMetaForAndroid) with the kernel replaced by
[vernesong/mihomo](https://github.com/vernesong/mihomo) (`Alpha`), so that `type: smart` proxy groups are supported.

Smart groups pick nodes by racing real connections instead of synthetic delay probes. The type is a fork-only
extension and does not exist in the upstream kernel.

### Requirement

- Android 5.0+ (minimum)
- Android 7.0+ (recommend)
- `armeabi-v7a`, `arm64-v8a`, `x86` or `x86_64` architecture

### Build

1. Update submodules

   ```bash
   git submodule update --init --recursive
   ```

2. Install **OpenJDK 21**, **Android SDK**, **NDK 29.0.14206865**, **CMake** and **Golang 1.24+**

3. Create `local.properties` in the project root with

   ```properties
   sdk.dir=/path/to/android-sdk
   ```

4. (Optional) Custom app package name. Add the following configuration to `local.properties`.

   ```properties
   custom.application.id=com.my.compile.clash
   remove.suffix=true
   ```

5. Create `release.keystore` in the project root and `signing.properties` next to it

   ```properties
   keystore.password=<key store password>
   key.alias=<key alias>
   key.password=<key password>
   ```

6. Build

   ```bash
   ./gradlew :app:assembleMetaRelease
   ```

### Differences from upstream

- Kernel submodule points to `vernesong/mihomo` `Alpha` instead of `MetaCubeX/mihomo`, which adds the `smart`
  proxy group type. The Kotlin side is unchanged.
- Toolchain: Java 21 sources, NDK 29.
- Own signing key and application id `com.creativeai.cmfa`, named `CMFA Smart`. It cannot be installed over the
  official CMFA build; uninstall that first.
- CI workflows were removed. Builds are produced locally from this repository.

### License

GPL-3.0, inherited from ClashMetaForAndroid. Corresponding source is this repository, including the kernel
submodule pinned to the commit in the build above. Changes relative to upstream are listed in the section above.
