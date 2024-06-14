# API Server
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

빠른 검색
저희 서비스는 메모리에 Faiss 인덱스한 결과를 메모리에 저장하여 다른 DB에 저장한 후 다시 가져오는 경우보다 더 빠른 검색 결과를 보여줍니다. 

이미지 전처리
업로드된 이미지를 모델에 입력하기 전에 전처리합니다.
torchvision.transforms 모듈을 사용하여 이미지의 크기 조정, 중심 자르기, 텐서 변환 및 정규화를 수행합니다.

EfficientNet B3 모델 사용
사전 학습된 EfficientNet B3 모델을 로드하여 이미지를 벡터로 변환해서 사용하려고 timm 라이브러리를 사용하여 모델을 로드하고 예측합니다.

FAISS 인덱스 사용
대규모 벡터 검색을 위해 FAISS 인덱스를 사용하며 사전에 생성된 FAISS 인덱스를 로드하고 이를 통해 유사한 이미지를 검색합니다.

벡터 정규화
검색의 정확성을 높이기 위해 numpy를 사용하여 벡터의 노름을 계산하고 정규화합니다.

GCP 데이터베이스 연결
PostgreSQL 데이터베이스에 연결하여 검색된 이미지의 메타데이터를 조회합니다. 또한 psycopg2를 사용하여 데이터베이스 연결을 설정하고 쿼리를 수행합니다.

### 기본 사용 예제
다음은 FastAPI를 사용하여 간단한 API를 만드는 예제입니다.

```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}
```
이 예제는 FastAPI 애플리케이션을 생성하고 두 개의 엔드포인트를 정의합니다. / 엔드포인트는 "Hello World" 메시지를 반환하며, /items/{item_id} 엔드포인트는 경로 매개변수와 쿼리 매개변수를 처리하여 JSON 응답을 반환합니다.

설치 및 실행
FastAPI를 설치하려면 다음 명령어를 사용합니다.
```
pip install fastapi
pip install "uvicorn[standard]"
```
애플리케이션을 실행하려면 uvicorn을 사용합니다.

uvicorn main:app --reload
여기서 main은 FastAPI 애플리케이션이 정의된 Python 파일의 이름이며, app은 FastAPI 인스턴스입니다. --reload 옵션은 코드 변경 시 자동으로 서버를 재시작하도록 합니다.

## API 사전 작업 및 사용법

faiss를 사용하여 PostgreSQL에 들어있는 이미지들의 벡터화 진행, 벡터 DB에 아이디와 벡터 매핑 후 벡터 DB의 Index를 저장

fastapi로 전달된 이미지 또한 같은 방식으로 벡터화 후 벡터 DB에서 검색 진행
```
   index = faiss.read_index("faiss_index2.index")

   # query_vector는 Input 이미지의 벡터
   D, I = index.search(query_vector,k)
```
I에 Similarity가 높은 순(가장 유사한 이미지)으로 정렬
가장 높은 순에 이미지 k개를 선정해 PostgreSQL에 query를 진행해 이미지의 세부 데이터를 받아오고 API를 반환

연결이 종료되도 백그라운드에서 API가 작동될 수 있도록 nohup을 사용하여 API 서버 실행

```
   nohup uvicorn main2:app --host 0.0.0.0 --port 8005 &
```



