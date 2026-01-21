# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

Quartz v4のリポジトリ - デジタルガーデンやノートをWebサイトとして公開するための静的サイトジェネレーター。Markdownコンテンツをwikilinks、バックリンク、グラフビュー、全文検索などの機能を持つWebサイトに変換する。

## 記事追加

`content/`ディレクトリに.mdファイルを作成：
```markdown
---
title: 記事のタイトル
tags: [tag1, tag2]
---

本文をここに記述
```

詳細は[記事追加方法](docs/reference/adding-content.md)を参照。

## 開発コマンド

### ビルドとサーブ
- `npx quartz build` - 静的サイトをビルド
- `npx quartz build --serve` - ビルドしてホットリロード付きでサーブ（http://localhost:8080）
- `npm run docs` - docsディレクトリを特定してビルド＆サーブ

### コード品質
- `npm run check` - TypeScript型チェックとPrettierフォーマットチェック
- `npm run format` - Prettierですべてのファイルをフォーマット
- `npm test` - tsxを使用してテスト実行

### CLIエントリーポイント
- `./quartz/bootstrap-cli.mjs` - メインCLIエントリーポイント（shebang経由）
- yargsを使用してコマンドライン引数をパース

## アーキテクチャ

### 主要ディレクトリ
- `quartz/` - コアフレームワーク（build.ts、components/、plugins/、util/、styles/）
- `content/` - Markdownソースファイル（記事配置場所）
- `quartz.config.ts` - サイト設定（タイトル、テーマ、プラグイン設定）
- `quartz.layout.ts` - ページレイアウト設定

### プラグインシステム
3段階のパイプライン：Transformers → Filters → Emitters

### 技術スタック
- esbuild（TypeScript、SCSS）
- Preact（SSR）
- unified、remark、rehype（Markdownパース）

詳細は[アーキテクチャ詳細](docs/reference/architecture-details.md)を参照。

## テスト
- tsxテストランナーを使用
- `npm test`で実行

## Git Commit Guidelines

Conventional Commitsの規約に従う：
- フォーマット: `<type>[scope]: <description>`
- タイプ: feat, fix, docs, style, refactor, perf, test, chore
- **重要**: 本文にwhyを必ず含める

詳細は[コミットガイドライン](docs/reference/commit-guidelines.md)を参照。
