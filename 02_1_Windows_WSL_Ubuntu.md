Windowsの方は、Docker Desktopの他に、WSL ubuntu を入れていただきます。このUbuntuは、GUIではなく、コマンドラインだけなので軽量です。

以下のようにされてください。

- Windowsのメニューから "Powershell" と検索し、 "管理者として実行する" をクリックします。

    <img src="img/docker-win-28.svg" >

- Powershell が起動します。そうしましたら、以下を実行してください。 

    - `wsl --install` でUbuntuをインストールします。本来は、 `wsl --install -d ubuntu` なのですが、デフォルトがubuntuなので、 `-d` 以降は省略可能となっています。
        ```
        wsl --install
        ```

    - そうすると、Ubuntuがインストールされ、ユーザー名を聞かれます。皆様のお好みのユーザー名を入れて下さい。デフォルトはWindowsのユーザー名となっているので、そのままで全く問題ありません。スクリーンショットでは brain としています。
    - 次にパスワードが聞かれます。これも自分で決めてください。2回入力します。入力しても表示されませんので気をつけてください。
    - そこまでくると、 `ユーザ名@PC名:/mnt/c/Windows/system32$` のような表示になります。ここまで来たら、右上の　X　でウィンドウを閉じて結構です。

    <img src="img/docker-win-29.svg" >


- もう一度Powershellを開きます。今回は、管理者でなく、通常の「開く」を選んでください。

    <img src="img/docker-win-30.svg" >

- Ubuntuを起動し、abisのテキストを入手します。

    - `wsl -d ubuntu` で Ubuntu を起動します。

        ```
        wsl -d ubuntu
        ```

    - 外付けSSDに移動します。この例では、外付けSSDはEドライブなので、 `/mnt/e/share` に移動します。もし、Dドライブならば、 `/mnt/d/share` としてください。

        ```
        cd /mnt/e/share
        ```

    - ディレクトリ `abis` を作成し、その中に移動します。

        ```
        mkdir -p abis
        cd abis
        ```

    - 受講者メールにある `git clone https://oauth2` からはじまる一行をコピペします。選んだ後、Powershellで、右クリックをすると貼り付けすることができます。

        ```
        git clone https://oauth2:glpat-... (セキュリティの関係で示しません)
        ```

    - そうすると、 `abis-2026` がダウンロードされます。

- さらに、Ubuntuのリポジトリをアップデートをし、 `python3-venv` をインストールします。

    ```
    sudo apt update
    sudo apt install python3-venv
    ```


- 2026年1月、2月のデータは、ここでダウンロードしていただきますので、それぞれの回の事前準備をご覧ください。

    <img src="img/docker-win-31.svg" >
