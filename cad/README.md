# CAD 파일

모든 STL은 **출력 자세로 놓여 있습니다.** 슬라이서에 불러온 뒤 돌리지 마세요. 손가락은 접촉면이 베드에 닿습니다. 단위는 mm입니다. 출력 설정은 [소재와 출력](../docs/02_materials_and_printing.md)에 있습니다.

| 폴더 | 파일 | 소재 | 상태 |
|---|---|---|---|
| `finger_r5b/` | `R5b_finger_TPU.stl`: 기본 손가락 (교차 스트럿 바탕 + Fin Ray 끝)<br>`tendon_anchor_bar_PLA.stl`: 텐던 고정 막대 (손가락당 최대 4개) | TPU, PLA | 출력함, 텐던으로 굽음 |
| `finger_lattice_variants/` | `R5b_ribs_finger_TPU.stl` (**핸드에 쓴 손가락**), `R5b_reentrant_finger_TPU.stl`, `R5b_honeycomb_finger_TPU.stl`, `R5b_diamond_finger_TPU.stl` | TPU | 리브·재진입 출력함, 벌집·마름모는 출력 안 함 |
| `test_finger_long_mixed_lattice/` | `long_ribs_at_root_TPU.stl`, `long_ribs_at_tip_TPU.stl`: 끝을 뺀 138 mm 시험 손가락 | TPU | 출력, 굽힘 시험함 |
| `test_finger_long_infill_zones/` | `Long_Frame_No_Web.stl`: 웹이 빠진 뼈대<br>`Long_Web_Joint_01`–`11.stl`: 관절별 웹 조각<br>`Long_Web_Joints_1_5` / `1_6` / `6_11` / `7_11.stl`: 두 구역용 묶음 | TPU | 출력, 굽힘 시험함. 뼈대와 웹을 한 객체의 부품으로 불러와 웹마다 인필 설정 |
| `hand_v1/` | `01_palm_base` – `11_lock_wheel.stl`, `hand_v1_assembly.step` | PLA | 출력·조립함 |
| `hand_v2_two_finger/` | `frame`, `palm`, `screw`, `carriage`, `handle`, `clamp_bar`, `wedge`, `stadium_collar_20` / `_3`, 선택 `optional_r5b_saddle` / `optional_long_saddle`, `hand_v2_two_finger_assembly.step` | PLA | 출력·조립함 |
| `hand_v2_three_finger/` | 위와 같은 구성 (`round_collar_20` / `_3`), `hand_v2_three_finger_assembly.step` | PLA | 출력하지 않음 |
| `bend_test_rig/` | `30_PLA_Bend_Test_Stand`, `31_PLA_Root_Wedge`, `32_PLA_Tendon_Yoke` | PLA | 출력, 시험에 사용 |

## 수량 (핸드 v2)

손가락이 n개면 누름판(`clamp_bar`)과 길이별 칼라를 각각 n+1개 출력합니다. 하나씩은 예비입니다. 쐐기(`wedge`)는 손가락마다 하나입니다.

## 손가락 길이를 바꿀 때

손가락 뿌리(20 × 28 × 23.1 mm)가 같으면 어느 손가락이든 핸드 v1, v2에 끼울 수 있습니다. 칼라는 손가락 종류에 맞춥니다.
- **R5b 계열:** 20 mm 칼라
- **긴 시험 손가락:** 3 mm 칼라
