# 基本方針
`LunaticRave2` を基準として取捨する。その上でサポートの必要性を感じた仕様については採用する。本BMSプレイヤーが仕様を独自拡張するようなことは極力しない。

# Header
| command | value/type/range | memo |
|:--|:--|:--|
| [#PLAYER](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#PLAYER) | 整数[1-4] | 1はSP，3はDP。それ以外は3として解釈。デフォルトの挙動は自動解釈。 |
| [#RANK](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#RANK) | 整数[0-3] | 0:`VERY HARD`, 1:`HARD`, 2:`NORMAL`, 3:`EASY`。 デフォルト値は3。 |
| [#TOTAL](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#TOTAL) | 整数[>0] | デフォルト値はひとまず200。 |
| [#STAGEFILE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#STAGEFILE) | ファイルネーム 文字列 | 640x480 の画像ファイル スプラッシュイメージ 省略可能 |
| [#BANNER](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BANNER) | ファイルネーム 文字列 | 300x80 の画像ファイル 選曲画面で表示する 省略可能 |
| [#PLAYLEVEL](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#PLAYLEVEL) | 整数[>=0] | デフォルトは `3`。 |
| [#DIFFICULTY](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#DIFFICULTY) | 整数値[1-5] | 1:`BEGINNER`, 2:`NORMAL`, 3:`HYPER`, 4:`ANOTHER`, 5:`BLACK ANOTHER` |
| [#TITLE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#TITLE) | 文字列 | タイトル。デフォルト値はファイル名。 |
| [#SUBTITLE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#SUBTITLE) | 文字列 | 省略可能 |
| [#ARTIST](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#ARTIST) | 文字列 | 省略可能 |
| [#SUBARTIST](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#SUBARTIST) | 文字列 | 省略可能。複数定義した場合は最後の値を採用。 |
| [#GENRE](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#GENRE) | 文字列 | 省略可能 |
| [#BPM](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BPM) | 実数値 | 省略または負数指定時にはデフォルト値 `130.0` |
| [#BPM[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BPMXX) | 整数値[>0] | 負数は無視する |
| [#EXBPM[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BPMXX) | 整数値[>0] | 負数は無視する。#BPMXXと同一視して利用。 |
| [#STOP[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#STOPXX) | 整数値[>0] | 負数は無視する。また小数は整数値に丸める。`1` は `192分音符` に相当 |
| [#LNOBJ](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#LNOBJ) | 36進数値 | ロングノートの終端部分を表現する。 #WAVXXの`XX`部分を指定する。#WAVXXが定義されている必要はない。 終端を示すノートの1つ手前のノートがLNになるため，専用チャンネルを指定しなくともLNを表現可能になる。 |
| [#WAV00](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#LANDMINE) | 文字列　ファイル名 | 地雷用音声ファイル |
| [#WAV[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#WAVXX) | 文字列　ファイル名 | 通常ノート用音声ファイル wav,ogg,mp3など |
| [#BMP00](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BMPXX) | 文字列　ファイル名 | ミス用レイヤーイメージ |
| [#BMP[01-ZZ]](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#BMPXX) | 文字列　ファイル名 | 通常のBGAに利用する画像ファイル。`png`,`bmp`,`jpg`,`mpg`など |

# Control flow
`#RANDOM n`, `#IF n`コマンドのネストはサポートしないものとしする。(未定義の挙動)

| command | value/type/range | memo |
|:--|:--|:--|
| [#RANDOM n](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#RANDOM) | 整数[>0] | ランダムな整数を生成し保存する。続く `#IF n`における条件分岐に利用する。 |
| [#IF n](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#IF) | 整数[>0] | このコマンドから次に現れる`#ENDIF`までを1つのブロックとしてみなす。直前に評価した`#RANDOM n`の値を参照し，`n`の値が一致していたらブロックを通常通り評価する。 一致していないときはブロック内の命令を評価せずスルーする。 |
| [#ENDIF](https://hitkey.nekokan.dyndns.info/cmdsJP.htm#ENDIF) | なし | `#IF n`とともにブロックを表現する。 |

# Channel
| number | 意味 | value/type/range | memo |
|:--|:--|:--|:--|
| 01 | BGMを再生する | 36進数 | `#WAVXX`の`XX`部分を指定 |
| 02 | 該当小節の長さを変更する | 実数(>0) | 0.5を指定するとその小節は2/4拍子相当の長さに変わる |
| 03 | BPMを変更する | 16進数[01-FF] |  |
| 04 | ベースとなるBGAを表示する | 36進数[00-ZZ] | `#BMPXX`の`XX`部分を指定 |
| 06 | POOR時に表示する画像を変更する | 36進数[00-ZZ] | `#BMPXX`の`XX`部分を指定。 デフォルトでは`#BMP00`が有効になっている。 |
| 07 | レイヤーイメージを表示する | 36進数[00-ZZ] | `#BMPXX`の`XX`部分を指定 |
| 08 | BPMを変更する(exBPM仕様) | 36進数[00-ZZ] | `#BPMXX` または `#BPMXX` の`XX`部分を指定 |
| 09 | 指定した長さだけ譜面の再生を止める | 36進数[00-ZZ] | `#STOPXX` の`XX`部分を指定。  |
| 11-1Z | 1P側可視ノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |
| 21-2Z | 2P側可視ノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |
| 31-3Z | 1P側不可視ノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |
| 41-4Z | 2P側不可視ノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |
| 51-5Z | 1P側ロングノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |
| 61-6Z | ２P側ロングノート | 36進数[00-ZZ] | `#WAVXX`の`XX`部分を指定。 |

### 1P側
| | Scratch | key1 | key2 | key3 | key4 | key5 | key6 | key7 |
|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| 可視ノート | 16 | 11 | 12 | 13 | 14 | 15 | 18 | 19 |
| 不可視ノート | 36 | 31 | 32 | 33 | 34 | 35 | 38 | 39 |
| ロングノート | 56 | 51 | 52 | 53 | 54 | 55 | 58 | 59 |

### 2P側
| | key1 | key2 | key3 | key4 | key5 | key6 | key7 | Scratch |
|:--|:--|:--|:--|:--|:--|:--|:--|:--|
| 可視ノート | 21 | 22 | 23 | 24 | 25 | 28 | 29 | 26 |
| 不可視ノート | 41 | 42 | 43 | 44 | 45 | 48 | 49 | 46 |
| ロングノート | 61 | 62 | 63 | 64 | 65 | 68 | 69 | 66 |

# その他仕様メモ

# 実装に関する方針メモ
- コマンドを評価する下処理として，行頭及び行末の`半角スペース`,`全角スペース`,`タブ文字`の削除を試みる。
- 値に文字列が期待されていないコマンドの場合はコマンド部分抽出後，`半角スペース`,`全角スペース`,`タブ文字`の削除を試みる。以下のコマンドは正常に評価される。
```
#00121:  FFFFFF  OOOOOO  OOOOOO  NNNNNN
#00122:  FF      OO  OO  OO  OO  NN  NN
#00123:  FFFFFF  OO  OO  OO  OO  NN  NN
#00124:  FF      OO  OO  OO  OO  NN  NN
#00125:  FF      OOOOOO  OOOOOO  NN  NN
```
- 期待される範囲を逸脱した値や文字数をもつコマンドは無視し，読み飛ばす。
- 譜面データの`Normal`, `Hyper`, `Another`の判定は`#DIFFICULTY`以外に，ファイル名(ex:`-normal`,`-n`)や`#PLAYLEVEL`, `総ノート数`をヒントにしている可能性がある。BMS譜面を覗くと定義されてたりされてなかったりするので，自力で分ける必要がありそう。

参考
- [BMS command memo (JP)](https://hitkey.nekokan.dyndns.info/cmdsJP.htm)
- [BMS仕様書(もどき)](http://unhappyangel.tripod.com/bms/format/)