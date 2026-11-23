# 多言語 Sliden ワールド 改修の引き継ぎ v0.1 (2026-11-22)

RapterLake の Claude Code に渡す書類。STRIXHALO128 の Claude Code が書いた。
ワールド (Unity プロジェクト) の改修を RapterLake 側で行う。発表する側 (SlideWorkflow / VRCRealtime / SourceVault) は STRIXHALO128 側で担当する。

## 0. 目的と分担

- **目的**: 今の Gallery ワールドを複製し、Sliden を「多言語 Sliden」として使えるように改修した別ワールドを作る。同じスクリーンを見ていても、日本語を選んだ人には日本語のスライドが、English を選んだ人には英語のスライドが見える。既定は主言語 = 日本語、もう一方 = 英語。
- **RapterLake 側 (この書類の受け手) の担当**: Unity プロジェクトの複製・改修・ローカルでの確かめ。アップロードは所有者が VRChat SDK から行う (アカウントのログインが要るため)。
- **STRIXHALO128 側の担当 (触らないでほしいもの)**: `MyPackages` の `SlideWorkflow.wl`、`SourceVault_*.wl`、`VRCRealtime*.wl`、`VRCRealtime_info/resources/python/*.py`。この書類にある「取り決め」(§2) に沿って、こちら側で作る / 直す。Dropbox で同じファイルを共有しているので、同時に書くと競合コピーになる。
  - Dropbox の場所: STRIXHALO128 は `C:\Users\imai_\Dropbox\`、RapterLake は `F:\Dropbox\` (同じ中身)。

## 1. 調べてわかっていること

STRIXHALO128 にある Gallery の写し (`C:\Users\imai_\Unity\vcc\Gallery`、2026-06-16 の写し) で調べた。**RapterLake の `C:\Users\RapterLake\Unity\vcc\Gallery` の方が新しい可能性がある**ので、最初に違いを確かめてほしい。

- Unity 2022.3.22f1、`com.vrchat.worlds` 3.8.0、UdonSharp。ほかに iwaSync3、YamaStream、QvPen など。
- 本番のシーンは `Assets/Gallery Home World/Day.unity` (約 10.9 MB)。Sliden の prefab (`Assets/ChikuwaProducts/Sliden/Sliden.prefab`、guid `fabc6e14ff42c57409b85caef5a92869`) が置かれている。
- 発表のボット (VRCRealtime) は、ワールド名の OCR で入室する (`VRCRealtime_worldjoin.py` の `WorldJoinSpec.world = "NCG Gallery"`)。ワールド ID はどこにも持っていない。新しいワールドの名前は、ボットが今のワールドと見分けられる名前にしてほしい (§4 で教えてほしい)。

### Sliden の仕組み (`Assets/ChikuwaProducts/Sliden/Scripts/`、UdonSharp のソースが同梱)

- `Sliden.cs`: `VRCAVProVideoPlayer` で mp4 を開き、**長さ (秒) の切り捨て = ページ数**、1 ページ = 1 秒。`_nextPage` / `_nextUrl` / `_nextScreenHidden` を `[UdonSynced]` (Manual) で同期。
  - 外から呼べる: `NextPage()` / `PrevPage()` / `Load(VRCUrl)` / `ResetUrl()` / `SetScreenHidden(bool)`。`CanNavigatePage` が偽のときは何もしない。
  - `SlidenListener` (UdonSharp の基底クラス) を `AddListener` で登録すると、`OnSlidenLoad` / `OnSlidenReady(url, maxPage, page)` / `OnSlidenNavigatePage(page)` などが届く。
- `Screen.cs`: スクリーンの `renderer.material` (インスタンス) を `Sliden.AddScreen` に登録する。待機・エラーの画像は `material.SetTexture("_MainTex", ...)` で差し替えられる。動画は AVPro のスクリーンの仕組みが `_MainTex` に入れる。
- `SlidenScreenShader.shader`: `_MainTex` を `TRANSFORM_TEX` (= `_MainTex_ST`) で引いて、ガンマを直すだけ。
- 配布条件: BOOTH「Sliden」(ちくわ物産、最新 v2.5.0、2026-01-25)。**改変したものを自分のワールドに置いてよいか、同梱のライセンスと BOOTH のページを先に確かめること**。できれば Sliden のスクリプトは書き換えず、`SlidenListener` と自前のスクリプト・シェーダーで外側に足す (下の設計はその前提)。

## 2. 取り決め (発表する側との約束)

### 2.1 段重ねの mp4 (STRIXHALO128 側で実装済み)

- SlideWorkflow v1.72 の `SlideDeckExportVideo[deck, mp4, "Tracks" -> {"ja", "en"}]` が作る。指示セルに `MultiLangURL: https://.../xx_multilang.mp4` (と `Host:`) があると、「登録」が `<deck>_multilang.mp4` を作って置く。
- 形: **幅 1920 × 高さ 1080·K** (K = 段の数、既定 2)。上から段 0 (主言語)、段 1 (もう一方の言語)。各段は普通の Sliden の 1 枚と同じ 16:9。
- 時間: 普通の Sliden の mp4 と同じ (1 秒 1 ページ、30 fps)。だから **Sliden のページ送りの処理は何も変えずに動く**。
- 段の言語: 登録簿の `multiLangTracks` (例 `["ja", "en"]`)。ワールド側は段の言語を知らなくてよい (ボタンの表示名だけ持つ)。
- 試験用の見本 (2 枚・約 3 秒、1920×2160): `F:\Dropbox\Mathematica-oneDrive\MyPackages\test codes\slidewf_multilang_test\langdeck_multilang.mp4`。Sliden は URL しか受けないので、ClientSim で試すときは手元の HTTP サーバー (例 `python -m http.server`) から `http://localhost:8000/...` で渡す。

### 2.2 人ごとの言語の切り替え (この書類の受け手が作る)

- **言語を選ぶボタン** (入口と席の近く。押した人の手元でだけ効く。同期しない): 「日本語」「English」(表示名はインスペクタで変えられる。段 0 / 段 1 に対応)。
  - 既定の段: VRChat の UI の言語が取れるならそれで (SDK に `VRCPlayerApi.GetCurrentLanguage()` があるか確かめる。無ければ段 0)。
- **シェーダー**: `SlidenScreenShader` の写し (例 `MultiLangSlidenScreen.shader`) に `_Track` (選んだ段) を足し、段の数 K は**テクスチャの縦横比から自動で決める**:
  `K = max(1, round(_MainTex_TexelSize.w / _MainTex_TexelSize.z * 16 / 9))`、`t = min(_Track, K - 1)`、
  上の段が段 0 なので (Unity の UV は左下が原点) `uv.y = (uv.y + (K - 1 - t)) / K`。
  - こうすると、普通の 16:9 の mp4 (K = 1) や、Sliden の待機・エラーの画像は今までどおり全面に出る。
  - **AVPro は環境によって上下を反転したテクスチャを渡す** (`_MainTex_ST` で反転を表すことがある)。PC と Quest の両方で、段 0 が「日本語」側に出るか必ず確かめる。反転していたら t の向きを入れ替える。
- **Udon** (例 `LanguageSelector`): 登録したスクリーンの `Renderer` ごとに `renderer.material.SetFloat("_Track", t)` を手元で呼ぶ。Sliden の `Screen.cs` が取っている `renderer.material` と同じインスタンスになることを確かめる。
- 席から見る手元用の小さいスクリーン (同じ動画、同じシェーダー) を足してもよい。

### 2.3 ボットのページ送りをキーで (この書類の受け手が作る)

今のボットは、操作パネルを画像認識で探して近づき、`>` ボタンをクリックしてページを送っている (`VRCRealtime_sliden.py`)。ここが一番壊れやすい。自前のワールドなので、**キー入力で送れるようにする**。

- Udon (例 `SlidenKeyControl`): `Update()` で、手元のプレイヤーが「操作してよい人」(インスペクタの表示名の一覧。ボットのアカウントと所有者) で、デスクトップ (`!IsUserInVR()`) のときだけ `Input.GetKeyDown` を見て `sliden.NextPage()` / `PrevPage()` を呼ぶ。
- キーの割り当ての案: テンキー 6 = 次、テンキー 4 = 前。**VRChat のデスクトップの既定の操作と衝突しないか確かめて**、最終の割り当てを §4 で教えてほしい。
- URL の入力は残る (Udon は文字列から `VRCUrl` を作れない。`VRCUrlInputField` で人が入れるか、インスペクタに書いた `VRCUrl` だけ)。
  - 余力があれば「URL の枠」: インスペクタに `https://transreal.sakura.ne.jp/cn/ml/slot01.mp4` ～ `slot20.mp4` を並べ、キー (例 テンキー 7 / 9 で枠を選び Enter で読む) で `Load` する。そうすればボットは URL を打たなくてよい。採るなら §4 で枠の URL を教えてほしい (登録の置き先をそれに合わせる)。

### 2.4 人ごとの音声 (第 2 段階、任意)

- VRChat の Udon には、聞く人の手元で他の人の声の聞こえ方を変える API がある (`SetVoiceGain`、`SetVoiceDistanceNear/Far`、`SetVoiceLowpass`。`SetVoiceDistanceFar(0)` で実質ミュート)。文書は「how a Player hears other players」とあるだけなので、**2 つのクライアントで、片方だけに効くことを実機で確かめる**こと。
- 例 `NarratorAudio`: インスペクタに「段 0 の言語で話す人」「段 1 の言語で話す人」(表示名) を持ち、手元の段が t の人には、段 t の話し手を部屋中に届く距離 (例 Far 60 m) に、もう一方の話し手を Far 0 にする。言語を選び直したときと `OnPlayerJoined` で掛け直す。
- 2 つ目の言語の話し手 (2 体目のボット) は、まだ発表する側に無い。いまはスライドの言語の切り替えと、ボットのチャット欄の字幕 (実装済み) で始める。

### 2.5 字幕の板 (第 2 段階、任意)

- いまの字幕はボットのチャット欄 (144 字ずつ)。ワールド内の板に出すなら String Loading (5 秒に 1 回、`*.github.io` などの許可された場所か、見る人が「Allow Untrusted URLs」を入れたとき) が要る。ここは後で決める。

## 3. 確かめ方

1. 元のワールドを壊さない: VCC で複製した別プロジェクトで作業し、別のワールドとしてアップロードする。
2. ClientSim / Build & Test でクライアント 2 つ:
   - 片方が「English」を選んでも、もう片方は「日本語」のまま (手元だけで効く)。
   - ページ送りは両方で同じページになる (Sliden の同期のまま)。
   - 普通の 16:9 の mp4 (例 `https://transreal.sakura.ne.jp/cn/38.mp4`) は今までどおり全面に出る。
   - キーで送れるのは「操作してよい人」だけ。
   - (やったなら) 音声: 片方の手元でだけ話し手が消える。
3. Quest: Android でビルドし、1920×2160 の H.264 が再生できるか。重ければ教えてほしい (段の解像度を下げた mp4 を作る)。

## 4. 報告してほしいこと (STRIXHALO128 へ)

書く先: `F:\Dropbox\Mathematica-oneDrive\MyPackages\SlideWorkflow_info\design\multilang_sliden_world_report.md` (新しいファイル。この書類は書き換えない)。

- ワールド名とワールド ID (`wrld_...`)、公開範囲、グループのインスタンスの作り方 (今の Gallery と同じか)。
- 最終のキーの割り当て (次・前、URL の枠を採ったならその操作と枠の URL)。
- シェーダーの段の向き (PC / Quest で上下が反転したか、どう直したか)。
- 言語のボタン・手元用スクリーンの位置 (ボットが近づく必要があるか。キーで済むなら不要)。
- 音声の第 2 段階をやったなら、話し手の一覧の持ち方と実機の結果。
- Quest の再生の結果。
- mp4 の形 (§2.1) を変えてほしい点があればその理由。

## 5. 注意

- MyPackages の上記ファイルは触らない (§0)。必要な変更は §4 の報告に書く。
- ワールドのアップロード、VRChat のアカウント操作は所有者が行う。
- 秘密 (パスワード・トークン) をファイルに書かない。

## 参考

- VRChat Creators: Player Audio <https://creators.vrchat.com/worlds/udon/players/player-audio/>、String Loading <https://creators.vrchat.com/worlds/udon/string-loading/>、Image Loading <https://creators.vrchat.com/worlds/udon/image-loading/>
- Sliden (BOOTH) <https://booth.pm/ja/items/4460759>
- 発表する側の実装 (STRIXHALO128): SlideWorkflow v1.72 の `SlideDeckExportVideo` の `"Tracks"`、`iSWMultiLangUploadStep`、登録簿の `multiLangUrl` / `multiLangTracks`。
