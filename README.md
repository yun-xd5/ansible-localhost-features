# ansible-localhost-features / WSL等ローカルホスト向け機能ベースAnsible テンプレート

`ansible-localhost-features` は、WSL 上の Ubuntu など `localhost` 向け環境をローカル実行で管理するための Ansible テンプレートです。
必要な機能だけを `feature` として組み合わせて適用できる構成にしています。

一般的な Ansible は複数ホストを `inventory` で管理し、ホストグループやロールを組み合わせて構成を適用する使い方が中心です。このテンプレートはそれとは少し異なり、`localhost` を対象にしたローカル環境管理へ寄せており、端末ごとに `enabled_features` を切り替えて必要な機能だけを入れる運用を想定しています。

想定ユースケース:

- WSL 環境ごとに `git` `docker` `nodejs` など必要な開発機能だけを選んで入れたい
- 個人名や Docker 利用ユーザーのようなローカル固有値を Git 管理から外したい
- 新しい WSL を作ったときに、同じ方針の基本環境をすばやく再現したい
- メイン作業用、検証用、サーバー用途などで feature の組み合わせを変えたい
- `apt update` やアップグレードを Playbook でまとめて保守したい

## Ansibleとは

Ansible は、OS の設定やパッケージ導入、サービス管理などをコードとして記述し、同じ手順を何度でも再現できる自動化ツールです。手作業でコマンドを並べる代わりに Playbook と変数ファイルへ手順をまとめておくことで、環境構築や更新作業を揃えやすくなります。

このテンプレートでは、その Ansible を使って WSL 上のローカル環境に必要な機能を feature 単位で適用します。

公式ドキュメント:

- [Installing Ansible](https://docs.ansible.com/ansible/8/installation_guide/intro_installation.html)
- [Using Ansible playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)

## 利用の流れ

```mermaid
flowchart TD
  install["1. Ansible をインストール"]
  place["2. テンプレート一式を任意の場所に配置"]

  subgraph wsl["WSL 上の作業ディレクトリ"]
    config["3. group_vars/features.local.yml を編集"]
    run["4. ansible-playbook を実行"]
    review["5. 必要に応じて設定を見直して再実行"]
    config --> run --> review --> config
  end

  install --> place --> config
```

## ディレクトリ構成

利用者向け:

- `check.yml`: `enabled_features` やホスト情報の確認
- `site.yml`: 有効化した feature の適用
- `update.yml`: `apt` の更新と保守
- `group_vars/features.local.yml`: Git 管理しないローカル設定
- `group_vars/features.local.yml.example`: ローカル設定のひな形

設定者向け:

- `ansible.cfg`: ローカル実行用の Ansible 設定
- `group_vars/all.yml`: Git 管理する既定値
- `roles/features/tasks/`: feature ごとの適用処理
- `collections/`: Collection 要件

## Feature ベース管理

どの機能を入れるかは `group_vars/features.local.yml` に書きます。Git には含めず、端末ごとに好きな構成へできます。

- Git 管理する既定値: `group_vars/all.yml`
- Git 管理しない feature 設定: `group_vars/features.local.yml`
- ひな形: `group_vars/features.local.yml.example`

`group_vars/all.yml` には既定で `base-packages` `git` `docker` `nodejs` `timezone` `locale` を有効にしてあります。端末ごとに削りたい場合は `group_vars/features.local.yml` で `enabled_features` を上書きします。

```yaml
---
enabled_features:
  - base-packages
  - git
  - docker
  - nodejs
  - timezone
  - locale

docker_users:
  - your-user

timezone: Asia/Tokyo
locale: ja_JP.UTF-8
```

利用できる feature は現在次のとおりです。

- `base-packages`: `vim` `curl` `htop`
- `git`: Git
- `docker`: Docker Engine 一式
- `nodejs`: Node.js LTS と `corepack`
- `timezone`: タイムゾーン設定
- `locale`: ロケール生成
- `remmina`: Remmina
- `google-chrome`: Google Chrome
- `bind9`: BIND 9 と `named`
- `dnsmasq`: dnsmasq と `dnsmasq`
- `nginx`: Nginx
- `fail2ban`: fail2ban と `ssh` 保護向けサービス有効化

## ローカル固有値の扱い

ユーザー名、タイムゾーン、ロケール、Docker 利用ユーザーなどの個人値は `group_vars/features.local.yml` に置けます。

## 使い方

1. 対象の WSL 内に Ansible を導入します。
    ```bash
    sudo apt update
    sudo apt install -y ansible
    ```

2. WSL 内の任意の場所に、このテンプレート一式を配置します。
3. 必要な Ansible Collection をインストールします。

    ```bash
    ansible-galaxy collection install -r collections/requirements.yml
    ```

4. `group_vars/features.local.yml.example` を参考に `group_vars/features.local.yml` を作ります。

    例:

    ```yml
    # Git 管理に載せたくないローカル固有値や
    # この端末で有効化したい feature はここで管理する

    enabled_features:
      - base-packages
      - git
      - docker
      - nodejs
      - timezone
      - locale

    # 例:
    # docker_users:
    #   - your-user
    # timezone: Asia/Tokyo
    # locale: ja_JP.UTF-8
    ```

5. 目的に応じて Playbook を実行します。

- `check.yml`: `enabled_features` とホスト情報を表示します。設定変更は行いません。

```bash
ansible-playbook check.yml
```

- `site.yml --check --diff`: 適用前に変更差分を確認します。

```bash
ansible-playbook site.yml --check --diff -K
```

- `site.yml`: `enabled_features` に並んだ feature を順に適用します。

```bash
ansible-playbook site.yml -K
```

- `update.yml`: `apt update` とアップグレード、不要パッケージや古いキャッシュの整理、必要時の再起動判定を行います。

```bash
ansible-playbook update.yml -K
```

サーバー系 feature を個別に有効化したい場合の例:

```yml
enabled_features:
  - bind9
  - nginx
  - fail2ban
```

`bind9` と `dnsmasq` は DNS 機能が重複するため、通常はどちらか片方を有効化してください。

## Q&A

Q. すでに色々変更している環境で実行するとどうなりますか？

A. `enabled_features` に含まれる機能だけを、現在の環境に対して揃えにいきます。すでに条件を満たしているものはそのまま `ok` になり、足りないものは追加されます。feature に含めていないパッケージや設定は、原則そのまま残ります。

Q. feature から外したら、その機能は自動で削除されますか？

A. 現在の構成は「必要なものを追加して揃える」方向が中心で、自動削除は基本的に行いません。`git` や `nodejs` を feature から外しても、すでに入っているパッケージは自動削除されません。

Q. 既存環境で特に注意したほうがよい feature はありますか？

A. `docker` `bind9` `dnsmasq` `nginx` `fail2ban` は既存の導入経路やサービス状態に影響しやすいため、事前に `--check --diff` で差分を見るのが安心です。`timezone` と `locale` も、現在の設定を変更する可能性があります。

Q. どの feature なら比較的影響が小さいですか？

A. `git` `nodejs` `remmina` は比較的追加導入しやすい feature です。ただし Node.js を別の方法で管理している場合は、導入方法の重複に注意してください。

Q. 最初に何を実行すると安全ですか？

A. まず `ansible-playbook check.yml` で有効な feature を確認し、その後 `ansible-playbook site.yml --check --diff -K` で変更差分を確認してから本適用するのがおすすめです。

## 補足

Docker を sudo なしで使うユーザーは `group_vars/features.local.yml` の `docker_users` で指定できます。初回適用後は、グループ反映のためログインし直すか `newgrp docker` を実行してください。

`Node.js` の LTS メジャーバージョンを更新したい場合は、`group_vars/all.yml` の `nodejs_lts_major` を変更してから `ansible-playbook site.yml -K` を再実行してください。
