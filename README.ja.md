# DESI-Growing-SOM

**DESI DR1 銀河スペクトルの Growing Self-Organizing Map：学習データ規模とマップの物理構造**

[English](README.md) | **日本語 (Japanese)**

> **論文へのクイックアクセス:** [**論文 PDF を開く (`paper/manuscript.pdf`)**](paper/manuscript.pdf) · [LaTeX 原稿 (`paper/manuscript.tex`)](paper/manuscript.tex) · [図表一覧 (`paper/README.md`)](paper/README.md) · [再現手順 (`REPRODUCING.md`)](REPRODUCING.md)

![3つの Growing SOM モデルのノード別恒星質量・SFR・sSFR マップ比較](paper/figures/property_maps_preview.png)

---

## 使用データ

- **DESI DR1 Bright Galaxy Survey (BGS) 可視光スペクトル**：$0.03 \le z < 0.15$ の近傍銀河 **307,276 天体**（BGS Bright と Faint を同数抽出、`ZWARN=0`）。静止系 $3650$–$7300\,\mathrm{\AA}$ を対数等間隔 4,096 ビンに再ビニング（有効ビン率 $\ge 95\%$、$5400$–$5600\,\mathrm{\AA}$ 中央値で規格化）。
- **空域非重複 HEALPix 分割**：学習 **246,822**・検証 **29,830**・独立テスト **30,624** 銀河（テストは 1,308 個の独立 HEALPix ブロックでペア・ブロックブートストラップ信頼区間を算出）。
- **物理量・分光診断カタログ**：DESI Iron **FastSpecFit v4.0** と照合（有効恒星質量 307,274 件、SFR 307,276 件、SFR=0 の 9,402 天体も保持）し、実測 $D_{\mathrm{n}}(4000)$（305,657 件）・$\mathrm{H}\alpha+[\mathrm{N\,II}]$ 等価幅（294,143 件）・$[\mathrm{O\,III}]\,5007$ 等価幅を算出。

## 手法

- **マスク対応 Growing Self-Organizing Map (GSOM)**：初期 $2\times 2$ 格子から、有効ビンマスクを考慮したスペクトル RMS 距離 $d(i,k)$ の累積誤差が大きい領域へ自律的にノードを成長させる教師なし学習（学習時にカタログ物理量は一切不使用）。
- **学習規模の対照実験**：(1) 1,200 銀河のオンライン試行（123 ノード）、(2) 同一 1,200 銀河のミニバッチ対照（105 ノード）、(3) 全 246,822 学習銀河のミニバッチ学習（選択された **59 ノード**・$14\times 8$ 格子、ピークメモリ約 1.08 GiB）を同一検証・テスト分割で比較。
- **独立物理量読み出しと座標整列**：検証集合のみで各ノードの中央値を較正し、テスト集合での予測精度を 2,000 回 HEALPix ブロックブートストラップで評価。格子座標の整列は物理ラベルを使わず共通検証天体 ID のみで実施。

## 主な成果

- **より少ないノードでスペクトル誤差・トポロジー誤差を大幅削減**：共通 30,624 テスト銀河において、全学習 59 ノードモデルはオンライン試行に対し平均スペクトル RMS 距離を **0.544 → 0.531**（$-2.35\%$、1,200 ミニバッチ対照比 $-3.72\%$）へ改善し、4近傍トポロジー誤差を **43.84% → 37.02%**（$-6.82$ ポイント、ミニバッチ対照比 $-13.54$ ポイント）へ削減。
- **物理量読み出し精度の向上**：テスト集合の恒星質量 MAE は **0.369 → 0.338 dex**（差 $-0.031\,[-0.033,-0.028]$ dex）へ改善。変換 SFR MAE は **0.606 → 0.558**、変換 sSFR MAE は **0.488 → 0.456** へそれぞれ有意に低下。
- **主軸（$x$ 軸）に沿った明瞭な物理勾配**：高質量・強い $4000\,\mathrm{\AA}$ ブレーク銀河（$M_\star \approx 10^{10.21}\,M_\odot$, $D_{\mathrm{n}}(4000)=1.76$, $\mathrm{H}\alpha$ EW $= 2.1\,\mathrm{\AA}$）から低質量・活発な星形成銀河（$M_\star \approx 10^{8.90}\,M_\odot$, $D_{\mathrm{n}}(4000)=1.15$, $\mathrm{H}\alpha$ EW $= 55.7\,\mathrm{\AA}$）へ連続的に配列（テスト偏順位相関：$\mathrm{H}\alpha$ EW $+0.88$、sSFR $+0.68$、$M_\star$ $-0.58$、$D_{\mathrm{n}}(4000)$ $-0.57$）。
- **副軸（$y$ 軸）の構造**：主軸 $x$ は試行版と強く一致（Spearman $\rho = 0.96$）する一方、直交方向 $y$（$\rho = 0.29$）は恒星質量（$+0.32$）・ダスト光学的厚さ（$+0.24$）・sSFR（$-0.34$）・$\mathrm{H}\alpha$ EW（$+0.39$）と弱く複合的な相関を示す。

## リポジトリ構成と再現手順

| パス | 内容 |
| --- | --- |
| [`paper/`](paper/) | 論文 PDF（`manuscript.pdf`）、LaTeX 原稿（`manuscript.tex`）、ベクター図、集計表 |
| [`scripts/gsom/`](scripts/gsom/) | GSOM 学習、FastSpecFit 照合、物理量読み出し評価、作図スクリプト |
| [`scripts/desi_spectral_diagnostics.py`](scripts/desi_spectral_diagnostics.py) | $D_{\mathrm{n}}(4000)$ および輝線等価幅の計測スクリプト |

図表と論文 PDF は同梱の集計表からそのまま再構築できます。再学習には公開 DESI DR1 スペクトルと [GalaxySpectra-VAE](https://github.com/iwasakida/GalaxySpectra-VAE) の固定空域分割を使用します。詳細は [`REPRODUCING.md`](REPRODUCING.md) を参照してください。
