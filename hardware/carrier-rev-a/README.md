# ESP32-APRS-iGATE2 キャリア基板 Rev A

KiCad 10.0.8で確認した回路図と部品配置案です。キャリア基板は100 × 95 mm、4層です。フォルダーごと展開し、`ESP32-APRS-iGATE2-Carrier.kicad_pro` を開きます。専用シンボルとフットプリントは同じフォルダー内にあります。

## 実装と接続

| 基板上の部品 | 接続 |
| --- | --- |
| J1・J2 | Waveshare ESP32-P4-NANOのP1・P2用。キャリア側は各2列13ピン、2.54 mmピッチのメスソケット。P4側のオスピンは下向きで差し込み、M2.5スペーサーで支持する。 |
| J3・JP1 | 安定化5 Vの電源入力。J3の1番が+5 V、2番がGND。JP1を短絡するとキャリアからP4へ給電する。P4をUSB-Cから別給電する場合は、先にJP1を外す。 |
| J4 | オプションのAdafruit RFM96W 433 MHzブレークアウト（製品番号3073）用。キャリア側は1列9ピン、2.54 mmピッチのメスソケット。基板の `VIN` 表示にモジュールのVINを合わせる。LoRaを使わない場合は空けておける。 |
| J5 | ハブ上流のUSB Micro-B。P4基板のUSB-A High-Speedホストから短いUSB-A→Micro-Bデータケーブルで接続する。上流VBUSはハブの接続検出とESD保護に使う。 |
| J6～J9 | SDR用USB-A 4口。USB2514Bのセルフパワー構成で、各口の5 VをTPS2553で個別に制御・電流制限する。SDRは1本から挿せる。初号機の動作確認は1本から3本へ進め、4本同時の受信は別途確認する。 |
| D1～D5 | 電源、144 MHz / 1200、144 MHz / 9600、APRS-IS、LoRa。電源LEDは5 V直結（電流制限抵抗経由）。残りはP4のGPIOで制御する。 |

### LoRa J4のピン割り当て

| J4 | モジュール側 | 接続先 |
| --- | --- | --- |
| 1 | VIN | キャリアの+5 V。モジュール基板内で3.3 Vに変換する。 |
| 2 | GND | 共通GND |
| 3 | EN | 開放。モジュール基板のプルアップを使う。 |
| 4 | G0 | P4 GPIO32（割り込み） |
| 5 | SCK | P4 GPIO20 |
| 6 | MISO | P4 GPIO21 |
| 7 | MOSI | P4 GPIO22 |
| 8 | CS | P4 GPIO23 |
| 9 | RST | P4 GPIO33 |

ステータスLEDのGPIOは1200が53、9600が47、APRS-ISが48、LoRaが46。いずれもHighで点灯する。

## 検証結果と次工程

- ERCの指摘0件、配置段階のDRC違反0件、回路図とPCBの不一致0件。配線・銅箔ベタは未作成で、接続待ちの項目は240件。
- P4の外形と取付穴はメーカー図を参照した。ソケット間45.00 mmと外形からのピン位置は推定寸法。配線前にP4とLoRaを1:1出力に載せ、ピン1の向き、ソケット位置、取付穴、USBの抜き差しを照合する。P4のオスヘッダが上向きに実装済みの個体は、下面に十分な差し込み長を確保できるヘッダ構成を選び、スペーサー高さを合わせる。
- USB差動ペアは製造先の4層スタックアップに合わせて90 Ωを目標に配線する。プロジェクトの差動幅・間隔は仮値。連続したGNDリターンを取り、P4のC6アンテナ下に設けた銅箔キープアウトを維持する。
- USBは各口500 mAを設計目標とする。外部5 V / 3 Aを試験の起点に、P4とSDRの起動時電流、複数口同時負荷、挿抜時の電圧降下、ポート別電流制限を実測する。F1の定格と5 V経路の配線を測定結果に合わせる。

## 参照資料

- [Waveshare ESP32-P4-NANO ピン配置・寸法](https://docs.waveshare.com/ESP32-P4-NANO)
- [Waveshare ESP32-P4-NANO 回路図](https://files.waveshare.com/wiki/ESP32-P4-NANO/ESP32-P4-NANO-schematic.pdf)
- [Microchip USB2514B ハードウェア設計チェックリスト](https://ww1.microchip.com/downloads/aemDocuments/documents/UNG/ProductDocuments/DesignChecklist/USB2514B-Hardware-Design-Checklist-DS00004541.pdf)
- [Microchip USB2514B データシート](https://ww1.microchip.com/downloads/en/DeviceDoc/USB251xB-xBi-Data-Sheet-DS00001692D.pdf)
- [TI TPS2553 データシート](https://www.ti.com/lit/ds/symlink/tps2553.pdf)
- [Adafruit RFM96W 433 MHz ブレークアウト](https://www.adafruit.com/product/3073)
