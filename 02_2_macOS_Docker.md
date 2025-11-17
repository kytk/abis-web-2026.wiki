- [はじめに](#anchor0)
- [隠しファイルが作成されないための設定](#anchorA)
- [128GB以上ある内蔵SSD/HDD領域の確保](#anchorB)
- [1TB以上ある外付けSSDの準備](#anchorC)
- [FreeSurfer ライセンスの入手](#anchorD)
- [Docker Desktop のインストール](#anchorE)
- [Docker Desktop の実行](#anchorF)
- [Docker Desktop の設定](#anchorG)
- [Docker イメージのダウンロード](#anchorH)
- [コンテナの起動](#anchorI)
- [Webブラウザから Lin4Neuro にアクセス](#anchorJ)
- [コンテナの終了と再開](#anchorK)
- [コンテナの削除](#anchorL)
- [トラブルシューティング](#anchorM)

<a id="anchor0"></a>

## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません**。

- チュートリアルは完全オンライン開催ですが、ここに示す Docker + Lin4Neuro の組み合わせで参加することで、チューターや講師による手厚いサポートが受けることができます。脳画像解析の初心者の方々は記載されている通りに事前準備を行いチュートリアルへ参加することを強く推奨します。

- 準備ができた方は、[2025年12月](https://github.com/kytk/abis-web-2026/wiki/03_1_202512)、2026年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

- Lin4Neuroのダウンロードで約30GBダウンロードします。Pocket Wi-Fiなどでは契約の上限に達してしまう可能性もありますので、職場やご自宅のLAN環境から作業してください。


<a id="anchorA"></a>

## 隠しファイルが作成されないための設定

- macOSはデフォルトで、 `.DS_Store` `._ファイル名` というファイルを作成します。これが共有フォルダの中に作成されると Docker Desktopがうまく動作しなくなります。そのため、これが作られないようにします。

- macOSの「ユーティリティ」→ 「ターミナル」と選んでターミナルを起動し、以下のコマンドを入力（もしくはコピペ）してください。

    ```
    defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool TRUE
    ```

- その後、以下を実行し、Finderを再起動します。

    ```
    killall Finder
    ```

- この設定を行っても通常の利用には問題ありません。影響があるとすれば、外付けドライブやNASでフォルダ表示のレイアウトが毎回リセットされる程度で、システムやファイル自体には影響しません。
- もし、この機能を元に戻すには、先のコマンドの TRUE を FALSE にして実行すれば大丈夫です。
- 以下は今は実行しないでください。戻したい時にのみ実行してください。

    ```
    # チュートリアルが終わった後に実行してください
    defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool FALSE 
    ```

- なお、外付けSSDをその他のmacに接続したら、隠しファイルはできてしまいますので、できれば、外付けSSDはチュートリアル専用にしておいていただくと、トラブルが少ないと思います。


<a id="anchorB"></a>

## 128GB以上ある内蔵SSD/HDD領域の確保

- チュートリアルで使う Lin4Neuro はコンテナイメージやコンテナを含めると約110GBを使用します。また、Docker Desktopは約3GB使用します。このため、お使いのMacの内蔵ディスクが128GB以上あいていることをご確認ください。

<a id="anchorC"></a>

## 1TB以上ある外付けSSDの準備

- チュートリアルはすべてコンテナ内で作業しますが、テキストなどはすべて外付けのSSDに保存することを想定しております。そのようにすることで、テキストや画像などをmacOSからも見ることができます。空き領域が1TB以上ある外付けSSDを準備することをお勧めします。もちろん十分な容量のある内蔵ハードディスクをお使いの方はそちらで構いません。なお、外付けデバイスは若干ですが速度が落ちます。速度の観点からは USB3.0接続の外付けSSDを推奨します。

- 外付けSSDの中に "share" フォルダを作成してください。

    <img src="img/docker-mac-01.svg" >

<a id="anchorD"></a>

## FreeSurferのライセンスの入手

- 以下のリンクに必要事項を記載すると、メールアドレスに license.txt が送付されます。

    - https://surfer.nmr.mgh.harvard.edu/registration.html

- 送付された license.txt を外付けドライブの share の中に保存してください。


<a id="anchorE"></a>

## Docker Desktop のインストール

- Docker Desktopのインストーラーを下記から入手します。

    - Apple silicon
        - https://desktop.docker.com/mac/main/arm64/Docker.dmg

    - Intel mac
        - https://desktop.docker.com/mac/main/amd64/Docker.dmg

- もし、macOSが12.xのように古い場合は最新のバージョンがインストールできません。その場合は、以下のリンクから ver.4.39をインストールしてください。

    - https://docs.docker.com/desktop/release-notes/#4390

- インストーラーを実行し、通常のプログラムのようにインストールします。

- Apple siliconの方は、以下の画面のように、Rosettaのインストール画面が出ることがあります。その場合は、インストールしてください。

    <img src="img/docker-mac-02.svg" >

- もし、出ない場合は、ターミナルから以下のコマンドを実行し、Rossetta をインストールしてください。(インストールできなかったとしても大きな問題はないので、 `Installing Rosetta 2 on this system is not supported.` と出た場合は気にされないでください)

    ```
    softwareupdate --install-rosetta --agree-to-license
    ```

<a id="anchorF"></a>

## Docker Desktop の実行

- Docker Desktop を実行します。
- Subscription Service Agreement は "Accept" を選択します。（費用は請求されません）

    <img src="img/docker-mac-03.svg" >

- 次に "Welcome to Docker" という画面になりますが、Dockerのアカウントを作成しないのであれば、 "Skip" を選択します。

    <img src="img/docker-mac-04.svg" >

- Welcome Survey が出た場合、 "Skip" を選択します。（出ない場合もあります）
- Sign in の画面も "Skip" を選択します。（出ない場合もあります）
- その後、Docker Desktop のメイン画面となります。この後、設定に入りますので、画面右上の歯車アイコンをクリックします。

    <img src="img/docker-mac-05.svg" >


<a id="anchorG"></a>

## Docker Desktop の設定

- 設定で、画面左のサイドパネルから "Resources" を選択します。
- "Advanced" のタブで、"CPU limit" を 4, "Memory Limit" を 8GB に設定します。

    <img src="img/docker-mac-06.svg" >

- 同じ画面を下にスクロールし、 "Disk usage limit" を 128GB に設定します。（システムディスクの空き容量が大きい方は、もっと大きく設定しても大丈夫ですが、空き容量を超えないようにしてください）
- 設定が終わったら、 "Apply & Restart" をクリックして、 Docker Desktop を再起動します。

    <img src="img/docker-mac-07.svg" >

<a id="anchorH"></a>

## Dockerイメージのダウンロード

- Dockerでは「コンテナ」を操作します。
- このコンテナは、処理に必要なソフトなどがまとめて入っているものと考えてください。
- コンテナは、「コンテナイメージ」から生成します。
- チュートリアルのコンテナイメージは、 Docker Hub に登録してあり、そこからダウンロードします。

    <img src="img/docker-mac-08.svg" >

- Docker Desktopの "Search" ダイアログに **kytk/abis-2026** と入力してください。
- Tag が "latest" となっていることを確認し、 "Pull" をクリックします。

    <img src="img/docker-mac-09.svg" >

- 約30GBのコンテナイメージがダウンロードされ、展開されます。
- 環境によりますが、40-50分程度かかります。
- kytk/abis-2026 の部分をクリックすると、プログレスバーが表示されますので、どの程度ダウンロードされたかを把握できます。

    <img src="img/docker-mac-10.svg" >
    <img src="img/docker-mac-11.svg" >

- ダウンロードが終わると、以下のような画面になります。

    <img src="img/docker-mac-12.svg" >

- コンテナイメージのダウンロード後、左サイドバーの "Images" をクリックします。Image IDの冒頭が "2b55" で始まっていれば最新版です。
- なお、スクリーンショットは Intel mac で作成しました。Apple siliconの macOSの場合、kytk/abis-2026 の後に、 !AMD64 のような表示がされます。これは、問題ありません。

    <img src="img/docker-mac-13.svg" >

<a id="anchorI"></a>

## コンテナの起動

- Docker Desktop からLin4Neuroのコンテナを起動します。コンテナイメージ横の ▷ をクリックします。

    <img src="img/docker-mac-14.svg" >

- "Optional settings" の右側の 下矢印をクリックします。

    <img src="img/docker-mac-15.svg" >

- 以下のように入力していきます。Environmental variables は2つ入力しますが、入力項目を増やすには、右にある "+" をクリックします。

    - Container nameの枠: abis
    - Ports: 6080
    - Volumes
        - Host path: 外付けSSDの share ( "…" をクリックしてGUIで指定)
        - Container path: /home/brain/share
    - Environmental variables
        - platform linux/amd64
        - shm-size 2g

- 設定できたら、 "Run" を押してコンテナを起動します。

    <img src="img/docker-mac-16.svg" >

- 無事に起動すると、以下のような画面になります。

    <img src="img/docker-mac-17.svg" >

- ここまででDocker Desktopの作業は終了です。最小化してかまいません。
- これで Lin4Neuro のコンテナが起動しました。

<a id="anchorJ"></a>

## Webブラウザから Lin4neuro にアクセス

- 起動したコンテナには、ウェブブラウザからアクセスできます。
- 普段お使いのウェブブラウザを起動し、アドレスに以下を入力します。スクリーンショットは Safari となります。

    - localhost:6080/vnc.html

- 画面左側の歯車アイコンをクリックし、 Scaling Mode を "Local Scaling" に変更します。

    <img src="img/docker-mac-18.svg" >

- "Connect" をクリックすると、パスワードを聞かれます。パスワードは **lin4neuro** となります。

    <img src="img/docker-mac-19.svg" >

- 起動した Lin4Neuro の画面は以下のようになります。

    <img src="img/docker-mac-20.svg" >

- それぞれのパネルのアイコンの役割は以下のようになります。

    <img src="img/docker-mac-21.svg" >

- macOSでの文字列をコンテナ内のLinuxにコピーしたい場合、もしくは逆にLinuxの画面内の文字列をmacOSにコピーしたい場合は、画面左端にあるクリップボードを使用します。

    <img src="img/docker-mac-22.svg" >

- ここまで来たら、チュートリアルの各回のセットアップのページに移動してください。


<a id="anchorK"></a>

## コンテナの終了と再開

- コンテナを終了するためには、まずは、Linuxが起動しているブラウザを閉じます。
- Docker Desktop のサイドバーの "Containers" をクリックします。
- コンテナの停止ボタン ■ で停止します。

    <img src="img/docker-mac-23.svg" >

- コンテナを再開するには、開始/再開ボタン ▷ をクリックするだけです。

    <img src="img/docker-mac-24.svg" >

- コンテナは何もしないと約300MBのメモリを消費します。コンテナを停止することで、そのメモリ消費がなくなります。
- 準備が終わったら、停止して問題ありません。ただ、再開する時は、必ず、外付けSSDを接続してから、再開するようにしてください。そうしないとエラーとなります。
- 停止しておけば、PCの電源を落としても、再度起動した時に、外付けSSDを接続した後に、コンテナを再開すれば最初のコマンドをタイプせずにそのままウェブブラウザから Lin4Neuro にアクセスできます。

<a id="anchorL"></a>

----

- ここまで準備ができた方は、[2025年12月](https://github.com/kytk/abis-web-2026/wiki/03_1_202512)、2026年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

----



## コンテナの削除

- コンテナが不要になったら停止して削除します。
- 左サイドパネルの "Containers" からコンテナを停止し、ゴミ箱ボタンで削除します。
- コンテナイメージも削除したい場合は、 "Images" から削除します。なお、チュートリアルが終わるまでは削除しないでください。

<a id="anchorM"></a>

## トラブルシューティング

- Docker Desktop は、様々な不具合があることがあります。もし、うまくいかないようでしたら、一度、しっかりアンインストールしてから再インストールした方がよいことが多いです。
- 再インストールは、他の macOS のアプリケーションのように、ただアプリケーションフォルダから削除するのではなく、以下のようにしてください。
    - コンテナをすべて停止します。
    - macOSの上のメニューから、Docker Desktop のアイコンを右クリックし、 "Troubleshoot" をクリックします。
    - Troubleshoot の画面で、 "Uninstall" をクリックします。

    <img src="img/docker-mac-25.svg" >

- 2025年1月より前に Docker Desktop をインストールされた方は、Apple に マルウェアとして誤認識されるという事態が発生します。その場合、以下のような画面が表示されます。

    <img src="img/docker_malware_warning.png" width="50%">
    <img src="img/docker_malware_warning2.png" width="50%">

- このような場合の対処法がいくつか紹介されているので、それらをご参考にして Docker Desktop の過去のバージョンを削除し、最新バージョンをインストールしてください。

    - [Docker Desktopがマルウェア扱いされてしまった時の対処](https://qiita.com/rena_n/items/f77a40bfd91872b68153)
    - [Mac版Docker Desktopがマルウェア扱いされる場合の対処法](https://zenn.dev/persona/articles/d2a73584d85f73)

