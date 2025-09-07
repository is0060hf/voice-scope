# Observability and SLO – Design

## 計測（確定）
- diagnose_p95_ms, evaluate_p95_ms, ranking_update_p95_ms
- edge_429_rate, llm_retry_rate, api_5xx_rate
- client_render_fps_avg, audio_send_fail_rate

## 監視
- Sentry, Vercel Analytics
- アラート: 1 分観測 / 5 分連続超過で発報、Slack/メール通知

## 保持
- メトリクス 90 日、ログ 30 日

## 手順
- インシデント対応/ポストモーテム（標準化）
