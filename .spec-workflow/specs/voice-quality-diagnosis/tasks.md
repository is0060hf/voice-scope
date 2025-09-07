# Voice Quality Diagnosis – Tasks

## 1. UI / 解析基盤
- [ ] 1.1 Recorder 実装（48kHz/mono/WebM、5秒〜5分、ピークノーマライズ）
- [ ] 1.2 SpectrumAnalyzer 実装（Canvas描画/AudioWorklet、fps 最小/目標 30）
- [ ] 1.3 ResultCard 実装（評価文/スコア/再挑戦導線）

## 2. Edge Functions
- [ ] 2.1 `/api/diagnose` レート制限（user:6/min・60/h, ip:3/min・30/h, burst 2x, Retry-After=60s）
- [ ] 2.2 検証/特徴抽出（MIME/長さ/サイズ/SR、基本スペクトラム/ピッチ）

## 3. API Routes
- [ ] 3.1 `/api/evaluate`（Anthropic, max_tokens=800, timeout=15s, retries=2, セーフティ）
- [ ] 3.2 Neon 保存（Drizzle）
- [ ] 3.3 KV ランキング更新

## 4. ランキング/履歴
- [ ] 4.1 ランキング（UTC期間/Top100/cursor/タイブレーク）
- [ ] 4.2 履歴（保持1年、共有TTL=7日）

## 5. 季節イベント
- [ ] 5.1 フラグ/テンプレ管理と切替（ja-JP、A/B=50/50、cron）

## 6. 品質/運用
- [ ] 6.1 診断完了 p95 < 4s / 監視メトリクス実装
- [ ] 6.2 Sentry 導入 / エラー経路テスト
- [ ] 6.3 E2E テスト（録音→診断→ランキング→表示）
- [ ] 6.4 フォールバック/バックオフの検証
