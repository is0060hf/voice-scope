# Phrase Library and Events – Design

## ストレージ
- Neon: phrase テーブル（id, category, text, locale, activeFrom, activeTo, status, updatedBy, updatedAt）
- KV: 現在有効なイベントキー / A-B バケット配分

## フロー
- 管理UIまたはスクリプトで登録→公開フラグ→UIに反映
- 事前公開設定 + cron により期間で自動切替

## ロケール/実験（確定）
- ロケール: `ja-JP`（初期）。将来 `en-US` 追加
- A/B: 2 バケット（50/50）で開始

## API 入出力
- GET `/api/phrases?category&locale`
  - resp: `{ items: [{ id, text, category, activeFrom, activeTo }...] }`
- POST `/api/phrases`（認可）
  - body: `{ text, category, locale, activeFrom?, activeTo? }`
- PUT `/api/phrases/:id`（認可）

## 検証
- NG ワード辞書・最大長（例: 140）・期間整合性

## cron 例
- `0 0 * * *`（日次）で有効期間の自動切替

## 監査/ロールバック
- 変更差分を `phrase_audits` に保存。直近リビジョンにロールバック可能
