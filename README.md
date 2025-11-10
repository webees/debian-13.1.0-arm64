# debian-13.1.0

```
NEW_HOSTNAME="xxxxxx"; echo "$NEW_HOSTNAME" > /etc/hostname && hostnamectl set-hostname "$NEW_HOSTNAME" && if grep -q '^127\.0\.1\.1' /etc/hosts; then sed -i "s/^127\.0\.1\.1.*/127.0.1.1 $NEW_HOSTNAME/" /etc/hosts; else echo "127.0.1.1 $NEW_HOSTNAME" >> /etc/hosts; fi && hostnamectl status
```

```
apt install btop -y 
```

```
sudo sed -ri 's/^[#[:space:]]*(PasswordAuthentication|PermitRootLogin).*/\1 yes/' /etc/ssh/sshd_config
systemctl reload ssh
```

```
modprobe tcp_bbr 2>/dev/null || true
cat >/etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
sysctl --system

sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
```

```
cat >/etc/sysctl.d/99-forwarding.conf <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF

sysctl --system
```


```
#!/bin/bash
set -e

echo "🧩 [1/6] 更新系统并安装依赖..."
apt update -y
apt install -y apt-utils open-iscsi nfs-common cryptsetup dmsetup lvm2 kmod

echo "🔧 [2/6] 加载内核模块..."
for mod in dm_mod dm_crypt; do
  if ! lsmod | grep -q "^${mod}"; then
    echo "  ↳ 加载模块: $mod"
    modprobe "$mod"
  else
    echo "  ↳ 模块 $mod 已加载"
  fi
done

echo "📦 [3/6] 确保模块持久加载配置..."
CONF="/etc/modules-load.d/dm_crypt.conf"
touch "$CONF"
grep -qxF "dm_mod" "$CONF"   || echo "dm_mod"   >> "$CONF"
grep -qxF "dm_crypt" "$CONF" || echo "dm_crypt" >> "$CONF"

echo "🚫 [4/6] 停止并禁用 multipath 服务..."
for svc in multipathd.service multipathd.socket; do
  systemctl stop "$svc" 2>/dev/null || true
  systemctl disable "$svc" 2>/dev/null || true
  systemctl mask "$svc" 2>/dev/null || true
done

echo "🧹 [5/6] 清理无用包..."
apt autoremove -y

echo "✅ [6/6] 验证加载状态:"
lsmod | egrep 'dm_crypt|dm_mod' || echo "❌ 模块未加载"
systemctl is-active multipathd.service || echo "✅ multipath 已禁用"
```
