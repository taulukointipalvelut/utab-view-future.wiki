# Instructions for tournament organizer

## Operations

### Flow of utab tabbing
1. [Sign in](#sign-in) ログイン
1. [Participant registration](#participants) 参加者登録
1. [Create allocation](#allocation) R1対戦表作成
1. [Check raw results](#raw-results) R1送信された結果の確認
1. [Create allocation](#allocation) R2対戦表作成
1. [Check raw results](#raw-results) R2送信された結果の確認
1. ...
1. [Get tournament summary](#summarize-results) 結果集計

### Tournaments

#### Sign-in
Click "Sign-in" to sign-in as a tournament organizer.

右上の"Sign-in"ボタンをクリックします.
![tournaments](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/tournaments.png)
Sign-in dialog.

ログイン画面が出てきます.
![sign-in](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/adminLogin.png)
Enter your name and password.

名前とパスワードを入力してください.
![sign-in-written](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/adminLogin-written.png)

ログイン後右上のギアアイコンをクリックしてください.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/tournamentsAdminLoggedIn.png)

トーナメントを選択するとそのトーナメント管理画面に移ります.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/admintournaments.png)

#### Edit

preparing...

 #### Create

preparing...

### Participants

#### Register Teams/Adjudicators/Venues/Speakers/Institutions

##### Import from csv
preparing...

##### create manually
preparing...

### Rounds

#### Setup Rounds
preparing...

#### Edit a Round
preparing...

### Allocation

画面のAllocationボタンをクリックして対戦表管理画面に入ります.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/admintournament.png)

#### Create Draw & Allocation

The screen is divided into 2 parts.
1. Draw & Allocation table.
1. List of waiting participants not appearing in the above table.

画面は2つの部分に分かれます.

一つは対戦表編集部分. もう一つはチーム・ジャッジ・部屋のリストです.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/allocation-top.png)

On bottom of the first part is the operation buttons.

対戦表編集部分の下の方には操作パネルがあります.

##### Request
Request the server to create Draw & Allocation.

対戦表をリクエストします.(基本的にデフォルト設定で大丈夫です)
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/allocation-bottom.png)

###### Options
preparing...

##### Adjust
By hovering on the cell, other cells are colored. Color legend is available on the bottom legend part.

By clicking the cell, detailed information on the cell will be displayed.

対戦表の各セル(チーム・ジャッジ・部屋)上をマウスホバーすると, 他のセルに色がつきます. 色の意味は右下に並べてあります.
セルをクリックするとその詳細が出てきます.

Manually adjust the allocation by drag & drop. **You need to save the draw after revision.**

ドラッグ&ドロップで対戦表を編集できます. 編集後に保存するのを忘れずに.

##### Save or Update
Click the floppy icon to save or Update the requested/adjusted Draw to the database.

フロッピーアイコンをクリックすると保存することができます.
![before-save](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/allocation-requested-bottom.png)
Then,
![saved](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/allocation-requested-bottom-saved.png)

If you update the draw, the updated time will be displayed to participants on participant draw page.

対戦表を変更すると, 右上に変更日時が表示されます. (参加者にも表示されます)
##### Release

Release the draw. By clicking the buttons with eye icons, draw/allocation is released and become visible to participants. **You are recommended to release it after draw adjustment.**

左の2つのアイコンをクリックすると対戦表を公開します. (編集が全て終わってから公開するのが良いと思います)
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/allocation-requested-bottom-visible.png)

##### Remove
preparing...

### Raw Results

画面のResultボタンをクリックして結果管理画面に入ります.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/admintournament.png)

Results are grouped by its senders.

送信された結果の生データは送っていたジャッジごとにグループ化されます.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/results-one-collected.png)
You can group results by its target.

評価される側ごとにグループ化することもできます.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/results-sort-by-target.png)

Clicking the group, you see the details.

それぞれをクリックすると, 詳細が見れます.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/results-opened.png)
#### Remove(Unrecommended)
By clicking the cross button, you can remove the result. 
** Make sure you remove both team results and speaker results sent from the same adjudicator ** 

☓ボタンで消去できます(非推奨). 再度送信できるようにするために結果を消去する際は, 同一送信者の送信した結果すべてを消すようにしてください.

#### Edit
Edit tournament result. **When you edit the win pts(win=1, lose=0) of a team, you need to also modify the opponent's win pts.

トーナメント結果を編集します. あるチームの勝ち負けを編集した際には, その対戦相手の勝ち負けも変えてください.

#### Summarize Results


画面のCompile Resultsボタンをクリックして結果集計ダイアログを出します.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/admintournament.png)

Summarize results in specified rounds. Unsent raw results are shown below the dialog. 

選択したラウンドの結果を集計します. 集まっていない結果が下に赤文字で表示されます.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/compileDialog.png)
##### Table
Rankings are available in the table tab.

![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/compiled-table-top.png)
Click the Download button below to download the table.
下の部分にはダウンロードボタンがあります.
![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/compiled-table-bottom.png)
##### Slides
Slideshows are available in the slide tab.

![](https://github.com/taulukointipalvelut/utab-view-future/blob/master/docs/screenshots/compiled-slides.png)
##### Graphs
preparing...