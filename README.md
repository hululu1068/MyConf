# 一些测试

### 机器性能测试
```
融合怪
curl -L https://github.com/spiritLHLS/ecs/raw/main/ecs.sh -o ecs.sh && chmod +x ecs.sh && bash ecs.sh
```
```
Bench.sh
wget -qO- bench.sh | bash
```
```
硬盘
curl -sL yabs.sh | bash -s -- -ig
```
### IP质量检测
```
bash <(curl -Ls http://IP.Check.Place)

bash <(curl -fsSL https://github.com/hululu1068/MyConf/raw/main/TEST/ip.sh)
```
  - 缺少依赖时会自动在临时目录准备工具，退出后清理。  
  - 使用 `-j` 可直接输出 JSON。

<p align="center">
  <img src="https://github.com/user-attachments/assets/85f801c0-ca06-40e4-aeb5-47a97ff4c216" alt="image" width="600">
</p>

### 网络测试
```
BestTrace
curl -Lo besttrace https://github.com/chika0801/tool/raw/main/besttrace && chmod +x besttrace
```
```
流媒体解锁
脚本适配OS: CentOS 6+, Ubuntu 14.04+, Debian 8+, MacOS, Android (Termux), iOS (iSH)
bash <(curl -L -s check.unlock.media)
```
```
奈飞测试
wget -O nf https://github.com/sjlleo/netflix-verify/releases/download/2.5/nf_2.5_linux_amd64 && chmod +x nf && clear && ./nf
```

---

### Snell 脚本

`snell.sh` 是 Snell v5/v6 交互式部署脚本，支持自动检测系统架构、安装依赖、下载服务端、生成配置、创建 systemd 服务，并带有基础管理和多用户管理菜单。

```bash
bash <(curl -fsSL https://github.com/hululu1068/MyConf/raw/main/TEST/snell.sh)
```


### SS2022 脚本

`ss2022.sh` 是基于 `shadowsocks-rust` 的 Shadowsocks 2022 交互式管理脚本，支持安装、重装、更新、修改配置、查看连接信息、查看日志和卸载。

```bash
bash <(curl -fsSL https://github.com/hululu1068/MyConf/raw/main/TEST/ss2022.sh)
```

说明：

- 默认使用 `2022-blake3-aes-256-gcm`
- 密钥会按 SS2022 生成或校验为合法 base64 key
- 使用 systemd 管理
- 适配主流Linux，需要 root 权限