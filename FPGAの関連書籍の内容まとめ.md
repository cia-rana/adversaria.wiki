FPGA関連書籍を読んで，内容をまとめる

## ARM Cortex-A9x2! ZynqでワンチップLinux on FPGA

Zynqの使い方についていろいろ載ってる．

- 鈴木 量三朗, 片岡 啓明
- CQ出版社

<br>

- ZenqのARMでLinuxを起動して様々なLinuxコマンドを操作
- ISE Design Suiteをインストール，操作
    - Xilinx Platform Studio(XPS)でZynqに対しバスやIPコアなどハードウェア部分を構築
    - Xilinx SDKでZynq上で動くソフトをC/C++でプログラムしコンパイルする
    - PlanAheadでシステム全体の設計をする．XPSのハードとSDKのソフトを橋渡しする
- VivadoでIPコアを用いたシステムの設計やI/Oの設定を行う
- Xylon社のリファレンス・デザインを使う
- Linuxのカスタマイズを行う
- GPIOの追加
- AXIバスの動きを見る
- IPIFでオリジナルIPコアを接続する
- IDCT（Inverse Discrete Cosine Transform）のハードウェア化とAXIバスへの接続

## FPGAの構成と原理

FPGA全体を俯瞰する書籍．

- 天野英晴
- オーム社

<br>

- 論理回路の復習
- FPGAの歴史や，現在FPGAの構成としてデファクトスタンダードとなっているアイランドスタイルFPGAが詳しく載ってる
- HDLから論理合成，配置配線，ビットストリームに変換する設計フロー，およびそこで使われる技術の説明
- パイプライン，シストリックアレイ，ストリーム処理，データフローマシンなどハードウェアアルゴリズムの説明
- FPGAの応用ページ多数
- 2016年以降のについて，研究段階の新アーキテクチャやデバイスなど

<br>

- [ホームページ](http://shop.ohmsha.co.jp/shopdetail/000000004588/)
- [著者サポートページ](http://am.ics.keio.ac.jp/wp/fpga/)

## リコンフィギャラブルシステム

"FPGAの構成と原理"の前身となった書籍．

- 末吉 敏則, 天野 英晴
- オーム社

<br>

- "FPGAの構成と原理"には載っていないシストリックアレイを用いたアルゴリズムがいくつか載ってる

## LSI/FPGAの回路アーキテクチャ設計法 - アルゴリズムの高性能ハードウェア化

- 森岡 澄夫
- CQ出版社

## デジタル回路設計とコンピュータアーキテクチャ[ARM版]

- Sarah L. Harris, David Money Harris, 天野 英晴，ほか
- エスアイビー・アクセス

## Architectures for Computer Vision: From Algorithm to Chip with Verilog

- Hong Jeong
- Wiley
- 2014

## Design for Embedded Image Processing on FPGAs

- Donald G
- Wiley
- 2011

## Parallel Programming for FPGAs

- http://kastner.ucsd.edu/hlsbook/
- 本じゃないけど