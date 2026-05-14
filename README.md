# business-model-evaluation

> An agent skill that interviews you about your startup idea like a calm, experienced VC partner — and refuses to flatter you.
> 一個會像冷靜的 VC partner 訪談你商業 idea 的 agent skill，不會順著你的毛摸。

**English TL;DR**: Drop your startup idea into an agent with this skill installed and you'll get an opening diagnosis (core bet + top 3 risks + verdict-lite) followed by a multi-round, past-behavior-only interview. Built on Lean Canvas, a16z/YC checklist, JTBD, and unit-economics frameworks. Independently graded **5/5** vs baseline on five test cases, **4/5 wins** in blind A/B comparisons.

This is a **portable agent skill** — a `SKILL.md` plus reference files. It does not depend on any particular agent runtime; any agent framework that can load skill instructions and reference docs can use it.

---

## 這個 skill 做什麼

把你正在想的 startup idea / business model 丟給套了這個 skill 的 agent，它會：

1. **複述**你的 idea，確認沒誤解
2. 點出**核心 bet**（這個生意真正在賭什麼）
3. 列出**三大風險**並直接點破紅旗（聽到「沒對手」「拿 1% 就好」「執行力強」「先衝再說」立刻警報）
4. 給**初步 verdict**（高風險高潛力 / 結構性問題嚴重 / etc.）
5. 用過去行為（不是未來意圖）的問題做**多輪深度訪談**，直到能評估證據強度

設計重點：
- 不寫商業計畫書、不畫 BMC、不做財務模型——這些是後置產物
- 不安慰人，但批評針對假設不針對人
- 每輪先給判斷再丟問題（使用者隨時可能離開，每個回應都要可獨立帶走價值）

## 整合的框架

| 框架 | 用在哪 |
|---|---|
| Lean Canvas (Ash Maurya) | Problem / Solution / Customer / Unfair Advantage |
| a16z / YC 投資清單 | Market、Why now、Team、Traction、Moat |
| Jobs-to-be-Done (Christensen) / Value Prop Design | 真實 Job、補償行為、painkiller vs vitamin |
| Unit Economics & Growth Loops | LTV/CAC、Payback、健康水位、loop vs funnel |
| Founder 自欺紅旗 | 「沒對手」「拿 1% 就好」「執行力強」⋯⋯ 等經典壞論述 |

## 安裝

這個 skill 是純文字指令 + reference 檔，把 `SKILL.md` 與 `references/` 整個資料夾放到你的 agent 的 skill 目錄即可。不同 agent runtime 的 skill 目錄位置不同，請參考你所用 agent 的文件。

通用作法：

```bash
# 複製 skill 本體到你的 agent skill 目錄
cp -r SKILL.md references evals /path/to/your-agent/skills/business-model-evaluation/
```

安裝後，向 agent 丟出你的 startup idea，skill 會在描述的觸發情境下啟用。也可以明確說「幫我評估這個商業模式」。

> `SKILL.md` 的 frontmatter `description` 欄位是觸發機制——agent 依此判斷何時載入這個 skill。

## 結構

```
business-model-evaluation/
├── SKILL.md                      # 主指令、訪談節奏、對話風格
├── references/
│   ├── lean-canvas.md            # 9 格殺手問題
│   ├── vc-checklist.md           # Market / Team / Moat / Why Now
│   ├── jtbd.md                   # 怎麼挖出真實 Job
│   ├── unit-economics.md         # LTV/CAC、loop vs funnel
│   └── red-flags.md              # 創業者自欺紅旗（持續對照）
├── evals/
│   └── evals.json                # 5 個測試 prompt
└── eval-evidence/                # 開發過程的 with-skill vs baseline 對照
    ├── iteration-1/              # 第一版的所有輸出 + 評分
    ├── iteration-2/              # 修訂版的所有輸出 + 評分
    └── skill-snapshot-iter1/     # 第一版 skill 快照
```

## 評分結果

5 個測試案例：補習班 SaaS、indie 跨時區工具、AI 寵物醫療雙邊、上班族微習慣 app、AI 合約審閱（涵蓋 B2B SaaS / indie / marketplace / consumer / AI wrapper）。

每個案例同時跑：
- **with skill**：agent 套用本 skill
- **baseline**：agent 預設行為（不帶任何 skill）

由獨立 LLM grader（從使用者角度評）+ blind comparator（不知道哪個是 with-skill）評分。

### Iteration 2（最終）

| 評分方式 | with-skill | baseline |
|---|---|---|
| 獨立 grader 整體評分 | **5.00 / 5** | 3.80 / 5 |
| 獨立 grader 勝場 | **5 勝** | 0 勝 |
| Blind A/B 勝場 | **4 勝** | 1 勝 |

維度差（with-skill 相對 baseline）：
- Challenge（敢挑戰假設）: **+1.20**
- Insight（獨到洞見）: **+1.20**
- Signal density（無廢話）: **+1.20**
- Specificity（具體證據）: +0.40
- Actionability（下一步明確度）: -1.20 ←唯一弱項，是設計取捨

### Iteration 1（修訂前）

| 指標 | 結果 |
|---|---|
| Blind A/B | 0 勝 3 敗 2 平 |
| 主要問題 | 純訪談節奏，使用者讀完不知道下一步 |

→ 這個發現驅動了 iter-2 的修訂：每輪先給判斷再丟問題。

詳細的所有對照、評分、reasoning 在 `eval-evidence/`。

## 開發過程的兩個學到的事

1. **Skill 評分不能自評自打分**。設計者用「從 SKILL.md 衍生的 rubric」評自己的 skill，會嚴重高估。自評 95% vs 35%（+60%），blind comparator 實測 0 勝 3 敗 2 平。永遠至少跑一次 blind A/B。
2. **對話式 skill 不能只丟問題就停**。CLI / chat 使用者多半看一次就離開，純訪談節奏對他們價值很低。每一輪都要先給判斷再進問題，Phase 1 必須是 self-contained 可帶走的診斷。

## License

[CC BY 4.0](LICENSE) — 隨便用、隨便改，標個來源就好。
Free to use, modify, redistribute with attribution.
