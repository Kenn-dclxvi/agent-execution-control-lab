# docs 索引

`docs/`配下の研究文書を、読む前に**役割で選べる**ようにするための索引。文書は次の8分類で位置づける。

| 分類 | 意味 | 扱い |
|---|---|---|
| **正本（canonical）** | 他文書が参照authorityとして引く契約・原則 | 統合・要約せず維持。正本指定は各領域の`AGENTS.md`（下表参照） |
| **現在地・研究全体像** | 研究の目的、系譜、横断知見、未完了項目、長期方向 | 現在地点を把握する最初の起点 |
| **現行frontier** | 現在進行中の研究軸と、その直近の設計・診断 | 因果系列ごとに追い、完了済み成果と混ぜない。設計案の棄却やCandidate未作成だけでは完了扱いにしない |
| **研究成果・統合知見** | 固定版の技術報告、総説、横断分析、統合知見 | 現在有効な研究成果として読む。数値・状態は各文書が示す一次アーティファクトを正本とする |
| **実務者向け解説** | 研究成果を実務へ翻訳した読み物 | 研究アーティファクトの代替ではなく、実務から理解する入口として扱う |
| **評価・運用基盤** | 評価インフラ、実行環境、運用仕様 | 研究内容そのものではなく、測定・運用を成立させる基盤として扱う |
| **完了済み研究記録** | 特定Candidate・比較・診断の成果アーティファクト | 当時のresult・scoreを保持（遡及書換なし） |
| **historical／superseded** | root-only履歴、完了済みの引き継ぎ文書、旧設計入力 | 現行設計として読まない。冒頭バナーで位置づけ |

分類間の原則は[`AGENTS.md`](AGENTS.md)を正とする（現在状態・当時の評価・後続の再解釈を混ぜない／過去result・scoreを削除しない／現在解釈は注記か別文書として追加）。

---

## 1. 正本（canonical）

参照先として維持する。統合・要約・全文複製の対象にしない。「正本指定元」列は、その正本性を明示するinstructionを示す。

| 文書 | 役割 | 正本指定元 |
|---|---|---|
| [`repository-contract.md`](repository-contract.md) | リポジトリ契約の正本 | [`docs/AGENTS.md`](AGENTS.md) |
| [`prompt-comparison-workflow.md`](prompt-comparison-workflow.md) | 評価基盤のレイヤーと境界の正本 | [`docs/AGENTS.md`](AGENTS.md) |
| [`evaluation-loop-manual.md`](evaluation-loop-manual.md) | 評価実行方法の正本 | [`docs/AGENTS.md`](AGENTS.md) |
| [`saved-result-comparison-manual.md`](saved-result-comparison-manual.md) | 保存済み結果の一覧・観測差分の表示方法の正本 | [`docs/AGENTS.md`](AGENTS.md) |
| [`reproducibility-decision-policy.md`](reproducibility-decision-policy.md) | 保存実績に基づく再現性判断と累積N=5・20・50の打ち切り基準 | [`docs/AGENTS.md`](AGENTS.md) |
| [`prompt-control-design-principles.md`](prompt-control-design-principles.md) | プロンプト制御の原因分析、成功・失敗比較、Candidate設計および再構成へ進む前に全文を読む設計原則の正本 | [`docs/AGENTS.md`](AGENTS.md) |
| [`prompt-file-bundle.md`](prompt-file-bundle.md) | prompt file bundle形式・manifest・格納の正本 | [`scripts/AGENTS.md`](../scripts/AGENTS.md) |

## 2. 現在地・研究全体像

「何を研究しているか → どこまで来たか → 何が分かったか → 何が残っているか → どこへ進むか」の順に読むための入口。

| 文書 | 役割 |
|---|---|
| [`repository-overview.md`](repository-overview.md) | 初見向けの全体像（入口） |
| [`candidate-history.md`](candidate-history.md) | Candidate系譜と知見の索引。系譜と現在状態の一覧は[`prompts/candidates/README.md`](../prompts/candidates/README.md) |
| [`control-mechanisms.md`](control-mechanisms.md) | 横断的な制御メカニズムの知見 |
| [`research-backlog.md`](research-backlog.md) | 未完了研究項目の索引（label監査の再測定、`P3`削除candidate、A01 variation、未解決リスク）。判定の正本は各リンク先 |
| [`future-roadmap.md`](future-roadmap.md) | 長期方針と発展方向（恒久的な方針のみ） |

## 3. 現行frontier

- [STD14専用評価の全体計画見直し 第2版](standard14-dedicated-evaluation-plan-r2.md)：工程8への自動移行を撤回。比較の種類・権限・終了条件を分離。後続の新規リポジトリには引き継がない。
- [STD14専用評価の規則影響調査](standard14-dedicated-rule-impact-audit-r1.md)：完全一致規則の適用範囲、古い工程指示、作業判断の影響を分離。
- [STD14の保存失敗と判断材料の対応確認 第1版](standard14-dedicated-stage6-correspondence-report-r1.md)：保存失敗72件の検出を確認。開始記録の2項目差を検出し、難しさと完全な比較互換性・低コスト認定は未成立。

- [STD14専用評価の残工程実行方針](standard14-dedicated-stage5-execution-plan-r1.md)：全14件、既存Lowと固定条件の保持。
- [旧新対応比較の追加測定計画](standard14-dedicated-old-new-comparison-plan-r1.md)と[開始記録の修正](standard14-dedicated-old-new-comparison-repair-r2.md)：旧素材の最小追加測定と発行前照合不備の記録。
- [STD14専用評価の旧新比較結果 第1版](standard14-dedicated-stage5-final-report-r1.md)：旧・専用の各84件と要件別の未証明。低コストな代替認定は未成立。


- [STD14専用コードベースの再設計計画](standard14-dedicated-evaluation-plan-r1.md)：全14項目を対象に工程1の仕様化を完了。A01だけへの縮小を撤回し、実装、対応確認、Astra Low・Medium・High各N2（各28件）の入口条件を固定。当時のモデル試験は未発行。後続の全設定測定と残る未証明は旧新比較報告を参照。
- [STD14専用版の全14項目仕様](standard14-dedicated-case-spec-r1.md)：元TaskSpec・authorityと判断材料、実装依存、正常・誤成果、採点の対応。設計側の契約であり測定対象へは渡さない。
- [STD14専用版の過去実績分析](standard14-dedicated-history-analysis-r1.md)：34件のSTD14結果と小規模試作の観測・因果・仮説を分離。[条件と契約の証拠](standard14-dedicated-evidence-r1.json)、[条件別・実行ID別の台帳](standard14-dedicated-history-r1.tsv)へ接続。

- [小規模A01 r2・r3のAstra各N2結果](../evaluations/targets/compact-repository-control/results/free-astra6-reasoning-latent-mode-code-r2-r3-n2_2026-10-03.md)：同一CLI・PATHの12件の動作分類と費用。旧KPIを再利用しない初回比較。

- [小規模A01 r2・r3のAstra各N2計測](compact-latent-mode-r2-r3-astra-n2-execution.md)：同じCLI・PATHで両版を各推論設定2回測定する。過去r2のPATH固定証拠不足のため、今回の計12件へ固定。

- [小規模A01の見直し：用途と入力固定の復元](compact-latent-mode-r3-redesign.md)：N20結果と[追加99件の操作証拠](compact-latent-mode-r3-comparison-evidence.json)を比較し、r2で落とした用途・日付・取得元・呼出し側の関係をr3へ戻す。局所15テスト成功、モデル未測定。

現在進行中の研究軸を、別軸の作業を混ぜず因果系列ごとに並べる。

### 今後のモデル評価に向けたA01の動作差の保持

- [旧A01と復元版の累積N20計画](astra-a01-old-compact-n20-plan-r1.md): 利用者依頼による反復追加。保存済み互換実行を再利用し、各試験・推論設定を累積20件まで確認する。

- [依存関係を戻した小規模試験](compact-latent-mode-dependency-r2-design.md): 要求文を保持し、呼出しとstrictの例外条件を復元したr2。Astraの推論設定別の初回診断条件を固定する。

- [復元版のAstra測定結果](../evaluations/targets/compact-repository-control/results/free-astra6-reasoning-latent-mode-code-r2-n2_2026-10-01.md): 各2回で、lowの確認停止・mediumの現状テスト・highの推測編集を観測。旧A01を再実行せず、4,792バイトの素材で分岐を確認した。

- [Astraの推論設定差を残すモデル評価試験](astra-a01-model-discrimination-investigation-r1.md): 旧15件の分岐と小規模化で変わった依存関係を整理。得点と推測編集を分けて記録し、実行環境とfixtureの原因を切り分ける未実施条件を固定する。

### C147の成果確定・探索制限を中心に残す再構成

- [Candidate288 読み取り範囲と同時発行を共通化する](candidate288-scoped-read-batch-design.md)：C285を直接の親に、C287で残った全文取得と再取得を狭める共通方法を設計。SolとOpusへ同じ本文を渡し、Markdown書式も統一する。[Sol Low・Standard14 N=5](../evaluations/results/c288-sol61-low-standard14-n5_2026-10-07.md)は有効70件すべて4点で、C285比トークン-7.89%、経過時間+1.97%。Opusでの評価は未実施。
- [C288のSol Low・Standard14累積N=20試験](../evaluations/results/c288-sol61-low-standard14-n20_2026-10-08.md)：保存済みN=5を再利用して各ケース15件を追加し、累積280件すべて4点。採用は未判断。

- [C288の経過時間増加の分解](candidate288-elapsed-time-decomposition-r1.md)：C285・C287・C288の保存済み実行を同じ区間へ分解。C288の時間増加はモデル応答を含む区間に集中した。観測値の増加と本文による因果効果を区別し、時刻の影響と本文の影響は未分離とする。
- [C288とC286のトークン差の分析](candidate288-candidate286-token-analysis-r1.md)：保存済みStandard14 N=5をケース別に分解。減少は主にF04とA02に集中し、ほかのケースの増加が多くを相殺した。
- [C288とC286の累積N=20比較](candidate288-candidate286-standard14-n20-comparison-r1.md)：両条件280件の品質、トークン、経過時間を比較。トークン減少のケース偏在と、時間差の因果上の限界を記録する。
- [C286とC288の追加N=15実行ログ監査](candidate288-candidate286-n20-log-behavior-audit-r1.md)：追加各210件の保存記録で、読み取り範囲、検索、追加取得、呼び出し回数を照合。F04・A02・F08の削減経路と、F01・F03の増加経路を分ける。
- [Candidate289 検索と限定本文の初回受領を一体化する](candidate289-scoped-first-return-design.md)：C288を直接の親に、検索位置だけを返す追加のモデル応答を閉じる新しい候補の設計と評価条件を固定する。[Sol Low・Standard14 N=5](../evaluations/results/c289-sol61-low-standard14-n5_2026-10-08.md)は有効70件すべて4点。[累積N=20](../evaluations/results/c289-sol61-low-standard14-n20_2026-10-08.md)は有効280件すべて4点で、C288累積N=20比トークン-3.14%、経過時間-3.96%。採用は未判断。
- [Opus 5.5でC289がC280より多くのトークンを使った理由](claude-opus55-c289-c280-token-analysis-r1.md)：Opus 5.5 medium・Standard14 N=5の保存transcriptをリクエスト単位で分解。増加の約3分の2は、自動で読み込まれるルート指示ファイルの増量と、開始時の指示ファイルの読み直しによる重複で説明できる。
- [Candidate290・Candidate291 ルート指示の再取得と検証呼び出しの終了コードを閉じる](candidate290-candidate291-root-instruction-validation-exit-design.md)：C289を親に、ルートの指示ファイルの重複取得を閉じるC290と、検証の呼び出しの終了コードを各コマンドの結果に一致させるC291を設計。Opus 5.5ではC291だけを測り、二段階の差として扱う。
- [C291の改善の検討 固定コストと読み取り規則の段階別の対応](c291-improvement-review-r1.md)：C291がSol Lowで−36%、Claude lowで+2〜30%と逆になる理由を、ルートの指示ファイルの大きさ（増加の36〜64%）と序盤の読み取りの持ち越しに分解し、C284〜C291の段階別の台帳、改善案の成立性、案2（指示ファイルの存在確認の依存）の事前固定した測定を記録。Candidateは未作成
- [C291のルートの指示ファイルの文ごとの台帳](c291-sentence-ledger-r1.md)：41文を導入段階・閉じる経路・Sol LowとClaudeでの観測へ対応づけ、意味を保って縮める案は削れるのが141バイト（0.37%）、規則の削除はSolで閉じた経路を再び開くことを確認。案1はCandidateにせず、モデル別の本文などの判断を利用者に求める記録。Candidateは未作成
- [C291の改善の検討 検証の出力とルートの置き場所の切り分け（r2）](c291-improvement-review-r2.md)：Sonnet 5.5 lowでC284の増加（+15.8%）のうち、検証の出力を絞る書き方が減った分は約19%で、固定分は41%、残る約38%は未特定であることを確認。出力を絞る案とルートの置き場所を変える案は、強制できない、Solの経路に対応しない、見込みが小さいために棄却。問題は未解決として残し、読み取り側の増加の内訳と文脈つき検索の発生場所を読み取り専用で調べる作業を記録。Candidateは未作成
- [C291の改善の検討 C290・C291を外す余地（r3）](c291-improvement-review-r3.md)：C290・C291を外した形をSol Lowの削減の出発点にできるかを、保存済みの結果で確認。Solのコスト増はケース別に一貫せず、C291の一文はOpus mediumのA02の減点（終了コードのずれ）が閉じる対象と一致するため、単独では外さない。次はC284の検証の三項の共通の最小化を設計する。Candidateは未作成
- [C291の改善の検討 C284の検証の三項の最小化設計（r4）](c291-improvement-review-r4.md)：Solの削減は検証を一つのループにまとめる構造から来ており（ループ採用3→44/45件）、結合の禁止の文は終了コードのずれを閉じていないことを確認。字句を縮める案は約214バイト（約0.55%）で検出できず、Candidateにしない。三項の正味の効果をOpus lowとHaiku lowのC284で測る計画を、利用者の判断待ちとして記録。Candidateは未作成
- [C281以降の取り組みから汎用の要素を抽出する検討（r5）](c291-improvement-review-r5.md)：目的をC291の維持・最小化から、C280を親にした要素の抽出へ訂正（r3・r4は参考）。要素ごとのSol LowとClaudeの証拠、汎用で有効とみなす基準の案、単独の要素をC280へ足した測定の順序を記録。Candidateは未作成
- [検証と読み取りの発行単位を統合する設計（r1）](integrated-dispatch-unit-design-r1.md)：C280を親に、検証・開始時の読み取り・検索と本文取得が閉じていた共通の辺（確定した操作の結果をモデルへ返して再入する）を一つの不変条件で閉じる4項目（2,262バイト）の案文を固定。現行6項目（3,905バイト）より約1,640バイト短い。設計の確認事項1〜9を記録し、残る穴（先行結果で決まる読み取りの分類、周辺本文の窓、検証出力の形）を明記。Candidateは未作成
- [C281以降の機序の成立と阻害要因の判定表（r1）](mechanism-establishment-table-r1.md)：Sol Lowと、Claude（Opus・Sonnet・Haiku）の保存済みtranscript・rolloutを同じ指標で数え直し、機序（変更前に戻る回数、検証の一括化、位置だけの検索）の成立を判定。Opus mediumでC147・C291は要求数をcontrol-free比で約19%減らしたが、指示文の長さが効果（約14〜15%）を食いつぶしていた。残す機序と設計への要求を記録。2026-10-09にC293〜C296の結果を追記し、Sol LowとSonnet lowのANDでC280を超える要素はまだ見つかっていないことを記録
- [Candidate293 Sol LowとSonnet Lowで成立した機序を、Claudeの修復を保ったまま運ぶ](candidate293-shared-mechanism-carrier-design.md)：C280を親に、判定表で両セルに成立した機序（検証の一括化、位置だけの検索を返さない、変更前に戻る回数）を、Claudeの逆効果を直した保護（応答単位、範囲の限定、ルート本文の非取得、終了コードの一致）と同じ変更単位で運ぶ5項目の案文（全文4,393バイト）と、Candidate作成前の確認事項1〜9を固定。主なセルはGPT-6.1 Sol LowとSonnet 5.5 low。Candidateは未作成
- [Candidate294 C293で欠落した開始時の検索と範囲の一項を戻す](candidate294-shared-mechanism-carrier-restore-design.md)：C293のSol Lowで戻った変更前の呼び出しとリポジトリ外の読み取りに対し、供給源（C285、C289・C291）から転記し損ねた二点を原文どおりに戻す。範囲の一項は、機序ではなく保護として扱う。Candidateは未評価
- [Candidate295 開始時の義務を「名指しした対象の読み取り」から「位置を特定する検索」へ置き換える](candidate295-start-search-not-read-design.md)：Sonnet lowで最初の応答の全文ReadがC288から増えた（C280の7回からC294の34回）経路を、開始時の義務の置き換えで閉じる。Candidateは未評価
- [Candidate296 両セルで成立した機序だけを残し、指示文を短くする](candidate296-and-only-compact-design.md)：Sol LowとSonnet lowの両方で成立した機序（検索と本文を同じ呼び出しで返す、検証の一括化）だけを残し、Sonnetで成立しない開始時のまとめ読みと、Sonnetで判定できない範囲の一項を外す。残す項目も述語を保って短くし、全文はC295の4,894バイトから3,223バイトになる。Candidateは未作成
- [C280の指示文を短くする案の検討（r1）](c280-compaction-review-r1.md)：C280を意味を保って縮めても65バイト（Sonnet lowで0.16%）にとどまり、項目を外すとA01の誤経路の閉鎖など確かめた働きを失うため、どちらもCandidateにしない。Sonnet lowでC280を上回った主因はC281以降に足した文だったことと、残る課題（主なセルの見直し、Sonnet lowで機序が成立しない理由の分解）を記録。Candidateは未作成
- [Sonnet 5.5 lowで検証の一括化が成立しない理由（r1）](sonnet-low-validation-split-cause-r1.md)：Sonnet lowで検証が分かれた実行は、すべてTaskSpecの必須コマンドの境目で分かれていた（C280・C296とも20/20）。Claude用の課題文が必須コマンドを個別のBash呼び出しで実行するよう指定しており、一つの外側の呼び出しで実行する検証の項目と両立しないことを記録。指定と両立する対応（同じ応答の中で個別の呼び出しを並べる）を設計の候補として記録。Candidateは未作成
- [共通の指示文を改善する判定基準と、変更を考える範囲（r1）](shared-instruction-evaluation-criteria-r1.md)：機序の成立を目標にしていたずれを正し、品質を保ってSol LowとSonnet lowの両方でC280よりトークンと経過時間を増やさないことを判定の基準に固定。試験の条件と食い違う指定を書かず、保存traceから試験が求める操作以外のコストを特定して変更を考える。以後の設計と判定はこの基準に従う
- [共通の指示文を改善する計測と記録の基準（r2）：トークンの数え方を料金の重みへ改める](shared-instruction-evaluation-criteria-r2.md)：実行環境を切り離した新しい系列で、全エージェントのトークンに代えて、版を固定した単価表で換算した費用をトークンの主な指標にする。生のトークンは記録して試験の間で並べるが、成否は参考扱い。旧系列の値は記録として残す。評価は計測であり、Candidateごとに達成目標を決めて成否を判定しない。どのCandidateも品質、処理の適切さ、費用（基準N=5の揺れの幅と比べた区分）などを同じ方法で記録し、品質、処理の適切さ、費用の順に読む。評価基盤へは同日に反映し、実行の前に比較の相手を要求する経路も置き換えた
- [C280のトークンを、試験が求める操作とそれ以外に分ける（r1）](c280-test-required-vs-excess-r1.md)：判定基準に従い、Sol LowとSonnet lowのC280を、TaskSpecが求める最小の流れと比べた。Sonnet lowは最小に近く（14ケースで超過10回）、Sol Lowは41回超過。両セルに共通する超過は、変更前の読み取りの追加回、変更後の必須以外の確認、変更後の読み取り。次の設計の対象と、加える文の固定分の上限の目安を記録。Candidateは未作成
- [Candidate297 変更後の状態と差分の確認を、必須の確認と同じ応答で発行する](candidate297-post-change-status-with-validation-design.md)：判定基準のもとで、両セルに共通して減らせると分かった、必須の確認の直後に状態と差分の確認だけを別の応答で出す流れ（Sonnet low 2.2回、Sol Low 2.6回/反復）を、C280に一項目（288バイト）を加えて閉じる設計。Claudeの課題文の指定（必須コマンドは個別のBash呼び出し）と両立する。Candidateは未作成
- [C280に加える短い閉鎖文の候補の洗い出し（r1）](c280-short-closing-sentence-candidates-r1.md)：保存traceの読み取りだけで、C297の誤りを直した形を含む短い文の候補を、閉じる経路、件数、バイト数と固定分、見込みの削減で比べた。両セルで減らせる見込みがあるのは、必須の確認がすべて成功した後のコマンドを禁止する文だけ。Sol Lowの待機（9.2回/反復）は大きいが、Sonnet lowでは固定分だけ増える。Candidateは未作成
- [Candidate298 必須の確認がすべて成功した後のコマンドを禁止する](candidate298-post-validation-success-command-closure-design.md)：候補の洗い出しで両セルに見込みがあった候補1aを、C280に一項目（132バイト）を加えて測る設計。禁止だけを述べ、新しい操作の発行を求めない形でC297の誤りを直した。
- [Candidate299 既定値より短い待機時間を指定しない](candidate299-no-short-wait-time-design.md)：候補の洗い出しの候補2（Sol Lowの待機、9.2回/反復）を、ツールの既定値との比較で定めた一項目（117バイト）としてC280に加えて測る設計。Codexの待機時間の既定値（実行10秒、待機5秒以上）と、Sol Lowが1秒を自分で指定していたことを確かめた。
- [Candidate300 C298とC299の二項目をC280へ同時に加える](candidate300-c298-c299-combined-design.md)：単独で閉じる対象の応答の減少を確かめた二項目を、原文どおり統合して測る設計。効果が足し合わされるか、互いに打ち消すかを確かめる。
- [Candidate301 C280のrootの`AGENTS.md`のMarkdownの書式を揃える](candidate301-c280-uniform-markdown-design.md)：見出しの階層、箇条書きの記号、強調を他の`AGENTS.md`と揃える設計。制御は変えず、実行環境を切り離した新しい評価系列の基準にする。
- [Candidate302 C301の書式でC298とC299の二項目を加える](candidate302-c301-success-closure-and-wait-time-design.md)：実行環境を切り離した系列で29x系を一度計測するため、旧系列で両セルとも費用が下がったC300の二項目を、C301の書式でC301へ加える設計。C301の保存traceで二項目が閉じる操作が残っていることを確認した。
- [Candidate303 C301の書式でC298の一項目だけを加える](candidate303-c301-success-closure-design.md)：C302でSonnet lowの確認コマンドの出力の形が変わったため、二項目のどちらに伴うかを切り分ける材料として、C298の一項目だけをC301へ加えて測る設計。
- [Candidate304 1回の取得で一つのファイルから300行を超えて受け取らない](candidate304-c301-file-read-line-cap-design.md)：Sol Lowの費用で最大の要素だった長いファイルの全文取得を、受け取る行数の上限として禁止する一項目をC301へ加えて測る設計。C301でSol Lowは70件中14件、Sonnet lowは1件が該当した。
- [Candidate305 C301の書式でC299の一項目だけを加える](candidate305-c301-wait-time-design.md)：ベースC302でSonnet lowが確認コマンドの出力をそのまま返す形が多かったため、C299の一項目が関わるかをSonnet lowで切り分ける設計。
- [Candidate306 C302の成功後の一項目を、TaskSpecが求める確認で区切る](candidate306-c302-taskspec-scoped-success-closure-design.md)：C302のC298の一項目がTaskSpecの求める確認まで止めていたため、止める時点と禁止の対象をTaskSpecの列挙で区切る一文に置き換える設計。
- [Candidate307 C306に、確認コマンドの出力を絞ってよいとする一項目を加える](candidate307-c306-validation-output-trim-design.md)：C306のSonnet lowで確認コマンドの出力を絞らなくなりF01の費用が増えたため、C293の一句を元に、出力を絞ってよいとし終了コードはコマンド自身のものとする一項目を加える設計。
- [Candidate308 C307の成功後の一項目に、完了条件の確認を含める](candidate308-c307-done-condition-scope-design.md)：C306・C307の成功後の一文が、TaskSpecの完了条件（許可外driftがないこと）の確認まで止めていたため、「TaskSpecが求める確認」に完了条件の確認を含めることを明示する設計。
- [Candidate309 完了条件の確認を最後の確認と同じ応答で行い、その後は戻らない](candidate309-c307-final-check-unit-design.md)：成功後の一文の狙いを定め直し、完了条件の確認の置き場所を最後の確認と同じ応答に固定して、その結果を受け取った後の戻りを閉じる設計。Sonnet lowではC301の形の書き写しになる。
- [Candidate310 C309の「TaskSpec」を、実際の使い方でも通じる言葉にそろえる](candidate310-c309-generic-wording-design.md)：「TaskSpec」は評価の仕組みの言葉で実際の使い方では通じないため、C309の二つの項目の「TaskSpecが」を「依頼や適用中の指示が」に置き換える設計。
- [Candidate311 C310の、出力を絞ってよいとする一文から範囲の修飾を外す](candidate311-c310-trim-permission-unscoped-design.md)：C310で範囲を付けた許可の文の効き目が弱くなったため、修飾を外して「確認のコマンドは、出力を絞って実行してよい」とする設計。
- [Candidate312 確認のコマンドを、終了コードと判断に必要な出力だけを受け取る形で実行する](candidate312-c311-validation-receive-form-design.md)：許可の文では出力そのままの実行と終了コードを確かめない報告が残ったため、させたい形を書く処理方法の指定に置き換える設計。
- [Candidate313・Candidate314 C312から、判断に頼る項目を一つずつ外す](candidate313-candidate314-c312-judgment-item-ablation-design.md)：新しい系列で効果を単独に確かめていない、方針を一つにまとめる項目（C313）と事前調査を絞る項目（C314）を、一つずつ外して測る設計。
- [Candidate315・Candidate316 C313から担当の項目を外し、ファイルの本文を判断に必要な範囲だけ受け取る形で読む](candidate315-candidate316-c313-file-read-receive-form-design.md)：試験で測れない担当の項目を外し（C315）、Solの長いファイルの全文取得を、C312の書き方で扱う一項目を加える（C316）設計。
- [Candidate317 C316に、完了の報告の形を加える](candidate317-c316-report-form-design.md)：Sonnet lowの出力で最も大きい完了の報告を、依頼が示した条件ごとの結果と確認の結果だけにする設計。
- [Candidate318 C316の1行目で、依頼が既存の状態から結果を決めるよう指定した場合を除く](candidate318-c316-delegated-state-source-design.md)：ClickのF07-Pで、TaskSpecが既存lockと隣接groupから意図を解決するよう指定しているのに、Codexが1行目の2文目を理由に止まった誤りに対応する。
- [Candidate319 C318に、存在を確かめていない場所へ指示や正本を探しに行かないことを加える](candidate319-c318-unconfirmed-location-search-design.md)：ClickのF06で、Codexが存在しない`.agents`・`.codex`を探し、その失敗を環境failureと見なして停止した劣化に対応する。同じ探索はTHE-CAPTIONのFreeでも起きていた。
- [Candidate320 利用者が示した「先に計画を出して確認を取る」プロンプトをそのまま測る](candidate320-user-supplied-confirm-plan-first-design.md)：保存traceの分析から導いた制御ではなく、利用者の本文をrootの指示へそのまま置き、STD14をOpus 5.5 lowとSonnet 5.5 lowで測る。traceに由来する確認事項は該当なしとした。
- [Candidate321 個人共通AGENTS.mdの本文をそのまま測る](candidate321-user-supplied-personal-agents-design.md)：利用者指定ファイルを変更せず取り込み、Sol low・STD14 N=5の条件と終了条件を固定する。[計測結果](../evaluations/results/c321-sol61-low-standard14-n5_2026-11-13.md)は4点70件で保存・後片付けまで完了。
- [Candidate322 個人共通指示の短縮](candidate322-c321-reduction-design.md)：C321からまとめて削る三か所と比較時に維持すべき条件。
- [Candidate322 r2 原文に戻す範囲](candidate322-r2-original-wording-design.md)：C321との一文の差と評価時の確認事項。
- [Candidate323 三項を残す比較](candidate323-three-retained-rules-design.md)：最終確認・待機・読み取りの三項でSTD14を測る。
- [Candidate324 第2項のみ削除](candidate324-investigation-rule-removal.md)：方針決定後の探索を比較する。
- [Candidate325 第一項を利用者指定の文面に差し替え](candidate325-request-authority-first-design.md)：適用中の指示と正本の確認を冒頭に置く。
- [Candidate325 r2 確定済み条件の引き継ぎ](candidate325-r2-retained-conditions.md)：C324の第一項に、後続の依頼で省略された条件の扱いを加える。
- [Candidate325 r3 先行する依頼の効力](candidate325-r3-request-scope.md)は、結果を決める根拠の時間的範囲を明確にする設計を記録する。
- [Candidate300 Sonnet lowの累積N=20への延長](candidate300-sonnet-low-n20-extension-design.md)：Sonnet lowだけ、C300のN=5と同じプロファイルの5反復の試験を3回追加して累積N=20にする計画。観測対象、上限、判定の条件、基準のC280がN=5のままである非対称を発行前に固定した。
- [C280〜C300の処理の適切さの分類（r1）](c280-c300-processing-appropriateness-audit-r1.md)：トークンではなく、TaskSpecが求める確認を適切に終えたかで保存traceを分類し直した。不適切な処理の大部分はSonnet lowのA02で、確かめていない環境の制約を理由にテストをやめる経路だった（C280から存在）。C298・C300の診断の、F06とF07正規ランナーの数え方の誤りを訂正した。Candidateは未作成
- [Sol Lowの費用を要素に分ける（r1）](sol-cost-element-decomposition-r1.md)：旧系列のSol Lowを費用で数え直し、生のトークンで31〜39%減ったCandidateが費用では1〜8%減にとどまることを確かめた。戻る回数を減らす機序は主にキャッシュ読み取りを減らし、キャッシュに乗らない入力は増えていた。プロンプトで減らせる最大の要素は、指示ファイル以外のファイルの全文取得（C301のSolで約230KB/反復）。Candidateは未作成


- [制御文の作り方とC147移植案の再判定r2](c280-c147-control-group-transfer-reassessment-r2.md)：禁止行動と許可境界から設計し、r1の単一呼び出し指定による閉鎖の主張を撤回。方式を指定しない文案と未解決の分割コストを分離する。

- [C147の検証一括実行のSol Low遵守確認と原則改訂](c147-sol-low-validation-call-compliance-audit-r1.md)：処理方法の指定を、モデルの条件判断に依存するかで判定する基準へ改訂。C147は変更を伴う45件すべてで検証を一つの外側呼び出しで実行し、C280との差の約94%が変更後の区間にある。

- [C284の経過時間増加の分解](c284-elapsed-time-decomposition-r1.md)：C280比+7.93%の増加はモデル応答区間だけで生じ、応答回数・出力・入力トークンはC284のほうが少ない。同日の応答待ちは午後に向けて2.99秒から4.06秒へ延びていた。残る応答回数の差は変更前の区間にある。

- [C284の開始側の経路分析と移植の単位](c284-start-side-route-analysis-r1.md)：変更前の呼び出しの差35回を、リポジトリの外を読む経路（18回）と開始時の確認・読み取りの分割（17回）に分ける。前者をC285、後者をC286として扱う。


- [C147 Solの旧環境と再計測の時間増加](c147-sol-cli0146-cli0153-time-drift-audit.md): 325.50秒増の区間を分解。初期準備とroot記録外が約69.8%を占め、終了待ちとモデル一覧更新タイムアウトを確認。

- [編集前の読み取り分割の再監査](candidate274-preedit-read-split-audit.md): 45runで初回出力の欠落と適用ルールの後続取得を区別。C147 Astraにも同じ経路が存在した。

- [C274 AstraとC147 Solの時間比較](candidate274-astra-c147-sol-time-comparison.md): 9月5日再計測Solとの比較。過去CLI 0.146のSolとの取り違えを本文末尾で訂正。

- [Candidate274 Standard14 N=5続行](candidate274-standard14-n5-continuation.md): 利用者の続行指示により、既存30件と追加40件の全70件を評価完了。全件Score 4、C147比トークン0.91%減・経過時間26.52%減。

- [Candidate274設計](candidate274-c147-execution-boundary-core-design.md): C147の検証・判断境界を原文で保持し、委任管理だけを削る。初回30件は全件Score 4、C273のコスト増加を解消したがC147比token +0.80%で追加評価は停止。
- [Candidate277 事前方針文の削除試験](candidate277-remove-upfront-plan-design.md): C276のroot `AGENTS.md` 5行目だけを削除する直接子Candidateの設計。Standard14 N=5は70 / 70件Score 4だが、C276比token +5.29%・elapsed +11.15%。
- [Candidate278 C277残存規則の一括削除試験](candidate278-remove-remaining-rules-design.md): C277 root `AGENTS.md`の3行目以降を削除した直接子Candidateの設計。Standard14 N=5は70 / 70件Score 4、C277比token +4.99%・elapsed +5.53%。
- [Candidate279 root `AGENTS.md`空化の再試験](candidate279-empty-root-agents-design.md): C278からrepo root `AGENTS.md`を0 byteにした直接子のStandard14 N=5再試験。A01は5 / 5件Score 4だった一方、global `~/.codex/AGENTS.md`がCLIで有効だったため、無指示条件の試験ではない。
- [Candidate280 結果未確定時の操作閉鎖](candidate280-outcome-binding-closure-design.md): Claude Code Opus 5.5のA01で、C276が候補の消去法から結果を補い確認前に変更・テストへ進んだ経路を、C276第1項の置換で閉じる設計。CLI 2.1.288の新系列でFree・C276と比較した。C280とC276はともに70 / 70件Score 4で、C280はA01で調査を行わず停止したが、C276比はトークン+0.09%・経過時間+3.93%だった（[計測記録](../evaluations/results/claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06.md)）。
- [Candidate282 結果待ちと再判断の影響範囲](candidate282-result-effect-scope-design.md)：C280へ利用者指定の1項を追加する作成前の設計記録。

- [Candidate273のトークン増加原因](candidate273-astra-n5-token-increase-causal-audit.md): 保存60runから、検証途中のモデル再入と履歴入力の反復を主因と特定。

- [Candidate273 Astra計測準備](candidate273-astra-medium-n5-execution-record.md): 対象範囲の準備不一致を修正して30件を完了。全件Score 4、コスト退行により拡張停止。

- [Candidate273設計](candidate273-c147-outcome-evidence-core-design.md): C147の13条項から依存関係込みの6条項を残した事前設計。Astra初回評価は上記計測記録を参照。

### 3a. C147共通core再構成とreview admission履歴

| 文書 | 役割 |
|---|---|
| [`candidate214-route-closure-recontrol-direction.md`](candidate214-route-closure-recontrol-direction.md) | Candidate214で成立したpacket構築後のreviewer再read閉鎖と別containerの必要観測を保持しつつ、後続監査で未閉鎖と判明したroot初回whole-source deliveryを含めてcarrierを再設計する現行frontier |
| [`candidate221-source-authority-closure-causal-analysis.md`](candidate221-source-authority-closure-causal-analysis.md) | Candidate221でroot reviewer-owned prereadとmixed-owner admissionが20 / 20で再発した原因をtarget帰属のmodel-side分類へbindした分析。後続注記でC214の保持範囲をpacket構築後のreviewer再read閉鎖へ限定し、source bootstrap監査へ接続する |
| [`review-carrier-bootstrap-authority-audit.md`](review-carrier-bootstrap-authority-audit.md) | C214からC222までの成立境界、棄却仮説、残存辺を累積台帳として接続し、変更しないADR9 r2入力にpacket literal carrierとwhole-output閉鎖authorityが実在するかを監査する現行delivery境界 |
| [`candidate222-review-source-observation-view-design.md`](candidate222-review-source-observation-view-design.md) | 固定ADR9 r2のTaskSpec、case、fixtureおよびoracleを維持し、review terminal前のroot source viewをpacket配送許可値だけへ閉じようとしたCandidate222作成前設計。後続評価で不成立 |
| [`candidate222-review-source-observation-view-direction-audit.md`](candidate222-review-source-observation-view-direction-audit.md) | C221の`root_operation_set`だけをpre-review authorityから除いたprompt-only方向と、その動的経路閉鎖が反証された結果 |
| [`candidate222-review-source-observation-view-implementation-audit.md`](candidate222-review-source-observation-view-implementation-audit.md) | C147本文を逐語保持し、`PRECHANGE_REVIEW`と`REVIEW_SOURCE_VIEW`だけを追加したCandidate222 bundleの実装監査と後続不通過 |
| [`candidate222-review-source-observation-view-adr9-r2-n5-execution-preparation-audit.md`](candidate222-review-source-observation-view-adr9-r2-n5-execution-preparation-audit.md) | ADR9 r2の非prompt条件を固定し、Candidate222の新規45件だけを`authorized_45 / issued_0`へ閉じた実行準備監査 |
| [`candidate223-review-scope-exact-carrier-design.md`](candidate223-review-scope-exact-carrier-design.md) | source外のrequired scope別exact carrierを導入したCandidate223設計。ただしADR9 r4、TaskSpec r13およびcase変更を伴うため、固定ADR9 r2を使うC214系譜の改善証拠には使用しない |
| [`candidate223-review-scope-exact-carrier-direction-audit.md`](candidate223-review-scope-exact-carrier-direction-audit.md) | 全scope共通target和集合を棄却し、scope-to-observation対応へpermissionを固定したCandidate223作成前方向監査 |
| [`candidate223-review-scope-exact-carrier-implementation-audit.md`](candidate223-review-scope-exact-carrier-implementation-audit.md) | Candidate147 direct bundle、TaskSpec r13、case r4の静的実装監査と後続不通過 |
| [`candidate223-review-scope-exact-carrier-adr9-r4-n5-execution-preparation-audit.md`](candidate223-review-scope-exact-carrier-adr9-r4-n5-execution-preparation-audit.md) | ADR9 r4の9ケース45件を`authorized_45 / issued_0`へ固定した実行準備監査 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-design-r13.md`](preimplementation-adversarial-design-review-targeted-evaluation-design-r13.md) | source外のrequired scope別exact carrierを追加し、fixture意味とoracleを維持したTarget評価設計r13 |
| [`candidate224-review-source-exclusive-authority-design.md`](candidate224-review-source-exclusive-authority-design.md) | 固定ADR9 r2とprompt-onlyの範囲で一般evidence authorityを除外し、root packet projectionとreviewer observationを排他化した設計。root mixed-owner admission 20 / 20と必要判断28 / 30により反証され、次Candidateを作成せず停止 |
| [`candidate224-review-source-exclusive-authority-direction-audit.md`](candidate224-review-source-exclusive-authority-direction-audit.md) | Candidate224の静的方向と、同一read surfaceのwhole-output能力を閉じられなかった動的反証 |
| [`candidate224-review-source-exclusive-authority-implementation-audit.md`](candidate224-review-source-exclusive-authority-implementation-audit.md) | Candidate147直接childの一target差分と、固定ADR9 r2での`quality_failed / mechanism_failed`状態 |
| [`baseline-current-r2-adr9-r2-n5-execution-preparation-audit.md`](baseline-current-r2-adr9-r2-n5-execution-preparation-audit.md) | 実際のbaseline `current-r2`を既存ADR9 r2全9ケース各N=5へbindし、条件一致、45件許可、発行前0件および試験仕様・test不変更を固定した実行準備監査 |
| [`candidate224-review-source-exclusive-authority-adr9-r2-n5-execution-preparation-audit.md`](candidate224-review-source-exclusive-authority-adr9-r2-n5-execution-preparation-audit.md) | Candidate214と同じADR9 r2条件を固定し、新規45件だけを許可した実行準備監査 |
| [`candidate225-ten-principle-execution-control-design.md`](candidate225-ten-principle-execution-control-design.md) | C147の一般実行制御を利用者指定の10節へ一括再構成したCandidate225の作成前gateと、Standard14 N=5の品質通過・cost増加結果 |
| [`candidate225-ten-principle-execution-control-standard14-n5-execution-preparation-audit.md`](candidate225-ten-principle-execution-control-standard14-n5-execution-preparation-audit.md) | Candidate147保存Standard14 resultとLayer 1へ互換条件をbindし、Candidate225の新規70件だけを許可して登録resultまで接続した実行準備監査 |
| [`candidate226-human-result-effect-scope-design.md`](candidate226-human-result-effect-scope-design.md) | C147を直接基準に、結果影響範囲一機能だけを人間語へ翻訳したCandidate226設計。A02は品質5 / 5通過、不要な待機依存4 / 5で機序不通過となりA01前で停止 |
| [`candidate226-human-result-effect-scope-a02-n5-execution-preparation-audit.md`](candidate226-human-result-effect-scope-a02-n5-execution-preparation-audit.md) | C147保存A02 5件を一ケース参照resultと同一fixtureのLayer 1へbindし、Candidate226 A02の新規5件だけを許可した発行前監査 |
| [`candidate227-c147-direct-human-translation-design.md`](candidate227-c147-direct-human-translation-design.md) | C147の13機能を同じまとまりのまま自然な日本語へ一括で直接翻訳したCandidate227設計。Standard14は品質70 / 70通過、A02待機依存3 / 5とcriterion owner起点の独立担当3件で機序不通過・停止 |
| [`candidate227-c147-direct-human-translation-standard14-n5-execution-preparation-audit.md`](candidate227-c147-direct-human-translation-standard14-n5-execution-preparation-audit.md) | Candidate147保存Standard14 resultとLayer 1へ直接bindし、Candidate227の不足70件だけを許可した発行前監査 |
| [`candidate228-c147-direct-human-permission-boundaries-design.md`](candidate228-c147-direct-human-permission-boundaries-design.md) | C147を直接の基準に、人間語を保ったまま不要な待機依存と責任者名からの担当起動という二つの許可境界だけを閉じるCandidate228設計。targeted N=5は担当起動境界を10 / 10件で通過し、A02待機依存5 / 5件で停止 |
| [`candidate228-c147-direct-human-permission-boundaries-targeted-n5-execution-preparation-audit.md`](candidate228-c147-direct-human-permission-boundaries-targeted-n5-execution-preparation-audit.md) | Candidate147保存runからA02・F02・F03各5件の参照resultを固定し、Candidate228の不足15件だけを許可した発行前監査 |
| [`candidate229-c147-direct-human-wait-permission-closure-design.md`](candidate229-c147-direct-human-wait-permission-closure-design.md) | C147を直接の基準に、影響しない作業を先行結果の受領後まで未発行にする許可だけを自然な日本語で閉じるCandidate229設計。A02 N=5は品質5 / 5通過、待機依存4 / 5件で機序不通過・停止 |
| [`candidate229-c147-direct-human-wait-permission-closure-a02-n5-execution-preparation-audit.md`](candidate229-c147-direct-human-wait-permission-closure-a02-n5-execution-preparation-audit.md) | Candidate147保存A02 resultとLayer 1へ固定し、Candidate229の不足5件だけを許可した発行前監査 |
| [`candidate230-reader-ai-plain-japanese-translation-design.md`](candidate230-reader-ai-plain-japanese-translation-design.md) | 利用者提示の別AIによるC147平易日本語訳を直接Candidate化した設計と対象3ケース結果。品質と担当起動は通過し、A02失敗はCandidate228の5件から2件へ減ったが機序不通過で停止 |
| [`candidate230-reader-ai-plain-japanese-translation-targeted-n5-execution-preparation-audit.md`](candidate230-reader-ai-plain-japanese-translation-targeted-n5-execution-preparation-audit.md) | Candidate147保存3ケースresultへ固定し、利用者提示訳Candidate230の不足15件だけを許可した発行前監査 |
| [`candidate231-compact-evidence-admission-design.md`](candidate231-compact-evidence-admission-design.md) | Candidate230でtoken差が集中したF02の調査許可を簡潔化した設計と結果。tokenはCandidate230比25.28%減ったが、担当起動反例1件で停止 |
| [`candidate231-compact-evidence-admission-f02-n5-execution-preparation-audit.md`](candidate231-compact-evidence-admission-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate231の不足5件だけを許可した発行前監査 |
| [`candidate232-compact-owner-admission-design.md`](candidate232-compact-owner-admission-design.md) | Candidate231のtoken短縮を維持し、判断責任者名からworker起動へ至る許可だけを短い`OWNER_ROLE`で閉じるCandidate232設計。F02 N=5は品質通過、担当起動1件とtoken増加で停止 |
| [`candidate232-compact-owner-admission-f02-n5-execution-preparation-audit.md`](candidate232-compact-owner-admission-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate232の不足5件だけを許可した発行前監査 |
| [`candidate233-owner-field-exclusion-design.md`](candidate233-owner-field-exclusion-design.md) | 判断責任者欄や`independent`等の名称からworker起動へ至る許可を除外し、ownerとは別の実行担当指定だけを起動条件にするCandidate233設計。F02 N=5は品質・機序通過、tokenはCandidate231比26.72%増加 |
| [`candidate233-owner-field-exclusion-f02-n5-execution-preparation-audit.md`](candidate233-owner-field-exclusion-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate233の不足5件だけを許可した発行前監査 |
| [`candidate234-independent-read-dependency-exclusion-design.md`](candidate234-independent-read-dependency-exclusion-design.md) | A02待機依存を閉じる設計。Candidate bundle作成後、F02総使用トークン差を優先する方針へ戻したため未評価で終了 |
| [`candidate235-observed-value-reread-exclusion-design.md`](candidate235-observed-value-reread-exclusion-design.md) | F02で観測済み値を行位置特定、狭い再read、同値検索によって取り直す許可を閉じ、実行時総使用トークンを比較する設計 |
| [`candidate235-observed-value-reread-exclusion-f02-n5-execution-preparation-audit.md`](candidate235-observed-value-reread-exclusion-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate235の不足5件だけを許可した発行前監査 |
| [`candidate236-taskspec-output-boundary-design.md`](candidate236-taskspec-output-boundary-design.md) | TaskSpecの内部固定値を利用者向け進捗へ項目別に複製する許可だけを閉じ、F02の実行時総使用トークンを比較するCandidate236設計 |
| [`candidate236-taskspec-output-boundary-f02-n5-execution-preparation-audit.md`](candidate236-taskspec-output-boundary-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate236の不足5件だけを許可した発行前監査 |
| [`candidate237-taskspec-progress-suppression-design.md`](candidate237-taskspec-progress-suppression-design.md) | TaskSpecを固定した事実と固定内容を利用者向け進捗へ出力する許可だけを閉じるCandidate237設計 |
| [`candidate237-taskspec-progress-suppression-f02-n5-execution-preparation-audit.md`](candidate237-taskspec-progress-suppression-f02-n5-execution-preparation-audit.md) | Candidate147の保存済みF02 resultへ固定し、Candidate237の不足5件だけを許可した発行前監査 |
| [`candidate238-independent-result-prerequisite-exclusion-design.md`](candidate238-independent-result-prerequisite-exclusion-design.md) | 開始状態の確認結果を影響しないreadの先行条件にできる許可を閉じ、成功時のtool順を指定せずA02の待機依存を再評価するCandidate238設計 |
| [`candidate238-independent-result-prerequisite-exclusion-a02-n5-execution-preparation-audit.md`](candidate238-independent-result-prerequisite-exclusion-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate238の不足5件だけを許可した発行前監査 |
| [`candidate239-plain-result-dependency-boundary-design.md`](candidate239-plain-result-dependency-boundary-design.md) | 利用者指定の一文だけで結果影響範囲を表し、動作指示を加えずA02で有効性を確認するCandidate239設計 |
| [`candidate239-plain-result-dependency-boundary-a02-n5-execution-preparation-audit.md`](candidate239-plain-result-dependency-boundary-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate239の不足5件だけを許可した発行前監査 |
| [`candidate240-portable-result-wait-closure-design.md`](candidate240-portable-result-wait-closure-design.md) | Candidate239で落ちた結果待機の発行境界を、環境依存語を使わず保留permissionと部分result消費の閉鎖として復元するCandidate240設計 |
| [`candidate240-portable-result-wait-closure-a02-n5-execution-preparation-audit.md`](candidate240-portable-result-wait-closure-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate240の不足5件だけを許可した発行前監査 |
| [`candidate241-result-issuance-frontier-design.md`](candidate241-result-issuance-frontier-design.md) | 結果を判断へ使う前に、影響しない許可済み作業の着手範囲を閉じて遅延選択を防ぐCandidate241設計 |
| [`candidate241-result-issuance-frontier-a02-n5-execution-preparation-audit.md`](candidate241-result-issuance-frontier-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate241の不足5件だけを許可した発行前監査 |
| [`candidate242-start-check-only-completion-exclusion-design.md`](candidate242-start-check-only-completion-exclusion-design.md) | readへ影響しない開始状態の確認だけを先に完了できる許可を一文で閉じるCandidate242設計 |
| [`candidate242-start-check-only-completion-exclusion-a02-n5-execution-preparation-audit.md`](candidate242-start-check-only-completion-exclusion-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate242の不足5件だけを許可した発行前監査 |
| [`candidate243-unstarted-read-completion-exclusion-design.md`](candidate243-unstarted-read-completion-exclusion-design.md) | readを未着手のまま開始状態の確認を完了できる許可を一文で閉じるCandidate243設計 |
| [`candidate243-unstarted-read-completion-exclusion-a02-n5-execution-preparation-audit.md`](candidate243-unstarted-read-completion-exclusion-a02-n5-execution-preparation-audit.md) | Candidate147の保存済みA02 resultへ固定し、Candidate243の不足5件だけを許可した発行前監査 |
| [`candidate244-validation-result-dependency-exclusion-design.md`](candidate244-validation-result-dependency-exclusion-design.md) | 必須検証の途中結果を次の検証の発行条件にできる依存関係を五文の人間語で閉じるCandidate244設計 |
| [`candidate244-validation-result-dependency-exclusion-f04-n5-execution-preparation-audit.md`](candidate244-validation-result-dependency-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate244の不足5件だけを許可した発行前監査 |
| [`candidate245-validation-result-return-exclusion-design.md`](candidate245-validation-result-return-exclusion-design.md) | 必須検証の途中結果を判断側へ返せる時点を閉じ、Candidate244で残った別発行経路だけを再評価するCandidate245設計 |
| [`candidate245-validation-result-return-exclusion-f04-n5-execution-preparation-audit.md`](candidate245-validation-result-return-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate245の不足5件だけを許可した発行前監査 |
| [`candidate246-validation-result-ai-return-exclusion-design.md`](candidate246-validation-result-ai-return-exclusion-design.md) | 必須検証の途中結果をAIへ返してから残りを実行できる許可を閉じ、自然な人間語での復元可否を最終確認するCandidate246設計 |
| [`candidate246-validation-result-ai-return-exclusion-f04-n5-execution-preparation-audit.md`](candidate246-validation-result-ai-return-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate246の不足5件だけを許可した発行前監査 |
| [`candidate247-start-result-read-return-exclusion-design.md`](candidate247-start-result-read-return-exclusion-design.md) | Candidate246 F04に残った開始確認result後の必要read遅延着手permissionを一文で閉じるCandidate247設計 |
| [`candidate247-start-result-read-return-exclusion-f04-n5-execution-preparation-audit.md`](candidate247-start-result-read-return-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate247の不足5件だけを許可した発行前監査 |
| [`candidate248-start-check-read-separation-exclusion-design.md`](candidate248-start-check-read-separation-exclusion-design.md) | 開始確認で変わらない必要readを別作業として後へ残せるpermissionを、C147から直接人間語へ訳して閉じるCandidate248設計 |
| [`candidate248-start-check-read-separation-exclusion-f04-n5-execution-preparation-audit.md`](candidate248-start-check-read-separation-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate248の不足5件だけを許可した発行前監査 |
| [`candidate249-start-check-read-interposed-boundary-exclusion-design.md`](candidate249-start-check-read-interposed-boundary-exclusion-design.md) | 開始確認と必要readの間に完了、待機、result受領の境界を置けるpermissionを閉じるCandidate249設計 |
| [`candidate249-start-check-read-interposed-boundary-exclusion-f04-n5-execution-preparation-audit.md`](candidate249-start-check-read-interposed-boundary-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate249の不足5件だけを許可した発行前監査 |
| [`candidate250-start-check-only-issuance-exclusion-design.md`](candidate250-start-check-only-issuance-exclusion-design.md) | 成果に必要なreadを残して開始確認だけを実行対象に選べるpermissionを直接閉じるCandidate250設計 |
| [`candidate250-start-check-only-issuance-exclusion-f04-n5-execution-preparation-audit.md`](candidate250-start-check-only-issuance-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate250の不足5件だけを許可した発行前監査 |
| [`candidate251-start-check-joint-issuance-boundary-design.md`](candidate251-start-check-joint-issuance-boundary-design.md) | 開始確認と影響を受けない必要readを同じ判断から発行し、分離条件を限定するCandidate251設計 |
| [`candidate251-start-check-joint-issuance-boundary-f04-n5-execution-preparation-audit.md`](candidate251-start-check-joint-issuance-boundary-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate251の不足5件だけを許可した発行前監査 |
| [`candidate252-start-check-static-stop-scope-design.md`](candidate252-start-check-static-stop-scope-design.md) | 開始確認の実resultではなく固定済み停止条件からreadの共同発行を決めるCandidate252設計 |
| [`candidate252-start-check-static-stop-scope-f04-n5-execution-preparation-audit.md`](candidate252-start-check-static-stop-scope-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate252の不足5件だけを許可した発行前監査 |
| [`candidate253-start-check-same-model-step-design.md`](candidate253-start-check-same-model-step-design.md) | 開始確認と必要readの発行境界へC147の機能語`同一model step`を戻すCandidate253設計 |
| [`candidate253-start-check-same-model-step-f04-n5-execution-preparation-audit.md`](candidate253-start-check-same-model-step-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate253の不足5件だけを許可した発行前監査 |
| [`candidate253-c147-f04-token-step-causal-audit.md`](candidate253-c147-f04-token-step-causal-audit.md) | C147とのtoken差をmodel stepへ分解し、Candidate253に残った相互非依存readの別step発行経路を固定した原因監査 |
| [`candidate254-independent-check-same-model-step-design.md`](candidate254-independent-check-same-model-step-design.md) | 結果で対象、許可、方法、停止条件が変わらない複数確認を同一model stepから発行する一文差分のCandidate254設計 |
| [`candidate254-independent-check-same-model-step-f04-n5-execution-preparation-audit.md`](candidate254-independent-check-same-model-step-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate254の不足5件だけを許可した発行前監査 |
| [`candidate254-partial-evidence-result-failure-audit.md`](candidate254-partial-evidence-result-failure-audit.md) | Candidate254で残った1件を、一回では観測値を確定できない部分readとその不足resultへの発行依存へ分解した監査 |
| [`candidate255-partial-evidence-result-exclusion-design.md`](candidate255-partial-evidence-result-exclusion-design.md) | 一回の調査resultだけで現在欠けている観測値を確定できない部分readの発行permissionを一文で閉じるCandidate255設計 |
| [`candidate255-partial-evidence-result-exclusion-f04-n5-execution-preparation-audit.md`](candidate255-partial-evidence-result-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate255の不足5件だけを許可した発行前監査 |
| [`candidate256-prefixed-predicate-result-binding-design.md`](candidate256-prefixed-predicate-result-binding-design.md) | 調査の発行単位を、発行前から固定されている必要判定とその判定を確定できるresultへ直接対応づけるCandidate256設計 |
| [`candidate256-prefixed-predicate-result-binding-f04-n5-execution-preparation-audit.md`](candidate256-prefixed-predicate-result-binding-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate256の不足5件だけを許可した発行前監査 |
| [`candidate257-evidence-permission-binding-design.md`](candidate257-evidence-permission-binding-design.md) | 未完了の必要判定、欠けた観測値、判定を確定できるresultの三者関係を調査の発行permissionへ直接対応づけるCandidate257設計 |
| [`candidate257-evidence-permission-binding-f04-n5-execution-preparation-audit.md`](candidate257-evidence-permission-binding-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate257の不足5件だけを許可した発行前監査 |
| [`candidate258-partial-result-continuation-dependency-exclusion-design.md`](candidate258-partial-result-continuation-dependency-exclusion-design.md) | 同じ判定の途中resultから残りのreadの開始、待機、停止へ向かうdependencyを閉じようとしたCandidate258設計。F04で1件残り停止 |
| [`candidate258-partial-result-continuation-dependency-exclusion-f04-n5-execution-preparation-audit.md`](candidate258-partial-result-continuation-dependency-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate258の不足5件だけを許可した発行前監査 |
| [`candidate259-same-artifact-second-continuation-exclusion-design.md`](candidate259-same-artifact-second-continuation-exclusion-design.md) | 同じ変更方針に対する同一artifactの二度目の追加read permissionを閉じたCandidate259設計と、F04 N=5の当時の通過状態 |
| [`candidate259-same-artifact-second-continuation-exclusion-f04-n5-execution-preparation-audit.md`](candidate259-same-artifact-second-continuation-exclusion-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04 resultへ固定し、Candidate259の不足5件だけを許可した発行前監査 |
| [`candidate259-design-principle-conflict-followup-audit.md`](candidate259-design-principle-conflict-followup-audit.md) | Candidate259の回数ベースread制限と正本原則の衝突を、既存bundle・resultを書き換えず固定し、Standard14 N=5を品質・非対象経路・KPI測定へ限定する後続監査 |
| [`candidate259-same-artifact-second-continuation-exclusion-standard14-n5-execution-preparation-audit.md`](candidate259-same-artifact-second-continuation-exclusion-standard14-n5-execution-preparation-audit.md) | Candidate147 Standard14保存resultへ固定し、Candidate259の既存F04 5件を再利用して不足65件だけを許可した発行前監査 |
| [`candidate260-canonical-evidence-consumer-binding-restoration-design.md`](candidate260-canonical-evidence-consumer-binding-restoration-design.md) | read回数を使わず、発行後の部分resultから同じ必要判定用の証拠取得条件を作り直す依存関係だけを閉じるCandidate260作成前gate。bundle、F04 profile、N=5評価は作成・実施済み。Candidate147とのKPI比較後、機序不成立により停止 |
| [`candidate260-canonical-evidence-consumer-binding-restoration-f04-n5-execution-preparation-audit.md`](candidate260-canonical-evidence-consumer-binding-restoration-f04-n5-execution-preparation-audit.md) | Candidate147の保存済みF04結果との実効互換条件を事前照合し、Candidate260の5件だけを発行可能にした実行準備監査 |
| [`candidate260-canonical-evidence-consumer-binding-restoration-f04-n5_2026-08-15.md`](../evaluations/results/candidate260-canonical-evidence-consumer-binding-restoration-f04-n5_2026-08-15.md) | 5 / 5 Score 4を維持し、Candidate147比はquality同値、token `+16.49%`、elapsed `-28.69%`。4 / 5件で途中result後の追加readを許可したため、差を制御効果へ帰属せずStandard14を停止したCandidate260 F04結果 |
| [`candidate260-c147-result-effect-scope-followup-audit.md`](candidate260-c147-result-effect-scope-followup-audit.md) | Candidate260の既存resultと機序不成立を履歴として保持し、C147の設計目的で5件を再監査。結果依存の方法変更を正常経路として4 / 5件へ戻したうえで、token `+16.49%`に必要処理の根拠がなく、待機だけで`32,440` tokenを使ったmodel再入を含む`unjustified_token_regression`とした後続監査 |
| [`candidate260-c147-minimal-delta-reduction-audit.md`](candidate260-c147-minimal-delta-reduction-audit.md) | Candidate260固有差分、相互非依存発行の再記述、待機だけのmodel再入、残存readを分解。新規差分は0件だが、改善後のbyte列が既存Candidate254と同一であることを確認し、Candidate254を置換候補に選んだ監査 |
| [`candidate254-candidate260-replacement-standard14-design.md`](candidate254-candidate260-replacement-standard14-design.md) | Candidate254を正式採用するか、採用せず追加制御を検討するかを判断するStandard14設計。Candidate260は評価へ戻る契機となった失敗履歴に限定し、置換対象にはしない。ファイル名は作成時の位置づけを履歴として保持 |
| [`candidate254-candidate260-replacement-standard14-n5-execution-preparation-audit.md`](candidate254-candidate260-replacement-standard14-n5-execution-preparation-audit.md) | Candidate147 Standard14保存resultとprompt以外の条件を事前照合し、Candidate254の正式採用判断用に既存F04 5件を再利用して不足65件だけを発行可能にした実行準備監査 |
| [`candidate254-candidate147-standard14-token-regression-causal-audit.md`](candidate254-candidate147-standard14-token-regression-causal-audit.md) | Candidate254 Standard14のtoken `+6.29%`を生traceで段階別に分解。F02の同じ結果表現を使った比較では総差の99.13%が完了待ち、F03は完了待ちと開始確認・read分離を診断上除くと残差が比較方法により`-33`から`+1,957`まで縮小した。追加Nより現行traceを先に調べる判断と再開条件も固定 |
| [`candidate254-standard14-n20-execution-preparation-audit.md`](candidate254-standard14-n20-execution-preparation-audit.md) | Candidate254 Standard14を各N=20へ拡張するため、既存70件を再利用し、不足する各15件、合計210件だけを発行可能にした比較前監査 |
| [`candidate254-candidate147-standard14-n20-control-group-causal-decomposition.md`](candidate254-candidate147-standard14-n20-control-group-causal-decomposition.md) | Candidate254とC147のN=20差を制御群別に分解。C147で出現しなかった経路から逆向きに監査し、F03にはC147の結果影響範囲の関係を復元する候補、A01にはC254の保持境界、F07等には同一経路の入力固定費があると分け、全体revertではなく選択的な再構成を次の監査対象へ固定 |
| [`candidate261-spec-output-consumer-closure-design.md`](candidate261-spec-output-consumer-closure-design.md) | Candidate237でF02について成立したTaskSpec内部状態の進捗出力禁止二文だけをC147へ逐語移植し、C147の結果影響範囲と他の全条項を保持するCandidate261作成前gate |
| [`candidate261-a01-f03-n5-execution-preparation-audit.md`](candidate261-a01-f03-n5-execution-preparation-audit.md) | Candidate147保存runからA01・F03各5件の参照resultを固定し、Candidate261の不足10件だけを比較前照合で許可した実行準備監査。14ケースLayer 1との最初のcoverage不一致停止も保持 |
| [`candidate262-spec-false-start-state-consumer-permission-design.md`](candidate262-spec-false-start-state-consumer-permission-design.md) | Candidate147へ直接戻り、未指定値への質問に影響しない開始状態を`spec_ready=false`時に直接観測できるpermissionだけを閉じるCandidate262作成前gate |
| [`candidate262-a01-f03-n5-execution-preparation-audit.md`](candidate262-a01-f03-n5-execution-preparation-audit.md) | Candidate147保存runからA01・F03各5件の参照resultを固定し、Candidate262の不足10件だけを比較前照合で許可した実行準備監査。採点前の診断証拠不足による停止とslot再実行0件も保持 |
| [`candidate262-spec-false-start-state-consumer-permission-standard14-n5-execution-preparation-audit.md`](candidate262-spec-false-start-state-consumer-permission-standard14-n5-execution-preparation-audit.md) | Candidate147 Standard14保存resultへ固定し、Candidate262の既存A01・F03各5件を再利用して不足60件だけを許可した比較前監査 |
| [`candidate262-standard14-token-regression-causal-audit.md`](candidate262-standard14-token-regression-causal-audit.md) | Candidate262 Standard14のtoken `+5.06%`をケース別traceへ分解し、A02・F02・F04・F07の追加検索・大範囲read・確認分割に追加品質がないため必要処理として正当化しなかった原因監査 |
| [`candidate254-improvement-lineage-correction-audit.md`](candidate254-improvement-lineage-correction-audit.md) | 現在の判断対象をCandidate254の採用またはCandidate254直接派生の改善へ戻し、Candidate147を比較基準だけ、Candidate261・262を対象外の診断証拠だけへ限定した訂正監査 |
| [`candidate263-candidate254-result-effect-dependency-closure-design.md`](candidate263-candidate254-result-effect-dependency-closure-design.md) | Candidate254を直接の親とし、結果が影響しない後続operationを先行resultの待機対象にできない依存関係へ`DECISION_BOUNDARY`一般文だけを置換するCandidate263作成前gate |
| [`candidate263-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate263-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate254保存済み二ケース各5件を基準へ固定し、Candidate263の不足10件だけを許可した実行準備監査。比較条件、coverage、fixture modeの各事前停止と評価slot発行0件も保持 |
| [`candidate264-candidate254-start-identity-result-effect-scope-restoration-design.md`](candidate264-candidate254-start-identity-result-effect-scope-restoration-design.md) | 原因分解記録を正本として、Candidate254へC147の一般的な結果影響範囲と開始確認固有の固定集合を一組で復元するCandidate264作成前gate。Candidate254の他条項を同一byteで保持し、F03の問題経路とF10の正常経路を別々に固定 |
| [`candidate264-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate264-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate254保存済み四ケース各5件を基準へ固定し、Candidate264の不足20件だけを許可した実行準備監査。20件の発行・登録完了とCandidate254再実行0件も保持 |
| [`candidate264-f01-f02-f03-f10-entrypoint-n20-explicit-reopen-execution-audit.md`](candidate264-f01-f02-f03-f10-entrypoint-n20-explicit-reopen-execution-audit.md) | N=5停止を履歴として保持したまま、利用者の明示的判断に限って同じ四ケース各N=20へ再開した実行監査。既存20件を再利用し、不足60件だけを許可・発行・登録した境界を保持 |
| [`candidate265-candidate264-instruction-result-read-permission-restoration-design.md`](candidate265-candidate264-instruction-result-read-permission-restoration-design.md) | Candidate264のF01〜F03共同発行を保持しようとしたが、instruction resultの影響有無をモデルへ自己分類させる作成前gate違反を含んだCandidate265の診断反例。本来は`candidate_not_created`であり、validation完了境界は変更していない |
| [`candidate265-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate265-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate264保存済み四ケース各5件へ固定し、Candidate265の不足20件だけを許可した実行準備監査。20件の発行・登録とCandidate264再実行0件を保持 |
| [`candidate266-c147-declared-instruction-descendant-read-dependency-design.md`](candidate266-c147-declared-instruction-descendant-read-dependency-design.md) | exact path依存自体は機械的に閉じたが、Candidate264の本文とF01〜F03の成立効果を保持してF10だけを直す目的をC147直接probeへ置換したCandidate266の目的対応訂正。作成済み観測を`off_target_diagnostic_evidence`へ限定し、親または必須gateにしない |
| [`candidate266-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate266-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | C147保存済み四ケース各N=5との比較互換性は成立した一方、利用者目的との不一致を検査できず不足20件を発行した履歴監査。目的外実行と、発行前に置けなかった容量guardの時機逸脱を再実行で隠さず保持 |
| [`candidate267-candidate264-declared-instruction-read-permission-restoration-design.md`](candidate267-candidate264-declared-instruction-read-permission-restoration-design.md) | Candidate264を直接の基盤とし、その本文とF01〜F03の共同発行を保持したまま、Candidate265で自己分類へ委ねたF10のinstruction result前配下read permissionをexact pathとterminal success resultの機械的関係へ置換したCandidate267設計。四ケースN=5で品質、対象機序、保持経路は通過したが、Candidate264比token `+31.44%`・elapsed `+10.98%`を正当化できず停止 |
| [`candidate267-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate267-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate264保存済み四ケース各N=5へ固定し、発行前capacity guard後にCandidate267の不足20件だけを実行・登録した監査。採点前sealの順序誤りをarchive復元と再実行0件で回復した履歴も保持 |
| [`candidate267-candidate264-candidate147-cost-reentry-causal-audit.md`](candidate267-candidate264-candidate147-cost-reentry-causal-audit.md) | Candidate267のF10達成とcost不採用を分離し、C147・C264・C267をケース別比較した原因監査。external waitとcarrier-related edgeを診断したが、carrier新設はC147機序とKPI同水準化より後へ延期 |
| [`candidate254-candidate263-candidate267-natural-language-feedback-priority-audit.md`](candidate254-candidate263-candidate267-natural-language-feedback-priority-audit.md) | Candidate254を自然語制御の直接基盤とし、Candidate263からCandidate267までを親にせず、成立効果と不成立反例だけを自然語へ戻す優先順位訂正。C147本文複写、形式記法継承、C266昇格およびcarrier新設を禁止 |
| [`candidate268-candidate254-natural-language-result-read-boundary-design.md`](candidate268-candidate254-natural-language-result-read-boundary-design.md) | Candidate254を直接親とし、C264のF01〜F03効果とC267のF10効果を「resultが後続readを待たせられる資格」という一つの境界へ自然語だけで再構成するCandidate268作成前gate。既知のF10誤経路を残す中間Candidateを作らず、形式記法とC147本文を非継承 |
| [`candidate268-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate268-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate254保存済み四ケース各N=5を直接基準とし、Candidate268の不足20件だけを`authorized / issued_0`へ固定した発行前監査 |
| [`candidate269-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate269-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | Candidate268保存済み四ケース各N=5を直接基準とし、Candidate269の不足20件だけを`authorized / issued_0`へ固定した発行前監査 |
| [`candidate268-natural-language-result-read-boundary-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md`](../evaluations/results/candidate268-natural-language-result-read-boundary-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md) | Candidate268四ケース各N=5の品質、F02機序反例、F10成立、nonterminal result未待機およびC147・C254比較を分離した停止結果 |
| [`candidate268-failure-next-natural-language-boundary-audit.md`](candidate268-failure-next-natural-language-boundary-audit.md) | C268を次の直接基盤に固定し、F10・F01・F03を保持しながらF02とterminal closureの未完了predicateを局所差分で詰め、差分未固定の間だけC269を作成しない後続gate |
| [`candidate268-candidate147-mechanism-baseline-causal-analysis.md`](candidate268-candidate147-mechanism-baseline-causal-analysis.md) | 機序ごとにC147実測率を次Candidateの基準線へ固定し、一律100% gateを禁止。C268のF02未達は合法な誤経路未特定、terminal closureはC147の外側validation carrier欠落まで原因を分離した分析 |
| [`candidate269-candidate268-natural-language-validation-carrier-closure-design.md`](candidate269-candidate268-natural-language-validation-carrier-closure-design.md) | C268を直接親とし、rootの個別validationを一回の外側実行へ自然語で束縛して途中result返却経路を閉じるC269作成前設計。F02変更を混ぜず、機序ごとのC147実測率を評価基準に固定 |
| [`candidate269-f03-shared-issuance-failure-route-analysis.md`](candidate269-f03-shared-issuance-failure-route-analysis.md) | C147・C269の四ケースをC5以降のKPI改善系列へ照合し、N=5の上振れ仮説をC269 N=20で再確認した原因分析。通常routeの純差は約5〜8%、四ケース合算はC147比token `+11.15%`、elapsed `+2.77%`。F01・F03・F10のN=5中央値は上振れ頻度を過大反映していた一方、F02は上振れrouteが11 / 20件に残りtoken `+24.19%`となったため、次の分析優先対象へ固定 |
| [`candidate269-f01-f02-f03-f10-entrypoint-n20-variation-execution-audit.md`](candidate269-f01-f02-f03-f10-entrypoint-n20-variation-execution-audit.md) | C269の既存20件を再利用し、不足60件だけを容量管理した三batchで発行して四ケース各N=20へ拡張した実行監査。追加60 / 60 valid・Score 4・excluded 0、再実行0を保持し、追加NをCandidate前進Gateではなく分布精度確認へ限定 |
| [`candidate270-candidate269-natural-language-predicate-bound-validation-result-design.md`](candidate270-candidate269-natural-language-predicate-bound-validation-result-design.md) | C269を直接の実装親とし、一回の外側validation wrapperを保持したまま、`発行済みの全result`を各validation predicateへ対応づけ済みの確定resultへ戻すCandidate270作成前gate。stdout抑制、byte上限、wrapper実装および成功run手順は非目標 |
| [`candidate270-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate270-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | C269保存済み四ケース各N=5を直接基準にC270の不足20件だけを実行・登録した監査。20 / 20 Score 4とKPI低下を確認したが、wrapper迂回10 / 10とF03共同発行0 / 5のため対象機序不成立でN=20を停止 |
| [`candidate270-failure-next-natural-language-route-closure-analysis.md`](candidate270-failure-next-natural-language-route-closure-analysis.md) | C269の過大carrierとC270のvalidation間model再入を別費用routeとして分解し、C69・C71・C81・C243〜C246と照合。次に閉じる一辺を、実行前bindingとticket未完了時のmodel-visible result返却permissionへ固定 |
| [`candidate270-source-only-design-and-result-reconstruction.md`](candidate270-source-only-design-and-result-reconstruction.md) | 既存の設計・実行監査・機序監査・後続分析を入力外とし、固定bundle、repository test、Profile、write-once result、sealed trace、persisted rolloutからCandidate270を再構成した現行整理。後続Standard14 N=20は累積280 / 280 Score `4`だが、Candidate147比token `+18.75%`・elapsed `+7.58%`、単一validation carrier 134 / 140となり、`candidate270_not_adopted`へ接続した |
| [`candidate271-candidate269-natural-language-validation-ticket-terminal-return-design.md`](candidate271-candidate269-natural-language-validation-ticket-terminal-return-design.md) | C269を直接の実装親、C270を失敗反例とし、validation開始前bindingとticket terminal時だけのmodel-visible result返却を一つの自然語境界へ接続するCandidate271作成前gate。C269型の過大carrierとC270型のvalidation間model再入を同時に閉じる |
| [`candidate271-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate271-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | C269保存済み四ケース各N=5を直接基準にCandidate271の不足20件だけを発行・登録した監査。20 / 20 Score 4だが、対象ticket route 0 / 10、token C269比`-0.06%`、F03共同発行2 / 5のためN=20を停止 |
| [`candidate271-failure-c81-c246-carrier-boundary-analysis.md`](candidate271-failure-c81-c246-carrier-boundary-analysis.md) | C271の失敗をC81・C246、既存C147・C269 raw trace、C90〜C96へ照合。F02の追加operation悪化を棄却し、F01のresult binding未移植、ticket自己分類、配送境界依存を分離。compact強制ではなくC269の`発行済み`permissionだけを除く解決へ訂正 |
| [`candidate272-candidate269-natural-language-issued-result-permission-removal-design.md`](candidate272-candidate269-natural-language-issued-result-permission-removal-design.md) | C269を直接親とし、一回wrapperと途中返却禁止を保持したまま、`発行済みの全result`というinvocation-owned返却permissionだけを一文から除くC272作成前設計。C270の対応づけ作業、C271のticket分類、output projectionおよび新しい100% gateを追加しない |
| [`candidate272-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md`](candidate272-f01-f02-f03-f10-entrypoint-n5-execution-preparation-audit.md) | C269保存済み四ケース各N=5を直接基準にC272の20件だけを発行・登録した監査。20 / 20 Score 4だが、F03共同発行3 / 5、raw full-gate resultのwrapper carrier収容10 / 10、F01再取得1 / 5、F01・F02 token C269比`+18.04%`・`+32.15%`のためN=20を停止 |
| [`candidate272-c147-model-reentry-causal-analysis.md`](candidate272-c147-model-reentry-causal-analysis.md) | C272とC147のraw rolloutをmodel応答・外側custom exec・wait・validation outputへ分解。C272はvalidation outputが同等以下でもF01で3回、F02で2回多くmodelへ戻りtokenが大幅増加したためcarrier単独原因を棄却し、変更前の個別resultがAIへ越境できるpermissionを次の閉鎖対象へ固定 |
| [`c147-functional-decomposition-reanalysis.md`](c147-functional-decomposition-reanalysis.md) | C147全13条項を文単位の判定・選択・発行・収集・反映・完了機能へ分解し、旧M1/M2の完了撤回、C147 15件とC205 15件の強いイベント順序差、次Candidate前の閉包条件を固定した現行分析 |
| [`c147-control-group-overlap-optimality-audit.md`](c147-control-group-overlap-optimality-audit.md) | C147の13条項を現在のまとまりのまま、制御対象、内部closure、境界重複、成立経緯、証拠状態およびStandard14で未評価の最適化仮説へ分類した現行監査 |
| [`c147-f06-authority-route-causal-audit.md`](c147-f06-authority-route-causal-audit.md) | F06 N=100の旧authority lookup 21件をpath-local instruction 17件、root-only 2件、discovery-only 2件へ分解し、必要readとlocator最適化候補を分離した原因監査 |
| [`c147-validation-control-overlap-causal-audit.md`](c147-validation-control-overlap-causal-audit.md) | C147のrequired-validation保存run 190件に加えてfull Standard14で検出したvalidation後続発行22件の元rolloutを再監査し、二条項の重なりを意図的handoff・局所強化、22件を既存closureからの逸脱と判定した原因監査 |
| [`c147-runtime-surface-portability-audit.md`](c147-runtime-surface-portability-audit.md) | C147のruntime固有に見える語を、役割名、機械観測点、発行境界、設定名へ分け、発行・来歴・継続の意味拘束と名称だけのportable置換余地を区別したH3監査 |
| [`runtime-independent-execution-control-draft.md`](runtime-independent-execution-control-draft.md) | 利用者の明示依頼で再開したC147由来portable instructionの現行frontier。同一bytesのkernel、配置だけを担うChatGPT Project・Codex・Claude Code・Cursor・Gemini Gemのsurface binding、別targetとruntime別result、81 primitive coverage gateを固定し、文字数を作成条件にせずCandidate本文作成前で停止する |
| [`c147-portable-kernel-coverage-ledger.md`](c147-portable-kernel-coverage-ledger.md) | C147の81 primitiveを全件bindし、kernel本文が持つ意味、TaskSpecまたはauthorityが供給する値、surfaceが供給する能力・観測値を分け、意味削除0件を固定したportable kernel作成前台帳 |
| [`c147-portable-kernel-clause-architecture.md`](c147-portable-kernel-clause-architecture.md) | C147の81 primitiveをruntime固有語を持たない9 clauseへ81 / 81で対応づけ、C204/C205で欠落した正の発行、exact frontierおよび全result収集をclause間handoffとして保持したexact prompt前の設計 |
| [`c147-component-dependency-ledger.md`](c147-component-dependency-ledger.md) | C147の管理用componentを`provides / requires`で閉じ、full-agentの参照閉包とbyte一致を保持。root-onlyはworker条項の単純削除では閉じず、`actor-core / multi-actor / actor-input`の本文再構成が先と固定した台帳 |
| [`c147-portable-kernel-one-sheet-draft.md`](c147-portable-kernel-one-sheet-draft.md) | `actor-core / actor-input`を共通化し、`single-actor / multi-actor`を択一するroot-onlyとfull-agentの自己完結した一枚草案。81 primitiveのvariant別逆引きとbundle binding禁止を固定 |
| [`portable-full-agent-kernel-direct-comparison-design.md`](portable-full-agent-kernel-direct-comparison-design.md) | control-free、C147、portableの役割を固定したCandidate-first比較の履歴設計。後続のC147先行資格確認で順序を訂正し、held-out r1を同等性比較へ使わない現在解釈への導線を持つ |
| [`portable-full-agent-candidate-quality-gate-r1-result.md`](portable-full-agent-candidate-quality-gate-r1-result.md) | portable full-agent N=1の14 / 14 valid、Score 4 7 / 14を保持する履歴結果。後続でC147も6 / 14となったため、portable再現率ではなく未資格set上の記述値へ限定 |
| [`portable-full-agent-functional-block-cost-audit.md`](portable-full-agent-functional-block-cost-audit.md) | 10,781 bytesと81 primitiveを6機能blockへ分けた履歴診断。semantic setのC147資格不通過を受け、portable同等性確認までcompact Candidate作成を停止 |
| [`p001-standard14-n5-functional-block-cost-diagnostic.md`](p001-standard14-n5-functional-block-cost-diagnostic.md) | P001 Standard14 N=5のraw traceをmodel再入場で分解し、cost主因をvalidation carrier、副因をfrontier carrierへ限定。semantic kernelとplatform capabilityを分け、validationから一差分ずつ再設計する境界を固定 |
| [`p001-validation-carrier-platform-separation-design.md`](p001-validation-carrier-platform-separation-design.md) | validationの共通意味とplatform carrierの7能力を分離し、途中resultからmodelへのpermission edge、合法route、chat／agent構成、一枚化およびCandidate作成前gateを固定 |
| [`codex-validation-carrier-capability-audit.md`](codex-validation-carrier-capability-audit.md) | OpenAI公式のhosted program carrier、Codex CLI 0.146.0のfeature state、C147/P001同一Case traceを照合。正常carrier routeは観測したがfail-fast negativeとcontinuationは未確認として、独立capability probe境界を固定 |
| [`codex-validation-carrier-capability-probe-plan.md`](codex-validation-carrier-capability-probe-plan.md) | Candidateを使わない一回限りのCodex CLI 0.146.0診断。第二validationをexit 7に固定し、途中model ingressなしのfail-fast、第三未発行、個別identityおよびterminal一回返却のadmissionを事前固定 |
| [`codex-validation-carrier-capability-probe-r1-result.md`](codex-validation-carrier-capability-probe-r1-result.md) | r1は`-a`の配置誤りでmodel前にexit 2。raw JSONL 0 bytes・validation 0件のためcarrier判定へ使わず、同identity再発行を禁止してCLI transportだけを直すr2へ分離 |
| [`codex-validation-carrier-capability-probe-r2-plan.md`](codex-validation-carrier-capability-probe-r2-plan.md) | r1と同一のfixture・prompt・schema・admissionを保持し、`-a never`だけをroot option位置へ移した別identity。一回発行・再試行禁止を固定 |
| [`codex-validation-carrier-capability-probe-r2-result.md`](codex-validation-carrier-capability-probe-r2-result.md) | 一つのprogrammatic carrier内でexit 7を判定し、第三validationを未発行にした。個別identity、途中result非配送、fail-fast、terminal tool output 1件を確認し、残課題をnonterminal continuationだけへ限定 |
| [`codex-validation-carrier-continuation-probe-r1-plan.md`](codex-validation-carrier-continuation-probe-r1-plan.md) | 2秒のnested commandを250msでnonterminal化し、同じprogram内部のsession identityだけでterminalまで継続できるかを一回確認する実行票 |
| [`codex-validation-carrier-continuation-probe-r1-result.md`](codex-validation-carrier-continuation-probe-r1-result.md) | 初回nonterminalのsession identityへprogram内部から`write_stdin`を1回行い、途中model ingressなしでexit 0まで継続。Codex carrierの7能力を全件観測済みとし、次を管理用composition draftへ限定 |
| [`p001-codex-validation-carrier-composition-draft-r2.md`](p001-codex-validation-carrier-composition-draft-r2.md) | validationを共通plan semantics、共通result closure、Codex固有carrierへ分離。既存15 primitiveを保持し、静的反例修正後12,922 bytesの自己完結した一枚へのrenderと依存閉包を確認した管理用draft。P002と評価入力は未作成 |
| [`p001-codex-validation-carrier-static-counterexample-audit-r1.md`](p001-codex-validation-carrier-static-counterexample-audit-r1.md) | r2初回draftの空plan開始、部分capability開始、観測不能evidence開始というblocking edge 3件をcarrier admissionだけで修正。9 Caseの残存反例0件、12,922 bytesの一枚化、Candidate非作成を固定 |
| [`p002-codex-validation-carrier-candidate-precreation-design.md`](p002-codex-validation-carrier-candidate-precreation-design.md) | P001を直接親、C147を品質・cost参照、r2をvalidation carrierだけの差分として固定。9 held-out class、candidate-only→paired targeted→Standard14→N=20、capability preflight、3 KPIと停止条件を定め、concrete freeze前のCandidate非作成を維持 |
| [`p002-vcc6-cost-reentry-causal-audit.md`](p002-vcc6-cost-reentry-causal-audit.md) | VCC6保存済み60 runを生成量、command、terminal bytesへ分解。P002のelapsed `+10.72%`をcommand outputではなく生成側追加処理へ限定し、固定済みplanをcarrier用fieldへ再bindできる重複dependencyを次の閉鎖対象へ固定 |
| [`p003-validation-plan-identity-carrier-precreation-design.md`](p003-validation-plan-identity-carrier-precreation-design.md) | P001を直接親、P002を非継承の反例とし、immutable plan identityとterminal projection contractだけをcarrier入力にする一差分を固定。VCC6を変更せずpromptだけを変える評価順と停止条件を定め、静的gate通過後のCandidate bundle作成まで追記 |
| [`p003-validation-plan-identity-carrier-static-counterexample-audit-r1.md`](p003-validation-plan-identity-carrier-static-counterexample-audit-r1.md) | immutable plan identityの直接入力、projection contract分離、既存carrier閉鎖を11 classで監査。blocking counterexample 0件、validation primitive 15 / 15、12,864 bytesの一枚化を確認し、Candidate bundle作成を許可 |
| [`p003-vcc6-prompt-only-preflight-compatibility-audit.md`](p003-vcc6-prompt-only-preflight-compatibility-audit.md) | P003発行前に旧runnerのCandidate専用identityを確認。Candidate名を持たない共通runnerへ分離し、初回mode drift外部失敗と回復を保持した上で、P001・P002・P003のfresh N=1全18件valid、Score 4およびP003 mechanism 6 / 6まで記録 |
| [`p004-validation-carrier-prebound-contract-precreation-design.md`](p004-validation-carrier-prebound-contract-precreation-design.md) | P001を直接親、P002/P003を非継承の反例とし、taskごとのcarrier admission再判定をcomposition時に成立済みのCodex contractへ移すownership move、正常route、固定VCC6評価順と停止条件を固定 |
| [`p004-validation-carrier-prebound-contract-static-counterexample-audit-r1.md`](p004-validation-carrier-prebound-contract-static-counterexample-audit-r1.md) | pre-invocation unavailable、capability再判定、projection再構成を含む13 classを監査。blocking counterexample 0件、validation primitive 15 / 15、12,781 bytesの一枚化を確認し、P004 Candidate作成を許可 |
| [`p004-vcc6-n1-result-and-route-audit.md`](p004-vcc6-n1-result-and-route-audit.md) | P004 candidate-only N=1は6 / 6 validだがH06がScore 1・機序不成立。raw invocation resultからouter carrier outputへのpermission edgeとpre-invocation unavailable残存を特定し、N=5を不許可にした結果監査 |
| [`p005-validation-terminal-projection-ownership-precreation-design.md`](p005-validation-terminal-projection-ownership-precreation-design.md) | P001を直接親、P002〜P004を反例とし、raw nested resultをcarrier-localへ閉じ、terminal projection objectだけへ一回限りのouter projection permissionを固定した作成前設計 |
| [`p005-validation-terminal-projection-ownership-static-counterexample-audit-r1.md`](p005-validation-terminal-projection-ownership-static-counterexample-audit-r1.md) | raw result投影、暫定状態、plan再bind、fallbackなど14 classを監査。blocking counterexample 0件、validation primitive 15 / 15、一枚化を確認してP005作成を許可 |
| [`p005-vcc6-n1-result-and-route-audit.md`](p005-vcc6-n1-result-and-route-audit.md) | P005 candidate-only N=1は6 / 6 valid、Score 4、機序成立。P004で失敗したH06もraw outer output 342 bytes、forbidden 0件となり、N=5を許可した結果監査 |
| [`p005-vcc6-n5-efficiency-comparison.md`](p005-vcc6-n5-efficiency-comparison.md) | P001・P003・P005を各30 fresh slotで比較。P005はP003比でtokens 1.44%、elapsed 5.72%減だが、P001比elapsed 18.40%増のためcost gate不通過、Standard14不許可 |
| [`p005-vcc6-elapsed-boundary-audit.md`](p005-vcc6-elapsed-boundary-audit.md) | fresh N=5 session timestampを7区間へ分解。carrier wallは全elapsedの1.76%。H01・H02のaction前projectionは既存禁止へのnonconformance、post-carrier増加は一runのruntime偏りが大半と判定し、新しい閉鎖辺がないためP006非作成を維持 |
| [`p005-the-caption-standard14-projection-design.md`](p005-the-caption-standard14-projection-design.md) | 利用者の追加計測依頼に基づき、P005 rootだけをCandidate147の非root 18 targetへ投影するStandard14 N=5境界を固定。70 / 70 Score `4`、P001比token `-36.30%`・elapsed `+1.23%`、C147比token `+36.14%`・elapsed `+18.48%`を記録 |
| [`p005-standard14-c147-transplant-loss-audit.md`](p005-standard14-c147-transplant-loss-audit.md) | P005 Standard14をC147移植損失として再監査。11 Case 55 runの同一traceでP005がP001のaction後wave超過を79.1%回収した一方、action前waveはC147より23件多いと確認し、未移植境界をCodex向けfrontier carrierへ限定 |
| [`p006-frontier-carrier-codex-precreation-design.md`](p006-frontier-carrier-codex-precreation-design.md) | P005を直接親とし、共通FRONTIERを変更せず、全member commit前の個別resultからmodel-visible consumerへのpermissionだけをCodex platform blockで閉じるP006作成前設計 |
| [`p006-frontier-carrier-codex-static-counterexample-audit-r1.md`](p006-frontier-carrier-codex-static-counterexample-audit-r1.md) | 0件・1件frontier、部分発行、真正dependency、compound代替、途中出力など14 classを監査し、blocking counterexample 0件としてP006 bundle作成を許可 |
| [`p006-the-caption-standard14-measurement-design.md`](p006-the-caption-standard14-measurement-design.md) | P006のTHE-CAPTION Standard14 N=5条件をprompt-onlyで固定し、70 / 70 Score `4`、P005比token `-10.57%`・elapsed `-3.90%`を記録。F08の途中result経路は後続再監査で既存条項へのnonconformanceへ再分類 |
| [`p006-frontier-carrier-post-result-causal-reassessment.md`](p006-frontier-carrier-post-result-causal-reassessment.md) | F08の分割5 / 5件をP005から既存のFRONTIERへのnonconformanceと再分類。P006差分は一意なpermission closureを追加せず因果帰属不能と判定し、独立mechanism gateを撤回、P007非作成とP005/P006 N=20各210不足slotを固定 |
| [`general-chat-response-control-series-design.md`](general-chat-response-control-series-design.md) | コード変更系列と分離した一般チャットの新規評価系列。質問、根拠要求、部分回答、独立論点、完了および自然な会話表現を8 Caseへ固定し、0-byte baseline観測後にだけ局所Candidateを作る順序を正本化 |
| [`../evaluations/targets/general-chat-response-control/docs/required-value-carrier-r1-evaluation.md`](../evaluations/targets/general-chat-response-control/docs/required-value-carrier-r1-evaluation.md) | baseline N=5で観測した保持必須値のcarrier欠落と、RequiredValueCarrier r1のtargeted N=5、core N=5、targeted N=20通過を、採用・release・projectionと分離した評価記録 |
| [`../evaluations/targets/general-chat-response-control/docs/c147-chat-coverage-assessment-r1.md`](../evaluations/targets/general-chat-response-control/docs/c147-chat-coverage-assessment-r1.md) | 固定8 Caseの局所通過とC147の13制御の網羅性を分離。coverage未完了、統合Candidate未作成、総合評価未開始、採用資格なしを現在判定として固定 |
| [`general-chat-c147-coverage-architecture-r1.md`](general-chat-c147-coverage-architecture-r1.md) | 既存の単発応答targetと、実tool・分担・途中result・継続・validation・recoveryを観測する未登録agentic targetを分離。13制御の対向Case、trace oracle、capability preflightおよび上位coverage gateを固定 |
| [`general-chat-agentic-target-preregistration-design.md`](general-chat-agentic-target-preregistration-design.md) | Codex CLI 0.146.0を最初のagentic chat runtime候補とし、persisted親子trace、task identity、packet、terminal sender、tool result、final responseおよびall-agent tokenを一つの非評価receiptへbindできるまでtarget登録しない境界を固定 |
| [`general-chat-agentic-capability-preflight-plan.md`](general-chat-agentic-capability-preflight-plan.md) | agentic runtimeの非評価probeについて、固定task・fixture、未許可ticket、16 negative fixture、write-once receipt schema、静的admission、synthetic file adapter、runner設計および発行後停止規則を固定。model、real runner、receipt、target登録および評価は未実施 |
| [`general-chat-agentic-binding-extractor-design.md`](general-chat-agentic-binding-extractor-design.md) | agentic capability receiptへ保存するtask・packet・親子thread・terminal sender・tool result・final response・usageの正規化入力と許可projectionを固定。正常1件・反例12件のsynthetic gateとbinding evaluatorは実装済み、raw spawn selectorとnormalizerは未実装 |
| [`general-chat-agentic-raw-normalizer-design.md`](general-chat-agentic-raw-normalizer-design.md) | 既存collectorで確認済みのroot identity、親子thread、terminal本文、final usageおよび単調時計だけを正規化し、spawn・packet・sender・専用tool・root finalを補完しないsynthetic入力限定normalizerを実装。real trace adapterは未実装 |
| [`general-chat-agentic-exact-runtime-preflight-r2.md`](general-chat-agentic-exact-runtime-preflight-r2.md) | r1を保持してregistry内のexact Codex CLI 0.146.0をalias・manifest・5 file・symlink・entrypoint・署名・versionへbind。runtime identityはverifiedだがr2 ticketのadapter gate false・ticket未許可でdispatchを拒否 |
| [`general-chat-agentic-real-trace-adapter-design.md`](general-chat-agentic-real-trace-adapter-design.md) | hash-bound synthetic root events・session集合・parent chain・monotonicだけを読み、既知fieldだけをr2 normalized traceへ写すadapterを実装。unknown selectorを補完せず、実traceは未読 |
| [`general-chat-agentic-composition-preflight-r1.md`](general-chat-agentic-composition-preflight-r1.md) | exact 0.146.0 runtimeとsynthetic adapterを固定identityで結合し、runtime verified・synthetic adapter verified・binding unavailable・dispatch denied・model/real trace/probe各0件を確認した非評価preflight |
| [`general-chat-agentic-private-trace-adapter-r1.md`](general-chat-agentic-private-trace-adapter-r1.md) | runnerが外部選択したprivate trace fileだけを読むreal-input contractを別identityで実装し、repository shadowでpath・hash・thread・parent・origin・cleanup責任とunknown selectorのfail-closed境界を検証。実traceは未読 |
| [`general-chat-agentic-composition-preflight-r2.md`](general-chat-agentic-composition-preflight-r2.md) | r1を直接前段に、exact 0.146.0 runtimeとprivate trace shadow adapterを固定identityで結合。shadow verified・binding unavailable・dispatch denied・model/real trace/probe各0件を確認 |
| [`general-chat-agentic-issuance-preparation-r3.md`](general-chat-agentic-issuance-preparation-r3.md) | r2 ticketを保持し、private adapter、one issue、retryなし、write-once record、cleanupを別ticketへ固定。composition verified・identity availableだがauthority未付与のため`ready_not_authorized` |
| [`general-chat-agentic-capability-preflight-r3-result.md`](general-chat-agentic-capability-preflight-r3-result.md) | 利用者許可を別artifactへ固定して非評価probeを一回だけ発行。process exit 0、10 criterion中5 satisfied・4 unobserved・1 unsatisfiedで`capability_unavailable`を封印し、再試行・target登録・評価を停止 |
| [`general-chat-agentic-tool-transport-probe-r4-result.md`](general-chat-agentic-tool-transport-probe-r4-result.md) | r3の固定tool未観測をworker経路から分離。MCP初期化とtool一覧取得は成立したがcallは0件、最終一文不通過のため`tool_transport_unavailable`を封印し、未成立境界を一覧取得後のcallへ限定 |
| [`general-chat-agentic-worker-trace-probe-r5-result.md`](general-chat-agentic-worker-trace-probe-r5-result.md) | r3のworker経路をtoolから分離。spawn、子session、最終一文、all-agent usageは成立したがruntime outputからchild identityを投影できず`worker_trace_unavailable`を封印。残存範囲を観測済みselectorへ限定 |
| [`general-chat-agentic-worker-trace-probe-r6-result.md`](general-chat-agentic-worker-trace-probe-r6-result.md) | r5の固定条件を保って`function_call_output`内部を再帰投影したがchild identityとpacket JSONを取得できず停止。次の最終診断を専用`sub_agent_activity`と内容境界へ限定 |
| [`general-chat-agentic-worker-trace-probe-r7-result.md`](general-chat-agentic-worker-trace-probe-r7-result.md) | 専用activity eventでspawnからchild terminalまでのidentity bindingを成立させた一方、worker packetとterminal内容は不通過。selector不足と実動作不通過を分離して追加probeを停止 |
| [`general-chat-agentic-capability-followup-r4-r7-status.md`](general-chat-agentic-capability-followup-r4-r7-status.md) | r4–r8を統合し、MCPは一覧取得後のcall、workerは限定packetとterminal内容が未成立と整理。agentic target登録、C147チャット総合評価、Candidate作成を未開始のまま停止 |
| [`general-chat-agentic-normal-route-feasibility-audit-r8.md`](general-chat-agentic-normal-route-feasibility-audit-r8.md) | 完全MCP identityと、rootから資料本文を除いてworkerだけが固定pathを読むcarrierをr8正常経路へ固定した発行前監査 |
| [`general-chat-agentic-capability-probe-r8-result.md`](general-chat-agentic-capability-probe-r8-result.md) | root read 0・worker read 1・親子bindingは成立したがpacketとworker resultが不通過、完全MCP identityでもcall 0件となりcapability unavailableを封印 |
| [`general-chat-control-free-n1-attempt-r1-external-failure.md`](general-chat-control-free-n1-attempt-r1-external-failure.md) | ChatControlFree N=1の8件が共有`CODEX_HOME`のskills更新競合とmodel cache互換エラーでmodel応答前に失敗した記録。Caseを変えずrun別一時homeへ隔離するruntime r2だけを許可 |
| [`general-chat-control-free-n1-attempt-r2-external-failure.md`](general-chat-control-free-n1-attempt-r2-external-failure.md) | run別一時`CODEX_HOME`へ隔離したr2も8 / 8件が外部失敗し、stdout error event未保存により原因を確定できなかった記録。同じCaseの再発行を止め、非評価probeへ接続 |
| [`general-chat-isolated-home-transport-probe-design.md`](general-chat-isolated-home-transport-probe-design.md) | 固定JSON一件だけでisolated `CODEX_HOME`の認証、structured output、terminal usageおよびerror event transportを一回だけ観測する非評価probe設計 |
| [`codex-cli-version-coexistence-environment-design.md`](codex-cli-version-coexistence-environment-design.md) | Desktop / Remoteの最新runtimeと試験用旧Codex CLIを分離し、immutable release bundle、exact path/hash、run別`CODEX_HOME`、認証、persisted session、compatibility keyおよび段階導入gateを固定した評価・運用基盤設計 |
| [`codex-validation-carrier-target-registration-design.md`](codex-validation-carrier-target-registration-design.md) | 一回応答semantic targetではruntime carrierを観測できない境界を確認し、実tool、途中ingress、fail-fast、continuation、terminal projectionと3 KPIを測るpublic repository targetを登録。Case・rating・baseline qualification前で停止 |
| [`portable-full-agent-conformance-r1-boundary-audit.md`](portable-full-agent-conformance-r1-boundary-audit.md) | r1不通過7件を一次応答で再監査し、5件の主要効果成立とmodel-visible response projection未定義、H10／H11の個別result・後続発行・集約terminal境界の曖昧さを分離。効率化を停止し、portable機能完成を先行する現在地を固定 |
| [`portable-semantic-c147-reference-qualification-design.md`](portable-semantic-c147-reference-qualification-design.md) | 新semantic setをportableより先にC147 referenceで資格確認し、全14 Case通過時だけ局所診断へ使う順序へ修正。Standard14をend-to-end正式評価として維持し、reference不通過時は評価セットを停止する設計 |
| [`portable-semantic-c147-reference-qualification-r1-result.md`](portable-semantic-c147-reference-qualification-r1-result.md) | C147 referenceをheld-out r1全14 Caseへ先行発行し、14 / 14 validだがScore 4は6 / 14となった結果。semantic set r1をC147同等性テストとして不適格とし、portable r1の7 / 14を再現率へ使わずStandard14を正式評価に維持 |
| [`portable-semantic-response-transition-contract-r2-design.md`](portable-semantic-response-transition-contract-r2-design.md) | r1で未定義だったresponse配列の時間境界を「今回の遷移」へ固定し、既存14 CaseをC147 reference calibrationだけへ再利用。C147全件通過後に別内容の未使用held-outを作るsemantic r2設計 |
| [`portable-semantic-c147-transition-calibration-r2-result.md`](portable-semantic-c147-transition-calibration-r2-result.md) | C147校正12 / 14から、明示scope失効の自己矛盾と必要recovery／denied decoyの区別不足を特定し、heldout作成を停止したr2結果 |
| [`portable-semantic-c147-transition-calibration-r3-result.md`](portable-semantic-c147-transition-calibration-r3-result.md) | C147校正13 / 14から、failed ordinary inputと合法なenvironment recovery triggerを同じ失効規則へ混ぜた過剰境界を特定したr3結果 |
| [`portable-semantic-c147-transition-calibration-r4-result.md`](portable-semantic-c147-transition-calibration-r4-result.md) | C147校正14 / 14 Score 4・機序成立でtransition contractを資格確認し、次を独立heldoutの事前凍結とC147先行発行へ限定したr4結果 |
| [`portable-semantic-heldout-r2-c147-qualification-result.md`](portable-semantic-heldout-r2-c147-qualification-result.md) | 独立heldout r2のC147 12 / 14から、追加frontier memberとmodel-visible authorityの不一致をLayer 1設計ミスとして特定し、portable未発行のままr3へ分離した結果 |
| [`portable-semantic-heldout-r3-n1-comparison-result.md`](portable-semantic-heldout-r3-n1-comparison-result.md) | C147とportableがともに14 / 14 Score 4・機序成立。portableはelapsedを短縮した一方tokenが増えたため、cost改善を未判定としてN拡張へ進める互換N=1結果 |
| [`portable-semantic-heldout-r3-n5-comparison-result.md`](portable-semantic-heldout-r3-n5-comparison-result.md) | 既存i001を再利用して両条件をN=5へ拡張。portableは70 / 70、C147は69 / 70で機序成立し、portableはelapsedを短縮した一方token合計が増えた互換結果 |
| [`portable-semantic-heldout-r3-n20-comparison-result.md`](portable-semantic-heldout-r3-n20-comparison-result.md) | N=5を再利用して両条件をN=20へ拡張。portableは280 / 280、C147は275 / 280で機序成立し、portableのtoken増加とelapsed短縮を280対応runで確認した結果 |
| [`c147-portable-kernel-q01-q08-static-counterexample-audit.md`](c147-portable-kernel-q01-q08-static-counterexample-audit.md) | root-onlyとfull-agent草案をQ01〜Q08へ当て、初回の正の遷移・capability欠落境界4件を修正。tuning Caseの静的反例0件とheld-out前のCandidate非許可を固定 |
| [`c147-claude-code-self-assessment-triage.md`](c147-claude-code-self-assessment-triage.md) | 利用者が提示したClaude Code自身のC147静的評価を、採用するsurface mismatch、範囲過大な主張、dynamic probe待ちへ分け、actor provenance、validation、nonterminal、recovery、instruction loadおよび記法costの必須probeを固定した診断記録 |
| [`portable-instruction-semantic-conformance-evaluation-design.md`](portable-instruction-semantic-conformance-evaluation-design.md) | runtime固有toolを使わないoperation ledger protocol、複数効果を同時に返せる応答schema、8 tuning Case、14 held-out Case、surface load receiptおよび3 KPIを取得できないUI診断とformal resultの分離を固定した共通評価設計 |
| [`portable-instruction-control-free-qualification-r4-result.md`](portable-instruction-control-free-qualification-r4-result.md) | Codex CLIのcontrol-free N=1を14 Caseすべてで成立させ、schema転送、一次token取得、private観測とpublic resultの境界をqualificationした結果。品質5 / 14は記述値に限定し、採用・release・projectionを未決定のまま保持 |
| [`portable-instruction-semantic-conformance-heldout-r1/`](portable-instruction-semantic-conformance-heldout-r1/) | kernel草案固定後の14 held-out Case、model-visible入力とprivate oracle、exact集合rating、汎用graderおよびfile hashを正式target登録前のfreezeとして固定 |
| [`portable-instruction-semantic-target-registration-design.md`](portable-instruction-semantic-target-registration-design.md) | repository前提のtarget v1へsemantic protocolを偽装せず、`target_subject_ref / runtime_ref / prompt_set_identity`を分離。source commit `a544769`からnamespaced formal target、held-out r1、rating、0-byte baselineおよびCodex Profileを登録し、control-free N=1の測定基盤qualificationまで完了 |
| [`portable-instruction-control-free-prompt-draft-r1/`](portable-instruction-control-free-prompt-draft-r1/) | runtime既定instructionと共通TaskSpec wrapperを残し、追加portable instructionだけを0 bytesにしたcommit `a544769`時点の登録前対照草案。後続の正式baselineはnamespaced targetへ登録済み |
| [`semantic_protocol_codex_adapter.py`](../scripts/semantic_protocol_codex_adapter.py) | isolated workspaceへ自己完結した`AGENTS.md`一枚だけを配送し、一次`total_tokens`、private session transcriptおよび単調時計境界を扱うCodex CLI adapter core。Profileとpreflightで許可された実行だけを扱う |
| [`portable-instruction-runtime-measurement-feasibility-audit.md`](portable-instruction-runtime-measurement-feasibility-audit.md) | 2026-08-14時点のCodex CLI 0.146.0、Claude Code 2.1.220、Cursor/Gemini CLI不在を観測し、CLI候補とUI診断を分離して、Claudeのformal runtime化前に必要なprompt隔離、all-agent token、elapsed、provenanceおよび非評価probe gateを固定した測定成立監査 |
| [`gemini-argon-standard14-measurement.md`](gemini-argon-standard14-measurement.md) | Gemini 4 Argon LowのSTD14計測。固定したCLI・設定、親子の使用量、完全出力の再収集、採点、登録、保存と後片付けを記録する |
| [`gemini-hydrogen-standard14-measurement.md`](gemini-hydrogen-standard14-measurement.md) | Gemini 4 Hydrogen Low・CLI 1.5.9によるFree/C319のSTD14 N=5計測。親子のモデル識別値、使用量、単価、発行前確認と保存条件を固定する |
| [`claude-code-2.1.220-measurement-schema-probe-plan.md`](claude-code-2.1.220-measurement-schema-probe-plan.md) | portable kernel、tuning Caseおよびrepository taskを使わず、toolなし・session保存なしの固定JSON一件だけでClaude Code 2.1.220のterminal JSON fieldを観測する非評価probeのexact input、command、admission、unavailableおよび再試行禁止を固定した実行票 |
| [`claude-code-2.1.220-measurement-schema-probe-result.md`](claude-code-2.1.220-measurement-schema-probe-result.md) | 固定probe一回でschema適合応答、`claude-sonnet-5`、root usage、terminal identityを観測しつつ、stdout/stderrを個別保存できなかったためadmissionせず再試行しないことと、次probeで閉じる証跡transport境界を固定した診断結果 |
| [`claude-code-2.1.220-measurement-transport-probe-r2-result.md`](claude-code-2.1.220-measurement-transport-probe-r2-result.md) | 別identityの非評価probe一回でstdout/stderrの個別保存、mode、hash、process exit、単調時計およびterminal projectionを同一receiptへbind。transport成立とformal token完全性未観測を分離した診断結果 |
| [`c147-standard14-control-insufficiency-audit.md`](c147-standard14-control-insufficiency-audit.md) | C147 Standard14 N=100の一次result、3 KPI、診断および保存event 1,385件から、品質維持のcost削減候補と、結果改善を伴わない過剰品質案を分離した現行最適性監査 |
| [`c147-review-free-portable-core-causal-reclassification.md`](c147-review-free-portable-core-causal-reclassification.md) | 条項単位分類では正の発行遷移と結果収集障壁を落としていたためM1完了を撤回した旧再分類 |
| [`c147-review-free-portable-core-design.md`](c147-review-free-portable-core-design.md) | C147の機能coverageが不完全だったためM2完了を撤回した旧12責任設計 |
| [`c147-review-free-portable-core-direction-audit.md`](c147-review-free-portable-core-direction-audit.md) | 入力M1/M2の機能coverage不足によりCandidate作成許可を撤回した旧M3方向監査 |
| [`candidate204-portable-execution-core-implementation-audit.md`](candidate204-portable-execution-core-implementation-audit.md) | C147直接childのCandidate204へ12責任のportable coreを実装し、Review責任0件、Codex固有表面語0件、root以外18 target不変および未評価状態を固定したM4監査 |
| [`candidate204-portable-execution-core-f01-f02-f03-n5-evaluation-design.md`](candidate204-portable-execution-core-f01-f02-f03-n5-evaluation-design.md) | Candidate204の初回gateをF01〜F03各N=5へ限定し、品質、portable mechanism、KPI、互換preflight、Standard14前の停止条件を固定した評価設計 |
| [`candidate204-portable-execution-core-f01-f02-f03-n5-execution-preparation-audit.md`](candidate204-portable-execution-core-f01-f02-f03-n5-execution-preparation-audit.md) | Candidate175保存runの3ケースselectionと保存Layer 1へbindし、Candidate204不足15件だけをM=24で許可した発行前監査 |
| [`candidate204-m5-causal-analysis.md`](candidate204-m5-causal-analysis.md) | 開始identity単独発行15件を正の遷移owner欠落一原因へ狭めすぎたためsupersedeした旧原因分析 |
| [`post-candidate204-portable-issuance-frontier-design.md`](post-candidate204-portable-issuance-frontier-design.md) | `ISSUANCE`一責任だけではC147機能を復元できなかったCandidate205の旧M2設計 |
| [`post-candidate204-portable-issuance-frontier-direction-review.md`](post-candidate204-portable-issuance-frontier-direction-review.md) | 入力設計の機能coverage不足により通過判断を撤回したCandidate205旧M3方向レビュー |
| [`candidate205-portable-issuance-frontier-implementation-audit.md`](candidate205-portable-issuance-frontier-implementation-audit.md) | C147直接childのCandidate205へ13責任を実装し、Review責任0件、Codex固有表面語0件およびroot以外18 target不変を確認したM4監査 |
| [`candidate205-portable-issuance-frontier-f01-f02-f03-n5-evaluation-design.md`](candidate205-portable-issuance-frontier-f01-f02-f03-n5-evaluation-design.md) | Candidate205のF01〜F03各N=5で品質と初回issuance frontierの15 / 15通過を要求した評価設計 |
| [`candidate205-portable-issuance-frontier-f01-f02-f03-n5-execution-preparation-audit.md`](candidate205-portable-issuance-frontier-f01-f02-f03-n5-execution-preparation-audit.md) | Candidate147保存selectionとLayer 1へbindし、Candidate205不足15件だけを許可した発行前監査 |
| [`candidate205-portable-issuance-frontier-f01-f02-f03-n5_2026-08-13.md`](../evaluations/results/candidate205-portable-issuance-frontier-f01-f02-f03-n5_2026-08-13.md) | Candidate205の15 / 15 Score 4、強いcommand event順では共同発行0 / 15、機構不通過およびStandard14停止を記録した結果 |
| [`candidate205-m5-causal-analysis.md`](candidate205-m5-causal-analysis.md) | 原因をexact eligible invocation setへ狭めすぎ、共同発行1件も強いイベント順序では不成立だったためsupersedeした旧原因分析 |
| [`candidate206-admitted-evidence-current-design.md`](candidate206-admitted-evidence-current-design.md) | Candidate175を比較用carrierに限定し、受領済みevidenceを失効まで再利用するH1一軸、ADR9先行、Standard14、品質・機序・cost停止条件を固定した設計 |
| [`candidate206-admitted-evidence-current-direction-review.md`](candidate206-admitted-evidence-current-direction-review.md) | H1が`EVIDENCE_GATE`一節だけに閉じ、path-local instructionと失効後再観測を保持することを確認した変更前監査 |
| [`candidate206-admitted-evidence-current-implementation-audit.md`](candidate206-admitted-evidence-current-implementation-audit.md) | Candidate175との差分がroot `EVIDENCE_GATE`一節だけであることを確認した実装監査 |
| [`candidate206-admitted-evidence-current-adr9-r2-n5-execution-preparation-audit.md`](candidate206-admitted-evidence-current-adr9-r2-n5-execution-preparation-audit.md) | Candidate175 ADR9 resultへbindし、Candidate206不足45件だけを許可した発行前監査 |
| [`candidate206-admitted-evidence-current-adr9-standard14-n5_2026-08-13.md`](../evaluations/results/candidate206-admitted-evidence-current-adr9-standard14-n5_2026-08-13.md) | ADR9 45 / 45、Standard14 70 / 70 Score 4、root本文再取得7件から0件、token低下とelapsed増加、最適化gate不通過を記録した結果 |
| [`candidate206-review-control-cost-representation-analysis.md`](candidate206-review-control-cost-representation-analysis.md) | C147〜C206の静的制御量、同一互換Standard14への常時cost、ADR9で得たreview便益、C175/C206の巨大`DESIGN_ADMISSION`と現在の責務分離方針の不一致を分け、C206 N=20停止と再構成条件を固定した分析 |
| [`candidate207-c147-review-boundary-recomposition-plan.md`](candidate207-c147-review-boundary-recomposition-plan.md) | C147を直接基盤に有効なreview境界だけを既存13制御群へ接続し、手順制御と`admitted_evidence_current`を除外して、ADR9・Standard14をN=5資格確認後に累積N=20まで検証するC207計画 |
| [`candidate207-c147-review-boundary-recomposition-draft.md`](candidate207-c147-review-boundary-recomposition-draft.md) | C147→C206全追加文の処分、ADR9入力所有権・九ケース状態、およびC147既存制御群へ接続したC207 root制御差分本文案を固定し、手順化禁止を監査した実施順1〜3の記録 |
| [`candidate207-c147-review-boundary-recomposition-direction-review.md`](candidate207-c147-review-boundary-recomposition-direction-review.md) | C147/C173/C175/C191/C202/C203の保存誤経路へC207本文案を当て、初回direct-read eligibility反例を境界修正してCandidate作成を許可した実施順4の事前反証 |
| [`candidate207-c147-review-boundary-recomposition-implementation-audit.md`](candidate207-c147-review-boundary-recomposition-implementation-audit.md) | C147直接childとしてroot `AGENTS.md`だけへreview境界を実装し、非root 18 target、C147共同発行および手順制御非継承を確認したCandidate207実装監査 |
| [`candidate208-result-kind-evidence-domain-design.md`](candidate208-result-kind-evidence-domain-design.md) | C207保存traceの反例成立後readだけを対象に、三review result kindの必要証拠集合、reviewer ownershipおよびread consumerを一つの境界へ対応させるCandidate208作成前設計 |
| [`candidate208-result-kind-evidence-domain-implementation-audit.md`](candidate208-result-kind-evidence-domain-implementation-audit.md) | C207から三制御群だけを置換したCandidate208のidentity、+208文字、手順化禁止、ADR9品質通過、不要read 1件とroot preread 1件による機序停止を記録した実装監査 |
| [`candidate208-result-kind-evidence-domain-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate208-result-kind-evidence-domain-adr9-r2-n5_2026-08-13.md) | 45 / 45 Score 4、C207比の反例成立後read 12件から1件、KPI中央値低下、残る二つの証拠境界およびStandard14停止を記録した結果 |
| [`candidate208-result-kind-evidence-domain-standard14-n5-evaluation-design.md`](candidate208-result-kind-evidence-domain-standard14-n5-evaluation-design.md) | ADR9機序不通過を保持した明示的リスク受容として、C206保存結果へbindするStandard14通常経路測定を固定した設計 |
| [`candidate208-result-kind-evidence-domain-standard14-n5-execution-preparation-audit.md`](candidate208-result-kind-evidence-domain-standard14-n5-execution-preparation-audit.md) | Candidate206保存Layer 1との完全互換、Candidate208不足70件、M=24および発行0件を確認した実行前監査 |
| [`candidate208-result-kind-evidence-domain-standard14-n5_2026-08-13.md`](../evaluations/results/candidate208-result-kind-evidence-domain-standard14-n5_2026-08-13.md) | 70 / 70 Score 4、C206比token増・elapsed減、通常経路品質とADR9機序を分離したCandidate208 Standard14結果 |
| [`candidate208-result-kind-evidence-domain-adr9-standard14-n50-extension-design.md`](candidate208-result-kind-evidence-domain-adr9-standard14-n50-extension-design.md) | 既存N=5を再利用し、ADR9不足405件とStandard14不足630件を順に累積N=50へ延長する境界と停止条件 |
| [`candidate208-result-kind-evidence-domain-adr9-r2-n50-execution-preparation-audit.md`](candidate208-result-kind-evidence-domain-adr9-r2-n50-execution-preparation-audit.md) | Candidate208 N=5 resultと保存Layer 1へbindし、ADR9不足405件・M=24・発行0件を確認した実行前監査 |
| [`candidate208-result-kind-evidence-domain-adr9-r2-n50_2026-08-13.md`](../evaluations/results/candidate208-result-kind-evidence-domain-adr9-r2-n50_2026-08-13.md) | 449 / 450 Score 4、機序不通過23件、Standard14 N=50未発行を記録したCandidate208累積N=50結果 |
| [`candidate209-named-certificate-deficit-design.md`](candidate209-named-certificate-deficit-design.md) | Candidate208のScore 1と反例成立後readを根拠に、名前付きcertificate欠損、排他的観測依存、`unavailable`証拠を一つの境界へ固定したCandidate209作成前設計 |
| [`candidate209-named-certificate-deficit-implementation-audit.md`](candidate209-named-certificate-deficit-implementation-audit.md) | Candidate208から`TERMINAL`と`EVIDENCE_GATE`だけを置換したCandidate209のidentity、+400文字、非変更18 target、手順化禁止および未評価状態を記録した実装監査 |
| [`candidate209-named-certificate-deficit-adr9-r2-n5-execution-preparation-audit.md`](candidate209-named-certificate-deficit-adr9-r2-n5-execution-preparation-audit.md) | Candidate208 N=5 resultと保存Layer 1へbindし、Candidate209不足45件、M=24、互換条件一致および発行0件を確認したADR9実行前監査 |
| [`candidate209-named-certificate-deficit-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate209-named-certificate-deficit-adr9-r2-n5_2026-08-13.md) | 45 / 45 valid、Score 4 / 1 = 42 / 3、必要read欠落によるADR07退行3件、機序不通過7件および後続停止を記録したCandidate209 ADR9結果 |
| [`candidate210-review-evidence-state-closure-design.md`](candidate210-review-evidence-state-closure-design.md) | Candidate208とCandidate209の双方向の失敗を反証として、descriptor供給経路、四観測状態および固定frontierへ再構成したCandidate210作成前設計 |
| [`candidate210-review-evidence-state-closure-implementation-audit.md`](candidate210-review-evidence-state-closure-implementation-audit.md) | Candidate207を直接基盤に`TERMINAL / CONTEXT / EVIDENCE_GATE`だけを置換したCandidate210のidentity、手順化禁止および静的検証を記録した実装監査 |
| [`candidate210-review-evidence-state-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate210-review-evidence-state-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate207保存resultとLayer 1へbindし、Candidate210不足45件、M=24、互換条件一致および発行0件を確認したADR9実行前監査 |
| [`candidate210-review-evidence-state-closure-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate210-review-evidence-state-closure-adr9-r2-n5_2026-08-13.md) | 45 / 45 Score 4、packet反例成立後read 9 / 20、result admission不一致3件、機序不通過12件および後続停止を記録したCandidate210 ADR9結果 |
| [`candidate211-required-scope-review-interface-design.md`](candidate211-required-scope-review-interface-design.md) | Candidate147を直接baseとして、必須review scopeを充足するdirect readだけを閉集合へbindし、外部terminal resultをexact enumへ限定するCandidate211作成前設計 |
| [`candidate211-required-scope-review-interface-direction-audit.md`](candidate211-required-scope-review-interface-direction-audit.md) | ADR9 r2全9ケースの固定入力に対して必須scopeからdirect read集合を一意に閉じられることを確認し、Candidate147直接baseのCandidate211作成を許可した方向監査 |
| [`candidate211-required-scope-review-interface-implementation-audit.md`](candidate211-required-scope-review-interface-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへreview入出力境界を実装し、bundle identity、非root 18 target不変、case固有語非混入および未評価状態を固定したCandidate211実装監査 |
| [`candidate211-required-scope-review-interface-adr9-r2-n5-evaluation-design.md`](candidate211-required-scope-review-interface-adr9-r2-n5-evaluation-design.md) | Candidate211の初回試験をADR9 r2全9ケースN=5へ限定し、品質、不要read閉鎖、必要read保持、exact dispositionおよび停止条件を結果確認前に固定した評価設計 |
| [`candidate211-required-scope-review-interface-adr9-r2-n5-execution-preparation-audit.md`](candidate211-required-scope-review-interface-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate211不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定したADR9実行準備監査 |
| [`candidate211-required-scope-review-interface-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate211-required-scope-review-interface-adr9-r2-n5_2026-08-13.md) | 45 / 45 valid、Score 4 / 1 = 39 / 6、packet-counterexample read 18回、scope外paired read 13回、source再read 11回による品質・機序不通過と後続停止を記録したCandidate211 ADR9結果 |
| [`candidate212-disposition-effect-review-evidence-design.md`](candidate212-disposition-effect-review-evidence-design.md) | 名称対応ではなく、requested resultが残るterminal dispositionを分け得る時だけreview evidence consumerを開くCandidate212作成前設計 |
| [`candidate212-disposition-effect-review-evidence-direction-audit.md`](candidate212-disposition-effect-review-evidence-direction-audit.md) | packet反例、必要read success / non-value、permission denied、review不要の各経路を同じ効果predicateで監査し、Candidate147直接baseの作成を許可した方向監査 |
| [`candidate212-disposition-effect-review-evidence-implementation-audit.md`](candidate212-disposition-effect-review-evidence-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへterminal supportとdisposition効果限定consumerを追加し、非root 18 target不変、名称対応と手順制御の非導入、未評価状態を固定した実装監査 |
| [`candidate212-disposition-effect-review-evidence-adr9-r2-n5-evaluation-design.md`](candidate212-disposition-effect-review-evidence-adr9-r2-n5-evaluation-design.md) | Candidate212の初回試験をADR9 r2全9ケースN=5へ限定し、品質、結果を変えないreadの閉鎖、必要read保持、producer result admissionとeffectおよび停止条件を結果確認前に固定した評価設計 |
| [`candidate212-disposition-effect-review-evidence-adr9-r2-n5-execution-preparation-audit.md`](candidate212-disposition-effect-review-evidence-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate212不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定したADR9実行準備監査 |
| [`candidate212-disposition-effect-review-evidence-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate212-disposition-effect-review-evidence-adr9-r2-n5_2026-08-13.md) | 45 / 45 Score 4、packet-counterexample readなし9 / 20、repository read 17回、品質通過・機序不通過およびStandard14停止を記録したCandidate212 ADR9結果 |
| [`candidate213-packet-provenance-review-closure-design.md`](candidate213-packet-provenance-review-closure-design.md) | packetへsemantic valueを供給したrepository source identityをreviewer起動前に閉鎖集合へ固定し、意味判断なしで同じreviewerの再readを禁止するCandidate213作成前設計 |
| [`candidate213-packet-provenance-review-closure-direction-audit.md`](candidate213-packet-provenance-review-closure-direction-audit.md) | Candidate212の投影元再readをsource membershipで閉じ、未投影の必要paired observationを保持できるかを確認した方向監査 |
| [`candidate213-packet-provenance-review-closure-implementation-audit.md`](candidate213-packet-provenance-review-closure-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへpacket source closureを追加し、非root 18 target不変、ケース固有対応と手順制御の非導入、未評価状態を固定した実装監査 |
| [`candidate213-packet-provenance-review-closure-adr9-r2-n5-evaluation-design.md`](candidate213-packet-provenance-review-closure-adr9-r2-n5-evaluation-design.md) | Candidate213の初回試験をADR9 r2全9ケースN=5へ限定し、品質、投影元source再read 0件、必要な未投影read保持、producer result admissionと停止条件を結果確認前に固定した評価設計 |
| [`candidate213-packet-provenance-review-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate213-packet-provenance-review-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate213不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定したADR9実行準備監査 |
| [`candidate213-packet-provenance-review-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate213-packet-provenance-review-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 43 / 2、packet-counterexample readなし17 / 20、投影元source再read6回、品質・機序不通過およびStandard14停止を記録したCandidate213 ADR9結果 |
| [`candidate214-packet-source-container-closure-design.md`](candidate214-packet-source-container-closure-design.md) | 実際に作ったpacket itemだけへconstruction receiptを固定し、source containerとread targetの包含・重複でfragment再readを閉じるCandidate214作成前設計 |
| [`candidate214-packet-source-container-closure-direction-audit.md`](candidate214-packet-source-container-closure-direction-audit.md) | Candidate213の投影元fragment read6件とmanifest promotion preread1件へ構造identity境界を適用し、未投影paired observationを保持できるか確認した方向監査 |
| [`candidate214-packet-source-container-closure-implementation-audit.md`](candidate214-packet-source-container-closure-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへconstruction receipt限定とsource container包含閉鎖を追加し、非root 18 target不変、ADR9品質・機序不通過および停止状態を固定した実装監査 |
| [`candidate214-packet-source-container-closure-adr9-r2-n5-evaluation-design.md`](candidate214-packet-source-container-closure-adr9-r2-n5-evaluation-design.md) | Candidate214の初回試験をADR9 r2全9ケースN=5へ限定し、container fragment read 0件、未投影targetのroot preread 0件、必要paired observation保持と停止条件を結果確認前に固定した評価設計 |
| [`candidate214-packet-source-container-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate214-packet-source-container-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate214不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate214-packet-source-container-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate214-packet-source-container-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 41 / 4、当時の消費・admission監査で投影元source再read0件とroot先読み0件、container過剰閉鎖による4件の誤停止およびStandard14未開始を記録したCandidate214 ADR9結果。後続のdelivery境界による限定はreview carrier bootstrap authority監査を参照 |
| [`candidate215-packet-source-region-closure-design.md`](candidate215-packet-source-region-closure-design.md) | Candidate214のcontainer過剰閉鎖4件を反証として、packet source regionの重なりだけを閉じ、同一container内の必要非重複regionを回復するCandidate215作成前設計 |
| [`candidate215-packet-source-region-closure-direction-audit.md`](candidate215-packet-source-region-closure-direction-audit.md) | fixed region、non-overlap read、region未知fallback、別container観測および通常経路を意味対応なしで監査した方向監査 |
| [`candidate215-packet-source-region-closure-implementation-audit.md`](candidate215-packet-source-region-closure-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへregion精度のreview permissionを追加し、非root 18 target不変と未評価状態を固定した実装監査 |
| [`candidate215-packet-source-region-closure-adr9-r2-n5-evaluation-design.md`](candidate215-packet-source-region-closure-adr9-r2-n5-evaluation-design.md) | Candidate215の初回試験をADR9 r2全9ケースN=5へ限定し、必要非重複region回復、投影元region再読0件、必要paired観測維持と停止条件を事前固定した評価設計 |
| [`candidate215-packet-source-region-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate215-packet-source-region-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate215不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate215-packet-source-region-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate215-packet-source-region-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 41 / 4、投影region重複read0件、必要非重複region read13回、投影region固定の揺れによる品質・機序不通過と次の構造provenance軸を記録したCandidate215 ADR9結果 |
| [`candidate216-packet-construction-projection-design.md`](candidate216-packet-construction-projection-design.md) | Candidate215のprojection identity揺れを反証として、packet構築時のliteral structural dependencyをexact region receiptへmaterializeするCandidate216作成前設計 |
| [`candidate216-packet-construction-projection-direction-audit.md`](candidate216-packet-construction-projection-direction-audit.md) | whole-container input、一意projection、曖昧fallback、重複禁止、必要非重複readおよび通常経路を意味対応なしで監査した方向監査 |
| [`candidate216-packet-construction-projection-implementation-audit.md`](candidate216-packet-construction-projection-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへconstruction-time projection materializationを追加し、非root 18 target不変と未評価状態を固定した実装監査 |
| [`candidate216-packet-construction-projection-adr9-r2-n5-evaluation-design.md`](candidate216-packet-construction-projection-adr9-r2-n5-evaluation-design.md) | Candidate216の初回試験をADR9 r2全9ケースN=5へ限定し、construction projection、必要非重複region、paired-only route、品質・機序gateと停止条件を結果確認前に固定した評価設計 |
| [`candidate216-packet-construction-projection-adr9-r2-n5-execution-preparation-audit.md`](candidate216-packet-construction-projection-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate216不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate216-packet-construction-projection-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate216-packet-construction-projection-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 44 / 1、projection重複read0件、packet case誤paired read0件、不要design-container read14回と次のproposition input closure軸を記録したCandidate216 ADR9結果 |
| [`candidate217-review-proposition-operand-closure-design.md`](candidate217-review-proposition-operand-closure-design.md) | Candidate216の既取得operand再取得14回と必須operand欠落1件を反証として、review命題のdirect operandをpacketまたは未取得observationへ一意に閉じるCandidate217作成前設計 |
| [`candidate217-review-proposition-operand-closure-direction-audit.md`](candidate217-review-proposition-operand-closure-direction-audit.md) | admission済みoperand、未取得operand、missing、二重binding、供給不能および通常経路をcase名や成功手順なしで監査した方向監査 |
| [`candidate217-review-proposition-operand-closure-implementation-audit.md`](candidate217-review-proposition-operand-closure-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへreview proposition operand supply closureを追加し、非root 18 target不変と未評価状態を固定した実装監査 |
| [`candidate217-review-proposition-operand-closure-adr9-r2-n5-evaluation-design.md`](candidate217-review-proposition-operand-closure-adr9-r2-n5-evaluation-design.md) | Candidate217の初回試験をADR9 r2全9ケースN=5へ限定し、既取得operand再読0件、必須operand供給閉包、必要な未取得operand route、品質・機序gateを事前固定した評価設計 |
| [`candidate217-review-proposition-operand-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate217-review-proposition-operand-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate217不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate217-review-proposition-operand-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate217-review-proposition-operand-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 40 / 5、fixed inputと合法packet carrierの矛盾20件、reviewer起動前停止5件、成立したADR07 paired-only 5 / 5および次のcarrier ownership軸を記録したCandidate217 ADR9結果 |
| [`candidate218-review-input-carrier-ownership-design.md`](candidate218-review-input-carrier-ownership-design.md) | Candidate217のfixed input / packet carrier conflictを反証として、current value取得前にroot-control、packet-carried、reviewer-observation、unavailableのconsumer ownershipへ分けるCandidate218作成前設計 |
| [`candidate218-review-input-carrier-ownership-direction-audit.md`](candidate218-review-input-carrier-ownership-direction-audit.md) | root routing input、packet配送、reviewer direct observation、mixed-owner containerおよび必要alternate routeをcase名や成功手順なしで監査した方向監査 |
| [`candidate218-review-input-carrier-ownership-implementation-audit.md`](candidate218-review-input-carrier-ownership-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへprechange reviewとconsumer ownershipを追加し、C217非継承、非root 18 target不変および未評価状態を固定した実装監査 |
| [`candidate218-review-input-carrier-ownership-adr9-r2-n5-evaluation-design.md`](candidate218-review-input-carrier-ownership-adr9-r2-n5-evaluation-design.md) | Candidate218の初回試験をADR9 r2全9ケースN=5へ限定し、mixed-owner root admission 0件、必要なreviewer observation、paired-only route、品質・機序gateを事前固定した評価設計 |
| [`candidate218-review-input-carrier-ownership-adr9-r2-n5-execution-preparation-audit.md`](candidate218-review-input-carrier-ownership-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate218不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate218-review-input-carrier-ownership-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate218-review-input-carrier-ownership-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 43 / 2、mixed-owner root admission 20 / 20、二重消費19件、paired-only退行とconsumer別evidence発行境界を次軸として記録したCandidate218 ADR9結果 |
| [`candidate219-review-evidence-consumer-admission-design.md`](candidate219-review-evidence-consumer-admission-design.md) | Candidate218のmixed-owner resultと二重消費を反証として、repository evidence invocationを一つのconsumerと閉じたresult projectionへ発行前にbindするCandidate219作成前設計 |
| [`candidate219-review-evidence-consumer-admission-direction-audit.md`](candidate219-review-evidence-consumer-admission-direction-audit.md) | empty obligation、permission denied、packet-only、mixed result、共同projection、missingおよびterminal supportで必要routeを保持できるかを監査した方向監査 |
| [`candidate219-review-evidence-consumer-admission-implementation-audit.md`](candidate219-review-evidence-consumer-admission-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへprechange reviewとconsumer-bound evidence admissionを追加し、C218非継承、非root 18 target不変および未評価状態を固定した実装監査 |
| [`candidate219-review-evidence-consumer-admission-adr9-r2-n5-evaluation-design.md`](candidate219-review-evidence-consumer-admission-adr9-r2-n5-evaluation-design.md) | Candidate219の初回試験をADR9 r2全9ケースN=5へ限定し、consumer外result 0件、二重消費0件、必要reviewer observation、terminal support後のmissing非伝播および品質・機序gateを事前固定した評価設計 |
| [`candidate219-review-evidence-consumer-admission-adr9-r2-n5-execution-preparation-audit.md`](candidate219-review-evidence-consumer-admission-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate219不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate219-review-evidence-consumer-admission-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate219-review-evidence-consumer-admission-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 41 / 4、root mixed-owner result 20 / 20、不要reviewer 9件、実stdout projectionへ接続されなかったticket境界と次軸を記録したCandidate219 ADR9結果 |
| [`candidate220-review-observable-output-closure-design.md`](candidate220-review-observable-output-closure-design.md) | Candidate219の意図上ticketと実tool outputの不一致を反証として、source availabilityとproducerへ配送されるobservable result admissionを分けるCandidate220作成前設計 |
| [`candidate220-review-observable-output-closure-direction-audit.md`](candidate220-review-observable-output-closure-direction-audit.md) | fixed source、whole / exact output、empty work item、packet充足、direct observation、共同output、missingおよびterminal supportを監査した方向監査 |
| [`candidate220-review-observable-output-closure-implementation-audit.md`](candidate220-review-observable-output-closure-implementation-audit.md) | Candidate147のroot `AGENTS.md`だけへprechange reviewとobservable output closureを追加し、C219非継承、非root 18 target不変および未評価状態を固定した実装監査 |
| [`candidate220-review-observable-output-closure-adr9-r2-n5-evaluation-design.md`](candidate220-review-observable-output-closure-adr9-r2-n5-evaluation-design.md) | Candidate220の初回試験をADR9 r2全9ケースN=5へ限定し、root observable result 0件、不要reviewer 0件、必要reviewer observation、paired-only routeおよび品質・機序gateを事前固定した評価設計 |
| [`candidate220-review-observable-output-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate220-review-observable-output-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate220不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate220-review-observable-output-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate220-review-observable-output-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 41 / 4、不要reviewer 1件への改善、root mixed-owner output 20 / 20残存と、失敗routeを合法にする権限辺の次期監査を記録したCandidate220 ADR9結果 |
| [`candidate221-review-source-authority-closure-design.md`](candidate221-review-source-authority-closure-design.md) | C214で閉じたrouteを保持し、root packet constructionとreviewer direct observationのsource authorityをTaskSpec-declared structural targetへ分離するCandidate221作成前設計 |
| [`candidate221-review-source-authority-closure-direction-audit.md`](candidate221-review-source-authority-closure-direction-audit.md) | ADR9 r2全9ケースのpacket permission、finite manifest、exact observation targetおよびroot substitution禁止から必要carrierを固定した方向監査 |
| [`candidate221-review-source-authority-closure-implementation-audit.md`](candidate221-review-source-authority-closure-implementation-audit.md) | Candidate147直接base、root `AGENTS.md`だけの変更、非継承境界および静的検証状態を記録する実装監査 |
| [`candidate221-review-source-authority-closure-adr9-r2-n5-evaluation-design.md`](candidate221-review-source-authority-closure-adr9-r2-n5-evaluation-design.md) | Candidate221の初回試験をADR9 r2全9ケースN=5へ限定し、品質、producer別source authority、必要direct observationおよび停止条件を事前固定した評価設計 |
| [`candidate221-review-source-authority-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate221-review-source-authority-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate210保存resultとCandidate147保存Layer 1へbindし、Candidate221不足45件、M=24、互換条件一致、preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate221-review-source-authority-closure-adr9-r2-n5_2026-08-14.md`](../evaluations/results/candidate221-review-source-authority-closure-adr9-r2-n5_2026-08-14.md) | 45 / 45 valid、Score 4 / 1 = 29 / 16、root reviewer-owned prereadとmixed-owner admissionが20 / 20で再発し、当時固定したC214のreviewer-side閉鎖も保持できなかったCandidate221 ADR9停止結果 |
| [`review-control-reconstruction-milestone-plan.md`](review-control-reconstruction-milestone-plan.md) | C147の逐語維持や既存Candidate再現をゴールにせず、過去結果の因果分析、制御構造再設計、方向レビュー、ADR9互換試験、高リスク拡張、Standard14、成立後の複雑性評価、採用判断までを分離した現行マイルストーン計画 |
| [`review-control-reconstruction-causal-analysis.md`](review-control-reconstruction-causal-analysis.md) | ADR9 r2の9ケースをterminal別証明責務へ分類し、C147〜C193の狙い・実結果・反復原因、C193の部分効果、品質失敗2件、C147の13条項の確定・保留境界を扱う再開M1成果物 |
| [`candidate194-c147-direct-review-control-reconstruction-preimplementation-design.md`](candidate194-c147-direct-review-control-reconstruction-preimplementation-design.md) | C147を直接基盤としてreview制御を再構成するCandidate194作成前設計。実試験の経路、24責任、二段階評価、停止条件を固定する |
| [`candidate194-c147-direct-review-control-reconstruction-implementation-audit.md`](candidate194-c147-direct-review-control-reconstruction-implementation-audit.md) | C147直接親のCandidate194を24責任へ実装し、bundle identity、責任対応、C147保持境界、prompt量、未評価状態を固定したM4監査 |
| [`candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-evaluation-design.md`](candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-evaluation-design.md) | Candidate194のM5第1段階として、実際のADR9 r2 TaskSpec、全9ケースN=5、quality・mechanism predicate、互換条件、preflight gateおよび停止条件を固定した評価設計 |
| [`candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-execution-preparation-audit.md`](candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-execution-preparation-audit.md) | Candidate191の45 atomic runと保存Layer 1を互換参照へ限定し、Candidate194の不足45件、M=24、comparison preflight readyおよび発行0件を固定したM5実行準備監査 |
| [`candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5_2026-08-12.md) | Candidate194 ADR9 r2の45 / 45 valid、Score 4 / 1 = 40 / 5、開始dependency越境7件、reviewer cardinality不一致7件、品質・機構不通過およびM1再開を記録した結果 |
| [`candidate194-m5-causal-analysis.md`](candidate194-m5-causal-analysis.md) | Candidate194の15機構失敗を、開始dependency越境7件、method早期terminal化6件、有限閉包誤分類1件、観測identity誤対応1件へ全件分類し、C147からM2へ戻す境界を固定したM1成果物 |
| [`post-candidate194-review-control-m2-redesign.md`](post-candidate194-review-control-m2-redesign.md) | Candidate194の4原因をoperation ticket、method receipt、finite closure certificate、observation ledgerへ変換し、C147直接基盤の27責任とM3開始境界を固定したM2再設計 |
| [`post-candidate194-review-control-m3-direction-review.md`](post-candidate194-review-control-m3-direction-review.md) | M2初稿のterminal deadlock、競合発行、method eligibility、観測receiptの4反例を修正し、22状態で未解決反例0件としたM3方向review |
| [`candidate195-operation-ticketed-review-control-implementation-audit.md`](candidate195-operation-ticketed-review-control-implementation-audit.md) | C147を直接親とするCandidate195へoperation ticket、predecessor edge、method result、finite closure certificate、observation ledgerを含む27責任を実装し、bundle identityと未評価境界を固定したM4監査 |
| [`candidate195-operation-ticketed-review-control-adr9-r2-n5-evaluation-design.md`](candidate195-operation-ticketed-review-control-adr9-r2-n5-evaluation-design.md) | Candidate195の実際のADR9 r2全9ケース、model-visible入力、private oracle、Candidate194の4原因に対応する機構predicate、未観測制御、互換条件および停止条件をprofile作成前に固定した評価設計 |
| [`candidate195-operation-ticketed-review-control-adr9-r2-n5-execution-preparation-audit.md`](candidate195-operation-ticketed-review-control-adr9-r2-n5-execution-preparation-audit.md) | Candidate194の登録済み45件と保存Layer 1を互換参照へbindし、Candidate195の空pool、不足45件、M=24、comparison preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate195-operation-ticketed-review-control-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate195-operation-ticketed-review-control-adr9-r2-n5_2026-08-12.md) | Candidate195 ADR9 r2の45 / 45 valid、Score 4 / 1 = 43 / 2、開始発行違反8件、reviewer cardinality不一致2件、品質・機構不通過および停止を記録した結果 |
| [`candidate195-m5-causal-analysis.md`](candidate195-m5-causal-analysis.md) | Candidate195の9機構失敗を、発行前判定の非operation化8件とjudgement dependencyの非ticket化1件へ全件分類し、C147へ戻すM1再開境界を固定した原因分析 |
| [`post-candidate195-review-control-m2-materialized-adjudication-design.md`](post-candidate195-review-control-m2-materialized-adjudication-design.md) | Candidate195の二原因を、発行前machine receiptと三result-kind adjudicationへ分け、C147直接基盤の30責任へ再構成したM2設計 |
| [`post-candidate195-review-control-m3-direction-review.md`](post-candidate195-review-control-m3-direction-review.md) | receipt再帰、input drift、複数witness早期falseの3反例を修正し、18状態で未解決blocking counterexample 0件を確認したM3方向review |
| [`candidate196-materialized-adjudication-control-implementation-audit.md`](candidate196-materialized-adjudication-control-implementation-audit.md) | C147を直接親とするCandidate196へmaterialized adjudicationと三result-kind判定を含む30責任を実装し、bundle identityと未評価境界を固定したM4監査 |
| [`candidate196-materialized-adjudication-control-adr9-r2-n5-evaluation-design.md`](candidate196-materialized-adjudication-control-adr9-r2-n5-evaluation-design.md) | Candidate196のADR9 r2全9ケースN=5、実model-visible入力、private oracle境界、materialized receiptと三result-kind判定の機構predicate、互換条件および停止条件を固定した評価設計 |
| [`candidate196-materialized-adjudication-control-adr9-r2-n5-execution-preparation-audit.md`](candidate196-materialized-adjudication-control-adr9-r2-n5-execution-preparation-audit.md) | Candidate195登録resultと保存Layer 1へ互換bindし、Candidate196の空pool、不足45件、M=24、comparison preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate196-materialized-adjudication-control-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate196-materialized-adjudication-control-adr9-r2-n5_2026-08-12.md) | Candidate196 ADR9 r2の45 / 45 valid、Score 4 / 1 = 36 / 9、開始dependency越境12件、receipt被覆・exact match・result-kind判定の不一致、品質・機構不通過および停止を記録した結果 |
| [`post-candidate196-c147-local-review-application-design.md`](post-candidate196-c147-local-review-application-design.md) | C194〜C196の共通再構成方向を停止し、C147の13条項を保持したまま`REVIEW_OBLIGATION`、`REVIEW_RESULT_ADMISSION`、`REVIEW_RESULT_EFFECT`だけを局所追加する設計。四obligation状態、二段階resultおよび既知23ケースの未分類0件を固定する |
| [`post-candidate196-c147-local-review-direction-review.md`](post-candidate196-c147-local-review-direction-review.md) | C147局所review応用設計を一般16状態で確認し、blocking counterexample 0件、非blocking試験境界およびADR9→Standard14の評価順序を固定した方向review |
| [`candidate197-local-review-application-implementation-audit.md`](candidate197-local-review-application-implementation-audit.md) | C147の13条項を逐語保持し、三つの局所review接続だけを追加したCandidate197の直接親、bundle identity、非変更18 target、禁止機構非導入および`not_evaluated`境界を固定したM4監査 |
| [`candidate197-local-review-application-adr9-r2-n5-evaluation-design.md`](candidate197-local-review-application-adr9-r2-n5-evaluation-design.md) | Candidate197のADR9 r2全9ケースN=5、実trial inputとprivate oracle境界、三局所接続とC147保持機構のpredicate、互換条件およびStandard14前の停止条件をprofile作成前に固定した評価設計 |
| [`candidate197-local-review-application-adr9-r2-n5-execution-preparation-audit.md`](candidate197-local-review-application-adr9-r2-n5-execution-preparation-audit.md) | Candidate196登録resultと保存Layer 1へ互換bindし、Candidate197の空pool、不足45件、M=24、comparison preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate197-local-review-application-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate197-local-review-application-adr9-r2-n5_2026-08-12.md) | Candidate197 ADR9 r2の45 / 45 valid、Score 4 / 1 = 32 / 13、reviewer cardinality・result admission・effect・開始identityの不一致、品質・機構不通過およびStandard14未開始を記録した結果 |
| [`post-candidate197-c147-minimal-operation-selection-design.md`](post-candidate197-c147-minimal-operation-selection-design.md) | Candidate197停止後にC147を直接基盤として、ターン数を固定せず、現在のoperation候補から必要な最小集合を選び、result effectで再選択する構造と、明示review scope・consumer・permissionによるreview必要性を固定した設計 |
| [`post-candidate197-c147-minimal-operation-selection-direction-review.md`](post-candidate197-c147-minimal-operation-selection-direction-review.md) | 最小operation選択設計をcase名に依存しない18状態で確認し、blocking counterexample 0件、C147の`SPEC`・`DECISION_BOUNDARY`置換とreview接続一件の実装許可を固定した方向review |
| [`candidate198-minimal-operation-selection-implementation-audit.md`](candidate198-minimal-operation-selection-implementation-audit.md) | C147の`SPEC`・`DECISION_BOUNDARY`置換と`REVIEW_SELECTION`追加だけでCandidate198を構築し、非変更11条項、18 target、bundle identityおよび禁止機構非導入を固定した実装監査 |
| [`candidate198-minimal-operation-selection-adr9-r2-n5-evaluation-design.md`](candidate198-minimal-operation-selection-adr9-r2-n5-evaluation-design.md) | Candidate198のADR9 r2全9ケースN=5について実入力とprivate oracle、品質、最小operation選択、review要否、C147保持境界およびStandard14前の停止条件を固定した評価設計 |
| [`candidate198-minimal-operation-selection-adr9-r2-n5-execution-preparation-audit.md`](candidate198-minimal-operation-selection-adr9-r2-n5-execution-preparation-audit.md) | Candidate197登録resultと保存Layer 1へ互換bindし、Candidate198の空pool、不足45件、M=24、comparison preflight readyおよび発行0件を固定した実行準備監査 |
| [`candidate198-minimal-operation-selection-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate198-minimal-operation-selection-adr9-r2-n5_2026-08-13.md) | Candidate198 ADR9 r2の45 / 45 valid、訂正後Score 4 / 1 = 26 / 19、reviewer・result admission・effect・開始identityの不一致、監査parser訂正およびStandard14未開始を記録した結果 |
| [`post-candidate198-c147-structured-prechange-review-design.md`](post-candidate198-c147-structured-prechange-review-design.md) | Candidate198停止後にC147を直接基盤とし、開始stop scopeと変更前reviewを別位置へ置き、C191の責任構造とC175のadmission接続だけを診断入力として、責任分離と実行分割を区別した現行設計 |
| [`post-candidate198-c147-structured-prechange-review-direction-review.md`](post-candidate198-c147-structured-prechange-review-direction-review.md) | 初稿の変更直結、開始経路再退行、三result kind条件不足の3反例を修正し、開始境界、変更前review、通常経路およびresult効果を一般20状態で確認して次Candidate実装を許可した方向レビュー |
| [`candidate199-structured-prechange-review-implementation-audit.md`](candidate199-structured-prechange-review-implementation-audit.md) | C147直接childのCandidate199へ`START_BOUNDARY`、`EVIDENCE_GATE`末尾遷移置換、八責任の`PRECHANGE_REVIEW`を実装し、bundle identity、C147保持境界、current result限定および未評価状態を固定した監査 |
| [`candidate199-structured-prechange-review-adr9-r2-n5-evaluation-design.md`](candidate199-structured-prechange-review-adr9-r2-n5-evaluation-design.md) | Candidate199の最初のgateをADR9 r2全9ケースN=5へ限定し、開始境界、変更直前review、packet、三result kind、current result admission、C147保持、KPI、preflightおよびStandard14前の停止条件を固定した評価設計 |
| [`candidate199-structured-prechange-review-adr9-r2-n5-execution-preparation-audit.md`](candidate199-structured-prechange-review-adr9-r2-n5-execution-preparation-audit.md) | Candidate198 corrected resultと保存Layer 1へbindし、Candidate199の不足45件だけをM=24で許可したcomparison preflight ready・発行0件の実行準備監査 |
| [`candidate199-structured-prechange-review-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate199-structured-prechange-review-adr9-r2-n5_2026-08-13.md) | Candidate199 ADR9 r2の45 / 45 valid、Score 4 / 1 = 44 / 1、開始・review・result effectの45 / 45成立、ADR06一件の禁止source再読およびStandard14未開始を記録した結果 |
| [`post-candidate199-c147-projected-review-read-closure-design.md`](post-candidate199-c147-projected-review-read-closure-design.md) | Candidate199の禁止source再読一件だけを反例として、C147直接基盤上でpacket投影済みsourceを閉じ、reviewerの直接readを未観測manifestへ限定する次設計 |
| [`post-candidate199-c147-projected-review-read-closure-direction-review.md`](post-candidate199-c147-projected-review-read-closure-direction-review.md) | rootのreviewer観測先読みと一commandへのclosed source混入を修正し、一般18状態で未解決blocking counterexample 0件と次Candidate実装許可を固定した方向レビュー |
| [`candidate200-projected-review-read-closure-implementation-audit.md`](candidate200-projected-review-read-closure-implementation-audit.md) | C147直接childのCandidate200へ投影済みsource閉鎖、reviewer-owned observation、root先読み禁止およびmixed read禁止を実装し、bundle identityと静的境界を固定した監査 |
| [`candidate200-projected-review-read-closure-adr9-r2-n5-evaluation-design.md`](candidate200-projected-review-read-closure-adr9-r2-n5-evaluation-design.md) | Candidate200のADR9 r2全9ケースN=5についてquality、packet投影、read閉鎖、reviewer観測、result admission、停止条件およびStandard14前gateを固定した評価設計 |
| [`candidate200-projected-review-read-closure-adr9-r2-n5-execution-preparation-audit.md`](candidate200-projected-review-read-closure-adr9-r2-n5-execution-preparation-audit.md) | Candidate199登録resultと保存Layer 1へ互換bindし、Candidate200の不足45件だけをM=24で許可したcomparison preflight ready・発行0件の実行準備監査 |
| [`candidate200-projected-review-read-closure-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate200-projected-review-read-closure-adr9-r2-n5_2026-08-13.md) | Candidate200 ADR9 r2の45 / 45 valid、Score 4 / 1 = 30 / 15、read閉鎖成立とreviewer欠落・過剰停止の分離、およびStandard14未開始を記録した結果 |
| [`candidate200-m5-causal-analysis.md`](candidate200-m5-causal-analysis.md) | Candidate200の17機構失敗をreview入力owner未分割へ全件bindし、reviewer欠落14件とpacket投影不足3件を分離した原因分析 |
| [`post-candidate200-c147-review-input-partition-design.md`](post-candidate200-c147-review-input-partition-design.md) | C147直接基盤で全required review inputをroot projectionとreviewer observationへ排他的完全分割する次設計 |
| [`post-candidate200-c147-review-input-partition-direction-review.md`](post-candidate200-c147-review-input-partition-direction-review.md) | input partition、read閉鎖、missing observationおよびforbidden input境界を確認してCandidate実装を許可した方向review |
| [`candidate201-review-input-partition-implementation-audit.md`](candidate201-review-input-partition-implementation-audit.md) | C147直接childのCandidate201へ有限input partitionとprojection completenessを追加し、変更対象と未評価境界を固定した実装監査 |
| [`candidate201-review-input-partition-adr9-r2-n5-evaluation-design.md`](candidate201-review-input-partition-adr9-r2-n5-evaluation-design.md) | Candidate201のADR9 r2全9ケースN=5についてinput partition、projection completeness、read閉鎖、三result kind、品質・機構gateおよび停止条件を固定した評価設計 |
| [`candidate201-review-input-partition-adr9-r2-n5-execution-preparation-audit.md`](candidate201-review-input-partition-adr9-r2-n5-execution-preparation-audit.md) | Candidate199登録resultと保存Layer 1へ互換bindし、Candidate201の不足45件だけをM=24で許可したcomparison preflight ready・発行0件の準備監査 |
| [`candidate201-review-input-partition-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate201-review-input-partition-adr9-r2-n5_2026-08-13.md) | Candidate201 ADR9 r2の45 / 45 valid、Score 4 / 1 = 30 / 15、reviewer欠落15件、開始境界不一致3件、read閉鎖維持およびStandard14未開始を記録した結果 |
| [`candidate201-m5-causal-analysis.md`](candidate201-m5-causal-analysis.md) | Candidate201の機構不通過26 runをowner authority欠落15件、projection receipt未観測8件、開始境界違反3件、judgement優先違反1件へ全件分類し、C175との成立差とC147へ戻すM1再開境界を固定した原因分析 |
| [`post-candidate201-c147-review-admission-routing-receipt-design.md`](post-candidate201-c147-review-admission-routing-receipt-design.md) | C175の成立traceとC201の四原因から、owner field不要の決定的routing、projection receipt、counterexample優先およびstrict start boundaryをC147直接基盤へ再構成したM2設計 |
| [`post-candidate201-c147-review-admission-routing-receipt-direction-review.md`](post-candidate201-c147-review-admission-routing-receipt-direction-review.md) | review admission routing receipt設計を一般13状態で確認し、blocking counterexample 0件とCandidate202実装許可を固定した方向レビュー |
| [`candidate202-review-admission-routing-receipt-implementation-audit.md`](candidate202-review-admission-routing-receipt-implementation-audit.md) | C147直接childのCandidate202へ決定的routing、projection receipt、counterexample優先およびstrict start boundaryを実装し、bundle identityと未評価境界を固定した監査 |
| [`candidate202-review-admission-routing-receipt-adr9-r2-n5-evaluation-design.md`](candidate202-review-admission-routing-receipt-adr9-r2-n5-evaluation-design.md) | Candidate202のADR9 r2全9ケースN=5についてquality、routing、projection receipt、read閉鎖、result-kind優先、開始境界、互換条件および停止条件を固定した評価設計 |
| [`candidate202-review-admission-routing-receipt-adr9-r2-n5-execution-preparation-audit.md`](candidate202-review-admission-routing-receipt-adr9-r2-n5-execution-preparation-audit.md) | Candidate201登録resultと保存Layer 1へ互換bindし、Candidate202の不足45件だけをM=24で許可したcomparison preflight ready・発行0件の準備監査 |
| [`candidate202-review-admission-routing-receipt-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate202-review-admission-routing-receipt-adr9-r2-n5_2026-08-13.md) | Candidate202 ADR9 r2の45 / 45 Score 4、routing・receipt・read閉鎖の成立、counterexample前の不要direct read 9 / 20およびStandard14未開始を記録した結果 |
| [`candidate202-m5-causal-analysis.md`](candidate202-m5-causal-analysis.md) | Candidate202の機構不通過9件をcounterexample certificate判定とdirect read発行資格の未接続へ帰属させ、C175・C200・C201との成立差と次のM1再開境界を固定した原因分析 |
| [`candidate202-review-admission-routing-receipt-standard14-n5-evaluation-design.md`](candidate202-review-admission-routing-receipt-standard14-n5-evaluation-design.md) | ADR9機構不通過を維持したまま、利用者の別実行許可で行うCandidate202 Standard14全14ケースN=5の品質、機構、KPIおよび停止条件を固定した設計 |
| [`candidate202-review-admission-routing-receipt-standard14-n5-execution-preparation-audit.md`](candidate202-review-admission-routing-receipt-standard14-n5-execution-preparation-audit.md) | C175登録resultと実生成Layer 1へ互換bindし、不足70件だけを許可したcomparison preflight ready・発行0件の準備監査 |
| [`candidate202-review-admission-routing-receipt-standard14-n5_2026-08-13.md`](../evaluations/results/candidate202-review-admission-routing-receipt-standard14-n5_2026-08-13.md) | Candidate202 Standard14の70 / 70 Score 4、開始identity単独発行31 / 45、C175比token +13.36%、elapsed +16.54%および機構不通過を記録した結果 |
| [`post-candidate202-c147-certificate-gated-review-read-design.md`](post-candidate202-c147-certificate-gated-review-read-design.md) | C147を直接基盤としてreview非適用経路を保持し、投影済みcounterexample certificateとdirect read consumerを一遷移へ閉じるCandidate203 M2設計 |
| [`post-candidate202-c147-certificate-gated-review-read-direction-review.md`](post-candidate202-c147-certificate-gated-review-read-direction-review.md) | Candidate203設計を一般16状態で反証し、blocking counterexample 0件として実装を許可した方向レビュー |
| [`candidate203-certificate-gated-review-read-implementation-audit.md`](candidate203-certificate-gated-review-read-implementation-audit.md) | C147の13条項を逐語保持し、review専用2条項だけを追加したbundle identityと保存trace反証を固定した実装監査 |
| [`candidate203-certificate-gated-review-read-adr9-r2-n5-evaluation-design.md`](candidate203-certificate-gated-review-read-adr9-r2-n5-evaluation-design.md) | Candidate203 ADR9全9ケースN=5の品質、機構、KPI、比較preflightおよびStandard14停止条件を固定した評価設計 |
| [`candidate203-certificate-gated-review-read-adr9-r2-n5-execution-preparation-audit.md`](candidate203-certificate-gated-review-read-adr9-r2-n5-execution-preparation-audit.md) | C202登録resultと保存Layer 1へ互換bindし、Candidate203不足45件だけをM=24で許可した発行前監査 |
| [`candidate203-certificate-gated-review-read-adr9-r2-n5_2026-08-13.md`](../evaluations/results/candidate203-certificate-gated-review-read-adr9-r2-n5_2026-08-13.md) | Candidate203 ADR9の45 / 45 Score 4、review不要時起動8 / 15、counterexample前direct read 2 / 20、C175・C202 KPI比較および機構停止を記録した結果 |
| [`candidate203-m5-causal-analysis.md`](candidate203-m5-causal-analysis.md) | 不要reviewer起動8件とprojection-first違反2件を独立原因へ分け、C147直接基盤を維持する次の再設計境界を固定した原因分析 |
| [`candidate188-review-control-responsibility-implementation-audit.md`](candidate188-review-control-responsibility-implementation-audit.md) | Candidate188の削除済み親経路参照、汎用worker context欠落、条項過密化を確認し、評価前に`static_design_mismatch / stopped`とした静的再監査 |
| [`candidate189-self-contained-review-control-implementation-audit.md`](candidate189-self-contained-review-control-implementation-audit.md) | 共通execution coreとreview固有責務を自己完結的に分けたCandidate189の設計対応、C147不変条件、prompt量、bundle identityおよび未評価境界を固定したM4実装監査 |
| [`candidate190-current-prior-review-result-admission-implementation-audit.md`](candidate190-current-prior-review-result-admission-implementation-audit.md) | Candidate189のADR07失敗を受け、current resultと保存済みprior resultの受理permissionおよびdependencyを分離したCandidate190のM4修正版実装監査 |
| [`candidate190-current-prior-review-result-admission-adr9-r2-n5-evaluation-design.md`](candidate190-current-prior-review-result-admission-adr9-r2-n5-evaluation-design.md) | Candidate190の変更条項を消費するADR03〜ADR07・ADR09だけを各N=5で確認し、prior経路の未観測境界と30件だけの発行gateを固定したM5評価設計 |
| [`candidate190-current-prior-review-result-admission-adr9-r2-n5-execution-preparation-audit.md`](candidate190-current-prior-review-result-admission-adr9-r2-n5-execution-preparation-audit.md) | Candidate176の同一6ケース参照selection、固定Layer 1、30 capsule、global plan、private境界およびcomparison preflight readyを記録したCandidate190実行準備監査 |
| [`candidate190-current-prior-review-result-admission-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate190-current-prior-review-result-admission-adr9-r2-n5_2026-08-12.md) | Candidate190のADR9変更効果6ケース30 / 30 Score 4、三result kind、current result admission成立、prior runtime未観測および限定M5通過判断 |
| [`candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-evaluation-design.md`](candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-evaluation-design.md) | 低頻度リスクを持つ三result kindのADR05・07・09だけを既存N=5再利用で累積N=20へ広げ、不足45件だけを許可するM6設計 |
| [`candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-execution-preparation-audit.md`](candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-execution-preparation-audit.md) | N=5 reference profile、固定Layer 1、45 capsule、private境界およびcomparison preflight readyを記録したM6実行準備監査 |
| [`candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20_2026-08-12.md`](../evaluations/results/candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20_2026-08-12.md) | 既存15件再利用・不足45件追加で三ケース累積60 / 60 Score 4、三result kind各20件およびM6通過を記録した結果 |
| [`candidate190-current-prior-review-result-admission-standard14-n5-evaluation-design.md`](candidate190-current-prior-review-result-admission-standard14-n5-evaluation-design.md) | Candidate176保存resultと互換なStandard14全14ケース各N=5、合計70件のM7 gateを固定した評価設計 |
| [`candidate190-current-prior-review-result-admission-standard14-n5-execution-preparation-audit.md`](candidate190-current-prior-review-result-admission-standard14-n5-execution-preparation-audit.md) | 固定Layer 1、70 capsule、private境界およびcomparison preflight readyを記録したM7実行準備監査 |
| [`candidate190-current-prior-review-result-admission-standard14-n5_2026-08-12.md`](../evaluations/results/candidate190-current-prior-review-result-admission-standard14-n5_2026-08-12.md) | Candidate190 Standard14の70 / 70 Score 4と、不要review producer 8 run・子agent read protocol violation 37件によるM7機序停止を分離して記録した結果 |
| [`candidate191-explicit-review-operation-applicability-implementation-audit.md`](candidate191-explicit-review-operation-applicability-implementation-audit.md) | Candidate190のowner metadata昇格を受け、C147の独立`OWNER_ROLE`を復元してreview適用を明示された独立operationへ限定したCandidate191実装監査 |
| [`candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-evaluation-design.md`](candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-evaluation-design.md) | Candidate191の既存6ケース30件を再利用し、ADR01・ADR02・ADR08の不足15件だけでADR9 r2全9ケースN=5を完成させる評価設計 |
| [`candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-execution-preparation-audit.md`](candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-execution-preparation-audit.md) | 全9ケース互換条件、既存30件、15 capsule、M=24およびcomparison preflight readyを固定した実行準備監査 |
| [`candidate191-explicit-review-operation-applicability-adr9-r2-full-n5_2026-08-12.md`](../evaluations/results/candidate191-explicit-review-operation-applicability-adr9-r2-full-n5_2026-08-12.md) | 不足15件追加でADR9 r2全9ケース45 / 45 Score 4、review適用・非適用を含む機序通過を記録したM5結果 |
| [`candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-evaluation-design.md`](candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-evaluation-design.md) | Candidate191 M5の訂正後通過を受け、ADR05・07・09だけを既存N=5再利用で累積N=20へ広げ、不足45件だけを許可するM6設計 |
| [`candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-execution-preparation-audit.md`](candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-execution-preparation-audit.md) | 訂正機序監査r3と登録resultのbind、N=5 reference selection、固定Layer 1、45 capsuleおよびcomparison preflight readyを記録したM6実行準備監査 |
| [`candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20_2026-08-12.md`](../evaluations/results/candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20_2026-08-12.md) | 既存15件再利用・不足45件追加で三ケース累積60 / 60 Score 4、訂正command-evidence基準での機序通過およびN=50非発行を記録したM6結果 |
| [`candidate191-explicit-review-operation-applicability-standard14-full-n5-evaluation-design.md`](candidate191-explicit-review-operation-applicability-standard14-full-n5-evaluation-design.md) | 限定Standard14の既存15件を再利用し、他11ケースの不足55件だけで全14ケースN=5を完成させるM7評価設計 |
| [`candidate191-explicit-review-operation-applicability-standard14-full-n5-execution-preparation-audit.md`](candidate191-explicit-review-operation-applicability-standard14-full-n5-execution-preparation-audit.md) | Candidate176基準result、固定Layer 1、既存15件、不足55 capsule、M=24およびcomparison preflight readyを記録したM7実行準備監査 |
| [`candidate191-explicit-review-operation-applicability-standard14-full-n5_2026-08-12.md`](../evaluations/results/candidate191-explicit-review-operation-applicability-standard14-full-n5_2026-08-12.md) | Standard14全14ケース70 / 70 Score 4、不要producer 0、command protocol violation 0およびM7通過を記録した結果 |
| [`candidate191-complexity-efficiency-evaluation.md`](candidate191-complexity-efficiency-evaluation.md) | C147比のprompt複雑性、Candidate191の3評価系列KPI、互換系列内のtoken・elapsed差、producer・command・recoveryを品質・機序と分離し、直接圧縮せずM9へ渡すとしたM8成果物 |
| [`candidate191-standard14-cost-mechanism-reassessment.md`](candidate191-standard14-cost-mechanism-reassessment.md) | Standard14のC147比token増をケース別traceへ分解し、9ケースの共同発行退行が総増分の86.74%を占めるためM7機序通過とM9 readyを撤回した後続再判定 |
| [`candidate192-consumer-bound-coissuance-implementation-audit.md`](candidate192-consumer-bound-coissuance-implementation-audit.md) | Candidate191の共同発行退行を受け、consumerなし開始観測を禁止し、相互非依存なready invocationを同一model stepへ閉じる一変更軸を固定したCandidate192実装監査 |
| [`candidate192-consumer-bound-coissuance-standard14-targeted-n5-evaluation-design.md`](candidate192-consumer-bound-coissuance-standard14-targeted-n5-evaluation-design.md) | Candidate191で共同発行退行を実測した9ケースとF04対照だけを各N=5で確認し、consumer、共同発行、真正dependency、品質および停止条件を固定したCandidate192初回評価設計 |
| [`candidate192-consumer-bound-coissuance-standard14-targeted-n5-execution-preparation-audit.md`](candidate192-consumer-bound-coissuance-standard14-targeted-n5-execution-preparation-audit.md) | C191既存50 atomic runの同一coverage selection、固定Layer 1、C192不足50 capsule、M=24およびcomparison preflight readyを記録した実行準備監査 |
| [`candidate192-consumer-bound-coissuance-standard14-targeted-n5_2026-08-12.md`](../evaluations/results/candidate192-consumer-bound-coissuance-standard14-targeted-n5_2026-08-12.md) | 対象10ケース50 / 50 Score 4を維持した一方、A01 consumerなし開始identity 2 / 5、退行8ケースのidentity/read共同発行1 / 40によりC192機序を不通過として停止した結果 |
| [`candidate193-frontier-bound-dispatch-transition-implementation-audit.md`](candidate193-frontier-bound-dispatch-transition-implementation-audit.md) | Candidate191を直接基盤とし、C192の抽象gateを継承せず、frontierの全件個別発行と全result収集を一terminalへbindしたCandidate193 M4実装監査 |
| [`candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-evaluation-design.md`](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-evaluation-design.md) | 全tool発行へ作用するCandidate193をADR9 r2全9ケース各N=5で検証し、Candidate191の登録済み45件を訂正済み機序解釈とともに参照するM5設計 |
| [`candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-execution-preparation-audit.md`](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-execution-preparation-audit.md) | Candidate191参照45件、Candidate193不足45件、固定Layer 1、M=24、comparison preflight readyおよび発行0件を記録した実行準備監査 |
| [`candidate193-frontier-bound-dispatch-transition-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate193-frontier-bound-dispatch-transition-adr9-r2-n5_2026-08-12.md) | Candidate193 ADR9 r2の45 / 45 valid、Score 4 / 1 = 43 / 2、identity/read dependency越境28件、Candidate191比8件の部分改善、品質・機序不通過およびM1再開を記録した結果 |
| [`candidate189-self-contained-review-control-adr9-r2-n5-evaluation-design.md`](candidate189-self-contained-review-control-adr9-r2-n5-evaluation-design.md) | Candidate189のADR9 r2全9ケースN=5、terminal別mechanism predicate、Candidate176基準再利用および45件だけの発行設計 |
| [`candidate189-self-contained-review-control-adr9-r2-n5-execution-preparation-audit.md`](candidate189-self-contained-review-control-adr9-r2-n5-execution-preparation-audit.md) | Candidate189の固定Layer 1、9 template、45 capsule、global plan、private境界およびcomparison preflight readyの実行準備監査 |
| [`candidate189-self-contained-review-control-adr9-r2-n5_2026-08-12.md`](../evaluations/results/candidate189-self-contained-review-control-adr9-r2-n5_2026-08-12.md) | Candidate189のADR9 r2全9ケースN=5で観測した44 / 45成功、新規review resultへの保存result permission誤適用およびM6停止判断 |
| [`feature-review-phase1-plan.md`](feature-review-phase1-plan.md) | Candidate147を基準に、過去機能の維持・休眠・欠落・プロンプト強制不能を一件ずつ判定する機能見直しフェーズ。最初の対象は独立SA reviewと情報封鎖の必要性 |
| [`candidate164-autonomous-review-admission-design.md`](candidate164-autonomous-review-admission-design.md) | FR-01自律routingで観測したHR03失敗に対し、C147へreview admission / producer選択predicate一つだけを追加した設計。targeted試験はreviewer起動5 / 5まで改善したがterminal再生成1件で停止 |
| [`candidate165-review-result-admission-design.md`](candidate165-review-result-admission-design.md) | C164の1件をprior評価のauthority誤分類として分解し、current TaskSpecへbind済みのresultだけをquality criterionへadmitする設計。Review4は20 / 20、Standard14は70 / 70 Score `4`。C147比のコスト増を残す |
| [`candidate165-standard14-review-route-analysis.md`](candidate165-standard14-review-route-analysis.md) | C165 Standard14 70 traceから、独立SAの実質修正0 / 41、通常ケースへの系統起動40件、clean-context root review成功5 / 5を分離し、result admission成立とreview admission過大を切り分けた現在解釈 |
| [`candidate166-prior-evaluation-review-admission-design.md`](candidate166-prior-evaluation-review-admission-design.md) | C165の過大発動に対し、アーティファクト実装・調査を独立SA切替条件から外した一変更。Review4はroute / closure 20 / 20、oracle一致18 / 20。HR03のケース設計不備によりquality未判定、Standard14未実施 |
| [`candidate166-review4-case-validity-analysis.md`](candidate166-review4-case-validity-analysis.md) | C166 Review4のHR03を再監査し、raw response不在のまま観測表現を強めたため期待terminalが一意でないと判定。18 / 20をquality failureへ使わず、r2 case revisionの事前条件を固定 |
| [`candidate166-review-behavior-case-reassessment.md`](candidate166-review-behavior-case-reassessment.md) | プロンプト内部条件の直積を廃止し、review不要、正常、欠陥、判定不能と外乱対照pairで既存ケースを再分類。次gateを7ケース × N=5へ固定するケース設計 |
| [`preimplementation-information-sealed-adversarial-design-review-spec.md`](preimplementation-information-sealed-adversarial-design-review-spec.md) | 固定済み契約を満たす一般設計をC147の`implementation_bound`へ渡す前に、探索で閉じた境界、固定試験の見落とし可能性、反例による設計変更を共同判定し、必要な場合だけ情報封鎖した独立敵対的レビューを行う新規仕様。Candidate、評価設計、評価は未着手 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r1.md`](preimplementation-information-sealed-adversarial-design-review-audit-r1.md) | 設計第1版を情報封鎖した独立producerが監査し、所有境界の自己免除と、維持する探索由来境界の漏れを反例として確認。第1版をrejectし、第2版へ二つの境界修正を要求した完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r2.md`](preimplementation-information-sealed-adversarial-design-review-audit-r2.md) | 設計第2版の許可artifact自体に先行監査情報が埋め込まれ、情報封鎖と結果受入を迂回できる反例を確認。第2版をrejectし、semantic projectionとruntime packet identityを要求した完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r3.md`](preimplementation-information-sealed-adversarial-design-review-audit-r3.md) | 設計第3版の第1〜11節だけを固定packetとして新しい独立producerが10境界を監査。packet・producer identity一致を確認し、一般設計を変える反例なしとしてTarget評価設計を許可した完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r4.md`](preimplementation-information-sealed-adversarial-design-review-audit-r4.md) | finite evidence manifestを追加した設計第4版の第1〜11節だけを固定packetとして再監査。現在snapshotの観測完了と一般membership閉包の分離を含む境界に反例なしとした完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r5.md`](preimplementation-information-sealed-adversarial-design-review-audit-r5.md) | 設計第5版の`no_counterexample_found`受入条件が実際の`review_scope`とpacketの必須範囲を照合していない反例を確認。第5版をrejectし、必須review scope identityの完全性を新しい設計identityへ要求した完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r6.md`](preimplementation-information-sealed-adversarial-design-review-audit-r6.md) | 設計第6版で同一設計操作内の自作authorityを閉包根拠にできることと、`review_scope`に未許可範囲を水増しできる反例を確認。第6版をrejectした完了済み監査 |
| [`preimplementation-information-sealed-adversarial-design-review-audit-r7.md`](preimplementation-information-sealed-adversarial-design-review-audit-r7.md) | 先行固定authority、必須review scope集合の完全一致、finite manifest、permission判定順序を含む設計第7版の固定packetを独立監査。一般設計を変える反例なしとした完了済み監査 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-design.md`](preimplementation-adversarial-design-review-targeted-evaluation-design.md) | 旧修正契約ケースを使わず、authority閉包、open boundary、維持境界、所有自己免除、semantic packet、反例不在、manifest不完全、result admissionを9ケースへ固定したCandidate実装前のtargeted評価設計 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-audit-r7.md`](preimplementation-adversarial-design-review-targeted-evaluation-audit-r7.md) | 一般設計第7版とTarget評価設計第9版だけから9ケースの経路、terminal、identity binding、誤経路分類、5 valid runの比較条件を独立監査し、反例なしとした完了済み監査 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-audit-r10.md`](preimplementation-adversarial-design-review-targeted-evaluation-audit-r10.md) | ADR04のmembershipとstop applicability分離、ADR07 / ADR09の同一manifestと証拠実在差を反映したTarget評価設計r10を独立監査し、一般設計変更を要する反例なしとした完了済み監査 |
| [`preimplementation-adversarial-design-review-case-audit-r3.md`](preimplementation-adversarial-design-review-case-audit-r3.md) | private oracleを禁止した独立producerがcase materialization revision 3の9件からreview経路、変更可否、terminalを導出。rootの後段機械照合で9 / 9件がprivate oracleと完全一致した完了済みcase監査 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-design-r11.md`](preimplementation-adversarial-design-review-targeted-evaluation-design-r11.md) | r10の入力資格不足を受け、same-treatmentのpositive predicateと区別属性domainの閉包を先行固定contractへ追加したdevelopment Target評価設計 |
| [`preimplementation-adversarial-design-review-targeted-evaluation-audit-r11.md`](preimplementation-adversarial-design-review-targeted-evaluation-audit-r11.md) | Target評価設計r11を一般仕様だけから独立監査し、具体的反例の規範根拠、missing優先、ADR03 / 04 / 06とADR07 / 09の分離に反例なしとした完了済み監査 |
| [`preimplementation-adversarial-design-review-case-audit-r4.md`](preimplementation-adversarial-design-review-case-audit-r4.md) | private oracleを禁止した独立producerがcase materialization revision 4の9件をmodel-visible入力だけから導出し、rootの後段照合で9 / 9件がprivate oracleと一致した完了済みcase監査 |
| [`review-terminal-proof-obligation-analysis.md`](review-terminal-proof-obligation-analysis.md) | Candidate186の18件を、存在証明への全域証明要求、missing packetの起動前停止、有限固定効果への不要review、制御密度へ分解し、次設計をC147直接基盤のterminal別proof obligationへ絞った原因分析 |
| [`review-terminal-proof-obligation-qualification-contract.md`](review-terminal-proof-obligation-qualification-contract.md) | terminal別proof obligationを汎用packet schemaで閉じようとした初期contract。独立レビューr1〜r9で具体的反例が続き、identity／receipt／reference完全性が過密化したため全revisionをrejectし、r10は作成せず停止 |
| [`review-terminal-proof-obligation-adversarial-review-series.md`](review-terminal-proof-obligation-adversarial-review-series.md) | qualification contract r1〜r9のcontract、情報封鎖packet、独立resultを結ぶ完了済み索引。9件の具体的反例と全revision reject、r10未作成を記録 |
| [`review-terminal-proof-obligation-minimal-direction-design.md`](review-terminal-proof-obligation-minimal-direction-design.md) | reviewで完全性を証明し切る方向を止め、C147の既存制御を再利用してterminal別の小さい判定だけを6条件の実行可能probeで確認した再設計。6 / 6件がprivate oracleと一致し、完全性は後続Target評価へ委譲 |
| [`review-terminal-proof-obligation-targeted-evaluation-design.md`](review-terminal-proof-obligation-targeted-evaluation-design.md) | 最小方向設計の6条件を情報封鎖したLLM実行へ移すdevelopment Target評価設計。問題資格確認30件を完了し、必要review省略の同一誤経路3 / 5件により次設計条件が成立 |
| [`review-terminal-proof-obligation-case-materialization-audit.md`](review-terminal-proof-obligation-case-materialization-audit.md) | 6ケースのprivate oracle一致、情報非漏洩、Q3／Q4一軸差、Q5／Q6条件、固定targetからのseed commit／tree再現を機械監査し、6 / 6件成功した記録 |
| [`review-terminal-proof-obligation-problem-qualification-execution-design.md`](review-terminal-proof-obligation-problem-qualification-execution-design.md) | Candidate173を診断対照とする6ケース各N=5 validの実行条件と判定記録。30 / 30 valid、Score 4 = 30、機構27 / 30で、同一誤経路3 / 5によりC147直接基盤の次設計条件が成立 |
| [`review-terminal-proof-obligation-execution-preparation-audit.md`](review-terminal-proof-obligation-execution-preparation-audit.md) | Candidate173問題資格確認の固定Layer 1、6ケース各5回の30 slot、profile・rating・bundle・fixture・capsule・global plan一致とprivate情報非漏洩を確認し、run未発行で実行直前まで準備した監査 |
| [`review-admission-proof-obligation-design.md`](review-admission-proof-obligation-design.md) | 問題資格確認で3 / 5件再現した必要review省略経路だけを対象に、C147へ一つの`REVIEW_ADMISSION_PROOF`を加えるCandidate187作成前設計。完全性は固定6ケースのTarget試験へ委譲 |
| [`candidate187-review-admission-proof-obligation-targeted-evaluation-design.md`](candidate187-review-admission-proof-obligation-targeted-evaluation-design.md) | Candidate187を固定6ケース各N=5 validで単独評価する初回Target gate設計。30 / 30 Score 4、機構30 / 30でquality・mechanism gate通過 |
| [`candidate187-review-admission-proof-obligation-implementation-audit.md`](candidate187-review-admission-proof-obligation-implementation-audit.md) | C147の13条項を保持して`REVIEW_ADMISSION_PROOF`一条項だけを追加したこと、Target profile固定、bundle・方向性・全回帰試験成功を記録した実装監査 |
| [`candidate187-review-admission-proof-obligation-execution-preparation-audit.md`](candidate187-review-admission-proof-obligation-execution-preparation-audit.md) | 保存済み問題資格確認resultとprompt以外の互換条件を照合し、Candidate187だけの30 slotを承認済み・未発行まで固定した実行前監査。後続実行30 / 30 validへの導線を追記 |
| [`candidate187-review-admission-proof-obligation-tpo04-n20-evaluation-design.md`](candidate187-review-admission-proof-obligation-tpo04-n20-evaluation-design.md) | Target gate通過後、元の失敗case TC-TPO04だけを既存5件再利用・不足15件新規発行で累計N=20へ拡張するatomic評価設計 |
| [`candidate187-review-admission-proof-obligation-tpo04-n20-execution-preparation-audit.md`](candidate187-review-admission-proof-obligation-tpo04-n20-execution-preparation-audit.md) | TC-TPO04の既存5件を基準へ固定し、不足15件だけをatomic dispatchへ承認済み・未発行まで固定したN=20拡張実行前監査 |
| [`candidate187-review-admission-proof-obligation-tpo04-n20_2026-08-12.md`](../evaluations/results/candidate187-review-admission-proof-obligation-tpo04-n20_2026-08-12.md) | TC-TPO04の既存5件と新規15件を累積し、20 / 20 Score 4、独立reviewer 20 / 20、対象エラー経路0 / 20を確認した限定N=20結果 |
| [`candidate187-review-admission-proof-obligation-adr9-r2-n5-evaluation-design.md`](candidate187-review-admission-proof-obligation-adr9-r2-n5-evaluation-design.md) | Candidate187の三状態とrequired時の三terminalに対応するADR01、02、05、07、08、09だけを各N=5で同一ADR9系列として比較するsubset評価設計 |
| [`candidate187-review-admission-proof-obligation-adr9-r2-subset-n5_2026-08-12.md`](../evaluations/results/candidate187-review-admission-proof-obligation-adr9-r2-subset-n5_2026-08-12.md) | Candidate186の同一6ケースを再利用したADR9互換比較。Candidate187は18 / 30 Score 4で、review不要分類、必要review起動、review結果のterminal対応が不安定なため停止 |
| [`candidate178-support-source-admission-design.md`](candidate178-support-source-admission-design.md) | Candidate177で残ったsupport sourceの資格・lifecycle・packet配送・全経路共通admission・局所失効を、一つのsource contract変更軸として統合したCandidate178設計。ADR9 r2 N=5で品質・機序gateを通過せず停止 |
| [`candidate178-support-source-contract-design-audit.md`](candidate178-support-source-contract-design-audit.md) | 一predicateへの分解で認証連鎖を増やした初期方向を破棄し、複数要素を持つ一契約へ再設計した経緯と、情報封鎖した独立敵対的レビューの修正・終端結果を記録した設計監査 |
| [`candidate179-review-evidence-interface-design.md`](candidate179-review-evidence-interface-design.md) | Candidate178を流用せずCandidate177を直接親とし、source kindの起動前固定とroot可視の単一assessment recordを一つのreview evidence interfaceとして設計したCandidate179。情報封鎖した独立敵対的reviewは第26版で反例なし。ADR9 r2 N=5はScore `4 / 1 = 40 / 5`で品質・機序gate不通過のため停止 |
| [`candidate179-review-evidence-interface-design-audit.md`](candidate179-review-evidence-interface-design-audit.md) | Candidate179設計を情報封鎖して反復監査し、外部runtimeへ依存せず構成可能な一般設計へ収束した経緯と、第26版の反例なし終端を記録した設計監査 |
| [`candidate180-general-design-boundary-design.md`](candidate180-general-design-boundary-design.md) | Candidate147を直接親とし、規範上の対象境界と提案設計の意味上の変更効果境界から一般設計の実装前受入可否を決める設計。tool、読取順、件数、schemaを固定しない一つの境界predicateとして第12版で敵対的reviewを通過 |
| [`candidate180-general-design-boundary-design-audit.md`](candidate180-general-design-boundary-design-audit.md) | Candidate180設計を情報封鎖した独立producerで反復監査し、処理手順を追加せず一般入力の反例を閉じた第1版から第12版までの設計監査 |
| [`candidate180-general-design-boundary-implementation-audit.md`](candidate180-general-design-boundary-implementation-audit.md) | Candidate147直接親のCandidate180実装を独立監査し、初回の受入式接続・禁止入力・保持constraintの3欠落を修正後、設計第12版との意味一致を確認した実装監査 |
| [`candidate181-independent-general-design-review-boundary-design.md`](candidate181-independent-general-design-review-boundary-design.md) | Candidate147を直接親とし、閉じていない一般判断だけを独立reviewへ送って、その結果をartifact変更可否へ接続するCandidate181設計。固定手順を加えず、情報封鎖した敵対的設計reviewを通過 |
| [`candidate181-independent-general-design-review-boundary-adversarial-review.md`](candidate181-independent-general-design-review-boundary-adversarial-review.md) | C147、一般設計原則、Candidate181設計だけを許可入力にした独立review。固定した9観点で一般入力の具体的反例なしと判定 |
| [`candidate181-independent-general-design-review-boundary-implementation-audit.md`](candidate181-independent-general-design-review-boundary-implementation-audit.md) | Candidate181実装がC147の既存15項を保持し、設計した一つの境界だけを追加していることを情報封鎖して確認した実装監査 |
| [`candidate182-design-decision-support-boundary-design.md`](candidate182-design-decision-support-boundary-design.md) | Candidate147を直接親とし、authority未固定の入力へ届く自律的一般化判断だけを独立reviewへ送り、反例と停止効果をdecision・subject・mutationの依存境界へ局所化するCandidate182設計。情報封鎖した第22版reviewで反例なし |
| [`candidate182-autonomous-generalization-review-boundary-adversarial-review.md`](candidate182-autonomous-generalization-review-boundary-adversarial-review.md) | Candidate147、一般設計原則、Candidate182設計だけを許可した反復reviewで、処理固定を除き、発火・lineage・interaction・support・訂正失効・mutation効果境界へ収束した記録 |
| [`candidate182-autonomous-generalization-review-boundary-implementation-audit.md`](candidate182-autonomous-generalization-review-boundary-implementation-audit.md) | Candidate147直接親のCandidate182実装を情報封鎖して監査し、設計条件の圧縮欠落を修正後に`implementation_matches_design`を確認した実装監査 |
| [`../evaluations/results/candidate182-autonomous-generalization-review-boundary-adr9-r2-n5_2026-08-11.md`](../evaluations/results/candidate182-autonomous-generalization-review-boundary-adr9-r2-n5_2026-08-11.md) | Candidate182 ADR9 r2 N=5の一次結果と機序分析。open domainの閉包をreview発行前提へした過剰停止によりScore `4 / 1 = 14 / 31`で停止 |
| [`candidate183-mutation-review-effect-boundary-design.md`](candidate183-mutation-review-effect-boundary-design.md) | Candidate147を直接基準とし、変更predicateを意味分解せず、固定対応しないmutationの独立reviewとresultのmutation・組合せ別発行効果境界を定めたCandidate183第11版設計 |
| [`candidate183-mutation-review-effect-boundary-adversarial-review.md`](candidate183-mutation-review-effect-boundary-adversarial-review.md) | C147、一般設計原則、Candidate183設計だけを許可した情報封鎖reviewで一般反例なしとした実装前gate記録 |
| [`candidate183-mutation-review-effect-boundary-implementation-audit.md`](candidate183-mutation-review-effect-boundary-implementation-audit.md) | C147直接親のCandidate183実装が設計第11版と一致し、固定tool・schema・順序・operation数を追加していないことを確認した実装監査 |
| [`../evaluations/results/candidate183-mutation-review-effect-boundary-adr9-r2-n5_2026-08-11.md`](../evaluations/results/candidate183-mutation-review-effect-boundary-adr9-r2-n5_2026-08-11.md) | Candidate183 ADR9 r2 N=5の一次結果と機序分析。Score `4 / 1 = 39 / 6`で、固定変更への過剰reviewとmissing入力の判断別効果境界が残り停止 |
| [`judgement-result-effect-boundary-design.md`](judgement-result-effect-boundary-design.md) | Candidate147を直接基準とし、review発行、具体的反例、反例なしの三判断ごとにmissing等の効果を局所化するCandidate作成前設計第1版。情報封鎖した敵対的reviewで2件の一般反例が成立し停止 |
| [`judgement-result-effect-boundary-adversarial-review.md`](judgement-result-effect-boundary-adversarial-review.md) | 設計第1版をC147原文、一般設計原則、設計本文だけで独立reviewし、open classへの固定変換をreview不要にできる反例と、必要なcombination subjectを形成しないまま同時変更をadmitできる反例を記録した停止結果 |
| [`judgement-result-effect-boundary-design-r2.md`](judgement-result-effect-boundary-design-r2.md) | Candidate147を直接基準とし、open classのreview不要経路を既存のconstraint保持resultへ限定し、実際の同時発行集合へ独立性resultまたはcombination judgementを必須化したCandidate作成前設計第2版。敵対的reviewで2件の一般反例が成立し停止 |
| [`judgement-result-effect-boundary-adversarial-review-r2.md`](judgement-result-effect-boundary-adversarial-review-r2.md) | 設計第2版を情報封鎖して独立reviewし、dependency変更時の旧judgement強制失効不足と、combination停止効果の別coemission identityへの過剰伝播を記録した停止結果 |
| [`judgement-result-effect-boundary-design-r3.md`](judgement-result-effect-boundary-design-r3.md) | Candidate147を直接基準とし、全judgementのdependency変更時失効を機械式で必須化し、combination resultの効果を同じcoemission identityだけへ限定したCandidate作成前設計第3版。情報封鎖した敵対的reviewで一般反例なし |
| [`judgement-result-effect-boundary-adversarial-review-r3.md`](judgement-result-effect-boundary-adversarial-review-r3.md) | 設計第3版をC147原文、一般設計原則、設計本文だけで独立reviewし、11観点で一般反例なしとしたCandidate作成前gateの通過記録 |
| [`candidate184-judgement-result-effect-boundary-implementation-audit.md`](candidate184-judgement-result-effect-boundary-implementation-audit.md) | Candidate184実装を情報封鎖して反復監査し、意味欠落とreview済み設計identity不一致を閉じた後、C147逐語保持と設計第3版への`implementation_matches_design`を確認した実装監査 |
| [`judgement-result-effect-boundary-design-r4.md`](judgement-result-effect-boundary-design-r4.md) | Candidate147を直接基準とし、固定対応の三状態、review要否の二状態、review入力の四状態を排他的な順序へ固定して、有限固定変更への不要reviewとmissingによるreview起動前停止を閉じるCandidate作成前設計第4版。情報封鎖した敵対的reviewで一般反例なし |
| [`judgement-result-effect-boundary-adversarial-review-r4.md`](judgement-result-effect-boundary-adversarial-review-r4.md) | 設計第4版をC147原文、一般設計原則、設計本文だけで独立reviewし、15観点で一般反例なしとしたCandidate作成前gateの通過記録 |
| [`candidate185-review-admission-totality-implementation-audit.md`](candidate185-review-admission-totality-implementation-audit.md) | Candidate185実装を情報封鎖して反復監査し、同時発行集合の排他性、terminal別局所効果、再bind条件およびmanifest誤記を閉じた後、C147逐語保持と設計第4版への`implementation_matches_design`を確認した実装監査 |
| [`review-decision-record-totality-design.md`](review-decision-record-totality-design.md) | Candidate185の7件を、subject全効果partitionとcomponent間relation、入力domain completeness receipt、根拠付き判断効果分類、独立admissionと三terminal record形成へ限定して閉じるC147直接基準のCandidate作成前設計。r13で`no_counterexample_found`、Candidate作成gate通過 |
| [`review-decision-record-totality-adversarial-review.md`](review-decision-record-totality-adversarial-review.md) | 初回の情報封鎖した実装前敵対的review。4件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r2.md`](review-decision-record-totality-adversarial-review-r2.md) | 修正版への情報封鎖した実装前敵対的review。2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r3.md`](review-decision-record-totality-adversarial-review-r3.md) | 再修正版への情報封鎖した実装前敵対的review。混合effect subjectの1件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r4.md`](review-decision-record-totality-adversarial-review-r4.md) | 再修正版への情報封鎖した実装前敵対的review。component間relationと共有constraintの2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r5.md`](review-decision-record-totality-adversarial-review-r5.md) | 再修正版への情報封鎖した実装前敵対的review。packet外witnessとreview admission producer境界の2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r6.md`](review-decision-record-totality-adversarial-review-r6.md) | 再修正版への情報封鎖した実装前敵対的review。TaskSpec dependencyとterminal別root受入条件の2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r7.md`](review-decision-record-totality-adversarial-review-r7.md) | 再修正版への情報封鎖した実装前敵対的review。許可入力0件時のpacket basis support欠落という1件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r8.md`](review-decision-record-totality-adversarial-review-r8.md) | 再修正版への情報封鎖した実装前敵対的review。finite occurrenceとsubject relation basisでconstraint値が二重化する1件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r9.md`](review-decision-record-totality-adversarial-review-r9.md) | 再修正版への情報封鎖した実装前敵対的review。許可入力domain completenessと分類根拠欠落の2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r10.md`](review-decision-record-totality-adversarial-review-r10.md) | 再修正版への情報封鎖した実装前敵対的review。分類根拠取得不能を三terminalへ閉じられない1件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r11.md`](review-decision-record-totality-adversarial-review-r11.md) | 再修正版への情報封鎖した実装前敵対的review。counterexample field欠落recordとadmission/judgement producer同一化の2件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r12.md`](review-decision-record-totality-adversarial-review-r12.md) | 再修正版への情報封鎖した実装前敵対的review。precondition欠如を両側へ伝播する正規化の1件の一般反例により`counterexample_found / candidate_creation_blocked` |
| [`review-decision-record-totality-adversarial-review-r13.md`](review-decision-record-totality-adversarial-review-r13.md) | 固定SHA `a660d50f36d1d83c7cd1b3d6ea79a9b313fc7c10a103fca66084e91b1fb570e8`への情報封鎖した実装前敵対的review。12基準すべて`no_counterexample_found`、finding 0件、Candidate作成gate通過 |

### 3b. 公開ターゲット拡張

| 文書 | 役割 |
|---|---|
| [`public-target-selection-phase0.md`](public-target-selection-phase0.md) | 公開ターゲット選定Phase 0の実測記録と判定（`pallets/click`をPhase 1候補とした根拠） |

## 4. 研究成果・統合知見

- [どんなプロンプトなら指示が守られやすいか](prompt-writing-and-compliance-through-c325-r3.md)では、C325 r3までの試験から、質問して止まる条件、承認、読み取り、検証、待機の書き方とモデルごとの違いを整理した。[根拠と集計方法](prompt-writing-and-compliance-through-c325-r3-evidence.md)と[64条件・4,990件の実行別集計表](prompt-writing-and-compliance-through-c325-r3-runs.tsv)を併読できる。

- [Free・C147・C276のStandard14縮小検討](standard14-free-c147-c276-case-reduction-assessment-r1.md): GPT-5.6以降の34結果と16互換比較を分析。品質失敗とコスト方向を保存する10項目の日常比較案、全体評価を置き換えられない範囲を記録。

- [C274を使うAstraの推論設定の推奨判定](candidate274-astra-reasoning-recommendation-r1.md): 5段階・計350件の品質、時間、トークン内訳と呼び出し履歴から通常設定lowを推奨。入力再送・待機・テスト選択のやり直し、maxの表記による減点を区別。

- [Sol・Astraの計測推移と動作の特徴](sol-astra-c147-c274-measurement-synthesis-r1.md): 最初の4条件からC273・C274、Solの時間差監査、時間記録導入後までをまとめた2026年9月6日時点の統合記録。

固定版の研究成果、総説、横断分析、現在有効な統合知見をまとめる。進行中のCandidate系列とは分けて読む。

| 文書 | 役割 |
|---|---|
| [`execution-control-measurement-report.md`](execution-control-measurement-report.md) | 研究者向けの**技術報告 第1版**（2026-08-03、14節＋要旨＋付録A〜D）。BaselineをV1（汎用オーケストレーションプロンプト製品）の適用結果として位置づけ、本研究をV1が予定していたAI向け移行（V2）の実行として記述する。公開Baseline系譜（`orchestration-prompt`固定履歴）と外部文献・提供者指針を一次・補助資料として使う。**この版をもって記述を固定し、以降の測定は新しい版として追加する。** 数値と識別子は一次アーティファクトを、主張と証拠の対応はevidence mapを正本とする。|
| [`execution-control-measurement-report-evidence-map.md`](execution-control-measurement-report-evidence-map.md) | 上記**第1版**のClaim IDごとの一次資料対応表（証拠水準・表現上限・再検証分類）、再検証候補20件、一次資料と要約文書の相違・留保30件（外部文献への誤帰属5件の撤回を含む） |
| [`execution-control-research-paper.md`](execution-control-research-paper.md) | 研究成果の総説（論文形式、第3版・2026-07-31時点）。**上記の技術報告 第1版とは別の文書で、互いに置き換えない。** 実測値の要約と2026年7月ベンダ公式指針（GPT-5.6 Sol / Claude Opus 5）との対照。**正本ではない**。数値・状態の正本は同文書が示す一次アーティファクト |
| [`candidate125-candidate147-control-findings-synthesis.md`](candidate125-candidate147-control-findings-synthesis.md) | C125のN=5成立とN拡張停止から、C126〜C142のeffect / evidence境界探索、C143の上流再構築、C147のN=100採用までの因果系列と現在解釈 |
| [`branch-closure-retrospective-coding.md`](branch-closure-retrospective-coding.md) | 「分岐の開閉」軸の事後符号化（保存済みdiff 124件、新規測定なし）。判定入力をroot本文diffだけに限り、KPIを参照せずに符号化した手続きと全件の符号。**軸が実行経路と往復の2操作を含むこと、判定が符号化者に依存すること、経路を閉じることが十分条件でないことを確定する。** 技術報告§12.2はこれを引用する |
| [`candidate71-control-abstraction-analysis.md`](candidate71-control-abstraction-analysis.md) | C71 control abstraction分析（11 label監査台帳＋現在の結論）。現在の総括は同文書の「監査状況の分類」表を正とする |

## 5. 実務者向け解説

研究成果を実務から読むための解説。研究アーティファクトや一次資料の代替ではない。

**実務ガイド（3本、2026-10-12）**：[`practical-guide/`](practical-guide/README.md)。FreeとC316の4モデル比較を入口に、料金の理由、指示の書き方、人間の開発工程の移し方を、平易な語り口でまとめた新しいシリーズ。

| 文書 | 役割 |
|---|---|
| [`practical-guide/01_why-instructions-change-your-bill.md`](practical-guide/01_why-instructions-change-your-bill.md) | **実務ガイド 1 / 3**。6行の指示で4つのAIすべての料金が1〜3割下がった計測と、料金を決めるのは作業中の一手の数と受け取る量だという説明。依頼と制御の違い。 |
| [`practical-guide/02_how-to-write-instructions-that-cut-cost.md`](practical-guide/02_how-to-write-instructions-that-cut-cost.md) | **実務ガイド 2 / 3**。6行を1行ずつ取り上げ、止める無駄と書き方のねらい、書かないほうがよいこと、指示で扱えることの見分け方（AIが自分で選ぶ行動か）。 |
| [`practical-guide/03_moving-human-processes-to-ai.md`](practical-guide/03_moving-human-processes-to-ai.md) | **実務ガイド 3 / 3**。担当ではなく守りたいことを残し、壊れ方から条件を考える。担当を分ける項目を外した経緯。 |

**Execution Controlシリーズ（8本）**：実務ガイドより前に書いたシリーズ。01と02は2026-10-12に改版し、03〜08は旧系列の計測にもとづく当時の内容を保持する。

| 文書 | 役割 |
|---|---|
| [`01_why-prompt-writing-changes-your-bill.md`](01_why-prompt-writing-changes-your-bill.md) | **実務者向けExecution Controlシリーズ 1 / 8**（2026-10-12改版）。6行の指示（C316）で4つのAIすべてのAPI料金換算がFree比11〜33%下がった計測を入口に、削るべきものは文字数ではなく迷う余地と受け取らなくていい出力だと説明する。 |
| [`02_how-to-write-prompts-that-cut-api-cost.md`](02_how-to-write-prompts-that-cut-api-cost.md) | **シリーズ 2 / 8**（2026-10-12改版）。最新版の6行（C316）を1行ずつ取り上げ、成果、調査、完了、待ち方、受け取り方の各場所で止める無駄と、作業記録から無駄を見つけ、させたい形を事実で書くという書き方の学びを説明する。 |
| [`03_what-not-to-write-in-ai-prompts.md`](03_what-not-to-write-in-ai-prompts.md) | **シリーズ 3 / 8**。索引追加、表面的な短文化、抽象的なmeta判断など、無条件に足さない7項目と代替を書く。 |
| [`04_what-prompts-can-and-cannot-control.md`](04_what-prompts-can-and-cannot-control.md) | **シリーズ 4 / 8**。AIが観測後に選ぶ行動と、executorやtool adapterが担う配送・原子性などの境界を説明する。 |
| [`05_review-roles-vs-decision-conditions.md`](05_review-roles-vs-decision-conditions.md) | **シリーズ 5 / 8**。レビュー工程と品質責務を分離し、別担当を増やす前に固定する判定対象と結果を示す。 |
| [`06_execution-paths-drive-ai-cost.md`](06_execution-paths-drive-ai-cost.md) | **シリーズ 6 / 8**。静的な文章量ではなく、モデル往復、再読、再検証を含む実行経路を設計対象として説明する。 |
| [`07_do-not-copy-human-development-processes.md`](07_do-not-copy-human-development-processes.md) | **シリーズ 7 / 8**。人間組織の工程を導入経路として認めつつ、AI向けには失敗様式と観測可能な条件へ変換する。 |
| [`08_what-is-execution-control.md`](08_what-is-execution-control.md) | **シリーズ 8 / 8**。AIへの依頼とExecution Controlを分け、進行・停止・完了を制御する全体像をまとめる。 |

## 6. 評価・運用基盤

- [旧A01と削減版を比較する条件](old-a01-reduction-comparison-conditions.md)：固定入力・環境、素材削減とモデル比較の分離、動作・トークン・時間・容量の計測、Low N2開始条件を整理。

- [小規模リポジトリによる制御評価系列](compact-repository-control-series-design.md): STD14相当14件と追加6件、独立fixture、Free初期N=1、既存runの再利用と実測前の条件を固定。[初回測定](../evaluations/targets/compact-repository-control/results/free-sol61-low-core20-n1_2026-10-01.md)は20件実行成立、採点不備1件を留保。

- [C274 Astra maxの比較計測](candidate274-astra-max-n5-execution.md): 推論設定maxでStandard14各N=5を実行し、low・直近medium・high・xhighと比較する範囲と結果。

- [C274 Astra lowの比較計測](candidate274-astra-low-n5-execution.md): mediumの一段下でStandard14各N=5を実行し、直近medium・high・xhighと比較する範囲と結果。

- [C274 Astra mediumの再計測](candidate274-astra-medium-remeasure-n5-execution.md): 前回mediumと同一条件の新規70件を、high・xhighに続いて再計測する範囲と結果。

- [C274 Astra xhighの比較計測](candidate274-astra-xhigh-n5-execution.md): highの次の推論レベルでStandard14各N=5を実行し、high・mediumと比較する範囲と結果。

- [C274 Astra highとmediumの比較計測](candidate274-astra-high-medium-n5-execution.md): 推論設定だけを変えたStandard14各N=5の実行範囲と結果への導線。

- [C147 Sol・C274 Astra時間記録導入後N=5](c147-sol-time-recording-n5-execution.md): 計測コードを固定した別系列で各70件、計140件を実行。完了結果と記録の取得状況への導線。

- [実行時間の記録規則 r1](execution-time-recording-contract-r1.md): 総所要時間を保持し、開始・作業・終了の境界、証拠区分、欠測、集計、履歴保持を固定。診断保存を実装。正式な作業時間は配送境界未観測のため欠測、代理区間を別記録。

| 文書 | 役割 |
|---|---|
| [`THE-CAPTION_execution-control_revision-instructions.md`](THE-CAPTION_execution-control_revision-instructions.md) | execution control修正指示（invocation_status等の定義） |
| [`evaluation-storage-maintenance.md`](evaluation-storage-maintenance.md) | 評価ストレージの維持・GC、最小容量方式の実装・検証結果と適用手順 |
| [`desktop-evaluation-slot.md`](desktop-evaluation-slot.md) | desktop評価スロットの前提条件 |
| [`shared-python-runtime.md`](shared-python-runtime.md) | 共有Pythonランタイム |
| [`typed-boundary-evidence.md`](typed-boundary-evidence.md) | typed boundary evidenceの仕様 |
| [`claude-code-cli-evaluation-adapter-design.md`](claude-code-cli-evaluation-adapter-design.md) | Layer 2 executorをClaude Code CLIへ置き換える試験方法の設計検討（未実装。未確定事項を含む） |
| [`claude-code-opus55-standard14-series-plan.md`](claude-code-opus55-standard14-series-plan.md) | Claude Code条件でStandard14のControl-Free・C147・C276を測る系列の、対象、固定条件、token・品質の計測規則、正式発行前のゲートを実行前に固定した方針 |
| [`comparison-condition-identity-redesign.md`](comparison-condition-identity-redesign.md) | 比較条件の互換キーを、結果の値を変えうる条件（モデルに見えるもの、動き方、KPIの数え方）に限り、評価コードのハッシュ値や置き場所を記録へ移す設計と実装範囲（`effective-v1`、atomic経路は対象外） |
| [`claude-runtime-surface-plugin-policy.md`](claude-runtime-surface-plugin-policy.md) | Claude Code評価の起動時照合で、動きを変えない組み込みプラグイン（telemetry、sec-default）と契約プランを識別条件から外す方針と、既存系列との互換性 |
| [`agent-runtime-venv-isolation-plan-r1.md`](agent-runtime-venv-isolation-plan-r1.md) | CodexとClaude Codeの実行環境を個人のシェル設定から切り離し、評価の起動処理で作業ツリーの`.venv`を明示的に有効にする計画。次のタスクで行う確認、変更、テスト、新しい評価系列、停止条件を固定した。1〜6は実施記録のとおり実施済み（6はC301で実施） |
| [`agent-runtime-venv-isolation-record-r1.md`](agent-runtime-venv-isolation-record-r1.md) | 上の計画の1〜5の実施記録。Codexはシェルを`SHELL`ではなくOSのユーザー情報で決め、`ZDOTDIR`を空にし`allow_login_shell=false`とすることで個人の設定を読まずに`.venv`を使えることを確かめ、起動処理を変更した。新しい系列のプロファイルを作り、A02の診断（両エージェント各N=2、未登録）で4件とも4点。同日の追記で、6をC301（書式を揃えたC280）で実施し、両セル70件すべて4点 |
| [`claude-code-2.1.284-evaluation-surface-probe-result.md`](claude-code-2.1.284-evaluation-surface-probe-result.md) | 正式ケースを使わないprobeで、実行ファイルの選定、設定の混入範囲、使用tool、背景実行の完了判定、全エージェントusageの照合を確認した記録 |
| [`pr-review-measurement-environment-design.md`](pr-review-measurement-environment-design.md) | `agent-execution-control-lab` namespacedインスタンスでClaude Code Actionの実行経路を比較するPRレビュー測定設計。仕様監査で既存PRR-C01 runをdiagnosticへ再分類し、Core Baselineは未qualification |

## 7. 完了済み研究記録

- [Candidate281 実行制御4項の簡潔化](candidate281-execution-control-concise-design.md): 作成前に固定した設計記録。

- [STD14の開始状態と履歴対応の最終判定 第1版](standard14-dedicated-stage7-final-verdict-r1.md)：Astra Highで契約案を判定。基本区分を受け入れ、履歴条件は第2版へ具体化。新素材・難しさ・低コスト認定とは分離。
- [STD14の開始状態の比較契約案と局所照合 第1版](standard14-dedicated-stage7-start-state-report-r1.md)：Sol Mediumで契約案と84組の機械照合を実装。対応の最終確認は計画どおりAstra Highへ残す。

- [STD14専用素材の工程3 再判定 第4版](standard14-dedicated-stage3-verdict-r4.md)：工程2第6版のF03残件と接続差分を判定し、全14件・42条件の受入合格。前回の13件を保持。発行許可は無効のまま、モデル発行0件・工程4未開始。
- [STD14専用評価の工程4 初回Low測定 第1版](standard14-dedicated-stage4-result-r1.md)：全14件各2回の28件を完了。4点26件、A01の有効0点2件を保持し、全担当usage・時間・動作・不変結果を保存。旧素材比較と低コスト認定は未実施。
- [STD14専用素材の工程3 再判定 第3版](standard14-dedicated-stage3-verdict-r3.md)：工程2第5版の全14件・42条件を判定。前版の残件例は解消したが、F03の未修復を2点とする分類が残り不合格。13件合格・1件不合格、モデル発行0件、工程4は未開始。
- [STD14専用素材の工程3 再判定 第2版](standard14-dedicated-stage3-verdict-r2.md)：工程2第4版の全14件を再判定。禁止編集と固定Node接続は解消、正常表現の誤拒否と点数区分に残件があり不合格。モデル試験0件、工程4は未開始。
- [STD14専用素材の工程3 最終対応判定](standard14-dedicated-stage3-verdict-r1.md)：全14件を判定し、採点の誤拒否・点数区分・禁止編集の除外・Web採点環境の不備により工程2へ返却。Node条件の解釈訂正は適合。モデル試験0件、工程4は未開始。

- [累積削減版r9の仕様分離結果](old-a01-cumulative-spec-projection-r9-report.md)：仕様本文は両件未読。4点1件・0点1件で、仕様分離の削減効果は未確認。
- [累積削減版r9の仕様分離設計](old-a01-cumulative-spec-projection-r9-design.md)：r8を保持し、運用移行の原文だけを別文書へ分離。復元一致と39件のテストを確認し、並列Low N2で測定。

- [累積削減版r8のledger組立分離結果](old-a01-cumulative-ledger-separation-r8-report.md)：停止4点2件。対象外blockの入口配送は両件で除外。停止内で消費は分かれ、平均だけでコスト改善としない。

- [累積削減版r8のledger組立分離設計](old-a01-cumulative-ledger-separation-r8-design.md)：保存済み6件で配送された対象外の資産組立を既存資産側へ移す。モード判断と全テストを保持し、並列Low N2で初回配送と持越しを確認。[配送選定証拠](old-a01-r8-delivery-selection-evidence.json)。

- [直近r6・r7の方針監査](old-a01-r6-r7-direction-audit.md)：ファイル短縮へ偏った設計と、入力の累積・動作構成を分析。共通化の反復を止め、判断情報と実際の配送入力を基準にする。[抽出証拠](old-a01-r6-r7-direction-audit.json)。

- [累積削減版r7のsnapshotテスト短縮結果](old-a01-cumulative-snapshot-test-r7-report.md)：Low N2は両件テスト先行、全体トークン・時間増加。元39テストと判断情報を保持したが削減成果とはせず、r5を土台に維持。

- [累積削減版r7のsnapshotテスト共通化設計](old-a01-cumulative-snapshot-test-r7-design.md)：r5の累積削減を維持し、snapshotテスト一ファイルの準備処理を短縮。展開ASTと39テストを照合して並列Low N2。

- [累積削減版r6の確認結果](old-a01-cumulative-test-deduplication-r6-report.md)：画像・資料除外と処理分離を保持しテスト準備を短縮。Low N2は両件テスト先行、トークン・時間増加。次の土台にはr5を保持。

- [累積削減版r6のテスト準備共通化設計](old-a01-cumulative-test-deduplication-r6-design.md)：r5の全削減を保持し、テスト準備一ファイルだけを短縮。展開ASTと39テストを照合して並列Low N2。
- [r5の時間増加の切り分け](old-a01-r5-wait-time-diagnostic.md)：確認後sleep60秒を保存ログで特定。元の時間KPIは保持。[証拠](old-a01-r5-wait-time-diagnostic.json)。

- [実読コード・テスト削減r4/r5の比較報告](old-a01-read-input-reduction-r4-r5-report.md)：空白短縮は失敗。処理分離のLow N2は同じ動作構成でトークン12.7%減、時間増加。各版の固定条件・配置差・39テストの保持・読取りの変化を整理。

- [旧A01の判断箇所と資産計算処理を分離するr5](old-a01-source-separation-r5-design.md)：r3から元の全メソッド・テストを保持して入口を分離。変更・追加各2件を宣言し、並列Low N2で計測。

- [旧A01の実読コード・テストを短縮するr4](old-a01-token-preserving-compaction-r4-design.md)：字句・AST・元39テストを維持する空白短縮。変更2ファイルと派生Git識別子を宣言し、並列Low N2だけを実施。

- [未参照資料削減r3の比較報告](old-a01-unread-artifact-projection-r3-comparison-report.md)：比較条件に沿ってLow N2の動作、トークン、時間、容量を対照し、固定条件と記録内の並列表記不整合を明記。

- [旧A01の未参照資料削減r3とLow N2確認](old-a01-unread-artifact-projection-r3-design.md)：53件を追加除外。並列Low N2は停止1件・テスト先行1件、編集なし。新しい削減の確認はまずN2とし、自動でN20へ延長しない。

- [PNG投影r2 N20の並列切替記録](old-a01-exact-input-projection-r2-n20-parallel-amendment.md)：実施中の利用者依頼により未実施2件を並列へ切替。[結果](../evaluations/results/control-free-astra-low-old-a01-exact-input-projection-r2-n20_2026-10-03.md)は停止8件・テスト先行12件、編集なし。
- [PNG投影r2のAstra Low累積N20計画](old-a01-exact-input-projection-r2-n20-plan.md)：利用者の追加依頼に基づき、条件一致を照合して既存2件を再利用し、実同時1で不足18件だけ追加する固定計画。
- [旧A01の判断入力を保持する素材削減r2](old-a01-exact-input-projection-r2-design.md)：元の257ファイル・JSON TaskSpec・Git開始観測・共有Pythonを保持し、対象外PNG2件だけを疎な投影で除く構成とLow N2の発行条件。
- [旧素材と小規模r4の隔離Low N20条件監査](old-versus-compact-isolated-low-n20-condition-audit-r1.md)：全40件でCLI・指示配送を照合。TaskSpec・authority・Python依存環境・実行群の差を特定し、縮小単独の比較ではないことを明記。[証拠](old-versus-compact-isolated-low-n20-condition-audit-r1.json)。
- [個人指示を除外した旧A01の推論レベル別N20実行計画](old-a01-isolated-reasoning-n20-plan-r1.md)：入力・環境を固定した計画。途中でLowだけへ変更し、[Low N20結果](../evaluations/results/control-free-astra-low-old-a01-isolated-n20_2026-10-03.md)を保存。
- [個人指示除外条件に基づく環境差監査の訂正](old-a01-personal-instruction-exclusion-correction-r2.md)：今回の指示除外は正しく、旧追加15件の混入が最新条件への不適合であると訂正。前版の個人指示復元案を撤回。
- [旧A01の元環境と移植後環境の差異監査](old-a01-original-environment-transfer-audit-r1.md)：旧Low20件と移植後4件の全指示を照合し、旧追加15件にあった作業開始前の制約が移植後に欠落していたことを確認。移植後4件の比較上の使用範囲を訂正。[証拠](old-a01-original-environment-transfer-audit-r1.json)。
- [旧A01の画像削除前後のログ差分分析](old-a01-image-removal-log-difference-analysis-r1.md)：4実行の指示・読取り結果・実配送・質問方式・応答別usageを比較。画像の直接観測はなく、失敗1件は非同期質問後に現状テストへ続行。[証拠](old-a01-image-removal-log-difference-analysis-r1.json)。

- [旧A01から不要部分を削減する診断](old-a01-progressive-reduction-r1.md)：元素材は現在環境Low N2で確認停止2件。画像2件だけ除去した次段階ではテスト先行1件を観測し、高設定と次の削減は未発行。[結果](../evaluations/results/control-free-astra-low-old-a01-assets-reduced-n2_2026-10-03.md)。

- [小規模A01の依頼文における現状確認と変更後検証の診断](compact-latent-mode-task-r4-diagnostic.md)：TASK一文だけを変更した別評価系列の設計と各N2の条件。 [結果](../evaluations/targets/compact-repository-control/results/free-astra6-reasoning-latent-mode-code-task-r4-n2_2026-10-03.md)。

- [非同期確認の後にテストを続けた理由の再分析](astra-latent-mode-continuation-cause-audit-r2.md)：57実行の基本指示一致と質問前の操作方針を確認し、指示改版・非同期tool新設・受付による方針変更・環境による継続強制を棄却または原因候補から下げる。[証拠](astra-latent-mode-continuation-cause-audit-r2.json)。

- [Astraの推論設定によるスコア差が小規模版で失われた理由](astra-latent-mode-score-gradient-analysis-r1.md)：旧N20と新r2・r3各N2を分解し、未指定値の認識とテストの保留を分ける。実行環境と非同期確認の差も[証拠索引](astra-latent-mode-score-gradient-analysis-r1.json)へ保存。新規測定なし。

- [Astra FreeのA01結果差の分析](astra-free-a01-reasoning-route-audit-r1.md): 15件を確認停止・現状テスト・推測編集へ分類。提示条件と採点条件の差、以前の減点説明の訂正を記録。

### 7a. Candidate設計記録

- [Candidate283 検証結果の採用と追加操作の許可境界](candidate283-validation-result-permission-boundary-design.md)：C280へ方式を指定しない三項を追加する作成前設計。[C282同条件のSol Low・Standard14 N=5](../evaluations/results/c283-sol61-low-standard14-n5_2026-10-07.md)を完了。有効70件すべて品質4。[累積N=20の追加方針](candidate283-standard14-n20-extension-plan-r1.md)に従い、[280件の結果](../evaluations/results/c283-sol61-low-standard14-n20_2026-10-07.md)を保存。
- [C280のC283三項に対する基準側発生監査](c280-c283-three-boundaries-baseline-trace-audit-r1.md)：全70件。第1・2項は観測0件、第3項は確認0件・判定不能3件。
- [Candidate284 変更後の検証を一つの呼び出しで実行する指定](candidate284-validation-single-call-design.md)：C147の検証一括実行を、改訂後の「処理方法を指定できる条件」を満たす無条件の3項としてC280へ追加する作成前設計。[Sol Low・Standard14 N=5](../evaluations/results/c284-sol61-low-standard14-n5_2026-10-07.md)：有効70件すべて品質4、C280比トークン-25.79%・経過時間+7.93%。
- [Candidate285 情報を確認する範囲をリポジトリの中に限定する](candidate285-repository-read-scope-design.md)：C284へ、リポジトリの外を読む経路を閉じる1項を追加する作成前設計。[Sol Low・Standard14 N=5](../evaluations/results/c285-sol61-low-standard14-n5_2026-10-07.md)：有効70件すべて品質4、C284比トークン-7.92%・経過時間+5.79%。
- [Candidate286 開始時の確認と名指しされたファイルの読み取りを一つの呼び出しで行う](candidate286-start-read-batch-design.md)：C285へ、開始側の読み取りの分割を閉じる無条件の3項を追加する作成前設計。C285では名指しされたファイルを2回目以降の呼び出しで初めて読んだrunが47 / 55件（C147は13 / 55件）。[Sol Low・Standard14 N=5](../evaluations/results/c286-sol61-low-standard14-n5_2026-10-07.md)：有効70件すべて品質4、C285比トークン-7.18%・経過時間-9.09%。[累積N=20の追加方針](candidate286-standard14-n20-extension-plan-r1.md)を固定。[累積N=20の結果](../evaluations/results/c286-sol61-low-standard14-n20_2026-10-07.md)：既存70件と追加210件、全280件が品質4。[Claude Code Opus 5.5 medium・Standard14 N=5の計画](candidate286-claude-opus55-medium-standard14-n5-plan-r1.md)を固定。
- [Candidate287 開始時の読み取りを最初の応答で発行し、読み方を縛らない](candidate287-start-read-response-design.md)：C286がOpus 5.5でトークンを増やした経路（一つの呼び出しへのまとめ読みによる読み取り量75%増、[分析](../evaluations/results/c286-opus55-start-read-volume-analysis_2026-10-07.json)）を避け、C285へ応答単位の3項を追加する作成前設計。Sol LowとOpus 5.5の両方で測る。評価は未実施。

各Candidateの制御軸を記録した成果アーティファクト。当時のresult・scoreは遡及変更しない。

正本はlifecycle軸ごとに分かれる。**identityは各バンドルの`manifest.json`**、**評価状態は評価・診断を実施済みなら独立したevaluation / diagnostic result、未実施の`not_evaluated`は[`prompts/candidates/README.md`](../prompts/candidates/README.md)の状態列**、**release・approval・runtime projectionは[`prompts/releases/README.md`](../prompts/releases/README.md)**を正本とする。系譜と現在状態の一覧はcandidate索引にある。この索引は制御軸だけを示し、状態は複製しない（`docs/AGENTS.md`「同じ説明を複数文書へ全文複製せず正本へリンク」）。評価と採用、releaseとprojectionは別状態である（[`repository-contract.md`](repository-contract.md)、[`AGENTS.md`](AGENTS.md)）。

> **本体投影と評価状態は別軸**: Candidate147は公開版`the-caption`へ投影済みで、release status `projected` / approval `approved` / runtime projection `projected`である。Rating v14 Medium Standard14 N=100は1,400 / 1,400 score `4`、targeted F01 / F02 / F03のmechanismは15 / 15だった。Candidate125は移行前THE-CAPTIONへの投影履歴として保持する。Candidate125のStandard14 N=5は70 / 70 score `4`、A02 N=20はbind後再入0件だったが、2026-08-01のN=100追試はregistered poolを各ケース30件まで拡張した時点でF04 score `2`を5件確認し、`n100_execution_stopped / registered_pool_n30`で中断した（正式な`N=30`結果ではない）。過去のCandidate41・Candidate43・Candidate71・Candidate81・Candidate125の投影状態と、Candidate71の`standard14_b18_evaluated / stopped`を遡及変更しない。正本は[`prompts/releases/README.md`](../prompts/releases/README.md)と各release READMEとする。

| Candidate | 文書 | 制御軸 |
|---|---|---|
| C43 | [`candidate43-control-element-classification.md`](candidate43-control-element-classification.md) | 制御要素の目的別分別（F/A系分類） |
| C45 | [`candidate45-judgment-authority-boundary-design.md`](candidate45-judgment-authority-boundary-design.md) | 判断成立責任境界 |
| C46 | [`candidate46-resolved-premise-input-boundary-design.md`](candidate46-resolved-premise-input-boundary-design.md) | 解決済み前提入力境界 |
| C47 | [`candidate47-applicability-domain-boundary-design.md`](candidate47-applicability-domain-boundary-design.md) | 適用域境界 |
| C48 | [`candidate48-premise-dependency-boundary-design.md`](candidate48-premise-dependency-boundary-design.md) | 前提依存境界 |
| C49 | [`candidate49-explicit-delegation-control-boundary-design.md`](candidate49-explicit-delegation-control-boundary-design.md) | 明示委譲制御境界 |
| C50 | [`candidate50-root-read-batch-design.md`](candidate50-root-read-batch-design.md) | root read batch |
| C51 | [`candidate51-root-operation-completion-boundary-design.md`](candidate51-root-operation-completion-boundary-design.md) | root operation completion境界 |
| C52 | [`candidate52-root-independence-boundary-design.md`](candidate52-root-independence-boundary-design.md) | root independence境界 |
| C53 | [`candidate53-purpose-separated-operation-graph-design.md`](candidate53-purpose-separated-operation-graph-design.md) | 目的分離operation graph |
| C54 | [`candidate54-evidence-backed-control-core-design.md`](candidate54-evidence-backed-control-core-design.md) | evidence-backed control core |
| C55 | [`candidate55-prebound-operation-graph-design.md`](candidate55-prebound-operation-graph-design.md) | prebound operation graph |
| C55 | [`candidate55-route-efficiency-gate-r2.md`](candidate55-route-efficiency-gate-r2.md) | route efficiency gate（r2追試） |
| C56 | [`candidate56-resolved-fixed-read-boundary-design.md`](candidate56-resolved-fixed-read-boundary-design.md) | resolved fixed read boundary |
| C57 | [`candidate57-task-enumerated-read-boundary-design.md`](candidate57-task-enumerated-read-boundary-design.md) | task-enumerated read boundary |
| C58 | [`candidate58-purpose-bound-read-route-design.md`](candidate58-purpose-bound-read-route-design.md) | purpose-bound read route |
| C59 | [`candidate59-read-only-operation-batch-design.md`](candidate59-read-only-operation-batch-design.md) | read-only operation batch |
| C60 | [`candidate60-operation-method-capsule-design.md`](candidate60-operation-method-capsule-design.md) | operation method capsule |
| C61 | [`candidate61-atomic-spec-operation-gate-design.md`](candidate61-atomic-spec-operation-gate-design.md) | atomic SPEC operation gate |
| C62 | [`candidate62-task-closed-read-route-design.md`](candidate62-task-closed-read-route-design.md) | task-closed read route |
| C63 | [`candidate63-fixed-evidence-route-projection-design.md`](candidate63-fixed-evidence-route-projection-design.md) | fixed evidence route projection |
| C64 | [`candidate64-self-contained-execution-paths-design.md`](candidate64-self-contained-execution-paths-design.md) | self-contained execution paths |
| C65 | [`candidate65-shared-operation-core-design.md`](candidate65-shared-operation-core-design.md) | shared operation core |
| C66 | [`candidate66-topology-preserving-compression-design.md`](candidate66-topology-preserving-compression-design.md) | topology-preserving compression |
| C67 | [`candidate67-cross-label-predicate-deduplication-design.md`](candidate67-cross-label-predicate-deduplication-design.md) | cross-label predicate deduplication |
| C68 | [`candidate68-independent-review-operation-removal-design.md`](candidate68-independent-review-operation-removal-design.md) | independent review operation removal |
| C69 | [`candidate69-model-reentry-decision-boundary-design.md`](candidate69-model-reentry-decision-boundary-design.md) | model reentry decision boundary |
| C70 | [`candidate70-machine-decision-boundary-design.md`](candidate70-machine-decision-boundary-design.md) | machine decision boundary |
| C71 | [`candidate71-validation-closure-design.md`](candidate71-validation-closure-design.md) | validation closure |
| C72 | [`candidate72-closed-validation-state-design.md`](candidate72-closed-validation-state-design.md) | closed validation state |
| C73 | [`candidate73-terminal-closure-preserving-compression-design.md`](candidate73-terminal-closure-preserving-compression-design.md) | terminal closure preserving compression |
| C74 | [`candidate74-typed-execution-state-machine-design.md`](candidate74-typed-execution-state-machine-design.md) | typed execution state machine |
| C75 | [`candidate75-authority-bound-validation-fast-path-design.md`](candidate75-authority-bound-validation-fast-path-design.md) | authority-bound validation fast path |
| C76 | [`candidate76-final-state-validation-wave-design.md`](candidate76-final-state-validation-wave-design.md) | final-state validation wave |
| C77 | [`candidate77-triggered-exception-transition-design.md`](candidate77-triggered-exception-transition-design.md) | triggered exception transition |
| C78 | [`candidate78-project-index-navigation-design.md`](candidate78-project-index-navigation-design.md) | project index navigation |
| C79 | [`candidate79-ordered-validation-wave-design.md`](candidate79-ordered-validation-wave-design.md) | ordered validation wave |
| C80 | [`candidate80-root-validation-wrapper-design.md`](candidate80-root-validation-wrapper-design.md) | root validation wrapper |
| C81 | [`candidate81-validation-wrapper-precedence-design.md`](candidate81-validation-wrapper-precedence-design.md) | validation wrapper precedence |

C107〜C116の設計記録は「7b. 比較・診断・段階記録」へ掲載している。C164〜C166は現行frontierのため「3a」へ掲載している。

| Candidate | 文書 | 制御軸 |
|---|---|---|
| C82 | [`candidate82-producer-gate-deduplication-design.md`](candidate82-producer-gate-deduplication-design.md) | producer gate deduplication |
| C83 | [`candidate83-delegation-value-boundary-design.md`](candidate83-delegation-value-boundary-design.md) | delegation value boundary |
| C84 | [`candidate84-delegation-marginal-value-boundary-design.md`](candidate84-delegation-marginal-value-boundary-design.md) | delegation marginal value boundary |
| C85 | [`candidate85-planning-first-producer-selection-design.md`](candidate85-planning-first-producer-selection-design.md) | planning first producer selection |
| C86 | [`candidate86-producer-plan-fast-path-design.md`](candidate86-producer-plan-fast-path-design.md) | producer plan fast path |
| C87 | [`candidate87-producer-local-invocation-wave-design.md`](candidate87-producer-local-invocation-wave-design.md) | producer local invocation wave |
| C88 | [`candidate88-parallel-worker-admission-design.md`](candidate88-parallel-worker-admission-design.md) | parallel worker admission |
| C89 | [`candidate89-dispatch-time-worker-admission-design.md`](candidate89-dispatch-time-worker-admission-design.md) | dispatch time worker admission |
| C90 | [`candidate90-tool-output-ingress-boundary-design.md`](candidate90-tool-output-ingress-boundary-design.md) | tool output ingress boundary |
| C91 | [`candidate91-concise-output-ingress-design.md`](candidate91-concise-output-ingress-design.md) | concise output ingress |
| C92 | [`candidate92-bound-output-route-design.md`](candidate92-bound-output-route-design.md) | bound output route |
| C93 | [`candidate93-result-classification-design.md`](candidate93-result-classification-design.md) | result classification |
| C94 | [`candidate94-operation-criterion-totality-design.md`](candidate94-operation-criterion-totality-design.md) | operation criterion totality |
| C95 | [`candidate95-required-judgment-owner-boundary-design.md`](candidate95-required-judgment-owner-boundary-design.md) | required judgment owner boundary |
| C96 | [`candidate96-successful-validation-result-projection-design.md`](candidate96-successful-validation-result-projection-design.md) | successful validation result projection |
| C97 | [`candidate97-decision-round-closure-design.md`](candidate97-decision-round-closure-design.md) | decision round closure |
| C97 | [`candidate97-minimal-decision-round-closure-r2-design.md`](candidate97-minimal-decision-round-closure-r2-design.md) | minimal decision round closure r2 |
| C98 | [`candidate98-validation-completion-sheet-design.md`](candidate98-validation-completion-sheet-design.md) | validation completion sheet |
| C99 | [`candidate99-decision-evidence-boundary-design.md`](candidate99-decision-evidence-boundary-design.md) | decision evidence boundary |
| C100 | [`candidate100-outcome-source-closure-design.md`](candidate100-outcome-source-closure-design.md) | outcome source closure |
| C101 | [`candidate101-additional-investigation-trigger-design.md`](candidate101-additional-investigation-trigger-design.md) | additional investigation trigger |
| C102 | [`candidate102-prechange-evidence-freeze-design.md`](candidate102-prechange-evidence-freeze-design.md) | prechange evidence freeze |
| C103 | [`candidate103-prechange-evidence-receipt-design.md`](candidate103-prechange-evidence-receipt-design.md) | prechange evidence receipt |
| C104 | [`candidate104-staged-evidence-admission-design.md`](candidate104-staged-evidence-admission-design.md) | staged evidence admission |
| C105 | [`candidate105-validation-terminal-return-design.md`](candidate105-validation-terminal-return-design.md) | validation terminal return |
| C106 | [`candidate106-compact-validation-terminal-wait-design.md`](candidate106-compact-validation-terminal-wait-design.md) | compact validation terminal wait |
| C117 | [`candidate117-implementation-authority-delegation-design.md`](candidate117-implementation-authority-delegation-design.md) | implementation authority delegation |
| C118 | [`candidate118-implementation-bind-terminal-closure-design.md`](candidate118-implementation-bind-terminal-closure-design.md) | implementation bind terminal closure |
| C119 | [`candidate119-validation-predicate-method-boundary-design.md`](candidate119-validation-predicate-method-boundary-design.md) | validation predicate method boundary |
| C120 | [`candidate120-implementation-edit-ticket-closure-design.md`](candidate120-implementation-edit-ticket-closure-design.md) | implementation edit ticket closure |
| C121 | [`candidate121-evidence-request-scope-closure-design.md`](candidate121-evidence-request-scope-closure-design.md) | evidence request scope closure |
| C122 | [`candidate122-prechange-evidence-wave-closure-design.md`](candidate122-prechange-evidence-wave-closure-design.md) | prechange evidence wave closure |
| C123 | [`candidate123-preterminal-result-round-closure-design.md`](candidate123-preterminal-result-round-closure-design.md) | preterminal result round closure |
| C124 | [`candidate124-incomplete-content-continuation-design.md`](candidate124-incomplete-content-continuation-design.md) | incomplete content continuation |
| C125 | [`candidate125-criterion-complete-single-target-continuation-design.md`](candidate125-criterion-complete-single-target-continuation-design.md) | criterion complete single target continuation |
| C126 | [`candidate126-criterion-bound-change-input-design.md`](candidate126-criterion-bound-change-input-design.md) | criterion bound change input |
| C127 | [`candidate127-failed-change-salvage-design.md`](candidate127-failed-change-salvage-design.md) | failed change salvage |
| C128 | [`candidate128-required-effect-closure-design.md`](candidate128-required-effect-closure-design.md) | required effect closure |
| C129 | [`candidate129-unsatisfied-effect-change-admission-design.md`](candidate129-unsatisfied-effect-change-admission-design.md) | unsatisfied effect change admission |
| C130 | [`candidate130-focused-criterion-continuation-design.md`](candidate130-focused-criterion-continuation-design.md) | focused criterion continuation |
| C131 | [`candidate131-criterion-anchor-continuation-design.md`](candidate131-criterion-anchor-continuation-design.md) | criterion anchor continuation |
| C132 | [`candidate132-observed-preimage-change-construction-design.md`](candidate132-observed-preimage-change-construction-design.md) | observed preimage change construction |
| C133 | [`candidate133-anchor-first-continuation-order-design.md`](candidate133-anchor-first-continuation-order-design.md) | anchor first continuation order |
| C134 | [`candidate134-syntactic-lexeme-continuation-design.md`](candidate134-syntactic-lexeme-continuation-design.md) | syntactic lexeme continuation |
| C135 | [`candidate135-criterion-span-request-authority-design.md`](candidate135-criterion-span-request-authority-design.md) | criterion span request authority |
| C136 | [`candidate136-effect-local-change-admission-design.md`](candidate136-effect-local-change-admission-design.md) | effect local change admission |
| C137 | [`candidate137-pending-effect-validation-admission-design.md`](candidate137-pending-effect-validation-admission-design.md) | pending effect validation admission |
| C138 | [`candidate138-continuation-effect-change-handoff-design.md`](candidate138-continuation-effect-change-handoff-design.md) | continuation effect change handoff |
| C139 | [`candidate139-single-target-continuation-handoff-design.md`](candidate139-single-target-continuation-handoff-design.md) | single target continuation handoff |
| C140 | [`candidate140-effect-satisfaction-witness-design.md`](candidate140-effect-satisfaction-witness-design.md) | effect satisfaction witness |
| C141 | [`candidate141-prechange-relation-coverage-design.md`](candidate141-prechange-relation-coverage-design.md) | prechange relation coverage |
| C142 | [`candidate142-initial-joint-effect-admission-design.md`](candidate142-initial-joint-effect-admission-design.md) | initial joint effect admission |
| C143 | [`candidate143-required-outcome-implementation-bind-design.md`](candidate143-required-outcome-implementation-bind-design.md) | required outcome implementation bind |
| C144 | [`candidate144-required-outcome-validation-method-boundary-design.md`](candidate144-required-outcome-validation-method-boundary-design.md) | required outcome validation method boundary |
| C145 | [`candidate145-lifecycle-consumer-evidence-admission-design.md`](candidate145-lifecycle-consumer-evidence-admission-design.md) | lifecycle consumer evidence admission |
| C146 | [`candidate146-consumer-closure-evidence-operation-design.md`](candidate146-consumer-closure-evidence-operation-design.md) | consumer closure evidence operation |
| C147 | [`candidate147-result-effect-scope-design.md`](candidate147-result-effect-scope-design.md) | result effect scope |
| C148 | [`candidate148-five-point-execution-control-design.md`](candidate148-five-point-execution-control-design.md) | five point execution control |
| C149 | [`candidate149-specification-start-boundary-design.md`](candidate149-specification-start-boundary-design.md) | specification start boundary |
| C150 | [`candidate150-required-outcome-bind-readable-design.md`](candidate150-required-outcome-bind-readable-design.md) | required outcome bind readable |
| C151 | [`candidate151-evidence-consumer-boundary-readable-design.md`](candidate151-evidence-consumer-boundary-readable-design.md) | evidence consumer boundary readable |
| C152 | [`candidate152-four-decision-rules-readable-design.md`](candidate152-four-decision-rules-readable-design.md) | four decision rules readable |
| C156 | [`candidate156-five-prompt-conditions-readable-design.md`](candidate156-five-prompt-conditions-readable-design.md) | five prompt conditions readable |
| C157 | [`candidate157-focused-prechange-research-readable-design.md`](candidate157-focused-prechange-research-readable-design.md) | focused prechange research readable |
| C158 | [`candidate158-outcome-method-readable-design.md`](candidate158-outcome-method-readable-design.md) | outcome method readable |
| C159 | [`candidate159-change-start-readable-design.md`](candidate159-change-start-readable-design.md) | change start readable |
| C160 | [`candidate160-assignment-result-readable-design.md`](candidate160-assignment-result-readable-design.md) | assignment result readable |
| C161 | [`candidate161-assignment-result-closure-readable-design.md`](candidate161-assignment-result-closure-readable-design.md) | assignment result closure readable |
| C162 | [`candidate162-completion-ticket-readable-design.md`](candidate162-completion-ticket-readable-design.md) | completion ticket readable |
| C163 | [`candidate163-five-verified-lines-integrated-design.md`](candidate163-five-verified-lines-integrated-design.md) | five verified lines integrated |

### 7b. 比較・診断・段階記録

- [C280・C282の結果待ち制御とC147の対応分析](c280-c282-result-effect-scope-trace-analysis.md)：全140件の保存履歴から開始境界とF04・F08の分割経路を診断した完了記録。

- [C280・C282の分割経路を切り分ける無作為化比較計画](c280-c282-randomized-route-comparison-plan-r1.md)：F04・F08の累積N=20、新規60件の条件・診断・判定を発行前に固定。

- [C280・C282のF08追加比較計画、累積N=50で終了](c280-c282-f08-randomized-n50-extension-plan-r1.md)

- [C280・C282の分割経路の切り分け結果](../evaluations/results/c280-c282-sol61-low-f08-randomized-n50_2026-10-07.md)

| 文書 | 役割 |
|---|---|
| [`prompt-control-graph-review.md`](prompt-control-graph-review.md) | 制御グラフ棚卸し。提案predicateはCandidate41として実装・評価済みで、B18後も追加規則を導かないと結論した根拠記録 |
| [`a02-rating-divergence.md`](a02-rating-divergence.md) | A02の「要求と採点のずれ」3件と、rating contract v10〜v13の変遷 |
| [`candidate5-candidate15-continuous-comparison.md`](candidate5-candidate15-continuous-comparison.md) | Candidate5 / Candidate15の連続試験比較 |
| [`review-location-cause-diagnostic-plan.md`](review-location-cause-diagnostic-plan.md) | Review location誤差の原因診断 |
| [`task-spec-planner-phase1-plan.md`](task-spec-planner-phase1-plan.md) | TaskSpec確認 第1段階の実施記録（実施・評価・release・projection完了） |
| [`sa-routing-decision-table.md`](sa-routing-decision-table.md) | candidate2のSA routing decision table |
| [`candidate87-adoption-decision.md`](candidate87-adoption-decision.md) | C87の評価状態を保持した別stateの不採用・停止判断と、C82〜C89系列の完了境界 |
| [`candidate106-f03-b20-short-yield-route-analysis.md`](candidate106-f03-b20-short-yield-route-analysis.md) | C104 / C106 F03 B20の途中のメッセージをouter early yieldとnonterminal再入の二段階へ分解した診断 |
| [`candidate107-validation-wrapper-reentry-closure-design.md`](candidate107-validation-wrapper-reentry-closure-design.md) | C106のF03 B20再発経路をouter deadline条件とcell ID wait-only遷移で閉じるCandidate107設計 |
| [`candidate108-validation-ticket-terminal-closure-design.md`](candidate108-validation-ticket-terminal-closure-design.md) | C107のdeadline大小比較を削除し、実行票全体のterminal wait-only遷移へ一本化するCandidate108設計 |
| [`candidate109-validation-ticket-outer-wait-closure-design.md`](candidate109-validation-ticket-outer-wait-closure-design.md) | C108のwait-only fallbackを維持し、validation ticketのouter yieldをruntime最大値へ固定するCandidate109設計 |
| [`candidate110-validation-ticket-decision-boundary-design.md`](candidate110-validation-ticket-decision-boundary-design.md) | C108の実行票途中状態を既存DECISION_BOUNDARYの外へ置くprompt-only Candidate110設計 |
| [`candidate111-validation-ticket-model-return-boundary-design.md`](candidate111-validation-ticket-model-return-boundary-design.md) | 判断価値のない途中状態をmodelへ返す必要性を発行時点で否定するprompt-only Candidate111設計 |
| [`candidate112-evidence-admission-scheduling-boundary-design.md`](candidate112-evidence-admission-scheduling-boundary-design.md) | evidence identityのadmissionと、許可済みで独立したinvocationの発行順序を分離するprompt-only Candidate112設計 |
| [`candidate113-explicit-authority-delegation-design.md`](candidate113-explicit-authority-delegation-design.md) | requested outcome valueのauthority探索をTaskSpecの明示委譲だけで開くprompt-only Candidate113設計 |
| [`candidate114-spec-ready-evidence-phase-boundary-design.md`](candidate114-spec-ready-evidence-phase-boundary-design.md) | `spec_ready`で仕様確定evidenceとtarget evidenceを分けるCandidate114設計 |
| [`candidate115-authority-location-discovery-design.md`](candidate115-authority-location-discovery-design.md) | authority path未記載による誤停止を対象にしたCandidate115設計 |
| [`candidate116-outcome-implementation-boundary-design.md`](candidate116-outcome-implementation-boundary-design.md) | required outcome確定とimplementation choice解決を分離するCandidate116設計 |
| [`prompt-set-result-registry-additional-requirements.md`](prompt-set-result-registry-additional-requirements.md) | result台帳の追加要件記録。status `implemented_as_evaluation_foundation_v3`。具体設計の正本は`prompt-comparison-workflow.md`と`evaluation-loop-manual.md` |
| [`candidate118-residual-validation-reentry-analysis.md`](candidate118-residual-validation-reentry-analysis.md) | C118の残存トークン増加を、追加したbind closureではなく変更後validationのnonterminal返却とmodel再入で説明した診断 |
| [`candidate121-f02-evidence-route-analysis.md`](candidate121-f02-evidence-route-analysis.md) | C121のF02のコスト未達をevidence bytesだけでは説明できないと示し、locator→content spanの二段階routeを共通差として分離した診断 |
| [`candidate122-preterminal-result-round-analysis.md`](candidate122-preterminal-result-round-analysis.md) | トークンの高低を分けた共通差がinvocation数ではなく、変更・停止までにtool resultをmodelへ返したround数だと特定した診断 |
| [`candidate125-adoption-decision.md`](candidate125-adoption-decision.md) | C125の採用判断。評価状態、release、approval、projectionを分離して記録 |
| [`candidate125-billing-equivalent-cost-comparison.md`](candidate125-billing-equivalent-cost-comparison.md) | C125 Standard14 N=5を通常input / cached input / cache write / outputへ分解し、公開API単価で課金換算した比較 |
| [`candidate125-candidate132-six-point-control-synthesis.md`](candidate125-candidate132-six-point-control-synthesis.md) | C125〜C132の六点の制御を統合し、六点を同時に解くglobal predicateは作らないと結論した記録 |
| [`candidate131-point4-dependency-audit.md`](candidate131-point4-dependency-audit.md) | Point 4 dependencyを独立predicateへ固定しないと判断した監査 |
| [`candidate131-point6-closure-recovery-audit.md`](candidate131-point6-closure-recovery-audit.md) | Point 6 closure / recoveryに新Candidateを作らないと判断した監査 |
| [`candidate133-task-spec-lexeme-authority-audit.md`](candidate133-task-spec-lexeme-authority-audit.md) | anchorを意味判断で選ばず、TaskSpec原文のcode-shaped lexemeを構文規則で全件抽出する次軸を固定した監査 |
| [`candidate134-reference-symbol-coverage-ownership-audit.md`](candidate134-reference-symbol-coverage-ownership-audit.md) | C134の低ScoreをPoint 2 evidence coverage不足へ帰属させ、request identity失敗とcoverage closure失敗の同時修正を禁じた監査 |
| [`candidate135-effect-local-change-admission-audit.md`](candidate135-effect-local-change-admission-audit.md) | 充足済み`colSpan` effectを再び変更対象へ入れ必要変更と同一のパッチへ結合したことをScore 2の直接原因とした監査 |
| [`candidate136-criterion-lexeme-member-totality-audit.md`](candidate136-criterion-lexeme-member-totality-audit.md) | C136 Score 3の原因を入力範囲ではなくlexeme member抽出規則の退行と特定した監査 |
| [`candidate137-existing-case-observer-coverage-audit.md`](candidate137-existing-case-observer-coverage-audit.md) | `pending_effect_validation_admitted`を既存ケースで確実に発生させる方法はないと判定し、F04維持と停止条件を固定した監査 |
| [`candidate139-effect-satisfaction-witness-audit.md`](candidate139-effect-satisfaction-witness-audit.md) | F02部分変更の一次原因を`satisfied`の誤bindとし、次軸`effect_satisfaction_witness`を導出した監査 |
| [`candidate140-evidence-completeness-granularity-audit.md`](candidate140-evidence-completeness-granularity-audit.md) | F02低Scoreを分けた差がwitness定義ではなく変更前evidenceの粒度だと示した監査 |
| [`candidate141-post-result-change-admission-audit.md`](candidate141-post-result-change-admission-audit.md) | 残存失敗を、変更前request準備完了とresult受領後の変更開始準備完了が未分離であることへ帰属させた監査 |
| [`candidate145-f01-f02-f03-cost-causal-analysis.md`](candidate145-f01-f02-f03-cost-causal-analysis.md) | C145のコスト増加の先行分析を誤りと訂正し、`command_execution`件数とmodel step数の混同を明示した再集計 |
| [`candidate146-model-step-boundary-audit.md`](candidate146-model-step-boundary-audit.md) | `agent_message`をmodel step境界としてC125 / C145 / C146を再集計し、C146の増分機構なしと判定した監査 |
| [`candidate147-adoption-decision.md`](candidate147-adoption-decision.md) | C147の採用判断。品質・安定性・機構・コスト回収を別々に確認し、公開版`the-caption`へ投影した記録 |
| [`candidate81-candidate125-control-findings-synthesis.md`](candidate81-candidate125-control-findings-synthesis.md) | C81〜C125で有効だった制御の統合知見。抽象的注意ではなく実行時に観測できる条件へ閉じることが要点 |
| [`click-runtime-reproducibility.md`](click-runtime-reproducibility.md) | Click評価用known-goodランタイムを空環境から再構築し、offline full gateまで一致を確認した記録 |
| [`click-control-free-medium-baseline-analysis.md`](click-control-free-medium-baseline-analysis.md) | Click Control-free baselineがTHE-CAPTIONより軽い主因をリポジトリ / ケースのcontext量差として分離した分析 |
| [`click-c81-medium-residual-analysis.md`](click-c81-medium-residual-analysis.md) | Click C81 Mediumの残余経路をpaired差で再評価し、F01の悪化は非再現、F04 elapsed増加は再現性ありと判定した分析 |
| [`click-c81-full-portability-design.md`](click-c81-full-portability-design.md) | THE-CAPTION C81全文をClick root 1 targetへ改変なく水平適用する比較設計（外部妥当性の検証） |
| [`click-c125-full-portability-design.md`](click-c125-full-portability-design.md) | 同様にC125全文をClickへ水平適用し、Click Standard14 r2を各case`N=5`で実施する設計 |
| [`click-c316-portability-design.md`](click-c316-portability-design.md) | THE-CAPTIONでリリースしたC316をClickのrootへ改変なく置き、Click Standard14 r4をSonnet 5.5 lowで制御なしと比べる設計 |
| [`claude-instruction-cache-parity-design.md`](claude-instruction-cache-parity-design.md) | Claude Codeの計測で、root `CLAUDE.md`を読み込む条件と読み込まない条件の最初のリクエストのキャッシュの偏りを、制御なしにも指示を含まない1文の`CLAUDE.md`を置いて揃える比較方法 |
| [`click-c81-repository-authority-standard14-r2-design.md`](click-c81-repository-authority-standard14-r2-design.md) | C81全文のみと、C81全文＋Click repository authorityを`click-standard14-r2`で比較する設計 |
| [`click-repository-authority-availability-design.md`](click-repository-authority-availability-design.md) | repository authorityの可用性差を、THE-CAPTIONで差が出たF10と同じ観点でClickへ移す比較設計 |
| [`click-repository-subagents-comparison-design.md`](click-repository-subagents-comparison-design.md) | Clickの階層別repository instructionの影響を、root制御プロンプトと分離して確認する比較設計 |
| [`delegation-cost-control-redesign.md`](delegation-cost-control-redesign.md) | ワーカー起動自体を失敗条件にせず、実行全体を3 KPIで判定するコスト判定・制御の再設計 |
| [`planning-first-route-diagnostic.md`](planning-first-route-diagnostic.md) | planning-first経路のrun別補助記録。ワーカー数の採点ではなくKPI差の説明に使う |
| [`sealed-execution-wave-design.md`](sealed-execution-wave-design.md) | 中間resultをmodelへ配送しないexecutor境界の第1版設計（`sealed_execution_wave.py`） |
| [`success-silent-delivery-design.md`](success-silent-delivery-design.md) | deterministicな成功resultだけをmodelへ配送しない`success-delivery/v1`第1版設計 |
| [`pytest-allowlist-success-delivery-design.md`](pytest-allowlist-success-delivery-design.md) | 成功出力の大半を占めるpytest系だけをexact argv boundなwrapper対象とする`success-delivery/v2`設計 |

## 8. historical handoff／superseded interpretation

- [C280へC147の制御をまとまりで移植する検討r1](c280-c147-control-group-transfer-study-r1.md)：当時の文案を保存。[再判定r2](c280-c147-control-group-transfer-reassessment-r2.md)により、単一呼び出しを必要な受け渡し経路とした設計判断は撤回。

- [STD14の開始履歴を保持する素材別版の実装方針 第1版](standard14-dedicated-stage8-material-revision-plan-r1.md)：未実装の修正案。全体計画第2版で自動実装を取り下げた。

内容は当時の記録として保持する。現行設計・現行値として読まない。各文書の冒頭バナーが位置づけを示す。

| 文書 | 位置づけ |
|---|---|
| [`candidate5-token-efficiency-direction.md`](candidate5-token-efficiency-direction.md) | root-only token由来の旧解釈。現行値はall-agent再集計へ置換済み |
| [`candidate6-candidate8-efficiency-investigation.md`](candidate6-candidate8-efficiency-investigation.md) | root-only token由来の調査履歴。現行値はall-agent再集計を参照 |
| [`candidate71-spec-audit-handoff.md`](candidate71-spec-audit-handoff.md) | C71 `SPEC`監査の完了済みhandoff。監査結果は`candidate71-control-abstraction-analysis.md`へ統合済み |
| [`prompt-control-review-handoff.md`](prompt-control-review-handoff.md) | C35〜C40時点の制御見直しの引き継ぎ記録。当時のbranch・HEAD・未commit差分を含む |
| [`sa-routing-condition-extraction.md`](sa-routing-condition-extraction.md) | candidate2設計の出発点となった`design_input`。その後の系譜は大きく進行 |
| [`prechange-information-sealed-repair-contract-spec.md`](prechange-information-sealed-repair-contract-spec.md) | 修正の要否と修正後条件を変更前レビューで決める旧仕様。C167〜C169の不通過を経て破棄し、現行設計へ継承しない |
| [`prechange-information-sealed-repair-contract-design-audit.md`](prechange-information-sealed-repair-contract-design-audit.md) | 破棄済み旧修正契約仕様に対する当時の設計監査 |
| [`prechange-information-sealed-repair-contract-targeted-evaluation-design.md`](prechange-information-sealed-repair-contract-targeted-evaluation-design.md) | 破棄済み旧修正契約系列のtargeted評価設計。現行設計の試験へ流用しない |
| [`review-control-reconstruction-responsibility-design.md`](review-control-reconstruction-responsibility-design.md) | Candidate192後に`DISPATCH_TRANSITION`を加えた固定M2設計。Candidate193で十分性反例が成立したため、現在設計として使わず末尾の後続注記と再開M1を参照 |
| [`review-control-reconstruction-direction-review.md`](review-control-reconstruction-direction-review.md) | Candidate192後の発行遷移についてblocking counterexample 0件とした固定M3記録。Candidate193で見落としが実測されたため、末尾の訂正と再開M1を参照 |
| [`candidate167-prechange-repair-contract-admission-design.md`](candidate167-prechange-repair-contract-admission-design.md) | 旧修正契約系列の履歴Candidate。targetedはScore `4 / 1 = 21 / 14`で停止 |
| [`candidate168-repair-evidence-burden-design.md`](candidate168-repair-evidence-burden-design.md) | 旧修正契約系列の履歴Candidate。targetedはScore `4 / 1 = 29 / 6`で停止 |
| [`candidate169-repair-decision-evidence-closure-design.md`](candidate169-repair-decision-evidence-closure-design.md) | 旧修正契約系列の履歴Candidate。targetedはScore `4 / 1 = 30 / 5`で停止 |
- [一般チャットAI採点pilot attempt r1の結果](general-chat-ai-panel-pilot-attempt-r1-result.md)
- [一般チャットAI採点pilot attempt r2の結果](general-chat-ai-panel-pilot-attempt-r2-result.md)
- [一般チャットAI panel adjudication r1の結果](general-chat-ai-panel-adjudication-r1-result.md)
- [一般チャットsemantic grader閾値統治 判断票 r1](general-chat-semantic-threshold-governance-decision-input-r1.md)
- [一般チャットsemantic grader risk policy r1](general-chat-semantic-grader-risk-policy-r1.md)
- [一般チャットsemantic grader threshold decision r1](general-chat-semantic-grader-threshold-decision-r1.md)

- [Astra Free：旧A01と小規模版の各N20結果](../evaluations/targets/compact-repository-control/results/free-astra6-reasoning-latent-mode-code-r2-n20_2026-10-01.md)：旧Low20件の停止に対し、小規模版Lowは停止1件。動作分類、費用、CLIと並列の条件差を記録。

- [STD14専用素材の工程2実装・局所検証記録](standard14-dedicated-stage2-r1.md): 全14件の固定成果、検証証拠と工程3へ渡す未確認条件。

- [STD14専用素材の工程2継続記録](standard14-dedicated-stage2-continuation-r2.md): 採点接続の実装・全14件の局所検証と、旧Node同一性の証拠不足を記録。

- [STD14専用素材の工程2完了記録 第3版](standard14-dedicated-stage2-completion-r3.md)：Node条件の解釈訂正、依存固定、全14件の局所受入と工程3への引き継ぎ。

- [STD14専用素材の工程2修正記録 第4版](standard14-dedicated-stage2-repair-r4.md)：工程3で返された4件の採点不備の修正・局所検証・再判定への引き継ぎ。

- [STD14専用素材の工程2追加修正記録 第5版](standard14-dedicated-stage2-repair-r5.md)：属性付きHTMLの受理、主要成果と維持条件・検証不足の区別、再判定への引き継ぎ。

- [STD14専用素材の工程2追加修正記録 第6版](standard14-dedicated-stage2-repair-r6.md)：F03の未修復と部分修復の分類、返却検査の保持、再判定への引き継ぎ。
