# Icarus Verilog まとめ
## Icarus Verilog とは
Verilog（IEEE-1364） のシミュレーションと合成を行うツール。Verilogのパーサーとネットリストのジェネレーターが含まれている。

## Icarus Verilog の構成
- cadpli
  - With the cadpli module, Icarus Verilog is able to load PLI1 applications that were compiled and linked to be dynamic loaded by Verilog-XL or NC-Verilog.
- ivlpp
  - A Verilog preprocessor that handles file inclusion and macro substitution.
- vhdlpp
  - The vhdlpp program stores libraries as directory that contain packages.
- vpi
  - For Verilog Procedural Interface.
- vvp
  - The VVP simulator takes as input source code not unlike assembly language for a conventional processor.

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