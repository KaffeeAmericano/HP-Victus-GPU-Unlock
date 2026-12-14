# HP Victus RTX 4070 Laptop GPU — UEFI 실험 기록

[English](README.md) · [읽기 전용 설치 및 복구](SETUP.md#한국어)

2026년 11월 3일 HP Victus 16-r0xxx에서 읽기 전용 UEFI 로더가 PCI 장치 `10de:2820`을 감지했습니다. 당시 BIOS는 F.30, GPU VBIOS는 95.06.1e.00.35였습니다. 이어진 두 실행에서 GPU 쓰기 단계 완료와 Windows Boot Manager로의 제어 전환 시작이 기록됐습니다. 로그는 그 시점에서 끝납니다. Windows 진입 후 상태 유지와 실제 성능은 확인되지 않았습니다.

| 실행 | Windows 제어 전환 직전 확인 내용 |
| --- | --- |
| 읽기 전용 | GPU 감지와 상태 조회 완료. 로더는 GPU 쓰기가 없었다고 기록했습니다. |
| GPU 쓰기 1차 | 로더가 완료를 보고했습니다. Ada 셀렉터와 접근 권한 검사 결과가 참으로 기록됐습니다. |
| GPU 쓰기 2차 | 1차와 동일한 완료 상태와 검사 결과가 기록됐습니다. |

11월 Windows 스냅샷은 드라이버 592.82와 VRAM 8,188 MiB를 기록했습니다. 12월 점검에서는 동일한 VBIOS와 드라이버 610.91이 확인됐습니다. 같은 드라이버와 워크로드로 측정한 전후 자료는 아직 확보되지 않았습니다.

## 원본 프로젝트와 라이선스

- UEFI 원본은 [physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker/tree/e032fbd861d5ae172c89d9292fcec27f6ca6618e)입니다. Cargo 매니페스트와 README에 GPL-2.0-only가 명시되어 있습니다.
- Linux 참조 구현인 [Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock/tree/7eb51bccae0a0b7e599e084d971170e9a1e82d0c)은 커널 모듈과 패키징에 GPL-2.0-only를 적용하며 펌웨어 고지는 별도로 제공합니다.
- 두 체크아웃은 로컬에 기록된 `origin/main` 커밋에 있었고 작업 트리도 깨끗했습니다. 로컬 작업에서는 빌드, USB 준비 파일, 실험 로그를 확인했습니다. 자체 소스 패치는 발견되지 않았습니다. 이 검토본에는 자체 문서와 로그 요약을 담았으며 문서 공개 라이선스는 검토 후 정합니다.
