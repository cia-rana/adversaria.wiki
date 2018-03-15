# Polyhedral Model
## Polyhedral Model とは
- 最適化や並列化を自動で行うフレームワーク
- プログラムを代数的に表し、最適化のために複雑なスケジュールを構築したり探したりする
  - ___Loop representation___
    - ポリトープ（超多面体）を用いてプログラムを程よい粒度に分解する
  - ___Loop transformation___
    - ポリトープ上でアフィン変換しループを変形する
  - ___Dependency test___
    - ループポリトープ上で有効な変換を行うための数学手法
  - ___Code generation___
    - ループポリトープから「変換を行ったコード」を生成する

- 適用できるのは静的で予測可能なループ部分（SCoP: Static Control Parts）のみである
  - より一般的にデータ依存性を制御するフローに用いられる例もある

## Applications
- Program analysis
  - Dependence analysis
  - Array expansion and single assignment transformation
  - Liveness and reuse/locality analysis of array elements
  - Array region analysis and approximations
- Scheduling theory
  - Farkas lemma and multi-dimensional scheduling
  - Automatic vectorization and parallelization of nested loops
  - Link with loop transformations(interchange, fusion, retiming, etc.)
  - Loop tiling and tiling models
- Program verification
  - Computability and decidability
  - Program termination
  - Race detections
- Mapping algorithms
  - Systolic array design
  - Memory mapping with memory reuse
  - Iteration counting(WCET, Worst-Case Execution Time)
- Parallelizing compiler developments
  - Hardware synthesis
  - Automatic vectorizers/parallelizers
  - Compilation for GPUs
  - Iterative compilation
  - Binary optimizations and runtime optimizations

## 参考
- [polyhedral.info](http://polyhedral.info/)
- [An Overview to Polyhedral Model - Indiana University, Computer Science [pdf]](https://www.cs.indiana.edu/~achauhan/Teaching/B629/2010-Fall/StudentPresns/PolyhedralModelOverview.pdf)
- [The Polyhedral Model Is More Widely Applicable Than You Think [pdf]](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.162.407&rep=rep1&type=pdf)
- [Introduction to Polyhedral Compilation - SlideShare](https://www.slideshare.net/ahayashi10/introduction-to-polyhedral-compilation)
- [Homepage of Louis-Noël Pouchet](http://www.cs.colostate.edu/~pouchet/)
  - Polyhedral Compilation Foundations に関する講義資料がたくさんアップされている
- [Code Generation in the Polyhedral Model Is Easier Than You Think [pdf]](https://hal.archives-ouvertes.fr/hal-00017260/document)