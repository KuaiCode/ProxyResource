# ProxyResource

自用 [Loon](#loon) 和 [Mihomo](#mihomo) 分流配置。两端支持多订阅和本地节点，按节点名称识别地区和倍率。配置不含节点，请自备订阅或节点信息。

## Loon

**[导入到 Loon](https://www.nsloon.com/openloon/import?sub=https%3A%2F%2Fraw.githubusercontent.com%2FKuaiCode%2FProxyResource%2Fmain%2FLoon%2FLoon_Config.lcf)** · [查看配置](Loon/Loon_Config.lcf) · [官方文档](https://nsloon.app/docs/intro/)

在 iOS 或 macOS 上导入配置，添加订阅或本地节点，选择「分流」模式并连接。内置广告过滤等插件，可按需开关。

## Mihomo

**[下载配置模板](https://raw.githubusercontent.com/KuaiCode/ProxyResource/main/Mihomo/Mihomo_Config.yaml)** · [查看配置](Mihomo/Mihomo_Config.yaml) · [官方文档](https://wiki.metacubex.one/)

下载模板，取消 `proxy-providers` 或 `proxies` 示例的注释，填入订阅地址或本地节点，保留 YAML 缩进。将文件导入客户端，选择「规则」模式并启动。

默认开启 TUN 和 Fake-IP。本机混合代理端口为 `7892`，P2P 下载专用端口 `10808` 始终直连。

## 策略组

- **默认代理**支持手动选节点或按延迟自动选择。「跨区后备」依次尝试香港、台湾、日本、新加坡和美国。
- **AI 服务**可单独选节点，也可跟随「默认代理」。
- **大流量**供视频和下载使用，默认不绑定规则。选好节点后，将目标服务的策略改为「大流量」。

手动组保留全部倍率。自动组和「大流量」只接受未标倍率或明确标注一次且大于 0、不超过 1× 的节点。实验、测试、游戏、回国和校园网节点不参与自动测速。

## 资源来源

- 配置参考 [可莉](https://github.com/luestr/ProxyResource) 和 [恩秀](https://github.com/sooyaaabo/LoonLab)
- 分流规则来自 [可莉](https://github.com/luestr/ShuntRules)、[QuixoticHeart](https://github.com/QuixoticHeart/rule-set) 和 [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script)
- 策略组图标来自 [Jennie](https://github.com/jennieveloramae/Icons) 和 [Qure](https://github.com/Koolson/Qure)
