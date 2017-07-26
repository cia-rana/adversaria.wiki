# Polyhedral Model
## Polyhedral Model とは
- 最適化や並列化を自動で行うフレームワーク
- プログラムを代数的に表し、最適化のための複雑な順序列を構築したり探したりする
  - Loop representation: プログラムを細粒度にするためポリトープを用いる
  - Loop transformation: ポリトープ上でアフィン変換しループを変形する
  - Dependency test: ループポリトープ上で有効な変換を行うための数学手法
  - Code generation: ループポリトープから変換を行ったコードを生成する
- 適用できるのは静的で予測可能なループの部分のみである（より一般的にデータ依存性を制御するフローに用いられる例もある）

## 参考
- [polyhedral.info](http://polyhedral.info/)
- [An Overview to Polyhedral Model - Indiana University, Computer Science](https://www.cs.indiana.edu/~achauhan/Teaching/B629/2010-Fall/StudentPresns/PolyhedralModelOverview.pdf)
- [The Polyhedral Model Is More Widely Applicable Than You Think](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.162.407&rep=rep1&type=pdf)