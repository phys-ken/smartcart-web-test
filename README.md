# Smart Cart ブラウザ接続テスト

PASCO Smart Cart（ME-1240）に Web Bluetooth で直接つなぎ、サンプリングの速さ（ポーリングと連続送信）を確かめるための試験ページです。

- 使えるブラウザ：PC・Chromebook・Android の Chrome / Edge。iPad では Safari・Chrome とも Web Bluetooth に対応していないため、Bluefy などの対応ブラウザが必要です。
- 測定データは端末の中だけで処理し、外部には送りません。外部のライブラリや CDN も使っていません。

## 通信の仕組みの出典

- PASCO scientific の pasco_python（UUID の規則、1 回読む命令、Smart Cart のデータの形と換算係数）
- それを Web Bluetooth に移したオープンソース実装の解析記録（連続送信の開始・停止・確認信号）

本ページは PASCO scientific とは関係がなく、PASCO の承認を受けたものではありません。

## 免責

THIS SOURCE CODE IS PROVIDED "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES ARISING IN ANY WAY OUT OF THE USE OF THIS SOURCE CODE.
