# VR 기반 양팔 로봇 모방학습 교육 콘텐츠 (프로젝트형 일경험)

> 미래내일 프로젝트형 일경험 · 참여기업 **(주)삼우이머션** · 2026.06.22 ~ 08.14 (8주) · 직무: 연구·R&D
> 팀 '라텔' 3인 (멘토 옥승호 교수) · **내 담당: 모방학습 데이터 수집 및 학습 데이터셋 구축**

![VR 원격 조작 → 시연 데이터 → ACT 학습 → 시뮬레이션 검증 → 실제 로봇](../docs/images/work_exp_pipeline.jpg)

## 무엇을 만들었나
Meta Quest 3로 Isaac Sim 안의 SO-ARM-101 양팔 로봇을 조작해 시연 데이터를 모으고, LeRobot ACT로 학습한 뒤 Isaac Sim에서 검증하고 실제 로봇에 적용하는 **모방학습 전 과정 실습 콘텐츠**.
로봇을 학생 수만큼 갖추지 않아도 가상환경에서 개별 실습이 가능하도록 하는 것이 목표.

![Isaac Sim에서 VR 컨트롤러로 양팔 로봇 조작](../docs/images/work_exp_vr_isaac.jpg)

## 역할 분담
| 역할 | 담당 |
|---|---|
| 팀장 최윤호 | Meta Quest 3 ↔ Isaac Sim 연동, VR 조작 가상환경 구축 |
| 팀원 김민철 | LeRobot ACT 모델 학습·성능 검증 |
| **팀원 오지훈** | **카메라 영상·관절 상태·행동 명령 수집, Episode 단위 데이터셋 구축** |

## 내가 한 일
- 로봇 상태(관절 위치·속도), RGB 영상, 행동 명령을 시간 동기화해 Episode 단위로 구성
- 반복 시연의 일관성, 작업 성공 여부, 시간 동기화 기준을 정해 데이터 품질 관리
- 불필요한 움직임과 실패 시연이 학습 결과를 흐리는 것을 확인하고 수집 기준을 정리

## 팀이 부딪힌 문제
| 문제 | 대응 |
|---|---|
| VR 컨트롤러와 로봇의 좌표계·기구학 차이로 End-Effector가 손을 못 따라감 | 좌표 변환·기준 위치 보정, IK 기반 제어, Gain·Scaling·Filtering 반복 조정 |
| Isaac Sim에서 성공한 ACT 정책이 실제 로봇에서 정확도 저하 (Sim-to-Real Gap) | 관절 범위·초기 자세·카메라 배치·입출력 구조를 가상/실제 동일하게 맞추고, 실제 데이터로 Fine-tuning할 수 있는 구조 마련 |

## 병행한 개인 작업
일경험 기간에 촉각센서(PaXini PX-6AX GEN3) 데이터 파이프라인과 센서-그리퍼 결합부 CAD를 따로 만들었다.
→ [코드](https://github.com/qwer7996/hmd-dual-arm-teleoperation/tree/main/tactile) · [CAD](https://github.com/qwer7996/hmd-dual-arm-teleoperation/tree/main/cad)

## 한계
- 정량 결과(정책 성공률, Sim-to-Real 성능 차이)는 보고서에 수치로 정리되지 않음
