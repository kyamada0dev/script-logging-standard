# <アプリケーション名> ログ仕様書（自動生成フォーマット仕様）

> [!NOTE]
> このファイルは、共通仕様ファイル（`log-spec.common.json`）とソースコードのスキャン結果（`logger.*` 呼び出し ＋ `# @log` アノテーション）から `specgen` によって**自動生成される Markdown 仕様書の標準フォーマット（兼 出力サンプル）**です。  
> 原則として直接手編集せず、共通仕様ファイルまたはコード内の `# @log` コメントを更新して再生成してください。  
> 書き方と生成コマンドは [design.md](./design.md#6-ログ仕様の自動生成設計共通仕様--コードスキャン) を参照してください。

---

## 1. 基本情報

| 項目 | 設定値 |
|---|---|
| アプリケーション / スクリプト名 | `<例: 受注データ取込バッチ>` |
| 準拠する共通ログ仕様 | [design.md](./design.md)（v1.0） |
| 実装言語 | `<Python / Ruby>` |
| `logger` 名 | `<例: batch.order_import>` |
| デフォルトログレベル | `<INFO>` |
| 出力先 | `<stderr / /var/log/app/order_import.log>` |
| 管理者 / 担当チーム | `<チーム名>` |
| 最終更新日 | `<YYYY-MM-DD>` |

---

## 2. イベント一覧

`event` は機械検索用の安定した識別子です（規則: `^[a-z][a-z0-9_]*$`）。  
`message` の文言を変更しても `event` は変更しないでください。

| `event` | `level` | 発生タイミング / 条件 | 必須付与する任意キー | 関連 `error_code` | 出力箇所 | 備考 |
|---|---|---|---|---|---|---|
| `job_started` | `INFO` | バッチ処理の開始時 | `job_id` | - | `src/main.py:18` | サンプル行 |
| `file_processed` | `INFO` | 1ファイルの取込完了時 | `job_id`, `file_path`, `record_count`, `duration_ms` | - | `src/importer.py:42` | サンプル行 |
| `row_skipped` | `WARNING` | 不正行をスキップした時 | `job_id`, `file_path`, `line_no`, `error_code` | `E_IMP_101` | `src/importer.py:67` | サンプル行 |
| `file_failed` | `ERROR` | ファイル処理の異常終了時（例外捕捉） | `job_id`, `file_path`, `error_code` | `E_IMP_201`, `E_IMP_202` | `src/importer.py:85` | `logger.exception` を使用 |
| `job_aborted` | `CRITICAL` | 継続不能な致命的障害（DB 接続不可等） | `job_id`, `error_code` | `E_SYS_901` | `src/main.py:54` | 監視アラート対象 |

---

## 3. メッセージ一覧

`message` は人間が内容を理解するための説明文です。  
可変値（ファイル名、件数、ID 等）は原則として任意キーに出力し、メッセージ本文は簡潔かつ検索しやすい表現にします。

| `event` | `level` | メッセージテンプレート | 記載ルール / 意図 | 出力例 |
|---|---|---|---|---|
| `job_started` | `INFO` | `受注データ取込処理を開始しました` | 固定文言 | `受注データ取込処理を開始しました` |
| `file_processed` | `INFO` | `ファイルの処理が完了しました` | ファイル名・件数は任意キーへ出力 | `ファイルの処理が完了しました` |
| `row_skipped` | `WARNING` | `不正なデータ行をスキップしました` | 行番号・理由は任意キーへ出力 | `不正なデータ行をスキップしました` |
| `file_failed` | `ERROR` | `ファイルの処理に失敗しました` | 例外詳細は `error_type` / `error_message` / `stacktrace` へ自動出力 | `ファイルの処理に失敗しました` |
| `job_aborted` | `CRITICAL` | `致命的なエラーにより処理を中断しました` | 運用者が即座に異常を把握できる文言 | `致命的なエラーにより処理を中断しました` |

---

## 4. エラーコード一覧

エラーコードは任意キー `error_code` として出力します。  
命名規則（例）：`E_<領域3文字>_<連番3桁>`（`1xx`: データ起因、`2xx`: ファイル/外部I/O、`9xx`: システム致命障害）

| `error_code` | 対応 `event` | `level` | 概要・発生原因 | 想定される例外 / 条件 | リトライ可否 | 運用対処（復旧手順） |
|---|---|---|---|---|---|---|
| `E_IMP_101` | `row_skipped` | `WARNING` | CSV カラム不足または型不正 | バリデーションエラー | 不可（データ修正要） | 対象行を連携元へ確認し、修正後に再取込 |
| `E_IMP_201` | `file_failed` | `ERROR` | 入力ファイルが存在しない / 読取不可 | `FileNotFoundError` / `Errno::ENOENT` | 可（配置確認後） | ファイル配置・権限を確認して再実行 |
| `E_IMP_202` | `file_failed` | `ERROR` | 文字コード不正によるデコード失敗 | `UnicodeDecodeError` / `Encoding::InvalidByteSequenceError` | 不可（データ修正要） | UTF-8 で出力されているか連携元へ確認 |
| `E_SYS_901` | `job_aborted` | `CRITICAL` | データベース接続タイムアウト | DB 接続例外 | 可 | DB 稼働状況・ネットワークを確認し、復旧後に再実行 |

---

## 5. 任意キー（key / value）定義一覧

- キー名の命名規則：`^[A-Za-z_][A-Za-z0-9_]*$`（推奨: `snake_case`）
- 以下の予約キーは使用禁止です：
  - 必須キー：`timestamp`, `level`, `logger`, `event`, `message`
  - 例外予約キー（`exception` 時）：`error_type`, `error_message`, `stacktrace`
- 値が `None` / `nil` の場合、そのキーは出力されません。

| `key` | 型 | 値域 / フォーマット | 出力例 | 主な使用 `event` | 機密性（出力可否） | 説明 |
|---|---|---|---|---|---|---|
| `job_id` | `string` | UUID v4 または `YYYYMMDD-<連番>` | `"20261226-001"` | 全イベント | 非機密（可） | 1回の実行を追跡する識別子 |
| `file_path` | `string` | 相対パスまたはファイル名 | `"orders_20261226.csv"` | `file_*`, `row_skipped` | 非機密（可） | 処理対象ファイルのパス |
| `record_count` | `integer` | 0 以上の整数 | `"1500"` | `file_processed` | 非機密（可） | 処理完了したレコード件数 |
| `duration_ms` | `integer` | 0 以上の整数（ミリ秒） | `"342"` | `file_processed` | 非機密（可） | 処理所要時間（ミリ秒） |
| `line_no` | `integer` | 1 以上の整数 | `"42"` | `row_skipped` | 非機密（可） | エラーが発生した行番号 |
| `error_code` | `string` | `^E_[A-Z]{3}_[0-9]{3}$` | `"E_IMP_201"` | `row_skipped`, `file_failed`, `job_aborted` | 非機密（可） | セクション 4 で定義するエラーコード |

---

## 6. 出力サンプル

### 正常系（INFO）

```text
timestamp="2026-12-26T10:00:01.245Z" level="INFO" logger="batch.order_import" event="file_processed" message="ファイルの処理が完了しました" job_id="20261226-001" file_path="orders_20261226.csv" record_count="1500" duration_ms="342"
```

### 異常系（ERROR / 例外あり）

```text
timestamp="2026-12-26T10:00:02.018Z" level="ERROR" logger="batch.order_import" event="file_failed" message="ファイルの処理に失敗しました" error_type="FileNotFoundError" error_message="[Errno 2] No such file or directory: 'orders_missing.csv'" stacktrace="Traceback (most recent call last):\n  File \"import.py\", line 42, in process_file\n    ..." job_id="20261226-001" file_path="orders_missing.csv" error_code="E_IMP_201"
```

---

## 7. 運用時の代表的な調査コマンド例

実装後、運用担当者がすぐに調査できるよう代表的な検索コマンドを記載しておきます。

```bash
# 特定ジョブの全ログを追跡
rg 'job_id="20261226-001"' order_import.log

# 特定エラーコードの抽出
klp -g 'error_code~E_IMP_201' order_import.log

# ファイルごとの処理時間一覧を表示
klp -g 'event~file_processed' -k timestamp,file_path,record_count,duration_ms order_import.log
```

---

## 8. 自動検証項目（`specgen --strict --check`）

コードスキャンおよび CI チェック実行時に以下が自動検証されます。

- [ ] すべての `event` が `^[a-z][a-z0-9_]*$` を満たしている。
- [ ] すべての任意キーが `^[A-Za-z_][A-Za-z0-9_]*$` を満たし、予約キーと重複していない。
- [ ] コード内で使用されているすべての任意キーが、共通仕様ファイル（`log-spec.common.json`）または `# @log field` に定義されている。
- [ ] コード内で参照されているすべての `error_code` が、共通仕様ファイルまたは `# @log error` に定義されている。
- [ ] `sensitive: true` とマークされたキーがログ出力引数に含まれていない。
- [ ] 生成される仕様書 Markdown とリポジトリ上の仕様書に差分がない（CI で鮮度保証）。
