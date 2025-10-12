- [はじめに](#anchor0)
- [128GB以上ある内蔵SSD/HDD領域の確保](#anchorA)
- [1TB以上ある外付けSSDの準備](#anchorB)
- [FreeSurfer ライセンスの入手](#anchorC)
- [Docker Desktop のインストール](#anchorD)
- [Docker Desktop の実行](#anchorE)
- [ABiS用 Lin4Neuro の Docker イメージのダウンロード](#anchorF)
- [コンテナの起動](#anchorG)
- [Webブラウザから Lin4Neuro にアクセス](#anchorH)
- [コンテナの終了と再開](#anchorI)
- [コンテナの削除](#anchorJ)

<a id="anchor0"></a>

## はじめに

- **チュートリアルの準備には、約4-5時間必要となります。時間に十分に余裕をもって準備をされてください。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません**。

- チュートリアルは完全オンライン開催ですが、ここに示す Docker + Lin4Neuro の組み合わせで参加することで、チューターや講師による手厚いサポートが受けることができます。脳画像解析の初心者の方々は記載されている通りに事前準備を行いチュートリアルへ参加することを強く推奨します。

- 準備ができた方は、1月、2月、3月のデータ入手をしていただきますので、そちらのページに移動してください。

- Lin4Neuroのダウンロードで約30GBダウンロードします。Pocket Wi-Fiなどでは契約の上限に達してしまう可能性もありますので、職場やご自宅のLAN環境から作業してください。


<a id="anchorA"></a>

## 128GB以上ある内蔵SSD/HDD領域の確保

- チュートリアルで使う Lin4Neuro はコンテナイメージやコンテナを含めると約110GBを使用します。また、Docker Desktopは約3GB使用します。このため、WindowsのCドライブが128GB以上あいていることをご確認ください。

<a id="anchorB"></a>

## 1TB以上ある外付けSSDの準備

- チュートリアルはすべてコンテナ内で作業しますが、テキストなどはすべて外付けのSSDに保存することを想定しております。そのようにすることで、テキストや画像などをWindowsからも見ることができます。空き領域が1TB以上ある外付けSSDを準備することをお勧めします。もちろん十分な容量のある内蔵ハードディスクをお使いの方はそちらで構いません。なお、外付けデバイスは若干ですが速度が落ちます。速度の観点からは USB3.0接続の外付けSSDを推奨します。
- 外付けSSDの中に "share" フォルダを作成してください。

    <img src="img/docker-win-01.png" width=70%>

<a id="anchorC"></a>

## FreeSurferのライセンスの入手

- 以下のリンクに必要事項を記載すると、メールアドレスに license.txt が送付されます。

    - https://surfer.nmr.mgh.harvard.edu/registration.html

- 送付された license.txt を外付けドライブの share の中に保存してください。


<a id="anchorD"></a>

## Docker Desktop のインストール

- Docker Desktopのインストーラーを下記から入手します。

    - https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe

- インストーラーを実行し、通常のインストール後、PCを再起動してください。


<a id="anchorE"></a>

## Docker Desktop の実行

- Docker Desktop を実行します。
- Subscription Service Agreement は "Accept" を選択します。（費用は請求されません）

    <img src="img/docker-win-02.png" width=70%>

- 次に "Welcome to Docker" という画面になりますが、Dockerのアカウントを作成しないのであれば、 "Skip" を選択します。

    <img src="img/docker-win-03.png" width=70%>

- Welcome Survey が出た場合、 "Skip" を選択します。（出ない場合もあります）
- Sign in の画面も "Skip" を選択します。（出ない場合もあります）
- その後、Docker Desktop のメイン画面となります。

    <img src="img/docker-win-04.png" width=70%>

<a id="anchorF"></a>

## Dockerイメージのダウンロード

- Dockerでは「コンテナ」を操作します。
- このコンテナは、処理に必要なソフトなどがまとめて入っているものと考えてください。
- コンテナは、「コンテナイメージ」から生成します。
- チュートリアルのコンテナイメージは、 Docker Hub に登録してあり、そこからダウンロードします。

    <img src="img/docker-win-05.png" width=70%>

- Docker Desktopの "Search" ダイアログに **kytk/abis-2026** と入力してください。
- Tag が "latest" となっていることを確認し、 "Pull" をクリックします。

    <img src="img/docker-win-06.png" width=70%>

- 約30GBのコンテナイメージがダウンロードされ、展開されます。
- 環境によりますが、40-50分程度かかります。
- kytk/abis-2026 の部分をクリックすると、プログレスバーが表示されますので、どの程度ダウンロードされたかを把握できます。

    <img src="img/docker-win-07.png" width=70%>
    <img src="img/docker-win-08.png" width=70%>

- ダウンロードが終わると、以下のような画面になります。

    <img src="img/docker-win-09.png" width=70%>

- コンテナイメージのダウンロード後、左サイドバーの "Images" をクリックします。Image IDの冒頭が "ed6e" で始まっていれば最新版です。

    <img src="img/docker-win-10.png" width=70%>

<a id="anchorG"></a>

## コンテナの起動

- Docker Desktop からLin4Neuroのコンテナを起動します。
- Windowsでは、コンテナの起動はターミナルで実行します。
- Docker Desktopの右下のターミナルアイコンをクリックします。

    <img src="img/docker-win-11.png" width=70%>

- 初回のみ、 "Enable" をクリックします。

    <img src="img/docker-win-12.png" width=70%>

- そうすると、下にターミナルが表示されます。

    <img src="img/docker-win-13.png" width=70%>

- デフォルトでは、"Walkthroughs" というガイドが表示されていますが、それは不要なので、閉じましょう。そうすると、以下のようになるはずです。

    <img src="img/docker-win-14.png" width=70%>

- 先程、作成した share のパスに移動します。外付けドライブが Dドライブの場合は、以下のようになります。


    ```
    cd D:\share

    ```

- スクリーンショットの環境では、外付けSSDはEドライブになっていますので、Eドライブになっています。これは皆様の環境に合わせてください。

    <img src="img/docker-win-15.png" width=70%>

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

    <img src="img/docker-win-16.png" width=70%>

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

    <img src="img/docker-win-17.png" width=70%>

- ここまででDocker Desktopの作業は終了です。最小化してかまいません。
- これで Lin4Neuro のコンテナが起動しました。

<a id="anchorH"></a>

## Webブラウザから Lin4neuro にアクセス

- 起動したコンテナには、ウェブブラウザからアクセスできます。
- 普段お使いのウェブブラウザを起動し、アドレスに以下を入力します。

    - localhost:6080/vnc.html

- 画面左側の歯車アイコンをクリックし、 Scaling Mode を "Local Scaling" に変更します。

    <img src="img/docker-win-18.png" width=70%>

- "Connect" をクリックすると、パスワードを聞かれます。パスワードは **lin4neuro** となります。

    <img src="img/docker-win-19.png" width=70%>

- 起動した Lin4Neuro の画面は以下のようになります。

    <img src="img/docker-win-20.png" width=70%>

- それぞれのパネルのアイコンの役割は以下のようになります。

    <img src="img/docker-win-21.png" width=70%>

- Windowsでの文字列をコンテナ内のLinuxにコピーしたい場合、もしくは逆にLinuxの画面内の文字列をWindowsにコピーしたい場合は、画面左端にあるクリップボードを使用します。

    <img src="img/docker-win-22.png" width=70%>

- ここまで来たら、チュートリアルの各回のセットアップのページに移動してください。


<a id="anchorI"></a>

## コンテナの終了

- コンテナを終了するためには、まずは、Linuxが起動しているブラウザを閉じます。
- Docker Desktop のサイドバーの "Containers" をクリックします。

- もし、"Walkthroughs" の画面が出ているようでしたら、その部分を閉じます。

    <img src="img/docker-win-23.png" width=70%>

- コンテナの停止ボタン ■ で呈し、開始/再開ボタン ▷ で再開します。

    <img src="img/docker-win-24.png" width=70%>
    <img src="img/docker-win-25.png" width=70%>

- コンテナは何もしないと約300MBのメモリを消費します。コンテナを終了することで、そのメモリ消費がなくなります。
- 準備が終わったら、停止して問題ありません。ただ、再開する時は、必ず、外付けSSDを接続してから、再開するようにしてください。そうしないとエラーとなります。
- 停止しておけば、PCの電源を落としても、再度起動した時に、外付けSSDを接続した後に、コンテナを再開すれば最初のコマンドをタイプせずにそのままウェブブラウザから Lin4Neuro にアクセスできます。


<a id="anchorJ"></a>

## コンテナの削除

- コンテナが不要になったら停止して削除します。
- 左サイドパネルの "Containers" からコンテナを停止し、ゴミ箱ボタンで削除します。
- コンテナイメージも削除したい場合は、 "Images" から削除します。なお、チュートリアルが終わるまでは削除しないでください。


