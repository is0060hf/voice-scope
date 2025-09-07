# Audio Capture and Visualization – Design

## 技術要素
- Web Audio API, MediaRecorder, AudioWorkletNode, Canvas 2D/OffscreenCanvas。

## 構成
- `Recorder`（録音制御）、`SpectrumAnalyzer`（周波数解析/描画）、`WaveformDisplay`。

## データフロー
- getUserMedia → MediaStream → AudioWorklet → AnalyserNode → Canvas 描画。
- クリップ切出し（最小 5 秒〜最大 5 分、48 kHz/mono/WebM）→ ピークノーマライズ → FormData(audio) → POST `/api/diagnose`（Edge）。

## 仕様（確定）
- サンプリング周波数: 48 kHz 固定
- チャンネル: モノラル 1ch
- フォーマット: WebM/Opus（送信）。Edge で必要に応じ変換
- クリップ長: 5 秒〜5 分
- 可視化 fps: 最小/目標 30 fps
- 前処理: 送信前にピークノーマライズ

## モジュール責務と I/F（詳細）
- `Recorder`（UI/制御）
  - 入力: `MediaStreamConstraints`（audio: true）
  - 出力: `Blob`（mime: `audio/webm;codecs=opus`）
  - イベント: `onStart()`, `onStop(blob)`, `onError(error)`
  - 設定: `audioBitsPerSecond?: 128000`, `timesliceMs?: 1000`
- `AudioWorkletProcessor`（名称: `vs-processor`）
  - Port メッセージ: `{ type: 'level', rms: number }`, `{ type: 'spectral', bins: Float32Array }`
  - バッファ: `128`/`256`/`512` サンプル（実測で選定）
- `SpectrumAnalyzer`
  - `AnalyserNode` 設定: `fftSize=2048`, `smoothingTimeConstant=0.8`, `minDecibels=-90`, `maxDecibels=-10`
  - 出力: `Uint8Array`/`Float32Array` を Canvas へ描画
- ノーマライズ
  - アルゴリズム: ピーク検出→ゲイン係数=1/peak→クリッピング防止のマージン=0.05

## 設定値（デフォルト）
- `FFT_SIZE=2048`, `SPECTRUM_BINS=FFT_SIZE/2`
- `FPS_TARGET=30`, `FPS_MIN=30`（背景時 10 まで低下）
- `MAX_DURATION_SEC=300`, `MIN_DURATION_SEC=5`

## 性能対策
- FFTサイズ/描画間隔のチューニング、OffscreenCanvas、requestAnimationFrame 協調。
- バックグラウンド時は描画頻度を低減。

## エラーと UI 表示
- 権限拒否: ダイアログで設定案内（システム/ブラウザ）
- デバイスなし: 入力選択 UI と再試行
- 録音失敗: 再読み込み推奨とログ ID 提示
- 送信失敗: ネットワーク確認/再試行ボタン

## テレメトリ（計測）
- `rec_start_to_first_frame_ms`, `avg_fps`, `encode_ms`, `upload_ms`
- 失敗率: `permission_denied_rate`, `send_fail_rate`

## A11y
- コントラスト比 4.5:1 以上（キーボード操作/読み上げは対象外）。
