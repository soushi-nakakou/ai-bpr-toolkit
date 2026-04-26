---
title: "Phase 1: Discover ヒアリング記入テンプレート"
created: "YYYY-MM-DD"
project_name: "<案件名をここに記入>"
client_name: "<クライアント企業名・部署>"
session_date: "YYYY-MM-DD"
facilitator: "<ファシリテーター名>"
participants:
  - name: "<氏名>"
    role: "<役職>"
    department: "<部署>"
phase: "1-discover"
status: "draft"  # draft | review | approved
tags:
  - "discover"
  - "requirements"
  - "spec-driven-development"
---

> ## 📌 このテンプレートの使い方
>
> - **ヒアリング中** にこのテンプレートを開き、参加者の発言を **その場で記入** する（持ち帰り時間ゼロ）
> - 各セクションには「**📝 記入欄**」「**🤖 AI解釈メモ**」「**❓ 追加質問候補**」がある
> - **当事者の言葉をそのまま記録** することを最優先（こちらの解釈で要約しない）
> - 記入後、Phase 2（Shift）テンプレートに進む
>
> **AIへの指示**：このファイルを読む際、`📝 記入欄` セクションを「事実」、`🤖 AI解釈メモ` を「分析」、`❓ 追加質問候補` を「未確定事項」として扱ってください。

---

## 🎯 案件概要（事前情報）

```yaml
project_overview:
  client: "<企業名>"
  industry: "<業界>"
  business_model: "<B2B / B2C / B2B2C / D2C など>"
  scale: "<従業員数 / 売上規模>"
  ai_maturity: "<未経験 / PoC経験あり / 本番運用中>"
  initial_request: |
    <クライアントから最初に来た依頼内容を、原文に近い形で記入>
  why_now: |
    <なぜこのタイミングで依頼が来たのか（推測でも可）>
```

---

## 1-1. ステークホルダー特定 📋

### 1-1-1. 意思決定者（最終GO/NOGO権限）

```yaml
decision_maker:
  - name: "<氏名>"
    title: "<役職>"
    department: "<部署>"
    authority_scope: "<決定できる範囲（予算上限・スコープ）>"
    motivation: "<本人がこのプロジェクトに期待していること>"
    concerns: "<本人が懸念していること>"
```

📝 **記入欄**（自由記述）:
```
<会話で得られた具体エピソード、発言を引用形式で記録>
例：「○○さん曰く『役員会で半年以内に成果を出せと言われている』」
```

🤖 **AI解釈メモ**:
```
<このステークホルダーの優先順位や交渉ポイントの推測>
```

---

### 1-1-2. エンドユーザー（実際に使う人）

```yaml
end_users:
  - persona_name: "<ペルソナ名（例：営業部 鈴木さん）>"
    role: "<役職・職種>"
    daily_volume: "<利用頻度（毎日/週次/月次）>"
    tech_literacy: "<low | medium | high>"
    current_pain_indicators: "<現在の作業時間や負荷の数値>"
    quote: "<本人の言葉での引用、なければ空欄>"
  # 複数ペルソナがある場合は追加
```

📝 **記入欄**:
```
<エンドユーザーの典型的な1日の業務、画面遷移、使用ツールなど>
```

---

### 1-1-3. 採用判定者（リリース可否を判断）

```yaml
adoption_judge:
  - name: "<氏名>"
    title: "<役職>"
    judgment_criteria: "<採用基準（数値・体験・コンプラ）>"
    must_pass: "<絶対譲れない条件>"
    nice_to_have: "<あったら嬉しい条件>"
```

---

### 1-1-4. 影響を受ける人・関係部署

```yaml
affected_stakeholders:
  - name_or_dept: "<氏名 or 部署名>"
    impact_type: "<業務変更 / 責任移動 / スキル要請 / 雇用影響>"
    expected_reaction: "<positive | neutral | resistant>"
    why: "<その反応が予想される理由>"
```

📝 **記入欄**（抵抗勢力マップ）:
```
<政治的な力学、過去の確執、現在のキーマンなど>
```

---

### 1-1-5. 採用決定基準

```yaml
adoption_criteria:
  quantitative:
    - metric: "<例：処理時間XX%削減>"
      target: "<目標値>"
      measurement: "<どう測るか>"
  qualitative:
    - criterion: "<例：エンドユーザーが使いやすいと感じる>"
      evaluation: "<どう評価するか>"
  compliance:
    - "<例：個人情報保護法準拠>"
  budget:
    initial: "<初期投資上限>"
    monthly_running: "<月次運用上限>"
  timeline:
    poc_deadline: "<PoC完了期限>"
    production_deadline: "<本番リリース希望時期>"
```

---

## 1-2. バリュー発見 💎

> ⚠️ ここでは「課題」を聞かない。**強みとときめき**を引き出す。

### 1-2-1. 顧客が一番喜んでいる瞬間

📝 **記入欄**（具体エピソード3つ以上）:
```
エピソード1：
  - 状況：<いつ、どんな場面で>
  - 顧客の反応：<具体的な発言・行動>
  - その時の自社の動き：<何が良かったのか>

エピソード2：
  ...

エピソード3：
  ...
```

🤖 **AI解釈メモ**（このエピソードに共通する価値の構造）:
```
<3エピソードから抽出される「価値の核」>
```

---

### 1-2-2. 「これだけは負けない」点

```yaml
competitive_strengths:
  - strength: "<強み1>"
    evidence: "<裏付けとなる事実・数字>"
    competitor_comparison: "<競合と比べて具体的にどう違うか>"
    sustainability: "<この強みがどれくらい持続可能か>"
  - strength: "<強み2>"
    ...
```

---

### 1-2-3. 社内・市場で認知されている強み

📝 **記入欄**:
```
社内で言われていること：
  - <例：「○○さんに頼めば必ず納期通り」>
  - ...

市場で言われていること（口コミ・レビュー・営業時の反応）：
  - <例：「他社より対応が早い」>
  - ...

社内認知と市場認知のズレ：
  <ある場合は記載>
```

---

### 1-2-4. 過去の成功事例（再現したい体験）

```yaml
success_stories:
  - case_name: "<案件名・顧客名>"
    when: "<時期>"
    what_happened: "<何が起きたか>"
    why_succeeded: "<なぜうまくいったか（当事者の言葉）>"
    key_actor: "<キーパーソン>"
    reproducibility: "<high | medium | low>"
    reproducibility_reason: "<再現可能性の理由>"
```

📝 **記入欄**（最も心が動いた成功体験の物語）:
```
<物語形式で記述。本人がイキイキと話した内容を再現>
```

---

### 1-2-5. その強みは何によって支えられているか

```yaml
strength_foundations:
  people:
    - "<キーパーソンの名前と暗黙知>"
  process:
    - "<独自のプロセス・手順>"
  data:
    - "<独自データ資産>"
  technology:
    - "<技術的な強み>"
  relationships:
    - "<顧客・パートナーとの関係性>"
  culture:
    - "<組織文化・行動様式>"
```

🤖 **AI解釈メモ**（AI委譲可能性の初期判定）:
```
<どの基盤が AI で増幅でき、どこは人間の卓越化が必要か>
```

---

## 1-3. コンテキスト把握 🌐

### 1-3-1. 業界・事業ドメインの特性

```yaml
domain_context:
  industry: "<業界>"
  regulations:
    - regulation: "<規制名>"
      impact: "<システムへの影響>"
  business_customs:
    - "<商習慣・慣行>"
  seasonality:
    peak_periods: "<繁忙期>"
    low_periods: "<閑散期>"
  market_trends:
    - "<業界トレンド>"
```

---

### 1-3-2. 既存システムとデータ資産

```yaml
existing_systems:
  - system_name: "<システム名>"
    purpose: "<用途>"
    technology: "<使用技術>"
    integration_points: "<連携ポイント（API/DB/ファイル）>"
    data_volume: "<データ量>"
    constraints: "<改修可否、レガシー度>"
    owner: "<管理部署>"

data_assets:
  - dataset: "<データセット名>"
    format: "<形式（DB/CSV/PDF/画像など）>"
    size: "<容量・件数>"
    quality: "<high | medium | low>"
    accessibility: "<API/直接DB/手動エクスポート>"
    pii_included: true  # or false
```

---

### 1-3-3. 組織構造と意思決定の慣習

```yaml
organizational_context:
  structure: "<組織形態（事業部制 / 機能別 / マトリクス）>"
  decision_process: "<稟議 / 合議 / トップダウン>"
  approval_chain:
    - step: 1
      approver: "<役職>"
      typical_duration: "<通常かかる時間>"
  it_governance: "<情報システム部の関与度>"
  procurement_rules: "<調達ルール（コンペ要否等）>"
```

---

### 1-3-4. 制約条件

```yaml
constraints:
  budget:
    total: "<総額>"
    breakdown:
      initial: "<初期>"
      first_year_running: "<初年度運用>"
  timeline:
    must_complete_by: "<絶対期限>"
    why: "<その期限の理由>"
  compliance:
    - "<コンプライアンス要件>"
  security:
    data_classification: "<機密区分>"
    network_isolation: "<オンプレ必須/クラウド可>"
    audit_requirements: "<監査要件>"
  technology_constraints:
    - "<採用必須/禁止技術>"
```

---

### 1-3-5. リスク許容度

```yaml
risk_tolerance:
  business_continuity:
    must_not_stop: "<絶対に止まれない業務>"
    rto: "<Recovery Time Objective>"
    rpo: "<Recovery Point Objective>"
  ai_specific:
    hallucination_tolerance: "<どこまで誤答が許されるか>"
    explainability_required: true  # 説明責任の要求
    human_in_the_loop_required_for:
      - "<人間確認必須の判断>"
  failure_mode_acceptance: "<許容できる失敗パターン>"
```

📝 **記入欄**（過去の事故・ヒヤリハット）:
```
<システム停止やデータ事故の経験があれば記録>
```

---

### 1-3-6. 過去の失敗体験（地雷の特定）

```yaml
past_failures:
  - what_tried: "<試したこと>"
    when: "<時期>"
    why_failed: "<失敗の理由（当事者の見解）>"
    lesson_learned: "<得られた教訓>"
    avoid_in_this_project: "<本案件で避けるべきこと>"
```

📝 **記入欄**（センシティブな話題のメモ）:
```
<トラウマになっている話題、触れない方が良いキーワードなど>
```

---

## 📊 Phase 1 統合サマリ（ヒアリング終了時に AI で生成）

> このセクションは Phase 1 終了時に AI が自動生成し、当事者に **その場で確認** してもらう。

### バリューマップ（生成物）

```yaml
value_map:
  core_value_proposition: |
    <この組織が顧客に提供している核心価値、1〜2文>
  supporting_strengths:
    - strength: "<強み>"
      foundation: "<人/プロセス/データ/技術/関係/文化>"
      ai_amplification_potential: "<high | medium | low>"
      human_excellence_required: "<true | false>"
  amplifiable_by_ai:
    - "<AIで増幅できそうな強み>"
  human_must_excel:
    - "<人間が卓越し続けるべき領域>"
```

### 仮説：本案件の本質的なゴール

📝 **AIによる仮説提示**:
```
<ヒアリング内容から推定される、当事者がまだ言語化できていない真のゴール>
<必ず仮説として提示し、当事者に「合っているか」確認すること>
```

---

## ❓ 未解決事項・追加質問候補

```yaml
open_questions:
  - question: "<未解決の問い>"
    importance: "<high | medium | low>"
    ask_to: "<誰に聞くべきか>"
    follow_up_session: "<次回まで持ち越すか>"

assumptions_to_validate:
  - assumption: "<こちらが置いている前提>"
    validation_method: "<どう確認するか>"
```

---

## ✅ Phase 1 完了チェック

- [ ] ステークホルダー4種（意思決定者・エンドユーザー・採用判定者・影響者）すべて特定済み
- [ ] 採用決定基準が定量・定性・コンプライアンス・予算・期限すべて埋まっている
- [ ] 顧客が喜ぶ瞬間のエピソードが3つ以上記録されている
- [ ] 強みが「人/プロセス/データ/技術/関係/文化」のどれに支えられているか分類済み
- [ ] 既存システムと連携ポイントが棚卸しされている
- [ ] 制約条件（予算・期限・コンプラ・セキュリティ）が明文化されている
- [ ] 過去の失敗体験から「地雷」が特定されている
- [ ] AIが生成したバリューマップに当事者が同意している
- [ ] 未解決事項と次のアクションが明示されている

---

## 🔗 関連ドキュメント

- 質問リスト：[00-ask-requirements.md](./00-ask-requirements.md)
- 次フェーズ：[02-shift-template.md](./02-shift-template.md)
