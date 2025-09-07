# Edge Diagnose and Rate Limit – Requirements

## 決定事項（共通方針）
- LLM は Claude 4.1 Opus（Anthropic）。クライアントからの直接呼び出しは禁止。すべてサーバーサイド経由。
- 音声入力の前提: 48 kHz / モノラル1ch / WebM(Opus) で 5 秒〜5 分のクリップを受理。範囲外は 400 を返す。
- クライアント側で送信前にピークノーマライズを実施。Edge 側では形式・長さ・MIME の検証を行う。

## 要確認（残件）
- なし

### 確定値（ベストプラクティス採用）
- レート制限: ユーザー 6 req/分・60 req/時、IP 3 req/分・30 req/時（Burst: 2x）
- 最大ペイロード/タイムアウト: 10 MB / 10 s
- Retry-After/文言: 60 s / 「短時間に多数のリクエストが行われたため一時的に制限しています。60 秒後に再試行してください。」

## 目的
- Edge 上でレート制限と軽量特徴抽出を行い、低遅延・安全な診断パイプラインを提供する。

## スコープ
- レート制限（IP/ユーザー/時間枠）、基本特徴抽出、エラー応答（429）。

## 機能要件
- POST `/api/diagnose`：FormData(audio) 受信、検証、RateLimit、特徴抽出、API への転送。

## 非機能要件
- 低遅延、安定性、フォールバック（失敗時のリトライ/案内）。

## 詳細要件
- API 契約
  - Method/Path: `POST /api/diagnose`（Edge Runtime）
  - Request: `multipart/form-data` with field `audio`(File), optional meta: `category`, `deviceInfo`, `sampleRate`
  - Headers: `Content-Type: multipart/form-data`, `Content-Length`（検証対象）
  - Response: 202 Accepted（非同期転送完了時）/ 200 OK（同期処理）
- 検証
  - MIME: `audio/webm` のみ受理（要確認: 他形式の許容）
  - 長さ: 5 秒〜5 分（外は 400）
  - サンプルレート: 48 kHz（不一致は再サンプリング or 400、要確認）
  - サイズ: 上限（MB, 要確認）超過は 413
- レート制限
  - Key: `userId`（未認証は `ip`）/ Window: 秒/分（要確認）/ Burst: 要確認
  - 429 時に `Retry-After`（秒）を返却
- エラー/ステータス
  - 400 不正リクエスト（長さ/形式/MIME）
  - 401/403 認証・認可エラー（保護ルートの場合）
  - 413 Payload Too Large
  - 415 Unsupported Media Type
  - 429 Too Many Requests
  - 5xx 内部/依存障害
- ログ/メトリクス
  - 指標: 受理率、429 率、平均受理時間、平均転送時間、413/415 発生率
  - 監査: `userId/ip`, サイズ, 長さ, MIME, 判定結果（匿名化）
- 運用
  - フィーチャーフラグで検証厳格度・対応形式の切替
  - 依存 API ダウン時のフェイルファスト/キューイング（要確認）

## 受入基準
- 不正/過多リクエストが 429 で遮断され、正常系が API に到達し結果が返る。

## 受入基準（G/W/T）
- G/W/T(1):
  - Given: 仕様どおり（48kHz/mono/WebM、5秒〜5分）の音声クリップを送信
  - When: `/api/diagnose` に POST
  - Then: 200/202 で受理し、特徴量を抽出してメイン API へ転送する
- G/W/T(2):
  - Given: 5秒未満または5分超のクリップ、あるいは不正 MIME
  - When: `/api/diagnose` に POST
  - Then: 400 Bad Request と適切なエラー文言を返す
- G/W/T(3):
  - Given: レート制限を超過
  - When: `/api/diagnose` に POST
  - Then: 429 と `Retry-After` を返し、ボディで理由を明示する
