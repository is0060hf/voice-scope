# Ranking and Gamification – Design

## データ
- KV: `leaderboard:{period}:{category}`（sorted set 風: score:float -> member:userId、cursor 用メタ: `cursor:{period}:{category}`）
- Neon: `scores(id, userId, category, score, createdAt)` / 監査 `score_audits`

## アルゴリズム
- スコア正規化: `norm = base * lenFactor * volFactor * diffFactor`
- 不正検知: 短時間の多投/同一音声ハッシュの重複は無効化
- 期間: UTC。デイリー 00:00:00 UTC、ウィークリー 月曜 00:00:00 UTC
- タイブレーク: 先に到達した方優先→同時なら `id` 昇順

## Cursor 仕様
- リクエスト: `GET /api/rankings?...&cursor=opaque`、レスポンス: `{ items: Score[], nextCursor?: string }`
- nextCursor は KV メタに保存（ユーザー/期間/カテゴリでスコープ）

## 擬似コード（不正検知）
```
if (recentSubmissions(userId, 60s) > 3) reject()
if (hash(audioBlob) in recentHashes(24h)) reject()
```

## 運用
- 切替ジョブ: cron で期間開始時に KV セットをローテーション
- バックフィル/再計算: 管理 API で実行

## API
- GET `/api/rankings?period=...&category=...&limit(<=100)&cursor`
- POST `/api/rankings/recompute`（管理）

## UI
- ランキングカード、称号/バッジ表示（Top 100 ページング対応）
