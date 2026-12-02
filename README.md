# AdGuard Home 自定义规则库

本仓库用于个人自用的 AdGuard Home 规则管理与合并。
包含独立维护的精准拦截规则，以及通过 GitHub Actions 每日自动拉取、合并去重的公共规则大库。

---

## 🔗 核心订阅链接

请在 AdGuard Home 的 **过滤器 -> DNS 黑名单** 中添加以下链接：

### 1. 自用精准规则 (手动维护)
包含针对 YY 的精准打击、国内大厂 APP 私有 HTTPDNS 拦截及关键服务白名单。

- **GitHub Raw**: 
  `https://raw.githubusercontent.com/jiaqingxu888/Adguardhome/main/my-rules.txt`
- **国内加速 (jsDelivr)**:
  `https://cdn.jsdelivr.net/gh/jiaqingxu888/Adguardhome@main/my-rules.txt`

### 2. 自动合并大库 (每日自动更新)
由 GitHub Actions 定时从下方列表拉取并**自动去重、去注释**生成的综合规则库。

- **GitHub Raw**: 
  `https://raw.githubusercontent.com/jiaqingxu888/Adguardhome/main/merged-rules.txt`
- **国内加速 (jsDelivr)**:
  `https://cdn.jsdelivr.net/gh/jiaqingxu888/Adguardhome@main/merged-rules.txt`

---

## 📦 上游规则源列表

以下是目前包含在自动合并流程中的规则源：

| 序号 | 规则名称 | 订阅源链接 |
| :---: | :--- | :--- |
| 1 | AdGuard DNS filter | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_1.txt) |
| 2 | AdAway Default Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_2.txt) |
| 3 | 217heidai/adblockfilters | [点击访问](https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockdns.txt) |
| 4 | Home DNS Adblock | [点击访问](https://raw.githubusercontent.com/abclq/home-dns-adblock/main/dist/adguard-dns.txt) |
| 5 | anti-AD命中率最高列表 | [点击访问](https://anti-ad.net/easylist.txt) |
| 6 | GOODBYEADS | [点击访问](https://raw.githubusercontent.com/8680/GOODBYEADS/master/data/rules/dns.txt) |
| 7 | 茯苓规则 | [点击访问](https://raw.githubusercontent.com/Kuroba-Sayuki/FuLing-AdRules/Master/FuLingRules/FuLingBlockList.txt) |
| 8 | 晴雅广告拦截规则 | [点击访问](https://raw.githubusercontent.com/790953214/qy-Ads-Rule/refs/heads/main/black.txt) |
| 9 | 拦截番茄免费小说APP部分广告 | [点击访问](https://raw.githubusercontent.com/Kuroba-Sayuki/FuLing-AdRules/Master/OtherRules/TomatoNovelRules.txt) |
| 10 | 去除辣鸡酷安广告 | [点击访问](https://raw.githubusercontent.com/Kuroba-Sayuki/FuLing-AdRules/Master/OtherRules/CoolapkRules.txt) |
| 11 | AdGuard DNS Popup Hosts filter | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_59.txt) |
| 12 | HaGeZi's Apple Tracker Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_67.txt) |
| 13 | HaGeZi's OPPO & Realme Tracker Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_66.txt) |
| 14 | HaGeZi's Vivo Tracker Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_65.txt) |
| 15 | HaGeZi's Windows/Office Tracker Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_63.txt) |
| 16 | HaGeZi's Xiaomi Tracker Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_60.txt) |
| 17 | uBlock₀ filters – Badware risks | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_50.txt) |
| 18 | HaGeZi's Pro Blocklist | [点击访问](https://adguardteam.github.io/HostlistsRegistry/assets/filter_48.txt) |
| 19 | AdGuard CNAME disguised trackers list | [点击访问](https://raw.githubusercontent.com/AdguardTeam/cname-trackers/master/data/combined_disguised_trackers_justdomains.txt) |

---

## ⚙️ 自动化说明

- **定时任务**: 每天北京时间 12:00 自动触发（UTC 04:00）。
- **合并逻辑**: 使用 `@adguard/hostlist-compiler` 拉取上述列表，并执行去重 (`Deduplicate`)、去除注释 (`RemoveComments`) 等操作。
- **版本发布**: 每次合并成功且内容有变化时，会自动生成一个 [Release](https://github.com/jiaqingxu888/Adguardhome/releases) 页面，并提供合并后的 `.txt` 文件下载。
