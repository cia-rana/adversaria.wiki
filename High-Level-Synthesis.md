# High Level Synthesis

## メモ
### Vivado HLS
- Cデザインファイルが複数ある場合や、テストベンチとそのテストベンチで使用するファイルはプロジェクト作成時に全て追加する必要がある
  - 含めていないファイルがある場合は、CおよびRTLシミュレーションでエラーになることがある

### Intel FPGA における HLS
- デザインフロー
  - Intel HLS Compiler で HDL を生成
  - Quartus Prime で HDL を FPGA 書き込み用ファイルに変換し、FPGAに書き込む
  - FPGA の 動作をチェックするために Nios II SBT でテスト用ソフトウェアを実行する

## 参考文献
- Vivado Design Suite チュートリアル - 高位合成 UG871(v2018.1) 2018年4月4日
  - https://japan.xilinx.com/support/documentation/sw_manuals_j/xilinx2018_1/ug871-vivado-high-level-synthesis-tutorial.pdf
  - v2018.2 はこちら（英語）→ https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_2/ug871-vivado-high-level-synthesis-tutorial.pdf
  - 第１章：チュートリアルの説明
  - 第２章：高位合成の概要
  - 第３章：C 検証
  - 第４章：インターフェイス合成
  - 第５章：任意精度型
  - 第６章：デザイン解析
  - 第７章：デザイン最適化
  - 第８章：RTL 検証
  - 第９章：IP インテグレーターでの HLS IP の使用
  - 第10章：Zynq AP SoC デザインでの HLS IP の使用
  - 第11章：System Generator for DSP での HLS IP の使用
- Vivado Design Suite ユーザーガイド - 高位合成 UG902(v2018.1) 2018年4月4日
  - https://japan.xilinx.com/support/documentation/sw_manuals_j/xilinx2018_1/ug902-vivado-high-level-synthesis.pdf
  - v2018.2 はこちら（英語）→ https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_2/ug902-vivado-high-level-synthesis.pdf
  - 第１章：高位合成
  - 第２章：高位合成の C ライブラリ
  - 第３章：高位合成コーディングスタイル
  - 第４章：高位合成リファレンスガイド
- Vivado HLS 最適化手法ガイド - UG871 (v2018.1) 2018年04月04日
  - https://japan.xilinx.com/support/documentation/sw_manuals_j/xilinx2018_1/ug871-vivado-high-level-synthesis-tutorial.pdf
  - v2018.1 英語版はこちら → https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_1/ug1270-vivado-hls-opt-methodology-guide.pdf
- HLS はじめてガイド - 簡易チュートリアル
  - https://www.altima.jp/members/p1-literature/1-software/1-altera/088_hls_bgnr_tutorial.cfm