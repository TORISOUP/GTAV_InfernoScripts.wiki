##使用上の注意

* 本MODを使用したことによって生じた一切の損害に対して本MOD製作者は一切の責任を負いません。
* 本MODはベータ版です。ゲームが強制終了する等の不具合が残っている可能性があります。
* Lua.asiを導入していると本MODが上手く動作しないとの報告があります。他MODとの干渉についてはサポートしません。

##導入方法

1. [ScriptHool V .NET](http://gtaforums.com/topic/789907-vrel-community-script-hook-v-net/)をGTAVに導入してください。
2. 本MODをDL後、zipファイルを解凍し同梱のscriptsディレクトリをそのままGTAV.exeと同じディレクトリにコピーしてください。

##起動方法

一部機能を除き、MODは特定のコマンドを入力することで動作を開始します。  
コマンドはゲームプレイ中（プレイヤが操作可能な状態の時）に直接キーボードを叩いて入力してください。

また、(カオスモードを除く)すべてのMODをONにしたい場合は `allon` と入力してください。

##MODの機能一覧

* [カオスモード](#カオスモード)
* メテオ
* 市民暴走運転
* 市ニトロ
* 周辺車両爆雷化
* 市民車両強盗
* 空挺市民兵召喚
* 死亡音再生
* 死因表示
* 車両緊急脱出
* 自決
* 体力アラート
* プレイヤラグドール化
* ニトロ
* カオスヘリ

##各種機能の説明

###カオスモード

####起動コマンド

* `chaos` ON/OFFコマンド （ゲーム中に直接chaosとキー入力してください）
* `F7キー` ミッションキャラクタを暴徒化するかのクイック切り替え

*カオスモードについては `allon` と入力してもONになりません（歴史的経緯）*

####カオスモードMODの設定ファイル

`/scripts/chaosmode/default.conf`

上記のファイルがカオスモードの設定ファイルです。挙動を変えたい場合はここを書き換えてください。（現時点ではMOD自体をリロードした時のみ反映されます）
ファイルが存在しない場合はおすすめの設定ファイルが生成されます。
　
設定ファイルはjson形式で記述してください。文法が間違っていたり、誤ったパラメータを入力していた場合は設定ファイルを無視して「作者おすすめ設定」で実行されます。


####設定ファイルで設定できる要素

##### Radius

> カオスモードMODが影響する範囲です。プレイヤからの半径を整数で指定します。

##### IsAttackPlayerCorrectionEnabled

> プレイヤを優先して攻撃するかの設定です。trueでプレイヤ優先して狙います。falseでランダムに狙います。

##### AttackPlayerCorrectionProbabillity

> IsAttackPlayerCorrectionEnabledがtrueだった時に、どれくらいの確率でプレイヤを狙うかを0～100の整数で指定します。
100にするとプレイヤのみを攻撃します。

##### DefaultMissionCharacterTreatment

> カオスモード起動時にミッションキャラクタを暴徒化するかのデフォルト設定を0～2の整数で指定します。
``` 
0:全てのキャラクタを暴徒化する
1:ミッションキャラクタのうち、固有の名前がある重要なキャラクタを暴徒化から除外する
2:全てのミッションに関係するキャラクタを暴徒化から除外する
```

##### Interval

> どれくらいの時間間隔で市民を暴徒化するかミリ秒で指定します。   
例として「1000」と指定すると1秒毎にRadiusで指定した範囲の市民が暴徒化します。


##### IsChangeMissionCharacterWeapon

> ミッションキャラクタの武器を挿し替えるかtrue/false指定します。  
ミッションキャラクタを暴徒化はさせたくはないが、武器は変えたいという場合はtrueにしてください。

##### IsStupidShooting

> trueにすると棒立ち状態で銃を乱射します。falseにするとAIの自律行動によりカバーアクション等を取りながら攻撃します。  
falseにすると自分で最適な武器を持ち替えて攻撃してくるため、ロケランやグレネード等を使わせてよりカオス感を出したいならtrueがオススメです。

##### ShootAccuracy

> 暴徒化した市民の射撃の命中精度です。0～100の整数で指定します

##### WeaponChangeProbabillity

> 市民が武器を変更する頻度を0～100の範囲で指定します。  
30くらいにするといい感じで市民の武器が変わります。

##### WeaponList

> 市民に持たせる武器の一覧を文字列の配列で指定します。  
指定できる武器は以下の一覧の武器のみです

```
        ADVANCEDRIFLE
        AIRSTRIKE_ROCKET
        APPISTOL
        ASSAULTRIFLE
        ASSAULTSHOTGUN
        ASSAULTSMG
        BULLPUPSHOTGUN
        BULLPURIFLE
        CARBINERIFLE
        COMBATMG
        COMBATPISTOL
        COUGAR
        EXHAUSTION
        GRENADELAUNCHER
        GRENADELAUNCHER_SMOKE
        HEAVYSNIPER
        HEAVYPISTOL
        HEAVYSHOTGUN
        FIREEXTINGUISHER
        FIREWORK
        MG
        MICROSMG
        MINIGUN
        MUSCKET
        MARKSMANRIFE
        PISTOL
        PISTOL50
        PUMPSHOTGUN
        RPG
        SAWNOFFSHOTGUN
        SMG
        SNIPERRIFLE
        STINGER
        STUNGUN
        BALL
        BZGAS
        GRENADE
        MOLOTOV
        STICKYBOMB
        FLARE
        SMOKEGRENADE
        PROXIMITYMINE
```

##### WeaponListForDriveBy
> 市民がドライブバイで使用する武器を指定します
指定できる武器は以下の一覧の武器のみです

```
        PISTOL
        APPISTOL
        COMBATPISTOL
        MICROSMG
        SAWNOFFSHOTGUN
        STUNGUN
```

###メテオ
　コマンド「meteo」
　プレイヤの周辺にメテオ（RPG弾）が降り注ぐようになります。落下予測地点は赤い光で表示されます。
　プレイヤが静止している場合はメテオは直撃しないようにしてあります（ムービー中にメテオが直撃するのを防ぐため）