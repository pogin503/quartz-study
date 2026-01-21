# Git Commit Guidelines

このリポジトリではConventional Commitsの規約に従う。

## 基本フォーマット

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## タイプ（必須）

- **feat**: 新機能
- **fix**: バグ修正
- **docs**: ドキュメントのみの変更
- **style**: コード動作に影響しない変更（空白、フォーマット、セミコロンなど）
- **refactor**: バグ修正でも機能追加でもないコード変更
- **perf**: パフォーマンス改善
- **test**: テストの追加や修正
- **chore**: ビルドプロセスや補助ツールの変更

## スコープ（オプション）

変更の影響範囲を示す（api, ui, auth, db など）

## 説明（必須）

- 命令形で書く（"add" not "added" or "adds"）
- 最初の文字は小文字
- 末尾にピリオドを付けない

## 本文（オプション）

**重要**: 変更の理由とwhatよりもwhyを説明すること
- コミットメッセージには必ずWhyを含めること

## フッター（オプション）

- Breaking changes: `BREAKING CHANGE: <description>`
- Issue references: `Closes #123`

## 例

### 良い例
```
feat(components): add dark mode toggle

ユーザーからの要望が多かったため、ダークモード切り替え機能を追加。
アクセシビリティ向上とユーザー体験改善のため。

Closes #42
```

### 悪い例
```
update stuff
```

```
feat: added dark mode
（理由が書かれていない）
```

## リファレンス

- [Conventional Commits 公式](https://www.conventionalcommits.org/)
