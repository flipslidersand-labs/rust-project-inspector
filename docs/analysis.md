# 分析: rust-project-inspector

- 更新日: 2026-12-27
- 対象: `a382153`
- 結論: 良い点は、10 種の検査と 3 形式の出力がそろうこと。弱点は、SARIF の行番号が常に 1 で、指摘の場所が分からないこと。

このファイルは、改修の前に読む指針と問題点の一覧です。数字の推移は [metrics.csv](metrics.csv)、リポの概要は [README](../README.md) にあります。コードとテストは動かしていません。書いてあるのは、リポの中身と GitHub の記録から言えることだけです。

## 指針

- 検査を足す・直すときは `crates/rpi-inspections/src/` で行い、`lib.rs` の `all()` に登録する。AST は `rpi-collect` が作ったものを使い、検査の中で読み直さない(`crates/rpi-core/src/lib.rs` の `SourceFile` の説明)。手順は `CONTRIBUTING.md` にある。
- 対象のコードは実行しない形を保つ。`cargo metadata` などの外部コマンドを変えるときは、README の「Untrusted repositories」の節を先に読み、挙動を変えたら同じ節も直す。
- `DESIGN.md` は当初の設計なので、そのまま仕様とみなさない。現状との差は「※実装差」の行にあるが、書き漏れがありうる。実装はコードと README で確かめる。

## 観点別の評価

| 観点 | 評価 | 根拠 |
|---|---|---|
| 出力の正確さ | 注意 | text・JSON・SARIF を出せて、2026-11-22 にも SARIF のパスの修正が続けて入った。だが本番のコードに `Location.span` を埋める箇所が無く、SARIF の `startLine` は常に 1 になる(R1) |
| 進み方 | 注意 | 本線の最後のコミットは 2026-11-23。その後に作られた PR 3 本(#173・#174・#175)は open のまま。一覧で見た 3 本のブランチの CI は成功(R2) |
| 文書と記録 | 注意 | README は 10 種の検査と設定キーを載せている。一方、Roadmap のリンクと `Cargo.toml` の `repository` は移る前の持ち主を指し、`CHANGELOG.md` の前書きは「#142 まで」のまま(R3) |

残すか、まとめるか、archive するかの判断材料(ここでは決めない)。

- 残す材料: 本線への最後の push(2026-11-23)では CI・Gitleaks・Structural Inspection の 3 本が成功している。`inspect.yml` は自分自身を検査している。
- まとめる材料: `DESIGN.md` は clippy や cargo-audit との住み分けを書いている。同じ役目の別のリポがあるかは未確認。
- archive の材料: 2026-11-30 より後の PR と CI の実行は、取得した一覧に無い。`CHANGELOG.md` によるとリリースのタグはまだ無い。外で使われているかは未確認。
- 決めるのに要る事実: このツールを今後使う予定と、crates.io への公開(#19 の題)を続けるかどうか。

open の Issue は 12 件。題から見て、#25(実行時間の表示)と #90(SARIF の uri の区切り)は対応が入っている可能性がある。`--verbose` と区切りをそろえる処理はある。ただし 2 件の本文は読んでいないので、閉じてよいかは未確認。

## 改善点

### R1 指摘に行番号を付ける

- 優先: 高
- 観点: 出力の正確さ
- 状態: 未着手
- 根拠: `crates/rpi-inspections/src/` に `span` を設定する箇所は無い。`crates/rpi-cli/src/render.rs` の 276 行は、`span` が無いと 1 を使う。`Cargo.toml` の `proc-macro2` は `span-locations` を有効にしていて、行番号は取れる設定になっている
- 直し方: まず `crates/rpi-inspections/src/complexity.rs` で、関数の開始行と終了行を `Location.span` に入れる(言語は Rust)。`unsafe-surface` は crate 単位の指摘なので、場所の持ち方を変えるかは別の PR で決める。ファイル単位の検査は 1 行目のままでよい
- 完了条件: 2 行目以降にある複雑な関数を検査すると SARIF の `startLine` がその関数の行になる、というテストがあり `cargo test --all` が通る
- Issue: #104

### R2 open の PR 3 本を片づける

- 優先: 中
- 観点: 進み方
- 状態: 未着手
- 根拠: PR 一覧で #173(2026-11-23 作成)・#174(11-24)・#175(11-30)が open。3 本の差分と本文は読んでいない
- 直し方: 1 本ずつ差分を読み、マージするか理由を書いて閉じる。#175 は題が「`cargo audit` の job を消して `cargo deny` にまとめる」なので、除外する advisory を `.cargo/audit.toml` で管理すると書いた `deny.toml` のコメントも合っているか確かめる
- 完了条件: `gh pr list -R flipslidersand-labs/rust-project-inspector --state open` に #173・#174・#175 が出ない
- Issue: なし

### R3 古くなった参照と前書きを直す

- 優先: 低
- 観点: 文書と記録
- 状態: 未着手
- 根拠: `README.md` の Status の節のリンクは `github.com/flipslidersand/rust-project-inspector` を指す。`CHANGELOG.md` の前書きは「#142 まで」だが、本文には #170 まで載っている。`Cargo.toml` の `repository` も移る前の持ち主で、これは PR #173 の題が扱っている
- 直し方: `README.md` のリンクを `flipslidersand-labs` に直し、`CHANGELOG.md` の前書きを実際の範囲に合わせる。`Cargo.toml` は #173 に任せ、同じ変更を重ねない
- 完了条件: `git grep -n 'github.com/flipslidersand/rust-project-inspector' -- README.md` が何も出さない。`CHANGELOG.md` の前書きの番号が本文の最大の番号と合う
- Issue: なし
