# 양팔 키프레임 모션 제어 + Three.js 3D 시뮬레이터

> 코드: https://github.com/qwer7996/hmd-dual-arm-teleoperation (`motion/`, `playback/`, `simulator/`)

| 항목 | 내용 |
|---|---|
| 기술 | Python, Dynamixel SDK, Three.js |
| 모터 | 왼팔 ID 11~17, 오른팔 ID 21~27 (관절 6 + 그리퍼) |

## 한 일
- `motion_selector.py`: CSV 없이 키프레임으로 동작(이두컬+손목 회전, 정면 들기+집게, 달리기 팔 스윙)을 키보드로 선택·실행, `--simulate` 지원
- `dual_arm_csv_motion_play.py`: VR로 녹화한 양팔 모션 CSV 재생 (재생/일시정지/프레임 이동/속도 조절)
- Three.js 시뮬레이터로 실기체 투입 전 동작 확인

## 트러블슈팅: 축 매핑
관절을 하나씩 구동해 시뮬레이터와 비교 → 모터 ID 12↔13, 14↔15 바뀜, 오른팔 J1 방향 반전 확인 → 매핑 자동 산출 스크립트(`axis_auto_calibrate.py`)로 일반화.

## 정량 지표
- 관절 위치 오차(목표 vs Present Position) 측정 예정
