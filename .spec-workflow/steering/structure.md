# Project Structure Steering

## リポジトリ構造の原則
- 責務の分離 / 明確なモジュール境界 / 依存の一方向性
- App Router を中核に、`app/` にルーティングとサーバー機能を集約
- クライアント固有処理は `components/`・`hooks/`・`lib/audio/` に集約

## ディレクトリ構成（最終案）
```text
voice-scope/
├── app/                        # Next.js App Router
│   ├── (auth)/                # 認証が必要なルート
│   │   ├── dashboard/
│   │   └── history/
│   ├── api/                   # API Routes
│   │   ├── diagnose/
│   │   ├── evaluate/
│   │   ├── rankings/
│   │   └── auth/
│   ├── diagnose/              # 診断ページ
│   └── layout.tsx
│
├── components/                 # Reactコンポーネント
│   ├── audio/
│   │   ├── Recorder.tsx
│   │   ├── SpectrumAnalyzer.tsx
│   │   └── WaveformDisplay.tsx
│   ├── diagnosis/
│   │   ├── CategorySelector.tsx
│   │   ├── PhraseDisplay.tsx
│   │   └── ResultCard.tsx
│   └── ui/                    # 共通UIコンポーネント
│
├── lib/                        # ライブラリ・ユーティリティ
│   ├── audio/
│   │   ├── analyzer.ts        # 音声解析ロジック
│   │   ├── features.ts        # 特徴抽出
│   │   └── recorder.ts        # 録音制御
│   ├── db/
│   │   ├── schema.ts          # Drizzle ORM スキーマ
│   │   └── queries.ts
│   └── llm/
│       └── prompts.ts         # LLMプロンプト（Claude 4.1 Opus 前提）
│
├── hooks/                      # カスタムフック
│   ├── useAudioRecorder.ts
│   ├── useSpectrumAnalyzer.ts
│   └── useDiagnosis.ts
│
└── public/                     # 静的ファイル
    └── sounds/                 # 効果音
```

## モジュール境界 / 参照規則
- `app/api/*` はサーバーサイドのみ。LLM（Claude 4.1 Opus/Anthropic）はここから呼び出す。
- クライアントは `/api/*` 経由でのみデータ取得（直接外部APIを呼ばない）。
- `lib/db/*` はサーバーサイドでのみ利用（クライアントに漏れない）。

## 命名規則 / コーディング規約
- TypeScript を標準とし、`any`/`unknown` の利用禁止（明確な型定義）。
- UI コンポーネントは受け渡し props を最小化し、アクセシビリティ（WCAG2.2）準拠。

## Git 運用 / ブランチ戦略（指針）
- `main` 安定、`feature/*` で機能開発、PR によるレビュー必須。
- CIで Lint/TypeCheck/Build を実行、失敗時はマージ不可。

## ドキュメント配置と更新
- 仕様・設計・タスクは `.spec-workflow/` に集約。
- Steering（`product.md` / `tech.md` / `structure.md`）は本方針の唯一の参照源。

## ビルド成果物 / 生成物
- `vercel.json` による関数制限・Cron の管理。
- 機密は `.env.local` / Vercel Project Secrets で管理（リポジトリに含めない）。
