# BEC-simulation wiki

任意 F スピノル Gross–Pitaevskii シミュレータ。production の対象は F = 6 の ¹⁵¹Eu。

この wiki が持つのは**編纂された層** — シミュレーションが何を意味するか。機械で検査できるもの
（コード構造・tier 所属・項の数・ファイルパス）はリポジトリ側で生成しているので、ここには
書き写さない。

## ページ

- **[確定した事実](Established-Results)** — このシミュレータが確定させた事実の全て。
  確信度の階層、検証型（コードの正しさ / 物理の一致 / 実験との忠実度）、そして読み返せる
  出典つき。撤回された主張と、確定して**いない**ことの明示的な一覧も含む。

## リポジトリ側にあるもの

| 探しているもの | 読む先 |
|---|---|
| 今この瞬間のシステムの姿（導出・gate 済み） | `docs/STATE.md` |
| 文書の地図 | `docs/index.md` |
| 事故をまたいで生き残る設計規則 | `CLAUDE.md` |
| どの修正が古い run を失格にするか | `docs/campaign/fix_list.toml` |
| 保存済みの `runs/` の結果をまだ引用してよいか | `docs/validation/stored_results_vintage_audit.md` |
