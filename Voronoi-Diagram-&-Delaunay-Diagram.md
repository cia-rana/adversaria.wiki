# Voronoi Diagram & Delaunay Diagram

## メモ
- ボロノイ図→ドロネー三角形分割→EMST→二次近似巡回セールスマン問題　と変換できるらしい
- "Transitions from Digital Communications to Quantum Communications" の第６章が気になる

## 単語
- Voronoi Diagram
  - Voronoi tessellation
  - Jump Flooding
- Delaunay Diagram
  - Delaunay triangulation
  - BRIO(Biased Randomized Insertion Order)
    - 空間における参照の局所性を利用するためのソーティングアルゴリズム
    - 空間インデックスの一種
    - Incremental Constructions con BRIO
      - http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.8.9689&rep=rep1&type=pdf
    - 分割統治法に基づいたヒルベルトソート
      - https://www.ipsj-kyushu.jp/page/ronbun/hinokuni/1005/6B/6B-1.pdf
    - Fast Hilbert Sort Algorithm Without Using Hilbert Indices
      - https://www.researchgate.net/publication/313074453_Fast_Hilbert_Sort_Algorithm_Without_Using_Hilbert_Indices

## ドロネー三角形分割の主要なアルゴリズム
### Divide and conquer(D&C) algorithms
- 点集合の部分集合に対して三角形分割をし、その結果をマージする
- 点集合の部分集合の要素数がある閾値を下回るまで点集合を分割する
- 部分集合に対する三角形分割のアルゴリズムは以下のアルゴリズムを用いる

### Incremental insertion algorithms
- 点をひとつづつ追加していくアルゴリズム
- 追加した点を内包する三角形を3つの三角形に分割する
- 分割した三角形が circumcircle criterion を満たすかチェックする
- 満たさない場合は辺をフリップし、新しくできた三角形に対して再び circumcircle criterion を満たすかチェックする
- 全ての三角形が circumcircle criterion を満たすまでこの操作を再帰的に繰り返す
- 点集合を内包する巨大な三角形からスタートする

### Gift-wrapping algorithms
- 単一のドロネー三角形からスタートし、次の有効なドロネー三角形を探していく
- 次の有効な三角形は、既に有効なドロネー三角形の辺を持つ三角形の中から探す

### Convex hull based algorithms
- 点集合を三次元空間上に拡張する（球に関する反転変換）
- 拡張した点集合の convex hull を求める
- convex hull の任意の2点が辺で繋がれている場合元の対応する2点も辺で繋ぐ、という操作を行うと、それらの辺はドロネー三角形分割を構成している

### Plane sweep algorithms
- 別名 sweep line algorithm
- まず初めに点集合を x 座標に関してソートする
- sweep-line で平面上を x 軸方向に 走査し、イベントポイントで止める
- 走査し終わった点の一部はドロネー三角形分割の処理が終了しているため、それらの点はメモリから解放できる
- 最後のイベントポイントを操作し終わったとき、ドロネー三角形分割の処理を終了する

#### Fortune's sweep-line algorithm
- ドロネー三角形分割に対し、いくつかのイベントポイントでドロネー三角形を追加する
- このアルゴリズムは2種類の state 集合を管理する
  - sweep-line state
    - _frontier_ と呼ばれるソート済みリスト
  - event queue(priority queue)
    - sweep-line が次に移動する位置を管理する
    - _site events_ と _circle events_ の2種類ある
    - site events は sweep-line が点に達したときに発生する
    - circle events は frontier にある3つの連続する点を通る円の頭に達したときに発生する
  - sweep-line が circle event を通過してドロネー三角形を探すとき、sweep-line のデータ構造と event queue を更新する

#### Žalik’s sweep-line algorithm
- _legalization_ を元にしたアルゴリズム

#### the sweep-circle algorithm proposed by Adam et. atl.
- ダイアグラムに対し、いくつかのイベントポイントで有効なドロネー辺とドロネー領域を追加する

## 参考文献
- Delaunay Triangulation using Parallel Incremental Extrapolation on GPUs
  - https://wwwmpa.mpa-garching.mpg.de/~dnelson/ArepoCUDA/
- ボロノイ図の作成 - Blogopolisから学ぶ計算幾何
  - http://gihyo.jp/dev/serial/01/geometry/0011
- ボロノイ図 - 計算幾何学 Computational Geometry
  - http://i-health.u-aizu.ac.jp/CompuGeo/2017/handouts/chapter4/Chapter4H2.pdf
- GPUでボロノイ図を描画する : WebGLを用いてスムーズに描画できる高速アルゴリズム - POSTD
  - https://postd.cc/voronoi-diagrams/
  - 元ネタ: Jump Flooding in GPU with Applications to Voronoi Diagram and Distance Transform
    - https://www.comp.nus.edu.sg/~tants/jfa/i3d06.pdf
- Parallel mesh generation - wikipedia
  - https://en.wikipedia.org/wiki/Parallel_mesh_generation
- Centroidal Voronoi tessellation
  - https://en.wikipedia.org/wiki/Centroidal_Voronoi_tessellation
- ドロネー三角形分割 - SlideShare
  - https://www.slideshare.net/Kinokkory/ss-25736696
- On recent advances in 2D Constrained Delaunay triangulation algorithms
  - https://arxiv.org/abs/1707.05949
- A parallel GPU-based algorithm for Delaunay edge-flips
  - http://swp.dcc.uchile.cl/TR/2011/TR_DCC-20110315-003.pdf
  - なんかよく参考にされている
- Streaming Computation of Delaunay Triangulations
  - https://www.cs.unc.edu/~isenburg/papers/ilss-scdt-06.pdf
  - https://people.eecs.berkeley.edu/~jrs/papers/dtstalk.pdf
  - アウトプットは Streaming Mesh という形式らしい https://www.cs.unc.edu/~isenburg/papers/il-sm-05.pdf
- Delaunay Tessellations and Voronoi Diagrams in CGAL
  - https://hal.inria.fr/hal-01421021/file/jigsaw.pdf
- Hardware-Efficient Prediction-Correction-Based Generalized-Voronoi-Diagram Construction and FPGA Implementation
- COMPUTING CONSTRAINED DELAUNAY TRIANGULATIONS
  - http://www.geom.uiuc.edu/~samuelp/del_project.html
  - Guibas と Stolfi によって提案された分割統治に基づくドロネー三角形分割
- ParaStream: A parallel streaming Delaunay triangulation algorithm for LiDAR points on multicore architectures
  - https://www.sciencedirect.com/science/article/pii/S0098300411000598
  - http://www.pointclouds.nl/docs/10_Parallel%20streaming%20TIN_guanxuefeng%20v3.pdf

## 応用例
- Scalable Surface Reconstruction from Point Clouds with Extreme Scale and Density Diversity
  - https://arxiv.org/abs/1705.00949
  - CVPR 2017
- High-Performance and Tunable Stereo Reconstruction
  - https://arxiv.org/abs/1511.00758
  - https://ieeexplore.ieee.org/document/7487488
  - ICRA 2016