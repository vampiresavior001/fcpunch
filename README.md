# fcpunch

[日本語](#日本語) / [English](#english)

**[fcpunch-0.3.3-test9.zip](https://github.com/vampiresavior001/fcpunch/releases/download/v0.3.3-test9/fcpunch-0.3.3-test9.zip)** (8 MB, Windows 10 / 11)

## 日本語

Fightcade の `fcade.exe` のうち、**fbneo と Flycast の対戦の接続と中継だけ**を受け持つ差し替え版です。非公式の試験版です。
観戦・リプレイ・トレモは、元の `fcade.exe` がそのまま動きます。

### 良くなるところ

- **通信エラーで試合が止まらない**: 元の版は、試合中に通信エラーが 4 回出ると中継をやめます。
- **Flycast の対戦が途中で止まるのを防ぐ**: 元の版では、開始から 6 分 46 秒か 25 分の所で、両方のゲームが止まることがあります。計算と PC の中の試験で確かめた段階で、実際の対戦で防げた例はまだありません。
- **つながる回線の組み合わせを増やす**: 自分か相手が MAP-E の回線(v6プラス、OCN バーチャルコネクトなど)で、送り先ごとにポートが変わるルーターのときに、相手へ届く道を探します。
- **MAP-E の人どうしでもつながるようにする**: 2 人とも送り先ごとにポートが変わるルーターだと、ふつうの穴あけではほとんどつながりません。2 人とも 0.3.3 以降を入れると、つながるまでの間だけ通信の窓口を増やして、互いに届く組を作ります。ルーターの作りによっては、つながらないこともあります。<br>この 2 つは、どちらも模擬の回線で確かめた段階です。MAP-E どうしは 223 戦すべてつながりましたが、本物の回線で、この 2 つが働いた例はまだありません。
- **相手は何も入れなくてよい**: 上の場合を除いて、相手が元の `fcade.exe` のままでも対戦できます。
- **いつでも元に戻せる**: `restore.bat` で、元の `fcade.exe` に戻ります。

ラグやコマ飛びは変わりません。

### 入れ方

1. 上の zip をダウンロードし、右クリックして「すべて展開」を選びます。できたフォルダを開きます。
2. Fightcade のエミュ(対戦・観戦の窓)をすべて閉じます。
3. `install.bat` をダブルクリックします。
4. `installed fcpunch` と出たら完了です。前の版からの更新なら、`updated fcpunch` と出ます。

元に戻すときは、エミュを閉じてから `restore.bat` をダブルクリックします。

### 入れる前に読んでください

- Fightcade の開発者のサポートは受けられません。不具合を Fightcade に報告するときは、先に `restore.bat` で元に戻してください。
- 元の版は、Flycast の「試合終了」と、起動時の識別情報を、Fightcade のサーバーへ送っています。この版は、自分が受け持つ対戦では、どちらも送りません。ランクマッチの記録やアカウントの扱いに影響するかどうかは分かっていません。心配な場合は使わないでください。
- ウイルス対策ソフトに止められたり、Windows の警告が出たりすることがあります。ソースは zip の `source` フォルダにあります。
- 対戦の間、ルーターに UPnP でポートを開けてもらいます。相手の返事が遅いときは、Google と Cloudflare の公開の問い合わせ先(STUN)に、回線の性質を聞きます。問い合わせ先には、あなたの公開 IP アドレスが見えます。どちらも止められます(やり方は `README-ja.txt`)。
- 0.3.3 の試験版は、作者の環境以外での結果を、まだ確かめていません。

くわしい説明は、zip の中の `README-ja.txt` にあります。

### 何か起きたとき

`collect_logs.bat` でできた zip を、このページを教えてくれた人に、Discord の DM で送ってください。対戦相手の IP アドレスなどは伏せられます。

記録を、Issues などの公開の場に載せないでください。

## English

An unofficial test build that replaces only **the connection and relay of fbneo and Flycast matches** in Fightcade's `fcade.exe`.
Spectating, replays and training still run on the original `fcade.exe`.

### What gets better

- **Network errors do not stop the match**: the original stops relaying after 4 network errors in a match.
- **Keeps Flycast matches from freezing midway**: with the original, both games can freeze 6 min 46 s or 25 min into a match. This was checked in simulations and in tests on one PC. No real match is known yet that it saved.
- **Connects on more kinds of lines**: it looks for a way to your opponent when either of you is on a MAP-E line (in Japan, v6 plus or OCN Virtual Connect, for example) whose router picks a new port for every destination.
- **Connects two players who are both on MAP-E lines**: when both routers pick a new port for every destination, normal hole punching hardly ever works. If both of you have 0.3.3 or later, each side opens more sockets, only until the match connects, to find a pair that gets through both routers. With some routers it still does not connect.<br>Both of these have been tested on simulated lines only so far. Two players on MAP-E lines connected in all 223 matches there, but neither change has come into play on a real line yet.
- **Your opponent installs nothing**: except in that case, it works with an opponent on the normal `fcade.exe`.
- **Easy to undo**: `restore.bat` puts the original `fcade.exe` back.

Lag and skipped frames stay the same.

### Install

1. Download the zip above, right-click it, choose "Extract All" and open the folder it makes.
2. Close every emulator window (matches, spectating).
3. Double-click `install.bat`.
4. `installed fcpunch` means done (`updated fcpunch` if an older version was there).

To undo, close the emulator and double-click `restore.bat`.

### Before you install

- Fightcade's developers do not support it. Before reporting a problem to Fightcade, put the original back with `restore.bat`.
- The original sends "match finished" for Flycast, and identifying information each time it starts, to Fightcade's server. For the matches it handles, this build sends neither. Whether that affects ranked records or how your account is treated is not known. If that worries you, do not use it.
- Antivirus software may block it, and Windows may show a warning. The source is in the `source` folder of the zip.
- During a match it asks your router to open ports by UPnP. If your opponent is slow to answer, it asks Google's and Cloudflare's public STUN servers about your line. Those servers see your public IP address. Both can be turned off (see `README-en.txt`).
- Results of the 0.3.3 test builds are only known from the author's setup so far.

The full description is in `README-en.txt` in the zip.

### When something goes wrong

Run `collect_logs.bat` and send the zip it makes, by Discord DM, to the person who showed you this page. Your opponents' IP addresses and the like are masked.

Please do not post records in Issues or anywhere else public.

## License

MIT ([LICENSE](LICENSE))

exe には Python 3.13 と、それに付くライブラリ(OpenSSL など)が入っています。それぞれのライセンスは [Python の説明](https://docs.python.org/3.13/license.html)にあります。

The exe also contains Python 3.13 and the libraries that come with it, such as OpenSSL. Their licenses are listed in the [Python documentation](https://docs.python.org/3.13/license.html).
