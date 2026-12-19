# HELM-FLEET-VIEW

**Codex と Claude Code のエージェントを、ひとつの画面で。** どの担当が動いていて、誰がその完了を待っているのか。ターミナルを切り替えずに、依頼のつながりを追えるデスクトップモニターです。

**MH Studio · Windows · macOS · Linux · 無料** · [English](README.md)

![ORRERYで見るエージェントの関係と稼働一覧](images/ORRERY.png)

*ORRERY｜左側の UI は待機中。その先の CSS が作業を続けています。掲載画面はすべて架空のデータを使っています。*

開発を応援したい方は、MH Studio にコーヒーを一杯ごちそうしていただけるとうれしいです。支援は任意で、ダウンロードやご利用に必要ありません。

<a href="https://ko-fi.com/pinoerumo"><img src="https://storage.ko-fi.com/cdn/kofi2.png" height="40" alt="Ko-fi で MH Studio の開発を応援する"></a>

## ダウンロード · v1.0.0

| 対応環境 | ダウンロード | 起動方法 |
| --- | --- | --- |
| Windows x64 | [ポータブル版（ZIP）](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-Windows-x64.zip) | 「すべて展開」後、`FleetView.exe` を起動します。 |
| macOS 11 以降 · Appleシリコン・Intel | [ユニバーサル版（ZIP）](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-macOS-universal.zip) | 展開して `HELM-FLEET-VIEW.app` を開きます。 |
| Ubuntu x86_64 | [インストーラー（.deb）](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/helm-fleet-view_1.0.0_amd64.deb) | インストール後、アプリ一覧から **HELM-FLEET-VIEW** を開きます。 |
| Linux x86_64 | [ポータブル版（.tar.gz）](https://github.com/pinoerumo/HELM-FLEET-VIEW/releases/download/v1.0.0/HELM-FLEET-VIEW-1.0.0-Linux-x86_64.tar.gz) | 展開して `FleetView/FleetView` を起動します。 |

**ダウンロード・起動時の注意**

- **Windows：** 実行ファイルは未署名です。実機確認ではダウンロード時に警告が出ましたが、起動時には出ませんでした。Windows 側のセッションを自動検出します。WSL 内の記録は自動検出しません。
- **Mac：** Developer ID 署名と Apple の公証は受けていません。M1・macOS 13.2 では初回起動時に警告が出ました。Intel 版も同梱していますが、Intel 実機では未確認です。
- **Linux：** Ubuntu 24.04 相当の X11 / XWayland 環境向けです。ほかのディストリビューションでは追加のライブラリが必要な場合があります。

Codex と Claude Code はどちらか一方だけでも使えます。ビューアー用のアカウントや API キーは不要です。GitHub が自動生成する **Source code** は紹介ページのファイルで、アプリ本体は含みません。

## 作業の流れを見る

- **誰が待っている？** セッション名を選ぶと盤面を絞り込めます。担当を選ぶと直近の活動が開き、**0** で全セッション表示に戻せます。
- **どの作業でトークンを使った？** **S** で統計を開き、トークンの一覧から担当、作業の順に選択。実処理とキャッシュ読込を分けて確認できます。ポイントは推定値で、請求額ではありません。
- **中心をひとつにまとめたい？** 設定の「接続元」で **HELM** をオンにします。変わるのは見え方だけで、エージェントの動作には影響しません。

![担当ごとのトークン使用量とキャッシュ読込](images/tokens.png)

## 見た目を選ぶ

設定の「デザイン」から ORRERY、RELIEF、Deep を選べます。**M** でアニメーションを止めても監視は続きます。

| RELIEF｜つながりを線で追う | Deep｜中央の光の輪を押して近づく |
| --- | --- |
| ![RELIEF](images/RELIEF.png) | ![Deep](images/Deep.png) |

設定の「一般」で日本語、英語、簡体字中国語、繁体字中国語、韓国語を選べます。

## ローカルデータと画面共有

標準では `~/.codex/sessions` と `~/.claude/projects` の記録を読み取ります。セッション記録を外部に送信したり、エージェントに指示を出したりする機能はありません。セッション名や作業内容が映るため、共有前に **A** で匿名表示に切り替え、画面を確認してください。元の記録や診断出力は匿名化されません。

HELM-FLEET-VIEW は独立したプロジェクトです。OpenAI、Anthropic の公式製品ではありません。
