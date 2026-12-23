# SETUP — テンプレートから新規プロジェクトを生成する

> このファイルはテンプレート専用。**生成したプロジェクトでは最後にこのファイルと example 一式を削除する**（手順 8）。

## 0. 前提ツール

[README.md](README.md)「前提ツール」の表を参照し、各確認コマンドが通ることを確かめる。

jarl は同節の手順で CLI を別途導入し、`jarl --version` が CI と同じ `jarl 0.7.1` を返すことを確認する。VS Code / Positron の推奨拡張を入れるだけでは CLI の導入・版固定は完了しない。テンプレート複製後、生成先のルートで `jarl check .` が通ることも確認する。

## 1. テンプレートを複製（`.git` を含めない）

`cp -r` はテンプレートの `.git/` を巻き込み、生成先の履歴と衝突するため**使わない**。次のいずれかを使う。

```bash
# 方法 A: rsync（推奨。.git と生成物を除外）
# rsync は未コミットの変更も複製する。先に出力が空であることを確認する
# （変更があると、手順 2 で記録する版と複製した中身が食い違う）
git -C research-project-template status --porcelain
rsync -a \
  --exclude='.git' --exclude='renv' --exclude='renv.lock' \
  --exclude='_targets' --exclude='.quarto' \
  research-project-template/ {{PROJECT_SLUG}}/

# 方法 B: git archive（コミット済みツリーのみを展開）
git -C research-project-template archive HEAD | tar -x -C {{PROJECT_SLUG}}/

# 方法 C: GitHub の "Use this template"（履歴を引き継がない新規 repo）
```

## 2. プレースホルダを置換

以下のプレースホルダを全ファイルで置換する。

| プレースホルダ | 意味 |
|---|---|
| `{{PROJECT_NAME}}` | 人間可読のプロジェクト名 |
| `{{PROJECT_SLUG}}` | ディレクトリ / repo 名 |
| `{{PROJECT_DESCRIPTION}}` | 1–2 行の概要 |
| `{{GITHUB_REPO}}` | `owner/repo` |
| `{{CONTACT_EMAIL}}` | 連絡先メール |
| `{{DATE}}` | 作成日（JST、`TZ=Asia/Tokyo date '+%Y-%m-%d'`） |
| `{{TEMPLATE_VERSION}}` | 生成元テンプレートの版タグ（下記のコマンドで取得） |

置換対象ファイル: `AGENTS.md`, `README.md`, `TODO.md`, `Renviron.example`, `.template-version`, `memory/*.md`, `notes/example-note.qmd`。

`{{TEMPLATE_VERSION}}` の値はテンプレート側で取得する。生成元をこの値で特定できるようにするため、**複製したのと同じ時点から取る**:

```bash
# 方法 A・B（手元の作業ツリーから複製した場合）
# HEAD にタグがあればタグを、無ければコミットを 1 行だけ出す（compare リンクは SHA でも動く）
git -C research-project-template describe --tags --exact-match 2>/dev/null \
  || git -C research-project-template rev-parse --short HEAD

# 方法 C（"Use this template"。手元に作業ツリーが無い）
gh api repos/uribo/research-project-template/commits/main --jq '.sha[0:7]'
```

方法 C の値は生成した時点ではなく**実行した時点**の `main` を指すので、厳密ではない。生成の直後に実行し、その間にテンプレートへ push が無かったことを確かめる（`gh api repos/uribo/research-project-template/commits/main --jq '.commit.committer.date'` が生成時刻より前なら一致している）。版を厳密に残したいときは方法 A・B を使う。

`--abbrev=0`（直近のタグ）は使わない。テンプレートの HEAD がタグより先に進んでいると、実際に複製した内容より**古い版を記録**し、既に持っている変更が差分に出る。

この値は `.template-version`（1 行のテキストファイル）と README 冒頭の `template` バッジに入り、バッジは「生成後にテンプレートへ入った変更」の差分へリンクする。取り込みは任意。運用は [README.md](README.md) を参照。

`Renviron.example` は先頭ドットなしで同梱している。手順 5 の前に `cp Renviron.example .Renviron` でコピーし、実値を記入する（`.Renviron` は gitignore 済み）。

**このコピーは秘密情報が無くても必須**。`Renviron.example` は `LC_COLLATE=C` を含んでおり、これが照合順序固定の主たる層だから（`.Rprofile` の設定は起動時しか守れない。理由は [docs/locale-pinning.md](docs/locale-pinning.md)）。コピー後に確認する:

```bash
Rscript -e 'Sys.getlocale("LC_COLLATE")'   # "C" と出ること
```

Claude Code と Codex の通常セッションでは `.Renviron` を自動ロードしない。Claude Code は `.claude/settings.json`、Codex は `.codex/config.toml` で `R_ENVIRON_USER=/dev/null` を設定し、Codex はさらに秘密らしい名前の環境変数を子プロセスへ継承しない。認証が必要な取得処理は、必要な変数を確認したうえでセッション単位・コマンド単位に明示的に有効化する。

なお R は `./.Renviron` を *user* Renviron として扱うため、`R_ENVIRON_USER=/dev/null` は**プロジェクトの `.Renviron` も無効化する**。そのためエージェント設定側にも `LC_COLLATE=C` を置いてある（両ファイルの該当行を消さないこと）。

置換後、残存がないか確認する（`SETUP.md` 自身はプレースホルダの説明を含むため除外。手順 8 で削除する）。`.template-version` は隠しファイルなので `--hidden` が要る（付けないと未置換のまま静かに通る）:

```bash
rg --hidden '\{\{[A-Z_]+\}\}' --glob '!SETUP.md' --glob '!.git' . || echo "no placeholders remaining"
```

## 3. プロジェクト固有の記入

- `README.md`: 冒頭のコメントアウトされた静的バッジ雛形（助成・期間・Obsidian）から必要なものを有効化し、残りは削除する。Obsidian バッジは著者マシン固有の vault を指すため、共同研究者と共有するリポジトリでは有効化しない
- `AGENTS.md`: データソース表・コミット scope 表を記入。冒頭の注記 2 行（「テンプレート利用者へ」「テンプレート保守者へ」）と、「エージェント固有の規約 > Codex」にある `Template maintainers only` の注記を削除。不要なら Appendix（Author-local workflow）も削除
- `CLAUDE.md`: 1 行目の `@AGENTS.md` は残す。Skills の一覧をプロジェクトで使うものに差し替える。作者の環境では skill の実体は conf-macos にあり、`deploy/manifest.tsv` にこのプロジェクトの行（`verify` など）を足して `deploy/deploy.sh --apply` で配備する
- `AGENTS.md`「検証手順」: `verify` skill が最初に読む。プロジェクト固有のコマンドと注意を記入
- `TODO.md`: Go/No-go ゲートの `Threshold` ほか固定欄、Phase 表を記入

## 4. renv の初期化

```bash
# コード走査（renv::dependencies()）で library() / pkg::fun() から依存を解決
Rscript -e 'renv::init()'
# 追加パッケージを入れたら
Rscript -e 'renv::snapshot()'
```

依存マニフェスト（`DESCRIPTION`）は使わない。名前空間プレフィックス規約（`dplyr::filter()` 等）に従っていれば依存は自動検出される。詳細は `AGENTS.md`「R パッケージ管理（renv）」を参照。

## 5. バージョン管理の初期化

```bash
git init
git add -A
git commit -m "chore: initialize project from research-project-template"
# 必要なら jj colocated 化: jj git init --colocate
```

### 5.1 git hooks の有効化（renv.lock レビューゲート）

git hooks はクローンで配布されないため、**クローン（メンバー）ごとに一度**有効化する:

```bash
git config core.hooksPath .githooks
```

有効化すると、`renv.lock` を含むコミットの直前に `.githooks/pre-commit` がパッケージ単位の差分（追加・削除・版変更）を表示し、`y/N` の確認を求める。`.Rprofile` の `renv.config.auto.snapshot = TRUE` により lockfile は明示的な `renv::snapshot()` なしに変化しうるため、意図しない依存変更のコミット混入をここで検知する。

- 中断した場合は renv.lock を unstage するか、意図的な変更なら再コミットで `y` を選ぶ
- 一度だけ迂回する明示的な逃げ道: `git commit --no-verify`
- TTY が無い環境（CI・一部 GUI クライアント）では差分表示のみで通過する（ハングさせない）
- **二層構成**: Claude Code 経由のコミットは `.claude/settings.json` の PreToolUse hook が承認ダイアログで同じ差分レビューを課す。この git hook はターミナルからの人間のコミットを対象とする補完層

同じ二層構成で、`AGENTS.md` が Codex の 32 KiB 上限（`project_doc_max_bytes`）を超えていないかも検査する（手動実行は `sh tools/check-instructions-size.sh`）。超過分は警告なく切り捨てられるため、hook で fail-loud にしてある。

### 5.2 `.vscode/` の追跡方針

作者のグローバル gitignore（`~/.config/git/ignore`）は `.vscode` を無視するが、本テンプレートでは例外として意図的に git 追跡する（`.gitignore` の `!.vscode/` で再包含）。テンプレートの目的が規約の伝播であり、内容がワークフロー設定（air/jarl/Quarto の formatOnSave・推奨拡張）に限られるため。テーマ・フォント等の個人的好みは置かない。

## 6. CI の有効化

`.github/workflows/R-check.yaml` は `renv.lock` の有無を自分で見て振る舞いを変えるので、**採用時に編集する必要は無い**。

| | 依存の解決 | R のバージョン |
|---|---|---|
| `renv.lock` あり | `setup-renv` で `renv::restore()`（`RENV_CONFIG_PAK_ENABLED=TRUE` によりシステム要件も pak が解決） | lockfile の記録値（`r-version: "renv"`） |
| `renv.lock` なし | コード走査（`renv::dependencies()`）+ pak | テンプレート既定 |

以前はこの切り替えを「任意の手動ステップ」としていたが、実際に見落とされた。2026-08-20 時点で生成先 5 件のうち 3 件が `renv.lock` を持ちながら CI では最新版を入れており、3 件が lockfile と無関係な R バージョンを固定していた。**CI は緑のまま、プロジェクトが使っていない環境をテストしていた**。忘れようのない仕組みのほうが、判断に委ねるより価値が高いと判断した。

Quarto CLI も CI で導入する。`tarchetypes::tar_quarto()` は構築時に `quarto inspect` を呼ぶため、CLI が無いと当該ターゲットが DAG から外れ、`tar_validate()` が本番より小さいパイプラインを検証してしまう。`_targets.R` は外したターゲット数とパスを `message()` で報告するので**ローカルでは気づける**が、CI は無人で走るうえ緑のログを誰も読まないため、報告に頼らず CLI を入れて DAG を欠けさせない。

`.github/workflows/renv-update.yaml` は日次（JST 早朝）に起動するが、`gate` ジョブがリポジトリ名のハッシュから割り当てた **週 1 回の曜日にのみ**更新を実行する（手動 `workflow_dispatch` は常に実行）。これにより、このテンプレートから作成した複数プロジェクトの renv-update PR が同じ曜日に一斉発火せず、レビュー負荷が週内に分散する。下流プロジェクトがまだ `renv.lock` を採用していない場合は何もせず終了し、更新差分がある場合だけ `automation/renv-update` ブランチを作成・更新して PR を開く。`renv` 自身の更新で `renv/activate.R` が変わる場合も同じ PR に含める。`renv::snapshot()` は下流プロジェクトの `snapshot.type` に従うため、PR ではパッケージ削除も含めて確認する。`_targets.R` や `tests/testthat.R` が無いプロジェクトでは該当 validation を skip する。なお `GITHUB_TOKEN` が作成・更新した PR は、通常の push や PAT 由来の PR と異なり別 workflow を追加起動しない点に注意する。

**`renv-update` を機能させるには、リポジトリ設定で Actions の PR 作成を許可する必要がある**（手順は [README.md](README.md)「CI > 初回に必要なリポジトリ設定」。SETUP.md は手順 8 で削除するため、恒久的な記述は README 側に置いている）。この設定を忘れると、`renv.lock` を採用してから最初の割当曜日まで失敗が表面化しない。**生成直後にここで済ませる**。

## 7. 動作確認

```bash
Rscript -e 'targets::tar_validate()'
Rscript -e 'targets::tar_make()'   # Quarto ターゲットは Quarto CLI がある場合のみ実行される
Rscript tests/testthat.R
```

## 8. example とこのファイルを削除

テンプレート同梱の動作確認用 example を削除・置換する:

```bash
git rm -r data-raw/example notes/example-note.qmd tests/testthat/test-example.R \
  tests/testthat/test-reproducibility.R
# R/example_functions.R は自分の関数に置き換える
git rm SETUP.md
```

`R/example_functions.R` は自プロジェクトの関数に置き換え、`_targets.R` の example ターゲットを実タスクに差し替える。

残すもの・書き換えるもの:

- `R/data_provenance.R`（`verify_provenance()`）は汎用ヘルパー。**残す**。凍結データを使わないプロジェクトでは削除してよい
- `R/input_guards.R` と `tests/testthat/test-input-guards.R` は汎用ヘルパーとその既知答えテスト。**残す**（example 依存なし）。入力の不在が空の結果に化けるのを止める層で、詳細は [docs/data-integrity.md](docs/data-integrity.md)。外部取得をしないプロジェクトでは `new_fetch_result()` / `summarise_fetch_results()` だけ削除してもよいが、`require_input_dir()` / `list_input_files()` はディレクトリ読み込みがある限り有用
- `_dependencies.R` は **残す**。YAML からしか参照されないパッケージの唯一の宣言経路（現在は `notes/_metadata.yml` の `dev: ragg_png` に対する `ragg`）。`notes/` の図描画をやめて `dev` キーを外す場合のみ該当行を削除する。**このファイルを source しない・`R/` に移動しない**
- `R/plot_theme.R`（`theme_note()` / `note_figure_pair()`）、`notes/callouts.scss`、`tests/testthat/test-plot-theme.R` は、ノートの配色（`notes/_brand.yml`）を図と callout に通す仕組み。**残す**。example の図（`plot_example_body_mass()` と `example_body_mass_figs` ターゲット）は example と一緒に消す。ggplot2 4.0 以上が前提。`_brand.yml` を外すなら 3 ファイルとも消し、`notes/_metadata.yml` の `theme:` と `_targets.R` の `extra_files` も外す（テストは `_brand.yml` を読むので、残すと落ちる）
- `data-raw/PROVENANCE.md` は example 行を削除し、自分の生データの manifest を記入する
- `TODO.md` は末尾の「テンプレート保守メモ」節を**丸ごと削除する**。テンプレート自身の配布台帳であり、生成先には無関係
- `tests/testthat/test-data-provenance.R` はヘルパーを残すなら残す
- `tests/testthat/test-reproducibility.R` は example 専用なので削除し、**自プロジェクト版の数値 sentinel に置き換える**。パイプラインの主要導出値（サンプルサイズ・係数・要約統計）を許容誤差でピン留めし、commit 済みの小さな fixture（本番データが gitignored / 再配布不可なら合成データ）に対して検証する。この sentinel は `tests/testthat.R` 経由で renv-update workflow の tests ステップでも走り、パッケージ更新による数値 drift を fail-loud で捕捉する（`tar_validate()` は DAG 構造しか見ず、targets はパッケージ版を cue に含めないため、この層が再現性検証の実体になる）
