# 배포 검토와 한계

2026-11-07 (Asia/Seoul). 기존 26개 SKILL.md와 3개 Python 도우미를 전부 읽고, 후속 요청으로 추가한 4개 스킬 및 4개 도우미를 검토했다. 기존 검토 목록 33건은 재조사 없이 보존했다.

주요 정리:

- 26개 원본 초안은 실제 입력·구체적 절차·품질 기준·산출물과 관찰 URL을 갖춘 지침이다. 로컬 스크립트 참조를 검사하고 실행 엔진을 포함한다는 인상을 제거했다.
- 키잉과 비크로마 정밀 매팅, 시간축 마감과 정밀 원본 정렬/색 매칭의 호출 범위를 나눴다. 개별 스킬은 다른 스킬 설치를 필수로 요구하지 않는다.
- 검증 스크립트의 개인 PC 절대 경로 의존성을 제거했다. 패키지 내부의 상대 파일과 일반 Python 의존성으로 검증한다.
- 설치 링크를 실제 OpenAI 스킬 문서로 교체했다. ZIP은 프로젝트 `.agents/skills/` 설치 구조와 열람용 `skills/`를 함께 제공한다. 두 폴더를 모두 스킬 검색 경로에 설치하지 않는다.
- SIFT/RANSAC 정렬은 평면/전역 변환 보조다. 생성 드리프트·깊은 시차·연기 변경이나 시간 매칭 전체를 해결하지 않는다. 지원점의 범위와 오차를 보고하고 실패 시 출력을 성공으로 제시하지 않는다.
- 색 도우미는 SDR sRGB 프레임의 마스크 통계로 고정 gain/offset을 추정한다. 원본 Log/HDR 변환, 피부별 보정, 그레인·블러 매칭은 별도 작업이다.
- MatAnyone 2의 공식 README 및 `inference_matanyone2.py`를 확인했다. 확인 시 추론 파일 Git blob은 `e9fbcff6897fc548103795fbb2e7ed6b09771d52`였다. README와 코드에 옵션 표기 차이가 있으므로 실제 `--help`를 우선한다. `fgr`는 녹색 배경 프리뷰이며 탈오염된 전경 RGB가 아니다. GPU 추론·모델 설치는 실행하지 않았다.
- 사용자가 언급한 불명확한 외부 도구명은 특정 제품으로 추정하거나 허위 구현하지 않았다. 정밀 로토 절차는 확인한 MatAnyone 공식 Python 구현과 일반 alpha 검수 기준으로 작성했다.

제공된 skill-creator의 공식 quick_validate.py로도 30개 스킬 구조를 검사해 모두 통과했다. 배포 검증기는 그 로컬 파일에 의존하지 않는 자체 구조 검사를 포함한다.

검증 근거는 [validation.json](validation.json)에 기록된다. 구조 검증·합성 데이터의 수치 검사·CLI 출력·ZIP 무결성과 실제 촬영 영상의 품질은 별개다. COLMAP 솔브, Blender/AE/FFmpeg 렌더, GPU 매팅·생성, 실제 전체 영상의 시간 일관성·경계 품질은 미검증이다. 원본 소스와 설치 환경이 주어지면 어려운 짧은 구간부터 별도로 검증해야 한다.

## 2026-12-04 갱신

- 사용자의 실제 제작 기록(그린스크린 22컷 배경 교체)에서 정리한 스킬 3개(31–33)를 더했다: `vfx-papercraft-set-3d`, `vfx-performer-shadow`, `vfx-greenscreen-cg-integrate`. 인스타그램 게시물 관찰과 무관하며 `review-manifest.json`의 `additions`에 `user-project`로 표시했다. 기존 30개 SKILL.md와 33건 게시물 검토 기록은 바꾸지 않았다.
- 새 스킬의 수치는 그 제작에서 잰 값이다. 원본 스크립트는 공개 저장소 [flareu-bg3d](https://github.com/actorgunmin-cmd/flareu-bg3d)·[flareu-lut-logc](https://github.com/actorgunmin-cmd/flareu-lut-logc)에 있고 이 패키지에는 포함하지 않았다. 그 Blender·After Effects 파이프라인은 이번 패키지 작업에서 다시 실행하지 않았다.
- `tools/`가 Windows에서도 macOS와 같은 바이트를 쓰도록 고쳤다(UTF-8·LF 텍스트, 대소문자를 구분하는 정렬, ZIP 항목의 Unix 표시). 기존 30개 개별 ZIP은 다시 만들어도 SHA-256이 같다.
- 검증기를 Python 3.12 / Windows에서 다시 실행했다: 구조 33개, 도우미 테스트 11개, ZIP 34개 통과.
