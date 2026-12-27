# winmax3
# 0) 先确认 ttm 是模块（=m 走本方案；=y 内建则必须走 Limine cmdline）
modinfo ttm | grep pages_limit
zgrep CONFIG_DRM_TTM /proc/config.gz

# 1) 写配置：48 GiB = 12582912 页 × 4KB（页数 = GB × 262144）
sudo tee /etc/modprobe.d/ttm.conf <<'EOF'
options ttm pages_limit=12582912 page_pool_size=12582912
EOF
sudo mkinitcpio -P      # 关键：把 modprobe.d 打进 initramfs
# 或直接用 AMD 官方工具： pipx install amd-debug-tools && amd-ttm --set 48

# 2) 重启后验收
cat /sys/module/ttm/parameters/pages_limit    # 应显示 12582912
cat /proc/cmdline
