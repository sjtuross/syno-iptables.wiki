方法和步骤类似[DSM 6](https://github.com/sjtuross/syno-iptables/wiki/原生Docker-IPv6-NAT模式-(DSM-6))，针对DSM 7需略做调整。

⚠️ 操作之前，请确保ip6相关的ko和so模块都已安装到位

修改模块加载列表`/usr/syno/etc.defaults/iptables_modules_list`的方式在DSM 7中不起作用，经测试是因为系统内置命令iptablestool无法加载模块，原因未知。

采用最直接的方式，修改`/var/packages/Docker/scripts/start-stop-status`启动脚本，暂时没有更优雅的方式。

在docker启动之前用insmod命令加载模块，并更新`/var/packages/Docker/etc/dockerd.json`文件，确保ipv6, fixed-cidr-v6, ip6tables, experimental这4个参数存在，启用原生IPv6 NAT模式。

```bash
# install modules
iptablestool --insmod "${DockerServName}" ${InsertModules}

$DockerUpdaterBin postinst updatedockerdconf "$(get_install_volume_type)"

insmod /lib/modules/nf_nat_ipv6.ko &> /dev/null
insmod /lib/modules/nf_nat_masquerade_ipv6.ko &> /dev/null
insmod /lib/modules/ip6t_MASQUERADE.ko &> /dev/null
insmod /lib/modules/ip6table_nat.ko &> /dev/null
insmod /lib/modules/ip6table_raw.ko &> /dev/null
insmod /lib/modules/ip6table_mangle.ko &> /dev/null
cat /var/packages/Docker/etc/dockerd.json | jq '. + {experimental: true, "fixed-cidr-v6": "fd07::/64", ip6tables: true, ipv6: true}' > /var/packages/Docker/etc/dockerd.json2; mv -f /var/packages/Docker/etc/dockerd.json{2,}

# start docker
if ! start_docker_daemon; then
    exit 1
fi
```

⚠️ 群晖默认没创建docker这个组，需要把它创建出来并修复权限
```
sudo synogroup --add docker
sudo chown root:docker /var/run/docker.sock
```

重启docker (DSM 7.1需重启2次，否则在Docker应用内不显示网络信息，原因未知)

```bash
sudo synopkg restart Docker
```

查看docker状态

```bash
sudo synopkg status Docker
```

查看docker日志

```bash
sudo tail /var/log/Docker/docker.log -n 100
sudo tail /var/packages/Docker/var/log/docker.log -n 100 (DSM 7.1路径变化)
```

测试IPv6连通性

```bash
sudo docker run --rm busybox ping -6 -c4 2400:3200::1
```