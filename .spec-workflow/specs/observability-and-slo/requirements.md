# Observability and SLO – Requirements

## 決定事項（共通方針）
- 監視は Sentry（エラー）/ Vercel Analytics（Web Vitals）。主要メトリクスを定義。
- しきい値/アラートは SLO に準拠。インシデント対応とポストモーテムを標準化。

## 要確認（残件）
- なし

### 確定値（ベストプラクティス採用）
- メトリクス: `diagnose_p95_ms`, `evaluate_p95_ms`, `edge_429_rate`, `api_5xx_rate`, `client_fps_avg`
- SLO: p95 レイテンシ（diagnose<1500ms / evaluate<3000ms）、`api_5xx_rate<1%`
- 通知: Slack（本番のみ）+ メール（重大時）。観測間隔 1 分、閾値 5 分連続超過で発報

## 目的
- 可観測性の確立とSLO定義により、品質と運用品質を維持する。

## スコープ
- Sentry, Analytics, 主要メトリクス、アラート基準、ポストモーテム。

## 受入基準（G/W/T）
- G/W/T(1):
  - Given: 本番稼働
  - When: エラーが発生
  - Then: Sentry に記録され、担当者へ通知される
- G/W/T(2):
  - Given: p95 レイテンシが SLO を超過
  - When: 監視が検出
  - Then: アラートが発報され、手順に沿って対応される
- G/W/T(3):
  - Given: 重大インシデントの収束
  - When: 事後
  - Then: ポストモーテムが作成・共有され、改善タスクが登録される

## 詳細要件
- メトリクス（確定値）
  - `diagnose_p95_ms` (< 1500), `evaluate_p95_ms` (< 3000), `ranking_update_p95_ms` (< 500)
  - `edge_429_rate` (< 2%), `llm_retry_rate` (< 5%), `api_5xx_rate` (< 1%)
  - `client_render_fps_avg` (>= 30), `audio_send_fail_rate` (< 2%)
- ログ/トレース
  - 相関ID（`x-correlation-id`）で Edge→API→DB を紐づけ
  - PII/本文はマスクし、必要最小のメタのみ保存
- アラート
  - 複合条件（5分間でしきい値超過継続）で通知、オンコールにエスカレーション
- ダッシュボード
  - 主要フロー別（診断/評価/ランキング）とユーザー体験（fps/失敗率）を可視化
- 保持
  - メトリクス 90日、ログ 30日
