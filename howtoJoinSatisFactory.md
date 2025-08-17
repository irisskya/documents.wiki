# SatisFactoryマルチプレイ参加方法
## 【重要】参加する前に必ず読んでください！
- このルールについて
  - 参加者、視聴者、配信者が気持ちよくプレイ・視聴できるようにルールを設定しています。
  - 禁止行為に書いていないことなら、何をしても良いという意味ではありません。  
    これ以上、事細かにルールを設定したくはありません。皆さん良識ある大人として行動して下さい。
- 禁止行為  
  どのような理由であれ、以下のような行為は禁止します。
  - 故意に配信者や他の参加者に対して攻撃したり、建物等を破壊する行為
    - もし誤って攻撃や破壊等した場合は、謝罪や修復など、誠意をもって対応してください。
  - 配信者を脅かす、配信やゲームの進行を妨げるなどの妨害行為
  - 配信者に無断でゲームの段階(ティアやフェーズ)を進行させる行為
- ルール違反について
  - ルール違反した場合は状況に応じて **BAN**_**等の毅然とした措置を取ります。**_
  - 判断基準は**私がどう感じるか**です。あなたがどう感じるかではありません。

## 最初に
- 初心者のまったりプレイです、空気を読んで参加してください（指示とかはNG）
- ~~バージョン1.1 Experimentalでプレイしてます、不具合等あるかもしれませんのでご容赦ください~~
  - バージョン1.1が正式版になりました！
- 設定ファイルを編集する手順については **自己責任** でお願いします。
- 参加情報をお伝えする関係上、DMを受け取れる人限定になります。（Twitch、X、Discord）
- サーバーは配信中だけ稼働しています。


## お知らせ
~~正式版が発表されましたので、サーバーで再開してみます。~~

~~毎回サーバーとの同期がうまくいかずに再接続しないといけないことが多いので、正式版になるまで普通のSteamマルチで
やってみようと思っています。~~  

結局、サーバーでの同期ずれは治らなさそうですので、普通のSteamマルチに落ち着くことになりそうです

なお、この方法だと私のパソコンがサーバー代わりになるので、配信しながらの負荷が結構高いので、落ちたらすみません…

参加手順の4.のところが以下のように変わりますのでご注意ください。  
ゲームに参加　→　直接ゲームに参加　→　お知らせしたセッションIDを入力~~  
![image](https://github.com/user-attachments/assets/dfa5d1d4-beff-4bf6-aef1-bfbb9e98e15b)

## 参加手順 (1、2は事前準備なので2回目以降に参加する場合は不要です）
### ~~1. バージョン1.1 Experimentalへのアップデート~~
バージョン1.1が正式版になりました。ベータ版への参加は不要ですので、 experimentalを選んでいた方は「なし」に戻して下さい。
~~Steamのゲーム一覧のSatisfactoryを右クリックして、プロパティから「ベータへの参加 - `experimental - experimental`」を選びます~~  
![image](https://github.com/user-attachments/assets/86cd8f2a-e238-47f7-a355-a0548a79ca49)
![experimental-image](/https://github.com/user-attachments/assets/3302b773-ea73-43eb-bc5b-5521b744423b)
### 2. Satisfactoryの設定変更 (ラグ・同期ずれ対策)
[こちらのSteamコメント](https://steamcommunity.com/id/sharoru/recommended/526870/) を参考にさせていただきました、ありがとうございます。  
**設定変更により不安定になる可能性もあります、必ずバックアップしてください！**
#### 2-1. スタートボタンをクリックして `%localappdata%\FactoryGame\Saved\Config` と入力してEnter(コピペでOK)
#### 2-2. `Engine.ini`と`Game.ini`をバックアップしておく(コピー → 貼り付けでOK)
#### 2-3. 以下のファイルを書き換える
※書き換えるところだけ抜粋しています、もともと記載されていた数字を`104857600`に書き換えてください
- Engine.ini
``` ini
[/Script/Engine.Player]
ConfiguredInternetSpeed=104857600
ConfiguredLanSpeed=104857600

[/Script/OnlineSubsystemUtils.IpNetDriver]
MaxClientRate=104857600
MaxInternetClientRate=104857600

[/Script/SocketSubsystemEpic.EpicNetDriver]
MaxClientRate=104857600
MaxInternetClientRate=104857600
```
- Game.ini
``` ini
[/Script/Engine.GameNetworkManager]
TotalNetBandwidth=104857600
MaxDynamicBandwidth=104857600
MinDynamicBandwidth=104857600
```
#### 2-4. Engine.ini、Game.iniを右クリックしてプロパティから`読み取り専用`に設定
![image](https://github.com/user-attachments/assets/c2190e28-4601-4cbb-9da6-353b9942aa2c)

### 3. チャンネルポイントから「ゲームに参加」を選択
配信中にチャンネルポイントを交換したらDMで参加に必要なサーバーの情報をお知らせします。
### 4. ゲームを起動し、サーバー管理からサーバー追加を選んで、お知らせしたIPアドレスを入力
![image](https://github.com/user-attachments/assets/7902ee1c-1244-4ba2-9a0d-805de2702db7)
- 注意：前回参加したIPアドレスと同じIPアドレスではないかもしれません。前回のサーバー設定が邪魔な場合は消してください。
### 5. 右下の「ゲームに参加」ボタンをクリック
パスワードを聞かれたらお知らせしたパスワードを入力してください