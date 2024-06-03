## 1. 外形図
本体外形図  
![本体外形図](../raw/main/image/pifieldmini-main-outside.png)  
ソーラーバッテリ外形図  
![ソーラーバッテリ外形図](../raw/main/image/solarbattery-outside.png)  
ソーラーバッテリ底面図  
![ソーラーバッテリ底面図](../raw/main/image/solarbattery-bottom.png)  
外形図の画像ファイルは次のリンクからダウンロードできます。  
[本体外形図](../blob/main/image/pifieldmini-main-outside.png)  
[ソーラーバッテリ外形図](../blob/main/image/solarbattery-outside.png)  
[ソーラーバッテリ底面図](../blob/main/image/solarbattery-bottom.png)  

## 2. 本体仕様
| 項目 | 仕様 | 備考 |
| :--- | :--- | :--- |
| 寸法 | 175mm × 125mm × 100mm | 突起部を除く |
| 重量 | 0.9kg ||
| 平均消費電流（動作中） | 600mA | 電源電圧6.6V時、出荷時付属品のみでの動作 |
| 消費電流（スリープ時） | 10mA | 電源電圧6.6V時 |
| 動作温度 | -20℃  〜 60℃  | 結露なきこと |

## 3. ソーラーバッテリ仕様
| 項目 | 仕様 | 備考 |
| :--- | :--- | :--- |
| 寸法 | 99 mm x 99mm x 99mm | 突起部を除く |
| 重量 | 0.6kg | 取付金具(約0.3kg)を除く |
| 材質 | ASA ||
| 動作温度 | -20℃  〜 60℃  | 結露なきこと |
| 充放電基板 定格入力電圧 | 4.5V | 範囲 0V ～ 7V |
| 充放電基板 出力電圧範囲 | 4V ～ 8V | セル出力 |
| 充放電基板 定格出力電流 | 3A ||
| 充放電基板 最大供給電流 | 5A | セル出力 |
| 太陽電池 公称最大出力 | 1W x 5面 ||
| 太陽電池 公称電圧 | 4.95V ||
| 太陽電池 公称電流 | 0.25A ||
| 蓄電池 公称電圧 | 6.6V ||
| 蓄電池 定格容量 | 2.5Ah ||
| 保存・保管可能期間 | 最大6ヶ月 | 50%充電時。定期的な補充電が必要 |

## 4. 構成

標準品は次の製品で構成されています。  

| 名称 | 型式 | 備考 |
| :--- | :--- | :--- |
| ソーラーバッテリ | エル光源 MLK-CUBE99-SVU ||
| 防水ボックス | タカチ電機工業 SPCP131810G ||
| USB-Aプラグ対応防水ケーブルグランド | AVC FGA26-06B-SD ||
| 外部機器用防水ケーブルグランド | AVC MGB12-07B-ST ||
| 電源ユニット接続コネクタ | NJW-165-RM ||
| 電源管理モジュール slee-Pi3 | MTSLP3N00X01 ||
| 4G通信モジュール 4GPi | MT4GP100MC01 ||
| ソーラーバッテリ専用アダプタ基板 | CUBEAdaptor ||
| ラズベリーパイ | Raspberry Pi 4 Model B | 無線LAN使用時、5GHz帯の使用に注意すること |
| SDカード || 稼働環境構築済（Raspberry Pi OS）|


![本体内部レイアウト図](../raw/main/image/pifieldmini-main-inside.png)  
内部レイアウト図の画像ファイルは次のリンクからダウンロードできます。  
[本体内部レイアウト図](../blob/main/image/pifieldmini-main-inside.png)  

## 5. ソーラーバッテリ専用アダプタ基板インターフェース  

![ソーラーバッテリ専用アダプタ基板外形図](../raw/main/image/adaptor-board.png)

## CN1
ソーラーバッテリの電源を入力するためのコネクタです。  
形状は日本圧着端子製造の B2P-VH です。  
VHR-2N が嵌合します。  

## CN2
+12V出力用のコネクタです。  
形状は日本圧着端子製造の S2B-XH-A です。  
XHP-2 が嵌合します。  

## CN3
外部の I2C センサを接続するためのコネクタです。  
形状は日本圧着端子製造の S4B-ZR です。  
ZHR-4 が嵌合します。  

## CN4
USB コネクタです。  
付属の USB ケーブルを使用して、Raspberry Pi と基板上の UART IC を接続します。  

## CN11
ソーラーバッテリの UART 信号線を接続するためのコネクタです。  
形状は日本圧着端子製造の S3B-EH です。  
EHR-3 が嵌合します。  

## JP1
UART 信号線の TX の接続先を設定します。  
基板上の UART IC または Raspberry Pi の GPIO14 が選択できます。  

## JP2
UART 信号線の RX の接続先を設定します。  
基板上の UART IC または Raspberry Pi の GPIO15 が選択できます。  

## 6. マニュアル↲

Pi-field Mini のマニュアル一覧は次のリンク先から参照できます。  
[Pi-field Mini マニュアル一覧](../tree/main/manual-mini)
