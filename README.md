# 3D2Blender 복원 결과 (.ply)

Blender에서 여는 법:
- `.ply`: File → Import → Stanford PLY. 꼭짓점 색만 있음.
- `.glb`: File → Import → glTF 2.0. **사진 텍스처가 파일 안에 들어 있음.** 뷰포트를 Material Preview로 바꾸면 보임.
- `.obj`: File → Import → Wavefront OBJ. 같은 이름의 `.mtl`, `_texture.jpg`가 같은 폴더에 있어야 텍스처가 붙음.

단위와 좌표:
- **ARCore 방식**(`_arcore`): 미터 단위 실제 크기, y축이 위.
- **COLMAP 방식**(`_colmap`): 크기는 임의 단위. 2026-12-09의 `_upright` 파일은 바닥(종이) 평면을 y=0, y축을 위로 맞춤. 나머지 COLMAP 파일은 COLMAP 좌표계 그대로라 기울어져 있음.
- `_turntable.jpg`, `_views.jpg`: 여러 방향에서 렌더한 그림.

## 2026-12-07

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `key_flat_arcore_pi3x.ply` | 자동차 키 (눕힘) | ARCore 위치 + SIFT 위치 보정 + Pi3X 깊이 + TSDF (COLMAP 없음) | COLMAP 점 3mm 이내 93~97% |
| `key_standing_arcore_pi3x.ply` | 자동차 키 (세움) | 같은 방법 | 3mm 이내 64~75%, 전체 높이 복원 |
| `mouse_server_auto.ply` | 마우스 | 녹화 후 PC 서버 자동 복원 (같은 방법) | 품질 나쁨: 위치 보정이 카메라를 크게 옮김 |
| `key_flat_colmap_reference.ply` | 자동차 키 (눕힘) | COLMAP (마스크 없음) Poisson 메시 | 비교 기준. COLMAP 좌표계라 크기·위치가 다른 파일과 다름 |

## 2026-12-08

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `mouse_whiteboard_arcore.ply` | 마우스 (흰 보드 위) | ARCore 녹화 → PC 자동 복원 (위치 보정 + Pi3X + TSDF) | 깊이 배율을 물체 근처 점으로만 계산하도록 고친 뒤. TSDF 두께 9mm(자동) |

## 2026-12-09

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `mouse_bed_arcore.ply` | 마우스 + 충전독 (침대 위 종이) | ARCore 방식 | TSDF 두께 자동 3.7mm |
| `mouse_desk_arcore.ply` | 마우스 + 충전독 (책상 위 인쇄 종이) | ARCore 방식 | 7.6×8.2×11.3cm, 108/108장, 떨어진 종이 띠 제거. 가장 잘 나온 AR 결과 |
| `robot_arcore.ply` | 로봇 피규어 (인쇄 종이 + 상자) | ARCore 방식 | 디테일이 COLMAP보다 많이 죽음 |
| `robot_colmap_medium.ply` | 로봇 피규어 | COLMAP medium, Poisson 10 | 124/124장, 재투영 0.92px, 13분 |
| `robot_colmap_high_poisson11.ply` | 로봇 피규어 | COLMAP high(원본 해상도) + Poisson 11 | 면 143k. 고밀도 계산에 69분 |
| `robot_colmap_high_refine_texture.obj` (+ `.mtl`, `_texture.jpg`) | 로봇 피규어 | 위 high 결과 + OpenMVS 메시 정밀화 + 사진 텍스처 (수동 실행) | 면 150k. `_views.jpg` 참고 |
| `robot_colmap_medium_refine_texture_p11_bad.glb` | 로봇 피규어 | COLMAP medium + Poisson 11 + 정밀화 + 텍스처 (서버) | **실패 사례:** medium에 Poisson 11을 쓰면 안쪽 겹 표면 때문에 텍스처가 주황(어떤 사진에도 안 보인 면)으로 망가짐. 정렬도 1차 버전이라 기울어짐 |
| `robot_colmap_medium_texture_upright.glb` (+ `.ply`) | 로봇 피규어 | COLMAP medium + 사진 텍스처 + 바닥 기준 정렬 (서버, 최종 방식) | **추천.** 12분. 바닥 평면 기준으로 세움 |

## 2026-12-12

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `optimus_v2_colmap_sam_floorcut.glb` | 옵티머스 피규어 | V23D 앱 녹화 → PC 서버: SAM 2 물체 마스크 + 가까운 사진끼리 매칭 + COLMAP medium + OpenMVS 정밀화(절반 해상도)·사진 텍스처 + 바닥 종이 잘라내기 | **추천, 발표 자료에 쓴 모델.** 143/144장, 면 53만, 약 15.7×10.5×31.2 cm. 매칭 11.7분, 전체 54.5분(그때 특징 추출이 다른 프로그램 탓에 22분으로 느렸음). `_views.jpg` 참고 |
| `sazabi_v2_colmap_sam.glb` | 사자비 프라모델 | 기존 녹화(사자비 v2)에 SAM 2 마스크를 처음 적용 + COLMAP + 정밀화·텍스처 | 32/40장, 면 6.6만, 8.7분. 바닥 평면을 못 찾아 정렬·종이 잘라내기가 안 됨(설명서 종이 일부 남음). `_views.jpg` 참고 |

## 2026-12-13 (발표 자료)

| 파일 | 내용 | 비고 |
|---|---|---|
| `V23D_기획서_v5.pptx` | 발표 PPT 5장 (제목, 목적, 개발 내용, 활용, 시장성) | 비전 AI 파운데이션 모델 활용 프로젝트 기획서. 2026-12-14 발표 |
| `V23D_발표대본.md` | 위 PPT의 발표 대본 (약 5분) | 「 」는 화면에서 가리킬 곳 |

## 2026-12-13 (하이뉴)

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `hinu_colmap_aliked_nosam.glb` | 하이뉴 건담 프라모델 (은색 도금, 핀 판넬) | V23D 앱 녹화 → PC 서버: ALIKED 특징점 + 가까운 사진끼리 매칭 + COLMAP medium + OpenMVS 정밀화·사진 텍스처 + 바닥 종이 잘라내기. **SAM 2 끔** | 128/128장, 재투영 1.42px, 면 40만, 약 17.7×20.1×17.8 cm. 전체 55분(고밀도 26분). SAM 2를 켠 첫 시도는 탭한 곳이 검은 받침대라 마스크가 받침대만 잡아 본체가 뭉개졌음(면 5.6만). 반짝이는 핀 판넬 끝은 아직 울퉁불퉁, 받침대는 덩어리 |

## 2026-12-14 (죠타로)

| 파일 | 물체 | 방법 | 비고 |
|---|---|---|---|
| `jotaro_colmap_aliked_nosam_crop.glb` | 죠타로 피규어 | V23D 앱 녹화 → PC 서버: ALIKED 특징점 + 가까운 사진끼리 매칭 + COLMAP medium + OpenMVS 정밀화·사진 텍스처 + 바닥 잘라내기. **SAM 2 끔** → 피규어 주변만 잘라 냄(반지름 13cm, 납작한 상자 면 조각 제거) | 128/128장, 재투영 1.45px, ARCore 정렬 오차 1.1cm, 면 15만, 약 17.8×25.7×12.5 cm. 서버 전체 85분(고밀도 25분, 텍스처 17분). SAM 2를 켠 첫 시도는 마스크가 사진의 1% 정도만 잡다가 14번째 사진부터 끊겨(중앙값 0.2%) 방 전체가 복원됐음. SAM 2를 끈 결과도 방 전체(약 4×6m, 면 270만)라 피규어 부분만 잘라서 올림. 텍스처는 8192px JPEG |

## 2026-12-16 (옵티머스 v2: 깊이 모델 비교)

같은 COLMAP 카메라(옵티머스 v2, 2026-12-12 발표 모델의 복원, 143장)에 깊이 모델을 붙여 TSDF로 메시를 만들고, 서버 결과(COLMAP + OpenMVS)와 비교한 실험. 메시는 COLMAP 좌표계 그대로(임의 단위, 기울어져 있음), 꼭짓점 색.

| 파일 | 내용 | 비고 |
|---|---|---|
| `optimus_v2_colmap_pi3x_tsdf.ply` | Pi3X (COLMAP 카메라 입력) 깊이 → TSDF | 실루엣 IoU 0.687, 면 25만, 깊이 110초. 팔이 몸통에서 떨어져 나옴 |
| `optimus_v2_colmap_vggtomega_tsdf.ply` | VGGT 오메가 깊이 → TSDF | IoU 0.675, 면 26만, 깊이 21초(약 5배 빠름). 팔과 몸통이 한 덩어리. 비상업 라이선스 |
| `optimus_v2_compare_server_pi3x_omega.jpg` | 서버 / Pi3X / 오메가 렌더 비교 | 가슴 장갑, 다리 마디, 바퀴 같은 세부는 서버 메시에만 남음 |
| `optimus_v2_compare_omega.jpg` | 오메가 결과 렌더 비교 | |
| `optimus_v2_*_eval.json` | 실루엣 평가 (IoU, 정밀도, 재현율) | 서버 OpenMVS 정밀화 메시 IoU **0.759**(가장 좋음), 정밀화 전 `scene_mesh` 0.658 |
| `optimus_v2_*_stats.json`, `_fits.json` | 깊이 모델 실행 기록, 사진별 깊이 배율 맞춤 | 맞춤 후 깊이 오차 중앙값 Pi3X 1.4%, 오메가 1.3% |
| `optimus_v2_dense_txt/` | 비교에 쓴 COLMAP 카메라와 점 (텍스트) | 두 실험 공통. 평가 다시 할 때 `--ref`로 씀 |

결론: 세부가 많은 물체는 깊이 모델 + TSDF가 서버 COLMAP + OpenMVS를 넘지 못함. 깊이 모델끼리는 Pi3X가 조금 낫고 오메가가 빠름.

## etc (날짜 폴더에 넣지 않은 나머지 결과)

서버 세션마다 가장 최근 복원의 `model.glb`. 이름 끝 숫자는 복원한 날짜(MMDD). 위 날짜 폴더에 있는 파일과 내용이 같은 것은 뺐음.

| 파일 | 물체(세션 이름) | 방법 | 비고 |
|---|---|---|---|
| `pengdori_multiview_1205.glb` | 팽도리 다각도 | COLMAP | 2026-12-05 복원. 30/38장, 면 636,853, COLMAP 임의 단위, 꼭짓점 색 |
| `pengdori_v2_1205.glb` | 팽도리v2 | COLMAP | 2026-12-05 복원. 33/36장, 면 84,048, COLMAP 임의 단위, 꼭짓점 색 |
| `phone_lighter_1205.glb` | phone-lighter | COLMAP medium | 2026-12-05 복원. 15/15장, 면 210,137, COLMAP 임의 단위, 꼭짓점 색 |
| `schoolbus_v2_1205.glb` | 스쿨버스v2 | COLMAP + 물체 마스크 | 2026-12-05 복원. 237/237장, 면 362,664, COLMAP 임의 단위, 꼭짓점 색 |
| `temple_masked_1205.glb` | temple-masked | COLMAP medium | 2026-12-05 복원. 47/47장, 면 311,668, COLMAP 임의 단위, 꼭짓점 색, 이 세션 복원 2개 중 마지막 |
| `test2_1205.glb` | 테스트2 | COLMAP | 2026-12-05 복원. 34/40장, 면 169,272, COLMAP 임의 단위, 꼭짓점 색 |
| `gaogaigar_v1_1206.glb` | 가오가이거 | COLMAP + 물체 마스크 | 2026-12-06 복원. 49/49장, 면 1,707,603, COLMAP 임의 단위, 꼭짓점 색 |
| `gaogaigar_v_1206.glb` | 가이거v | COLMAP + 물체 마스크 | 2026-12-06 복원. 129/134장, 면 107,400, COLMAP 임의 단위, 꼭짓점 색 |
| `razer_mouse_1208.glb` | 레이저마우스 | ARCore 위치 + Pi3X 깊이 + TSDF + 물체 마스크 | 2026-12-08 복원. 면 419,727, 약 10.2×8.6×7.5 cm, 꼭짓점 색 |
| `gaogaigar_robot_1209.glb` | 가오가이거 | COLMAP medium + OpenMVS 고밀도 + 물체 마스크 + 사진 텍스처 + 바닥 잘라내기 | 2026-12-09 복원. 124/124장, 면 231,290, 약 14.6×17.1×14.0 cm, 이 세션 복원 11개 중 마지막. 2026-12-09 로봇 피규어 세션의 마지막 서버 결과 |
| `razer_mouse_v2_1209.glb` | 레이저마우스v2 | ARCore 위치 + Pi3X 깊이 + TSDF + 물체 마스크 | 2026-12-09 복원. 면 350,793, 약 15.4×8.2×15.5 cm, 꼭짓점 색. 2026-12-09 `mouse_bed_arcore.ply`와 같은 결과의 GLB |
| `razer_mouse_v3_1209.glb` | 레이저마우스v3 | ARCore 위치 + Pi3X 깊이 + TSDF + 물체 마스크 | 2026-12-09 복원. 면 308,554, 약 7.6×8.2×11.3 cm, 꼭짓점 색. 2026-12-09 `mouse_desk_arcore.ply`와 같은 결과의 GLB |
| `optimus_v1_1212.glb` | 옵티머스 | COLMAP medium + OpenMVS 고밀도 + 물체 마스크 + 메시 정밀화 + 사진 텍스처 | 2026-12-12 복원. 15/17장, 면 97,545, 약 17.0×30.8×11.7 cm |
| `sazabi_v2_sam_early_1212.glb` | 사자비v2 SAM | COLMAP medium + OpenMVS 고밀도 + 물체 마스크 + 메시 정밀화 + 사진 텍스처 | 2026-12-12 복원. 32/40장, 면 66,912, 약 6.5×5.7×5.8 cm, 이 세션 복원 2개 중 마지막 |
