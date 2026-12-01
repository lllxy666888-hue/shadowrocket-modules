# shadowrocket-modules

个人维护的 Shadowrocket **补漏模块**仓库：给主流去广告模块打补丁，封杀它们未覆盖的广告域名。

本仓库所有模块均为**纯规则、无脚本**：只在连接层做 REJECT，不修改任何请求或响应内容，不收集任何数据，**不需要开启 HTTPS 解密、不需要安装证书**。

---

## 滴滴广告补漏（DiDi-Block-Plus）

### 它解决什么问题

可莉（luestr）的「滴滴出行去广告」模块已经能移除滴滴的开屏、弹窗、横幅等广告，但经 Shadowrocket 日志实测（2026-12-01，滴滴出行 iOS 8.1.0），它**没有覆盖**以下两个域名，广告仍会从这里漏进来：

| 域名 | 是什么 | 处理 |
|---|---|---|
| `as.xiaojukeji.com` | 滴滴广告系统（广告开关与配置下发，`/ep/as/toggles`） | REJECT |
| `dpubstatic.udache.com` | 滴滴运营 / 广告素材静态站 | REJECT |

这两个域名不承载打车核心功能——下单、地图、订单、支付均不经过它们，封杀不影响正常叫车。

### 使用前提（重要）

本模块是**补漏**，不能替代主模块。请先安装并启用主模块：

- 主模块：可莉「滴滴出行去广告」
- 作者主页：https://github.com/luestr/ProxyResource
- 模块文件：QingRex/LoonKissSurge 仓库中的 `Surge/滴滴出行去广告.sgmodule`（Beta 版为 `Surge/Beta/滴滴出行去广告.beta.sgmodule`）

### 导入方法

1. 复制下方导入链接
2. 打开 Shadowrocket → 配置 → 模块 → 右上角 + → 粘贴链接导入
3. 确认主模块与本模块**同时启用**
4. 将滴滴从后台划掉，重新打开验证

导入链接：

```
https://raw.githubusercontent.com/lllxy666888-hue/shadowrocket-modules/main/DiDi-Block-Plus.sgmodule
```

### 更新方式

本仓库更新后，在 Shadowrocket 的模块页对本模块执行检查更新即可同步，无需重新导入。

---

## 反馈

发现新的漏网广告域名，欢迎提 Issue；如果能附上 Shadowrocket 日志（导出的 .db 文件或相关域名记录），定位会快很多。
