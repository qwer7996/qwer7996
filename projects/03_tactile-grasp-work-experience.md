# 촉각센서 기반 파지 평가 · VR 시연 데이터 수집

> 프로젝트형 일경험 — VR 기반 6축 협동로봇 원격 조작 및 직무훈련 콘텐츠 개발 (8주)

| 항목 | 내용 |
|---|---|
| 기간 | 2026 (8주) |
| 기술 | PaXini PX-6AX GEN3, AgileX PiPER, Isaac Sim, Unity, Fusion 360 |
| 코드 | https://github.com/qwer7996/hmd-dual-arm-teleoperation/tree/main/tactile |
| 시연 영상 | https://youtu.be/lbDe5IIqDSc |

## 진행 현황
| 작업 | 상태 |
|---|---|
| 촉각센서 세팅·사용법 정리 | 완료 |
| 촉각센서 테스트 (Windows / Linux) | 완료 |
| 촉각센서 시뮬레이션 · GUI 제작 | 완료 |
| AgileX PiPER 사용 방법 정리 | 완료 |
| 촉각센서 + 그리퍼 결합 모델링 | 진행 중 |
| 촉각 기반 파지 평가 모델 | 진행 중 |
| VR ↔ Isaac Sim / Unity 연동 | 진행 중 |
| 모방학습 | 진행 중 |

## 구현
- 센서 도착 전, 실제 센서와 같은 형태(6축 힘/토크 + 탁셀 배열)의 더미 소스로 시각화·녹화(CSV/HDF5) 파이프라인 선개발
- 데이터 소스 인터페이스 분리 → 실센서는 `SerialTactileSource`로 교체만 하면 됨
- 촉각센서 고정부·센서-그리퍼 결합부 CAD 설계 (STL 공개)

## 정량 지표
- 파지 성공/실패 분류 정확도 측정 예정
- 센서 실제 수신 주기 측정 예정
