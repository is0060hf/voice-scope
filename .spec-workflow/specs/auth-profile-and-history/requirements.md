# Auth, Profile and History – Requirements

## 決定事項（共通方針）
- 認証は NextAuth.js。API はサーバーサイド経由のみ。個人情報は最小限収集。
- 履歴はユーザー単位にフィルタ可能、公開/非公開設定を保持。
- LLM/外部APIの呼び出し資格はサーバーで検証。

## 要確認（残件）
- なし

### 確定値（ベストプラクティス採用）
- OAuth: Twitter/X・Google の 2 種で開始
- プロフィール上限: displayName≤50, bio≤200, 画像≤5MB（JPEG/PNG/WebP）
- 履歴保持/共有: 履歴1年保持、共有リンク TTL=7日、非公開化で即失効

## 目的
- 認証・プロフィール・履歴閲覧により、個別の診断体験と可視化を提供。

## スコープ
- NextAuth 認証、プロフィール編集、履歴/共有設定。

## 受入基準（G/W/T）
- G/W/T(1):
  - Given: ログイン済みユーザー
  - When: 履歴画面を表示
  - Then: 自分の診断履歴が最新順で正しく表示される
- G/W/T(2):
  - Given: プロフィールを更新
  - When: 保存
  - Then: 直ちに UI と API 応答に反映される
- G/W/T(3):
  - Given: 履歴の公開設定を非公開に変更
  - When: 共有リンクにアクセス
  - Then: アクセス拒否される（適切なメッセージ）

## 詳細要件
- API 契約
  - GET `/api/profile` / PUT `/api/profile`（認証必須）
  - GET `/api/history?cursor=&limit=&category=&from=&to=`（認証必須）
  - POST `/api/history/share` 共有リンク作成（TTL/失効）
- バリデーション
  - `displayName`（1..50）, `bio`（0..200）, `imageUrl`（5MB 以下, MIME 検証）
  - 履歴取得: `limit`（1..100）, 期間整合性
- 表示/並び
  - 既定: 作成日時降順、ページングは cursor-based
- 公開/共有
  - 共有リンクはワンタイムトークン + 期限、非公開切替で即無効化
- セキュリティ
  - セッション固定化対策、CSRF 保護、ブラウザでの機密値保存禁止
- メトリクス/ログ
  - `profile_update_ms`, `history_query_ms`, 4xx/5xx 率, 共有リンク発行数
- エラー
  - 400（不正入力）, 401/403（認証/認可）, 404（存在しないユーザー）, 410（共有リンク失効）
