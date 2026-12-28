# NiMH充電器&測定器 (NiMH Charger & Tester) (Rev. 4)

## 概要

ニッケル水素電池を充電したり、内部抵抗や容量を測定します。

参考文献\[1\]や\[2\]の記事を参考に設計した回路となっています。


## 使用したソフトウェア

KiCad 10.0


## 回路図

[![schema](images/schema-rev4.png)](images/schema-rev4.pdf)


## 基板パターン図

![PCB pattern](images/pcb-pattern-rev4.png)


## 部品表

| Reference                 |個数|値    | 説明 |
|---------------------------|----|------|------|
|BT1                        |   1|      |[単3電池ボックス](https://akizukidenshi.com/catalog/g/g100308/)|
|BT2                        |   1|      |[単4電池ボックス](https://akizukidenshi.com/catalog/g/g102670/)|
|C1, C5, C7-C10, C13        |   7|0.1μF|MLCC, 1608M|
|C11, C12 (\*1)             |   2|0.1μF|MLCC, 1608M、温度センサー用|
|C2                         |   1|100μF|電解コンデンサー φ6.3|
|C3, C4                     |   2| 10μF|MLCC, 1608M|
|C6                         |   1| 22μF|MLCC, 2012M|
|D1                         |   1|1N5819WS|ショットキーダイオード、≧1A、SOD-323|
|D2                         |   1|1N4148WS|小信号ダイオード、SOD-323|
|D3                         |   1|[OS5REA51A5A](https://akizukidenshi.com/catalog/g/g114209/)|赤色LED (ミルキーレンズ)、充電表示LED|
|D4                         |   1|[OSG5DA51A5A](https://akizukidenshi.com/catalog/g/g114207/)|緑色LED (ミルキーレンズ)、放電表示LED|
|F1                         |   1|  0.5A|[ポリヒューズ](https://akizukidenshi.com/catalog/g/g115300/)、3216M|
|F2, F3                     |   2|  1.1A|ポリヒューズ、3216M|
|J1 (\*2)                   |   1|      |[USB Type-Cコネクター 電源供給用](https://akizukidenshi.com/catalog/g/g116438/)または、[USB Type-Cコネクター](https://akizukidenshi.com/catalog/g/g114356/)|
|J2                         |   1|      |ピンヘッダー 1x4、UPDI v2コネクター|
|J3                         |   1|      |ピンヘッダー 1x6、シリアル通信用|
|J4                         |   1|      |[ロープロファイルピンソケット](https://akizukidenshi.com/catalog/g/g100661/) 1x4、OLED接続用|
|L1                         |   1|[DFE322512F-4R7M](https://akizukidenshi.com/catalog/g/g114978/)|4.7μH、≧1.5A、3225M|
|Q1                         |   1|[MTA100N10KRI3](https://akizukidenshi.com/catalog/g/g115847/)|NchパワーMOSFET 100V 10A、TO-251|
|Q2, Q3                     |   2|AO3400A|NchパワーMOSFET、SOT-23|
|R1, R2                     |   2|5.1kΩ|1608M|
|R3, R4                     |   2|4.7kΩ|1608M|
|R5, R6 (\*1)               |   2|51kΩ 1%|1608M、温度センサー用|
|(R7) (\*5)                 |   1|  1kΩ|1608M、取り付け不要|
|R8 (\*3)                   |   1| 22kΩ|1608M、充電表示LED電流制限用 (4.7kΩ～47kΩ)|
|R9 (\*3)                   |   1| 47kΩ|1608M、放電表示LED電流制限用 (4.7kΩ～47kΩ)|
|R12, R15, R16, R19, R24, R27|  6| 10kΩ|1608M|
|R10                        |   1|33kΩ 1%|1608M、最大電圧調整用|
|R11                        |   1|10kΩ 1%|1608M、最大電圧調整用|
|R13                        |   1| 2kΩ 1%|1608M|
|R14                        |   1|18kΩ 1%|1608M|
|R17                        |   1| 1kΩ 1%|1608M|
|R18                        |   1| 3kΩ 1%|1608M|
|R20                        |   1| 100Ω|1608M|
|R21-R23, R25, R26          |   5|100kΩ|1608M|
|R_dis_sense1               |   1| 0.5Ω 1%|2W、スルーホール(DIN0614)または6332M、放電電流センス用|
|R_sense1, R_sense2 (\*4)   |   2|   1Ω 1%|1/4W、スルーホール(DIN0207)または3216M、充電電流センス用|
|R_sense3 (\*4)             |   1| 0.5Ω 1%|1/2W、6332M、充電電流センス用|
|SW1                        |   1|[DTS-63-N-V-RED](https://akizukidenshi.com/catalog/g/g103646/)|タクトスイッチ (赤色)|
|SW2                        |   1|[DTS-63-N-V-GRN](https://akizukidenshi.com/catalog/g/g103651/)|タクトスイッチ (緑色)|
|SW3                        |   1|[DTS-63-N-V-BLU](https://akizukidenshi.com/catalog/g/g103649/)|タクトスイッチ (水色)|
|TH1, TH2 (\*1)             |   2|[NCU03XH103F60RL](https://akizukidenshi.com/catalog/g/g131684/)|NTCサーミスター、1005M|
|U1                         |   1|[AVR64DD28-I/SP](https://akizukidenshi.com/catalog/g/g118314/)|AVRマイコン|
|U2, U3 (\*1)               |   2|[MCP9700BT-E/TT](https://akizukidenshi.com/catalog/g/g130948/)|温度センサーIC、SOT-23|
|(U4) (\*5)                 |   1|[TL431](https://akizukidenshi.com/catalog/g/g112018/)|シャントレギュレーター 2.495V、TO-92、取り付け不要|
|(U5) (\*5)                 |   1|TL431DBZ|シャントレギュレーター 2.495V、SOT-23、取り付け不要|
|U6                         |   1|[TPS562200](https://www.ti.com/product/ja-jp/TPS562200)|同期整流降圧コンバータ、SOT-23-6|
|U7                         |   1|[MCP6004-I/SL](https://www.microchip.com/en-us/product/mcp6004)|4回路入入出力フルスイングオペアンプ、SOIC-14|

注:
* (\*1) 温度センサーは、サーミスターかセンサーICのどちらかを選択します。C11, C12, R5, R6はサーミスターを選択した場合のみ取り付けます。
* (\*2) 電源供給用か通常コネクターかは、部品の入手状況や実装難易度を考慮してどちらかを選択します。電源供給用を選択した場合は、基板から少しはみ出す状態で取り付けることになります。通常コネクターを選択した場合は、電源供給用のランドとコネクター本体がショートしないようにポリイミドテープ等で絶縁する必要があります。
* (\*3) LEDの明るさを変えたい場合は適宜値を変更します。ここでは暗めに設定しています。
* (\*4) 1Ω 1/4Wを2本使うか、0.5Ω 1/2Wを1本使用します。例えば以下のような組み合わせが可能です。
  - 1Ω 1/4Wのスルーホール抵抗をR_sense1, R_sense2に付ける。
  - 1Ω 1/4W 3216MのSMD抵抗をR_sense1, R_sense2に付ける。
  - 0.5Ω 1/2Wのスルーホール抵抗をR_sense1に付ける。
  - 0.5Ω 1Wのスルーホール抵抗(DIN0411)をR_sense1とR_sense2の外側の穴にまたがるように付ける。
  - 0.5Ω 1W 6332MのSMD抵抗をR_sense1とR_sense2の内側のランドにまたがるように付ける。
* (\*5) R7, U4, U5は取り付け不要です。(取り付ける場合は、TL431は、U4 (TO-92パッケージ) またはU5 (SOT-23パッケージ) のどちらかを選択します。U5には、ピン配置の異なるTL432DBZも使用可能です。)


## 作成

Rev. 1  
[NiMH充電器&測定器の作成 (その1、ハードウェア編)](https://zenn.dev/k_takata/articles/nimh-charger-tester-1)を参照してください。


## 使用方法

Rev. 1  
[NiMH充電器&測定器の作成 (その2、ソフトウェア編)](https://zenn.dev/k_takata/articles/nimh-charger-tester-2)を参照してください。


## 変更履歴

### Rev. 4

Rev. 4での変更点は以下の通りです。

* 電池の電圧が下がると放電電流が少なくなる問題があったため、Q2,3をPch MOSFET (SSM3J332R)からNch MOSFET (AO3400A)に変更。これに合わせて、R22,25をプルアップからプルダウンに変更。
* 充電電流センス抵抗に6332Mサイズを使用可能にした。
* R7, U4, U5を取り付け不要に変更。

### Rev. 3

Rev. 3での変更点は以下の通りです。

* AIを使用して回路を再設計。
  - DC/DCコンバーターを使用して、充電時の電力効率を改善。
  - 電流センス抵抗の値は小さめにして、オペアンプで増幅するように変更。
  - ブリッジダイオードを使った単3単4自動判別を、Pch MOSFETによるハイサイドスイッチに変更。
  - 安全のため、電池にもリセッタブルヒューズを追加。
* スルーホール部品の大半をSMDに変更。(PCBAを考慮)
* 温度センサーにサーミスターを使えるように変更。
* いくつかの専用フットプリントを作成。
  - 電源供給用/通常版選択式USBコネクター
  - SSD1306 OLED
  - スルーホール/SMD選択式抵抗
  - 不要なネジ固定穴を削除した単3電池ボックス
* I2Cのプルアップ抵抗を10kΩから4.7kΩに変更。
* KiCadを9.0から10.0に更新。

### Rev. 2

Rev. 2での変更点は以下の通りです。

* 充放電電流を測定できるようにTP2 (Vchg)とPF0ピンを接続し、TP3 (Vdis)とPF1ピンを接続。
* ICを取り外しやすくなるようにAVRマイコンの位置を調整。
* UPDIコネクターを[AVR Programming Adapter](https://www.microchip.com/en-us/development-tool/AC31S18A)に合わせて、4pinのピンヘッダーに変更。向きも反転。
* OLEDのコネクターの位置を調整。
* ピンヘッダーやピンソケットのぐらつきが少なくなるようにドリル径を調整。
* 単3電池の "+" マークのシルクの位置がずれていたのを修正。
* ~~ブリッジダイオードをD5とD6で選択可能にした。~~
* TTLシリアル端子のピン順序(シルク)が逆になっていたのを修正。


## 完成品

充電完了後にグラフを表示している様子 (Rev. 1):  
[![完成品](https://raw.githubusercontent.com/k-takata/PCB_NiMH_Charger_Tester/master/images/graph-charge-thumb.jpg)](https://raw.githubusercontent.com/k-takata/PCB_NiMH_Charger_Tester/master/images/graph-charge.jpg)


## 参考文献

1. [トランジスタ技術SPECIAL No.135 Liイオン/鉛/NiMH蓄電池の充電&電源技術](https://www.cqpub.co.jp/hanbai/books/46/46751.htm)<br/>
   「第4章　研究！ ニッケル水素蓄電池の耐久テスト」 下間 憲行著
2. [トランジスタ技術SPECIAL No.170 教科書付き 小型バッテリ電源回路](https://www.cqpub.co.jp/trs/trsp170.htm)<br/>
   「Appendix 1　充放電回数の限界…サイクル耐久特性の実測」 下間 憲行著
3. [電池応用ハンドブック](https://www.cqpub.co.jp/hanbai/books/34/34461.htm)


## License

CC0
