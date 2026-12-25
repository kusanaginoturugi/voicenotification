# Mimiyori

Android の通知・時報・予定・ニュースを日本語で読み上げる常駐アプリ。

使い方は [利用マニュアル](docs/MANUAL.md) を参照。

## できること

- 通知の読み上げ: 選んだアプリ（LINE など）の通知が来たら、アプリ名と本文を読む。URL やメールアドレス、長い ID は読み飛ばし、長すぎる通知は途中で打ち切る
- 時報: 毎時 0 分に時刻と、その後 1 時間以内の予定を読む
- 予定: 端末に同期済みのカレンダー（Google カレンダー含む）の予定を N 分前に読む
- ニュース: 決まった時刻（既定は 9、12、15、18 時）にニュースを読む。PC 側で LocalLLM が要約したテキストか、RSS（既定は NHK）の見出しと概要。音楽再生中のみ、の設定あり
- ニュースの前にチャイム。内蔵 6 種か、端末内の任意の音声ファイル。音量はチャイムだけ別に調整できる（既定 50%）
- 短い読み上げ中は音楽の音量を下げ、長い読み上げ（80文字以上）は一時停止する。設定で常に一時停止、または常に音量を下げることもできる
- マナーモード中は自動の読み上げをしない（既定。画面のボタンからは鳴る）
- 本体スピーカーの読み上げ上限を設定できる（既定・最大15%）。実際の再生先がイヤホン・Bluetooth・USBなら通常音量で再生
- 音声合成を VOICEVOX に切り替えられる。URL を複数登録して生きてる方を使い、全滅なら端末の TTS

## イヤホンのボタンで中止する

読み上げ・チャイムの再生中にイヤホンの再生／一時停止・曲送り・曲戻しボタンを操作すると、再生と待機中の音声を中止する。再開機能ではなく停止として扱う。再生終了・中止でボタン受付を解除する。最初の音声の合成待ちでは受け付けない。

WF-C700Nは標準設定で右ボタン1回が再生／一時停止。LE302は左右どちらかの2回タップが再生／一時停止（ユーザー提供の説明書）。左3秒長押しが曲送り、右3秒長押しが曲戻しを送ることをログで確認。読み上げ中はどちらも中止として扱う（対応後の実機再確認待ち）。Androidからの模擬操作による停止は確認済みだが、イヤホン実機での受付と音楽アプリへの操作復帰は未確認。音楽と同時再生する場合、Androidが操作先を選ぶため、必ずMimiyoriに届くとは限らない。

## 必要なもの

- JDK 17 以上（Gradle 9 / AGP 9 の要件）
- Android SDK（環境変数 `ANDROID_HOME`。プロジェクト直下の `local.properties` に `sdk.dir` を書いてもよい）
- 端末側: Android 12 (API 31) 以上、日本語 TTS（Google 音声サービス）

## ビルドと入れ方

```sh
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk   # 17 以上ならどれでも
export ANDROID_HOME=$HOME/Android/Sdk
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 初回セットアップ（端末側）

アプリを開いて「権限」の項目を上から潰す。

- 通知へのアクセス: 設定画面に飛ぶので Mimiyori を ON
- カレンダー読み取り: ダイアログで許可
- 正確なアラーム: 設定画面で許可（時報を 0 分ぴったりに鳴らすため）
- 通知の表示: Android 13 以降のみ。常駐通知を出すため

その後「読み上げサービス」を ON にして、下の一覧から読み上げたいアプリにチェック。
「テスト」ボタンで声が出れば OK。

## 言語

画面とアプリが生成する時報・予定・ニュースの定型文は、Android のシステム言語に従う。日本語が既定で、英語にも対応している。

新しい言語を増やすときは、`app/src/main/res/values-<言語コード>/strings.xml` を追加して、`values/strings.xml` と同じ名前の文字列を翻訳する。コードを変更する必要はない。

## VOICEVOX で読み上げる

端末の Google TTS より自然な声にしたいとき。自宅 PC などで VOICEVOX エンジンを動かして、Tailscale 経由でスマホから叩く。

PC 側:

```sh
docker run -d --name voicevox --restart unless-stopped \
  -p 127.0.0.1:50021:50021 voicevox/voicevox_engine:cpu-latest
sudo tailscale up --operator=$USER
tailscale serve --bg --tcp 50021 tcp://127.0.0.1:50021   # tailnet 内に 50021 を公開
curl -s localhost:50021/speakers | jq '.[] | {name, styles: [.styles[] | {id, name}]}'   # 話者 ID 一覧
```

スマホ側: Tailscale アプリを入れて同じ tailnet にログインし、アプリの「音声合成（VOICEVOX）」に
`http://<PC の MagicDNS 名>:50021` を書く。複数行書けば上から順に試す。「接続テスト」で疎通を見られる。

- 話者は「話者を選ぶ」を押すとエンジンから一覧を取ってきて、名前で選べる（43 人 127 スタイル）。既定は ずんだもん ノーマル
- 速度は 1.0 が等速
- 「Android TTSの話速に合わせる」は既定オフ。オンにするとAndroidの共通話速を合成ごとに取得し、VOICEVOXに反映する。Android側の設定は変更しない。オフに戻すと保存済みの手動速度を使う。声による速度感の違いは「VOICEVOXの話速補正」スライダーで調整する（0.5〜2.0倍、中央・既定1.0）。中央付近は細かく、端ほど大きく変わるカーブで、倍率に対応する目盛を表示する。左へ動かすとVOICEVOXだけ遅く、右なら速くなり、「補正なし」で1.0へ戻せる。エンジン独自の設定は取得できない。設定変更後の合成から有効で、すでに合成済みの再生待ち音声は変わらない。キャッシュは補正後の実効速度で区別する。
- 音量は VOICEVOX の `volumeScale`。素の出力はチャイムより小さいので既定は 1.5。1.8 を超えると歪むので上限で止めている
- 「本体スピーカーの読み上げ上限」は、VOICEVOX・端末 TTS・チャイムの実際の再生先を調べて適用する。端末 TTS はファイルに合成して共通のプレーヤーで再生する。出力先不明時は制限し、外部出力が確認できたら通常音量へ戻す。イヤホン取り外しの通知を受けた発話は、終わるまで制限を維持する。上限は端末最大音量での振幅を基準とし、Androidの音量カーブから必要な減衰だけを計算する。元から小さい音量を二重に下げない。端末全体のメディア音量は変えない。
- 再生先の変更通知は非同期なので、OSが切り替わる瞬間の無音・無漏音を保証する仕組みではない。Android 12〜15では単一の再生先、Android 16以降では複数出力も確認する。イヤホン取り外し直後と音楽再生中の聴感を実機で確認する
- 長文は文単位に分けて、次の文を合成しながら前の文を再生する
- 60 文字までの短い文は合成結果を端末にキャッシュする。時報のように毎回同じ文は 2 回目から合成なしで鳴り、PC が落ちていても鳴る。話者・速度・音量を変えると別のファイルになる。設定画面の「音声キャッシュを消す」で全部消せる
- 全 URL が落ちていれば自動で端末の TTS に戻る。接続タイムアウトは 1.5 秒なので待ちは短い
- エンジンは平文 HTTP なので Tailscale の外に出さないこと

ニュースの LocalLLM 要約では、誤読しやすい固有名詞を `[[表記|カタカナ読み]]` と注釈する。アプリは合成直前にこの記法を読みへ置換するため、VOICEVOX にはカタカナが渡る。例: `[[石破茂|イシバシゲル]]` は「イシバシゲル」と発話する。通知は LocalLLM を通さないため、この注釈を使わない。

### VOICEVOX 障害時の端末 TTS を変える

VOICEVOX の接続先がすべて使えないとき、または「音声合成（VOICEVOX）」の URL を空にしたときは、Android の既定の音声合成エンジンで読む。既定が Google 音声サービスなら Google の声になる。

Android に [AquesTalk TTS](https://play.google.com/store/apps/details?id=com.a_quest.aquestalka) または [AquesTalk TTS Pro](https://play.google.com/store/apps/details?id=com.a_quest.aquestalkb) を入れ、Android の「テキスト読み上げの設定」で優先エンジンに選べば、フォールバック時にもゆっくり系の声を使える。アプリ本体の変更や PC は不要。

- AquesTalk TTS: 従来のゆっくりボイス。声種と Android 側の速度・高さを設定できる
- AquesTalk TTS Pro: AquesTalk10。声質パラメータとユーザー辞書を設定できる

Android の既定 TTS を変えるので、この端末で既定 TTS を使う他アプリの声も変わる。VOICEVOX を優先して使い続ける場合は、VOICEVOX の URL を残しておけばよい。

## ニュースを LocalLLM で要約する

RSS をそのまま読むと長いので、PC 側で llama-server に要約させたテキストを読ませる。

```
voicenews.timer (8:55 11:55 14:55 17:55) → tools/news_summary.sh
  → RSS 取得 → 未使用の記事だけ選ぶ → llama-server で 3〜4 文に要約
  → ~/.local/share/voicenews/news.txt → voicenews-http (127.0.0.1:8090) → tailscale serve → スマホ
```

一度要約に使った記事の guid は `~/.local/state/voicenews/seen.txt` に記録して、次回からは除外する。
新しい記事が 1 件も無ければ「前回から新しいニュースはありません。」を書く。
既読をリセットしたいときは `seen.txt` を消す。

PC 側のセットアップ（curl、jq、xmllint、python3、flock、`/usr/bin/llama-server` が必要）:

`voicenotification` と `llamacpp-settings` を同じ親ディレクトリに置く。別の配置では `LLM_BATCH_LIB` に `llamacpp-settings/bin/llm-batch.sh` の絶対パスを指定する。
未読記事があるときだけ専用サーバーを起動し、要約が終わると停止する。`LLM_URL` を指定すると既存の API に接続する。

同じモデルを使うバッチがあれば待機する（`LLM_BATCH_BUSY=fail` なら終了コード 75）。常駐サーバー（既定 `http://127.0.0.1:8080`、`LLM_ROUTER_URL` で変更可能）で対象モデルがロード中・ロード済み・スリープ中の場合や、状態を確認できない場合は記事を未読のまま残す。

```sh
cp tools/systemd/voicenews.service tools/systemd/voicenews.timer tools/systemd/voicenews-http.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now voicenews.timer voicenews-http.service
tailscale serve --bg --tcp 8090 tcp://127.0.0.1:8090
```

スマホ側: ニュースの URL 欄に 1 行 1 つで書く。上から順に試す。

```
http://<PC の MagicDNS 名>:8090/news.txt
https://www.nhk.or.jp/rss/news/cat0.xml
```

- 要約だけ試すなら `tools/news_summary.sh && cat ~/.local/share/voicenews/news.txt`
- 要約の時刻はアプリ側のニュース時刻に合わせて、`tools/systemd/voicenews.timer` の `OnCalendar` を 5 分前に揃える
- RSS、モデル、件数、プロンプトは環境変数 `RSS_URLS`（空白区切りで複数可）`LLM_URL` `LLM_MODEL` `NEWS_COUNT` `PROMPT` で差し替える。常用するなら `systemctl --user edit voicenews.service` で `Environment=` を足す
- 既定モデルは `gemma-4-E4B-it-qat`（思考モードはオフで呼ぶ）。gallsk では 2026-11-18 から `~/.config/systemd/user/voicenews.service.d/model.conf` の `Environment=LLM_MODEL=nemetron-bolt` で nemetron-bolt にしている（llamacpp-settings で E4B の代わりに試している）。voice-chat など同じ PC のほかの用途とモデルをそろえ、別のモデルどうしが VRAM を取り合って読み込めなくなるのを避けている。以前は `gemma-4-12b-it-qat-imatrix`
- 思考モードが有効なモデルだと出力が空になるので、スクリプトで `enable_thinking:false` を渡している
- LLM は 300 秒でタイムアウト。長さ制限で切れたら最後の「。」までに揃える
- `news.txt` が 2 時間より古ければ要約が止まっているとみなして、アプリは次の URL（RSS）に回す
- PC が落ちていても RSS に落ちるので、ニュース自体は止まらない

### ニュースのネットワーク構成

通常は、自宅または職場 PC の LocalLLM で作った要約を、Tailscale 経由で端末へ渡す。LocalLLM の品質・速度を普段の経路にし、外部 API は使わない。

```text
NHK RSS → PC の voicenews.timer → LocalLLM → news.txt
                                           ↓
Android ← Tailscale ← voicenews-http (PC の 127.0.0.1:8090)
```

PC・Tailscale・LocalLLM のどれかが使えず、`news.txt` も取得できない／古いときは、クラウドの要約 API を第2フォールバックに使う。

```text
Android → 端末トークン付きのクラウド API → NHK RSS
                                      └→ Gemini API（Gemma 4）→ 要約文
```

- Gemini の API キーは Android アプリには入れず、クラウド API の Secret としてだけ保管する
- 個人利用中は Android が端末トークンを送る。Worker は固定の NHK RSS と固定プロンプトだけを処理し、Gemma 4 が返した読み辞書を要約本文へ適用して、要約を 15 分キャッシュする。トークンが漏れても Gemini API キーや任意のプロンプトは使えない
- クラウド API も失敗したときだけ、現行どおり NHK RSS の見出しと概要を読む
- クラウドフォールバックのコードは `fallback-worker/`。アプリの「非常用クラウド要約 API」には Worker URL を1つだけ、「非常用 API の端末トークン」には `DEVICE_TOKEN` を設定する。ニュースの URL 欄はPCの `news.txt` 用で、非常用経路だけを試すときは空でよい
- 公開時は Firebase Authentication と App Check / Play Integrity を追加し、ユーザー単位の上限・停止を実装する（未実装）

## 構成

```
app/src/main/kotlin/biz/showway/voicenotification/
  App.kt                 通知チャンネル作成
  Prefs.kt               設定（SharedPreferences）
  Speaker.kt             TTS とオーディオフォーカス
  NotificationReader.kt  NotificationListenerService。通知 → 読み上げ
  Scheduler.kt           AlarmManager で時報・予定スキャン・ニュースを発火。Boot 復帰も
  CalendarSource.kt      CalendarContract から予定を取る
  NewsSource.kt          ニュース取得。RSS はパース、プレーンテキストはそのまま。複数 URL のフェイルオーバー
  Speech.kt              読み上げ前の整形。URL やメールアドレスの置換と長さの打ち切り
  Chimes.kt              内蔵チャイムの定義と URI 解決
  RemoteTts.kt           VOICEVOX API で合成して WAV を取る。複数 URL のフェイルオーバー
  VoiceService.kt        常駐フォアグラウンドサービス。アクションを実行して Speaker へ
  MainActivity.kt        設定画面（Compose）
```

## play_chime.sh の使い方

MML を書いてその場で鳴らすツール。numpy と mpv が必要。

```sh
tools/play_chime.sh "t79 l16 o6 d8. d8 e16"
tools/play_chime.sh -i bell "t150 l16 o6 c <g8.> e8. c2"
tools/play_chime.sh -t 0.8 "t143 l8 o6 g c4"
```

最後の引数が MML。それより前のオプションは `gen_chime.py` にそのまま渡る。

| オプション | 意味 | 既定 |
| --- | --- | --- |
| `-i musicbox` / `-i bell` | 音色。オルゴールかベル | `musicbox` |
| `-t 秒` | 最後の音の余韻 | `1.6` |

WAV ファイルとして残したいときは `python3 tools/gen_chime.py -m "MML" -o x.wav`。

### MML 早見表

| 書き方 | 意味 |
| --- | --- |
| `t120` | テンポ。4 分音符が 1 分に 120 |
| `l8` | 以降の既定音長。4 なら 4 分、8 なら 8 分、16 なら 16 分 |
| `o6` | オクターブ。`o4` の `a` が 440Hz。C6 は `o6 c` |
| `>` `<` | オクターブを 1 つ上げる / 下げる |
| `v12` | 音量。0〜15、既定 12 |
| `c d e f g a b` | 音名。`c8` のように音長を付けられる。付けなければ `l` の値 |
| `c+` `c#` `d-` | 半音上げ / 下げ |
| `c8.` | 付点。長さ 1.5 倍。`..` で 1.75 倍 |
| `c8&c8` | タイ。打ち直さずに伸ばす |
| `r8` | 休符 |
| `\|` | 小節線。無視される |

例: `t79 l16 o6 d8. d8 e16 f+16. f+8.` は D6 を付点 8 分、D6 を 8 分、E6 を 16 分、F♯6 を付点 16 分、F♯6 を付点 8 分。

### 内蔵チャイムの MML

`tools/gen_chime.py` の `CHIMES` にある。今の値はこれ。

```
chime_two        t143 l8 o6 g c4
chime_arpeggio   t136 l8 o6 c e g > c
chime_pinpon     t133 l4 o6 e c+ <a> e
chime_radio      t150 l16 o6 c <g8.> e8. c2                    (bell)
chime_jnr        t79 l16 o6 d8. d8 e16 f+16. f+8. e16 d8 d8. <b16 a4. b8. a8 b16> d8 d16 f+8 f+16 e8 e16 f+8 e16 d16. d16 f+32 a32 > d4
chime_jnr_short  t79 l16 o6 d8. d8 e16 f+16. f+8. e16 d8 d8. <b16 a4.
```

`chime_radio` と `chime_jnr*` は手持ちの参考音源を FFT で解析して、音程と打鍵タイミングを写したもの。

## チャイムを作り直す

`play_chime.sh` で納得したら、`CHIMES` の該当エントリの `mml` を書き換えて全部を再生成し、OGG にしてビルドし直す。

```sh
python3 tools/gen_chime.py -o /tmp/chime
for f in /tmp/chime/*.wav; do
  ffmpeg -y -i $f -c:a libvorbis -q:a 5 app/src/main/res/raw/$(basename $f .wav).ogg
done
./gradlew assembleDebug
```

## ライセンスと利用上の注意

このリポジトリのコードは自分用。VOICEVOX は同梱していない（HTTP で叩くだけ）ので、
再配布にはあたらない。ただし合成した音声を扱うときは、次の 2 つの規約に従う。

- [VOICEVOX 利用規約](https://voicevox.hiroshiba.jp/term/): 商用・非商用問わず利用できる。
  **作成した音声を公開・配布するときは、VOICEVOX を使ったと分かるクレジット表記が必要**。
  自分の端末で聞くだけなら不要。ソフトウェアの無断再配布とリバースエンジニアリングは禁止
- 各音声ライブラリ（キャラクター）の規約。既定で使っている ずんだもん は
  [東北ずん子・ずんだもんプロジェクトのガイドライン](https://zunko.jp/guideline.html)。
  個人の非商用利用なら申請もクレジットも不要。政治・宗教関連や公序良俗に反する用途は禁止

つまり、この用途（自分の端末で聞くだけ）ならクレジット不要。
読み上げた音声を配信や動画に載せるなら「VOICEVOX:ずんだもん」のような表記を入れる。
話者を変えたときは、そのキャラクターの規約を確認すること。

## 読み上げの整形

`Speech.sanitize` が全ての読み上げに掛かる。

| 元の文字列 | 読み上げ |
| --- | --- |
| `https://meet.google.com/abc-defg-hij?authuser=0` | リンク |
| `taro@example.co.jp` | メールアドレス |
| `8H2K9SLDJF02KDLSJF83KDLS`（20 文字以上の英数字） | 読まない |

### 画像・動画・スタンプ

LINE は画像やスタンプを送ると、本文の代わりに定型文を入れてくる。添付の種類を示すデータ
（`dataMimeType` など）は付いていないので、文字列で判定して言い換える。

| 通知の本文 | 読み上げ |
| --- | --- |
| `yuraが動画を送信しました` | ゆらさんからラインです。動画を送ってきました |
| `スタンプを送信しました` | ゆらさんからラインです。スタンプを送ってきました |
| `243件の新規メッセージ` | 読まない |
| `新しい通知が 1 件あります` | 読まない |

### LINEで読み上げるトークを選ぶ

LINE側で、読みたいトークは通知オン、それ以外は通知オフにする。さらに **LINEのホーム → 設定（歯車）→ 通知 → 自分へのメンション通知** をオフにする。これがオンだと、通知オフのトークでも個人宛てや `@All` のメンション通知が届き、Mimiyoriが読み上げる場合がある。

通知オンのトークは通常どおり通知される。Mimiyoriにはメンションを一律除外する機能は設けず、LINEから届いた通知を読み上げる。手順と注意点は [マニュアル](docs/MANUAL.md#lineの通知とメンション) と [LINE公式ヘルプ](https://help.line.me/line/smartphone?contentId=20011380&lang=ja) を参照。

### 通知の言い回し

既定はこう読む。

```
ゆらさんからラインです。うんちんぐ
ジーメールです。請求書の件 ご確認ください        ← 送信者が分からない通知
クロードです。新しい回答があります            ← 送信者欄もアプリ名だった通知
```

設定画面で言い回しを変えられる。使える置き換えは 4 つ。

| 記法 | 中身 |
| --- | --- |
| `{app}` | アプリ名。LINE は「ライン」のように読みを直したものを使う |
| `{sender}` | 送信者。「さん」を付ける。既に敬称が付いていれば二重にしない |
| `{name}` | 送信者そのまま |
| `{body}` | 本文 |

通知側が送信者としてアプリ名自体を渡した場合は、送信者の部分を省いて「{app}です。{body}」で読む。たとえば Claude が送信者とアプリ名の両方に入っても、同じ名前を二度読まない。

「言い回しを試す」ボタンで、その場で聞いて確かめられる。

通知はさらに「最大文字数」で打ち切る（既定 120 文字）。
句読点の位置で切って「、以下略。」を付ける。0 にすると無制限。

## 既知の注意点

- LINE は「メッセージ通知の内容表示」が ON でないと本文が通知に載らないので読めない
- Doze 中はニュースなどの非正確アラームが遅れることがある。時報は正確なアラームを使う
- 通知アクセスを OFF → ON し直すと NotificationReader が再バインドされる。読まなくなったらまずこれ
