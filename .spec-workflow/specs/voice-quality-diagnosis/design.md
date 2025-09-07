# Voice Quality Diagnosis – Design

## アーキテクチャ
- フロント: Next.js(App), React, Web Audio API, Canvas。
- Edge: `/api/diagnose`（レート制限・軽量特徴抽出）。
- API: `/api/evaluate`（Claude 4.1 Opus 呼出・Neon 保存・KV ランキング）。
- ストレージ: Blob（音声/画像）; KV（ランキング）; Neon（診断結果）。

## 録音/送信（確定）
- 仕様: 48 kHz / mono / WebM(5秒〜5分) / 送信前ピークノーマライズ
- 目標: 診断完了（送信→表示）p95 < 4s

## コンポーネント/ルート
- UI: `Recorder`, `SpectrumAnalyzer`, `PhraseDisplay`, `ResultCard`。
- ページ: `app/diagnose/`, `app/(auth)/dashboard/`, `app/(auth)/history/`。
- API: `app/api/diagnose/route.ts`, `app/api/evaluate/route.ts`, `app/api/rankings/route.ts`。

## データモデル（Drizzle/Neon）
- `diagnoses(id, userId, diagnosisType, phrase, metrics(jsonb), llmEvaluation, score, voiceVector(vector), createdAt)`。

## LLM / プロンプト
- モデル: Claude 4.1 Opus。
- 認証: `ANTHROPIC_API_KEY`。
- プロンプト: `lib/llm/prompts.ts` に集約（テンプレと変数埋め）。

## エラーハンドリング
- レート超過: 429 とリトライ案内。
- 形式/長さ不正: Edge で 400/413/415。
- LLM 失敗: バックオフリトライ、フェイルオーバー（将来）。
- 監視: Sentry; ログ: Vercel。

## セキュリティ
- 外部APIはサーバーサイドのみ。クライアント直フェッチ禁止。
- Secrets は Vercel 管理、`.env.local` はローカルのみ。

## テスト戦略
- 単体: 音声解析 utils、LLM プロンプト生成。
- 統合: `/api/diagnose`→`/api/evaluate` フロー。
- E2E: 録音→診断→ランキング更新→表示。
