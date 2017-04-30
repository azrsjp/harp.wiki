# 基本方針
`LunaticRave2` を基準として取捨する。その上でサポートの必要を感じた仕様については採用する。

# Header
| command | value/type/range | memo |
|:--|:--|:--|
| [#PLAYER](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#PLAYER) | 整数(1-4) | 1はSP，3はDP。それ以外は3として解釈。デフォルトの挙動は自動解釈。 |
| [#RANK](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#RANK) | 整数(0-3) | 0:`VERY HARD`, 1:`HARD`, 2:`NORMAL`, 3:`EASY`。 デフォルト値は3。 |
| [#TOTAL](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#TOTAL) | 整数(>0) | デフォルト値はひとまず200。 |
| [#STAGEFILE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#STAGEFILE) | ファイルネーム 文字列 | 640x480 の画像ファイル スプラッシュイメージ 省略可能 |
| [#BANNER](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BANNER) | ファイルネーム 文字列 | 300x80 の画像ファイル 選曲画面で表示する 省略可能 |
| [#PLAYLEVEL](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#PLAYLEVEL) | 整数(>=0) | デフォルトは `3`。 |
| [#DIFFICULTY](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#DIFFICULTY) | 整数値(1-5) | 1:`BEGINNER`, 2:`NORMAL`, 3:`HYPER`, 4:`ANOTHER`, 5:`BLACK ANOTHER` |
| [#TITLE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#TITLE) | 文字列 | タイトル。デフォルト値はファイル名。 |
| [#SUBTITLE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#SUBTITLE) | 文字列 | 省略可能 |
| [#ARTIST](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#ARTIST) | 文字列 | 省略可能 |
| [#SUBARTIST](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#SUBARTIST) | 文字列 | 省略可能。複数定義した場合は最後の値を採用。 |
| [#GENRE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#GENRE) | 文字列 | 省略可能 |
| [#BPM](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BPM) | 実数値 | 省略または負数指定時にはデフォルト値 `130.0` |
| [#BPM[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BPMXX) | 整数値(>0) | 負数は無視する |
| [#STOP[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#STOPXX) | 整数値(>0) | 負数は無視する。また小数は整数値に丸める。 |
| [#LNOBJ](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#LNOBJ) | 36進数値 | ロングノートの終端部分を表現する。 #WAVXXの`XX`部分を指定する。#WAVXXが定義されている必要はない。 終端を示すノートの1つ手前のノートがLNになるため，専用チャンネルを指定しなくともLNを表現可能になる。 |
| [#WAV00](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#LANDMINE) | 文字列　ファイル名 | 地雷用音声ファイル |
| [#WAV[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#WAVXX) | 文字列　ファイル名 | 通常ノート用音声ファイル wav,ogg,mp3など |
| [#BMP00](https://hitkey.nekokan.dyndns.info/cmdsJP.htm) | 文字列　ファイル名 | ミス用レイヤーイメージ |
| [#BMP[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm) | 文字列　ファイル名 | 通常のBGAに利用する画像ファイル。`png`,`bmp`,`jpg`,`mpg`など |

# Channel

参考
- [BMS command memo (JP)](https://hitkey.nekokan.dyndns.info/cmdsJP.htm)
- [BMS仕様書(もどき)](http://unhappyangel.tripod.com/bms/format/)