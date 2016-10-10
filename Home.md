# Lagoon Manager
スマホアプリレビューサイトの管理ツール

https://lagoon-manager.herokuapp.com/

初期状態では管理者のみ登録されています。

初期ログイン用メールアドレス・パスワードはchatwork内に記入してあります。

## ユーザーの登録(管理者のみ)

管理者は上部タブに"User List"というリンクが表示されています。
新しいレビュアーや管理者はそこから登録できます。

**admin**
* チェックを行うと、そのユーザーは管理者権限をもつようになります。

**reviewer**
* チェックを行うと、そのユーザーはレビュワー権限をもつようになります。


## レビュー候補の登録(管理者のみ)

管理者は上部タブに"Register Apps"というリンクが表示されています。
レビュアーにレビューをお願いしたいアプリのURLはNEWボタンや、CSV Importボタンから登録することができます。

**Google play url**
* _https://play.google.com/store/apps/details?id=<package_name>_　のようなGoogle Play内のアプリのURLを登録できます。

**Itunes url**
* _https://itunes.apple.com/<country>/app/<app–name>/id<app-ID>?mt=8_ のようなItunes App Store内のアプリのURLを登録できます。

登録すると、URL先のアプリデータの取得を行い、正しいURLであればアプリの詳細が自動で取得されます。

※片方のデバイスでしか提供されていない場合は片方のみ入力でも登録することができます。

※同じURLは登録することができません。

**Fetch App-infoボタン**

アプリの詳細が取得できている場合はこのボタンが無効になっています。 アプリ詳細の取得に失敗した場合は、URLが有効かどうかを確認し、もう一度このボタンをおしてください。

**CSV Importボタン**

CSV形式でアプリが登録することができます。ヘッダー部は除いて下さい

google_playのURL, itunes appsのURLの順で記入をしたCSVをテキストエリア内にコピー&ペーストを行い CSV Importを押すことで複数のアプリ候補データを一度に登録できます。

### 
```csv
https://play.google.com/store/apps/details?id=com.space.japanese&hl=en,
https://play.google.com/store/apps/details?id=com.maxmpz.audioplayer.unlock,
https://play.google.com/store/apps/details?id=com.NeverEndingMedia.HTMC&hl=in,https://itunes.apple.com/mx/app/hey!-thats-my-cheese/id1040204246?l=en&mt=8
https://play.google.com/store/apps/details?id=com.agatestudio.juraganterminal,
https://play.google.com/store/apps/details?id=com.snkplaymore.android010&hl=en,https://itunes.apple.com/id/app/the-king-of-fighters-i-2012-f/id958070620?mt=8
https://play.google.com/store/apps/details?id=com.miniclip.diep.io,https://itunes.apple.com/us/app/diep.io/id1114751883?mt=8
https://play.google.com/store/apps/details?id=com.madfingergames.deadtrigger2&hl=in,https://itunes.apple.com/us/app/dead-trigger-2/id720063540?mt=8
https://play.google.com/store/apps/details?id=com.ideashower.readitlater.pro,https://itunes.apple.com/en/app/pocket-save-articles-videos/id309601447?mt=8
https://play.google.com/store/apps/details?id=ppl.unity.JuiceCubesBeta&hl=in,https://itunes.apple.com/us/app/juice-cubes/id648251086?mt=8
https://play.google.com/store/apps/details?id=com.indraazimi.pengeluaran,
```


## アプリの候補取得・アプリレビュー完了(レビュワーのみ)

ルートページでは自分に割り当てられているレビュー依頼されているアプリが一件のみ表示されます。 

**My reviewing Apps**

レビュー依頼されているアプリの情報とそのURLが表示されます。

本サイトでレビュー記事を書き終わったら【Review Done!】をおしてください。　次の未レビュー状態のアプリ情報が表示されます。