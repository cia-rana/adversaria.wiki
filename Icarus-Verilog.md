# Icarus Verilog まとめ
## Icarus Verilog とは
Verilog（IEEE-1364） のシミュレーションと合成を行うツール。Verilogのパーサーとネットリストのジェネレーターが含まれている。

## Icarus Verilog の構成
### Compiler Components
#### The compiler driver (driver/)
#### The preprocessor (ivlpp/)
#### The core compiler (root directory)
#### The loadable code generators (tgt-*/)
### Runtime Components
#### The vvp runtime (vvp/)
#### The system tasks implementations (vpi/)
#### The PLI-1 compatibility library (libveriuser/)
#### The Cadence PLI module compatibility module (cadpli/)
### The Core Compiler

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