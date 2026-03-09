# Zenn Content

Zenn CLI で記事・本を管理するリポジトリです。

📘 [Zenn CLI 公式ガイド](https://zenn.dev/zenn/articles/zenn-cli-guide)

## クイックスタート

```bash
npm install
npx zenn new:article
npx zenn preview
```

## 運用手順

### 1. 記事の作成

```bash
# ランダムなslugで作成
npx zenn new:article

# slug・タイトルなどを指定して作成
npx zenn new:article --slug my-article --title "記事タイトル" --type tech --emoji 📝
```

- 記事ファイルは `articles/` に配置
- slug は半角英小文字・数字・ハイフン・アンダースコアのみ、12〜50文字

### 2. 本の作成

```bash
npx zenn new:book
# または slug を指定
npx zenn new:book --slug my-book
```

- 本は `books/本のslug/` ディレクトリに配置
- `config.yaml` でタイトル・チャプター順・公開設定を管理

### 3. プレビュー

```bash
npx zenn preview
```

ブラウザで `http://localhost:8000` を開き、執筆しながら確認できます。

### 4. 公開・デプロイ

1. 記事の Front Matter で `published: true` を設定
2. コミットして GitHub にプッシュ

```bash
git add .
git commit -m "feat(articles): add new article"
git push origin main
```

Zenn と連携したリポジトリの登録ブランチにプッシュすると、自動でデプロイされます。

> [!NOTE]
> コミットメッセージに `[ci skip]` または `[skip ci]` を含めるとデプロイがスキップされます。

### 5. 既存記事のインポート（Zenn エクスポートから）

1. [Zenn エクスポートページ](https://zenn.dev/settings/export) から ZIP をダウンロード
2. 解凍し、`articles` と `books` をリポジトリルートに配置

```bash
unzip ~/Downloads/zenn-export.zip -d /tmp/zenn-export
cp -r /tmp/zenn-export/articles ./
cp -r /tmp/zenn-export/books ./
```

3. Book の場合、各 `config.yaml` に `allow_override: true` を追加
4. コミットしてプッシュ

### 6. 記事・本の削除

**ファイルを削除しても Zenn 上では削除されません。** [Zenn ダッシュボード](https://zenn.dev/dashboard) から手動で削除してください。

### 7. 公開日時の指定

```yaml
# 公開予約（未来の日時）
published: true
published_at: "2026-06-12 09:00"

# 過去の日時を維持（移行時など）
published: true
published_at: "2025-01-01 08:00"
```

フォーマット: `YYYY-MM-DD` または `YYYY-MM-DD hh:mm`（JST）

### 8. slug の注意点

- **ファイル名 = slug**（フロントマターの `slug:` は無視される）
- 一度公開した記事の slug は Zenn 上では変更不可
- ファイル名を変えると**別記事として新規作成**される（旧記事は残る）
- slug を変えたい場合は、旧記事をダッシュボードで削除してから新 slug で公開

---

## トラブルシューティング

| 現象 | 対処 |
|------|------|
| デプロイされない | `articles` ディレクトリが存在するか確認。GitHub 連携設定を確認 |
| 既存記事が上書きできない | Zenn エディタで作成した記事は GitHub 連携では上書き不可。ダッシュボードで削除してから再デプロイ |
| 投稿数上限エラー | レートリミットに抵触。複数記事の同時公開を避け、1日1記事程度を目安に |
| slug 重複エラー | 他ユーザーと重複している可能性。別の slug を試す |
