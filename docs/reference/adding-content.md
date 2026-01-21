# 記事追加方法

## 基本的な手順

1. **contentディレクトリに.mdファイルを作成**
   ```bash
   # 例：新しい記事を作成
   vim content/my-article.md
   # または
   touch content/my-article.md
   ```

2. **Frontmatterと本文を記述**
   ```markdown
   ---
   title: 記事のタイトル
   draft: false
   tags:
     - tag1
     - tag2
   date: 2026-01-22
   ---

   ここに記事の本文を書きます。**Markdown**が使えます。
   ```

3. **サブディレクトリでの整理も可能**
   ```bash
   mkdir -p content/blog
   vim content/blog/article1.md
   ```

## Frontmatter（メタデータ）

Quartzがネイティブでサポートする主なフィールド：

- **title**: ページタイトル（省略時はファイル名を使用）
- **description**: リンクプレビュー用の説明文
- **tags**: タグのリスト
- **draft**: `true`にすると非公開（デフォルト: `false`）
- **date**: 公開日（形式: `YYYY-MM-DD`）
- **aliases**: このノートの別名（リストで指定）
- **permalink**: カスタムURL

詳細は[Frontmatterプラグインドキュメント](../plugins/Frontmatter.md)を参照。

## プレビュー方法

```bash
npx quartz build --serve
```
→ http://localhost:8080 でプレビュー

## 推奨エディタ

[Obsidian](https://obsidian.md/)の使用が推奨されています。
- グラフィカルな編集インターフェース
- ローカルファイルのプレビュー
- Wikilinksのサポート

## 対応するMarkdown記法

- **GitHub Flavored Markdown**: 脚注、打ち消し線、テーブル、タスクリスト
- **Obsidian Flavored Markdown**: Wikilinks（`[[リンク]]`）、Callouts

詳細は[公式ドキュメント](../authoring content.md)を参照。

## GitHubへの同期

```bash
npx quartz sync
```

事前に[GitHubリポジトリのセットアップ](../setting up your GitHub repository.md)が必要。
