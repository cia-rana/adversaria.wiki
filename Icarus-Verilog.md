# Icarus Verilog まとめ
## Icarus Verilog とは
Verilog（IEEE-1364） のシミュレーションと合成を行うツール。Verilogのパーサーとネットリストのジェネレーターが含まれている。

## Icarus Verilog の構成
### Compiler Components

#### The compiler driver (driver/)

#### The preprocessor (ivlpp/)

#### The core compiler (ivl, root directory)
#### The loadable code generators (tgt-*/)

### Runtime Components
#### The vvp runtime (vvp/)
Icarus Verilog のランタイム環境。`vvp` コマンドについてはこのディレクトリ内にあるドキュメントを参照のこと。

#### The system tasks implementations (vpi/)
VPI(PLI-2) で実装された Verilog の標準システムタスクのソースコードが用意されている。

#### The PLI-1 compatibility library (libveriuser/)
非推奨化された PLI-1 をサポートするためのディレクトリ。`vvp` ランタイムは PLI-1 を直接サポートせずに、PLI-2 を使ってそれをエミュレートする。

#### The Cadence PLI module compatibility module (cadpli/)
ある特定の状況下では Verilog-XL 用に書かれた PLI-1 のソースコードを読み込みおよび実行ができる。このディレクトリには Cadence PLI インターフェースを提供するモジュール用のソースコードが用意されている。

### The Core Compiler
`ivl` が Icarus Verilog の中で最も重要なバイナリで、Verilog のソースコードをコンパイルするコアコンパイラである。  
まずは Verilog を字句解析し、内部形式である `pform` に変換する。その後 `pform` は精緻化され `netlist` 形式に変換される。そして `netlist` はいくつかのファンクタ（最適化や任意の統合など）により、内部表現である `ivl_target` 形式に変換される。そして最後に  `ivl_target` は `ivl_target.h` 経由でコードジェネレータへと渡される。

### Lexical Analysis

### Parsing

### Elaboration

## Icarus Verilog の処理の流れ
### Preprocessing
### Parse
### Elaboration
#### Scope Elaboration
#### Netlist Elaboration
### Optimization
### Code Generation
### ATTRIBUTES

## Icarus Verilog 開発者用
[Developer Quick Start for Icarus Verilog](https://github.com/steveicarus/iverilog/blob/master/developer-quick-start.txt)

## 参考
- [Icarus Verilog - HP](http://iverilog.icarus.com/)
- [Icarus Verilog - GitHub](https://github.com/steveicarus/iverilog/)
- [The Icarus Verilog Wiki - iverilog.wikia.com](http://iverilog.wikia.com/wiki/Main_Page)