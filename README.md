# Rigmanager Assist

[English](README.en.md) | 日本語

KEMPER Profiler のギター音作りを自動で支援する Windows 用アプリケーションです。基準となる音（リファレンス）と、DI をリアンプして戻ってきた音を聴き比べながら、Rig Manager を自動操作してアンプ／キャビネット／エフェクトのパラメーターを調整し、基準音に近づけていきます。

操作は Rig Manager の画面操作（マウス自動操作と画面読み取り）だけで行います。MIDI は使いません。

画面表示は日本語／English を設定画面から切り替えられます（ログも含めて切り替わります）。

*Rigmanager Assist automatically operates Rig Manager while listening to a reference track and your reamped DI return, adjusting amp / cabinet / effect parameters to get closer to the reference tone. The UI and logs can be switched between Japanese and English in the settings tab.*

## 主な機能

### 土台ランキング（アンプ＋キャビネット組み合わせのランキング）

音作りの土台になる「アンプ（リグ）×キャビネット」の組み合わせを、測定スコアでランキング表示します。

- 土台判定（基準音の分析からキャビネット調整まで）を実行するたびに、リグ名・キャビネット名・総合スコアがランキングに記録されます
- 総合スコアは、アンプ調整とキャビネット調整の終了スコアの平均です。類似度だけでなく、歪みの粒の近さも加味してキャビネットを選定します
- フォルダを指定すれば、その範囲のリグ／キャビネットを自動で聴き比べて、基準音に近い組み合わせを探します
- ランキングは保存されるので、候補を変えて何度も判定しながら、どの組み合わせが一番基準音に近いかを後から比較できます。最終的にどれを本命にするかは、耳で決めてください

「どのアンプとキャビネットの組み合わせが、この曲に一番近いのか」を、勘ではなく測定と耳の両方で詰めていけるのがこのソフトの核です。

### その他

- バッキング／リード／クリーンの3モードで、空間系エフェクトの効き具合の方向付けが変わります
- ドライブ／EQ／コーラス／フェイザー／フランジャー／ディレイ／リバーブを自動選定・調整します。採用基準に届かない候補は、調整した状態でバイパス待機させるので、有効化するかどうかは自分で決められます
- 座標チェック機能で、自分の画面環境に合わせて操作座標を確認・登録し直せます

## ダウンロード

[**Releases ページ**](https://github.com/freemanmusic/rigmanager-assist/releases/tag/v1.1.29) から最新版をダウンロードしてください。

- **Rigmanager.Assist.v1.1.29.Setup.exe** — インストーラー。必要なものがすべて入っています。この1つで導入が完了します
- **auto-rig-user-manual.pdf** — 取扱説明書（PDF・日本語）
- **auto-rig-user-manual-en.pdf** — 取扱説明書（PDF・英語）

## 動作環境

- Windows 11
- DAW（基準音の再生とリアンプ録音に使用）
- Rig Manager 4.3.20（開発者の1環境で動作確認済み）
- KEMPER Profiler（Rack / Head / Stage、PROFILER OS 14.2.4）
- オーディオインターフェース

Python はインストーラーに同梱されているため、事前のインストールは不要です（未導入の場合は自動で導入されます）。インストールはオフラインでも可能です。

推奨ディスプレイ環境： 解像度 1920×1080、Windows の拡大率 100%、Rig Manager を最大化。

## インストール

1. `Rigmanager.Assist.v1.1.29.Setup.exe` をダブルクリックします
2. 画面の指示に従って進めると、アプリ本体と必要なパッケージが自動で導入され、デスクトップとスタートメニューにショートカット「Rigmanager Assist」が作られます（管理者権限は不要です）
3. 以後の起動はショートカットから行います

詳しい使い方は、Releases ページに添付の取扱説明書（PDF）をご覧ください。

## 注意

- アプリはリグを自動保存しません。完了後、気に入った音は Rig Manager で手動保存してください。その際、右下の **Replace Rig は絶対に押さないでください**（元のリグを上書きしてしまいます）
- 実行中はマウスとキーボードに触らないでください（アプリが Rig Manager を自動操作しています）
- ワウ／コンプレッサー／ノイズゲート／ピッチシフターは、アプリでは挿入・自動調整を行いません

## サポートについて

本ソフトウェアは無償で公開しています。無保証・ノンサポートです。
動作環境（Windows 11 / Rig Manager 4.3.20（開発者の1環境で動作確認済み） / PROFILER OS 14.2.4 / KEMPER Profiler 等）をご確認の上、自己責任でご利用ください。
Rig Manager のアップデート等により動作しなくなる場合があります。

---

Rigmanager Assist — Powered by freeman music
