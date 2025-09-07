# Technical Steering

## 1. システムアーキテクチャ概要

```
┌────────────────────────────────────────────────────────────┐
│                     ユーザーインターフェース                  │
├────────────────────────────────────────────────────────────┤
│  Webブラウザ (PWA対応) / OBS Browser Source / Mobile       │
└───────────────────────────┬────────────────────────────────┘
                            │
┌────────────────────────────┴────────────────────────────────┐
│                    フロントエンド (Next.js)                  │
├─────────────────────────────────────────────────────────────┤
│  - React Components (診断UI)                                │
│  - Web Audio API (録音・リアルタイム解析)                    │
│  - Canvas/WebGL (スペクトラム可視化)                        │
│  - Client-side Audio Analysis                              │
└───────────────────────────┬────────────────────────────────┘
                            │
┌────────────────────────────┴────────────────────────────────┐
│                 Edge Functions (Vercel Edge)                │
├─────────────────────────────────────────────────────────────┤
│  - 認証・レート制限                                         │
│  - 音声特徴量抽出                                          │
│  - キャッシュ制御                                          │
└───────────────────────────┬────────────────────────────────┘
                            │
┌────────────────────────────┴────────────────────────────────┐
│              API Routes (Next.js Server)                    │
├─────────────────────────────────────────────────────────────┤
│  - 診断処理 (/api/diagnose)                                │
│  - LLM統合 (/api/evaluate)                                 │
│  - ランキング処理 (/api/rankings)                          │
│  - 画像生成 (/api/generate-image)                          │
└───────────┬──────────────┬─────────────┬──────────────────┘
            │              │             │
┌───────────┴───┐ ┌───────┴──────┐ ┌───┴──────────────────┐
│   Neon DB     │ │  Vercel KV   │ │   Vercel Blob        │
│  (PostgreSQL) │ │   (Redis)    │ │  (File Storage)      │
└───────────────┘ └──────────────┘ └──────────────────────┘
```

- 原則: LLM/外部APIは必ずサーバーサイド（Edge/API Routes）経由で呼び出す。クライアントから直接フェッチしない。

## 2. 技術スタック詳細

### 2.1 フロントエンド技術

| カテゴリ | 技術 | バージョン | 用途 |
|---------|------|-----------|------|
| **フレームワーク** | Next.js | 14.2+ | App Router使用 |
| **UI** | React | 18.3+ | コンポーネント |
| **言語** | TypeScript | 5.4+ | 型安全性 |
| **スタイリング** | Tailwind CSS | 3.4+ | ユーティリティCSS |
| **状態管理** | Zustand | 4.5+ | グローバル状態 |
| **音声処理** | Web Audio API | Native | 録音・解析 |
| **可視化** | Canvas API | Native | スペクトラム描画 |
| **3D** | Three.js | r162+ | 高度な可視化 |
| **アニメーション** | Framer Motion | 11+ | UI演出 |

### 2.2 音声処理ライブラリ

```typescript
// package.json 抜粋（クライアント/ユーティリティ側で使用）
{
  "dependencies": {
    "meyda": "^5.6.0",        // 音響特徴抽出
    "pitchfinder": "^2.3.0",  // ピッチ検出
    "fft.js": "^4.0.4",       // 高速フーリエ変換
    "dsp.js": "^1.0.0",       // デジタル信号処理
    "wavesurfer.js": "^7.7.0" // 波形表示（オプション）
  }
}
```

### 2.3 バックエンド・インフラ

| サービス | 用途 | 特徴 |
|---------|------|------|
| **Vercel** | ホスティング・デプロイ | 自動スケール、グローバルCDN |
| **Vercel Edge Functions** | エッジコンピューティング | 低遅延処理 |
| **Neon** | メインデータベース | サーバーレスPostgreSQL |
| **Vercel KV** | キャッシュ・ランキング | Redis互換、エッジ対応 |
| **Vercel Blob** | ファイルストレージ | 音声・画像保存 |
| **Vercel Cron** | 定期処理 | データクリーンアップ |

### 2.4 外部API・サービス（LLMはClaude 4.1 Opusに統一）

| サービス | 用途 | 備考 |
|---------|------|------|
| **Anthropic API** | LLM診断文生成 | Claude 4.1 Opus |
| **Anthropic SDK / Vercel AI SDK (Anthropic)** | LLM統合 | ストリーミング対応 |
| **NextAuth.js** | 認証 | OAuth 2.0 |
| **Sentry** | エラー監視 | Vercel統合 |
| **Vercel Analytics** | 分析 | Web Vitals |

## 3. データフロー設計

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant E as Edge Function
    participant A as API Route
    participant L as LLM (Claude 4.1 Opus)
    participant D as Database
    participant K as KV Store

    U->>F: 診断開始
    F->>F: マイク録音開始
    F->>F: リアルタイムスペクトラム表示
    U->>F: 録音停止
    F->>F: 基本特徴抽出
    F->>E: 音声データ送信
    E->>E: レート制限チェック
    E->>E: 詳細特徴抽出
    E->>A: 特徴量送信
    A->>L: 診断文生成要求
    L->>A: 診断結果
    A->>D: 結果保存
    A->>K: ランキング更新
    A->>F: 診断結果返却
    F->>U: 結果表示
```

## 4. 主要実装ファイル（抜粋）

### 4.1 音声解析エンジン（クライアントユーティリティ）

```typescript
// lib/audio/analyzer.ts（概念例）
import * as Meyda from 'meyda';
import { YIN } from 'pitchfinder';

export interface VoiceMetrics {
  fundamental: number | null;
  spectral: Record<string, number | number[]>;
  spectrum: Float32Array;
  quality: number;
}

interface MeydaAnalyzer {
  start(): void;
  stop(): void;
  get(features: string | string[]): Record<string, number | number[]>;
}

export class AudioAnalyzer {
  private audioContext: AudioContext;
  private analyser: AnalyserNode;
  private meydaAnalyzer: MeydaAnalyzer | null;

  constructor() {
    this.audioContext = new AudioContext();
    this.analyser = this.audioContext.createAnalyser();
    this.analyser.fftSize = 2048;
    this.meydaAnalyzer = null;
  }

  async analyze(audioBuffer: AudioBuffer): Promise<VoiceMetrics> {
    const features = await this.extractFeatures(audioBuffer);
    const pitch = this.detectPitch(audioBuffer);
    const spectrum = this.getSpectrum(audioBuffer);

    return {
      fundamental: pitch,
      spectral: features,
      spectrum,
      quality: this.calculateQuality(audioBuffer)
    };
  }

  private async extractFeatures(buffer: AudioBuffer): Promise<Record<string, number | number[]>> {
    // 実装例: Meyda で特徴抽出
    return {};
  }
  private detectPitch(buffer: AudioBuffer): number | null { return null; }
  private getSpectrum(buffer: AudioBuffer): Float32Array { return new Float32Array(); }
  private calculateQuality(buffer: AudioBuffer): number { return 0; }
}
```

### 4.2 Edge Function（診断入口）

```typescript
// app/api/diagnose/route.ts (Edge Runtime)
import { NextRequest } from 'next/server';

export const runtime = 'edge';

export async function POST(request: NextRequest) {
  const rateLimitOk = await checkRateLimit(request);
  if (!rateLimitOk) {
    return new Response('Rate limit exceeded', { status: 429 });
  }

  const formData = await request.formData();
  const audioFile = formData.get('audio') as File;

  const features = await extractBasicFeatures(audioFile);

  return fetch(`${process.env.NEXT_PUBLIC_URL}/api/evaluate`, {
    method: 'POST',
    body: JSON.stringify({ features }),
  });
}
```

### 4.3 データベース接続（Neon + Drizzle）

```typescript
// lib/db/client.ts
import { neon } from '@neondatabase/serverless';
import { drizzle } from 'drizzle-orm/neon-http';
import * as schema from './schema';

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });

// lib/db/schema.ts
import { pgTable, uuid, text, integer, timestamp, jsonb, vector } from 'drizzle-orm/pg-core';

export const diagnoses = pgTable('diagnoses', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull(),
  diagnosisType: text('diagnosis_type').notNull(),
  phrase: text('phrase').notNull(),
  metrics: jsonb('metrics').notNull(),
  llmEvaluation: text('llm_evaluation'),
  score: integer('score').notNull(),
  voiceVector: vector('voice_vector', { dimensions: 512 }),
  createdAt: timestamp('created_at').defaultNow()
});
```

## 5. デプロイ設定

```json
// vercel.json
{
  "functions": {
    "app/api/evaluate/route.ts": {
      "maxDuration": 30
    },
    "app/api/generate-image/route.ts": {
      "maxDuration": 10
    }
  },
  "crons": [
    {
      "path": "/api/cron/cleanup",
      "schedule": "0 2 * * *"
    }
  ]
}
```

## 6. 環境変数

```bash
# .env.local
DATABASE_URL=            # Neon PostgreSQL
KV_URL=                 # Vercel KV
BLOB_READ_WRITE_TOKEN=  # Vercel Blob
ANTHROPIC_API_KEY=      # Anthropic (Claude 4.1 Opus)
NEXTAUTH_SECRET=        # 認証
NEXTAUTH_URL=           # アプリURL
TWITTER_CLIENT_ID=      # Twitter OAuth
TWITTER_CLIENT_SECRET=
```

## 7. パフォーマンス最適化

| 最適化項目 | 実装方法 |
|-----------|---------|
| **音声処理** | Web Audio APIのAudioWorklet使用 |
| **レンダリング** | React Server Components活用 |
| **データフェッチ** | Suspense + Streaming |
| **画像最適化** | Next.js Image Optimization |
| **バンドルサイズ** | Dynamic Import使用 |
| **キャッシュ** | Vercel Edge Cache + KV |

## 8. 非機能・運用（抜粋）
- 認証・認可は NextAuth.js。機密情報/外部APIはサーバーサイドのみで利用。
- 監視: Sentry（エラー）、Vercel Analytics（Web Vitals）。
- レート制限は Edge で実施。ランクは KV でリアルタイム更新。
- セキュリティ: 環境変数とSecret管理、公開エンドポイントの最小化。

## 9. まとめ
- TS/Next.js を中核に、Edge/Serverless を活用した低遅延アーキテクチャ。
- LLM（Claude 4.1 Opus）はサーバーサイド経由で統合し、クライアントは音声処理と可視化に集中。
- Neon/KV/Blob によるデータ永続化/キャッシュ/ストレージの役割分担でスケールとコスト最適化を両立。
