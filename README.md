# rust-project-inspector (`rpi`)

Release type: `library`

> **Spot structural drift across your entire Rust workspace — one command, one view.**
>
> **crate をまたいだ構造の歪みを、1コマンドで1枚にする。**

`clippy` sees lines. `cargo-audit` sees dependencies. Both focus on a single crate.
`rpi` diagnoses the **workspace as a whole**: it answers not "which line to fix" but **"which crate to tackle first."**

clippy は行を、cargo-audit は依存を見る。どれも単一 crate・単一関心。
`rpi` は **Rust workspace 全体を1つの生き物として診る**構造インスペクタで、
答えるのは「どの行を直すか」ではなく **「どの crate から手を付けるべきか」**。

## Install / インストール

Build from source and put the binary on your `PATH` (the binary is `target/release/rpi`).  
ソースからビルドし、バイナリを `PATH` に通す（バイナリは `target/release/rpi`）。

```bash
cargo build --release -p rpi-cli
export PATH="$PATH:$(pwd)/target/release"   # bash/zsh
```

## What it does / できること

`rpi inspect <workspace>` scans the workspace and ranks crates by risk score.  
`rpi inspect <workspace>` が workspace を走査し、crate をリスクスコア順にランキングする。

| Inspection | Detects / 検出 | Severity |
|---|---|---|
| `workspace-graph` | Cyclic dependencies (Tarjan SCC) · orphan crates / crate 間の循環依存・孤立 crate | Error (cycle / 循環) · Info (orphan / 孤立) |
| `module-size` | Oversized files (LOC threshold) / 肥大ファイル（LOC 閾値超） | Warn |
| `unsafe-surface` | `unsafe` count and density (per kLOC) / crate 別 unsafe 件数と密度 | Warn (over threshold / 閾値超) · Info (otherwise / 閾値以下) |
| `pub-surface` | Public API surface area per crate / crate 別の公開 API 表面積 | Warn (over threshold / 閾値超) · Info (otherwise / 閾値以下) |
| `test-gap` | Crates with no tests / テストを持たない crate | Warn |
| `dep-hygiene` | Declared-but-unused dependencies (approximate) · one crate resolved to multiple versions / 未使用の宣言依存（近似）・同一 crate の複数バージョン解決 | Warn |
| `coupling` | Files importing many distinct crate roots ("God module") / 依存先 crate 数が多いファイル（高結合 "God module"） | Warn |
| `audit-bridge` | RustSec advisories from `cargo audit` (needs `--audit`) / `cargo audit` の RustSec アドバイザリ（`--audit` 必須） | Error |
| `complexity` | Functions with high cyclomatic complexity (AST approximation) / 循環的複雑度が高い関数（AST 近似） | Warn |
| `churn-hotspot` | Files that are both frequently changed in git and complex / git 変更回数が多く、かつ複雑なファイル | Warn |

## Usage / 使い方

```bash
rpi inspect .                        # text output / カレント workspace を text 出力
rpi inspect /path/to/ws              # separate workspace / 別 workspace
rpi inspect . --format json          # machine-readable / 機械可読
rpi inspect . --format sarif         # GitHub Code Scanning upload / Code Scanning 用
rpi inspect . --fail-on warn         # exit 1 on warn+ (CI gate) / warn 以上があれば exit 1
rpi inspect . --fail-on error        # exit 1 on error only / error があるときだけ exit 1
rpi inspect . --audit                # run cargo-audit, enable audit-bridge / cargo-audit を実行し audit-bridge を有効化
rpi inspect . --baseline prior.json  # compare with a saved JSON report, print trend to stderr / 保存済み JSON と比較し trend を stderr に出力
rpi inspect . --verbose              # collect + per-inspection timing on stderr / collect と各 inspection の所要時間を stderr に出力
rpi inspect . --summary              # add severity counts and top inspections/crates (text: appended, json: `summary` key, sarif: stderr) / 件数・上位 inspection・リスク上位 crate の集計を追加(text は末尾、json は `summary` キー、sarif は stderr)
```

`--audit` requires [`cargo-audit`](https://crates.io/crates/cargo-audit): `cargo install cargo-audit`. Without it, `audit-bridge` reports nothing (no error is raised).  
`--audit` には [`cargo-audit`](https://crates.io/crates/cargo-audit) が必要: `cargo install cargo-audit`。未インストールの場合、`audit-bridge` は何も報告しない（エラーにもならない）。

Sample output / 出力例:

```
  crate risk (score = 100·err + 10·warn + 1·info):
    score  err warn info  crate
       42    0    4    2  fluxion-core
       42    0    4    2  fluxion-host
       31    0    3    1  fluxion-cli
```

## Configuration / 設定 (`rpi.toml`)

Place in workspace root to override thresholds.  
workspace ルートに置くと閾値を上書きできる（未指定キーは既定値）。  
Unknown keys (e.g. typos) are reported as a warning on stderr and ignored; known keys still apply.  
未知のキー（typo 等）は stderr に警告を出して無視し、既知キーはそのまま適用される。

| Key / キー | Default / 既定値 | Used by / 使用先 | Meaning / 意味 |
|---|---|---|---|
| `module_size_loc` | `300` | `module-size` | File LOC above this is flagged / ファイル LOC がこれを超えると警告 |
| `pub_surface_warn` | `50` | `pub-surface` | Public items per crate above this is flagged / crate あたり pub item 数がこれを超えると警告 |
| `unsafe_density_warn` | `5.0` | `unsafe-surface` | `unsafe` items per kLOC above this is flagged / unsafe 件数 / kLOC がこれを超えると警告 |
| `coupling_warn` | `20` | `coupling` | Distinct crate roots imported by one file above this is flagged / 1ファイルが import する crate 数がこれを超えると警告 |
| `complexity_warn` | `10` | `complexity`, `churn-hotspot` | Function cyclomatic complexity above this is flagged; `churn-hotspot` also requires file total complexity above this / 関数の循環的複雑度がこれを超えると警告。`churn-hotspot` ではファイル合計複雑度にも適用 |
| `churn_warn` | `5` | `churn-hotspot` | Git change count at or above this (and complexity above `complexity_warn`) is flagged / git 変更回数がこれ以上（かつ複雑度が `complexity_warn` 超）で警告 |
| `churn_git_timeout_secs` | `30` | `churn-hotspot` | Max seconds for `git log`; `churn-hotspot` is skipped on timeout / `git log` の最大実行秒数（超過時は `churn-hotspot` をスキップ） |
| `parse_isolation` | `true` | (collection) | Parse each `.rs` file in a child process first, so input that aborts the parser skips only that file with a warning / 各 `.rs` を先に子プロセスで判定し、パーサを異常終了させる入力ではそのファイルだけを警告付きでスキップ |
| `parse_memory_limit_mb` | `4096` | (collection) | Address-space limit (`RLIMIT_AS`, MiB) of that child; `0` = no limit. Unix only; other platforms run the child without a limit / 子プロセスのアドレス空間上限(MiB)。`0` で無制限。unix のみ(他 OS は上限なし) |

```toml
module_size_loc = 300       # LOC warning threshold / ファイル LOC 警告閾値
pub_surface_warn = 50       # public items warning threshold / pub item 警告閾値
unsafe_density_warn = 5.0   # unsafe/kLOC warning threshold / 警告閾値
coupling_warn = 20          # imported crate roots per file / ファイルあたり import crate 数
complexity_warn = 10        # cyclomatic complexity per function / 関数の循環的複雑度
churn_warn = 5              # git changes per file / ファイルの git 変更回数
churn_git_timeout_secs = 30 # max seconds for git log; churn-hotspot skipped on timeout / git log の最大実行秒数（超過時は churn-hotspot をスキップ）
parse_isolation = true        # parse in a child process / 子プロセスでパース
parse_memory_limit_mb = 4096  # child address-space limit in MiB, 0 = none (unix) / 子の上限(MiB)、0 で無制限(unix)
```

### Exit codes / 終了コード

| Code | Meaning / 意味 |
|------|----------------|
| `0` | Success (no `--fail-on` hit) / 成功（`--fail-on` に該当なし） |
| `1` | `--fail-on` threshold exceeded / `--fail-on` の閾値超過 |
| `2` | Collection or other failure (e.g. path not found) / 収集失敗などの実行エラー（例: パスが存在しない） |

## CI Integration / CI 連携

[`.github/workflows/inspect.yml`](.github/workflows/inspect.yml) uploads SARIF to GitHub Code Scanning.
Use `--fail-on warn` to gate PRs.

`rpi inspect . --format sarif` の結果を GitHub Code Scanning にアップロードする。PR ゲートにするなら `--fail-on warn` を使う。

### Trend monitoring / trend 監視 (`--baseline`)

Save a JSON report, then compare the next run against it. The regression / improvement summary goes to stderr, so JSON/SARIF on stdout stays clean.  
JSON レポートを保存しておき、次回の実行と比較する。regression / improvement の要約は stderr に出るので、stdout の JSON/SARIF は汚れない。

JSON `workspace.root` is always `.` (no absolute path in the output), `findings[].location.file` is workspace-relative (absolute only outside the root); SARIF URIs for files outside the workspace root stay absolute and trigger one stderr warning.  
JSON の `workspace.root` は常に `.`(絶対パスを出さない)。`findings[].location.file` は root 配下なら相対パス(root 外のみ絶対)。workspace root 外のファイルの SARIF URI は絶対パスのままで、stderr に警告を 1 回出す。

```bash
rpi inspect . --format json > prior.json    # save a baseline / ベースライン保存
rpi inspect . --baseline prior.json         # compare / 比較
```

## Untrusted repositories / 信頼できないリポジトリの検査

`rpi inspect` は対象を静的に読む(ビルドスクリプトや対象のコードは実行しない)。`cargo metadata` と `--audit` の `cargo-audit` だけは外部コマンドとして動くため、次のとおり対象側の設定が実行に影響しないようにしている。

- `cargo metadata` は対象外の作業ディレクトリ(unix では `/`。`/tmp` は他者が書けるため使わない)から `--manifest-path` で呼ぶ。対象の `.cargo/config.toml`(`build.rustc` 等)と `rust-toolchain.toml` は読まれない。
- `cargo metadata` は `--frozen`(`Cargo.lock` を書き換えず、ネットワークにも出ない)で呼ぶ。`Cargo.lock` が無い・古い対象では失敗するため、stderr に警告して通常の呼び出しに戻し、終了後に対象の `Cargo.lock` を元の状態(無ければ削除)へ戻す。 / `cargo metadata` runs with `--frozen` (no lock writes, no network). If the target's `Cargo.lock` is missing or stale it warns on stderr, retries without it, and then restores the original `Cargo.lock` state.
- `--audit` は `cargo audit` ではなく `cargo-audit` を直接、対象外の作業ディレクトリで `--file <対象>/Cargo.lock` 付きで呼ぶ。対象の `[alias]` で上書きされない。
- `Cargo.lock` が無い対象の `--audit` はスキップする(cargo-audit に作らせない)。
- `git rev-parse`(10 秒・出力 1 MiB)と `cargo-audit`(120 秒・出力 64 MiB)はタイムアウトと出力上限付きで呼ぶ。超過すると子プロセスを止め、`git rev-parse` はルートへフォールバックし、`cargo-audit` は stderr に警告して指摘なしで続行する。 / `git rev-parse` (10 s, 1 MiB) and `cargo-audit` (120 s, 64 MiB) run with a timeout and an output cap. On a breach the child is killed; `git rev-parse` falls back to the root and `cargo-audit` warns on stderr and continues with no findings.
- 副作用: 対象側の `.cargo/audit.toml`(ignore 一覧)は読まれず、報告件数が増えることがある。対象側の `.cargo/config.toml` に依存する設定(ベンダリング、独自 registry など)は反映されず、`cargo metadata` が失敗することがある。
- パースは既定で子プロセス(`rpi parse-worker`)に隔離される(`parse_isolation`)。`syn` を abort させる入力・無限ブロック(FIFO 等)・メモリ過大消費(unix: `parse_memory_limit_mb`、既定 4096 MiB のアドレス空間上限)は、そのファイルだけを警告付きでスキップする。非 unix ではメモリ上限はかからない(Windows 対応 #90 との関係は未確認)。 / Parsing runs in a child process by default; abort, hang or over-memory input skips only that file with a warning. The memory limit is unix-only.
- 既知の制限: 子が「解析可能」と判定した後に親が同じファイルを再度パースするため、その間にファイルが差し替わると子の確認を経ていない内容を親が読む(TOCTOU)。隔離は競合する書き込み者に対する保証ではない。非 UTF-8 のパスは、隔離時は警告付きでスキップされる(`parse_isolation = false` の `collect` では解析される)。`rpi.toml` は検査対象側のファイルなので、対象が `parse_isolation = false` と書けば隔離は外れる。 / Known limits: a file swapped after the child approved it is parsed by the parent unchecked (TOCTOU); non-UTF-8 paths are skipped with a warning when isolated; `rpi.toml` comes from the target, which can switch isolation off.

それでも信頼できない対象は、コンテナ等の隔離環境で実行すること。

## Design / 設計

See [`DESIGN.md`](DESIGN.md). 4-crate workspace: `rpi-core` / `rpi-collect` / `rpi-inspections` / `rpi-cli`.
Parses AST once with `syn` and shares it across all inspections — no nightly toolchain required.

詳細は [`DESIGN.md`](DESIGN.md)。syn で AST を1回だけパースし全 inspection で共有。型解決が要る分析は近似（nightly 不要）。

Changes are listed in [`CHANGELOG.md`](CHANGELOG.md). / 変更履歴は [`CHANGELOG.md`](CHANGELOG.md)。

## Status / ステータス

All 10 inspections are implemented. Roadmap: [epic #1](https://github.com/flipslidersand/rust-project-inspector/issues/1).  
全 10 inspection 実装済み。ロードマップは [epic #1](https://github.com/flipslidersand/rust-project-inspector/issues/1)。

## Analysis / 分析

- [Analysis](docs/analysis.md) (Japanese): guidelines for changes, assessment, and improvements / 改修の指針・観点別の評価・改善点
- [Metrics](docs/metrics.csv): weekly commits, pull requests, and issues / 週ごとのコミット・PR・Issue など

## License

MIT


## 設計判断 / Architecture decisions

[ADR 一覧](docs/adr/README.md) — 設計判断、根拠資料、未決定事項。
