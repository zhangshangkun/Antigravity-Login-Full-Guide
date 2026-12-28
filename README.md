# Antigravity 登录问题全讲解

> 整理自用户提供的 16 页图文文档《反重力登录问题解决办法全网最详细》。每节配原文对应页面截图，便于对照操作。整理时间：2026-11-23。

---

## 排查总顺序

这份文档的逻辑是一条由浅入深的链路，按顺序走，不要跳步：
1. 统一网络 —— 浏览器和客户端必须走同一个出口
2. 确认账号资格 —— 地区是否在支持范围内
3. 完成身份验证 —— 扫码验证、年龄核验
4. 处理偶发报错 —— 按错误码对症下药
前三层没通过时，报错信息往往具有误导性，会显示成各种 Unexpected issue 。
### 问题总览

| 编号 | 现象 | 根因 |
| --- | --- | --- |
| 1 | 浏览器登录成功，但不跳回 Antigravity，一直转圈 | 浏览器与客户端代理不一致 |
| 2 | count ineligible | 账号地区不在支持范围 |
| 3 | 反复 verify → sign in again | 缺少扫码验证或年龄核验 |
| 4 | Unexpected issue（带 daily-cloudcode 字样） | 节点质量 / OAuth 过期 / 超时 |

---

## 一、浏览器登录成功，但不跳回 Antigravity
现象：浏览器里已经显示登录成功，Antigravity 仍然一直转圈。
原因：浏览器和 Antigravity 走的不是同一个代理。授权回调发不回来。

📷 **封面 / 问题一引入**

![封面 / 问题一引入](./images/page-01.png)


---

### 1.1 调整网络设置
打开代理软件的 TUN 模式 / 虚拟网卡模式，让所有程序强制走同一条链路。
如果还不跳转，再尝试 1.2。

📷 **问题汇总**

![问题汇总](./images/page-02.png)


---

### 1.2 使用 Antigravity Tools
1. 打开下载页：https://github.com/lbjlaq/Antigravity-Manager/releases
2. 选最新版本，点 Show all 展开全部文件
3. 找到与自己操作系统对应的安装包（Windows 选 .exe ，macOS 选 .dmg ）
4. 安装并打开 Antigravity Tools
5. 点右上角「添加账号」→ 选择 OAuth 授权
6. 登录自己的 Google 账号
7. 点「一键切换」，即可拉起 Antigravity

📷 **问题一原因**

![问题一原因](./images/page-03.png)


---

### 1.3 日常使用方式
平时打开 Antigravity：
1. 打开 Antigravity Tools
2. 点右上角账号管理图标
3. 勾选账号
4. 点转换按钮 → 打开 Antigravity

📷 **网络设置与工具下载**

![网络设置与工具下载](./images/page-04.png)


---

如果 Antigravity 内部报任何 error：点左下角「设置 → account → sign out」，
退出后重新登录。多试几次一般就能恢复。
## 二、count ineligible（账号不符合资格）
原因：账号所属地区不符合要求。Antigravity 只对部分国家/地区开放。
### 2.1 确认自己的账号地区
打开 https://policies.google.com/terms，页面底部会显示当前账号所属国家/地区。

📷 **工具日常用法**

![工具日常用法](./images/page-05.png)


---

### 2.2 对照支持地区名单
打开 https://antigravity.google/docs/faq，查看 Antigravity 支持的账号地区，确认自
己的地区是否在名单内。

📷 **count ineligible 原因**

![count ineligible 原因](./images/page-06.png)


---

### 2.3 申请修改账号地区
访问申请表单：https://policies.google.com/country-association-form
登录账号后提交修改申请，等待 Google 回复。
⚠  注意：该项修改每年仅允许一次。修改成功后，一年之内不允许再次修改，提交
前请想清楚。
填写建议（文档给出两种）：
方法 1：地址直接写「我住这里」，有人实测 4、5 个号都是这样通过的。
方法 2：选项选最后一个「以上都不是」，理由参考写法：
> 我因工作需要使用 xxx，请帮我更改到 xxx。

📷 **地区查询与申请**

![地区查询与申请](./images/page-07.png)


---

## 三、Further Action / verify 需要验证
Antigravity 登录时提示需要 verify 账号信息，点击 Verify 进入验证流程。

📷 **方法 2 与 verify 引入**

![方法 2 与 verify 引入](./images/page-08.png)


---

### 3.1 扫码验证的技巧
基础做法：先用手机原生相机扫码。有概率不需要发送短信就能完成验证（如小米机
型）。
常规浏览器扫码的问题：会要求发短信，而短信要么发不出去，要么发出去没反应。
关键技巧：
1. 在手机设置里搜索「谷歌基础服务管理」，打开谷歌服务选项
2. 应用商店下载 Google App
3. 在 Google App 里登录一个正常的谷歌账号（自己注册的一般可以）
4. 打开 Google App，使用内部的相机扫码功能扫码（记得开启代理）
5. 出现确认界面后点「是 / 继续」，即显示通过验证

📷 **扫码验证技巧**

![扫码验证技巧](./images/page-09.png)


---

如果仍然要求发短信：基本说明这条路走不通，需要换节点、换 Google 账号登录
Google App、换设备，反复重试，总能成功。
验证通过后会显示「身份认证成功」。

📷 **扫码界面**

![扫码界面](./images/page-11.png)


---

此时返回 Antigravity，选择 Sign in again，重新登录该 Google 账号。
如果重新登录后仍然显示需要 verify，进入 3.2。
### 3.2 反复 verify → sign in again 循环
现象：浏览器显示身份验证成功，但回到 Antigravity 点 Sign in again  后，仍然要求
verify。
原因：Antigravity 还需要年龄验证，详见 https://antigravity.google/docs/faq。
操作步骤：
1. 打开 https://myaccount.google.com/age-verification
2. 可选方式：自拍人脸识别 或 上传证件
3. 推荐选择自拍

📷 **3.2 循环说明**

![3.2 循环说明](./images/page-12.png)


---

4. 点 Take a selfie，会出现一个二维码
5. 该二维码本质是一个网址，可用任意手机浏览器扫码；或点「link」复制 http 链接，
在手机浏览器打开
6. 按提示完成人脸识别（文档作者实测：一张脸可以无限扫）
7. 认证通过后显示「身份认证成功」
8. 返回 Antigravity，点 Sign in again 重新登录

📷 **年龄验证入口**

![年龄验证入口](./images/page-13.png)


---

## 四、Unexpected issue（带 daily-cloudcode 字样）
### 4.1 EOF
原因：网络错误，代理节点质量太差，不支持 Antigravity 的请求
解决：切换其他节点，或开启代理的 TUN / 虚拟网卡模式后重试
### 4.2 invalid_grant
原因：Antigravity 中该账号的 OAuth 登录状态已过期
解决：在 Antigravity 里选择「continue with different account」，重新登录该账
号
### 4.3 context deadline exceeded
原因：请求超时

📷 **各类报错处理**

![各类报错处理](./images/page-16.png)


---

解决：直接重试
### 4.4 其他 Unexpected issue
统一按网络问题处理：切换节点、开启 TUN / 虚拟网卡模式后重试
附：原文提到的工具与链接
用途 链接
查看账号地区 https://policies.google.com/terms
查看支持地区 https://antigravity.google/docs/faq
申请修改地区 https://policies.google.com/country-association-form
年龄验证 https://myaccount.google.com/age-verification
Antigravity Tools https://github.com/lbjlaq/Antigravity-Manager/releases

---

## 📷 原文截图索引

| 页码 | 内容 | 截图 |
| --- | --- | --- |
| 1 | 封面 / 问题一引入 | [查看](./images/page-01.png) |
| 2 | 问题汇总 | [查看](./images/page-02.png) |
| 3 | 问题一原因 | [查看](./images/page-03.png) |
| 4 | 网络设置与工具下载 | [查看](./images/page-04.png) |
| 5 | 工具日常用法 | [查看](./images/page-05.png) |
| 6 | count ineligible 原因 | [查看](./images/page-06.png) |
| 7 | 地区查询与申请 | [查看](./images/page-07.png) |
| 8 | 方法 2 与 verify 引入 | [查看](./images/page-08.png) |
| 9 | 扫码验证技巧 | [查看](./images/page-09.png) |
| 10 | 谷歌基础服务管理 | [查看](./images/page-10.png) |
| 11 | 扫码界面 | [查看](./images/page-11.png) |
| 12 | 3.2 循环说明 | [查看](./images/page-12.png) |
| 13 | 年龄验证入口 | [查看](./images/page-13.png) |
| 14 | 自拍验证二维码 | [查看](./images/page-14.png) |
| 15 | 认证通过 | [查看](./images/page-15.png) |
| 16 | 各类报错处理 | [查看](./images/page-16.png) |

> 截图为原 PDF 整页渲染（2 倍分辨率），保留了原文全部标注。原文档作者：胧月潭。

---

## 💬 联系方式

### 🟢 微信群

扫码加入微信群，咨询、交流、售后问题：

![微信群二维码](./images/wechat-group-qr.png)

> 微信群「落岑 AI-订阅售后 2 群」，二维码 7 天内有效；若过期，可加 QQ 群 `661406492` 或联系客服获取最新入群二维码。

### 💬 QQ

**QQ 号：`1078300734`**

添加 QQ 联系，交流 Google / Antigravity 登录问题与账号服务。

**QQ 群号：`661406492`**

扫码或搜索群号即可加入，咨询下单、查询订单、售后问题。

### 💬 微信号

**微信号：`Zhangsk0926`**

添加微信可咨询下单、查询订单、售后问题（微信群二维码过期时也可先加微信）。

---

## 🛒 链动小铺

需要账号服务、成品号、代充等，可前往链动小铺：

👉 **https://wzyp.cn/shop/luocen**

店铺内含 Claude、GPT、Gemini、Grok、Codex 等多种订阅与成品号服务，自动发货，价格透明。

### 🔵 Gemini 订阅 / 账号商品

> 与本教程直接相关的 Gemini 商品（反重力 Antigravity 可用），价格以店铺实时页面为准，商品名可点击直达详情。

**官方正价代充**（卡充自助充值，质保一个月订阅，可开票）

| 商品 | 价格 |
| --- | --- |
| [Gemini Pro 官方代充【菲区卡充自助充值】](https://wzyp.cn/item/kovt51) | **¥150** |
| [Gemini Pro 官方代充【日区卡充自助充值】](https://wzyp.cn/item/2m1111) | **¥155** |
| [Gemini Pro 官方代充【美区卡充自助充值】](https://wzyp.cn/item/xpzbc6) | **¥160** |
| [Gemini Ultra 5X 官方代充【日区卡充自助充值】](https://wzyp.cn/item/l765eq) | **¥740** |
| [Gemini Ultra 5X 官方代充【美区卡充自助充值】](https://wzyp.cn/item/2dukdt) | **¥820** |
| [Gemini Ultra 20X 官方代充【美区卡充自助充值】](https://wzyp.cn/item/4jl5y2) | **¥1,600** |

**成品号 / 自助开通**

| 商品 | 价格 |
| --- | --- |
| [Gemini Pro 3个月会员自助开通CDK1次（协议开通不质保订阅）](https://wzyp.cn/item/94hnzy) | **¥17** |
| [Gemini 代开3个月 可以使用 Gemini 4 模型（仅开通，风险未知，掉了无售后）](https://wzyp.cn/item/uufbyn) | **¥26.8** |
| [Gemini 白号成品号｜已过 18+ 免改区｜包反重力 Antigravity 可用｜带 RT 带 2FA](https://wzyp.cn/item/r3hgbs) | **¥47** |
| [Gemini Pro 3个月反重力成品号带RT（协议开通不质保订阅）](https://wzyp.cn/item/zgke85) | **¥65** |

> ⚠️ 成品号类商品收到后请**第一时间修改密码**；协议开通类不质保订阅掉线，购前请看清商品说明。
