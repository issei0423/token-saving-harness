# AGENTS.md — token-saving-harness

このリポジトリで作業する人と AI（Claude Code・Codex・Copilot など）のための決まり。主張は「**常時読み込むものを小さくする**」。この文書も短く保ち、詳しいものはリンク先で読む。
返事・コード内のコメント・commit・PR・Issue は日本語で書く。

## 何のリポジトリか

Claude Code のトークンを節約するハーネス。決まりの文書（核＋呼ぶときだけ読む文書）・係の定義・使用率の見張りを置く。入れ方と使い方は `README.md`。

## 構成

| 場所 | 中身 |
| :-- | :-- |
| `core/graph.md` | 核。頭役が読む決まり。5,000 字以内 |
| `core/graph/` | 呼ぶときだけ読む文書（図・役・予算・許す操作・留守・状態） |
| `core/agents/` | 係 5 つ（thinker・executor・researcher・tester・verifier） |
| `core/budget.sh` | 使用率を見て `GO`／`STOP` を返す（中身は `budget.py`） |
| `statusline/`・`install.sh` | 使用率の保存・係の定義を `~/.claude/agents` へ写す |
| `token/`・`tests/` | 節約の決めと実測・テスト |

## コマンド

```
bash tests/run.sh                      # 全部のテスト（文書の点検・予算・statusline・install）
bash core/budget.sh 85 50              # 予算。最後の行が GO か STOP
```

## ブランチと PR

- 本線は `main`。直接 push しない。作業ブランチ（`<feat|fix|docs|chore>/<名前>`）から PR を出す。
- マージは merge commit。持ち主が決める。AI は任されていなければマージしない。
- commit は何をしたかを日本語の文で書く。PR は何を・なぜ・確かめたこと・確かめていないことを書き、`Closes #番号` で Issue とつなぐ。

## オーケストレーション（頭役と係）

役：頭役（メインのセッション。受ける・仕分ける・確かめる）／`thinker`（考えて点に割る）／`executor`（点を 1 つ実行）／`researcher`・`tester`（読むだけ・回すだけ。haiku）／`verifier`（指摘を原文で照合）。流れと許す操作は核にある。→ 読む：`core/graph.md`（核）、`core/graph/*.md`（要るものだけ）

- 係を出す前に `bash core/budget.sh 85 50` を見る。`GO` なら出し、`STOP` なら新しい点を出さない。
- 同時に出す係は 4 体まで。同じファイルを書く点は並べない。コードを直す係は worktree で。
- 係の報告は信じ切らず、差分とテストを頭役が見る。判断が要る・前提が崩れたら考える係へ戻す。

### 指揮所（`.orchestra/`）と実行セッション（`.orchestra-task.md`）がある場合

- 指揮所：メインで `/orch-*` を回す。分解・振り分け・共通変更・回収・統合・片付け。同時に 1 本。
- 実行セッション：`~/worktrees/<repo>/<タスクID>` で `/orch-work`。最初に `.orchestra-map.md`・`.orchestra-task.md` を読み、全体は調べない。カードの write 以外を変えない（要るなら完了報告の「共通変更依頼」へ）。終えたら commit し、カード末尾に完了報告。ボードと他のカードは触らない。
- 振り分け：共通ファイル→common（指揮所が先に main へ）／調査だけ→survey／小さい（30 分未満か 3 ファイル以下）→sub／大きく write が重ならない→session／依存あり→待ち。write が重なる仕事は並列にしない。実行セッションは既定 3 本まで。
- `.orchestra*` はコミットしない（`.git/info/exclude`）。

## このリポジトリで気をつけること

- 核（`core/graph.md`）は 5,000 字を越えない（`tests/check_docs.py` が見張る）。足したくなったら `core/graph/` へ。
- 文書は `@` で取り込まず、`Read` で開く。核に新しい文書を足すときは「→ 読む」の合図を付ける（合図の無い `core/graph/*.md` はテストが落とす）。
- 係の文書の頭には `name`・`description`・`tools`・`model` が要る。係は 5 つ。
- シェルの変数のすぐ後ろに日本語を書かない（`${x}` で囲む。macOS の bash 3.2 で落ちる）。
- 公開リポジトリ。個人名・メール・秘密・ホームの絶対パスを書かない（`~` を使う）。
