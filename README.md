# Rigmanager Assist

KEMPER Profiler のギター音作りを自動で支援する Windows 用アプリケーションです。基準となる音（リファレンス）と、DI をリアンプして戻ってきた音を聴き比べながら、Rig Manager を自動操作してアンプ／キャビネット／エフェクトのパラメーターを調整し、基準音に近づけていきます。

操作は Rig Manager の画面操作（マウス自動操作と画面読み取り）だけで行います。MIDI は使いません。

## ダウンロード

[**Releases ページ**](https://github.com/freemanmusic/rigmanager-assist/releases) から最新版をダウンロードしてください。

- **Rigmanager Assist v1.0.0 Setup.exe** — インストーラー。必要なものがすべて入っています。この1つで導入が完了します
- **auto-rig-user-manual.pdf** — 取扱説明書（PDF）

## 動作環境

- Windows 11
- DAW（基準音の再生とリアンプ録音に使用）
- Rig Manager 4.3.13
- KEMPER Profiler（Rack / Head / Stage）
- オーディオインターフェース

Python はインストーラーに同梱されているため、事前のインストールは不要です（未導入の場合は自動で導入されます）。インストールはオフラインでも可能です。

推奨ディスプレイ環境： 解像度 1920×1080、Windows の拡大率 100%、Rig Manager を最大化。

## インストール

1. `Rigmanager Assist v1.0.0 Setup.exe` をダブルクリックします
2. 画面の指示に従って進めると、アプリ本体と必要なパッケージが自動で導入され、デスクトップとスタートメニューにショートカット「Rigmanager Assist」が作られます（管理者権限は不要です）
3. 以後の起動はショートカットから行います

詳しい使い方は、Releases ページに添付の取扱説明書（PDF）をご覧ください。

## 注意

- アプリはリグを自動保存しません。完了後、気に入った音は Rig Manager で手動保存してください。その際、右下の **Replace Rig は絶対に押さないでください**（元のリグを上書きしてしまいます）
- 実行中はマウスとキーボードに触らないでください（アプリが Rig Manager を自動操作しています）
- ワウ／コンプレッサー／ノイズゲート／ピッチシフターは、アプリでは挿入・自動調整を行いません

## サポートについて

本ソフトウェアは無償で公開しています。無保証・ノンサポートです。
動作環境（Windows 11 / Rig Manager 4.3.13 / KEMPER Profiler 等）をご確認の上、自己責任でご利用ください。
Rig Manager のアップデート等により動作しなくなる場合があります。

---

Rigmanager Assist — Powered by freeman music
