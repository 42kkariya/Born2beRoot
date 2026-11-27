*This project has been created as part of the 42 curriculum by kkariya.*

# Born2beRoot

## Description

### プロジェクトの概要

VirtualBox の VM に Debian を入れて、subject のルールに沿って安全なサーバーを作るプロジェクトです。暗号化した LVM、SSH、ファイアウォール（UFW）、パスワードポリシー、sudo のルールを設定し、サーバーの状態を 10 分ごとに表示するスクリプト（`monitoring.sh`）を作りました。

### OS の選択（Debian）

Debian（13 trixie、最新の安定版）を選びました。安定性を重視していて情報も多く、初心者におすすめされているからです。

- Debian の長所：安定している。情報が多い。初心者向け。
- Debian の短所：安定性を重視しているので、ソフトが古い（新しいバージョンが入るのが遅い）。
- Rocky の長所：RHEL の無料版で、企業向け。
- Rocky の短所：SELinux の設定が難しい。

### 設計

#### パーティション

起動用の小さい部分（`/boot`）だけ鍵なしにして、残りは暗号化し、その中を LVM で root・swap・home に分けました。

```
sda（30G）
├─ sda1      976M  /boot（暗号化なし）
├─ sda2        1K  （拡張パーティションの印）
└─ sda5       29G
   └─ sda5_crypt（暗号化）
      ├─ kkariya42--vg-root    8G    /
      ├─ kkariya42--vg-swap_1  1.5G  [SWAP]
      └─ kkariya42--vg-home    19.5G /home
```

- **`/boot` を暗号化しない理由**：電源を入れるとカーネルが動き出して、パスフレーズを聞きます。`/boot` まで暗号化していると、カーネルが読めずに動かないので、パスフレーズを聞くことすらできません。
- **LVM を使う理由**：home がいっぱいになったときなどに、あとから大きさを変えたり足したりできます。動かしたまま割り当てを変えられます。普通のパーティションだと、これが難しいです。

#### セキュリティポリシー

- **SSH**：ポートを 22 から 4242 に変え、root ではログインできないようにしました（`/etc/ssh/sshd_config` の `Port 4242`・`PermitRootLogin no`）。
  - 22 のままだと、22 番を片っ端から試す bot に狙われます。
  - `root` という名前は誰でも知っているので、パスワードさえ当てれば入れてしまいます。root は権限が強すぎるので、直接は入れないようにしました。
- **UFW**：4242 番だけを開けて、ほかは全部閉じています。使わないポートを開けておく意味はなく、開けるほど攻撃される入口が増えるためです。
- **パスワードポリシー**
  - 期限：30 日で期限切れ、変更してから 2 日は変えられない、期限の 7 日前に警告（`/etc/login.defs`。すでにいた root と kkariya には `chage` で設定）。
  - 強さ：10 文字以上、大文字・小文字・数字を 1 つ以上、同じ文字は 3 つ連続まで、ユーザー名を含まない、前のパスワードと 7 文字以上違う。root にも同じルールを適用（`/etc/pam.d/common-password` の `pam_pwquality`、`enforce_for_root`）。設定したあと、root と kkariya のパスワードを変え直しました。
  - 長所：パスワードを破られることが少なくなります。
  - 短所：変えるのが面倒なので、同じものを使い回しがちになります。
- **sudo**：失敗は 3 回まで、間違えたときは独自のメッセージ、入力と出力を `/var/log/sudo/` に記録、TTY がある端末からだけ使える（`requiretty`）、使えるパスを制限（`secure_path`）。
  - root でログインしている間ずっと管理者の力を持つのではなく、sudo を打った一瞬だけになるので、危ない時間が短くなります。
  - 誰が何をしたかが記録に残るので、あとから確認できます。

#### ユーザー管理

- root のほかに、ログイン名のユーザー `kkariya` を作り、`sudo` と `user42` のグループに入れました（`usermod -aG sudo,user42 kkariya`）。
- グループにすることで、権限を 1 人ずつではなく、まとめて渡せるようになります。

#### インストールしたサービス

- インストールのときは「SSH server」と「standard system utilities」だけを選び、デスクトップ（GUI）は入れていません。あとから `sudo`・`ufw`・`libpam-pwquality` を入れました。
- 自動で動くもの：`ssh`（4242 番）・`ufw`・`cron`（`monitoring.sh` を 10 分ごとに実行）・`apparmor`。
- GUI を入れないのは、使わないからです。ソフトを入れるほど、攻撃される入口や脆弱性が、バージョンの上げ忘れなどで不用意に増えてしまいます。

### 比較

#### Debian vs Rocky Linux

| | Debian | Rocky Linux |
|---|---|---|
| ソフトを入れるコマンド | `apt` | `dnf` |
| セキュリティの仕組み | AppArmor | SELinux |
| 向いているもの | 安定性重視・初心者 | 企業向け（RHEL の無料版） |
| 短所 | ソフトが古い | SELinux の設定が難しい |

#### AppArmor vs SELinux

どちらも「このプログラムは、ここまでしか触ってはいけない」と制限をかける仕組みです（root の権限で動くプログラムでも制限される）。

- **AppArmor**（Debian）：ファイルのパスで決めるので、簡単に操作できます。この VM では起動時から有効です（`aa-status` で確認）。
- **SELinux**（Rocky）：ファイルやプログラムにラベルを付けて管理します。とても細かく強力に守れますが、設定が難しいです。

#### UFW vs firewalld

どちらもファイアウォール（どのポートの通信を通すかを決める）を、簡単なコマンドで設定するための道具です。

- **UFW**（Debian・Ubuntu）：ルールを 1 つずつ足していって `enable` します。シンプルです。この VM では `ufw allow 4242` で 4242 番だけを開けています。
- **firewalld**（Rocky・RHEL）：動かしたまま設定を変えられ、ゾーン（場所ごとの設定のまとまり）で管理できます。設定がたくさんあったり、場所ごとに変えたい企業のサーバー向けです。

#### VirtualBox vs UTM

どちらも、パソコンの中にもう 1 台のパソコン（VM）を作るソフトです。

- **VirtualBox**：Windows・Linux・Intel の Mac で動きます。42 の PC に入っているので、こちらを使いました。
- **UTM**：Mac 専用です（Apple Silicon の Mac で使う）。

## Instructions

1. ホストで VM を起動します。
   ```
   VBoxManage startvm born2beroot
   ```
2. VM の画面で、ディスクの暗号化のパスフレーズを入力します。
3. ホストのターミナルから SSH で入ります（VirtualBox のポートフォワードで、ホストの 4242 番を VM の 4242 番につないでいます）。
   ```
   ssh kkariya@localhost -p 4242
   ```

`monitoring.sh` は `/usr/local/bin/monitoring.sh` にあり、root の crontab から 10 分ごとに `wall` で全員の端末に表示されます。

## Resources

### 参考資料

- Born2beRoot の subject（v5.2）
- `man` ページ（コマンドや設定ファイルの説明）
- Debian 公式サイト：https://www.debian.org/

### AI の使い方

- 言葉や仕組みの説明（VM・LVM・AppArmor など）と、エラーの読み方を聞きました。
- コマンドを打ったあとに、出力や VM の画面を見てもらい、合っているかを確認しました。
- `monitoring.sh`：材料になるコマンドの意味を 1 行ずつ説明してもらい、自分で打って確かめてスクリプトに足しました。
- README：AIと対話形式で作成した。
