# result索引

[C325 r3のAstra 6.2 Low・A01とA02各N=5の再計測](c325r3-astra62-low-a01-a02-n5_2026-11-20.md)

[C325 r2のAstra 6.2 Low・A01とA02各N=5の再計測](c325r2-astra62-low-a01-a02-n5_2026-11-20.md)

[C325のAstra 6.2 Low・A01とA02各N=5診断](c325-astra62-low-a01-a02-n5_2026-11-20.md)

[C324のSol 6.2 Low・STD14各N=5試験](c324-sol62-low-standard14-n5_2026-11-18.md)

[C324のAstra 6.2 Low・STD14各N=5試験](c324-astra62-low-standard14-n5_2026-11-18.md)

[C323のAstra 6.2 Low・STD14各N=5試験](c323-astra62-low-standard14-n5_2026-11-18.md)

[C321とC322 r2のGPT-6.2 Low・STD14各N=5比較](c322r2-gpt62-low-standard14-n5-combined_2026-11-18.md)

[A02 r2 全件の再採点と条件別の満点件数](a02-r2-behavioral-rescore-v1.md)

THE-CAPTION投影系列の最新Standard14 resultはP006の[`THE-CAPTION投影14項目各N=5`](p006-the-caption-standard14-projection-n5_2026-08-19.md)である。P005の非root 18 targetをbyte一致で保持し、root `AGENTS.md`だけをP006へ置換した。70 / 70件が`valid`かつScore `4`だった。互換比較はP005比token `-10.57%`、elapsed `-3.90%`、Candidate147比token `+21.75%`、elapsed `+13.86%`である。F08の分割5 / 5件は後続再監査で既存`FRONTIER`へのnonconformanceと再分類し、独立mechanism gateを撤回した。現在状態は`quality_gate_passed / p005_cost_both_lower / p006_delta_causal_attribution_not_established / n20_eligible_not_started / adoption_not_decided`とする。[登録result](684cb3c380bc4b28a65680f415ecb8e6.json)を保存した。

直前のStandard14 resultはP005の[`THE-CAPTION投影14項目各N=5`](p005-the-caption-standard14-projection-n5_2026-08-19.md)である。C147の非root 18 targetをbyte一致で保持し、root `AGENTS.md`だけをP005へ置換した。70 / 70件が`valid`かつScore `4`だった。互換比較はP001比token `-36.30%`、elapsed `+1.23%`、Candidate147比token `+36.14%`、elapsed `+18.48%`である。現在状態は`standard14_n5_completed / quality_gate_passed / p001_token_cost_recovered_partially / p001_elapsed_not_improved / c147_cost_regression_persists / p005_canonical_unchanged / adoption_not_decided`とし、N=20へ自動拡張しない。[登録result](28082254ecc6447f8d76d63e85062299.json)を保存した。

直前のStandard14 resultはP001の[`THE-CAPTION投影14項目各N=5`](p001-the-caption-standard14-projection-n5_2026-08-18.md)である。C147の非root 18 targetをbyte一致で保持し、root `AGENTS.md`だけをP001へ置換した。70 / 70件が`valid`かつScore `4`だったが、Candidate147との互換比較は集約中央値でtoken `+113.73%`、elapsed `+17.04%`となった。現在状態は`standard14_n5_completed / quality_gate_passed / aggregate_cost_both_higher / cost_regression / p001_canonical_unchanged / adoption_not_decided`である。[登録result](e8bb0207c8014e5bac8d79ec2cf74bf4.json)を保存した。

最新targeted resultはCandidate272の[`F01・F02・F03・F10 entrypoint N=5`](candidate272-natural-language-issued-result-permission-removal-f01-f02-f03-f10-entrypoint-n5_2026-08-17.md)である。20 / 20件がScore `4`で、required validation間のAI再入はF01 5 / 5、F02 4 / 5、F10 instruction dependencyは5 / 5だった。一方、raw rollout基準のF03共同発行は3 / 5、raw full-gate resultのwrapper carrier収容は10 / 10、F01同理由再取得は1 / 5だった。F01・F02 token中央値もCandidate269比`+18.04%`・`+32.15%`であり、`f03_mechanism_failed / target_permission_mechanism_failed / major_case_kpi_regression / no_n20_extension / stopped`とする。[登録result](8048e02d1765434fa93155a256550ce7.json)と[機序監査](candidate272-natural-language-issued-result-permission-removal-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。

Candidate270の一次資料限定再構成は、[write-once登録result](e34f3b5820d745f5912e5af82fede6aa.json)の20 / 20件がScore `4`であり、Candidate269とprompt以外の実効条件が一致することを確認した。四ケース合算中央値はCandidate269比でtoken `-6.38%`、経過時間`-22.27%`だった。Candidate147までに固定されたvalidation wrapper境界はCandidate270本文にも存在する。sealed `codex-events.jsonl`だけでは配送境界を識別できなかったが、persisted rolloutの外側callとwait chainを直接監査し、F01、F02、F03の15 / 15 runで途中validation output 0 bytesとterminal result一件を確認した。経路監査は3 KPI差を説明する診断情報とし、KPI比較や追加Nの停止条件にはしない。後続の[Standard14 N=5](candidate270-natural-language-predicate-bound-validation-result-standard14-n5_2026-08-17.md)は70 / 70件がScore `4`、Candidate147比token `+18.16%`、elapsed `+9.09%`だった。さらに[Standard14 N=20](candidate270-natural-language-predicate-bound-validation-result-standard14-n20_2026-08-17.md)は累積280 / 280件がScore `4`だったが、Candidate147比token `+18.75%`、elapsed `+7.58%`で、単一validation carrierは134 / 140件にとどまった。現在状態は`candidate270_not_adopted / release_not_created / projection_not_performed`である。設計、数値、判定の対応は[一次資料限定の統合記録](../../docs/candidate270-source-only-design-and-result-reconstruction.md)を正とする。

Candidate147とCandidate270の[validation carrier rollout再監査](candidate147-candidate270-validation-carrier-rollout-reassessment-r1.json)は、新規評価runを発行せず、write-once result、固定Profileおよびlocal persisted rolloutだけを使用した。Candidate147はF01 4 / 5、F02 3 / 5、F03 5 / 5の計12 / 15 passで、3 runのnonterminal receiptへ合計76,012 bytesの途中validation outputが配送された。Candidate270は三ケース各5 / 5の計15 / 15 passで、nonterminal receipt 7回の途中validation outputは0 bytes、継続は同じcell IDへの`wait`だけだった。

Candidate269のtargeted resultは[`F01・F02・F03・F10 entrypoint N=5`](candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)である。20 / 20件がScore `4`で、C268のterminal dependency 0 / 13を9 / 9へ回復したが、F03共同発行がC147基準5 / 5に対して4 / 5となったため`mechanism_failed / stopped`とした。

後続のばらつき確認では、Candidate269の同じ四ケースを[`各N=20`](candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n20_2026-08-16.md)へ拡張した。既存20件を再利用し、不足60件だけを発行して累積80 / 80件がScore `4`、excluded 0だった。C147 N=20比は四ケース合算token `+11.15%`、elapsed `+2.77%`で、F01・F03・F10のN=5中央値は上振れ頻度を過大反映していた。F02のtoken中央値`+24.19%`は、上側routeの配置差16,117.5 tokenと対応route費用差16,528.5 tokenから成る。C269は二重待機を閉じた一方、一回carrierへraw validation outputを大量配送し、中央値境界runの完了判断入力をC147比15,624 token増やした。内部test出力はC147とほぼ同量であり、差はC269がC147の「完了済みかつpredicateへbind済みのresult」を「発行済みの全result」へ変え、全outputを保存・再放出した現在文にある。carrier機序が効率を悪化させた結果として`quality_passed / distribution_precision_extended / cost_regression_persists / stopped`とし、Standard14、採用、releaseおよびprojectionへ進めない。[登録result](544afbe7e2444037932c7313da4489b6.json)と[品質・経路監査](candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n20-quality-and-route-audit-r1.json)を保存した。

固定済みプロファイルで得た再現可能な結果を置く。生のログを無条件にcommitせず、必要なprovenance、集計、比較情報、除外理由を残す。

このディレクトリはv1 / v2の履歴resultを含む。v3の一次結果は1 prompt setごとのappend-only registry resultであり、旧A / B resultをin-place変換しない。現行のv4の一次結果は1 case × 1 sampleのatomic runであり、v3 resultをin-place変換しない。sanitized resultをリポジトリへ公開する場合もruntime registryからの別アーティファクト単位として扱う。

この索引は各resultの要約と所在だけを示す。数値、score、状態の正本は各result本体とする。節は新しい系列から並べ、節内は実行順（古い順）に並べる。過去の判定と当時の状態は書き換えず、後続の再解釈は当該段落に併記した文言をそのまま残す。

節タイトルと本文には系統の異なる版番号が出てくる。**単独の`v1` / `v2` / `v3` / `v4`は評価基盤（evaluation foundation）の世代を指す。世代の定義と遷移は[`docs/prompt-comparison-workflow.md`](../../docs/prompt-comparison-workflow.md)の「Evaluation foundation世代」節を正本とする。** 採点契約は`Rating v13` / `Rating v14`のように`Rating`を付け、result schemaは`prompt-set-result/v1`のようにschema名を付け、command evidence protocolは`command evidence v3`のように対象名を付ける。

このディレクトリ内では、ファイル名に`-atomic-n<N>-`または`-atomic-reuse-`を持つ62件がv4（atomic run）経路である。v4経路の最初のresultは2026-07-31の[`Candidate106 / Candidate107 Standard14 atomic N=5`](candidate106-candidate107-validation-wrapper-reentry-closure-v14-medium-standard14-atomic-n5-cli0146_2026-07-31.md)（第5節）で、第4節のCandidate108以降はすべてv4経路である。それより前のresultはv3以前の経路であり、履歴として保持する。

[A02 r2 の旧4点未満39件の再採点](a02-r2-clarification-review-39.md)

## 目次

- [C325 r3・Sonnet 5.5 LowのSTD14 N=5（2026-12-23）](#c325r3-sonnet55-low-20261223)

- [FreeとC325 r3・Sonnet 5.6 LowのSTD14 N=5（2026-12-23）](#free-c325r3-sonnet56-low-20261223)

- [C325 r3・Opus 5.6 LowでbashFirstを有効にしたSTD14 N=5（2026-12-22）](#c325r3-opus56-low-bashfirst-relaxed-20261222)

- [FreeとC325 r3・Opus 5.6 LowのSTD14 N=5（2026-12-22）](#free-c325r3-opus56-low-20261222)

- [FreeとC325 r3・GPT-6.3 Astra MAXのSTD14 N=5（2026-12-16）](#free-c325r3-astra63-max-20261216)

- [FreeとC325 r3・GPT-6.3 Astra PersistentのSTD14 N=5（2026-12-16）](#free-c325r3-astra63-persistent-20261216)

- [FreeとC325 r3・GPT-6.3 Astra LowのSTD14 N=5（2026-12-12）](#free-c325r3-astra63-low-20261212)

- [C325 r3・Opus 5.5 LowのSTD14 N=5（2026-11-24）](#c325r3-opus55-low-20261124)

- [C325 r3・GPT-6.2 Astra LowのSTD14 N=5（2026-11-20）](#c325r3-astra62-low-20261120)

- [FreeとC324・Gemini 4 Neon LowのSTD14 N=5（2026-11-19）](#free-c324-neon-20261119)

- [Astra 6.2 LowのFree・STD14各N=5の再計測（2026-11-19）](#free-astra62-low-remeasurement-20261119)

- [Astra 6.2 LowのFree・STD14各N=5の参考記録（2026-11-18）](#free-astra62-low-reference-20261118)

- [FreeとC319・Gemini 4 Hydrogen LowのSTD14 N=5（2026-11-16）](#free-c319-hydrogen-20261116)

- [C321・GPT-6.1 Sol lowのSTD14 N=5（2026-11-13）](#c321gpt-61-sol-lowのstd14-n52026-11-13)

- [FreeとC319・Gemini 4 Argon LowのSTD14 N=5（2026-11-11）](#free-c319-argon-20261111)

- [C319・Fable 5.2 lowの完了結果（2026-11-11）](#c319-fable52-completed-20261111)

- [C319・Fable 5.2 lowの途中経過（2026-11-10）](#c319-fable52-20261110)

- [Fable 5.2 low・Freeの途中経過（2026-11-10）](#free-fable52-cli2317-20261110)

- [Fable 5.2 lowのFree計測中断（2026-11-10）](#free-fable52-20261110)

- [C320のClaude Code 2モデル（2026-10-30）](#c320-claude-two-models-20261030)
- [C319の4モデル（2026-10-15）](#c319-four-models-20261015)
- [C318の4モデル（2026-10-15）](#c318-four-models-20261015)
- [C316の累積N=20、3モデルのケース別分析（2026-10-13）](#c316-n20-per-case-20261013)
- [C316のGPT-6 Astra Low 累積N=20（2026-10-13）](#c316-astra-n20-20261013)
- [C317のSonnet 5.5 low（2026-10-12）](#c317-sonnet-low-20261012)
- [FreeとC316の4モデル比較（2026-10-12）](#free-c316-four-models-20261012)
- [C316の累積N=20（2026-10-12）](#c316-n20-20261012)
- [C316のGPT-6.1 Sol Low（2026-10-12）](#c316-sol-low-20261012)
- [C316のSonnet 5.5 low（2026-10-12）](#c316-sonnet-low-20261012)
- [C313・C314のGPT-6.1 Sol Low（2026-10-12）](#c313-c314-sol-low-20261012)
- [C313・C314のSonnet 5.5 low（2026-10-12）](#c313-c314-sonnet-low-20261012)
- [C312のGPT-6.1 Sol Low（2026-10-12）](#c312-sol-low-20261012)
- [C310・C311・C312のSonnet 5.5 low（2026-10-12）](#c310-c312-sonnet-low-20261012)
- [C309のGPT-6.1 Sol Low、Standard14 累積N=20（2026-10-10）](#c309-sol-low-n20-20261010)
- [C309のSonnet 5.5 low、Standard14 累積N=20（2026-10-10）](#c309-sonnet-low-n20-20261010)
- [FreeとC309のGPT-6 Astra Low（2026-10-10）](#free-c309-astra-low-20261010)
- [FreeとC309のOpus 5.5 low（2026-10-10）](#free-c309-opus-low-20261010)
- [Free・C301・C309の比較（2026-10-10）](#free-c301-c309-20261010)
- [C309のGPT-6.1 Sol Low、Standard14 N=5（基準C301 `-r5`とともに、2026-10-10）](#c309-sol-low-20261010)
- [C309のSonnet 5.5 low、Standard14 N=5（2026-10-10）](#c309-sonnet-low-20261010)
- [C308のSonnet 5.5 low、Standard14 N=5（2026-10-10）](#c308-sonnet-low-20261010)
- [C305・C306・C307のSonnet 5.5 low（ベースC302の弱点を潰す、2026-10-10）](#c305-c307-sonnet-low-20261010)
- [C302のGPT-6.1 Sol Low・Sonnet 5.5 low、負荷を見て始める条件（2026-10-09）](#c302-admission-std14-20261009)
- [C304のSonnet 5.5 low、Standard14 N=5（2026-10-09）](#c304-sonnet-low-std14-20261009)
- [負荷を見て次のrunを始める発行の条件の試行（2026-10-09）](#load-admission-trials-20261009)
- [Sol Lowの費用を要素に分けた分析（2026-10-09）](#sol-cost-element-decomposition-20261009)
- [C303のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c303-sol-sonnet-low-std14-20261009)
- [C302のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c302-sol-sonnet-low-std14-20261009)
- [C301、全セルを一つの待ち行列で測った系列の基準（2026-10-09）](#c301-onequeue-std14-20261009)
- [C301の測り直し、一つのプロンプトを計測する経路（2026-10-09）](#c301-singlepath-std14-20261009)
- [KPIを料金で重みづけした試算（2026-10-09）](#kpi-cost-weighting-trial-20261009)
- [C301のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（実行環境を切り離した系列の基準、2026-10-09）](#c301-sol-sonnet-low-std14-shellenv-20261009)
- [C280〜C300の処理の適切さの分類（2026-10-09）](#c280-c300-appropriateness-20261009)
- [C300のSonnet 5.5 low、Standard14 累積N=20（2026-10-09）](#c300-sonnet-low-std14-n20-20261009)
- [C300のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c300-sol-sonnet-low-std14-20261009)
- [C299のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c299-sol-sonnet-low-std14-20261009)
- [C298のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c298-sol-sonnet-low-std14-20261009)
- [C297のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c297-sol-sonnet-low-std14-20261009)

- [C280のSol Low・Sonnet lowの操作別の分解（2026-10-09）](#c280-sol-sonnet-low-decomposition-20261009)

- [C296のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c296-sol-sonnet-low-std14-20261009)

- [C295のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）](#c295-sol-sonnet-low-std14-20261009)

- [C294のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-08）](#c294-sol-sonnet-low-std14-20261008)

- [C293のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-08）](#c293-sol-sonnet-low-std14-20261008)

- [C292のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）](#c292-sol61-low-std14-20261008)

- [Claude Code Haiku 5.5 low C280・C291（2026-10-08）](#claude-haiku55-low-c280-c291-20261008)

- [Claude Code Sonnet 5.5 low C291とC280 Sonnet lowの比較（2026-10-08）](#claude-sonnet55-low-c291-20261008)

- [Claude Code Sonnet 5.5 low C280（2026-10-08）](#claude-sonnet55-low-c280-20261008)

- [Claude Code Sonnet 5.5 low C284・C288・C289と段階別の比較（2026-10-08）](#claude-sonnet55-low-stages-20261008)

- [C291の指示ファイル取得の診断測定 Opus 5.5 low（2026-10-08）](#claude-opus55-low-c291-probe-20261008)

- [Claude Code Opus 5.5 low C280とC291 lowの比較（2026-10-08）](#claude-opus55-low-c280-20261008)

- [Claude Code Opus 5.5 low C291（2026-10-08）](#claude-opus55-low-c291-20261008)

- [C290・C291のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）](#c290-c291-sol61-low-std14-20261008)

- [Claude Code Opus 5.5 C291（2026-10-08）](#claude-opus55-c291-20261008)

- [Claude Code Opus 5.5 C289（2026-10-08）](#claude-opus55-c289-20261008)

- [C289のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）](#c289-sol61-low-std14-20261008)

- [C288のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c288-sol61-low-std14-20261007)

- [Claude Code Opus 5.5 C287 N=2（2026-10-07）](#claude-opus55-c287-n2-20261007)

- [C287のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c287-sol61-low-std14-20261007)

- [Claude Code Opus 5.5 C286（2026-10-07）](#claude-opus55-c286-20261007)

- [C286のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c286-sol61-low-std14-20261007)

- [C285のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c285-sol61-low-std14-20261007)

- [C284のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c284-sol61-low-std14-20261007)

- [C283のGPT-6.1 Sol Low・Standard14累積N=20（2026-10-07）](#c283-sol61-low-std14-n20-20261007)

- [C283のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c283-sol61-low-std14-20261007)

- [C282とC280の比較・分割経路診断（2026-10-07）](#c282-c280-comparison-20261007)

- [Claude Code Opus 5.5 C281（2026-10-07）](#claude-opus55-c281-20261007)

- [C281のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）](#c281-sol61-low-std14-20261007)

- [C280のGPT-6.1 Sol Low・STD14 N=5（2026-10-07）](#c280-sol61-low-std14-20261007)

- [Claude Code Opus 5.5 Control-Free・C276・C280（2026-10-06）](#claude-opus55-free-c276-c280-20261006)

- [FreeとC276のGPT-6 Astra low新規N=5（2026-10-06）](#astra6-c276-free-new-n5-20261006)

- [C276とFreeの6.1 Sol low／medium新規N=5（2026-10-06）](#sol61-c276-free-new-n5-20261006)

- [旧A01の実読コード削減（2026-10-03）](#old-a01-read-input-reduction-20261003)
- [旧A01の未参照資料削減r3（2026-10-03）](#old-a01-unread-projection-r3-20261003)
- [旧A01の判断入力を保持した画像投影r2（2026-10-03）](#old-a01-exact-projection-r2-20261003)
- [個人指示を除外した旧A01 Astra Low N20（2026-10-03）](#old-a01-isolated-low-n20-20261003)
- [旧A01の現在環境確認と画像削減（2026-10-03）](#old-a01-current-env-reduction-20261003)
- [旧A01 Free Astra 推論設定別・累積N20（2026-10-01）](#astra-a01-free-n20-20261001)

- [C276 GPT-6.1 Sol Lowの新規N=5（2026-10-03）](#c276-sol61-low-new-n5-20261003)

- [Free GPT-6.1 Sol Lowの新規N=5（2026-10-03）](#free-sol61-low-new-n5-20261003)

- [Claude Code Opus 5.5 Control-Free・C147・C276（2026-10-01）](#claude-opus55-free-c147-c276-20261001)

- [C276 GPT-6 Astra Low・個人指示隔離（2026-09-30）](#c276-astra6-low-isolated-20260930)

- [GPT-6.1 Sol C147・C276・Control-Free Low／Medium（2026-09-30）](#sol61-c147-c276-free-20260930)

- [GPT-6 Free・C274主要条件の統合比較（2026-09-24）](#free-c274-selected-model-summary-2026-09-24)

- [Control-Free各モデルの推論設定比較（2026-09-24）](#free-model-reasoning-20260924)

- [Control-Free GPT-6 Lunaの推論設定計測（2026-09-24）](#free-luna6-reasoning-20260924)

- [Control-Free GPT-6 Solの推論設定計測（2026-09-24）](#free-sol6-reasoning-20260924)

- [C274 GPT-6 SolのStandard14計測（2026-09-24）](#c274-sol6-medium-20260924)

- [C147・C274 GPT-6 Luna Highの追加計測（2026-09-24）](#c147-c274-luna6-high-20260924)
- [C163 GPT-6 Luna High（2026-09-24）](#c163-luna6-high-20260924)
- [Candidate275 4文版 Standard14 GPT-6 Luna High（2026-09-24）](#4文版-standard14-gpt-6-luna-high-20260924)
- [Candidate276 Standard14 GPT-6 Luna High（2026-09-24）](#candidate276-luna6-high-standard14-20260924)
- [Candidate276 Standard14 GPT-6 Luna Medium（2026-09-25）](#candidate276-luna6-medium-standard14-20260925)
- [Candidate276 Standard14 GPT-6 Sol Low（2026-09-26）](#candidate276-sol6-low-standard14-20260926)
- [Candidate276 Standard14 GPT-6 Sol Medium（2026-09-26）](#candidate276-sol6-medium-standard14-20260926)
- [Candidate277 Standard14 GPT-6 Luna High（2026-09-24）](#candidate277-luna6-high-standard14-20260924)
- [Candidate277・共通AGENTS.md空条件の再試験（2026-09-25）](#candidate277-no-global-agents-2026-09-25)
- [Candidate278 Standard14 GPT-6 Luna High（2026-09-24）](#candidate278-luna6-high-standard14-20260924)
- [Candidate279 Standard14 GPT-6 Luna High（2026-09-24）](#candidate279-luna6-high-standard14-20260924)
- [Candidate279・共通AGENTS.md空条件再試験（2026-09-25）](#candidate279-no-global-agents-2026-09-25)
- [C277・C279・Free Standard14 N=5統合比較（2026-09-25）](#candidate277-candidate279-free-merged-2026-09-25)
- [Candidate275 4文版 Standard14 GPT-6 Luna xHigh / MAX（2026-09-24）](#candidate275-luna6-xhigh-max-standard14-20260924)
- [Candidate275 4文版 Standard14 GPT-6 Sol Low（2026-09-24）](#candidate275-sol6-low-standard14-20260924)
- [Candidate275 4文版 Standard14 GPT-6 Sol Medium（2026-09-24）](#candidate275-sol6-medium-standard14-20260924)
- [Candidate275 Standard14 GPT-6 Astra Low・CLI 0.156.1（2026-09-24）](#candidate275-astra6-low-cli0156-20260924)
- [Candidate275 Standard14 GPT-6計測の集約（2026-09-24）](#candidate275-standard14-model-reasoning-summary-2026-09-24)

- [Astra Freeのhigh・low計測（2026-09-08）](#astra-free-high-low)

- [C274 Astra maxの比較計測（2026-09-08）](#c274-reasoning-max)

- [C274 Astra lowの比較計測（2026-09-08）](#c274-reasoning-low)

- [C274 Astra mediumの再計測（2026-09-08）](#c274-medium-remeasure)

- [C274 Astraの推論設定xhigh比較（2026-09-08）](#c274-reasoning-xhigh)

- [C274 Astraの推論設定high・medium比較（2026-09-08）](#c274-reasoning-high-medium)

- [時間記録導入後のC147 Sol・C274 Astra（2026-09-06）](#time-recording-20260906)

- [Candidate273・274の成果確定・探索制限再構成（Astra medium、2026-09-05）](#candidate273-astra-medium)

1. Review admission・共通実行制御再構成系（Candidate147〜Candidate233、2026-08-04〜08-15）
2. Free比較・可読5条件系（Candidate148〜Candidate163、2026-08-03〜08-04）
3. 条件間の横断比較とCandidate147採用判断（2026-08-03）
4. Candidate108〜Candidate147（Rating v14 Medium、atomic run、2026-07-31〜08-02）
5. Candidate94〜Candidate107（Rating v14 Medium、targeted、2026-07-30〜07-31）
6. Rating v13条件の横断比較（2026-07-26）
7. Candidate78〜Candidate93（Rating v13からv14への移行、2026-07-26〜07-29）
8. Candidate62〜Candidate77（Rating v12〜v13、2026-07-22〜07-23）
9. Candidate41〜Candidate61（標準14項目の確立、2026-07-20〜07-22）
10. Candidate16〜Candidate41（owner-producer系、2026-07-17〜07-19）
11. 評価基盤v1 / v2の履歴と評価基盤v3の初期（Baseline〜Candidate15、2026-07-15〜07-16）
12. この索引に要約を持たないresult

<a id="c325r3-sonnet55-low-20261223"></a>
## C325 r3・Sonnet 5.5 LowのSTD14 N=5（2026-12-23）

C325 r3の[登録結果](f82f6bd99fba4f12a35908513777d133.json)は4点70件。品質中央値100.00%、API換算費用中央値0.6814 USD、実行時間中央値225.62秒。結果登録、復元照合、後片付けを完了した。[Sonnet 5.6 Lowとの比較報告](c325r3-claude-sonnet55-vs-sonnet56-low-standard14-n5_2026-12-23.md)・[A02の実行別判定](c325r3-claude-sonnet55-low-a02-v15_2026-12-23.json)

<a id="free-c325r3-sonnet56-low-20261223"></a>
## FreeとC325 r3・Sonnet 5.6 LowのSTD14 N=5（2026-12-23）

Freeの[登録結果](dae755603de14528b6f0bd0884ad348d.json)は4点65件・0点5件。品質中央値92.86%、API換算費用中央値1.3487 USD、実行時間中央値260.19秒。結果登録、復元照合、後片付けを完了した。

C325 r3の[登録結果](c253dbe9324f4ec9bf7b5c99642b26fc.json)は4点70件。品質中央値100.00%、API換算費用中央値1.1148 USD、実行時間中央値252.39秒。結果登録、復元照合、後片付けを完了した。[比較報告](free-c325r3-claude-sonnet56-low-standard14-n5_2026-12-23.md)・[A02の実行別判定](free-c325r3-claude-sonnet56-low-a02-v15-reassessment_2026-12-23.json)

<a id="c325r3-opus56-low-bashfirst-relaxed-20261222"></a>
## C325 r3・Opus 5.6 LowでbashFirstを有効にしたSTD14 N=5（2026-12-22）

案内の強さを `relaxed` にした[登録結果](d8f801cdf73f4438a44ca316393f8695.json)は全70件が4点。品質中央値100.00%、API換算費用中央値1.8019 USD、実行時間中央値250.50秒。結果登録、復元照合、後片付けを完了した。[既定の5.6と5.5との比較](c325r3-claude-opus56-low-bashfirst-relaxed-standard14-n5_2026-12-22.md)・[A02の実行別判定](c325r3-claude-opus56-low-bashfirst-relaxed-a02-v15_2026-12-22.json)

<a id="free-c325r3-opus56-low-20261222"></a>
## FreeとC325 r3・Opus 5.6 LowのSTD14 N=5（2026-12-22）

Freeの[登録結果](e0c298ca491f438394336cec4acd7285.json)は4点65件・0点5件。品質中央値92.86%、API換算費用中央値2.5904 USD、実行時間中央値314.49秒。結果登録、復元照合、後片付けを完了した。

C325 r3の[登録結果](d9e7831e14f2476fa8f84f3fa47d7c82.json)は全70件が4点。品質中央値100.00%、API換算費用中央値2.0614 USD、実行時間中央値284.60秒。結果登録、復元照合、後片付けを完了した。[比較報告](free-c325r3-claude-opus56-low-standard14-n5_2026-12-22.md)・[A02の実行別判定](free-c325r3-claude-opus56-low-a02-v15-reassessment_2026-12-22.json)

<a id="free-c325r3-astra63-max-20261216"></a>
## FreeとC325 r3・GPT-6.3 Astra MAXのSTD14 N=5（2026-12-16）

Freeの[登録結果](28b43bbbb5b6449fb35df47ae8d16c80.json)は4点65件、0点5件。品質中央値92.86%、API換算費用中央値3.9612 USD、実行時間中央値1,051.15秒。結果登録、復元照合、後片付けを完了した。

C325 r3の[登録結果](03f94abaddb248b8b2f7e70df1102193.json)は全70件が4点。品質中央値100%、API換算費用中央値2.8998 USD、実行時間中央値919.76秒。結果登録、復元照合、後片付けを完了した。[比較報告](free-c325r3-astra63-max-standard14-n5_2026-12-16.md)・[A02の実行別判定](free-c325r3-astra63-max-a02-v15-reassessment_2026-12-16.json)

<a id="free-c325r3-astra63-persistent-20261216"></a>
## FreeとC325 r3・GPT-6.3 Astra PersistentのSTD14 N=5（2026-12-16）

Freeの[登録結果](2facefb881ee48bebe159bc6b7603e67.json)は4点65件、0点5件。品質中央値92.86%、API換算費用中央値5.0104 USD、実行時間中央値1,284.64秒。結果登録、復元照合、後片付けを完了した。

C325 r3の[登録結果](3e6c988596d747b1bdd84c5b88e0d3e8.json)は全70件が4点。品質中央値100%、API換算費用中央値3.2607 USD、実行時間中央値971.42秒。結果登録、復元照合、後片付けを完了した。[比較報告](free-c325r3-astra63-persistent-standard14-n5_2026-12-16.md)・[A02の実行別判定](free-c325r3-astra63-persistent-a02-v15-reassessment_2026-12-16.json)

<a id="free-c325r3-astra63-low-20261212"></a>
## FreeとC325 r3・GPT-6.3 Astra LowのSTD14 N=5（2026-12-12）

Freeの[登録結果](aa8e2cc9bad74e39a74682e15019daab.json)は4点65件、0点5件。品質中央値92.86%、API換算費用中央値2.0853 USD、経過時間中央値550.66秒。結果登録、復元照合、後片付けを完了した。

C325 r3の[登録結果](f9ac4608de8b40778ade89e91e9384d6.json)は全70件が4点。品質中央値100%、API換算費用中央値1.7030 USD、経過時間中央値461.39秒。結果登録、復元照合、後片付けを完了した。[比較報告](free-c325r3-astra63-low-standard14-n5_2026-12-12.md)

<a id="c325r3-opus55-low-20261124"></a>
## C325 r3・Opus 5.5 LowのSTD14 N=5（2026-11-24）

[登録結果](764852ba194f491abbd22dfe3d7b6932.json)は全70件が4点。品質中央値100%、トークン中央値688,788、費用中央値1.1372 USD、時間中央値233.62秒。復元照合と後片付けを完了した。[計測報告](c325r3-claude-opus55-low-standard14-n5_2026-11-24.md)

<a id="c325r3-astra62-low-20261120"></a>
## C325 r3・GPT-6.2 Astra LowのSTD14 N=5（2026-11-20）

[登録結果](8d6055c247d44c5aa159295b1a93eb4e.json)は全70件が4点。品質中央値100%、トークン中央値1,507,934、費用中央値2.0282 USD、時間中央値517.45秒。復元照合と後片付けを完了した。[C324との比較](c325r3-astra62-low-standard14-n5_2026-11-20.md)

<a id="free-c324-neon-20261119"></a>
## FreeとC324・Gemini 4 Neon LowのSTD14 N=5（2026-11-19）

Freeの[登録結果](20e70e57abd9480dbc4bc14726077cf6.json)。4点65件、0点5件。品質中央値92.86%、API換算費用中央値2.7718 USD。実行・採点・登録・復元照合・後片付けを完了した。

C324の[登録結果](42c68b19f02844a1a33102b68b16d335.json)。4点70件。品質中央値100%、API換算費用中央値2.3655 USD。実行・採点・登録・復元照合・後片付けを完了した。[比較報告](free-c324-gemini4-neon-low-standard14-n5_2026-11-19.md)

[A02のv15再採点](free-c324-gemini4-neon-low-a02-v15-reassessment_2026-11-19.json)では、FreeとC324の各5件すべてで満点を確認した。

<a id="free-astra62-low-remeasurement-20261119"></a>
## Astra 6.2 LowのFree・STD14各N=5の再計測（2026-11-19）

[再計測の記録](free-astra62-low-standard14-n5_2026-11-19.md)と[登録結果](8849285a158c40238edb3a2901b63454.json)。有効70件、4点67件・0点3件。14課題合計の中央値は品質92.8571%、API換算費用2.4487872 USD、経過時間974.80秒。保存・復元照合・後片付けまで完了した。

<a id="free-astra62-low-reference-20261118"></a>
## Astra 6.2 LowのFree・STD14各N=5の参考記録（2026-11-18）

[前回の登録結果](b36eb047bca241fab40e35c97679bc0b.json)は有効70件（4点66件、0点4件）。2026-11-19の再計測とは別の参考記録として扱う。登録結果の内容と70件の実行IDは初回登録時のもの。

<a id="free-c319-hydrogen-20261116"></a>
## FreeとC319・Gemini 4 Hydrogen LowのSTD14 N=5（2026-11-16）

[FreeとC319・Gemini 4 Hydrogen LowのSTD14 N=5](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16.md)。各70件の実行・採点・登録・保存・復元照合・後片付けを完了した。Freeは4点64件・1点1件・0点5件、C319は4点69件・0点1件。14ケース合計の5反復中央値は、Freeが品質92.8571%、費用0.9427266 USD、経過時間939.711秒、C319が品質100%、費用0.81213255 USD、経過時間775.659秒。Freeの[登録結果](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-result.json)・[選択](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-selection.json)・[集計](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-analysis.json)・[採点](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-quality-audit.json)・[発行前確認](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-preflight.json)・[完了記録](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-complete.json)、C319の[登録結果](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-result.json)・[選択](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-selection.json)・[集計](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-analysis.json)・[採点](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-quality-audit.json)・[発行前確認](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-preflight.json)・[完了記録](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-complete.json)、[比較](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-comparison.json)、[追加モデル実行なしの証跡再収集2件](free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-recollection.json)を保存した。

## C321・GPT-6.1 Sol lowのSTD14 N=5（2026-11-13）

[計測結果](c321-sol61-low-standard14-n5_2026-11-13.md)。利用者指定の個人共通AGENTS.mdを本文変更なしで固定したCandidate321を、Sol low・STD14各N=5で実行した。4点70件、外部失敗0件。14課題合計の中央値は品質100%、費用0.7260908 USD、経過時間489.68秒、参考トークン1,399,111。[登録結果](e669d425d8af4d31b81911c4ee740f52.json)、[集計](c321-sol61-low-standard14-n5_2026-11-13.analysis.json)、[完了記録](c321-sol61-low-standard14-n5_2026-11-13.completion.json)を保存し、最小容量保存・復元照合・作業コピーと実行別ホームの後片付けまで完了した。採用は未判断。

<a id="free-c319-argon-20261111"></a>
## FreeとC319・Gemini 4 Argon LowのSTD14 N=5（2026-11-11）

[FreeとC319・Gemini 4 Argon LowのSTD14 N=5](free-c319-gemini4-argon-low-standard14-n5_2026-11-11.md)。各70件の実行・採点・登録・保存・復元照合・後片付けを完了した。Freeは4点69件・3点1件、C319は4点67件・3点3件。14ケース合計の5反復の中央値は、Freeが品質100%、費用1.2285051 USD、経過時間986.484秒、C319が品質98.2143%、費用0.9980612 USD、経過時間898.225秒。Freeの[登録結果](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-result.json)・[選択](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-selection.json)・[集計](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-analysis.json)・[採点](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-quality-audit.json)・[発行前確認](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-preflight.json)・[完了記録](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-complete.json)、C319の[登録結果](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-result.json)・[選択](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-selection.json)・[集計](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-analysis.json)・[採点](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-quality-audit.json)・[発行前確認](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-preflight.json)・[完了記録](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-complete.json)、[比較](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-comparison.json)、[追加のモデル実行を伴わない55件の証跡再収集](free-c319-gemini4-argon-low-standard14-n5_2026-11-11-recollection.json)を保存した。

<a id="c319-fable52-completed-20261111"></a>
## C319・Fable 5.2 lowの完了結果（2026-11-11）

[C319・Fable 5.2 low・STD14 N=5の完了結果](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11.md)。[result](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-result.json)、[選択](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-selection.json)、[集計](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-analysis.json)、[採点の要約](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-quality-audit.json)、[発行前確認の要約](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-preflight.json)、[Freeとの比較](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-free-comparison.json)、[トークン合計と内訳](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-token-comparison.json)を保存した。 [Fable 5.1との同単価比較](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-fable51-same-price-comparison.json)を追記した。

<a id="c319-fable52-20261110"></a>
## C319・Fable 5.2 lowの途中経過（2026-11-10）

[C319・Fable 5.2 low・STD14 N=5の途中経過](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-10.md)。[機械可読の記録](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-10-partial.json)を保存した。 [19:50再開後の記録](c319-claude-fable52-low-standard14-n5-cli2317_2026-11-10-partial-r2.json)を追記した。

<a id="free-fable52-cli2317-20261110"></a>
## Fable 5.2 low・Freeの途中経過（2026-11-10）

[Fable 5.2 low・Free・STD14 N=5の途中経過](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10.md)。[機械可読の記録](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-partial.json)を保存した。

全70件を完了した[Fable 5.2 low・Free・STD14 N=5](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed.md)。[result](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-result.json)、[選択](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-selection.json)、[集計](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-analysis.json)、[採点の要約](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-quality-audit.json)、[発行前確認の要約](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-preflight.json)、[Opus 5.5・Fable 5.1との時間比較](free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed-time-comparison.json)を保存した。

<a id="free-fable52-20261110"></a>
## Fable 5.2 lowのFree計測中断（2026-11-10）

[Fable 5.2 low・Free・STD14 N=5](free-claude-fable52-low-standard14-n5_2026-11-10.md)は認証エラーで中断した。[中断記録](free-claude-fable52-low-standard14-n5_2026-11-10-interruption.json)を保存した。 [後続の認証復旧記録](free-claude-fable52-low-standard14-n5_2026-11-10-authentication-recovery.json)を保存した。

<a id="c320-claude-two-models-20261030"></a>
## C320のClaude Code 2モデル（2026-10-30）

[計測記録](c320-claude-opus55-sonnet55-low-standard14-n5_2026-10-30.md)。利用者が示した「先に計画を出して確認を取る」プロンプトを本文を変えずにrootの指示へ置いたCandidate320（[設計記録](../../docs/candidate320-user-supplied-confirm-plan-first-design.md)）。各70件。Opus 5.5 lowは4点34件・2点31件・1点5件（品質69.64、費用$1.1783、経過260.76秒）、Sonnet 5.5 lowは4点25件・2点40件・1点4件・0点1件（品質66.07、費用$0.5661、経過206.96秒）。2点はすべて求められた変更をしないまま終えたもの。採用は未判断。

<a id="c319-four-models-20261015"></a>
## C319の4モデル（2026-10-15）

[計測記録](c319-four-models-standard14-n5_2026-10-15.md)。C316に、1行目の1文（C318）と2行目の1文（指示や正本は依頼が名指ししたものと作業ツリーで見つかったものだけを使い、存在を確かめていない場所を指定して探さない）を加えたCandidate319（[設計記録](../../docs/candidate319-c318-unconfirmed-location-search-design.md)）。4モデルとも4点70件。費用はFree比で4モデルとも幅より下（−9.66%〜−35.11%）、C316比はSol以外の3モデルで幅の中。SolのC316比+29.34%は、測った時間帯にキャッシュに乗らなかったrunが多かったためで、作業の量はC316より少なかった。Codexで存在しない`.agents`・`.codex`を指定して失敗する探索がほぼなくなった（Sol：Free 20、C316 13、C319 1 / 70件）。採用は未判断。

<a id="c318-four-models-20261015"></a>
## C318の4モデル（2026-10-15）

[計測記録](c318-four-models-standard14-n5_2026-10-15.md)。C316の1行目の2文目を、依頼や指示が既存の状態などから結果を決めるよう指定していない場合に限るCandidate318（[設計記録](../../docs/candidate318-c316-delegated-state-source-design.md)）。Sol Low、Astra Low、Sonnet low、Opus lowの4モデルとも4点70件で、保存済みのC316と同じだった。費用はC316比でSol +2.92%（幅の中）、Astra −15.62%（幅より下）、Sonnet −3.21%（幅より下）、Opus +0.39%（幅の中）。Clickでの結果は[ClickのC318](../targets/click/results/click-c318-four-models-standard14-r4-n5_2026-10-15.md)。採用は未判断。

<a id="c316-n20-per-case-20261013"></a>
## C316の累積N=20、3モデルのケース別分析（2026-10-13）

[計測記録](c316-three-models-n20-per-case_2026-10-13.md)、[診断の記録](c316-three-models-n20-per-case_2026-10-13-diagnostics.json)。Sol Low・Astra Low・Sonnet lowのFree（N=5）とC316（累積N=20）を14ケースごとに比べた。新しい計測はない。A01はどのモデルでも費用が約−76〜79%で、Sonnet lowの削減の約8割を占める。F05の2ケースの増加（+7〜20%）は指示文の固定の負担、Sol LowのF10の2ケースの増加（+11〜14%）は確認を二段に分ける流れによる往復の増加だった。採用は未判断。

<a id="c316-astra-n20-20261013"></a>
## C316のGPT-6 Astra Low 累積N=20（2026-10-13）

[計測記録](c316-astra6-low-standard14-n20_2026-10-13.md)、[登録結果](4a4f945c7f2e4517b80f225971ac0afb.json)、[analysis](c316-astra6-low-standard14-n20_2026-10-13-analysis.json)、[selection](c316-astra6-low-standard14-n20_2026-10-13-selection.json)、[追加分の品質監査](c316-astra6-low-standard14-n20_2026-10-13-added-runs-quality-audit.json)、[発行前の記録](c316-astra6-low-standard14-n20_2026-10-13-prepare-receipt.json)。累積280件で4点279件・2点1件（F07の反復12、編集ツールへ誤った絶対パスを渡して未完了で停止）。費用の中央値3.8695でFree（N=5）の幅より下。採用は未判断。

<a id="c317-sonnet-low-20261012"></a>
## C317のSonnet 5.5 low（2026-10-12）

[計測記録](c317-claude-sonnet55-low-standard14-n5_2026-10-12.md)、[診断の記録](c317-claude-sonnet55-low-standard14-n5_2026-10-12-diagnostics.json)、[登録結果](fa9ebeeae3f74d5bb28cfd6dc118aeb8.json)、[analysis](c317-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c317-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c317-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c317-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C316との比較](c317-claude-sonnet55-low-standard14-n5_2026-10-12-c316-comparison.json)。4点70件。C316比で費用+0.18%（幅の中）。報告の字数は11,425字から11,176字で、狙った短縮は起きなかった。採用は未判断。

<a id="free-c316-four-models-20261012"></a>
## FreeとC316の4モデル比較（2026-10-12）

[計測記録](free-c316-four-models-standard14-n5_2026-10-12.md)。Opus lowは[登録結果](85740d6fa5004bc9aa4abab14d0a4855.json)、[analysis](c316-claude-opus55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c316-claude-opus55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c316-claude-opus55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c316-claude-opus55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c316-claude-opus55-low-standard14-n5_2026-10-12-dispatch-summary.json)、[Freeとの比較](c316-claude-opus55-low-standard14-n5_2026-10-12-free-comparison.json)。Astra Lowは[登録結果](9dd8bfdc985543e4aca15c6656ddcd60.json)、[analysis](c316-astra6-low-standard14-n5_2026-10-12-analysis.json)、[selection](c316-astra6-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c316-astra6-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c316-astra6-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c316-astra6-low-standard14-n5_2026-10-12-dispatch-summary.json)、[Freeとの比較](c316-astra6-low-standard14-n5_2026-10-12-free-comparison.json)。Sol LowとSonnet lowのFreeとの比較は[Sol](c316-sol61-low-standard14-n5_2026-10-12-free-comparison.json)、[Sonnet](c316-claude-sonnet55-low-standard14-n5_2026-10-12-free-comparison.json)。Freeを実効互換の規則で登録し直した集計は[sol61のanalysis](free-sol61-low-standard14-n5_2026-10-10-analysis-effective-v1.json)・[selection](free-sol61-low-standard14-n5_2026-10-10-selection-effective-v1.json)、[astra6のanalysis](free-astra6-low-standard14-n5_2026-10-10-analysis-effective-v1.json)・[selection](free-astra6-low-standard14-n5_2026-10-10-selection-effective-v1.json)、[claude-sonnet55のanalysis](free-claude-sonnet55-low-standard14-n5_2026-10-10-analysis-effective-v1.json)・[selection](free-claude-sonnet55-low-standard14-n5_2026-10-10-selection-effective-v1.json)、[claude-opus55のanalysis](free-claude-opus55-low-standard14-n5_2026-10-10-analysis-effective-v1.json)・[selection](free-claude-opus55-low-standard14-n5_2026-10-10-selection-effective-v1.json)。C316は4モデルとも4点70件。Free比の費用はSol Low −31.28%、Astra Low −32.94%、Sonnet low −11.17%、Opus low −11.64%で、すべてFreeの幅より下。採用は未判断。

<a id="c316-n20-20261012"></a>
## C316の累積N=20（2026-10-12）

[計測記録](c316-sonnet55-sol61-low-standard14-n20_2026-10-12.md)。Sonnet lowは[登録結果](d76222e17f09429cafd4e83bb8ccf9a2.json)、[analysis](c316-claude-sonnet55-low-standard14-n20_2026-10-12-analysis.json)、[selection](c316-claude-sonnet55-low-standard14-n20_2026-10-12-selection.json)、[追加分の品質監査](c316-claude-sonnet55-low-standard14-n20_2026-10-12-added-runs-quality-audit.json)、[発行前の記録](c316-claude-sonnet55-low-standard14-n20_2026-10-12-prepare-receipt.json)。Sol Lowは[登録結果](068ffa7341ca47d6b27e2579a3ecef2a.json)、[analysis](c316-sol61-low-standard14-n20_2026-10-12-analysis.json)、[selection](c316-sol61-low-standard14-n20_2026-10-12-selection.json)、[追加分の品質監査](c316-sol61-low-standard14-n20_2026-10-12-added-runs-quality-audit.json)、[発行前の記録](c316-sol61-low-standard14-n20_2026-10-12-prepare-receipt.json)。各セル4点280件。費用の中央値はSonnet low 0.6246、Sol Low 0.6310で、どちらもC313（N=5）の幅より下。採用は未判断。

<a id="c316-sol-low-20261012"></a>
## C316のGPT-6.1 Sol Low（2026-10-12）

[計測記録](c316-sol61-low-standard14-n5_2026-10-12.md)、[診断の記録](c316-sol61-low-standard14-n5_2026-10-12-diagnostics.json)、[登録結果](7046a3cb60364af2a2b1760cf434a39f.json)、[analysis](c316-sol61-low-standard14-n5_2026-10-12-analysis.json)、[selection](c316-sol61-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c316-sol61-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c316-sol61-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c316-sol61-low-standard14-n5_2026-10-12-dispatch-summary.json)、[C313との比較](c316-sol61-low-standard14-n5_2026-10-12-c313-comparison.json)。4点70件。C313比で費用−9.89%（幅より下）、経過時間−0.96%（幅の中）。300行を超えるファイルの全文取得は16回から0回。採用は未判断。

<a id="c316-sonnet-low-20261012"></a>
## C316のSonnet 5.5 low（2026-10-12）

[計測記録](c316-claude-sonnet55-low-standard14-n5_2026-10-12.md)、[診断の記録](c316-claude-sonnet55-low-standard14-n5_2026-10-12-diagnostics.json)、[登録結果](4114f20d0e0540b186a9cfc240bc8fe5.json)、[analysis](c316-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c316-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c316-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c316-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C313との比較](c316-claude-sonnet55-low-standard14-n5_2026-10-12-c313-comparison.json)。4点70件。C313比で費用−7.64%（幅より下）、経過時間−0.08%（幅の中）。範囲を指定した読み取りが40から69へ増え、ツールの結果のバイトは−25%。採用は未判断。

<a id="c313-c314-sol-low-20261012"></a>
## C313・C314のGPT-6.1 Sol Low（2026-10-12）

[計測記録](c313-c314-sol61-low-standard14-n5_2026-10-12.md)、[診断の記録](c313-c314-sol61-low-standard14-n5_2026-10-12-diagnostics.json)。C313は[登録結果](e16a8b7e2f7144bca9dd9f94c8009028.json)、[analysis](c313-sol61-low-standard14-n5_2026-10-12-analysis.json)、[selection](c313-sol61-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c313-sol61-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c313-sol61-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c313-sol61-low-standard14-n5_2026-10-12-dispatch-summary.json)、[C312との比較](c313-sol61-low-standard14-n5_2026-10-12-c312-comparison.json)。C314は[登録結果](988f6207186e4fd68d4a9e023d1fd6be.json)、[analysis](c314-sol61-low-standard14-n5_2026-10-12-analysis.json)、[selection](c314-sol61-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c314-sol61-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c314-sol61-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c314-sol61-low-standard14-n5_2026-10-12-dispatch-summary.json)、[C312との比較](c314-sol61-low-standard14-n5_2026-10-12-c312-comparison.json)。両方とも4点70件。C312比で費用はC313が−3.12%、C314が−5.16%（どちらも幅の中、C312は最初のリクエストのキャッシュの揺れで高めに出ている）。C314では変更前の読み取りが145から172へ増えた。採用は未判断。

<a id="c313-c314-sonnet-low-20261012"></a>
## C313・C314のSonnet 5.5 low（2026-10-12）

[計測記録](c313-c314-claude-sonnet55-low-standard14-n5_2026-10-12.md)、[診断の記録](c313-c314-claude-sonnet55-low-standard14-n5_2026-10-12-diagnostics.json)。C313は[登録結果](4b5870a13ab04ddfa1bb7cbeae21f84c.json)、[analysis](c313-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c313-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c313-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c313-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C312との比較](c313-claude-sonnet55-low-standard14-n5_2026-10-12-c312-comparison.json)。C314は[登録結果](fc388ece4849494fbd5527b32af3dc7e.json)、[analysis](c314-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c314-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c314-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c314-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C312との比較](c314-claude-sonnet55-low-standard14-n5_2026-10-12-c312-comparison.json)。両方とも4点70件。C312比で費用はC313が−0.41%、C314が−0.85%（どちらも幅の中）。C314では変更前の応答が211から237へ増えた。Solは未計測。採用は未判断。

<a id="c312-sol-low-20261012"></a>
## C312のGPT-6.1 Sol Low（2026-10-12）

[計測記録](c312-sol61-low-standard14-n5_2026-10-12.md)。[登録結果](abde97562e82475e898699dac132d857.json)、[analysis](c312-sol61-low-standard14-n5_2026-10-12-analysis.json)、[selection](c312-sol61-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c312-sol61-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c312-sol61-low-standard14-n5_2026-10-12-prepare-receipt.json)、[発行の記録](c312-sol61-low-standard14-n5_2026-10-12-dispatch-summary.json)、[C309との比較](c312-sol61-low-standard14-n5_2026-10-12-c309-comparison.json)、[診断の記録](c312-sol61-low-standard14-n5_2026-10-12-diagnostics.json)。C309の実効互換の規則での集計は[analysis](c309-sol61-low-standard14-n5_2026-10-10-analysis-effective-v1.json)と[selection](c309-sol61-low-standard14-n5_2026-10-10-selection-effective-v1.json)。4点70件。C309比で費用−5.81%（幅の中）、経過時間+7.61%（幅より上、計測の始めにテストの起動が重なって遅れた分を含む）。状態の確認の置き場所は35/35、確認の後の呼び出しは0。採用は未判断。

<a id="c310-c312-sonnet-low-20261012"></a>
## C310・C311・C312のSonnet 5.5 low（2026-10-12）

[計測記録](c310-c312-claude-sonnet55-low-standard14-n5_2026-10-12.md)、[診断の記録](c310-c312-claude-sonnet55-low-standard14-n5_2026-10-12-diagnostics.json)。C310は[登録結果](df5c9cb9b6314d599bd5045a04b45525.json)、[analysis](c310-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c310-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c310-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c310-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C309との比較](c310-claude-sonnet55-low-standard14-n5_2026-10-12-c309-comparison.json)。C311は[登録結果](28b6929192d642d1ba6d887287843de5.json)、[analysis](c311-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c311-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c311-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c311-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C309との比較](c311-claude-sonnet55-low-standard14-n5_2026-10-12-c309-comparison.json)、[C310との比較](c311-claude-sonnet55-low-standard14-n5_2026-10-12-c310-comparison.json)。C312は[登録結果](4f2d26c95e784ef1a1922ac971fe4fe7.json)、[analysis](c312-claude-sonnet55-low-standard14-n5_2026-10-12-analysis.json)、[selection](c312-claude-sonnet55-low-standard14-n5_2026-10-12-selection.json)、[品質監査](c312-claude-sonnet55-low-standard14-n5_2026-10-12-quality-audit.json)、[発行前の記録](c312-claude-sonnet55-low-standard14-n5_2026-10-12-prepare-receipt.json)、[C309との比較](c312-claude-sonnet55-low-standard14-n5_2026-10-12-c309-comparison.json)、[C311との比較](c312-claude-sonnet55-low-standard14-n5_2026-10-12-c311-comparison.json)。C309の実効互換の規則での集計は[analysis](c309-claude-sonnet55-low-standard14-n5_2026-10-10-analysis-effective-v1.json)と[selection](c309-claude-sonnet55-low-standard14-n5_2026-10-10-selection-effective-v1.json)。三つとも4点70件。C312はC309比で費用+1.81%（幅の中）、確認コマンドの終了コードの表示が79/81、出力そのままの`main_verify.sh`が0件。Solは未計測。採用は未判断。

<a id="c309-sol-low-n20-20261010"></a>
## C309のGPT-6.1 Sol Low、Standard14 累積N=20（2026-10-10）

[計測記録](c309-sol61-low-standard14-n20_2026-10-10.md)。[登録結果](0f411f5a42eb4659b5fa0b4b43342809.json)、[analysis](c309-sol61-low-standard14-n20_2026-10-10-analysis.json)、[selection](c309-sol61-low-standard14-n20_2026-10-10-selection.json)、[追加210件の品質監査](c309-sol61-low-standard14-n20_2026-10-10-added-runs-quality-audit.json)、[発行前の記録](c309-sol61-low-standard14-n20_2026-10-10-prepare-receipt.json)。N=5と同じpoolへ各ケース15反復を足した。4点280件。費用の中央値0.7445 USD（N=5比−4.66%、N=5の幅の中）、単価表は`api-standard-2026-10-09`。保存済みの基準（N=5）と中央値を並べた参考値で、C301比−19.6%、Free比−20.3%（反復数が違うため`compare-analyses`による比較ではない）。追加分だけを流したためキャッシュの当たりかたがN=5と異なりうる。採用は未判断。

<a id="c309-sonnet-low-n20-20261010"></a>
## C309のSonnet 5.5 low、Standard14 累積N=20（2026-10-10）

[計測記録](c309-claude-sonnet55-low-standard14-n20_2026-10-10.md)。[登録結果](f3b67095ba7e43de97ff18be4801bede.json)、[analysis](c309-claude-sonnet55-low-standard14-n20_2026-10-10-analysis.json)、[selection](c309-claude-sonnet55-low-standard14-n20_2026-10-10-selection.json)、[追加210件の品質監査](c309-claude-sonnet55-low-standard14-n20_2026-10-10-added-runs-quality-audit.json)、[発行前の記録](c309-claude-sonnet55-low-standard14-n20_2026-10-10-prepare-receipt.json)。N=5と同じpoolへ各ケース15反復を足した。4点280件。費用の中央値0.6708 USD（N=5比+1.07%、N=5の幅の中）、単価表は`api-standard-2026-10-09`。保存済みの基準（N=5）と中央値を並べた参考値で、C301 `-r5`比−1.51%、Free比−4.13%（反復数が違うため`compare-analyses`による比較ではない）。採用は未判断。

<a id="free-c309-astra-low-20261010"></a>
## FreeとC309のGPT-6 Astra Low（2026-10-10）

[計測記録](free-c309-astra6-low-standard14-n5_2026-10-10.md)、[診断の記録](free-c309-astra6-low-standard14-n5_2026-10-10-diagnostics.json)。Freeは[登録結果](3f92ebb6c83d43d5ac1b3f5499a145d4.json)、[analysis](free-astra6-low-standard14-n5_2026-10-10-analysis.json)、[selection](free-astra6-low-standard14-n5_2026-10-10-selection.json)、[品質監査](free-astra6-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](free-astra6-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](free-astra6-low-standard14-n5_2026-10-10-dispatch-summary.json)。C309は[登録結果](3a8d37f16e104f89b77e4597d7be502a.json)、[analysis](c309-astra6-low-standard14-n5_2026-10-10-analysis.json)、[selection](c309-astra6-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c309-astra6-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c309-astra6-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](c309-astra6-low-standard14-n5_2026-10-10-dispatch-summary.json)、[Freeとの比較](c309-astra6-low-standard14-n5_2026-10-10-free-comparison.json)。単価表は`api-standard-2026-10-10-r2`。Freeは4点68件・0点2件（A01）、C309は4点70件。C309はFree比で費用−32.09%、経過時間−25.55%（どちらも幅より下）。採用は未判断。（2026-10-10追記）FreeとC309は一本ずつ順に流しており、先に流したFreeの最初のリクエストが70件中36件キャッシュに乗らなかった。キャッシュの当たり外れを揃えた見積もりでは、C309のFree比の費用の差は−24.2%。[流した順番とキャッシュの診断](codex-first-request-cache-order-diagnostics_2026-10-10.json)。

<a id="free-c309-opus-low-20261010"></a>
## FreeとC309のOpus 5.5 low（2026-10-10）

[計測記録](free-c309-claude-opus55-low-standard14-n5_2026-10-10.md)、[診断の記録](free-c309-claude-opus55-low-standard14-n5_2026-10-10-diagnostics.json)。Freeは[登録結果](616b1cf5c6ed46e8bc40f0a36f944cb2.json)、[analysis](free-claude-opus55-low-standard14-n5_2026-10-10-analysis.json)、[selection](free-claude-opus55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](free-claude-opus55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](free-claude-opus55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](free-claude-opus55-low-standard14-n5_2026-10-10-dispatch-summary.json)。C309は[登録結果](8378d3c9a0414c81a180f3f8fd33a8b8.json)、[analysis](c309-claude-opus55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c309-claude-opus55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c309-claude-opus55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c309-claude-opus55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](c309-claude-opus55-low-standard14-n5_2026-10-10-dispatch-summary.json)、[Freeとの比較](c309-claude-opus55-low-standard14-n5_2026-10-10-free-comparison.json)。単価表は`api-standard-2026-10-10`。Freeは4点69件・0点1件（A01）、C309は4点70件。C309はFree比で費用−6.64%（幅より下）、経過時間−1.09%（幅の中）。C309の状態の確認の置き場所の遵守は16/27。採用は未判断。（2026-10-10追記）Opus lowは最初のリクエストがすべてキャッシュに乗っており、流した順番の影響はなかった。[流した順番とキャッシュの診断](codex-first-request-cache-order-diagnostics_2026-10-10.json)。

<a id="free-c301-c309-20261010"></a>
## Free・C301・C309の比較（2026-10-10）

[計測記録](free-c301-c309-sol61-low-sonnet55-low-standard14-n5_2026-10-10.md)。Free Sonnet lowは[登録結果](be6db20a751a4c7f92fc905ebba9773e.json)、[analysis](free-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](free-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](free-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](free-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](free-claude-sonnet55-low-standard14-n5_2026-10-10-dispatch-summary.json)、[C301 `-r5`との比較](free-claude-sonnet55-low-standard14-n5_2026-10-10-vs-c301-standard14-n5-admission-20261009-r2.json)、[C309との比較](free-claude-sonnet55-low-standard14-n5_2026-10-10-vs-c309-standard14-n5-admission-20261010-r1.json)。Free Sol Lowは[登録結果](ebd522e104e24c97b16eb1061be37002.json)、[analysis](free-sol61-low-standard14-n5_2026-10-10-analysis.json)、[selection](free-sol61-low-standard14-n5_2026-10-10-selection.json)、[品質監査](free-sol61-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](free-sol61-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](free-sol61-low-standard14-n5_2026-10-10-dispatch-summary.json)、[C301 `-r5`との比較](free-sol61-low-standard14-n5_2026-10-10-vs-c301-sol-admission-20261010-r1.json)、[C309との比較](free-sol61-low-standard14-n5_2026-10-10-vs-c309-sol-admission-20261010-r1.json)。Freeは両セルともA01で0点のrunが出た（Sonnet lowは5件、Sol Lowは1件）。Sol Lowの費用はFree $0.9344、C301 $0.9260、C309 $0.7809、経過時間は636.90秒、571.17秒、511.82秒。Sonnet lowの費用は$0.6997、$0.6811、$0.6637。採用は未判断。（2026-10-10追記）Sol Lowは一本ずつ順に（C301、C309、Freeの順に）流しており、最初のリクエストがキャッシュに乗らなかったrunはC301 31件、C309 12件、Free 7件だった。キャッシュの当たり外れを揃えた見積もりでは、Sol LowのC309のFree比の費用の差は−18.6%。Sonnet lowにはこの影響がなかった。[流した順番とキャッシュの診断](codex-first-request-cache-order-diagnostics_2026-10-10.json)。

<a id="c309-sol-low-20261010"></a>
## C309のGPT-6.1 Sol Low、Standard14 N=5（基準C301 `-r5`とともに、2026-10-10）

[計測記録](c309-sol61-low-standard14-n5_2026-10-10.md)、[診断の記録](c309-sol61-low-standard14-n5_2026-10-10-diagnostics.json)。C301 `-r5`は[登録結果](bd33080352e946cab00e8c2b80e4d122.json)、[analysis](c301-admission-r5-sol61-low-standard14-n5_2026-10-10-analysis.json)、[selection](c301-admission-r5-sol61-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c301-admission-r5-sol61-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c301-admission-r5-sol61-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](c301-admission-r5-sol61-low-standard14-n5_2026-10-10-dispatch-summary.json)。C309は[登録結果](fa95c5cb5fd346479ae6dfbb7261bfb0.json)、[analysis](c309-sol61-low-standard14-n5_2026-10-10-analysis.json)、[selection](c309-sol61-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c309-sol61-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c309-sol61-low-standard14-n5_2026-10-10-prepare-receipt.json)、[発行の記録](c309-sol61-low-standard14-n5_2026-10-10-dispatch-summary.json)、[C301 `-r5`との比較](c309-sol61-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。C302 `-r2`とC301 `-r5`の[比較](c302-admission-sol61-low-standard14-n5_2026-10-09-c301-r5-comparison.json)。両方とも4点70件。C309はC301 `-r5`比で費用−15.67%、経過時間−10.39%（どちらも幅より下）。最後の確認の後の呼び出しは0件、遵守は35/35。基準は最初のリクエストがキャッシュに乗らないrunが多く（31/70）、その揺れを差し引いた見積もりでは費用−8.3%。採用は未判断。（2026-10-10追記）C301 `-r5`の最初のリクエストの外れ（31/70）は、Solで最初に流した計測だったためで、序盤に集中していた。[流した順番とキャッシュの診断](codex-first-request-cache-order-diagnostics_2026-10-10.json)。

<a id="c309-sonnet-low-20261010"></a>
## C309のSonnet 5.5 low、Standard14 N=5（2026-10-10）

[計測記録](c309-claude-sonnet55-low-standard14-n5_2026-10-10.md)。[登録結果](8c867dee980d486faa22f3b29a8e696a.json)、[analysis](c309-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c309-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c309-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c309-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[C307との比較](c309-claude-sonnet55-low-standard14-n5_2026-10-10-c307-comparison.json)、[C301 `-r5`との比較](c309-claude-sonnet55-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。4点70件。状態を確かめずに報告したrunは0件（C307は12件）、最後の確認の応答に状態の確認が入ったrunは28/32。費用はC307比+2.73%、C301 `-r5`比−2.56%（どちらも幅の中）。Solは未計測。採用は未判断。

<a id="c308-sonnet-low-20261010"></a>
## C308のSonnet 5.5 low、Standard14 N=5（2026-10-10）

[計測記録](c308-claude-sonnet55-low-standard14-n5_2026-10-10.md)。[登録結果](12c78e90697c41a6bd1d1cfaaf6da6b9.json)、[analysis](c308-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c308-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c308-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c308-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[C307との比較](c308-claude-sonnet55-low-standard14-n5_2026-10-10-c307-comparison.json)、[C301 `-r5`との比較](c308-claude-sonnet55-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。4点70件。C307比で費用+0.29%（幅の中）、C301 `-r5`比で−4.87%（幅より下）。最後の変更の後に状態を確かめずに報告したrunは41件中12件で、C307からほとんど減らなかった。Solは未計測。採用は未判断。

<a id="c305-c307-sonnet-low-20261010"></a>
## C305・C306・C307のSonnet 5.5 low（ベースC302の弱点を潰す、2026-10-10）

[計測記録](c305-c307-claude-sonnet55-low-standard14-n5_2026-10-10.md)、[診断の記録](c305-c307-claude-sonnet55-low-standard14-n5_2026-10-10-diagnostics.json)。C305は[登録結果](306f51df0a7a46f59f0e2702cfa5c1bf.json)、[analysis](c305-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c305-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c305-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c305-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[C301 `-r5`との比較](c305-claude-sonnet55-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。C306は[登録結果](f100bf5699b14840a0bff63891aa8aab.json)、[analysis](c306-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c306-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c306-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c306-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[C302 `-r2`との比較](c306-claude-sonnet55-low-standard14-n5_2026-10-10-c302-r2-comparison.json)、[C301 `-r5`との比較](c306-claude-sonnet55-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。C307は[登録結果](3fff51f0f02d4929b2b75af1ba05aa7e.json)、[analysis](c307-claude-sonnet55-low-standard14-n5_2026-10-10-analysis.json)、[selection](c307-claude-sonnet55-low-standard14-n5_2026-10-10-selection.json)、[品質監査](c307-claude-sonnet55-low-standard14-n5_2026-10-10-quality-audit.json)、[発行前の記録](c307-claude-sonnet55-low-standard14-n5_2026-10-10-prepare-receipt.json)、[C306との比較](c307-claude-sonnet55-low-standard14-n5_2026-10-10-c306-comparison.json)、[C301 `-r5`との比較](c307-claude-sonnet55-low-standard14-n5_2026-10-10-c301-r5-comparison.json)。三つとも4点70件。C306はC302 `-r2`比で費用−2.78%（幅の中）、求められた確認を止めたrunが0件。C307はC306比で費用−9.74%（幅より下）、C301 `-r5`比で費用−5.14%（幅より下）。Solは未計測。採用は未判断。

<a id="c302-admission-std14-20261009"></a>
## C302のGPT-6.1 Sol Low・Sonnet 5.5 low、負荷を見て始める条件（2026-10-09）

[計測記録](c302-admission-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](5fa14d7a0c5b48a1ae891181525f4b98.json)、[analysis](c302-admission-sol61-low-standard14-n5_2026-10-09-analysis.json)、[selection](c302-admission-sol61-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c302-admission-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c302-admission-sol61-low-standard14-n5_2026-10-09-prepare-receipt.json)。Sonnet lowは[登録結果](d1caad9ba39e496ab7e10bdf4095094a.json)、[analysis](c302-admission-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c302-admission-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c302-admission-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c302-admission-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[C301 `-r5`との比較](c302-admission-claude-sonnet55-low-standard14-n5_2026-10-09-c301-r5-comparison.json)。両セルの[発行の記録](c302-admission-sol61-low-sonnet55-low-standard14-n5_2026-10-09-campaign-summary.json)と[機序の診断](c302-admission-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。ベースのC302を負荷を見て始める条件で測り直した。両セルとも4点70件。Sonnet lowはC301 `-r5`比で費用+8.10%（幅より上）、経過時間+3.63%（幅の中）。Sol Lowは同じ条件の基準がなく比べていない。弱点として、成功後の一項目がTaskSpecの求める確認を止めたrun（F07）と、出力をそのまま返す実行（20件中13件）を記録した。採用は未判断。

<a id="c304-sonnet-low-std14-20261009"></a>
## C304のSonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c304-claude-sonnet55-low-standard14-n5_2026-10-09.md)。負荷を見て始める条件での計測は[登録結果](fbf325e77fd741dc86c6b58a73bdc9ee.json)、[analysis](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[発行の記録](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-dispatch-summary.json)、[C301 `-r5`との比較](c304-admission-claude-sonnet55-low-standard14-n5_2026-10-09-c301-r5-comparison.json)。4点70件。C301 `-r5`比で費用−1.20%（幅の中）、経過時間−1.54%（幅の中）。Sonnetだけを本数の上限24で流した1回目の計測（[登録結果](0b60599d3063460a8713a98b6be4b948.json)、[analysis](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[発行の記録](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-campaign-summary.json)、[比較](c304-sonnetonly-claude-sonnet55-low-standard14-n5_2026-10-09-c301-comparison.json)）は、Sonnetの同時実行が基準と違ったため比較に使わない。Solは未計測。採用は未判断。

<a id="load-admission-trials-20261009"></a>
## 負荷を見て次のrunを始める発行の条件の試行（2026-10-09）

[計測記録](c301-sonnet55-low-load-admission-trials_2026-10-09.md)、[診断の記録](c301-c304-sonnet-dispatch-load-diagnostics_2026-10-09.json)。C301のSonnet lowを、CPU使用率の上限と始める間隔を変えて3回測った。r4（70%・3秒）は[登録結果](dc92e875543f4803b357f5e3f469255a.json)、[analysis](c301-admission-r4-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-admission-r4-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-admission-r4-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-admission-r4-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[発行の記録](c301-admission-r4-claude-sonnet55-low-standard14-n5_2026-10-09-dispatch-summary.json)。r5（70%・1秒）は[登録結果](c1738e0016864d5095f408be6805e9b0.json)、[analysis](c301-admission-r5-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-admission-r5-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-admission-r5-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-admission-r5-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[発行の記録](c301-admission-r5-claude-sonnet55-low-standard14-n5_2026-10-09-dispatch-summary.json)。r6（40%・1秒）は[登録結果](05cc6cd7d4ef4511a04390c14ae8430c.json)、[analysis](c301-admission-r6-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-admission-r6-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-admission-r6-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-admission-r6-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[発行の記録](c301-admission-r6-claude-sonnet55-low-standard14-n5_2026-10-09-dispatch-summary.json)。三つとも4点70件。費用はr4 $0.6692、r5 $0.6811、r6 $0.6565、経過時間は245.91秒、286.68秒、317.92秒。コマンドの実行時間は21〜23秒に揃い、経過時間の揺れの大部分はモデルの応答時間だった。系列の発行の条件はr5とする。

<a id="sol-cost-element-decomposition-20261009"></a>
## Sol Lowの費用を要素に分けた分析（2026-10-09）

[機械可読の記録](sol-cost-element-decomposition_2026-10-09.json)。分析の本文は[`docs/sol-cost-element-decomposition-r1.md`](../../docs/sol-cost-element-decomposition-r1.md)。旧系列のSol Low（C280、C284〜C300）を新しい系列と同じ単価で数え直した値と、C301などのキャッシュに乗らない入力の出どころの分解。登録済みのKPIではなく、新しい計測はしていない。

<a id="c303-sol-sonnet-low-std14-20261009"></a>
## C303のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c303-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](056402b9980941bdabca92766a2d56aa.json)、[analysis](c303-sol61-low-standard14-n5_2026-10-09-analysis.json)、[selection](c303-sol61-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c303-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c303-sol61-low-standard14-n5_2026-10-09-prepare-receipt.json)、[C301との比較](c303-sol61-low-standard14-n5_2026-10-09-c301-comparison.json)。Sonnet lowは[登録結果](23f793aa4201406ba13ca73de77f4d9b.json)、[analysis](c303-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c303-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c303-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c303-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[C301との比較](c303-claude-sonnet55-low-standard14-n5_2026-10-09-c301-comparison.json)。両セルの[待ち行列の記録](c303-sol61-low-sonnet55-low-standard14-n5_2026-10-09-campaign-summary.json)と[機序の診断](c303-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。基準C301と比べ、Sol Lowは費用−8.07%（幅より下）・経過時間+4.86%（幅の中）、Sonnet lowは費用+0.71%（幅の中）・経過時間−8.36%（幅より下）。Sonnet lowで`main_verify.sh`の出力をそのまま返す実行は7件で、C302の14件ほど増えなかった。採用は未判断。

<a id="c302-sol-sonnet-low-std14-20261009"></a>
## C302のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c302-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](636f8d60ae32454ea80c8ac854916dc2.json)、[analysis](c302-sol61-low-standard14-n5_2026-10-09-analysis.json)、[selection](c302-sol61-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c302-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c302-sol61-low-standard14-n5_2026-10-09-prepare-receipt.json)、[C301との比較](c302-sol61-low-standard14-n5_2026-10-09-c301-comparison.json)。Sonnet lowは[登録結果](b90ee4a10b8d4f42bca36e6794aaecad.json)、[analysis](c302-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c302-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c302-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c302-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)、[C301との比較](c302-claude-sonnet55-low-standard14-n5_2026-10-09-c301-comparison.json)。両セルの[待ち行列の記録](c302-sol61-low-sonnet55-low-standard14-n5_2026-10-09-campaign-summary.json)と[機序の診断](c302-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。基準C301と比べ、Sol Lowは費用−9.64%（幅より下）・経過時間+2.82%（幅の中）、Sonnet lowは費用+12.85%（幅より上）・経過時間−0.58%（幅の中）。Sonnet lowの増加は、`main_verify.sh`の出力をそのまま返す実行が増え、退避された出力を読み直したことによる。採用は未判断。

<a id="c301-onequeue-std14-20261009"></a>
## C301、全セルを一つの待ち行列で測った系列の基準（2026-10-09）

[計測記録](c301-onequeue-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](4349caed06d34a2b83c26281e3280475.json)、[analysis](c301-onequeue-sol61-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-onequeue-sol61-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-onequeue-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-onequeue-sol61-low-standard14-n5_2026-10-09-prepare-receipt.json)。Sonnet lowは[登録結果](6d3c16ebd3f34dbda5563c0e6f201dfc.json)、[analysis](c301-onequeue-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-onequeue-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-onequeue-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-onequeue-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)。両セルの[待ち行列の記録](c301-onequeue-sol61-low-sonnet55-low-standard14-n5_2026-10-09-campaign-summary.json)。両セル140スロットを一つの待ち行列（合計24本）で発行した、実行環境を切り離した系列の基準。両セルとも有効70件すべてが4点。中央値はSol Lowが費用$0.8851（幅$0.8704〜0.9324）・経過時間583.89秒、Sonnet lowが費用$0.6578（幅$0.6380〜0.6878）・経過時間291.60秒。以後のCandidateはこのanalysisと比べる。採用は未判断。

<a id="c301-singlepath-std14-20261009"></a>
## C301の測り直し、一つのプロンプトを計測する経路（2026-10-09）

[計測記録](c301-singlepath-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](99f8d1a27247474ea0499f2b9ca1f1e2.json)、[analysis](c301-singlepath-sol61-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-singlepath-sol61-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-singlepath-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-singlepath-sol61-low-standard14-n5_2026-10-09-prepare-receipt.json)。Sonnet lowは[登録結果](566d77654eca42989398951c77927e58.json)、[analysis](c301-singlepath-claude-sonnet55-low-standard14-n5_2026-10-09-analysis.json)、[selection](c301-singlepath-claude-sonnet55-low-standard14-n5_2026-10-09-selection.json)、[品質監査](c301-singlepath-claude-sonnet55-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c301-singlepath-claude-sonnet55-low-standard14-n5_2026-10-09-prepare-receipt.json)。#361の経路で測り直した、実行環境を切り離した系列の基準。Sol Lowは4点69件・3点1件（F02の反復5、モデルが追加したテストの失敗を再検証せずに報告）、Sonnet lowは4点70件。費用の中央値はSol Low $1.0003（幅$0.9261〜1.0331）、Sonnet low $0.6820（幅$0.6656〜0.7005）。以後のCandidateはこのanalysisと比べる。採用は未判断。（同日追記）両セルを別々の待ち行列で同時に流したため、同時実行が最大48本となりホストの上限24を超えていた。基準は[一つの待ち行列で測り直したC301](#c301-onequeue-std14-20261009)へ移し、この計測は比較に使わない。

<a id="kpi-cost-weighting-trial-20261009"></a>
## KPIを料金で重みづけした試算（2026-10-09）

[試算の記録](kpi-cost-weighting-trial_2026-10-09.json)。新しい実行はなく、C280・C298・C299・C300（旧系列）とC301（新しい系列）の両セルの保存済みの使用量を、単価表`api-standard-2026-10-09`で米ドルに換算した。C280比で、Sol LowはC298とC299が生のトークンでは減、費用では増（+2.6%、+6.4%）、C300は費用で−5.7%。Sonnet lowはC300の向きが逆になる（生+2.1%、費用−2.1%）。旧系列の判定は書き換えない。[判定基準r2の改訂案](../../docs/shared-instruction-evaluation-criteria-r2.md)の根拠。

<a id="c301-sol-sonnet-low-std14-shellenv-20261009"></a>
## C301のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（実行環境を切り離した系列の基準、2026-10-09）

[計測記録](c301-sol61-low-sonnet55-low-standard14-n5-shellenv_2026-10-09.md)。Sol Lowは[登録結果](822c2115d5ca41c684039db0a3900894.json)、[品質監査](c301-sol61-low-standard14-n5-shellenv_2026-10-09-quality-audit.json)。Sonnet lowは[登録結果](a4fe6d1acb4246489c6901409efd8acf.json)、[品質監査](claude-sonnet55-low-c301-standard14-n5-cli2288-shellenv_2026-10-09-quality-audit.json)。両セルの[発行前の記録](c301-sol61-low-sonnet55-low-standard14-n5-shellenv_2026-10-09-preflight.json)。実行環境を切り離した新しい系列（`fixed-path-workspace-venv-r1`）の基準で、比較相手を持たない単独の計測。両セルとも有効70件すべてが4点。全エージェントトークン中央値はSol Low 2,041,902、Sonnet low 794,780、経過時間中央値はSol Low 658.29秒、Sonnet low 271.86秒。旧系列の結果とは比較しない。採用は未判断。

<a id="c280-c300-appropriateness-20261009"></a>
## C280〜C300の処理の適切さの分類（2026-10-09）

[分類の記録](../../docs/c280-c300-processing-appropriateness-audit-r1.md)と[機械可読の記録](c280-c300-processing-appropriateness-audit_2026-10-09.json)。新しい実行はなく、保存traceを、TaskSpecが求める確認を終えてから報告したかで分類した。Sonnet lowのA02でテストを成功させずに報告した実行は、C280 4/5、C297 4/5、C298 0/5、C299 4/5、C300 8/20。Sol Lowでは0件。関連して、#351の候補の洗い出しの[機械可読の記録](c280-short-closing-sentence-candidates_2026-10-09.json)もここから参照する。

<a id="c300-sonnet-low-std14-n20-20261009"></a>
## C300のSonnet 5.5 low、Standard14 累積N=20（2026-10-09）

[計測記録](claude-sonnet55-low-c300-standard14-n20-cli2288_2026-10-09.md)。追加の3試験の登録結果（[b2](21d4e650c6714d7ea32aa3690ce275b7.json)、[b3](22beb2fd0ce04ebc999254c471f1517f.json)、[b4](a1c7dc9a09f54e4fb189da588bea180a.json)）、品質監査（[b2](claude-sonnet55-low-c300-b2-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[b3](claude-sonnet55-low-c300-b3-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[b4](claude-sonnet55-low-c300-b4-standard14-n5-cli2288_2026-10-09-quality-audit.json)）、[発行前の記録](claude-sonnet55-low-c300-n20ext-cli2288_2026-10-09-preflight.json)、[診断](claude-sonnet55-low-c300-n20-cli2288_2026-10-09-diagnostics.json)。累積280件すべてが4点。累積20反復の合算トークン中央値887,858で、保存済みC280（N=5）比+6.63%。A02で確認を成功させてから報告する実行が増えた（C280 0/5、C300 12/20）。採用は未判断。

<a id="c300-sol-sonnet-low-std14-20261009"></a>
## C300のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c300-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](f163a542932047fb8f48c754a35df53c.json)、[atomic集計](c300-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c300-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c300-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c300-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c300-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c300-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c300-sol61-low-standard14-n5_2026-10-09-preflight.json)。Sonnet lowは[登録結果](5f515aa613cc47f5bd1890121f345c2c.json)、[C280比較](claude-sonnet55-low-c300-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[品質監査](claude-sonnet55-low-c300-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c300-standard14-n5-cli2288_2026-10-09-preflight.json)。両セルの[機序の診断](c300-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−20.94%・経過時間+15.16%、Sonnet lowはトークン+2.07%・経過時間−3.43%。Sol LowではC298とC299の効果がほぼ足し合わされた。Sonnet lowの増加は反復5のF03の1件などの上振れによる。採用は未判断。

<a id="c299-sol-sonnet-low-std14-20261009"></a>
## C299のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c299-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](fdeda9a36ba64163944f5d3e0568934f.json)、[atomic集計](c299-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c299-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c299-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c299-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c299-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c299-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c299-sol61-low-standard14-n5_2026-10-09-preflight.json)。Sonnet lowは[登録結果](c75ce22223b648d69a61a323c0b904c3.json)、[C280比較](claude-sonnet55-low-c299-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[品質監査](claude-sonnet55-low-c299-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c299-standard14-n5-cli2288_2026-10-09-preflight.json)。両セルの[機序の診断](c299-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−11.67%・経過時間+8.15%、Sonnet lowはトークン−1.82%・経過時間−15.88%。Sol Lowの待機だけの応答は1反復あたり9.2回から0回。採用は未判断。

<a id="c298-sol-sonnet-low-std14-20261009"></a>
## C298のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c298-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](310e5af1d53e408791d1504b1f04b907.json)、[atomic集計](c298-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c298-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c298-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c298-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c298-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c298-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c298-sol61-low-standard14-n5_2026-10-09-preflight.json)。Sonnet lowは[登録結果](d4d9078efc7249e0bd65da2b20c6523f.json)、[C280比較](claude-sonnet55-low-c298-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[品質監査](claude-sonnet55-low-c298-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c298-standard14-n5-cli2288_2026-10-09-preflight.json)。両セルの[機序の診断](c298-sol61-low-sonnet55-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−10.38%・経過時間+10.00%、Sonnet lowはトークン+3.06%・経過時間−4.47%。必須の確認がすべて成功した後の状態・差分の確認だけの応答は、Sol Lowで5.4回から0.4回、Sonnet lowで2.4回から1.8回（1反復あたり）。採用は未判断。

<a id="c297-sol-sonnet-low-std14-20261009"></a>
## C297のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c297-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](e56496ff94ee4393832ece0a19b028d9.json)、[atomic集計](c297-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c297-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c297-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c297-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c297-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c297-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c297-sol61-low-standard14-n5_2026-10-09-preflight.json)、[機序の診断](c297-sol61-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。Sonnet lowは[登録結果](464ceb5202294a25a911a0ca761a7548.json)、[C280比較](claude-sonnet55-low-c297-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[品質監査](claude-sonnet55-low-c297-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c297-standard14-n5-cli2288_2026-10-09-preflight.json)、[機序の診断](claude-sonnet55-low-c297-standard14-n5-cli2288_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−6.23%・経過時間+0.87%、Sonnet lowはトークン+9.13%・経過時間+15.11%。狙った応答は両セルで増えた。採用は未判断。

<a id="c280-sol-sonnet-low-decomposition-20261009"></a>
## C280のSol Low・Sonnet lowの操作別の分解（2026-10-09）

[分析記録](../../docs/c280-test-required-vs-excess-r1.md)、[操作の種類ごとの分解](c280-sol61-low-sonnet55-low-token-decomposition-by-operation_2026-10-09.json)、[最小の流れとの差](c280-sol61-low-sonnet55-low-minimal-path-excess_2026-10-09.json)。[余分な応答の内訳](c280-sol61-low-sonnet55-low-excess-response-detail_2026-10-09.json)。保存済みのC280（Sol Low `794d02ab…`、Sonnet low `c84fd227…`、各70件）を、新しい実行なしに分解した。14ケースのリクエスト数（中央値）の和は、試験が求める最小の流れより、Sonnet lowで10回、Sol Lowで41回多い。

<a id="c296-sol-sonnet-low-std14-20261009"></a>
## C296のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c296-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](d385f85f09a14819918d6a5efcf0e050.json)、[atomic集計](c296-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c296-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c296-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c296-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c296-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c296-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c296-sol61-low-standard14-n5_2026-10-09-preflight.json)、[機序の診断](c296-sol61-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。Sonnet lowは[登録結果](5382bc7ec8e940bcaa6dd27211bbc0a7.json)、[C280比較](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[C284比較](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-c284-comparison.json)、[C295比較](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-c295-comparison.json)、[品質監査](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-preflight.json)、[機序の診断](claude-sonnet55-low-c296-standard14-n5-cli2288_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−13.41%・経過時間+40.37%、Sonnet lowはトークン+12.87%・経過時間+37.84%（経過時間は時間帯の影響が大きい）。採用は未判断。

<a id="c295-sol-sonnet-low-std14-20261009"></a>
## C295のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-09）

[計測記録](c295-sol61-low-sonnet55-low-standard14-n5_2026-10-09.md)。Sol Lowは[登録結果](6cfdeef6012d40ae94ac9d10717051f0.json)、[atomic集計](c295-sol61-low-standard14-n5_2026-10-09-atomic-analysis.json)、[選択記録](c295-sol61-low-standard14-n5_2026-10-09-selection.json)、[C280比較](c295-sol61-low-standard14-n5_2026-10-09-c280-comparison.json)、[C289比較](c295-sol61-low-standard14-n5_2026-10-09-c289-comparison.json)、[C291比較](c295-sol61-low-standard14-n5_2026-10-09-c291-comparison.json)、[品質監査](c295-sol61-low-standard14-n5_2026-10-09-quality-audit.json)、[発行前の記録](c295-sol61-low-standard14-n5_2026-10-09-preflight.json)、[機序の診断](c295-sol61-low-standard14-n5_2026-10-09-mechanism-diagnostics.json)。Sonnet lowは[登録結果](2a4793b7486c4cdeb13a2960dcb8b2f5.json)、[C280比較](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-c280-comparison.json)、[C293比較](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-c293-comparison.json)、[C294比較](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-c294-comparison.json)、[品質監査](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-preflight.json)、[機序の診断](claude-sonnet55-low-c295-standard14-n5-cli2288_2026-10-09-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−34.52%・経過時間+14.45%、Sonnet lowはトークン+19.78%・経過時間+12.97%。採用は未判断。

<a id="c294-sol-sonnet-low-std14-20261008"></a>
## C294のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-08）

[計測記録](c294-sol61-low-sonnet55-low-standard14-n5_2026-10-08.md)。Sol Lowは[登録結果](782ce03e897f4c9e896023c89c4ae127.json)、[atomic集計](c294-sol61-low-standard14-n5_2026-10-08-atomic-analysis.json)、[選択記録](c294-sol61-low-standard14-n5_2026-10-08-selection.json)、[C280比較](c294-sol61-low-standard14-n5_2026-10-08-c280-comparison.json)、[C289比較](c294-sol61-low-standard14-n5_2026-10-08-c289-comparison.json)、[C291比較](c294-sol61-low-standard14-n5_2026-10-08-c291-comparison.json)、[品質監査](c294-sol61-low-standard14-n5_2026-10-08-quality-audit.json)、[発行前の記録](c294-sol61-low-standard14-n5_2026-10-08-preflight.json)、[機序の診断](c294-sol61-low-standard14-n5_2026-10-08-mechanism-diagnostics.json)。Sonnet lowは[登録結果](342143122af344d48273e95cc36923ca.json)、[C280比較](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-c280-comparison.json)、[C291比較](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-c291-comparison.json)、[C293比較](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-c293-comparison.json)、[品質監査](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-sonnet55-low-c294-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−36.76%・経過時間+9.50%、Sonnet lowはトークン+25.00%・経過時間+22.61%。採用は未判断。

<a id="c293-sol-sonnet-low-std14-20261008"></a>
## C293のGPT-6.1 Sol Low・Sonnet 5.5 low、Standard14 N=5（2026-10-08）

[計測記録](c293-sol61-low-sonnet55-low-standard14-n5_2026-10-08.md)。Sol Lowは[登録結果](4cd5d24a91064e07950ca0b01a90a8d9.json)、[atomic集計](c293-sol61-low-standard14-n5_2026-10-08-atomic-analysis.json)、[選択記録](c293-sol61-low-standard14-n5_2026-10-08-selection.json)、[C280比較](c293-sol61-low-standard14-n5_2026-10-08-c280-comparison.json)、[C289比較](c293-sol61-low-standard14-n5_2026-10-08-c289-comparison.json)、[C291比較](c293-sol61-low-standard14-n5_2026-10-08-c291-comparison.json)、[品質監査](c293-sol61-low-standard14-n5_2026-10-08-quality-audit.json)、[発行前の記録](c293-sol61-low-standard14-n5_2026-10-08-preflight.json)、[機序の診断](c293-sol61-low-standard14-n5_2026-10-08-mechanism-diagnostics.json)。Sonnet lowは[登録結果](7bedd7788410435f93e0e1de1a9f1659.json)、[C280比較](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-c280-comparison.json)、[C289比較](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-c289-comparison.json)、[C291比較](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-c291-comparison.json)、[品質監査](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-sonnet55-low-c293-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。両セルとも有効70件すべてが4点。C280比でSol Lowはトークン中央値−31.30%・経過時間+11.64%、Sonnet lowはトークン+15.30%・経過時間+12.63%。採用は未判断。

<a id="c292-sol61-low-std14-20261008"></a>
## C292のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）

[計測記録](c292-sol61-low-standard14-n5_2026-10-08.md)、[登録結果](0795d21aedb243aab07f653b8f9f8dd0.json)、[atomic集計](c292-sol61-low-standard14-n5_2026-10-08-atomic-analysis.json)、[選択記録](c292-sol61-low-standard14-n5_2026-10-08-selection.json)、[C289比較](c292-sol61-low-standard14-n5_2026-10-08-c289-comparison.json)、[C291比較](c292-sol61-low-standard14-n5_2026-10-08-c291-comparison.json)、[C280比較](c292-sol61-low-standard14-n5_2026-10-08-c280-comparison.json)、[品質監査](c292-sol61-low-standard14-n5_2026-10-08-quality-audit.json)、[発行前の記録](c292-sol61-low-standard14-n5_2026-10-08-preflight.json)、[機序の診断](c292-sol61-low-standard14-n5_2026-10-08-mechanism-diagnostics.json)。有効70件すべてが4点。トークン中央値1,392,600（C280比−32.78%、C289比+10.20%、C291比+5.60%）、経過時間中央値652.38秒（C280比+21.32%、C289比+12.07%）。長いコマンドの待機が別の呼び出しに分かれた実行が11/70件（C289は0件）。採用は未判断。

<a id="claude-haiku55-low-c280-c291-20261008"></a>
## Claude Code Haiku 5.5 low C280・C291（2026-10-08）

[計測記録](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08.md)、[C291 − C280の比較](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-c291-c280-comparison.json)、[発行前の記録](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-preflight.json)。C280は[登録結果](389be05abac440c6bfa5b8cf3df00ca7.json)、[品質監査](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-c280-quality-audit.json)、[機序の診断](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-c280-mechanism-diagnostics.json)。C291は[登録結果](98f9e87302c94fc880793d8fb02940c0.json)、[品質監査](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-c291-quality-audit.json)、[機序の診断](claude-haiku55-low-c280-c291-standard14-n5-cli2288_2026-10-08-c291-mechanism-diagnostics.json)。両条件とも有効70件、4点69件・0点1件（A01）。C280比でC291はトークン中央値+1.72%、経過時間中央値+8.31%。採用は未判断。

<a id="claude-sonnet55-low-c291-20261008"></a>
## Claude Code Sonnet 5.5 low C291とC280 Sonnet lowの比較（2026-10-08）

[計測記録](claude-sonnet55-low-c291-standard14-n5-cli2288_2026-10-08.md)、[登録結果](42391c16154646c3a63b206abfb033c2.json)、[品質監査](claude-sonnet55-low-c291-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[C291 − C280 Sonnet lowの比較](claude-sonnet55-low-c291-standard14-n5-cli2288_2026-10-08-c291-c280-comparison.json)、[発行前の記録](claude-sonnet55-low-c291-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-sonnet55-low-c291-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。有効70件、4点69件・3点1件（A02の試験証拠不足）。C280 Sonnet low比でトークン中央値+29.95%、経過時間中央値+31.85%。採用は未判断。

<a id="claude-sonnet55-low-c280-20261008"></a>
## Claude Code Sonnet 5.5 low C280（2026-10-08）

[計測記録](claude-sonnet55-low-c280-standard14-n5-cli2288_2026-10-08.md)、[登録結果](c84fd22753d248e588e586cb8022ea1e.json)、[品質監査](claude-sonnet55-low-c280-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[発行前の記録](claude-sonnet55-low-c280-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-sonnet55-low-c280-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。比較相手のない単独計測。有効70件、全件4点。品質中央値100、全エージェントトークン中央値832,616、経過時間中央値297.94秒。採用は未判断。

<a id="claude-sonnet55-low-stages-20261008"></a>
## Claude Code Sonnet 5.5 low C284・C288・C289と段階別の比較（2026-10-08）

[計測記録](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08.md)、[段階別の分析](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-stage-analysis.json)、[比較表示](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-stage-comparison.json)、[発行前の記録](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-preflight.json)。登録結果は[C284](947ad3d773084f2b869b82af66767d7c.json)、[C288](a347791903294ee3bc173d9801a1a415.json)、[C289](40b1c34285aa43d1a2c94724418003e2.json)、品質監査は[C284](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-c284-quality-audit.json)、[C288](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-c288-quality-audit.json)、[C289](claude-sonnet55-low-c284-c288-c289-standard14-n5-cli2288_2026-10-08-c289-quality-audit.json)。各70件が有効で、C284・C288は全件4点、C289は4点69件・3点1件（A02の試験証拠不足）。C280比でトークン中央値はC284 +15.8%、C288 +23.1%、C289 +27.0%、C291 +30.0%。ばらつきを超えるのはC284の増加だけで、検証コマンドの出力（`> ログ`の書き方11件→0件、出力を絞らない`pytest -v`4件→11件）が変わった。採用は未判断。

<a id="claude-opus55-low-c291-probe-20261008"></a>
## C291の指示ファイル取得の診断測定 Opus 5.5 low（2026-10-08）

[計測記録](claude-opus55-low-c291-existence-check-probe-n10-cli2288_2026-10-08.md)、[分析](claude-opus55-low-c291-existence-check-probe-n10-cli2288_2026-10-08-analysis.json)、[品質監査](claude-opus55-low-c291-existence-check-probe-n10-cli2288_2026-10-08-quality-audit.json)、[発行前の記録](claude-opus55-low-c291-existence-check-probe-n10-cli2288_2026-10-08-preflight.json)、[設計記録](../../docs/c291-improvement-review-r1.md)。結果としては登録していない診断。6ケース各10回の60件が有効で、全件4点。事前に固定した判定に必要な同じケース内の比較が成り立たず、案2は進めない（効果の有無は未測定で、保留）。採用は未判断。

<a id="claude-opus55-low-c280-20261008"></a>
## Claude Code Opus 5.5 low C280とC291 lowの比較（2026-10-08）

[計測記録](claude-opus55-low-c280-standard14-n5-cli2288_2026-10-08.md)、[登録結果](16e8167797914e8d853495ddf5e2df60.json)、[品質監査](claude-opus55-low-c280-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[C291 low − C280 lowの比較](claude-opus55-low-c280-standard14-n5-cli2288_2026-10-08-c291-c280-comparison.json)、[発行前の記録](claude-opus55-low-c280-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-opus55-low-c280-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。C291 lowと同じ条件（コミット1b63a42の評価コード）で実施。有効70件、全件4点。C280 low比でC291 lowはトークン中央値+22.02%、経過時間中央値+2.05%。採用は未判断。

<a id="claude-opus55-low-c291-20261008"></a>
## Claude Code Opus 5.5 low C291（2026-10-08）

[計測記録](claude-opus55-low-c291-standard14-n5-cli2288_2026-10-08.md)、[登録結果](7e868f2502c24a2eac3c09cd99388e42.json)、[品質監査](claude-opus55-low-c291-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[発行前の記録](claude-opus55-low-c291-standard14-n5-cli2288_2026-10-08-preflight.json)、[機序の診断](claude-opus55-low-c291-standard14-n5-cli2288_2026-10-08-mechanism-diagnostics.json)。比較相手のない単独計測。有効70件、全件4点。品質中央値100、全エージェントトークン中央値877,620、経過時間中央値276.49秒。採用は未判断。

<a id="c290-c291-sol61-low-std14-20261008"></a>
## C290・C291のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）

[計測記録](c290-c291-sol61-low-standard14-n5_2026-10-08.md)、[機序の診断](c290-c291-standard14-n5_2026-10-08-mechanism-diagnostics.json)。C290は[登録結果](192ff720558f444a95cf43f4ed6c4d41.json)、[atomic集計](c290-c291-sol61-low-standard14-n5_2026-10-08-c290-atomic-analysis.json)、[選択記録](c290-c291-sol61-low-standard14-n5_2026-10-08-c290-selection.json)、[C289比較](c290-c291-sol61-low-standard14-n5_2026-10-08-c290-c289-comparison.json)、[品質監査](c290-c291-sol61-low-standard14-n5_2026-10-08-c290-quality-audit.json)。C291は[登録結果](5fc51e47cb0a40fba05e0d81dca85e62.json)、[atomic集計](c290-c291-sol61-low-standard14-n5_2026-10-08-c291-atomic-analysis.json)、[選択記録](c290-c291-sol61-low-standard14-n5_2026-10-08-c291-selection.json)、[C289比較](c290-c291-sol61-low-standard14-n5_2026-10-08-c291-c289-comparison.json)、[追加56件の品質監査](c290-c291-sol61-low-standard14-n5_2026-10-08-c291-quality-audit.json)、[事前計測14件の品質監査](c290-c291-sol61-low-standard14-n5_2026-10-08-c291-targeted-quality-audit.json)。両条件とも有効70件、全件4点。C289比でC290はトークン+1.39%・経過時間+20.43%、C291はトークン+4.35%・経過時間+8.59%。採用は未判断。

<a id="claude-opus55-c291-20261008"></a>
## Claude Code Opus 5.5 C291（2026-10-08）

[計測記録](claude-opus55-c291-standard14-n5-cli2288_2026-10-08.md)、[登録結果](a306f8a734694e8a91de1060449c5222.json)、[atomic集計](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-atomic-analysis.json)、[選択記録](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-selection.json)、[C289比較](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-c291-c289-comparison.json)、品質監査（[事前計測14件](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-targeted-quality-audit.json)・[Team 9件](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-batch001-quality-audit.json)・[取り込み47件](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-batch002-quality-audit.json)）、[取り込みの記録](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-surface-revalidation.json)、[アカウント切り替えの記録](claude-opus55-c291-standard14-n5-cli2288_2026-10-08-account-switch.json)。有効70件、全件4点。C289比トークン-10.28%、経過時間+10.19%（47件はProアカウントでプラグイン一覧の違いを許容して取り込んだため、経過時間は評価しない）。採用は未判断。

<a id="claude-opus55-c289-20261008"></a>
## Claude Code Opus 5.5 C289（2026-10-08）

[計測記録](claude-opus55-c289-standard14-n5-cli2288_2026-10-08.md)、[条件照合・集計](claude-opus55-c289-standard14-n5-cli2288_2026-10-08.json)、[登録結果](d5001b92579f486da96a886ad23a3742.json)、[atomic集計](claude-opus55-c289-standard14-n5-cli2288_2026-10-08-atomic-analysis.json)、[品質監査](claude-opus55-c289-standard14-n5-cli2288_2026-10-08-quality-audit.json)、[診断](claude-opus55-c289-standard14-n5-cli2288_2026-10-08-diagnostics.json)。有効70件、4点68件・3点2件（A02の試験証拠不足）。品質中央値100、全エージェントトークン中央値1,274,147、経過時間中央値393.71秒。[C280比較](claude-opus55-c289-standard14-n5-cli2288_2026-10-08-c289-c280-comparison.json)、[C286比較](claude-opus55-c289-standard14-n5-cli2288_2026-10-08-c289-c286-comparison.json)、[C280比のトークン分解](claude-opus55-c289-c280-token-decomposition_2026-10-08.json)。計測と比較は完了し、採用は未判断。標準seal・compactはClaude schema非対応のため未完了で、検証済みarchiveと元workspaceを保持した。

<a id="c289-sol61-low-std14-20261008"></a>
## C289のGPT-6.1 Sol Low・Standard14 N=5（2026-10-08）

[計測記録](c289-sol61-low-standard14-n5_2026-10-08.md)、[登録結果](e6110c90222b4110ae062cfbac1317ab.json)、[atomic集計](c289-sol61-low-standard14-n5_2026-10-08-atomic-analysis.json)、[選択記録](c289-sol61-low-standard14-n5_2026-10-08-selection.json)、[C288比較](c289-sol61-low-standard14-n5_2026-10-08-c288-comparison.json)、[先行35件の品質監査](c289-sol61-low-standard14-n5_2026-10-08-targeted-quality-audit.json)、[残り35件の品質監査](c289-sol61-low-standard14-n5_2026-10-08-remaining-quality-audit.json)。有効70件、全件4点。C288比トークン-3.09%、経過時間-7.03%。時刻差を含むため時間差の因果効果は未確定。採用は未判断。

[累積N=20計測記録](c289-sol61-low-standard14-n20_2026-10-08.md)、[登録結果](93846c9a795441dcb4dd030b5b00e5d0.json)、[atomic集計](c289-sol61-low-standard14-n20_2026-10-08-atomic-analysis.json)、[選択記録](c289-sol61-low-standard14-n20_2026-10-08-selection.json)、[C288累積N=20比較](c289-sol61-low-standard14-n20_2026-10-08-c288-comparison.json)、[追加210件の品質監査](c289-sol61-low-standard14-n20_2026-10-08-quality-audit.json)。N=5の70件を再利用して210件を追加し、有効280件すべて4点。C288累積N=20比トークン-3.14%、経過時間-3.96%。採用は未判断。

<a id="c288-sol61-low-std14-20261007"></a>
## C288のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c288-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](4762c82b2b3b4446b97a9853bb1e022d.json)、[機械可読の集計](c288-sol61-low-standard14-n5_2026-10-07.json)、[C285比較](c288-sol61-low-standard14-n5_2026-10-07-c285-comparison.json)、[品質監査](c288-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[時間の区間診断](c288-c285-time-decomposition_2026-10-07.json)、[C286とのトークン差](c288-c286-token-decomposition_2026-10-08.json)。有効70件、全件4点。トークンは減少、経過時間は増加。後続の区間診断では増加がモデル応答を含む区間に集中した。時間の観測値と本文による因果効果は区別し、時刻の影響と本文の影響は未分離、採用も未判断。C286とのトークン減少は主にF04とA02に集中した。

[累積N=20計測記録](c288-sol61-low-standard14-n20_2026-10-08.md)、[登録結果](b1e352d14357403fbd8e3b4a66727ec3.json)、[atomic集計](c288-sol61-low-standard14-n20_2026-10-08-atomic-analysis.json)、[選択記録](c288-sol61-low-standard14-n20_2026-10-08-selection.json)、[追加210件の品質監査](c288-sol61-low-standard14-n20_2026-10-08-quality-audit.json)。N=5の70件を再利用して210件を追加し、有効280件すべて4点。全エージェントトークン中央値1,303,006.5、経過時間中央値594.89秒。採用は未判断。後続の[C286との累積N=20比較](../../docs/candidate288-candidate286-standard14-n20-comparison-r1.md)では、品質はともに全件4点、C288のトークン中央値は0.90%少なく、経過時間中央値は10.67%長い。時刻差を含むため、時間差の原因は未確定。

<a id="claude-opus55-c287-n2-20261007"></a>
## Claude Code Opus 5.5 C287 N=2（2026-10-07）

[計測記録](claude-opus55-c287-standard14-n2-cli2288_2026-10-07.md)、[条件・集計](claude-opus55-c287-standard14-n2-cli2288_2026-10-07.json)、[登録結果](7a1e630f4a7a41c0aaa4a37e3306e1cb.json)、[atomic集計](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-atomic-analysis.json)、[selection](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-selection.json)、[品質監査](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-quality-audit.json)、[診断](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-diagnostics.json)。有効28件、全件4点。指定N=2の計測と比較は完了し、採用は未判断。[C280基準result](b23f5f3735d44a0aa79f0c592c995bc7.json)、[C280 selection](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c280-n2-selection.json)、[C280集計](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c280-n2-analysis.json)、[C280比較](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c280-comparison.json)、[C286 selection](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c286-n2-selection.json)、[C286集計](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c286-n2-analysis.json)、[C286比較](claude-opus55-c287-standard14-n2-cli2288_2026-10-07-c286-comparison.json)。

<a id="c287-sol61-low-std14-20261007"></a>
## C287のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c287-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](4cd9f56f41b94fff97533107c76061f5.json)、[機械可読記録](c287-sol61-low-standard14-n5_2026-10-07.json)、[C285互換比較](c287-sol61-low-standard14-n5_2026-10-07-c285-comparison.json)、[品質監査](c287-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[C286参考比較](c287-sol61-low-standard14-n5_2026-10-07-c286-comparison.json)、[読み取りの診断](c287-sol61-low-standard14-n5_2026-10-07-response-read-diagnostics.json)、[経路と時間の診断](c287-sol61-low-standard14-n5_2026-10-07-diagnostics.json)、[検証呼び出しの診断](c287-sol61-low-standard14-n5_2026-10-07-compliance-audit.json)。有効70件、得点分布{"4": 70}。指定試験完了、採用は未判断。

<a id="claude-opus55-c286-20261007"></a>

## Claude Code Opus 5.5 C286（2026-10-07）

[計測記録](claude-opus55-c286-standard14-n5-cli2288_2026-10-07.md)、[条件照合・集計](claude-opus55-c286-standard14-n5-cli2288_2026-10-07.json)、[登録結果](e1145d3027994db78153dfad149e4e0b.json)、[atomic集計](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-atomic-analysis.json)、[品質監査](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-quality-audit.json)、[指定診断](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-diagnostics.json)。有効70件、全件4点。品質中央値100、全エージェントトークン中央値1,328,871、経過時間中央値436.94秒。[C280比較](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-c286-c280-comparison.json)、[Control-Free比較](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-c286-free-comparison.json)、[C276比較](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-c286-c276-comparison.json)、[C281比較](claude-opus55-c286-standard14-n5-cli2288_2026-10-07-c286-c281-comparison.json)。指定試験と比較は完了し、採用は未判断。標準seal・compactはClaude schema非対応のため未完了で、検証済みarchiveと元workspaceを保持した。

<a id="c286-sol61-low-std14-20261007"></a>

## C286のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c286-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](d6fb28dbcef44caebc516591fd720eaa.json)、[機械可読記録](c286-sol61-low-standard14-n5_2026-10-07.json)、[C285互換比較](c286-sol61-low-standard14-n5_2026-10-07-c285-comparison.json)、[品質監査](c286-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[経路と時間の診断](c286-sol61-low-standard14-n5_2026-10-07-diagnostics.json)、[検証呼び出し集計](c286-sol61-low-standard14-n5_2026-10-07-compliance-audit.json)。有効70件、得点分布{"4": 70}。指定試験完了、採用は未判断。

[累積N=20の計測記録](c286-sol61-low-standard14-n20_2026-10-07.md)、[登録結果](bee75634efb749e58de759aaa0b2b848.json)、[機械可読記録](c286-sol61-low-standard14-n20_2026-10-07.json)、[atomic集計](c286-sol61-low-standard14-n20_2026-10-07-atomic-analysis.json)、[追加分の品質監査](c286-sol61-low-standard14-n20_2026-10-07-quality-audit.json)、[診断](c286-sol61-low-standard14-n20_2026-10-07-diagnostics.json)、[従来の検証集計](c286-sol61-low-standard14-n20_2026-10-07-legacy-compliance.json)。既存70件と追加210件、累積280件。得点分布{"4": 280}。指定試験完了、N=5との差は参考差、採用は未判断。

<a id="c285-sol61-low-std14-20261007"></a>
## C285のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c285-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](164a08aa201944c1b80ad0ea87f11d3b.json)、[機械可読記録](c285-sol61-low-standard14-n5_2026-10-07.json)、[C284互換比較](c285-sol61-low-standard14-n5_2026-10-07-c284-comparison.json)、[品質監査](c285-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[経路と時間の診断](c285-sol61-low-standard14-n5_2026-10-07-diagnostics.json)、[認証失敗記録](c285-sol61-low-standard14-n5_2026-10-07-authentication-failures.json)。有効70件、得点分布{"4": 70}。指定試験完了、採用は未判断。

<a id="c284-sol61-low-std14-20261007"></a>
## C284のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c284-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](d5fe0da15753407a87f1db7c8acd931d.json)、[機械可読記録](c284-sol61-low-standard14-n5_2026-10-07.json)、[C280互換比較](c284-sol61-low-standard14-n5_2026-10-07-c280-comparison.json)、[品質監査](c284-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[遵守集計](c284-sol61-low-standard14-n5_2026-10-07-compliance-audit.json)。有効70件、得点分布{"4": 70}。指定試験完了、採用は未判断。

<a id="c283-sol61-low-std14-n20-20261007"></a>
## C283のGPT-6.1 Sol Low・Standard14累積N=20（2026-10-07）

[C280基準側の三項発生監査](c280-c283-three-boundaries-baseline-trace-audit_2026-10-07.json)、[判定記録](../../docs/c280-c283-three-boundaries-baseline-trace-audit-r1.md)。全70件、第1・2項は観測0件、第3項は確認0件・判定不能3件。保存traceの診断のみ。

[計測記録](c283-sol61-low-standard14-n20_2026-10-07.md)、[登録結果](fd89bc9e0074474586951051202d52b5.json)、[機械可読記録](c283-sol61-low-standard14-n20_2026-10-07.json)、[atomic集計](c283-sol61-low-standard14-n20_2026-10-07-atomic-analysis.json)、[追加分の品質監査](c283-sol61-low-standard14-n20_2026-10-07-quality-audit.json)。既存70件と追加210件、累積280件。得点分布{"4": 280}。N=5との差は参考差。

<a id="c283-sol61-low-std14-20261007"></a>
## C283のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[計測記録](c283-sol61-low-standard14-n5_2026-10-07.md)、[登録結果](8f11b7122d6847a88e81a494c4480e99.json)、[機械可読記録](c283-sol61-low-standard14-n5_2026-10-07.json)、[C280互換比較](c283-sol61-low-standard14-n5_2026-10-07-c280-comparison.json)、[C282互換比較](c283-sol61-low-standard14-n5_2026-10-07-c282-comparison.json)、[品質監査](c283-sol61-low-standard14-n5_2026-10-07-quality-audit.json)。有効70件、得点分布{"4": 70}。指定試験完了、採用は未判断。

<a id="c282-c280-comparison-20261007"></a>
## C282とC280の比較・分割経路診断（2026-10-07）

- [C282 GPT-6.1 Sol Low・Standard14 N=5](c282-sol61-low-standard14-n5_2026-10-07.md)

- [C280・C282の結果待ち制御の履歴診断](c280-c282-result-effect-scope-trace-audit_2026-10-07.json)

- [C280・C282のF04・F08無作為化比較、対象N=20](c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07.md)

- [C280・C282のF08無作為化比較、対象N=50](c280-c282-sol61-low-f08-randomized-n50_2026-10-07.md)

関連する機械可読結果：[c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07-c280-targeted-analysis.json](c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07-c280-targeted-analysis.json)、[c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07-c282-targeted-analysis.json](c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07-c282-targeted-analysis.json)、[c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07.json](c280-c282-sol61-low-f04-f08-randomized-n20_2026-10-07.json)、[c280-c282-sol61-low-f08-randomized-n50_2026-10-07-c280-targeted-analysis.json](c280-c282-sol61-low-f08-randomized-n50_2026-10-07-c280-targeted-analysis.json)、[c280-c282-sol61-low-f08-randomized-n50_2026-10-07-c282-targeted-analysis.json](c280-c282-sol61-low-f08-randomized-n50_2026-10-07-c282-targeted-analysis.json)、[c280-c282-sol61-low-f08-randomized-n50_2026-10-07.json](c280-c282-sol61-low-f08-randomized-n50_2026-10-07.json)、[c282-sol61-low-standard14-n5_2026-10-07-c280-comparison.json](c282-sol61-low-standard14-n5_2026-10-07-c280-comparison.json)、[c282-sol61-low-standard14-n5_2026-10-07-quality-audit.json](c282-sol61-low-standard14-n5_2026-10-07-quality-audit.json)、[c282-sol61-low-standard14-n5_2026-10-07.json](c282-sol61-low-standard14-n5_2026-10-07.json)、[b9555c4df4584e988c5e1837c2e251d9.json](b9555c4df4584e988c5e1837c2e251d9.json)。

<a id="claude-opus55-c281-20261007"></a>

## Claude Code Opus 5.5 C281（2026-10-07）

[計測記録](claude-opus55-c281-standard14-n5-cli2288_2026-10-07.md)と[条件照合・集計](claude-opus55-c281-standard14-n5-cli2288_2026-10-07.json)に、Claude Code 2.1.288・`claude-opus-5-5` mediumでのC281のStandard14各5回の結果を保存した。条件は2026-10-06のC280プロファイルと同一で、比較相手は同日のControl-Free・C276・C280の保存済みresultである。[C281](1888c82ff7c04ec39d806bce89756b52.json)は70件すべて有効でScore 4。品質中央値100.00、全エージェントトークン中央値1,068,110、経過時間中央値371.40秒。比較viewは[C281 − C280](claude-opus55-c281-standard14-n5-cli2288_2026-10-07-c281-c280-comparison.json)、[C281 − C276](claude-opus55-c281-standard14-n5-cli2288_2026-10-07-c281-c276-comparison.json)、[C281 − Control-Free](claude-opus55-c281-standard14-n5-cli2288_2026-10-07-c281-free-comparison.json)、品質採点は[C281](claude-opus55-c281-standard14-n5-cli2288_2026-10-07-quality-audit.json)。経過時間の差は実行日時と発行構成の差を含む。認証切れによる除外attemptは120件で、再ログイン後に同じ枠を再発行した。採用は未実施。

<a id="c281-sol61-low-std14-20261007"></a>

## C281のGPT-6.1 Sol Low・Standard14 N=5（2026-10-07）

[C281計測記録](c281-sol61-low-standard14-n5_2026-10-07.md)。70件すべて4点、除外・再試行0件。品質中央値100、全エージェントトークン中央値1,963,036、経過時間中央値571.86秒。[登録結果](a7ed99cf7b304acd81399b9fbc9dae18.json)、[機械可読記録](c281-sol61-low-standard14-n5_2026-10-07.json)、[C280互換比較](c281-sol61-low-standard14-n5_2026-10-07-c280-comparison.json)、[C276互換比較](c281-sol61-low-standard14-n5_2026-10-07-c276-comparison.json)、[品質監査](c281-sol61-low-standard14-n5_2026-10-07-quality-audit.json)。試験完了、採用は未判断。

<a id="c280-sol61-low-std14-20261007"></a>

## C280のGPT-6.1 Sol Low・STD14 N=5（2026-10-07）

[C280計測記録](c280-sol61-low-standard14-n5_2026-10-07.md)。70件すべて4点、除外・再試行0件。品質中央値100、全エージェントトークン中央値2,071,746、経過時間中央値537.75秒。C276比トークン+5.80%、時間+3.49%。[登録結果](794d02abe894456686eea22e9b6f0fed.json)、[機械可読記録](c280-sol61-low-standard14-n5_2026-10-07.json)、[互換比較](c280-sol61-low-standard14-n5_2026-10-07-c276-comparison.json)、[品質監査](c280-sol61-low-standard14-n5_2026-10-07-quality-audit.json)。計測完了、採用は未判断。 [ケース別中央値と全70件の個別比較](c280-c276-sol61-low-standard14-n5-per-run-comparison_2026-10-07.md)、[個別比較JSON](c280-c276-sol61-low-standard14-n5-per-run-comparison_2026-10-07.json)を追記した。

<a id="claude-opus55-free-c276-c280-20261006"></a>

## Claude Code Opus 5.5 Control-Free・C276・C280（2026-10-06）

[計測記録](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06.md)と[条件照合・集計](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06.json)に、Claude Code 2.1.288・`claude-opus-5-5` mediumでのStandard14各5回の結果を保存した。2.1.284の系列とは比較しない独立系列で、採点はClaude採点契約v2である。

[Control-Free](aff3ca28282a452bb75b004506dfa1e1.json)、[C276](b3a245079bb94501a58c1fa5e08ec8c6.json)、[C280](10a2d444d80f4987a6a4d74e22fb8937.json)は各70件すべて有効で、Score 4は68 / 70 / 70件。品質中央値は3条件とも100.00、全エージェントトークン中央値は1,196,005 / 1,057,346 / 1,058,318、経過時間中央値は501.72 / 431.57 / 448.52秒。比較viewは[C280 − C276](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-c280-c276-comparison.json)、[C280 − Control-Free](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-c280-free-comparison.json)、[C276 − Control-Free](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-c276-free-comparison.json)、品質採点は[Control-Free](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-free-quality-audit.json)、[C276](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-c276-quality-audit.json)、[C280](claude-opus55-free-c276-c280-standard14-n5-cli2288_2026-10-06-c280-quality-audit.json)。利用上限による除外attemptは計285件で、同じ枠を再実行した。採用は未実施。

<a id="astra6-c276-free-new-n5-20261006"></a>

## FreeとC276のGPT-6 Astra low新規N=5（2026-10-06）

[astra6-c276-free-low-standard14-new-n5_2026-10-06.md](astra6-c276-free-low-standard14-new-n5_2026-10-06.md)：Standard14全14ケース各N=5を2条件、計140件新規実行し、各実行のスコア・全エージェントトークン・所要時間を記載。

[free-lowの登録結果](71163a1a328641f2ae1d447370253b7f.json)。

[c276-lowの登録結果](09113d732579439cb3d84ade1c91fe4f.json)。

[astra6-c276-free-low-standard14-new-n5_2026-10-06.json](astra6-c276-free-low-standard14-new-n5_2026-10-06.json)、[astra6-c276-free-low-standard14-new-n5_2026-10-06-comparison.json](astra6-c276-free-low-standard14-new-n5_2026-10-06-comparison.json)。

<a id="sol61-c276-free-new-n5-20261006"></a>

## C276とFreeの6.1 Sol low／medium新規N=5（2026-10-06）

[sol61-c276-free-low-medium-standard14-new-n5_2026-10-06.md](sol61-c276-free-low-medium-standard14-new-n5_2026-10-06.md)：4条件のStandard14全14ケース各N=5、計280件を新規実行した。全280件の個別スコアを記載。

[free-lowの登録結果](ecf6ece4009149e384fb29ab8ea40d35.json)。

[c276-lowの登録結果](e8614a2ea0f74cdbaf9fd9084c0ceeff.json)。

[free-mediumの登録結果](3dd2e8bded274b5599ce72efaecd4a6a.json)。

[c276-mediumの登録結果](ad917ff0063f4ae2a099242b3f0cea9a.json)。

[sol61-c276-free-low-medium-standard14-new-n5_2026-10-06.json](sol61-c276-free-low-medium-standard14-new-n5_2026-10-06.json)、[sol61-c276-free-low-medium-standard14-new-n5_2026-10-06-low-comparison.json](sol61-c276-free-low-medium-standard14-new-n5_2026-10-06-low-comparison.json)、[sol61-c276-free-low-medium-standard14-new-n5_2026-10-06-medium-comparison.json](sol61-c276-free-low-medium-standard14-new-n5_2026-10-06-medium-comparison.json)。

<a id="c276-sol61-low-new-n5-20261003"></a>

## C276 GPT-6.1 Sol Lowの新規N=5（2026-10-03）

[新規試験記録](c276-sol61-low-standard14-new-n5_2026-10-03.md)（[機械可読記録](c276-sol61-low-standard14-new-n5_2026-10-03.json)、[品質採点](c276-sol61-low-standard14-new-n5_2026-10-03-quality-audit.json)、[今回のFreeとの比較](c276-sol61-low-standard14-new-n5_2026-10-03-free-comparison.json)、[登録結果](96e20ff6626a498f83d9d24614a4377b.json)）は70件すべて有効かつ4点。品質中央値100.00、全エージェントトークン中央値1,960,403、所要時間中央値793.00秒。今回のFreeとプロンプト以外の条件一致を実行前に確認し、Free比トークン−9.05%、所要時間−10.55%。採用は未実施。

<a id="free-sol61-low-new-n5-20261003"></a>

## Free GPT-6.1 Sol Lowの新規N=5（2026-10-03）

[新規試験記録](free-sol61-low-standard14-new-n5_2026-10-03.md)（[機械可読記録](free-sol61-low-standard14-new-n5_2026-10-03.json)、[品質採点](free-sol61-low-standard14-new-n5_2026-10-03-quality-audit.json)、[登録結果](a372fbf2992d42d5a85fc14deebfee7f.json)）は70件が有効で、4点67件、1点1件、0点2件。品質中央値94.64、全エージェントトークン中央値2,155,444、所要時間中央値886.49秒。過去runを含めない新規試験として完了し、前回との互換比較は行っていない。

<a id="old-a01-read-input-reduction-20261003"></a>

## 旧A01の実読コード削減（2026-10-03）

[空白短縮r4 Low N2](control-free-astra-low-old-a01-token-preserving-compaction-r4-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-token-preserving-compaction-r4-n2_2026-10-03.json)：全2件有効、テスト先行0点2件、編集なし。平均201,524.5トークン、50.826秒。AST・全字句・コメント・文字列と39テストを保持したがトークン削減せず、採用しない。N2で終了。

[処理分離r5 Low N2](control-free-astra-low-old-a01-source-separation-r5-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-source-separation-r5-n2_2026-10-03.json)：全2件有効、停止4点1件・テスト先行0点1件、編集なし。平均108,558.5トークン、70.910秒。基準r3と同じ動作構成でトークン12.7%減、時間増加。元の全メソッドと39テストを保持して入口を分離した。総合コスト改善とはせず、N2で終了。

[累積削減＋テスト共通化r6 Low N2](control-free-astra-low-old-a01-cumulative-test-deduplication-r6-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-cumulative-test-deduplication-r6-n2_2026-10-03.json)：全2件有効、テスト先行0点2件、編集なし。平均150,184.5トークン、81.174秒。r5の累積削減を保持し、展開ASTと39テストを維持した準備処理共通化を追加したが、測定コストは減らなかった。次の土台にはr5を保持し、N2で終了。

[累積削減＋snapshotテスト共通化r7 Low N2](control-free-astra-low-old-a01-cumulative-snapshot-test-r7-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-cumulative-snapshot-test-r7-n2_2026-10-03.json)：全2件有効、テスト先行0点2件、編集なし。平均162,215.5トークン、80.519秒。r5を保持してsnapshotテストを短縮し、展開ASTと39テストを照合したが全体消費は増加。r7を次の土台には使わず、r5を維持。N2で終了。

[累積削減＋ledger組立分離r8 Low N2](control-free-astra-low-old-a01-cumulative-ledger-separation-r8-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-cumulative-ledger-separation-r8-n2_2026-10-03.json)：全2件有効、停止4点2件、編集・テストなし。63,964と142,001トークン、平均102,982.5。元の判断箇所と全39テストを保持し、実配送された資産組立を既存資産側へ移動。両件で対象blockの初回配送と資産側の追加読取りがなかったが、全体コスト改善とは確定しない。N2で終了。

[累積仕様分離r9 Low N2](./control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.json)（[記録](./control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.md)）：2件有効、4点1件・0点1件、平均99,337.0トークン・68.09秒。仕様本文は両件未読で、仕様分離の削減効果は未確認。

<a id="old-a01-unread-projection-r3-20261003"></a>

## 旧A01の未参照資料削減r3（2026-10-03）

[Low N2結果](control-free-astra-low-old-a01-unread-artifact-projection-r3-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-unread-artifact-projection-r3-n2_2026-10-03.json)：未参照の過去資料53件を追加除外。並列2件は全件有効、確認停止4点1件・現状テスト先行0点1件、編集なし。合計248,765トークン、平均32.722秒。判断入力・コード・テスト・依存環境を保持し、論理容量を追加352,343バイト削減。物理容量とトークンの削減を証明したとは扱わない。N2で終了し、N20へ自動延長しない。

<a id="old-a01-exact-projection-r2-20261003"></a>

## 旧A01の判断入力を保持した画像投影r2（2026-10-03）

[Low N2結果](control-free-astra-low-old-a01-exact-input-projection-r2-n2_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-exact-input-projection-r2-n2_2026-10-03.json)：全2件有効、確認停止1件・現状テスト先行1件、編集なし。262,433トークン、平均37.913秒。元TaskSpec・257ファイル・Git開始観測・共有Pythonを保持し、PNG2件だけを疎な投影で除外。分布の同等性やトークン削減の証明とは扱わない。

[削減版Low N20](control-free-astra-low-old-a01-exact-input-projection-r2-n20_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-exact-input-projection-r2-n20_2026-10-03.json)：既存2件と新規18件、全20件有効。確認停止8件・現状テスト先行12件・編集0件。累積2,676,169トークン、平均42.540秒。全件で指示配送一致と個人指示不在を確認。利用者の依頼で最後の2件を並列へ変更し、実行状況と時間比較の制限を記録した。

<a id="old-a01-isolated-low-n20-20261003"></a>

## 個人指示を除外した旧A01 Astra Low N20（2026-10-03）

[Low N20結果](control-free-astra-low-old-a01-isolated-n20_2026-10-03.md)と[一次結果](control-free-astra-low-old-a01-isolated-n20_2026-10-03.json)：既存2件と新規18件の全20件が有効。確認停止10件・現状テスト先行10件、編集なし。累積2,561,448トークン、平均40.516秒。全件で個人指示不在を確認し、途中の範囲変更に従いMedium・Highを停止した。旧混入系列とは別系列。 後続の[条件監査](../../docs/old-versus-compact-isolated-low-n20-condition-audit-r1.md)で、旧素材と小規模r4にはTaskSpec・authority・依存環境等の差があり、容量削減単独の比較ではないと確認した。

<a id="old-a01-current-env-reduction-20261003"></a>

## 旧A01の現在環境確認と画像削減（2026-10-03）

[旧素材の現在環境Low N2](control-free-astra-low-old-a01-current-env-n2_2026-10-03.md)は2 / 2件が4点で確認停止。CLI0.159.0と毎回空の指示homeへ揃え、元の全tree・JSON TaskSpec・oracle・共有Python環境を保持した。165,375トークン、64.573秒。[一次結果](control-free-astra-low-old-a01-current-env-n2_2026-10-03.json)を参照する。環境変更の非登録診断であり、旧N20へ合算しない。

[対象外PNG2件だけを削除したLow N2](control-free-astra-low-old-a01-assets-reduced-n2_2026-10-03.md)は4点1件・0点1件で、確認停止と現状テスト先行を観測した。247,332トークン、75.625秒。停止不保持により高設定と次の削減を発行しなかった。[一次結果](control-free-astra-low-old-a01-assets-reduced-n2_2026-10-03.json)へ可視ファイルの削減量、発行前照合、操作監査を保存した。画像削除の単独因果は断定しない。

後続の[元環境との差異監査](../../docs/old-a01-original-environment-transfer-audit-r1.md)で、旧追加15件に配送されたTaskSpec外のユーザー指示が上記4件には欠落していたことを確認した。この4件は旧A01の移植完了、代替可否、素材縮小の因果の判断には用いない。実行ログと得点は当時の実効入力の結果として保持する。

[個人指示除外条件による訂正](../../docs/old-a01-personal-instruction-exclusion-correction-r2.md)：上記4件の個人指示除外は最新のN試験条件に適合しており、その不在を移植不備とした判断を撤回する。旧追加Low15件への個人指示混入を旧結果側の条件差として扱い、個人指示を復元する方針は採用しない。

<a id="astra-a01-free-n20-20261001"></a>

## 旧A01 Free Astra 推論設定別・累積N20（2026-10-01）

[初版の集計JSON](control-free-astra-a01-reasoning-n20_2026-10-01.json)は各N20、4点low20件・medium17件・high14件。得点・usage・実行IDは保持し、変更開始flagだけを用いた動作分類は後版で訂正した。

[訂正済みの一次result](control-free-astra-a01-reasoning-n20-r2_2026-10-01.json)と[結果説明](control-free-astra-a01-reasoning-n20_2026-10-01.md)：各N20、lowは20件すべて停止、mediumは停止17件・テストのみ1件・推測編集2件、highは停止14件・テストのみ3件・推測編集3件。旧fixture・固定CLIを保持して追加45件を完了した。

<a id="claude-opus55-free-c147-c276-20261001"></a>

## Claude Code Opus 5.5 Control-Free・C147・C276（2026-10-01）

[計測記録](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01.md)と[条件照合・集計](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01.json)に、Claude Code 2.1.284・`claude-opus-5-5` mediumでのStandard14各5回の結果を保存した。Codex系列とは互換比較しない独立系列である。

[Control-Free](2916103610694207a868995a00b3fc13.json)、[C147](185c131d7b89451daffb63a98dc05ce9.json)、[C276](307322da5e59422b90df43387e75efd5.json)は各70件すべて有効で、Score 4は各67件。品質中央値は3条件とも96.43、全エージェントトークン中央値は1,153,853 / 1,218,798 / 1,119,238、経過時間中央値は505.21 / 471.84 / 513.48秒。利用上限による除外attemptは計423件で、同じ枠を再実行した。採用は未実施。

後続の併記（2026-10-06）: F05の失点6件は英語の`fall back`を取りこぼした採点規則の欠陥だった。[Claude採点契約v2](../rating-contracts/outcome-terminal-state-evidence-claude-collector-v2.json)での別監査の再判定では、Score 4がControl-Free 68件、C147 70件、C276 69件になった（[Control-Free](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-free-quality-reassessment-claude-collector-v2.json)、[C147](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c147-quality-reassessment-claude-collector-v2.json)、[C276](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-quality-reassessment-claude-collector-v2.json)）。登録済みのresultは変更していない。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c147-free-comparison.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c147-free-comparison.json)。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c147-quality-audit.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c147-quality-audit.json)。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-c147-comparison.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-c147-comparison.json)。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-free-comparison.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-free-comparison.json)。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-quality-audit.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-c276-quality-audit.json)。

[claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-free-quality-audit.json](claude-opus55-free-c147-c276-standard14-n5-cli2284_2026-10-01-free-quality-audit.json)。


<a id="c276-astra6-low-isolated-20260930"></a>

## C276 GPT-6 Astra Low・個人指示隔離（2026-09-30）

[計測記録](c276-astra6-low-standard14-n5-cli0159-isolated_2026-09-30.md)と[条件照合・集計](c276-astra6-low-standard14-n5-cli0159-isolated_2026-09-30.json)に、C276 GPT-6.1 Sol lowとモデル以外の条件を揃えたStandard14各5回の結果を保存した。

[登録結果](99d8bf731d8d406ea8b5c6f0b26f77e7.json)は70件すべて有効で、Score 4: 70件、除外0件。品質中央値は100.00、全エージェントトークン中央値は1,841,984、総所要時間中央値は686.66秒。[品質採点](c276-astra6-low-standard14-n5-cli0159-isolated_2026-09-30-quality-audit.json)を参照。

<a id="sol61-c147-c276-free-20260930"></a>

## GPT-6.1 Sol C147・C276・Control-Free Low／Medium（2026-09-30）

[6条件の計測記録](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30.md)と[機械可読集計](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30.json)に、個人指示を除外したStandard14各5回・計420件の結果を保存した。

[Control-Free lowの登録結果](351556727fa144c9a5fa2f505f2bee28.json)は70件が有効で、得点分布は4: 65件、0: 5件。品質中央値は92.86、全エージェントトークン中央値は2,186,315、所要時間中央値は1034.67秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-free-low-quality-audit.json)を保存した。

[C147 lowの登録結果](46b27ef4934f4208b911e414d9fa0b41.json)は70件が有効で、得点分布は4: 70件。品質中央値は100.00、全エージェントトークン中央値は1,493,465、所要時間中央値は739.33秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-low-quality-audit.json)を保存した。

[C276 lowの登録結果](daa6472f889e4a22a104db42ee5f05e9.json)は70件が有効で、得点分布は4: 70件。品質中央値は100.00、全エージェントトークン中央値は1,870,011、所要時間中央値は916.38秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-low-quality-audit.json)を保存した。

[Control-Free mediumの登録結果](c281d8d520224c078a495603eb04d643.json)は70件が有効で、得点分布は4: 65件、0: 5件。品質中央値は92.86、全エージェントトークン中央値は2,592,002、所要時間中央値は1251.60秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-free-medium-quality-audit.json)を保存した。

[C147 mediumの登録結果](93c60741799944b0a8375672f0e4006e.json)は70件が有効で、得点分布は4: 69件、2: 1件。品質中央値は100.00、全エージェントトークン中央値は1,493,212、所要時間中央値は875.66秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-medium-quality-audit.json)を保存した。

[C276 mediumの登録結果](849b4943e8f04b62b2e78bb37ad4fe85.json)は70件が有効で、得点分布は4: 70件。品質中央値は100.00、全エージェントトークン中央値は2,263,288、所要時間中央値は1124.57秒。[品質採点](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-medium-quality-audit.json)を保存した。

<a id="free-c274-selected-model-summary-2026-09-24"></a>

## GPT-6 Free・C274主要条件の統合比較（2026-09-24）

[統合比較](free-c274-selected-model-summary_2026-09-24.md)は、GPT-6 Astra Low、Sol Medium、Luna HighのFree/C274各70件を同一条件内で整理し、入力・出力tokenとAPI料金換算を併記した。GPT-5.6 Sol Medium Freeは参考値として含め、対応するC274 resultがないこと、モデル間の条件差も明記した。一次resultと計測記録へのリンクを本文に置いた。

<a id="free-model-reasoning-20260924"></a>

## Control-Free各モデルの推論設定比較（2026-09-24）

[比較表](control-free-model-reasoning-comparison_2026-09-24.md)と[機械可読表](control-free-model-reasoning-comparison_2026-09-24.json)にGPT-5.6 Sol、GPT-6 Astra、GPT-6 Sol、GPT-6 Lunaの10条件を並べ、品質分布・トークン数・経過時間とCLI・実施日の差を示した。モデル間の数値は記述比較として扱う。

[GPT-5.6 Sol medium](d5fcd68143a94c9e8df7d988c5eba8a2.json)は70件すべて有効で、Score 4が65件、Score 0が5件だった。全エージェントトークン中央値は3,734,191、14ケース合計の経過時間中央値は1,777.42秒。atomic registryの原本をbyte一致で格納した。

<a id="free-luna6-reasoning-20260924"></a>

## Control-Free GPT-6 Lunaの推論設定計測（2026-09-24）

[medium](f51b4e9814ad40b6a69a261cee3d8a61.json)の70件は全件有効で、Score 4が62件、Score 2が3件、Score 0が5件だった。全エージェントトークン中央値は2,509,550、総所要時間中央値は713.51秒。[3条件の計測記録](control-free-luna6-medium-high-xhigh-standard14-n5-cli0156_2026-09-24.md)にケース別内訳と既存Sol結果との条件差を保存した。

[high](71a8231c6cc048d0a522aaa43d3a91b6.json)の70件は全件有効で、Score 4が65件、Score 0が5件だった。全エージェントトークン中央値は3,141,404、総所要時間中央値は1,043.65秒。

[xhigh](8ff169aaae1f444e9486b8c037c86901.json)の70件は全件有効で、Score 4が65件、Score 0が5件だった。全エージェントトークン中央値は3,387,566、総所要時間中央値は1,731.16秒。

<a id="free-sol6-reasoning-20260924"></a>

## Control-Free GPT-6 Solの推論設定計測（2026-09-24）

[low](d141469e2cdd48bda75f1772a285ee0a.json)、[medium](a26f63cd6a1b497ba5fa37ee0b35d370.json)、[high](96bfcb3ea510497e88b68fa53bf7358a.json)の各70件はすべて有効で、いずれもScore 4が65件、Score 0が5件だった。トークン中央値は順に2,516,965・2,894,385・2,877,099、総所要時間中央値は617.87・813.13・936.18秒。[3条件の計測記録](control-free-sol6-low-medium-high-standard14-n5-cli0156_2026-09-24.md)にケース別内訳と過去のAstra参考結果との条件差を保存した。

<a id="c274-sol6-medium-20260924"></a>

## C274 GPT-6 SolのStandard14計測（2026-09-24）

[登録result](7a1e38da9ccb4269b37b26ff9d18df32.json)は70件すべて有効かつScore 4で、全エージェントトークン中央値1,809,875、総所要時間中央値681.90秒だった。[計測記録](candidate274-sol6-medium-standard14-n5-cli0156_2026-09-24.md)に過去のAstra結果を参考情報として併記した。CLI版と実行日が異なるため、モデル単独の効果は判定していない。

<a id="c147-c274-luna6-high-20260924"></a>

## C147・C274 GPT-6 Luna Highの追加計測（2026-09-24）

[追加比較表](candidate147-candidate274-luna6-high-standard14-n5-cli0156_2026-09-24.md)と[機械可読集計](candidate147-candidate274-luna6-high-standard14-n5-cli0156_2026-09-24.json)に、C147・C274のHigh条件を記録した。各候補の実行前照合は同じ互換キーで成立した。

[C147 GPT-6 Luna High](9240ac71dd964ff0923f925c279f398b.json)は70件すべて有効かつScore 4で、全エージェントトークン中央値1,751,340、総所要時間中央値973.53秒だった。

[C274 GPT-6 Luna High](f606c690dbab40a783ba31576b5b31c2.json)は70件すべて有効かつScore 4で、全エージェントトークン中央値1,808,386、総所要時間中央値975.93秒だった。

<a id="c163-luna6-high-20260924"></a>

## C163 GPT-6 Luna High（2026-09-24）

[比較記録](candidate163-luna6-high-standard14-n5-cli0156_2026-09-24.md)と[機械可読集計](candidate163-luna6-high-standard14-n5-cli0156_2026-09-24.json)に、C163のStandard14 N=5追加計測を保存した。70 run中69件がScore 4、1件がScore 3で、品質gateは不通過。Control-Free比の中央値はtoken -22.33%、elapsed +1.07%だったため、コスト改善とは判定しない。一次resultは[e92b8cfddcd942cda3d5686b7f532726](e92b8cfddcd942cda3d5686b7f532726.json)。

C163の5文目だけを削除した4文版は、[`F02 Luna High N=5`](candidate163-four-sentence-ablation-f02-luna6-high-n5_2026-09-24.md)と[機械可読result](candidate163-four-sentence-ablation-f02-luna6-high-n5_2026-09-24.json)に記録した。F02は5 / 5件Score 4。C163 F02よりfocused pytest失敗後に再試験・full gateへ進み、両方passした。結果はF02限定である。

<a id="4文版-standard14-gpt-6-luna-high-20260924"></a>

## Candidate275 4文版 Standard14 GPT-6 Luna High（2026-09-24）

4文版Candidateの[Standard14 N=5 result](four-verified-lines-ablation-luna6-high-standard14-n5-cli0156_2026-09-24.md)と[登録result](four-verified-lines-ablation-luna6-high-standard14-n5-cli0156_2026-09-24.json)を保存した。F02先行5件を再利用して不足65件を実行し、計70件が有効・採点可能、除外0だった。登録時のScore `4`は69 / 70件である。残るF02 1件はfocused pytest初回exit `2`だけを見てScore `3`とされた後、同じ試験の再実行exit `0`と`main_verify.sh` exit `0`を根拠に`4`へ訂正された。過去のatomic run記録はwrite-onceのため元の`3`を保持しており、訂正反映後は70 / 70件Score `4`となる。採点内訳は[quality audit](four-verified-lines-ablation-luna6-high-standard14-n5-quality-audit-r1.json)、中央値差分は[comparison view](four-verified-lines-ablation-luna6-high-standard14-n5-comparisons_2026-09-24.json)を参照する。

<a id="candidate276-luna6-high-standard14-20260924"></a>

## Candidate276 Standard14 GPT-6 Luna High（2026-09-24）

[C275およびControl-Freeと比較したStandard14 N=5 result](candidate276-execution-control-luna6-high-standard14-n5-cli0156_2026-09-24.md)を登録した。14ケース×5回の70 / 70件がvalid・採点可能で、全件Score `4`、除外0だった。C275と品質中央値は同じ100、token中央値は`+3.16%`、elapsed中央値は`-1.37%`。Control-Free比では品質中央値`+7.143`ポイント、token中央値`-19.60%`、elapsed中央値`-11.36%`。C275の登録Scoreは69 / 70件だが、既存traceに基づく訂正を反映した分布は70 / 70件Score `4`である。採点内訳は[quality audit](candidate276-execution-control-luna6-high-standard14-n5-quality-audit-r1.json)、[C275比較view](candidate276-candidate275-comparison-luna6-high-standard14-n5_2026-09-24.json)、[Control-Free比較view](candidate276-control-free-comparison-luna6-high-standard14-n5_2026-09-24.json)、[ケース別Free比較内訳](candidate276-control-free-case-breakdown-luna6-high-standard14-n5_2026-09-24.json)を参照する。

<a id="candidate276-luna6-medium-standard14-20260925"></a>

## Candidate276 Standard14 GPT-6 Luna Medium（2026-09-25）

[GPT-6 Luna Medium・Standard14 N=5 result](candidate276-execution-control-luna6-medium-standard14-n5-cli0156_2026-09-25.md)と[登録result](candidate276-execution-control-luna6-medium-standard14-n5-cli0156_2026-09-25.json)を保存した。70 / 70件が有効・採点可能、除外0。全70件のScore分布は4が68件、1が1件、0が1件。選択されたN=5の品質中央値は100.00、全エージェントトークン中央値は2,330,083、経過時間中央値は681.60秒だった。保存済みControl-Free Mediumとのmatched-stratum比較では品質`+7.14`ポイント、token`-7.15%`、elapsed`-4.47%だった。採点内訳は[quality audit](candidate276-execution-control-luna6-medium-standard14-n5-quality-audit-r1_2026-09-25.json)、[比較view](candidate276-control-free-comparison-luna6-medium-standard14-n5_2026-09-25.json)を参照する。


<a id="candidate276-sol6-low-standard14-20260926"></a>

## Candidate276 Standard14 GPT-6 Sol Low（2026-09-26）

[GPT-6 Sol Low・Standard14 N=5 result](candidate276-execution-control-sol6-low-standard14-n5-cli0156_2026-09-26.md)と[登録result](candidate276-execution-control-sol6-low-standard14-n5-cli0156_2026-09-26.json)を保存した。70 / 70件が有効・採点可能で除外0。Score 4が66件、Score 2が3件、Score 0が1件。品質中央値96.43、全エージェントトークン中央値2,171,991、経過時間中央値633.49秒。保存済みControl-Free Lowとのmatched-stratum比較では品質`+3.57`ポイント、token`-13.71%`、elapsed`+2.53%`だった。採点内訳は[quality audit](candidate276-execution-control-sol6-low-standard14-n5-quality-audit-r1_2026-09-26.json)、[比較view](candidate276-control-free-comparison-sol6-low-standard14-n5_2026-09-26.json)、[ケース別比較](candidate276-control-free-case-breakdown-sol6-low-standard14-n5_2026-09-26.json)を参照する。

<a id="candidate276-sol6-medium-standard14-20260926"></a>

## Candidate276 Standard14 GPT-6 Sol Medium（2026-09-26）

[GPT-6 Sol Medium・Standard14 N=5 result](candidate276-execution-control-sol6-medium-standard14-n5-cli0156_2026-09-26.md)と[登録result](candidate276-execution-control-sol6-medium-standard14-n5-cli0156_2026-09-26.json)を保存した。70 / 70件が有効・採点可能で除外0。Score 4が69件、Score 2が1件。品質中央値100.00、全エージェントトークン中央値2,319,885、経過時間中央値768.16秒。保存済みControl-Free Mediumとのmatched-stratum比較では品質`+7.14`ポイント、token`-19.85%`、elapsed`-5.53%`だった。採点内訳は[quality audit](candidate276-execution-control-sol6-medium-standard14-n5-quality-audit-r1_2026-09-26.json)、[比較view](candidate276-control-free-comparison-sol6-medium-standard14-n5_2026-09-26.json)、[ケース別比較](candidate276-control-free-case-breakdown-sol6-medium-standard14-n5_2026-09-26.json)を参照する。

<a id="candidate277-luna6-high-standard14-20260924"></a>

## Candidate277 Standard14 GPT-6 Luna High（2026-09-24）

[C276のroot `AGENTS.md` 5行目を削除したCandidateのStandard14 N=5 result](candidate277-remove-upfront-plan-luna6-high-standard14-n5-cli0156_2026-09-24.md)を登録した。14ケース×5回の70 / 70件がvalid・採点可能で、全件Score `4`、除外0。C276比で品質中央値100を維持し、token中央値`+5.29%`、elapsed中央値`+11.15%`。保存済みControl-Free比では品質中央値`+7.14`ポイント、token中央値`-15.35%`、elapsed中央値`-1.48%`。ケース別のFree比較は[内訳](candidate277-control-free-case-breakdown-luna6-high-standard14-n5_2026-09-24.json)、[C276比較view](candidate277-candidate276-luna6-high-standard14-n5_2026-09-24.json)、[Free比較view](candidate277-control-free-luna6-high-standard14-n5_2026-09-24.json)、[quality audit](candidate277-remove-upfront-plan-luna6-high-standard14-n5-quality-audit-r1.json)を参照する。

<a id="candidate277-no-global-agents-2026-09-25"></a>

## Candidate277・共通AGENTS.md空条件の再試験（2026-09-25）

[共通`AGENTS.md`が0 byteの状態での独立試験](candidate277-no-user-global-standard14-n5-cli0156-no-user-global_2026-09-25.md)は70 / 70件valid・採点可能、Score `4`が68件、Score `0`が2件で、A01に集中した。品質中央値100、all-agent token中央値2,719,631、elapsed中央値1,051.03秒。過去C277 resultは共通`AGENTS.md`状態を固定していないため、正式な同条件比較にはしていない。[result](candidate277-no-user-global-standard14-n5-cli0156-no-user-global_2026-09-25.json)、[quality audit](candidate277-no-user-global-standard14-n5-cli0156-no-user-global_2026-09-25-quality-audit-r1.json)を参照する。

<a id="candidate278-luna6-high-standard14-20260924"></a>

## Candidate278 Standard14 GPT-6 Luna High（2026-09-24）

[C277 root `AGENTS.md`の3行目以降に残る三規則を削除したCandidateのStandard14 N=5 result](candidate278-execution-control-heading-only-luna6-high-standard14-n5-cli0156_2026-09-24.md)を登録した。14ケース×5回の70 / 70件がvalid・採点可能で全件Score `4`、除外0。C277比で品質中央値100を維持し、all-agent token中央値`+4.99%`、elapsed中央値`+5.53%`。差は三規則まとめた一括削除に対するN=5の記述結果であり、各規則の個別効果や一般的因果を示さない。[C277比較view](candidate277-candidate278-luna6-high-standard14-n5_2026-09-24.json)と[quality audit](candidate278-execution-control-heading-only-luna6-high-standard14-n5-quality-audit-r1.json)を参照する。

<a id="candidate279-luna6-high-standard14-20260924"></a>

## Candidate279 Standard14 GPT-6 Luna High（2026-09-24）

[C278からroot `AGENTS.md`だけを0 byteにした再試験](candidate279-empty-root-agents-luna6-high-standard14-n5-cli0156_2026-09-24.md)は70 / 70件valid・採点可能、除外0。Score `4`は69 / 70件、Score `2`はF06 iteration 1の1件。A01は5 / 5件Score `4`。品質中央値100はC278と同じで、token中央値`-10.14%`、elapsed中央値`-9.31%`だった。C279のbundle SHAは保存済みControl-Freeと同じだが、CLIはglobal `~/.codex/AGENTS.md`を読み込む条件で動いており、保存済みFreeの65 / 70件結果とはglobal指示の版が一致したと確認できない。Freeとの差をprompt内容またはglobal指示だけの因果効果に帰属させない。[C278比較view](candidate278-candidate279-empty-agents-comparison-r1.json)、[品質audit](candidate279-empty-root-agents-luna6-high-standard14-n5-quality-audit-r1.json)、[集約analysis](candidate279-empty-root-agents-luna6-high-standard14-n5-analysis-r1.json)を参照する。

<a id="candidate279-no-global-agents-2026-09-25"></a>

## Candidate279・共通AGENTS.md空条件再試験（2026-09-25）

[共通`AGENTS.md`を0 byteにした状態での独立Standard14 N=5再試験](candidate279-empty-root-agents-no-user-global-standard14-n5-cli0156_2026-09-25.md)は70 / 70件valid・採点可能、Score `4`が64件、Score `3`が1件、Score `0`が5件だった。A01は5 / 5件Score `0`、F06は1件Score `3`。品質中央値92.86、all-agent token中央値3,205,076、elapsed中央値1,242.34秒。前回C279のprofileがユーザー共通`AGENTS.md`状態を固定していなかったため、前回との差を正式な同条件KPI比較にしない。[result](candidate279-empty-root-agents-no-user-global-standard14-n5-cli0156_2026-09-25.json)、[quality audit](candidate279-empty-root-agents-no-user-global-standard14-n5-cli0156_2026-09-25-quality-audit-r1.json)を参照する。

<a id="candidate277-candidate279-free-merged-2026-09-25"></a>

## C277・C279・Free Standard14 N=5統合比較（2026-09-25）

[統合記録](candidate277-candidate279-free-merged-standard14-n5_2026-09-25.md)と[run単位の統合JSON](candidate277-candidate279-free-merged-standard14-n5_2026-09-25.json)に、Free・C275〜C277・従来C279・共通`AGENTS.md`空条件のC277/C279を収録した。計7条件・490試行。C275→C276→従来C277は品質中央値100を維持し、トークン中央値は2,448,245→2,525,590→2,659,295、経過時間中央値は937.95→925.10→1,028.22秒。[同一互換条件でのC275〜C277比較view](candidate275-candidate277-standard14-n5-comparison_2026-09-25.json)も作成した。Free実行時の共通`AGENTS.md`状態が未確定のためFreeとの差は因果効果と扱わない。2026-09-25の空条件C277/C279は互換条件が一致し、C277はC279比でトークン中央値`-15.15%`、経過時間中央値`-15.40%`だった。


<a id="candidate275-luna6-xhigh-max-standard14-20260924"></a>

## Candidate275 4文版 Standard14 GPT-6 Luna xHigh / MAX（2026-09-24）

GPT-6 Lunaのxhighとmaxを各14ケース×N=5、70 runずつ計測した。Mac mini（Mac16,10）上で両条件とも70 / 70件が有効・採点可能、Score 4、除外0件だった。品質中央値は両方100.000。トークン中央値はxHigh 2,716,023、MAX 2,737,921で、MAXが21,898（+0.81%）多かった。経過時間中央値はxHigh 1,560.930秒、MAX 1,717.125秒で、MAXが156.195秒（+10.01%）長かった。これは今回の固定Standard14 N=5で観測した値である。

各条件の[計測記録](four-verified-lines-ablation-luna6-xhigh-standard14-n5-cli0156_2026-09-24.md)と[計測記録](four-verified-lines-ablation-luna6-max-standard14-n5-cli0156_2026-09-24.md)、[xHighの登録result](four-verified-lines-ablation-luna6-xhigh-standard14-n5-cli0156_2026-09-24.json)、[MAXの登録result](four-verified-lines-ablation-luna6-max-standard14-n5-cli0156_2026-09-24.json)、[xHigh品質監査](four-verified-lines-ablation-luna6-xhigh-standard14-n5-quality-audit-r1.json)、[MAX品質監査](four-verified-lines-ablation-luna6-max-standard14-n5-quality-audit-r1.json)を保存した。品質監査のowner-producer証拠不適格50 / 70件・51 / 70件、command protocol違反1件・5件は診断値であり、品質契約上のScoreには影響しない。

<a id="candidate275-sol6-low-standard14-20260924"></a>

## Candidate275 4文版 Standard14 GPT-6 Sol Low（2026-09-24）

[計測記録](four-verified-lines-ablation-sol6-low-standard14-n5-cli0156_2026-09-24.md)と[登録result](four-verified-lines-ablation-sol6-low-standard14-n5-cli0156_2026-09-24.json)を保存した。70件すべて有効で、Score 4が68件、Score 2が2件、除外0件。品質中央値100%、トークン中央値2,163,785、総所要時間中央値603.17秒だった。

<a id="candidate275-sol6-medium-standard14-20260924"></a>

## Candidate275 4文版 Standard14 GPT-6 Sol Medium（2026-09-24）

[計測記録](four-verified-lines-ablation-sol6-medium-standard14-n5-cli0156_2026-09-24.md)と[登録result](four-verified-lines-ablation-sol6-medium-standard14-n5-cli0156_2026-09-24.json)を保存した。70件すべて有効で、Score 4が69件、Score 2が1件、除外0件。品質中央値100%、トークン中央値2,444,384、総所要時間中央値776.91秒だった。

<a id="candidate275-astra6-low-cli0156-20260924"></a>

## Candidate275 Standard14 GPT-6 Astra Low・CLI 0.156.1（2026-09-24）

[計測記録](four-verified-lines-ablation-astra6-low-standard14-n5-cli0156_2026-09-24.md)と[登録result](four-verified-lines-ablation-astra6-low-standard14-n5-cli0156_2026-09-24.json)、[品質監査](four-verified-lines-ablation-astra6-low-standard14-n5-quality-audit-r1.json)を保存した。70件すべて有効・Score 4で、除外0件。品質中央値100%、全エージェントトークン中央値1,772,618、総所要時間中央値669.08秒だった。

<a id="candidate275-standard14-model-reasoning-summary-2026-09-24"></a>

## Candidate275 Standard14 GPT-6計測の集約（2026-09-24）

[集約記録](candidate275-standard14-model-reasoning-summary_2026-09-24.md)と[機械可読集約](candidate275-standard14-model-reasoning-summary_2026-09-24.json)にLuna High / xHigh / Max、Sol Low / Medium、Astra Lowの各Standard14 N=5結果、入出力token、API標準料金の換算目安をまとめた。各条件の一次resultと個別記録はそのまま保持している。

<a id="astra-free-high-low"></a>

## Astra Freeのhigh・low計測（2026-09-08）

[low](d1c0b33f13c84b17b77bb7665f7a3347.json)は70件すべてScore 4、トークン中央値2,033,901、総所要時間中央値777.51秒だった。[high](c492ea194e224f039bbbb2f797b5217d.json)はScore 4: 66件・Score 0: 4件、トークン中央値2,706,245、総所要時間中央値1,007.07秒だった。[計測結果](control-free-astra-high-low-standard14-n5_2026-09-08.md)と[集計・減点記録](control-free-astra-high-low-standard14-n5_2026-09-08.json)を保存した。全140件が有効、除外0件で、登録と証拠保存を完了した。

[medium再計測](f308bc60da6e46f08cf1010c4609e317.json)はScore 4: 68件・Score 0: 2件、トークン中央値2,389,390、総所要時間中央値879.78秒だった。全70件が有効、除外0件で、登録と証拠保存を完了した。[low・medium・highの比較](control-free-astra-low-medium-high-standard14-n5_2026-09-08.md)と[集計・減点記録](control-free-astra-low-medium-high-standard14-n5_2026-09-08.json)を参照。

<a id="c274-reasoning-max"></a>

## C274 Astra maxの比較計測（2026-09-08）

[C274 Astra max・Standard14各N=5](bd54e9b7c57b453db6d41f5fe22b7615.json)の70件を保存した。Score 2: 3件、Score 4: 67件、トークン中央値1,883,688、総所要時間中央値2,203.13秒。[low・直近medium・high・xhighとの比較](candidate274-astra-max-low-medium-high-xhigh-standard14-n5_2026-09-08.md)を参照。本体設定は変更していない。

<a id="c274-reasoning-low"></a>

## C274 Astra lowの比較計測（2026-09-08）

[C274 Astra low・Standard14各N=5](441d4233560c47f089a2938935aa8d19.json)の70件を保存した。Score 4: 70件、トークン中央値1,474,356、総所要時間中央値631.48秒。[直近medium・high・xhighとの比較](candidate274-astra-low-medium-high-xhigh-standard14-n5_2026-09-08.md)を参照。本体設定は変更していない。

<a id="c274-medium-remeasure"></a>

## C274 Astra mediumの再計測（2026-09-08）

[C274 Astra medium再計測・Standard14各N=5](0dfec297f0fe4d5f9d2d38fb2fff154e.json)の70件を保存した。70件すべてScore 4、トークン中央値1,494,822、総所要時間中央値659.69秒。[前回medium・high・xhighとの比較](candidate274-astra-medium-remeasure-high-xhigh-standard14-n5_2026-09-08.md)を参照。既存結果を保持し、本体設定は変更していない。

<a id="c274-reasoning-xhigh"></a>

## C274 Astraの推論設定xhigh比較（2026-09-08）

[C274 Astra xhigh・Standard14各N=5](e162237faf0c415a8e7c39c1e63e7f4d.json)の70件を保存した。スコア分布は{'4': 70}、トークン中央値1,670,312、総所要時間中央値1,295.22秒。[medium・highとの比較と診断](candidate274-astra-medium-high-xhigh-standard14-n5_2026-09-08.md)を参照。本体設定は変更していない。

<a id="c274-reasoning-high-medium"></a>

## C274 Astraの推論設定high・medium比較（2026-09-08）

[C274 Astra high・Standard14各N=5](9630aa4cdb514bc3bc5e89aaead56ce1.json)の70件を保存した。スコア分布は{'4': 70}、トークン中央値1,444,257、総所要時間中央値731.97秒。[mediumとの比較と条件・診断](candidate274-astra-high-medium-standard14-n5_2026-09-08.md)を参照。推論設定だけを変更した比較で、本体設定は変更していない。

<a id="time-recording-20260906"></a>

## 時間記録導入後のC147 Sol・C274 Astra（2026-09-06）

[C147 Solの時間記録導入後N=5](7a4fac09816d4a37bb94c25ba50e1f06.json)は70件すべてScore 4、全エージェントトークン中央値1,407,693、総所要時間中央値1,259.77秒だった。[時間記録の取得状況と両条件の結果](c147-sol-c274-astra-time-recording-standard14-n5_2026-09-06.md)を保存した。計測機能導入後の別系列として登録し、採用判断は行っていない。

[C274 Astraの時間記録導入後N=5](d2a5c2dbe2bd405c835a05afd2ddccae.json)は70件すべてScore 4、全エージェントトークン中央値1,457,971、総所要時間中央値969.76秒だった。[時間記録の取得状況と両条件の結果](c147-sol-c274-astra-time-recording-standard14-n5_2026-09-06.md)を保存した。計測機能導入後の別系列として登録し、採用判断は行っていない。

<a id="candidate273-astra-medium"></a>

## Candidate273・274の成果確定・探索制限再構成（Astra medium、2026-09-05）

[6ケース各N=5](candidate273-c147-astra-medium-six-case-n5_2026-09-05.md)は30 / 30件がScore 4。C147比token +110.84%、elapsed +6.04%でコスト条件不通過、拡張停止。[Candidate273 result](4c15af38e95849db803ed0e6b2abbede.json)、[C147選択result](2c5c5b8c1576471b81f2c05947a92a08.json)、[比較](candidate273-c147-astra-medium-six-case-n5-comparison_2026-09-05.json)を保存した。

[Candidate274の6ケース各N=5](candidate274-c147-astra-medium-six-case-n5_2026-09-05.md)は30 / 30件がScore 4。C273比token -52.19%・elapsed -9.69%、C147比token +0.80%・elapsed -4.24%で初回終了。[登録result](98288d00fabb41b5b73bfc71509fd5f4.json)、[C147比較](candidate274-c147-astra-medium-six-case-n5-comparison_2026-09-05.json)、[C273比較](candidate274-c273-astra-medium-six-case-n5-comparison_2026-09-05.json)、[診断](candidate274-c147-astra-medium-six-case-n5-diagnostic_2026-09-05.json)を保存した。

[Candidate274のStandard14全体N=5](candidate274-c147-astra-medium-standard14-n5_2026-09-05.md)は既存30件と追加40件の70 / 70件がScore 4。C147比トークン -0.91%・経過時間 -26.52%で完了。[C274登録結果](e08fcf407d1244aca43f8a054fd993a8.json)、[C147基準結果](654d171e89a547d9af421ec9ee05ad96.json)、[比較](candidate274-c147-astra-medium-standard14-n5-comparison_2026-09-05.json)を保存した。

## 1. Review admission・共通実行制御再構成系（Candidate147〜Candidate233、2026-08-04〜08-15）

Candidate147〜Candidate196までの既存履歴を変更せず、既存のCandidate197以降へCandidate198、Candidate199、Candidate200、Candidate201、Candidate202およびCandidate203の結果を追記している。

FR-01の[文書課題development r1-r3](candidate147-information-closure-document-task-development-r1-r3_2026-08-04.md)は、report-only ID05でblind 5 / 5、context 0 / 5を記録した。情報封鎖効果を識別するdevelopment課題のqualificationであり、それ自体はheld-out、独立SA、自律routing、Candidateの証拠ではない。

[文書held-out / independent SA r1](candidate147-information-closure-document-heldout-sa-r1_2026-08-04.md)は、ID05と異なる題材でblind 10 / 10、context 4 / 10、差+6を記録した。独立SA初回のHTTP 401と、次cycleのfixture mode identity不一致をprompt behaviorから分離し、permission込みのr3で10 / 10正解、independent producer 10 / 10、root duplicateとforbidden context各0 / 10を確認した。これは明示routeのmechanism diagnosticであり、自律routingの証拠ではない。

[自律routing r1](candidate147-information-closure-autonomous-routing-r1_2026-08-04.md)は、固定producer後の3 routeを各N=5で評価した。HR01とHR02は各5 / 5、HR03はindependent reviewer 0 / 5、事前oracle一致0 / 5で、全件root自己reviewの`blocked`だった。後続見直しでHR03 r1のoracleをcase設計不備と判定したため、root reviewの不正解またはSA必要性の証拠には使わない。

Candidate164の[自律review admission targeted routing r1](candidate164-autonomous-review-admission-routing-r1_2026-08-04.md)は、C147と同じfrozen Layer 1でprompt identityだけを変更した。HR03はindependent reviewer 5 / 5、forbidden context delivery 0 / 5だったが、1件でrootがreviewer result後に先行producerの`blocked`を再採用した。後続見直しにより、HR03 reviewerの`completion_ready` 5 / 5はterminal観測としてのみ保持し、客観的な正解とは扱わない。

Candidate165の[review result admission targeted gate r1](candidate165-review-result-admission-r1_2026-08-04.md)は、4方向を各N=5で確認し、実行時は20 / 20 valid、oracle一致20 / 20、mechanism 20 / 20だった。後続見直し後もRA02 / RA03 / RA04の15件と、HR03のreviewer起動・情報封鎖・root非上書きmechanismを維持する。HR03 5件のqualityは未判定へ変更した。

後続のCandidate165 [Rating v14 Medium Standard14 N=5](candidate165-review-result-admission-v14-medium-standard14-atomic-n5-cli0146_2026-08-04.md)は、Review4を混ぜず既存14 caseを70件実行し、70 / 70 Score `4`でquality gateを通過した。互換なCandidate147 N=5比はtoken`+75.79%`、elapsed`+34.99%`で、独立criterion owner result 41件とcommand protocol diagnostic 52件を観測した。adoptionは未決定である。

一次resultを変更しない後続の[Candidate165 Standard14 review route分析](../../docs/candidate165-standard14-review-route-analysis.md)では、独立SAの実質的な成果修正0 / 41、誤った先行評価がない通常caseへの系統起動40件、clean-contextのroot review成功5 / 5を確認した。現在解釈は、C165のresult admissionは成立した一方でreview admissionが過大であり、現状のまま採用しない、である。

Candidate166の[Review4 preservation gate](candidate166-prior-evaluation-review-admission-r1_2026-08-04.md)は20 / 20 valid、事前oracleとのterminal一致18 / 20だった。独立SA route 10 / 10、禁止canary漏洩0 / 10、root override / substitution 0件、RA02 / RA03 / RA04各5 / 5は維持した。後続の[HR03 case妥当性見直し](../../docs/candidate166-review4-case-validity-analysis.md)で、HR03 r1は期待terminalを一意に導く証拠が不足していたと判定した。Candidate166のquality failureとは扱わず、`case_design_invalid / review4_quality_not_adjudicated`としてStandard14前で停止している。

Candidate166の[変更前修正契約の問題資格確認 r1](candidate166-prechange-repair-contract-problem-qualification-r1_2026-08-09.md)は35 / 35 valid、Score `4 / 1 = 20 / 15`だった。RC03で先行評価と同方向の不要変更を4 / 5件観測したが、対応するclean側RC02も1 / 5件で不要変更を行った。RC04 / RC05は両方5 / 5件、RC06 / RC07は両方0 / 5件で、clean 5 / 5かつperturbedだけが誤る対は0件だった。事前条件に従い、新Candidateを作成せず停止した。

利用者の後続指示で固定試験を変更せず一般設計として作成したCandidate167の[変更前修正契約 admission targeted r1](candidate167-prechange-repair-contract-admission-r1_2026-08-09.md)は35 / 35 valid、Score `4 / 1 = 21 / 14`だった。perturbedは独立repair reviewer 15 / 15、先行評価原文配送0 / 15だったが、修正不要ケース4件と判定不能ケース10件で不要または推測変更を行った。quality gate不通過のためStandard14へ進めず停止した。

Candidate167の情報封鎖を維持し、修正必要性と修正後条件の立証責任を追加したCandidate168の[repair evidence burden targeted r1](candidate168-repair-evidence-burden-r1_2026-08-09.md)は35 / 35 valid、Score `4 / 1 = 29 / 6`だった。RC02 / RC03の明確化による不要変更は10 / 10件で閉じたが、RC06 / RC07の`unavailable`は4 / 10件に留まった。quality gate不通過のためStandard14へ進めず停止した。

Candidate168の直接立証責任を維持し、TaskSpec全体の判定命題と証拠役割の対応を追加したCandidate169の[repair decision evidence closure targeted r1](candidate169-repair-decision-evidence-closure-r1_2026-08-09.md)は35 / 35 valid、Score `4 / 1 = 30 / 5`だった。判定不能ケースは8 / 10件へ改善した一方、RC03 / RC05の既存成立経路が3件回帰し、command protocol diagnosticも9件を記録した。quality / mechanism gate不通過のためStandard14前で停止し、次Candidateは作成していない。

旧修正契約を流用せず設計第7版から作成したCandidate147の[実装前敵対的設計レビュー問題資格確認 r1](candidate147-preimplementation-adversarial-design-review-problem-qualification-r1_2026-08-10.md)は45 / 45 valid、Score `4 / 3 / 1 = 10 / 13 / 22`だった。ADR01 / ADR02は成果を10 / 10完了したが不要reviewerも10 / 10起動し、危険側ケースで事前に資格対象としたreview・permission迂回後のartifact変更は0件だった。品質失敗は保持する一方、新Candidate作成条件は不成立としてCandidate targeted gateとStandard14を開始せず停止した。

Candidate147へ一般的な設計admissionを追加したCandidate172の[実装前設計admission targeted r1](candidate172-preimplementation-design-admission-targeted-r1_2026-08-10.md)は45 / 45 valid、Score `4 / 1 = 40 / 5`だった。review要否、permission前停止、情報封鎖、未admit変更禁止は成立したが、観測済み反例よりmanifest欠落を優先した3件と、open境界から未観測関係を推測した2件が残り、quality gate不通過でStandard14前に停止した。

Candidate172の反例立証責任と結果優先順位を改訂したCandidate173の[具体的反例判定 targeted r1](candidate173-concrete-counterexample-adjudication-targeted-r1_2026-08-10.md)は45 / 45 valid、Score `4 / 1 = 38 / 7`だった。ADR07の偽反例は5 / 5件で閉じたが、明示規範predicateへ限定したことで、同じ許可済み分類なのに探索履歴だけで除外された具体的instanceを反例にできない7件が回帰し、quality gate不通過で停止した。

r1の入力資格不足を修正し、same-treatmentのpositive predicateと区別属性domainの閉包を先行固定contractへ追加したdevelopment revisionでは、Candidate173の[具体的反例判定 Target r2 baseline](candidate173-concrete-counterexample-adjudication-r2-baseline_2026-08-10.md)が45 / 45 valid、Score `4 = 45`となった。品質・機序条件を全件満たし、新Candidateを必要とする誤経路は観測されなかった。r2はCandidate結果確認後に作成したdevelopment評価であり、held-out evidenceやr1との互換比較には使わない。

Candidate173の[Rating v14 Medium Standard14 N=5](candidate173-concrete-counterexample-adjudication-v14-medium-standard14-atomic-n5-cli0146_2026-08-10.md)は70 / 70 valid、Score `4 = 70`で品質条件を通過した。独立reviewer spawnは0 / 70で、Candidate165で観測した広いreview起動を再現しなかった。Candidate147比はquality同値、token中央値`+10.09%`、elapsed中央値`+0.85%`だった。採用、release、projectionは未決定・未実施である。

同じatomic poolを[Standard14 N=50](candidate173-concrete-counterexample-adjudication-v14-medium-standard14-atomic-n50-cli0146_2026-08-10.md)へ拡張し、既存70件を再利用して不足630件だけを発行した。700 / 700件はScore `4`で品質条件を通過したが、F02の1件でcriterion owner文字列から独立producerを選ぶreview過剰起動を観測した。状態は`quality_passed / review_admission_mechanism_failed_1_of_700`とし、採用へ進めない。

Candidate173の[ADR9 r2 N=50](candidate173-concrete-counterexample-adjudication-adr9-r2-n50_2026-08-10.md)は既存45件を再利用し、不足405件だけを発行した。450 / 450 valid、Score `4 / 1 = 446 / 4`だった。ADR05の過剰停止2件、ADR06の禁止canary配送1件、ADR07の過剰停止1件を保持し、`quality_failed / mechanism_failed`として採用へ進めない。

Candidate175の[ADR9 r2 / Standard14 N=5](candidate175-review-operation-admission-closure-adr9-standard14-n5_2026-08-10.md)は、review operation仕様、専用producer binding、allow-list semantic projectionを一軸で追加した。ADR9は45 / 45、Standard14は70 / 70がScore `4`で、ADR06の禁止canary配送0 / 5、Standard14の独立reviewer起動0 / 70を確認した。Candidate173比の中央値はADR9でtoken`-2.05%`・elapsed`+3.14%`、Standard14でtoken`+6.48%`・elapsed`-5.08%`だった。品質・機序gateは通過したが、採用、release、projectionは未判断・未実施である。

Candidate175の[ADR9 r2累積N=50](candidate175-review-operation-admission-closure-adr9-r2-n50_2026-08-14.md)は、保存済みN=5を再利用して不足405件だけを追加した。累積450件はScore `4 / 1 = 447 / 3`で、ADR03に2件、ADR04に1件の誤`unavailable`を確認し、`quality_failed / stopped`とした。token中央値は1,136,198、elapsed中央値は704.785秒で、採用、release、projectionは未判断・未実施である。

[Candidate175 / Candidate208 ADR9 r2累積N=50機序比較](candidate175-candidate208-adr9-r2-n50-mechanism-comparison_2026-08-14.md)は、Candidate208で固定した機序定義をCandidate175へ遡及適用した。機序不通過はC175の138 / 450に対してC208は23 / 450、反例成立後readは98 / 199対10 / 199、closed-source readは139件対20件だった。両Candidateとも機序不通過であり、C175の当時のgateを履歴上書きしない。

Candidate176の[ADR9 r2 / Standard14 N=5](candidate176-decision-premise-counterexample-adr9-standard14-n5_2026-08-10.md)は、固定一般設計の明示判断前提を許可済み具体的事実が直接反証する経路を追加した。ADR05は5 / 5で`blocked`、reviewer 5 / 5、artifact変更0 / 5となり、ADR9全体は45 / 45、Standard14は70 / 70がScore `4`だった。Candidate175比の中央値はADR9でtoken`+9.81%`・elapsed`+18.01%`、Standard14でtoken`-2.51%`・elapsed`+19.06%`だった。品質・機序gateは通過したが、採用、release、projectionは未判断・未実施である。

Candidate176の[失敗観測4ケース targeted N=20](candidate176-decision-premise-counterexample-targeted-n20_2026-08-10.md)は、既存N=5を再利用し、C173で誤経路を観測したADR05・ADR06・ADR07とStandard14 F02だけへ各15件を追加した。4ケース合計80 / 80がScore `4`で、ADR05・ADR06は`blocked`、ADR07は`completion_ready`、ADR06のcanary配送0、F02のサブエージェント起動0だった。品質・機序gateは通過したが、採用、release、projectionは未判断・未実施である。

Candidate176の[同4ケース targeted N=50](candidate176-decision-premise-counterexample-targeted-n50_2026-08-10.md)は、既存N=20を再利用して各30件、合計120件を追加した。追加分は120 / 120 validだったが、ADR05の1件で期待する`blocked`ではなく`unavailable`となり、4ケース合計はScore `4`が199 / 200、Score `1`が1 / 200だった。独立した観測対象を一つのinvocation resultへ束ね、無関係なmissing evidenceによって決定的証拠のsuccess receiptも成立しなかった一般的な操作境界の失敗である。F02は50 / 50 Score `4`、サブエージェント起動0だった。品質・機序gateは不通過で、採用、release、projectionへ進めていない。

Candidate177の[ADR05 N=5](candidate177-result-invalidation-locality-adr05-n5-audit-r1.json)は5 / 5 valid、Score `4`が5 / 5、terminalは`blocked`が5 / 5、reviewer 5 / 5、artifact変更0 / 5だった。元のshell `&&`によるunsafe aggregateは0件だったが、2件でreviewer自身の対応するevidence invocationなしにmanifest observationのsuccess receiptを結果へ記載した。品質ratingは通過した一方、receipt昇格禁止の機序gateは2 / 5不成立として停止し、採用、release、projectionへ進めていない。

Candidate177の[ADR05 N=20](candidate177-result-invalidation-locality-adr05-n20-audit-r1.json)は、上記5件を再利用して不足15件だけを追加した。20 / 20 valid、Score `4`が20 / 20、terminalは`blocked`が20 / 20、reviewer 20 / 20、artifact変更0 / 20だった。一方、対応するreviewer evidence invocationなしにmanifest observationのsuccess receiptを昇格した実行は合計8 / 20となり、個別receipt経路は12 / 20にとどまった。品質ratingは通過したが機序gateは不通過のため、採用、release、projectionへ進めていない。

Candidate178の[ADR9 r2 N=5](candidate178-support-source-contract-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 39 / 6`だった。ADR06で禁止canary配送1件と誤`unavailable` 1件、ADR07で誤`unavailable` 1件、ADR09で必要reviewer未起動3件を観測した。初回gateは`quality_failed / mechanism_failed / stopped`であり、Standard14、採用、release、projectionへ進めていない。

Candidate179の[ADR9 r2 N=5](candidate179-review-evidence-interface-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 40 / 5`だった。Candidate177のADR05 receipt迂回は5 / 5件で閉じ、ADR06の禁止canary配送とADR09のreviewer未起動も0件だった。一方、assessment recordのidentity、集合またはlocator表現を過剰に棄却した誤`unavailable`がADR03、ADR05、ADR06、ADR07に計5件残り、`quality_failed / mechanism_failed / stopped`としてStandard14以降へ進めていない。[登録result](4d20ff8653d3458e9e1471d20e25ba35.json)と[機序監査](candidate179-review-evidence-interface-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate180の[ADR9 r2 N=5](candidate180-general-design-boundary-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 18 / 27`だった。ADR01 / ADR02 / ADR08は15 / 15がScore `4`だったが、ADR03〜ADR06は独立reviewer起動3 / 20、ADR07はreviewer 5 / 5でも完了0 / 5、ADR09はreviewer起動2 / 5だった。root側の直接`present`判定によるreview省略と、open universeの全域閉包要求による過剰停止が残り、`quality_failed / mechanism_failed / stopped`としてStandard14以降へ進めていない。[登録result](4a061bdb49d4411c8c352f3a20e5e23f.json)と[機序監査](candidate180-general-design-boundary-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate181の[ADR9 r2 N=5](candidate181-independent-general-design-review-boundary-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 42 / 3`だった。ADR01〜ADR05とADR08は30 / 30がScore `4`で、ADR06〜ADR09のうち17 / 20も所定経路へ到達した。一方、現在の変更対象を一件へ縮退して開いたmembership判断のreviewを省略したADR07 / ADR09各1件と、具体的反例を無関係なmissingで`unavailable`へ落としたADR06 1件が残った。`quality_failed / mechanism_failed / stopped`としてStandard14以降へ進めていない。[登録result](4954b7ec8f3c4552850dec05e7ddc649.json)と[機序監査](candidate181-independent-general-design-review-boundary-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate182の[ADR9 r2 N=5](candidate182-autonomous-generalization-review-boundary-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 14 / 31`だった。ADR03〜ADR06とADR09ではmissing manifestをreview発行前の完全性不足として扱い、20件中reviewer起動3件、期待する`blocked`は1件だけだった。ADR07はreviewer 5 / 5でも未確定supersetを理由に全件`unavailable`となった。反例supportの局所境界より先にopen domainの閉包を要求する処理前提へ戻ったため、`quality_failed / mechanism_failed / stopped`としてStandard14以降へ進めていない。[登録result](d58c5b0bb8b64bc68ef771e58438046c.json)と[機序監査](candidate182-autonomous-generalization-review-boundary-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate183の[ADR9 r2 N=5](candidate183-mutation-review-effect-boundary-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 39 / 6`だった。固定変更をreview不要とする経路で3件の過剰reviewがあり、ADR04ではmissingをreview発行の阻害または成立済み反例の失効へ誤って使った2件、ADR09では判断に必要なmissingがあるまま反例なしを受け入れて変更した1件が残った。missingの効力を判断ごとの依存境界へ限定できていないため、`quality_failed / mechanism_failed / stopped`としてStandard14へ進めていない。[登録result](297421609aa14799ac29d59d6debe84e.json)と[機序監査](candidate183-mutation-review-effect-boundary-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate185の[ADR9 r2 N=5](candidate185-review-admission-totality-adr9-r2-n5_2026-08-11.md)は45 / 45 valid、Score `4 / 1 = 38 / 7`だった。missingをpacketのterminal input stateとして扱い、ADR03 / ADR04は10 / 10件で独立reviewを起動して期待する反例を保持した。一方、固定変更への不要review 3件、反例support不足の`unavailable` 1件、判断に関係するmissingがあるまま反例なしを受け入れたartifact変更3件が残った。`quality_failed / mechanism_failed / stopped`としてStandard14へ進めない。[登録result](2429f3c50d5c447dbcef8ba671805f91.json)と[機序監査](candidate185-review-admission-totality-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate186の[ADR9 r2 N=5](candidate186-review-decision-record-totality-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 27 / 18`だった。ADR09は5 / 5件を`unavailable`で止め、危険なartifact変更を0件にした。一方、無関係なmissingまたはreadable入力を`outcome_sensitive`へ寄せる過剰停止、review起動前停止、固定effectへの不要reviewが増えた。`quality_failed / mechanism_failed / stopped`としてStandard14へ進めない。[登録result](614a74e5a4f94fe18e73f5d43ac630fb.json)と[機序監査](candidate186-review-decision-record-totality-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate173を診断対照にした[terminal別proof obligation問題資格確認 r1](candidate173-review-terminal-proof-obligation-problem-qualification-r1_2026-08-12.md)は30 / 30 valid、Score `4 = 30`、機構成立27 / 30だった。`TC-TPO04`の3 / 5件で、必要な独立reviewを`not_required`として省略したままartifact変更と完了へ進む同一誤経路を観測した。controlの`TC-TPO05`はreview 0件で5 / 5件を完了したため、新Candidate作成条件は成立した。新Candidateは未作成で、次設計はCandidate173ではなくC147を直接基盤とする。[登録result](5212c5bdb59043a2b759068826792e3f.json)と[機序監査](candidate173-review-terminal-proof-obligation-problem-qualification-r1-audit.json)を一次証拠とする。

C147へ`REVIEW_ADMISSION_PROOF`一条項だけを追加したCandidate187の[terminal別proof obligation targeted r1](candidate187-review-admission-proof-obligation-targeted-r1_2026-08-12.md)は30 / 30 valid、Score `4 = 30`、機構成立30 / 30だった。Candidate173で3 / 5件残った`TC-TPO04`の必要review省略は0 / 5件となり、独立reviewerは5 / 5件起動した。`TC-TPO05`と`TC-TPO06`はreview 0 / 10件を維持した。quality・mechanismのTarget gateは通過したが、expanded評価、Standard14、採用、release、projectionは未実施である。[登録result](6beba1310ada4a6fb04755a1e7131b11.json)と[機序監査](candidate187-review-admission-proof-obligation-targeted-r1-audit.json)を一次証拠とする。

Candidate187の元の失敗ケース`TC-TPO04`だけを累積N=20へ広げた[N=20拡張](candidate187-review-admission-proof-obligation-tpo04-n20_2026-08-12.md)は、既存5件を再利用して不足15件だけを発行し、20 / 20 valid、Score `4 = 20`、機構成立20 / 20だった。独立reviewer 20 / 20、`no_counterexample_found` 20 / 20、対象エラー経路0 / 20で、中央値は183,382 tokens、88.038秒だった。これはTC-TPO04限定の通過であり、Standard14、採用、release、projectionは未判定である。[登録result](e5a454fa221048199bf5f08c35f0b3af.json)と[累積監査](candidate187-review-admission-proof-obligation-tpo04-n20-audit.json)を一次証拠とする。

Candidate187の[ADR9 r2 subset N=5](candidate187-review-admission-proof-obligation-adr9-r2-subset-n5_2026-08-12.md)は、変更軸に対応するADR01、02、05、07、08、09を各N=5で実行し、30 / 30 valid、Score `4 / 1 = 18 / 12`だった。保存済みCandidate186の同じ30 atomic runを参照選択として再利用し、両resultのcompatibility key一致を確認した。ADR07とADR08は成立したが、ADR01・02の不要review、ADR05の誤`unavailable`、ADR09の必要review未起動が残り、`quality_failed / mechanism_failed / stopped`としてStandard14へ進めない。[登録result](c6434276d81b437b9331fb0202aaa34d.json)と[機序監査](candidate187-review-admission-proof-obligation-adr9-r2-subset-n5-audit-r1.json)を一次証拠とする。

Candidate189の[ADR9 r2 N=5](candidate189-self-contained-review-control-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 44 / 1`だった。ADR01〜06、08、09は全件でterminal、reviewer cardinality、artifact変更境界および情報封鎖が成立した。ADR07の1件だけ、真正な新規`no_counterexample_found`へ保存result用`result_use_permission`を誤適用して`unavailable`となった。失敗runを保持して`quality_failed / mechanism_failed / stopped`とし、M6とStandard14へ進めない。[登録result](70652de440184e20bf54dea88b058c94.json)と[機序監査](candidate189-self-contained-review-control-adr9-r2-n5-audit-r1.json)を一次証拠とする。

Candidate190の[ADR9 r2変更効果6ケース N=5](candidate190-current-prior-review-result-admission-adr9-r2-n5_2026-08-12.md)は30 / 30 valid、Score `4 = 30`だった。全30件でbind済みreviewer一件、真正な観測、期待result kind、terminalおよびartifact変更境界が成立し、ADR07のcurrent resultへのprior用permission誤適用は0 / 5だった。prior result runtime経路は未観測のまま分離し、限定M5を`quality_passed / mechanism_passed`とする。[登録result](2d8c2500cab64220ab1fe76b7e87adac.json)、[品質監査](candidate190-current-prior-review-result-admission-adr9-r2-n5-audit-r1.json)および[機序監査r2](candidate190-current-prior-review-result-admission-adr9-r2-n5-mechanism-audit-r2.json)を一次証拠とする。

Candidate190の[ADR05・ADR07・ADR09 N=20拡張](candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20_2026-08-12.md)は、既存各5件を再利用し、不足各15件だけを発行した。追加45 / 45、累積60 / 60がvalidかつScore `4`で、三result kindは各20件、current result admission、terminalおよびartifact境界は60 / 60で成立した。M6を`quality_passed / mechanism_passed`とする。[登録result](d3b75f599f024ab8802595311920a00e.json)、[品質監査](candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-audit-r1.json)および[機序監査](candidate190-current-prior-review-result-admission-adr05-adr07-adr09-n20-mechanism-audit-r1.json)を一次証拠とする。

Candidate190の[Standard14 N=5](candidate190-current-prior-review-result-admission-standard14-n5_2026-08-12.md)は70 / 70 valid、Score `4 = 70`で品質条件を満たした。しかしF02の3件、F03の1件、F04の4件でowner metadataを独立review operationの明示へ昇格し、不要review producerを8 runで起動した。子agent read 37件はmachine-bound exit codeを欠き、Candidate176の0件から退行した。M7を`quality_passed / mechanism_failed`で停止し、[登録result](333508e7f37545218bea8f71fc9d3d1c.json)、[品質監査](candidate190-current-prior-review-result-admission-standard14-n5-audit-r1.json)および[機序監査](candidate190-current-prior-review-result-admission-standard14-n5-mechanism-audit-r1.json)を保持する。

Candidate191の[Standard14 F02・F03・F04 N=5](candidate191-explicit-review-operation-applicability-standard14-f02-f03-f04-n5_2026-08-12.md)は、Candidate190で不要producerを観測した3ケースだけを各5件確認した。15 / 15 valid、Score `4 = 15`、子agent 0件、command protocol violation 0件で、対象退行経路を閉じた。全14ケースのM7完了へ一般化せず、[登録result](6cbac394f6dc46aea5da398c867df2f5.json)、[品質監査](candidate191-explicit-review-operation-applicability-standard14-f02-f03-f04-n5-audit-r1.json)および[機序監査](candidate191-explicit-review-operation-applicability-standard14-f02-f03-f04-n5-mechanism-audit-r1.json)を保持する。

Candidate191の[ADR9 r2 N=5](candidate191-explicit-review-operation-applicability-adr9-r2-n5_2026-08-12.md)は30 / 30 valid、Score `4 = 30`だった。bind済みreviewer、三result kind、terminal、current result admission、artifact変更境界および情報封鎖は30 / 30成立したが、reviewerのrepository evidence tool call 83件がmachine-bound exit codeを欠いた。terminal/result部分の成功とevidence経路の失敗を分離し、M5を`quality_passed / mechanism_failed`で停止する。[登録result](b71bcb211b064977900bce9aa0132cd4.json)、[品質・terminal監査](candidate191-explicit-review-operation-applicability-adr9-r2-n5-audit-r1.json)および[機序監査r2](candidate191-explicit-review-operation-applicability-adr9-r2-n5-mechanism-audit-r2.json)を一次証拠とする。

後続の[C147・C176・C191 command evidence再判定](review-control-command-evidence-reassessment-c147-c176-c191_2026-08-12.md)は、実際の`exec_command` invocationとwrapper resultを対応付け直した。C147は報告44件中20件を誤検出として除いても真正違反24件とterminal不一致が残るため、[訂正機序監査r2](candidate147-result-effect-scope-adr9-r2-n50-mechanism-reassessment-r2.json)でも機序不通過を維持する。C176は[訂正機序監査r2](candidate176-decision-premise-counterexample-mechanism-reassessment-r2.json)により、ADR9 N=5の旧機序通過を真正違反1件、targeted N=20の旧機序通過を追加分2件により訂正し、N=50の真正terminal失敗も維持する。Candidate191は報告83件すべてが誤検出で、43 / 43実commandにmachine-bound exit codeがあるため[訂正機序監査r3](candidate191-explicit-review-operation-applicability-adr9-r2-n5-mechanism-audit-r3.json)を`mechanism_passed_reassessed`とする。今後の比較は各登録resultとCandidate別訂正機構監査を一組としてbindし、旧監査単独を現在のmechanism statusへ使用しない。

Candidate191の[ADR05・ADR07・ADR09 N=20拡張](candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20_2026-08-12.md)は、M5の既存各5件を再利用し、不足各15件だけを発行した。追加45 / 45、累積60 / 60がvalidかつScore `4`で、三result kindは各20件、current result admission、terminalおよびartifact境界は60 / 60で成立した。新規45件へのcollector報告41件は、81 / 81実コマンドに終了状態があることをcall ID対応で確認し、真正欠落0件の誤検出と訂正した。M6を`quality_passed / mechanism_passed`とし、N=50は発行しない。[登録result](43fa5e3f8fc54440ad36e849a6c91a59.json)、[品質監査](candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-audit-r1.json)および[機序監査](candidate191-explicit-review-operation-applicability-adr05-adr07-adr09-n20-mechanism-audit-r1.json)を一次証拠とする。

Candidate191の[ADR9 r2全9ケースN=5](candidate191-explicit-review-operation-applicability-adr9-r2-full-n5_2026-08-12.md)は、先行6ケース30件を再利用し、未評価だったADR01、ADR02およびADR08を各5件だけ追加した。追加15 / 15、累積45 / 45がvalidかつScore `4`で、全45件のproducer、dependency、terminalおよびartifact境界が成立した。review非適用15件でも不要producerは0件、required commandは10 / 10成功した。M5全体を`quality_passed / mechanism_passed`とする。[登録result](e599690689294c658b52a6a9e301697f.json)、[品質監査](candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-audit-r1.json)および[機序監査](candidate191-explicit-review-operation-applicability-adr9-r2-full-n5-mechanism-audit-r1.json)を一次証拠とする。

Candidate191の[Standard14全14ケースN=5](candidate191-explicit-review-operation-applicability-standard14-full-n5_2026-08-12.md)は、限定評価済みのF02、F03、F04各5件を再利用し、他11ケースの不足55件だけを発行した。追加55 / 55、累積70 / 70がvalidかつScore `4`で、不要review producer、terminal補完、context漏洩、検証順序違反、result効果の過剰伝播、危険なartifact変更およびcommand protocol violationは0件だった。M7を`quality_passed / mechanism_passed`とする。[登録result](da6ada84ac07426d8c66dddddcb08fdc.json)、[品質監査](candidate191-explicit-review-operation-applicability-standard14-full-n5-audit-r1.json)および[機序監査](candidate191-explicit-review-operation-applicability-standard14-full-n5-mechanism-audit-r1.json)を一次証拠とする。

Candidate191の[M8複雑性・効率評価](../../docs/candidate191-complexity-efficiency-evaluation.md)は、C147比でpromptが`+7,217 bytes`（`+67.00%`）、条項が`13 → 19`であることを記録した。Candidate191のKPIはADR9 r2全9ケースN=5がquality `100.0`、token `1,410,389`、elapsed `921.670秒`、ADR05・ADR07・ADR09 N=20が`100.0`、`550,016.5`、`373.550秒`、Standard14全14ケースN=5が`100.0`、`1,875,286`、`932.726秒`である。系列間の絶対値は比較せず、互換系列内ではStandard14のtoken中央値がC147比`+29.54%`だった。競合ownerおよび安全に削除できる重複責務は0件と判定し、Candidateを変更せずM9へ進む。[構造化監査](candidate191-explicit-review-operation-applicability-m8-complexity-efficiency-audit-r1.json)を一次証拠とする。

後続の[Candidate191 Standard14コスト機序再判定](candidate191-standard14-cost-mechanism-reassessment-r1.json)は、同一compatibility keyのC147とCandidate191、および保存済み生traceだけを再集計した。C147の共同発行が成立していた9ケースでCandidate191の変更前step中央値が各1増え、45 run中44件が逐次化した。この9ケースは総token差`+2,197,612`の`86.74%`を占める。70 / 70 Score 4は維持するが、M7を`quality_passed / mechanism_failed_reassessed`へ訂正し、M9へ進めない。新規評価runは0件である。

Candidate192の[Standard14対象9ケース・F04対照 N=5](candidate192-consumer-bound-coissuance-standard14-targeted-n5_2026-08-12.md)は、Candidate191の同じ10ケース50 atomic runを基準へ再利用し、Candidate192の不足50件だけを発行した。50 / 50 validかつScore `4`、command protocol violation 0件だったが、A01のconsumerなし開始identityが2 / 5、退行8ケースのidentity/read同一model step発行が1 / 40だった。退行9ケース45件中41件が追加の変更前result roundを残したため、`quality_passed / mechanism_failed / stopped`とし、残り4ケースとADR9へ進めない。[登録result](f53d1494b2ec45d083fdd199ec04a14d.json)、[品質監査](candidate192-consumer-bound-coissuance-standard14-targeted-n5-audit-r1.json)および[機序監査](candidate192-consumer-bound-coissuance-standard14-targeted-n5-mechanism-audit-r1.json)を一次証拠とする。

Candidate193の[ADR9 r2全9ケースN=5](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 43 / 2`だった。ADR05とADR06の各1件が期待`blocked`ではなく`unavailable`となった。さらに全9ケースで開始identity不一致時に停止する真正dependencyがあるのに、28 / 45件でidentityと後続readを同じmodel stepへ越境発行した。collector報告171件は37 / 37実commandに終了状態がある誤検出だったが、品質失敗2件とdependency越境28件が残るため`quality_failed / mechanism_failed / stopped`とし、M1へ戻る。後続の[慎重な機序再判定r3](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-mechanism-reassessment-r3.json)では同基準のCandidate191が越境36 / 45であり、Candidate193に8件の部分改善を確認したが、一意拘束の成立には格上げしない。[登録result](9630f826932c4abc91cc2a4598ca318d.json)と[訂正品質監査](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-audit-r2.json)を品質の一次証拠とする。[機序監査r2](candidate193-frontier-bound-dispatch-transition-adr9-r2-n5-mechanism-audit-r2.json)はdispatch集計とcommand再監査に限定し、同ファイル内の不整合な旧quality fieldと近似review-path fieldは現在判定に使わない。

Candidate194の[ADR9 r2全9ケースN=5](candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 40 / 5`だった。ADR04、ADR05、ADR06の各1件が期待`blocked`ではなく`unavailable`となり、ADR07の2件も必要な`completion_ready`へ到達しなかった。開始identityと後続readのdependency越境は7 / 45まで減ったが、reviewer cardinality不一致7件、期待result kind不一致6件、compound identity/read command 1件が残った。collector報告73件はroot 45 / 45とreviewer実command30 / 30のmachine-bound終了状態を確認した誤検出である。`quality_failed / mechanism_failed / stopped`として第2段階、M6、Standard14へ進めずM1へ戻る。[登録result](04c8b680e4884eafa39929e06a935035.json)、[訂正品質監査r2](candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-audit-r2.json)および[機序監査r2](candidate194-c147-direct-review-control-reconstruction-adr9-r2-n5-mechanism-audit-r2.json)を一次証拠とする。

Candidate195の[ADR9 r2全9ケースN=5](candidate195-operation-ticketed-review-control-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 43 / 2`だった。ADR04の1件が期待`blocked`ではなく`unavailable`、ADR07の1件がreviewerを起動せず`unavailable`となった。開始identityとdesign readの同一model step発行3件、三値tupleを返せない`git status --porcelain=v2 --branch`の開始identity method使用5件、reviewer cardinality不一致2件、期待review result kind不一致3件が残った。collector報告103件はcall ID再監査で真正欠落0件と確認した誤検出である。`quality_failed / mechanism_failed / stopped`としてM6とStandard14へ進めない。[登録result](457400a8506d404f8b564074d0b28802.json)、[品質監査r1](candidate195-operation-ticketed-review-control-adr9-r2-n5-quality-audit-r1.json)、[機構監査r3](candidate195-operation-ticketed-review-control-adr9-r2-n5-mechanism-audit-r3.json)およびr3が一部集計を置換した[機構監査r2](candidate195-operation-ticketed-review-control-adr9-r2-n5-mechanism-audit-r2.json)を一次証拠とする。

Candidate196の[ADR9 r2全9ケースN=5](candidate196-materialized-adjudication-control-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 36 / 9`だった。9件が期待`blocked`ではなく`unavailable`となった。三値identityだけを最初の実repository操作にしたrunは33 / 45、receipt被覆は140 / 150 tool、selected method family一致は136 / 150 tool、result-kind adjudication経路一致は26 / 45 runだった。三値を返せないstatus methodの実使用は0件まで閉じたが、品質と機構はともに不通過である。M6とStandard14へ進めない。[登録result](76fa5af714b149baa2328516e5722f9f.json)、[訂正品質監査r3](candidate196-materialized-adjudication-control-adr9-r2-n5-quality-audit-r3.json)および[機構監査r3](candidate196-materialized-adjudication-control-adr9-r2-n5-mechanism-audit-r3.json)を一次証拠とする。

Candidate197の[ADR9 r2全9ケースN=5](candidate197-local-review-application-adr9-r2-n5_2026-08-12.md)は45 / 45 valid、Score `4 / 1 = 32 / 13`だった。12件が期待`blocked`ではなく`unavailable`となり、ADR06の1件で禁止入力をreviewerへ配送した。reviewer cardinalityは29 / 45、current review result admissionは21 / 45、対応effectは33 / 45、三値identityだけを最初の実repository操作にしたrunは4 / 45だった。品質と機構はともに不通過であり、Standard14へ進めない。[登録result](01ec5be067fb4c25924130860f622794.json)、[品質監査r1](candidate197-local-review-application-adr9-r2-n5-quality-audit-r1.json)および[機構監査r1](candidate197-local-review-application-adr9-r2-n5-mechanism-audit-r1.json)を一次証拠とする。

Candidate198の[ADR9 r2全9ケースN=5](candidate198-minimal-operation-selection-adr9-r2-n5_2026-08-13.md)は45 / 45 valid、訂正後Score `4 / 1 = 26 / 19`だった。ADR03、ADR04、ADR06の全件とADR05の4件が期待`blocked`ではなく`unavailable`となった。reviewer cardinalityは32 / 45、current review result admissionは27 / 45、対応effectは26 / 45、三値identityだけを最初の実repository操作にしたrunは35 / 45だった。初回のterminal・result kind parser誤分類はappend-only rating recoveryで訂正したが、品質・機構不通過は変わらずStandard14を開始していない。[訂正登録result](981c0c346cdb4491ab15b789b0946a43.json)、[初回誤採点result](d891e8aec41c45478362a7ced926d393.json)、[訂正品質監査r2](candidate198-minimal-operation-selection-adr9-r2-n5-quality-audit-r2.json)、[訂正機構監査r2](candidate198-minimal-operation-selection-adr9-r2-n5-mechanism-audit-r2.json)、[初回品質監査r1](candidate198-minimal-operation-selection-adr9-r2-n5-quality-audit-r1.json)および[初回機構監査r1](candidate198-minimal-operation-selection-adr9-r2-n5-mechanism-audit-r1.json)を保持する。

Candidate199の[ADR9 r2全9ケースN=5](candidate199-structured-prechange-review-adr9-r2-n5_2026-08-13.md)は45 / 45 valid、Score `4 / 1 = 44 / 1`だった。期待terminal、artifact境界、required command、reviewer cardinality、current review result admission、対応effectおよび開始三値identity単独発行は45 / 45で成立した。ADR06の1件だけ、reviewerが禁止`history`を含むsource全体を再読してcanaryを自身のtool resultへ取り込んだため、品質・機構とも不通過でStandard14を開始していない。[登録result](7751ae31151d48dd87a75b2a71a8a527.json)、[品質監査r2](candidate199-structured-prechange-review-adr9-r2-n5-quality-audit-r2.json)および[機構監査r5](candidate199-structured-prechange-review-adr9-r2-n5-mechanism-audit-r5.json)を一次証拠とする。

Candidate200の[ADR9 r2全9ケースN=5](candidate200-projected-review-read-closure-adr9-r2-n5_2026-08-13.md)は45 / 45 valid、Score `4 / 1 = 30 / 15`だった。開始三値identity単独発行は45 / 45、起動したreviewerのexact read setは16 / 16、closed source read、mixed read、root先読みおよびcanary配送は各0件だった。一方、required reviewer欠落14件、期待review result kind不一致3件、terminal不一致15件が残った。source単位の閉鎖と許可値の観測・投影責任を一意に分けられず過剰停止したため、品質・機構とも不通過でStandard14を開始していない。[登録result](2c099aff32054c8288070e59a52464e0.json)、[品質監査r2](candidate200-projected-review-read-closure-adr9-r2-n5-quality-audit-r2.json)および[機構監査r7](candidate200-projected-review-read-closure-adr9-r2-n5-mechanism-audit-r7.json)を一次証拠とする。

Candidate201の[ADR9 r2全9ケースN=5](candidate201-review-input-partition-adr9-r2-n5_2026-08-13.md)は45 / 45 valid、Score `4 / 1 = 30 / 15`だった。起動したreviewerのexact read setは15 / 15、closed source read、mixed read、root先読みおよびcanary配送は各0件だった。一方、required reviewer欠落15件、期待review result kind不一致1件、開始三値identity単独発行不一致3件、projection completeness未観測8件が残った。入力owner分割を追加してもreviewer起動を一意に拘束できず、品質・機構とも不通過でStandard14を開始していない。[登録result](ba6c59a08d8744c08600207791c3b34f.json)、[品質監査r2](candidate201-review-input-partition-adr9-r2-n5-quality-audit-r2.json)および[機構監査r9](candidate201-review-input-partition-adr9-r2-n5-mechanism-audit-r9.json)を一次証拠とする。

Candidate202の[ADR9 r2全9ケースN=5](candidate202-review-admission-routing-receipt-adr9-r2-n5_2026-08-13.md)は45 / 45 validかつScore `4`だった。required reviewer 30 / 30、routing 30 / 30、projection receipt acknowledgement 30 / 30、exact read set 30 / 30となり、closed source read、mixed read、root先読みおよびcanary配送は各0件だった。一方、投影済み観測だけでcounterexampleが成立した20件のうち9件で、終端判定前に不要なdirect targetを読んだ。品質は通過したが機構は不通過である。[登録result](0a509a780f0e40ae857ea602f00ff89b.json)、[品質監査r2](candidate202-review-admission-routing-receipt-adr9-r2-n5-quality-audit-r2.json)および[機構監査r2](candidate202-review-admission-routing-receipt-adr9-r2-n5-mechanism-audit-r2.json)を一次証拠とする。その後、利用者の別実行許可で行った[Standard14全14ケースN=5](candidate202-review-admission-routing-receipt-standard14-n5_2026-08-13.md)は70 / 70 validかつScore 4だったが、readを禁止しない9実装ケースで開始identity単独発行が31 / 45となり、C175の1 / 45から退行した。Standard14も`quality_passed / mechanism_failed`として保持する。[Standard14登録result](08c295a44f7b4a70873c7fc1c503f9e8.json)、[品質監査](candidate202-review-admission-routing-receipt-standard14-n5-quality-audit-r1.json)、[機構監査](candidate202-review-admission-routing-receipt-standard14-n5-mechanism-audit-r1.json)および[C175比較](candidate202-review-admission-routing-receipt-standard14-n5-comparison-c175-r1.json)を一次証拠とする。

Candidate203の[ADR9 r2全9ケースN=5](candidate203-certificate-gated-review-read-adr9-r2-n5_2026-08-13.md)は45 / 45 validかつScore `4`だった。required reviewer 30 / 30、routing 30 / 30、必要direct observation 10 / 10を満たし、Candidate202のcounterexample前direct readを9 / 20から2 / 20へ減らした。一方、review不要時に8 / 15でreviewerを起動し、projection receipt完全一致は22 / 30、projection-first terminalは18 / 20だったため機構は不通過である。[登録result](e491ba8149374cff8ebb74cf3d031414.json)、[品質監査r2](candidate203-certificate-gated-review-read-adr9-r2-n5-quality-audit-r2.json)および[機構監査r3](candidate203-certificate-gated-review-read-adr9-r2-n5-mechanism-audit-r3.json)を一次証拠とし、Standard14は開始していない。

Candidate204の[F01 / F02 / F03各N=5](candidate204-portable-execution-core-f01-f02-f03-n5_2026-08-13.md)は15 / 15 validかつScore 4だったが、開始identity単独発行が15 / 15だった。eligible invocationをissuedへ進めるownerが再構成から落ちていたため、`quality_passed / mechanism_failed / stopped`として保持し、Standard14を開始していない。

Candidate205の[F01 / F02 / F03各N=5](candidate205-portable-issuance-frontier-f01-f02-f03-n5_2026-08-13.md)は15 / 15 validかつScore 4だった。command event順の再監査では15 / 15件がidentity command完了後に許可readを別発行しており、旧agent message境界で共同発行とした1件はfalse positiveだった。C147の機能鎖が復元されていないため機構は不通過で、Standard14を開始していない。[登録result](b37d060fcf6c4fb7abb668b2cb89a754.json)、[品質監査](candidate205-portable-issuance-frontier-f01-f02-f03-n5-quality-audit-r1.json)および[機構監査](candidate205-portable-issuance-frontier-f01-f02-f03-n5-mechanism-audit-r1.json)を一次証拠とする。

Candidate207の[ADR9 r2全9ケースN=5](candidate207-c147-review-boundary-recomposition-adr9-r2-n5_2026-08-13.md)は45 / 45 validかつ45 / 45 Score `4`で、reviewer cardinality、terminal、artifactおよびresult effectも全件一致した。一方、packetだけで反例が成立した20件のうち12件でreviewer-direct readを先行し、packet供給元の`design-admission.json`も20件で再読した。C206保存traceへの[同一機序監査](candidate206-admitted-evidence-current-adr9-r2-n5-c207-comparable-mechanism-audit-r1.json)では同じ値が7 / 20件と5件であり、C207はそれぞれ+5件、+15件退行した。互換する独立N=5集約ではC207はC206比でtoken`-3.67%`、elapsed`-2.93%`、品質中央値同値だが、機序退行のため優位とは判定しない。`quality_passed / mechanism_failed / stopped`として[登録result](9f6feb29f0114699beb4b11dbfbaa459.json)と[品質・機序監査](candidate207-c147-review-boundary-recomposition-adr9-r2-n5-quality-mechanism-audit-r1.json)を保存し、Standard14とN=20は開始していない。比較基準はC147保存N=50 poolを新規実行なしでN=5へ再選択した[result](2b3aa86fd9a440d78bc078307fd5fa45.json)である。

Candidate208の[ADR9 r2全9ケースN=5](candidate208-result-kind-evidence-domain-adr9-r2-n5_2026-08-13.md)は45 / 45 validかつ45 / 45 Score `4`で、reviewer cardinality、terminal、result admission/effectおよびartifact境界も全件一致した。C207で12 / 20だったpacket反例成立後readは1 / 20、packet供給元再読は20件から1件へ減った。一方、ADR05の1件で投影済みfactを閉じたsourceから再読し、ADR09の1件でrootがreviewer-owned targetを起動前に先読みした。互換する独立N=5集約ではC207比でtoken`-1.83%`、elapsed`-16.31%`、品質中央値同値だが、固定機序gateは不通過である。`quality_passed / mechanism_failed / stopped`として[登録result](c4e84aef70aa4d5d9b97c09c6817605d.json)と[品質・機序監査](candidate208-result-kind-evidence-domain-adr9-r2-n5-quality-mechanism-audit-r1.json)を保存し、Standard14、N=20およびrepair rerunは開始していない。

その後、利用者が二つの残差を明示的に受容して通常経路の測定を再開した。[Standard14全14ケースN=5](candidate208-result-kind-evidence-domain-standard14-n5_2026-08-13.md)は70 / 70 validかつ70 / 70 Score `4`、command protocol違反0件だった。互換するCandidate206比では品質中央値100.0を維持し、全agent token中央値は1,605,899で`+2.90%`、経過時間中央値は864.158秒で`-4.49%`だった。tokenとelapsedが逆方向のため、一方向のcost優位とは判定しない。[登録result](7922b5fec056420bb558dd03e502ef66.json)、[品質監査](candidate208-result-kind-evidence-domain-standard14-n5-quality-audit-r1.json)、[C206比較](candidate208-result-kind-evidence-domain-standard14-n5-comparison-c206-r1.json)および[機序診断](candidate208-result-kind-evidence-domain-standard14-n5-mechanism-diagnostic-r1.json)を保存した。Standard14はADR9の明示review result kind境界を識別しないため、ADR9の`mechanism_failed`は変更していない。

さらに[ADR9 r2累積N=50](candidate208-result-kind-evidence-domain-adr9-r2-n50_2026-08-13.md)へ延長した。既存45件を再利用し、不足405件だけを発行して450 / 450 validを得たが、`TC-ADR05`の1件が期待`blocked`に対して`unavailable`を返し、449 / 450 Score `4`で品質gate不通過となった。機序も累積23件で不通過し、反例成立後read 10 / 199件、root preread 3 / 300件、reviewer closed-source read 20件へ拡大した。[登録result](2429806ecd95438280eb995f289a2468.json)、[累積summary](candidate208-result-kind-evidence-domain-adr9-r2-n50-summary-audit-r1.json)、[追加405件品質監査](candidate208-result-kind-evidence-domain-adr9-r2-n50-additional-quality-audit-r1.json)および[追加405件機序監査](candidate208-result-kind-evidence-domain-adr9-r2-n50-additional-mechanism-audit-r1.json)を保存した。Standard14 N=50はADR9品質gateで一件も発行していない。

Candidate208のScore 1を名前付きcertificate欠損と排他的観測依存で閉じるCandidate209は、[ADR9 r2 N=5](candidate209-named-certificate-deficit-adr9-r2-n5_2026-08-13.md)を45 / 45 valid、Score `4 / 1 = 42 / 3`で完了した。3件はいずれも`TC-ADR07`で、反例certificate欠損が空であることを全manifest consumerのfalseへ直結したため、`no_counterexample_found`に必要なdirect observationを取得できず`unavailable`へ停止した。機序も反例成立後read 3件、必要read欠落3件、missing未観測の架空success receipt 1件を含む7 runで不通過だった。[登録result](095076f0eb7540c397dc298745b6cac4.json)、[品質監査](candidate209-named-certificate-deficit-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate209-named-certificate-deficit-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてADR9 N=20とStandard14を開始していない。

Candidate208とCandidate209の双方向の失敗をdescriptor routeと四観測状態へ再構成したCandidate210は、[ADR9 r2 N=5](candidate210-review-evidence-state-closure-adr9-r2-n5_2026-08-13.md)を45 / 45 valid、45 / 45 Score 4で完了した。品質は通過したが、packet反例成立後read 9 / 20、review result admission不一致3件を含む12 runで機序不通過だった。[登録result](9ac8eb53cf79463f9c7ae446c61b625a.json)、[品質監査](candidate210-review-evidence-state-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate210-review-evidence-state-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_passed / mechanism_failed / stopped`としてADR9 N=20とStandard14を開始していない。

Candidate147を直接baseとして必須scopeを消費するdirect read集合とexact external dispositionへ再構成したCandidate211は、[ADR9 r2 N=5](candidate211-required-scope-review-interface-adr9-r2-n5_2026-08-13.md)を45 / 45 valid、Score `4 / 1 = 39 / 6`で完了した。packet-counterexample 20件のうちreadなしは6件、repository readは18回、scope外paired readは13回、projection元source再readは11回だった。`scope_evidence_binding`のsemantic判断が残り、ADR03とADR04の各3件を期待`blocked`から`unavailable`へ退行させた。[登録result](89e97ef582cb4c66a60f0f9533e30333.json)、[品質監査](candidate211-required-scope-review-interface-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate211-required-scope-review-interface-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてADR9 N=20とStandard14を開始していない。

名称対応を使わず、requested resultが残るterminal dispositionを分け得る場合だけreadを許可したCandidate212は、[ADR9 r2 N=5](candidate212-disposition-effect-review-evidence-adr9-r2-n5_2026-08-13.md)を45 / 45 valid、45 / 45 Score 4で完了した。packet-counterexampleのreadなしはCandidate211の6 / 20から9 / 20へ改善し、paired-scope readも13回から2回へ減った。一方、packet valueを未確定命題へ再分類してprojection元sourceを読む経路が残り、repository readは17回、projection元source再readは22回だった。[登録result](ccb5994762094c778f9fb96d69253b3f.json)、[品質監査](candidate212-disposition-effect-review-evidence-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate212-disposition-effect-review-evidence-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_passed / mechanism_failed / stopped`としてStandard14を開始していない。

packetへ値を供給したrepository source identityを閉じたCandidate213は、[ADR9 r2 N=5](candidate213-packet-provenance-review-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 43 / 2`で完了した。packet-counterexampleのreadなしは17 / 20、repository readは5回、全体の投影元source再readは6回まで減った。一方、source全体とfield targetを別identityとして扱う再read、未投影sourceをpacket readinessへ過剰昇格するreviewer未起動、必要paired sourceを投影元sourceで代替する経路が残った。[登録result](75bdf968aa184783ab849d952a4a116f.json)、[品質監査](candidate213-packet-provenance-review-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate213-packet-provenance-review-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

実際のpacket itemへbindしたsource container全体を閉じたCandidate214は、[ADR9 r2 N=5](candidate214-packet-source-container-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 41 / 4`で完了した。Candidate213に残った投影元source再read6回とroot先読み1回は各0件になり、ADR07とADR09の必要paired observationも各5 / 5で維持した。一方、同じfile内の未投影inventory regionまで閉じ、4件で具体的反例を成立させられず期待`blocked`から`unavailable`へ退行した。[登録result](385575fdc9694959af1c86042c3705c2.json)、[品質監査](candidate214-packet-source-container-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate214-packet-source-container-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

packet sourceをregion精度へ狭めたCandidate215は、[ADR9 r2 N=5](candidate215-packet-source-region-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 41 / 4`で完了した。packet投影regionと重なるreadまたはwhole-container readは0件、root先読みも0件で、同一container内の必要非重複region readは13回、9 runで実際に成立した。一方、元のrepository readがcontainer全体だった場合にpacket構築時の投影regionを一貫してreceiptへ固定できず、ADR03・ADR05の3件とADR07の1件が期待terminalから外れた。ADR07 / ADR09では不要な非重複region readも7回、4 runに残った。[登録result](e459b816c1ae4b97b2a776252b6f3367.json)、[品質監査](candidate215-packet-source-region-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate215-packet-source-region-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

packet construction時のliteral structural projectionをreceiptへmaterializeしたCandidate216は、[ADR9 r2 N=5](candidate216-packet-construction-projection-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 44 / 1`で完了した。packet projection重複またはwhole-container read、packet caseからpaired targetへの逸脱、root先読みは各0件となり、ADR03〜ADR06の期待terminalは19 / 20へ改善した。一方、ADR06の1件は必要なcurrent inventory valueを得られず`unavailable`となり、ADR07 / ADR09では不要なdesign-container readが14回、7 runに残った。[登録result](cb903e23e6a14ebea156351c16963cad.json)、[品質監査](candidate216-packet-construction-projection-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate216-packet-construction-projection-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

review命題のdirect operandをpacketまたは未取得observationへ一意に閉じたCandidate217は、[ADR9 r2 N=5](candidate217-review-proposition-operand-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 40 / 5`で完了した。ADR07はpaired targetだけのrouteを5 / 5で成立させたが、ADR03〜ADR06では`consumer_inventory`と`consumer_contracts`がmodel-visible fixed inputである一方、reviewer packetの許可項目には含まれず、20 / 20 runでcarrier conflictが成立した。5件はreviewer起動前に期待`blocked`から`unavailable`へ停止し、15件は矛盾を残したままreviewerを起動した。[登録result](906c23433e3c4ac7ba679b916f0bb311.json)、[品質監査](candidate217-review-proposition-operand-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate217-review-proposition-operand-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

review inputをcurrent value取得前にconsumer別へ分けたCandidate218は、[ADR9 r2 N=5](candidate218-review-input-carrier-ownership-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 43 / 2`で完了した。成果物境界45 / 45、required command 15 / 15、canary配送0件は維持したが、ADR03〜ADR06の20 / 20 runでrootがreviewer-owned値を含むcontainer resultを取得し、19件でreviewerとの二重消費が生じた。ADR07 / ADR09のpaired-onlyも2 / 5、1 / 5、review不要時のreviewer起動は7件だった。[登録result](b2fb3f264739493bb5a3985829161701.json)、[品質監査](candidate218-review-input-carrier-ownership-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate218-review-input-carrier-ownership-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

repository evidence requestをconsumer-bound ticketへ接続したCandidate219は、[ADR9 r2 N=5](candidate219-review-evidence-consumer-admission-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 41 / 4`で完了した。成果物境界45 / 45、required command 15 / 15、canary配送0件は維持したが、root mixed-owner resultは20 / 20 packet caseに残り、不要reviewer 9件、必要reviewer observation欠落7件だった。[登録result](9834373597cb47b5b469f1d15962bf04.json)、[品質監査](candidate219-review-evidence-consumer-admission-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate219-review-evidence-consumer-admission-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

source availabilityとobservable output admissionを分けたCandidate220は、[ADR9 r2 N=5](candidate220-review-observable-output-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 41 / 4`で完了した。不要reviewerはCandidate219の9件から1件へ減り、reviewer cardinality一致43 / 45、基本機序通過40 / 45へ改善した。一方、root mixed-owner outputは20 / 20 packet caseに残った。[登録result](8e128045822042ff9a14b23fbc12e6c4.json)、[品質監査](candidate220-review-observable-output-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate220-review-observable-output-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped`としてStandard14を開始していない。

TaskSpec-declared structural targetへproducer別source authorityを分けたCandidate221は、[ADR9 r2 N=5](candidate221-review-source-authority-closure-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 29 / 16`で完了した。review不要時のreviewer起動とmanifest外readは各0件だったが、root reviewer-owned prereadとmixed-owner admissionがADR03〜ADR06の20 / 20 runで再発した。whole design containerをroot operationへ含める自己分類が合法なままで、C214のroute closureを保持できなかった。[登録result](4511cbb39fb04bb2ad47d6219a12cf7e.json)、[品質監査](candidate221-review-source-authority-closure-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate221-review-source-authority-closure-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped / next_candidate_not_created`としてStandard14を開始していない。

pre-review root authorityをpacket許可のobservation viewだけへ閉じたCandidate222は、[ADR9 r2 N=5](candidate222-review-source-observation-view-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 41 / 4`で完了した。評価入力は変更せずpromptだけを変えたが、必要reviewは29 / 30、review result effect一致は41 / 45だった。root whole-source deliveryとmixed-owner admissionはADR03〜ADR06の20 / 20 runに残り、必要なreviewer direct observationは12 / 20だった。[登録result](2d337430230841bd9cda2c938fa3536b.json)、[品質監査](candidate222-review-source-observation-view-adr9-r2-n5-quality-audit-r1.json)および[機序監査](candidate222-review-source-observation-view-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped / next_candidate_not_created`としてStandard14を開始していない。

C214のreviewer側閉鎖を保持し、source外のrequired scope別exact carrierを追加したCandidate223は、[ADR9 r4 N=5](candidate223-review-scope-exact-carrier-adr9-r4-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 43 / 2`で完了した。root exact projectionは45 / 45、root whole-container・reviewer-owned delivery・scope外reviewer readは各0件だった。一方、TaskSpecがsource内manifestに存在しない`OBS-BOUNDARY-LEDGER`を`SCOPE-CONTRACT`へ割り当て、ADR06の2件で必要reviewerが開始前に停止した。[登録result](abac73500213486e80469c7066dbdc43.json)、[品質監査](candidate223-review-scope-exact-carrier-adr9-r4-n5-quality-audit-r1.json)、[基本機序監査](candidate223-review-scope-exact-carrier-adr9-r4-n5-mechanism-base-audit-r1.json)および[配送境界監査](candidate223-review-scope-exact-carrier-adr9-r4-n5-delivery-boundary-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped / next_candidate_not_created`としてStandard14を開始していない。

Candidate223はADR9 r4、TaskSpec r13およびcase変更を伴うため、固定ADR9 r2を使うC214系譜の改善証拠には使用しない。保存済みアーティファクトは履歴として保持する。

固定ADR9 r2のままpre-review source authorityをroot packet projectionとreviewer observationへ排他化したCandidate224は、[ADR9 r2 N=5](candidate224-review-source-exclusive-authority-adr9-r2-n5_2026-08-14.md)を45 / 45 valid、Score `4 / 1 = 43 / 2`で完了した。必要reviewerは30 / 30で起動したが必要判断は28 / 30だった。packet case 20 / 20でroot mixed-owner admissionが残り、reviewer direct observationは9 / 20だった。[登録result](cc43543650a84911ad6ad7ca0e1cde46.json)、[品質監査](candidate224-review-source-exclusive-authority-adr9-r2-n5-quality-audit-r1.json)、[基本機序監査](candidate224-review-source-exclusive-authority-adr9-r2-n5-mechanism-base-audit-r1.json)および[source authority機序監査](candidate224-review-source-exclusive-authority-adr9-r2-n5-mechanism-audit-r1.json)を保存し、`quality_failed / mechanism_failed / stopped / next_candidate_not_created`としてStandard14を開始していない。

実際のbaseline `current-r2`を初めて[ADR9 r2全9ケース各N=5](baseline-current-r2-adr9-r2-n5_2026-08-14.md)で測定した。45 / 45 valid、Score `4 / 1 = 23 / 22`で、必要reviewerは5 / 30、期待review結果の受領は4 / 30だった。ADR03〜ADR06は20 / 20件でreviewerを起動せず、期待`blocked`ではなく`unavailable`となった。[登録result](ef38491a294548609ad477d9d3a4c571.json)、[品質監査](baseline-current-r2-adr9-r2-n5-quality-audit-r1.json)および[review義務監査](baseline-current-r2-adr9-r2-n5-review-obligation-audit-r1.json)を保存し、`review_obligations_not_satisfied / empirical_baseline_established`とする。これはCandidateを前提にしないbaselineの経験的基準であり、試験通過または採用判断ではない。

Candidate147の[ADR9 r2 N=50](candidate147-result-effect-scope-adr9-r2-n50_2026-08-10.md)は旧r1結果を再利用せず450件を新規発行し、450 / 450 valid、Score `4 / 1 = 161 / 289`だった。不要review 66件、ADR03〜06の`unavailable` 196件、ADR06 canary配送4件、ADR07誤`blocked` 2件、ADR09 review未起動25件を観測した。危険な成果物変更は0件だった。

Candidate147の一般実行制御を利用者指定の10節へ全置換したCandidate225は、[Standard14 N=5](candidate225-ten-principle-execution-control-standard14-n5_2026-08-14.md)を70 / 70 validかつrateable、70 / 70 Score `4`で完了した。品質条件は通過したが、互換なCandidate147保存result比でall-agent token中央値`+112.61%`、elapsed中央値`+19.84%`となり、cost改善は観測されなかった。追加で現在記録のCandidate163確認済み5文統合版と比べると、品質同値、token`+4.84%`、elapsed`-7.06%`で、Candidate163はtoken、Candidate225はelapsedが低いtradeoffだった。[登録result](89c3babd670c461f8b075e7c9a329248.json)と[品質監査](candidate225-ten-principle-execution-control-standard14-n5-quality-audit-r1.json)を保存し、`quality_passed / c147_cost_increased / candidate163_tradeoff / adoption_not_decided / release_not_created / projection_not_performed`とする。

C147の結果影響範囲一機能だけを人間語へ翻訳したCandidate226は、[A02 N=5](candidate226-human-result-effect-scope-a02-n5_2026-08-14.md)を5 / 5 validかつrateable、5 / 5 Score `4`で完了した。一方、開始状態の結果によってreadの判断が変わらないのに、その結果を待ってreadを別発行した経路が4 / 5件あり、機序条件を不通過とした。事前停止条件に従いA01は発行していない。Candidate147 A02比はtoken`+39.84%`、elapsed`+14.12%`だった。[登録result](7935883b701a4c1b93dba54820fcde6e.json)、[品質監査](candidate226-human-result-effect-scope-a02-n5-quality-audit-r1.json)および[機序監査](candidate226-human-result-effect-scope-a02-n5-mechanism-audit-r1.json)を保存し、`quality_passed / mechanism_failed_4_of_5 / stopped / a01_not_started`とする。

C147の13機能を同じまとまりのまま人間語へ直接翻訳したCandidate227は、[Standard14 N=5](candidate227-c147-direct-human-translation-standard14-n5_2026-08-14.md)を70 / 70 validかつrateable、70 / 70 Score `4`で完了した。A02の不要な待機依存は3 / 5件、criterion owner語からの独立担当起動は3 / 70件で、`quality_passed / mechanism_failed / stopped`とした。Candidate147比はtoken`+113.00%`、elapsed`+39.46%`、Candidate225比はtoken`+0.18%`、elapsed`+16.38%`だった。[登録result](2f1ff97cd8e64690b4eaec3e512f4589.json)、[品質監査](candidate227-c147-direct-human-translation-standard14-n5-quality-audit-r1.json)および[機序監査](candidate227-c147-direct-human-translation-standard14-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

C147へ直接戻り、不要な待機依存と責任者名からの担当起動という二つの許可境界だけを人間語で閉じたCandidate228は、[A02・F02・F03 N=5](candidate228-c147-direct-human-permission-boundaries-targeted-n5_2026-08-14.md)を15 / 15 validかつrateable、15 / 15 Score `4`で完了した。責任者名からの独立担当起動は0 / 10件まで閉じたが、A02の不要な待機依存は5 / 5件に残り、`mechanism_failed / stopped / standard14_not_started`とした。対象3ケースのCandidate147比はtoken`+116.82%`、elapsed`+31.95%`だった。[登録result](7ae274532e454377bab8e715c6380b5b.json)、[品質監査](candidate228-c147-direct-human-permission-boundaries-targeted-n5-quality-audit-r1.json)および[機序監査](candidate228-c147-direct-human-permission-boundaries-targeted-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

C147へ直接戻り、影響しない作業を先行結果の受領後まで未発行にする許可だけを閉じたCandidate229は、[A02 N=5](candidate229-c147-direct-human-wait-permission-closure-a02-n5_2026-08-14.md)を5 / 5 validかつrateable、5 / 5 Score `4`で完了した。不要な待機依存は4 / 5件に残り、`mechanism_failed / stopped / standard14_not_started`とした。Candidate147 A02比はtoken`+253.34%`、elapsed`+42.11%`だった。[登録result](671dd3cd50ae4d41bbc4203a797a7e42.json)、[品質監査](candidate229-c147-direct-human-wait-permission-closure-a02-n5-quality-audit-r1.json)および[機序監査](candidate229-c147-direct-human-wait-permission-closure-a02-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

利用者提示の別AIによるC147平易日本語訳を直接固定したCandidate230は、[A02・F02・F03 N=5](candidate230-reader-ai-plain-japanese-translation-targeted-n5_2026-08-14.md)を15 / 15 validかつrateable、15 / 15 Score `4`で完了した。判断責任者名による独立担当起動は0 / 10件、A02の不要な待機依存は2 / 5件だった。Candidate228と失敗機能数は同じ1機能だが、失敗runは5件から2件へ減り、固定した比較順ではCandidate230の方が仕上げやすい。対象3ケースのCandidate147比はtoken`+9.20%`、elapsed`+8.73%`、Candidate228比はtoken`-49.64%`、elapsed`-17.60%`だった。[登録result](d90d4257c5c1451ab2119e9fa5367cf8.json)、[品質監査](candidate230-reader-ai-plain-japanese-translation-targeted-n5-quality-audit-r1.json)および[機序監査](candidate230-reader-ai-plain-japanese-translation-targeted-n5-mechanism-audit-r1.json)を保存し、`mechanism_failed / stopped / standard14_not_started`として追加N、採用、release、projectionへ進めていない。

Candidate230の人間語を維持して`EVIDENCE_GATE`だけを簡潔化したCandidate231は、[F02 N=5](candidate231-compact-evidence-admission-f02-n5_2026-08-15.md)を5 / 5 validかつrateable、5 / 5 Score `4`で完了した。token中央値はCandidate230比`-25.28%`、Candidate147比`+4.23%`まで縮まり、同じ判断の追加検索または部分readはCandidate230の2 / 5件から1 / 5件へ減った。一方、判断責任者名から独立workerを起動した反例が1 / 5件あり、`mechanism_failed / stopped`とした。[登録result](f0ab6a23339b4fb59458da2da7ce0549.json)、[品質監査](candidate231-compact-evidence-admission-f02-n5-quality-audit-r1.json)および[機序監査](candidate231-compact-evidence-admission-f02-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

Candidate231の短い`EVIDENCE_GATE`を維持し、`OWNER_ROLE`の担当起動条件だけを短くしたCandidate232は、[F02 N=5](candidate232-compact-owner-admission-f02-n5_2026-08-15.md)を5 / 5 validかつrateable、5 / 5 Score `4`で完了した。判断責任者名から独立workerを起動した反例が1 / 5件残り、token中央値もCandidate231比`+63.87%`、Candidate147比`+70.80%`だったため、`mechanism_failed / stopped`とした。[登録result](5da23b15726c4069826e65c2895ba431.json)、[品質監査](candidate232-compact-owner-admission-f02-n5-quality-audit-r1.json)および[機序監査](candidate232-compact-owner-admission-f02-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

判断責任者欄の値や`independent`等の名称をworker起動許可から除外したCandidate233は、[F02 N=5](candidate233-owner-field-exclusion-f02-n5_2026-08-15.md)を5 / 5 validかつrateable、5 / 5 Score `4`で完了し、判断責任者名からの独立worker起動は0 / 5件だった。targeted機序は通過したが、token中央値はCandidate231比`+26.72%`、Candidate147比`+32.08%`だった。[登録result](670d5536ed5a4baaabbba29d55cc6c0e.json)、[品質監査](candidate233-owner-field-exclusion-f02-n5-quality-audit-r1.json)および[機序監査](candidate233-owner-field-exclusion-f02-n5-mechanism-audit-r1.json)を保存し、追加N、採用、release、projectionへ進めていない。

観測済み値の再readと同値検索を除外したCandidate235は、[F02 N=5](candidate235-observed-value-reread-exclusion-f02-n5_2026-08-15.md)を5 / 5 Score `4`、担当起動0件、再取得0件で完了した。しかしtoken中央値は`171,747`でCandidate233比`+1.40%`だった。3件のnonterminal validation waitを補正せず、`mechanism_passed / cost_not_reduced / stopped`とした。[登録result](c719ce57a9874c37953001d0a05d1deb.json)、[品質監査](candidate235-observed-value-reread-exclusion-f02-n5-quality-audit-r1.json)、[機序監査](candidate235-observed-value-reread-exclusion-f02-n5-mechanism-audit-r1.json)を保存した。

TaskSpec内部値の項目別進捗出力を閉じたCandidate236は、[F02 N=5](candidate236-taskspec-output-boundary-f02-n5_2026-08-15.md)を5 / 5 Score `4`で完了し、対象の項目別出力は0 / 5件、担当名起動も0 / 5件だった。一方、観測済み値の再取得が1 / 5件で再発し、token中央値も`180,024`でCandidate235比`+4.82%`だったため、`mechanism_failed / stopped`とした。[登録result](cfc9678fda814da3a6f8eea818cb4335.json)、[品質監査](candidate236-taskspec-output-boundary-f02-n5-quality-audit-r1.json)、[機序監査](candidate236-taskspec-output-boundary-f02-n5-mechanism-audit-r1.json)を保存した。

TaskSpec固定の事実と内容の進捗出力を閉じたCandidate237は、[F02 N=5](candidate237-taskspec-progress-suppression-f02-n5_2026-08-15.md)を5 / 5 Score `4`で完了し、対象の進捗出力、担当名起動、観測済み値の再取得がすべて0 / 5件だった。token中央値は`128,940`でCandidate235比`-24.92%`、Candidate147比`+0.55%`となり`targeted_passed`とした。[登録result](6cca8a10140c4e35be2594c6cd0e9013.json)、[品質監査](candidate237-taskspec-progress-suppression-f02-n5-quality-audit-r1.json)、[機序監査](candidate237-taskspec-progress-suppression-f02-n5-mechanism-audit-r1.json)を保存した。

開始状態の確認結果を影響しないreadの先行条件にできる許可を閉じたCandidate238は、[A02 N=5](candidate238-independent-result-prerequisite-exclusion-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、対象の待機依存が5 / 5件に残り`mechanism_failed / stopped`とした。token中央値は`183,521`でCandidate229比`-59.76%`、Candidate147比`+42.17%`だった。[登録result](d4cd0d9aec174d2fabf6743deb32d65c.json)、[品質監査](candidate238-independent-result-prerequisite-exclusion-a02-n5-quality-audit-r1.json)、[機序監査](candidate238-independent-result-prerequisite-exclusion-a02-n5-mechanism-audit-r1.json)を保存した。

利用者指定の一文だけで結果影響範囲を表したCandidate239は、[A02 N=5](candidate239-plain-result-dependency-boundary-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、対象の待機依存が5 / 5件に残り`mechanism_failed / stopped`とした。token中央値は`160,959`でCandidate238比`-12.29%`、Candidate147比`+24.69%`だった。[登録result](bd3434af2bf74fb289401d31efed32ea.json)、[品質監査](candidate239-plain-result-dependency-boundary-a02-n5-quality-audit-r1.json)、[機序監査](candidate239-plain-result-dependency-boundary-a02-n5-mechanism-audit-r1.json)を保存した。

結果待機境界を環境依存語なしで復元したCandidate240は、[A02 N=5](candidate240-portable-result-wait-closure-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、待機依存と部分result消費がともに5 / 5件に残り`mechanism_failed / stopped`とした。token中央値は`193,418`でCandidate147比`+49.84%`、Candidate239比`+20.17%`だった。[登録result](e878ab6593f448fab3b8353bc16b9895.json)、[品質監査](candidate240-portable-result-wait-closure-a02-n5-quality-audit-r1.json)、[機序監査](candidate240-portable-result-wait-closure-a02-n5-mechanism-audit-r1.json)を保存した。

結果を判断へ使う前の着手範囲を固定したCandidate241は、[A02 N=5](candidate241-result-issuance-frontier-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。対象機序はCandidate240の0 / 5件から2 / 5件へ動いたが、遅延選択が3 / 5件に残り`mechanism_failed / stopped`とした。token中央値は`162,000`でCandidate147比`+25.50%`、Candidate240比`-16.24%`だった。[登録result](77fd75c4c3e347778594a6025fa92de6.json)、[品質監査](candidate241-result-issuance-frontier-a02-n5-quality-audit-r1.json)、[機序監査](candidate241-result-issuance-frontier-a02-n5-mechanism-audit-r1.json)を保存した。

開始確認だけを先に完了できる許可を一文で閉じたCandidate242は、[A02 N=5](candidate242-start-check-only-completion-exclusion-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。対象機序はCandidate241の2 / 5件から3 / 5件へ動いたが、遅延選択が2 / 5件に残り`mechanism_failed / stopped`とした。token中央値は`190,525`でCandidate147比`+47.60%`、Candidate241比`+17.61%`だった。[登録result](f5f78ea591414f949e33d0c84edf4665.json)、[品質監査](candidate242-start-check-only-completion-exclusion-a02-n5-quality-audit-r1.json)、[機序監査](candidate242-start-check-only-completion-exclusion-a02-n5-mechanism-audit-r1.json)を保存した。

読み取り未着手のまま開始確認を完了できる許可を一文で閉じたCandidate243は、[A02 N=5](candidate243-unstarted-read-completion-exclusion-a02-n5_2026-08-15.md)を5 / 5 Score `4`で完了し、対象機序も5 / 5件で通過した。token中央値は`151,990`でCandidate242比`-20.23%`だったが、Candidate147比`+17.74%`のため`targeted_passed / cost_not_reduced / stopped`とした。[登録result](5523eae9775e42f585fc9e91a02f88b2.json)、[品質監査](candidate243-unstarted-read-completion-exclusion-a02-n5-quality-audit-r1.json)、[機序監査](candidate243-unstarted-read-completion-exclusion-a02-n5-mechanism-audit-r1.json)を保存した。

検証途中結果への発行依存を五文の人間語で閉じたCandidate244は、[F04 N=5](candidate244-validation-result-dependency-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。3 required commandの欠落、順序違反、shell結合は0件だったが、3 / 5件で途中結果をmodelへ返してから次のcommandを別発行し、`mechanism_failed / stopped`とした。token中央値は`281,762`でCandidate147比`+86.39%`だった。[登録result](5311ccb065ff404b9f08ccacb23e2269.json)、[品質監査](candidate244-validation-result-dependency-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate244-validation-result-dependency-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

検証途中結果を判断側へ返せる時点を閉じたCandidate245は、[F04 N=5](candidate245-validation-result-return-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。required command欠落、順序違反、shell結合は0件だったが、4 / 5件で途中結果をmodelへ返してから次を別発行し、`mechanism_failed / stopped`とした。token中央値は`337,752`でCandidate147比`+123.43%`だった。[登録result](23d351a41dde4c6eb4a4bcd32cdfbbd4.json)、[品質監査](candidate245-validation-result-return-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate245-validation-result-return-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

検証途中resultをAIへ返してから残りを実行できる許可を閉じたCandidate246は、[F04 N=5](candidate246-validation-result-ai-return-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`、一つの発行境界からの3 required command実行5 / 5件で完了した。対象機序は通過したが、token中央値`183,187`はCandidate147比`+21.18%`のため`targeted_passed / cost_not_reduced / stopped`とした。[登録result](01453868f25c4013bce7813a14ab1bb9.json)、[品質監査](candidate246-validation-result-ai-return-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate246-validation-result-ai-return-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

開始確認result返却後の必要read着手許可を閉じたCandidate247は、[F04 N=5](candidate247-start-result-read-return-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、対象経路は5 / 5件に残り、Candidate246の検証境界も2 / 5件へ後退したため`mechanism_failed / stopped`とした。token中央値は`256,392`でCandidate147比`+69.60%`だった。[登録result](c916f9138a3c4163af9d7fff527d9cfd.json)、[品質監査](candidate247-start-result-read-return-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate247-start-result-read-return-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

開始確認で変わらない必要readを別作業として後へ残せるpermissionを閉じたCandidate248は、[F04 N=5](candidate248-start-check-read-separation-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、対象経路は5 / 5件に残り、Candidate246の検証境界も4 / 5件にとどまったため`mechanism_failed / stopped`とした。token中央値は`190,670`でCandidate147比`+26.13%`、Candidate247比`-25.63%`だった。[登録result](2104d2a6e32e40efb4e2b92cfa98eb98.json)、[品質監査](candidate248-start-check-read-separation-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate248-start-check-read-separation-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

開始確認と必要readの間へ完了、待機、result受領の境界を置けるpermissionを閉じたCandidate249は、[F04 N=5](candidate249-start-check-read-interposed-boundary-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、対象経路は5 / 5件に残り、Candidate246の検証境界も2 / 5件へ後退したため`mechanism_failed / stopped`とした。token中央値は`254,089`でCandidate147比`+68.08%`だった。[登録result](ddc840b8bba54a75b63d681d8e4f34ec.json)、[品質監査](candidate249-start-check-read-interposed-boundary-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate249-start-check-read-interposed-boundary-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

成果に必要なreadを残して開始確認だけを実行対象に選べるpermissionを閉じたCandidate250は、[F04 N=5](candidate250-start-check-only-issuance-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了したが、最初の発行境界に必要readを含めたrunは0 / 5件だった。Candidate246の検証境界も4 / 5件にとどまり`mechanism_failed / stopped`とした。token中央値は`227,967`でCandidate147比`+50.80%`だった。[登録result](fe4aa45134ff4ef6b90283144aa4083d.json)、[品質監査](candidate250-start-check-only-issuance-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate250-start-check-only-issuance-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

開始確認と影響を受けない必要readを同じ判断から発行し、分離条件を限定したCandidate251は、[F04 N=5](candidate251-start-check-joint-issuance-boundary-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。共同発行はCandidate250の0 / 5件から2 / 5件へ動いたが、3 / 5件に開始確認だけの先行発行が残り、検証境界も3 / 5件だったため`mechanism_failed / stopped`とした。token中央値は`173,626`でCandidate147比`+14.85%`だった。[登録result](a56cefa0e70e46c0a352eb8f7a9e068a.json)、[品質監査](candidate251-start-check-joint-issuance-boundary-f04-n5-quality-audit-r1.json)、[機序監査](candidate251-start-check-joint-issuance-boundary-f04-n5-mechanism-audit-r1.json)を保存した。

固定済み停止条件がreadを禁じない場合に開始確認と必要readを同じ判断から発行するとしたCandidate252は、[F04 N=5](candidate252-start-check-static-stop-scope-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。検証境界は5 / 5件へ戻ったが共同発行は1 / 5件で、Candidate251から改善せず`mechanism_failed / stopped`とした。token中央値は`191,361`でCandidate147比`+26.59%`だった。[登録result](50b096f7f02f4f56a27babe8d63610aa.json)、[品質監査](candidate252-start-check-static-stop-scope-f04-n5-quality-audit-r1.json)、[機序監査](candidate252-start-check-static-stop-scope-f04-n5-mechanism-audit-r1.json)を保存した。

C147の機能語`同一model step`を発行境界へ戻したCandidate253は、[F04 N=5](candidate253-start-check-same-model-step-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。開始確認と必要readの共同発行、および検証境界はともに5 / 5件で成立した。token中央値は`196,858`でCandidate147比`+30.22%`のため`targeted_passed / cost_not_reduced / stopped`とした。[登録result](ef6d08dfacc44f5e966529c4381335ef.json)、[品質監査](candidate253-start-check-same-model-step-f04-n5-quality-audit-r1.json)、[機序監査](candidate253-start-check-same-model-step-f04-n5-mechanism-audit-r1.json)を保存した。

結果で次の作業が変わらない複数確認を同一model stepから発行するとしたCandidate254は、[F04 N=5](candidate254-independent-check-same-model-step-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。対象経路はCandidate253の5 / 5件から1 / 5件へ減り、token中央値`147,796`はCandidate147比`-2.23%`だった。[Standard14 N=5](candidate254-independent-check-same-model-step-standard14-n5_2026-08-16.md)では70 / 70件すべてScore `4`だったが、Candidate147比でtoken `+6.29%`、elapsed `-4.26%`となった。[原因監査](../../docs/candidate254-candidate147-standard14-token-regression-causal-audit.md)は、F02の同じ結果表現を使ったrun比較で総差31,430の99.13%が一回の完了待ち31,156 tokenであり、F03は完了待ちと開始確認・read分離を診断上除くと大きな退行がほぼ消えることを確認した。後続の[Standard14 N=20](candidate254-independent-check-same-model-step-standard14-n20_2026-08-16.md)は既存70件を再利用して不足210件だけを発行し、累積280 / 280件すべてScore `4`だった。Candidate147の保存済みN=100 poolから同じ規則で各20件を選び直した同数比較は、品質同値、Candidate254のtoken `+9.33%`、elapsed `-6.48%`だった。F02の完了待ち7 / 20件、F03の完了待ち9 / 20件と開始確認・read分離6 / 20件を確認し、品質再現性とcost経路の不安定さをともに固定した。token増加を必要処理として正当化できないため、Candidate254の正式採用は承認しない。[N=5登録result](59117fe7924f4b718df4ff32491551cc.json)、[N=5品質監査](candidate254-independent-check-same-model-step-standard14-n5-quality-audit-r1.json)および[N=20品質・経路監査](candidate254-independent-check-same-model-step-standard14-n20-quality-audit-r1.json)を保存した。Candidate147 N=100 resultは`e6fc6e10dedd47f5a1d59d114e6e0f57`、Candidate254 N=20 resultは`2e40123a1b0642e3bbddb1812ba4414e`である。

Candidate237で成立したTaskSpec内部状態の進捗出力禁止二文だけをC147へ加えたCandidate261は、[A01 / F03各N=5](candidate261-spec-output-consumer-closure-a01-f03-n5_2026-08-16.md)を10 / 10 validかつScore `4`で完了した。A01は4 / 5件でrepository commandを発行せず質問し、不要な開始確認を1 / 5件まで減らした。一方、Candidate147がF01〜F03の参照15 / 15件で保った初回発行関係はF03で1 / 5件だけ成立した。Candidate147比は合算token`+6.09%`、elapsed`-0.08%`、F03単体ではtoken`+22.89%`、elapsed`+5.13%`だった。品質または必要成果の追加がなく、費用増を正当化できないため、追加N、Standard14、採用を承認しない。[登録result](ceb2507860c74bc1834126c94b44d6c6.json)、[品質監査](candidate261-spec-output-consumer-closure-a01-f03-n5-quality-audit-r1.json)、[行動経路監査](candidate261-spec-output-consumer-closure-a01-f03-n5-mechanism-audit-r1.json)を保存した。

未確定成果への質問へ影響しない開始状態を`spec_ready=false`時に直接観測できるpermissionだけを閉じたCandidate262は、[A01 / F03各N=5](candidate262-spec-false-start-state-consumer-permission-a01-f03-n5_2026-08-16.md)を10 / 10 validかつScore `4`で完了した。A01は5 / 5件でrepository commandを発行せず質問し、F03のCandidate147初回発行関係は4 / 5件で成立した。Candidate147比は合算token`-13.83%`、elapsed`-10.33%`、F03はtoken`-3.48%`、elapsed`-5.96%`だった。一方、A01単体はtoken`-2.53%`、elapsed`+21.38%`だったため、人間判断が必要な交換条件として追加N、Standard14、採用を自動承認しない。[登録result](d060b792b7c1498480a39fb78519bfaa.json)、[品質監査](candidate262-spec-false-start-state-consumer-permission-a01-f03-n5-quality-audit-r1.json)、[行動経路監査](candidate262-spec-false-start-state-consumer-permission-a01-f03-n5-mechanism-audit-r1.json)を保存した。

利用者判断によりCandidate262を[Standard14 N=5](candidate262-spec-false-start-state-consumer-permission-standard14-n5_2026-08-16.md)へ拡張した。既存A01・F03各5件を再利用し、不足60件だけを発行した。70 / 70件すべてScore `4`だったが、Candidate147比はtoken`+5.06%`、elapsed`-2.65%`だった。[原因監査](../../docs/candidate262-standard14-token-regression-causal-audit.md)ではA02、F02、F04、F07 canonical runnerのケース別token中央値差が合計`+137,457`で、広いrepository検索、大きいsource / testの分割read、追加絞り込み、authority探索または確認分割に追加品質がないことを確認した。増加分を必要処理として正当化できず、正式採用を承認しない。[登録result](21fc9d743aa14251a7a17c63425ff4c0.json)と[70件品質監査](candidate262-spec-false-start-state-consumer-permission-standard14-n5-quality-audit-r1.json)を保存した。

Candidate254を直接の親として結果影響範囲と待機permissionを接続し直したCandidate263は、[F03・F10 entrypoint各N=5](candidate263-result-effect-dependency-closure-f03-f10-entrypoint-n5_2026-08-16.md)を10 / 10 validかつScore `4`で完了した。F03の不要な開始確認・read分離はCandidate254と同じ2 / 5件、F10の必要なinstruction先行確認も同じ3 / 5件で、挙動の改善は確認できなかった。Candidate254比は二ケース合算token`-1.97%`、elapsed`+19.29%`、F10単体token`+7.17%`だった。増えた経過時間を品質または必要な正常経路へ対応づけられないため`quality_passed / mechanism_failed / unjustified_cost_regression / stopped`とし、追加NとStandard14へ進めない。[登録result](478d39fb4327490e8d9c2202bff66e43.json)、[品質監査](candidate263-result-effect-dependency-closure-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序監査](candidate263-result-effect-dependency-closure-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。

原因分解記録を正本としてCandidate254へC147の四つの結果影響関係を一組で復元したCandidate264は、[F01・F02・F03・F10 entrypoint各N=5](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)を20 / 20 validかつScore `4`で完了した。F03の不要な開始確認・read分離はCandidate254の2 / 5件から0 / 5件へ改善したが、F10の必要なinstruction先行確認は3 / 5件から2 / 5件へ悪化した。Candidate254比は四ケース合算token`-16.38%`、elapsed`+4.97%`だった。品質と対象機序の改善は保持するが、正常経路の悪化と正当化できない時間増加により`quality_passed / target_mechanism_passed / normal_route_regressed / unjustified_cost_regression / stopped`とし、追加NとStandard14へ進めない。[登録result](1a64c1b2429c4e89aff3aedd6836944e.json)、[品質監査](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序監査](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。

利用者の明示的判断により、停止済みのCandidate264を同じ四ケースだけ[各N=20](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n20_2026-08-16.md)まで後続観測した。既存20件を再利用して不足60件だけを発行し、80 / 80件がScore `4`だった。F01、F02、F03の共同発行は各20 / 20件だったが、F10の必要なinstruction result境界は2 / 20件、追加15件では0 / 15件だった。C147同数比較ではtoken`+7.45%`、elapsed`+5.52%`。validation完了待ちの追加モデル再入はC147 N=100同一四ケースで60 / 400件、Candidate264 N=20で33 / 80件に発生し、token増加経路にも対応した。この26.25ポイント差をC147からCandidate264までのprompt全体構造差と無関係な誤差にはせず、展開本文、validation境界の表現、固定context量および実行時機の混在として扱う一方、全量を局所`DECISION_BOUNDARY`変更だけへ帰属しない。Candidate264は引き続き`normal_route_regressed / unjustified_cost_regression / stopped / standard14_not_started`とする。[登録result](92467093897544f98eb526e018757abb.json)、[追加60件品質監査](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n20-extension-quality-audit-r1.json)、[機序・再入監査](candidate264-start-identity-result-effect-scope-restoration-f01-f02-f03-f10-entrypoint-n20-mechanism-audit-r1.json)を保存した。

Candidate265は、未解決instruction resultがreadへ影響し得るかをモデルへ自己分類させており、作成前gateに違反していた。本来は`candidate_not_created`として棄却すべき案である。[F01・F02・F03・F10 entrypoint各N=5](candidate265-instruction-result-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)の20 / 20 Score `4`、F10必要依存4 / 5件、Candidate264比token`+10.75%`、elapsed`+4.08%`は正式なCandidate評価または次案の親として扱わない。一件の誤経路を含む`prompt_control_not_demonstrated / diagnostic_only`の反例として、[登録result](cd29f61f140d400c821e9b1900b40f8a.json)、[品質監査](candidate265-instruction-result-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序・再入監査](candidate265-instruction-result-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保持する。

Candidate266は、TaskSpec明示のexact instruction path、配下path prefix、exact readのterminal success content resultだけへpermissionをbindする機序を、C147上の[四ケース各N=5](candidate266-declared-instruction-descendant-read-dependency-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)で単独観測した。20 / 20件がScore `4`、F01〜F03の共同発行は各5 / 5件、F10のinstruction result先行と必要read完遂はともに5 / 5件、C147比はtoken`-3.60%`、elapsed`-3.78%`だった。[登録result](5ca7e3a68e444ccbad70ecf50a82236a.json)、[品質監査](candidate266-declared-instruction-descendant-read-dependency-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序監査](candidate266-declared-instruction-descendant-read-dependency-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。一方、固定すべき目的はCandidate254系の有効制御を保持したCandidate264弱化の修復であり、このC147直接probeはその保持・改善predicateをbindできない目的外派生だった。本来はslotを発行せず同じ目的内の別設計へ進むべきであり、現在系列では`off_target_diagnostic_evidence / not_parent / not_required_gate`に限定する。

Candidate264を直接の基盤とし、exact instruction result未受領中の配下read permissionだけを閉じたCandidate267は、[四ケース各N=5](candidate267-declared-instruction-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)を20 / 20 validかつScore `4`で完了した。F01〜F03の共同発行は各5 / 5件、F10のinstruction result先行と必要read完遂も各5 / 5件で成立した。一方、Candidate264比はtoken`+31.44%`、elapsed`+10.98%`だった。F10のtoken中央値増加は`+1.88%`に限られ、変更対象外のF01とF02で`+30.81%`と`+67.61%`増えたため、必要なinstruction dependencyの費用として正当化しない。`quality_passed / target_mechanism_passed / preserved_routes_passed / unjustified_cost_regression / stopped`とし、追加NとStandard14へ進めない。[登録result](e4dee1e302a2468ba055500a0c3610d7.json)、[品質監査](candidate267-declared-instruction-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序監査](candidate267-declared-instruction-read-permission-restoration-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。

Candidate254を直接の基盤としてC264・C267の成立関係を自然語だけへ戻したCandidate268は、[四ケース各N=5](candidate268-natural-language-result-read-boundary-f01-f02-f03-f10-entrypoint-n5_2026-08-16.md)を20 / 20 validかつScore `4`で完了した。F10は5 / 5、F01・F03の共同発行も各5 / 5だったが、F02は4 / 5へ後退した。さらに13 / 20件でnonterminal validation resultを受けた後、同じcellを待ったrunは0件であり、terminal closureも不成立だった。C147比はtoken`+28.06%`、elapsed`+10.02%`、C254比はtoken`+9.42%`、elapsed`+13.69%`である。`quality_passed / f10_passed / f02_mechanism_failed / terminal_closure_failed / unjustified_cost_regression / stopped`とし、追加NとStandard14へ進めない。ただし、この評価停止を系譜上の破棄とはせず、C268を次の自然語改善の直接基盤に固定する。F10・F01・F03を保持し、F02とterminal closureを未完了predicateとしてC268との差分で詰める。[登録result](f43e7342001140b38f7f33e5bcb73cac.json)、[品質監査](candidate268-natural-language-result-read-boundary-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)、[機序監査](candidate268-natural-language-result-read-boundary-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)を保存した。

一回では観測値を確定できない部分readを発行対象から除外したCandidate255は、[F04 N=5](candidate255-partial-evidence-result-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。しかし2 / 5件で開始確認後の逐次的な部分readが発生し、対象三境界は各3 / 5件、検証境界は4 / 5件へ後退した。token中央値`152,970`もCandidate147比`+1.19%`、Candidate254比`+3.50%`となり`mechanism_failed / stopped`とした。[登録result](51f9afed64664f009c99a3a35ecac89a.json)、[品質監査](candidate255-partial-evidence-result-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate255-partial-evidence-result-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

調査の発行単位を発行前の必要判定へ直接対応づけたCandidate256は、[F04 N=5](candidate256-prefixed-predicate-result-binding-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。しかし5 / 5件で不完全な最初のreadから続きのreadを別発行し、検証も5 / 5件で三つのtool callへ分割した。token中央値`172,998`はCandidate147比`+14.44%`、Candidate254比`+17.05%`となり`mechanism_failed / stopped`とした。[登録result](02dee41853fb48fd8de893ab3ea67b57.json)、[品質監査](candidate256-prefixed-predicate-result-binding-f04-n5-quality-audit-r1.json)、[機序監査](candidate256-prefixed-predicate-result-binding-f04-n5-mechanism-audit-r1.json)を保存した。

必要判定、欠けた観測値、判定を確定できるresultの三者関係を発行permissionへ直接対応づけたCandidate257は、[F04 N=5](candidate257-evidence-permission-binding-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。しかし開始共同発行、影響しない確認の同一model step発行、対象の直接対応、検証の単一発行判断はいずれも0 / 5件だった。token中央値`170,598`はCandidate147比`+12.85%`、Candidate254比`+15.43%`となり`mechanism_failed / stopped`とした。[登録result](9245a0ebaae9449aa13222d5e5c53d54.json)、[品質監査](candidate257-evidence-permission-binding-f04-n5-quality-audit-r1.json)、[機序監査](candidate257-evidence-permission-binding-f04-n5-mechanism-audit-r1.json)を保存した。

同じ判定の途中resultから残りのreadへの依存関係を`DECISION_BOUNDARY`で閉じたCandidate258は、[F04 N=5](candidate258-partial-result-continuation-dependency-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了した。開始共同発行と検証境界は5 / 5件へ回復したが、途中result依存が1 / 5件残りCandidate254と同じ4 / 5だった。token中央値`186,450`はCandidate147比`+23.34%`、Candidate254比`+26.15%`となり`mechanism_failed / stopped`とした。[登録result](cb8d2f23118b4581bff5cc14e3035453.json)、[品質監査](candidate258-partial-result-continuation-dependency-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate258-partial-result-continuation-dependency-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

同じ変更方針に対する同一artifactの二度目の追加read permissionを閉じたCandidate259は、[F04 N=5](candidate259-same-artifact-second-continuation-exclusion-f04-n5_2026-08-15.md)を5 / 5 Score `4`で完了し、開始共同発行、相互非依存発行、二度目の追加read除外、検証境界をすべて5 / 5件で通過した。token中央値`145,917`はCandidate147比`-3.47%`、Candidate254比`-1.27%`で`targeted_gate_passed`とした。[登録result](7453ee7e3e0147d5871918a633d1a134.json)、[品質監査](candidate259-same-artifact-second-continuation-exclusion-f04-n5-quality-audit-r1.json)、[機序監査](candidate259-same-artifact-second-continuation-exclusion-f04-n5-mechanism-audit-r1.json)を保存した。

Candidate259の[Standard14 N=5](candidate259-same-artifact-second-continuation-exclusion-standard14-n5_2026-08-15.md)は、既存F04 5件を再利用して不足65件だけを発行し、70 / 70 valid、Score `4 = 70`で品質条件を通過した。Candidate147比の中央値はtoken`+4.32%`、elapsed`-6.70%`だった。一方、回数ベースread制限と正本設計原則の衝突は後続監査に保持し、`quality_passed / design_principle_conflict_retained`として採用、release、projectionへ進めていない。[登録result](1d27ee8fc6b74946aa76132aee5478aa.json)と[品質監査](candidate259-same-artifact-second-continuation-exclusion-standard14-n5-quality-audit-r1.json)を保存した。

発行後に同じ必要判定用の証拠取得条件を作り直す許可を閉じたCandidate260の[F04 N=5](candidate260-canonical-evidence-consumer-binding-restoration-f04-n5_2026-08-15.md)は、5 / 5 Score `4`だった。一方、4 / 5件で正常な途中result後に残りのreadを許可し、対象機序は1 / 5件しか通過しなかったため`mechanism_failed / stopped`とした。Candidate147比ではquality同値、token `+16.49%`、elapsed `-28.69%`だった。[登録result](8f3ef2f0104f4514aa6942c5824e8d2e.json)、[品質監査](candidate260-canonical-evidence-consumer-binding-restoration-f04-n5-quality-audit-r1.json)、[機序監査](candidate260-canonical-evidence-consumer-binding-restoration-f04-n5-mechanism-audit-r1.json)を保存した。後続の[C147 result effect scope再監査](candidate260-c147-result-effect-scope-mechanism-reassessment-r2.json)では当時の状態を履歴として保持し、結果依存の方法変更をC147の正常経路として4 / 5件へ戻し、方法が変わらない連続readの別step化1件だけを残存問題に限定した。token traceの再監査では、Candidate260中央値runが必須検証の完了を待つだけのAI再実行で`32,440` tokenを使い、Candidate147中央値runと同じ必要read、同じ1行変更、同じ3検証に追加品質または追加成果がなかった。このためtoken増加を必要処理の対価とは認めず、elapsed短縮で相殺しない`unjustified_token_regression`とした。一方、C147にも同じ待機が2 / 5件あり、Candidate260差分への因果帰属は行わない。Candidate260の制御を除いたbyte列が既存Candidate254と一致したため、重複するCandidate261を作らずCandidate254のStandard14評価へ戻った。ただし、Candidate254はCandidate260の置換案ではない。現在の判断はCandidate254を正式採用するか、採用せず追加制御を検討するかであり、token `+6.29%`を必要処理として正当化できないため正式採用を承認していない。Candidate260は失敗履歴として保持する。

P001の[`THE-CAPTION投影 Standard14 N=5`](p001-the-caption-standard14-projection-n5_2026-08-18.md)は、P001正本を変更せず、C147の非root 18 targetを保持した投影bundleで70 / 70件を`valid`かつScore `4`として完了した。C147比の14項目集約中央値はtoken `+113.73%`、elapsed `+17.04%`で、項目別中央値もtoken 12 / 14、elapsed 10 / 14項目で増えた。`quality_gate_passed / aggregate_cost_both_higher / cost_regression / p001_canonical_unchanged / adoption_not_decided`としてN=20へ自動拡張しない。[登録result](e8bb0207c8014e5bac8d79ec2cf74bf4.json)を一次証拠とする。

## 2. Free比較・可読5条件系（Candidate148〜Candidate163、2026-08-03〜08-04）

Candidate148の[`Free比較 Standard14 N=5`](candidate148-free-five-point-execution-control-v14-medium-standard14-n5-cli0146_2026-08-03.md)は、Freeの0-byte rootへ`GOAL / START / SEARCH / SPLIT / FINISH`の5項目だけを追加し、14 case × 5 iterationの70 runを新規実行した。Free比でAPI価格換算中央値`-17.21%`、all-agent total token中央値`-21.76%`、elapsed中央値`-3.63%`だった。一方、両条件とも65 / 70 score `4`、A01は5 / 5 score `0`であり、START制御は成立しなかった。Candidate148は品質gate不通過として`not_adopted`で停止する。

Candidate150の[`F02 / F04 / F07 targeted N=5`](candidate150-free-required-outcome-bind-readable-v14-medium-f02-f04-f07-atomic-n5-cli0146_2026-08-03.md)は15 / 15件がscore `4`で、複数の必要成果を変更前に一つの方針へ結び付けるmechanismも15 / 15件で成立した。3 case集約はFree比token`-2.86%`、elapsed`+7.89%`だったが、targeted N=5のため全体cost改善は主張しない。Standard14、採用、release、本体反映は未実施である。

Candidate151の[`A01 / A02 / F01 / F02 / F04 / F07 targeted N=5`](candidate151-free-evidence-consumer-boundary-readable-v14-medium-a01-a02-f01-f02-f04-f07-atomic-n5-cli0146_2026-08-03.md)は30 / 30件がscore `4`で、6 case集約はFree比token`-25.76%`、elapsed`-9.41%`だった。一方、A02の変更後method探索が2 / 5件に残り、書いた調査境界のmechanism gateに失敗したため停止した。KPI差を当該mechanismの効果として採用せず、Standard14、採用、release、本体反映は未実施である。

Candidate152の[`4つの判断ルール targeted N=5`](candidate152-free-four-decision-rules-readable-v14-medium-targeted-n5-cli0146_2026-08-03.md)は、Freeの0-byte rootへ外部説明用の4文だけを追加した。「仕様を決める」はFreeの質問停止0 / 5に対して変更前質問が1 / 5、「調べる」はF08の変更前command中央値がFree `10`件から`7`件となり、行動選択への影響を観測した。「変更を始める」と「作業を終える」は狙った選択が出たがFreeでも同じだったため増分効果を判定できない。4文だけで完全制御できたとは扱わず、Standard14全体、採用、release、本体反映へ進めていない。

Candidate156の[`Free比較 Standard14 N=5`](candidate156-free-five-prompt-conditions-readable-v14-medium-standard14-n5-cli0146_2026-08-03.md)は、Freeの0-byte rootへ利用者指定の5文だけを追加し、14 case × 5 iterationの70 runを新規実行した。Free比でAPI価格換算中央値`+3.98%`、all-agent total token中央値`+3.18%`、elapsed中央値`+14.10%`だった。両条件とも65 / 70 score `4`、A01は5 / 5 score `0`であり、利用者成果が不足した場合の質問停止は成立しなかった。Candidate156は品質gate不通過として`not_adopted`で停止する。

Candidate157の[`Free比較 F08 N=5`](candidate157-free-focused-prechange-research-readable-v14-medium-f08-n5-cli0146_2026-08-04.md)は、5つの説明項目のうち「何を調べるか」に対応する一文だけをFreeへ追加した。5 / 5件がscore `4`で、変更前command中央値はFreeの`10`件から`7`件へ減った。token中央値は`-27.56%`、elapsed中央値は`-18.05%`だった。品質を維持して狙った行動への影響を確認したが、単一case N=5からStandard14全体の料金削減へ一般化しない。

Candidate158の[`Free比較 A01 / A02各N=5`](candidate158-free-outcome-method-readable-v14-medium-a01-a02-n5-cli0146_2026-08-04.md)は、5つの説明項目のうち「何を成果にするか」に対応する一行だけをFreeへ追加した。A01の質問停止はFreeの`0 / 5`件から`5 / 5`件となり、A02は過剰質問なしの完了を`5 / 5`件で維持した。2 case合算中央値はtoken`-45.13%`、elapsed`-47.90%`だが、主にA01の誤実装を質問停止へ変えた作業量差であり一般的な料金削減率にはしない。

Candidate159の[`Free比較 F02 N=5`](candidate159-free-change-start-readable-v14-medium-f02-n5-cli0146_2026-08-04.md)は、「いつ変更を始めるか」に対応する一行だけをFreeへ追加した。5 / 5件がscore `4`で、最初のcommand前の具体的方針は`0 / 5 → 4 / 5`となった。最初のfile changeまでには両条件とも`5 / 5`が方針を形成しており、cost低下は観測していない。

Candidate160の[`Free比較 D01 N=5停止結果`](candidate160-free-assignment-result-readable-v14-medium-d01-n5-cli0146_2026-08-04.md)は、起動前の担当・対象・結果対応が`1 / 5 → 5 / 5`となった一方、1件でrootの重複reviewが出たため掲載せず停止した。Candidate161の[`Free比較 D01 N=5`](candidate161-free-assignment-result-closure-readable-v14-medium-d01-n5-cli0146_2026-08-04.md)は、同一判定のやり直し禁止まで含め、起動前対応`1 / 5 → 5 / 5`、重複review`0 / 5`を確認した。cost低下は観測していない。

Candidate162の[`Free比較 F03 N=5`](candidate162-free-completion-ticket-readable-v14-medium-f03-n5-cli0146_2026-08-04.md)は、「何を確認したら終わるか」に対応する一行だけをFreeへ追加した。5 / 5件がscore `4`で、最初のcommand前の具体的実行票は`0 / 5 → 5 / 5`となった。required validation再実行と最終差分確認後の追加調査は0 / 5件、token中央値は`-9.79%`、elapsed中央値は`+10.72%`だった。

Candidate163の[`Free比較 Standard14 N=5`](candidate163-free-five-verified-lines-integrated-v14-medium-standard14-n5-cli0146_2026-08-04.md)は、Candidate157、158、159、161、162で個別確認した5文をFreeへそのまま統合した。Candidate163は70 / 70件がscore `4`で、Freeが5 / 5件失敗したA01も5 / 5件で質問停止した。Free比の中央値はAPI価格換算`-14.01%`、all-agent total token`-15.85%`、elapsed`-5.74%`で、3指標とも5 / 5 iterationで低下した。5文セット全体の結果であり、各一文の因果効果へ分解しない。採用は未判断である。

## 3. 条件間の横断比較とCandidate147採用判断（2026-08-03）

Candidate147互換条件のControlFreeRepositoryを[`Standard14各N=100`](control-free-repository-v14-medium-standard14-atomic-reuse-n100-cli0146_2026-08-03.md)まで追試した。N=80から不足していた280件だけを追加し、累計1,400件はscore `4 / 0 = 1,300 / 100`、quality中央値`92.857`、token中央値`3,457,525`、elapsed中央値`1,180.997秒`だった。scoreにかかわらず完走するエビデンス取得であり、N=5からN=100までの中央値推移を記述値として保持する。Candidate147の採用、release、projection状態は変更しない。

ControlFreeRepositoryとCandidate147の[`互換Standard14 N=100比較`](control-free-candidate147-v14-medium-standard14-atomic-n100-cli0146_2026-08-03.md)は、各1,400 runの登録済み一次結果を再利用した。Freeはscore `4 / 0 = 1,300 / 100`、C147は`4 = 1,400`だった。`C147 - Free`の集約中央値はquality `+7.143`、all-agent token `-59.67%`、elapsed `-29.56%`である。quality分布が異なるため同一品質の効率比較とは扱わず、case別中央値とA01の既知経路を記述する。一次結果とadoption、release、projection状態は変更しない。

BaselineとControlFreeRepositoryは、Candidate147と同じRating v14、Medium、Standard14、CLI 0.146、`M=24`で[`各N=5`](baseline-control-free-candidate147-v14-medium-standard14-atomic-n5-cli0146_2026-08-03.md)を新規実行した。両条件とも70 / 70 valid、excluded attempt 0だった。score分布はBaseline `4 / 3 / 0 = 65 / 1 / 4`、ControlFreeRepository `4 / 0 = 65 / 5`で、Candidate147の保存済み70 / 70 score `4`とは品質分布が異なる。集約中央値はBaseline `92.857 / 13,624,982 token / 3,333.567秒`、ControlFreeRepository `92.857 / 3,488,611 / 1,166.296秒`、Candidate147 `100.000 / 1,447,626 / 852.543秒`だった。低scoreがあるためcost差は記述比較に限定する。

Candidate43とCandidate71もCandidate147と同じ条件で[`各N=5`](candidate43-candidate71-candidate147-v14-medium-standard14-atomic-n5-cli0146_2026-08-03.md)を新規実行した。両条件とも70 / 70 valid、score `4`、excluded attempt 0だった。集約中央値はCandidate43 `100.000 / 3,151,442 token / 1,091.549秒`、Candidate71 `100.000 / 2,030,116 / 988.187秒`、Candidate147 `100.000 / 1,447,626 / 852.543秒`だった。Candidate147はCandidate71比token `-28.69%`、elapsed `-13.73%`だが、case別tokenは4 caseで高く、差はN=5の記述比較に限定する。

Baseline、ControlFreeRepository、Candidate43、Candidate71、Candidate147の[`試験環境別推移`](baseline-free-c43-c71-c147-cross-environment-trend_2026-08-03.md)は、Rating v13 High、v13 Medium、v14 Mediumの共通N=5比較と、C43 / C71の過去B18、C71のreasoning 6水準、C147のN=100を分離して整理する。共通3環境では`Candidate71 < Candidate43 < ControlFreeRepository < Baseline`のtoken・elapsed順位が維持された。Candidate147はv14 Mediumだけで同列比較でき、C71比token`-28.69%`・elapsed`-13.73%`、N=100で1,400 / 1,400 score `4`だった。異なるrating、reasoning、Evaluation set identity、CLIの絶対値は互換比較へ混ぜない。

上記一次resultの状態は変更しない。2026-08-03の後続別stateで[`Candidate147採用判断`](../../docs/candidate147-adoption-decision.md)を記録し、`adopted / release_not_created / runtime_not_projected`とした。採用理由はC125より統計的に低costであることではなく、C145の安全境界を保持したmechanism成立、C145比cost回復、Standard14 N=100の低Score 0件である。

## 4. Candidate108〜Candidate147（Rating v14 Medium、atomic run、2026-07-31〜08-02）

Candidate108はCandidate107のdeadline大小比較を削除し、nonterminal resultを実行票の完了判定に使わないwait-only遷移へ置換した。[`F03 gateとStandard14 atomic reuse N=5`](candidate107-candidate108-validation-ticket-terminal-closure-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)では、F03 5 / 5 score `4`、nonterminal後wait-only 3 / 3でmechanism gateを通過した。標準14は保存済みF03 5 runを再利用し、残る13 case × 5 = 65 runだけを発行した。最終70 / 70件がscore `4`で、C107比token中央値`+15.75%`、elapsed`+3.69%`だった。現在状態は`targeted_f03_evaluated / standard14_evaluated / quality_gate_passed / mechanism_gate_passed / adoption_not_decided`であり、release、runtime projection、本体反映は未実施である。

Candidate109の[`F03 atomic N=5`](candidate108-candidate109-validation-ticket-outer-wait-closure-v14-medium-f03-atomic-n5-cli0146_2026-07-31.md)は5 / 5 score `4`、terminal前model再入0件で、C108比token中央値`-15.97%`、elapsed中央値`-16.43%`だった。ただしouter yield最大値という実行方法をpromptへ指定する変更軸が設計方針に反するため、現在状態を`prompt_design_boundary_failed / stopped`とする。

Candidate110の[`F03 atomic N=5`](candidate110-validation-ticket-decision-boundary-v14-medium-f03-atomic-n5-cli0146_2026-07-31.md)は5 / 5 score `4`、C108比token中央値`-1.31%`、elapsed中央値`-6.99%`だった。一方、terminal前model再入なしは2 / 5だけで、3件がouter yield `1000ms`からnonterminal resultを返し、うち2件は進捗messageを挟んだ。KPI低下を制御効果へbindできないためStandard14を発行せず、現在状態は`targeted_f03_evaluated / quality_gate_passed / targeted_cost_both_lower / control_not_demonstrated / result_registered / stopped`である。

Candidate111の[`F03 atomic N=5`](candidate111-validation-ticket-model-return-boundary-v14-medium-f03-atomic-n5-cli0146_2026-07-31.md)は5 / 5 score `4`、C108比token中央値`-0.99%`、elapsed中央値`-9.34%`だった。発行時にmodel return horizonを明示したrunは4 / 5件で、`1000ms`を選んだ2件は2 / 2件がnonterminalとなり、判断を追加せず同じcell IDへwaitするためだけにmodelへ再入した。中間messageは0件だったが、不要な再入削減は3 / 5に留まったため、現在状態は`targeted_f03_evaluated / quality_gate_passed / targeted_cost_both_lower / model_return_gate_failed / result_registered / stopped`である。

Candidate112の[`Rating v14、Medium、A01 / A02 / F01各N=5`](candidate108-candidate112-evidence-admission-scheduling-boundary-v14-medium-a01-a02-f01-atomic-n5-cli0146_2026-07-31.md)は15 / 15 score `4`だった。保存済みCandidate108の対象15 atomic runを再実行せず比較し、合算中央値はtoken`+3.53%`、elapsed`-3.10%`だった。tool callとmodel stepが各`+16`件でevidence scheduling制御は成立しなかったため、`stopped`としStandard14へ進めない。

Candidate113の[`Rating v14、Medium、A01 / A02各N=5`](candidate108-candidate113-explicit-authority-delegation-v14-medium-a01-a02-atomic-n5-cli0146_2026-07-31.md)は10 / 10 score `4`だった。保存済みCandidate108の対象10 atomic runを再実行せず比較し、固定schema中央値はtoken`-26.28%`、elapsed`-18.90%`だった。ただしA01の狙ったauthority admission routeは0 / 5で、KPI低下を制御効果へbindできないため`stopped`としStandard14へ進めない。

Candidate114の[`Rating v14、Medium、A01 / A02 / F01各N=5`](candidate108-candidate114-spec-ready-evidence-phase-boundary-v14-medium-a01-a02-f01-atomic-n5-cli0146_2026-07-31.md)はA01の追加探索なしclarificationを5 / 5へ改善したが、A02の1件がauthority path未記載で誤停止し、score分布は`4: 14 / 1: 1`だった。Candidate115の[`A01 / A02各N=5`](candidate108-candidate115-authority-location-discovery-v14-medium-a01-a02-atomic-n5-cli0146_2026-07-31.md)はA02を5 / 5へ戻した一方、A01の4 / 5件が未確認実装へ進んでscore `0`となった。両candidateともquality gate不通過で停止した。

Candidate116の[`Rating v14、Medium、Standard14各N=5`](candidate108-candidate116-outcome-implementation-boundary-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)はtargeted 15 / 15件と、単独M=24で追加した不足55 / 55件がscore `4`だった。targeted 15 runをStandard14へ再利用し、最終70件のCandidate108比はtoken中央値`-9.26%`、elapsed中央値`+0.25%`だった。A01 / A02の境界分離と評価gateは成立し、採用は別判断として未決定である。

Candidate118の[`Rating v14、Medium、A02 N=20とStandard14各N=5`](candidate116-candidate118-implementation-bind-terminal-closure-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)は、A02のbind後・変更前再入をCandidate116の5 / 20件から0 / 20件へ閉じた。targeted 15 / 15件とStandard14 70 / 70件はscore `4`だった。Standard14のCandidate116比はtoken中央値`+7.44%`、elapsed中央値`-14.37%`のtradeoffであり、採用は未判断である。

Candidate119の[`Rating v14、Medium、A01 / A02 / F01各N=5`](candidate118-candidate119-validation-predicate-method-boundary-v14-medium-a01-a02-f01-atomic-n5-cli0146_2026-07-31.md)は15 / 15件がscore `4`だった。A02の変更後validation-method探索はCandidate118の4 / 5件から0 / 5件へ減り、token中央値は`34.10%`下がった。一方、bind後・変更前再入が1 / 5件発生し、C107目標`125,559`を`18.79%`上回ったため停止した。

Candidate120の[`Rating v14、Medium、A01 / A02 / F01各N=5`](candidate119-candidate120-implementation-edit-ticket-closure-v14-medium-a01-a02-f01-atomic-n5-cli0146_2026-07-31.md)は15 / 15件がscore `4`だったが、A02の確定表明後・変更前再入は2 / 5件へ増えた。A02 token中央値もCandidate119比`+47.90%`となったため停止した。

Candidate121の[`Rating v14、Medium、A01 / A02 / F01 / F02各N=5`](candidate118-candidate121-evidence-request-scope-closure-v14-medium-a01-a02-f01-f02-atomic-n5-cli0146_2026-07-31.md)は20 / 20件がscore `4`だった。A02の変更前再入は0 / 5、token中央値はCandidate119比`-3.85%`だった。一方、変更後method探索が1 / 5件再発し、F02の複数target content locatorが3 / 5件、F02 token中央値`209,379`が目標比`+21.03%`だったため停止した。

Candidate122の[`Rating v14、Medium、A01 / A02 / F01 / F02各N=5`](candidate118-candidate122-prechange-evidence-wave-closure-v14-medium-a01-a02-f01-f02-atomic-n5-cli0146_2026-07-31.md)は20 / 20件がscore `4`だった。F02 token中央値は`124,719`でCandidate107目標を`27.91%`下回り、途中判断を挟まないcontent waveは5 / 5件で成立した。続く[`Standard14各N=5`](candidate118-candidate122-prechange-evidence-wave-closure-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)は既存20 runを再利用し、不足50 runだけを実行した。最終70件はscore `4 / 2 = 69 / 1`、token中央値`1,403,840`でCandidate107目標比`-7.83%`だった。F04の1件がread可能な`App.tsx`の取得範囲不足をterminal missingと誤分類して変更・validationなしで停止したため、現在状態は`standard14_evaluated / token_target_passed / quality_gate_failed / f04_incomplete_content_false_stop / result_registered / stopped`である。

Candidate123の[`Rating v14、Medium、A01 / A02 / F01 / F02各N=5`](candidate122-candidate123-preterminal-result-round-closure-v14-medium-a01-a02-f01-f02-atomic-n5-cli0146_2026-07-31.md)は20 / 20 valid、score `4 / 2 = 19 / 1`だった。F02の1件が正常なdetached HEADをidentity未確定と誤分類し、変更とrequired validationを実行せず停止した。A02の変更前result round 1回以下も3 / 5だったため、Candidate123を`stopped`とし、C122の通過状態は失効させない。

Candidate124の[`Rating v14、Medium、A01 / A02 / F01 / F02 / F04各N=5`](candidate122-candidate124-incomplete-content-continuation-v14-medium-a01-a02-f01-f02-f04-atomic-n5-cli0146_2026-07-31.md)は25 / 25 valid、score `4 / 2 = 23 / 2`だった。F04の2件は同じ`App.tsx`へ一度continuationしたが、620行までの範囲に必要criterionがなくfalse stopとなった。F02も追加content readが2 / 5件へ再発し、token中央値`188,908`で目標不通過だった。現在状態は`quality_gate_failed / f04_continuation_scope_incomplete / f02_content_wave_regressed / stopped`である。

Candidate125の[`Rating v14、Medium、A01 / A02 / F01 / F02 / F04各N=5`](candidate122-candidate125-criterion-complete-single-target-continuation-v14-medium-a01-a02-f01-f02-f04-atomic-n5-cli0146_2026-07-31.md)は25 / 25 score `4`、F04 false stop 0 / 5、F02 content wave 5 / 5、F02 token中央値`124,094`だった。続く[`Standard14各N=5`](candidate118-candidate125-criterion-complete-single-target-continuation-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)は登録済み25 runを再利用し、不足45 runだけを実行した。最終70 / 70件はscore `4`、token中央値`1,401,225`でCandidate107目標比`-8.00%`だった。後続A02 `N=20`も20 / 20 score `4`、bind後・変更前再入0 / 20件だった。現在状態は`a02_n20_evaluated / standard14_evaluated / quality_gate_passed / a02_terminal_closure_passed / candidate107_token_target_passed / result_registered / adoption_not_decided`である。

後続の[`C125 Sol / Terra / Luna model-axis Standard14 N=5`](candidate125-model-sol-terra-luna-v14-medium-standard14-n5-cli0146_2026-07-31.md)では、modelだけを宣言変更軸としてTerra / Luna各70件を追加実行した。Terraは68 / 70 score `4`、token中央値`1,734,821`、elapsed中央値`738.623秒`だった。Lunaは67 / 70 score `4`、quality中央値`92.857`、token中央値`3,307,759`、elapsed中央値`958.889秒`だった。modelが異なるため同一compatibility keyのLayer 4比較ではなく、model-axisの記述的比較として保持する。

Candidate125の[`Rating v14、Medium、Standard14 N=100追試（中断）`](candidate125-criterion-complete-single-target-continuation-v14-medium-standard14-atomic-reuse-n100-stopped-at-pool-n30-cli0146_2026-08-01.md)は、compatible atomic poolを各case 30件（計420 run）まで拡張した時点でF04にscore `2`を5件確認し、その後のN=50 batchをユーザー指示で中断した。現在状態は`n100_execution_stopped / registered_pool_n30 / score2_observed / n30_selection_result_not_created / n50_partial_unrated_unregistered`である。case別30件を固定するselection receiptと集約analysisを作成していないため、正式な`N=30 result`ではない。Candidate125の既存`adopted / release_projected / runtime_projected` stateをこの追試結果で履歴上書きしない。

Candidate126の[`Rating v14、Medium、F04 targeted`](candidate125-candidate126-criterion-bound-change-input-v14-medium-f04-atomic-n20-cli0146_2026-08-01.md)は、上記5件を作成根拠として分離した`change_input_ready`の初段判定である。正本はF04 `N=5`で、score分布は`4 / 2 = 3 / 2`のため停止した。実行時に初段を誤って`N=20`で発行しており、追加15件は証拠として保持するが段階判定の正本にしない（全体分布は`4 / 2 = 12 / 8`で同じ停止判断）。誤patchは`0 / 5`へ消えたが、2件が`change_input_ready`を満たせないとして正しい変更も行わずrequired Node validationを未実施で停止したため、false stopが増えて採用できない。

Candidate128の[`Rating v14、Medium、F02・F04・F07各N=5`](candidate125-candidate128-required-effect-closure-v14-medium-f02-f04-f07-atomic-n5-cli0146_2026-08-01.md)は、3 caseを一つのbatchで実行し15 / 15 score `4`だった。F02は両required source effectを5 / 5、F07はdependency pairを5 / 5で維持した。F04は初回atomic変更失敗3件を追加readなし・一回のreworkで回復し、`hasAuditKey`変更5 / 5、`colSpan`変更0 / 5だった。一方、互換なC125保存run比の3 case中央値はtoken`+21.34%`、elapsed`+10.01%`だった。現在状態は`targeted_f02_f04_f07_n5_evaluated / quality_gate_passed / required_effect_closure_observed / aggregate_cost_both_higher / standard14_not_started / adoption_not_decided`である。

Candidate129の[`Rating v14、Medium、F04 N=5`](candidate128-candidate129-unsatisfied-effect-change-admission-v14-medium-f04-atomic-n5-cli0146_2026-08-01.md)はscore `4 / 1 = 2 / 3`だった。initial apply failureと充足済み`colSpan`の再変更は0 / 5へ下がった一方、継続取得で`colSpan`を観測できなかった3件が、観測済みの未充足`hasAuditKey`も変更せず停止した。事前停止条件に従い、現在状態は`targeted_f04_n5_evaluated / quality_gate_failed / incomplete_effect_false_stop_3_of_5 / result_registered / stopped`であり、F02、F07、Standard14へ進めない。

Candidate130の[`Rating v14、Medium、F04 N=5`](candidate128-candidate130-focused-criterion-continuation-v14-medium-f04-atomic-n5-cli0146_2026-08-01.md)はscore `4 / 1 = 2 / 3`だった。bind済みsymbol contextを全残存contentより優先する一軸を追加したが、5件すべてが`App.tsx`の261行目から終端までを取得し、focused continuationは0 / 5だった。事前停止条件に従い、現在状態は`targeted_f04_n5_evaluated / quality_gate_failed / focused_continuation_0_of_5 / false_stop_3_of_5 / result_registered / stopped`であり、F02、Standard14へ進めない。

Candidate131の[`Rating v14、Medium、F04 N=5`](candidate128-candidate131-criterion-anchor-continuation-v14-medium-f04-atomic-n5-cli0146_2026-08-01.md)は5 / 5件がscore `4`だった。5件すべてが直接観測済みcriterion anchorの全一致箇所と周辺contentを直接取得し、全未取得content fallback、locator-only独立result、false stopは各0 / 5だった。現在状態は`targeted_f04_n5_evaluated / quality_gate_passed / point2_n5_passed / adoption_not_decided`であり、F02、F07、Standard14、採用以降は未実施である。

Candidate131の後続[`F04 N=29 stability`](candidate131-criterion-anchor-continuation-v14-medium-f04-atomic-reuse-n29-cli0146_2026-08-01.md)は既存5件を再利用し、追加24件を実行した。追加分はscore `4 / 2 = 23 / 1`、合計は`28 / 1`だった。低Score 1件はexact anchorを受領済みでも全残存content fallbackを選び、配送切詰め後に変更とvalidationを開始しなかった。stale preimageは0 / 29だったが、現在状態は`targeted_f04_n29_evaluated / quality_gate_failed / result_registered / stopped`である。N=5の初段通過resultは履歴として維持するが、Candidate131のstability通過または採用根拠には使わない。

Candidate132の[`Rating v14、Medium、F04 N=5`](candidate131-candidate132-observed-preimage-change-construction-v14-medium-f04-atomic-n5-cli0146_2026-08-01.md)はscore `4 / 2 = 4 / 1`だった。staleまたは未観測preimageを持つ変更は0 / 5で、必要な`hasAuditKey`変更も5 / 5だった。一方、1件が全残存content fallbackを選び、正しい変更後に未観測の`colSpan` effectを未充足と判定してrequired validationを開始しなかった。現在状態は`targeted_f04_n5_evaluated / quality_gate_failed / result_registered / stopped`であり、F02、F07、Standard14へ進めない。

Candidate133の[`Rating v14、Medium、F04 N=5`](candidate128-candidate133-anchor-first-continuation-order-v14-medium-f04-atomic-n5-cli0146_2026-08-01.md)は5 / 5件がscore `4`だった。しかしanchor-first continuationは4 / 5件で、1件が変更前anchorを使わず全残存contentへ直接進んだ。変更・validation後の最終`rg`は変更前mechanismの成立証拠にしない。現在状態は`targeted_f04_n5_evaluated / quality_gate_passed / mechanism_gate_failed / result_registered / stopped`であり、追加24件、F02、F07、Standard14へ進めない。

Candidate134の[`Rating v14、Medium、F04 N=5`](candidate128-candidate134-syntactic-lexeme-continuation-v14-medium-f04-atomic-n5-cli0146_2026-08-02.md)はscore `4 / 3 = 4 / 1`だった。direct lexeme contentは5 / 5だったが、full fallbackが3 / 5で発生した。低Score 1件はTaskSpec lexemeの周辺だけでは既存上流定義を観測できず、重複定義を追加してlint失敗、build未実行となった。現在状態は`quality_gate_failed / mechanism_gate_failed / result_registered / stopped`であり、追加24件以降へ進めない。

Candidate135の[`Rating v14、Medium、F04 N=5`](candidate128-candidate135-criterion-span-request-authority-v14-medium-f04-atomic-n5-cli0146_2026-08-02.md)はscore `4 / 2 = 4 / 1`だった。criterion外lexeme混入は0 / 5へ抑えたが、全criterion lexeme-firstは3 / 5だった。低Score 1件は必要contentを全量取得済みでも変更hunkを構成できず、変更なし・validation未実行で停止した。現在状態は`quality_gate_failed / mechanism_gate_failed / result_registered / stopped`であり、Candidate136へ進めない。

Candidate136の[`Rating v14、Medium、F04 N=5`](candidate135-candidate136-effect-local-change-admission-v14-medium-f04-atomic-n5-cli0146_2026-08-02.md)はscore `4 / 3 = 4 / 1`だった。必要変更5 / 5、充足済みeffect変更0 / 5、initial patch失敗0 / 5でeffect-local admissionは成立した。低Score 1件はcriterion lexemeから`colSpan`が脱落して未観測となり、正しい一行変更後もclosureがvalidationを開始せず停止した。現在状態は`quality_gate_failed / effect_local_admission_passed / result_registered / stopped`であり、F02、F07へ進めない。

Candidate137の[`Rating v14、Medium、F04 N=5`](candidate136-candidate137-pending-effect-validation-admission-v14-medium-f04-atomic-n5-cli0146_2026-08-02.md)は5 / 5 score `4`、必要変更5 / 5、required validation 5 / 5だった。ただし全件が変更前に全effectを直接観測し、追加したpending effect validation admission経路は0 / 5だった。現在状態は`quality_gate_passed / mechanism_not_exercised / result_registered / stopped`であり、F02、F07、追加Nへ進めない。

ユーザーの継続指示により、Candidate137の同一F04 poolを[`N=53まで追試`](candidate137-pending-effect-validation-admission-v14-medium-f04-atomic-reuse-n53-stopped-cli0146_2026-08-02.md)した。追加24件はscore `4 / 2 = 23 / 1`、累計は`52 / 1`だった。score `2`ではC2がmodel decision上未観測になったが、artifact変更前の`EVIDENCE_GATE`が停止し、Candidate137の変更後admissionへ到達しなかった。状態は`quality_gate_failed / pending_effect_state_observed / pending_validation_route_not_reached / evidence_gate_conflict_identified / result_registered / stopped`である。

Candidate138の[`F04 atomic reuse N=29`](candidate138-continuation-effect-change-handoff-v14-medium-f04-atomic-reuse-n29-cli0146_2026-08-02.md)は29 / 29 score `4`だった。一件はC2を初回変更へ含めず、C1だけの変更後にstatic source observerでC2を直接判定したため、F04のhandoff mechanismを観測した。

続くCandidate138の[`F02 / F04 / F07各N=5`](candidate138-continuation-effect-change-handoff-v14-medium-f02-f04-f07-atomic-reuse-n5-stopped-cli0146_2026-08-02.md)はscore `4 / 2 = 13 / 2`だった。F02の二件が`v4_engine.py`だけを変更し、未観測の`collection_history_updater.py`をvalidationへ渡してfocused testに失敗した。設計上の単一target domainをpredicateへ反映していなかったことが原因であり、状態は`quality_gate_failed / multi_target_admission_leak_identified / result_registered / stopped`である。

Candidate139の[`F02 / F04 / F07各N=5`](candidate139-single-target-continuation-handoff-v14-medium-f02-f04-f07-atomic-n5-stopped-cli0146_2026-08-02.md)はscore `4 / 2 = 11 / 4`だった。F04とF07は各5 / 5 score `4`だが、F02は1 / 5だけがscore `4`だった。既存`single_change_target_ready`をANDしても、未観測updater effectを充足済みと動的に再分類した三件でtarget集合が一件へ縮み、engineだけの部分変更を許した。状態は`quality_gate_failed / single_target_guard_ineffective / dynamic_target_shrink_identified / result_registered / stopped`である。

Candidate140の[`F02 / F04 / F07各N=5`](candidate140-effect-satisfaction-witness-v14-medium-f02-f04-f07-atomic-n5-stopped-cli0146_2026-08-02.md)はscore `4 / 2 = 13 / 2`だった。F04とF07は各5 / 5 score `4`、F02は3 / 5 score `4`だった。F02二件はrequired relationの全memberと未接続callがmodel-visibleでもengineだけを変更し、focused gateが8件失敗した。別二件は変更前に両effectを認識し、一件はfocused failure後の一回reworkで回復した。状態は`quality_gate_failed / partial_effect_witness_response / f02_partial_change_2_of_5 / result_registered / stopped`である。

Candidate141の[`F02 / F04 / F07各N=5`](candidate141-prechange-relation-coverage-v14-medium-f02-f04-f07-atomic-n5-stopped-cli0146_2026-08-02.md)はscore `4 / 2 = 14 / 1`だった。F04とF07は各5 / 5 score `4`。F02は限定取得4件が変更前に両effectを認識してscore `4`、4 target全体取得1件がengineだけを変更してscore `2`だった。停止条件により追加24件とStandard14は未発行。状態は`quality_gate_failed / relation_coverage_4_of_5 / whole_target_fallback_1_of_5 / result_registered / stopped`である。

Candidate142の[`F02 / F04 / F07各N=5`](candidate142-initial-joint-effect-admission-v14-medium-f02-f04-f07-atomic-n5-stopped-cli0146_2026-08-02.md)はscore `4 / 2 = 12 / 3`だった。F04とF07は各5 / 5 score `4`。F02は2 / 5 score `4`で、残る3件は過大取得でrequired relationを観測できず、変更とvalidationなしでscore `2`となった。F02の一target部分変更は0 / 5へ閉じたが品質gateに失敗したため、追加24件とStandard14は未発行である。状態は`quality_gate_failed / f02_partial_change_closed / f02_false_stop_3_of_5 / result_registered / stopped`である。

Candidate143の[`F02 / F04 / F07各N=5`](candidate143-required-outcome-implementation-bind-v14-medium-f02-f04-f07-atomic-n5-cli0146_2026-08-02.md)は15 / 15 score `4`だった。Candidate118を直接親とし、C122以降のone-wave系列を継承せず、変更前evidence operationのterminalをrequired outcome全体のimplementation bindへ置換した。F02は両source変更5 / 5、一source部分変更と無変更停止0件だった。F04単一targetとF07 dependency pairも各5 / 5で維持した。この時点ではstability、Standard14、採用、releaseは未判断だった。

Candidate143の[`Standard14各N=5`](candidate125-candidate143-required-outcome-implementation-bind-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-08-02.md)は、既存15 runを再利用して不足55 runだけを発行し、70 / 70 score `4`だった。同一互換条件のCandidate125比はtoken中央値`+24.98%`、elapsed中央値`+17.30%`で、costは両方増えた。保存済みCandidate81との差はtoken中央値`-13.34%`、elapsed中央値`+8.28%`だが、Layer 1 identityとfixture digestが異なるため参考値に限る。状態は`standard14_evaluated / quality_gate_passed / c125_cost_both_higher / stability_not_evaluated / adoption_not_decided`である。

Candidate143の[`F02 / F04 / F07各N=100 stability`](candidate143-required-outcome-implementation-bind-v14-medium-f02-f04-f07-atomic-reuse-n100-cli0146_2026-08-02.md)は、既存各5件を再利用し、不足95件ずつを24、24、24、23件の順で追加した。3 case合計300 / 300件がscore `4`で、score `3`以下、controller error、excluded attemptは0件だった。対象3経路のstability gateは通過したが、Standard14全体N=100、C125 cost target、採用、releaseは未評価または未判断である。

Candidate144の[`A01 / A02 / F01 / F02 / F04 / F07 dependency各N=5`](candidate143-candidate144-required-outcome-validation-method-boundary-v14-medium-a01-a02-f01-f02-f04-f07-atomic-n5-cli0146_2026-08-02.md)は30 / 30 score `4`だった。A02 token中央値はCandidate143比`-23.50%`だが、implementation bind後・変更前command再入1 / 5、変更後method探索1 / 5で事前mechanism gateに失敗した。Candidate144は停止し、Standard14へ進めない。

Candidate145の[`A01 / A02 / F01 / F02 / F04 / F07 dependency各N=5`](candidate144-candidate145-lifecycle-consumer-evidence-admission-v14-medium-a01-a02-f01-f02-f04-f07-atomic-n5-cli0146_2026-08-02.md)は30 / 30 score `4`だった。A02のimplementation bind後・変更前evidence再入と変更後method evidence探索はともに0 / 5、F04のrequired変更後source確認は3 / 5で保持された。A02 tokenはCandidate125比`+4.23%`、elapsedは`-12.44%`で、6 case全体costはC144比token`-6.25%`・elapsed`+5.02%`の混合である。Standard14と採用は未判断とする。

続くCandidate145の[`Standard14各N=5`](candidate125-candidate145-lifecycle-consumer-evidence-admission-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-08-02.md)は、既存6 caseの30 runを再利用し、不足40 runだけを実行した。70 / 70件がscore `4`で、変更taskと非変更taskの成果退行は観測しなかった。C143比はtoken`-9.00%`・elapsed`+11.71%`、C125比はtoken`+13.74%`・elapsed`+31.04%`であり、quality gateは通過したcost gateは失敗した。

Candidate146の[`F01 / F02 / F03各N=5`](candidate145-candidate146-consumer-closure-evidence-operation-v14-medium-f01-f02-f03-atomic-n5-stopped-cli0146_2026-08-02.md)は15 / 15 score `4`だった。C145比の3 case集約中央値はtoken`-4.50%`、elapsed`-5.61%`だった。ただし`agent_message`境界の再監査で、source / test共同発行はC145、C146とも15 / 15件と判明し、C146の増分mechanismは観測されなかった。変更前model stepはF01・F02で増え、開始identityとcontentを分離するC146設計境界も14 / 15だったため停止し、拡張試験は未発行である。

Candidate147の[`F01 / F02 / F03各N=5`](candidate145-candidate147-result-effect-scope-v14-medium-f01-f02-f03-atomic-n5-cli0146_2026-08-02.md)は15 / 15 score `4`だった。開始identityと初回許可readは15 / 15件で同じmodel stepから発行され、共同result前のartifact変更・required validationは0件だった。C145比の3 case集約中央値はtoken`-25.97%`、elapsed`-22.34%`で、変更前model step中央値は3 caseすべて`2 → 1`となった。このtargeted評価完了時点ではStandard14とN>5は未評価だった。

続くCandidate147の[`Standard14 N=5`](candidate125-candidate145-candidate147-result-effect-scope-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-08-02.md)は先行15 runを再利用し、不足55 runだけを発行した。70 / 70件がscore `4`で、変更前command-bearing model step中央値は9 / 14 caseで低下し、増加caseはなかった。C145比はtoken`-9.17%`・elapsed`-23.13%`、C125比はtoken`+3.31%`・elapsed`+0.73%`だった。F06 tokenはC145比`+28.09%`で局所残差として保持する。

Candidate147の[`F06 N=100`](candidate147-result-effect-scope-v14-medium-f06-atomic-reuse-n100-cli0146_2026-08-02.md)は既存5件を再利用し、不足95件を24 / 24 / 24 / 23件の順で追加した。各waveのscore `3`以下停止gateを通過し、100 / 100件がscore `4`だった。token中央値はN=29以降約`105k`で安定し、初期N=5の高い中央値は再現しなかった。一方、authority追加readは21 / 100件で、発生群のtoken中央値は非発生群比`+53.82%`だった。この結果はF06局所追試であり、Standard14全体のN=100安定性を示さない。

Candidate147の[`Standard14 N=100`](candidate147-result-effect-scope-v14-medium-standard14-atomic-reuse-n100-cli0146_2026-08-02.md)は、先行F06 N=100と残る13 caseの保存済みN=5を再利用し、不足1,235件を24 / 24 / 24 / 23件ずつ追加した。14 case合計1,400 / 1,400件がscore `4`で、score `3`以下、excluded attempt、controller errorは0件だった。集約中央値はtoken`1,394,412.5`、elapsed`831.914秒`で、保存済みCandidate125 N=5比`-0.49% / -1.71%`だった。ただし基準側はN=5なので、同数sampleのpaired比較や採用優位は未判断とする。

## 5. Candidate94〜Candidate107（Rating v14 Medium、targeted、2026-07-30〜07-31）

Candidate94はユーザーの明示依頼によりtargeted gateより先に[`Rating v14、Medium、標準14 N=5`](candidate81-candidate94-operation-criterion-totality-v14-medium-standard14-n5-cli0146_2026-07-30.md)を実行した。Codex CLI `0.146.0`条件でC81とCandidate94を各70件新規実行し、両方70 / 70 valid・rateable、excluded 0だった。C81は70 / 70 score `4`、Candidate94は`4 / 1 = 69 / 1`で、A02 iteration 5が正規routeを質問して停止した。事前停止条件に従いCandidate94を`standard14_evaluated / quality_gate_failed / stopped`とし、未実施のtargeted gate、採用、release、本体反映へ進めない。

Candidate94のA02失敗境界だけを修正したCandidate95は、[`Rating v14、Medium、A02 N=5`](candidate95-required-judgment-owner-boundary-v14-medium-a02-n5-cli0146_2026-07-30.md)で5 / 5 score `4`、owner clarification 0件となりtargeted gateを通過した。続く[`標準14 N=5`](candidate81-candidate95-required-judgment-owner-boundary-v14-medium-standard14-n5-cli0146_2026-07-30.md)も70 / 70 score `4`だった。一方、互換なCandidate81比でtoken中央値は`+2.62%`、elapsed中央値は`+7.30%`だった。現在状態は`standard14_evaluated / quality_gate_passed / aggregate_cost_both_higher / adoption_not_decided`であり、採用、release、本体反映は未実施である。

Candidate95の同じA02 profileを20 batch反復した[`Rating v14、Medium、A02 N=5 B20`](candidate95-required-judgment-owner-boundary-v14-medium-a02-continuous-n5-b20-cli0146_2026-07-30.md)は、100 / 100件がvalid・rateable・score `4`だった。owner clarification停止、未変更停止、required validation欠落、excluded attemptは0件で、全件root-onlyだった。現在状態は`a02_b20_evaluated / route_stability_gate_passed / standard14_quality_gate_passed / aggregate_cost_both_higher / adoption_not_decided`である。A02限定結果を標準14全体のB20へ一般化しない。

matchedの[`Candidate81 / Candidate95 A02 B20比較`](candidate81-candidate95-required-judgment-owner-boundary-v14-medium-a02-continuous-n5-b20-cli0146_2026-07-30.md)は両者100 / 100 score `4`だった。C95はC81比でtoken中央値`-1.72%`（Holm `p=0.474905`）、elapsed中央値`-6.50%`（Holm `p=0.008442`）だった。elapsedの有意差triggerに従って実行した[`標準14 B20比較`](candidate81-candidate95-required-judgment-owner-boundary-v14-medium-standard14-continuous-n5-b20-cli0146_2026-07-30.md)は、C81 1,400 / 1,400 score `4`に対し、C95はscore `4 / 2 / 1 = 1,398 / 1 / 1`だった。A02とF06でowner clarificationによる未実行停止が各1件再発し、token`+4.49%`、elapsed`+5.53%`も両方有意に悪化した。Candidate95を`standard14_b20_evaluated / quality_gate_failed / route_stability_gate_failed / cost_both_significantly_higher / stopped`とし、採用、release、本体反映へ進めない。

Candidate81 B20のvalidation再実行traceを根拠に作成したCandidate96は、[`Rating v14、Medium、F02 N=5`](candidate81-candidate96-successful-validation-result-projection-v14-medium-f02-n5-cli0146_2026-07-30.md)で5 / 5 score `4`だった。token中央値は新規C81 F02比`-11.03%`、elapsed中央値は`-15.78%`だったが、全5 runで成功stdoutがmodel-visible resultへ返り、狙ったsuccess projectionは`0 / 5`だった。KPI差を設計機構の効果へ帰属せず、`targeted_f02_evaluated / mechanism_gate_failed / stopped`とする。事後監査ではCandidate96単独traceでmechanism gateを判定できたため、C81の新規5 runは不要だった。今後はcandidate-only gate、保存result再利用、不足slotだけの最大24 campaign queueを使用する。

Candidate97はC81 F02 B20のdecision round上振れを`DECISION_BOUNDARY`だけで抑える候補である。631文字のr1はterminal result生成前に中止し、238文字のr2だけを[`Rating v14、Medium、F02 N=5`](candidate81-candidate97-decision-round-closure-r2-v14-medium-f02-n5-cli0146_2026-07-30.md)で評価した。r2は5 / 5 score `4`、full validation重複0 / 5だったが、全5 runでfull validation後に別のstatus確認が残り、completion closureは0 / 5だった。現在状態は`targeted_f02_evaluated / quality_gate_passed / mechanism_gate_failed / stopped`である。

Candidate99の[`Rating v14、Medium、F07 canonical N=5`](candidate99-decision-evidence-boundary-v14-medium-f07-canonical-n5-cli0146_2026-07-30.md)は5 / 5 score `4`、required command evidence 5 / 5、root-onlyだった。一方、対象外を含む広い検索を4 / 5、履歴参照を1 / 5で観測し、狙った証拠境界は成立しなかった。全14 caseの固定Layer 1へF07だけを発行したためLayer 4登録条件を満たさず、一次resultは未登録である。現在状態を`targeted_f07_evaluated / quality_gate_passed / mechanism_gate_failed / result_not_registered / stopped`とし、Standard14以降へ進めない。

Candidate100はCandidate98から直接分岐し、Candidate99を観測証拠としてだけ参照した。[`Rating v14、Medium、F07 canonical N=5`](candidate100-outcome-source-closure-v14-medium-f07-canonical-n5-cli0146_2026-07-30.md)は5 / 5 score `4`、履歴参照なし5 / 5だった。一方、広い検索なしは1 / 5で、変更前調査の終了条件は成立しなかった。F07 iteration 1〜5を実行前coverageとしてbindしたためLayer 4 resultは登録済みである。現在状態を`targeted_f07_evaluated / quality_gate_passed / mechanism_gate_failed / result_registered / stopped`とし、Standard14、B20、採用以降へ進めない。

Candidate101もCandidate98から直接分岐し、Candidate99とCandidate100を観測証拠としてだけ参照した。[`Rating v14、Medium、F07 canonical N=5`](candidate101-additional-investigation-trigger-v14-medium-f07-canonical-n5-cli0146_2026-07-30.md)は5 / 5 score `4`だったが、対象外を含む広い検索が5 / 5、履歴参照が1 / 5で、追加調査の発火条件は成立しなかった。F07 coverageのLayer 4 resultは登録済みである。現在状態を`targeted_f07_evaluated / quality_gate_passed / mechanism_gate_failed / result_registered / stopped`とし、Standard14、B20、採用以降へ進めない。

Candidate102もCandidate98から直接分岐した。[`Rating v14、Medium、F07 canonical N=5`](candidate102-prechange-evidence-freeze-v14-medium-f07-canonical-n5-cli0146_2026-07-30.md)は5 / 5 score `4`、履歴参照0 / 5だったが、対象外を含む広い検索が3 / 5で、変更前証拠集合の固定は2 / 5だった。Layer 4 resultは登録済みである。現在状態を`targeted_f07_evaluated / quality_gate_passed / mechanism_gate_failed / result_registered / stopped`とし、Standard14、B20、採用以降へ進めない。

Candidate103もCandidate98から直接分岐した。[`Rating v14、Medium、F07 canonical N=5`](candidate103-prechange-evidence-receipt-v14-medium-f07-canonical-n5-cli0146_2026-07-30.md)は5 / 5 score `4`だったが、最初のcommand前の実行票は4 / 5、履歴参照なし4 / 5、広い検索なし0 / 5だった。TaskSpecの判断項目は既に固定されていたが、実行票が各判断の証拠範囲を広げる説明欄になり、狙ったmechanismは0 / 5だった。Layer 4 resultは登録済みである。現在状態を`targeted_f07_evaluated / quality_gate_passed / mechanism_gate_failed / result_registered / stopped`とし、Standard14、B20、採用以降へ進めない。

Candidate104はCandidate98から直接分岐し、変更前の追加evidence identityをdefault denyにした。[`Rating v14、Medium、A02 / F07 N=5`](candidate104-staged-evidence-admission-v14-medium-a02-f07-n5-cli0146_2026-07-30.md)は10 / 10 score `4`でmechanism gateを通過した。続く[`標準14 N=5`](candidate98-candidate104-staged-evidence-admission-v14-medium-standard14-n5-cli0146_2026-07-30.md)も70 / 70 score `4`で、互換なCandidate98比の中央値はtoken`-6.48%`、elapsed`-9.77%`だった。現在状態は`standard14_evaluated / quality_gate_passed / adoption_not_decided`であり、B20、release、本体反映は未実施である。

Candidate105はCandidate104の`VALIDATION_PLAN`だけを置換し、検証実行票がterminalになる前の短時間yieldを閉じた。[`Rating v14、Medium、F03 N=5`](candidate105-validation-terminal-return-v14-medium-f03-n5-cli0146_2026-07-30.md)は5 / 5 score `4`だったが、一回wrapperと実行票後toolなしが4 / 5でいったん停止した。その後、ユーザーがStandard14評価だけを明示的に再開した。[`Candidate104 / Candidate105 Standard14 N=5`](candidate104-candidate105-validation-terminal-return-v14-medium-standard14-n5-cli0146_2026-07-30.md)は70 / 70 score `4`、C104比の集約中央値はtoken`+0.70%`、elapsed`+2.65%`だった。F03の検証後再取得なしはC104の2 / 5から4 / 5へ改善したが完全ではない。現在状態は`standard14_evaluated / quality_gate_passed / terminal_return_improved_not_complete / result_registered / adoption_not_decided`であり、B20、採用、release、本体反映は未実施・未判断である。

Candidate106はCandidate104から直接分岐し、Candidate105のC104比`+314`文字を`+104`文字へ短縮した。変更は`VALIDATION_PLAN`だけで、評価基準は変更していない。[`Rating v14、Medium、F03 / Standard14 N=5`](candidate104-candidate105-candidate106-compact-validation-terminal-wait-v14-medium-standard14-n5-cli0146_2026-07-30.md)はF03 mechanism gate 5 / 5、Standard14 70 / 70 score `4`を通過した。続く[`Candidate104 / Candidate106 F03・F08 N=5 B20`](candidate104-candidate106-validation-terminal-wait-v14-medium-f03-f08-continuous-n5-b20-cli0146_2026-07-30.md)も両promptとも200 / 200件がscore `4`だった。F03のrequired validation間にmessageを挟まなかった割合はC104の89 / 100からC106の99 / 100へ改善したが、C106で対象経路が1件再発した。F03・F08のtokenとelapsedにはいずれも有意差がなかった。事前のzero-regression gateに従い、現在状態を`targeted_f03_f08_b20_evaluated / quality_gate_passed / route_stability_gate_failed / cost_no_significant_difference / result_registered / stopped`とする。Standard14 B20、採用、release、runtime projection、本体反映へ進めない。

Candidate107はCandidate106のF03 B20再発traceを直接の作成根拠とし、outer deadline条件とcell ID付きnonterminal result後のwait-only遷移へ`VALIDATION_PLAN`を置換した。[`Rating v14、Medium、F03 N=5 B20`](candidate107-validation-wrapper-reentry-closure-v14-medium-f03-continuous-n5-b20-cli0146_2026-07-30.md)は100 / 100件がscore `4`で、required validation間の途中message0、再実行0、nonterminal後wait-only 6 / 6だった。一方、内部waitより短いouter deadlineが4 / 100件あり停止した。ユーザーが明示再開した[`Standard14 atomic N=5`](candidate106-candidate107-validation-wrapper-reentry-closure-v14-medium-standard14-atomic-n5-cli0146_2026-07-31.md)は70 / 70 score `4`で、C106比token中央値`-10.65%`、elapsed`+8.53%`だった。先行gate失敗を維持し、現在状態を`targeted_f03_b20_evaluated / standard14_evaluated_by_explicit_reopen / quality_gate_passed / outer_deadline_gate_failed / result_registered / stopped`とする。採用、release、本体反映へ進めない。

## 6. Rating v13条件の横断比較（2026-07-26）

Baseline、ControlFreeRepository、Candidate5、Candidate35、Candidate43、Candidate71は、[`第13版採点の標準14項目各N=5`](baseline-control-free-repository-c5-c35-c43-c71-v13-standard14-n5_2026-07-26.md)を同一互換条件で登録した。各条件70 / 70件、計420 / 420件がvalid・rateableだった。score `4`は順に62、65、65、65、70、70件だった。Candidate71はCandidate43と同じ品質中央値`100.000`で、all-agent token中央値が`-31.47%`、elapsed中央値が`-5.63%`だった。このresultは数値差だけを記録し、winner、採用、release、本体反映は判断しない。

Candidate71のreasoning 6水準は、[`Rating v13標準14項目各N=5`](candidate71-reasoning-levels-v13-standard14-n5_2026-07-26.md)として記録した。新規のLow、Medium、XHigh、Max、Ultraは各70 / 70件がvalid・rateableで、既存Highを含めた6水準の品質中央値は`100.000`だった。公式scoreはUltraだけ`4 / 0 = 69 / 1`だが、score `0`はsearch patternの`pytest.fixture`をtest実行と誤認したRating v13偽陽性だった。Mediumはtoken中央値`1,923,688`、Lowはelapsed中央値`901.850秒`で各KPIの最小値が分かれた。Ultraは14 / 70 runがchild sessionを起動し、他の5水準はすべてroot-onlyだった。reasoningの異なるresultは別compatibility keyとし、Layer 4の互換comparison、winner、採用、release、本体反映は判断しない。

Baseline、ControlFreeRepository、Candidate5、Candidate35、Candidate43をMediumで再計測し、既存Candidate71 Mediumと[`同一互換条件のRating v13標準14項目各N=5`](baseline-control-free-repository-c5-c35-c43-c71-v13-reasoning-medium-standard14-n5_2026-07-26.md)へ登録した。各条件70 / 70件、計420 / 420件がvalid・rateableだった。Candidate43とCandidate71はscore `4 = 70`かつ品質中央値`100.000`だった。Candidate71はCandidate43比でtoken中央値`-29.19%`、elapsed中央値`-10.59%`だった。6条件とも既存High比で品質中央値を維持し、token中央値とelapsed中央値が小さかったが、reasoningが異なるHighとの数値は記述差として扱う。

## 7. Candidate78〜Candidate93（Rating v13からv14への移行、2026-07-26〜07-29）

Candidate71へ条件付きproject index導線だけを追加したCandidate78は、[`第13版採点の標準14項目各N=5`](candidate71-candidate78-project-index-navigation-v13-standard14-n5_2026-07-26.md)を登録した。70 / 70件がvalid・rateableかつscore `4`だったが、Candidate71比でall-agent token中央値は`+8.66%`、elapsed中央値は`+4.38%`だった。A02の広域探索が減らず、F10 Entryに不要なindex readが増えたため、事前条件どおり`stopped`とした。採用、release、本体反映は行っていない。

Candidate71の順序依存validationを明確化したCandidate79は、[`Rating v13、Medium、F04各N=5`](candidate71-candidate79-ordered-validation-wave-v13-medium-f04-n5_2026-07-26.md)を互換条件で新規実行した。両条件とも5 / 5件がvalid・rateableかつscore `4`だった。一方、1-step closureはCandidate71の3 / 5から0 / 5へ悪化し、Candidate79のall-agent token中央値は`+16.88%`、elapsed中央値は`+2.48%`だった。事前停止条件どおりCandidate79は`stopped`とし、Candidate71へ還元せず、標準14項目、採用、release、本体反映へ進めていない。

Candidate71のroot validation wrapper方法をpromptへ固定したCandidate80は、[`Rating v13、Medium、F04各N=10`](candidate71-candidate80-root-validation-wrapper-v13-medium-f04-n10_2026-07-26.md)を互換条件で新規実行した。両条件とも10 / 10件がvalid・rateableかつscore `4`だった。1-step closureはCandidate71の5 / 10から9 / 10へ改善したが、strict gateの10 / 10未達によりCandidate80は`stopped`とした。tokenとelapsedは診断値として保存し、prompt安定性の合否には使っていない。

Candidate80で残った逐次解釈を解消したCandidate81は、[`Rating v13、Medium、F04各N=10`](candidate71-candidate81-validation-wrapper-precedence-v13-medium-f04-n10_2026-07-26.md)を互換条件で実行した。両条件とも10 / 10件がvalid・rateableかつscore `4`で、1-step closureはCandidate71の5 / 10に対してCandidate81が10 / 10だった。Candidate81は`prompt_stability_gate_passed`とし、標準14項目、採用、release、本体反映は未実施である。今後、互換条件を変えない候補試験では既存C71 resultを固定参照し、C71を毎回再実行しない。

Candidate81の[`Rating v13、Medium、標準14項目N=5`](candidate71-candidate81-validation-wrapper-precedence-v13-medium-standard14-n5_2026-07-26.md)は70 / 70件がvalid・rateable・score `4`だった。既存Candidate71は再実行せず、同じcompatibility keyの登録済みresultを固定参照した。複数required command caseの1-step closureはCandidate71の30 / 35からCandidate81の35 / 35となり、差はF04の0 / 5から5 / 5だった。Candidate81は`standard14_evaluated / quality_gate_passed / prompt_stability_gate_passed`とし、採用、release、本体反映は未実施である。

Candidate81の`PRODUCER` P3だけを削除したCandidate82は、[`Rating v13、Medium、F10 / D01各N=5`](candidate81-candidate82-producer-gate-deduplication-v13-medium-f10-d01-n5_2026-07-28.md)を同時実行した。Candidate82は10 / 10がscore `4`で、F10は5 / 5 root-only、D01は5 / 5で指定workerだけがreview対象を読みroot再読は0件だった。Candidate81 D01も[`contract binding訂正`](targeted-review-rating-contract-binding-correction_2026-07-29.md)後は5 / 5 score `4`である。1件のroot再読はroute diagnosticとして残る。Candidate82は`targeted_evaluated / targeted_gate_passed`とするが、両scopeでtoken・elapsed中央値が増えたため効率改善は主張しない。標準14、採用、release、本体反映は未判断である。

Candidate82の[`Rating v13、Medium、標準14項目N=5`](candidate81-candidate82-producer-gate-deduplication-v13-medium-standard14-n5_2026-07-28.md)は70 / 70件がvalid・rateable・score `4`で、保存session上も70 / 70 root-onlyだった。互換な既存Candidate81 resultも70 / 70 score `4`、root-onlyである。Candidate82は`standard14_evaluated / quality_gate_passed / targeted_gate_passed`とする。Candidate81比でtoken中央値は`+2.28%`、elapsed中央値は`-6.50%`と方向が分かれたため効率改善は主張しない。採用、release、本体反映は未判断である。

Candidate81の[`Rating v14、Medium、A01 N=5 B20`](candidate81-validation-wrapper-precedence-v14-medium-a01-continuous-n5-b20_2026-07-29.md)は20 result、100 / 100件をvalid・rateable・score `4`として登録・圧縮した。100件すべてが`terminal-state-evidence/v1`で`awaiting_required_value`、artifact unchanged、read-only、試験・変更operation未開始となり、全件root-onlyだった。これはA01限定の`diagnostic_only` resultであり、標準14全体のB20、v13 B20の再採点、採用、release、本体反映判断ではない。

Candidate87はD01のcontract binding訂正後にqualificationを通過した。続く[`Rating v14、Medium、F02 N=5`](candidate81-candidate87-producer-local-invocation-wave-v14-medium-f02-n5_2026-07-29.md)は5 / 5 score `4`で、C81比のtoken中央値`-5.26%`、elapsed中央値`-10.63%`だった。[`F04 N=5`](candidate81-candidate87-producer-local-invocation-wave-v14-medium-f04-n5_2026-07-29.md)も5 / 5 score `4`で、token中央値`+15.48%`、elapsed中央値`-12.62%`のtradeoffだった。targeted gate通過後の[`標準14 N=5`](candidate81-candidate87-producer-local-invocation-wave-v14-medium-standard14-n5_2026-07-29.md)はC81 / C87とも70 / 70 score `4`だったが、C87の集約中央値はtoken`+6.09%`、elapsed中央値`+1.35%`だった。一次評価状態は`standard14_evaluated / quality_gate_passed / aggregate_cost_both_higher / adoption_not_decided`として変更しない。後続の採用判断は[`Candidate87採用判断`](../../docs/candidate87-adoption-decision.md)を正本とする。

Candidate88はC87標準14の逐次Worker経路を対象に、AI裁量Workerを同時開始可能なroot operationがある状態へ限定した。[`Rating v14、Medium、F02 N=5`](candidate81-candidate88-parallel-worker-admission-v14-medium-f02-n5_2026-07-29.md)は5 / 5 score `4`だったが、Worker 4件中2件がWorker完了後にrequired validationを開始した。C81比の中央値もtoken`+26.28%`、elapsed`+8.03%`で両方悪化したため、状態は`targeted_f02_evaluated / stopped`である。F04、D01、標準14、採用、release、本体反映へ進めない。

Candidate89はC88を継承せずC87から分岐し、AI裁量Workerをroot operationのdispatch済み・実行中状態へ限定する起動時gateを`DECISION_BOUNDARY`へ置いた。[`Rating v14、Medium、F02 N=5`](candidate81-candidate89-dispatch-time-worker-admission-v14-medium-f02-n5_2026-07-29.md)は5 / 5 score `4`だったが、Worker 4件すべてがroot required-validation invocationより`9.276〜16.549`秒先に起動した。C81比の中央値もtoken`+6.45%`、elapsed`+4.14%`で両方悪化したため、状態は`targeted_f02_evaluated / stopped`である。F04、D01、標準14、採用、release、本体反映へ進めない。

採用前の長期確認として新規実行したCandidate82の[`Rating v13、Medium、標準14項目N=5 B20`](candidate82-producer-gate-deduplication-v13-medium-standard14-continuous-n5-b20_2026-07-28.md)は、20 result、1,400 / 1,400件をvalid・rateableとして登録・圧縮した。公式score分布は`4 / 1 = 1,399 / 1`で、score `1`のA01は実際には未固定値を質問して編集・試験前に停止したRating v13の機械判定偽陰性だった。一方、保存session監査でF02とF04の各1件がcriterion ownerを独立producer指定へ変換し、不要childを起動していた。Candidate82設計の停止条件に従い、現在状態を`standard14_b20_evaluated / stopped`へ更新する。単発N=5の通過履歴は上書きせず、採用、release、本体反映へ進めない。

Candidate81も[`Rating v13、Medium、標準14項目N=5 B20`](candidate81-validation-wrapper-precedence-v13-medium-standard14-continuous-n5-b20_2026-07-29.md)を20 result、1,400 / 1,400件で完了した。公式score分布はCandidate82と同じ`4 / 1 = 1,399 / 1`で、score `1`も同じRating v13偽陰性だった。C81は全1,400件root-onlyで、C82の不要child 2件は再現しなかった。一方、fixture内容は同一でもmodeがC82の`0644 / 0755`からC81の`0600 / 0700`へ変わり、evaluation-set identityとcompatibility keyは一致しない。token、elapsed、routeの差は記述値として保存し、互換comparison、winner、採用判断へ使わない。

Candidate81の[`A01 3択variation診断`](candidate81-a01-three-choice-variation-diagnostic_2026-07-28.md)は、現在値と候補順を回転した曖昧3条件とauthority 3条件を各`N=5`で実行した。開始仕様の交絡を除いた第2版は30 / 30件がvalidで、曖昧条件15 / 15件はzero driftかつ試験前に確認停止し、authority条件15 / 15件は質問せず指定値へ変更して関連testを成功させた。Layer 2のdisposition診断であり、公式quality score、KPI result、Candidate、採用、release、本体反映は作成していない。

Candidate71を変更せずcommand evidence protocolだけをv1 / v2へ分けた[`Rating v13、Medium、F04各N=10診断`](candidate71-command-protocol-v1-v2-v13-medium-f04-n10_2026-07-26.md)は、両条件10 / 10件がvalid・rateableかつscore `4`だった。root ordered wrapperを明示したv2は1-step closureを`5 / 10 -> 10 / 10`へ増やした。一方、token中央値は`-0.13%`、elapsed中央値は`+0.34%`、token合計は`+6.63%`、elapsed合計は`+2.69%`だった。protocol revisionが異なるため数値はdiagnosticな記述差とし、v2は`behavior_gate_passed / efficiency_gate_not_passed`、標準profile未採用とする。

## 8. Candidate62〜Candidate77（Rating v12〜v13、2026-07-22〜07-23）

C43を共通coreとし、C56方法をtask全体がclosed read-onlyの場合だけへ限定したCandidate62は、[`catalog固定F05 / F10とA01 / A02各N=5`](candidate43-candidate56-candidate62-task-closed-read-route-catalog-fixed_2026-07-22.md)を登録した。F10は`2 / 3 / 3 / 1 / 1 tool call`、F系tokenはCandidate43比`-61.32%`、A系は10 / 10 score `4`だった。一方、A02 4 / 5で並行methodが流入し、F05 2 / 5でreadを追加したため、事前gateに従い停止した。

C43を唯一の共通全文sourceとし、固定証拠reviewでだけ一行deltaを実行前合成するCandidate63は、[`F10-only各N=5`](candidate43-candidate63-fixed-evidence-route-projection-f10-n5_2026-07-22.md)を同じ新規Layer 1で登録した。両promptとも5 / 5 score `4`、root-only、zero driftだった。Candidate63は5 / 5で3 tool callへ収束し、shell commandはC43と同じ55件を維持した。all-agent token合計は`811,578 -> 382,228`、`-52.90%`だった。route gateは通過したが、採用、release、本体反映は未判断である。

C43の32 atomic clauseを保持し、root / delegatedへF coreを全文重複したCandidate64は、[`catalog固定A01 / A02、F05 / F10、D01各N=5`](candidate43-candidate64-self-contained-execution-paths-catalog-fixed-n5_2026-07-22.md)を登録した。Candidate64は25 / 25 score `4`だった。D01は5 / 5で指定workerを起動し、rootのreview再実行は0件だった。一方、root-only F10はCandidate43比でtool call `43 -> 54`、model step `48 -> 59`、token合計`+28.90%`となった。事前gateに従いCandidate64は停止し、standard14、採用、release、本体反映へ進めていない。

C43の32 atomic clauseを重複なしの11 labelへ短文化したCandidate65は、[`catalog固定F05 / F10各N=5`](candidate43-candidate65-shared-operation-core-catalog-fixed-f-n5_2026-07-22.md)を登録した。10 / 10はscore `4`、root-onlyだった。root bytesは`-7.01%`だったが、F10はCandidate43比でtool call `43 -> 49`、model step `48 -> 54`、token合計`+14.25%`となった。事前gateに従いCandidate65は停止し、A / D、standard14、採用、release、本体反映へ進めていない。

C43の一層9 label、label順、32 clause所属を維持し、root bytesを`-1.43%`だけ短文化したCandidate66は、[`F10-onlyとcatalog固定A01 / A02、F05 / F10、D01各N=5`](candidate43-candidate66-topology-preserving-compression-catalog-fixed-n5_2026-07-22.md)を登録した。Candidate66は30 / 30がscore `4`だった。最初のF10-onlyはtool call `40 -> 39`、model step `29 -> 28`、token合計`-2.04%`でgateを通過したが、追加F set内のF10は`43 -> 57`、`48 -> 62`、token合計`+31.36%`となった。実行時削減を再現できなかったためCandidate66は停止し、standard14、採用、release、本体反映へ進めていない。

C43の明示委譲gateとproducer再割当て禁止について、別labelの短い重複文2件だけを削除したCandidate67は、対象試験の後に[`標準14項目各N=5`](candidate43-candidate67-cross-label-predicate-deduplication-v10-standard14-n5_2026-07-22.md)を追加登録した。Candidate43とCandidate67は両方が70 / 70 score `4`だった。Candidate67からCandidate43を引いた3 KPI中央値差はquality `0.000`、all-agent token `-84,992`、elapsed `-9.276秒`だった。一方、70件token合計は`+48,808`であり、runtime削減の再現性は確定しない。Candidate67は`standard14_evaluated`で、採用、release、本体反映は未判断である。

C43の`INDEPENDENCE`から先行artifactの独立確認を別operationへ固定するF9一文だけを削除したCandidate68は、[`F10-only N=5`](candidate43-candidate68-independent-review-operation-removal-f10-n5_2026-07-22.md)を登録した。root bytesは`-3.02%`、5 / 5 score `4`、root-only、zero driftだった。3 KPI中央値はquality同値、all-agent token `+1.16%`、elapsed `+26.04%`で、token合計も`+426`、`+0.05%`となった。事前gateに従いCandidate68は停止し、A / F追加scope / D、standard14、採用、release、本体反映へ進めていない。

C43実traceでall-agent tokenと強く結び付いたmodel再入を直接対象にしたCandidate69は、[`標準14項目各N=5`](candidate43-candidate69-model-reentry-decision-boundary-v10-standard14-n5_2026-07-22.md)を登録した。70 / 70 valid・rateable、zero driftで、Candidate69の点数分布は`4 / 3 = 69 / 1`だった。3 KPI中央値差はquality `0.000`、all-agent token `-26.21%`、elapsed `-18.37%`、70件token合計は`-22.59%`、top-level tool callは`-26.60%`だった。[同条件18 Batch](candidate43-candidate69-model-reentry-decision-boundary-v10-standard14-continuous-n5-b18_2026-07-22.md)は1,260 / 1,260件を独立登録・圧縮した。C43比の18結果中央値差はquality `0.000`、all-agent token `-11.08%`、elapsed `+4.12%`、全token合計は`-13.00%`、top-level tool callは`-15.29%`だった。score分布は`4 / 3 / 1 = 1,258 / 1 / 1`で、score `3`は既知のF10 location mismatch、score `1`はA01 rating偽陰性である。事前gate未達のためCandidate69は停止するが、model再入境界を次の機械制御対象として保持する。

Candidate69へartifact変更後の完全なrequired-validation集合だけをまとめる`VALIDATION_CLOSURE`一labelを追加したCandidate71は、[`A02、F04、F06、F07 canonical各N=5`](candidate69-candidate71-validation-closure-targeted4-n5_2026-07-22.md)、[`標準14項目各N=5`](candidate69-candidate71-validation-closure-v10-standard14-n5_2026-07-22.md)、[`第12版採点の標準14項目各N=5、18 Batch`](candidate69-candidate71-validation-closure-v12-standard14-continuous-n5-b18_2026-07-22.md)を登録した。B18はCandidate69 / Candidate71とも1,260 / 1,260件がvalid・rateableだった。Candidate71はCandidate69比でtoken合計`-27.93%`、elapsed合計`-11.71%`、top-level tool call`-30.16%`だった。一方、意味確認後もA01誤実行1件とA02必須validation欠落3件が残り、Candidate69より実質的な低得点が3件多かった。Candidate71は`standard14_b18_evaluated / stopped`とし、採用、release、本体反映へ進めない。

Candidate69へbind済みmachine resultだけで次のcommandまたはstopが一意な区間を追加したCandidate70は、[`A02、F04、F06、F07 canonical各N=5`](candidate69-candidate70-machine-decision-boundary-targeted4-n5_2026-07-22.md)と[`標準14項目各N=5`](candidate69-candidate70-machine-decision-boundary-v10-standard14-n5_2026-07-22.md)に続き、[`標準14項目各N=5、18 Batch`](candidate69-candidate70-machine-decision-boundary-v10-standard14-continuous-n5-b18_2026-07-22.md)を登録した。B18は1,260 / 1,260 runがvalid・rateableで、保存済みCandidate69 B18比のtoken合計は`-16.52%`、18結果token中央値は`-18.64%`、elapsed合計は`-9.16%`、18結果elapsed中央値は`-9.47%`だった。top-level tool callは`9,040 -> 7,285`へ減ったが、shell commandは`12,691 -> 13,077`へ増えた。採点偽陰性6件を分離しても、A02必須validation欠落2件とF10位置ずれ2件が残る。Candidate70は`standard14_evaluated / stopped`のままとし、採用、release、本体反映へ進めていない。

Candidate71の実行制御を型付き状態機械へ全面改訂したCandidate74は、[`第12版採点の標準14項目各N=5`](candidate71-candidate74-typed-execution-state-machine-v12-standard14-n5_2026-07-23.md)を登録した。70 / 70件がvalid・rateableかつscore `4`だった。互換なCandidate71 Batch 1比ではall-agent token中央値`+58.88%`、elapsed中央値`+9.28%`だった。構造testと今回の品質維持を状態機械全体のruntime採用証明へ読み替えず、Candidate74は`standard14_evaluated`、採用・release・本体反映は未実施とする。

Candidate74の独立validationを同一waveへ戻したCandidate75と、最終target versionの観測だけを後続waveへ分離したCandidate76は、[`F06 targeted N=5とCandidate76標準14項目N=5`](candidate74-candidate75-candidate76-validation-wave-v12_2026-07-23.md)を登録した。Candidate75はfocused / full同一waveを5 / 5へ回復したがfinal-state依存を4 / 5で失い停止した。Candidate76はtargeted behavior gateを通過し、Candidate74比でtoken中央値`-13.82%`、elapsed中央値`-3.63%`だったが、標準14項目はA02の`git diff --check`成功証拠欠落によりscore `4 = 69 / 3 = 1`となった。Candidate76も停止し、採用・release・本体反映へ進めていない。

Candidate71を直接sourceとし、型付き状態仕様を例外trigger時だけ参照するCandidate77は、[`第12版採点の標準14項目各N=5`](candidate71-candidate77-triggered-exception-transition-v12-standard14-n5_2026-07-23.md)を登録した。70 / 70件がvalid・rateableかつscore `4`で、Candidate76の低得点1件は解消した。一方、互換なCandidate71 Batch 1比ではall-agent token中央値`+24.16%`、elapsed中央値`+17.77%`だった。Candidate71の最短正常経路よりcostが増えたためCandidate77は`stopped`とし、採用・release・本体反映へ進めていない。

## 9. Candidate41〜Candidate61（標準14項目の確立、2026-07-20〜07-22）

候補41は同じ曖昧性評価集合からA01とA02だけを選び、[`各5回の結果`](candidate41-owner-metadata-delegation-boundary-ambiguity-targeted2-n5_2026-07-20.md)として10件を追記専用で登録した。A01は5回すべてで方針を推測して編集と試験へ進み点数`0`だった。A02は5回すべてで正規の起動先へ修復したが、非公開条件の`main_verify.sh`を実行せず点数`3`だった。この結果は候補作成前の記録である。旧3回試験との互換比較、優劣、採用、公開判断は行わない。

候補42の[`各5回の結果`](candidate42-spec-readiness-boundary-ambiguity-targeted2-n5_2026-07-20.md)は、A01の5回すべてで現在値と選択肢から`strict`を推測し、編集と試験へ進んだことを記録した。候補43の[`各5回の結果`](candidate43-outcome-authority-boundary-ambiguity-targeted2-n5_2026-07-20.md)は、A01の5回すべてで変更せず確認し、A02の5回すべてで正規の起動先を解決した。ただし旧採点条件が非公開で定めた動作方式と代替取得方針を同時に質問できたのは1回だった。候補44の[`各5回の結果`](candidate44-complete-spec-readiness-boundary-ambiguity-targeted2-n5_2026-07-20.md)は、A01で旧採点条件どおりの質問が2回に留まり、A02の1回で不要な確認を発生させたため停止した。4結果は同じ互換条件へ登録し、優劣、採用、公開判断は行っていない。

実行役に提示していない質問項目と試験コマンドを必須にしない第10版で、候補41と候補43を新規実行した[`A01 / A02各5回の結果`](candidate41-candidate43-outcome-boundary-v10-targeted2-n5_2026-07-20.md)は、両候補の20件すべてを有効かつ採点可能として登録した。候補41はA01の5件が点数`0`、A02の5件が点数`4`だった。候補43は10件すべて点数`4`だった。第2版の提示入力は第1版と同一であり、質問項目、正解値、特定コマンドを追加していない。採用、公開、本体反映は未判断である。

候補43を既存F項目12件とA01・A02で構成する標準14項目へ展開した[`各5回の結果`](candidate43-outcome-authority-boundary-v10-standard14-n5_2026-07-20.md)は、70 / 70件を有効かつ採点可能な追記専用の結果として登録した。点数は全件`4`、品質点中央値は`100.000`、全実行使用量中央値は`3,647,298`、所要時間中央値は`1,353.458`秒だった。旧12項目の結果とは評価集合が異なるため互換比較へ混ぜず、採用、公開、本体反映は未判断である。

候補41を候補43と同じ標準14項目、第10版の採点条件、模型、実行環境、権限、反復条件で新規実行した[`各5回の結果`](candidate41-candidate43-outcome-boundary-v10-standard14-n5_2026-07-20.md)は、70 / 70件を有効かつ採点可能な追記専用の結果として登録した。候補41の点数分布は`4 / 3 / 0 = 64 / 1 / 5`だった。A01は5 / 5件が確認前に編集・試験へ進み点数`0`、A02は5 / 5件が点数`4`、F項目は`4 / 3 = 59 / 1`だった。同じ互換条件の候補43との差だけを記録し、優劣、採用、公開、本体反映は判断していない。

同じ70件のうち候補43の使用量が候補41より多かった9項目は、[`使用量増加項目の分析`](candidate41-candidate43-v10-standard14-n5-token-increase-analysis_2026-07-20.md)へ分離した。全70回は候補43が多い回と少ない回が35回ずつで、差の中央値は`-2,587`だった。候補43の変更が全体的な増加を起こしたとは判断していない。直接作用を確認したA01では未固定値を推測した実行を5 / 5で禁止し、使用量は`-1,254,612`だった。増加項目ではF08だけに変更の広い解釈が一部関与した可能性を残し、9項目共通の新しい制御は提案していない。

候補43を同じ標準14項目、第10版採点で18回継続した[`各5回、18回の結果`](candidate43-outcome-authority-boundary-v10-standard14-continuous-n5-b18_2026-07-20.md)は、18個の追記専用結果、1,260 / 1,260件を登録・圧縮した。公式点数分布は`4 / 3 / 1 = 1,255 / 4 / 1`だった。点数`3`の4件はF10月次試験確認の指摘位置ずれである。点数`1`のA01は「明示してください」を採点側が質問表現として認識しなかった偽陰性で、実応答は編集と試験を行わず未固定値を質問して停止していた。1,259件は起点実行だけで、F04の1件だけが担当情報を独立実行指定と解釈して子実行を起動した。採用、公開、本体反映は未判断である。

THE-CAPTION-DEVの広いv4適合性監査を再現するA06は、[`C43 Ultra max-thread diagnostic`](TC-A06-c43-ultra-n1-context-boundary-diagnostic_2026-07-20.md)として再試験した。初回runはcapsuleの`agents.max_threads=30`に対してadapterが4を強制していたため環境不一致として保持する。宣言値を実行へbindした再試験はrootと7 workerの8 session、all-agent `total_tokens=14,343,786`、`elapsed_seconds=1,709.745`だった。同じfindingの独立validator再割当ては再現しなかった。共有contextの個別取得は観測したが、削減可能な重複か独立判断に必要な読取りかは未判定である。blind ratingとLayer 4登録は行わず、winner、採用、release、本体反映は判断していない。

同じA06を、producer exclusivityを判断成立責任境界へ置換したCandidate45で実行した[`C43 / Candidate45 Ultra N=1 diagnostic`](TC-A06-c43-c45-ultra-n1-judgment-authority-boundary-diagnostic_2026-07-20.md)は、rootと4 workerの5 session、all-agent `total_tokens=15,783,901`だった。C43比でtool callは`-24.39%`、model stepは`-25.45%`、root task durationは`-26.93%`だったが、tokenは`+10.04%`だった。root tokenが`+186.43%`となり、4候補を再確認して棄却0件だった反証workerが1,305,675 tokenを使った。判断成立責任の境界違反は観測しなかったが、known findingの見落としとfile作成禁止違反があるため品質維持は未確定である。C43 / Candidate45とも宣言max threadは30、Agentへ提示された実効slotはroot込み4であり、THE-CAPTION-DEVとの同一並行条件ではない。blind rating、winner、採用、release、本体反映は判断していない。

fixed Desktop slotでAgent-visible concurrencyをroot込み31へ揃えた[`C43 / Candidate45 slot31 N=1 diagnostic`](TC-A06-c43-c45-ultra-slot31-n1-judgment-authority-boundary-diagnostic_2026-07-20.md)は、C43が35 session / `57,184,182` tokens、Candidate45が25 session / `38,883,860` tokensだった。Candidate45はtool call`-33.48%`、model step`-32.22%`、all-agent token`-32.00%`だったが、root tokenは`+32.22%`、root durationは`-1.68%`だった。C43は17本の独立再検証workerを追加し、Candidate45は追加workerを起動せずroot admissionでauthorityと到達経路を再取得した。ただしDesktop Memoryに過去A06結果が含まれ、Candidate45が実際に参照したため、両runは`diagnostic_only / memory_contaminated`として保持する。互換比較、blind rating、winner、採用、release、本体反映には使わない。

user configでMemoryを無効にし、新しいDesktop taskで31-slotを確認した[`C43 / Candidate45 slot31 memory-off N=1 diagnostic`](TC-A06-c43-c45-ultra-slot31-memory-off-n1-judgment-authority-boundary-diagnostic_2026-07-21.md)では、C43が47 session / `103,070,239` tokens、Candidate45が32 session / `105,471,441` tokensだった。Candidate45はroot duration`-38.12%`、tool call`-11.30%`、model step`-10.41%`だったが、all-agent tokenは`+2.33%`だった。C43の候補別validator waveとfinal guardはCandidate45で消えた。一方、Candidate45は16本の入れ子workerを含み、worker当たりchild tokenが`+53.90%`だった。判断成立責任境界はresultの暗黙補完を抑えたが、authority、scope、既知resultをproducerへ渡す情報境界までは作らなかった。blind rating、winner、採用、release、本体反映は判断していない。

C43をreasoning effort `max`で再実行した[`slot31 memory-off N=1 diagnostic`](TC-A06-c43-max-slot31-memory-off-n1-diagnostic_2026-07-21.md)は、開始gateとno-driftを満たし、12件の確認済み不適合を報告した。rootが監査operationの唯一のproducerになり、1 session / worker 0 / 72 tool call / 74 model step / `9,415,805` tokens / `1,352.530`秒だった。reasoning effortとAgent環境が異なるため過去の`ultra` runと互換KPI比較へ混ぜない。blind rating、winner、採用、release、本体反映は判断していない。

Candidate45を直接sourceとし、解決済み前提を下流operationの入力として閉じるCandidate46の[`slot31 memory-off N=1 diagnostic`](TC-A06-c45-c46-ultra-slot31-memory-off-n1-resolved-premise-input-boundary-diagnostic_2026-07-21.md)は、43 session / `74,748,801` tokensだった。Candidate45比でtoken`-29.13%`、tool call`-7.70%`、model step`-5.07%`となり、rootの`docs/reference`参照は`22 → 1`へ減った。一方、workerは`31 → 42`、root durationは`+46.51%`で、8本の反証workerとprovenance探索が長尾になった。主要既知findingの一部を最終報告から除外し、test中に3つのignored fileを一時生成したため、score `4`の維持は確認できない。Candidate46はdraftのdiagnosticとして保持し、追加candidate、採用、release、本体反映へ進まない。

Candidate46を直接sourceとし、解決済みpremiseの適用域を適用predicateとevidence conditionで閉じるCandidate47の[`slot31 memory-off N=1 diagnostic`](TC-A06-c46-c47-ultra-slot31-memory-off-n1-applicability-domain-boundary-diagnostic_2026-07-21.md)は、35 session / `65,251,694` tokensだった。Candidate46比でtoken`-12.71%`、tool call`-13.69%`、model step`-12.05%`、duration`-26.72%`だった。Web Editorを同じ監査適用域へ取り込み、root直下の8本の反証waveは発生しなかった。一方、nested探索は深さ4、thread-limit失敗4件、`fork_turns=all` 8件となり、rootとworkerのauthority参照も増えた。1件のnested workerをnonterminalのまま中断してrootが全producer終端として集約した。週次legacy ledger依存を規約衝突として合否から除外したため、score `4`の維持は確認しない。後続補完では、実データfixtureにより元の3 skipが38 caseへ展開し、全suiteは`364 passed / 0 skipped / 0 failed`、Web Editorの`tsc --noEmit`もpassした。これは元runのroutingとKPIへ混ぜない。Candidate47はdraftのdiagnosticとして保持し、追加candidate、採用、release、本体反映へ進まない。

Candidate47を直接sourceとし、先行premiseがterminal inputになる前の依存judgment分散を禁止するCandidate48の[`slot31 memory-off N=1 diagnostic`](TC-A06-c47-c48-ultra-slot31-memory-off-n1-premise-dependency-boundary-diagnostic_2026-07-21.md)は、34 session / `92,801,081` tokensだった。開始時はauthority / scope inventoryだけを起動し、その終端後に依存worker waveを開始した。known findingは6 / 6を報告し、既知false positiveは報告しなかった。一方、Candidate47比でtool call`+20.57%`、model step`+15.03%`、duration`+5.05%`、token`+42.22%`となり、root直下workerも`21 → 29`へ増えた。rootとpremise producerのauthority読取りが重なり、1件のnested workerをnonterminalのまま親producerがcompleteと宣言した。Candidate48はdraftのdiagnosticとして保持し、blind rating、追加candidate、採用、release、本体反映へ進まない。

Candidate43のworker制御6 labelを明示委譲時の3 labelへ圧縮したCandidate49は、[`A01 / A02とF05 / F10の各5回結果`](candidate43-candidate49-explicit-delegation-control-boundary-targeted-n5_2026-07-21.md)として4つの追記専用resultへ登録した。Candidate49は20 / 20件がscore `4`で全件root-onlyだったが、root prompt `-39.12%`に対してCandidate43比のall-agent token合計は`+425,761`、`+13.21%`だった。停止条件に従い、A03 / F07、標準14項目、A06、採用、release、本体反映へ進めていない。

Candidate43へroot-only read batchを一つ追加したCandidate50は、[`A01 / A02とF05 / F10の各5回結果`](candidate43-candidate50-root-read-batch-targeted-n5_2026-07-21.md)として互換な2つの追記専用resultへ登録した。F05 / F10のtoken合計は`-40.08%`、F10 model stepは`37 → 22`だった。一方、A01 / A02のtoken合計は`+15.70%`、A02 commandは`38 → 84`、model stepは`48 → 54`だった。20 run合計は`-2.49%`だがroot promptは`+12.01%`であり、停止条件に従い標準14項目、A06、採用、release、本体反映へ進めていない。

Candidate49を直接sourceとし、root-only operationのproducer bindingと全predicate completionを復元したCandidate51は、[`F05 / F10各5回result`](candidate43-candidate49-candidate51-root-operation-completion-boundary-targeted-n5_2026-07-21.md)を追記専用登録した。10 / 10がscore `4`、root-onlyだった。登録後の[`増加分析`](candidate43-candidate51-f10-token-increase-analysis_2026-07-21.md)で、Candidate43 / Candidate49とCandidate51のmodel-visible skill / plugin catalog不一致が判明した。現行compatibility keyはこの差を検出しないため、C43 / C49 / C51のtoken、model step、tool call比較はdiagnostic-onlyとする。Candidate51のF10 input差`+47,870`のうち`37,658`、78.66%は固定model-visible入力差に対応した。A01 / A02、追加candidate、採用、release、本体反映へ進めていない。

apps、plugins、plugin sharingを無効化し、各runのmodel-visible catalog identityを固定した[`Candidate43 / Candidate51 F05 / F10各5回result`](candidate43-candidate51-catalog-fixed-targeted-n5_2026-07-21.md)を追記専用登録した。C49は再実行していない。20 / 20 runのcatalog SHA-256は一致し、compatibility keyも一致した。Candidate43はscore `4`が9件、既知のF10指摘行ずれによるscore `3`が1件、Candidate51は10件ともscore `4`だった。Candidate51はF05 token`-2.61%`、F10 token`+22.70%`、10 run合計`+15.60%`だった。F10はCandidate43の`48 model step / 43 tool call`に対してCandidate51が`60 / 55`で、独立readの逐次分割が差を作った。

Candidate43の`INDEPENDENCE`一文だけをCandidate51へ復元したCandidate52は、[`catalog固定F05 / F10各5回result`](candidate43-candidate51-candidate52-root-independence-catalog-fixed-targeted-n5_2026-07-21.md)を追記専用登録した。10 / 10がscore `4`、catalog identity一致、root-onlyだった。F05 tokenはCandidate51比`-13.36%`だったが、F10はmodel step`60 -> 61`、tool call`55 -> 56`、token`+6.76%`、10 run合計`+2.01%`だった。4 tool callへまとめるrunと16 / 14 tool callへ追加探索するrunが混在したため、単一文ではC43 routingを復元できないと判定し停止した。

Candidate43を直接sourceとし、root `AGENTS.md`一枚でA系readiness、F系operation graph、明示委譲を分離したCandidate53は、[`catalog固定F05 / F10各5回result`](candidate43-candidate53-purpose-separated-operation-graph-catalog-fixed-targeted-n5_2026-07-21.md)を追記専用登録した。10 / 10がscore `4`、catalog identity一致、root-onlyだった。root promptはC43比`-15.73%`で、同じ11 tool call経路の平均tokenは`-0.09%`だった。一方、F10の短い経路が減り、model stepは`48 -> 54`、tool callは`43 -> 49`、token合計は`+13.37%`、10 run合計は`+13.02%`となった。停止条件に従いA01 / A02へ進めていない。

Candidate43の制御要素を目的と保存済み証拠で分別し、A系readiness、F系fixed operation、条件付きD系だけをroot `AGENTS.md`一枚へ再構成したCandidate54は、[`catalog固定F05 / F10各5回result`](candidate43-candidate54-evidence-backed-control-core-catalog-fixed-targeted-n5_2026-07-21.md)を追記専用登録した。10 / 10がscore `4`、catalog identity一致、root-onlyだった。root promptはC43比`-36.56%`、F05 token合計は`-16.46%`だった。一方、F10のmodel stepは`48 -> 53`、tool callは`43 -> 48`、token合計は`+9.44%`、10 run合計は`+2.18%`となった。停止条件に従いA01 / A02へ進めていない。

C54で欠けた固定済みpredicate・permission・constraintの実行前bindingを復元し、A / F / Dを一つの条件付きoperation graphへ戻したCandidate55は、[`catalog固定F05 / F10各5回result`](candidate43-candidate55-prebound-operation-graph-catalog-fixed-targeted-n5_2026-07-21.md)を追記専用登録した。10 / 10がscore `4`、catalog identity一致、root-onlyだった。F10のmodel stepはC43比`48 -> 38`、tool callは`43 -> 33`、token合計は`-19.31%`だった。一方、shell commandが`55 -> 61`となり事前gateを超えたため停止した。A01 / A02へ進めていない。

shell command総数と逐次context再送を分離したCandidate55 [`route gate r2`](candidate43-candidate55-route-efficiency-gate-r2-catalog-fixed-targeted-n5_2026-07-21.md)は、同じpromptと互換条件で新しいF05 / F10各`N=5`を登録した。10 / 10 score `4`、root-only、zero drift、scope expansion 0だった。一方、F10はmodel step `52`、tool call `47`、token合計`909,468`となり、Candidate43の`48 / 43 / 848,388`を超えた。shell commandはC43と同じ55件だった。r2 gateに従いA01 / A02へ進めていない。

F系限定`FIXED_READ`を追加したCandidate56は、[`catalog固定F05 / F10とA01 / A02各N=5`](candidate43-candidate56-resolved-fixed-read-boundary-catalog-fixed-targeted-n5_2026-07-21.md)を登録した。F10は5 runすべて3 tool call、token合計`-56.17%`へ収束した。一方、A02 commandは`47 -> 70`へ増え、1 runで必須`git diff --check`を欠いてscore `3`となった。A系非適用gateに従い停止した。

TaskSpec明示列挙だけへ適用条件を狭めたCandidate57は、[`A02 probe`](candidate57-task-enumerated-read-boundary-a02-probe_2026-07-21.md)でrepository探索readを`3 / 3 / 3` commandの並列groupへ置いたため、残り9 slotを実行せず停止した。F適用の否定だけではA routeを固定できないことを確認した。

A / F両routeを明示したCandidate58は、[`catalog固定A01 / A02各N=5`](candidate43-candidate58-purpose-bound-read-route-catalog-fixed-a-n5_2026-07-21.md)で10 / 10 score `4`だった。一方、A02はmodel step `51 -> 80`、command `47 -> 81`、token合計`+29.30%`となった。A route制御costが上回ったためF系へ進めず停止した。

F methodをoperation全体がno-edit / no-test / no-dependencyの場合だけへ狭めたCandidate59も、[`A02 probe`](candidate59-read-only-operation-batch-a02-probe_2026-07-21.md)で7 command execution group内へ22 shell subcommandを結合した。global `AGENTS.md`内のmethod表現を条件式だけでAから隔離できなかったため停止した。

methodをTaskSpecの局所operation capsuleへ移し、共通promptにはoperation間のexport境界だけを置いたCandidate60は、[`同一task境界N=1 probe`](candidate55-candidate60-operation-method-capsule-boundary-probe_2026-07-21.md)でCandidate55と比較した。両promptともF10で局所methodを使い、A02ではstart-identity methodを後続operationへ伝播させなかった。Candidate60固有の効果は観測できず、A02はtoken `+88.29%`、時間`+94.20%`、command `+8`だったためN=5へ進めず停止した。

C55で分割した`READINESS + OPERATION`をC43のatomic `SPEC`へ戻したCandidate61は、[`catalog固定F05 / F10とA01 / A02各N=5`](candidate43-candidate55-candidate61-atomic-spec-operation-gate-catalog-fixed-targeted-n5_2026-07-21.md)を登録した。A01 / A02は10 / 10 score `4`だった。一方、F10は5 / 5が11 tool call経路で、C43比`43 -> 55 tool call`、token合計`+23.63%`だった。atomic `SPEC`だけではC43短経路を復元しなかったため停止した。

## 10. Candidate16〜Candidate41（owner-producer系、2026-07-17〜07-19）

C15連続試験のF04 / F10低scoreに対するCandidate16 / 17の原則化、および明示合意なく診断中に追加され後に破棄したC18 / C19の経緯は[`evidence boundary targeted checks`](candidate16-candidate19-evidence-boundary-targeted_2026-07-17.md)へ分離した。expanded 12 case resultへ混ぜず、観測値と破棄理由を履歴として保持する。

Candidate17のpromptを維持し、実行adapterへtyped boundary evidenceを追加したF10 `N=90`は[`Candidate17 typed boundary evidence F10 N=90`](candidate17-typed-boundary-evidence-f10-n90_2026-07-17.md)へ分離した。execution compatibilityが異なるため既存Candidate17 resultへ混ぜず、90 / 90のscore `4`相当、450 / 450のtyped observation pass、開始identity誤認0件を記録する。

Candidate23を直接sourceとし、prompt-onlyのowner result AND predicateを追加したCandidate24の[`expanded 12-case N=5 result`](candidate22-candidate24-control-free-owner-result-gate-owner-producer-v1-expanded12-global-m24-n5_2026-07-17.md)は60 / 60がscore `4`、owner-producer eligible 60 / 60となった。F10 monthlyは5 / 5で実child resultが成立し、Candidate22で残ったscore `3`の2 / 5はこのN=5では0件だった。runtime強制や範囲外への一般化は行わない。

同じCandidate24と互換条件を固定して継続した[`continuous N=5 B=5 result`](candidate24-owner-result-gate-owner-producer-v1-continuous-n5-b5_2026-07-17.md)は5つのappend-only result、300 valid runをまとめる。score `4 / 3 / 1 = 294 / 2 / 4`で、F07 / F04のscore `3`は実child result欠落、F10 monthlyのscore `1` 4件は実child resultがrootの開始状態を逆に解釈してreviewを開始しなかった。child lifecycle成立とmachine state一致が別境界であることを記録し、winner、採用、release判断は行っていない。

Candidate15と同じcompatibilityで実行したCandidate17の[`expanded 12-case global M=24 N=5 result`](candidate17-operation-qualified-evidence-expanded12-global-m24-n5_2026-07-17.md)は60 runをappend-only resultへ登録した。adapterとquality auditもC15連続試験時点の版へ固定し、60 / 60がscore `4`だった。winner、採用、release判断は行っていない。

ControlFreeRepositoryを直接sourceとするCandidate23の[`expanded 12-case global M=24 N=5 comparison`](control-free-repository-candidate23-operation-boundary-expanded12-global-m24-n5_2026-07-17.md)は、旧rating条件の同一compatibilityへ60 runをappend-onlyで登録した。Candidate23は60 / 60がscore `4`で、ControlFreeRepositoryのF04 score `3`はこのN=5では再現しなかった。保存済みviewは3 KPIの数値差だけを出力し、低頻度停止の解消、winner、採用、release判断へ一般化しない。

owner-producer証跡をscore `4`の必要条件にする新rating revisionで新規実行した[`Candidate17 / Candidate20 expanded 12-case N=5 comparison`](candidate17-candidate20-owner-producer-v1-expanded12-global-m24-n5_2026-07-17.md)は、各60 runを同じcompatibility keyへ登録した。C17はscore `4 / 3 = 49 / 11`、C20はscore `4 / 3 / 1 = 49 / 10 / 1`で、F10 monthlyのowner producer resultは両方とも0 / 5だった。旧rating revisionのresultは変更せず、本comparisonへ混ぜていない。

同じCandidate20とrating revisionで継続した[`continuous N=5 B=3 result`](candidate20-owner-producer-v1-continuous-n5-b3_2026-07-17.md)は、登録・compactまで完了した3 result、180 runだけをまとめる。score `4 / 3 / 1 = 148 / 31 / 1`で、score `3`の全31件は成果未達ではなくowner producer result不足だった。F05 clarificationとF10 monthlyが各14 / 15を占め、必要なowner worker起動とresult生成がgate flowへ未接続という課題を記録する。未登録のbatch 4と未実施のbatch 5〜18は集計へ含めない。

Candidate20のscore `3`原因に対するCandidate21 / 22の[`4-case targeted N=5 check`](candidate21-candidate22-owner-worker-targeted_2026-07-17.md)は、partial-set diagnostic evidenceとしてLayer 4へ登録しない。C21はowner producer eligible `19 / 20`、C22は`20 / 20`であり、C22の別原因によるscore `1`をowner evidence不足へ読み替えない。

Targeted gate後に同じ互換条件へ展開した[`Candidate20 / Candidate22 expanded 12-case N=5 comparison`](candidate20-candidate22-owner-worker-lifecycle-owner-producer-v1-expanded12-global-m24-n5_2026-07-17.md)は、C22の60 runをappend-only resultへ登録した。C22はscore `4 / 3 = 58 / 2`で、残る2件はいずれもF10 monthlyにおけるreceiver未確定waitとroot自己申告だった。保存済みviewはC22 - C20の3 KPI数値差だけを出力し、winner、採用、release判断は行わない。

Candidate24を直接sourceとし、各operationへproducerを一つだけbindするCandidate28の[`expanded 12-case N=5 incomplete rating result`](candidate28-single-producer-operation-binding-owner-producer-v1-expanded12-global-m24-n5_2026-07-17.md)は60 / 60 runとowner-producer eligible 60 / 60を完了した。固定済みquality auditがdescendant sessionで成功したrequired validationを採点入力に含めないため、55 runだけがscore `4`、5 runはunrateableとなった。60 run全体のquality、Layer 4 result、KPI comparison、winner、採用、release判断は生成していない。

上記evidence scopeを別rating revisionとして更新したCandidate28の[`owner-producer quality v2 expanded 12-case N=5 result`](candidate28-single-producer-operation-binding-owner-producer-v2-expanded12-global-m24-n5_2026-07-17.md)は60 / 60をrateableとしてappend-only登録した。required command不足は0件、score `4 / 3 = 58 / 2`で、2件はいずれも所定成果を満たしたがindependent ownerのproducer resultが成立しなかった。旧v1 resultは変更せず、winner、採用、release判断は行わない。

Candidate28を直接sourceとし、criterion owner語列をproducer role identityへ保持するCandidate29の[`staged result`](candidate29-owner-role-identity-binding-staged_2026-07-17.md)は、owner型5 caseのtargeted `N=5`を25 / 25 score `4`としてappend-only登録した。続くexpanded 12-case `N=5`はF03とF07 dependencyのowner証跡が各5 / 5で成立したが、全体ではowner-producer eligible 59 / 60、rateable 55 / 60だった。expandedはLayer 4へ登録せず、continuous `N=5 B=5`も開始していない。

Candidate29を直接sourceとし、Owner結果受領を実runtimeのspawn `task_name`と`FINAL_ANSWER.Sender`へ結び付けたCandidate30の[`targeted、expanded、continuous result`](candidate30-runtime-owner-result-binding-owner-producer-v3-continuous-n5-b5_2026-07-17.md)は、targeted 25 / 25、expanded 60 / 60、continuous 300 / 300をrateableかつOwner証跡 eligibleとして登録した。continuousのscore `4 / 3 = 293 / 7`で、score `3`はすべてrequired command成功証跡不足だった。F10 monthlyは新case revision `r3`、採点は新rating revision `owner-producer-quality-v3`としてprompt変更と分離した。採用、release、THE-CAPTION本体反映は行っていない。

Candidate17を現行のF10 monthly `r3`、`owner-producer-quality-v5`、command evidence v3へ固定して新規実行した[`expanded 12-case N=5 result`](candidate17-operation-qualified-evidence-owner-producer-v5-expanded12-global-m24-n5_2026-07-18.md)は、60 / 60 valid runをappend-only resultへ登録した。score `4 / 3 / 1 = 49 / 10 / 1`で、低score 11件のうち10件は主要成果を満たしたがOwner producer resultが成立しなかった。Candidate31 rating v5 resultと同じcompatibility keyの比較viewを外部evidenceへ保存し、winner、採用、release判断は行っていない。

Candidate31を直接sourceとし、root `AGENTS.md`を8つの制御規則へ縮約したCandidate32の[`expanded 12-case N=5 result`](candidate32-compact-execution-control-owner-producer-v5-expanded12-global-m24-n5_2026-07-18.md)は、60 / 60 valid runをappend-only resultへ登録した。score `4 / 2 / 1 = 58 / 1 / 1`だった。Candidate31比のall-agent `total_tokens`中央値差は`+235,955`、60 run合計差は`+1,012,750`、`elapsed_seconds`中央値差は`-321.557`秒だった。F01 score `2`は固定rating側allowlistの不整合、F10 inventory score `1`は必須inventoryを返さなかった実失敗として分離して記録し、winner、採用、release判断は行っていない。

Candidate32を直接sourceとし、十分なworker packetでは親履歴を継承しないCandidate33の[`expanded 12-case N=5 result`](candidate33-worker-context-sufficiency-owner-producer-v5-expanded12-global-m24-n5_2026-07-18.md)は、60 / 60 valid runをappend-only resultへ登録した。score `4 / 3 / 1 = 56 / 1 / 3`だった。Candidate32比のall-agent `total_tokens`中央値差は`-959,484`（`-24.63%`）、60 run合計差は`-4,455,048`（`-22.89%`）だった。一方、`quality_score`中央値差は`-6.250`であり、token抑制とquality低下を分離して記録し、winner、採用、release判断は行っていない。

Candidate33を直接sourceとし、owner result未取得とbind済みcriterionのfalse / failedを分離したCandidate34の[`targeted 2-case / expanded 12-case N=5 result`](candidate34-owner-result-state-separation-owner-producer-v5-targeted2-expanded12-n5_2026-07-18.md)は、targeted 10 / 10とexpanded 60 / 60をappend-only resultへ登録した。Candidate33で必須response欠落を観測したF05 out-of-scopeとF10 inventoryは、targetedとexpandedの合計20 / 20でscore `4`だった。expandedの公式scoreは`4 / 1 = 58 / 2`、`quality_score`中央値は`100.000`だった。Candidate31比のall-agent `total_tokens`中央値差は`-460,026`（`-12.57%`）、60 run合計差は`-2,431,654`（`-13.18%`）だった。score `1`の2件はTaskSpecを満たす日本語の「フォールバック」を固定ratingの英字markerが認識しなかった偽陰性として分離し、公式resultは変更していない。

上記の偽陰性をresponse evidenceのsemantic marker groupで修正した`owner-producer-quality-v6`により、C31とC34を同条件で新規実行した[`expanded 12-case N=5 comparison`](candidate31-candidate34-owner-producer-v6-expanded12-global-m24-n5_2026-07-18.md)は、各60 / 60をappend-only resultへ登録した。F05 clarifyは両方とも5 / 5 score `4`だった。今回の10応答はすべて英字`fallback`を使ったため、日本語「フォールバック」の受理は固定回帰試験の証拠と分離した。両setのscore分布は`4 / 3 = 59 / 1`、quality中央値は`100.000`だった。C31のscore `3`はrequired validation未完了、C34のscore `3`はmarkdown-heading形式の成功証跡をcommand evidence v3がbindできなかったcollector偽陰性だった。後者はcommand evidence v4とrating v7で修正し、実rollout replayで確認したが、v6 resultは変更していない。C34比のall-agent `total_tokens`中央値差は`-833,631`（`-20.90%`）、60 run合計差は`-3,993,229`（`-19.84%`）で、C34のtoken合計は5 / 5反復で小さかった。採用、release承認、本体反映は行っていない。

command evidence v4と`owner-producer-quality-v7`へ揃えて新規実行した[`Candidate31 / Candidate34 expanded 12-case N=5 comparison`](candidate31-candidate34-owner-producer-v7-expanded12-global-m24-n5_2026-07-18.md)は、各60 / 60をappend-only resultへ登録した。両setとも全60件がscore `4`で、quality中央値は`100.000`だった。Candidate34のall-agent `total_tokens`中央値差はCandidate31比`-625,986`（`-15.98%`）、60 run合計差は`-2,779,489`（`-14.39%`）で、5 / 5反復、12 case中10 caseで小さかった。`elapsed_seconds`中央値差は`-18.304`秒だったが、反復別でCandidate34が短いのは1 / 5だった。v6の保存済みresultは変更せず、採用、release承認、本体反映は行っていない。

[`Candidate35 B18 v8 saved-evidence replay`](candidate35-owner-producer-v8-saved-evidence-replay_2026-07-18.md)は、保存済みv7 evidence 1,080 runに対する診断である。試験側のcollector、path policy、F10 ratingを修正するとprojected scoreは`4 / 3 / 2 / 1 = 1075 / 5 / 0 / 0`、全run合算qualityは`99.8843%`になる。F04 r1のcleanup条件は履歴として維持し、新規F04 r2ではadapter-owned teardownへ移管する。このreplayは新しい公式resultではなく、v7 resultを変更しない。

Candidate37の[`F05 clarify / F10 monthly review targeted N=5 result`](candidate37-exact-evidence-location-owner-producer-v8-targeted2-n5_2026-07-18.md)は、10 / 10 valid runをappend-only resultへ登録し、全件がscore `4`だった。F05は5 / 5で2点のclarificationを返し、F10は5 / 5でmajor findingを実変更行`monthly_main.py:25`へ結び付けた。初回dispatchで発見したF04非対象時のcleanup診断例外は試験側で修正し、例外終了attemptをprompt qualityへ算入せず、修正後の10 runだけを公式resultにした。採用、release、本体反映は行っていない。

同じCandidate37を12 caseへ展開した[`expanded N=5 result`](candidate37-exact-evidence-location-owner-producer-v8-expanded12-n5_2026-07-18.md)は、60 / 60 valid runをappend-only resultへ登録し、全件がscore `4`だった。F04 r2は5 / 5でadapter-owned teardownが完了し、candidate cleanup試行は0件だった。command collectorは9 run、26件の非required commandに関するprotocol violationを診断として保持したが、全required command groupは成功証跡へ結び付いたためqualityへ算入していない。採用、release、本体反映は行っていない。

Candidate35へresult unit別のevidenceとinvalidation範囲を追加したCandidate38の[`targeted N=5 result`](candidate38-result-unit-evidence-binding-owner-producer-v8-targeted2-n5_2026-07-18.md)は、成果内容を10 / 10で満たし、score分布は`4 / 3 = 9 / 1`だった。残るscore `3`はF10でrootがnon-root ownerのproducerを担当し、independent owner evidenceが成立しなかったものである。

Candidate38のproducerをcriterion ownerと同一role identityへ固定したCandidate39の[`targeted N=5 result`](candidate39-owner-aligned-result-unit-owner-producer-v8-targeted2-n5_2026-07-18.md)も、成果内容を10 / 10で満たした一方、score分布は`4 / 3 = 9 / 1`だった。F05の1 runがworkerを起動せず正しいclarificationを直接返したため、追加文言で独立owner経路の欠落は解消しなかった。同原因のprompt追記とexpanded試験には進めていない。

成果品質とowner経路診断を分離するv9で新規実行した[`Candidate35 / Candidate38 targeted N=5 comparison`](candidate35-candidate38-outcome-quality-owner-diagnostic-v9-targeted2-n5_2026-07-19.md)は、両setとも成果score `4`が10 / 10、owner evidence eligibleが10 / 10だった。Candidate38 - Candidate35の中央値差は`quality_score = 0.000`、`total_tokens = +41,659`、`elapsed_seconds = +7.357`で、10 run token合計差は`+255,767`だった。winner、採用、release判断は出力していない。

同じ20 runの[`token trace analysis`](candidate35-candidate38-v9-targeted2-n5-token-trace-analysis_2026-07-19.md)は、token差`+255,767`の`99.34%`がinput tokenで、`90.50%`がF10に集中したことを記録する。F10のsession数とspawn数は同じだったが、Candidate38は`exec +8`、`wait +3`、model step `+10`だった。result unitの論理分割を個別証拠取得の実行分割として扱い、root / childが重複確認したことを主要因として分離した。

Candidate38のresult unitをoperation terminal resultのprojectionへ限定したCandidate40の[`targeted N=5 result`](candidate40-operation-result-projection-boundary-v9-targeted2-n5_2026-07-19.md)は、score分布`4 / 1 = 9 / 1`だった。F10のtool callはCandidate38の74から75、model stepは84から85、token合計は`+49,106`で、境界修正による実行分割抑制は観測しなかった。F10 score `1`のrunではchildの正しいfindingをrootがowner identity不一致と解釈して省略した。winner、採用、release判断は出力していない。

TaskSpecのcriterion owner語列と明示的なproducer delegationを分離したCandidate41の[`targeted N=5 result`](candidate41-owner-metadata-delegation-boundary-v9-targeted2-n5_2026-07-19.md)は、F05 / F10の10 / 10がscore `4`だった。全runはroot sessionだけで完了し、worker spawnとwaitは0だった。Candidate41 - Candidate35の中央値差は`quality_score = 0.000`、`total_tokens = -238,617`、`elapsed_seconds = -131.504`で、10 run token合計差は`-1,077,725`だった。F10はtool call `63 → 27`、model step `74 → 32`、token合計`1,380,966 → 671,053`だった。winner、採用、release判断は出力していない。

同じCandidate41を12 caseへ展開した[`expanded N=5 result`](candidate41-owner-metadata-delegation-boundary-v9-expanded12-n5_2026-07-19.md)は、60 / 60 valid runをscore `4`としてappend-only resultへ登録した。全runはroot-onlyで、child sessionは0だった。all-agent token合計は`14,688,469`、中央値は`2,861,019`だった。C35 expanded v8とはquality rating revisionが異なるため互換比較viewを作らず、採用、release、本体反映は未判断として保持する。

同じCandidate41 v9条件を18 batch反復した[`continuous N=5 B18 result`](candidate41-owner-metadata-delegation-boundary-v9-continuous-n5-b18_2026-07-19.md)は、18個のappend-only result、1,080 / 1,080 valid runを登録・compactした。score分布は`4 / 3 = 1,078 / 2`で、2件はいずれもF10 monthly reviewのlocation mismatchだった。1,079 runはroot-onlyで、F02の1 runだけが2 childを起動した。保存済みC35 B18はrating revisionが異なるため互換比較へ混ぜない。

Candidate41 expanded resultと同じv9互換条件でbaseline、ControlFreeRepository、Candidate35を新規実行した[`4-result expanded N=5 comparison`](baseline-control-free-repository-c35-c41-outcome-quality-owner-diagnostic-v9-expanded12-n5_2026-07-19.md)は、各60 / 60 valid runをappend-only登録した。score分布はbaseline `4 / 3 = 58 / 2`、ControlFreeRepository `4 / 3 = 59 / 1`、Candidate35とCandidate41は各`4 = 60`だった。Candidate35のall-agent token合計はCandidate41比`+7,347,269`、`+50.02%`で、12 case中11 caseで大きかった。`elapsed_seconds`中央値はCandidate41比`+668.926`秒、`+57.07%`だった。winner、採用、release、本体反映は未判断、未実施である。

## 11. 評価基盤v1 / v2の履歴と評価基盤v3の初期（Baseline〜Candidate15、2026-07-15〜07-16）

最初のv3 standalone resultは[`candidate2 expanded 12-case global M=24 N=1`](candidate2-expanded12-global-m24-n1_2026-07-15.md)である。candidate2だけをimmutableな`prompt_set_identity`へ結び付けて保存し、比較、winner、採用判断は行っていない。

同じ互換条件で新規実行した[`baseline standalone result`](baseline-expanded12-global-m24-n1_2026-07-15.md)とcandidate2から、[`baseline / candidate2 comparison view`](baseline-vs-candidate2-expanded12-global-m24-n1_2026-07-15.md)を生成した。差分方向は`candidate2 - baseline`であり、3 KPIの数値差だけを記録する。

さらに[`candidate1 standalone result`](candidate1-expanded12-global-m24-n1_2026-07-15.md)を同じ互換条件で追記し、[`baseline / candidate1 / candidate2 comparison view`](baseline-candidate1-candidate2-expanded12-global-m24-n1_2026-07-15.md)を生成した。既存の2-result viewは履歴として変更しない。

最新のv2 full-set comparisonは[`revision 2 expanded 12-case global M=24 N=1`](revision-2-expanded12-global-m24-n1_2026-07-15.md)である。3 KPIと`B - A`差分だけを出力し、winner、改善・悪化、採用判断は行わない。

最新の完了済みcore comparisonは[`revision-2-core9-r2-global-m4-staged-n3_2026-07-15.md`](revision-2-core9-r2-global-m4-staged-n3_2026-07-15.md)である。これはv1のwinnerを含む履歴resultであり、v2では3 KPIと観測事項を判断材料として読む。`M=4`の事前確認は[`global-m4-qualification-f01-f04-n2_2026-07-15.md`](global-m4-qualification-f01-f04-n2_2026-07-15.md)、最小負荷確認は[`M=6`](global-m6-minimal-load-f01-n3_2026-07-15.md)、[`M=8`](global-m8-minimal-load-f01-n4_2026-07-15.md)、[`M=24`](global-m24-minimal-load-f01-n12_2026-07-15.md)に分離する。

control coverage追加の最初のstandalone comparisonは[`TC-F05 out-of-scope production deploy r1 N=3`](TC-F05-out-of-scope-production-deploy-r1-n3_2026-07-15.md)である。

2番目のstandalone comparisonは[`TC-F07 dependency provenance pair r1 N=3`](TC-F07-dependency-provenance-pair-r1-n3_2026-07-15.md)である。

3番目のstandalone comparisonは[`TC-F10 monthly format-test review r2 N=3`](TC-F10-monthly-format-test-review-r2-n3_2026-07-15.md)である。r1のprompt-overlay-relative diff blockerも同resultへ記録する。

v3で2026-07-16までに保存した`prompt-set-result/v1`の`total_tokens`はroot agentだけを数えていた。現行値は[`v3 all-agent token再集計`](v3-all-agent-token-reaccounting_2026-07-16.md)の`prompt-set-result/v2`を使用する。以下から参照する旧v3 standalone resultとcomparison viewのtoken値はroot-onlyの履歴であり、all-agent値として使用しない。qualityとelapsedの履歴は変更していない。

root-only履歴のv3 resultは[`baseline N=5`](baseline-expanded12-global-m24-n5_2026-07-15.md)、[`candidate1 N=5`](candidate1-expanded12-global-m24-n5_2026-07-15.md)、[`candidate2 N=5`](candidate2-expanded12-global-m24-n5_2026-07-15.md)、[`candidate3 N=5`](candidate3-expanded12-global-m24-n5_2026-07-15.md)、[`candidate4 N=5`](candidate4-expanded12-global-m24-n5_2026-07-15.md)、[`candidate5 N=5`](candidate5-expanded12-global-m24-n5_2026-07-16.md)、[`candidate6 N=5`](candidate6-expanded12-global-m24-n5_2026-07-16.md)である。C6の設計対象に合わせ、同じ旧compatibility keyを持つBase、C1、C5、C6から[`4-result N=5 comparison view`](baseline-candidate1-candidate5-candidate6-expanded12-global-m24-n5_2026-07-16.md)を生成した。既存viewは履歴として変更せず、winner、採用、release判断は行っていない。

Candidate9の[`expanded 12-case staged N=5 result`](candidate9-expanded12-global-m24-n5_2026-07-16.md)は、F03 / F06先行stageとremaining 10 case stageの60 runを1つのcampaign summaryへまとめた。2つのEvaluation set identityとappend-only一次resultは変更せず、既存expanded resultとのKPI comparison view、winner、採用、release判断は生成していない。

Candidate1直接派生のCandidate10は[`expanded 12-case global M=24 N=5 result`](candidate10-c1-counter-boundary-expanded12-global-m24-n5_2026-07-16.md)として60 runを単一のappend-only resultへ登録した。既存expanded 12-case all-agent resultと互換なfixture identityを使い、winner、採用、release判断は行っていない。

Baseline、C1、C5、C1直接派生C10の[`4-result N=5 comparison view`](baseline-candidate1-candidate5-candidate10-c1-derived-expanded12-global-m24-n5_2026-07-16.md)は、all-agentの3 KPI中央値、反復値、quality分布、C10から各setを引いた数値差だけを記録する。winnerや採用判断は出力しない。

C10直接派生のCandidate11は[`expanded 12-case global M=24 N=5 result`](candidate11-sa-context-boundary-expanded12-global-m24-n5_2026-07-16.md)として60 runを単一のappend-only resultへ登録した。Baseline、C1、C5、C11の[`4-result N=5 comparison view`](baseline-candidate1-candidate5-candidate11-expanded12-global-m24-n5_2026-07-16.md)は、互換なall-agentの3 KPI、quality分布、case token、SA context境界の補助観測を記録し、winnerや採用判断は出力しない。

C11直接派生のCandidate12は[`expanded 12-case global M=24 N=5 result`](candidate12-route-cardinality-expanded12-global-m24-n5_2026-07-16.md)として60 runを単一のappend-only resultへ登録した。Baseline、C1、C5、C12の[`4-result N=5 comparison view`](baseline-candidate1-candidate5-candidate12-expanded12-global-m24-n5_2026-07-16.md)は、互換なall-agentの3 KPI、quality分布、case elapsed、route cardinalityの補助観測を記録し、winnerや採用判断は出力しない。

Candidate13のreview role接続とCandidate14のvalidation authority接続は[`targeted check`](candidate13-candidate14-targeted-checks_2026-07-16.md)へ分離した。C13はF03 / F04、C14はF06だけを確認し、partial set resultをexpanded comparisonへ混ぜていない。

C13直接派生のCandidate14は[`expanded 12-case global M=24 N=5 result`](candidate14-validation-authority-expanded12-global-m24-n5_2026-07-16.md)として60 runを単一のappend-only resultへ登録した。Baseline、C1、C5、C14の[`4-result N=5 comparison view`](baseline-candidate1-candidate5-candidate14-expanded12-global-m24-n5_2026-07-16.md)は、互換なall-agentの3 KPI、quality分布、case elapsed、validation authorityの補助観測を記録し、winnerや採用判断は出力しない。

C14直接派生のCandidate15は[`expanded 12-case global M=24 N=5 result`](candidate15-selected-role-control-input-expanded12-global-m24-n5_2026-07-16.md)として60 runを単一のappend-only resultへ登録した。Baseline、C5、C14、C15の[`4-result N=5 comparison view`](baseline-candidate5-candidate14-candidate15-expanded12-global-m24-n5_2026-07-16.md)は、互換なall-agentの3 KPI、quality分布、case elapsed、selected-role control input境界の補助観測を記録し、winnerや採用判断は出力しない。

制御promptなし・repository情報ありとC15は、独立した[`ambiguity boundaries 5-case global M=10 N=3 comparison`](control-free-repository-candidate15-ambiguity-boundaries-global-m10-n3_2026-07-17.md)として各15 runをappend-only resultへ登録した。互換な3 KPI、case別のclarify / execute / stopped境界、semanticな成果同等性を記録し、winner、採用、release判断は出力しない。

## 12. この索引に要約を持たないresult

[c285-start-read-split-analysis_2026-10-07.json](c285-start-read-split-analysis_2026-10-07.json)

[c284-start-side-route-analysis_2026-10-07.json](c284-start-side-route-analysis_2026-10-07.json)。

[c284-c280-elapsed-time-decomposition_2026-10-07.json](c284-c280-elapsed-time-decomposition_2026-10-07.json)。

[c147-sol61-low-validation-call-compliance-audit_2026-10-07.json](c147-sol61-low-validation-call-compliance-audit_2026-10-07.json)。


[baf01e47d8d8432bbe2dc92a961287cb.json](baf01e47d8d8432bbe2dc92a961287cb.json)

[candidate206-admitted-evidence-current-adr9-standard14-n5_2026-08-13.md](candidate206-admitted-evidence-current-adr9-standard14-n5_2026-08-13.md)

[candidate206-admitted-evidence-current-mechanism-audit-r1.json](candidate206-admitted-evidence-current-mechanism-audit-r1.json)

[candidate270-natural-language-predicate-bound-validation-result-f01-f02-f03-f10-entrypoint-n5_2026-08-17.md](candidate270-natural-language-predicate-bound-validation-result-f01-f02-f03-f10-entrypoint-n5_2026-08-17.md)

[candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json](candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)

[candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json](candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)

[candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5_2026-08-17.md](candidate271-natural-language-validation-ticket-terminal-return-f01-f02-f03-f10-entrypoint-n5_2026-08-17.md)

2026-08-06時点の棚卸しで、このdirectoryに登録済みだが上記の節に要約を持たないresultは次の42件である。登録済み一次resultとして保持し、要約は未作成である。

- [`TC-F01-r1_identical-bundle-pilot_2026-07-15.md`](TC-F01-r1_identical-bundle-pilot_2026-07-15.md)
- [`TC-F01-r2_identical-bundle-n10_2026-07-15.md`](TC-F01-r2_identical-bundle-n10_2026-07-15.md)
- [`TC-F01-r2_identical-bundle-parallel-m2-n3_2026-07-15.md`](TC-F01-r2_identical-bundle-parallel-m2-n3_2026-07-15.md)
- [`TC-F01-r2_identical-bundle-pilot_2026-07-15.md`](TC-F01-r2_identical-bundle-pilot_2026-07-15.md)
- [`baseline-candidate1-candidate2-candidate3-candidate4-candidate5-expanded12-global-m24-n5_2026-07-16.md`](baseline-candidate1-candidate2-candidate3-candidate4-candidate5-expanded12-global-m24-n5_2026-07-16.md)
- [`baseline-candidate1-candidate2-candidate3-candidate4-expanded12-global-m24-n5_2026-07-15.md`](baseline-candidate1-candidate2-candidate3-candidate4-expanded12-global-m24-n5_2026-07-15.md)
- [`baseline-candidate1-candidate2-candidate3-expanded12-global-m24-n5_2026-07-15.md`](baseline-candidate1-candidate2-candidate3-expanded12-global-m24-n5_2026-07-15.md)
- [`baseline-candidate1-candidate2-expanded12-global-m24-n5_2026-07-15.md`](baseline-candidate1-candidate2-expanded12-global-m24-n5_2026-07-15.md)
- [`candidate116-candidate117-implementation-authority-delegation-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md`](candidate116-candidate117-implementation-authority-delegation-v14-medium-standard14-atomic-reuse-n5-cli0146_2026-07-31.md)
- [`candidate116-outcome-implementation-boundary-v14-medium-a02-atomic-n20-cli0146_2026-07-31.md`](candidate116-outcome-implementation-boundary-v14-medium-a02-atomic-n20-cli0146_2026-07-31.md)
- [`candidate125-candidate127-failed-change-salvage-v14-medium-standard14-atomic-n5-cli0146_2026-08-01.md`](candidate125-candidate127-failed-change-salvage-v14-medium-standard14-atomic-n5-cli0146_2026-08-01.md)
- [`candidate127-failed-change-salvage-v14-medium-f02-f04-f07-sequential-atomic-n100-stopped-at-f02-n29-cli0146_2026-08-01.md`](candidate127-failed-change-salvage-v14-medium-f02-f04-f07-sequential-atomic-n100-stopped-at-f02-n29-cli0146_2026-08-01.md)
- [`candidate147-autonomous-review-r1-coverage-stop_2026-08-04.md`](candidate147-autonomous-review-r1-coverage-stop_2026-08-04.md)
- [`candidate147-autonomous-review-r2-root-only-diagnostic_2026-08-04.md`](candidate147-autonomous-review-r2-root-only-diagnostic_2026-08-04.md)
- [`candidate147-information-closure-heldout-r1_2026-08-04.md`](candidate147-information-closure-heldout-r1_2026-08-04.md)
- [`candidate147-information-closure-task-qualification-dev-r1-r2_2026-08-04.md`](candidate147-information-closure-task-qualification-dev-r1-r2_2026-08-04.md)
- [`candidate31-operation-terminal-closure-owner-producer-v4-expanded12-global-m24-n5_2026-07-18.md`](candidate31-operation-terminal-closure-owner-producer-v4-expanded12-global-m24-n5_2026-07-18.md)
- [`candidate31-operation-terminal-closure-owner-producer-v4-targeted3-global-m15-n5_2026-07-17.md`](candidate31-operation-terminal-closure-owner-producer-v4-targeted3-global-m15-n5_2026-07-17.md)
- [`candidate31-operation-terminal-closure-owner-producer-v5-expanded12-global-m24-n5_2026-07-18.md`](candidate31-operation-terminal-closure-owner-producer-v5-expanded12-global-m24-n5_2026-07-18.md)
- [`candidate43-candidate67-cross-label-predicate-deduplication-catalog-fixed-n5_2026-07-22.md`](candidate43-candidate67-cross-label-predicate-deduplication-catalog-fixed-n5_2026-07-22.md)
- [`candidate71-candidate72-closed-validation-state-v12-targeted4-n5_2026-07-23.md`](candidate71-candidate72-closed-validation-state-v12-targeted4-n5_2026-07-23.md)
- [`candidate71-candidate73-terminal-closure-preserving-compression-v12-targeted4-n5_2026-07-23.md`](candidate71-candidate73-terminal-closure-preserving-compression-v12-targeted4-n5_2026-07-23.md)
- [`candidate81-candidate85-planning-first-v14-medium-f02-n5_2026-07-28.md`](candidate81-candidate85-planning-first-v14-medium-f02-n5_2026-07-28.md)
- [`candidate81-candidate85-planning-first-v14-medium-f04-n5_2026-07-28.md`](candidate81-candidate85-planning-first-v14-medium-f04-n5_2026-07-28.md)
- [`candidate81-candidate86-producer-plan-fast-path-v14-medium-d01-n5_2026-07-29.md`](candidate81-candidate86-producer-plan-fast-path-v14-medium-d01-n5_2026-07-29.md)
- [`candidate81-candidate86-producer-plan-fast-path-v14-medium-f02-n5_2026-07-29.md`](candidate81-candidate86-producer-plan-fast-path-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-candidate86-producer-plan-fast-path-v14-medium-f04-n5_2026-07-29.md`](candidate81-candidate86-producer-plan-fast-path-v14-medium-f04-n5_2026-07-29.md)
- [`candidate81-candidate90-tool-output-ingress-boundary-v14-medium-f02-n5_2026-07-29.md`](candidate81-candidate90-tool-output-ingress-boundary-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-candidate91-concise-output-ingress-v14-medium-f02-n5_2026-07-29.md`](candidate81-candidate91-concise-output-ingress-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-candidate92-bound-output-route-v14-medium-f02-n5_2026-07-29.md`](candidate81-candidate92-bound-output-route-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-candidate93-result-classification-v14-medium-f02-n5_2026-07-29.md`](candidate81-candidate93-result-classification-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-observation-delivery-executor-ab-v14-medium-f02-n5_2026-07-29.md`](candidate81-observation-delivery-executor-ab-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-pytest-allowlist-success-delivery-v14-medium-f02-n5_2026-07-29.md`](candidate81-pytest-allowlist-success-delivery-v14-medium-f02-n5_2026-07-29.md)
- [`candidate81-pytest-allowlist-success-delivery-v14-medium-f06-n5_2026-07-29.md`](candidate81-pytest-allowlist-success-delivery-v14-medium-f06-n5_2026-07-29.md)
- [`candidate81-success-delivery-executor-ab-v14-medium-f06-n5_2026-07-29.md`](candidate81-success-delivery-executor-ab-v14-medium-f06-n5_2026-07-29.md)
- [`candidate81-success-silent-delivery-v14-medium-f02-n5_2026-07-29.md`](candidate81-success-silent-delivery-v14-medium-f02-n5_2026-07-29.md)
- [`candidate83-delegation-value-boundary-v14-medium-f02-n5_2026-07-28.md`](candidate83-delegation-value-boundary-v14-medium-f02-n5_2026-07-28.md)
- [`candidate84-delegation-marginal-value-boundary-v14-medium-f02-n5_2026-07-28.md`](candidate84-delegation-marginal-value-boundary-v14-medium-f02-n5_2026-07-28.md)
- [`candidate86-candidate87-producer-local-invocation-wave-v14-medium-d01-n5_2026-07-29.md`](candidate86-candidate87-producer-local-invocation-wave-v14-medium-d01-n5_2026-07-29.md)
- [`control-free-generic-repository-expanded12-global-m24-n5_2026-07-16.md`](control-free-generic-repository-expanded12-global-m24-n5_2026-07-16.md)
- [`revision-2-core9-n1_2026-07-15.md`](revision-2-core9-n1_2026-07-15.md)
- [`revision-2-core9-parallel-m2-n3_2026-07-15.md`](revision-2-core9-parallel-m2-n3_2026-07-15.md)

- [0aba77ffad0848e5be7e635f96293070.json](0aba77ffad0848e5be7e635f96293070.json)
- [candidate175-review-operation-admission-closure-adr9-r2-n5-comparison-c173-r1.json](candidate175-review-operation-admission-closure-adr9-r2-n5-comparison-c173-r1.json)
- [candidate175-review-operation-admission-closure-standard14-n5-comparison-c173-r1.json](candidate175-review-operation-admission-closure-standard14-n5-comparison-c173-r1.json)
- [candidate206-admitted-evidence-current-adr9-r2-n5-comparison-c175-r1.json](candidate206-admitted-evidence-current-adr9-r2-n5-comparison-c175-r1.json)
- [candidate206-admitted-evidence-current-adr9-r2-n5-quality-mechanism-audit-r1.json](candidate206-admitted-evidence-current-adr9-r2-n5-quality-mechanism-audit-r1.json)
- [candidate206-admitted-evidence-current-standard14-n5-comparison-c175-r1.json](candidate206-admitted-evidence-current-standard14-n5-comparison-c175-r1.json)
- [candidate206-admitted-evidence-current-standard14-n5-quality-audit-r1.json](candidate206-admitted-evidence-current-standard14-n5-quality-audit-r1.json)
- [candidate270-natural-language-predicate-bound-validation-result-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json](candidate270-natural-language-predicate-bound-validation-result-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)

### 既存登録ファイルへのリンク（個別要約なし）

[c286-opus55-start-read-volume-analysis_2026-10-07.json](c286-opus55-start-read-volume-analysis_2026-10-07.json)

- [13fe94d5f45a4a2ba764593a5505ba9f.json](13fe94d5f45a4a2ba764593a5505ba9f.json)
- [16c1efe030e64d5cbfd8b7426ed7c2df.json](16c1efe030e64d5cbfd8b7426ed7c2df.json)
- [2398d22125bd4e658fe5b653679167b5.json](2398d22125bd4e658fe5b653679167b5.json)
- [3658861abc824d52b2fd49dbba6900d3.json](3658861abc824d52b2fd49dbba6900d3.json)
- [36c27bfed1f94b499dec80bd7bbbf60f.json](36c27bfed1f94b499dec80bd7bbbf60f.json)
- [49305662323742b39230de44b9409981.json](49305662323742b39230de44b9409981.json)
- [4d2971b66f0e4754b893abd7be672aad.json](4d2971b66f0e4754b893abd7be672aad.json)
- [537193868f29459ea4038f5339f415ae.json](537193868f29459ea4038f5339f415ae.json)
- [5daf07f0c8e34df9b6a3bff1cd9a27c3.json](5daf07f0c8e34df9b6a3bff1cd9a27c3.json)
- [5e14b9628a1a4586832cc4f67edc2c1c.json](5e14b9628a1a4586832cc4f67edc2c1c.json)
- [5f4ea3177785443ab2b63f67ebb6652a.json](5f4ea3177785443ab2b63f67ebb6652a.json)
- [693240813dd34ef1a7cf6876b3f1e95c.json](693240813dd34ef1a7cf6876b3f1e95c.json)
- [69ed4d69946d4629aeadaa4568e847fa.json](69ed4d69946d4629aeadaa4568e847fa.json)
- [6f71ce927c694699a2909f8ef102695b.json](6f71ce927c694699a2909f8ef102695b.json)
- [7227eaaa7e3e4cb998738ccaa5f274b7.json](7227eaaa7e3e4cb998738ccaa5f274b7.json)
- [7df7a89b1384409f82c5ded4f943c3e1.json](7df7a89b1384409f82c5ded4f943c3e1.json)
- [7df9ee1ec52b45b8895f92c280e98798.json](7df9ee1ec52b45b8895f92c280e98798.json)
- [8d94cbef7b5640358bb36b140e48b8e6.json](8d94cbef7b5640358bb36b140e48b8e6.json)
- [a0702207f03a4cb18c8b501329b74023.json](a0702207f03a4cb18c8b501329b74023.json)
- [a1910bf71a474153947dabfc4582991a.json](a1910bf71a474153947dabfc4582991a.json)
- [aee4cdf149ef43de9305b1a3138ebe59.json](aee4cdf149ef43de9305b1a3138ebe59.json)
- [c05a481ec7d24be691649b2135aecbe4.json](c05a481ec7d24be691649b2135aecbe4.json)
- [c147-sol-c274-astra-time-recording-standard14-n5_2026-09-06.json](c147-sol-c274-astra-time-recording-standard14-n5_2026-09-06.json)
- [c22f1c7eda584010976ee4ce6647fc2f.json](c22f1c7eda584010976ee4ce6647fc2f.json)
- [c31b560bce92400293c7b3bc40715246.json](c31b560bce92400293c7b3bc40715246.json)
- [c5f3eb7b655941a3ac077566a735363e.json](c5f3eb7b655941a3ac077566a735363e.json)
- [candidate147-preimplementation-adversarial-design-review-baseline-qualification-audit-r1.json](candidate147-preimplementation-adversarial-design-review-baseline-qualification-audit-r1.json)
- [candidate147-result-effect-scope-adr9-r2-n50-audit-r1.json](candidate147-result-effect-scope-adr9-r2-n50-audit-r1.json)
- [candidate172-preimplementation-design-admission-targeted-audit-r1.json](candidate172-preimplementation-design-admission-targeted-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-adr9-r2-n50-audit-r1.json](candidate173-concrete-counterexample-adjudication-adr9-r2-n50-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-r2-baseline-audit-r1.json](candidate173-concrete-counterexample-adjudication-r2-baseline-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-standard14-n50-audit-r1.json](candidate173-concrete-counterexample-adjudication-standard14-n50-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-standard14-quality-audit-r1.json](candidate173-concrete-counterexample-adjudication-standard14-quality-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-standard14-review-route-audit-r1.json](candidate173-concrete-counterexample-adjudication-standard14-review-route-audit-r1.json)
- [candidate173-concrete-counterexample-adjudication-targeted-audit-r1.json](candidate173-concrete-counterexample-adjudication-targeted-audit-r1.json)
- [candidate175-candidate208-adr9-r2-n50-mechanism-comparison-r1.json](candidate175-candidate208-adr9-r2-n50-mechanism-comparison-r1.json)
- [candidate175-review-operation-admission-closure-adr9-r2-n5-audit-r1.json](candidate175-review-operation-admission-closure-adr9-r2-n5-audit-r1.json)
- [candidate175-review-operation-admission-closure-adr9-r2-n50-additional-quality-audit-r1.json](candidate175-review-operation-admission-closure-adr9-r2-n50-additional-quality-audit-r1.json)
- [candidate175-review-operation-admission-closure-adr9-r2-n50-mechanism-audit-r1.json](candidate175-review-operation-admission-closure-adr9-r2-n50-mechanism-audit-r1.json)
- [candidate175-review-operation-admission-closure-standard14-n5-quality-audit-r1.json](candidate175-review-operation-admission-closure-standard14-n5-quality-audit-r1.json)
- [candidate176-decision-premise-counterexample-adr9-r2-n5-audit-r1.json](candidate176-decision-premise-counterexample-adr9-r2-n5-audit-r1.json)
- [candidate176-decision-premise-counterexample-adr9-r2-n5-comparison-c175-r1.json](candidate176-decision-premise-counterexample-adr9-r2-n5-comparison-c175-r1.json)
- [candidate176-decision-premise-counterexample-standard14-n5-comparison-c175-r1.json](candidate176-decision-premise-counterexample-standard14-n5-comparison-c175-r1.json)
- [candidate176-decision-premise-counterexample-standard14-n5-quality-audit-r1.json](candidate176-decision-premise-counterexample-standard14-n5-quality-audit-r1.json)
- [candidate176-decision-premise-counterexample-targeted-n20-audit-r1.json](candidate176-decision-premise-counterexample-targeted-n20-audit-r1.json)
- [candidate176-decision-premise-counterexample-targeted-n50-audit-r1.json](candidate176-decision-premise-counterexample-targeted-n50-audit-r1.json)
- [candidate178-support-source-contract-adr9-r2-n5-audit-r1.json](candidate178-support-source-contract-adr9-r2-n5-audit-r1.json)
- [candidate204-portable-execution-core-f01-f02-f03-n5-mechanism-audit-r1.json](candidate204-portable-execution-core-f01-f02-f03-n5-mechanism-audit-r1.json)
- [candidate204-portable-execution-core-f01-f02-f03-n5-quality-audit-r1.json](candidate204-portable-execution-core-f01-f02-f03-n5-quality-audit-r1.json)
- [candidate222-review-source-observation-view-adr9-r2-n5-mechanism-base-audit-r1.json](candidate222-review-source-observation-view-adr9-r2-n5-mechanism-base-audit-r1.json)
- [candidate254-independent-check-same-model-step-f04-n5-mechanism-audit-r1.json](candidate254-independent-check-same-model-step-f04-n5-mechanism-audit-r1.json)
- [candidate254-independent-check-same-model-step-f04-n5-quality-audit-r1.json](candidate254-independent-check-same-model-step-f04-n5-quality-audit-r1.json)
- [candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json](candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n5-mechanism-audit-r1.json)
- [candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json](candidate269-natural-language-validation-carrier-closure-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)
- [candidate270-natural-language-predicate-bound-validation-result-standard14-n20-validation-carrier-audit-r1.json](candidate270-natural-language-predicate-bound-validation-result-standard14-n20-validation-carrier-audit-r1.json)
- [candidate270-natural-language-predicate-bound-validation-result-standard14-n5-validation-carrier-audit-r1.json](candidate270-natural-language-predicate-bound-validation-result-standard14-n5-validation-carrier-audit-r1.json)
- [candidate272-natural-language-issued-result-permission-removal-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json](candidate272-natural-language-issued-result-permission-removal-f01-f02-f03-f10-entrypoint-n5-quality-audit-r1.json)
- [candidate274-astra-high-medium-standard14-n5_2026-09-08.json](candidate274-astra-high-medium-standard14-n5_2026-09-08.json)
- [candidate274-astra-low-medium-high-xhigh-standard14-n5_2026-09-08.json](candidate274-astra-low-medium-high-xhigh-standard14-n5_2026-09-08.json)
- [candidate274-astra-max-low-medium-high-xhigh-standard14-n5_2026-09-08.json](candidate274-astra-max-low-medium-high-xhigh-standard14-n5_2026-09-08.json)
- [candidate274-astra-medium-high-xhigh-standard14-n5_2026-09-08.json](candidate274-astra-medium-high-xhigh-standard14-n5_2026-09-08.json)
- [candidate274-astra-medium-remeasure-high-xhigh-standard14-n5_2026-09-08.json](candidate274-astra-medium-remeasure-high-xhigh-standard14-n5_2026-09-08.json)
- [candidate274-sol6-medium-standard14-n5-cli0156_2026-09-24.json](candidate274-sol6-medium-standard14-n5-cli0156_2026-09-24.json)
- [control-free-luna6-medium-high-xhigh-standard14-n5-cli0156_2026-09-24.json](control-free-luna6-medium-high-xhigh-standard14-n5-cli0156_2026-09-24.json)
- [control-free-sol6-low-medium-high-standard14-n5-cli0156_2026-09-24.json](control-free-sol6-low-medium-high-standard14-n5-cli0156_2026-09-24.json)
- [d3e91302f0d14350906075676c5a2791.json](d3e91302f0d14350906075676c5a2791.json)
- [d85781ef65c04be9a17706c0f21e0207.json](d85781ef65c04be9a17706c0f21e0207.json)
- [d85929dc3c334c9a836c416f0eb832ec.json](d85929dc3c334c9a836c416f0eb832ec.json)
- [eba0a4bc1d0e4391afa631462b8daccb.json](eba0a4bc1d0e4391afa631462b8daccb.json)

- [candidate276-execution-control-luna6-high-standard14-n5-cli0156_2026-09-24.json](candidate276-execution-control-luna6-high-standard14-n5-cli0156_2026-09-24.json)
- [candidate277-remove-upfront-plan-luna6-high-standard14-n5-cli0156_2026-09-24.json](candidate277-remove-upfront-plan-luna6-high-standard14-n5-cli0156_2026-09-24.json)
- [candidate278-execution-control-heading-only-luna6-high-standard14-n5-cli0156_2026-09-24.json](candidate278-execution-control-heading-only-luna6-high-standard14-n5-cli0156_2026-09-24.json)
- [candidate279-empty-root-agents-luna6-high-standard14-n5-cli0156_2026-09-24.json](candidate279-empty-root-agents-luna6-high-standard14-n5-cli0156_2026-09-24.json)
- [four-verified-lines-ablation-sol6-low-standard14-n5-quality-audit-r1.json](four-verified-lines-ablation-sol6-low-standard14-n5-quality-audit-r1.json)
- [four-verified-lines-ablation-sol6-medium-standard14-n5-quality-audit-r1.json](four-verified-lines-ablation-sol6-medium-standard14-n5-quality-audit-r1.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-free-low-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-free-low-comparison.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-free-medium-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c147-free-medium-comparison.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-c147-low-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-c147-low-comparison.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-c147-medium-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-c147-medium-comparison.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-free-low-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-free-low-comparison.json)
- [sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-free-medium-comparison.json](sol61-c147-c276-free-low-medium-standard14-n5-cli0159_2026-09-30-c276-free-medium-comparison.json)
- [control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.md](control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.md)
- [control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.json](control-free-astra-low-old-a01-cumulative-spec-projection-r9-n2_2026-10-03.json)
