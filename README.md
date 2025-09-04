# sketch_youyou

このリポジトリは、SSD1306ドライバを搭載したモノクロOLEDディスプレイ（128x32ピクセル）用のArduinoサンプルスケッチです。

## 概要
- Adafruit製SSD1306 OLEDディスプレイをI2C接続で制御します。
- さまざまな描画機能（線、矩形、円、三角形、文字、ビットマップ、スクロール、アニメーション）をデモ表示します。
- Adafruit_GFXおよびAdafruit_SSD1306ライブラリを使用しています。

## ファイル構成
- `sketch_youyou.ino` : メインのArduinoスケッチ。ディスプレイ初期化、各種描画・アニメーションのサンプル関数を含みます。

## 使用方法
1. 必要なライブラリ（Adafruit_GFX, Adafruit_SSD1306）をインストールしてください。
2. ArduinoにOLEDディスプレイを接続します（I2C: SDA, SCL）。
3. 本スケッチをArduino IDEで書き込み、実行してください。

## ライセンス
BSDライセンス（詳細はスケッチ内コメント参照）。

## 参考
- Adafruit公式ショップ: http://www.adafruit.com/category/63_98

---

### コミット文（3行要約）
1. SSD1306 OLEDディスプレイ用サンプルスケッチを追加
2. 各種描画・アニメーションデモ関数を実装
3. Adafruitライブラリを利用した初期化・表示処理

---

### 推奨リポジトリ名
**arduino-ssd1306-demo**
