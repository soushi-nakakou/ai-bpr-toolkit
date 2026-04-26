---
title: "Phase 3: Specify 仕様書・AIエージェント設計テンプレート"
created: "YYYY-MM-DD"
project_name: "<案件名>"
client_name: "<クライアント企業名・部署>"
session_date: "YYYY-MM-DD"
facilitator: "<ファシリテーター名>"
phase: "3-specify"
status: "draft" # draft | review | approved
tags:
  - "specify"
  - "agent-design"
  - "spec-driven-development"
---

> ## 📌 このテンプレートの使い方
>
> - Phase 2 で「AI委譲」と判定されたサブプロセスを **AIエージェントが理解できる仕様** に変換する
> - **Schema-first** でデータ構造から定義する
> - **AI との対話で「持ち帰り時間ゼロ」** で仕様化（このテンプレート自体をAIに食わせて生成）
> - 各エージェントの **System Prompt 草案** を必ず含める
>
> **AIへの指示**：このファイルの `usecases`、`agents`、`data_schemas` セクションは実装の元になります。`acceptance_criteria` は受入テストの基準として扱ってください。

---

## 🎯 Phase 2 からの引き継ぎサマリ

```yaml
inherited_from_shift:
  ai_agents_to_build:
    - agent_name_draft: "<エージェント仮称>"
      handles_subprocesses: [SP-01, SP-03]
      priority: "P0"
  total_agents_planned: <数>
  critical_constraints_recap:
    - "<外せない制約>"
  bcp_requirements:
    - "<BCP要件>"
```

---

## 3-1. 機能仕様 📐

### 3-1-1. ユースケース一覧（優先順位付き）

```yaml
usecases:
  - id: UC-01
    name: "<ユースケース名>"
    priority: "P0" # P0=MVP / P1=Phase2 / P2=将来
    related_subprocess: "SP-01"
    actor:
      primary: "<人 or AI Agent名>"
      secondary: ["<関係アクター>"]
    trigger:
      type: "<user_action | scheduled | event_driven | api_call>"
      detail: "<具体的な発火条件>"
    preconditions:
      - "<前提条件>"
    main_scenario:
      - step: 1
        actor: "<実行者>"
        action: "<アクション>"
        expected: "<期待結果>"
      - step: 2
        actor: "..."
        action: "..."
        expected: "..."
    alternative_scenarios:
      - condition: "<分岐条件>"
        steps:
          - "<代替ステップ>"
    exception_scenarios:
      - error_case: "<例外ケース>"
        handling: "<処理方針>"
        notify: "<通知先>"
    postconditions:
      - "<完了後の状態>"
    definition_of_done:
      - "<完了の客観的判定基準>"
    acceptance_criteria: # Cucumber/Behave/Vitest 互換の BDD 形式
      - given: "<前提>"
        when: "<操作>"
        then: "<結果>"
    business_value: "<このユースケースが生むビジネス価値>"
    estimated_volume: "<月間実行回数>"
```

📝 **記入欄**（ユースケース選定の議論メモ）:

```
<なぜこの優先順位にしたか、外したユースケースは何か、その理由>
```

---

### 3-1-2. 入出力データ構造（Schema-first）

```yaml
data_schemas:
  - schema_name: "<エンティティ名>"
    purpose: "<このスキーマの用途>"
    used_in_usecases: [UC-01, UC-03]
    fields:
      - name: "<フィールド名>"
        type: "<string | number | boolean | date | enum | object | array>"
        required: true
        description: "<業務的意味>"
        validation: "<バリデーションルール>"
        example: "<具体例>"
        pii: false # 個人情報か
        retention: "<保存期間>"
    relationships:
      - related_to: "<関連スキーマ>"
        cardinality: "<1:1 | 1:N | N:M>"
    source_of_truth: "<このデータの正本がどこにあるか>"
```

### JSON Schema 例（実装用）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "<エンティティ名>",
  "type": "object",
  "required": ["field1", "field2"],
  "properties": {
    "field1": {
      "type": "string",
      "description": "<説明>",
      "examples": ["<例>"]
    }
  }
}
```

---

### 3-1-3. 業務ルール／ビジネスロジック

```yaml
business_rules:
  - rule_id: BR-01
    name: "<ルール名>"
    description: |
      <ルールの詳細記述>
    when_applies: "<適用される条件>"
    formula_or_logic: |
      <計算式や判定ロジックを擬似コードで>
    exceptions:
      - "<例外ケース>"
    source: "<ルールの根拠（規程・法律・慣習）>"
    last_reviewed: "YYYY-MM-DD"
    owner: "<ルールのオーナー部署>"
    change_history:
      - date: "YYYY-MM-DD"
        change: "<変更内容>"
```

📝 **記入欄**（暗黙ルールの掘り起こし）:

```
<「言われてみればそうしてた」系の暗黙知をここに集める>
```

---

## 3-2. AIエージェント設計 🤖

### 3-2-1. エージェント定義

```yaml
agents:
  - id: AGENT-01
    name: "<エージェント名（業務がわかる名称）>"
    role: |
      <1〜2文でこのエージェントの役割>
    handles_usecases: [UC-01, UC-02]
    llm_selection:
      primary_model: "<モデル名>"
      reasoning: "<選定理由（精度/コスト/レイテンシ）>"
      fallback_model: "<予備モデル>"
      thinking_mode: "<extended | standard | none>"
      max_tokens: <数>

    capabilities:
      - "<このエージェントができること>"
    limitations:
      - "<このエージェントがやらないこと>"

    tools_and_mcps:
      - tool_name: "<ツール名>"
        type: "<api | database | file | mcp_server | function>"
        purpose: "<このツールの使用目的>"
        permissions: "<read | write | both>"
        rate_limits: "<制限>"
        auth: "<認証方式>"

    system_prompt_draft: |
      # 役割
      あなたは<役割の説明>です。

      # 目的
      <達成すべき目的>

      # 行動原則
      1. <原則1>
      2. <原則2>

      # 入力形式
      <期待される入力>

      # 出力形式
      <期待される出力フォーマット>

      # 制約
      - <絶対に守ること>
      - <絶対にやらないこと>

      # エスカレーション
      以下の場合は人間に判断を仰いでください：
      - <条件1>

    input_schema_ref: "<参照するスキーマ名>"
    output_schema_ref: "<参照するスキーマ名>"

    failure_handling:
      retry_policy: "<リトライ方針>"
      timeout: "<タイムアウト>"
      human_in_the_loop_triggers:
        - "<人間介入が必要な条件>"
      error_notification:
        channel: "<Slack/Email/Webhook>"
        recipients: ["<担当者>"]

    evaluation: # 注：これはエージェント単体の技術評価（開発時）。ビジネスKPIは Phase 4 で設定
      success_metrics:
        - metric: "<指標名>"
          target: "<目標値>"
          measurement: "<測定方法>"
      quality_checks:
        - "<品質チェック項目>"

    cost_estimation:
      tokens_per_invocation: "<推定>"
      monthly_invocations: "<推定>"
      monthly_cost_estimate: "<円>"
```

---

### 3-2-2. オーケストレーション設計

```yaml
orchestration:
  pattern: "<sequential | parallel | hierarchical | event_driven>"

  workflows:
    - workflow_id: WF-01
      name: "<ワークフロー名>"
      trigger: "<起動条件>"
      steps:
        - step: 1
          agent: "AGENT-01"
          input_from: "<前のステップ or 外部>"
          output_to: "<次のステップ>"
          on_success: "<次のアクション>"
          on_failure: "<失敗時の分岐>"
          parallel_with: [] # 並列実行する他ステップ
        - step: 2
          # ...

      state_management:
        store: "<状態保存先>"
        persistence: "<永続化方針>"

      observability:
        trace_id_propagation: true
        log_level: "<info | debug>"
```

### エージェント間連携図

```mermaid
flowchart LR
    User([User]) --> A[Agent-01]
    A --> B[Agent-02]
    A --> C[Agent-03]
    B --> D[(Database)]
    C --> E{Human Review}
    E -->|Approve| F[Action]
    E -->|Reject| A
```

---

### 3-2-3. 観測性（Observability）設計

```yaml
observability:
  logging:
    - event: "<記録イベント>"
      level: "<info | warn | error>"
      fields: ["<記録項目>"]
      retention: "<保存期間>"
      sensitive_masking: true

  metrics:
    - metric_name: "<メトリクス名>"
      type: "<counter | gauge | histogram>"
      labels: ["<ラベル>"]
      target: "<目標値>"
      alert_threshold: "<アラート閾値>"

  tracing:
    enabled: true
    sample_rate: 1.0
    propagation: "<W3C Trace Context>"

  dashboards:
    - name: "<ダッシュボード名>"
      audience: "<対象者>"
      key_panels:
        - "<表示パネル>"

  alerts:
    - condition: "<発火条件>"
      severity: "<P1 | P2 | P3>"
      channel: "<通知先>"
      runbook: "<対応手順書のリンク>"
```

---

## 3-3. 非機能要件 🛡

### 3-3-1. 性能

```yaml
performance:
  response_time:
    p50: "<目標>"
    p95: "<目標>"
    p99: "<目標>"
  throughput:
    target_rps: "<秒間リクエスト>"
    peak_rps: "<ピーク>"
  llm_latency:
    first_token: "<目標>"
    full_response: "<目標>"
  concurrent_users: "<同時接続>"
```

### 3-3-2. 可用性

```yaml
availability:
  sla: "<99.9% など>"
  rpo: "<目標復旧時点>"
  rto: "<目標復旧時間>"
  maintenance_window: "<許容メンテ時間>"
  multi_region: false
  failover_strategy: "<切替方針>"
```

### 3-3-3. セキュリティ

```yaml
security:
  authentication:
    method: "<OIDC | SAML | API Key>"
    mfa_required: true
  authorization:
    model: "<RBAC | ABAC>"
    roles:
      - role: "<ロール名>"
        permissions: ["<権限>"]
  data_protection:
    encryption_at_rest: "<AES-256>"
    encryption_in_transit: "<TLS 1.3>"
    key_management: "<KMS方針>"
  pii_handling:
    classification: "<機密区分>"
    minimization: "<最小化方針>"
    masking_in_logs: true
    retention_policy: "<保持期間>"
    deletion_policy: "<削除方針>"
  llm_specific:
    prompt_injection_defense: "<対策>"
    output_sanitization: "<出力検証>"
    pii_in_prompts: "<禁止事項>"
    model_data_usage: "<学習データ利用拒否>"
  audit_logging:
    events_tracked: ["<イベント>"]
    retention: "<期間>"
    immutability: true
```

### 3-3-4. コスト

```yaml
cost:
  budget:
    monthly_cap: "<円/月>"
    yearly_target: "<円/年>"
  llm_breakdown:
    - agent: "AGENT-01"
      monthly_estimate: "<円>"
  infrastructure:
    compute: "<円>"
    storage: "<円>"
    network: "<円>"
  cost_controls:
    - "<コスト超過時の自動制御>"
  cost_alert_thresholds:
    - threshold: "80%"
      action: "<アクション>"
```

### 3-3-5. 監査・コンプライアンス

```yaml
compliance:
  applicable_regulations:
    - "<規制名（GDPR/個人情報保護法/etc.）>"
  audit_requirements:
    - requirement: "<要件>"
      evidence: "<エビデンス>"
      frequency: "<頻度>"
  explainability:
    required: true
    method: "<どう説明性を担保するか>"
  data_residency: "<データ保管国>"
  third_party_assessments:
    - "<必要な第三者評価>"
```

### 3-3-6. 多言語・地域対応

```yaml
i18n_l10n:
  supported_languages: ["<言語>"]
  timezones: ["<TZ>"]
  date_formats: "<フォーマット>"
  currency: "<通貨>"
  number_formats: "<フォーマット>"
```

---

## 📊 Phase 3 統合サマリ（AI で生成 → その場で確認）

### 仕様書ドラフト構成

```yaml
specification_document:
  total_usecases: <数>
  total_agents: <数>
  total_schemas: <数>
  estimated_implementation_effort:
    person_months: <数>
    breakdown:
      backend: "<人月>"
      frontend: "<人月>"
      ai_engineering: "<人月>"
      qa: "<人月>"
  technical_risks:
    - risk: "<技術的リスク>"
      severity: "<high | medium | low>"
      mitigation: "<緩和策>"
  open_decisions:
    - decision: "<未決定事項>"
      options: ["<選択肢>"]
      decision_deadline: "YYYY-MM-DD"
```

### システム全体図（Mermaid）

```mermaid
flowchart TB
    subgraph Users
        U1[エンドユーザー]
        U2[管理者]
    end
    subgraph Frontend
        FE[Web App]
    end
    subgraph Backend
        API[API Gateway]
        ORC[Orchestrator]
    end
    subgraph AI
        A1[Agent-01]
        A2[Agent-02]
    end
    subgraph Data
        DB[(Database)]
        VS[(Vector Store)]
    end
    U1 --> FE
    FE --> API
    API --> ORC
    ORC --> A1
    ORC --> A2
    A1 --> DB
    A2 --> VS
```

---

## ❓ 未解決事項・追加検討課題

```yaml
open_technical_questions:
  - question: "<技術的な未解決事項>"
    blocker_for: "<どのユースケースの実装ブロッカーか>"
    options_to_evaluate:
      - "<選択肢>"
    decision_owner: "<判断責任者>"
    decision_deadline: "YYYY-MM-DD"

assumptions_to_validate_in_poc:
  - assumption: "<PoCで検証すべき仮説>"
    success_criteria: "<検証成功条件>"
```

---

## ✅ Phase 3 完了チェック

- [ ] 主要ユースケースが3〜5本に絞られている
- [ ] 各ユースケースに `acceptance_criteria` が記述されている
- [ ] 全データスキーマが Schema-first で定義されている
- [ ] 業務ルールが明文化され、根拠と所有者が紐づいている
- [ ] 全AIエージェントに `system_prompt_draft` がある
- [ ] 各エージェントの LLM選定理由が記録されている
- [ ] Human-in-the-loop の境界条件が明確になっている
- [ ] エージェント間オーケストレーションが図示されている
- [ ] 観測性（ログ/メトリクス/トレース/アラート）が設計されている
- [ ] 性能・可用性・セキュリティ・コスト・コンプラ要件が埋まっている
- [ ] LLM特有のセキュリティ対策（プロンプトインジェクション等）が考慮されている
- [ ] PoC で検証すべき仮説が言語化されている

---

## 🔗 関連ドキュメント

- 前フェーズ：[02-shift-template.md](./02-shift-template.md)
- 次フェーズ：[04-forecast-template.md](./04-forecast-template.md)
- 質問リスト：[00-ask-requirements.md](./00-ask-requirements.md)
