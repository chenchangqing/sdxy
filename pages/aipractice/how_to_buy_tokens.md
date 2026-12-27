# 如何购买Gemini/Openai Tokens及订阅会员

* 26.12.27 created

## Resources

* [招商银行万事达借记卡](https://market.cmbchina.com/MPage/online/240708104147586/ofwf.html)
* [招商银行申请储蓄卡](https://mobile.cmbchina.com/dcamobile/applycard/familyportal.html)
* [Google Play：添加、移除或修改支付方式](https://support.google.com/googleplay/answer/4646404?hl=zh-Hans)
* [Google Play：更改国家/地区](https://support.google.com/googleplay/answer/7431675?hl=zh-Hans)
* [Google Play：接受的付款方式](https://support.google.com/googleplay/answer/2651410?hl=zh-Hans)
* [Google AI Studio API Key](https://aistudio.google.com/apikey)
* [Gemini API Keys](https://aistudio.google.com/api-keys)
* [Gemini API Billing](https://aistudio.google.com/docs/billing)
* [Gemini API 可用地区](https://aistudio.google.com/docs/available-regions)
* [Gemini API: Google Cloud - Buy credits](https://docs.cloud.google.com/billing/docs/how-to/manual-payment?utm_source=chatgpt.com)
* [Gemini API: Gemini API 预付费](https://blog.google/innovation-and-ai/technology/developers-tools/prepay-gemini-api/?utm_source=chatgpt.com)
* [Google AI Pro / Ultra 每月 API 额度](https://aistudio.google.com/learn/claim-google-ai-plan-credits-in-ai-studio)
* [OpenAI API Platform](https://platform.openai.com/)
* [OpenAI API Billing](https://platform.openai.com/settings/organization/billing/)
* [OpenAI：预付费 API 账单](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing)
* [OpenAI：ChatGPT 与 API 账单分开管理](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)
* [OpenAI：支持的国家和地区](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)
* [Google AI 方案](https://one.google.com/about/google-ai-plans/)
* [开通 Google AI Pro](https://support.google.com/googleone/answer/16476811?hl=zh-Hans)
* [Google AI: 官方订阅页面](https://gemini.google/us/subscriptions/?hl=en&utm_source=chatgpt.com)
* [Google AI Studio](https://aistudio.google.com/?utm_source=chatgpt.com)
* [ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)
* [ChatGPT 定价](https://chatgpt.com/pricing/)
* [Google 国家/地区关联页面](https://policies.google.com/country-association-form)
* [Google 付款中心 (payments.google.com)](https://payments.google.com/)
* [Google Cloud 控制台](https://console.cloud.google.com/billing)

这一页写的是用自己的招行万事达借记卡，走官方入口购买 Gemini / OpenAI 的 API 额度，以及订阅 Google AI Pro、ChatGPT Plus。卡号、安全码、验证码和 API Key 只出现在银行、商店和账单页，不写进笔记，也不提交到 Git。

四笔费用分开记账：

| 要买的东西 | 付钱给谁 | 买到的是什么 |
| :--- | :--- | :--- |
| Gemini API Token | Google AI Studio / Cloud Billing | 按量扣费的 Gemini API 预付额度 |
| OpenAI API Token | OpenAI API Platform | 按量扣费的 OpenAI API 预付额度 |
| Google AI Pro | Google One | Gemini 应用侧会员，含存储等权益 |
| ChatGPT Plus | ChatGPT 网页、Google Play 或 App Store | ChatGPT 会员 |

ChatGPT Plus 的会员费记在 ChatGPT 账单上。Google AI Pro 的会员费记在 Google One 账单上。API 额度要分别到 AI Studio 和 OpenAI Platform 充值。

国内课程里如果只是先把 LangChain 跑通，可以继续用 [用 OPENAI_BASE_URL 接入智谱](use_zhipu_with_openai_base_url.md)。这一页处理的是官方 Gemini / OpenAI 自己的充值和订阅。

办理前先看官方地区名单。Gemini API / Google AI Studio 的可用地区见 [Available regions](https://aistudio.google.com/docs/available-regions)；Google AI Pro 的支持地区见 [开通说明](https://support.google.com/googleone/answer/16476811?hl=zh-Hans)；ChatGPT 和 OpenAI API 的支持地区见 [OpenAI 名单](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)。名单会改，以打开页面时的官方列表为准。OpenAI 写明：从不支持的地区访问，或使用不支持地区发行的付款方式，账号可能被限制。

## 办理招行万事达借记卡

后面几步都要用一张能走 Mastercard 网络、并且已经开通跨境线上支付的借记卡。招行这张卡的公开名称是 **万事达人民币 IC 借记卡（普卡）**，口号是“全球一卡通，一卡通全球”。申请页上如果同时出现金葵花、美元结算等相近卡种，点进详情核对完整卡名。

普卡是人民币账户。境外网站标价如果是美元，扣款时按卡组织规则折成人民币，账户里要先有足够余额。金葵花卡有管理费和一类户要求，只为绑 Google Play、付订阅的话，优先看普卡。

### 申请条件

以招行 App 和网点当场说明为准，常见要求是：

* 本人二代身份证
* 本人实名手机号，并且能收到短信
* 年满招行当前规定的开户年龄；学生办卡时，网点可能还要学生证
* 借记卡要到网点领实体卡并激活，线上提交申请后仍要跑一趟

名下已经有招行一类借记卡时，这张万事达普卡常常只能按二类户开。二类户不影响绑卡付款，但转账限额、部分退款场景会和一类户不同。办之前可以在 App 或网点问清楚。

工本费、预存金额、境外消费返现都以申请页和网点说明为准，不要按过期活动页准备现金。

### 线上申请

1. 打开招商银行 App，顶部搜索 **申请银行卡** 或 **万事达**
2. 找到 **万事达人民币 IC 借记卡（普卡）**，核对完整卡名
3. 按页面填写姓名、身份证和手机号
4. 选一个方便去的网点，提交申请，等领卡短信

官方入口：

* [万事达借记卡介绍页](https://market.cmbchina.com/MPage/online/240708104147586/ofwf.html)
* [申请储蓄卡](https://mobile.cmbchina.com/dcamobile/applycard/familyportal.html)

App 里搜不到时，把卡种全称报给客服 95555，问现在能不能网申、附近哪个网点能领卡。

### 网点领卡

收到领卡通知后，带上：

* 本人身份证原件
* 申请时填写的那张实名手机卡

工作人员问用途时按实际情况说，例如跨境网购、订阅海外软件。如果被要求预存，当场问清金额、原因，以及这笔钱什么时候可以动用。

领卡后当场确认三件事：卡片已激活、能查到余额、预留手机号能收到验证码。

> 实际经验：不需要年费；不需要预存；每日限额$800；一个小时就可以办理完成。

### 开通跨境线上支付

这张卡默认不一定能在境外网站扣款。领卡后先打开这个开关，再去绑 Google Play。

1. 打开招行 App，进入 **我的 → 银行卡**
2. 选中刚领到的万事达卡
3. 打开 **快捷支付**
4. 找到 **万事达卡跨境线上支付**，开通
5. 阅读协议，按提示输入支付密码

也可以在 App 里直接搜 **快捷支付** 或 **跨境线上支付**。找不到入口时，让网点工作人员指一下，或打 95555。

开通后往卡里转入人民币。订阅和 API 充值都可能先做一笔授权冻结，余额按“标价折合人民币后再留一点余量”来准备。

## 借记卡绑定Google Play

后面的 Google AI Pro，以及 Android 上的 ChatGPT Plus，都可以走 Google Play 付款。绑卡入口在 **Google Play 商店**：头像 → **付款和订阅** → **付款方式**。商店内购从 Play 商店完成即可。

### 准备

* 一台能打开 Google Play 的 Android 手机或平板
* 一个自己的 Google 账号
* 已开通跨境线上支付的招行万事达借记卡
* 卡面信息：卡号、有效期、背面安全码

Google Play 国家/地区决定商店内容和可用付款方式。官方要求是：人在该国家/地区，并且有能在该国家/地区使用的付款方式。首次设定后，通常要等至少 90 天才能再改；部分账号会按 12 个月限制。改地区前先看 [更改 Google Play 国家/地区](https://support.google.com/googleplay/answer/7431675?hl=zh-Hans)。

美区 Google Play 接受的卡组织包括 Mastercard、Visa。银联单标卡在美区通常加不上。当前地区能加哪些卡，以 [接受的付款方式](https://support.google.com/googleplay/answer/2651410?hl=zh-Hans) 页面为准。

### 添加借记卡

官方步骤：

1. 打开 Google Play 商店
2. 点右上角头像
3. 进入 **付款和订阅 → 付款方式**
4. 点 **添加付款方式**
5. 选择信用卡或借记卡
6. 按屏幕提示填写卡号、有效期、安全码和账单地址
7. 如出现银行验证或 3-D Secure，按招行 App / 短信完成验证

电脑上也可以打开 [Google Play 付款方式](https://play.google.com/store/paymentmethods)，点 **添加付款方式**。第一种付款方式必须是信用卡或借记卡。

账单地址按付款页要求填写，并与自己的 Google 付款资料一致。卡号、安全码只填在 Google 的付款页，不要发到聊天或截图里。

绑成功后，付款方式列表里应出现 Mastercard，并显示卡号后四位。Google 可能会先做一笔小额授权，招行 App 里能看到冻结，过一段时间会释放。

### 绑卡失败时先核对

| 现象 | 先检查 |
| :--- | :--- |
| 提示找不到这张卡 | 卡号、有效期、安全码是否填对；新卡是否已激活 |
| 交易被拒绝 | 招行 App 里 **万事达卡跨境线上支付** 是否已开通；余额是否够授权冻结 |
| 错误码 `OR-REH-04`、`OR_CCREU_02` | 先停手，核对开关和余额，隔一段时间再试；连续重试容易触发风控 |
| 当前地区没有借记卡选项 | 看 Play 国家/地区，以及该地区接受的付款方式 |
| 提示 Play 国家/地区与居住地不一致 | 按 Google 提示更新账号设置，或联系 Google Play 支持 |

卡已经加上、第一次付款失败时，先不要连续点购买。把错误码、时间和金额记下来，分别问 Google Play 和招行客服。

> 账单地址填美国，使用 https://mockaddress.com 生成

## 购买 Gemini API Token

这里的 Token 指 Gemini API 的预付额度，按调用量扣费。创建 Key 的步骤见 [Your First LangChain](../langchain/your_first_langchain.md)。免费层可以先拿 Key 做小流量试验；要提高限额、使用付费层模型，需要在 AI Studio 开通账单并充值。

Google AI Pro 会员和 Gemini API 账单是分开的。Pro 用户可以在 AI Studio 领取每月 API 促销额度，但仍要先完成预付充值，促销额度才会开始抵扣。

### 开通付费账单

1. 用个人 Google 账号打开 [Google AI Studio](https://aistudio.google.com/)
2. 进入 [API keys](https://aistudio.google.com/apikey) 或 Projects 页
3. 找到要升级的 Free Tier 项目，点 **Set up billing**
4. 第一次开通时选择国家/地区，确认联系方式和付款方式
5. 按页面完成首次预付。官方写的常见最低金额是 **5 美元**，部分账号会要求更高的首次金额
6. 到 [Billing](https://aistudio.google.com/billing) 确认余额和套餐

新账号默认走 **Prepay**：先买额度，调用时从余额里扣。余额到 0 后，这个账单账户下的 API Key 会一起停，请求返回 `402 Payment Required`。未用完的预付额度 **12 个月** 后过期，一般不退。

付款方式走 Google 付款资料。Cloud Billing 接受带 Visa / Mastercard 标识的信用卡和借记卡；预付卡不接受。已经绑在 Google Play 上的卡，有时会出现在同一 Google 账号的付款方式里，以结账页实际列出的选项为准。

### 继续充值

1. 打开 [AI Studio Billing](https://aistudio.google.com/billing)
2. 点 **Buy credits**
3. 确认金额。单次预付上限官方写的是 5000 美元
4. 付款成功后等几分钟，再看余额

需要防止用超，可以在 Billing 页设置 **auto-reload**，并加上每月自动充值上限。用量在 AI Studio 的 **Dashboard → Usage** 查看。项目级花费上限在 Spend 页设置；账单同步大约有 10 分钟延迟，长任务仍可能略微超出上限。

累计预付达到 100 美元、1000 美元后，付费层级会升到 Tier 2、Tier 3，限额随之提高。细则见 [Gemini API Billing](https://aistudio.google.com/docs/billing)。

### 已订阅 Google AI Pro 时

1. 用订阅 Pro 的那个个人 `@gmail.com` 登录 AI Studio
2. 左侧点 **Claim monthly credits**
3. 按引导选择项目和 API Key
4. 完成首次预付
5. 兑换每月额度，并保持自动应用到这个账单账户
6. 把付费 API Key 绑到项目上

Google AI Plus、Workspace 账号不能领这项每月 API 额度。家庭组成员也不能代领。

### 写进项目

Key 只放 `.env`：

```ini
GOOGLE_API_KEY=你的Gemini密钥
```

`.gitignore` 里要有 `.env`。检查时不要打印 Key 原文：

```python
from dotenv import load_dotenv
import os

load_dotenv()
print("GOOGLE_API_KEY 已读取：", "是" if os.getenv("GOOGLE_API_KEY") else "否")
```
> 第一次绑定借记卡时，会自动带入 Google Play 绑定的万事达卡，并且会预授权 $50，所以需要确保卡里有钱。Google 账号绑了 +86 手机号时，美国账号也可能建不了 API Key、订不了 Google One。账号上最早的[支付资料](https://payments.google.com/)如果是中国，按「修复无法订阅 Google AI Pro / Gemini API Token」关掉这份中国资料。

## 购买 Openai API Token

OpenAI API 额度在 [API Platform](https://platform.openai.com/) 购买，入口是当前组织的 Billing 页。ChatGPT 网页里的 Settings → Billing 管的是 ChatGPT 会员。课程里出现过的报错：

```text
You have no credits remaining. Add credits to continue using the API at https://platform.openai.com/settings/organization/billing/.
```

这就是 API 组织余额用完了，见 [Prompt Templates](../langchain/prompt_templates.md)。

新 API 账号默认预付费：先买 credits，调用时扣余额。买到的额度 **一年** 后过期；2026 年 11 月 13 日之后在日本购买的额度是 180 天。额度一般不退。

### 首次充值

1. 登录 [OpenAI API Platform](https://platform.openai.com/)
2. 打开当前组织的 [Billing](https://platform.openai.com/settings/organization/billing/)
3. 点 **Add payment details**，填写付款方式
4. 选择首次购买金额。官方最低 **5 美元**，页面默认常常是 **10 美元**
5. 看清 **Use auto-reload**。首次设置时它默认打开；只想买一次就先关掉
6. 如果保持自动充值，设置余额阈值、回补金额，以及可选的每月自动充值上限
7. 确认购买

付款成功后，余额可能要过几分钟才更新。如果账户里先前有负余额，新买的额度会先补上缺口。

OpenAI 接受标准信用卡和借记卡，预付卡不能用来买 API credits。卡的发卡地区需要符合 OpenAI 支持范围。官方说明见 [不支持的国家和地区](https://help.openai.com/en/articles/9131992-chatgpt-and-api-services-in-unsupported-countries-and-territories)：使用支持名单以外地区的付款方式，会被禁止继续使用服务。招行卡能否在 API 账单页直接扣款，以结账页和银行返回结果为准；被拒后不要连续重试。

### 余额用完后再买

余额耗尽后，请求会返回 `credit_balance_exhausted`。

1. 打开同一组织的 Billing
2. 点 **Buy credits** 或 **Add to credit balance**
3. 完成购买
4. 等几分钟再调用 API

自动充值失败时会收到邮件。手动充值成功后，再到自动充值设置里核对付款方式和阈值。

### 写进项目

```ini
OPENAI_API_KEY=sk-你的OpenAI密钥
OPENAI_MODEL=gpt-...
```

直连 OpenAI 时不要设置智谱的 `OPENAI_BASE_URL`。从智谱切回 OpenAI 的三项改动见 [用 OPENAI_BASE_URL 接入智谱](use_zhipu_with_openai_base_url.md)。

> 目前测试下来，使用招商万事达卡，直接在网页绑定还是会提示‘deline’，暂时不知道如何进行充值。

## 订阅Google AI Pro

Google AI Pro 是 Google One 里的个人会员，美国公开标价 **19.99 美元/月**，含 5 TB 存储、更高的 Gemini 应用额度等。订阅完成后，API 余额仍要在 AI Studio 单独充值。

开通条件：

* 个人 Google 账号，Workspace 账号不能订这档个人方案
* 所在地区在 [Google AI Pro 支持名单](https://support.google.com/googleone/answer/16476811?hl=zh-Hans) 里
* 多数 AI 功能要求年满 18 岁
* 通过第三方或 Pixel Pass 订阅的 Google One 用户，要先看官方限制

### 电脑上开通

1. 打开 [Google One](https://one.google.com)
2. 按页面提示选择 **Google AI Pro**
3. 核对价格和扣款日期
4. 点 **Agree**
5. 选择付款方式。上一章绑到 Google 账号的万事达卡如果可用，会出现在这里
6. 点 **Subscribe**

也可以从 [gemini.google.com](https://gemini.google.com) 进入 Settings，再选升级方案。

### Android 上开通

1. 安装并打开 Google One 应用
2. 打开菜单，进入 **Membership plans**
3. 找到 **Google AI Pro**，点 **Get offer**
4. 点 **Agree**
5. 选择付款方式
6. 点 **Subscribe**

Gemini 应用里也可以走 **Settings → View Subscriptions**。Android 上的扣款由 Google Play / Google 付款资料处理，所以先完成“借记卡绑定 Google Play”更省事。

### 开通后核对

* Google One 会员页显示 Google AI Pro
* Gemini 应用里能看到对应方案
* 如果还要调 Gemini API，回到上一章，在 AI Studio 领取每月额度并完成预付

取消在 Google One 设置里操作。家庭组可以共享部分存储和 AI 权益，YouTube Premium Lite 等个别权益只给方案管理员。

> 目前测试下来，绑定中国手机号的美国账号，不可以进行 Google AI Pro 的订阅；没绑定手机号的美国账号可以订阅。订不了时，先按下一节关掉中国支付资料。

## 修复无法订阅 Google AI Pro / Gemini API Token

美国账号订不了 Google AI Pro，AI Studio 也建不了付费 API Key 时，先看付款弹窗里挂的是哪份支付资料。中国资料还在时，订阅和 API 账单会走到这份资料上。处理是切到中国资料、核对资料 ID，再把这份中国资料关掉。美国支付资料保留。

### 切换到中国支付资料

1. 在付款弹窗里点选 **中国 · 支付资料 ID：9237-6117-5355**
2. 点右下角 **继续**

### 进入付款中心设置

1. 浏览器打开 [Google 付款中心](https://payments.google.com/)
2. 点顶部 **设置**
3. 确认页面上的支付资料 ID 是 **9237-6117-5355**（中国）
4. 美国资料 ID 是 **6155-7289-7832**，这一步不用它

### 关闭支付资料

关闭前先看两条：

* 关闭不可逆。这份中国资料下的交易记录和绑定信息关了就找不回来。美国支付资料不受影响。
* 资料下还有在用的订阅，或还有未结余额时，点关闭会失败。先到付款中心的 **订阅和服务**，取消中国区下的全部订阅，再回来关。

挡住关闭的是 **Google AdSense**（广告发布商收款账号）。它处于 **有效**，付款中心就不允许直接关闭这份中国支付资料。

以后不再用 AdSense 收款时，先关账号，再关支付资料：

1. 登录 [Google AdSense](https://adsense.google.com/)
2. 左侧点 **账号 → 设置 → 账号信息**
3. 页面底部点 **关闭账号**，按提示勾选并完成关闭
4. 回到 [payments.google.com](https://payments.google.com/) 的 **设置**
5. 把页面滑到最底部，在 **支付资料状态** 里点 **关闭支付资料**
6. 按提示输入密码，选一个关闭原因，例如 **我不想再使用此付款资料**，确认关闭

AdSense 余额超过 10 美元、又还没到 100 美元起付线时，关账号可能影响最终结算。关之前先确认里面没有还要结算的余额。

## 订阅Chatgpt Plus

ChatGPT Plus 官方标价 **20 美元/月**，按月扣款，目前只提供按月续费。它提高的是 ChatGPT 应用里的模型和工具额度。API 用量走 OpenAI API Platform 账单。

同一 ChatGPT 账号只保留一条订阅。已经在网页、App Store 或 Google Play 订过，就先在原来的平台管理。取消订阅要到当初付款的那个平台操作；只卸载 App，订阅仍会续费。

### 网页订阅

1. 打开 [chatgpt.com](https://chatgpt.com) 并登录
2. 点头像，选择 **Upgrade Plan**
3. 选择 **Get Plus**
4. 按页面完成付款

网页账单在 **Settings → Billing**。这条路径要求当前访问地区和付款方式都符合 OpenAI 支持范围。

### Android 上通过 Google Play 订阅

Android 上可以用官方 ChatGPT 应用走 Google Play 内购：钱付给 Google Play，再由 Play 把订阅记到当前 ChatGPT 账号。国内发行的万事达借记卡，走这条商店内购路径即可。

1. 确认 Google Play 已绑定万事达卡
2. 在 Google Play 搜索 **ChatGPT**，确认开发者是 **OpenAI**
3. 安装官方应用并登录要升级的 ChatGPT 账号
4. 打开升级页，选择 Plus
5. 系统调起 Google Play 付款页后，核对五项：ChatGPT 账号、套餐、Google 账号、银行卡后四位、金额和续费日期
6. 确认支付

付完后检查两处：

1. Google Play → **付款和订阅 → 订阅**，里面有 ChatGPT
2. ChatGPT 账号显示 Plus

付完后同时核对 Play 订阅和 ChatGPT 账号状态。Play 有订阅、ChatGPT 仍显示 Free 时，先确认登录的是购买时那个 ChatGPT 账号，再退出重登。

### 取消

在哪订的，就在哪取消：

* 网页订阅：chatgpt.com → Settings → Billing → Cancel
* Google Play 订阅：Play 商店 → 付款和订阅 → 订阅 → ChatGPT → 取消订阅
* App Store 订阅：到 Apple 的订阅管理里取消

至少在下次扣款前 24 小时取消。取消后，当前已付周期结束前通常还能继续用 Plus。

> 经测试，网页端订阅Chatgpt Plus可以直接走Google Pay的支付，所以不用绑定银行卡。

## 排错

| 现象 | 先检查 |
| :--- | :--- |
| 招行卡在境外网站直接失败 | **万事达卡跨境线上支付** 是否开通，余额是否覆盖授权冻结 |
| Google Play 加不上卡 | Play 国家/地区、卡组织是否为 Mastercard/Visa、卡号和安全码 |
| Play 已绑卡，付款仍失败 | 错误码、是否刚绑卡触发风控、Google 账号和 Play 地区是否一致 |
| AI Studio 提示 Set up billing / No credits | 项目是否已绑账单，Prepay 余额是否大于 0 |
| Gemini 请求返回 402 | 预付余额用完，到 AI Studio Billing 充值 |
| OpenAI 返回没余额 / `credit_balance_exhausted` | 到 API Platform 的 Billing 充值，并确认充的是当前组织 |
| ChatGPT 已显示 Plus，API 仍报没额度 | Plus 和 API 账单分开，去 Platform 给 API 组织充值 |
| 订阅后 ChatGPT 仍是 Free | 是否登错账号；Google Play 订阅是否记在付款的那个 Google 账号上 |
| 提示地区不受支持 | 对照 Google / OpenAI 官方支持名单，以及付款方式的发卡地区 |
| 订不了 Google AI Pro，或 AI Studio 建不了付费 Key | 付款资料是否仍是中国区；见「修复无法订阅 Google AI Pro / Gemini API Token」 |

卡号、安全码、短信验证码、API Key 都不要发给代充或陌生客服。官方支持入口是招行 95555、Google Play 帮助中心、Google AI Studio / Cloud Billing，以及 OpenAI Help Center。

更新日期：12/27/2026
