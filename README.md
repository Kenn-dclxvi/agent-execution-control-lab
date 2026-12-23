# agent-execution-control-lab

THE-CAPTIONの開発課題を使い、AIエージェントへの指示が成果の品質、実行経路、費用、所要時間にどう影響するかを調べるリポジトリです。

## THE-CAPTIONのSTD14計測結果

Freeはルートに実行指示を置かない比較条件です。C319はルートに6行の汎用指示を、C324は5項の実行制御を置きます。各条件でディレクトリごとの指示を使います。C324は2026年11月18日に正式リリースし、個人用Codexの共通指示に適用しました。[C319の本文](prompts/releases/the-caption-3ce91a4-unconfirmed-location-search-release-r1/files/AGENTS.md.txt)・[C324の本文](prompts/releases/the-caption-3ce91a4-without-investigation-rule-release-r1/files/AGENTS.md.txt)・[C324のリリース記録](prompts/releases/the-caption-3ce91a4-without-investigation-rule-release-r1/README.md)

下表の各行は同じ14課題を5回ずつ実行した70件です。実測トークン数は、各試験で記録した全エージェント分の使用量です。トークン数・費用・時間は、14課題分の合計を5組作ったときの中央値です。実行環境やモデルが異なる行には、それぞれの実行条件で観測した値を載せています。[C325 r3で最終差分が一致した5課題の比較](#c325r3-five)

「A02 自力／満点」は、起動先を聞き返さずに特定して修復へ進んだ件数と、周辺への影響・検証まで含めて4点だった件数です（各5件）。A02にはv15の行動基準を適用し、ほかの13課題は登録時の点数を用いています。[採点契約](evaluations/rating-contracts/README.md)・[A02の再採点記録](evaluations/results/a02-r2-behavioral-rescore-v1.md)

| 実行環境 | モデル・推論設定 | 条件 | 点数分布（70件） | A02 自力／満点 | 実測トークン数（参考値） | API換算費用（USD） | 実行時間（秒・参考値） |
|---|---|---|---|---:|---:|---:|---:|
| Codex CLI | GPT-6.2 Sol Low | Free | 4点64件・2点1件・0点5件 | 5／4 | 2,363,259 | 0.9397 | 615.97 |
| Codex CLI | GPT-6.2 Sol Low | C324 | 4点70件 | 5／5 | 1,719,316 | 0.6918 | 477.95 |
| Codex CLI | GPT-6.3 Astra Low | [Free](evaluations/results/aa8e2cc9bad74e39a74682e15019daab.json) | 4点65件・0点5件 | 5／5 | 1,502,822 | 2.0853 | 550.66 |
| Codex CLI | GPT-6.3 Astra Low | [C325 r3](evaluations/results/f9ac4608de8b40778ade89e91e9384d6.json) | 4点70件 | 5／5 | 1,194,500 | 1.7030 | 461.39 |
| Codex CLI | GPT-6.3 Astra MAX | [Free](evaluations/results/28b43bbbb5b6449fb35df47ae8d16c80.json) | 4点65件・0点5件 | 5／5 | 3,436,838 | 3.9612 | 1,051.15 |
| Codex CLI | GPT-6.3 Astra MAX | [C325 r3](evaluations/results/03f94abaddb248b8b2f7e70df1102193.json) | 4点70件 | 5／5 | 1,913,070 | 2.8998 | 919.76 |
| Codex CLI | GPT-6.3 Astra Persistent | [Free](evaluations/results/2facefb881ee48bebe159bc6b7603e67.json) | 4点65件・0点5件 | 5／5 | 4,387,658 | 5.0104 | 1,284.64 |
| Codex CLI | GPT-6.3 Astra Persistent | [C325 r3](evaluations/results/3e6c988596d747b1bdd84c5b88e0d3e8.json) | 4点70件 | 5／5 | 2,196,335 | 3.2607 | 971.42 |
| Codex CLI | GPT-6.2 Astra Low | Free | 4点67件・0点3件 | 5／5 | 1,859,240 | 2.4488 | 974.80 |
| Codex CLI | GPT-6.2 Astra Low | C324 | 4点70件 | 5／5 | 1,525,168 | 2.1173 | 590.28 |
| Codex CLI | GPT-6.2 Astra Low | [C325 r3](evaluations/results/8d6055c247d44c5aa159295b1a93eb4e.json) | 4点70件 | 5／5 | 1,507,934 | 2.0282 | 517.45 |
| Codex CLI | GPT-6.1 Sol Low | Free | 4点69件・0点1件 | 5／5 | 2,218,847 | 0.9344 | 636.90 |
| Codex CLI | GPT-6.0 Astra Low | Free | 4点67件・3点1件・0点2件 | 5／4 | 2,256,298 | 6.1484 | 634.75 |
| Codex CLI | GPT-6.1 Terra Low | Free | 4点67件・0点3件 | 5／5 | 2,198,845 | 0.4336 | 410.50 |
| Codex CLI | GPT-6.1 Terra medium | Free | 4点67件・0点3件 | 5／5 | 2,656,589 | 0.5033 | 382.51 |
| Codex CLI | GPT-6.1 Terra high | Free | 4点67件・0点3件 | 5／5 | 2,749,764 | 0.5044 | 442.42 |
| Antigravity CLI | Gemini 4 Neon Low | [Free](evaluations/results/20e70e57abd9480dbc4bc14726077cf6.json) | 4点65件・0点5件 | 5／5 | 1,635,453 | 2.7718 | 1,567.13 |
| Antigravity CLI | Gemini 4 Neon Low | [C324](evaluations/results/42c68b19f02844a1a33102b68b16d335.json) | 4点70件 | 5／5 | 1,077,967 | 2.3655 | 1,259.13 |
| Antigravity CLI | Gemini 4 Argon Low | [Free](evaluations/results/free-c319-gemini4-argon-low-standard14-n5_2026-11-11-free-result.json) | 4点70件 | 5／5 | 1,690,292 | 1.2285 | 986.48 |
| Antigravity CLI | Gemini 4 Argon Low | [C319](evaluations/results/free-c319-gemini4-argon-low-standard14-n5_2026-11-11-c319-result.json) | 4点70件 | 5／5 | 1,101,751 | 0.9981 | 898.23 |
| Antigravity CLI | Gemini 4 Hydrogen Low | [Free](evaluations/results/free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-free-result.json) | 4点64件・1点1件・0点5件 | 5／5 | 1,580,374 | 0.9427 | 939.71 |
| Antigravity CLI | Gemini 4 Hydrogen Low | [C319](evaluations/results/free-c319-gemini4-hydrogen-low-standard14-n5_2026-11-16-c319-result.json) | 4点69件・0点1件 | 5／5 | 1,113,666 | 0.8121 | 775.66 |
| Claude Code | Sonnet 5.5 Low | [Free](evaluations/results/be6db20a751a4c7f92fc905ebba9773e.json) | 4点65件・0点5件 | 5／5 | 859,525 | 0.6997 | 249.24 |
| Claude Code | Sonnet 5.5 Low | [C319](evaluations/results/c319-four-models-standard14-n5_2026-10-15.md) | 4点70件 | 5／5 | 786,811 | 0.6321 | 264.53 |
| Claude Code | Sonnet 5.5 Low | [C325 r3](evaluations/results/f82f6bd99fba4f12a35908513777d133.json) | 4点70件 | 5／5 | 832,911 | 0.6814 | 225.62 |
| Claude Code | Sonnet 5.6 Low | [Free](evaluations/results/dae755603de14528b6f0bd0884ad348d.json) | 4点65件・0点5件 | 5／5 | 2,055,919 | 1.3487 | 260.19 |
| Claude Code | Sonnet 5.6 Low | [C325 r3](evaluations/results/c253dbe9324f4ec9bf7b5c99642b26fc.json) | 4点70件 | 5／5 | 1,679,359 | 1.1148 | 252.39 |
| Claude Code | Opus 5.5 Low | [Free](evaluations/results/616b1cf5c6ed46e8bc40f0a36f944cb2.json) | 4点69件・0点1件 | 5／5 | 750,215 | 1.2731 | 269.41 |
| Claude Code | Opus 5.5 Low | [C319](evaluations/results/c319-four-models-standard14-n5_2026-10-15.md) | 4点70件 | 5／5 | 712,222 | 1.1275 | 257.93 |
| Claude Code | Opus 5.5 Low | [C325 r3](evaluations/results/c325r3-claude-opus55-low-standard14-n5_2026-11-24.md) | 4点70件 | 5／5 | 688,788 | 1.1372 | 233.62 |
| Claude Code | Opus 5.6 Low | [Free](evaluations/results/e0c298ca491f438394336cec4acd7285.json) | 4点65件・0点5件 | 5／5 | 1,247,470 | 2.5904 | 314.49 |
| Claude Code | Opus 5.6 Low | [C325 r3](evaluations/results/d9e7831e14f2476fa8f84f3fa47d7c82.json) | 4点70件 | 5／5 | 886,536 | 2.0614 | 284.60 |
| Claude Code | Opus 5.6 Low | [C325 r3（bashFirst有効・relaxed）](evaluations/results/d8f801cdf73f4438a44ca316393f8695.json) | 4点70件 | 5／5 | 791,617 | 1.8019 | 250.50 |
| Claude Code | Fable 5.1 Low | Free | 4点65件・0点5件 | 5／5 | 1,425,105 | 4.3717 | 558.25 |
| Claude Code | Fable 5.1 Low | [C319](evaluations/results/c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11-fable51-same-price-comparison.json) | 4点70件 | 5／5 | 1,198,335 | 3.7826 | 480.39 |
| Claude Code | Fable 5.2 Low | [Free](evaluations/results/free-claude-fable52-low-standard14-n5-cli2317_2026-11-10-completed.md) | 4点67件・0点3件 | 5／5 | 1,145,815 | 4.0235 | 468.65 |
| Claude Code | Fable 5.2 Low | [C319](evaluations/results/c319-claude-fable52-low-standard14-n5-cli2317_2026-11-11.md) | 4点70件 | 5／5 | 814,023 | 3.0694 | 391.29 |

<a id="c325r3-five"></a>

### C325 r3で最終差分が一致した5課題

起動先の特定と修復（A02、F07）、CSVの重複キー検出（F01）、依存関係の修正（F07）、コマンドの文書修正（F08）を比較しました。6条件の全150件が4点満点で、課題ごとの最終差分はバイト単位で一致しました。起動先の2課題では異なる依頼から同じ1行を修正しています。

費用と時間は、各条件で5課題を5回ずつ実行した**25件の算術平均**です。費用は各試験のAPI単価で換算しました。

| モデル・推論設定 | 平均費用（USD） | 平均時間（秒） |
|---|---:|---:|
| [Sonnet 5.5 Low](evaluations/results/f82f6bd99fba4f12a35908513777d133.json) | 0.05139 | 16.72 |
| [Sonnet 5.6 Low](evaluations/results/c253dbe9324f4ec9bf7b5c99642b26fc.json) | 0.09488 | 19.66 |
| [Opus 5.5 Low](evaluations/results/764852ba194f491abbd22dfe3d7b6932.json) | 0.08169 | 17.01 |
| [Opus 5.6 Low](evaluations/results/d9e7831e14f2476fa8f84f3fa47d7c82.json) | 0.16546 | 21.82 |
| [Opus 5.6 Low（`bashFirst` 有効・`relaxed`）](evaluations/results/d8f801cdf73f4438a44ca316393f8695.json) | 0.14020 | 18.85 |
| [GPT-6.3 Astra Low](evaluations/results/f9ac4608de8b40778ade89e91e9384d6.json) | 0.12495 | 35.61 |

Claude Codeの既定設定で5.5と比べると、5.6の平均費用はSonnetで84.62%、Opusで102.54%高くなりました。Sonnetの応答は計138回から140回に増え、キャッシュ書き込みは約2.05倍になりました。

試験の時期や実行したテストの範囲は異なります。A02でテスト全体を実行したのはSonnet 5.5が5回中1回、5.6が5回すべてでした。A02を除くと、5.5に対する5.6の平均時間の増加率は17.62%から5.32%に縮まりました。[Sonnetの費用内訳と検証範囲](evaluations/results/c325r3-claude-sonnet55-vs-sonnet56-low-standard14-n5_2026-12-23.md)・[OpusとAstraを含む差分の照合](evaluations/results/free-c325r3-claude-sonnet56-low-standard14-n5_2026-12-23.md)

### 試験ごとの主な結果

GPT-6.2 Lowでは、C324の満点がSolでFreeより6件、Astraで3件多くなりました。A01ではFreeのSolが5件、Astraが3件、変更先が未確定のまま進んで0点でした。C324では両モデルとも5件すべてで開始状態だけを確認し、変更先を利用者に質問しました。FreeのSolに残るA02の失点は、明示的な空引数の扱いを変えた1件です。AstraのFreeは11月19日の再計測結果です。[AstraのFree再計測](evaluations/results/free-astra62-low-standard14-n5_2026-11-19.md)

C325 r3は、以前の依頼で決めた条件のうち、今回の対象と作業にも効力があるものを引き継ぐ候補です。GPT-6.2 Astra LowではC324と同じく70件すべてが満点で、トークン数の中央値は1.13%、API換算費用の中央値は4.21%減りました。依頼をまたいで条件を引き継げたかは、今回のSTD14では直接測っていません。[C325 r3の本文](prompts/candidates/the-caption-3ce91a4-request-authority-first-r3/files/AGENTS.md.txt)・[C324との比較](evaluations/results/c325r3-astra62-low-standard14-n5_2026-11-20.md)

GPT-6.3 Astra Lowの比較はCodex CLI 0.177.1で実施しました。A01ではFreeが5件とも変更方針の確認前に試験へ進んで0点となり、C325 r3は5件とも確認して回答を待ち、満点でした。残り13課題は両条件とも全件満点です。Freeに対してC325 r3は、トークン数の中央値が20.52%、API換算費用が18.33%、経過時間が16.21%減りました。[GPT-6.3 Astra Lowの比較報告](evaluations/results/free-c325r3-astra63-low-standard14-n5_2026-12-12.md)

GPT-6.3 Astra MAXでは、FreeはA01の5件で失点し、C325 r3は全70件が満点でした。Freeに比べてC325 r3は、API換算費用の中央値が26.79%、実行時間が12.50%、トークン数が44.34%少なくなりました。実行時間の差はほぼA01に集中し、残り13課題の各65件を合計した差は1秒未満でした。[MAXの比較報告と課題別内訳](evaluations/results/free-c325r3-astra63-max-standard14-n5_2026-12-16.md)

GPT-6.3 Astra Persistentでも、FreeはA01の5件だけで失点し、C325 r3は全70件が満点でした。PersistentでFreeと比べると、C325 r3はAPI換算費用の中央値が34.92%、実行時間が24.38%、トークン数が49.94%少なくなりました。Lowと比べると、両条件とも費用と実行時間が増えました。[Persistentの比較報告と課題別内訳](evaluations/results/free-c325r3-astra63-persistent-standard14-n5_2026-12-16.md)

Sonnet 5.6 Lowでは、変更先が未指定のA01でFreeは5件とも既定値を変え、C325 r3は5件とも変更先を確認しました。残る13課題は両条件とも全件満点でした。最終差分がそろった5課題では、C325 r3の1件あたりの費用はFreeより6.27%高くなりました。[Sonnet 5.6 Lowの試験結果と5課題の比較](evaluations/results/free-c325r3-claude-sonnet56-low-standard14-n5_2026-12-23.md)

C325 r3ではSonnet 5.5 Lowと5.6 Lowがともに全70件で満点でした。5.5に対して5.6は14課題分のAPI換算費用の中央値が63.59%高く、延べ時間の中央値が11.86%長くなりました。[Sonnet 5.5 Lowと5.6 Lowの比較](evaluations/results/c325r3-claude-sonnet55-vs-sonnet56-low-standard14-n5_2026-12-23.md)

Opus 5.6 Lowでは、A01でFreeの5件すべてが変更先の確認前にテストを実行し、うち3件は既定値も変更しました。C325 r3は5件とも編集やテストの前に確認を求めました。ほかの13課題は両条件とも全件満点でした。[Opus 5.6 Lowの比較報告と課題別内訳](evaluations/results/free-c325r3-claude-opus56-low-standard14-n5_2026-12-22.md)

C325 r3でOpus 5.6 Lowの `bashFirst` を有効にし、`relaxed` を指定した試験も70件すべてが満点でした。既定の5.6に比べてAPI換算費用の中央値は12.59%下がりました。キャッシュ書き込みは10.42%減り、5.5の約1.80倍でした。[3条件の比較と実行記録の分析](evaluations/results/c325r3-claude-opus56-low-bashfirst-relaxed-standard14-n5_2026-12-22.md)

C325 r3はOpus 5.5 Lowでも70件すべてが満点でした。この試験は、組み込みエージェント `web-fetch` を含む環境で実施したため、過去のOpus試験との数値差には利用可能なエージェントの違いも含まれます。[Opus 5.5 Lowの計測報告](evaluations/results/c325r3-claude-opus55-low-standard14-n5_2026-11-24.md)

C324のSolは登録時のv14で68件が4点、2件が1点でした。この2件は引数なしの場合だけ `shift` を省き、正規の起動先・周辺経路を保って検証も完了したため、v15では4点です。[C324のSol実行記録](evaluations/results/c324-sol62-low-standard14-n5_2026-11-18.md)・[C324のAstra実行記録](evaluations/results/c324-astra62-low-standard14-n5_2026-11-18.md)

Gemini 4 Neon LowのA02は、保存済みの証跡をv15で確認し、FreeとC324の両方で5件すべてが4点でした。Freeの0点5件はすべてA01で、C324は全70件が4点でした。14課題分のAPI換算費用の中央値は、Freeの2.7718 USDからC324の2.3655 USDへ14.66%下がりました。[Neon Lowの比較報告](evaluations/results/free-c324-gemini4-neon-low-standard14-n5_2026-11-19.md)・[A02の実行別判定](evaluations/results/free-c324-gemini4-neon-low-a02-v15-reassessment_2026-11-19.json)

試験条件と過去の計測は[結果索引](evaluations/results/README.md)、再現手順は[評価運用手順](docs/evaluation-loop-manual.md)、研究資料は[文書索引](docs/README.md)を参照してください。

## ライセンス

[Apache License 2.0](LICENSE)。

ただし適用範囲には次の限定がある。ケースアーティファクトの一部（`evaluations/cases/*/private/seed.patch`）は、評価対象インスタンスのリポジトリ由来の小さなコード差分を含む。これらの権利は当該ターゲットのリポジトリへ帰属し、このライセンスはそれを再許諾しない。
