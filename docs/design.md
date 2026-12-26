# Python / Ruby 共通ログ設計書

**文書種別:** 設計書  
**対象:** Python / Ruby アプリケーション・スクリプト  
**フォーマット:** logfmt  
**標準ログツール:** klp  
**仕様バージョン:** 1.0  
**ベースドラフト:** [draft.md](./draft.md)

---

## 1. 概要

### 1.1 目的

Python と Ruby のアプリケーションおよびスクリプトにおいて、ログの出力形式・Logger API・テスト仕様を統一する。

開発者がログのシリアライズやエスケープを意識することなく共通の Logger API でログを出力でき、出力されたログは人間による直接確認と CLI ツールによる検索・抽出・集計の両方に対応することを目的とする。

### 1.2 設計上の最重要原則

> ログ出力 API は開発者にとって使いやすく、ログフォーマットは機械にとって解析しやすく、ログファイルは人間にとって直接読めること。

### 1.3 基本方針

- Python / Ruby で同一のログフォーマット（logfmt）を使用する。
- 1レコードを1物理行で出力する。
- 必須キーは共通仕様で順序を含めて定義する。
- 任意キーは共通 Logger を変更することなく開発者が自由に追加できる。
- 値の変換およびエスケープは Logger 側で自動処理する。
- ログの検索・抽出・集計には既存 CLI ツールを使用し、独自の検索ツールは開発しない。
- Logger API、フォーマット構築、エンコード処理、出力先（ハンドラ）の責務を分離する。

### 1.4 対象範囲

**本設計書で定義するもの：**
- ログフォーマット仕様（構文、日時、必須キー、任意キー、型変換、エスケープ）
- 共通 Logger API 仕様（Python / Ruby）
- 例外ログ仕様
- エラーハンドリング方針
- 出力制御・非機能要件
- モジュール構成と内部アーキテクチャ
- ログ検索・分析の標準運用
- ログ仕様の自動生成設計（共通仕様ファイル ＋ コードスキャン／docstring 風アノテーション）
- 共通テスト設計（単体テスト・相互運用テスト）
- 自動生成されるアプリケーション別ログ仕様書の出力フォーマット（[app-log-spec-template.md](./app-log-spec-template.md)）

**本設計書で定義しないもの：**
- ログの保存期間
- ローテーションの具体的な設定値
- ログ収集基盤（Fluentd / OpenTelemetry 等）
- 監視・アラートの設定
- 各アプリケーション固有のイベント名やログ内容

### 1.5 対象環境・依存関係

| 対象 | 推奨要件 | 必須 / 任意 | 用途 |
|---|---|---|---|
| Python | 3.10 以上（標準ライブラリ `logging` / `json` / `datetime` のみ） | 必須（Python 実装） | Python ログ基盤 |
| Ruby | 3.1 以上（標準ライブラリ `logger` / `json` / `time` のみ） | 必須（Ruby 実装） | Ruby ログ基盤 |
| klp | 採用バージョンを固定して検証 | 推奨 | logfmt の閲覧・検索・変換 |
| rg | ripgrep | 推奨 | 高速なテキスト・正規表現検索 |
| qsv | - | 任意 | CSV 変換後の集計・加工 |
| jq | - | 任意 | JSONL 変換後の加工 |

> [!NOTE]
> 共通 Logger ライブラリ自体は Python / Ruby ともに**標準ライブラリのみ**で構成し、外部パッケージへの依存を持たない設計とする。

---

## 2. ログフォーマット仕様

### 2.1 基本構文

logfmt 形式を採用し、すべての値をダブルクォートで囲む。

```text
key="value" key="value" key="value"
```

- キーと値は `=` で連結し、前後に空白を入れない。
- ペア同士は半角スペース 1 文字（`0x20`）で区切る。
- すべての値は空文字列を含めダブルクォート `"` で囲む（例：`detail=""`）。
- 1レコードは必ず1物理行で完結させる。

### 2.2 出力例

```text
timestamp="2026-12-26T10:00:00.123Z" level="INFO" logger="batch.import" event="file_processed" message="ファイルの処理が完了しました" file="sample.csv" count="100" elapsed_ms="152"
```

### 2.3 文字コード・日時・改行

| 項目 | 仕様 |
|---|---|
| 文字コード | UTF-8（BOM なし） |
| タイムゾーン | UTC |
| 日時形式 | ISO 8601（`YYYY-MM-DDTHH:MM:SS.mmmZ`） |
| 時刻精度 | ミリ秒（3桁ゼロ埋め、切り捨て） |
| 日時例 | `2026-12-26T10:00:00.123Z` |
| レコード終端 | LF（`\n`, `0x0A`） ※Windows 環境でも CRLF にしない |
| レコード単位 | 1物理行 |

### 2.4 キーの出力順序

1. 必須キーを次の固定順序で先頭に出力する。
   1. `timestamp`
   2. `level`
   3. `logger`
   4. `event`
   5. `message`
2. 例外ログの場合、例外用フィールドを必須キーの直後に次の順序で出力する。
   1. `error_type`
   2. `error_message`
   3. `stacktrace`
3. 任意キーはその後に続けて出力する。任意キー間の順序は仕様上保証しない（実装上は渡された順序を維持してよい）。

### 2.5 必須キー定義

| キー | 型 | 設定元 | 制約・説明 |
|---|---|---|---|
| `timestamp` | string | Logger 自動設定 | ログ出力時刻（UTC ISO 8601 ミリ秒） |
| `level` | string | Logger 自動設定 | `DEBUG` / `INFO` / `WARNING` / `ERROR` / `CRITICAL` のいずれか |
| `logger` | string | 初期化時設定 | ロガー名（空文字列不可。例：`batch.import`） |
| `event` | string | 呼び出し側必須 | 機械検索用の安定したイベント識別子 |
| `message` | string | 呼び出し側必須 | 人間向けの説明メッセージ |

#### `event` の命名規則

- 正規表現：`^[a-z][a-z0-9_]*$`（英小文字で始まり、英小文字・数字・アンダースコアのみ）
- 例：`file_processed`, `file_failed`, `request_completed`, `database_connection_failed`
- `message` の文言変更によって `event` を変更してはならない。

### 2.6 任意キー定義

| 項目 | 仕様 |
|---|---|
| 命名規則（正規表現） | `^[A-Za-z_][A-Za-z0-9_]*$` |
| 使用文字 | ASCII 英数字、アンダースコア |
| 先頭文字 | ASCII 英字またはアンダースコア |
| 大文字・小文字 | 区別する（推奨は snake_case） |
| 禁止文字 | 空白、ハイフン、記号、非 ASCII 文字 |
| 重複 | 同一レコード内での重複禁止 |
| 予約キーとの重複 | 必須キー（`timestamp`, `level`, `logger`, `event`, `message`）との重複禁止。`exception` 呼び出し時は例外用予約キー（`error_type`, `error_message`, `stacktrace`）との重複も禁止 |

#### 推奨共通任意キー（任意利用）

複数アプリケーション間で横断検索しやすくするため、以下の概念を出力する場合は原則として同一のキー名を使用する。

| キー | 型 | 用途 |
|---|---|---|
| `error_code` | string | アプリケーション固有のエラーコード |
| `request_id` / `job_id` | string | リクエストまたはバッチ実行の追跡 ID |
| `duration_ms` | integer | 処理所要時間（ミリ秒） |
| `file_path` | string | 処理対象ファイルパス |

各アプリケーション固有のイベント・メッセージ・エラーコード・任意キーの一覧管理には [app-log-spec-template.md](./app-log-spec-template.md) を使用する。

### 2.7 データ型変換規則

Logger API で受け付けた任意キーの値は、以下の規則で文字列へ変換した上でエスケープする。

| 入力型（Python / Ruby） | ログへの変換 | 備考 |
|---|---|---|
| `str` / `String` | そのまま文字列化 | 空文字列は `key=""` として出力 |
| `bool` / `TrueClass`, `FalseClass` | `"true"` / `"false"` | Python では `bool` は `int` のサブクラスのため、`int` より先に判定する |
| `int` / `Integer` | 10進数文字列 | 例：`100` → `"100"` |
| `float` / `Float` | 数値文字列 | `NaN` → `"NaN"`, `Infinity` → `"Infinity"`, `-Infinity` → `"-Infinity"` |
| `None` / `nil` | **キーごと出力しない** | 省略扱い |
| `list`, `tuple` / `Array` | JSON 文字列 | compact 形式（不要な空白なし）、非 ASCII 文字はそのまま UTF-8 出力 |
| `dict` / `Hash` | JSON 文字列 | compact 形式、非 ASCII 文字はそのまま UTF-8 出力。キー順序は保証しない |
| `datetime` / `Time`, `DateTime` | UTC ISO 8601 ミリ秒文字列 | タイムゾーン付きは UTC へ変換。Python の naive `datetime` は UTC として扱う |
| `date` / `Date` | ISO 8601 日付文字列（`YYYY-MM-DD`） | - |
| `Symbol`（Ruby） | 文字列化（`to_s`） | - |
| その他オブジェクト | 文字列表現（`str(v)` / `v.to_s`）へフォールバック | 変換自体が失敗した場合は `"<unserializable>"` 等にフォールバック |

**JSON シリアライズ設定：**
- Python: `json.dumps(value, ensure_ascii=False, separators=(",", ":"), default=_json_default)`
- Ruby: `JSON.generate(value)`（Ruby 標準の `JSON.generate` は compact かつ非 ASCII をそのまま出力）
- JSON シリアライズ後の文字列に対し、さらに 2.8 の logfmt エスケープを適用する。

**任意キー出力例：**
```text
timestamp="2026-12-26T10:00:00.123Z" level="INFO" logger="batch.api" event="request_completed" message="リクエスト処理完了" request_id="abc123" status_code="200" duration_ms="125" retry="false" tags="[\"import\",\"batch\"]"
```

### 2.8 エスケープ規則と互換性

値の内容を破壊的に変更せず、パース時に元の文字列へ可逆復元できること。

| 入力文字 | コードポイント | 出力表現 |
|---|---|---|
| `"` | `U+0022` | `\"` |
| `\` | `U+005C` | `\\` |
| LF | `U+000A` | `\n` |
| CR | `U+000D` | `\r` |
| TAB | `U+0009` | `\t` |
| NUL | `U+0000` | `\u0000` |
| その他の ASCII 制御文字 | `U+0001`–`U+001F`（上記除く）, `U+007F` | `\uXXXX`（小文字16進4桁） |

- 通常の日本語、英数字、カンマ、セミコロン、コロン、半角スペース等は変換せずそのまま出力する。
- 独自のエスケープ拡張は追加しない。

**変換例：**
入力：
```text
処理対象, sample.csv
結果: "成功"
備考: 1行目
2行目
```
出力：
```text
message="処理対象, sample.csv\n結果: \"成功\"\n備考: 1行目\n2行目"
```

> [!IMPORTANT]
> `\u0000` および `\uXXXX` のパース挙動は、採用する `klp` の実バージョンで必ず事前検証を行うこと。

---

## 3. Logger API 設計

### 3.1 ログレベル対応表

| 共通レベル | 用途 | Python `logging` | Ruby `Logger` |
|---|---|---|---|
| `DEBUG` | デバッグ情報 | `logging.DEBUG` (10) | `Logger::DEBUG` (0) |
| `INFO` | 通常の処理情報 | `logging.INFO` (20) | `Logger::INFO` (1) |
| `WARNING` | 異常ではないが注意が必要な状態 | `logging.WARNING` (30) | `Logger::WARN` (2) |
| `ERROR` | 処理の失敗 | `logging.ERROR` (40) | `Logger::ERROR` (3) |
| `CRITICAL` | アプリケーション継続が困難な重大障害 | `logging.CRITICAL` (50) | `Logger::FATAL` (4) |

Ruby の出力時は `FATAL` ではなく共通仕様の `CRITICAL` を出力する。

### 3.2 共通メソッド仕様

すべての通常ログメソッドは次のシグネチャに統一する。

```text
logger.<level>(event, message, **fields)
```

| メソッド | 出力レベル | 必須引数 | 任意引数 |
|---|---|---|---|
| `debug` | `DEBUG` | `event`, `message` | `fields`（任意キー群） |
| `info` | `INFO` | `event`, `message` | `fields` |
| `warning` | `WARNING` | `event`, `message` | `fields` |
| `error` | `ERROR` | `event`, `message` | `fields` |
| `critical` | `CRITICAL` | `event`, `message` | `fields` |
| `exception` | `ERROR` | `event`, `message` | `fields`（＋ Ruby では任意で `error:`） |

### 3.3 初期化・ファクトリ API

Logger 初期化時に以下を設定できること。

| パラメータ | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| `name` | string | ○ | - | ロガー名（空文字列不可） |
| `level` | string | × | `"INFO"` | 出力レベル（大文字・小文字は正規化して受付） |
| `output` / `stream` | IO / パス | × | 標準エラー出力（`stderr`） | 出力先（IO オブジェクトまたはファイルパス） |
| `format` | string | × | `"logfmt"` | 出力形式（v1.0 では `"logfmt"` 固定。将来拡張用） |

- 同一 `name` に対して複数回初期化した場合のハンドラ重複を防止する（既存ハンドラの二重登録を行わない）。
- Python のルートロガーや Ruby のグローバル設定を不用意に変更しない（Python では `propagate = False` を既定とする）。

### 3.4 Python API 仕様

> [!NOTE]
> パッケージ名は標準ライブラリ `logging` との衝突を避けるため `app_logging` とする（導入先プロジェクトの規約に応じて変更可）。

```python
from app_logging import get_logger

logger = get_logger("batch.import", level="INFO")

logger.info(
    "file_processed",
    "ファイルの処理が完了しました",
    file="sample.csv",
    count=100,
    elapsed_ms=152,
)
```

**例外ログ：**
```python
try:
    process_file(path)
except Exception:
    logger.exception(
        "file_failed",
        "ファイルの処理に失敗しました",
        file=path,
    )
    raise
```
- Python の `logger.exception` は `sys.exc_info()` から現在の例外情報を自動取得する。
- 明示的に渡したい場合は `exc_info` を内部的に扱える構造とする（または `exc_info` 非存在時は例外フィールドを省略）。

### 3.5 Ruby API 仕様

```ruby
require "app_logging"

logger = AppLogging.get_logger("batch.import", level: "INFO")

logger.info(
  "file_processed",
  "ファイルの処理が完了しました",
  file: "sample.csv",
  count: 100,
  elapsed_ms: 152
)
```

**例外ログ：**
```ruby
begin
  process_file(path)
rescue StandardError => e
  # $!（現在の例外）を自動参照するため、ドラフトどおり e を省略可能
  logger.exception(
    "file_failed",
    "ファイルの処理に失敗しました",
    file: path
  )
  raise
end
```
- Ruby の `logger.exception` は、呼び出し時の `$!`（`$ERROR_INFO`）から例外オブジェクトを自動取得する。
- `rescue` ブロック外や別メソッドに例外を渡した場合にも対応できるよう、任意引数として `error: e` を明示指定できる設計とする（`error:` を指定した場合は `$!` より優先し、`error` キー自体は任意フィールドに出力しない）。

### 3.6 例外ログ仕様

| キー | 説明 | Python での取得元 | Ruby での取得元 |
|---|---|---|---|
| `error_type` | 例外クラス名 | `type(exc).__name__`（必要に応じてモジュール名付きも検討） | `exc.class.name` |
| `error_message` | 例外メッセージ | `str(exc)` | `exc.message` |
| `stacktrace` | スタックトレース | `"".join(traceback.format_exception(type(exc), exc, exc.__traceback__))` | `(exc.full_message(highlight: false, order: :top))` または `exc.backtrace&.join("\n")` |

- 例外ログも通常ログと同じ 1物理行の logfmt レコードとして出力する。
- `stacktrace` に含まれる改行は `\n` へエスケープされ、1フィールド内に収める。
- 例外が発生していない状態で `logger.exception` が呼ばれた場合は、例外用 3 キーを付与せず通常の `ERROR` ログとして出力する。

### 3.7 エラーハンドリング方針

API の契約違反（開発時のバグ）と、実行時の出力障害（運用時の環境要因）を明確に分離する。

| 区分 | 対象ケース | 挙動 |
|---|---|---|
| **呼び出し契約違反（Fail Fast）** | 必須引数（`event`, `message`）の不足・型不正、不正な `event` 形式、不正な任意キー名、必須キー／予約キーとの重複、未対応の `level` / `format` 指定 | Python は `ValueError` / `TypeError`、Ruby は `ArgumentError` を送出する |
| **実行時の出力・変換障害（Safe Fallback）** | ファイル書込エラー（ディスクフル・権限不足等）、シリアライズ不能な独自オブジェクト | アプリケーション処理を停止させない。シリアライズ失敗はフォールバック値へ置換し、I/O 失敗は標準エラー出力への最小限の通知または抑止で継続する |

---

## 4. 出力制御・非機能設計

### 4.1 出力先

| 出力先 | 用途 | 備考 |
|---|---|---|
| 標準エラー出力（`stderr`） | **デフォルト**。通常実行・コンテナ・バッチ実行 | 標準出力のデータストリームを汚さない |
| ファイル | 常駐プロセス・ローカルバッチログ保存 | UTF-8、追記モード（`a`）、改行コード LF 固定（Python は `newline="\n"`、Ruby は `binmode` 相当の LF 出力） |
| 標準出力（`stdout`） | パイプ処理等で明示的にログを流す場合 | 明示指定時のみ使用 |

### 4.2 出力の整合性・並行処理

- 1レコード分の文字列（終端 LF を含む）をメモリ上で完全に組み立てた後、1回の write 操作で一括出力する。
- マルチスレッド環境では、標準 `logging` / `Logger` のスレッドロックによりレコード途中の混入を防止する。
- マルチプロセスから同一ファイルへ書き込む場合は、本ライブラリの責務外とし、プロセス別ファイル出力または外部集約（`stderr` → ログコレクタ等）を推奨する。
- ログローテーションはフォーマット処理と分離し、標準ハンドラ（`RotatingFileHandler` / `Logger.new(path, shift_age)`）または外部ツール（`logrotate`）に委譲する。

### 4.3 機密情報ポリシー

以下の情報はログに出力してはならない。

- パスワード
- アクセストークン / API キー
- 秘密鍵
- セッション ID / Cookie
- その他認証・個人情報

v1.0 では呼び出し側での出力禁止・事前マスキングを運用ルールとする。将来的にキー名ベースの自動マスキング機能を追加できるよう、Formatter 層にフィールド前処理のフックポイントを設ける。

---

## 5. 内部アーキテクチャ・モジュール設計

### 5.1 レイヤ構成とデータフロー

```mermaid
flowchart LR
    App["Application"] --> API["Logger API (logger)"]
    API --> LevelCheck{"ログレベル判定"}
    LevelCheck -- "出力対象外" --> Drop["破棄"]
    LevelCheck -- "出力対象" --> Validator["Validator (引数・キー検証)"]
    Validator --> Formatter["Formatter (レコード構築・型変換)"]
    Formatter --> Encoder["Encoder (logfmt エスケープ)"]
    Encoder --> StdLib["標準ログ基盤 (logging / Logger)"]
    StdLib --> Out["出力先 (stderr / file / stdout)"]
```

> [!TIP]
> ログレベル判定を Validator / Formatter の前に置くか後に置くかについて：  
> テストで契約違反を漏れなく検知できるよう、**バリデーションはレベル判定の前**、**型変換・エンコードはレベル判定の後**に実行する設計を推奨する。

### 5.2 Python モジュール構成

```text
app_logging/
├── __init__.py     # 公開 API (get_logger, AppLogger 等)
├── logger.py       # 共通 Logger API ラッパー（標準 logging.Logger を内包）
├── validator.py    # event 名・任意キー名・予約キー重複の検証
├── formatter.py    # 必須キー・例外キー・任意キーの組み立て、データ型変換
├── encoder.py      # logfmt エンコード・エスケープ処理（およびテスト用デコーダ）
└── specgen/        # ログ仕様書自動生成ツール（標準 ast / tokenize / json のみ）
    ├── scanner.py  # Python コードの logger 呼び出し & # @log コメント抽出
    ├── merger.py   # 共通仕様ファイルとのマージ・整合性検証
    └── renderer.py # Markdown 仕様書レンダリング・--check 差分検証
```

### 5.3 Ruby モジュール構成

```text
lib/
├── app_logging.rb              # 公開エントリポイント (AppLogging.get_logger)
└── app_logging/
    ├── logger.rb               # 共通 Logger API ラッパー（標準 ::Logger を内包）
    ├── validator.rb            # event 名・任意キー名・予約キー重複の検証
    ├── formatter.rb            # 必須キー・例外キー・任意キーの組み立て、データ型変換
    ├── encoder.rb              # logfmt エンコード・エスケープ処理（およびテスト用デコーダ）
    └── specgen/                # ログ仕様書自動生成ツール（標準 Ripper / Prism / json のみ）
        ├── scanner.rb          # Ruby コードの logger 呼び出し & # @log コメント抽出
        ├── merger.rb           # 共通仕様ファイルとのマージ・整合性検証
        └── renderer.rb         # Markdown 仕様書レンダリング・--check 差分検証
```

### 5.4 モジュール責務一覧

| モジュール | 責務 |
|---|---|
| `logger` | 公開 API 提供、ログレベル制御、例外情報取得、標準ログ基盤への出力委譲、I/O 障害保護 |
| `validator` | `event` 形式検証、任意キー名検証、必須キー／例外予約キー重複チェック |
| `formatter` | UTC タイムスタンプ生成、キー順序の組み立て、`None`/`nil` 除外、型変換・JSON 化 |
| `encoder` | logfmt 形式へのエンコード（ダブルクォート囲み・エスケープ処理） |
| `specgen` | 共通仕様ファイルとソースコード（`logger.*` 呼び出し＋`# @log` 注釈）をスキャン・統合し、[app-log-spec-template.md](./app-log-spec-template.md) 形式の Markdown 仕様書を自動生成 |

---

## 6. ログ仕様の自動生成設計（共通仕様 ＋ コードスキャン）

### 6.1 基本方針（docstring のログ仕様版）

各アプリケーションの「イベント一覧」「メッセージ一覧」「エラーコード一覧」「任意キー（key/value）一覧」を手書きドキュメントで二重管理せず、**コードのすぐ近くに書く docstring 風のログアノテーション（`# @log`）と、コードに書ききれない共通仕様ファイルを組み合わせてスキャンし、ログ仕様書を自動生成する**。

- Logger API 自体はドラフト通りのシンプルな `logger.<level>(event, message, **fields)` を維持する（専用のカタログ定義クラスを別途書かせる必要がない）。
- アプリ全体で共通のメタ情報（基本情報・共通任意キー辞書・エラーコードマスタ等）は**共通仕様ファイル**に集約し、コード側の記述量を最小限に抑える。
- コードスキャンにより、**出力箇所（ファイルパス・行番号）のトレーサビリティ**と**実装との完全同期**を実現する。

```mermaid
flowchart LR
    Common["共通仕様ファイル\n(log-spec.common.json)\n基本情報・共通キー辞書・エラーコードマスタ"]
    Source["アプリケーションコード\nlogger.info(...) + # @log コメント"]
    Source --> Scanner["静的スキャナ\n(Python: ast+tokenize / Ruby: Ripper)"]
    Scanner --> Merger["マージ & 整合性検証"]
    Common --> Merger
    Merger --> Renderer["Markdown 生成 (specgen)"]
    Renderer --> SpecMD["ログ仕様書 Markdown\n(イベント/メッセージ/エラーコード/key-value表)"]
    Renderer --> CICheck["CI 差分・整合性検証 (--check)"]
```

### 6.2 共通仕様ファイル（コードに書ききれない情報の定義）

アプリケーションごとに 1 つ配置する（外部ライブラリ非依存で扱える JSON を標準形式とし、ファイル名は `log-spec.common.json` を推奨）。

```json
{
  "app_name": "受注データ取込バッチ",
  "logger": "batch.order_import",
  "default_level": "INFO",
  "output": "stderr",
  "owner": "基幹システムチーム",
  "fields": {
    "job_id": {
      "type": "string",
      "format": "YYYYMMDD-<連番>",
      "example": "20261226-001",
      "sensitive": false,
      "description": "1回の実行を追跡する識別子"
    },
    "file_path": {
      "type": "string",
      "format": "相対パスまたはファイル名",
      "example": "orders_20261226.csv",
      "sensitive": false,
      "description": "処理対象ファイルのパス"
    },
    "error_code": {
      "type": "string",
      "format": "^E_[A-Z]{3}_[0-9]{3}$",
      "example": "E_IMP_201",
      "sensitive": false,
      "description": "エラーコード一覧で定義された識別子"
    }
  },
  "error_codes": {
    "E_IMP_201": {
      "level": "ERROR",
      "cause": "入力ファイルが存在しない / 読取不可",
      "condition": "FileNotFoundError / Errno::ENOENT",
      "retryable": true,
      "remediation": "ファイル配置・権限を確認して再実行"
    },
    "E_SYS_901": {
      "level": "CRITICAL",
      "cause": "データベース接続タイムアウト",
      "condition": "DB 接続例外",
      "retryable": true,
      "remediation": "DB 稼働状況・ネットワークを確認し、復旧後に再実行"
    }
  }
}
```

### 6.3 コード内ログアノテーション規約（`# @log`）

`logger.<level>(...)` 呼び出しの直前（空行を挟まないコメントブロック）に、docstring 感覚で `# @log` タグを記述する。Python / Ruby ともに `#` コメントを使うため、両言語で完全に同一の記法となる。

| タグ | 必須 | 構文 | 説明 |
|---|---|---|---|
| `@log when:` | 推奨 | `# @log when: <発生タイミング・条件>` | イベント一覧の「発生タイミング / 条件」欄に反映 |
| `@log field` | 任意 | `# @log field <key>: <説明> [(<type>)] [example=<例>]` | 共通仕様にないローカル任意キーの定義・補足 |
| `@log error` | 任意 | `# @log error <code>` または `# @log error <code>: <原因> \| retryable=<true\|false> \| action=<対処>` | 共通エラーコードの紐づけ、またはインライン定義 |
| `@log note:` | 任意 | `# @log note: <備考>` | イベント一覧の備考欄に反映 |
| `@log event:` / `@log message:` | 任意 | `# @log event: <識別子>` / `# @log message: <テンプレート>` | 引数が変数で静的に取得できない場合の補完用 |
| `@log ignore` | 任意 | `# @log ignore` | 仕様書生成の対象外とする（一時デバッグログ等） |

#### Python 記述例

```python
# @log when: 1ファイルの取込完了時
# @log field record_count: 処理完了したレコード件数 (integer) example=1500
# @log field duration_ms: 処理所要時間（ミリ秒） (integer) example=342
logger.info(
    "file_processed",
    "ファイルの処理が完了しました",
    job_id=job_id,
    file_path=path,
    record_count=count,
    duration_ms=elapsed_ms,
)
```

```python
try:
    process_file(path)
except FileNotFoundError:
    # @log when: 入力ファイルが存在せず処理に失敗した時
    # @log error E_IMP_201
    logger.exception(
        "file_failed",
        "ファイルの処理に失敗しました",
        job_id=job_id,
        file_path=path,
        error_code="E_IMP_201",
    )
    raise
```

#### Ruby 記述例

```ruby
# @log when: 1ファイルの取込完了時
# @log field record_count: 処理完了したレコード件数 (integer) example=1500
# @log field duration_ms: 処理所要時間（ミリ秒） (integer) example=342
logger.info(
  "file_processed",
  "ファイルの処理が完了しました",
  job_id: job_id,
  file_path: path,
  record_count: count,
  duration_ms: elapsed_ms
)
```

### 6.4 静的スキャン規則とマージ仕様

スキャナはソースコードを実行せず静的に解析する（Python は標準 `ast` + `tokenize`、Ruby は標準 `Ripper` または `Prism`）。

**コードから自動抽出する項目：**
1. **ログレベル**: 呼び出しメソッド名（`debug` / `info` / `warning` / `error` / `critical` / `exception`→`ERROR`）
2. **`event` / `message`**: 第 1・第 2 引数の文字列リテラル（変数等の場合は `@log event:` / `@log message:` で補完し、未指定時は警告）
3. **使用任意キー一覧**: キーワード引数のキー名一覧（`job_id`, `file_path`, `record_count` 等）
4. **エラーコード参照**: `error_code="..."` のリテラル値および `# @log error ...` タグ
5. **出力箇所**: ファイルの相対パスと行番号（例：`src/importer.py:42`）

**マージと整合性チェック：**
- コードから抽出されたキーのうち、共通仕様ファイルに定義があるものはその型・形式・説明・例を自動補完する。
- 共通仕様にも `# @log field` にも説明がないキーを検出した場合は**未定義キー警告**を出力する（`--strict` 時はエラー終了）。
- コード内で参照された `error_code` が共通仕様にも `# @log error` にも定義されていない場合は**未定義エラーコードエラー**とする。
- 同一 `event` 名に対して複数箇所で異なる `level` や矛盾する定義がある場合は警告を出す。
- `event` 名・任意キー名・予約キー重複を `validator` と同一ルールで静的検証する。

### 6.5 生成コマンドと CI 運用

```bash
# Python プロジェクトでの生成例
python -m app_logging.specgen --common log-spec.common.json --src src/ --output docs/log-spec.md

# Ruby プロジェクトでの生成例
ruby -Ilib -rapp_logging/specgen -e 'AppLogging::SpecGen.run(common: "log-spec.common.json", src: "lib/", output: "docs/log-spec.md")'

# CI での鮮度・整合性チェック（未定義キー／差分があれば非ゼロ終了）
python -m app_logging.specgen --common log-spec.common.json --src src/ --output docs/log-spec.md --strict --check
```

**自動生成される内容（[app-log-spec-template.md](./app-log-spec-template.md) 準拠）：**
1. 基本情報表（共通仕様ファイルから生成）
2. イベント一覧表（コードスキャン結果＋`@log when`＋出力箇所リンクから生成）
3. メッセージ一覧表（コードの第 2 引数から生成）
4. エラーコード一覧表（共通エラーコードマスタ＋コード上の参照イベントから生成）
5. 任意キー（key/value）定義一覧表（共通キー辞書＋`@log field`＋使用イベント一覧から生成）
6. 出力サンプル（`example` 値を用いて `Formatter` + `Encoder` を通して生成）
7. 代表的な `rg` / `klp` 調査コマンド例

---

## 7. ログ検索・分析の標準運用

### 7.1 `rg` による高速検索

```bash
# ERROR レベルの抽出
rg 'level="ERROR"' app.log

# 特定イベントの抽出
rg 'event="file_failed"' app.log

# 特定リクエスト ID の追跡
rg 'request_id="abc123"' app.log
```

### 7.2 `klp` による解析・抽出・変換

```bash
# 整形表示
klp app.log

# ERROR の抽出
klp -g 'level~ERROR' app.log

# 特定イベントの抽出
klp -g 'event~file_failed' app.log

# 表示キーの絞り込み
klp -k timestamp,level,event,message app.log

# CSV / JSONL への変換
klp -F csv app.log > app.csv
klp -F jsonl app.log > app.jsonl

# 統計情報の確認
klp --stats-only app.log
```

※実際のフィルタ式・オプションは採用する `klp` バージョンの仕様に合わせて検証・確定する。

### 7.3 `qsv` / `jq` による集計・加工

```bash
# CSV 変換後の統計集計
klp -F csv app.log > app.csv
qsv stats app.csv

# JSONL 変換後の集計（例：event 別件数）
klp -F jsonl app.log | jq -r '.event' | sort | uniq -c
```

---

## 8. テスト設計

### 8.1 テスト構成

1. **単体テスト（Python: `pytest` / Ruby: `minitest` または `rspec`）**
   - `encoder`: エスケープ・アンエスケープの網羅テスト
   - `validator`: 正常・異常な `event` 名、キー名、予約キー重複の検証テスト
   - `formatter`: キー順序、タイムスタンプ形式、全データ型変換、`None`/`nil` 除外
   - `logger`: 各レベル出力、レベルフィルタリング、例外ログ、I/O 失敗時の非停止
   - `specgen`: Python/Ruby ソースコードからの `logger.*`・`# @log` 抽出、共通仕様ファイルとのマージ、未定義キー／エラーコード検知、Markdown 仕様書生成結果の一致、`--check` モード検証
2. **共通テストベクタによる仕様一致テスト**
   - `tests/vectors/` に言語非依存のテストデータ（JSON）を配置し、Python / Ruby 双方のテストスイートから同一データを読み込んで完全一致を検証する。
3. **相互運用テスト & CLI 連携テスト**
   - Python 出力ログ → Ruby パーサーで復元一致
   - Ruby 出力ログ → Python パーサーで復元一致
   - 両言語の出力ログを `klp`（表示・フィルタ・CSV/JSONL 変換）および `rg` で検証

### 8.2 フォーマット・エスケープテスト観点

| テスト対象 | 入力例 | 期待結果 |
|---|---|---|
| 通常文字列 | `hello` | `hello` として出力・復元 |
| 日本語 | `処理完了` | UTF-8 のまま出力・復元 |
| 記号類 | `a,b;c:d e=f` | 変換せず出力・復元 |
| ダブルクォート | `結果: "成功"` | `結果: \"成功\"` で出力・復元 |
| バックスラッシュ | `C:\work\test` | `C:\\work\\test` で出力・復元 |
| LF / CR / TAB | `a\nb\rc\td` | `\n`, `\r`, `\t` で出力・復元、1物理行維持 |
| NUL・制御文字 | `\x00`, `\x07`, `\x1b`, `\x7f` | `\u0000`, `\u0007`, `\u001b`, `\u007f` で出力・復元 |
| 空文字列 | `""` | `key=""` で出力、空文字列として復元 |
| `None` / `nil` | `None` / `nil` | キー自体が出力されない |
| 真偽値・数値 | `True`, `False`, `0`, `-42`, `3.14` | `"true"`, `"false"`, `"0"`, `"-42"`, `"3.14"` |
| 特殊浮動小数点 | `NaN`, `Infinity`, `-Infinity` | `"NaN"`, `"Infinity"`, `"-Infinity"` |
| 配列・オブジェクト | `["a", "b"]`, `{"k": 1}` | JSON 文字列をエスケープして出力・JSON 復元 |
| 日時型 | UTC / JST / naive datetime | UTC ISO 8601 ミリ秒文字列へ変換 |

### 8.3 API・異常系テスト観点

- 必須引数（`event`, `message`）不足時にエラーを検出する。
- 不正な `event`（大文字・ハイフン・空白・数字始まり・空文字）を拒否する。
- 不正な任意キー名（ハイフン・空白・数字始まり・非 ASCII・空文字）を拒否する。
- 必須キー（`timestamp`, `level`, `logger`, `event`, `message`）との重複を拒否する。
- `exception` 呼び出し時に `error_type`, `error_message`, `stacktrace` との重複を拒否する。
- ログレベル（例：`WARNING`）設定時に `DEBUG` / `INFO` が出力されない。
- `CRITICAL` ログが Ruby でも `level="CRITICAL"` として出力される。
- 例外ログで `error_type`, `error_message`, `stacktrace` が1物理行で記録される。
- 出力先ストリームが例外を送出した場合でも、呼び出し元アプリケーションがクラッシュしない。

---

## 9. 導入計画・変更管理

### 9.1 導入順序

1. 本設計書の内容をレビュー・確定する（必要に応じて「フォーマット仕様書」と「実装・テスト設計書」へ分割する）。
2. 採用する `klp` バージョンで `\uXXXX` エスケープおよび検索オプションを事前検証する。
3. 共通テストベクタ（`tests/vectors/`）を作成する。
4. Python 版 `app_logging`（`specgen` 含む）を実装し、単体テストを通す。
5. Ruby 版 `app_logging`（`specgen` 含む）を実装し、単体テストを通す。
6. Python / Ruby 相互運用テストおよび `klp` / `rg` 連携テストを実施する。
7. 各アプリケーション・スクリプトで共通仕様ファイル（`log-spec.common.json`）とコード内 `# @log` 注釈を整備し、`specgen` による仕様書自動生成と CI チェックを組み込んで順次導入する。

### 9.2 仕様変更とバージョニング

- ログフォーマット、必須キー、エスケープ規則を変更する場合は、Python / Ruby 両実装と共通テストベクタを同時に更新する。
- 既存ログとの後方互換性を破壊する変更（必須キー変更、エスケープ規則変更など）はメジャーバージョンを更新する。

### 9.3 完了条件

- [ ] Python / Ruby で共通 API を提供している。
- [ ] 必須キーが定義された順序で出力される。
- [ ] 任意キーを自由に追加でき、不正なキー・予約キー重複を検出できる。
- [ ] すべての規定データ型とエスケープが可逆復元できる。
- [ ] すべてのレコード（例外ログ含む）が 1物理行・LF 終端で出力される。
- [ ] 例外ログの形式が Python / Ruby で統一されている。
- [ ] 共通仕様ファイルとコードスキャン（`logger.*` ＋ `# @log` 注釈）から Markdown 仕様書（イベント／メッセージ／エラーコード／任意キー一覧）を自動生成でき、CI で整合性・差分検証できる。
- [ ] 共通テストベクタによる単体テスト・相互運用テストに合格する。
- [ ] `klp` で両言語のログを読み取り、フィルタ・CSV / JSONL 変換ができる。
- [ ] `rg` による基本検索ができる。
