# Edge Diagnose and Rate Limit – Design

## エンドポイント
- `POST /api/diagnose`（Edge Runtime）

## フロー
1) formData(audio) 受領（MIME/長さ/サイズ検証）
2) レート制限判定（user: 6/min・60/h, ip: 3/min・30/h, burst 2x）
3) 軽量特徴抽出（FFT/基本指標）
4) メイン API `/api/evaluate` へ JSON で転送

## 制約（確定）
- ペイロード上限: 10 MB
- タイムアウト: 10 s
- Retry-After: 60 s（429 時）

## レート制限実装
- KV キー: `rl:u:{userId}:{bucket}` / 未認証は `rl:ip:{ip}:{bucket}`
- バケット: `m1`（1分窓）, `h1`（1時間窓）
- ルール: ユーザー: 6/m・60/h、IP: 3/m・30/h、burst=2x（token bucket）

## 検証ロジック（擬似コード）
```
if (!audio || mime !== 'audio/webm') return 415
if (size > 10MB) return 413
if (duration < 5s || duration > 300s) return 400
if (sampleRate !== 48000 || channels !== 1) // 再サンプル or 400（要件に応じて）
```

## レスポンス本文テンプレ
- 400: `{ code: 'INVALID_AUDIO', message: '5秒〜5分・WebM/Opus・48kHz/mono で送信してください' }`
- 413: `{ code: 'PAYLOAD_TOO_LARGE', message: '音声サイズ上限(10MB)を超過しています' }`
- 415: `{ code: 'UNSUPPORTED_MEDIA', message: 'audio/webm 以外は受理できません' }`
- 429: `{ code: 'RATE_LIMITED', message: '短時間に多数のリクエストが行われたため一時的に制限しています。60 秒後に再試行してください。' }`

## メトリクス
- `edge_accept_ms`, `edge_transfer_ms`, `edge_429_rate`, `edge_400_rate`, `edge_413_rate`, `edge_415_rate`
