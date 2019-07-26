# Voronoi Diagram & Delaunay Diagram

## メモ
- ボロノイ図↔ドロネー三角形分割→EMST→二次近似巡回セールスマン問題　と変換できるらしい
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
- Bowyer–Watson algorithm が主流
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
  - beach-line state
    - 母点を焦点とし sweep-line を準線とする放物線の組み合わせからなる波状の線を beach-line と呼ぶ
    - 放物線の交点を breakpoint と呼ぶ
    - 放物線を生成するとき、既存の放物線と新しい放物線がどこで交わるか探索しやすくするために、breakopint を作る左右の放物線の母点と breakpoint の x 座標の値をまとめてひとつの要素とし、breakpoint の x 座標の値が小さい順に並ぶようにその要素を二分探索木で管理する
  - event queue(priority queue)
    - sweep-line が次に移動する位置を管理する
    - event は _site events_ と _circle events_ の2種類ある
    - site events
      - 初期化時に母点に対応する site events を event queue を追加する
      - site events 発生後、放物線ができる
    - circle events
      - site event が発生し放物線ができたときに、その放物線と両隣の放物線（連続する3つの放物線）の焦点（母点）を通る円の頭に対応する circle events を event queue を追加する
      - circle events が発生したとき3つの放物線のうち真ん中の放物線が消え、円の中心が残り二つの放物線が構成する breakpoint となる

#### Žalik’s sweep-line algorithm
- sweep-line アルゴリズムに _legalization criterion_ （合法化基準）を追加したアルゴリズム
- 2つのポリラインで母点を覆う
- 1つは _advancing front_ と呼ばれる
- もう1つは _lower convex hull_ と呼ばれる convex hull の下部分を構成する
- アルゴリズムのメインアイディアは次の通り
  - 最初に頂点が逆時計回りになるように三角形を構成し、advancing front と lower convex hull を初期化しておく
  - 最初のm(≧3)個の点が共線性を示すかどうかで、15個の構成が考えられる。
  - sweep-line を動かしていき母点にさしかかったとき、母点から advancing front に垂線を下ろす
  - advancing front に当たったかどうかによって4つの場合（HIT, ON-EDGE, LEFT, RIGHT）が考えられる
  - HIT の場合、垂線の始点の母点をv_i、advancing front の左右の点を v_L, v_Rとすると、v_i, v_L, v_Rがなす円内に母点がある場合、その点とv_iを結び、v_iとv_L、v_iとv_Rそれぞれで advancing front を構成する
  - ここで構成された advancing front とそれに続く advancing front のなす角が π/2 以下であれば再び advancing front を更新する
  - ON-EDGE, LEFT, RIGHT の場合については元の論文を参照

#### the sweep-circle algorithm proposed by Adam et al.
- ダイアグラムに対し、いくつかのイベントポイントで有効なドロネー辺とドロネー領域を追加する
- sweep-line は中心Oの成長する円Cとする（sweep-circle）
- 母点を中心Oに近い順にソートしておく
- _site event_ と _ultimate point event_ の2つのイベントに従って処理を行う
- site event は sweep-circle が母点に到達したときに発生する
- ultimate point event は最前線の母点3つからなる円上にある中心Oから最も遠い点に sweep-circle が到達したときに発生する
- site events（ultimate point events）はダイアグラムに対しドロネー辺（ドロネー領域）を追加する
- ある円がCに含まれ、sおよびt（領域の全ての母点）を通り、内部に母点を含まないとき、辺e(s, t)（領域）が有効であるという
- Cが成長し母点sに到達したときに、sとともにドロネー三角形を構成するような最前線の母点tを探す
- 母点sを frontal edge の端とするために、二分探索木を用いる
  - frontal edge は作成されたときに木に追加され、最前ではなくなったときに木から削除される
- Oに最も近い ultimate point を探すために、Oからの距離順に ultimate point をバランス二分探索木に追加する
  - ultimate point は作成されたときに木に追加され、必要がなくなったときに木から削除される
- イベントポイントの個数は最大3n-4個
  - site events の個数がn個
  - n個の母点によりドロネー三角形を最大2n-4個作れるため、ultimate point eventsの個数も2n-4個

## 基本事項
### 外接円に点が含まれているかのチェック
多くのアルゴリズムで外接円に点が含まれているかチェック（in-circle tests）している。頂点A, B, Cが時計回りにソートされていると仮定したとき、三角形ABCの外接円に点Dが含まれているかどうかは次の行列式が正であることを示せばよい。

![det for in-circle tests](https://wikimedia.org/api/rest_v1/media/math/render/svg/9ff64b2e4384c6903ffcb17bf4ef4f95dbad0652)

## ヒープ（priority queue）

- FPGA Based Binary Heap Implementation: With an Application to Web Based Anomaly Prioritization
  - これまで Systolic Arrays Based と Shift Registers Based が提案されてきたが、スケールしにくく、要素数に比例する comparators が必要（資源量を大量に食う）だった
  - Ioannou et. al が提案した Pipelined heap はスケーラブルで、comparators も要素数に比例しないためハードウェア向き
  - Calendar queues は巨大なプライオリティセットに対処するために提案された
- An efficient FPGA priority queue implementation with application to the routing problem
  - FPGA CAD flow の routing phase （[VPR](http://docs.verilogtorouting.org/en/latest/vpr/)）を FPGA でアクセラレーションしようという内容
  - その過程でブロック RAM を用いて priority queue (FPGA QuickQ)を構築する
  - 「Bhagwan and Lin」「Chao and Uzun」「Moon, Rexford and Shin」が考えた手法もあるがこれらは少ない要素しか扱えないため、QuickQ を提案した
  - QuickQ のデータ構造はソート済みの配列のようになっている
  - 要素挿入は配列の先頭から値を比較し、挿入すべき位置にある要素と挿入する要素を交換する
  - 入れ替えられた要素は要素の挿入と同様に、挿入した位置の一つ後ろから要素を比較・交換を行う
  - 要素の取得については書かれてなかった（`data_it_o` の線はあったけど・・・）
- Dual port memory based heapsort implementation for FPGA
  - デュアルポートメモリ（BRAM など FPGA 内部にあるランダムアクセス可能なメモリ）でヒープソートを行う
  - 一つの要素に対する操作はソーターの容量によらず 2 clock で完了する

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
- A 3D Sweep Hull Algorithm for computing Convex Hulls and Delaunay Triangulation
  - https://arxiv.org/abs/1602.04707
  -  Steve Fortune's Sweep-Line algorithm、qhull (from qhull.org)、S-HullPro と 提案手法（NAW: Newton Apple Wrapper）を比較している
- S-hull: a fast radial sweep-hull routine for Delaunay triangulation
  - https://arxiv.org/abs/1604.01428
  - qhull より速いらしい
- Incremental 2D Delaunay triangulation core implementation on FPGA for surface reconstruction via high-level synthesis
  - https://ieeexplore.ieee.org/document/8247736
  - Incremental insertion algorithms を高位合成で実装してるけどイマイチ工夫が見られない
- Computing the sign or the value of the determinant of an integer matrix, a complexity survey
  - ∀x∈Zを要素に持つ行列の行列式の符号や値を計算するサーベイ
  - Õ: The symbol, pronounced soft-O, is used as a variant of big O notation that ignores logarithmic factors.
  - 2x2, 3x3 行列に特化した論文「Evaluating signs of determinants using single-precision arithmetic」
    - 高速に計算するというより、それぞれ b, b+1 bits 以内で計算するアルゴリズムが紹介されていた
- An Efficient Implementation of Fortune’s Plane-Sweep Algorithm for Voronoi Diagrams
  - http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.83.5571&rep=rep1&type=pdf
  - SPARCstation IPC 上で Fortune's algorithm を高効率で実行する方法を提案
- High-performance Pipelined Architecture for Tree-based IP lookup Engine on FPGA
  - http://halcyon.usc.edu/~pk/prasannawebsite/papers/2013/rock-RAW-2013.pdf

## 実装
- Fortune's Voronoi algorithm implemented in C++
  - http://skynet.ie/~sos/mapviewer/voronoi.php
- Fortune's algorithm implemented in JavaScript
  - https://github.com/gorhill/Javascript-Voronoi
- Implementation of Fortune's Algorithm in Processing
  - https://github.com/njanakiev/fortune-algorithm
- golaunator: Delaunay Triangulator in Go
  - https://github.com/cia-rana/golaunator

## 応用例
- Scalable Surface Reconstruction from Point Clouds with Extreme Scale and Density Diversity
  - https://arxiv.org/abs/1705.00949
  - CVPR 2017
- High-Performance and Tunable Stereo Reconstruction
  - https://arxiv.org/abs/1511.00758
  - https://ieeexplore.ieee.org/document/7487488
  - ICRA 2016