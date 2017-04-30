# 基本方針
`LunaticRave2` を基準として取捨する。その上でサポートの必要を感じた仕様については採用する。

# Header
| command | value type range | memo |
|--|--|--|
| #PLAYER | 整数(1-4) | 1はSP，3はDP。それ以外は3として解釈。デフォルトの挙動は自動解釈。 |
| #RANK | 整数(0-3) | 0:VERY HARD, 1:HARD, 2:NORMAL, 3:EASY。 デフォルト値は3。 |
| #TOTAL | 整数(>0) | デフォルト値はひとまず200。 |
| #BANNER | ファイルネーム 文字列 | 300x80 の画像ファイル |
|  |  |  |
|  |  |  |
|  |  |  |

# Channel

参考
- [BMS command memo (JP)](https://hitkey.nekokan.dyndns.info/cmdsJP.htm)
- [BMS仕様書(もどき)](http://unhappyangel.tripod.com/bms/format/)