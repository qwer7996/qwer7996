# 오지훈 · Robot Software Engineer (학부)

동의대학교 로봇자동화공학과 3학년 · RECS 인공지능로봇연구소 학부연구생

**HMD 원격조작 → 시연 데이터 → 모방학습**으로 이어지는 양팔 로봇 조작 파이프라인을 만들고 있습니다.
Dynamixel 하드웨어 제어부터 ROS 2 센서 노드, 시뮬레이션까지 직접 손대는 쪽을 좋아합니다.

📧 qwer799632@gmail.com

---

## Tech Stack

| 분야 | 사용 기술 |
|---|---|
| Language | Python, C (AVR), C#, JavaScript |
| Robotics | ROS 2, Unitree G1 (unitree_sdk2), Dynamixel SDK, AgileX PiPER, OpenMANIPULATOR-X, TurtleBot3 |
| Simulation / XR | Unreal Engine 5 (바디트래킹), Three.js, NVIDIA Isaac Sim |
| Vision | Intel RealSense, GraspNet-baseline, SAM2, Open3D, ChArUco 핸드-아이 캘리브레이션 |
| Sensor | PaXini PX-6AX GEN3 촉각센서, 초음파 센서 |
| Embedded | ATmega128, Arduino |
| AI | LeRobot ACT (모방학습), Keras, LightGBM / scikit-learn |
| Design | 3D CAD |

---

## Projects

| 프로젝트 | 핵심 기술 | 상태 | 코드 · 문서 |
|---|---|---|---|
| **HMD 기반 6-DOF 듀얼암 원격 제어** (한이음 드림업 · 우수논문상) | UE5 → UDP → 14축 Dynamixel, Unwrap, 가상 방어벽, EMA | 진행 중 | [repo](https://github.com/qwer7996/hmd-dual-arm-teleoperation) · [문서](projects/01_hmd-dual-arm-teleoperation.md) |
| **양팔 키프레임 모션 제어 + Three.js 3D 시뮬레이터** | Dynamixel SDK, Three.js | 진행 중 | [repo](https://github.com/qwer7996/hmd-dual-arm-teleoperation/tree/main/motion) · [문서](projects/02_dual-arm-motion-control.md) |
| **VR 양팔 로봇 모방학습 교육 콘텐츠** (프로젝트형 일경험 · (주)삼우이머션) | Meta Quest 3, Isaac Sim, SO-ARM-101, LeRobot ACT · 데이터셋 구축 담당 | 완료 | [문서](projects/03_tactile-grasp-work-experience.md) |
| **적응형 다중 시점 파지** (KRoC 2027 1저자 투고) | GraspNet, 평행 접촉각, 시점 선택 · 성공률 75 % (고정 5시점 50 %), 인식 시간 −53 % | 심사 중 | [repo](https://github.com/qwer7996/adaptive-multiview-grasping) · [문서](projects/04_multiview-grasp-paper.md) |
| **Unitree G1 휴머노이드 세팅·연구 준비** | unitree_sdk2, ROS 2, MuJoCo → Isaac Lab, 안전 기동 절차 | 진행 중 | [문서](projects/08_unitree-g1-humanoid.md) |
| **열화상 AI 수상태양광 결함 판별 로봇** (초광역 아이디어톤 우수상) | AI-로봇 시스템 설계 | 완료 | [문서](projects/05_superregional-ideathon.md) |
| **제조 설비 전력 예측** (산업형 AI 교육 팀 프로젝트) | LightGBM, 시계열 | 완료 | [repo](https://github.com/shin-01-git/manufacturing-AI) · [문서](projects/06_manufacturing-power-forecast.md) |
| **Ball & Beam PID 제어** (모션제어시스템 팀 과제) | Dynamixel, Arduino, PID | 완료 | [repo](https://github.com/mc25221849-tech/motion_project) · [문서](projects/07_ball-and-beam-pid.md) |

---

## Publications

- 김민철, **오지훈**, 박찬호, 황수호, 이동섭, 김진훈, 옥승호, **"HMD기반 6자유도 듀얼암 로봇 원격 제어 시스템"**, 2026 한국정보기술학회 하계종합학술대회 — **우수논문상(동상)**
- **오지훈**, 이동섭, 옥승호, **"파지 기반 선택적 관측을 이용한 매니퓰레이터의 적응형 다중 시점 파지 기법"**, 제22회 한국로봇종합학술대회(KRoC 2027) 투고 · 로봇학회논문지 동시 제출 · *심사 중* (1저자)

## Awards

| 연도 | 대회 | 결과 |
|---|---|---|
| 2026 | 한국정보기술학회 하계종합학술대회 | 우수논문상 (동상) |
| 2026 | 초광역 융합 아이디어톤 — AI·로봇 분야 | 우수상 |
| 2026 | 동의대학교 진로취업페스티벌 학과취업동아리 성과공유회 | 우수상 |

## Experience & Activities

- **RECS - 동의대학교 인공지능로봇연구소** 학부 연구생 (2026.12.01. ~ 2028)
- **ICT 한이음 드림업** 프로젝트 참여 (2026)
- **미래내일 프로젝트형 일경험** — (주)삼우이머션, VR 기반 6축 협동로봇 원격 조작 및 직무훈련 콘텐츠 개발 (2026.06 ~ 08, 데이터셋 구축 담당)
- **제조 산업 특화 산업형 AI 교육** 수료 (2026.10)
- 동의로봇작업단 활동

---

## Repositories

| 저장소 | 내용 |
|---|---|
| [adaptive-multiview-grasping](https://github.com/qwer7996/adaptive-multiview-grasping) | 적응형 다중 시점 파지 (KRoC 2027 1저자) · ROS 2 · 핸드-아이 캘리브레이션 |
| [hmd-dual-arm-teleoperation](https://github.com/qwer7996/hmd-dual-arm-teleoperation) | HMD 기반 듀얼암 원격 제어 · 모션 · 시뮬레이터 · 촉각 |
| [Robot-AI](https://github.com/qwer7996/Robot-AI) | 로봇인공지능 실습 (Keras) |
| [ai-programming-study](https://github.com/qwer7996/ai-programming-study) | Python·AI 프로그래밍 학습 기록 |
| [manufacturing-AI](https://github.com/shin-01-git/manufacturing-AI) | 제조 AI 교육 팀 프로젝트 (공동 기여) |
