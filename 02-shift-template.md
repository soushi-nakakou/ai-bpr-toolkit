---
title: "Phase 2: Shift ロールシフト判定テンプレート"
created: "YYYY-MM-DD"
project_name: "<案件名>"
client_name: "<クライアント企業名・部署>"
session_date: "YYYY-MM-DD"
facilitator: "<ファシリテーター名>"
phase: "2-shift"
status: "draft" # draft | review | approved
tags:
  - "shift"
  - "ai-agent-allocation"
  - "spec-driven-development"
---

> ## 📌 このテンプレートの使い方
>
> - Phase 1（Discover）で見つけた **強みを支える業務** を5〜10のサブプロセスに分解する
> - 各サブプロセスを **2択で問う**（中間を避けて気づきを生む）
> - 判定は **当事者自身が能動的に決める**（提案ではなく問いかけ）
> - 「なぜそう判断したか」を **本人の言葉** で記録
>
> **AIへの指示**：このファイルの `decision` フィールドは「最終判定」、`rationale` は「当事者の根拠」、`risk` は「実装時の注意点」として扱ってください。

---

## 🎯 Phase 1 からの引き継ぎサマリ

```yaml
inherited_from_discover:
  core_value_proposition: "<Phase 1 のバリューマップから>"
  key_strengths_to_amplify:
    - "<強み1>"
    - "<強み2>"
  human_must_excel_areas:
    - "<人間卓越領域1>"
  critical_constraints:
    - "<外せない制約>"
  risk_intolerant_processes:
    - "<止まれない業務>"
```

---

## 2-1. サブプロセス分解 🧩

> 強みを支える業務を **5〜10個** に分解。粒度は「30分〜半日で完了する単位」を目安に。

### サブプロセス一覧

```yaml
subprocesses:
  - id: SP-01
    name: "<サブプロセス名>"
    supports_strength: "<どの強みを支えているか>"
    inputs:
      - source: "<誰/どこから>"
        artifact: "<何を>"
        format: "<形式>"
    process_description: |
      <何をするか、ステップごとに記述>
    outputs:
      - destination: "<誰/どこへ>"
        artifact: "<何を>"
        format: "<形式>"
    frequency: "<毎日/週次/月次/不定期>"
    duration_per_run: "<1回あたり所要時間>"
    monthly_volume: "<月間処理件数>"
    current_owner: "<現在の担当者・役職>"
    tacit_knowledge:
      level: "<none | low | medium | high>"
      description: "<暗黙知の中身（あれば）>"
    error_cost:
      level: "<low | medium | high | critical>"
      description: "<エラー時の影響>"

  - id: SP-02
    name: "..."
    # （以下繰り返し、5〜10個）
```

📝 **記入欄**（プロセス分解時の気づき）:

```
<分解中に出た「これも実は…」という発見、現場の本音など>
```

---

## 2-2. ロールシフト判定 ⚖️

> 各サブプロセスを **2択で問う**。中間を許さないことで判断が生まれる。

### 判定フローチャート

```mermaid
flowchart TD
    Q1{このサブプロセスは<br/>強みを支えるか？}
    Q2{人間の判断・関係性・<br/>創造性が本質的に<br/>価値を生んでいるか？}
    Q3{どう処理するか？}
    Excel["🟢 Excel<br/>人間が担う"]
    Excel2["🟢 Excel<br/>人間が担う"]
    Delegate["🔵 Delegate<br/>AI に委譲"]
    Abolish["⚫ Abolish<br/>廃止"]
    Outsource["🟣 Outsource<br/>外注"]

    Q1 -->|YES| Q2
    Q1 -->|NO| Q3
    Q2 -->|YES| Excel
    Q2 -->|NO| Delegate
    Q3 -->|廃止| Abolish
    Q3 -->|AI委譲| Delegate
    Q3 -->|外注| Outsource
```

### 判定結果テーブル

```yaml
shift_decisions:
  - id: SP-01
    name: "<サブプロセス名>"
    q1_supports_strength: true # true=A / false=B
    q2_human_essential: false # Aの場合のみ：true=卓越化 / false=AI委譲候補
    q3_action: "" # Bの場合のみ：abolish | delegate_ai | outsource
    final_decision: "delegate_ai" # excel | delegate_ai | hybrid | abolish | outsource
    confidence: "<high | medium | low>"
    rationale: |
      <当事者の言葉で「なぜその判断か」を記録>
      例：「○○さん：このプロセスは品質の根幹だが、判断基準は明確なのでAIで再現可能」
    quote: |
      "<本人の発言を引用>"
    risk_if_delegated:
      - "<AI化した場合のリスク>"
    risk_if_not_delegated:
      - "<人間が続けた場合のリスク>"
    fallback_plan: |
      <AI停止時のフォールバック設計>
    responsibility_after_shift:
      who_owns: "<新しい責任者>"
      escalation_path: "<エスカレーション経路>"

  - id: SP-02
    # （繰り返し）
```

### 判定サマリ

```yaml
decision_summary:
  total_subprocesses: <数>
  by_decision:
    excel: <数> # 人間が卓越化
    delegate_ai: <数> # AIに委譲
    hybrid: <数> # 人間 + AI協働
    abolish: <数> # 廃止
    outsource: <数> # 外注
  ai_delegation_rate: "<%>"
  expected_time_saving: "<時間/月>"
  expected_cost_impact: "<円/月>"
```

---

## 2-3. 責任範囲の再定義 🔐

> AI委譲する業務の責任は誰が持つのかを明確化。「落としどころ」を防ぐ。

### 責任マトリクス（RACI）

```yaml
responsibility_matrix:
  - subprocess_id: SP-01
    activity: "<具体的な活動>"
    responsible: "<実行責任：人 or AI Agent名>"
    accountable: "<最終責任者：必ず人間1名>"
    consulted: "<相談先>"
    informed: "<報告先>"
    decision_authority: "<判断権限の所在>"

  # 全AI委譲サブプロセス分繰り返し
```

### BCP（事業継続）設計

```yaml
bcp_design:
  - subprocess_id: SP-01
    ai_failure_scenarios:
      - scenario: "<想定される障害>"
        detection: "<どう検知するか>"
        response_time: "<対応時間目標>"
        manual_fallback: "<人間の代替手順>"
        fallback_owner: "<代替手順の担当者>"
        practice_drill: "<訓練頻度>"
    data_loss_protection:
      backup: "<バックアップ方針>"
      rpo: "<目標復旧時点>"
      rto: "<目標復旧時間>"
```

📝 **記入欄**（責任移動への懸念）:

```
<「責任が移動することへの不安」が出た発言、合意形成の過程>
```

---

## 2-4. 顧客体験の変革シナリオ 🌈

> シフト後、顧客体験はどう変わるか。**顧客視点で物語る**。

### Before / After シナリオ

```yaml
customer_experience_shift:
  - scenario_name: "<シナリオ名（例：新規問い合わせ対応）>"
    customer_persona: "<対象顧客>"
    trigger: "<シナリオの開始トリガー>"
    before:
      journey: |
        Step 1: <顧客の行動>
        Step 2: <自社の対応>
        Step 3: ...
      pain_points:
        - "<現状の不満>"
      duration: "<所要時間>"
      satisfaction: "<現状満足度の推測>"
    after:
      journey: |
        Step 1: <変革後の行動>
        Step 2: <AIエージェントの対応>
        Step 3: ...
      improvements:
        - "<改善点>"
      duration: "<目標所要時間>"
      satisfaction: "<目標満足度>"
    customer_will_be_happy: true # 当事者判定
    why_or_why_not: |
      <なぜ顧客が喜ぶ/喜ばないと判断したか>
```

### 顧客への伝え方

```yaml
customer_communication:
  - what_to_disclose: "<AI利用を顧客にどう開示するか>"
    why: "<開示判断の理由>"
    when: "<タイミング>"
    channel: "<伝達手段>"
```

📝 **記入欄**（顧客反応の予測と仮説）:

```
<想定される顧客のポジティブ/ネガティブな反応>
<過去の類似変更時の顧客反応があれば参考に記録>
```

---

## 📊 Phase 2 統合サマリ（AI で生成 → その場で確認）

### ロールシフトマップ（生成物）

```yaml
role_shift_map:
  ai_agents_to_build:
    - agent_name_draft: "<エージェント仮称>"
      handles_subprocesses:
        - SP-01
        - SP-03
      core_capability: "<このエージェントの核となる能力>"
      complexity: "<simple | medium | complex>"
      priority: "<P0 | P1 | P2>"

  human_excellence_areas:
    - area: "<人間が卓越化する領域>"
      subprocesses: [SP-02, SP-05]
      investment_needed: "<必要なスキル投資・教育>"
      transformation_message: "<働き手に伝える価値メッセージ>"

  abolished_processes:
    - subprocess: SP-XX
      saved_capacity: "<削減される工数>"
      reallocation_target: "<その工数を何に振り替えるか>"
```

### 変革の物語（1パラグラフ）

📝 **AIによる物語生成**:

```
<シフト全体を「○○の組織が□□を強化するために、△△をAIに任せ、◇◇に集中する物語」として1段落で要約>
<必ず当事者の言葉を1つ以上引用すること>
```

**プロンプト例（AIに生成させる場合）:**

```
Phase 1 で発見した強みを起点に、Phase 2 でロールシフトした後の
変革ストーリーを1段落で作成してください。

【入力】
- 核心価値：{{Phase1で発見した強み}}
- AI委譲するプロセス数：{{決定サマリより}}
- 人間が卓越化する領域：{{excel/hybrid の件数}}
- 予想される時間削減：{{expected_time_saving}}

【出力例】
「○○の顧客関係構築の強みをさらに磨くために、
ルーティン的な△△処理を AI に任せ、
私たちは□□の顧客対応と□□に集中できる組織になる」
```

---

## ❓ 未解決事項・追加検討課題

```yaml
open_questions:
  - question: "<判定保留中の問い>"
    related_subprocess: "<SP-XX>"
    blocker: "<判断に必要な情報>"
    next_action: "<次のアクション>"

ethical_considerations:
  - issue: "<倫理的懸念（バイアス・透明性・雇用影響など）>"
    mitigation_plan: "<対応方針>"
```

---

## ✅ Phase 2 完了チェック

- [ ] 強みを支えるサブプロセスが5〜10個に分解されている
- [ ] 各サブプロセスについて2択判定が完了している
- [ ] 各判定に当事者の言葉での `rationale` が記録されている
- [ ] AI委譲する全プロセスについて責任者（Accountable）が1名特定されている
- [ ] AI停止時のフォールバック手順が設計されている
- [ ] 顧客体験のBefore/Afterが具体的に描写されている
- [ ] 顧客が喜ぶか否かを当事者が判定している
- [ ] AIエージェントの初期数と粒度が見えている
- [ ] 人間が卓越化する領域とそのスキル投資計画がある
- [ ] 倫理的懸念が洗い出されている

---

## 🔗 関連ドキュメント

- 前フェーズ：[01-discover-template.md](./01-discover-template.md)
- 次フェーズ：[03-specify-template.md](./03-specify-template.md)
- 質問リスト：[00-ask-requirements.md](./00-ask-requirements.md)
