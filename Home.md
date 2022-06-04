## 動作確認済みのUSB-Ethernetアダプタ
- Amazon イーサネットアダプタ(Realtek RTL8152)
  - microUSB端子が比較的小さく、ATOM Cam 2のハウジングに繋ぐための加工が容易です。（少し削らないと入りません）
  - microUSB電源を接続することも、PoEスプリッタで電源供給することもできます。

![atomcam2-amazonether](https://user-images.githubusercontent.com/46466769/172000633-759ca6f7-38bf-4fda-953a-6e6157103b6e.jpg)

- Buffaro LUA3-U2-ATX (ASIX AX88772)
  - 電源供給のため、PoEスプリッタとの併用が必須です。

- 変換名人 USB2-LAN (ASIX AX88772B)
  - 電源供給のため、PoEスプリッタとの併用が必須です。

## 有線LAN環境での初期セットアップ（検証中）
初期セットアップからATOM Cam 2は有線LANのみで動作します。
1. ATOM Cam 2に本atomcam_toolsを展開したSDカードを挿入し有線LANアダプタを繋いだ同一LANネットワーク上に、設定用スマートフォンを無線LANで接続します。
2. 設定用スマートフォンのアプリの指示に従い、ATOM Cam 2の電源を投入してリセットします。
3. 「接続待ちです」の状態で、設定用スマートフォンのアプリからQRコードを読み込ませます。この際、生成するQRコードは架空のWi-Fi接続情報を元にしていても問題ありません。
4. QRコードが読み込まれたら、セットアップ完了です。


