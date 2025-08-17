# Amazon Q Developer CLI ベストプラクティス（社内ガイド）

## 基本操作

### インストール・設定
```bash
# インストール
npm install -g @aws/amazon-q-developer-cli

# 認証設定
q auth login

# プロファイル確認
q auth status
```

### 基本コマンド
```bash
q ask "質問内容"                    # 一般的な質問
q explain "コードまたはファイル"      # コード説明
q fix "エラーメッセージ"             # エラー修正
q optimize "ファイルパス"            # パフォーマンス最適化
```

## 効果的な使用方法

### ファイル指定
```bash
# 特定ファイルの分析
q explain src/controllers/UserController.php

# 複数ファイルの比較
q ask "UserModel.phpとUserController.phpの連携について" --files src/models/User.php,src/controllers/UserController.php

# ディレクトリ全体の分析
q review src/controllers/
```

### コンテキスト付き質問
```bash
# ❌ 避けるべき質問
q ask "バグを直して"

# ✅ 推奨する質問
q ask "src/api/auth.js でJWT検証が失敗する。トークンの形式とvalidation処理を確認したい"
```

## 開発ワークフロー

### 1. コード分析
```bash
# セキュリティチェック
q security-scan src/

# コード品質チェック
q quality-check src/controllers/

# 依存関係分析
q dependencies package.json
```

### 2. エラー対応
```bash
# エラーログの分析
q fix "$(cat error.log)"

# 特定ファイルのエラー修正
q fix src/utils/database.js --error "Connection timeout"
```

### 3. リファクタリング
```bash
# パフォーマンス改善提案
q optimize src/services/DataProcessor.js

# コード構造の改善
q refactor src/legacy/ --target modern
```

## セキュリティ

### 機密情報の取り扱い
```bash
# ❌ 危険な例
q ask "APIキー: abc123xyz を使った認証処理"

# ✅ 安全な例
q ask "環境変数からAPIキーを取得する認証処理の実装方法"
```

### セキュリティスキャン
```bash
# 脆弱性チェック
q security-scan --recursive src/

# 機密情報漏洩チェック
q secrets-scan ./ --exclude node_modules/
```

## 設定とカスタマイズ

### 設定ファイル
```bash
# 設定初期化
q config init

# プロジェクト固有設定
echo "rules: [security, performance]" > .q-config.yml
```

### よく使うエイリアス
```bash
# ~/.bashrc または ~/.zshrc に追加
alias qr="q review"
alias qf="q fix"
alias qe="q explain"
alias qs="q security-scan"
```

## チーム連携

### レポート生成
```bash
# コードレビューレポート
q review src/ --output report.md

# セキュリティレポート
q security-scan src/ --format json > security-report.json
```

### CI/CD統合
```bash
# GitHub Actions例
- name: Q Developer Security Scan
  run: q security-scan src/ --fail-on-high
```

## よくある問題と対策

### パフォーマンス
```bash
# 大きなプロジェクトの場合
q ask "質問" --max-files 50

# キャッシュクリア
q cache clear
```

### エラー対応
```bash
# 認証エラー
q auth logout && q auth login

# 設定リセット
q config reset
```

## 実践例

### デバッグワークフロー
```bash
# 1. エラー分析
q fix "$(npm test 2>&1)"

# 2. 関連ファイル確認
q explain tests/user.test.js

# 3. 修正提案
q ask "テストが失敗する原因と修正方法" --files src/models/User.js,tests/user.test.js
```

### コードレビュー
```bash
# 1. 変更ファイルのレビュー
q review $(git diff --name-only HEAD~1)

# 2. セキュリティチェック
q security-scan $(git diff --name-only HEAD~1)

# 3. レポート生成
q review $(git diff --name-only HEAD~1) --output review-$(date +%Y%m%d).md
```

## 注意事項

- 機密情報は絶対に含めない
- 大量のファイル処理時はAPI制限に注意
- チーム共有時は設定ファイルを統一

## まとめ

**効果的な活用のポイント:**
1. 具体的なファイル・エラー指定
2. 段階的な分析アプローチ
3. セキュリティ意識の徹底
4. チーム設定の統一

CLIを活用することで、開発フローの自動化と品質向上を実現できます。