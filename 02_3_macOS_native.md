- [はじめに](#anchor0)
- [前提条件](#anchor1)
- [インストールが必要なソフトウェア](#anchor2)
- [ソフトウェア毎のインストールおよび確認方法](#anchor3)


<a id="anchor0"></a>
## はじめに

- **チュートリアルで使用するソフトウェアのダウンロードや設定には、４〜５時間かかる場合があります。その後、講座ごとの事前準備もありますので、時間に十分に余裕をもって作業を進めて下さい。特に、macOS native環境では、想定通りにうまくいかないことも十分 考えられます。このため、早めの準備をお願いします。なお、準備が終わった方にのみ当日のPumbleのリンクおよびZoomのリンクが表示されますので、必ず準備を行ってください。準備なしの参加はできません。**

- 本セクションでは、macOS native 環境でのチュートリアルのセットアップ方法を記載します。Apple silicon でも Intel mac でも対応可能です。ただし、この方法でのセットアップのサポートは限られることをご了承ください(個人個人で環境がかなり異なるためです)。

- 準備ができた方は、[2025年12月](https://github.com/kytk/abis-web-2026/wiki/03_1_202512)、2026年1月、2月のデータ入手をしていただきますので、そちらのページに移動してください。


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

### 2026年2月
- CONN22v2407
- SPM25

<a id="anchor3"></a>
## ソフトウェア毎のインストールおよび確認方法

- 以下の説明に従って、ターミナルにコピペしていただければ、基本的に進んでいきます。インストールスクリプトは、ダウンロードフォルダの中に、 `*_setup_mac_abis.sh` というファイルとして保存されています。関心のある方は、このファイルの中を見てみることでどんなことをしているのかがわかります。（現時点でわからなくても全く問題ありません）

- **注意**: これからたくさんパスワードを聞かれます。ご自身が macOS にログインする時のパスワードを入力してください。なお、ターミナルでは、 **パスワードは入力してもアスタリスクも何も表示されません**。このため、自分を信じてパスワードを入力してください。

## 自分のシェルの確認
- ターミナルに以下をコピペします。

    ```
    echo $SHELL

    ```

- この結果が、`/bin/zsh` ならば、zsh を使っています。このまま進めてください。
- `/bin/bash` ならば、 bash を使っています。以下のコマンドで .zprofile となっているところは、.bash_profile に書き換える必要があります。注意してください。

### zsh の設定

- zshでは、コメントを意味する # を入力するとエラーになります。それを抑制するために以下を実行します。bash の場合は何も起こらないのでとりあえずコピペして問題ありません。

```
case "$SHELL" in
  */bash)
    echo "何もする必要はありません"
    ;;
  */zsh)
    if ! grep -q "setopt interactive_comments GLOB_SUBST" ~/.zprofile 2>/dev/null; then
      echo >> ~/.zprofile
      echo "setopt interactive_comments GLOB_SUBST" >> ~/.zprofile
      echo "#入力でエラーが出ることを抑制する設定が完了しました"
    fi

    source ~/.zprofile
    ;;
  *)
    echo "エラー: bash/zsh のみ対応しています（現在のシェル: $SHELL）" >&2
    exit 1
    ;;
esac

```


## git 【CPU共通】【バージョン指定なし】

### gitのインストール
- "Command line tools for Xcode" のインストールにより git (およびpython3) を使うことが可能となります。ターミナルから以下をタイプしてください。

    ```
    xcode-select --install

    ```

- "xcode-select: note: Command line tools are already installed." と表示されたらすでにインストールされています。

### gitの確認
- ターミナルから以下をタイプしていただき、バージョンが出力されれば大丈夫です。

    ```
    git --version
    # 例: git version 2.50.1 (Apple Git-155)

    ```

----

## Homebrew 【CPU共通】【バージョン指定なし】
### Homebrewのインストール
- ターミナルに以下をコピペしてください。

    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

    ```

- インストール後、ターミナルに以下をコピペしてください。

    ```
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
    
    if ! grep -q 'brew shellenv' "$CONFIG_FILE" 2>/dev/null; then
      arch=$(uname -m)
      if [ $arch = "arm64" ]; then
        echo >> "$CONFIG_FILE"
        echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> "$CONFIG_FILE"
        eval "$(/opt/homebrew/bin/brew shellenv)"
      else
        echo >> "$CONFIG_FILE"
        echo 'eval "$(/usr/local/bin/brew shellenv)"' >> "$CONFIG_FILE"
        eval "$(/usr/local/bin/brew shellenv)"
      fi
    fi
    
    ```

- すでにHomebrewをインストールされている方は以下によってアップデートしてください。

    ```
    brew update
    brew upgrade

    ```

### Homebrewの確認
- 正しくインストールされると `brew help | head -n 1` で "Example usage:" と表示されます。

    ```
    brew help | head -n 1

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

- ホームディレクトリの下に abis を作成し、その下に仮想環境 python-abis26 を作成します。

    ```
    cd
    python3 -m venv python-abis26
    source python-abis26/bin/activate

    ```

- そうすると、以下のように表示が変わります。
    ```
    (python-abis26) ユーザ名@ホスト名:~$
    ```

### Pythonのライブラリのインストール
- 以下をコピペして様々なPythonのライブラリをインストールします。

    ```
    python3 -m pip install -U pip
    pip install -U pydicom python-gdcm heudiconv numpy nibabel

    ```

- これで、クリーンなPython環境が構築できます。以下のコマンドで、仮想環境を終了します。

    ```
    deactivate

    ```

----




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
- ターミナルから以下をコピーしてください。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/alizams_setup_mac_abis.sh
    bash alizams_setup_mac_abis.sh

    ```

### AlizaMSの確認
- アプリケーションから AlizaMS を起動し、以下の画面が出れば大丈夫です。

    <img src="img/alizams0.png" width="60%">

#### 画面の設定(任意)
- 見た目をmacOSに統一させます。上のメニューバーから、AlizaMS -> Preferences を選んだのち、"Application" を選びます。Themeを macOS とします（キャプチャはライトモードの時です）。

    <img src="img/alizams1.png" width="75%">

----

## MRIcroGL 【CPU共通】【バージョン v1.2.20220720】

### MRIcroGLのインストール
- ターミナルから以下をコピーします。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/mricrogl_setup_mac_abis.sh
    bash mricrogl_setup_mac_abis.sh

    ```
### MRIcroGLの確認
- アプリケーションからMRIcroGLを実行し、起動すればOKです。
- また、ターミナルを新たに立ち上げ、 `MRIcroGL &` とタイプすると、ターミナルから MRIcroGL を起動することができます。


----

## dcm2niix 【CPU共通】【バージョン v1.0.20250506】
### dcm2niix のインストール

- ターミナルに以下をコピペしてください。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/dcm2niix_setup_mac_abis.sh
    bash dcm2niix_setup_mac_abis.sh

    ```


### dcm2niix の確認
- ターミナルを一度終了し、改めて、起動し、以下を実行します。

    ```
    dcm2niix --version

    ```

- こうすると、以下の画面が出ますので、一度「キャンセル」をクリックします。なお、この画面は、お使いの macOS のバージョンによって変わるので、適宜読み替えてください。「ゴミ箱に入れる」を選ばなければ大丈夫です。

    <img src="img/dcm2niix_1.png" width="25%">

- これに対して、「システム設定」→「プライバシーとセキュリティ」から「このまま許可」をクリックします。

    <img src="img/dcm2niix_2.png" width="75%">


- 改めて、以下を実行します。

    ```
    dcm2niix --version

    ```

- そうすると下記の画面が出るので、そこで「開く」をクリックします。以下のようになればOKです。

    <img src="img/dcm2niix_3.png" width="25%">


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


    ```
    cd ~/Downloads
    curl -O "https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/releases/fslinstaller.py"

    /usr/bin/python3 fslinstaller.py -d /usr/local/fsl

    ```

- インストール完了後、FSLの設定は .zprofile もしくは .bash_profile に記載されます。ターミナルを一度終了し、また立ち上げます。


### FSLの確認
- ターミナルから以下をタイプします。

    ```
    fsl

    ```

- これでFSLが立ち上がればOKです。2025年10月13日現在、6.0.7.18になっているかと思います。

    <img src="img/fsl_6.0.7.18_macOS.png" width="25%">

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
- ターミナルに以下をコピペします。お使いのmacOSに最適になるようにコンパイルされます。環境によって、20-30分程度かかります。

    ```
    cd ~/Downloads
    curl -O https://gitlab.com/kytk/kn-scripts/-/raw/main/ANTs_installer_macOS.sh
    bash ANTs_installer_macOS.sh

    ```

### ANTsの確認
- ターミナルを一度閉じて、再度ターミナルを開きます。

- ターミナルから以下を実行します。

    ```
    ANTS

    ```

- "call ANTS or ANTS --help" と出れば大丈夫です。
- その後、過去のANTsを以下のコマンドで消します。

    ```
    cd $HOME
    rm -rf ANTS_prev*
    ```

----

## FreeSurfer 【CPU共通】【バージョン8.1.0】

### license.txt の入手

- まだFreeSurferのライセンスをお持ちでない方は、https://surfer.nmr.mgh.harvard.edu/registration.html にアクセスし、必要事項を入力してください。license.txt を添付したメールがご自身のメールアドレスに送られてきますので、その license.txt を、ダウンロード フォルダにコピーしてください。

### FreeSurfer のダウンロードとインストール

- FreeSurferのインストールファイルは 10GB あり、アメリカの本家のサイトからのダウンロードは8時間程度かかります。このため、Google Drive経由でダウンロードできるようにしました。以下を実行してください。ダウンロードとインストールを実行します。

    ```
    cd ~/Downloads
    curl -L -O https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/fs_8.1.0_setup_mac_abis.sh
    bash fs_8.1.0_setup_mac_abis.sh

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

- 以下のスクリプトで、SPM25をセットアップします。最終的には、ホームディレクトリの下に spm/spm25 ができます。ただし、すでに ~/spm/spm25 をセットアップされている方は、現在の spm25が優先されます。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/spm25_setup_mac_abis.sh
    bash spm25_setup_mac_abis.sh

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
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/conn22v2407_setup_mac_abis.sh
    bash conn22v2407_setup_mac_abis.sh

    ```

- その後、Matlab のパス設定で、/Users/ご自分のユーザ名/conn/conn22v2407 を指定してください。

#### CONN 22v2407 の確認
- Matlabから

    ```
    conn
    ```

とタイプし、CONNが起動すればOKです。

## SPM25 と CONN 22v2407 : **Matlab をお持ちでない場合**

### Matlab Runtime R2025b のインストール

- SPM25は本家からApple SiliconとIntel mac用にそれぞれ動作するスタンドアロン版が公開されているのですが、それについてくるMatlab Runtimeでは、CONNが動作しないことがわかったので、どちらも動くように Matlab Runtime R2025b をインストールします。以下からファイルを入手します。フォルダがたちあがったら、GUIでMatlab Runtime R2025bをインストールしてください。なお、このインストーラーはダブルクリックしてから、最初の画面が出るまでに数分かかりますので辛抱強くお待ちください。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/matlab_MCR_R2025b_setup_mac_abis.sh
    bash matlab_MCR_R2025b_setup_mac_abis.sh

    ```


### SPM25 standalone のインストール

- ターミナルに以下を入力し、SPM25 standalone を /opt/standalone の下にインストールします。パスワードを聞かれたら本人のパスワードを入力してください。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/spm25_standalone_setup_mac_abis.sh
    bash spm25_standalone_setup_mac_abis.sh
 
    ```

- 一度ターミナルを閉じます。

### SPM25 standalone の確認

- ターミナルを新しく起動した後、 `spm25` と入力すればSPMが起動します。ただ、初回は起動するまでに数分時間がかかるため、焦らずにお待ちください。


    ```
    spm25
    ```

### CONN 22v2407 standalone のインストール

- 注意: 2025年2月のABiSチュートリアルに参加された方も、以下の作業を行ってください。SPM25にあわせて、MATLAB R2025bを使うように修正しています。

    ```
    cd ~/Downloads
    curl -OL https://raw.githubusercontent.com/kytk/abis-web-2026/refs/heads/main/code/conn22v2407_standalone_setup_mac_abis.sh
    bash conn22v2407_standalone_setup_mac_abis.sh
 
    ```

#### CONN 22v2407 standalone の確認

- ターミナルを新しく起動し、 `conn` とタイプすれば起動します。ただ、初回は起動するまでに数分時間がかかるため、焦らずにお待ちください。

    ```
    conn
    ```

- なお、このときに以下のような表示がされますが、これは既知の問題であり、実際には問題ありません。ご心配なさらないでください。

    ```
    エラー: path(行 109)

    エラー: startup (行 7)

    警告: 限定バージョンの JAVACOMPONENT を使用しています。…
    ```



----

## abis-2026 の入手
- 以上で、ソフトウェアの準備は完了です。続いて、abis-2026 の入手に進んでください。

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

