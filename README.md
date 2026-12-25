# RefResolutionReceipt

[配布ZIPをダウンロード](./RefResolutionReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較・検証の記録（配布ZIP内: `verification/README.md`）

**Git のリリース名を変更する前後で、短い参照名と完全修飾名がどの参照・オブジェクト・コミットに解決されるかを監査する無料オフラインCLI。**

たとえば release というブランチと同名タグを作った場合、Git の通常の解決規則はタグを先に選びます。タグとブランチが同じコミットを指していても、次回どちらが動くかで結果が変わります。さらに refs/heads/release という完全修飾名でさえ、その文字列を末尾に持つ別タグの存在によって曖昧になる場合があります。本作は改訂前後の完全な参照メタデータ一覧を比較し、候補の優先順位・実参照ルート・オブジェクトID・コミットID・意図した参照とのずれを明示します。Gitの警告を後から見落とさないためのレビュー用です。

## 1. 試す

Python 3.10+ 標準ライブラリのみ（3.12.16、3.13.5で実測）。本体はGitもネットワークも実行しません。合成例を利用できます。Windowsでは python3 を py -3 に置換。

~~~sh
# すべて架空repoから採取した一覧。終了1は保留があるという意味
python3 ref_resolution_receipt.py examples/same-commit-before.tsv examples/same-commit-after.tsv examples/same-commit-queries.json --gate --out review.json
# symbolic remote HEADの変更、タグの非コミット化、上位ref、変更なし
python3 ref_resolution_receipt.py examples/remote-alias-before.tsv examples/remote-alias-after.tsv examples/remote-alias-queries.json --gate
python3 ref_resolution_receipt.py examples/noncommit-before.tsv examples/noncommit-after.tsv examples/noncommit-queries.json --gate
python3 ref_resolution_receipt.py examples/precedence-before.tsv examples/precedence-after.tsv examples/precedence-queries.json --gate
python3 ref_resolution_receipt.py examples/clean-before.tsv examples/clean-after.tsv examples/clean-queries.json --gate
~~~

通常監査完了は0。--gate は候補の解決・値・意図参照の候補／値に変更、改訂後に曖昧・欠落・意図と異なる選択・コミット非存在・意図した完全修飾名も一意でない場合に1。これはレビューを促す厳しめの判定で、想定内の変更も含めます。不正入力・I/Oは2。--out は新規JSON、なければ標準出力。既存ファイルを上書きしませんが、書き込み失敗時に新規部分ファイルが残る場合があります。

## 2. 入力形式

信頼できる**合成ローカルrepo**を準備し、各版のメタデータを同じコマンドで書き出します。Git Bash等のシェルで、警告なしの成功を確認。前後で同じオブジェクトハッシュ形式を使用してください。一覧本体は実行するのではなく、テキストとして読み込みます。

~~~sh
git for-each-ref --sort=refname --format='%(refname)%09%(objectname)%09%(objecttype)%09%(*objectname)%09%(*objecttype)%09%(symref)' > before.tsv
~~~

after.tsv も改訂後の合成repoで同様に生成。引用符処理はシェルに合わせてください。従来のPowerShell等はリダイレクトでUTF-16になることがあるため、ASCII／BOMなしのファイルにしてください。**名前で絞り込まない完全な refs 一覧**が必要です。壊れた参照・欠落オブジェクト・取得警告が出た一覧は利用しないでください。6列のTSVはヘッダーなし：完全参照名、生OID、型、タグの参照先OID、参照先型、symbolic参照先。空欄もタブで保持します。

queries.json:

~~~json
{
  "version": 1,
  "queries": [
    {"id":"release","token":"release","intended":"refs/heads/release"},
    {"id":"full","token":"refs/heads/release","intended":"refs/heads/release"}
  ]
}
~~~

intended はリリース手順が意図する完全参照名。ユーザーが明示するものです。存在しない参照も比較できます。token は通常の名前または完全参照名で、任意のGitリビジョン式ではありません。

## 3. 結果

各照会で候補のすべてをGitの文書化された優先順で表示します：exact_ref（一覧に完全一致）、refs、tag、head、remote、remote_head。selected は通常優先規則で最初の候補。複数候補のときも選択を示しますが曖昧性を解消したとはみなしません。symbolic_chain は一覧に記録されたターゲットを追跡したものです（エクスポートが中間ターゲットを折りたたんだ場合は、その中間情報を復元できません）。

- status: missing / unique / ambiguous
- oid: 参照が指す生オブジェクトID、peeled_oid: 1段のannotated tagのターゲット、commit_oid: コミットとしての解決先（非コミットはnull）
- same_raw_oid_collision / same_commit_collision: すべての曖昧候補が同じ生OID／コミットの場合も区別
- exact_candidates: intended 文字列そのものの全候補、qualified_intended_unique: 意図した完全修飾参照が一意か
- route_changed / raw_oid_changed / commit_oid_changed: 選択ルート／生OID／コミットOIDの変化
- candidate_routes_changed / candidate_values_changed: 候補ルート／候補記録全体の変化
- qualified_candidates_changed / intended_raw_oid_changed / intended_commit_oid_changed: 意図した名前の候補／意図対象自身のOIDの変化
- same_commit_route_change: 同コミットでも参照ルートが変わった場合
- after_wrong_ref / review_after: 改訂後の意図とのずれ・要確認

exact_candidates が複数なら、単に完全修飾名を使うだけでは十分ではありません。意図を確認し、必要なら取得済み一覧の intended_raw_oid と intended_commit_oid の違いを検討した上で、適切な完全OID（固定スナップショット）を実repoで検証してください。本作はコマンド実行や修正を行いません。

## 4. 対象範囲・限界

前後それぞれ最大1,024参照、512 KiB ASCII TSV、LF/CRLF。完全参照名最大160文字、ASCII英数字、_、-、. からなる成分（最大64文字）の限定範囲。Gitの禁止文字、..、末尾 .lock、重複、階層衝突、置換参照、破損したsymbolicターゲット、OID型の矛盾を拒否。SHA-1 / SHA-256、同一形式を比較。commit/tree/blob、および1段のannotated tagのみ、headsとremotesはcommitに限定。完全OID・ハッシュ省略形、疑似参照 HEAD 等、特殊リビジョン式、reflog、worktree固有参照、置換オブジェクト、タグの多重入れ子、壊れた／非表示参照は扱いません。照会1〜128件、64 KiB UTF-8 JSON。

モデルは完全な一覧、対象の疑似参照や $GIT_DIR 直下の追加参照がない、通常のGit名前解決規則、置換なし、オブジェクトが利用可能という条件です。実repoを開かないため一覧の完全性・鮮度、上記条件、OIDの存在やコミット内容は証明しません。実Gitのテストは警告有効の2版で実施。独自設定やツールごとのリビジョン解釈までは保証されません。秘密や個人情報、実認証データを入れない合成一覧を使い、レポートは公開しないでください。MIT。

## 再現

~~~sh
python3 tests/oracle.py
python3 tests/guards.py
~~~

オラクルはインストール済みGitが必要で、テスト専用の一時bare repoだけを作成し、外部ネットワークを呼びません。本体はGit不要。examples を退避した新規コピーで python3 tests/fixtures.py を実行すると合成例を再生成。RR_GIT 環境変数は検証用のGit実行ファイル選択に使用できます。配布ZIPに実repoやオブジェクトは含みません。
