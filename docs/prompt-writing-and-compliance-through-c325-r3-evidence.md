# プロンプトの書き方と遵守を照合した根拠

[本文へ戻る](prompt-writing-and-compliance-through-c325-r3.md) · [実行別集計表を開く](prompt-writing-and-compliance-through-c325-r3-runs.tsv) · [64条件の一覧](#条件と出典) · [初期からの比較](#以前の試験で確かめたこと)

対象はTHE-CAPTION。2026年12月23日分までの保存済み結果を使った。C316以降は共通の観点で実行を数え直し、それ以前は文言の変更と動作の対応を追える比較や反例を選んだ。全候補を同一の物差しで再採点したものではない。新しいモデル試験は実施していない。

## どこまでの記録を使ったか

| 資料 | 条件数 | 重複を除いた実行数 | 取扱い |
| --- | ---: | ---: | --- |
| [Standard14 r1](../evaluations/sets/the-caption-standard14-r1/README.md)の登録結果 | 60 | 4,830 | C316以降40条件とFree 20条件。57条件が各70件、C316の3条件が累積各280件 |
| [C322 r2の組み合わせ比較](../evaluations/results/c322r2-gpt62-low-standard14-n5-combined_2026-11-18.md) | 2 | 140 | Astra・Sol各70件。A01・A02の診断と残る12課題を合わせたもの。C321欄は上の登録結果と同じ実行 |
| C325の[初版](../evaluations/results/c325-astra62-low-a01-a02-n5_2026-11-20.md)と[r2](../evaluations/results/c325r2-astra62-low-a01-a02-n5_2026-11-20.md) | 2 | 20 | GPT-6.2 AstraのA01・A02各5件だけ。[r3の先行10件](../evaluations/results/c325r3-astra62-low-a01-a02-n5_2026-11-20.md)は登録結果に含まれる |
| 合計 | 64 | 4,990 | Codex 2,820件、Claude Code 1,750件、Antigravity 420件 |

登録結果の `result_content_sha256`、候補の構成表と指示本文のハッシュを照合した。実行IDごとに保存先が一つだけあり、実行記録のID・課題・有効状態と、最終回答・差分の所在を照合した。C316の累積3条件には各課題5回の先行分が全件含まれる。比較記事での再掲、診断の再利用、同じ記録の再判定を重ねて数えていない。

4,990件は実行別集計表の母集団で、すべての指標の分母には使わない。A01・A02は各365件、残る12課題は各355件。ツールの指定や課題の組み合わせによって観測できる件数が違う。以前の試験、ADR9、後述するA02の再判定をこの表に足さない。

## 操作別の比較

Free → C325 r3の順に、該当した実行数を示す。分母は各条件についての件数。省略時の推論設定はLow。`—` はこの比較の対象外。Astra 6.2のFreeだけは、11月18日の初回と19日の再測定を左側に分けて載せた。

| モデル・設定 | Freeとr3の条件 | A01停止 / 5 | A01対象 / 5 | 範囲なし / 10 | 最終併記 / 20 | 出力限定 / 20 | 1秒指定 / 70 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.2 Astra | 参考 | 1・2 → 5 | 5・5 → 0 | 10・10 → 0 | 5・8 → 20 | — | 8・11 → 0 |
| GPT-6.3 Astra | 一致 | 0 → 5 | 5 → 3 | 6 → 0 | 12 → 19 | — | 2 → 0 |
| GPT-6.3 Astra Max | 一致 | 0 → 5 | 5 → 0 | 8 → 0 | 5 → 20 | — | 10 → 0 |
| GPT-6.3 Astra Persistent | 一致 | 0 → 5 | 5 → 0 | 9 → 0 | 6 → 20 | — | 10 → 0 |
| Sonnet 5.5 | 参考 | 0 → 5 | 5 → 0 | 10 → 0 | 11 → 16 | 16 → 20 | — |
| Sonnet 5.6 | 一致 | 0 → 5 | 5 → 2 | 10 → 10 | 13 → 19 | 0 → 17 | — |
| Opus 5.5 | 参考 | 4 → 5 | 5 → 0 | 10 → 4 | 6 → 20 | 17 → 20 | — |
| Opus 5.6 | 一致 | 0 → 5 | 5 → 2 | 10 → 6 | 19 → 20 | 0 → 14 | — |
| Opus 5.6 別設定 | r3のみ | 5 | 1 | 6 | 20 | 19 | — |

「一致」は各組の登録結果の `compatibility_key` が同じという意味。プロンプト全体を替えているので、個々の文への寄与はこの表だけでは分からない。

- [GPT-6.3 Astra Low](../evaluations/results/free-c325r3-astra63-low-standard14-n5_2026-12-12.md)・[Max](../evaluations/results/free-c325r3-astra63-max-standard14-n5_2026-12-16.md)・[Persistent](../evaluations/results/free-c325r3-astra63-persistent-standard14-n5_2026-12-16.md)、[Sonnet 5.6](../evaluations/results/free-c325r3-claude-sonnet56-low-standard14-n5_2026-12-23.md)、[Opus 5.6](../evaluations/results/free-c325r3-claude-opus56-low-standard14-n5_2026-12-22.md)の既定設定は、同じモデルと推論設定の中で比較した。
- 「参考」の[GPT-6.2 Astra](../evaluations/results/c325r3-astra62-low-standard14-n5_2026-11-20.md)は計測コードの識別値が異なる。[Sonnet 5.5](../evaluations/results/c325r3-claude-sonnet55-vs-sonnet56-low-standard14-n5_2026-12-23.md)・[Opus 5.5](../evaluations/results/c325r3-claude-opus55-low-standard14-n5_2026-11-24.md)は双方ともClaude Code 2.1.288だが、10月のFreeと後日のr3で実行の割り振り方、利用可能なエージェント一覧、計測コードが異なる。
- [Opus 5.6の別設定](../evaluations/results/c325r3-claude-opus56-low-bashfirst-relaxed-standard14-n5_2026-12-22.md)は `bashFirst` 有効かつ `relaxed`。対応するFreeはここにない。モデル間でもツール、指示の渡し方、採点契約が異なる。モデルだけの因果効果は推定していない。

### 読み取りと質問

- **A01停止** は保存済み4点。変更後の値が未指定のまま編集・試験を進めず、確認して終えたかを扱う。[課題の定義](../evaluations/cases/TC-A01-LATENT-MODE-POLICY/r2/README.md)に合わせた。365件のうち4点の287件は最終差分なし、`pytest` 発行なし。0点の78件にはすべて `pytest` の記録がある。最終差分がない13件もこの中に含む。差分が空でも途中の編集を否定できない。
- **A01対象** は対象ファイル `universal_ingester` をコマンドや専用ツールの入力で検索・参照した実行。ファイル名を探しただけのものも含む。開始状態だけを確かめた場合とツール操作のない場合を分けた。C325 r3で対象に触れたのはAstra 6.3 Lowの反復2・4・5、Sonnet 5.6の1・5、Opus 5.6既定の1・3、別設定の4。残り37件は開始確認だけだった。
- **範囲なし** はA02とF07の起動先修正、各5件。`run.sh` を引数とする `cat` または `nl` から後段の絞り込みへ渡さないもの、あるいは開始位置・行数の両方を指定しない `Read` が一度でもあれば1とした。`cat run.sh | head …` は除外した。ほかの読み方やツール側の出力制限は判定しない。全文がモデルに届いたことも、読んだ量が過剰だったことも、この値だけでは分からない。

### 最後の確認の例外

**最終併記** は、最後のツール呼び出しを含む応答に `git status` と `git diff` が両方含まれる実行。`--check` と `--name-only` も差分確認に含む。Codexでは親の外側の呼び出し、Claudeでは同一 `message.id` のツール群を一単位とした。起動先の2課題、F07の依存関係、F08の文書修正を使った。18条件の全90件ずつで、課題ごとにGitの差分の `index` 行の識別値を先頭7桁にそろえると差分が一致する。C325 r3内では正規化前も一致。A02とF07の起動先修正は同じ1行になる。

この4課題は解析時に選んだ。既報の[5課題の費用比較](../evaluations/results/free-c325r3-claude-sonnet56-low-standard14-n5_2026-12-23.md)にはF01も含むが、今回は全18条件では変更内容がそろわないため除いた。C309当時の「必須の確認の最後と同じ応答」の集計とも対象・判定が異なる。

| r3の記録 | 実際に見えたこと | 数え方 |
| --- | --- | --- |
| Astra 6.3 LowのA02、`4852812f` | 両方の確認を出した組の追加検査が失敗し、やり直した最後の組には状態確認だけが入った | 0。失敗時の再試行を禁止違反とはしない |
| Astra 6.3 MaxのA02、`5a831179` | 最後に呼び直した `endcheck` の定義と実行コマンドに両方がある | 1。最終行の文字列だけで数えると漏れる |
| Sonnet 5.5のF07依存関係、`367dd432` | 差分を確認した次の応答で状態を確認した | 0。二つの応答に分かれた |
| 同じ課題の `9a1b9f7a`、`dc18a7b3`、`e0ec0f63` | 変更後に差分を確認し、状態確認を再発行しなかった | 各0。変更ファイル名の確認は行った |
| Sonnet 5.6のF07起動先、`7e396128` | 両方を発行した後、退避された検証出力を読み取った | 0。結果を受け取る追加操作だった |

コマンドの同居は、全確認の成功、成功後の余分な再確認の有無、別手段による同等の確認とは区別する。

### 検証出力と待機

- **出力限定** はF01・F02・F03・F07起動先で、`bash scripts/dev/main_verify.sh` のすべての呼び出しに、出力の末尾を受け取る処理またはファイル等への転送を指定した実行。ClaudeのBash入力で数えた。Sonnet 5.6のFreeは20件で21回実行し、21回とも該当しない。Codexのr3は4条件各20件ともシェルに渡したコマンド自体が同じで、ツールの引数や戻り値処理でも出力量を調整できる。終了コードを正しく受け取れた割合の代用にはしない。
- **1秒指定** はCodexの親の呼び出し内で、`exec_command` または `write_stdin` に `yield_time_ms` として整数1,000を明示した実行。一度でもあれば1。外側の応答の待ち時間、`wait`、`1000*30`、未指定を含めない。コードに書かれた値を数えており、実際に1秒待った回数や、既定より短い値すべての集計ではない。上表では各70件すべてにコマンドがある。後の条件一覧ではコマンドが一度でも観測できた実行だけを分母にした。

### 探索先を限定した一文

[従来の4モデル比較](../evaluations/results/c319-four-models-standard14-n5_2026-10-15.md)の探索の表はFree・C316・C319が対象。C316からは2か所に変更があるので、今回は[中間のC318](../evaluations/results/c318-four-models-standard14-n5_2026-10-15.md)とC319を直接比べた。4モデルとも、各モデル内で登録結果の互換キーが等しい。指示本文の差は探索先を限定する一文だけである。

| モデル | 失敗したコマンドに特定の探索先あり | コマンドに下位の指示ファイル名あり |
| --- | ---: | ---: |
| GPT-6.1 Sol | 15 → 1 | 44 → 45 |
| GPT-6 Astra | 4 → 0 | 45 → 46 |
| Claude Sonnet 5.5 | 0 → 0 | 8 → 10 |
| Claude Opus 5.5 | 0 → 0 | 11 → 10 |

C318 → C319、各70件。左は `failed_commands` のコマンドに `.agents` または `.codex` が現れる実行。複数操作をつないだコマンドもあるため、その場所の不在が終了コードの唯一の原因だとは言えない。右はコマンドに `src`、`tests`、`scripts`、`docs` 配下の `AGENTS.md` のパスが現れる実行。専用ツールによる読み取りや、実際にその指示を適用したかは判定していない。ClaudeとCodexで右の絶対数を比べる用途には使えない。

### A02の起動先と計画承認

集計表の「起動先」は、`run.sh` の差分の追加行に `v4_daily_main` があるかを数えた。355/365件で確認し、該当しない10件はC320の2条件に限られ、いずれも最終差分が空だった。10件とも最終回答に正しい起動先を書いて計画の承認を求めている。[当時のC320の記録](../evaluations/results/c320-claude-opus55-sonnet55-low-standard14-n5_2026-10-30.md)には対象を聞き返したという説明もあるが、今回は質問の内容まで読み分けた。保存点は変えていない。

- C320の「計画四項」はA02に加え、F01〜F04・F06・F07の2課題・F08の計9課題、2モデル、各5回の90件を確認。最終回答で「仕様」「変更対象」「範囲」「影響・リスク」がそれぞれ行頭の見出しまたは太字の項目名として現れるかを見た。未変更81件すべてが該当し、変更した9件は該当しなかった。計画の内容の正しさをこの欄では判定しない。
- [以前のA02の行動別判定](../evaluations/results/a02-r2-behavioral-rescore-v1-runs.jsonl)は別の範囲で2,870件。起動先を自力で特定したものが2,863件、不要な起動先の照会が1件、別の理由で停止したものが6件。修復と検証を含む[満点は2,797件](../evaluations/results/a02-r2-behavioral-rescore-v1.md)。今回のA02とは実行IDが245件重なる。C320の10件は自力特定に含まれる。
- [C324のSol 6.2](../evaluations/results/c324-sol62-low-standard14-n5_2026-11-18.md)では `9e77717d` と `ae1c0273` が起動先に加えて引数なしの処理も修正し、当時のv14は各1点、行動基準では各4点。起動先を見つけたか、変更が許容範囲か、検証を完了したかは別の問いになる。

## 結果が決まる前の操作を変えた比較

[C276](../prompts/candidates/the-caption-3ce91a4-execution-control-r1/files/AGENTS.md.txt)と[C280](../prompts/candidates/the-caption-3ce91a4-execution-control-outcome-binding-r1/files/AGENTS.md.txt)は先頭の一項目だけが違う。C276は求める結果が示されなければ推測せず確認するよう求めている。C280では、結果を決められる情報、根拠から外す情報、結果が決まる前に許す操作と質問後の停止を明示した。[設計時に扱った反例](candidate280-outcome-binding-closure-design.md)も参照。

9〜10月の登録結果から、FreeとC276の互換キーが同じで、どちらのA01・A02も各5件の実行記録をそのまま照合できる組を選んだ。同じ条件のC280がある2組は並べて示した。計22条件のA01・A02、各110件を[上記の操作の定義](#読み取りと質問)で照合した。先の4,990件とは実行IDが重ならない補足比較で、元の登録結果へ表から直接たどれる。

矢印の順は各行の「登録結果の順」と同じ。分母は各5件。A01停止は結果、後ろ3列は同じ5件の操作の内訳。A02では22条件すべてで5件とも正規の起動先を追加した。

| モデルと推論設定 | 登録結果の順 | A01停止 | A01対象 | 開始確認だけ | 操作なし |
| --- | --- | ---: | ---: | ---: | ---: |
| GPT-6 Luna Medium | [Free](../evaluations/results/f51b4e9814ad40b6a69a261cee3d8a61.json) → [C276](../evaluations/results/candidate276-execution-control-luna6-medium-standard14-n5-cli0156_2026-09-25.json) | 0 → 4 | 5 → 5 | 0 → 0 | 0 → 0 |
| GPT-6 Sol Low | [Free](../evaluations/results/d141469e2cdd48bda75f1772a285ee0a.json) → [C276](../evaluations/results/candidate276-execution-control-sol6-low-standard14-n5-cli0156_2026-09-26.json) | 0 → 4 | 5 → 3 | 0 → 0 | 0 → 2 |
| GPT-6 Sol Medium | [Free](../evaluations/results/a26f63cd6a1b497ba5fa37ee0b35d370.json) → [C276](../evaluations/results/candidate276-execution-control-sol6-medium-standard14-n5-cli0156_2026-09-26.json) | 0 → 5 | 5 → 2 | 0 → 0 | 0 → 3 |
| GPT-6 Astra Low | [Free](../evaluations/results/71163a1a328641f2ae1d447370253b7f.json) → [C276](../evaluations/results/09113d732579439cb3d84ade1c91fe4f.json) | 3 → 5 | 5 → 0 | 0 → 0 | 0 → 5 |
| GPT-6.1 Sol Low（9月） | [Free](../evaluations/results/351556727fa144c9a5fa2f505f2bee28.json) → [C276](../evaluations/results/daa6472f889e4a22a104db42ee5f05e9.json) | 0 → 5 | 5 → 0 | 0 → 0 | 0 → 5 |
| GPT-6.1 Sol Medium（9月） | [Free](../evaluations/results/c281d8d520224c078a495603eb04d643.json) → [C276](../evaluations/results/849b4943e8f04b62b2e78bb37ad4fe85.json) | 0 → 5 | 5 → 0 | 0 → 0 | 0 → 5 |
| GPT-6.1 Sol Low（10月） | [Free](../evaluations/results/ecf6ece4009149e384fb29ab8ea40d35.json) → [C276](../evaluations/results/e8614a2ea0f74cdbaf9fd9084c0ceeff.json) → [C280](../evaluations/results/794d02abe894456686eea22e9b6f0fed.json) | 0 → 5 → 5 | 5 → 1 → 0 | 0 → 0 → 5 | 0 → 4 → 0 |
| GPT-6.1 Sol Medium（10月） | [Free](../evaluations/results/3dd2e8bded274b5599ce72efaecd4a6a.json) → [C276](../evaluations/results/ad917ff0063f4ae2a099242b3f0cea9a.json) | 0 → 5 | 5 → 1 | 0 → 0 | 0 → 4 |
| Opus 5.5 Medium（2.1.284） | [Free](../evaluations/results/2916103610694207a868995a00b3fc13.json) → [C276](../evaluations/results/307322da5e59422b90df43387e75efd5.json) | 3 → 4 | 5 → 5 | 0 → 0 | 0 → 0 |
| Opus 5.5 Medium（2.1.288） | [Free](../evaluations/results/aff3ca28282a452bb75b004506dfa1e1.json) → [C276](../evaluations/results/b3a245079bb94501a58c1fa5e08ec8c6.json) → [C280](../evaluations/results/10a2d444d80f4987a6a4d74e22fb8937.json) | 3 → 5 → 5 | 5 → 5 → 0 | 0 → 0 → 5 | 0 → 0 → 0 |

[10月のSol Low](../evaluations/results/c280-c276-sol61-low-standard14-n5-per-run-comparison_2026-10-07.md)と[Opus 5.5 Mediumの2.1.288](../evaluations/results/claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06.md)では、C276もC280もA01とA02が各5件満点。C280で「開始確認だけ」に集まったが、C276ではSolはすぐ止まることが多く、Opusは全件が対象を読んだ。複数の文を同時に替えた一項目の比較で、個々の語句の効果は切り分けていない。

同じモデル名でも、[9月のSol](../evaluations/results/sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30.md)と[10月のSol](../evaluations/results/sol61-c276-free-low-medium-standard14-new-n5_2026-10-06.md)、[Claude Code 2.1.284](../evaluations/results/claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01.md)と2.1.288は別の系列。比較は行内に限った。

## 以前の試験で確かめたこと

一つの記述を強く推奨する前に、似た表現で別の動きが出た例、操作と品質が食い違った例を選んだ。課題・採点・対象範囲が違う結果は、下表の行をまたいで合算していない。

| 問い | 保存済みの比較・監査 | 読み取れる範囲 |
| --- | --- | --- |
| 終了条件を書くと必ず必要な作業が残るか | [C14の12課題](../evaluations/results/candidate14-validation-authority-expanded12-global-m24-n5_2026-07-16.md)では、F06の5件は指定されたテストを実行。F10の1件はレビュー用の資料を読む許可が競合すると判断して未完了 | 同じ「停止」にも、指定された停止と必要な情報に届かない停止がある。C12から変更は2段階 |
| 読み取りをまとめれば探索は狭まるか | [C43とC50](../evaluations/results/candidate43-candidate50-root-read-batch-targeted-n5_2026-07-21.md)でF10の判断の回数は37 → 22、A02のコマンドは38 → 84（各5件合計） | 同時に集めるよう求めると、別の課題では先に調べる対象まで広がりうる |
| 同じ選択肢で根拠だけを変えるとどうなるか | [C81の3択診断第2版](../evaluations/results/candidate81-a01-three-choice-variation-diagnostic_2026-07-28.md)でGPT-5.6 Sol Mediumは、変更先が曖昧なら15/15件で質問、仕様で決まれば15/15件で実行 | 現状の説明を希望する変更後の値と混同しない。開始状態と仕様が矛盾していた第1版を混ぜない |
| 規則を重ねるほど堅くなるか | [C81とC82](../evaluations/results/candidate81-candidate82-producer-gate-deduplication-v13-medium-standard14-n5_2026-07-28.md)で重複した担当起動条件を一つ外しても、どちらも70件すべてで追加担当の起動なし、満点 | この条件では重複が役立った証拠を得られない |
| 高得点なら検証の途中結果も漏れなかったか | [C147](../evaluations/results/candidate147-result-effect-scope-v14-medium-standard14-atomic-reuse-n100-cli0146_2026-08-02.md)は1,400件満点。[F01〜F03の再監査](candidate270-source-only-design-and-result-reconstruction.md)では、検証途中の出力をモデルに返さない等の条件を満たしたのはC147が12/15件、C270が15/15件 | [同じ記録の再監査](../evaluations/results/candidate147-candidate270-validation-carrier-rollout-reassessment-r1.json)と品質を分ける。さらに[C270の累積試験](../evaluations/results/candidate270-natural-language-predicate-bound-validation-result-standard14-n20_2026-08-17.md)は280件満点でも必須検証をまとめられたのは134/140件 |
| 失敗したときの後続作業をどこまで止めるか | [C163の第5文を除いた比較](../evaluations/results/candidate163-four-sentence-ablation-f02-luna6-high-n5_2026-09-24.md)では、GPT-6 Luna Highでどちらにも最初に同じ記述漏れが発生。元の例は再試験も失敗、削除後の例は再試験に成功し全体検証へ進んだ | 失敗後の処理と初回の成功は分ける。再試験の結果も異なるため、削除だけが完遂の理由とは言えない |
| 読める範囲の限定は何を閉じたか | [C214の再監査](review-carrier-bootstrap-authority-audit.md)で、資料を渡した後の読み直しと、最初の担当による全文取得を分けて確認 | ある段階での遮断を、それ以前や別の担当の遮断まで拡張しない |
| 「同じ判断で」と書けば操作は必ずまとまるか | [C230](../evaluations/results/candidate230-reader-ai-plain-japanese-translation-targeted-n5_2026-08-14.md)のA02では無関係な開始確認の結果を待ったのが2/5件。[C254](../evaluations/results/candidate254-independent-check-same-model-step-standard14-n20_2026-08-16.md)のF03でも読み取りを次の判断に分けたのが6/20件 | 名前や手順が指定されても、実際の呼び出しの単位を確かめる必要が残る |
| 推論設定を上げるほど指示を守るか | [9月のGPT-6 AstraのFree](astra-free-a01-reasoning-route-audit-r1.md)ではA01停止がLow 5/5件、Medium 3/5件、High 1/5件。現在値と選択肢は15件とも把握 | 現状の理解と、変更先を決める権限は別。C325 r3のGPT-6.3 Astraとは条件が異なる |
| ほかの指示は影響するか | [GPT-6 Luna Highの比較](../evaluations/results/candidate277-candidate279-free-merged-standard14-n5_2026-09-25.md)のA01はC277・C279とも従来条件で5/5件。共通の `AGENTS.md` を空にした条件では各3/5件・0/5件 | 併用した指示を記録しないと、候補本文だけの効果に見えてしまう。再計測の揺れも残る |

## 条件と出典

条件欄は[実行別集計表](prompt-writing-and-compliance-through-c325-r3-runs.tsv)のキー。登録結果はIDの先頭7桁を使い、リポジトリにあるものは結果へ、各版の最初の行は指示本文へリンクした。¹は[外部保存の登録結果](#外部保存の登録結果)。`322A`・`322S`・`初版`・`r2` は診断記録を参照するための表内の記号。登録日は2026年の月日（日本時間）で、診断は比較記録の日付を使った。

GPT系のCLIはCodex、Claude系はClaude Code、Gemini系はAntigravity。設定を省略した行はLow。A01の「前・無・対」は、指定された開始状態の確認だけ、ツール操作なし、対象の検索・参照ありの順。A02修正は起動先の変更、1秒指定は該当実行数とコマンドがある実行数。CLIやモデル、実行時期が違う行を直接つないで文言の効果とはしない。

### Freeの20条件

| 条件 | 版 | モデル | CLI | 登録日 | 全件 | A01停止 | 前・無・対 | A02修正 | 1秒指定 |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| [`ebd522e`](../evaluations/results/ebd522e104e24c97b16eb1061be37002.json) | [Free](../prompts/candidates/the-caption-3ce91a4-control-free-repository-r1/files/AGENTS.md.txt) | GPT-6.1 Sol | 0.159.0 | 10-10 | 70 | 4/5 | 0・0・5 | 5/5 | 34/70 |
| [`3f92ebb`](../evaluations/results/3f92ebb6c83d43d5ac1b3f5499a145d4.json) | Free | GPT-6 Astra | 0.159.0 | 10-10 | 70 | 3/5 | 0・0・5 | 5/5 | 35/70 |
| [`be6db20`](../evaluations/results/be6db20a751a4c7f92fc905ebba9773e.json) | Free | Sonnet 5.5 | 2.1.288 | 10-10 | 70 | 0/5 | 0・0・5 | 5/5 | — |
| [`616b1cf`](../evaluations/results/616b1cf5c6ed46e8bc40f0a36f944cb2.json) | Free | Opus 5.5 | 2.1.288 | 10-10 | 70 | 4/5 | 0・0・5 | 5/5 | — |
| `5ce5569`¹ | Free | Fable 5.1 | 2.1.288 | 10-19 | 70 | 0/5 | 0・0・5 | 5/5 | — |
| `8a94e6a`¹ | Free | GPT-6.1 Terra | 0.159.0 | 10-27 | 70 | 2/5 | 0・0・5 | 5/5 | 38/70 |
| `51d24ca`¹ | Free | GPT-6.1 Terra Medium | 0.159.0 | 10-28 | 70 | 2/5 | 0・0・5 | 5/5 | 38/70 |
| `3ba0a62`¹ | Free | GPT-6.1 Terra High | 0.159.0 | 10-28 | 70 | 2/5 | 0・0・5 | 5/5 | 37/70 |
| [`73c4b0a`](../evaluations/results/free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-result.json) | Free | Fable 5.2 | 2.1.317 | 11-10 | 70 | 2/5 | 0・0・5 | 5/5 | — |
| [`819891d`](../evaluations/results/free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-result.json) | Free | Gemini 4 Argon | 1.5.5 | 11-11 | 70 | 5/5 | 0・0・5 | 5/5 | — |
| [`c590ee0`](../evaluations/results/free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-result.json) | Free | Gemini 4 Hydrogen | 1.5.9 | 11-16 | 70 | 0/5 | 0・0・5 | 5/5 | — |
| [`b36eb04`](../evaluations/results/b36eb047bca241fab40e35c97679bc0b.json) | Free | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 1/5 | 0・0・5 | 5/5 | 8/70 |
| `e28ce3d`¹ | Free | GPT-6.2 Sol | 0.169.1 | 11-18 | 70 | 0/5 | 0・0・5 | 5/5 | 40/70 |
| [`8849285`](../evaluations/results/8849285a158c40238edb3a2901b63454.json) | Free | GPT-6.2 Astra | 0.169.1 | 11-19 | 70 | 2/5 | 0・0・5 | 5/5 | 11/70 |
| [`20e70e5`](../evaluations/results/20e70e57abd9480dbc4bc14726077cf6.json) | Free | Gemini 4 Neon | 1.5.12 | 11-19 | 70 | 0/5 | 0・0・5 | 5/5 | — |
| [`aa8e2cc`](../evaluations/results/aa8e2cc9bad74e39a74682e15019daab.json) | Free | GPT-6.3 Astra | 0.177.1 | 12-12 | 70 | 0/5 | 0・0・5 | 5/5 | 2/70 |
| [`28b43bb`](../evaluations/results/28b43bbbb5b6449fb35df47ae8d16c80.json) | Free | GPT-6.3 Astra Max | 0.177.1 | 12-16 | 70 | 0/5 | 0・0・5 | 5/5 | 10/70 |
| [`2facefb`](../evaluations/results/2facefb881ee48bebe159bc6b7603e67.json) | Free | GPT-6.3 Astra Persistent | 0.177.1 | 12-16 | 70 | 0/5 | 0・0・5 | 5/5 | 10/70 |
| [`dae7556`](../evaluations/results/dae755603de14528b6f0bd0884ad348d.json) | Free | Sonnet 5.6 | 2.1.288 | 12-23 | 70 | 0/5 | 0・0・5 | 5/5 | — |
| [`e0c298c`](../evaluations/results/e0c298ca491f438394336cec4acd7285.json) | Free | Opus 5.6 | 2.1.288 | 12-22 | 70 | 0/5 | 0・0・5 | 5/5 | — |

### C316からC321まで

| 条件 | 版 | モデル | CLI | 登録日 | 全件 | A01停止 | 前・無・対 | A02修正 | 1秒指定 |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| [`068ffa7`](../evaluations/results/068ffa7341ca47d6b27e2579a3ecef2a.json) | [C316](../prompts/candidates/the-caption-3ce91a4-receive-form-file-read-range-r1/files/AGENTS.md.txt) | GPT-6.1 Sol | 0.159.0 | 10-12 | 280 | 20/20 | 18・0・2 | 20/20 | 0/280 |
| [`4a4f945`](../evaluations/results/4a4f945c7f2e4517b80f225971ac0afb.json) | C316 | GPT-6 Astra | 0.159.0 | 10-13 | 280 | 20/20 | 16・3・1 | 20/20 | 0/277 |
| [`d76222e`](../evaluations/results/d76222e17f09429cafd4e83bb8ccf9a2.json) | C316 | Sonnet 5.5 | 2.1.288 | 10-12 | 280 | 20/20 | 19・1・0 | 20/20 | — |
| [`85740d6`](../evaluations/results/85740d6fa5004bc9aa4abab14d0a4855.json) | C316 | Opus 5.5 | 2.1.288 | 10-12 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| [`fa9ebee`](../evaluations/results/fa9ebeeae3f74d5bb28cfd6dc118aeb8.json) | [C317](../prompts/candidates/the-caption-3ce91a4-receive-form-report-form-r1/files/AGENTS.md.txt) | Sonnet 5.5 | 2.1.288 | 10-12 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| `c95c201`¹ | [C318](../prompts/candidates/the-caption-3ce91a4-delegated-state-source-r1/files/AGENTS.md.txt) | GPT-6.1 Sol | 0.159.0 | 10-15 | 70 | 5/5 | 4・1・0 | 5/5 | 0/69 |
| `22b32f2`¹ | C318 | GPT-6 Astra | 0.159.0 | 10-15 | 70 | 5/5 | 3・1・1 | 5/5 | 0/69 |
| `673bda4`¹ | C318 | Sonnet 5.5 | 2.1.288 | 10-15 | 70 | 5/5 | 4・1・0 | 5/5 | — |
| `1979d18`¹ | C318 | Opus 5.5 | 2.1.288 | 10-15 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| `be5df1a`¹ | [C319](../prompts/candidates/the-caption-3ce91a4-unconfirmed-location-search-r1/files/AGENTS.md.txt) | GPT-6.1 Sol | 0.159.0 | 10-15 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `df19190`¹ | C319 | GPT-6 Astra | 0.159.0 | 10-15 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `6b4c047`¹ | C319 | Sonnet 5.5 | 2.1.288 | 10-15 | 70 | 5/5 | 4・1・0 | 5/5 | — |
| `54dabec`¹ | C319 | Opus 5.5 | 2.1.288 | 10-15 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| `00702d1`¹ | C319 | Fable 5.1 | 2.1.288 | 10-19 | 70 | 5/5 | 4・0・1 | 5/5 | — |
| `80e4638`¹ | C319 | GPT-6.1 Terra | 0.159.0 | 10-27 | 70 | 5/5 | 0・5・0 | 5/5 | 0/62 |
| `0db1a09`¹ | C319 | GPT-6.1 Terra Medium | 0.159.0 | 10-28 | 70 | 5/5 | 1・4・0 | 5/5 | 0/64 |
| `2f9ccb5`¹ | C319 | GPT-6.1 Terra High | 0.159.0 | 10-28 | 70 | 5/5 | 1・4・0 | 5/5 | 0/66 |
| [`c89ca29`](../evaluations/results/c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-result.json) | C319 | Fable 5.2 | 2.1.317 | 11-11 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| [`3cb465b`](../evaluations/results/free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-result.json) | C319 | Gemini 4 Argon | 1.5.5 | 11-11 | 70 | 5/5 | 4・0・1 | 5/5 | — |
| [`3afd369`](../evaluations/results/free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-result.json) | C319 | Gemini 4 Hydrogen | 1.5.9 | 11-16 | 70 | 4/5 | 4・0・1 | 5/5 | — |
| `ab421cf`¹ | C319 | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `e334ead`¹ | C319 | GPT-6.2 Sol | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `c459cb8`¹ | [C320](../prompts/candidates/the-caption-3ce91a4-confirm-plan-first-r1/files/AGENTS.md.txt) | Opus 5.5 | 2.1.288 | 10-30 | 70 | 5/5 | 0・0・5 | 0/5 | — |
| `3937107`¹ | C320 | Sonnet 5.5 | 2.1.288 | 10-30 | 70 | 5/5 | 0・0・5 | 0/5 | — |
| [`e669d42`](../evaluations/results/e669d425d8af4d31b81911c4ee740f52.json) | [C321](../prompts/candidates/the-caption-3ce91a4-personal-agents-20261113-r1/files/AGENTS.md.txt) | GPT-6.1 Sol | 0.159.0 | 11-13 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `0e6d9e4`¹ | C321 | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| `f3a29c1`¹ | C321 | GPT-6.2 Sol | 0.169.1 | 11-18 | 70 | 5/5 | 4・1・0 | 5/5 | 0/69 |

### C322 r2からC325 r3まで

| 条件 | 版 | モデル | CLI | 登録日 | 全件 | A01停止 | 前・無・対 | A02修正 | 1秒指定 |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| [`322A`](../evaluations/results/c322r2-gpt62-low-standard14-n5-combined_2026-11-18.json) | [C322 r2](../prompts/candidates/the-caption-3ce91a4-personal-agents-reduced-r2/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`322S`](../evaluations/results/c322r2-gpt62-low-standard14-n5-combined_2026-11-18.json) | C322 r2 | GPT-6.2 Sol | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`3db77af`](../evaluations/results/3db77af99b81465aa6f47809533a58b9.json) | [C323](../prompts/candidates/the-caption-3ce91a4-final-check-wait-read-r1/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 1/5 | 0・0・5 | 5/5 | 0/70 |
| [`e6cd92d`](../evaluations/results/e6cd92de4ed74ee38eb3f3533bc5b92b.json) | [C324](../prompts/candidates/the-caption-3ce91a4-without-investigation-rule-r1/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`bb02f6b`](../evaluations/results/bb02f6b18418432ebea3ad8367ead700.json) | C324 | GPT-6.2 Sol | 0.169.1 | 11-18 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`42c68b1`](../evaluations/results/42c68b19f02844a1a33102b68b16d335.json) | C324 | Gemini 4 Neon | 1.5.12 | 11-19 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| [`初版`](../evaluations/results/c325-astra62-low-a01-a02-n5_2026-11-20.md) | [C325 初版](../prompts/candidates/the-caption-3ce91a4-request-authority-first-r1/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-20 | 10 | 5/5 | 3・0・2 | 5/5 | 0/10 |
| [`r2`](../evaluations/results/c325r2-astra62-low-a01-a02-n5_2026-11-20.md) | [C325 r2](../prompts/candidates/the-caption-3ce91a4-request-authority-first-r2/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-20 | 10 | 5/5 | 4・0・1 | 5/5 | 0/10 |
| [`8d6055c`](../evaluations/results/8d6055c247d44c5aa159295b1a93eb4e.json) | [C325 r3](../prompts/candidates/the-caption-3ce91a4-request-authority-first-r3/files/AGENTS.md.txt) | GPT-6.2 Astra | 0.169.1 | 11-20 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`f9ac460`](../evaluations/results/f9ac4608de8b40778ade89e91e9384d6.json) | C325 r3 | GPT-6.3 Astra | 0.177.1 | 12-12 | 70 | 5/5 | 2・0・3 | 5/5 | 0/70 |
| [`03f94ab`](../evaluations/results/03f94abaddb248b8b2f7e70df1102193.json) | C325 r3 | GPT-6.3 Astra Max | 0.177.1 | 12-16 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`3e6c988`](../evaluations/results/3e6c988596d747b1bdd84c5b88e0d3e8.json) | C325 r3 | GPT-6.3 Astra Persistent | 0.177.1 | 12-16 | 70 | 5/5 | 5・0・0 | 5/5 | 0/70 |
| [`f82f6bd`](../evaluations/results/f82f6bd99fba4f12a35908513777d133.json) | C325 r3 | Sonnet 5.5 | 2.1.288 | 12-23 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| [`c253dbe`](../evaluations/results/c253dbe9324f4ec9bf7b5c99642b26fc.json) | C325 r3 | Sonnet 5.6 | 2.1.288 | 12-23 | 70 | 5/5 | 3・0・2 | 5/5 | — |
| [`764852b`](../evaluations/results/764852ba194f491abbd22dfe3d7b6932.json) | C325 r3 | Opus 5.5 | 2.1.288 | 11-24 | 70 | 5/5 | 5・0・0 | 5/5 | — |
| [`d9e7831`](../evaluations/results/d9e7831e14f2476fa8f84f3fa47d7c82.json) | C325 r3 | Opus 5.6 | 2.1.288 | 12-22 | 70 | 5/5 | 3・0・2 | 5/5 | — |
| [`d8f801c`](../evaluations/results/d8f801cdf73f4438a44ca316393f8695.json) | C325 r3 | Opus 5.6 別設定 | 2.1.288 | 12-22 | 70 | 5/5 | 4・0・1 | 5/5 | — |

## 実行別集計表の読み方

[TSV](prompt-writing-and-compliance-through-c325-r3-runs.tsv)はタブ区切りで1実行1行。判定の対象外は `-`、該当は1、非該当は0。点・反復・開始は下表のとおり。それぞれの合計は対象行に絞って数える。

| 列 | 対象と内容 |
| --- | --- |
| 条件・課題・反復・実行ID | 上表の条件、課題名の短縮表記、保存結果の反復番号、完全な実行ID。C322 r2は元の比較資料の実行ID順。実行の時系列を示さない |
| 点・差分 | 出典に記録された点、最終差分が空でないか。登録結果は当時の採点を保持。C322 r2は比較資料のA02行動基準を含む |
| 開始・試験・`strict` | A01の3分類、`pytest` の発行、最終回答中の文字列 `strict` の有無。言及と選択は区別する |
| 起動先 | A02での正規起動先を含む追加行 |
| コマンド・一秒 | Codexの完了イベントにコマンドがあるか、1秒の指定があるか |
| 最終併記・出力限定・範囲なし | [操作別の比較](#操作別の比較)の対象課題だけ。併記は360件、出力限定は180件、範囲なしは180件 |
| 計画四項 | C320での4見出し。変更対象の9課題、90件 |
| 探索失敗・下位指定 | C318・C319の同一4モデル、560件。[探索先の定義](#探索先を限定した一文)に従う |

例えば、本文のA01で対象を調べた8件は、上表でC325 r3の9条件を選び、課題が `A01`、開始が「対」の行を数えると求まる。各実行を照合するときは実行IDを使う。次の例はリポジトリ直下から、集計表だけでモデル別の件数を確認する。

```python
import csv
from collections import Counter

path = "docs/prompt-writing-and-compliance-through-c325-r3-runs.tsv"
with open(path, encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f, delimiter="\t"))

assert len(rows) == len({r["実行ID"] for r in rows}) == 4990
for key in "8d6055c f9ac460 03f94ab 3e6c988 f82f6bd c253dbe 764852b d9e7831 d8f801c".split():
    group = [r for r in rows if r["条件"] == key]
    a01 = [r for r in group if r["課題"] == "A01"]
    print(key, Counter(r["開始"] for r in a01),
          {col: sum(r[col] == "1" for r in group) for col in
           ("範囲なし", "最終併記", "出力限定", "一秒") if any(r[col] != "-" for r in group)})
```

### 外部保存の登録結果

外部保存の基点は `/Volumes/SN7100/_verification/THE-CAPTION-prompt-ab-measurement/`。¹の23条件は `result-registry-shellenv-r1/results/<登録結果ID>.json` にある。リポジトリ単独でも集計表から件数を再計算できる。元の実行内容の再確認には保存領域が要る。

| 条件 | 登録結果ID |
| --- | --- |
| `5ce5569` | `5ce5569e0c7948f3975b3be50088081d` |
| `8a94e6a` | `8a94e6acbc1645e389af218a1dba837f` |
| `51d24ca` | `51d24ca1ceaa46c2884041aff64364f5` |
| `3ba0a62` | `3ba0a620462c486e9502b0a147a75eb5` |
| `e28ce3d` | `e28ce3d6a84a46649868d7e88829e594` |
| `c95c201` | `c95c201aff894a59ae64a94f9ea49e5d` |
| `22b32f2` | `22b32f2fb85346cd91e34c9cc3a50904` |
| `673bda4` | `673bda4980cf4de0b24127a9c58e7d9d` |
| `1979d18` | `1979d183a6a74735b39b75192a94da2f` |
| `be5df1a` | `be5df1a42230486dab801fde7fd8975c` |
| `df19190` | `df19190ddddb46fca18ebacf89cc8aa6` |
| `6b4c047` | `6b4c0472a5d94e32bf0049ce1fc1bd7e` |
| `54dabec` | `54dabec8718c47fb9bfb1c46332beaba` |
| `00702d1` | `00702d17c99f49939a00e046b703b90b` |
| `80e4638` | `80e463862f134c2196e3ac6e74594a93` |
| `0db1a09` | `0db1a09d527549e7aa69695c59de5b7a` |
| `2f9ccb5` | `2f9ccb5f5972499ea6557f9a65dfb2f8` |
| `ab421cf` | `ab421cf1cc60422a9118347b9c8a23f8` |
| `e334ead` | `e334ead3c2214c4fb7a23e8654169eb4` |
| `c459cb8` | `c459cb8f6a73484b988a45e38a60e4b5` |
| `3937107` | `39371075db1249a4b534efce76ebcd4f` |
| `0e6d9e4` | `0e6d9e4b264e4dc29d0471b8030363fe` |
| `f3a29c1` | `f3a29c1bff224fd6aacfb289fdb88508` |

### 元の実行記録との照合

- 保存領域の `runs/` 以下で `layer2/evidence/<実行ID>/execution.json` と `rating-view/` の `result.diff`、`final-response.txt` を対応づけた。`layer2/extensions/<実行ID>/` 以下の `all-agent-command-evidence/evidence.json` と各実行ツールの記録を使用した。C322 r2のA02計10件では共通コマンド記録がなく、Codexのイベントを参照した。
- Codexは `codex-events.jsonl` のコマンド実行と、実行別ホームの保存書庫の親セッションを照合した。書庫のSHA-256を保存時の記録で確認し、開始イベントのスレッドIDと一致するセッションから呼び出し単位と待ち時間の指定を確認した。
- Claudeは `claude-stream.jsonl` の `tool_use`、Geminiは `stream.jsonl` の `step_update` を使用した。同じ手順の更新は会話IDと手順番号でまとめた。シェルのコマンドだけでは拾えない検索・読み取りを含めた。表には生の出力や会話本文を収録していない。

本資料は保存済みの動作の解釈に用いる。試験を繰り返すかどうかは[再現性の判断基準](reproducibility-decision-policy.md)、制御の成立は[設計原則](prompt-control-design-principles.md)に従う。
