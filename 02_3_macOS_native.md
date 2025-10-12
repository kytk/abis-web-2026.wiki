- [はじめに](#anchor0)
- [前提条件](#anchor1)
- [インストールが必要なソフトウェア](#anchor2)
- [ソフトウェア毎のインストールおよび確認方法](#anchor3)


<a id="anchor0"></a>
## はじめに

- **チュートリアルの準備には、約4-5時間必要となります。時間に十分に余裕をもって準備をされてください。特に、macOS native環境では、想定通りにうまくいかないことも十分考えられます。このため、早めの準備をお願いします。準備なしの参加はできません**。

- 本セクションでは、Lin4Neuro を使わずに、macOS native 環境でのチュートリアルのセットアップ方法を記載します。Intel mac でも Apple silicon でも対応可能です。ただし、この方法でのセットアップのサポートは限られることをご了承ください(個人個人で環境がかなり異なるためです)。


<a id="anchor1"></a>
## 前提条件

- CPUは Intel でも Apple silicon でも問いません。CPUによって対応が異なる場合にはそのように記しますので、ご自身の環境にあわせて対応してください。
- ターミナルはデフォルトの zsh を使用します。bashの方は、.zprofileに記載する内容を.bash_profileに記載すると読み替えてください。


<a id="anchor2"></a>
## インストールが必要なソフトウェア

### 全期間共通していれる必要があるもの
- git
- homebrew
- Jupyter Notebook (bashとoctaveカーネル含む)

### 2025年1月
- Octave
- AlizaMS
- MRIcroGL
- tree
- FSL

### 2025年2月
- FreeSurfer
- FSL
- MRtrix3
- ANTs
- NODDI toolbox

### 2025年3月
- SPM
- CONN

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
    例: git version 2.39.5 (Apple Git-154)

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

## Python3の仮想環境構築【CPU共通】【バージョン指定なし】
### Python3の仮想環境構築の準備: Anacondaの無効化
- ターミナルを起動します。
- ターミナルに以下のように、最初に (base) と表示されている方は、Anacondaが有効になっています。

    ```
    (base) ユーザ名@ホスト名:~$
    ```

- この場合は、以下によって一時的にAnacondaを無効にできます。

    ```
    conda deactivate

    ```

- これにより、ターミナルの表示は以下になり、(base)の表示がなくなります。

    ```
    ユーザ名@ホスト名:~$
    ```

- ホームディレクトリの下に abis を作成し、その下に仮想環境 python-abis を作成します（2024年にこの作業をやった方は、次の「Pythonのライブラリのインストール」に進んでください）。

    ```
    mkdir -p ~/abis
    cd ~/abis
    python3 -m venv python-abis
    source python-abis/bin/activate

    ```

- そうすると、以下のように表示が変わります。
    ```
    (python-abis) ユーザ名@ホスト名:~$
    ```

### Pythonのライブラリのインストール
- 以下をコピペして様々なPythonのライブラリをインストールします。なお、2024年に abisチュートリアル を受講した方もコピペすることで、アップデートできます。

    ```
    python3 -m pip install -U pip
    pip install -U pydicom python-gdcm heudiconv numpy nibabel
    pip install -U jupyter notebook
    pip install -U bash_kernel octave_kernel
    python3 -m bash_kernel.install

    ```

- これで、クリーンなPython環境が構築できます。以下のコマンドで、仮想環境を終了します。

    ```
    deactivate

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

## dcm2niix 【CPU共通】【バージョン v1.0.20241211】
### dcm2niix のインストール
- 最新版のdcm2iix は以下のリンクから入手できます。
    - https://github.com/rordenlab/dcm2niix/releases/download/v1.0.20241211/dcm2niix_mac.zip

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
    Chris Rorden's dcm2niiX version v1.0.20240202  (JP2:OpenJPEG) (JP-LS:CharLS) Clang12.0.0 ARM (64-bit MacOS)
    v1.0.20240202
    ```

- インストール後、以下のコマンドをターミナルにコピペし、.zprofileに設定を書き込みます。

    ```
    echo '' >> ~/.zprofile
    echo '#dcm2niix' >> ~/.zprofile
    echo 'PATH=/Applications/dcm2niix:$PATH' >> ~/.zprofile

    ```

- ターミナルを一度閉じ、新たにターミナルを開いた後、以下を実行してください。
    ```
    dcm2niix --version

    ```

- こうなればOKです。

    ```
    Compression will be faster with 'pigz' installed http://macappstore.org/pigz/
    Chris Rorden's dcm2niiX version v1.0.20240202  (JP2:OpenJPEG) (JP-LS:CharLS) Clang12.0.0 ARM (64-bit MacOS)
    v1.0.20240202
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
    curl -O https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/releases/fslinstaller.py
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      sudo /usr/bin/python3 fslinstaller.py -d /usr/local/fsl --num_retry 5 \
        --miniconda https://anaconda.org/conda-forge/micromamba/2.0.5/download/osx-arm64/micromamba-2.0.5-0.tar.bz2
    else
      /usr/bin/python3 fslinstaller.py -d /usr/local/fsl --num_retry 5
    fi

    ```

- インストール完了後、FSLの設定は .zprofile に記載されます。これが終わったら一度ログアウトし、再びログインします。


### FSLの確認
- ターミナルから以下をタイプします。

    ```
    fsl

    ```

- これでFSLが立ち上がればOKです。2024年12月14日現在、6.0.7.16になっているかと思います。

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

- こうすると、以下のように表示されます。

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
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O -C - https://www.nemotos.net/l4n-abis/macOS_2025/ANTS_arm64.zip
      unzip ANTS_arm64.zip -d ~/
    else
      curl -O -C - https://www.nemotos.net/l4n-abis/macOS_2025/ANTS_maci64.zip
      unzip ANTS_maci64.zip -d ~/
    fi
    if ! grep -q '$HOME/ANTS/install/bin' ~/.zprofile; then
      echo  >> ~/.zprofile
      echo '# ANTs' >> ~/.zprofile
      echo 'export ANTSPATH=$HOME/ANTS/install/bin' >> ~/.zprofile
      echo 'export PATH=$PATH:$ANTSPATH' >> ~/.zprofile
      echo  >> ~/.zprofile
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

## NODDI toolbox【CPU共通スクリプト】

### Matlab Runtime R2024b の入手

- ターミナルに以下を入力し、Matlab Runtime R2024b を入手します。以下のスクリプトで、Intel mac, Apple Silicon毎のファイルを入手できます。

    ```
    cd ~/Downloads
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/2/deployment_files/installer/complete/maca64/MATLAB_Runtime_R2024b_Update_2_maca64.dmg
      unzip MATLAB_Runtime_R2024b_Update_2_maca64.dmg.zip
    else
      curl -O https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/2/deployment_files/installer/complete/maci64/MATLAB_Runtime_R2024b_Update_2_maci64.dmg.zip
      unzip MATLAB_Runtime_R2024b_Update_2_maci64.dmg.zip
    fi

    ```

- ダウンロードフォルダにある MATLAB_Runtime_R2024b_Update_2_mac?64.dmg をダブルクリックします。 "?" は Intel macでは "i" Apple siliconでは "a" となっています。

- InstallForMacOSX をダブルクリックします。**インストール先はデフォルトの /Applications/MATLAB/MATLAB_Runtime/ のまま変更しないでください**。

- ダブルクリックしてから実際にインストーラーが立ち上がるまで5-10分ほどかかります。辛抱強く待ってください。

### Javaランタイムのインストール
- Apple silicon の方はMatlab Runtime のインストール後に以下の画面が出ることがあります。

    <img src="img/matlab_java_macOS_arm64.png" width="60%">

- この場合は、画面にある "Javaランタイムをインストール" もしくは、 [こちらのリンク](https://jp.mathworks.com/support/requirements/apple-silicon.html?s_tid=pi_mri_macajre_R2024b_maca64) からAmazon Corretto 11 のインストーラーを入手し、Amazon Corretto 11 をインストールしてください。

    <img src="img/amazon_corretto.png" width="60%">


### /opt/standalone の準備

- 以下で/opt/standalone を準備します。

    ```
    sudo mkdir -p /opt/standalone
    sudo chown $USER /opt/standalone
    ```

### NODDI toolbox のインストール

- 以下でNODDI toolboxをダウンロードし、/opt/standalone にインストールします。

    ```
    cd ~/Downloads
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/NODDI_standalone_maca_R2024b.zip
      unzip NODDI_standalone_maca_R2024b.zip -d /opt/standalone/
    else
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/NODDI_standalone_maci_R2024b.zip
      unzip NODDI_standalone_maci_R2024b.zip -d /opt/standalone/
    fi
    rm -rf /opt/standalone/__MACOSX
    echo '-XX:ReservedCodeCacheSize=256m' > /opt/standalone/NODDI_standalone/NODDIGUITool.app/Contents/Resources/java.opts
    echo >> ~/.zprofile
    echo '# NODDI toolbox' >> ~/.zprofile
    echo "alias noddi='/opt/standalone/NODDI_standalone/run_NODDIGUITool.sh /Applications/MATLAB/MATLAB_Runtime/R2024b'" >> ~/.zprofile
    
    ```  

### NODDI Toolbox の確認

- ターミナルを一度終了し、再度立ち上げてから、以下で確認します。

    ```
    noddi
    ```

- 以下の画面が出ればOKです。なお、初回はしばらく時間がかかりますが、2回目以降は短時間で立ち上がるようになります。

    <img src="img/noddi_toolbox_macOS.png" width="50%">

----

## FreeSurfer 【CPU共通】【バージョン7.4.1】

### license.txt の入手
- まだFreeSurferのライセンスをお持ちでない方は、https://surfer.nmr.mgh.harvard.edu/registration.html にアクセスし、必要事項を入力してください。license.txt を添付したメールがご自身のメールアドレスに送られてきますので、その license.txt を、ダウンロード フォルダにコピーしてください。

### FreeSurferのインストール

- 以下でFreeSurfer 7.4.1のセットアップスクリプトを入手し、インストールを実行します。ダウンロードに2時間以上かかることもざらではありませんので、待ってください。

    ```
    cd ~/Downloads
    curl -O https://gitlab.com/kytk/fs-scripts/-/raw/master/fs_setup_7.4.1_mac.sh
    bash fs_setup_7.4.1_mac.sh

    ```

- チュートリアルで使うスクリプト集も手に入れます。ホームディレクトリの下に git フォルダを作成し、その下に入手します。2024年のチュートリアルで使った方も以下のコマンドでアップデートできるので実行してください。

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

- こうすると、以下のように表示されます。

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

## SPM12 と CONN 22v2407 : **Matlab をお持ちの場合**
- SPM と CONN はMatlabを持っているか持っていないかでインストールの方法が変わります。Matlab をお持ちでない方は、次の "SPM と CONN: Matlab をお持ちでない場合" に従ってセットアップをしてください。なお、Matlab R2023b からApple silicon nativeでも動くようになりました。


### SPM12のインストール
- GitHub経由が便利です。
- ホームディレクトリの下に spm12 をインストールすることとします。
- Apple siliconにも対応できるようにメンテナンス版を入手します。

    ```
    cd #ホームディレクトリに移動します
    git clone -b maint https://github.com/spm/spm12.git

    ```


- この後、Matlabのパス設定で、/Users/ご自分のユーザ名/spm12 を指定してください。

### SPM12の確認
- Matlab から

    ```
    spm
    ```

とタイプし、SPMが起動すればOKです。

### CONN 22v2407 のインストール

- 異なるバージョンを使うことができるように、ホームディレクトリの下に conn を作成し、その下に、conn22v2407 をインストールすることにします。

- ターミナルで以下をタイプします。

    ```
    cd ~/Downloads
    curl -O https://www.nitrc.org/frs/download.php/16713/conn22v2407.zip
    mkdir conn22v2407
    unzip conn22v2407.zip -d conn22v2407
    cd conn22v2407
    mv conn conn22v2407
    mkdir -p ~/conn
    cp -r conn22v2407 ~/conn/

    ```

- その後、Matlab のパス設定で、/Users/ご自分のユーザ名/conn/conn22v2407 を指定してください。

#### CONN 22v2407 の確認
- Matlabから

    ```
    conn
    ```

とタイプし、CONNが起動すればOKです。


## SPM12 と CONN 22v2407 : **Matlab をお持ちでない場合**

- チュートリアル用に SPM12 と CONN 22v2407 を Matlab がなくても動作するようにスタンドアロン版を作成しました。Intel macでもApple siliconでも動作します。以下に従ってセットアップを行ってください。

### Matlab Runtime R2024b の入手

- ターミナルに以下を入力し、Matlab Runtime R2024b を入手します。Intel Mac, Apple silicon ともに共通です。なお、上記でNODDI toolboxのインストールの際にインストールしていたら、同じものなので再度のインストールは不要です。次に進んでください。

    ```
    cd ~/Downloads
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/2/deployment_files/installer/complete/maca64/MATLAB_Runtime_R2024b_Update_2_maca64.dmg
      unzip MATLAB_Runtime_R2024b_Update_2_maca64.dmg.zip
    else
      curl -O https://ssd.mathworks.com/supportfiles/downloads/R2024b/Release/2/deployment_files/installer/complete/maci64/MATLAB_Runtime_R2024b_Update_2_maci64.dmg.zip
      unzip MATLAB_Runtime_R2024b_Update_2_maci64.dmg.zip
    fi

    ```

- ダウンロードフォルダにある MATLAB_Runtime_R2024b_Update_2_mac{a,i}64.dmg をダブルクリックします。

- InstallForMacOSX をダブルクリックします。**インストール先はデフォルトのまま変更しないでください**。ダブルクリックしてから実際にインストーラーが立ち上がるまで5-10分ほどかかります。辛抱強く待ってください。

### Javaランタイムのインストール

- Apple silicon の方はMatlab Runtime のインストール後に以下の画面が出ることがあります。

    <img src="img/matlab_java_macOS_arm64.png" width="60%">

- この場合は、画面にある "Javaランタイムをインストール" もしくは、 [こちらのリンク](https://jp.mathworks.com/support/requirements/apple-silicon.html?s_tid=pi_mri_macajre_R2024b_maca64) からAmazon Corretto 11 のインストーラーを入手し、Amazon Corretto 11 をインストールしてください。

    <img src="img/amazon_corretto.png" width="60%">

### SPM12 standalone のインストール

- 以下のスクリプトをターミナルにコピペすることで /opt/standalone の下にインストールします。

    ```
    sudo mkdir -p /opt/standalone
    sudo chown $USER /opt/standalone
    cd ~/Downloads
    cpu=$(sysctl -n machdep.cpu.brand_string | awk '{print $1}')
    if [ $cpu = 'Apple' ]; then
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/spm12_standalone_maca_R2024b.zip
      unzip spm12_standalone_maca_R2024b.zip -d /opt/standalone/
    else
      curl -O https://www.nemotos.net/l4n-abis/macOS_2025/spm12_standalone_maci_R2024b.zip
      unzip spm12_standalone_maci_R2024b.zip -d /opt/standalone/
    fi
    echo '-XX:ReservedCodeCacheSize=256m' > /opt/standalone/spm12_standalone/spm12.app/Contents/Resources/java.opts
    echo >> ~/.zprofile
    echo "# Alias for SPM12" >> ~/.zprofile
    echo "alias spm='/opt/standalone/spm12_standalone/run_spm12.sh /Applications/MATLAB/MATLAB_Runtime/R2024b'" >> ~/.zprofile

    ```

- 一度ターミナルを閉じます。

### SPM12 standalone の確認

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

