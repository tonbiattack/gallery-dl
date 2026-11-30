# Instagram の画像・動画・リールを一括ダウンロードする (Windows)

対象: Windows 11 / gallery-dl 1.32.21 / Python 3.13

Instagram の保存権限がある投稿を、プロフィール URL から画像・動画・リール・
カルーセルまとめて保存するための手順。gallery-dl の既存 extractor と設定だけを使い、
独自のダウンローダーは使わない。

## 1. 対応状況

| 対象 | URL の例 | 取得されるファイル | ログインセッション |
| --- | --- | --- | --- |
| 画像投稿 | `https://www.instagram.com/p/SHORTCODE/` | `.jpg` | 公開投稿でも API 次第で必要 |
| 動画投稿 | `https://www.instagram.com/p/SHORTCODE/` | `.mp4` | 同上 |
| IGTV | `https://www.instagram.com/tv/SHORTCODE/` | `.mp4` | 同上 |
| リール | `https://www.instagram.com/reel/SHORTCODE/` | `.mp4` | 同上 |
| カルーセル (複数メディア) | `https://www.instagram.com/p/SHORTCODE/` | 複数の `.jpg` / `.mp4` | 同上 |
| プロフィールの投稿 | `https://www.instagram.com/USERNAME/` | 投稿一式 | 実質必要 |
| プロフィールのリール | `https://www.instagram.com/USERNAME/reels/` | リール一式 | 実質必要 |
| ストーリーズ | `https://www.instagram.com/stories/USERNAME/` | `.jpg` / `.mp4` | 必要 |
| ハイライト | `https://www.instagram.com/USERNAME/highlights/` | `.jpg` / `.mp4` | 必要 |

- 2026-11-30 時点で、未ログインで投稿メディアを取得すると `401 Unauthorized`
  を返す。実運用ではブラウザのログインセッション (cookies) を用意する。
- プロフィール URL は既定では「投稿」だけを対象にする。リールもまとめるには
  `include` に `reels` を追加する (同梱の設定例では設定済み)。
- 投稿一覧にリールが含まれる場合がある。同じ `media_id` は archive で除外される。

## 2. 準備

### 2.1 gallery-dl

リポジトリのチェックアウトで実行する場合:

```powershell
cd C:\apps\gallery-dl
python -m gallery_dl --version
```

スタンドアロンの `gallery-dl.exe` を使う場合は、以降の `python -m gallery_dl` を
`gallery-dl` に読み替える。

### 2.2 yt-dlp と ffmpeg (動画の画質を上げる場合)

Instagram の動画は DASH 形式で配信される。gallery-dl は yt-dlp と ffmpeg が
使えるとき、映像と音声を結合して高画質で保存する。

```powershell
python -m pip install -U yt-dlp
ffmpeg -version
```

ffmpeg が無い場合は `winget install Gyan.FFmpeg` で導入できる。
yt-dlp が無い場合でも、gallery-dl は pre-merged の MP4 にフォールバックして
ダウンロードを続ける (画質は下がる)。

### 2.3 設定ファイル

同梱の [instagram-windows.conf](instagram-windows.conf) を、Windows の既定の
設定ファイルにコピーする。

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\gallery-dl" | Out-Null
Copy-Item .\docs\instagram-windows.conf "$env:APPDATA\gallery-dl\config.json"
```

既に `config.json` がある場合は上書きせず、必要な項目だけをマージする。
設定をリポジトリ内に置いたまま試すときは `-c .\docs\instagram-windows.conf` を
付けて実行してもよい。

設定例の主な項目:

| 項目 | 値 | 意味 |
| --- | --- | --- |
| `base-directory` | `~/Pictures/gallery-dl` | 保存の起点 |
| `archive` | `~/Pictures/gallery-dl/.archive/{category}.sqlite3` | 取得済み ID の記録先 |
| `directory` | `["instagram", "{username}"]` | アカウント単位のフォルダー |
| `include` | `["posts", "reels"]` | プロフィール URL で両方を取得 |
| `videos` | `true` | 動画を取得 (DASH は yt-dlp + ffmpeg) |
| `sleep-request` | `"6.0-12.0"` | リクエスト間隔 (Instagram の既定) |
| `sleep-429` | `"exp::0:1800=60"` | 429 のとき 60 秒から倍々で待機 (最大 1800 秒) |

`~` は Windows では `%USERPROFILE%` に展開される。パスは `/` 区切りでよい。

## 3. ログインセッション (cookies)

`sessionid` などの Cookie が無いと、投稿一覧の取得や動画 URL の取得が
`401 Unauthorized` やログインページへのリダイレクトになる。

### 3.1 cookies.txt を使う (推奨)

1. ブラウザで Instagram にログインする。
2. ブラウザ拡張機能で Cookie を Netscape 形式の `cookies.txt` として書き出す。
   - Chrome: `Get cookies.txt LOCALLY` など
   - Firefox: `Export Cookies` など
3. リポジトリの外に保存する。例: `C:\Users\<user>\.gallery-dl\cookies-instagram.txt`
4. 設定例の `#cookies` を `cookies` に変えるか、実行時に `--cookies` で指定する。

```json
"cookies": "~/.gallery-dl/cookies-instagram.txt"
```

```powershell
python -m gallery_dl --cookies "$env:USERPROFILE\.gallery-dl\cookies-instagram.txt" "URL"
```

注意:

- `cookies.txt` は認証情報そのもの。Git にコミットしない、チャットに貼らない、
  他人と共有しない。
- リポジトリ外に置けば誤コミットの危険が減る。このリポジトリでは
  `*cookies*.txt` を `.gitignore` に追加してあるが、リポジトリ内に置かないのが基本。
- `sessionid` の有効期限が切れたら書き出し直す。

### 3.2 ブラウザから直接読む

```powershell
python -m gallery_dl --cookies-from-browser chrome "URL"
```

- Chrome / Edge が起動中だと Cookie データベースがロックされ、
  `Permission denied` で読めない。ブラウザを終了してから実行する。
- Chromium 系の新しい暗号化方式 (App-Bound Encryption など) により、
  `Failed to decrypt cookie (DPAPI)` になる環境がある。その場合は 3.1 を使う。
- Firefox 系は `--cookies-from-browser firefox` を使える。

2026-11-30 の検証では、Chrome と Edge は起動中のロック、Brave は DPAPI 復号失敗で、
ブラウザ直接の読み取りは成功しなかった。cookies.txt 方式を推奨する。

## 4. 実行

### 4.1 プロフィール全体

```powershell
python -m gallery_dl "https://www.instagram.com/USERNAME/"
```

設定例の `include` により、投稿とリールの両方が対象になる。
保存先は `C:\Users\<user>\Pictures\gallery-dl\instagram\USERNAME\`。

最初は件数を絞って確認する。

```powershell
python -m gallery_dl -o max-posts=3 "https://www.instagram.com/USERNAME/"
```

`max-posts` は extractor ごとの上限なので、posts と reels を両方有効にすると
それぞれ 3 件ずつになる。

### 4.2 投稿・リールを単体で保存

```powershell
python -m gallery_dl "https://www.instagram.com/p/SHORTCODE/"
python -m gallery_dl "https://www.instagram.com/reel/SHORTCODE/"
```

### 4.3 URL をまとめて保存

```powershell
@(
    "https://www.instagram.com/USERNAME/",
    "https://www.instagram.com/p/SHORTCODE/",
    "https://www.instagram.com/reel/SHORTCODE/"
) | Set-Content -Encoding utf8 urls.txt

python -m gallery_dl -i urls.txt
```

成功した URL を入力ファイルから削除したい場合は `-x urls.txt`、
コメントアウトしたい場合は `-I urls.txt` を使う。

### 4.4 ダウンロードせずに確認

```powershell
# 抽出だけ行う
python -m gallery_dl -s -o max-posts=1 "https://www.instagram.com/USERNAME/"

# メタデータを JSON で確認する
python -m gallery_dl -j -o max-posts=1 "https://www.instagram.com/USERNAME/posts/"

# ダウンロードされる URL だけ確認する
python -m gallery_dl -g -o max-posts=1 "https://www.instagram.com/USERNAME/posts/"
```

`-j` の出力で、画像なら `display_url`、動画なら `video_url`、
カルーセルなら `sidecar_media_id` が入っていることを確認できる。

## 5. 保存先と重複防止

### 5.1 保存先

- `directory` の既定は `["instagram", "{username}"]`。`{username}` は投稿者なので、
  アカウント単位でフォルダーが分かれる。
- `filename` の既定は `{sidecar_media_id:?/_/}{media_id}.{extension}`。
  `media_id` はメディアごとに一意なので、再実行しても同じ名前になる。
  カルーセルは `sidecar_media_id` が接頭辞として付く。

### 5.2 archive による重複防止

`archive` に指定した SQLite3 データベースへ、取得済みの `media_id` を記録する。
2 回目以降の実行では、記録済みの ID をスキップする。

- archive はファイル名ではなく ID で判定する。保存先を変えたりファイル名を
  変更したりしても重複しない。
- ファイルが既に存在する場合も、既定 (`extractor.*.skip=true`) でスキップされる。
- archive のファイルは自動で作成される。手動で作る必要はない。

記録件数の確認:

```powershell
python -c "import sqlite3; db = sqlite3.connect(r'C:\Users\<user>\Pictures\gallery-dl\.archive\instagram.sqlite3'); print(db.execute('SELECT COUNT(*) FROM archive').fetchone()[0])"
```

再実行時にスキップされたファイルは `# <パス>` の形式で表示される。
詳細を見るには `-v` を付ける。

## 6. レート制限・認証エラーの扱い

| 症状 | 主な原因 | 対処 |
| --- | --- | --- |
| `429 Too Many Requests` | 短時間の大量リクエスト | `sleep-request` を既定の 6〜12 秒に戻す。`sleep-429` の待機に任せる。時間を置く |
| `HTTP redirect to login page` | セッション無効・期限切れ | cookies を書き出し直す |
| `HTTP redirect to challenge page` | 不審なアクセスと判定された | ブラウザでログインして確認する。自動回避はしない |
| `401 Unauthorized` | 未ログイン、または Cookie の期限切れ | `cookies` を設定する |
| `Requested user could not be found` | ユーザー名の誤り、または未ログインで解決できない | URL を確認し、cookies を設定する |
| 画像の解像度が低いという警告 | Cookie が古い | cookies を更新する |

- 認証エラーや challenge では extractor が停止し、次の入力 URL へ進む。
  終了コードは 0 以外になる (例: HTTP エラーは `4`、認証エラーは `16`)。
  成功時だけ `0` になるので、自動実行では終了コードも確認する。
- 失敗した URL をファイルに残す: `-e errors.txt`
- ログをファイルに残す: `--write-log run.log`
- 連続スキップで止めたい場合: `-A 3` (abort) や `-T 3` (terminate)
- 自動実行では、終了コードと `-e` の内容を確認して通知する。

## 7. 実データでの動作確認手順

自分の投稿、または保存の許可を得た投稿で、次の順に確認する。

1. 設定が反映されているか確認する。

   ```powershell
   python -m gallery_dl -c .\docs\instagram-windows.conf -E "https://www.instagram.com/USERNAME/"
   ```

   `Request interval (custom)` が `"6.0-12.0"`、`Directory format (custom)` が
   `["instagram", "{username}"]` として表示されることを確認する。

2. メタデータだけ取得する。

   ```powershell
   python -m gallery_dl -j -o max-posts=3 "https://www.instagram.com/USERNAME/posts/"
   ```

   画像・動画・カルーセルの各投稿で、`display_url` / `video_url` /
   `sidecar_media_id` が入っていることを確認する。

3. 画像・動画・リールを各 1 件ダウンロードする。

   ```powershell
   python -m gallery_dl "https://www.instagram.com/p/IMAGE_SHORTCODE/"
   python -m gallery_dl "https://www.instagram.com/p/VIDEO_SHORTCODE/"
   python -m gallery_dl "https://www.instagram.com/reel/REEL_SHORTCODE/"
   ```

   保存先に `.jpg` と `.mp4` ができていることを確認する。

4. 動画に映像と音声が入っているか確認する。

   ```powershell
   ffprobe -v error -show_entries stream=codec_type -of csv=p=0 .\video.mp4
   ```

   `video` と `audio` の 2 行が出ればよい。

5. 同じコマンドをもう一度実行し、重複しないことを確認する。

   ```powershell
   python -m gallery_dl "https://www.instagram.com/USERNAME/" -o max-posts=1 -v
   ```

   2 回目はダウンロードが発生せず、スキップのログが出る。
   archive の件数が増えないことも確認する。

## 8. 制限事項

- 保存権限がある投稿だけを対象にする。非公開アカウントは、フォロー関係と
  有効なセッションの両方が必要。
- アクセス制限の回避は行わない。Instagram の利用規約と著作権を尊重する。
- ストーリーズとハイライトは期限切れで消える。archive に記録があっても、
  消えたメディアを再取得することはできない。
- Instagram 側の API 変更で extractor が動かなくなることがある。
  gallery-dl を更新しても直らない場合は、上流の修正を待つ。
- ブラウザからの Cookie 直接読み取りは、ブラウザのバージョンや起動状態に
  依存する。cookies.txt 方式が安定している。
- リールは投稿一覧にも含まれることがある。重複は archive で除外されるが、
  初回は同じメディアを 2 回取得しようとする場合がある。
- GUI はこの Issue の対象外。CLI で運用できた後に別 Issue で検討する。

## 9. 調査・検証の記録 (2026-11-30)

環境: Windows / Python 3.13.14 / gallery-dl 1.32.21

- 既存の `instagram` extractor には `post` / `reel` / `user` / `posts` / `reels` /
  `stories` / `highlights` などの subcategory がある。画像・動画・カルーセルは
  REST API のレスポンスから `image_versions2` / `video_versions` /
  `carousel_media` を読み取って保存する。
- 未ログインで `https://www.instagram.com/p/BqvsDleB3lV/` を取得すると
  `401 Unauthorized`。`https://www.instagram.com/instagram/posts/` は
  `NotFoundError` になった。
- `--cookies-from-browser chrome` と `edge` は、起動中のブラウザが Cookie
  データベースをロックしていて `Permission denied`。
  `brave` は `Failed to decrypt cookie (DPAPI)` になった。
- 同梱の設定ファイルを `-E` で読み込み、`Request interval` が
  `"6.0-12.0"`、`Directory format` が `["instagram", "{username}"]` に
  なることを確認した。`sleep-429` の書式もパースし、60 → 120 → 240 → …
  → 1800 秒になることを確認した。
- 代表的な API レスポンス (画像 / 画像+動画のカルーセル / 動画 / リール URL) を
  使ったオフラインの抽出テストで、`.jpg` / `.mp4` / カルーセルの複数ファイルが
  正しい拡張子と `sidecar_media_id` で出力されることを確認した。
- ローカルの HTTP サーバーと `directlink` extractor で archive の重複防止を
  確認した。1 回目はダウンロード、2 回目は `# <パス>` 表示でスキップされ、
  archive の件数は 1 件のままだった。
- Instagram の実データ取得は、有効なセッションを用意できなかったため未実施。
  手順 7 を、自分の投稿または許可を得た投稿で実行すること。
