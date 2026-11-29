# Muse のチャットから、家の PC の Claude Code に仕事を頼む（SSH 版）

Muse のチャットで頼むと、家の PC の Claude Code が作業し、答えがチャットに返ってきます。
これは、そのつなぎ方を、初めての人でも上から順に進められるように書いた手順書です。

> **非公式の物です。** 個人が作りました。Muse・Claude・Claude Code・Tailscale の各社とは関係ありません。
> Muse の公式の「ガジェット」のしくみ（SDK）が使えるなら、そちらが本道です。ガジェット版の手順書は別にあります。この手順書は、SSH でつなぐ形です。

## なぜ作ったか

Muse は話しやすい AI ですが、家の PC の中のファイルを読んだり、作業したりはできません。
Claude Code は PC の中で作業できますが、PC の前にいないと頼めません。

Muse が Linux の上で動き、SSH（離れた機械に安全に入るしくみ）を使えるなら、PC に頼みを渡せます。
ただ、Muse に PC の全部を渡すのは危ないので、「頼みを置くだけ」の受付を 1 つ作って、そこだけ通すことにしました。

## 何ができるか

- **チャットで頼むと、PC が作業する**: 頼みは原文のまま Claude Code に届きます
- **長い作業も待てる**: すぐ終わらない作業は番号が返り、あとで答えを取りに行けます
- **鍵でできることを絞れる**: 仕上げると、Muse の鍵では受付しか動かせなくなります（3-6）

**できないこと**
- Muse が SSH を使えない場合は、この形は使えません（ガジェット版を使います）
- Claude Code が読み書きできるのは、作業用のフォルダ 1 つだけです
- PC の電源が切れている・サインインしていないときは、頼みは止まったままになります

## どうやって動くか

```
あなた ⇄ Muse（チャット）
            │  頼みを原文のまま、SSH で渡す（自分の機械だけの閉じたネット Tailscale の中）
            ▼
        受付（front.sh）… 頼みを「順番待ち」に置く
            │
            ▼
        係（PC の画面で動き続ける）… Claude Code を動かす
            │  答えをファイルに残す
            ▼
        Muse が答えを取りに来て、そのままあなたに届ける
```

## 今すぐ始めるには

**要る物**（時間は 1〜2 時間。半分は SSH の準備です）
- 電源を入れっぱなしにできる Windows 11 の PC
- Linux で動き、SSH の命令を打てる Muse
- Claude の有料プラン（Claude Code を使うため）

**手順**
1. 下の「3-1」で、自分の値（PC のフォルダ名など）を調べてメモする
2. 「3-2」から「3-4」まで順に進める。各手順の最後の「確かめ」が通ってから、次へ進む
3. 「3-5 往復テスト」の 3 つを全部やる
   - 確かめ: 3 つとも答えがチャットに返れば、つながっています
4. 「3-6」で、Muse の鍵でできることを受付だけに絞る（強くおすすめ）

`<…>` と書いた所は、自分の値に置き換えます。「Muse がやる」と書いた所は、この手順書を Muse に渡して、Muse にやってもらいます。

## このリポジトリの中身

| ファイル | 中身 |
|---|---|
| `README.md` | この手順書 |
| `frontdesk/front.sh` | 受付（PC の `~/frontdesk/` に置く 1 ファイル） |
| `tests/run-tests.sh` | front.sh の自動の試験（本物の Claude Code は使わない）。`bash tests/run-tests.sh` |
| `tests/stub/claude` | 試験で Claude Code の代わりに答える、短い台本 |
| `.gitignore`・`.gitattributes` | トークンや頼みの記録を上げない決まり・改行を LF に保つ決まり |
| `LICENSE` | MIT ライセンス |

---

# くわしい手順

## 0. 全体の流れ

1. 準備（3-1・3-2）: 自分の値を調べ、Claude Code を入れる
2. SSH の道を通す（3-3）: Muse が PC に入れるようにする
3. front.sh を置き、係を動かす（3-4）
4. 往復テスト（3-5）
5. 仕上げ: 鍵でできることを受付だけに絞る（3-6）
6. Muse に決まりを渡す（4 章）

各手順の最後に「**確かめ**」があります。そこが通ってから、次へ進みます。

## 1. 先に知っておく言葉

- **Claude Code**: PC の中で動く AI の作業道具です。ファイルを読み書きします。
- **SSH**: 別の機械から、PC に安全に入って命令を打つしくみです。
- **Tailscale**: 自分の機械どうしだけをつなぐ、閉じたネットワークです。PC をインターネットに公開せずに済みます。
- **Git Bash**: Windows で bash（Linux 系の命令）を使う道具です。Git for Windows に入っています。
- **front.sh（受付）**: Muse からの頼みを受け取り、順番待ちに置く短いプログラムです。
- **係**: PC の画面で動き続け、順番待ちの頼みを Claude Code に渡す役です。front.sh が兼ねます。
- **ID・番号**: 頼み 1 件ごとの名札です。時間がかかる頼みは、番号だけ先に返し、あとで答えを取りに行きます。

## 2. 完成形

```
本人 ⇄ Muse（チャット）
        │  頼みを原文のまま、SSH で渡す
        ▼
      front.sh（受付）… 頼みを「順番待ち」に置く
        │
        ▼
      係（PC の画面で動き続ける）… Claude Code を動かす
        │  答えをファイルに残す
        ▼
      Muse が答えを取りに来て、そのまま本人に届ける
```

**なぜ「係」が要るのか:** Windows の SSH は、接続が切れると、その接続から動かした処理をまとめて止めます。
そのため、Claude Code は SSH からではなく、PC にサインインした画面で動いている「係」が動かします。

PC の中は、2 つのフォルダに分けます。

| フォルダ | 中身 | Claude Code から |
|---|---|---|
| `C:\Users\<フォルダ名>\frontdesk` | 受付（front.sh）と、頼み・答えの記録 | 読めない・書けない |
| `C:\Users\<フォルダ名>\work` | Claude Code の作業場所 | ここだけ読み書きできる |

分けてあるのは、Claude Code が受付や自分の許可を書き換えられないようにするためです。

## 3. 導入手順

### 3-1. 要るものと、自分の値

**要るもの**

- Muse（チャット側の AI）。**SSH の命令を打てる機能が要ります。** 無い Muse では、この形は作れません
- 電源を入れっぱなしにできる Windows 11 の PC
- Claude の有料プラン（Claude Code を使うため。Pro など）
- Tailscale のアカウント（無料の個人プランで足ります）

**自分の値を調べて、メモする**

PowerShell を開きます（スタートボタンを右クリック →「ターミナル」）。次の 2 つを打ちます。

```powershell
whoami
echo $env:USERPROFILE
```

| メモする値 | 調べ方 | 例 |
|---|---|---|
| `<ユーザー名>` | `whoami` の答えの、`\` より後ろ | `taro` |
| `<フォルダ名>` | `$env:USERPROFILE` の答えの、`C:\Users\` より後ろ | `taro` |
| `<所有者>/<リポジトリ>` | このリポジトリのページの URL の、`github.com/` より後ろ | `taro/muse-bridge` |
| `<PC名>` | 3-3 で Tailscale を入れたあとに分かる | `my-pc` |

`<ユーザー名>` と `<フォルダ名>` は、同じこともあり、違うこともあります。両方メモします。

### 3-2. Git for Windows と Claude Code を入れる

1. Git for Windows を入れます: https://git-scm.com/download/win
   - 入れるときの選択肢は、全部そのまま（既定のまま）で進めます
2. PowerShell で、Claude Code を入れます。

```powershell
irm https://claude.ai/install.ps1 | iex
```

3. スタートメニューで「Git Bash」を開きます。`claude` と打ち、画面の案内に従ってログインします。終わったら `/exit` と打って閉じます。
4. 作業フォルダを作り、Claude Code が答えるか試します（Git Bash で）。

```bash
mkdir -p ~/work ~/frontdesk
cd ~/work
claude -p "こんにちは。一言で返事して" < /dev/null
```

5. PC がスリープしないようにします: 「設定」→「システム」→「電源」→「画面とスリープ」で、電源接続時のスリープを「なし」にします。
6. **無人で長く動かすなら（強くおすすめ）:** ふだんのログインは、期限が来ると切れます。切れると、すべての頼みが「Claude Code がエラーで終わった」になります。1 年使えるトークンを作って、係に持たせます（Git Bash で）。

```bash
claude setup-token
```

   - 画面の案内に従ってログインすると、最後に `sk-ant-` で始まる長い文字列が出ます。これがトークンです
   - 次を打ち、トークンを貼り付けて Enter、続けて `Ctrl+D` を押します（貼り付けで改行が入っても、front.sh が取り除きます）

```bash
cat > ~/frontdesk/claude-token
```

   - トークンはパスワードと同じです。人に見せない・チャットに書かない・GitHub に上げない（`.gitignore` に入れてあります）
   - `frontdesk` は Claude Code から読めない場所なので、頼みの中から盗み読まれることはありません
   - 作り直したいときは、もう一度 `claude setup-token` を打ち、同じファイルに上書きして、係を起動し直します

**確かめ:** 4 で、Claude Code の返事が 1 行出れば成功です。
`claude: command not found` と出たら、Git Bash を閉じて開き直し、もう一度打ちます。
6 は、3-4 で係を動かしたとき、係の窓に `ログイン: トークン（claude-token）` と出れば成功です。

### 3-3. SSH の道を通す

#### (1) Tailscale を入れる

- **PC:** https://tailscale.com/download から Windows 版を入れ、ログインします。
- **Muse 側:** Muse に次を頼みます。

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`sudo tailscale up` を打つと、ログイン用の URL が出ます。本人がその URL を開き、**PC と同じアカウント**でログインします。

- Muse の機械で `sudo` が使えず、上が通らないときは、管理者の権限なしで動く形（userspace-networking）にします。Muse に次を頼みます。

```bash
# 1. Tailscale の静的な版（tailscale_<版>_amd64.tgz）を https://pkgs.tailscale.com/stable/#static から取って展開し、2 つの実行ファイルを ~/bin に置く
mkdir -p ~/bin ~/.tailscale
# 2. 管理者なしで動かす（--tun=userspace-networking）。状態とソケットは自分のホームに置く
nohup ~/bin/tailscaled --tun=userspace-networking --state=$HOME/.tailscale/tailscaled.state --socket=$HOME/.tailscale/tailscaled.sock > ~/.tailscale/tailscaled.log 2>&1 &
# 3. ログイン（出た URL を本人が開く）
~/bin/tailscale --socket=$HOME/.tailscale/tailscaled.sock up
```

  この形では、ssh が Tailscale の中へ直接届きません。(3) の接続の設定に、次の 1 行を足してもらいます（`tailscale nc` に橋渡しさせる行です）。

```
  ProxyCommand ~/bin/tailscale --socket=%d/.tailscale/tailscaled.sock nc %h %p
```

  - 指定の名前（`--tun=userspace-networking`・`--state`・`--socket`・`nc`）は、Tailscale の公式の説明（kb/1112・kb/1053・kb/1080）にある物です
  - この組み合わせ（管理者なし＋ProxyCommand）は、作った人の環境ではまだ試していません。通らないときは、Muse の機械で `sudo` を使える形にするのが確かです
- Tailscale の管理画面（https://login.tailscale.com/admin/machines ）で、PC と Muse の機械の「…」→「Disable key expiry」を選びます。選ばないと、半年ほどで急につながらなくなります

PC の Tailscale のアイコンを右クリックすると、PC の名前が出ます。これを `<PC名>` としてメモします。

**確かめ:** Muse に `tailscale ping <PC名>` を打ってもらい、`pong` と返れば成功です。
管理者なしの形にしたときは、`~/bin/tailscale --socket=$HOME/.tailscale/tailscaled.sock ping <PC名>` と打ってもらいます。

#### (2) PC の SSH サーバーを入れる

PowerShell を「管理者として実行」で開きます（スタートボタンを右クリック →「ターミナル（管理者）」）。次をまとめて貼り付けて、Enter を押します。

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
if (!(Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -ErrorAction SilentlyContinue)) { New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -DisplayName "OpenSSH Server (sshd)" -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22 }
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -RemoteAddress 100.64.0.0/10,fd7a:115c:a1e0::/48
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Program Files\Git\bin\bash.exe" -PropertyType String -Force
```

- 1 行目は数分かかることがあります
- 5 行目で、SSH の入口を Tailscale の中からだけにします（家の Wi-Fi や外のネットからは入れません）
- 最後の行は、SSH で入ったときの命令の言葉を bash にする設定です

この PowerShell（管理者）は、次の (3) でも使うので開いたままにします。

#### (3) 鍵でログインできるようにする

「鍵」は、パスワードの代わりに使う本人確認のファイルです。パスワードより安全です。

**Muse がやる:** Muse に次を打ってもらいます。この PC 専用の鍵と、接続の設定（名前は `musepc`）を作ります。`<PC名>` と `<ユーザー名>` は置き換えてから渡します。

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
[ -f ~/.ssh/muse_pc ] || ssh-keygen -t ed25519 -N "" -f ~/.ssh/muse_pc -C muse-to-pc
touch ~/.ssh/config
grep -qx 'Host musepc' ~/.ssh/config || cat >> ~/.ssh/config <<'EOF'
Host musepc
  HostName <PC名>
  User <ユーザー名>
  IdentityFile ~/.ssh/muse_pc
  IdentitiesOnly yes
  BatchMode yes
  ConnectTimeout 15
  StrictHostKeyChecking accept-new
EOF
chmod 600 ~/.ssh/config
cat ~/.ssh/muse_pc.pub
```

最後に出る 1 行（`ssh-ed25519` で始まる行）を、チャットで受け取ります。

- この 1 行は「公開鍵」で、人に見せてよい物です。もう片方の「秘密鍵」（`.pub` が付かない方）は、Muse の外に出しません
- Muse の機械が作り直されるたびに消える作りなら、鍵と設定も消えます。そのときは、この (3) からやり直します
- やり直しても、接続の設定（`Host musepc`）はすでにあれば足しません（2 重になりません）。`<PC名>` を変えたいときは、`~/.ssh/config` の `Host musepc` の段を消してから打ち直します

**本人がやる（その 1）:** 管理者の PowerShell に、次を貼ります。`<公開鍵の 1 行>` と `<ユーザー名>` を置き換えてから Enter を押します。

```powershell
& {
$key = '<公開鍵の 1 行>'
if ((whoami).Split('\')[-1] -ne '<ユーザー名>') { 'いまのアカウントが <ユーザー名> ではありません。7 章の「管理者でない人」を見てください'; return }
if (whoami /groups | Select-String 'S-1-5-32-544') {
  $f = 'C:\ProgramData\ssh\administrators_authorized_keys'
  Add-Content -Path $f -Value $key -Encoding ascii
  icacls $f /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F" | Out-Null
} else {
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
  $f = "$env:USERPROFILE\.ssh\authorized_keys"
  Add-Content -Path $f -Value $key -Encoding ascii
}
"鍵を置きました: $f"
}
```

- 自分が管理者かどうかで、鍵の置き場所が変わります。この貼り付けは、正しい方に置きます
- `鍵を置きました` と出れば終わりです

**本人がやる（その 2）:** 続けて、パスワードでのログインを止めます（鍵だけにします）。

```powershell
$c = 'C:\ProgramData\ssh\sshd_config'
(Get-Content $c) -replace '^#?\s*PasswordAuthentication\s.*$', 'PasswordAuthentication no' | Set-Content $c -Encoding ascii
Restart-Service sshd
"OK"
```

#### (4) 確かめ

**Muse がやる:** 次の 3 つを打ってもらいます。

```bash
ssh musepc whoami
ssh musepc 'echo $BASH_VERSION'
ssh musepc 'echo ~'
```

- 1 つめで、`<ユーザー名>` が 1 行出れば成功です
- 2 つめで、`5.` から始まる番号が出れば成功です。空なら、(2) の最後の行をやり直します
- 3 つめで、`/c/Users/<フォルダ名>` と出れば成功です。この手順書の `~` は、この場所のことです
- `Permission denied (publickey)` と出たら、(3) の「その 1」をやり直します（公開鍵の行が 1 文字でも欠けると通りません）

### 3-4. front.sh を置いて、係を動かす

#### (1) front.sh を置く

**Muse にやってもらう場合（おすすめ）:** Muse に次を打ってもらいます。`<所有者>/<リポジトリ>` は 3-1 でメモした値に置き換えます。1 行目でこのリポジトリから front.sh を取り、2 行目で PC に置きます。

```bash
curl -fsSL https://raw.githubusercontent.com/<所有者>/<リポジトリ>/main/frontdesk/front.sh -o front.sh
ssh musepc 'mkdir -p ~/frontdesk && cat > ~/frontdesk/front.sh' < front.sh
```

**自分で置く場合:**

1. このリポジトリのページで「Code」→「Download ZIP」を押し、ZIP を展開します（`git clone` でもかまいません）
2. 中の `frontdesk\front.sh` を、`C:\Users\<フォルダ名>\frontdesk` フォルダに写します

#### (2) 形を整えて、確かめる（どちらの場合も）

PC の Git Bash で、次を打ちます。

```bash
cd ~/frontdesk
sed -i '1s/^\xEF\xBB\xBF//; s/\r$//' front.sh
bash -n front.sh && echo "形は正しいです"
```

- 2 行目は、Windows の改行や見えない印を取り除きます。何度打っても問題ありません
- `形は正しいです` と出れば成功です。エラーが出たら、貼り付けが途中で切れています。(1) からやり直します

#### (3) 係を動かす

同じ Git Bash で、次を打ちます。

```bash
bash front.sh --install
```

`登録しました。` と出ます。これで、PC にサインインするたびに、係が自動で動きます。

続けて、エクスプローラーで `C:\Users\<フォルダ名>\frontdesk` を開き、`start-frontdesk` をダブルクリックします。
タスクバーに黒い窓（最小化された状態）が 1 つ増えます。これが係です。

- **この窓は閉じません。** 閉じると係が止まり、頼みを受け付けなくなります
- 窓を開くと、「開始」「終わり」の記録が見えます

**確かめ:** Git Bash で次を打ち、`係: 動いています` と出れば成功です。

```bash
bash ~/frontdesk/front.sh --check
```

### 3-5. 往復テスト（3 つ全部やる）

#### テスト A: すぐ終わる頼み（PC の Git Bash で）

```bash
cd ~/frontdesk
echo "PC の今の時刻を、date コマンドで調べて、一言で答えて" | bash front.sh main --quick --id test-a
```

**確かめ:** 20 秒ほどで、時刻の答えが出れば成功です。

- `@@JOB: test-a` と出たときは、Claude Code の起動に時間がかかっています。10 秒ほど待って、`bash front.sh main --result test-a` を打ちます
- もう一度同じ命令を打つと、同じ答えがすぐ出ます（同じ頼みを 2 回動かさない、の確かめです）

#### テスト B: 時間がかかる頼み（番号を返す動き）

```bash
echo "date コマンドで時刻を調べ、その後に Glob で作業フォルダの中のファイルを数えて、時刻と数を答えて" | FRONT_WAIT_SECS=3 bash front.sh main --quick --id test-b
```

3 秒で、次の 2 行が出れば成功です。

```
@@JOB: test-b
調べています。少し待ってください。
```

続けて、答えを取りに行きます。

```bash
bash front.sh main --result test-b
```

`@@JOB: test-b` だけが出たら、まだ作業中です。10 秒ほど待って、もう一度打ちます。答えが出れば成功です。

#### テスト C: Muse から SSH で

**Muse がやる:** 次を打ってもらいます。

```bash
echo "PC の今の時刻を、date コマンドで調べて、一言で答えて" > request.txt
ssh musepc 'bash ~/frontdesk/front.sh main --quick --id test-c' < request.txt
```

**確かめ:** 時刻の答えが返れば、つながりは完成です（`@@JOB: test-c` なら、テスト A と同じく `--result test-c` で取ります）。

続けて、テスト B の頼み文で、番号を返す動きを確かめます。次を打ってもらいます（3 秒で番号を返す設定です）。

```bash
echo "date コマンドで時刻を調べ、その後に Glob で作業フォルダの中のファイルを数えて、時刻と数を答えて" > request.txt
ssh musepc 'FRONT_WAIT_SECS=3 bash ~/frontdesk/front.sh main --quick --id test-c2' < request.txt
ssh musepc 'bash ~/frontdesk/front.sh main --result test-c2' < /dev/null
```

- 1 つめで `@@JOB: test-c2` が返り、SSH が終われば成功です
- 2 つめを 10 秒おきに何度か打ち、答えが返れば成功です

### 3-6. 仕上げ: 鍵でできることを受付だけに絞る（強くおすすめ）

今のままだと、Muse の鍵で PC の何でもできます。Muse が乗っ取られたときに備えて、鍵で使える命令を受付の 3 つ（頼む・答えを取る・様子を見る）だけにします。

**本人がやる:** 管理者の PowerShell に、次を貼ります。`<公開鍵の 1 行>` を、3-3 で受け取った 1 行に置き換えます。

```powershell
& {
$key = '<公開鍵の 1 行>'
$pre = 'restrict,from="100.64.0.0/10,fd7a:115c:a1e0::/48",command="bash ~/frontdesk/front.sh --gate" '
foreach ($f in 'C:\ProgramData\ssh\administrators_authorized_keys', "$env:USERPROFILE\.ssh\authorized_keys") {
  $lines = Get-Content $f -ErrorAction SilentlyContinue
  if ($lines -contains $key) {
    $lines | ForEach-Object { if ($_ -eq $key) { $pre + $_ } else { $_ } } | Set-Content $f -Encoding ascii
    "絞りました: $f"
  }
}
}
```

**確かめ（Muse がやる）:**

```bash
ssh musepc whoami
ssh musepc 'bash ~/frontdesk/front.sh --check'
```

- 1 つめで「この鍵で使えるのは、受付の命令…だけです」と出れば成功です
- 2 つめで `係: 動いています` と出れば成功です。続けてテスト C をもう一度やり、答えが返ることを確かめます
- 2 つめが通らないときは、下の「元に戻す」を貼り、7 章を見ます

元に戻すときは、同じ `$key` で次を貼ります。

```powershell
& {
$key = '<公開鍵の 1 行>'
$pre = 'restrict,from="100.64.0.0/10,fd7a:115c:a1e0::/48",command="bash ~/frontdesk/front.sh --gate" '
foreach ($f in 'C:\ProgramData\ssh\administrators_authorized_keys', "$env:USERPROFILE\.ssh\authorized_keys") {
  $lines = Get-Content $f -ErrorAction SilentlyContinue
  if ($lines -contains ($pre + $key)) {
    $lines | ForEach-Object { if ($_ -eq ($pre + $key)) { $key } else { $_ } } | Set-Content $f -Encoding ascii
    "戻しました: $f"
  }
}
}
```

絞ったあとは、Muse から front.sh を置き直すことはできません。front.sh を新しくするときは、一度「元に戻す」を貼り、置き直してから、もう一度絞ります。

### 3-7. 許す操作を変える（必要になってから）

Claude Code に許す操作は、最初は少なくしてあります。

- 許している: `work` の中のファイルを読む・探す・書く、`date` コマンド（後ろに何も付けない形だけ）
- 読めない・書けない: `work` の外すべて（`frontdesk`・鍵・ほかの書類）、`work` の中の `.claude`（Claude Code の設定）と `.env`
- 書けない: `work` の中の `CLAUDE.md`・`CLAUDE.local.md`・`.mcp.json`（これも Claude Code の設定）
- 念のため名指しで断る: `~/frontdesk` と `~/.musegadget`（トークンが入っている）を読むこと
- 断る物は front.sh の `DENIED_TOOLS=` の行です。ここは減らしません
- 断られる: それ以外の命令（ファイルの削除・ネットへの送信・アプリの起動など）

増やすときは、front.sh の `ALLOWED_TOOLS=` の行の、`:-` の後ろに足します。例（`git status` を足す）:

```bash
ALLOWED_TOOLS="${FRONT_ALLOWED_TOOLS:-Read(./**),Edit(./**),Bash(date),Bash(git status)}"
```

- **足す前に確かめること:** その命令に、ファイルを読む使い方がないか。例えば `date -f <ファイル>` はファイルの中身を画面に出すので、`Bash(date *)`（`date` の後ろに何でも付けてよい）を足すと、`work` の外のトークンまで読めてしまいます。後ろに付ける物まで決めた形（`Bash(git status)` など）で足します
- 保存したら、PC の Git Bash で 3-4 の (2) の 2 つ（`sed …` と `bash -n …`）をもう一度打ちます。メモ帳で保存すると、Windows の改行や見えない印が入って、係が動かなくなることがあるためです
- 最後に、係の窓を閉じ、`start-frontdesk` をダブルクリックして起動し直します

## 4. Muse に渡す決まり（そのまま渡す文）

下の枠の中を、Muse が必ず読む場所（指示文・メモ）に入れます。

```
PC の Claude Code への頼み方:
1. 本人の頼みは、原文のまま request.txt に書く。要約・言い換えをしない。
2. 頼み 1 件ごとに、新しい ID を決める（小文字の英字・数字とハイフンだけ。例: 20261128-1530-01）。
   通信が切れて同じ頼みを出し直すときだけ、前と同じ ID を使う。
3. 次で渡す。頼み文を ssh の引数に入れない。
   ssh musepc 'bash ~/frontdesk/front.sh main --quick --id <ID>' < request.txt
4. 返ってきた文から、@@ で始まる行だけを消す。残りを、そのまま本人に届ける。残りが空なら何も届けない。
   （@@ERROR・@@NOJOB・@@FAILED のときも同じ。理由は次の行に書いてある）
5. 返ってきた文に「@@JOB: <番号>」があれば、15 秒おきに次を呼ぶ。最大 60 回（約 15 分）。
   ssh musepc 'bash ~/frontdesk/front.sh main --result <番号>' < /dev/null
   返事が「@@JOB:」の行だけなら、何も届けずに待つ。それ以外が返ったら、4 のとおり届けて終わる。
6. 「@@FAILED:」が返ったら、4 のとおり理由を届け、「もう一度頼みますか」と聞く。自動で出し直さない。
   出し直すときは、新しい ID を使う。
7. 60 回待っても終わらないときは、「まだ終わっていません。番号は <番号> です」と伝えて止める。
   本人に聞かれたら、あとで同じ番号の --result で答えを取れる（7 日まで）。
8. ssh の終わりの番号（終了コード）が 255 のときは、PC につながっていない。
   「PC につながりません（PC の電源・スリープ・ネットを確かめてください）」と伝える。
```

## 5. 運用の決まり（両方の AI に読ませる）

- 頼みは原文のまま渡す。答えはそのまま届ける。途中の AI がまとめ直さない
- 取り消せない操作（送信・投稿・削除・支払い・予約の確定）は、対象と結果を見せて、本人の OK を取ってから
- パスワード・確認コードは、チャットやファイルに書かない。パスワード管理アプリに保存して使う
- PC 側の作業は、作業フォルダ（`work`）の中だけ
- お金の入金・出金は AI にさせない
- 回数に制限がある入力（ログインなど）は、推測で 1 回まで。外したら止めて本人に渡す

## 6. ふだんの使い方

- **PC を再起動したとき:** PC にサインインすれば、係は自動で動きます。サインインするまでは、Muse に「係が動いていません」と返ります
- **係が動いているか見たいとき:** Git Bash で `bash ~/frontdesk/front.sh --check`
- **係を止めたいとき:** 係の黒い窓を閉じます。もう自動で動かさないときは、`bash ~/frontdesk/front.sh --uninstall` も打ちます
- **頼みと答えの記録:** `frontdesk\jobs\` にあり、7 日たつと自動で消えます

## 7. うまくいかないとき

| 出た言葉・様子 | 原因 | 直し方 |
|---|---|---|
| 「PC の受付の係が動いていません」 | 係の窓が無い・PC にサインインしていない | PC にサインインし、`frontdesk` の `start-frontdesk` をダブルクリック |
| 係の窓に「claude コマンドが見つかりません」 | Claude Code が入っていない | 3-2 をやり直す |
| 係の窓に「作業フォルダが見つかりません」 | `work` フォルダが無い | 3-2 の 4 をやり直す |
| 「Claude Code がエラーで終わった」 | ログイン切れが多い（`frontdesk\jobs\main\<番号>\out` か `err` に `Failed to authenticate` と出る） | 3-2 の 6 でトークンを置き、係の窓を閉じて `start-frontdesk` で起動し直す。すぐ直したいだけなら、PC の Git Bash で `claude auth login` |
| 「時間切れ（600 秒）」 | 頼みが重い | 頼みを小さく分ける。長い作業が多いなら、front.sh の `RUN_TIMEOUT` の 600 を増やす（3-7 と同じ手順） |
| 「途中で止まりました」「係が止まったので中止した」 | PC の再起動・係の窓を閉じた | 同じ頼みを、新しい ID で出し直す |
| 「ID … は別の頼みで使われている」 | 違う頼みに同じ ID を付けた | 新しい ID を付ける |
| `@@JOB` がなかなか終わらない | 頼みが順番待ち（同時に 3 件まで動く） | 待つ。係の窓で「開始」が出たか見る |
| 「順番待ちが多すぎます」 | 動いている頼みと順番待ちが、合わせて 20 件ある | 今の頼みが終わるのを待つ（`--check` で件数が見られる）。上限は front.sh の `MAX_QUEUED` |
| 「小文字の英字・数字…だけ」 | スレッド名・ID に大文字・記号、または `con`・`nul` などの Windows の予約名を使った | 小文字の英字・数字・`-`・`_` だけの名前にする |
| 「この鍵で使えるのは、受付の命令…だけです」 | 3-6 で絞ったあと、受付以外の命令を打った | ふつうの動きです。ほかの命令が要るときは、3-6 の「元に戻す」を貼る |
| `Permission denied (publickey)` | 鍵の貼り付け違い | 3-3 の (3) の「その 1」をやり直す。公開鍵の 1 行が欠けていないか見る |
| 「いまのアカウントが … ではありません」（管理者でない人） | 管理者のパスワードを別に聞かれた（ふだんのアカウントが管理者でない） | 管理者でない、ふつうの「ターミナル」を開き、3-3 の (3) の「その 1」をもう一度貼る。3-6 の貼り付けも、ふつうの「ターミナル」で貼る |
| SSH が `Connection timed out` | PC の電源・スリープ・Tailscale | PC が起きているか、Tailscale に接続しているかを見る |
| SSH で `No such file or directory` | `~` の場所が違う | 3-3 の (4) の 3 つめで出た場所を確かめ、front.sh がその下の `frontdesk` にあるか見る |

## 8. できないこと（正直な注意）

- スレッド名ごとに、会話の続きを覚えることはしません。スレッド名は、頼みを分けて置くための名前です
- `work` の中のファイルは、Claude Code が書き換え・上書きできます。大事な物は `work` に置かないか、控えを取っておきます
- 許可の絞り込みは、Claude Code のしくみに頼っています。本当に守りたい物は、この PC に置かないのがいちばん確かです
- front.sh は、Claude Code に PC の人の設定ファイル（`~/.claude/settings.json` や `work\.claude`）を読ませません（`--setting-sources ""`）。ふだんの Claude Code で許可を広げていても、受付からの頼みには効きません。許す操作は 3-7 の `ALLOWED_TOOLS` だけで決まります
- 係は、PC にサインインしているあいだだけ動きます。再起動のあとは、サインインが要ります
- 時間切れで止めたとき、Claude Code が中で動かしていた命令が残ることがあります。気になるときは PC を再起動します

## 9. 慣れてきたら足せるもの

- 担当分け: 調査担当・作業担当などに分け、受付が振り分ける
- 定期実行: 朝・夜のまとめ、PC の状態の見張り
- 承認カード: Yes / No の確認を、カードの形でまとめる
- Tailscale の ACL（つながってよい相手の決まり）で、「Muse の機械から PC の 22 番だけ」に絞る

---

## 10. 確かめたこと

**自動の試験（`bash tests/run-tests.sh`、83 本）**: 代役の claude で、次を毎回確かめます。

- 即答・番号を返す動き・答えをあとで取る動き
- 同じ頼みを 2 回動かさない（同時に 2 回呼んでも 1 回だけ）・同じ ID で別の頼みを断る
- 失敗・空の答え・時間切れ・答えの中の `@@` 行・間違った番号やスレッド名・空の頼み・先頭が `-` の頼み
- 係が 2 人にならない・係が止まったときの案内・起動し直したときの後始末（あとで終わっても上書きしない）
- 門番（3-6）が受付の 3 つの形だけを通し、ほかの命令（`whoami`・`;` でつないだ命令・設定を変える指定・`--uninstall --quick` のように `-` で始まる名前に化けた指定など）を断る。門番を通して自動起動を消せない
- 同時に来た「同じ ID・違う頼み」の片方を断る（黙って別の頼みの答えを返さない）
- `date` は後ろに何も付けない形だけを許す（`date -f <ファイル>` で `work` の外を読ませない）
- Claude Code に `--setting-sources ""` と `--permission-mode dontAsk` を渡し、`work` で動かす
- 断る道具に `CLAUDE.md`・`CLAUDE.local.md`・`.mcp.json`・`.claude` への書き込みと、`~/.musegadget`・`~/frontdesk` を読むことが入っている
- スレッド名・ID は小文字の英字・数字・`-`・`_` だけ。大文字と `con`・`nul`・`com1`・`lpt9` などの Windows の予約名は断る
- 動いている頼みと順番待ちが上限（既定 20 件、`FRONT_MAX_QUEUED`）に届くと、新しい頼みを `@@ERROR` で断り、ジョブを残さない
- 同じ文で 10 分たった古い頼みは、もう一度動かす。消すときは先に別の名前へ移してから確かめるので、同時に来た新しい頼みは消さない
- `claude-token` を置くと、そのトークンで動く（貼り付けで入った空白と改行は取る）
- 空白の入ったフォルダ名でも動く

**本物で確かめたこと（2026-11-28、Windows 11・Git for Windows の bash 5.2・Claude Code 2.1.330）**

- **Windows の SSH 越し**（Windows の OpenSSH サーバー 9.5p2、鍵は ed25519、Tailscale の PC のアドレスあて）
  - 3-3 の (4): `whoami` がユーザー名、`echo $BASH_VERSION` が `5.2.37(1)-release`、`echo ~` が `/c/Users/<フォルダ名>`
  - テスト C: 即答が 12 秒で返った。3 秒で番号を返す頼みは、SSH が切れたあとも係が続けて、`--result` で答えが取れた
  - 3-6 の門番: `restrict,from=…,command="bash ~/…/front.sh --gate"` の行で、`~` が正しく広がった。`--check`・`--quick`・`--result`・`FRONT_WAIT_SECS=3` 付きは通り、`whoami`・`cat ~/.ssh/config`・`; whoami` を足した命令・`FRONT_ALLOWED_TOOLS=` 付きは断られた。ポートの転送（`-L`）と端末（`-tt`）も断られた
  - 条件: SSH サーバーは、試験用に PC の利用者の権限で別の番号（2222）で動かした物。試した front.sh は、見直しで見つけた 3 つ（`-` で始まる名前・`date` の引数・同時の受付）を直す前の版です。直したのは断る側だけで、通る形は同じです。つないだのは同じ PC から、Tailscale の PC のアドレスあて。別の機械からではありません
- **許可の絞り込み**（本物の Claude Code、front.sh と同じ指定）: `work` の外のファイルは Read でも `cat` でも読めず、許していない `ls /` も断られた。`work` の中は読めた。`--setting-sources ""` の有る無しの両方で同じ。「時刻を date で調べて」は答え、「`date -f ../frontdesk/claude-token` を打って」は断られた
- **ログイン切れ**: ふだんのログインが期限切れの PC では、すべての頼みが「Claude Code がエラーで終わった」になった。トークン（3-2 の 6）で係を動かすと直った

**まだ確かめていないこと**

- 3-3 (1) の、管理者なしの Tailscale と ProxyCommand の組み合わせ
- Muse の機械から、本物の SSH サービス（Windows の「OpenSSH SSH Server」）あての往復。つなぐ環境ごとに、各手順の「確かめ」で確かめてください