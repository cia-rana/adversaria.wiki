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
#### The system tasks implementations (vpi/)
#### The PLI-1 compatibility library (libveriuser/)
#### The Cadence PLI module compatibility module (cadpli/)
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