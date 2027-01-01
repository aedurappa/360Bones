# 360 Bones

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20development-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/aedurappa)

Voluntary tips help support ongoing development, testing hardware, and maintenance. Thank you for your support!

**한국어** · [English](#english) · [日本語](#japanese) · [Tiếng Việt](#tieng-viet) · [Español](#espanol)

<a id="korean"></a>
## 한국어

360 Bones는 Xbox 360 에뮬레이터 [Xenia Canary](https://github.com/xenia-canary/xenia-canary)를 바탕으로 만든 안드로이드용 에뮬레이터입니다.
AYN Thor 같은 안드로이드 휴대용 게임기에 맞춰 최적화했습니다.

### 주요 기능

**최적화**
- CPU 변환과 GPU 처리를 모바일 기기에 맞게 최적화해 사용량을 줄였습니다.
- 셰이더 미리 만들기: 게임을 시작하기 전과 게임 중에 셰이더를 미리 만들어 두어, 처음 보는 장면에서 생기는 초반 끊김을 줄입니다.
- 30/60FPS 게임의 프레임을 고른 간격으로 표시합니다.

**본즈 드라이버 내장**
- Adreno GPU용 Mesa Turnip 드라이버를 최적화해서 앱에 넣어 두었습니다. (안드로이드 13 이상)
- 앱은 그대로 두고 드라이버만 최신 버전으로 업데이트할 수 있습니다.
- 다른 Turnip 드라이버(ZIP)를 추가해 쓸 수도 있습니다.

**화면**
- 업스케일링: AMD CAS, AMD FSR 1, Snapdragon GSR, NVIDIA Image Scaling, 란초스. 배율 1.25배~3배
- 화면 필터: CRT 모니터, 스캔라인
- 안티앨리어싱: FXAA, SMAA
- 프레임 생성(LSFG) 2배~4배. 직접 구입한 Lossless Scaling의 Lossless.dll이 필요합니다.
- 30프레임으로 제한된 게임의 60프레임 해제
- 30프레임 제한: 제한(들쭉날쭉한 게임 고정), 스킵(60fps 게임의 부담 줄이기)

**소리**
- 게임별 음량 키우기·줄이기, 음량 자동 맞춤, 소리 크기 고르게, 대사 키우기(5.1), 모노, 좌우 바꾸기, 소리 지연

**게임**
- 게임 업데이트와 DLC 설치
- 2인용 플레이
- 내장·외장 컨트롤러, 화면 가상 패드, 버튼 바꾸기
- 게임별 설정과 권장값
- Xbox 프로필 여러 개, 세이브는 프로필마다 따로 저장
- 상태 저장·불러오기: 게임마다 슬롯 5개, 핫키 모드와 메뉴 모드
- 여러 장짜리 게임은 하나로 보여 주고 디스크 교체도 지원
- 기본 게임 폴더와 보조 게임 폴더(SD 카드, USB 메모리)
- 설치 디스크가 있는 게임은 엑스박스처럼 설치하고 실행
- XBLA 체험판을 정식판으로 실행

**아래 화면 (AYN Thor 같은 두 화면 기기)**
- 게임 중 아래 화면에 FPS·사용률 정보와 설정을 띄웁니다.
- 맵처럼 크게 보고 싶은 부분을 골라 아래 화면에 크게 띄우는 화면 복사
- 상태 저장 슬롯

**쓰기 편한 화면**
- 커버 보기와 목록 보기, 즐겨찾기, 최근 실행, 플레이 시간
- 게임에 들어 있는 그림이나 SteamGridDB 이미지를 썸네일로 사용
- FPS, CPU·GPU 사용률과 클럭, 사용 전력을 보여 주는 오버레이
- 한국어, 영어, 일본어, 베트남어, 스페인어

### 확인한 게임 (Snapdragon8 Gen2 기준)

| 게임 | 프레임 |
|---|---|
| 슈퍼로봇대전 XO | 60FPS |
| 철권 태그 토너먼트 2 | 60FPS |
| 데드 오어 얼라이브 4 | 60FPS |
| 데드 오어 얼라이브 5 얼티밋 | 60FPS |
| 럼블로즈 XX | 60FPS |
| 데빌 메이 크라이 4 | 60FPS |
| 아머드 코어 포 앤서 | 60FPS |
| 포르자 모터스포츠 2 | 60FPS |
| 포르자 모터스포츠 3 | 60FPS |
| 포르자 모터스포츠 4 | 60FPS |
| Z.O.E HD (1·2편) | 60FPS |
| 진북두무쌍 | 60FPS |
| 닌자 가이덴 2 | 60FPS |
| 스타 오션 4 | 60FPS (컷씬 30FPS) |
| 헤일로 3 | 30FPS |
| 프로젝트 고담 레이싱 4 | 30FPS |
| 포르자 호라이즌 | 30FPS |
| 기어즈 오브 워 | 30FPS |
| 니드 포 스피드 더 런 | 30FPS |
| 블루 드래곤 | 30FPS |
| 데드 라이징 | 30FPS |
| 불릿 위치 | 30FPS |
| 니어 게슈탈트 | 30FPS |
| 세인츠 로우 | 30FPS |
| 아수라의 분노 | 30FPS |
| 스타워즈 포스 언리쉬드 | 30FPS |
| 스파이더맨 섀터드 디멘션 | 30FPS |
| 레고 마블 슈퍼히어로즈 | 30FPS |
| 스테이트 오브 디케이 | 30FPS |
| 다크 소울 프리페어 투 다이 | 30FPS |
| GTA4 | 30+FPS |

AYN Thor, 1배 해상도 기준이며 장면에 따라 달라질 수 있습니다. 목록에 없는 게임은 실행되지 않거나 문제가 있을 수 있습니다.

### 필요한 환경

| | 조건 |
|---|---|
| 안드로이드 | 11 이상 (본즈 드라이버는 13 이상) |
| GPU | Adreno 권장 |
| 게임 형식 | .iso, .xex, .zar, GOD, XBLA 모두 지원 |

안드로이드 13보다 낮거나 Adreno가 아닌 기기에서는 기기에 들어 있는 드라이버로 실행되며, 화면이 제대로 나오지 않을 수 있습니다.

### 설치

1. [Releases](https://github.com/aedurappa/360Bones/releases)에서 최신 `360Bones-x.xx.apk`를 받아 설치합니다.
2. 앱을 실행하고 게임이 들어 있는 폴더를 고릅니다.
3. 새 버전이 나오면 첫 화면의 업데이트 버튼으로 바로 설치할 수 있습니다.

게임에서 튕기거나 화면이 이상하면 게임을 고르고 Y 버튼 › 속도와 호환성에서 옵션을 바꿔 보세요.

### 관련 저장소

- 본즈 드라이버: https://github.com/aedurappa/BonesTurnipDriver

### 라이선스

- 에뮬레이터 코어는 Xenia Canary(BSD 라이선스)를 바탕으로 합니다. 사용한 오픈소스와 라이선스는 [LICENSES.txt](LICENSES.txt)에 있습니다.
- FFmpeg와 libmspack(LGPL 2.1)의 소스는 각 릴리스의 LGPL-sources 파일에 있습니다.
- 게임과 Lossless.dll은 들어 있지 않습니다. 직접 소유한 것만 사용해 주세요.
- 이 프로젝트는 Microsoft, Xenia 개발팀, Lossless Scaling 개발자와 관련이 없습니다.

### 만든 사람

aedurappa

---

<a id="english"></a>
## English

360 Bones is an Android emulator based on the Xbox 360 emulator [Xenia Canary](https://github.com/xenia-canary/xenia-canary).
It is optimized for Android gaming handhelds such as the AYN Thor.

### Main features

**Optimization**
- CPU translation and GPU processing are optimized for mobile devices to lower their usage.
- Shader precompilation: shaders are prepared before a game starts and while it runs, to reduce the stutter when a scene is seen for the first time.
- Frames of 30/60 FPS games are shown at even intervals.

**Bones Driver built in**
- An optimized build of the Mesa Turnip driver for Adreno GPUs is included in the app. (Android 13 or later)
- The driver alone can be updated to the latest version, without updating the app.
- Other Turnip drivers (ZIP) can be added too.

**Picture**
- Upscaling: AMD CAS, AMD FSR 1, Snapdragon GSR, NVIDIA Image Scaling, Lanczos. Scale from 1.25x to 3x
- Screen filters: CRT monitor, scanlines
- Anti-aliasing: FXAA, SMAA
- Frame generation (LSFG) from 2x to 4x. Needs Lossless.dll from your own copy of Lossless Scaling.
- 60 FPS unlock for games limited to 30 FPS
- 30 FPS limit: Limit (holds uneven games at 30), Skip (lightens the load of 60 FPS games)

**Sound**
- Volume up or down for each game, automatic volume, even loudness, louder dialogue (5.1), mono, swap left and right, sound latency

**Games**
- Installation of game updates and DLC
- Two players
- Built-in and external controllers, on-screen controls, button mapping
- Settings and recommended values for each game
- Several Xbox profiles, each with its own saves
- Save states: 5 slots per game, with a hotkey mode and a menu mode
- Games on several discs shown as one, with disc changes
- A main games folder and extra games folders (SD card, USB drive)
- Games with an install disc are installed first, as on the Xbox
- XBLA trials run as the full game

**Lower screen (dual-screen devices such as the AYN Thor)**
- FPS and usage information and settings on the lower screen during play
- Screen copies: choose a part of the picture, such as the map, to show it large on the lower screen
- Save state slots

**Easy to use**
- Cover view and list view, favorites, recently played, play time
- Pictures from the games or from SteamGridDB as thumbnails
- An overlay with FPS, CPU and GPU usage and clocks, and power consumption
- Korean, English, Japanese, Vietnamese and Spanish

### Tested games (Snapdragon 8 Gen 2)

| Game | Frame rate |
|---|---|
| Super Robot Taisen XO | 60 FPS |
| Tekken Tag Tournament 2 | 60 FPS |
| Dead or Alive 4 | 60 FPS |
| Dead or Alive 5 Ultimate | 60 FPS |
| Rumble Roses XX | 60 FPS |
| Devil May Cry 4 | 60 FPS |
| Armored Core: For Answer | 60 FPS |
| Forza Motorsport 2 | 60 FPS |
| Forza Motorsport 3 | 60 FPS |
| Forza Motorsport 4 | 60 FPS |
| Zone of the Enders HD Collection (1 and 2) | 60 FPS |
| Fist of the North Star: Ken's Rage 2 | 60 FPS |
| Ninja Gaiden II | 60 FPS |
| Star Ocean: The Last Hope | 60 FPS (cutscenes 30 FPS) |
| Halo 3 | 30 FPS |
| Project Gotham Racing 4 | 30 FPS |
| Forza Horizon | 30 FPS |
| Gears of War | 30 FPS |
| Need for Speed: The Run | 30 FPS |
| Blue Dragon | 30 FPS |
| Dead Rising | 30 FPS |
| Bullet Witch | 30 FPS |
| NieR Gestalt | 30 FPS |
| Saints Row | 30 FPS |
| Asura's Wrath | 30 FPS |
| Star Wars: The Force Unleashed | 30 FPS |
| Spider-Man: Shattered Dimensions | 30 FPS |
| LEGO Marvel Super Heroes | 30 FPS |
| State of Decay | 30 FPS |
| Dark Souls: Prepare to Die Edition | 30 FPS |
| Grand Theft Auto IV | 30+ FPS |

On the AYN Thor at 1x resolution. Frame rates may vary by scene. Games not listed may not run or may have problems.

### Requirements

| | |
|---|---|
| Android | 11 or later (13 or later for Bones Driver) |
| GPU | Adreno recommended |
| Game formats | .iso, .xex, .zar, GOD and XBLA, all supported |

On devices below Android 13 or without an Adreno GPU, the driver of the device is used, and the picture may not be correct.

### Installation

1. Download the latest `360Bones-x.xx.apk` from [Releases](https://github.com/aedurappa/360Bones/releases) and install it.
2. Start the app and choose the folder with your games.
3. New versions can be installed with the Update button on the home screen.

If a game crashes or looks wrong, select it, press Y and try the options in "Speed and compatibility".

### Related repository

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver

### License

- The emulator core is based on Xenia Canary (BSD license). The open source software used and its licenses are in [LICENSES.txt](LICENSES.txt).
- The source of FFmpeg and libmspack (LGPL 2.1) is in the LGPL-sources file of each release.
- Games and Lossless.dll are not included. Please use only what you own.
- This project is not affiliated with Microsoft, the Xenia developers or the developer of Lossless Scaling.

### Author

aedurappa

---

<a id="japanese"></a>
## 日本語

360 Bones は、Xbox 360 エミュレーター [Xenia Canary](https://github.com/xenia-canary/xenia-canary) をベースにした Android 用エミュレーターです。
AYN Thor のような Android 携帯ゲーム機に合わせて最適化しています。

### 主な機能

**最適化**
- CPU の変換と GPU の処理をモバイル端末向けに最適化し、使用量を減らしました。
- シェーダーの事前作成: ゲームを始める前とプレイ中にシェーダーを準備しておき、初めて見る場面で起きるカクつきを減らします。
- 30/60FPS のゲームのフレームを均等な間隔で表示します。

**Bones Driver 内蔵**
- 最適化してビルドした Adreno GPU 用 Mesa Turnip ドライバーをアプリに同梱しています。(Android 13 以上)
- アプリはそのままで、ドライバーだけを最新版にアップデートできます。
- 他の Turnip ドライバー (ZIP) を追加して使うこともできます。

**画面**
- アップスケーリング: AMD CAS、AMD FSR 1、Snapdragon GSR、NVIDIA Image Scaling、Lanczos。倍率 1.25 倍〜3 倍
- 画面フィルター: CRT モニター、スキャンライン
- アンチエイリアス: FXAA、SMAA
- フレーム生成 (LSFG) 2 倍〜4 倍。ご自身で購入した Lossless Scaling の Lossless.dll が必要です。
- 30 フレームに制限されたゲームの 60 フレーム解除
- 30 フレーム制限: 制限 (フレームが不安定なゲームを固定)、スキップ (60fps ゲームの負荷を軽減)

**サウンド**
- ゲームごとの音量の上げ下げ、音量の自動調整、音量を均一に、セリフを大きく (5.1)、モノラル、左右入れ替え、音の遅延

**ゲーム**
- ゲームのアップデートと DLC のインストール
- 2人プレイ
- 内蔵・外付けコントローラー、画面上のパッド、ボタン割り当ての変更
- ゲームごとの設定と推奨値
- 複数の Xbox プロフィール。セーブデータはプロフィールごとに保存
- ステートセーブ・ロード: ゲームごとにスロット 5 つ、ホットキーモードとメニューモード
- 複数ディスクのゲームはひとつにまとめて表示し、ディスク交換にも対応
- 基本のゲームフォルダーと追加のゲームフォルダー (SD カード、USB メモリー)
- インストールディスクのあるゲームは Xbox と同じようにインストールしてから起動
- XBLA の体験版を製品版として起動

**下画面 (AYN Thor などの 2 画面端末)**
- プレイ中、下画面に FPS・使用率の情報と設定を表示します。
- 画面コピー: マップなど大きく見たい部分を選び、下画面に大きく表示します。
- ステートセーブのスロット

**使いやすい画面**
- カバー表示とリスト表示、お気に入り、最近のプレイ、プレイ時間
- ゲーム内の画像や SteamGridDB の画像をサムネイルに使用
- FPS、CPU・GPU の使用率とクロック、消費電力を表示するオーバーレイ
- 韓国語、英語、日本語、ベトナム語、スペイン語

### 確認済みのゲーム (Snapdragon 8 Gen 2)

| ゲーム | フレームレート |
|---|---|
| スーパーロボット大戦XO | 60FPS |
| 鉄拳タッグトーナメント2 | 60FPS |
| デッド オア アライブ 4 | 60FPS |
| デッド オア アライブ 5 アルティメット | 60FPS |
| ランブルローズ XX | 60FPS |
| デビル メイ クライ 4 | 60FPS |
| アーマード・コア フォーアンサー | 60FPS |
| Forza Motorsport 2 | 60FPS |
| Forza Motorsport 3 | 60FPS |
| Forza Motorsport 4 | 60FPS |
| ZONE OF THE ENDERS HD EDITION (1・2) | 60FPS |
| 真・北斗無双 | 60FPS |
| NINJA GAIDEN 2 | 60FPS |
| スターオーシャン4 | 60FPS (ムービー 30FPS) |
| Halo 3 | 30FPS |
| プロジェクト ゴッサム レーシング 4 | 30FPS |
| Forza Horizon | 30FPS |
| Gears of War | 30FPS |
| ニード・フォー・スピード ザ・ラン | 30FPS |
| ブルードラゴン | 30FPS |
| デッドライジング | 30FPS |
| バレットウィッチ | 30FPS |
| ニーア ゲシュタルト | 30FPS |
| セインツロウ | 30FPS |
| アスラズ ラース | 30FPS |
| スター・ウォーズ フォース アンリーシュド | 30FPS |
| スパイダーマン シャッタード・ディメンション | 30FPS |
| LEGO マーベル スーパー・ヒーローズ | 30FPS |
| State of Decay | 30FPS |
| ダークソウル | 30FPS |
| グランド・セフト・オートIV | 30+FPS |

AYN Thor、解像度 1 倍での値で、場面によって変わることがあります。一覧にないゲームは、起動しないか問題が起きる場合があります。

### 必要な環境

| | 条件 |
|---|---|
| Android | 11 以上 (Bones Driver は 13 以上) |
| GPU | Adreno 推奨 |
| ゲームの形式 | .iso、.xex、.zar、GOD、XBLA すべてに対応 |

Android 13 未満、または Adreno 以外の端末では、端末に入っているドライバーで動作し、画面が正しく表示されないことがあります。

### インストール

1. [Releases](https://github.com/aedurappa/360Bones/releases) から最新の `360Bones-x.xx.apk` をダウンロードしてインストールします。
2. アプリを起動し、ゲームが入っているフォルダーを選びます。
3. 新しいバージョンは、ホーム画面の「アップデート」ボタンからそのままインストールできます。

ゲームが落ちたり画面がおかしいときは、ゲームを選んで Y ボタンを押し、「速度と互換性」のオプションを変えてみてください。

### 関連リポジトリ

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver

### ライセンス

- エミュレーターのコアは Xenia Canary (BSD ライセンス) をベースにしています。使用しているオープンソースとライセンスは [LICENSES.txt](LICENSES.txt) にあります。
- FFmpeg と libmspack (LGPL 2.1) のソースは、各リリースの LGPL-sources ファイルにあります。
- ゲームと Lossless.dll は含まれていません。ご自身で所有しているものだけをご利用ください。
- このプロジェクトは Microsoft、Xenia 開発チーム、Lossless Scaling の開発者とは関係ありません。

### 制作者

aedurappa

---

<a id="tieng-viet"></a>
## Tiếng Việt

360 Bones là trình giả lập cho Android, dựa trên trình giả lập Xbox 360 [Xenia Canary](https://github.com/xenia-canary/xenia-canary).
Ứng dụng được tối ưu cho các máy chơi game cầm tay Android như AYN Thor.

### Tính năng chính

**Tối ưu**
- Phần dịch lệnh CPU và xử lý GPU được tối ưu cho thiết bị di động để giảm mức sử dụng.
- Tạo shader trước: shader được chuẩn bị trước khi vào game và trong lúc chơi, để giảm giật khi gặp một cảnh lần đầu.
- Khung hình của game 30/60 FPS được hiển thị với khoảng cách đều.

**Tích hợp sẵn Bones Driver**
- Ứng dụng có sẵn bản Mesa Turnip đã tối ưu cho GPU Adreno. (Android 13 trở lên)
- Có thể cập nhật riêng driver lên bản mới nhất mà không cần cập nhật ứng dụng.
- Cũng có thể thêm các driver Turnip khác (ZIP).

**Hình ảnh**
- Nâng cấp hình ảnh: AMD CAS, AMD FSR 1, Snapdragon GSR, NVIDIA Image Scaling, Lanczos. Tỉ lệ từ 1.25x đến 3x
- Bộ lọc màn hình: màn hình CRT, scanline
- Khử răng cưa: FXAA, SMAA
- Tạo khung hình (LSFG) từ 2x đến 4x. Cần file Lossless.dll từ bản Lossless Scaling do chính bạn mua.
- Mở khóa 60 FPS cho các game bị giới hạn ở 30 FPS
- Giới hạn 30 FPS: Giới hạn (giữ ở 30 cho game có khung hình không đều), Bỏ khung (giảm tải cho game 60 FPS)

**Âm thanh**
- Tăng giảm âm lượng cho từng game, tự động cân âm lượng, cân bằng độ lớn, tăng lời thoại (5.1), mono, đổi trái phải, độ trễ âm thanh

**Game**
- Cài đặt bản cập nhật game và DLC
- Chơi 2 người
- Tay cầm tích hợp và tay cầm ngoài, nút điều khiển trên màn hình, đổi nút
- Cài đặt và giá trị khuyên dùng cho từng game
- Nhiều hồ sơ Xbox, mỗi hồ sơ có file save riêng
- Lưu trạng thái (save state): 5 ô cho mỗi game, chế độ phím tắt và chế độ menu
- Game nhiều đĩa được gộp làm một, có hỗ trợ đổi đĩa
- Thư mục game chính và các thư mục game phụ (thẻ SD, USB)
- Game có đĩa cài đặt được cài trước rồi mới chạy, giống như trên Xbox
- Chạy bản dùng thử XBLA như bản đầy đủ

**Màn hình dưới (thiết bị hai màn hình như AYN Thor)**
- Hiển thị thông tin FPS, mức sử dụng và cài đặt trên màn hình dưới khi chơi
- Sao chép màn hình: chọn một phần hình ảnh, như bản đồ, để hiển thị lớn trên màn hình dưới
- Các ô lưu trạng thái

**Giao diện dễ dùng**
- Xem theo ảnh bìa hoặc danh sách, mục yêu thích, chơi gần đây, thời gian chơi
- Dùng ảnh có trong game hoặc ảnh từ SteamGridDB làm ảnh thu nhỏ
- Lớp phủ hiển thị FPS, mức sử dụng và xung nhịp CPU/GPU, điện năng tiêu thụ
- Tiếng Hàn, Anh, Nhật, Việt và Tây Ban Nha

### Game đã kiểm tra (Snapdragon 8 Gen 2)

| Game | Tốc độ khung hình |
|---|---|
| Super Robot Taisen XO | 60 FPS |
| Tekken Tag Tournament 2 | 60 FPS |
| Dead or Alive 4 | 60 FPS |
| Dead or Alive 5 Ultimate | 60 FPS |
| Rumble Roses XX | 60 FPS |
| Devil May Cry 4 | 60 FPS |
| Armored Core: For Answer | 60 FPS |
| Forza Motorsport 2 | 60 FPS |
| Forza Motorsport 3 | 60 FPS |
| Forza Motorsport 4 | 60 FPS |
| Zone of the Enders HD Collection (1 and 2) | 60 FPS |
| Fist of the North Star: Ken's Rage 2 | 60 FPS |
| Ninja Gaiden II | 60 FPS |
| Star Ocean: The Last Hope | 60 FPS (cảnh phim 30 FPS) |
| Halo 3 | 30 FPS |
| Project Gotham Racing 4 | 30 FPS |
| Forza Horizon | 30 FPS |
| Gears of War | 30 FPS |
| Need for Speed: The Run | 30 FPS |
| Blue Dragon | 30 FPS |
| Dead Rising | 30 FPS |
| Bullet Witch | 30 FPS |
| NieR Gestalt | 30 FPS |
| Saints Row | 30 FPS |
| Asura's Wrath | 30 FPS |
| Star Wars: The Force Unleashed | 30 FPS |
| Spider-Man: Shattered Dimensions | 30 FPS |
| LEGO Marvel Super Heroes | 30 FPS |
| State of Decay | 30 FPS |
| Dark Souls: Prepare to Die Edition | 30 FPS |
| Grand Theft Auto IV | 30+ FPS |

Đo trên AYN Thor ở độ phân giải 1x, có thể thay đổi tùy cảnh. Game không có trong danh sách có thể không chạy hoặc gặp lỗi.

### Yêu cầu

| | Điều kiện |
|---|---|
| Android | 11 trở lên (Bones Driver cần 13 trở lên) |
| GPU | Khuyên dùng Adreno |
| Định dạng game | Hỗ trợ tất cả: .iso, .xex, .zar, GOD, XBLA |

Trên thiết bị dưới Android 13 hoặc không có GPU Adreno, ứng dụng dùng driver có sẵn của máy và hình ảnh có thể không đúng.

### Cài đặt

1. Tải `360Bones-x.xx.apk` mới nhất từ [Releases](https://github.com/aedurappa/360Bones/releases) và cài đặt.
2. Mở ứng dụng và chọn thư mục chứa game.
3. Khi có bản mới, cài trực tiếp bằng nút Cập nhật ở màn hình chính.

Nếu game bị văng hoặc hình ảnh bất thường, hãy chọn game, bấm Y và thử các tùy chọn trong "Tốc độ và tương thích".

### Kho liên quan

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver

### Giấy phép

- Lõi giả lập dựa trên Xenia Canary (giấy phép BSD). Các phần mềm nguồn mở được dùng và giấy phép của chúng nằm trong [LICENSES.txt](LICENSES.txt).
- Mã nguồn của FFmpeg và libmspack (LGPL 2.1) nằm trong file LGPL-sources của mỗi bản phát hành.
- Không kèm game và Lossless.dll. Vui lòng chỉ dùng những gì bạn sở hữu.
- Dự án này không liên quan đến Microsoft, nhóm phát triển Xenia hay nhà phát triển Lossless Scaling.

### Tác giả

aedurappa

---

<a id="espanol"></a>
## Español

360 Bones es un emulador para Android basado en el emulador de Xbox 360 [Xenia Canary](https://github.com/xenia-canary/xenia-canary).
Está optimizado para consolas portátiles Android como la AYN Thor.

### Funciones principales

**Optimización**
- La traducción de CPU y el procesamiento de GPU están optimizados para dispositivos móviles, para reducir su uso.
- Precompilación de shaders: los shaders se preparan antes de iniciar el juego y mientras se juega, para reducir los tirones al ver una escena por primera vez.
- Los fotogramas de los juegos a 30/60 FPS se muestran a intervalos regulares.

**Bones Driver incluido**
- La app incluye una versión optimizada del driver Mesa Turnip para GPU Adreno. (Android 13 o superior)
- Se puede actualizar solo el driver a la última versión, sin actualizar la app.
- También se pueden añadir otros drivers Turnip (ZIP).

**Imagen**
- Escalado: AMD CAS, AMD FSR 1, Snapdragon GSR, NVIDIA Image Scaling, Lanczos. Escala de 1.25x a 3x
- Filtros de pantalla: monitor CRT, líneas de escaneo
- Antialiasing: FXAA, SMAA
- Generación de fotogramas (LSFG) de 2x a 4x. Necesita el Lossless.dll de tu propia copia de Lossless Scaling.
- Desbloqueo a 60 FPS para juegos limitados a 30 FPS
- Límite de 30 FPS: Limitar (fija a 30 los juegos irregulares), Saltar (aligera la carga de los juegos a 60 FPS)

**Sonido**
- Subir o bajar el volumen de cada juego, volumen automático, volumen uniforme, diálogos más altos (5.1), mono, intercambiar izquierda y derecha, latencia del sonido

**Juegos**
- Instalación de actualizaciones y DLC
- Dos jugadores
- Mandos integrados y externos, controles en pantalla, reasignación de botones
- Ajustes y valores recomendados para cada juego
- Varios perfiles de Xbox, cada uno con sus propias partidas guardadas
- Estados guardados: 5 ranuras por juego, con modo de atajos y modo de menú
- Los juegos de varios discos se muestran como uno solo, con cambio de disco
- Carpeta de juegos principal y carpetas adicionales (tarjeta SD, memoria USB)
- Los juegos con disco de instalación se instalan primero, como en Xbox
- Las demos de XBLA se inician como juego completo

**Pantalla inferior (dispositivos de dos pantallas como la AYN Thor)**
- Información de FPS y uso, y ajustes en la pantalla inferior durante el juego
- Copias de pantalla: elige una parte de la imagen, como el mapa, para verla en grande en la pantalla inferior
- Ranuras de estados guardados

**Fácil de usar**
- Vista de portadas y vista de lista, favoritos, jugados recientemente, tiempo de juego
- Imágenes de los propios juegos o de SteamGridDB como miniaturas
- Un overlay con FPS, uso y frecuencia de CPU y GPU, y consumo de energía
- Coreano, inglés, japonés, vietnamita y español

### Juegos probados (Snapdragon 8 Gen 2)

| Juego | Fotogramas |
|---|---|
| Super Robot Taisen XO | 60 FPS |
| Tekken Tag Tournament 2 | 60 FPS |
| Dead or Alive 4 | 60 FPS |
| Dead or Alive 5 Ultimate | 60 FPS |
| Rumble Roses XX | 60 FPS |
| Devil May Cry 4 | 60 FPS |
| Armored Core: For Answer | 60 FPS |
| Forza Motorsport 2 | 60 FPS |
| Forza Motorsport 3 | 60 FPS |
| Forza Motorsport 4 | 60 FPS |
| Zone of the Enders HD Collection (1 y 2) | 60 FPS |
| Fist of the North Star: Ken's Rage 2 | 60 FPS |
| Ninja Gaiden II | 60 FPS |
| Star Ocean: The Last Hope | 60 FPS (cinemáticas 30 FPS) |
| Halo 3 | 30 FPS |
| Project Gotham Racing 4 | 30 FPS |
| Forza Horizon | 30 FPS |
| Gears of War | 30 FPS |
| Need for Speed: The Run | 30 FPS |
| Blue Dragon | 30 FPS |
| Dead Rising | 30 FPS |
| Bullet Witch | 30 FPS |
| NieR Gestalt | 30 FPS |
| Saints Row | 30 FPS |
| Asura's Wrath | 30 FPS |
| Star Wars: The Force Unleashed | 30 FPS |
| Spider-Man: Shattered Dimensions | 30 FPS |
| LEGO Marvel Super Heroes | 30 FPS |
| State of Decay | 30 FPS |
| Dark Souls: Prepare to Die Edition | 30 FPS |
| Grand Theft Auto IV | 30+ FPS |

En la AYN Thor a resolución 1x. La tasa de fotogramas puede variar según la escena. Los juegos que no aparecen pueden no funcionar o tener problemas.

### Requisitos

| | |
|---|---|
| Android | 11 o superior (13 o superior para Bones Driver) |
| GPU | Se recomienda Adreno |
| Formatos de juego | .iso, .xex, .zar, GOD y XBLA, todos compatibles |

En dispositivos con Android inferior a 13 o sin GPU Adreno se usa el driver del dispositivo, y la imagen puede no verse bien.

### Instalación

1. Descarga el último `360Bones-x.xx.apk` desde [Releases](https://github.com/aedurappa/360Bones/releases) e instálalo.
2. Abre la app y elige la carpeta con tus juegos.
3. Las nuevas versiones se pueden instalar con el botón Actualizar de la pantalla principal.

Si un juego se cierra o se ve mal, selecciónalo, pulsa Y y prueba las opciones de "Velocidad y compatibilidad".

### Repositorio relacionado

- Bones Driver: https://github.com/aedurappa/BonesTurnipDriver

### Licencia

- El núcleo del emulador se basa en Xenia Canary (licencia BSD). El software de código abierto usado y sus licencias están en [LICENSES.txt](LICENSES.txt).
- El código fuente de FFmpeg y libmspack (LGPL 2.1) está en el archivo LGPL-sources de cada versión.
- No se incluyen juegos ni Lossless.dll. Usa solo lo que te pertenece.
- Este proyecto no está afiliado a Microsoft, a los desarrolladores de Xenia ni al desarrollador de Lossless Scaling.

### Autor

aedurappa
