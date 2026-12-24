# openclash-rule

个人维护的 OpenClash / Mihomo 分流规则与配置模板合集。可以用自己的节点订阅生成配置，也可以把 AI、直连、住宅代理等规则单独加到现有配置中。

## 选择配置

| 使用场景 | 文件 | 特点 |
| --- | --- | --- |
| 用现有订阅生成分流配置 | [zijian.ini](zijian/subconverter/zijian.ini) | 包含应用分流、地区分组、测速和故障转移，引用 [基础 YAML 模板](zijian/subconverter/base_template.yaml) |
| 使用其他订阅转换方案 | [Lite version.ini](zijian/subconverter/Lite%20version.ini)、[dnsfxl.ini](zijian/subconverter/dnsfxl.ini)、[qichiyu.ini](qichiyu/qichiyu.ini) | Lite 包含 AI、媒体和广告过滤分组。dnsfxl 包含住宅代理、雀魂和 AI 分流。qichiyu 使用同目录的补充规则 |
| 手动填写节点订阅并导入 YAML | [config.yaml](zijian/configs/config.yaml) | 普通分流模板，包含地区分组、DNS、TUN 和分流规则 |
| 在 Clash Verge Rev 或其他 Mihomo 桌面客户端使用 | [clash-verge.yaml](zijian/desktop/clash-verge.yaml) | 基于链式模板的桌面版，支持普通链和住宅链，TUN 按需启用 |
| 配置前置代理与落地节点 | [config dialer.yaml](zijian/configs/config%20dialer.yaml) | 通过 `dialer-proxy` 指定前置代理，分别配置落地和住宅节点 |
| 向已有配置应用覆写 | [fuxie.yaml](zijian/overrides/fuxie.yaml) | 提供全局设置、DNS、策略组和规则，按需合并 |

[OpenWrt UCI 设置](zijian/openwrt/openclash)供 OpenClash 插件设置参考。[配置字段示例](zijian/examples/官方示例.yaml)可用于查阅 YAML 字段。

## 快速开始

### 使用 Subconverter 转换订阅

1. 将自己的节点订阅填入可信或自行部署的 Subconverter 服务，选择与客户端兼容的 Clash / Mihomo 输出类型。
2. 在服务的「远程配置」「自定义配置」或 `config` 参数中填写 INI 文件的 Raw 地址。下面是 `zijian.ini` 的地址。

   ```text
   https://raw.githubusercontent.com/TAOYAO2233/openclash-rule/main/zijian/subconverter/zijian.ini
   ```

3. 检查生成的 YAML 是否包含节点、策略组和分流规则，再导入客户端。使用 `zijian.ini` 时，再核对 `rule-providers` 中是否定义了基础模板引用的 `private_domain`、`cn_domain` 和 `cn_ip`。缺少时请补齐对应定义，或修改基础模板中的引用。

### 编辑 YAML 后导入

1. 保存完整 YAML 模板的本地副本，将 `proxy-providers` 中的订阅占位符换成自己的 Clash / Mihomo 格式节点订阅。
2. 使用链式代理模板时，填写 `provider1.payload` 和 `provider2.payload` 中的节点信息，再为 `🛫 前置节点` 和 `🛫 住宅前置节点` 选择出口。前置出口应避开经由自身转发的落地节点。
3. 按运行环境调整 DNS、TUN、监听端口和控制接口。若控制接口需要监听 `0.0.0.0`，请设置 `secret`。仅在本机使用时可限制为本机监听。
4. 确认内核支持模板使用的 `mrs` 规则集。链式模板还需要支持 `dialer-proxy`。通过客户端配置检查后导入。已安装 Mihomo 时，可用 `mihomo -t -f ./config.yaml` 检查，将文件名替换为实际配置路径。

### 导入桌面版配置

将 `proxy-providers.Airport1.url` 替换成自己的 Clash / Mihomo 节点订阅地址，把 YAML 拖到 Clash Verge Rev 的「订阅」页面并选中。日常使用可开启「系统代理」。需要接管不支持系统代理的应用时，可在客户端开启 TUN。[Clash Verge Rev 导入指南](https://www.clashverge.dev/guide/profile.html#本地配置)

普通链的落地节点填入 `proxy-providers.provider1.payload`，住宅链的落地节点填入 `proxy-providers.provider2.payload`。替换对应的占位条目后，在「前置节点」或「住宅前置节点」中选一个与落地不同的订阅节点，再切换到对应的链式组。住宅分流默认跟随「节点选择」，需要使用住宅落地时，在「住宅代理」中选「住宅链式代理」。[Mihomo 链式代理文档](https://wiki.metacubex.one/en/config/proxies/dialer-proxy/)

## 单独使用分流规则

| 规则 | 用途 |
| --- | --- |
| [AI.list](zijian/rules/AI.list) | OpenAI、Claude、Gemini、Perplexity、Midjourney 等 AI 服务 |
| [Direct.list](zijian/rules/Direct.list) | 需要直连的域名和 IP 段 |
| [ProxyLite.list](zijian/rules/ProxyLite.list) | 需要代理访问的补充条目 |
| [zhuzhaidaili.list](zijian/rules/zhuzhaidaili.list) | TikTok、Twitter 等按住宅代理分流的条目 |
| [quehun.list](zijian/rules/quehun.list) | 雀魂相关域名 |
| [hltv.list](zijian/rules/hltv.list) | HLTV 相关域名和关键词 |
| [R18(sq).list](zijian/rules/R18%28sq%29.list) | 成人站点和 BT 搜索相关条目 |

[qichiyu/](qichiyu/) 另有同名的 AI、直连和代理列表。使用 `qichiyu.ini` 时，以配置中引用的地址为准。`zijian.ini` 的 AI 策略默认引用 blackmatrix7 的 OpenAI 规则。如果希望使用仓库内覆盖多个 AI 服务的列表，可以按下面的方式添加。

把 `custom_ai` 加入现有的 `rule-providers`，再将对应的 `RULE-SET` 条目插入 `rules`。将 `🤖 AI` 替换成配置中实际存在的策略组，并将新规则放在会提前匹配该流量的通用规则及最终 `MATCH` 之前。

```yaml
rule-providers:
  custom_ai:
    type: http
    behavior: classical
    format: text
    path: ./ruleset/custom_ai.list
    url: https://raw.githubusercontent.com/TAOYAO2233/openclash-rule/main/zijian/rules/AI.list
    interval: 86400

rules:
  - RULE-SET,custom_ai,🤖 AI
```

## 常见问题

- **配置导入失败或没有节点**　确认导入的是完整 YAML，检查订阅地址、节点占位符和策略组引用。Subconverter 的 INI 需要先用于生成 YAML。
- **地区或住宅代理分组为空**　检查订阅里的节点名称是否匹配策略组的 `filter` 或 INI 里的正则表达式。
- **规则未命中或更新失败**　确认当前配置引用了目标规则，并检查规则顺序、远程规则地址及所需的 Geo 数据。
- **旧地址返回 404**　`zijian/` 下的配置和规则已按用途迁移，旧引用需更新为对应的新路径。[旧路径对照表](zijian/README.md#旧路径迁移)

## AdGuard Home 与辅助脚本

- AdGuard Home 手机遥测屏蔽清单分为 A 和 AB 两份。A 聚焦统计和遥测，AB 增加可能影响应用功能的 B 级条目。[A 清单](Adguardhome%20rules/adguard-A.txt) · [AB 清单](Adguardhome%20rules/adguard-AB.txt)
- `sh-files/` 包含视频处理、Telegram / TDL 和 Linux 运维脚本。[Shell 脚本使用说明](sh-files/使用方法.md)
- `bat集合/` 存放 Windows 网络相关批处理。`python代码/` 存放网络流量实验脚本。

## 上游规则

配置引用或参考了以下上游规则。各模板的实际引用以文件内的 URL 为准。[ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) · [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) · [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)

反馈分流问题时，请注明配置或规则文件路径、目标域名、实际命中规则和预期策略。分享日志前请移除订阅地址与节点凭据。
