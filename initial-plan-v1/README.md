# ESP32 APRS iGATE2 初期計画 v1

ESP32-P4とUSB SDRを使った受信専用APRS iGate。SDRからI/Qを取り込み、P4上でチャネル選択、FM検波、パケット復調を行い、受信結果をAPRS-ISへ転送する。LoRa APRSは差し込みモジュールで追加する。

[管理画面のHTML試作](PS-APRS-iGate_UI.html)はブラウザ単体で開ける。グラフ・受信履歴・接続状態はサンプルで、画面操作を確認するためのもの。実機制御、設定の永続保存、APRS-ISへの接続と送信はファームウェアで実装する。

## 受信系統と局設定

| 受信系統 | 初期受信設定 | APRS-IS局設定 |
|---|---|---|
| 144 MHz / 1200 bps | 144.660 MHz、Bell 202 AFSK | 144 MHzの共通設定 |
| 144 MHz / 9600 bps | 144.640 MHz、G3RUH | 144 MHzの共通設定 |
| LoRa APRS | オプション。使用するトラッカーに合わせて設定 | LoRa専用 |
| 433 MHz試験 | 初期は無効、周波数は手入力。AFSK 1200／G3RUH 9600を選択 | 433 MHz専用 |
| 1200 MHz帯試験 | 初期は無効、周波数は手入力。AFSK 1200／G3RUH 9600を選択 | 1200 MHz帯専用 |

APRS-ISの接続は局設定ごとに独立させる。各局でコールサイン、SSID（局番号）、パスコード、サーバー／ポート、設置位置の緯度・経度を設定する。同じコールサインで複数系統を運用する場合は異なる局番号を使う。初期画面案の局番号は144 MHzが10、LoRaが11、433 MHzが12、1200 MHz帯が13。コールサインと座標は未入力から始める。同じ局IDの重複設定は防ぐ。

設置位置は十進度で入力する。位置ビーコンは局ごとに有効化し、間隔とコメントを設定できる。初期は無効。位置ビーコンの送信先はAPRS-IS。

433 MHzと1200 MHz帯は、転送を切った状態で受信と復号を確認できる。試験局のAPRS-IS設定を保存し、転送を有効にした系統は、認証が通ってから実ネットワークへ転送する。LoRa未装着時はLoRaを「未装着」と表示し、SDR側は独立して動作する。

### SDR本数と割り当て

| ドングル本数 | 動作・割り当て |
|---|---|
| 1本 | 割り当てた1系統から起動・受信する。空きポートは未接続表示。 |
| 2本 | 標準構成。144.660 MHzと144.640 MHzを各1本で連続受信する。 |
| 3本 | 初号機の検証目標。144 MHzに2本、残り1本を433 MHzまたは1200 MHz帯へ割り当てる。 |
| 3本・144 MHz共用 | 144 MHzの2波を1本のI/Qから分離できれば、残り各1本で433 MHzと1200 MHz帯を同時試験できる。 |
| 4本 | 基板の拡張構成。144 MHzの2波、433 MHz、1200 MHz帯を各1本で使う。同時運用の成立は実機で判定する。 |

USBシリアルで割り当てを維持し、同じシリアルの機器ではポート位置で区別できるようにする。片側の再接続や電源入れ直しの際は、他の系統の受信と転送を継続する。

## 基板と電源

- ESP32-P4-NANOを候補とし、P4のHigh-Speedホストをキャリア上のUSB2514Bに短いUSB接続でつなぐ。有線LANとオンボードのESP32-C6を使う。
- キャリアは4層を想定する。USB-A 4口、USBポート別の電流制限付き5 Vスイッチ、電源入力保護、状態LED、差し込み式LoRa用の3.3 V SPI端子を設ける。LoRaモジュールは通信確認で装着を判定する。
- 電源入力は外部5 V / 3 Aを試作の出発点とし、P4系とドングル系に分配する。上流USBのVBUSはハブの接続検出に使い、ドングル給電はキャリアから行う。各ポート500 mAの設計枠で、4口のUSB負荷分は計2 A。P4・ハブ・LoRaを含む起動時の電圧降下と挿抜時の影響を実測する。
- 前面LEDは電源、144 MHzの1200／9600、APRS-IS、LoRaを候補とする。各ポートの状態は管理画面でも確認できるようにする。

## ファームウェアと比較方法

1. ESP-IDFのUSB HostでSDRのI/Qを連続取得する。ラズパイ比較時のI/Qレート候補は各1.008 MS/s。
2. デジタル周波数シフト、チャネルフィルタと間引き、FM検波を行う。比較点のPCMは1200 bpsが24 kS/s、9600 bpsが48 kS/s。9600側はフラットな検波出力を使用する。
3. AFSKまたはG3RUHを復調し、G3RUHはデスクランブルしてからNRZIを復号する。HDLCとAX.25を処理し、FCSが正しく転送条件を満たしたパケットを受信専用ゲートとしてAPRS-ISへ転送する。
4. 144 MHz共用では、試験候補の中心を144.600 MHzに置き、144.640 MHzと144.660 MHzを個別のデジタルチャネルへ分ける。2本構成と比較して復号率と処理負荷を確認する。
5. Raspberry Piの `rtl_fm` とDire Wolfを比較基準にする。同一録音I/Qで検波までを比較し、同一のPCM WAVをDire Wolfの `atest` とP4側のデコーダーに入力して、受信件数とフレームのバイト列を比較する。

初号機は1本での起動から、標準の2波同時受信、3本目の帯域切替、LoRa未装着時の起動、APRS-ISへの系統別の接続、片側の抜き差し、長時間受信まで確認する。433 MHzと1200 MHz帯は実信号または試験信号で周波数・アンテナ・復号を確認する。4本の同時運用は、I/Q欠落、復号負荷、電源の測定で判定する。

## 管理画面と初回設定

- ホームは系統別の状態、受信件数、最終受信、直近の受信履歴と、3・6・12時間の受信件数グラフを表示する。APRS-ISの状態は144 MHz、LoRa、433 MHz、1200 MHz帯で個別に表示する。
- 設定タブはネットワーク、144 MHz / 1200、144 MHz / 9600、LoRa、433 MHz試験、1200 MHz帯試験。受信周波数、ドングル割り当て、ゲイン、PPMなどは各系統で設定する。
- 有線LANは初回DHCP。PCから `http://ps-aprs-igate.local` またはルーターのDHCP一覧で取得IPを探す。固定IPはIPアドレス、サブネットマスク、ゲートウェイ、DNSを設定できる。
- DHCPで見つからないときは、本体のWi-Fi `PS-APRS-iGate` に直接つなぎ、初期アドレス `http://192.168.4.1` から設定する。本体Wi-FiのSSIDと管理IPは変更可能。管理画面は接続中のローカルサブネットに限り、Wi-Fiと画面のログインにパスワードを求めない。APRS-ISへの上り接続は有線LANを初期構成とする。

## 参照資料

- [Dire WolfのRaspberry Pi SDR IGate](https://github.com/wb2osz/direwolf/blob/master/doc/Raspberry-Pi-SDR-IGate.pdf)
- [国内のRaspberry Pi＋ドングル2本の運用例](https://mkusunoki.net/?p=7816)
- [Dire Wolfの1200 bps復調資料](https://github.com/wb2osz/direwolf/blob/master/doc/A-Better-APRS-Packet-Demodulator-Part-1-1200-baud.pdf)
- [Dire Wolfの9600 bps復調資料](https://github.com/wb2osz/direwolf/blob/master/doc/A-Better-APRS-Packet-Demodulator-Part-2-9600-baud.pdf)
- [Osmocomのrtl_fm](https://github.com/osmocom/rtl-sdr/blob/master/src/rtl_fm.c)
- [ESP32-P4のUSB Host仕様](https://docs.espressif.com/projects/esp-usb/en/latest/esp32p4/usb_host.html)
- [esp-rtl-sdrの4本同時I/Q取得報告](https://github.com/hardcoreerik/esp-rtl-sdr/blob/master/docs/Test_reports/FOUR_DONGLE_2560K_EXTERNAL_POWER.md)
- [USB2514B](https://www.microchip.com/en-us/product/USB2514B)
- [APRS-ISの接続仕様](https://aprs-is.net/Connecting.aspx) ・ [受信専用iGateの転送条件](https://aprs-is.net/IGateDetails.aspx)
