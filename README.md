# Hummer crDroid 13 Kernel (FinaSU + SUSFS)

面向 OnePlus Ace 5 Pro（`hummer` / `PKR110`）**crDroid 13（Android 17）** 的自定义内核构建仓库，基于 `crdroidandroid/android_kernel_oneplus_sm8750`（`17.0` 分支）源码构建，内置集成 **FinaSU**（SUSFS Inline 后端）与 **SUSFS v2.4.0**。

> **适用范围提醒**
>
> - 本仓库仅面向 **crDroid 13 (`17.0`)**；ColorOS / OxygenOS / LineageOS 请勿混刷。
> - 工作流会自动从你提供的官方 `YYYYMMDD-boot.img` 提取精确 commit、完整 `.config` 与 `vermagic`，确保与 ROM 内置的 `vendor_dlkm` 外置驱动模块完全兼容。

---

## 核心特性

- **精确底包对齐**：自动解析 crDroid 官方 `boot.img`，锁定对应的源码 commit 与 `UTS_RELEASE`（例如 `6.6.164-4k-g8dc24ab4282d`）。
- **Root 方案（FinaSU v2.1.1 Built-In）**：集成 [LyraVoid/FinaSU](https://github.com/LyraVoid/FinaSU)，采用 `CONFIG_KSU_HOOK_SUSFS_INLINE=y` 后端，自带 FolkZygisk、Sui 与 NoMount；构建时自动从官方 Release APK 提取证书签名注入内核。
- **隐蔽增强（SUSFS v2.4.0）**：集成 `simonpunk/susfs4ksu`（`gki-android15-6.6`）内核侧补丁，开启全部 SUSFS 子选项。
- **无损重打包输出**：直接基于 Boot Header v4 重打包为 `boot-finasu.img`，支持 `fastboot flash boot` 直接刷入，不依赖第三方 Recovery。

---

## 如何使用（GitHub Actions 自动构建）

1. 打开仓库的 **Actions → Build crDroid 13 hummer FinaSU + SUSFS → Run workflow**。
2. 填入参数：
   - **`boot_img_url`**：填入当前所运行 crDroid 版本的官方 `YYYYMMDD-boot.img` 下载链接（如 `20261223-boot.img`）。
   - **`finasu_tag`**：默认 `v2.1.1`（工作流会自动下载同版本配套 APK 并计算签名）。
   - **`susfs_commit`**：默认使用 FinaSU 官方验证过的 `simonpunk/susfs4ksu` 提交。
   - **`kernel_branch`**：默认 `17.0`。
3. 构建完成后，下载 Artifact 压缩包，里面包含：
   - `artifacts/boot-finasu.img`（及 `.sha256`、`Image`、`final.config`）
   - `artifacts/FinaSU_*.apk`（与本次内核签名严格配对的管理器）
   - `_debug/`（编译日志及补丁日志）

---

## 刷入与回滚

### 刷入步骤（不丢失任何数据）

1. 电脑进入 Fastboot 刷入内核：

   ```bash
   fastboot flash boot boot-finasu.img
   fastboot reboot
   ```

2. 开机后安装同次 Artifact 压缩包内的 `FinaSU_*.apk`，确认内核驱动与模块正常。

### 救砖回滚

若刷入后出现无法开机或驱动异常，进入 Fastboot 刷回原版 crDroid `YYYYMMDD-boot.img` 即可无损恢复：

```bash
fastboot flash boot 20261223-boot.img
fastboot reboot
```

---

## 后续 OTA 与补丁冲突说明

- 每次 crDroid 月度 OTA 升级后，只需将新版 `YYYYMMDD-boot.img` 链接填入 Actions 重新运行一遍，下载新生成的 `boot-finasu.img` 刷入即可。
- 若未来 crDroid 内核更新导致上游 `50_add_susfs_in_gki-android15-6.6.patch` 出现 hunk 冲突，可下载失败构建中的 `_debug/` 排错（含 `.rej` 文件），手工解决冲突后将完整补丁保存为仓库中的 `patches/50_susfs_crdroid.patch`（工作流会自动优先使用该补丁）。
