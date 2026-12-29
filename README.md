# ProxyResource

自用代理配置，包含 [Loon](#loon) 和 [Mihomo](#mihomo)。

## Loon

适用于 iOS 和 macOS。支持同时使用多个订阅和本地节点，按名称自动识别地区、倍率和线路类型。日常分流主要用「默认代理」，AI 服务可以单独选节点，下载和视频可以按需指定「大流量」。

**[导入到 Loon](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2FKuaiCode%2FProxyResource%2Fmain%2FLoon%2FLoon_Config.lcf)** · [查看配置文件](Loon/Loon_Config.lcf) · [Loon 官方文档](https://nsloon.app/docs/intro/)

### 首次使用

配置不含节点、订阅或证书，请自备节点或订阅地址。已有配置建议先备份。

1. **导入配置**。点击上方链接，按提示导入并选用 `Loon_Config.lcf`。如果浏览器没有唤起 Loon，可在客户端通过下面的 URL 下载配置。

   ```text
   https://raw.githubusercontent.com/KuaiCode/ProxyResource/main/Loon/Loon_Config.lcf
   ```

2. **添加节点**。在 Loon 中添加自己的节点订阅或本地节点。订阅更新后，在「全球手动」中确认能看到节点。
3. **选择出口**。在「默认代理」中选择「全球手动」并指定节点，或选择「全球自动」按延迟选路。再到「AI 服务」中选择节点或策略组。希望两者共用出口时，选择「默认代理」即可。
4. **开启分流**。选择「分流」模式并开启连接，确认订阅规则和已启用的插件下载成功。

### 策略组怎么选

| 使用场景 | 选择方式 |
| --- | --- |
| 手动指定节点 | 「默认代理」→「全球手动」或地区手动组 → 具体节点 |
| 自动选择低延迟节点 | 「默认代理」→「全球自动」或地区自动组 |
| 优先使用香港，失效时换区 | 「默认代理」→「跨区后备」 |
| AI 服务单独走一条线路 | 在「AI 服务」中直接选节点，或从节点列表下方选择策略组 |
| 指定视频或下载使用的节点 | 在「大流量」中选节点，再将目标规则的策略改为「大流量」 |

**手动组**覆盖全球、香港、台湾、日本、新加坡、美国、澳门和英国，保留全部倍率的节点。

**自动组**覆盖全球、香港、台湾、日本、新加坡和美国。每 5 分钟测一次延迟，若新节点的延迟优势不足 50 毫秒，则保留当前节点。

**跨区后备**每 60 秒检查一次，超时阈值为 2 秒。依次选择香港、台湾、日本、新加坡、美国中首个可用的自动组。

**大流量**默认没有绑定规则。例如，要让 YouTube 单独走低倍率节点，先在「大流量」中选好节点，再到「规则」中将 YouTube 的策略从「默认代理」改为「大流量」。其他服务的分流保持不变。

### 节点筛选

使用 Loon 原生的 [名称正则筛选](https://nsloon.app/docs/Node/nodefilter/)，无需通过 Sub-Store 处理订阅。订阅更新后，新增节点会按名称进入已有分组。

| 节点名称示例 | 手动组 | 自动组 | 大流量 |
| --- | --- | --- | --- |
| `香港 01 0.5x` | 全球、香港 | 全球、香港 | 可选 |
| `Tokyo 02` | 全球、日本 | 全球、日本 | 可选 |
| `美国 5G 1x` | 全球、美国 | 全球、美国 | 可选 |
| `台湾 游戏 1x` | 全球、台湾 | 不参与 | 可选 |
| `新加坡 Starlink 2x` | 全球、新加坡 | 不参与 | 不可选 |

- **地区**按旗帜、地名、地区代码和城市名识别。地区不明或标记冲突时，可在「其他节点」筛选器中查找，再通过「全球手动」选择。
- **倍率**未标明时按 1× 处理。自动组和「大流量」只接受未标倍率或明确标注一次且大于 0、不超过 1× 的节点。实际计费以订阅提供方为准。
- **特殊线路**中，实验、测试、游戏、回国和校园网节点不参与自动测速。「蜂窝节点」和「星链节点」可在「节点筛选」中查看，保留全部倍率。

### 分流规则

配置包含 17 个订阅规则集。下表按配置中的排列顺序列出，未命中任何规则的请求交给「默认代理」。

| 规则集 | 策略 |
| --- | --- |
| AI | AI 服务 |
| PayPal、Telegram、YouTube、GitHub、Google | 默认代理 |
| 微信、抖音、Apple、Apple 域名、Microsoft 国内、国内综合域名 | 直连 |
| Microsoft、Global、Global 域名 | 默认代理 |
| 局域网、中国大陆 | 直连 |

Apple 和 Microsoft 国内规则排在海外综合规则之前，避免国内下载被较宽泛的规则送往代理。需要自定义分流时，可在本机配置的 `[Rule]` 中添加规则，保留末尾的 `FINAL,默认代理`。具体匹配顺序见 [Loon 规则文档](https://nsloon.app/docs/Rule/)。

### 网络与插件

- **网络**使用 IPv4，关闭 IPv6 虚拟接口和局域网代理共享。节点无法转发 UDP 时拒绝该流量，避免回退到直连。
- **DNS** 使用 OneDNS 纯净版和 360 的 DoH。客户端开启「查询回落」后，加密查询失败时可使用系统 DNS。

| 默认状态 | 插件 |
| --- | --- |
| 启用 | 防止 DNS 泄漏、BlockAdvertisers、Sub-Store、Sub-Store 解析器、Script Hub、节点检测工具 |
| 关闭 | HTTPDNS 拦截、可莉广告过滤器、BoxJS、快捷搜索 |

基础分流无需安装证书。部分插件功能需要脚本、复写或 [HTTPS 解密](https://nsloon.app/privacy/)，请先查看插件说明，按需在设备上配置。

### 资源来源

- 配置参考 [可莉](https://github.com/luestr/ProxyResource) 和 [恩秀](https://github.com/sooyaaabo/LoonLab)
- 分流规则来自 [可莉](https://kelee.one/)、[QuixoticHeart](https://github.com/QuixoticHeart/rule-set) 和 [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script)
- 策略组图标来自 [Jennie](https://github.com/jennieveloramae/Icons) 和 [Qure](https://github.com/Koolson/Qure)

## Mihomo

[自用 Mihomo 配置](Mihomo/Mihomo_Config.yaml)，规则来自 [luestr/ShuntRules](https://github.com/luestr/ShuntRules)。
