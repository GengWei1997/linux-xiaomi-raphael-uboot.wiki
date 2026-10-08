# 🔧 安装教程

## 前置条件

- ✅ 设备已完成 **Bootloader 解锁**
- ✅ 电脑已安装 `adb` / `fastboot` 工具
- ✅ 下载镜像压缩包，解压获取：
  - `rootfs.img` — 系统镜像（内部为 GPT 分区: `Boot` 启动分区含 systemd-boot 引导 + `Root` 根分区）
  - [u-boot.img](https://github.com/GengWei1997/linux-xiaomi-raphael-uboot/releases/tag/v1.0.0) — U-Boot 引导

## 刷机命令

```bash
# 1. 进入 Fastboot 模式
adb reboot bootloader

# 2. 擦除分区
fastboot erase dtbo
fastboot erase boot
fastboot erase userdata

# 3. 刷入镜像（内核与 initramfs 已包含在 rootfs.img 的 Boot 分区中）
fastboot flash boot u-boot.img
fastboot flash userdata rootfs.img

# 4. 重启设备
fastboot reboot
```

> 镜像采用 GPT 分区表（Boot ESP + Root ext4），分区细节见 [README](https://github.com/GengWei1997/linux-xiaomi-raphael-uboot#readme)。
