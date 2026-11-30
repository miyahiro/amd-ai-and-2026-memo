## Docker のインストール

```sh
# 1. パッケージ情報の更新と必要ツールのインストール
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# 2. Docker公式のGPGキーを追加
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://docker.com -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 3. Dockerリポジトリの登録
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://docker.com \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Docker Engine のインストール
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# root でなくても docker コマンドを実行できるようにする
sudo usermod -aG docker $USER
```

## OpenHands 起動準備

```sh
# project フォルダを作成する
mkdir -p ~/projects
sudo apt-get update && sudo apt-get install -y acl
sudo setfacl -R -m u:10001:rwx -m u:$(id -u):rwx ~/projects
sudo setfacl -R -d -m u:10001:rwx -m u:$(id -u):rwx ~/projects

# プラグインのソースを格納するフォルダを作成
mkdir -p ~/plugin-src

# 4. コンテナ内のユーザー（UID 10001）が読み取れるように権限を付与
chmod -R a+rX ~/plugin-src
```

## OpenHands の起動

```sh
# OpenHands を起動する
docker run -it --rm \
  --privileged \
  -p 127.0.0.1:8000:8000 \
  -e LOCAL_BACKEND_API_KEY=my-secret-key \
  -v openhands-data:/home/openhands/.openhands \
  -v ~/projects:/projects \
  -v ~/plugin-src:/plugin-src \
  ghcr.io/openhands/agent-canvas:latest

# 以下の URL にブラウザからアクセス
# http://127.0.0.1:8000/canvas/
```

## OpenHands の LLM の設定


設定手順（Agent Canvas の画面操作）

1. LLM 設定画面を開く

    - 画面左メニュー（または初回セットアップ画面）から Settings > LLM を開きます。
    - 新しくプロファイルを作成する（または既存プロファイルを編集する）画面で、Advanced（詳細設定） タブに切り替えます。

2. 接続情報（Provider Connection / 各項目）を入力する

    ai&社から案内されている API 仕様書（エンドポイントURL・モデルID・APIキー）を確認し、以下のように入力します。

    - Model（モデル名）：openai/<モデルID>
    
        必ず先頭に openai/ を付けてください（OpenHands内部のLiteLLMに「OpenAI互換プロトコルで通信する」と認識させるためです）。

    > 例：モデルIDが aiand-model-v1 の場合は openai/aiand-model-v1 と入力します。
    > - Base URL（エンドポイントURL）：提供元のベースURLを入力します。
    >
    > 例：https://example.com（多くの場合、末尾は /v1 までを指定し、/chat/completions は含めません）。
    > - API Key：ai&社から発行された API キーを入力します。

3. 保存して新しい会話でテストする

    プロファイルを保存し、新しい会話（New Conversation） を開始してメッセージを送信できれば設定完了です。


----


```sh
# OpenHands を起動する
docker run -it --rm \
  --privileged \
  -p 127.0.0.1:8000:8000 \
  -e LOCAL_BACKEND_API_KEY=my-secret-key \
  -v openhands-data:/home/openhands/.openhands \
  -v ~/projects:/projects \
  -v ~/plugin-src:/plugin-src \
  -v ~/openhands-plugins:/home/openhands/.agents/plugins:ro \
  -v ~/openhands-plugins/my-sample-plugin/skills:/home/openhands/.agents/skills:ro \
  ghcr.io/openhands/agent-canvas:latest

# 以下の URL にブラウザからアクセス
# http://127.0.0.1:8000/canvas/
```
