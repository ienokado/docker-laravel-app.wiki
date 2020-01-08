# 概要
- 必ず本ルールにしたがって欲しいな。

# ブランチについて
- 基本的にはdevelopブランチから切って作業を進めること
- 特定のブランチに依存する修正の場合、そのブランチから切って作業を進める（当然PRの向き先はそのブランチとなる）
- 命名は基本的には以下を推奨する

```
機能追加 => feature/XX/hoge
バグフィックス => bugfix/XX/hoge
緊急バグフィックス => hotfix/XX/hoge
```

- XXはissue番号
- hogeはわかりやすい対応内容
- 日本語は使わない

例
```
feature/12/oauth_login
bugfix/26/fix_oauth_login
hotfix/oauth_login
```

# プルリクエスト
- 該当issueがあれば必ず紐付けを行う
- プルリクからカード作成しても良い。issueがある場合は作成しないようにしたい（Projectに含めない）
