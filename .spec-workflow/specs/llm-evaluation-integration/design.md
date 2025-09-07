# LLM Evaluation Integration – Design

## エンドポイント
- `POST /api/evaluate`（Server Runtime）

## 仕様
- 入力: `{ features: FeatureVector }`
- 出力: `{ evaluation: string, score: number }`
- プロンプト: `lib/llm/prompts.ts` にテンプレート化
- モデル: Claude 4.1 Opus（Anthropic API / Vercel AI SDK）
- 実行パラメータ（確定）: `max_tokens=800`, `timeout=15s`, `max_retries=2`
- コスト上限（運用）: 1 実行 ≤ $0.03 / 日次 ≤ $10（超過時フォールバック）
- セーフティ: 個人特定/露骨/差別/政治的文脈の排除、ポジティブトーン

## 入出力スキーマ（例）
- Request
```
{
  "features": {
    "spectralCentroid": number[],
    "rms": number[],
    "pitch": number[]
  },
  "phrase": string,
  "category": "tsundere" | "imouto" | "onesan",
  "durationSec": number,  // 5..300
  "sampleRate": 48000,
  "channels": 1,
  "userId": string | null
}
```
- Response
```
{
  "evaluationText": string,
  "score": number,      // 0..100
  "tags": string[],
  "version": "v1"
}
```

## プロンプト構造（概要）
- system: 役割/禁止事項（NG表現、個人特定禁止、ポジティブトーン）
- user: 特徴量サマリ + 台詞 + カテゴリ + 出力フォーマット指示

## バックオフ擬似コード
```
for (i in [0,1]) {
  try { return callLLM() }
  catch (e) { await sleep([500,1000][i]) }
}
throw 503
```

## フォールバック
- コスト/失敗時はテンプレ応答（要明示）。イベント記録と再試行導線を表示

## 監査最小化
- 入出力本文は保存しない。ハッシュ化（sha256）と長さ/時刻/コストのみ保存
