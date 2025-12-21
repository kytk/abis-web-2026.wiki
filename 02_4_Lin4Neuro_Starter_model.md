**注意** このページは現在構築中です。

アミュレット社から[Lin4Neuro Starter model](https://www.amulet.co.jp/solutions/lin4neuro_starter/)が発売されています(2024年12月現在、税込み188320円、ディスプレイ、キーボード、マウス別)。アミュレット社の厚意で、ABiSチュートリアル用にセットアップが完了したものをご準備いただけます。上記のリンクから見積もりをとる際、「ご質問・ご要望等」に、「2025年1月〜3月のABiS MRI画像解析チュートリアルに使用する設定でお願いします」と記載してください。なお、納期は1週間かかりますので、注文される場合は、早めにご注文ください。

COI: 根本清貴は、Lin4Neuroを開発していますが、アミュレット社からは報酬を受けていません。アミュレット社は、Lin4Neuroの目指す精神に賛同してくださり、Lin4Neuroがプリインストールされたハードウェアを出荷してくださっています。

## Powerstep Tower for Lin4Neuro, Lin4Neuro Starter model をすでにご購入の方へのインストラクション

- Lin4Neuro 22.04 を前提にしています。もし、お使いのマシンが 20.04 の場合、個別に相談してください。
- ご自身のバージョンは以下で確認できます。

    ```
    cat /etc/lsb_release
    ```

- 以下で、lin4neuro-jammy をアップデートします。

    ```
    cd ~/git/lin4neuro-jammy
    git pull
    ```



### FreeSurfer

### FreeSurferのインストール

- FreeSurfer のライセンスを取得してください。https://surfer.nmr.mgh.harvard.edu/registration.html　に必要事項を記入すると、licnse.txt が添付されたメールが送られてきます。それを、Lin4Neuroの Donwloads の下に保存してください。

- 以下で、FreeSurfer 8.1.0 のインストールを実行します。

    ```
    cd installer-scripts
    ./freesurfer8.1.0_installer.sh
    ```

- まず、以下の質問が出ます。これは `yes` とタイプしてください。

    ```
    This script will download and install Freesurfer in Ubuntu
    You need to prepare license.txt beforehand.
    license.txt should be placed in /home/kiyotaka/Downloads
    Are you sure you want to begin the installation of FreeSurfer? (yes/no)
    ```

- そうすると、インストールがはじまります。数時間かかると思ってください。インストールが終わると以下の画面になります。

    ```
    Installation finished!
    If you have installed previous version of FreeSurfer, please check
    ~/.bash_aliases and suppress the previous version
    Now close this terminal, open another terminal, then run freeview.
    ```

- ターミナルを一度終了し、新たにターミナルを起動してください。ターミナルの上に以下の表示がされていることを確認してください。

    ```
    -------- freesurfer-linux-ubuntu22_x86_64-8.1.0-20250719-f30dfed --------
    Setting up environment for FreeSurfer/FS-FAST (and FSL)
    FREESURFER_HOME   /usr/local/freesurfer/8.1.0
    FSFAST_HOME       /usr/local/freesurfer/8.1.0/fsfast
    FSF_OUTPUT_FORMAT nii.gz
    SUBJECTS_DIR      /home/brain/freesurfer/8.1.0/subjects
    MNI_DIR           /usr/local/freesurfer/8.1.0/mni
    FSL_DIR           /usr/local/fsl
    ```

- もし、FreeSurferの前のバージョンもあらわれているような状態のときは、`gedit ~/.bash_aliases` で、Freesurferの前のバージョンの設定のところで、行頭に `#` をつけてコメントアウトしてください。


### FreeSurferスクリプトのセットアップ

- ターミナルから以下を実行して、fs-scriptsをダウンロードします。

    ```
    cd ~/git
    [[ ! -d fs-scripts ]] && git clone https://gitlab.com/kytk/fs-scripts
    cd fs-scripts
    git pull
    ```

- この結果、 `Already up to date.` となれば大丈夫です。

- パスの設定をします。

    ```
    ./fs_addpath.sh
    ```

- そうすると、以下の表示になります。

    ```
    PATH for fs-scripts was added to /home/ユーザ名/.bash_aliases
    Please restart your terminal or run: source /home/ユーザ名/.bashrc
    ```


- ターミナルを閉じて、またターミナルを起動し、以下を実行します。

    ```
    cd ~/git/fs-scripts
    ./checkpath.sh
    ```

- この結果が `Success! fs-scripts is added to path.` となれば設定完了です。

- FreeSurferのテストをします。以下を実行してください。

    ```
    fs_check_install.sh
    ```

- この結果、以下の表示がされれば成功です。

    ![freesurfer_check](https://github.com/kytk/abis-web-2024/assets/3321601/0066e9cb-0dd1-44c9-a894-86e5c4595e25)



### Matlab Compiler Runtime (MCR) のインストール

- FreeSurfer用に、Matlab MCRをインストールします。

    ```
    cd ~/git/fs-scripts
    ./fs7_dl_mcr2019b.sh
    ```

### 安静時fMRI

### CONN standalone のインストール

- 以下で conn standalone をインストールします

    ```
    cd ~/git/lin4neuro-jammy/installer-scripts
    ./conn22v2407_installer_R2024b.sh
    source ~/.bashrc

    ```

### CONN standalone の確認

- 以下で CONN standalone の実行を確認します。

    ```
    conn
    ```

### タスクfMRI

### SPM25 standalone のインストール

    ```
    cd ~/git/lin4neuro-jammy/installer-scripts
    ./spm25_installer_R2024b.sh 
    source ~/.bashrc

    ```

### SPM25 standalone の確認

- 以下でSPMが起動するか確認します。

    ```
    spm
    ```

## kn-scripts
- kn-scripts は講師の根本がチュートリアルのみならず、様々な脳画像解析のためのスクリプトを公開しているリポジトリです。チュートリアルでも使用しますので、以下でセットアップします。

    ```
    [[ ! -d ~/git ]] && mkdir ~/git
    cd ~/git
    if [[ -d kn-scripts ]]; then
      cd kn-scripts
      git pull
    else
      git clone https://gitlab.com/kytk/kn-scripts.git
    fi

    ```

- パスを設定します。

    ```
    cd ~/git/kn-scripts
    bash kn_addpath.sh

    ```

- こうすると、以下のように表示されます。

    ```
    PATH for kn-scripts was added to /home/ユーザ名/.bash_aliases
    Please restart your terminal or run: source /home/ユーザ名/.bash_aliases
    ```

- 過去にチュートリアルに参加されている方は、以下のように出るかもしれません。これはこれで問題ありません。

    ```
    PATH for kn-scripts already exists in /home/ユーザ名/.bash_aliases
    ```


- ターミナルを一度閉じ、改めて開けてから以下をコピペしてください。

    ```
    check_kn-scripts.sh

    ```

- `kn-scripts is properly set up.` と表示されれば正しく設定されています。


