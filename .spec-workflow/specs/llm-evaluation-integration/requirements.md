# LLM Evaluation Integration – Requirements

## 決定事項（共通方針）
- モデルは Claude 4.1 Opus 固定。呼び出しはサーバーサイドのみ（Edge/API Routes 経由）。
- 認証は `ANTHROPIC_API_KEY` を使用（クライアントへ露出禁止）。
- プロンプト定義は `lib/llm/prompts.ts` に集約し、出力スキーマを厳密に定義する。

## 要確認（残件）
- なし

### 確定値（ベストプラクティス採用）
- 実行パラメータ: `max_tokens=800`, `timeout=15s`, `max_retries=2`
- コスト上限: 1 実行 ≤ $0.03 / 日次 ≤ $10。超過時は簡易テンプレへフォールバック
- セーフティ/トーン: 個人特定禁止・露骨/差別/政治的文脈の排除。中立〜ポジティブなフィードバックで統一

## 目的
- Claude 4.1 Opus による診断文生成を安定・安全に提供する統合基盤を整備する。

## スコープ
- サーバーサイド統合、プロンプト設計、入出力スキーマ、レート/リトライ、監査ログ。

## 非スコープ
- クライアントからの直接呼び出し（禁止）。

## 機能要件
- `/api/evaluate`：特徴量を受け、Claude 4.1 Opus に評価依頼、結果を保存しランキング更新。

## 非機能要件（案→要確認）
- p95 レイテンシ: 3 秒以内
- 可用性: 99.9%（月間）
- エラー率: ≤ 1%

## 詳細要件
- API 契約（Server Runtime）
  - Method/Path: `POST /api/evaluate`
  - Request `application/json`:
    - `features`: { `spectralCentroid`: number[], `rms`: number[], `pitch`: number[] など最小セット }（要最終定義）
    - `phrase`: string（出題セリフ）
    - `category`: string（例: tsundere|imouto|onesan）
    - `durationSec`: number（5..300）, `sampleRate`: 48000, `channels`: 1
    - `userId`?: string（認証時）
  - Response `application/json`:
    - 200: { `evaluationText`: string, `score`: number, `tags`: string[], `version`: string }
    - 202: 非同期発行時（要件次第）
- 検証
  - JSON スキーマ検証（必須/型/範囲/配列長）
  - `phrase` が管理台詞に存在することを検証（存在しなければ 400）
  - `durationSec` は 5..300、`sampleRate` は 48000、`channels` は 1
- レート/リトライ
  - 429 を返す条件（分/時間あたり上限）と `Retry-After` の算出
  - LLM一時失敗は指数バックオフ（案: 0.5s, 1s）で最大 2 回
- エラー/ステータス
  - 400 不正入力（スキーマ/値範囲/整合性）
  - 401/403 認証・認可
  - 422 スキーマは正だが評価不能
  - 429 レート上限
  - 502/503/504 プロバイダ/ネットワークの一時障害
- ガードレール/セーフティ
  - NGワード/カテゴリのフィルタ、個人特定情報の抑止
  - 出力の最大長/表現トーンの制御、バージョン識別子の付加
- ログ/メトリクス
  - 指標: LLM 応答時間、トークン消費、成功率、再試行率、コスト
  - 監査: 入出力のハッシュ化とメタのみ保存（本文の長期保存は避ける）
- 運用
  - フィーチャーフラグでプロンプト/モデルの切替（将来）
  - フォールバック（テンプレ/簡易採点）モードの切替

## 受入基準
- 正常/異常系のテストが通り、要件どおりの診断文とスコアが生成される。

## 受入基準（G/W/T）
- G/W/T(1):
  - Given: 正常な特徴量を入力
  - When: `/api/evaluate` を実行
  - Then: スキーマ準拠の評価文とスコアを返し、DB 保存と KV 更新が行われる
- G/W/T(2):
  - Given: LLM 側の一時エラー
  - When: `/api/evaluate` を実行
  - Then: バックオフ付きで所定回数リトライし、最終的に 5xx/適切なメッセージを返す
- G/W/T(3):
  - Given: トークン/コスト上限に達した
  - When: `/api/evaluate` を実行
  - Then: フォールバック（省略応答/再試行案内）か 429/402 相当の応答を返す（要件に従う）
