- [はじめに](#anchor0)
- [128GB以上ある内蔵SSD/HDD領域の確保](#anchorA)
- [1TB以上ある外付けSSDの準備](#anchorB)
- [FreeSurfer ライセンスの入手](#anchorC)
- [Docker Desktop のインストール](#anchorD)
- [Docker Desktop の実行](#anchorE)
- [Docker イメージのダウンロード](#anchorF)
- [コンテナの起動](#anchorG)
- [Webブラウザから Lin4Neuro にアクセス](#anchorH)
- [コンテナの終了と再開](#anchorI)
- [コンテナの削除](#anchorJ)

<a id="anchor0"></a>

## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません**。

- チュートリアルは完全オンライン開催ですが、ここに示す Docker + Lin4Neuro の組み合わせで参加することで、チューターや講師による手厚いサポートが受けることができます。脳画像解析の初心者の方々は記載されている通りに事前準備を行いチュートリアルへ参加することを強く推奨します。

- 準備ができた方は、[2025年12月](https://github.com/kytk/abis-web-2026/wiki/03_1_202512)、2026年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

- Lin4Neuroのダウンロードで約30GBダウンロードします。Pocket Wi-Fiなどでは契約の上限に達してしまう可能性もありますので、職場やご自宅のLAN環境から作業してください。


<a id="anchorA"></a>

## 128GB以上ある内蔵SSD/HDD領域の確保

- チュートリアルで使う Lin4Neuro はコンテナイメージやコンテナを含めると約110GBを使用します。また、Docker Desktopは約3GB使用します。このため、WindowsのCドライブが128GB以上あいていることをご確認ください。

<a id="anchorB"></a>

## 1TB以上ある外付けSSDの準備

- チュートリアルはすべてコンテナ内で作業しますが、テキストなどはすべて外付けのSSDに保存することを想定しております。そのようにすることで、テキストや画像などをWindowsからも見ることができます。空き領域が1TB以上ある外付けSSDを準備することをお勧めします。もちろん十分な容量のある内蔵ハードディスクをお使いの方はそちらで構いません。なお、外付けデバイスは若干ですが速度が落ちます。速度の観点からは USB3.0接続の外付けSSDを推奨します。
- 外付けSSDの中に "share" フォルダを作成してください。

    <img src="img/docker-win-01.svg" >

<a id="anchorC"></a>

## FreeSurferのライセンスの入手

- 以下のリンクに必要事項を記載すると、メールアドレスに license.txt が送付されます。

    - https://surfer.nmr.mgh.harvard.edu/registration.html

- 送付された license.txt を外付けドライブの share の中に保存してください。


<a id="anchorD"></a>

## Docker Desktop のインストール

- Docker Desktopのインストーラーを下記から入手します。

    - https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe

- インストーラーを実行し、通常のプログラムのようにインストールします。


<a id="anchorE"></a>

## Docker Desktop の実行

- Docker Desktop を実行します。
- Subscription Service Agreement は "Accept" を選択します。（費用は請求されません）

    <img src="img/docker-win-02.svg" >

- 次に "Welcome to Docker" という画面になりますが、Dockerのアカウントを作成しないのであれば、 "Skip" を選択します。

    <img src="img/docker-win-03.svg" >

- Welcome Survey が出た場合、 "Skip" を選択します。（出ない場合もあります）
- Sign in の画面も "Skip" を選択します。（出ない場合もあります）
- その後、Docker Desktop のメイン画面となります。

    <img src="img/docker-win-04.svg" >

<a id="anchorF"></a>

## Dockerイメージのダウンロード

- Dockerでは「コンテナ」を操作します。
- このコンテナは、処理に必要なソフトなどがまとめて入っているものと考えてください。
- コンテナは、「コンテナイメージ」から生成します。
- チュートリアルのコンテナイメージは、 Docker Hub に登録してあり、そこからダウンロードします。

    <img src="img/docker-win-05.svg" >

- Docker Desktopの "Search" ダイアログに **kytk/abis-2026** と入力してください。
- Tag が "latest" となっていることを確認し、 "Pull" をクリックします。

    <img src="img/docker-win-06.svg" >

- 約30GBのコンテナイメージがダウンロードされ、展開されます。
- 環境によりますが、40-50分程度かかります。
- kytk/abis-2026 の部分をクリックすると、プログレスバーが表示されますので、どの程度ダウンロードされたかを把握できます。

    <img src="img/docker-win-07.svg" >
    <img src="img/docker-win-08.svg" >

- ダウンロードが終わると、以下のような画面になります。

    <img src="img/docker-win-09.svg" >

- コンテナイメージのダウンロード後、左サイドバーの "Images" をクリックします。Image IDの冒頭が "ed6e" か "2b55" から始まっていれば最新版です。

    - 注: Dockerイメージには ID と Digest という2つの情報があります。今回のabis-2026　の Image ID と Digest は以下になっています。
        - Image ID: 2b5585381469
        - Digest: sha256:ed6e945a59244b1e2d8729f7782e42cb85e0a2ea9ebc8052f26188fbcc64c5e3
    - Docker Desktop で、"ID" に、Image IDが出る場合と、Digest の sha256 の後の文字列が出る場合があります。

    <img src="img/docker-win-10.svg" >

<a id="anchorG"></a>

## コンテナの起動

- Docker Desktop からLin4Neuroのコンテナを起動します。
- Windowsでは、コンテナの起動はターミナルで実行します。
- Docker Desktopの右下のターミナルアイコンをクリックします。

    <img src="img/docker-win-11.svg" >

- 初回のみ、 "Enable" をクリックします。

    <img src="img/docker-win-12.svg" >

- そうすると、下にターミナルが表示されます。

    <img src="img/docker-win-13.svg" >

- デフォルトでは、"Walkthroughs" というガイドが表示されていますが、それは不要なので、閉じましょう。そうすると、以下のようになるはずです。

    <img src="img/docker-win-14.svg" >

- 先程、作成した share のパスに移動します。外付けドライブが Dドライブの場合は、以下のようになります。


    ```
    cd D:\share

    ```

- スクリーンショットの環境では、外付けSSDはEドライブになっていますので、Eドライブになっています。これは皆様の環境に合わせてください。

    <img src="img/docker-win-15.svg" >

- これでコンテナを実行する準備ができました。ターミナルに以下をタイプします。（コピペでも大丈夫です）バッククォート *`* をタイプして実行することにより、1行で入力すると同じ意味になります。

    ```
    docker run `
    --name abis `
    --shm-size 2g `
    -v ${PWD}:/root/share `
    --privileged `
    -d -p 6080:6080 `
    kytk/abis-2026:latest

    ```

- 起動したコンテナのIDが表示されます。文字列は人によって異なります。

    <img src="img/docker-win-16.svg" >

- 上記のコマンドは以下のような意味になります。
    - `docker run` : コンテナを実行
    - `--name abis` : コンテナ名を abis とする
    - `--shm-size 2g` : 共有メモリのサイズを 2GB に設定（デフォルトは 64MBであり、脳画像解析ではエラーとなる場合がある）
    - `-v D:\share:/root/share` : shareフォルダを、コンテナ内の /root/share として共有
    - `--privileged` : 外付けディスクにアクセスするために必要
    - `-d` : バックグラウンドで実行
    - `-p 6080:6080` : ホストの 6080番ポートをコンテナの6080番ポートに接続
    - `kytk/abis-2026:latest` : コンテナのベースとなるコンテナイメージ

- コンテナを起動した後のDocker Desktopの画面は、下のような画像になるはずです。

    <img src="img/docker-win-17.svg" >

- ここまででDocker Desktopの作業は終了です。最小化してかまいません。
- これで Lin4Neuro のコンテナが起動しました。

<a id="anchorH"></a>

## Webブラウザから Lin4neuro にアクセス

- 起動したコンテナには、ウェブブラウザからアクセスできます。
- 普段お使いのウェブブラウザを起動し、アドレスに以下を入力します。

    - localhost:6080/vnc.html

- 画面左側の歯車アイコンをクリックし、 Scaling Mode を "Local Scaling" に変更します。

    <img src="img/docker-win-18.svg" >

- "Connect" をクリックすると、パスワードを聞かれます。パスワードは **lin4neuro** となります。

    <img src="img/docker-win-19.svg" >

- 起動した Lin4Neuro の画面は以下のようになります。

    <img src="img/docker-win-20.svg" >

- それぞれのパネルのアイコンの役割は以下のようになります。

    <img src="img/docker-win-21.svg" >

- Windowsでの文字列をコンテナ内のLinuxにコピーしたい場合、もしくは逆にLinuxの画面内の文字列をWindowsにコピーしたい場合は、画面左端にあるクリップボードを使用します。

    <img src="img/docker-win-22.svg" >

- ここまで来たら、チュートリアルの各回のセットアップのページに移動してください。


<a id="anchorI"></a>

## コンテナの終了と再開

- コンテナを終了するためには、まずは、Linuxが起動しているブラウザを閉じます。
- Docker Desktop のサイドバーの "Containers" をクリックします。

- もし、"Walkthroughs" の画面が出ているようでしたら、その部分を閉じます。

    <img src="img/docker-win-23.svg" >

- コンテナの停止ボタン ■ で停止します。

    <img src="img/docker-win-24.svg" >

- コンテナを再開するには、開始/再開ボタン ▷ をクリックするだけです。

    <img src="img/docker-win-25.svg" >

- コンテナは何もしないと約300MBのメモリを消費します。コンテナを停止することで、そのメモリ消費がなくなります。
- 準備が終わったら、停止して問題ありません。ただ、再開する時は、必ず、外付けSSDを接続してから、再開するようにしてください。そうしないとエラーとなります。
- 停止しておけば、PCの電源を落としても、再度起動した時に、外付けSSDを接続した後に、コンテナを再開すれば最初のコマンドをタイプせずにそのままウェブブラウザから Lin4Neuro にアクセスできます。

<a id="anchorJ"></a>

----

- ここまで準備ができた方は、[2025年12月](https://github.com/kytk/abis-web-2026/wiki/03_1_202512)、2026年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。

----

## コンテナの削除

- コンテナが不要になったら停止して削除します。
- 左サイドパネルの "Containers" からコンテナを停止し、ゴミ箱ボタンで削除します。
- コンテナイメージも削除したい場合は、 "Images" から削除します。なお、チュートリアルが終わるまでは削除しないでください。

