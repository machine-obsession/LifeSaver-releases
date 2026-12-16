<div align="center">

<img src="images/logo.svg" width="96" height="96" alt="">

# LifeSaver

Backs up your saves when you quit. Restore any backup later.<br>
玩完自动备份，还可以回到之前备份过的地方<br>
遊び終えたら自動でバックアップ。バックアップしたどの時点にも戻れます

**[Download](https://github.com/machine-obsession/LifeSaver-releases/releases/latest)** · [lifesavergg.com](https://lifesavergg.com) · [English](#english) · [中文](#中文) · [日本語](#日本語) · [Support](#support)

**User guide:** [English](USER_GUIDE.en.md) · [中文](USER_GUIDE.md) · [日本語](USER_GUIDE.ja.md)

</div>

## English

LifeSaver is a Windows app that backs up your game saves, free for personal and non-profit use. Launch a game from LifeSaver and it backs up your saves when you quit. If a save gets overwritten, or you want to go back and replay a part, you pick an earlier backup and restore it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/main-en-dark.webp">
  <img src="images/main-en-light.webp" alt="LifeSaver's main window. Folders on the left, cards for eight sample games in the middle, and on the right the details of the selected game: buttons for “Launch game”, “Back up now”, “Restore active” and “Manage branches”, then when it was last played and last backed up, its engine type and its backup strategy.">
</picture>

<p align="center"><sub>The main window. The games in it are made-up samples.</sub></p>

It's mainly for games that public save databases don't cover well: visual novels, RPG Maker games and indie games. Big Steam titles work too.

**Status:** public beta. Download `LifeSaverApp-win-Setup.exe` from [Releases](https://github.com/machine-obsession/LifeSaver-releases/releases) and double-click it; it doesn't need administrator rights, and the app updates itself from this repository. LifeSaver doesn't have a code-signing certificate yet, so Windows SmartScreen may show "Windows protected your PC" (click "More info" → "Run anyway"), and while Windows 11's "Smart App Control" is on it can't be installed until that is turned off. The [user guide](USER_GUIDE.en.md) has the details.

What it does:

- Add games by dragging a game folder into the window, scanning a folder, or importing your Steam library. It recognizes RPG Maker (2000 to MZ), Ren'Py, Wolf RPG, KiriKiri, Unity, Unreal, GameMaker, Godot and HSP.
- Backs up when you quit a game you launched from LifeSaver. You can also set a hotkey to back up while you're still playing.
- Restores any earlier backup. Before restoring, it backs up what's on disk first, so a wrong click can be undone. If you go back and keep playing, the new progress becomes a separate branch and the old one stays.
- Each game in the list is marked with a color that tells you how it knows where the saves are. If it can't find the saves, it stops backing that game up and tells you, instead of showing it as backed up.
- The interface is in Chinese, English and Japanese.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/branches-en-dark.webp">
  <img src="images/branches-en-light.webp" alt="LifeSaver's “Manage branches” window showing a tree of saves: Prologue, End of common route, then two lines. One reaches Ending A and a bad ending; the other reaches Ending B, which carries the star.">
</picture>

<p align="center"><sub>The "Manage branches" window, with a sample set of saves.</sub></p>

**Feedback:** open an [issue](https://github.com/machine-obsession/LifeSaver-releases/issues). Bug reports, games whose saves weren't detected (please include the game name and the folder the saves are in) and questions are all welcome. Issues here are public, so don't post logs or diagnostic bundles (they contain your paths and which games you've played); send them by email. The address is under [Feedback](USER_GUIDE.en.md#feedback) in the user guide.

**Cost:** free for personal and non-profit use; use by a for-profit business or organization needs a separate commercial license (the full license is in the install folder and under "About LifeSaver" in Settings). No subscription, no ads, nothing to unlock. If you'd like to leave a tip, you can do it on [Ko-fi](https://ko-fi.com/machineobsession) or [Afdian 爱发电](https://afdian.com/a/machineobsession) (WeChat Pay / Alipay). Both pages are under Machine Obsession, the name I use online. Tips don't unlock anything; the app is the same for everyone.

The source code is in a private repository. This one only holds releases.

## 中文

LifeSaver 是一个 Windows 游戏存档备份工具，个人和非营利用途免费。从 LifeSaver 启动游戏，退出时它会自动备份一次。存档被覆盖了，或者想回到前面重玩一段，挑以前那次备份还原就行。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/main-zh-dark.webp">
  <img src="images/main-zh-light.webp" alt="LifeSaver 的主窗口。左边是文件夹，中间是八个示例游戏的卡片，右边是选中那个游戏的详情：「启动游戏」「立即备份」「还原到现行快照」「分支管理」几个按钮，下面是上次启动和上次备份的时间、引擎类型和备份策略。">
</picture>

<p align="center"><sub>主窗口。里面的游戏是编出来的示例。</sub></p>

主要照顾公共存档数据库里常常查不到的游戏：Galgame、RPG Maker 游戏和独立游戏。Steam 上的大作也能用。

**现状：** 公开测试版。到 [Releases](https://github.com/machine-obsession/LifeSaver-releases/releases) 下载 `LifeSaverApp-win-Setup.exe`，双击安装，不需要管理员权限；以后的更新，软件自己从这个仓库取。LifeSaver 还没有代码签名证书：Windows SmartScreen 可能会弹「Windows 已保护你的电脑」（点「更多信息」→「仍要运行」）；Windows 11 的「智能应用控制」开着时装不上，要先把它关掉。细节见[使用说明](USER_GUIDE.md)。

- 加游戏：把游戏文件夹拖进窗口、扫描一个文件夹，或者导入 Steam 库。能自动认出 RPG Maker（2000 到 MZ）、Ren'Py、Wolf RPG、吉里吉里、Unity、Unreal、GameMaker、Godot、HSP。
- 从 LifeSaver 启动的游戏，退出时自动备份；也可以设一个快捷键，游戏开着时随手备一份。
- 以前的每次备份都能还原。还原前会先把盘上现在的存档备一份，点错了能退回。从旧存档接着玩，新进度会另开一支，原来那支还在。
- 列表里每个游戏都用颜色标出它是怎么找到存档的。找不到存档的游戏会停止备份并告诉你，不会显示成已备份。
- 界面有中文、English、日本語。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/branches-zh-dark.webp">
  <img src="images/branches-zh-light.webp" alt="LifeSaver 的「分支管理」窗口，里面是一棵存档树：序章、共通线结束，然后分成两条线，一条走到结局 A 和一个坏结局，另一条走到结局 B，星标在结局 B 上。">
</picture>

<p align="center"><sub>「分支管理」窗口，里面是一份示例存档。</sub></p>

**反馈：** 在这里开 [issue](https://github.com/machine-obsession/LifeSaver-releases/issues)。报 bug、某个游戏的存档没认出来（请写上游戏名和存档所在的文件夹）、提问都可以。这里的 issue 是公开的，别把日志、诊断包贴在这里（里面有你的路径，还有你玩过哪些游戏），用邮件发，邮箱见使用说明的[反馈](USER_GUIDE.md#反馈)。

**费用：** 个人和非营利用途免费；营利性的企业或组织用它，要另外买商用授权（完整的许可证在安装目录里，也可以在设置「关于 LifeSaver」里打开）。没有订阅、广告，也没有付费功能。想打赏的话，可以去[爱发电](https://afdian.com/a/machineobsession)（微信 / 支付宝）或 [Ko-fi](https://ko-fi.com/machineobsession)。两边的名字都是 Machine Obsession，这是我平时用的名号。打赏不解锁任何功能，软件对所有人都一样。

源码在私有仓库，这个仓库只放发布包。

## 日本語

LifeSaver は Windows 用のセーブデータ自動バックアップツールで、個人利用と非営利利用は無料です。LifeSaver からゲームを起動すると、終了時にセーブを自動でバックアップします。セーブをうっかり上書きしたときや、少し前からやり直したいときは、そのころのバックアップを選んで復元できます。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/main-ja-dark.webp">
  <img src="images/main-ja-light.webp" alt="LifeSaver のメインウィンドウ。左にフォルダー、中央にサンプルのゲーム 8 本のカード、右に選択中のゲームの詳細が表示されています。「ゲームを起動」「今すぐバックアップ」「現行に復元」「ブランチ管理」のボタンがあり、その下に最終起動と最終バックアップの日時、エンジン種別、バックアップ戦略が並んでいます。">
</picture>

<p align="center"><sub>メインウィンドウ。表示されているゲームは架空のサンプルです。</sub></p>

公開のセーブデータベースに載っていないことが多いゲーム、たとえばノベルゲーム、RPGツクール製のゲーム、インディーゲームを主な対象にしています。Steam の大作にも使えます。

**現在の状況：** 公開ベータ版です。[Releases](https://github.com/machine-obsession/LifeSaver-releases/releases) から `LifeSaverApp-win-Setup.exe` をダウンロードし、ダブルクリックしてインストールします。管理者権限は要りません。以後の更新は、アプリがこのリポジトリから自動で取得します。LifeSaver にはまだコード署名証明書がないため、Windows SmartScreen が「Windows によって PC が保護されました」と表示することがあります（「詳細情報」→「実行」をクリック）。Windows 11 の「スマート アプリ コントロール」がオンのあいだはインストールできないので、先にオフにしてください。詳しくは[使い方ガイド](USER_GUIDE.ja.md)をご覧ください。

- ゲームの追加：フォルダーをウィンドウにドラッグする、フォルダーをまとめてスキャンする、Steam ライブラリから取り込む、のいずれかでできます。RPGツクール（2000～MZ）、Ren'Py、WOLF RPGエディター、吉里吉里、Unity、Unreal Engine、GameMaker、Godot、HSP を自動で判別します。
- LifeSaver から起動したゲームは終了時に自動でバックアップします。ホットキーを設定すれば、遊んでいる途中でもバックアップできます。
- 過去のどのバックアップも復元できます。復元の前に今のセーブを自動でバックアップするので、間違えても戻せます。古いセーブから続けて遊ぶと新しい分岐になり、元の分岐も残ります。
- 一覧の各ゲームには、セーブの場所をどう判断したかを示す色が付きます。セーブが見つからないゲームはバックアップを止めてそのことを知らせ、バックアップ済みとは表示しません。
- 表示言語は中国語・英語・日本語から選べます。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/branches-ja-dark.webp">
  <img src="images/branches-ja-light.webp" alt="LifeSaver の「ブランチ管理」ウィンドウ。セーブのツリーが表示されています。プロローグ、共通ルート終了のあと 2 本に分かれ、一方はエンド A とバッドエンドへ、もう一方はエンド B へ進み、星印はエンド B に付いています。">
</picture>

<p align="center"><sub>「ブランチ管理」ウィンドウ（サンプルのセーブ）。</sub></p>

**フィードバック：** こちらで [issue](https://github.com/machine-obsession/LifeSaver-releases/issues) を立ててください。不具合、セーブが認識されなかったゲーム（ゲーム名とセーブのあるフォルダーを書いてください）、質問など、何でも歓迎です。issue は公開されるので、ログや診断パッケージをここに貼らないでください（あなたのパスや、遊んだゲームの名前が入っています）。メールで送ってください。宛先は使い方ガイドの[フィードバック](USER_GUIDE.ja.md#フィードバック)にあります。

**料金：** 個人利用と非営利利用は無料です。営利目的の企業や団体が使う場合は、別途、有料の商用ライセンスが必要です（条項の全文はインストールフォルダーの `LICENSE` にあり、設定の「LifeSaver について」からも開けます）。月額課金も広告もなく、有料の機能もありません。投げ銭は [Ko-fi](https://ko-fi.com/machineobsession) か [爱发电](https://afdian.com/a/machineobsession)（WeChat Pay・Alipay）からどうぞ。どちらのページも、ふだん使っている Machine Obsession という名前になっています。投げ銭で機能が増えることはなく、誰でも同じものを使えます。

ソースコードは非公開のリポジトリにあります。このリポジトリにはリリースだけを置いています。

## Support

**English:** LifeSaver is free for personal and non-profit use. If you'd like to support it, you can leave a tip on [Ko-fi](https://ko-fi.com/machineobsession) or [Afdian 爱发电](https://afdian.com/a/machineobsession) (WeChat Pay / Alipay). Tips don't unlock anything; the app is the same for everyone.

**中文：** LifeSaver 个人和非营利用途免费。想支持作者的话，可以去[爱发电](https://afdian.com/a/machineobsession)（微信 / 支付宝）或 [Ko-fi](https://ko-fi.com/machineobsession) 打赏。打赏不解锁任何功能，软件对所有人都一样。

**日本語：** LifeSaver は、個人利用と非営利利用は無料です。応援していただける場合は、[Ko-fi](https://ko-fi.com/machineobsession) か [爱发电](https://afdian.com/a/machineobsession)（WeChat Pay・Alipay）から投げ銭できます。投げ銭で機能が増えることはなく、誰でも同じものを使えます。
