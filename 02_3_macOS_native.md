**注意** このページは現在構築中です。まだ使用しないでください。

- [はじめに](#anchor0)
- [前提条件](#anchor1)
- [インストールが必要なソフトウェア](#anchor2)
- [ソフトウェア毎のインストールおよび確認方法](#anchor3)


<a id="anchor0"></a>
## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。特に、macOS native環境では、想定通りにうまくいかないことも十分 考えられます。このため、早めの準備をお願いします。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません。**

- 本セクションでは、macOS native 環境でのチュートリアルのセットアップ方法を記載します。Apple silicon でも Intel mac でも対応可能です。ただし、この方法でのセットアップのサポートは限られることをご了承ください(個人個人で環境がかなり異なるためです)。


<a id="anchor1"></a>
## 前提条件

- CPUは Apple silicon でも Intel でも問いません。CPUによって対応が異なる場合にはそのように記しますので、ご自身の環境にあわせて対応してください。
- OSですが、 **macOS 15 (Sequoia) までしか対応しておりません。FreeSurferはまだ macOS 26 には対応しておりません**のでご注意ください。macOS 26 の方は、Docker Desktopを使った Lin4Neuro で受講してください。
- ターミナルはデフォルトの zsh を使用します。bashの方は、.zprofileに記載する内容を.bash_profileに記載すると読み替えてください。


<a id="anchor2"></a>
## インストールが必要なソフトウェア

### 全期間共通していれる必要があるもの
- git
- homebrew

### 2025年12月
- Octave
- AlizaMS
- MRIcroGL
- tree
- FSL

### 2026年1月
- FreeSurfer
- FSL
- MRtrix3
- ANTs

### 2025年3月
- CONN22v2407
- SPM25

<a id="anchor3"></a>
## ソフトウェア毎のインストールおよび確認方法

## 自分のシェルの確認
- ターミナルに以下をコピペします。

    ```
    echo $SHELL

    ```

- この結果が、`/bin/zsh` ならば、zsh を使っています。このまま進めてください。
- `/bin/bash` ならば、 bash を使っています。以下のコマンドで .zprofile となっているところは、.bash_profile に書き換える必要があります。注意してください。


## git 【CPU共通】【バージョン指定なし】

### gitのインストール
- "Command line tools for Xcode" のインストールにより git (およびpython3) を使うことが可能となります。ターミナルから以下をタイプしてください。

    ```
    xcode-select --install

    ```

### gitの確認
- ターミナルから以下をタイプしていただき、バージョンが出力されれば大丈夫です。

    ```
    git --version
    例: git version 2.50.1 (Apple Git-155)

    ```

----

## Homebrew 【CPU共通】【バージョン指定なし】
### Homebrewのインストール
- ターミナルに以下をコピペしてください。

    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

    ```

- 最後にターミナルに `Next steps:` という表示が出てくるはずです。そこにある3行をターミナルにコピペしてください。(個人によってコマンドが変わるのでここには記載しません)

    - なお、以下の場合は、何もしなくて大丈夫です。

        ```
        ==> Next steps:
        - Run brew help to get started
        - Further documentation:
            https://docs.brew.sh
        ```

- その後、ターミナルを一度閉じ、再度起動してください。


- すでにHomebrewをインストールされている方は以下によってアップデートしてください。

    ```
    brew update
    brew upgrade

    ```

### Homebrewの確認
- 以下でbrewでインストールできるアプリが確認できます。
    ```
    brew list

    ```

----

## Octave 【CPU共通】【バージョン指定なし】
### Octaveのインストール
- Homebrew 経由でインストールするのが簡単です。

    ```
    brew install octave

    ```

### Octaveの確認
- ターミナルから以下をタイプします。

    ```
    octave --version

    ```

- GNU Octave, version 9.2.0 と表示されればOKです(バージョンは重要ではありませんので、古くても大丈夫です)。

----

## AlizaMS 【CPU共通】【バージョン1.8.3】

### AlizaMSのインストール
- 以下のリンクからインストーラーを入手できます。公式の配布は終了してしまいました。
    - https://www.nemotos.net/l4n-abis/macOS_2025/AlizaMS-1.8.3.dmg

### AlizaMSの確認
- アプリケーションから AlizaMS を起動し、以下の画面が出れば大丈夫です。

    <img src="img/alizams0.png" width="60%">

#### 画面の設定(任意)
- 見た目をmacOSに統一させます。上のメニューバーから、AlizaMS -> Preferences を選んだのち、"Application" を選びます。Themeを macOS とします（キャプチャはライトモードの時です）。

    <img src="img/alizams1.png" width="75%">

----

## MRIcroGL 【CPU共通】【バージョン v1.2.20220720】

### MRIcroGLのインストール
- MRIcroGL は以下のリンクからインストーラーを入手できます。
    - https://github.com/rordenlab/MRIcroGL/releases/download/v1.2.20220720/MRIcroGL_macOS.dmg

### MRIcroGLの確認
- アプリケーションからMRIcroGLを実行し、起動すればOKです。

----

## dcm2niix 【CPU共通】【バージョン v1.0.20250506】
### dcm2niix のインストール
- 最新版のdcm2iix は以下のリンクから入手できます。
    - https://github.com/rordenlab/dcm2niix/releases/download/v1.0.20250506/dcm2niix_mac.zip

- Safariでダウンロードするとzipは既に展開されるかもしれません。ターミナルから以下のようにしてください。

    ```
    cd ~/Downloads
    [[ -e dcm2niix_mac.zip ]] && unzip dcm2niix_mac.zip
    [[ -d /Applications/dcm2niix ]] || mkdir /Applications/dcm2niix
    cp dcm2niix /Applications/dcm2niix/
    ```


### dcm2niix の確認
- 以下を実行します。
    ```
    /Applications/dcm2niix/dcm2niix --version

    ```

- こうすると、以下の画面が出ますので、一度「キャンセル」をクリックします。

    <img src="img/dcm2niix_1.png" width="25%">

- これに対して、「システム設定」→「プライバシーとセキュリティ」から「このまま許可」をクリックします。

    <img src="img/dcm2niix_2.png" width="75%">


- 改めて、以下を実行します。
    ```
    /Applications/dcm2niix/dcm2niix --version

    ```

- そうすると下記の画面が出るので、そこで「開く」をクリックします。以下のようになればOKです。

    <img src="img/dcm2niix_3.png" width="25%">


    ```
    Compression will be faster with 'pigz' installed http://macappstore.org/pigz/
    Chris Rorden's dcm2niiX version v1.0.20250505  (JP2:OpenJPEG) (JP-LS:CharLS) Clang12.0.0 ARM (64-bit MacOS)
    v1.0.20250505
    ```

- インストール後、以下のコマンドをターミナルにコピペし、.zprofile または .bash_profile に設定を書き込みます。

    ```
    case "$SHELL" in
      */bash)
        CONFIG_FILE="$HOME/.bash_profile"
        echo '' >> "$CONFIG_FILE"
        echo '#dcm2niix' >> "$CONFIG_FILE"
        echo 'PATH=/Applications/dcm2niix:$PATH' >> "$CONFIG_FILE"
        echo "$CONFIG_FILE に dcm2niix の設定を追加しました"
        ;;
      */zsh)
        CONFIG_FILE="$HOME/.zprofile"
        echo '' >> "$CONFIG_FILE"
        echo '#dcm2niix' >> "$CONFIG_FILE"
        echo 'PATH=/Applications/dcm2niix:$PATH' >> "$CONFIG_FILE"
        echo "$CONFIG_FILE に dcm2niix の設定を追加しました"
        ;;
      *)
        echo "エラー: bash/zsh のみ対応しています（現在のシェル: $SHELL）" >&2
        exit 1
        ;;
    esac

    ```

- ターミナルを一度閉じ、新たにターミナルを開いた後、以下を実行してください。
    ```
    dcm2niix --version

    ```

- このような感じになればOKです。

    ```
    Compression will be faster with 'pigz' installed http://macappstore.org/pigz/
    Chris Rorden's dcm2niiX version v1.0.20250505  (JP2:OpenJPEG) (JP-LS:CharLS) Clang12.0.0 ARM (64-bit MacOS)
    v1.0.20250505
    ```

- pigzをインストールすると圧縮がもっと早くなると書いてありますので、Homebrewからpigzをインストールします。

    ```
    brew install pigz
    ```


----

## tree 【CPU共通】【バージョン指定なし】

### treeのインストール
- tree は、ディレクトリ構造を表示するプログラムです。
- Homebrewで簡単にインストールできます。
- ターミナルから以下をタイプしてください。

    ```
    brew install tree

    ```

### treeの確認
- ターミナルから以下をタイプしてください。

    ```
    tree -d -L 2

    ```

- ご自身がいるディレクトリの下にあるサブディレクトリが2階層まで表示されます。

----

## FSL 【CPU共通スクリプト】【バージョン6.0.7.x】
### FSLのインストール
- 以下をターミナルから実行し、最新のfslinstaller.pyを入手し、実行します。
- 下の例では、/usr/local/fsl にインストールする設定となっています。
- FSLはイギリスからダウンロードするため、タイムアウトがしばしば発生するので、オプションで再試行する回数をデフォルトの5回から10回まで増やしています。


    ```
    cd ~/Downloads
    curl -O https://git.fmrib.ox.ac.uk/fsl/conda/installer/-/raw/main/fsl/installer/fslinstaller.py
    /usr/bin/python3 fslinstaller.py -d /usr/local/fsl --num_retry 5

    ```

- インストール完了後、FSLの設定は .zprofile もしくは .bash_profile に記載されます。これが終わったら一度ログアウトし、再びログインします。


### FSLの確認
- ターミナルから以下をタイプします。

    ```
    fsl

    ```

- これでFSLが立ち上がればOKです。2025年10月13日現在、6.0.7.18になっているかと思います。

    <img src="img/fsl_6.0.7.15_macOS.png" width="25%">

----

## kn-scripts 【CPU共通】【バージョン指定なし】
- kn-scripts は講師の根本がチュートリアルのみならず、様々な脳画像解析のためのスクリプトを公開しているリポジトリです。チュートリアルでも使用しますので、以下でセットアップします。

    ```
    mkdir -p ~/git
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

- こうすると、以下のように表示されます。bash の方は .zprofile が .bash_profile として表示されます。

    ```
    PATH for kn-scripts was added to /Users/ユーザ名/.zprofile
    Please restart your terminal or run: source /Users/ユーザ名/.zprofile
    ```

- 過去にチュートリアルに参加されている方は、以下のように出るかもしれません。これはこれで問題ありません。

    ```
    PATH for kn-scripts already exists in /Users/ユーザ名/.zprofile
    ```


- ターミナルを一度閉じ、改めて開けてから以下をコピペしてください。

    ```
    check_kn-scripts.sh

    ```

- `kn-scripts is properly set up.` と表示されれば正しく設定されています。


----

## MRtrix3 【CPU共通】【バージョン指定なし】
### MRtrix3のインストール
- ターミナルから以下を実行します。過去にインストールした方も同じコマンドで最新版にアップデートできます。

    ```
    sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/MRtrix3/macos-installer/master/install)"

    ```

### MRtrix3の確認
- ターミナルから以下を実行します。

    ```
    mrview

    ```

- MRViewが起動すれば大丈夫です。

    <img src="img/mrview.png" width="40%">

----

### ANTs 【CPU共通スクリプト】【バージョン指定なし】
#### ANTsのインストール
- ターミナルに以下をコピペします。

    ```
    cd ~/Downloads
    arch=$(uname -m)
    if [ $arch = 'arm64' ]; then
      curl -O -C - https://www.nemotos.net/l4n-abis/macOS_2025/ANTS_arm64.zip
      unzip ANTS_arm64.zip -d ~/
    else
      curl -O -C - https://www.nemotos.net/l4n-abis/macOS_2025/ANTS_maci64.zip
      unzip ANTS_maci64.zip -d ~/
    fi

    case "$SHELL" in
      */bash)
        CONFIG_FILE="$HOME/.bash_profile"
        ;;
      */zsh)
        CONFIG_FILE="$HOME/.zprofile"
        ;;
      *)
        echo "エラー: bash/zsh のみ対応しています（現在のシェル: $SHELL）" >&2
        exit 1
        ;;
    esac
    
    if ! grep -q '$HOME/ANTS/install/bin' "$CONFIG_FILE"; then
      echo  >> "$CONFIG_FILE"
      echo '# ANTs' >> "$CONFIG_FILE"
      echo 'export ANTSPATH=$HOME/ANTS/install/bin' >> "$CONFIG_FILE"
      echo 'export PATH=$PATH:$ANTSPATH' >> "$CONFIG_FILE"
      echo  >> "$CONFIG_FILE"
      echo "$CONFIG_FILE に ANTs の設定を追加しました"
    else
      echo "$CONFIG_FILE には既に ANTs の設定が存在します"
    fi
    ```

### ANTsの確認
- ターミナルを一度閉じて、再度ターミナルを開きます。

- ターミナルから以下を実行します。

    ```
    ANTS

    ```

- "call ANTS or ANTS --help" と出れば大丈夫です。

----

## FreeSurfer 【CPU共通】【バージョン8.1.0】

### license.txt の入手

- まだFreeSurferのライセンスをお持ちでない方は、https://surfer.nmr.mgh.harvard.edu/registration.html にアクセスし、必要事項を入力してください。license.txt を添付したメールがご自身のメールアドレスに送られてきますので、その license.txt を、ダウンロード フォルダにコピーしてください。

### FreeSurferインストールファイルのダウンロード

- FreeSurferのインストールファイルは 10GB あり、アメリカの本家のサイトからのダウンロードは8時間程度かかります。このため、Google Drive経由でダウンロードできるようにしました。以下を実行してください。次のインストールスクリプトのために、FreeSurferのインストールファイルは、ダウンロードの下になければいけません。もし、すでにダウンロードされているようでしたら、次のインストールに進んでください。

    ```
    fs8_arm64_gdid="1efZ5axKNgCsgGibphGE-uYHgvfXkpca7"
    fs8_amd64_gdid="1eV0GG_in3orQ6vqX_wekNFQ7P_HK7MIo"
    fs8_arm64_fname="freesurfer-macOS-darwin_arm64-8.1.0.pkg"
    fs8_amd64_fname="freesurfer-macOS-darwin_x86_64-8.1.0.pkg"
    
    cd ~/Downloads || exit 1
    
    arch=$(uname -m)
    
    if [ "$arch" = "arm64" ]; then
      gdid=${fs8_arm64_gdid}
      fname=${fs8_arm64_fname}
    else
      gdid=${fs8_amd64_gdid}
      fname=${fs8_amd64_fname}
    fi
    
    curl -L "https://drive.usercontent.google.com/download?id={${gdid}}&confirm=xxx" -o "${fname}"
    ```


### FreeSurferのインストール

- 以下でFreeSurfer 8.1.0のインストールを実行します。

    ```
    cd ~/Downloads
    curl -O https://gitlab.com/kytk/fs-scripts/-/raw/master/fs_setup_8.1.0_mac.sh
    bash fs_setup_8.1.0_mac.sh

    ```

- チュートリアルで使うスクリプト集も手に入れます。ホームディレクトリの下に git フォルダを作成し、その下に入手します。2025年のチュートリアルで使った方も以下のコマンドでアップデートできるので実行してください。

    ```
    mkdir -p ~/git
    cd ~/git
    if [[ -d fs-scripts ]]; then
      cd fs-scripts
      git pull
    else
      git clone https://gitlab.com/kytk/fs-scripts.git
    fi

    ```

- パスを設定します。

    ```
    cd ~/git/fs-scripts
    bash fs_addpath.sh

    ```

- こうすると、以下のように表示されます。bash の方は .bash_profile として表示されます。

    ```
    PATH for fs-scripts was added to /Users/ユーザ名/.zprofile
    Please restart your terminal or run: source /Users/ユーザ名/.zprofile
    ```

- 過去にチュートリアルに参加されている方は、以下のように出るかもしれません。これはこれで問題ありません。

    ```
    PATH for fs-scripts already exists in /Users/ユーザ名/.zprofile
    ```


### FreeSurfer および スクリプト集のセットアップの確認

- ターミナルを新しく立ち上げた上で以下のコマンドをタイプしてください。

    ```
    fs_check_install.sh

    ```

- Freeviewが起動します。以下のように表示されれば大丈夫です。

    <img src="img/freeview.png" width="50%">

### 海馬解析のためのMCRをインストール

- さらに、海馬解析のためのMCRをインストールします。

    ```
    fs7_dl_mcr2019b.sh

    ```

- 30分くらいかかると思いますがインストールされます。

----

## SPM25 と CONN 22v2407 : **Matlab をお持ちの場合**
- SPM と CONN はMatlabを持っているか持っていないかでインストールの方法が変わります。Matlab をお持ちでない方は、次の "SPM と CONN: Matlab をお持ちでない場合" に従ってセットアップをしてください。なお、Matlab R2023b からApple silicon nativeでも動くようになりました。


### SPM25のインストール

- 以下のスクリプトで、SPM25をセットアップします。最終的には、ホームディレクトリの下に spm/spm25 ができます。

    ```
    cd ~/Downloads
    curl -L -O https://github.com/spm/spm/releases/download/25.01.02/spm_25.01.02.zip
    mkdir -p ~/spm/spm25
    unzip spm_25.01.02.zip -d ~/spm/spm25
    ```

- この後、Matlabのパス設定で、/Users/ご自分のユーザ名/spm/spm25 を指定してください。

### SPM25の確認
- Matlab から

    ```
    spm
    ```

とタイプし、SPM25が起動すればOKです。

### CONN 22v2407 のインストール

- 異なるバージョンを使うことができるように、ホームディレクトリの下に conn を作成し、その下に、conn22v2407 をインストールすることにします。

- ターミナルで以下をタイプします。

    ```
    cd ~/Downloads
    curl -O https://www.nitrc.org/frs/download.php/16713/conn22v2407.zip
    mkdir -p ~/conn/conn22v2407
    unzip conn22v2407.zip -d ~/conn/conn22v2407

    ```

- その後、Matlab のパス設定で、/Users/ご自分のユーザ名/conn/conn22v2407 を指定してください。

#### CONN 22v2407 の確認
- Matlabから

    ```
    conn
    ```

とタイプし、CONNが起動すればOKです。


## SPM25 と CONN 22v2407 : **Matlab をお持ちでない場合**

- チュートリアル用に SPM25 と CONN 22v2407 を Matlab がなくても動作するようにスタンドアロン版を作成しました。Intel macでもApple siliconでも動作します。以下に従ってセットアップを行ってください。

### Matlab Runtime R2024b の入手

- ターミナルに以下を入力し、Matlab Runtime R2024b を入手します。

    ```
    cd /Applications
    arch=$(uname -m)
    if [ ${arch}=='arm64' ]; then
      curl -L -O https://github.com/spm/spm/releases/download/25.01.02/spm_standalone_25.01.02_macOS_Apple_Silicon.zip
      unzip spm_standalone_25.01.02_macOS_Apple_Silicon.zip 
    else
      curl -L -O https://github.com/spm/spm/releases/download/25.01.02/spm_standalone_25.01.02_macOS_Intel.zip
      unzip spm_standalone_25.01.02_macOS_Intel.zip
    fi
 
    ```

- ターミナルから以下のようにタイプします。

    ```
    open /Applications/runtime_installer
    ```

- そうすると、 `Runtime_R2024b_for_spm_standalone_25.01.02` のアイコンが出てきます。こちらをダブルクリックしてインストールしてください。パスはデフォルトのまま変えないでください。


### Javaランタイムのインストール

- Apple silicon の方はMatlab Runtime のインストール後に以下の画面が出ることがあります。

    <img src="img/matlab_java_macOS_arm64.png" width="60%">

- この場合は、画面にある "Javaランタイムをインストール" もしくは、 [こちらのリンク](https://jp.mathworks.com/support/requirements/apple-silicon.html?s_tid=pi_mri_macajre_R2024b_maca64) からAmazon Corretto 11 のインストーラーを入手し、Amazon Corretto 11 をインストールしてください。

    <img src="img/amazon_corretto.png" width="60%">


### ターミナルから起動するための設定

- 以下をターミナルにコピペします。

    ```
    case "$SHELL" in
      */bash)
        CONFIG_FILE="$HOME/.bash_profile"
        ;;
      */zsh)
        CONFIG_FILE="$HOME/.zprofile"
        ;;
      *)
        echo "エラー: bash または zsh のみ対応しています（現在のシェル: $SHELL）" >&2
        exit 1
        ;;
    esac
    
    if ! grep -q 'Alias for SPM25' "$CONFIG_FILE"; then
      echo "" >> "$CONFIG_FILE"
      echo "# Alias for SPM25" >> "$CONFIG_FILE"
      echo "alias spm25='/Applications/spm_standalone/run_spm25.sh /Applications/MATLAB/MATLAB_Runtime/R2024b'" >> "$CONFIG_FILE"
    else
      echo "$CONFIG_FILE にはすでに SPM25 の設定が存在します"
    fi
    ```


- 一度ターミナルを閉じます。

### SPM25 standalone の確認

- ターミナルを起動した後、 `spm` と入力すればSPMが起動します。ただ、初回は起動するまでに数分時間がかかるため、焦らずにお待ちください。


    ```
    spm
    ```

### CONN 22v2407 standalone のインストール

- 以下のスクリプトをターミナルにコピペすることで /opt/standalone の下にインストールします。

    ```
    sudo mkdir -p /opt/standalone
    sudo chown $USER /opt/standalone
    cd ~/Downloads
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/conn22v2407_standalone_maca_R2024b.zip
      unzip conn22v2407_standalone_maca_R2024b.zip -d /opt/standalone
    else
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/conn22v2407_standalone_maci_R2024b.zip
      unzip conn22v2407_standalone_maci_R2024b.zip -d /opt/standalone
    fi
    echo '-XX:ReservedCodeCacheSize=256m' > /opt/standalone/conn22v2407_standalone/conn.app/Contents/Resources/java.opts
    echo >> ~/.zprofile
    echo "# Alias for CONN 22v2407" >> ~/.zprofile
    echo "alias conn='/opt/standalone/conn22v2407_standalone/run_conn.sh /Applications/MATLAB/MATLAB_Runtime/R2024b'" >> ~/.zprofile

    ```

- ターミナルを一度終了します。

#### CONN 22v2407 standalone の確認

- ターミナルを起動し、 `conn` とタイプすれば起動します。ただ、初回は起動するまでに数分時間がかかるため、焦らずにお待ちください。

    ```
    conn
    ```

----

## abis-2025 の入手
- 以上で、ソフトウェアの準備は完了です。続いて、abis-2025 の入手に進んでください。

----

## bash への切り替え(参考)

- zshはbashの上位互換なので以下の作業は特に不要です
- 自分の使っているシェルは以下でわかります

    ```
    basename $SHELL
    ```

- この結果は、 zsh か bash となっているかと思います。2024年までは bash にすることを推奨していましたが、今回からは macOS のデフォルトの zsh のままでいくことにします

- もし、bash に変えたい場合は以下を実行します

    ```
    chsh -s /bin/bash
    ```

- この後、ターミナルを起動し直すと、bashに変わります。ただ、この場合、システムレベルの /etc/zshrc (キーバインディング等) や、~/.zprofile にて個人的に設定している内容は反映されなくなるので注意してください

- zsh に戻したい場合は、いつでも `chsh -s /bin/zsh` で zsh に戻すことができます

## bash のアップグレード【CPU共通】【バージョン 5.2】(任意)
- macOSのbashは3.2と非常に古いので、バージョン5.2をインストールします。
- シェルをbashに変えられる方はぜひインストールしてください。zshの方は不要です。
- Homebrew経由でインストールするのが簡単です。

    ```
    brew install bash

    ```

