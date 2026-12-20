# DESI Growing SOM

[English](README.md) · 日本語

DESI DR1 Bright Galaxy Surveyの近傍銀河スペクトルをGrowing Self-Organizing Map（成長型自己組織化マップ）で解析します。静止系の4,096波長ビンにそろえた246,822本のスペクトルで学習し、採用した59ノードのマップに全307,276銀河を割り当てました。このマップを1,200銀河で学習した2つのマップと比較し、恒星質量、星形成率、分光診断指標の分布を調べています。

**[原稿を読む（PDF）](paper/manuscript.pdf)** · **[解析を再現する](REPRODUCING.md)** · **[図表を見る](paper/README.md)**

![3つのマップで、ノードごとの恒星質量、星形成率、比星形成率を比較](paper/figures/property_maps_preview.png)

同じ30,624銀河のテスト集合で比較すると、4近傍でのトポグラフィック誤差は、当初のオンライン学習による試行の43.84%から、全学習集合を使ったマップでは37.02%に下がりました。マップから推定した恒星質量の平均絶対誤差も0.369 dexから0.338 dexに低下しました。3つのマップすべてで、質量が大きく4000 Åブレークが強い銀河から、比星形成率が高く輝線が強い銀河へと移る傾向が見られます。

## リポジトリの構成

| パス | 内容 |
| --- | --- |
| [`paper/`](paper/) | 研究原稿、LaTeXソース、ベクター図、集計結果 |
| [`scripts/gsom/`](scripts/gsom/) | モデル学習、カタログ照合、物理量による評価、作図 |
| [`scripts/desi_spectral_diagnostics.py`](scripts/desi_spectral_diagnostics.py) | 4000 Åブレークと輝線等価幅の測定 |

収録した集計表から図とPDFを再生成できます。再学習には公開DESIスペクトルを使い、[GalaxySpectra-VAE](https://github.com/iwasakida/GalaxySpectra-VAE/tree/84b883b3641e44c7c513c293874f806b5cfe387f)の前処理ワークフローで定めた空域分割を使います。GSOMのスクリプトには前処理済みのフラックスと有効マスクを渡します。[データ準備と実行手順](REPRODUCING.md)
