# Model

## ## # main.py 이미지 의류 분석 및 추천 시스템

이 프로젝트는 이미지에서 배경을 제거하고, 사람의 신체 부위를 감지하여 상의와 하의를 분리한 뒤, 각 부위에 대해 유사한 의류 이미지를 찾는 모델입니다
(EfficientNet 모델을 사용하여 이미지 특징을 추출하고, 코사인 유사도를 계산하여 유사한 이미지를 리턴합니다.)

함수로 설명하는 주요 기능
1. 배경 제거
remove_background(image_path) 함수는 rembg 라이브러리를 사용하여 이미지의 배경을 제거합니다.

2. 신체 부위 감지
detect_body_parts(image_path, rimg) 함수는 OpenPose를 사용하여 이미지에서 신체 부위를 감지합니다. 이 함수는 15개의 주요 관절 위치를 반환합니다.

3. 이미지 분할
crop_body_parts(rimg, points) 함수는 감지된 신체 부위를 기반으로 상의와 하의 이미지를 분할합니다.

4. 모델 로드
load_models() 함수는 EfficientNet 모델을 로드하고, 각각의 클래스 분류 및 특징 추출을 위한 모델을 초기화합니다.

5. 이미지 특징 추출
predict(img) 함수는 입력 이미지를 ResNet 모델을 사용하여 특징 벡터로 변환합니다.

6. 코사인 유사도 계산
cos_sim(A, B) 함수는 두 벡터 사이의 코사인 유사도를 계산합니다.

7. 색상 분석
colorAnalyze(input) 함수는 이미지의 주요 색상을 분석하여 가장 가까운 색상을 반환합니다.

8. 하의 카테고리 예측
predict_bottom_category(image_path, bottomLengthModel) 함수는 하의 이미지를 입력받아 해당 카테고리를 예측합니다.

9. 유사 이미지 찾기
find_similar_images(source_embedding, path) 함수는 주어진 경로의 이미지들과 입력 이미지의 특징 벡터 간의 유사도를 계산하여 유사한 이미지를 찾습니다.

10. 상의 카테고리 예측
predict_top_category(image_path, topClassModel) 함수는 상의 이미지를 입력받아 해당 카테고리를 예측합니다.

11. 결과 정렬 및 필터링
sort_and_filter_results(similar, pathlist, N_Ten) 함수는 유사도를 기준으로 이미지 경로와 유사도를 정렬하고 상위 10개를 반환합니다.

12. 데이터베이스 쿼리 및 데이터 수집
execute_database_queries_and_collect_data(topTen, bottomTen) 함수는 데이터베이스에서 상위 10개의 상의와 하의 데이터를 쿼리하여 수집합니다.

13. 결과 시각화
visualize_results(image_path, top_pairs, bottom_pairs) 함수는 원본 이미지와 상위 10개의 유사 이미지를 시각화하여 보여줍니다.


## 실행 절차
1. 모델 로드 -> 배경 제거 -> Openpose로 신체 부위 감지 -> 이미지 분할(상,하의) -> 상의 및 하의 카테고리 예측 및 특징 추출
-> 각각 다른 모델 실행 -> 유사 이미지 검색 -> 결과 정렬 및 필터링 ->데이터베이스 쿼리
-> 결과 시각화

------------------------------------------------------------------------------

# 수정된 API Server
## main.py

### 기능: 
FastAPI를 사용하여 하나의 API 요청에 대해 응답하는 서버입니다. GCP에 연결하여 데이터를 처리합니다.

Features: A server that responds to various API requests using FastAPI. Connects to GCP Postgre to process data.

### API Endpoints:

Top 5 similar Clothes(/find): find a similar clothes in our DB and Return the Top 5 Similar Clothes INFO(제품명,가격,할인가격,할인율,사진위치,키워드,구매링크)
--> 업로드된 이미지 파일을 입력받아 유사 이미지를 검색 후 유사한 이미지의 ID와 관련 데이터 리스트(제품명,가격,할인가격,할인율,사진위치,키워드,구매링크)를 리턴


## FastAPI
FastAPI는 Python을 기반으로 한 현대적인 웹 프레임워크로, 빠르고 효율적인 웹 API를 구축하는 데 중점을 두고 있습니다. 이 프레임워크는 성능, 사용의 용이성, 보안 및 표준 준수를 중요시하며, 다양한 기능을 제공합니다.

## 주요 특징

### 빠른 검색: 저희 서비스는 메모리에 Faiss 인덱스한 결과를 메모리에 저장하여 다른 DB에 저장한 후 다시 가져오는 경우보다 더 빠른 검색 결과를 보여줍니다. 

### 이미지 전처리
업로드된 이미지를 모델에 입력하기 전에 전처리합니다.
torchvision.transforms 모듈을 사용하여 이미지의 크기 조정, 중심 자르기, 텐서 변환 및 정규화를 수행합니다.

### EfficientNet B3 모델 사용
사전 학습된 EfficientNet B3 모델을 로드하여 이미지를 벡터로 변환해서 사용하려고 timm 라이브러리를 사용하여 모델을 로드하고 예측합니다.

### FAISS 인덱스 사용
대규모 벡터 검색을 위해 FAISS 인덱스를 사용하며 사전에 생성된 FAISS 인덱스를 로드하고 이를 통해 유사한 이미지를 검색합니다.

### 벡터 정규화
검색의 정확성을 높이기 위해 numpy를 사용하여 벡터의 노름을 계산하고 정규화합니다.

### GCP 데이터베이스 연결
PostgreSQL 데이터베이스에 연결하여 검색된 이미지의 메타데이터를 조회합니다. 또한 psycopg2를 사용하여 데이터베이스 연결을 설정하고 쿼리를 수행합니다.

### 기본 사용 예제
다음은 FastAPI를 사용하여 간단한 API를 만드는 예제입니다.

from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
이 예제는 FastAPI 애플리케이션을 생성하고 두 개의 엔드포인트를 정의합니다. / 엔드포인트는 "Hello World" 메시지를 반환하며, /items/{item_id} 엔드포인트는 경로 매개변수와 쿼리 매개변수를 처리하여 JSON 응답을 반환합니다.

설치 및 실행
FastAPI를 설치하려면 다음 명령어를 사용합니다.

pip install fastapi
pip install "uvicorn[standard]"
애플리케이션을 실행하려면 uvicorn을 사용합니다.

uvicorn main:app --reload
여기서 main은 FastAPI 애플리케이션이 정의된 Python 파일의 이름이며, app은 FastAPI 인스턴스입니다. --reload 옵션은 코드 변경 시 자동으로 서버를 재시작하도록 합니다.