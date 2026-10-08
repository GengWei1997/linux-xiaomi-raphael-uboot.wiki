# 🚀 自定义构建

## 方式一：下载预构建镜像

前往 [Releases](https://github.com/GengWei1997/linux-xiaomi-raphael-uboot/releases) 页面下载最新镜像，无需本地编译。

> ⚠️ `ubuntu-gnome` 镜像体积超过 2GB，请前往项目 [Actions → Artifacts](https://github.com/GengWei1997/linux-xiaomi-raphael-uboot/actions) 下载。

## 方式二：GitHub Actions 自定义构建（推荐）

1. **Fork** 本仓库至个人 GitHub 账号
2. 进入 **Actions** 页面 → 选择「构建系统镜像」工作流
3. 点击 **Run workflow**，自定义参数：

| 参数 | 说明 | 默认值 |
|:---:|:---|:---:|
| 构建模式 | `parallel` 并行构建 / `single` 单独构建 | `parallel` |
| 系统类型 | 支持逗号分隔，留空则全量构建 | 全部 |
| 内核版本 | 跟随 [Aospa-raphael-unofficial/linux](https://github.com/Aospa-raphael-unofficial/linux) 上游更新 | `7.3` |
| 构建工具 | `mmdebstrap` / `debootstrap` | `mmdebstrap` |
| Phosh 变体 | 仅 Phosh 镜像生效 | `phosh-core` |

4. 等待构建完成，镜像自动发布至 Releases

> 镜像特性、默认账户与 SSH 连接见 [README](https://github.com/GengWei1997/linux-xiaomi-raphael-uboot#readme)
