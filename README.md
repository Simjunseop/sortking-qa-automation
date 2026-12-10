
# SORTKING QA Automation

뒤집어! 정렬왕을 대상으로 제작한 게임 QA 자동화 프로젝트

## 프로젝트 목적
- 반복적인 수동 테스트의 업무 효율 개선
- 게임 규칙 및 예외 상황 자동 검증
- 결함 검출과 재현 데이터 자동 저장

## 사용 기술
- Python
- Playwright
- Pytest
- Tkinter
- Openpyxl
- PyInstaller

## 주요 성과
| 검증 항목 | 결과 |
|---|---|
| 전체 통합 회귀 테스트 | 96/96 PASS |
| 전체 테스트 실행 시간 | 190.44초 |
| 스테이지 클리어 검증 | 60/60 |
| 무작위 조작 테스트 | 100회 완료 |
| 주입 결함 검출 | 2/2건 |
| 자동화 실행 시간 최대 단축 | 27.94% |
| 수동 대비 실행 시간 단축 | 68.88% (6 TC 기준) |

## 주요 기능
- 게임 UI 및 내부 로직 자동 검증
- 경계값 분석 및 예외 상황 검증
- 무작위 반복 테스트
- 결함 주입 및 검출
- 결함 스크린샷 및 JSON 저장
- 엑셀 보고서 자동 생성
- GUI 기반 테스트 실행 및 중단
- 무작위 테스트 일시정지 및 재개
- 게임 판정과 자동화 검증 결과 분리

## 실행 방법

    python -m pip install -r requirements.txt
    python -m playwright install chromium
    python sortking_gui.py

## EXE 빌드 (Windows)

    python build_sortking_exe.py

EXE 실행 시 외부 Python 환경과 관련 라이브러리가 필요합니다.

## 검증 범위 및 한계
- 스테이지 클리어 검증은 생성기의 정답 경로를 활용합니다.
- 결함 주입은 테스트 환경에서만 수행합니다.
- 수동 대비 시간 단축률은 6개 TC의 1회 측정 결과입니다.
- AI 코드 작성 지원을 활용했으며 직접 실행 및 검증과
  사용성 개선 제안 및 성능 측정을 수행했습니다.

## 테스트 대상 게임
https://simjunseop.github.io/sortking/
