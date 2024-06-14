## 이미지 의류 분석 및 추천 시스템

이 프로젝트는 이미지에서 배경을 제거하고, 사람의 신체 부위를 감지하여 상의와 하의를 분리한 뒤, 각 부위에 대해 유사한 의류 이미지를 찾는 모델입니다
(EfficientNet 모델을 사용하여 이미지 특징을 추출하고, 코사인 유사도를 계산하여 유사한 이미지를 리턴합니다.)

함수로 설명하는 주요 기능
1. 배경 제거
`remove_background(image_path)` 함수는 rembg 라이브러리를 사용하여 이미지의 배경을 제거합니다.

2. 신체 부위 감지
`detect_body_parts(image_path, rimg)` 함수는 OpenPose를 사용하여 이미지에서 신체 부위를 감지합니다. 이 함수는 15개의 주요 관절 위치를 반환합니다.

3. 이미지 분할
`crop_body_parts(rimg, points)` 함수는 감지된 신체 부위를 기반으로 상의와 하의 이미지를 분할합니다.

4. 모델 로드
`load_models()` 함수는 EfficientNet 모델을 로드하고, 각각의 클래스 분류 및 특징 추출을 위한 모델을 초기화합니다.

5. 이미지 특징 추출
`predict(img)` 함수는 입력 이미지를 ResNet 모델을 사용하여 특징 벡터로 변환합니다.

6. 코사인 유사도 계산
`cos_sim(A, B)` 함수는 두 벡터 사이의 코사인 유사도를 계산합니다.

7. 색상 분석
`colorAnalyze(input)` 함수는 이미지의 주요 색상을 분석하여 가장 가까운 색상을 반환합니다.

8. 하의 카테고리 예측
`predict_bottom_category(image_path, bottomLengthModel)` 함수는 하의 이미지를 입력받아 해당 카테고리를 예측합니다.

9. 유사 이미지 찾기
`find_similar_images(source_embedding, path)` 함수는 주어진 경로의 이미지들과 입력 이미지의 특징 벡터 간의 유사도를 계산하여 유사한 이미지를 찾습니다.

10. 상의 카테고리 예측
`predict_top_category(image_path, topClassModel)` 함수는 상의 이미지를 입력받아 해당 카테고리를 예측합니다.

11. 결과 정렬 및 필터링
`sort_and_filter_results(similar, pathlist, N_Ten)` 함수는 유사도를 기준으로 이미지 경로와 유사도를 정렬하고 상위 10개를 반환합니다.

12. 데이터베이스 쿼리 및 데이터 수집
`execute_database_queries_and_collect_data(topTen, bottomTen)` 함수는 데이터베이스에서 상위 10개의 상의와 하의 데이터를 쿼리하여 수집합니다.

13. 결과 시각화
`visualize_results(image_path, top_pairs, bottom_pairs)` 함수는 원본 이미지와 상위 10개의 유사 이미지를 시각화하여 보여줍니다.


## 실행 절차
1. 모델 로드 -> 배경 제거 -> Openpose로 신체 부위 감지 -> 이미지 분할(상,하의) -> 상의 및 하의 카테고리 예측 및 특징 추출
-> 각각 다른 모델 실행 -> 유사 이미지 검색 -> 결과 정렬 및 필터링 ->데이터베이스 쿼리
-> 결과 시각화

------------------------------------------------------------------------------
