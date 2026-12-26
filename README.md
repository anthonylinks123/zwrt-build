# ZWRT 固件云端编译（F7615MV3）

用 GitHub Actions 自动编译中兴 ZXHN F7615MV3 的 OpenWrt 固件，无需本地 Linux 环境。

## 目录结构

```
.
├── .github/workflows/build-zwrt.yml   # 编译工作流
└── configs/my.config                  # 机型 + 插件配置
```

## 操作步骤（5 步）

### 第 1 步：新建 GitHub 仓库

登录 GitHub → 右上角 `+` → New repository → 仓库名随意（如 `zwrt-build`）→ 选 **Public**（免费额度才够）→ Create。

### 第 2 步：上传这两个文件

把本目录的 `.github/workflows/build-zwrt.yml` 和 `configs/my.config` 两个文件（**保留目录结构**）上传到仓库。

最简单的方式：
1. 在仓库页点 `Add file` → `Upload files`；
2. 先传 `configs/my.config`；
3. 再点 `Add file` → `Create new file`，文件名填 `.github/workflows/build-zwrt.yml`，把内容粘贴进去。

> 或者本地 git 操作：
> ```bash
> git init && git add . && git commit -m "init"
> git remote add origin https://github.com/你的用户名/zwrt-build.git
> git push -u origin main
> ```

### 第 3 步：触发编译

仓库页点 **Actions** 标签 → 左侧选 **"Build ZWRT Firmware"** → 右侧 **Run workflow** 按钮 → 直接 **Run workflow**（配置路径保持默认 `configs/my.config`）。

### 第 4 步：等待编译完成

编译约 **20~40 分钟**（首次更久，因为要下载所有源码和工具链）。Actions 页面会显示黄色进度条，变绿勾即成功。

### 第 5 步：下载固件

编译完成后，回到仓库首页，右侧会出现一个 **Release**（名字形如 `ZWRT F7615MV3 build 1`），下载里面两个文件：

| 文件 | 用途 |
|------|------|
| `...-initramfs.itb` | 内存引导包（TFTP 启动用） |
| `...-squashfs-sysupgrade.bin` | 正式持久化包（刷入闪存） |

---

## 已勾选的插件

- `luci-app-zte-sqm`：NPU 硬件流控（中兴平台 SQM，走硬件加速）
- `luci-app-fwupdate`：固件在线检测升级
- `luci-app-zte-iptv`：IPTV 组播/转单播（你有 IPTV 需求）
- `luci-theme-aerowrt`：现代主题
- `luci-app-ddns` / `luci-app-upnp`：DDNS + UPnP

如需增减插件，编辑 `configs/my.config` 里对应行（取消注释 = 启用，注释 = 禁用），再重新 Run workflow 即可。

---

## 常见问题

- **编译失败**：点开 Actions 里失败的 job 看红色报错，多数是某插件依赖缺失，把 `my.config` 里对应的插件行注释掉重跑即可。
- **免费额度**：Public 仓库 GitHub Actions 免费，Private 仓库每月有 2000 分钟限制（编译一次约 40 分钟，也够用）。
- **更新固件**：以后想升级，直接回到 Actions 重新 Run workflow（会拉最新源码重新编译）。
