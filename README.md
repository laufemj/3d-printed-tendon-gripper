# 3D Printed Tendon Gripper With Variable-Stiffness Fingers

텐던으로 당기면 정해 둔 자리에서 굽는 **한 덩어리 TPU 손가락**과, 그 손가락을 끼워 쓰는 **PLA 핸드 베이스**입니다. 관절, 관절 멈춤, 관절마다의 강성을 모두 인쇄 구조와 슬라이서 설정으로 넣었습니다. 서울대학교 적층제조(Additive Manufacturing) 2026년 2학기 기말 프로젝트 결과물입니다.

> *English summary.* A one-piece, support-free TPU finger with printed wedge joints, joint stops and internal tendon bores, and a PLA hand base that closes two or three such fingers with a printed self-locking screw. Where the finger bends is set by the printed lattice or by per-part slicer infill. Everything here was printed on a single-extruder Bambu Lab P1S. Docs are in Korean; numbers are marked as measured or model.

<p align="center">
  <img src="images/photo_hand_v2_bottle.jpg" width="31%" alt="두 손가락 핸드 v2가 유리병을 쥔 모습">
  <img src="images/photo_long_finger_in_rig.jpg" width="35%" alt="긴 혼합 격자 시험 손가락이 굽힘 지그에서 굽은 모습">
  <img src="images/hand_v2_two_finger.png" width="31%" alt="핸드 v2 두 손가락형 CAD">
</p>

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 손가락 (R5b) | 136 × 33.9 × 23.2 mm, TPU 한 재료, 약 19 g, 약 1.9 h. 뿌리 쪽 다섯 칸에 쐐기 틈(관절마다 10°에서 닫힘, 합 50°), 끝은 텐던이 지나가지 않는 수동 Fin Ray |
| 구동 | 접촉 쪽 텐던 한 쌍(PE 합사 낚싯줄 약 0.4 mm)을 당기면 굽고, 놓으면 TPU 탄성으로 펴짐 |
| 손가락 변형 | 바탕 격자만 바꾼 다섯 종(교차 스트럿, 벌집, 마름모, 재진입, 리브). 핸드에 쓴 것은 **리브** |
| 핸드 v2 | PLA, 손가락 둘(마주 봄) 또는 셋(120°). 손잡이를 시계 방향으로 돌리면 속 빈 2줄 나사가 캐리지를 끌어 닫고, 그 자리에서 스스로 잠김 |
| 프린터 | Bambu Lab P1S, 0.4 mm 노즐, 한 번에 한 재료, 서포트 없음 |
| 측정한 것 | 긴 시험 손가락 굽힘 시험 2회(격자 배치, 인필 구역), 사진을 Python으로 판독 |
| 측정하지 않은 것 | 잡는 힘(정역학 모델만), 반복 내구성, 인서트·텐던 고정의 강도 |

## 문서

1. [설계와 작동 원리](docs/01_design.md): 손가락의 구조, 설계 계보(R3b → R5 → R5b), 격자 변형, 긴 시험 손가락
2. [소재와 출력](docs/02_materials_and_printing.md): TPU·PLA, 슬라이서 설정, 출력 방향, 시간과 질량
3. [핸드 조립과 사용](docs/03_hand_assembly_and_use.md): 핸드 v1과 v2, 인서트, 텐던 고정, 스톱 칼라, 사용법
4. [시험과 결과](docs/04_tests_and_results.md): 굽힘 지그, 격자 배치 시험(12/04), 인필 구역 시험(12/06), 잡는 힘 모델
5. [한계와 개선 방향](docs/05_limitations_and_improvements.md)

## 폴더

```
cad/            출력용 STL (출력 자세로 놓여 있음), 핸드 조립 STEP
  finger_r5b/                     R5b 손가락 + 텐던 고정 막대
  finger_lattice_variants/        격자만 바꾼 R5b 네 종 (리브, 재진입, 벌집, 마름모)
  test_finger_long_mixed_lattice/ 끝을 뺀 138 mm 시험 손가락 2종
  test_finger_long_infill_zones/  측벽을 슬라이서 인필로 채우는 시험 손가락 (뼈대 + 웹 조각)
  hand_v1/                        핸드 v1 (세 손가락, 당김 캐리지)
  hand_v2_two_finger/             핸드 v2 두 손가락형
  hand_v2_three_finger/           핸드 v2 세 손가락형
  bend_test_rig/                  굽힘 시험 지그 (PLA)
images/         CAD 그림, 사진, 결과 그래프
docs/           설명 문서
```

파일별 설명은 [cad/README.md](cad/README.md)에 있습니다.

## 표기 규칙

- **측정:** 출력물로 잰 값. 하중은 물병을 매달아 걸었고 무게는 재지 않은 공칭값입니다(kg).
- **모델:** 선형 평면 모델이나 정역학 모델로 계산한 값. 탄성률을 가정하거나 시험에 맞춘 값입니다.
- **슬라이서:** Bambu Studio가 낸 시간·질량 추정값.

## 라이선스

**All rights reserved.** 이 저장소의 문서, CAD, 그림, 데이터는 저작권자의 사전 서면 허락 없이 사용, 복제, 출력, 수정, 배포할 수 없습니다. 공개 저장소이므로 GitHub 이용약관에 따라 보기와 GitHub 안의 포크만 허용되고, 그 이상의 권리는 주지 않습니다. 자세한 내용은 [LICENSE](LICENSE)를 보세요. 사용하려면 저장소 소유자에게 먼저 연락해 주세요.
