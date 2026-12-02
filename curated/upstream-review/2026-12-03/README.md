# 抖音普通图片 CDN 误拦截修正

补充广告库把 `p3-tt.byteimg.com` 当作整个广告域拒绝，可能阻断普通封面、头像和图文图片。本次移除这一条后缀拒绝，让请求继续按现有分流处理；没有增加绕过全部 `byteimg.com` 的宽泛规则。

依据是秋风规则项目的 [问题 222](https://github.com/TG-Twilight/AWAvenue-Ads-Rule/issues/222) 与 2026-12-02 的来源修正。三个普通图片域加入构建期业务保护与离线反例；`p3-ad-sign.byteimg.com`、`p6-ad-sign.byteimg.com`、`p9-ad-sign.byteimg.com` 的既有广告拦截继续保留。来源快照仅用于审阅，没有整体启用其中新增的域名或 IP 规则。

模块的脚本、MITM、改写、开关和个人主配置没有改变。检查结果写入 `report.json`；域名路由和合成用例通过不代表手机图片展示或所有广告已经验收。来源快照采用 GPL-3.0，许可见 `../../native-full/originals/awavenue-LICENSE`。
