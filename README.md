# debian-13.1.0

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
