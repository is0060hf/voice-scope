# Auth, Profile and History – Design

## 画面
- (auth)/dashboard, (auth)/history

## API
- /api/auth/*, /api/history, /api/profile, /api/history/share

## データ
- users, diagnoses リンク

## 方針（確定）
- OAuth: Twitter/X・Google の 2 種で開始
- プロフィール上限: displayName≤50, bio≤200, 画像≤5MB
- 履歴保持: 1 年。共有リンク TTL=7 日（非公開化で即失効）
