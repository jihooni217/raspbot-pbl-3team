# results — 주행 · 시험 기록

로봇을 달리거나 시험할 때마다 남은 기록입니다 (CSV · JSON · TXT). 파일이 많으니 아래부터 보세요.
메인 [README](../README.md)의 숫자는 모두 여기 있는 기록에서 나왔습니다.

## 먼저 볼 기록

| 무엇 | 파일 | 보는 법 |
|---|---|---|
| 발표 날(11/6) 큰길 완주 | `full_course_20261106_*.json` | `reason`이 `FINISH`면 완주한 판입니다. 16:52~17:36 기록 7개가 상태 불빛을 켜고 달린 마지막 판들입니다 |
| 사진 시험: 모서리 81% | [`camera_align/score_corner.txt`](camera_align/score_corner.txt) | 맨 아래 줄이 점수입니다. 28%였던 판과 비교한 과정은 [`log.md`](../log.md) 11/5 줄에 있습니다 |
| 사진 시험: 전체 경로 87% | [`camera_align/score_route.txt`](camera_align/score_route.txt) | 구간마다 맞힌 장면 수, 맨 아래 줄이 합계입니다 |
| YOLO 표지 18 → 26 / 30장 | [`2026-11-04-signs-rescore-check.json`](2026-11-04-signs-rescore-check.json) | 같은 사진 30장을 320 모델과 640 모델로 채점한 결과입니다 |
| 글 명령 가드레일 | [`command/summary.json`](command/summary.json) | 예문 · 거절 · 바꿔 말하기 묶음별로 맞힌 개수입니다 |

## 파일 이름 읽는 법

- `날짜-기능-summary.*`: 한 번 시험한 결과를 요약한 파일입니다. 요약만 보려면 이것만 보면 됩니다.
- `기능_날짜_시각.csv`: 주행 중 화면마다 남긴 원본 기록입니다 (차선 위치, 상태, 바퀴 속도, 안전 정지 이유 등).
- `full_course_*/` 폴더: 13번 발표 시연 코드를 고칠 때마다 만든 기록입니다. 대부분 `notes.txt`에 무엇을 바꿨고 점수가 어떻게 달라졌는지 적혀 있습니다.
- `camera_align/`: 14번 카메라 각도 자동 보정 기록입니다.

## 없는 것

사람 얼굴이 나온 사진과 영상은 올리지 않았습니다. 주행 영상은 메인 README와 [Release](https://github.com/jihooni217/raspbot-pbl-3team/releases)에 있습니다.
