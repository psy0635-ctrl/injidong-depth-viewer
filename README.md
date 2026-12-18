# RGB-D ZIP 검토 · Depth 점군 · ROI

RGB-D 세션 ZIP을 열어 파일 크기·SHA-256·구조를 검토하고, 유효 Depth를 카메라 좌표계의 3D 점군으로 표시해 관심 영역(ROI)을 저장·재열기하는 Python PC 검토 도구입니다. 지원하는 HTTP 응답 형식에서는 세션 목록과 다운로드 파일을 대조해 검증한 ZIP을 열 수 있습니다.

- **개인 구현(박수용)** · 세션 목록·다운로드 검증, ZIP 로드, Depth 점군과 ROI 저장·재열기. [개인 뷰어 PR #4](https://github.com/psy0635-ctrl/injidong-depth-viewer/pull/4)
- **팀 프로젝트 경험** · 학교 서버 배포와 파일 전달·인계를 담당했습니다. 집 PC에서 별도 HTTP 클라이언트로 받은 합성 ZIP을 검증 후 뷰어로 열었습니다. [공개 포트폴리오 소개와 합성 시연 이미지](https://github.com/psy0635-ctrl/injidong-rgbd-portfolio)
- **검증 범위** · 실서버와 Android 실기기의 공동 연결, 모바일 RGB·Depth 정렬, 실제 바닥·부피·중량 및 모델 정확도는 미검증입니다.

## Windows PowerShell 빠른 시작 · 합성 ZIP

Python 3.11 또는 3.12와 Tcl/Tk가 필요합니다. NumPy·Matplotlib·Pillow 버전은 [앱 의존성](apps/local_review/requirements.txt)을 따릅니다. 카메라나 실제 촬영 ZIP, 서버 설치 없이 실행할 수 있습니다.

아래 명령은 새 작업용 저장소의 루트에서 실행합니다. 합성 ZIP과 ROI 출력까지 기존 작업에서 분리하려면 임시 디렉터리 안에 새 checkout을 준비합니다. 이미 정상적인 가상환경이 있으면 그 환경의 Python 실행 파일을 사용합니다.

**새 가상환경이 필요한 경우에만** 아래 설치 명령을 실행합니다.

```powershell
py -3.11 -m venv .venv
& '.\.venv\Scripts\python.exe' -m pip install -r 'apps/local_review/requirements.txt'
```

기존 정상 환경을 쓰는 경우에는 아래의 `$viewerPython`에 해당 Python 실행 파일 경로를 지정합니다.

```powershell
$viewerPython = '.\.venv\Scripts\python.exe'
& $viewerPython -m pip check

$reviewRun = Join-Path ([System.IO.Path]::GetTempPath()) ('injidong-review-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $reviewRun -ErrorAction Stop | Out-Null
$reviewZip = Join-Path $reviewRun 'synthetic-mobile.zip'

& $viewerPython -B -X utf8 'apps/local_review/make_synthetic_demo.py' --output $reviewZip
& $viewerPython -B -X utf8 'apps/local_review/run_review_viewer.py' --mobile-zip $reviewZip
```

생성기는 32×24 합성 Depth 두 프레임을 담은 새 ZIP과 세션 ID·크기·SHA-256을 출력합니다. 뷰어에서는 다음 순서로 확인합니다.

1. 파일 검사 완료 후 프레임 목록에서 `synthetic_0001`을 선택합니다.
2. **Depth 지지면 후보 지정**을 누르고 Depth 화면에서 평면 후보 사각형을 드래그합니다. 후보 기준으로 정사영된 점군에서 ROI를 드래그해 선택합니다.
3. **저장 ROI + 전체점**으로 저장합니다. 생성된 `apps/mobile_roi_outputs/run_*/exports/roi_*` 폴더 전체를 보관합니다.
4. 같은 합성 ZIP을 다시 열어 같은 프레임을 선택한 뒤 **현재 프레임 ROI 재열기**로 실제 `roi_*` 폴더를 지정합니다. 원본 ZIP·내부 파일 해시, 저장 basis, 전체 선택 픽셀 ID를 검증하며 표시점 수를 줄여도 전체 선택을 보존합니다.

합성 ZIP은 위의 임시 폴더에 생성되고 ROI는 앱의 고유 출력 폴더에 저장됩니다. 모바일 모드 출력 위치는 앱 기준 상대 경로이므로 별도 임시 checkout에서 실행하면 결과도 해당 새 폴더에 남습니다. [상세 사용법과 색상·ROI 조작](apps/local_review/README.md)

## 처리 흐름과 기능

| 단계 | 검토 내용 |
| --- | --- |
| ZIP 입력 | 로컬 파일 열기, 경로·ZIP 구조·배열·세션 검사. 외부 기대값이 제공된 경로에서는 세션 ID·크기·SHA-256 대조 |
| HTTP GET | 지원 프로필의 목록·페이지·헤더·바이트 검증을 거친 다운로드, 오류·취소 및 임시 파일 수명 처리 |
| Depth 점군 | 유효 Depth와 내참수로 카메라 좌표계 점을 생성하고 NumPy·Matplotlib·Tk로 표시 |
| ROI | 후보 평면 정사영에서 사각형 선택·이동·수정, 전체 선택 픽셀 ID와 기준 좌표 저장 및 재열기 |

| 경로 | 확인 범위 |
| --- | --- |
| 뷰어의 HTTP 직접 다운로드 | [PC HTTP 프로필](docs/PC_HTTP_PROFILE_ko.md) 요구사항 및 시험용 루프백 fixture에서 목록·헤더·ZIP 검증 |
| 집 PC의 보존 서버 합성 시연 | 별도 HTTP 클라이언트로 ZIP을 내려받아 원본과 크기·SHA-256을 확인하고 저장된 파일을 뷰어에서 열어 ROI 저장·재열기 |

모바일 화면의 기본 색은 Depth Z 가짜 색이며 ROI 화면은 단색 점군과 선택 영역을 표시합니다. 후보 평면 및 사각형 ROI는 검토용 범위입니다. 실제 RGB 정렬, 물리 바닥, 실제 부피·중량에 대한 평가 근거는 별도로 확보해야 합니다.

## 검증과 재현 범위

저장소 루트에서 위와 같은 Python 환경으로 실행합니다.

```powershell
& $viewerPython -B -X utf8 'scripts/run_checks.py'
```

| 구분 | 확인 범위 |
| --- | --- |
| 합성 재현 | 위 생성기·모바일 ZIP 열기·ROI 저장 및 재열기. 자동 검증은 외부 입력 없이 core·intake·저장 Depth·합성 부피·local review·두 시점 합성 suite를 실행합니다. |
| 기존 CI | [Ubuntu · Python 3.11 CI 성공 기록](https://github.com/psy0635-ctrl/injidong-depth-viewer/actions/runs/40068710567) — 기준 커밋 `1aa3e382`의 portable 검증. |
| 기존 Windows GUI | [2026-10-24 검증 기록](docs/STATUS_20261024_ko.md) — GUI 자동 조작·저장/재열기 등 당시 확인 범위. |
| 선택 외부 입력 시험 | 승인된 정확한 입력 및 명시적 GUI opt-in이 필요합니다. 제공되지 않으면 해당 시험은 skip됩니다. [시험 조건](apps/local_review/README.md#검증) |
| 실서버·실기기 | 실제 서버 응답/OpenAPI·Android 공동 연결 및 모델 정확도는 별도 검증 대상입니다. |

## 별도 저장 프레임 뷰어와 데이터 규격

- [ADE-95 저장 Depth·Point Cloud 독립 뷰어](README-viewer.md) · `src/viewer.py`는 저장 세션 전용 진입점으로 모바일 ZIP 앱과 구분합니다.
- [FramePacket v1.0.0 규격 원문](%EC%9D%B8%EC%A7%80%EB%8F%99_%EC%B5%9C%EC%8B%A0%EA%B8%B0%EC%A4%80_%EA%B7%9C%EA%B2%A9v1.0.0_20261008.md#규격-문서-원문) · 2026-10-07 확정 규격의 보존본입니다. [스키마](schemas/frame.schema.json)와 함께 참고합니다.
- [2026-10-24 당시 루트 규격 README](https://github.com/psy0635-ctrl/injidong-depth-viewer/blob/1aa3e382265fff4d7071a909ee5b277a488da8b6/README.md) · 당시 담당·착수 기준, 공식 저장소 미확정 및 `develop` 운영 규칙, 규격 적용·검증 조건을 기록한 역사적 문서입니다.
- [2026-10-24 구현·검증 상태](docs/STATUS_20261024_ko.md) · 당시 코드·GUI·선택 외부 입력 확인 범위입니다.
