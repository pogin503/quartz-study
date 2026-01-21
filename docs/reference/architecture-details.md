# アーキテクチャ詳細

## ビルドパイプライン

Quartzは3段階のプラグインシステムでコンテンツを処理：

1. **Transformers** (quartz/plugins/transformers/) - コンテンツをマップ
   - フロントマターのパース、説明文生成、Markdownフレーバーの処理
   - 順番に処理される - 位置に依存
   - Markdown → mdast → hast（HTML AST）へ変換

2. **Filters** (quartz/plugins/filters/) - コンテンツをフィルター
   - 下書きの除去、明示的な公開処理など

3. **Emitters** (quartz/plugins/emitters/) - コンテンツをリデュース
   - HTMLページ、RSSフィード、サイトマップ、コンテンツインデックスを生成
   - hast → JSX（Preact）→ 静的HTMLへ変換

詳細は`docs/advanced/architecture.md`を参照。

## コンポーネントシステム

`quartz/components/`のコンポーネントはPreactコンポーネントで：
- クライアントサイド動作用のインラインスクリプト（`.inline.ts`ファイル）を含められる
- preact-render-to-string経由で静的HTMLにレンダリングされる
- セットアップ/クリーンアップ用の`"nav"`イベントをリッスン（SPAルーティング対応）

### コンポーネントの追加/修正手順

1. `quartz/components/`でファイルを作成/編集
2. `quartz/components/index.ts`からエクスポート
3. コンポーネントに含められるもの：
   - インラインスクリプト: `Component.script = "path/to/script.inline.ts"`
   - CSS: `Component.css = "path/to/styles.scss"`
4. `quartz.layout.ts`のレイアウトに追加

## ホットリロードシステム

`--serve`使用時：
- ポート3001のWebSocketサーバーがリビルドシグナルを送信
- HTTPサーバーがファイルを配信（デフォルトポート8080）
- ファイルウォッチャーが変更を追跡：
  - ソースコード変更（.ts、.tsx、.scss）→ esbuildでフルリビルド
  - コンテンツ変更（.md）→ コンテンツマップキャッシュを使用した増分リビルド
  - 250msでデバウンス

## ワーカープール

128ファイル超の場合、ワークスティーリング型のworkerpoolを使用：
- ワーカースレッドをスポーン（`quartz/worker.ts`）
- ワーカーごとに128ファイルのバッチ
- 各ワーカーがプラグイン付きのunifiedパーサーを作成

## プラグインの作成

プラグインは型に応じた関数をエクスポート：
- Transformer: `(tree: Root, file: VFile) => Promise<void>`
- Filter: `(file: QuartzPluginData) => boolean`
- Emitter: `emit(ctx: BuildCtx, content: ProcessedContent[])`

詳細は`docs/advanced/making plugins.md`を参照。
