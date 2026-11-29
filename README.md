# JDCloud RE-SS-01 (亚瑟 AX1800 Pro) — LibWrt 25.12-nss

512MB 内存 / 12M kernel 分区版本专用构建。

- 基座: LiBwrt/LibWrt `25.12-nss` (Linux 6.12, NSS 满血, firewall4/nftables)
- 关键: `CONFIG_IPQ_MEM_PROFILE_512=y` (分支默认是 1024)
- 关键: `CONFIG_ATH11K_NSS_SUPPORT=y` → ath11k WiFi 硬件卸载 (自动选 512M profile)
- 补丁: `patches/950-ath11k-shrink-rx-buffer-rings.patch` → 512MB 环形缓冲减半, 防 OOM
- 产物: `openwrt-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin`

构建: Actions → build-jdcloud-re-ss-01 → Run workflow。
