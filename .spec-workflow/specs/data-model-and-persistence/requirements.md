# Data Model and Persistence – Requirements

## 決定事項（共通方針）
- DB は Neon（PostgreSQL）、オブジェクトは Vercel Blob、ランキングは KV を使用。
- ドキュメント化された Drizzle スキーマとマイグレーションを必須化。
- PII/音声関連の保持期間と削除APIを明示（法令・要件準拠）。

## 要確認（残件）
- なし

### 確定値（ベストプラクティス採用）
- 保持: 診断/スコア=1年、監査=2年、台詞=公開中のみ無期限（草稿は90日）
- 削除: 物理削除（即時）。復元不可。Blob/KV も連動削除
- パーティション: `diagnoses`/`scores` は月次パーティション、主要索引は作成日時/カテゴリ複合

## 目的
- Neon/Blob/KV の責務分担と保持/削除ポリシーを明確化。

## スコープ
- Drizzle スキーマ、保持期間、インデックス戦略、削除API。

## 受入基準（G/W/T）
- G/W/T(1):
  - Given: マイグレーションを適用
  - When: 主要テーブルの CRUD/索引が実行
  - Then: 期待する性能/整合性が得られる
- G/W/T(2):
  - Given: 保持期限を超過したデータ
  - When: クリーンアップを実行
  - Then: 方針どおりに削除/匿名化が行われる
- G/W/T(3):
  - Given: 削除APIにユーザーがリクエスト
  - When: 検証を通過
  - Then: 規定時間内にデータが削除され、監査ログに記録される

## 詳細要件
- スキーマ（案）
  - `users(id, provider, providerId, displayName, imageUrl, createdAt)`
  - `diagnoses(id, userId, diagnosisType, phrase, metrics(jsonb), llmEvaluation, score, voiceVector(vector512), createdAt)`
  - `scores(id, userId, category, score, createdAt)`
  - `phrases(id, category, text, locale, activeFrom, activeTo, status, updatedBy, updatedAt)`
  - `approvals(id, specName, document, status, actor, updatedAt)`
  - 監査: `*_audits(entityId, diff(jsonb), actor, at)`
- 制約/整合性
  - PK/UK/FK を定義（`diagnoses.userId -> users.id` 等）
  - NOT NULL/長さ/範囲制約、`status in (draft,published)`、`activeFrom<=activeTo`
- インデックス/パーティション
  - 時系列: `diagnoses(createdAt)`, `scores(createdAt)`
  - 検索: `scores(category, score desc)`, `phrases(category, status)`
  - 期間パーティション: 月単位
- 保持/削除
  - 診断/スコア: 1 年保持、監査: 2 年
  - 削除APIでユーザー自身のデータを物理削除（即時）。Blob/KV も連動削除、復元不可
- マイグレーション/初期データ
  - `drizzle-kit` でバージョン管理。初期カテゴリ/台詞を Seed
- API（抜粋）
  - DELETE `/api/user-data`（認証必須）: 自データ削除要求。200 OK（即時実行）/202（非同期開始）→完了通知
  - GET `/api/phrases`/`/api/rankings` は適切な索引で p95 < 200ms を目標
- エラー/可用性
  - 409（重複/競合）, 422（不正データ）, 429（クォータ超過）
- バックアップ/復旧
  - Neon/Blob の日次スナップショット、RPO=24h / RTO=4h
- メトリクス
  - `db_query_ms`, `db_error_rate`, `cleanup_processed_rows`, `blob_delete_failures`
