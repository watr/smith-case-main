---
name: git-commit
description: "Use when preparing or splitting git commits, staging changes, writing commit messages, verifying commit signatures, or checking commits before a push."
---

# Git commit workflow

commit の変更範囲を整理し、ローカルでは署名なしで作業を進め、push 前に未反映 commit の内容をレビューし、署名要件を確認する。commit の依頼だけで push や tag 作成まで行わない。すでに依頼された操作は、追加の承認を挟まず進める。

## 基本方針

- commit は個別の指示を待たず、依頼された作業の意味のある区切りで適宜実施する。変更範囲と必要な検証を確認してから commit し、無関係な既存の変更は含めない。ユーザーが commit の保留を指定した場合は従う。
- ローカル commit は署名不要とし、通常は `git commit --no-gpg-sign` を使う。自動署名設定があっても、鍵の認証待ちで Agent の作業を止めない。永続的な Git 設定は変更しない。
- push する commit は原則として署名済みで検証可能にする。ただし、ユーザーの明示的な指示、または適用されるドキュメントに署名なしでの push を許可する記述があれば、その範囲で例外を認める。ローカル commit の署名省略だけを許可する記述は push の例外と解釈しない。
- commit メッセージは変更内容を記録する。作成に使った AI / Agent / ツール名や、AI の使用・生成を示す記述、作成者としての trailer を追加しない。
- 変更対象そのものの製品名・設定名は、内容の説明に必要なら記載する。
- 既存の変更を勝手に破棄・退避・unstage しない。履歴の書き換えは依頼範囲に含まれる場合だけ行う。

## 変更範囲と分割

1. `git status --short --branch` で現在の branch と変更を確認する。version 指定の作業は対象 version の branch 上で行う。切り替えに既存の変更が支障となる場合は、勝手に破棄しない。
2. `git diff` と `git diff --cached` を確認する。未追跡ファイルは内容も読み、依頼対象と既存の変更を区別する。既存の staged 変更を今回の commit に含めてよいか不明なら、範囲を確認する。
3. 独立して説明・取り消しできる目的ごとに commit を分ける。同じ変更に必要な実装・テスト・lockfile などはまとめ、ファイルの種類だけで分割しない。
4. `git add -- <path>...` で対象を明示する。同じファイルに別目的の変更が混在する場合は hunk 単位で stage する。`git add .`、`git add -A`、`git commit -a` で無関係な変更を巻き込まない。
5. stage 後に `git diff --cached --stat` と `git diff --cached` で、実際に commit される全差分を確認する。生成物・lockfile・画像なども意図した内容か確認する。
6. 変更に応じた build / test / lint と repository の必須チェックを行う。文書だけの変更に無関係な build は要求しない。未実施・失敗した検証は最終報告で明記する。

## Commit メッセージ

- repository の規約とユーザーの指定を優先し、基本は短い English の imperative subject にする。
- `Add ...` / `Remove ...` / `Fix ...` / `Update ...` / `Switch ...` などで、何が変わったかを具体的に示す。
- 後から会話履歴なしで commit を振り返り、squash・分割・並べ替えなどを判断できる情報を残す。件名は要約、body は背景と判断の記録に使い、単なるファイル一覧や差分の言い換えで済ませない。
- body には変更の目的・背景、主な変更内容と挙動の違い、採用した判断と理由、実施した検証と結果を記載する。未検証・失敗した項目があれば、その理由も残す。変更の規模に応じて簡潔にまとめ、空の定型欄は作らない。
- 他の commit への依存、暫定対応、既知の制約、残作業がある場合は明記する。関連する issue や仕様があれば参照を添え、履歴改変で SHA が変わっても関係が分かるよう変更内容も説明する。
- 小さな変更でも、後から整理するための文脈を省略しない。推測した理由や実施していない検証を書かず、確認できた事実を残す。
- 複数行のメッセージは一時ファイルに書き、`git commit --no-gpg-sign -F <message-file>` で渡す。シェルの展開で本文が変わらないようにする。

例:

- `Add commit signature verification to pre-push hook`
- `Remove unused zsh helpers`
- `Fix null handling in payment service`

`Fix`、`Update files` のような曖昧な件名や、`Apply AI changes`、`Update code with Cursor` のような作成手段の記載は避ける。

## ローカル commit の作成

- commit を作成したら `git show --stat --oneline HEAD` と `git status --short` で内容と残りの変更を確認する。署名検証はローカル作業の完了条件にしない。
- ローカルでの署名を明示的に依頼された場合は `git commit -S` を使い、`git verify-commit HEAD` で検証する。
- commit や hook の失敗後は、HEAD と index の状態を確認してから再試行する。`--no-verify` で無関係なチェックを回避しない。

## Push 前の確認

push を依頼された場合に行う。

1. remote、送信元 ref、送信先 ref を確認する。upstream と push 先が同じとは限らないので、引数なしの push 先を推測しない。
2. 署名なしでの push を許可する明示的な指示や、適用されるドキュメントの記述を確認する。例外があれば根拠と対象範囲を把握し、その範囲では未署名を理由に作業を止めず、署名の追加・検証を必須にしない。署名済み commit の検証失敗は、未署名の許可だけで無視しない。
3. 対象 remote の情報を更新し、送信先 branch がある場合は `git rev-list <remote-tip>..<local-tip>` で到達可能性の差を列挙する。merge で取り込んだ commit も含める。複数 ref を送る場合は各 ref を確認する。新規 branch では取得済みの remote refs と比較し、remote に存在しない commit を列挙する。比較基準を確定できない場合は、対象 tip から到達する全 commit を対象とする。
4. 列挙した未反映 commit 全件について、下記「未反映 commit のレビュー」を実施する。署名なしの push が許可されていても、このレビューは省略しない。
5. 例外対象外の未署名 commit には push 前に署名を付ける。今回の作業で作成した未公開 commit は、push 準備として内容・メッセージ・分割を保持して署名し直してよい。署名の追加は SHA と子孫 commit を変えるため、既存・共有済みの履歴や他者の commit を勝手に amend / rebase しない。merge を含む場合はトポロジーも保持する。
6. 署名が必要な各 SHA に `git verify-commit <sha>` を実行し、成功を確認する。署名の存在だけでは検証済みとしない。未署名が残るか検証に失敗した場合は push を止め、該当 SHA と理由を報告する。明示的な例外なしに未署名 push へ切り替えない。
7. repository に署名検証用 pre-push hook がある場合は、内容と現在の `core.hooksPath` を確認し、repository の setup 手順で有効化する。例外を適用する場合は、hook が提供する署名チェック限定の例外手段を使う。無関係なチェックまで無効化せず、例外手段がなければ競合を報告する。
8. 検証した ref を明示して push する。署名の追加などで ref が変わった場合は、対象を列挙し直して確認する。内容が変わった場合はレビューもやり直す。

署名に失敗した場合は、未署名と検証環境の問題を区別する。`git config --show-origin --get <key>` で `gpg.format`、`user.signingkey`、`commit.gpgsign`、SSH 署名なら `gpg.ssh.allowedSignersFile` を確認する。秘密鍵を表示せず、検証を通すためだけに未知の鍵を信頼しない。署名が必要な push ができなくても、進められるローカル作業は継続する。

### 未反映 commit のレビュー

- 作業ツリーや最終的な差分だけでなく、送信する各 commit のメッセージ・変更ファイル一覧・差分を確認する。変更の意図、誤変更や不具合、必要な検証が行われているかをレビューする。
- 特に追加ファイルを重点確認する。`git show --format=fuller --name-status <sha>` などで一覧を取り、追加・コピー・改名先を含め、commit 内の実際の内容と用途を確認する。既存ファイルへの機密情報の追記も対象にする。
- 秘密鍵・認証情報・実値入りの環境設定、個人情報や内部データ、ローカル専用設定、ログ・一時ファイル・キャッシュ、不要な生成物・依存物・大容量バイナリ、依頼外のファイルが混入していないか確認する。名前だけで禁止と判断せず、repository の用途と方針に照らして push の必要性を判断する。バイナリは種類・サイズと適切な閲覧手段で内容を確認する。
- 途中の commit で追加され、後続で削除されたファイルも履歴として送信されるため確認する。merge commit は親との差分も確認し、通常の表示で差分が省略されてもレビュー済みとしない。初回 commit は全ファイルを追加として扱う。
- **問題が見つかったら push を止め、ユーザーへの報告の冒頭に「重要: push 前レビューで問題を検出」と太字で示す。** 該当 commit の SHA、ファイルパス、問題の内容・影響、必要な対処を具体的に伝える。秘密値そのものは報告やログに転載しない。内容を確認できず判断が残る場合も明記する。
- 修正は依頼範囲と既存の履歴変更ルールに従う。機密ファイルを後続 commit で削除したり `.gitignore` に追加するだけでは履歴から消えない。対象履歴からの除去が必要な場合はその旨を伝え、修正後に送信対象全体を再確認してから push する。

## Release branch / tag

- version branch と release tag は、その version のソースを表す commit を指しているか確認する。次 version の作業を旧 version の tag に混ぜない。
- tag を push する場合も、その tag が指す commit と今回送る commit に同じ署名要件・例外を適用する。annotated tag 自体の署名は別の検証であり、commit の検証を代替しない。
- remote branch の削除、既存 tag の付け直し、force push は、明示的に依頼された場合だけ行う。

## 完了報告

作成した commit の短い SHA と件名、署名の有無（検証した場合はその結果）、実施したチェックを簡潔に伝える。push した場合は送信先も示し、署名なしの例外を適用した場合はその根拠も伝える。残った変更や未解決の失敗があれば明記する。
