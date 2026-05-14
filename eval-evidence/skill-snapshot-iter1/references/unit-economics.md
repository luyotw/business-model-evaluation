# Unit Economics & Growth Loops

聽到 LTV / CAC / 留存 / 付費率 / 成長 / 廣告費時讀這份。

## 核心定義（聽到使用者用模糊版本就追問）

- **LTV** = 每月**毛利**（不是營收）× 平均留存月數。用營收算 LTV 是常見錯誤。
- **CAC** = **全部** S&M 花費 / 新獲客數。要包含 BD、CSM、行銷人力，不是只有廣告費。
- **LTV/CAC**：SaaS 健康 ≥ 3，> 5 表示成長投入太少（保守）。< 3 是警訊。
- **Payback period**：賺回 CAC 要幾個月。
- **Gross margin**：營收 - 直接成本（COGS）。
- **Contribution margin**：扣掉 variable cost 後每筆訂單貢獻多少。**< 0 就別談 scale**，每多一單虧更多。

## 健康水位（依商業模式）

| 模式 | LTV/CAC | Payback | Gross margin |
|---|---|---|---|
| SaaS（B2B） | ≥ 3 | < 12 月 | > 70% |
| Marketplace | ≥ 3 | < 18 月 | > 50%（take rate × 留存）|
| Consumer subscription | ≥ 3 | < 6 月 | > 60% |
| Consumer hardware | — | — | 30-40% 算好 |
| 電商（純） | — | 第一單獲利為理想 | 20-40% |

## 留存

- **SaaS 淨留存（NRR）< 100% = 漏水桶**，再多新客也補不回。健康 SaaS NRR 通常 110-130%。
- **Cohort 越新越好**才健康，越來越差代表 PMF 衰退或紅海化。
- **Sean Ellis test（PMF 指標）**：> 40% 用戶說「沒了它會非常失望」。

## Growth Loops vs Funnel

**Funnel**（線性）：花錢買流量 → 轉換 → 收入。錢停成長停。
**Loop**（自轉）：output 變下次的 input，產品越用越多用戶。

常見 loop 類型：
- **Content loop**：用戶產生內容 → SEO 流量 → 新用戶 → 更多內容（Pinterest、Reddit、Stack Overflow）
- **Viral loop**：用戶邀用戶（Dropbox referral、Calendly 寄連結、Zoom 連結）
- **Paid loop**：付費獲客 → 收益 → 再投廣告。需 payback < 廣告回收期。
- **Sales loop**：客戶成功 → case study / 口碑 → 新客戶（B2B 經典）

殺手題：
- 你的 CAC 是用「全口徑」還是只算廣告費？把 BD / CSM / 行銷人力加進去後 LTV/CAC 還健康嗎？
- 第二年 / 第二月留存率多少？流失主要原因是什麼？
- 你的成長是 funnel（停廣告就停）還是 loop（會自轉）？loop 的 cycle time 多久？
- Scale 之後 CAC 會降還是漲？（**通常會漲**，因為先收割低垂果實）
- Cohort 越新的越好還是越差？

## 早期沒數字怎麼辦

很多使用者來時還沒有真實 unit economics。這時：
- 不要假裝有數字。請使用者**列出假設**：預期客單價、預期留存、預期獲客成本。
- 對照業界基準（上表）判斷假設是否離譜。
- 找一個**最便宜的方式驗證最關鍵的假設**（通常是付費意願或留存）。
