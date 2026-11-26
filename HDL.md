# 設計概要書

## 全体アーキテクチャ
外部とのI/FはPython APIもしくはCLI(JSON)形式とする。

## Model Resolverの構成
以下のモジュールで構成する。
### Policy Engine
選択ポリシー管理。
### Model Registry
モデル情報の正規化
### Selection Engine
候補の比較・選択
### Fallback Manager 
代替モデルの決定
### Cache Manager
モデル一覧のキャッシュ
### Decision Logger
選択理由・履歴の記録

### Provider Adapter
プロバイダー固有の処理はAdapterないに閉じ込める。

#### Copilot Adapter
Copilot SDKを使う。

#### OpenAI Codex
Codex App Serverを使う

## 実装言語
Python 3.11以上を使用し、PythonライブラリとCLIの両方を提供する。
管理にはuvを使用する。

## モデル選択方法
モデルを選択するためのStrategyを複数用意。

| Strategy | 動作 |
| --- | --- |
| exact | 指定モデルを厳密に使用 |
| latest-available | 指定ファミリーの最新利用可能モデル |
| prefer | 指定した優先順位に従って選択 |
| default | プロバイダー推奨モデル |
| auto | プロバイダーの自動選択に委ねる |

例えば以下のような抽象的モデル指定を可能とする。

| 指定 | 選択対象 |
| --- | --- |
| claude-opus | 最新のOpus系 |
| claude-sonnet | 最新のSonnet系 |
| gpt-sol | 最新のSol系 |
| gpt-astra | 最新のAstra系 |

### モデル選択フロー

モデル解決要求
↓
利用可能モデル一覧取得
Provider Adapter
↓
条件に一致する候補を抽出
Family / Capability / Effort
↓
候補が存在するか？
Yes →　Strategyでモデル選択　後継情報・世代・優先順位
No →　Fallback 代替選択 or エラー
↓
解決結果を返却
Model ID / Reason / Status

 
