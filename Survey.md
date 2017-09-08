## Accurate and Efficient Stereo Processing by Semi-Global Matching and Mutual Information
- Heiko Hirschmuller
- IEEE Conference on Computer Vision and Pattern Recognition (CVPR), San Diego, CA, USA, June 20-26, 2005.
- 画素単位の相互情報量をコスト関数としたマッチングでグローバル最適を近似する（多くの1次元制約を合わせて2次元スムース制約を最適化する）
  - 画像の輝度分布に関する相互情報量を離散的に計算する
  - 相互情報量とは、2つの確率変数の依存関係を表す。値が小さいほど（最小値は0）関係はなく、一方で値が大きいほど（最大値は1）関係があると判断する
  - 最適解の近似を最小化問題として捉えるには、相互情報量が最大である必要があるため、相互情報量に-1を乗算した値を最小にすれば良い
- Semi-Global Matchingの主な流れ
  1. Cost computation
  1. Cost aggregation
  1. Minimum cost determination
  1. Sub-pixel interpolation
  1. Median filter
  1. Right-to-left consistency check

## Stereo Processing by Semi-Global Matching and Mutual Information
- Heiko Hirschmuller
- IEEE Transactions on Pattern Analysis and Machine Intelligence, 2008.

## A SUB-PIXEL STEREO CORRESPONDENCE TECHNIQUE BASED ON 1D PHASE-ONLY CORRELATION
- Takuma Shibahara, Takafumi Aoki, Hiroshi Nakajima, Koji Kobayashi
- Image Processing, 2007. ICIP 2007.

## Efficient Deep Learning for Stereo Matching
- Wenjie Luo, Alexander G. Schwing, Raquel Urtasun
- Computer Vision and Pattern Recognition (CVPR), 2016.

## Efficient Large-Scale Stereo Matching
- Andreas Geiger, Martin Roser, Raquel Urtasun
- Asian Conference on Computer Vision (ACCV), 2010.

## Evaluation of Stereo Matching Costs on Images with Radiometric Differences
- Heiko Hirschmuller, Daniel Scharstein
- IEEE Transactions on Pattern Analysis and Machine Intelligence, 2009.

## Extended Dynamic Programming and Fast Multidimensional Search Algorithm for Energy Minization in Stereo and Motion
- Mikhail G. Mozerov
- Computer Vision and Pattern Recognition, 2014.

## High-Performance and Tunable Stereo Reconstruction
- Sudeep Pillai, Srikumar Ramalingam, John J. Leonard
- Computer Vision and Pattern Recognition, 2016
- 視差推定アルゴリズム
- Semi-Dense Reconstruction 用の高速深度検証ステップを用いて得られたステレオ画像から部分的な平面メッシュを構成しシーンデプスを反復近似する
- そのメッシュは初めはスパースな対応点から作られ、再帰的にメッシュを細かくして必要な部分だけ抜き出していき、望みのステレオ視差を提供する
- 品質や実行時間を望み通りにできる
- VGA画質、CPU（Intel(R) Core(TM) i7-3920XM CPU @ 2.90GHz）シングルスレッドで最大120Hz

## OpenCL-Based Design of an FPGA Accelerator for Phase-Based Correspondence Matching
- Shunsuke Tatsumi, Masanori Hariyama, Mamoru Miura, Koichi Ito, Takafumi Aoki
- International Conference on Parallel and Distributed Processing Techniques and Applications(PDPTA), 2015.

## Real-time and Low Latency Embedded Computer Vision Hardware Based on a Combination of FPGA and Mobile CPU
- Dominik Honegger, Helen Oleynikova, Marc Pollefeys
- Intelligent Robots and Systems (IROS 2014), 2014.
- スマホとイメージセンサとの間にアクセラレータとしてFPGAを追加する
- コンピュータビジョンへの適用例として、Semi Global Matching Algorithm を実装する
- 752x480の画像で60Hz
- FPGA: Xilinx Artix7 XC7A100T, CPU: Samsung Exynos 4412 System on Chip

## Real-Time Stereo Vision System using Semi-Global Matching Disparity Estimation: Architecture and FPGA-Implementation
- Christian Banz, Sebastian Hesselbarth, Holger Flatt, Holger Blume, Peter Pirsch
- Embedded Computer Systems: Architectures, Modeling, and Simulation (SAMOS), 2010.

## 汎用デジタルカメラを用いた２視点からの３次元復元
- 酒井 修二, 高橋 徹, 伊藤康一, 青木 孝文, 運天 弘樹
- 研究報告コンピュータビジョンとイメージメディア（CVIM）, 2011.

## Towards Hardware Stereoscopic 3D Reconstruction - A Real-Time FPGA Computation of the Disparity Map
- Quentin Gautier, Alexandria Shearer, Janarbek Matai, Dustin Richmond, Pingfan Meng, Ryan Kastner
- Field-Programmable Technology (FPT), 2014.

## MGM: A Significantly More Global Matching for Stereovision

## 画素単位の大域的な木に基づくステレオマッチング
- 高瀬 竜一, 西卓郎, 吉見 隆, 河井 良浩
- 2015
- 手法の流れ
  - <u>対応コストの計算</u>（Matching cost computation）
  - <u>集約</u>（Aggregation）
  - 最適化（Optimization）
  - 詳細化（Refinement）
- SGMを用いている
  - 誤対応少なく、効率的に大域的にステレオマッチングできる
  - Scanline Optimizationの拡張である
  - 輝度による領域分割を含まないので、アクティブ方式の形式に向いている
  - しかし、不完全な大域的手法であるため、特有のノイズを生じることがある
  - そこで本手法は、木構造を用いてSGMと同程度に効率よくコストを集約する
- コスト関数
  - 微分と標準化係数を用いるが、画素サンプリング誤差に頑健なBirchfield and Tomasiの関数を適用している
  - 標準化係数コストは輝度の平均値及び分散の違いに頑健であるため、従来手法（上の関数を適用しない場合）に対して、鏡面反射に頑健であることが利点である
- 画素単位の大域的な木
  - ステレオマッチングを行う際、streaking artifactと呼ばれるノイズを生じることがある
    - 隣り合う画素列の間に視差の不整合が起きる現象である
    - 動的計画法に基づく手法でよく起きる
    - 奥行きの不連続な部分やランダムドットパターンがある部分など輝度変化が大きいところで生じやすい
  - SGMは多方向から集約するため、streaking artifactが起こりにくいが、画像を網羅するほど十分に大域的ではないため、まれにstreaking artifactを生じることがある
  - 提案手法は、画素毎に木構造を用いて画像を網羅する（木構造の形は元論文を参照のこと）
  - 木構造の枝は「主方向コスト」と「副方向コスト」の2種類に分類する
  - 主方向コストの枝は、注目画素に対し斜めの4方向に伸びる枝である
  - 副方向コストの枝は、主方向コストの枝から枝分かれした、画像に対し水平または垂直に伸びる枝である
- 主方向コスト
- 副方向コスト
- 集約コスト
  - 主方向コストと副方向コストを集約する