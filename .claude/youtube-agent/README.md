# YouTube 에이전트 스킬

출처: https://github.com/Jakeschincariol/youtube-agent-skill (MIT, 라이선스는 이 폴더의 `LICENSE`)

스킬 11개는 `.claude/skills/yt-*`에 있다. 이 저장소에서 Claude Code를 열면 자동으로 불러온다.

| 명령 | 하는 일 |
| --- | --- |
| `/yt-script` | 아이디어 → 영상 대본. 훅 5개를 21개 공식으로 쓰고 점수 매김 |
| `/yt-package` | 제목과 썸네일 문구를 한 쌍으로 점검 |
| `/yt-edit` | 자막(srt/vtt) → 무음·군말·재촬영 구간 편집 목록 |
| `/yt-comment` | 댓글 분류 후 답글 초안, 고정할 댓글 추천 |
| `/yt-plan` | 실제 가용 시간에 맞춘 주간 업로드 계획 |
| `/yt-viral` | 내 분야에서 채널 평균 대비 잘된 영상 순위 |
| `/yt-retention` | 유튜브 스튜디오 시청 지속률 CSV 분석 |
| `/yt-shorts` | 긴 영상 안에서 쇼츠로 뽑을 구간 찾기 |
| `/yt-seo` | 설명란·태그·노려야 할 검색어 |
| `/yt-chapters` | 자막 → 유튜브 규칙에 맞는 챕터 |
| `/yt-audit` | 채널 전체 점검, 가장 중요한 수정 하나 |

## 말투 파일 (voice.md)

모든 스킬이 `~/.claude/youtube/voice.md`를 읽는다. 양식은 이 폴더의 `voice.md`.
클라우드 세션은 홈 폴더가 매번 초기화되므로, 작성한 말투 파일은 이 폴더에 `my-voice.md`로
저장해 두고 세션 시작 시 `~/.claude/youtube/voice.md`로 복사해 쓴다.

## 주의

이 스킬들은 글만 쓴다. 유튜브에 직접 업로드하거나 게시하지 않는다.
