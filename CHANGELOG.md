# Changelog / 변경 기록

## 1.1.0 — 2026-11-26

**AI generation on your PC**
- Make videos and speech with AI on your own graphics card. **Settings › AI generation engines…** downloads and installs the free engine; you download the model files from their official sites and pick the folder (they are not included).
- **File › AI Video Generation…**: video from text, a picture or a first and last picture (Wan 2.1 and 2.2 families), follow a motion, lip sync, control videos, camera moves, and pose skeleton or person mask videos from a video of a person.
- **File › AI Speech Generation…**: Korean and English speech (Zonos v0.1, with emotion, speed and pitch) and 9 languages with CosyVoice3 0.5B, optionally imitating a voice.
- Results go in as an effect, after the source, on an effect audio track or to a file. Queue of up to 10 jobs (saved in the project), remake from the generation info, and time estimates for your PC. Large models run on 8 GB graphics cards with an fp8 copy made on your PC.
- Right-click a subtitle line › **Make speech from line**.
- **AMD Radeon graphics cards (experimental)**: RX 6000 series and later, including Ryzen AI. The engine setup gets AMD's official ROCm build of PyTorch and checks the card before the first job.
- A rough **preview** plays above the progress bar while a video is being made; cancel early if you do not like where it is going. It does not change the result.
- Loading a model shows its progress and the time left for that step; the time left changes every few seconds in easy-to-read steps. **Cancel** shows "Cancelling…" and usually stops within a second.
- Faster decoding of the finished video (about 2× on NVIDIA, 5× on AMD) with no visible difference.
- [Generate] stays off until the prompt is filled in (when the model needs one); queue items show the model, length, frame size and quality.
- With an AI connected (Claude Desktop and others), ask "Install the engine and download a light model that suits my computer": the AI suggests models with their download size and, after you agree, installs the engine, downloads the model from its official site and sets it up.

**Subtitles**
- Edit subtitle lines in the app: change the text in the object list, drag the start and end on the timeline, add a 1-second line or delete one with a right-click. With no subtitles, an `.srt` with the video's name is created.
- Edits are saved to the original SRT, VTT or ASS file in its own format; styling tags and the lines you did not edit stay as they are.
- When another program (an editor or an AI) changes the subtitle file, the app reloads it within a few seconds.
- A lock next to "Subtitles" (on when a file opens) prevents accidental edits. Overlapping lines are shown in separate lanes.

**Windows**
- The detached work viewer opens centred over the main window (it no longer ends up off screen after unplugging a monitor), drags from anywhere on its toolbar, restores its size when dragged while maximized, and its button is now **Dock**.
- **File › New Window** opens another window in the same app, so you can work on several videos at once. Starting the app again brings the open window to the front.
- The AI generation window and engine are shared; prompts and inputs are remembered per window.

**Editing and screen**
- **File › New Blank Video…** (Ctrl+Shift+N): a silent H.264 video of a chosen size, frame rate, length and background colour, put on the source track.
- Drag object bars on the timeline to move them or change their start and end. Selection tool `V` / `Esc`.
- Reorder sources with ◀ ▶ buttons or by dragging up and down. **View › Hatch Cut-off Parts** on/off.
- The timeline opens zoomed in (about 80 pixels for 5 seconds) instead of showing the whole video.
- Generation, engine, clip art and shortcut windows are separate windows you can move to another monitor. Better text contrast.
- Fixed: [Open Folder] after exporting opened the Documents folder when the path had spaces.

**Trial mark**
- The visible mark on free-edition exports is now very faint, plus a hidden mark and file information. **Help › Check for Trial Mark…** tells whether a video was exported with the free edition.

**AI connection (MCP)**
- 23 → 38 tools: windows, AI generation, subtitles, trial mark check, blank video, and tools that measure (effect bounds, scene cuts, sound) instead of sending pictures. Details: [ai-effect-video-mcp](https://github.com/NexCreDesign/ai-effect-video-mcp/blob/main/CHANGELOG.md).

---

## 1.1.0 — 2026-11-26 (한국어)

**내 PC에서 AI 생성**
- 내 그래픽 카드로 AI 영상과 음성을 만듭니다. **설정 › AI 생성 엔진…**에서 무료 엔진을 내려받아 설치하고, 모델 파일은 공식 배포처에서 받아 폴더를 고릅니다(앱에 들어 있지 않음).
- **파일 › AI 영상 생성…**: 글·그림·처음과 끝 그림으로 영상 만들기(Wan 2.1·2.2 계열), 동작 따라 하기, 립싱크, 제어 영상, 카메라 움직임, 사람 영상에서 자세 뼈대·인물 마스크 영상 만들기.
- **파일 › AI 음성 생성…**: 한국어·영어 음성(Zonos v0.1, 감정·빠르기·높낮이), CosyVoice3 0.5B로 9개 언어, 따라할 목소리 지정.
- 결과는 이펙트·원본 뒤·이펙트 오디오·파일로 넣습니다. 대기열 최대 10개(프로젝트에 저장), 생성 정보로 다시 만들기, 이 PC의 예상 시간. 큰 모델도 PC에서 만든 fp8 사본으로 8GB 그래픽 카드에서 돕니다.
- 자막 대사 오른쪽 클릭 › **대사로 음성 만들기**.
- **AMD Radeon 그래픽 카드 (실험적)**: RX 6000 이후, Ryzen AI 포함. 엔진 설치가 AMD 공식 ROCm판 PyTorch를 받고, 첫 생성 전에 카드를 점검합니다.
- 영상을 만드는 동안 진행 막대 위에 대략적인 **미리보기**가 보입니다. 마음에 들지 않으면 일찍 취소하세요. 결과에는 영향이 없습니다.
- 모델을 불러오는 진행과 그 단계의 남은 시간을 보여 주고, 남은 시간은 몇 초마다 읽기 쉬운 단위로 바뀝니다. **취소**하면 "취소하는 중…"이 보이고 보통 1초 안에 멈춥니다.
- 다 만든 영상을 더 빨리 풀어 냅니다(NVIDIA 약 2배, AMD 약 5배). 화면 차이는 없습니다.
- 프롬프트가 필요한 모델은 프롬프트를 넣기 전까지 [생성]이 꺼져 있습니다. 대기열 항목에 모델·길이·화면·품질이 보입니다.
- AI(Claude Desktop 등)를 연결했다면 "엔진을 설치하고 내 컴퓨터에 맞는 가벼운 모델을 받아서 설정해 줘"라고 말해 보세요. AI가 모델을 받을 크기와 함께 권하고, 허락하면 엔진 설치·공식 배포처에서 모델 받기·설정까지 합니다.

**자막**
- 앱에서 자막 대사를 고칩니다: 객체 목록에서 글자 고치기, 타임라인에서 시작·끝 끌기, 오른쪽 클릭으로 1초짜리 대사 추가·지우기. 자막이 없으면 영상과 같은 이름의 `.srt`를 만듭니다.
- 고친 내용은 원래 SRT·VTT·ASS 파일에 원래 형식으로 저장되며, 꾸밈 태그와 고치지 않은 줄은 그대로 남습니다.
- 다른 프로그램(편집기나 AI)이 자막 파일을 바꾸면 몇 초 안에 다시 읽습니다.
- "자막" 옆 자물쇠(파일을 열면 잠김)로 실수로 고치는 것을 막습니다. 시간이 겹치는 대사는 칸을 나눠 보여 줍니다.

**여러 창**
- 작업영상 분리 창은 메인 창 가운데에 열리고(모니터를 빼도 화면 밖으로 나가지 않음), 도구줄 어디서나 끌 수 있으며, 최대화 중에 끌면 원래 크기로 돌아갑니다. 버튼 이름은 **창 결합**입니다.
- **파일 › 새 창**으로 같은 앱 안에 창을 더 열어 여러 영상을 동시에 작업합니다. 다시 실행하면 열려 있는 창이 앞으로 나옵니다.
- AI 생성 창과 엔진은 함께 쓰고, 프롬프트·입력은 창마다 따로 기억합니다.

**편집·화면**
- **파일 › 빈 영상 만들기…**(Ctrl+Shift+N): 크기·프레임레이트·길이·배경색을 정해 소리 없는 H.264 영상을 만들어 원본 트랙에 넣습니다.
- 타임라인의 객체 막대를 끌어 옮기거나 시작·끝 바꾸기. 선택 도구 `V`·`Esc`.
- ◀ ▶ 단추나 위아래 끌기로 원본 순서 바꾸기. **보기 › 자른 구간 빗금 표시** 켜고 끄기.
- 영상을 열면 타임라인이 전체 보기 대신 확대된 상태(5초가 약 80픽셀)로 시작합니다.
- 생성·엔진·클립아트·단축키 창을 다른 모니터로 옮길 수 있는 별도 창으로. 글자 명도 대비 개선.
- 고침: 경로에 공백이 있으면 내보내기 뒤 [폴더 열기]가 문서 폴더를 열던 문제.

**체험판 표식**
- 무료판 내보내기의 보이는 표식을 아주 옅게 바꾸고, 숨김 표식과 파일 정보를 더했습니다. **도움말 › 체험판 표식 검사…**로 무료판으로 내보낸 영상인지 확인합니다.

**AI 연결 (MCP)**
- 도구 23개 → 38개: 창, AI 생성, 자막, 체험판 표식 검사, 빈 영상, 그림 대신 숫자로 알려 주는 도구(이펙트 범위·장면 전환·소리). 자세한 내용: [ai-effect-video-mcp](https://github.com/NexCreDesign/ai-effect-video-mcp/blob/main/CHANGELOG.md).

---

## 1.0.0 — 2026-11-08

First public release: a free edition that runs from a zip, without installing. Exports carry a small watermark.

**Editing**
- Copy rectangle, polygon and ellipse regions of effect videos onto the source video, per frame range, without resizing. Set the work position and the effect position separately.
- Several effect videos at once, sync offsets and track cutting. Effect videos may differ from the source in size or frame rate.
- Blue screen transparency per object.
- Text, mosaic and clip art objects; SRT, VTT and ASS/SSA subtitles.
- Join several source videos, trim each one, reorder them, fade in and out.
- Source audio on/off, several effect audio tracks with cutting.
- Undo and redo, recent projects, temporary backup and recovery.

**Export**
- MP4 with H.264, H.265, AV1 or VP9. Uses the graphics card's encoder when available; keeps 10-bit sources in 10-bit.
- Parts without objects are copied as they are when possible: fast and with no quality loss (smart rendering is not used in the free edition, because every frame carries the watermark).

**Other**
- Korean and English; user guide (F1) works offline.
- Optional AI connection (MCP): edit by chatting with Claude Desktop and other MCP apps. See [ai-effect-video-mcp](https://github.com/NexCreDesign/ai-effect-video-mcp).

---

## 1.0.0 — 2026-11-08 (한국어)

첫 공개 버전입니다. 설치 없이 zip을 풀어 실행하는 무료판이며, 내보낸 영상에 작은 워터마크가 들어갑니다.

**편집**
- 이펙트 영상의 사각형·다각형·타원 영역을 크기 변환 없이 프레임 구간 단위로 원본에 복사. 작업 위치와 이펙트 위치를 따로 지정
- 이펙트 영상 여러 개 동시 사용, 싱크 오프셋, 트랙 자르기. 크기나 프레임레이트가 원본과 달라도 사용 가능
- 객체별 블루스크린 투명 처리
- 글자·모자이크·클립아트 객체, SRT·VTT·ASS/SSA 자막
- 원본 영상 여러 개 이어 붙이기, 각각 앞뒤 자르기, 순서 변경, 페이드 인·아웃
- 원본 오디오 켜고 끄기, 이펙트 오디오 여러 트랙과 구간 자르기
- 실행 취소·다시 실행, 최근 프로젝트, 임시 백업과 복구

**내보내기**
- H.264·H.265·AV1·VP9 MP4. 그래픽 카드 인코더를 쓸 수 있으면 사용, 10비트 원본은 10비트로 유지
- 객체가 없는 구간은 가능하면 원본을 그대로 복사해 빠르고 화질 손실이 없음 (무료판은 모든 프레임에 워터마크가 들어가므로 이 기능을 쓰지 않음)

**기타**
- 한국어·영어, 오프라인 사용 설명서(F1)
- AI 연결(MCP, 선택): Claude Desktop 등 MCP 앱과 대화로 편집. [ai-effect-video-mcp](https://github.com/NexCreDesign/ai-effect-video-mcp/blob/main/README.ko.md) 참고
