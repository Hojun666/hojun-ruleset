# hojun-ruleset

跨平台代理客户端配置模板集合：用同一套分流思路，分别适配 Clash Party（Mihomo 内核）、Quantumult X 和 Surge。

> 本仓库只存**配置模板**，不含任何节点或订阅链接。请自行填写订阅地址，不要把带 Token 的订阅链接提交到公开仓库。

## 目录结构

| 路径                                              | 适用客户端                        | 平台                      | 说明                             |
| ----------------------------------------------- | ---------------------------- | ----------------------- | ------------------------------ |
| `ClashParty/ClashParty.yaml`                    | Clash Party 及其他 Mihomo 内核客户端 | Windows / macOS / Linux | 主配置：节点订阅 + 策略组 + 远程规则集         |
| `QuantumultX/QuantumultX.conf`                  | Quantumult X                 | iOS                     | 主配置：策略组 + 远程规则 / 重写 / 任务       |
| `QuantumultX/FILTER_LAN`、`FILTER_REGION`        | Quantumult X                 | iOS                     | 本地规则片段：局域网、中国大陆直连              |
| `QuantumultX/javdb.snippet`、`sub-store.snippet` | Quantumult X                 | iOS                     | 本地规则 / 重写片段                    |
| `Surge/Surge.conf`                              | Surge                        | iOS / macOS             | 主配置：策略组 + 远程规则集 + MITM/MTProto |
| `Surge/Surge配置参数说明.conf`                        | —                            | —                       | 参数速查手册（参考用，不适合日常使用）            |
| `Surge/surge官方配置.conf`                          | —                            | —                       | Surge 官方最简示例，留作参考              |

## 特性

- **统一分流分类**：AIGC、Apple、Microsoft、Telegram、Game、PayPal、YouTube、Netflix、Disney+、Spotify、TikTok、BiliBili、国内外媒体等，各客户端分组名称保持一致。
- **地区节点组**：香港 / 美国 / 日本 / 韩国 / 新加坡（Quantumult X 与 Surge 另含中国台湾），按节点名称正则自动归类，配合 `fallback` / `smart` 做故障转移和延迟优选。
- **规则自动更新**：规则集来自 [Rabbit-Spec/Clash](https://github.com/Rabbit-Spec/Clash)、[Rabbit-Spec/Surge](https://github.com/Rabbit-Spec/Surge)、[Repcz/Tool](https://github.com/Repcz/Tool) 等上游，Clash 每 24 小时、QX 每 48 小时拉取一次。
- **国内网络优化**：国内 DNS + DoH、fake-ip、Sniffer、GEOIP(CN) 直连、局域网直连；QX 侧附带广告拦截重写规则。
- **开箱即用的图标**：策略组带 `icon-url`，导入后面板分组一眼可辨。

## 快速开始

### 1. Clash Party / Mihomo

1. 把 `ClashParty/ClashParty.yaml` 导入客户端，并设为当前配置。
2. 编辑 `proxy-providers` 段，把订阅地址填进 `url`：
   ```yaml
   proxy-providers:
     我的节点:
       url: 'https://你的订阅链接'
       type: http
       interval: 86400
   ```
3. 订阅站若对请求头敏感，保留模板里已设置的 `headers: {User-Agent: clash}`；触发 403 时先确认订阅链接本身有效、且没有短时间高频拉取。
4. **端口**：模板中 `mixed-port: 7892` 是 HTTP + SOCKS5 混合端口。Windows 系统代理应填 `127.0.0.1:7892`。`redir-port: 7893` / `tproxy-port: 7894` 是 Linux 透明代理专用，Windows 上内核不监听，别填进系统代理。
5. `tun.enable` 默认 `false`，用系统代理即可，不需要管理员权限。要用 TUN 需改为 `true` 并以管理员身份运行客户端。
6. 导入后检查节点是否加载、规则集是否拉取成功，再选 `Proxy` 组的出口。

### 2. Quantumult X

1. 导入 `QuantumultX/QuantumultX.conf`。
2. 在 `[server_remote]` 中加入你的订阅地址（节点不从本仓库提供）。
3. 把同目录下的 `FILTER_LAN`、`FILTER_REGION`、`javdb.snippet`、`sub-store.snippet` 放到 Quantumult X 的 `Profiles` 目录——配置里是按文件名相对引用的。
4. `[filter_remote]` / `[rewrite_remote]` / `[task_local]` 里的第三方资源按需开关，不需要的条目删掉或改成 `enabled=false`。
5. `[mitm]` 目前只托管 `www.google.cn`，如需更多重写规则请自行补充主机名。

### 3. Surge

1. 导入 `Surge/Surge.conf`。
2. 替换 `我的节点 = select, policy-path=你的订阅链接` 中的占位符。
3. `[Host]` 是特定机场的域名重映射，`[MTProto]` 的 `secret` 也是示例值——换成你自己的或删掉。
4. 在 `Proxy` 组选定出口，其他分组按用途单独微调。

## 常见问题

- **导入后完全没网**：先确认订阅链接已填；再确认系统代理端口等于内核实际监听的端口（Clash 模板是 `7892`），端口对不上请求就送不到内核。
- **节点数为 0**：订阅链接失效、被限流返回 403，或请求头被拦截。先在浏览器验证订阅链接能否拿到内容。
- **规则集全部加载失败**：Clash 模板里规则集走 `Proxy` 组拉取，节点为空时会连锁失败；先修好节点再看规则。
- **国内站点被代理**：检查 `China.list` / `ChinaCIDR.list` 是否正常更新，`FILTER_REGION` 是否放到了 QX 的 Profiles 目录。

## 来源与致谢

本仓库的配置在以下项目基础上修改整理，规则与图标版权归各原作者所有：

- [Rabbit-Spec/Clash](https://github.com/Rabbit-Spec/Clash) — Clash 规则集与 `Clash_Max` 模板
- [Repcz](https://github.com/Repcz)、[KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX) — Quantumult X 模板与规则
- [scomper/Surge](https://github.com/scomper/Surge)、[Surge 官方手册](https://manual.nssurge.com/) — 参数说明参考

## 免责声明

本仓库仅提供网络配置模板，不提供任何代理节点服务，也不保证规则的实时性与正确性。使用前请了解并遵守所在地区的法律法规。
