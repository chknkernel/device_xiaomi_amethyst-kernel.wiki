## **Building this source**:
- You can either use `CI/CD`, `kleaf (bazel)`, or `build.sh (deprecated)` to build this kernel.
- https://source.android.com/docs/setup/build/building-kernels#building

#### **Building using CI/CD (Actions)**
- GitHub actions can be used to automatically build the kernel with all of it's configurations
- It can also be used to build other common kernels, provided the same build structure
- [chickendrop89/ack-build-workflow](https://github.com/chickendrop89/ack-build-workflow)

#### **Cloning the source, and build environment manually**:
- There is a [custom `repo` manifest](https://github.com/chickendrop89/device_xiaomi_gemstones-kernel/blob/readme/chickernel.xml) in the [readme](https://github.com/chickendrop89/device_xiaomi_gemstones-kernel/tree/readme) branch root directory, Download it, and move it into some directory.
- If you are planning to build a custom source, follow the steps in [#Forking](https://github.com/chickendrop89/device_xiaomi_gemstones-kernel/wiki/Build-notes#forking) before the last step here
- Expecting the manifest is in the current directory, execute these commands
```shell
repo init -u https://android.googlesource.com/kernel/manifest -m $(pwd)/chickernel.xml
repo sync --fetch-submodules
```

<details>
  <summary><b>💚 Building using kleaf (bazel)</b></summary>

  #### **Building using kleaf**

  ```shell
  # --config=fast speeds up the build
  bazel build //common:<build config>
  ```
  - After building, the artifacts can be found somewhere at `bazel-out`
  
  **Kleaf accepts these configurations:**
  - `chickernel`
  - `chickernel_ksun`
  - `chickernel_ksun_susfs`

</details>
<details>
  <summary><b>📜 Building using build script</b></summary>

  #### **Building using build script**

  ```shell
  BUILD_CONFIG=common/<build config>
  FAST_BUILD=1 # Not required, forces thinLTO
  
  build/config.sh nconfig # Edit build configuration
  build/build.sh # Build the kernel
  ``` 
  - After building, the artifacts can be found at `out/dist/android13-5.15`
  
  **Build script accepts these configurations:**
  - `build.config.gki.aarch64.chickernel`
  - `build.config.gki.aarch64.chickernel.ksun`
  - `build.config.gki.aarch64.chickernel.ksun.susfs`

</details>

------

### **Forking**
When forking this repo, **unselect this option!**
```
[x] Copy the "readme" branch only
```

Then, later in the cloning step (if following the guide and building manually). Edit these lines in the downloaded `chknkernel.xml`:
```xml
<remote name="common-repo" fetch="(YOUR GITHUB USER URL)"/>  
```

And if you entered a different repository name, or changed branch name. Edit this line as well:
```xml
<project path="common" name="(YOUR FORK NAME)" remote="common-repo" revision="(YOUR FORK BRANCH)" >
  <linkfile src="." dest=".source_date_epoch_dir" />
</project>
```

### **Upstreaming the source:**
- I usually upstream the source by checking what's the newest tag on [google's
kernel/common project](https://android.googlesource.com/kernel/common/+refs),
and go from there.
- Example: upstreaming the kernel to latest ACK tag at the moment of this edit.
```shell
git remote add ack https://android.googlesource.com/kernel/common
git fetch ack android14-6.1-2026-09
git merge ack/android14-6.1-2026-09

# Then fix merge conflicts if any
```
