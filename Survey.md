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
- I_b -> base image, I_m -> match image
- マッチングコストは$C(**p**,d)=|R_b(p_x,y)-R_m(p_x-d,y)|$と表現する
  - ただし、$**p**=[p_x,p_y]$である。また、$R(**p**)=||{**p'** ∈ **A**(**p**) | I(**p**') < I(**p**)}||$はarea-based non-parametric rank-transformと呼ばれ、画素**p**まわりのMxMの正方形**A**(**p**)に含まれる**p**'に対し$I(**p**') < I(**p**)$であるような**p**'の数を表す（[CENSUS変換](https://gist.github.com/cia-rana/fe3b97ea46d123b71d17263230c906c5)したとき立っているビットの数、みたい）
- パスコストは
  - P_1を視差変化に対するコスト、P_2を不連続な視差に対するコストとすると、以下の式の通りである
  - ただし、
    - 第1項はマッチングコスト
    - 第2項は$**p**-**r**$画素前のパスコストのうち最小であるもの（$P_1$と$P_2$はそれぞれ視差の変化と視差の不連続な部分に対するペナルティであり、それぞれ定数と$||I(**p**)-I(**p**-**r**)||^(-1)$に比例する変数とする）
    - 第3項はパスコストの増加を抑えるマイナスのコストである

```
$$
L_r(p, d) = C(p, d) + \min[ L_r(p-r, d),
                            L_r(p-r, d-1) + P_1,
                            L_r(p-r, d+1) + P_1,
                            \min_{i}L_r(p-r, i) + P_2 ] - \min_{l}L_r(p-r, l)
$$
```

- 入力画像のそれぞれの画素に対して、集約コストが最小となるような視差dを計算することで、ベースの視差マップD_bが求められる
- D_bと同じようにD_mは求められるが、D_mはエピポーラ線に沿って行う
- 最小となる視差dが複数ある場合はuniqueness-checkを行う
- D_bとD_mの差の絶対値が1pxより大きい場合に、left/right-checkが有効である
- 後処理として、3x3 median filterを行う
- パスコストの計算は360°の8rayで行うのが好ましいが、VLSIでは並列処理やストリーム処理をするために入力画像に対し1pathでしかアクセスできないので、結果的にその1pathに対し時計回りに0°、45°、90°、135°の4rayでパスコストの計算を行う
- 4rayのパスコストの計算はバッファを設けることで可能となる
  - バッファは0°用に1つ、45°用に3つ、90°用に2つ、135°用に1つの計7つ必要である
- よって4rayの反対側のrayについては計算しない

## 汎用デジタルカメラを用いた２視点からの３次元復元
- 酒井 修二, 高橋 徹, 伊藤康一, 青木 孝文, 運天 弘樹
- 研究報告コンピュータビジョンとイメージメディア（CVIM）, 2011.

## Towards Hardware Stereoscopic 3D Reconstruction - A Real-Time FPGA Computation of the Disparity Map
- Quentin Gautier, Alexandria Shearer, Janarbek Matai, Dustin Richmond, Pingfan Meng, Ryan Kastner
- Field-Programmable Technology (FPT), 2014.

## MGM: A Significantly More Global Matching for Stereovision
- Gabriele Facciolo, Carlo de Franchis, Enric Meinhardt
- British Machine Vision Conference (BMVC), 2015
- [HP](http://dev.ipol.im/~facciolo/mgm/)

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
  - 主方向コストの枝は、画像に対し水平または垂直に伸びる枝である
  - 副方向コストの枝は、注目画素に対し斜めの4方向に伸びる枝である
- 主方向コスト
  - 注目画素の主方向（上下左右）のコストは、上下左右それぞれ1回の画像走査、つまり4回の画像走査で計算できる
  - コスト計算は動的計画法によって行う
- 副方向コスト
  - 副方向（右下、右上、左上、左下）のコストは、主方向のコストを求める際に同時に（ついでに）計算できるので、副方向のコスト計算における画像走査は0回である
  - ついでの副方向のコスト計算も動的計画法によって行う
- 集約コスト
  - 主方向コストと副方向コストを集約する
  - 主方向、副方向のコストはともに動的計画法で求めているので、あとは集約関数によって集約するだけである
  - コストを集約するまでに必要な画像走査の回数は、SGMが2回に対し提案手法は4回必要なため、計算コストが嵩むが定数倍に抑えられる
  - つまり計算量はSGMがO(2WHD)=O(WHD)に対し、提案手法はO(4WHD)=O(WHD)である
- 視差の計算
  - 視差の計算はWinner Takes All（WTA）を用いる
  - 誤差対応を削除する
    - 対象の誤りと思われる部分に削除マークをつける
  - 視差画像を適度に整え、詳細化する
    - 削除マークがつけられた領域の穴埋めを行う
    - 視差画像を等角フィッティングを用いてサブピクセル化する
    - メディアンフィルタを用いてエッジ保存平滑化を行う

## Evaluation of variants of the SGM algorithm aimed at implementation on embedded or reconfigurable devices
- Matteo Poggi, Stefano Mattoccia
- International Conference on 3D Imaging (IC3D), 2016
- 最近のSGMは min-sum Belief Propagation algorithm を用いるものが多いが、この論文ではMRFを元にSGMの計算を行っている
- Introduction
  - ステレオマッチングはローカルとグローバルな手法に大別される
  - ローカルな手法は画素毎に独立した特徴（量・点）を左右画像で比較して対応点を求める
  - グローバルな手法はたいてい画像全体に対するマルコフ確率場などのエネルギー関数（コスト関数）の最小化を行う。ただし、NP困難であるため近似手法が用いられる

## Real-time Stereo Vision FPGA Chip with Low Error Rate
- S.Park, H. Jeong
- Multimedia and Ubiquitous Engineering, International Conference on, 2007

## Monocular Dense 3D Reconstruction of a Complex Dynamic Scene from Two Perspective Frames
- Suryansh Kumar, Yuchao Dai, Hongdong Li
- ICCV, 2017

## “Maximizing Rigidity” Revisited: a Convex Programming Approach for Generic 3D Shape Reconstruction from Multiple Perspective Views
- Pan Ji, Hongdong Li, Yuchao Dai, Ian Reid
- ICCV, 2017

## PolyFit: Polygonal Surface Reconstruction from Point Clouds
- Liangliang Nan, Peter Wonka
- ICCV, 2017

## Semi-Global Matching – Motivation, Developments and Applications
- HEIKO HIRSCHMÜLLER, Oberpfaffenhofen
- Photogrammetric Week, 2011, 173-184

## A Real-Time Low-Power Stereo Vision Engine Using Semi-Global Matching
- Stefan K. Gehrig, Felix Eberli, Thomas Meyer
- Proceedings of the 7th International Conference on Computer Vision Systems: Computer Vision Systems, 2009
- 750x480/25Hz/Virtex4 FPGA

## SGM-Nets: Semi-global matching with neural networks
- Akihito Seki, Marc Pollefeys
- CVPR2017

## Hardware module for low-resource and real-time stereo vision engine using semi-global matching approach
- Lucas F. S. Cambuim, João P. F. Barbosa, Edna N. S. Barros
- https://dl.acm.org/citation.cfm?id=3109992&CFID=829578710&CFTOKEN=72376668