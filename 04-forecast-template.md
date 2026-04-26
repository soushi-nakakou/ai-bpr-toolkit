---
title: "Phase 4: Forecast ロードマップ・KPIテンプレート"
created: "YYYY-MM-DD"
project_name: "<案件名>"
client_name: "<クライアント企業名・部署>"
session_date: "YYYY-MM-DD"
facilitator: "<ファシリテーター名>"
phase: "4-forecast"
status: "draft" # draft | review | approved
tags:
  - "forecast"
  - "roadmap"
  - "kpi"
  - "spec-driven-development"
---

> ## 📌 このテンプレートの使い方
>
> - Phase 1〜3 の積み重ねを **実行可能なロードマップ** に落とし込む
> - **検証Velocity（学習速度）** を主軸に計画する（線形計画ではなく）
> - 各フェーズに **撤退基準** を設ける（「赤信号で止まる勇気」を組み込む）
> - **チェンジマネジメント** を Phase 1 で見つけた強みベースに設計
>
> **AIへの指示**：このファイルの `roadmap.phases` は実行計画、`exit_criteria` は撤退判断、`kpis` は成功測定指標として扱ってください。

---

## 🎯 Phase 1〜3 からの引き継ぎサマリ

```yaml
inherited_from_previous_phases:
  core_value_proposition: "<Phase 1>"
  total_ai_agents: <数>
  total_usecases: <数>
  estimated_effort_person_months: <数>
  critical_constraints:
    must_complete_by: "YYYY-MM-DD"
    monthly_budget_cap: "<円>"
  highest_priority_usecase: "<UC-XX>"
  identified_risks:
    - "<リスク>"
```

---

## 4-1. 検証計画 🔬

### 4-1-1. MVP スコープ

```yaml
mvp:
  duration: "<期間（推奨：2〜4週間）>"
  goal: |
    <MVPで何を学習・証明したいか、1〜2文>
  scope_in:
    usecases:
      - id: UC-01
        reason: "<MVP対象とする理由>"
    agents:
      - id: AGENT-01
        scope: "<最小機能セット>"
    integrations:
      - "<必須連携>"
  scope_out:
    - item: "<除外項目>"
      reason: "<除外理由>"
      defer_to: "<どのフェーズに先送りか>"
  target_users:
    - persona: "<ペルソナ>"
      count: "<人数>"
      selection_criteria: "<選定基準>"
  environment: "<sandbox | staging | limited_production>"
```

📝 **記入欄**（MVP範囲決めの議論）:

```
<「これも入れたい」「これは外そう」の議論メモ、当事者の優先順位>
```

---

### 4-1-2. 評価指標

```yaml
evaluation_metrics:
  business_kpis:
    - kpi: "<業務KPI名>"
      current_baseline: "<現状値>"
      mvp_target: "<MVP時点目標>"
      production_target: "<本番目標>"
      measurement_method: "<測定方法>"
      measurement_owner: "<測定担当>"

  technical_kpis:
    - kpi: "<技術KPI名（精度/レイテンシ/コスト等）>"
      target: "<目標値>"
      measurement_tool: "<測定ツール>"
      sample_size: "<サンプル数>"

  user_experience_kpis:
    - kpi: "<UX KPI（NPS/CSAT/SUS等）>"
      target: "<目標値>"
      survey_method: "<調査方法>"
      cadence: "<頻度>"

  ai_specific_kpis:
    - kpi: "<AI特有KPI>"
      examples_to_include:
        - "出力品質（人間評価スコア）"
        - "Hallucination率"
        - "Human-in-the-loop発動率"
        - "コスト/タスク"
        - "レスポンス時間"
      target: "<目標値>"
      evaluation_dataset: "<評価データセット>"
```

### 評価ループ

```yaml
evaluation_loop:
  cadence: "<日次 | 週次 | スプリント末>"
  participants:
    - role: "<役割>"
      responsibility: "<責任>"
  process:
    - step: 1
      activity: "<データ収集>"
      output: "<アウトプット>"
    - step: 2
      activity: "<分析>"
    - step: 3
      activity: "<改善判断>"
  decision_authority: "<判断権限者>"
  documentation: "<記録方法>"
```

---

## 4-2. ロードマップ 🗺

### 4-2-1. フェーズ分け

```yaml
roadmap:
  phases:
    - phase_id: R0
      name: "PoC（概念実証）"
      duration: "<2週間>"
      start: "YYYY-MM-DD"
      end: "YYYY-MM-DD"
      goal: |
        <このフェーズの目的>
      deliverables:
        - "<成果物1>"
        - "<成果物2>"
      success_criteria:
        - criterion: "<成功条件>"
          measurement: "<測定方法>"
      exit_criteria:
        - condition: "<撤退条件>"
          action: "<撤退時のアクション>"
      team_size: "<人数>"
      budget: "<予算>"
      risks_to_monitor:
        - "<監視すべきリスク>"

    - phase_id: R1
      name: "Pilot（限定運用）"
      duration: "<1〜2ヶ月>"
      start: "YYYY-MM-DD"
      end: "YYYY-MM-DD"
      goal: "<目的>"
      prerequisites:
        - "<前フェーズの達成条件>"
      deliverables:
        - "<成果物>"
      success_criteria:
        - "<成功条件>"
      exit_criteria:
        - condition: "<撤退条件>"
          action: "<アクション>"
      pilot_users:
        count: "<人数>"
        selection: "<選定方法>"
      budget: "<予算>"

    - phase_id: R2
      name: "Production（本番展開）"
      duration: "<3〜6ヶ月>"
      start: "YYYY-MM-DD"
      end: "YYYY-MM-DD"
      goal: "<目的>"
      rollout_strategy: "<段階展開計画>"
      success_criteria:
        - "<成功条件>"
      governance:
        - "<運用ガバナンス>"
      budget: "<予算>"

    - phase_id: R3
      name: "Scale & Optimize"
      duration: "<継続>"
      start: "TBD"
      goal: "<目的>"
      areas_to_expand:
        - "<拡張領域>"
```

### ガントチャート（Mermaid）

```mermaid
gantt
    title [案件名] ロードマップ（日付は記入時に変更してください）
    dateFormat YYYY-MM-DD
    section PoC
    要件最終化       :a1, 2026-06-01, 5d
    プロトタイプ実装  :a2, after a1, 10d
    検証・評価       :a3, after a2, 5d
    section Pilot
    Pilot 準備       :b1, after a3, 5d
    Pilot 運用       :b2, after b1, 30d
    フィードバック反映:b3, after b2, 10d
    section Production
    本番展開準備     :c1, after b3, 15d
    段階リリース     :c2, after c1, 60d
```

---

### 4-2-2. 撤退基準（Exit Criteria）

> 「赤信号で止まる勇気」を計画に組み込む。曖昧な継続を防ぐ。

```yaml
exit_criteria_overall:
  hard_stop_conditions:
    - condition: "<即時撤退すべき条件>"
      detection: "<検知方法>"
      decision_maker: "<判断責任者>"
      response_time: "<判断までの時間>"
      next_action: "<撤退後のアクション>"

  soft_stop_conditions:
    - condition: "<再検討トリガー>"
      review_process: "<再検討プロセス>"
      options:
        - "ピボット"
        - "スコープ縮小"
        - "中止"

  pivot_triggers:
    - trigger: "<ピボット検討条件>"
      pivot_options:
        - direction: "<ピボット方向>"
          rationale: "<理由>"
```

---

### 4-2-3. 体制（チーム設計）

```yaml
team_structure:
  development:
    - role: "プロダクトオーナー"
      responsibility: "<責任範囲>"
      allocation: "<工数配分>"
      candidate: "<候補者>"
    - role: "テックリード"
      ...
    - role: "AIエンジニア"
      ...
    - role: "バックエンド"
      ...
    - role: "フロントエンド"
      ...
    - role: "QA"
      ...

  operations:
    - role: "SRE"
      ...
    - role: "AIオペレーター"
      responsibility: "<エージェント運用・チューニング>"

  governance:
    - role: "セキュリティ担当"
      ...
    - role: "コンプライアンス担当"
      ...
    - role: "倫理レビュアー"
      ...

  client_side:
    - role: "ビジネスオーナー"
      ...
    - role: "現場リード"
      ...

raci_summary:
  - activity: "<主要活動>"
    responsible: "<R>"
    accountable: "<A>"
    consulted: "<C>"
    informed: "<I>"
```

---

## 4-3. 摩擦予測 ⚡

> Phase 1 の `affected_stakeholders` を踏まえ、想定される抵抗を先回りで設計に組み込む。

### 4-3-1. 想定される抵抗勢力と対応

```yaml
resistance_map:
  - stakeholder: "<関係者>"
    resistance_type: "<反対理由のタイプ>"
    examples:
      - "雇用への不安"
      - "責任移動への懸念"
      - "ITへの不信"
      - "業務変更の負担"
      - "アイデンティティの脅威"
    severity: "<high | medium | low>"
    likelihood: "<high | medium | low>"
    underlying_concern: |
      <表面的な反対の裏にある本当の懸念>
    response_strategy:
      approach: "<対応アプローチ>"
      messenger: "<誰が伝えるか>"
      message: "<伝えるメッセージ（強み起点で）>"
      timing: "<タイミング>"
      evidence: "<提示する証拠・データ>"
    success_indicator: "<対応成功の指標>"
```

---

### 4-3-2. チェンジマネジメント計画

> Phase 1 で発見した **強み** を訴求軸に。「失う」ではなく「強化する」物語で伝える。

```yaml
change_management:
  vision_statement: |
    <組織の強みを起点とした変革ビジョン1〜2文>
    例：「○○の強みをさらに磨くために、煩雑な△△をAIが担い、
         私たちは□□に集中できる組織になる」

  narrative_arc:
    from: "<現在の自己認識>"
    to: "<目指す自己認識>"
    journey: "<その間の旅路>"

  stakeholder_communication_plan:
    - audience: "<対象>"
      key_message: "<伝えるメッセージ>"
      channel: "<チャネル>"
      cadence: "<頻度>"
      owner: "<担当者>"
      success_metric: "<効果測定>"

  champions:
    - person: "<推進キーパーソン>"
      influence_area: "<影響範囲>"
      enablement_plan: "<その人を支援する計画>"

  feedback_loops:
    - mechanism: "<フィードバック収集方法>"
      cadence: "<頻度>"
      response_commitment: "<対応コミット>"

  celebration_milestones:
    - milestone: "<祝うべき節目>"
      how: "<どう祝うか>"
```

---

### 4-3-3. オンボーディング設計

```yaml
onboarding:
  for_end_users:
    materials:
      - type: "<動画/マニュアル/ハンズオン>"
        duration: "<時間>"
        owner: "<作成担当>"
    training_sessions:
      - format: "<集合 / オンライン / 個別>"
        duration: "<時間>"
        target_completion: "<完了目標>"
    support:
      - channel: "<Slack/Teams/対面>"
        sla: "<対応SLA>"
        owner: "<担当>"

  for_operators:
    runbooks:
      - scenario: "<運用シナリオ>"
        document_location: "<格納場所>"
    on_call_rotation: "<オンコール体制>"
    escalation_path: "<エスカレーション>"

  for_administrators:
    governance_training: "<ガバナンス研修>"
    audit_procedures: "<監査手順>"
```

---

## 📊 Phase 4 統合サマリ（AI で生成 → その場で確認）

### Velocity 予測

```yaml
velocity_forecast:
  poc_learning_velocity:
    expected_iterations_per_week: <数>
    key_learnings_per_iteration: "<想定される学び>"

  scaling_velocity:
    users_added_per_month: <数>
    usecases_added_per_quarter: <数>

  cost_velocity:
    month_1: "<円>"
    month_3: "<円>"
    month_6: "<円>"
    month_12: "<円>"

  value_velocity:
    expected_roi_payback: "<月>"
    cumulative_value_year_1: "<円>"
```

### 全体ロードマップ要約（1パラグラフ）

📝 **AIによる要約生成**:

```
<Phase 1で発見した強みを起点に、Phase 2でAIに委譲する領域を決め、
 Phase 3で仕様化したエージェントを、PoC→Pilot→Productionで段階展開する物語を1段落で>
<撤退基準と摩擦対応への配慮を含めること>
```

---

## ❓ 未解決事項・継続検討事項

```yaml
open_planning_questions:
  - question: "<未解決事項>"
    impact: "<どのフェーズに影響するか>"
    decision_deadline: "YYYY-MM-DD"
    decision_owner: "<判断者>"

dependencies_outside_control:
  - dependency: "<外部依存>"
    owner: "<管理者>"
    status: "<状況>"
    contingency: "<コンティンジェンシー>"

reusable_assets_for_next_project:
  - asset: "<再利用可能資産>"
    description: "<説明>"
    location: "<格納場所>"
```

---

## ✅ Phase 4 完了チェック

- [ ] MVP スコープが In/Out で明確に区切られている
- [ ] 業務KPI・技術KPI・UX KPI・AI特有KPI が揃っている
- [ ] 各KPIに現状値・目標値・測定方法・担当者が紐づいている
- [ ] 評価ループの頻度と判断権限が決まっている
- [ ] PoC → Pilot → Production の各フェーズに目的・期間・成功条件・撤退条件がある
- [ ] ガントチャート等で時系列が可視化されている
- [ ] ハードストップ条件と判断責任者が明示されている
- [ ] 開発・運用・ガバナンス・クライアント側の体制が埋まっている
- [ ] 想定される抵抗勢力ごとに対応戦略がある
- [ ] チェンジマネジメントが「強み起点」のナラティブで設計されている
- [ ] エンドユーザー・運用者・管理者それぞれのオンボーディングがある
- [ ] Phase 1 で発見した「ときめき」がロードマップに反映されている

---

## 🎬 全フェーズ完了時のアウトプット

このテンプレート群を完了すると、以下が手元に残ります：

| ドキュメント                                         | 内容                       | 使い道                 |
| ---------------------------------------------------- | -------------------------- | ---------------------- |
| [01-discover-template.md](./01-discover-template.md) | 強み・コンテキストの言語化 | バリュー基盤の共通理解 |
| [02-shift-template.md](./02-shift-template.md)       | AI委譲/人間卓越の判定      | 役割再定義の合意文書   |
| [03-specify-template.md](./03-specify-template.md)   | 仕様書・エージェント設計   | 実装チームへの引き継ぎ |
| [04-forecast-template.md](./04-forecast-template.md) | ロードマップ・KPI          | 経営報告・進捗管理     |

これらをまとめると **要件定義書一式** として完結します。

---

## 🔗 関連ドキュメント

- 前フェーズ：[03-specify-template.md](./03-specify-template.md)
- 質問リスト：[00-ask-requirements.md](./00-ask-requirements.md)
