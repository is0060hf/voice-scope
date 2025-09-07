# Data Model and Persistence – Design

## スキーマ
- diagnoses, scores, phrases, approvals, *_audits（Drizzle 定義）

## ポリシー（確定）
- 保持: 診断/スコア=1年、監査=2年、台詞=公開中のみ無期限（草稿は90日）
- 削除: 物理削除（即時）。Blob/KV も連動削除、復元不可

## 性能
- インデックス: 作成日時/カテゴリ複合、スコア降順
- パーティション: `diagnoses`/`scores` を月次パーティション

## API/運用
- DELETE `/api/user-data`（200/202）
- バックアップ: 日次スナップショット（RPO=24h/RTO=4h）
