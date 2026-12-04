## 🏗️ **Building this source**:
- You can either use `CI/CD` or `kleaf (bazel)` to build this kernel natively.
- Other methods like creating your own build scripts are also an option (if you hate `kleaf/bazel`), but it's not supported by me.
- https://source.android.com/docs/setup/build/building-kernels#building

### **☁️ Building using CI/CD (GitHub actions)**:
- GitHub actions can be used to automatically build the kernel
- It can also be used to build other common kernels, provided the same build structure
- [chkndrp/ack-build-workflow](https://github.com/chkndrp/ack-build-workflow)

### 🌿 Building using Kleaf (Bazel):
#### **Cloning the source, and build environment manually**:
- Before everything, make sure your system has development tools (`build-essential` on debian, `development-tools` group on fedora/rhel) and `repo` + `git` installed
- There is a [custom `repo` manifest](https://github.com/chkndrp/device_xiaomi_amethyst-kernel/blob/readme/chknkernel.xml) in the [readme](https://github.com/chkndrp/device_xiaomi_amethyst-kernel/tree/readme) branch root directory, Download it, and move it into some directory.
  - If you are planning to build a custom source, follow the steps in [#Forking](https://github.com/chkndrp/device_xiaomi_amethyst-kernel/wiki/Build-notes#forking) before the last step here
- Expecting the manifest is in the current directory, execute these commands
```shell
repo init -u https://android.googlesource.com/kernel/manifest -m $(pwd)/chknkernel.xml
repo sync --recurse-submodules
```
#### Building the kernel:
```shell
# Standard build with FullLTO
tools/bazel build //common:<build config>

# For faster build with ThinLTO. Recommended for low-RAM build workstations:
tools/bazel build --config=fast //common:<build config>
```
- Kleaf accepts this build configuration (so far) (others will be appended in the future):
  - `chknkernel`
- After building, the artifacts can be found somewhere at `bazel-bin/common/chknkernel`

------

## 🍴 **Forking**:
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

## 📤 **Upstreaming the source:**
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
