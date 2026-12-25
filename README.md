# Aiken-harnes

フルRust、コンポーネントはrustコンパイルのwasm

## ランチャー

コアのアップデートと起動

## コア

- モジュールを読み込むことができる
- モジュールの権限管理
- イベントの管理
- モジュールへのロールの強制
- バックグラウンドサーバー
- モジュールとモジュールの通信の仲介
- モジュールのタイムアウトを管理
- 世代管理機能とwasmビルド

## ロール

### ロール一覧

- api
- log
- 入出力モジュール
- tool（コアがタイムアウトを管理する、多分MCPも同じくツールとして扱う）

### 必要機能

- インターフェースを満たすかはWITのWorldを見て確認する

### 排他的ロール

- log

### 必須ロール

- log=1
- api>0
- 入出力モジュール>0

## 権限

### log

- history
- fs.rw(path)

### api

- https(self.API_ENDPONIT)

manifest.json

```json
{
"name": "openai-compat",
"role": "api",
"config": {
"ENDPOINT": { "type": "url", "required": true },
"API_KEY": { "type": "string", "secret": true, "required": true }
},
independed:[
a >= 1.0.0,
],
"permissions": [{ "https": ["config.ENDPOINT"] }]
}
```

config.json

```json
{
"modules": ["repo/openai-compat"],
"instances": [
"openai-compat":[
"config": {
"ENDPOINT": "https://api.example.com",
"API_KEY": { "env": "OPENAI_COMPAT_A_KEY" }
}
]
]
}
```
