# Icarus Verilog まとめ
## Icarus Verilog とは
Verilog（IEEE-1364） のシミュレーションと合成を行うツール。Verilogのパーサーとネットリストのジェネレーターが含まれている。

## Icarus Verilog の構成

### Compiler Components
#### The compiler driver (driver/)
`iverilog` としてインストールされるバイナリ。このプログラムはコマンドライン引数を取り、コンパイルに必要なサブコマンドを順に実行する。

#### The preprocessor (ivlpp/)
Verilog のプリプロセッサ。Icarus Verilog では、`` `define ``, `` `include ``, `` `ifdef `` などのコンパイラディレクティブは外部のプログラムに実装されている。`ivlpp` ディレクトリにはこのプログラムのソースコードが用意されている。

#### The core compiler (ivl, root directory)
`ivl` は Icarus Verilog における Verilog のコンパイル処理に必要なほぼ全ての処理を行うコアプログラムである（ランタイムではない）。

#### The loadable code generators (tgt-*/)
字句解析および意味解析が終わった後、ロード可能なコードジェネレータを使って Icarus Verilog でサポートされたターゲット用のコードを生成する。`tgt-*` ディレクトリ群には Icarus Verilog がバンドルされたコードジェネレータのソースコードがターゲット毎に用意されている。特に `tgt-vvp` ディレクトリには `vvp` ランタイム用のコードジェネレータが含まれている。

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
字句解析と構文解析では `flex`、`gperf`、`bison` が使われる。`flex` は字句解析器であり、字句解析のフェイズにおいて `lexor.lex` ファイルに記述されたルールに従いソースコード内のトークンを認識する。字句解析器は、外部のプリプロセッサで扱いきれなかったコンパイラディレクティブも処理する。字句解析器は `gperf` が生成されたキーワードテーブルである `lexor_keywords.gperf` を使用する。このテーブルにより、字句解析器はサイズの大きなキーワードを含む入力語がないか効率的にチェックすることが可能となる。

### Parsing
`bison` に `parse.y` を入力することでパーサーを生成できる。そのパーサーは `parse*.h`、`parse*.cc`、`pform.h`、`pform.cc` に記述された関数を用いて入力されたトークンのストリームから `pfrom` を生成する。`pform` は `decorated parse tree` と呼ばれるコンパイラライターのことである。

`pform` 自体は `PScore.h`、`Module.h`、`PGenerate.h`、`Statement.h`、`PExpr.h` といったヘッダーファイルにクラスとして記述されている。そのクラスはそれぞれのヘッダーファイル名と類似した C++ ファイルに実装されている。

### Elaboration
精緻化は `pform` を `netlist` へと変換する。精緻化は概念的には `scope elaboration`、`parameter overrides and defparam propagation`、`signal elaboration`、`statement and expression elaboration` の4つに分割される。

`scope elaboration`、`parameter overrides and defparm propagation` と概念的には分かれているが、実のところその境界は曖昧である。
`scope elaboration` は `pform` からデザインの全てのスコープを抽出しインスタンス化する。新しいスコープは、ユーザー定義のタスクや関数、名前付きブロックを用いて（ルートインスタンスから始まる）モジュールのインスタンス化によって作られ、スキームを生成する。`scope elaboration` に関するメソッドは `elab_scope.cc` ソースファイルに実装されている。

`elaborate.cc` ソースファイルは、ルートスコープ用の `elaborate_scope` を呼び処理を開始するイニシャルコールが記述されている。特に 
ソースコードの末尾付近にある `elaborate` 関数に注視する。`Design::make_root_scope` の呼び出しにより最初のルートスコープが作られ、その生成と `elaborate_root_scope_t work items` のエンキューにより `scope elaboration work list` が準備される。

混ざり合った `work list` は、パラメータをオーバーライドし評価する `Design::run_defparams` や `Design::evaluate_parameters` メソッドを呼ぶ `defparm work items` である。パラメータの正確な値は、スキームやインスタンスアレーなどが作るスコープに影響を与えるかもしれず、そのとき作られたスコープがオーバーライドや評価が必要な新しいパラメータを作るので、パラメータのオーバーライドや評価は `scope elaboration` が混ざっていなければならない。

## Icarus Verilog の処理の流れ
Icarus Verilog は Verilog（＋エクステンション）を読み込み内部的な `netlist` を生成するパーサーを含んでいる。`netlist` はデザインをより最適で実用的な形式に変換する様々な処理工程に通され、そして最終成果物を生成するコードジェネレータに通される。処理工程とコードジェネレータはコマンドラインで切り替えることができる。

### Preprocessing
前処理を行う `ivlpp` というプログラムがある。このプログラムは `` `include `` や `` `difine `` などのディレクティブを等価だがディレクティブを含まない形に変換する処理を実装している。その処理結果は行番号ディレクティブを含む単一のファイルなので、コンパイラは結入力ファイルを1度見るだけで済むようになる。詳しくは `ivlpp/ivlpp.txt` を参照のこと。

### Parse
Verilog コンパイラは Verilog のソースコードをパースするところから始める。パースした結果は `pform` のモジュールオブジェクトのリストである。`pform`（`pform.h` を参照）はコンパイル過程のほぼ全てを直接反映している。それらは参照にぶら下がっているかもしれないが、どのモジュールがルートなのかはまだはっきりとは分からない。

`ivl` サブコマンドを `-P <path>` フラグを付けて実行することで、最終的な `pform` を人間が読みやすい形式に変換することができ、それを
 `<path>` で指定したファイルにダンプできる。

### Elaboration
このフェーズでは `pform` を取り、`netlist` を生成する。`driver` は精緻化するためにルートモジュールを選択すると、参照解決し、デザインの `netlist` を形成するためにインスタンス化を拡張する（`netlist.txt` を参照）。最後の意味検査は精緻化するあいだ行われ、いくつかの簡単な最適化が行われる。`netlist` はゲートや配線などの全ての振る舞い記述を含む。

`elaborate()` 関数は精緻化を行う。

コンパイラを `-N <path>` フラグを付けて実行することで、精緻化／最適化された最終成果物を人間が読みやすい形式に変換することができ、もし精緻化に成功した場合、最終的な（つまり最適化後でコード生成前） `netlist` はそれを `<path>` で指定したファイルにダンプできる。

精緻化は「スコープ／パラメータ精緻化」と「構造化／振る舞い精緻化」の２つの工程に分けて実行される。

#### Scope Elaboration
この工程ではスコープとパラメータを探すために `pform` を走査する。`NetScope` オブジェクトツリーが構築され、ルート `NetScope` オブジェクトによって表現されるルートモジュールを用いてデザインオブジェクト内に位置づけられる。`elab_scope.cc` ファイルはこの工程を扱うためのコードのほとんどを含んでいる。

`scope elaboration` の最後（`pform` が走査された後）は `scope elaboration` のあいだに集められた `defparam` 割り当てを指し示すための `NetScope` ツリーの走査を含んでいる。このときに `defparam` オーバーライドがパラメータに適用される。

#### Netlist Elaboration
スコープとパラメータが生成され、`NetScope` ツリーが完全に構築された後、再び `pform` を読み込み、構造化／振る舞い `netlist` を生成する。パラメータはここで精緻化および評価され、コード生成の定数全てがローカルで知られ、`pform` を単に通ることで `netlist` が生成される。

### Optimization
これはターゲットテクノロジによらない最適化を行う処理過程のコレクションである。いくつかの便利な変換の例を挙げる。

- 意味のない回路を削除（eliminate null effect circuitry）
- 組合わせ削減（combinational reduction）
- 定数反映（constant propagation）

実際に関数を実行するためには `ivl` のコマンドラインで `-F` フラグを明示する。

### Code Generation
この工程ではデザインの `netlist` 用いてコードジェネレータを動作させる（`target.h` を参照）。これはテクノロジに合わせてデザインを変換する機構が必要である。

`Design` クラスの `emit()` メソッドがこの工程を行う。

ユーザーはコマンドライン上で `-t` フラグでターゲットコードジェネレータを指定する。

### ATTRIBUTES

## Icarus Verilog 開発者用
[Developer Quick Start for Icarus Verilog](https://github.com/steveicarus/iverilog/blob/master/developer-quick-start.txt)

## 参考
- [Icarus Verilog - HP](http://iverilog.icarus.com/)
- [Icarus Verilog - GitHub](https://github.com/steveicarus/iverilog/)
- [The Icarus Verilog Wiki - iverilog.wikia.com](http://iverilog.wikia.com/wiki/Main_Page)
- [Nicarus: A Distributed Verilog Compiler[pdf]](https://www.cs.mcgill.ca/~carl/nicarus.pdf)