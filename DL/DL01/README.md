# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 금동호
- 리뷰어 : 윤우진


# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 문제에서 요구하는 최종 결과물이 첨부되었는지 확인
        - 중요! 해당 조건을 만족하는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 프로젝트 1 (당뇨병): learning rate 0.001 → 0.1, 반복 1,000 → 5,000 → **MSE 2866.93** (기준 3000 통과)
    - 프로젝트 2 (자전거): month·hour·season·weather one-hot encoding → **RMSE 110.65** (기준 150 통과)
    - 시각화: 실제값-예측값 `scatter` + y = x 기준선 `plot`

- [x]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
    - 해당 코드 블럭을 왜 핵심적이라고 생각하는지 확인
    - 해당 코드 블럭에 doc string/annotation이 달려 있는지 확인
    - 해당 코드의 기능, 존재 이유, 작동 원리 등을 기술했는지 확인
    - 주석을 보고 코드 이해가 잘 되었는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 셀마다 한 줄 주석과 설명 마크다운이 있어 흐름 파악이 쉬움
    - one-hot encoding 이유를 hour 별 출퇴근 패턴으로 설명한 부분이 특히 좋음

- [x]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
    - 문제 원인 및 해결 과정을 잘 기록하였는지 확인
    - 프로젝트 평가 기준에 더해 추가적으로 수행한 나만의 시도, 
    실험이 기록되어 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 좋았던 시도
        - learning rate 7개를 같은 조건(시드 고정)에서 비교
        - minute·second 가 모두 0 인 것을 직접 확인
        - countplot 대신 boxplot·산점도로 EDA 다시 함
        - `casual`·`registered` 제외 판단 정확: 둘의 합이 `count` 라 넣으면 RMSE 0 (**타깃 누수**)
    - 함께 생각해 볼 점 (같은 조건으로 다시 계산한 값)
        - 0.3 이상에서 MSE 가 오른 것은 overshoot 가 아님: train MSE 는 오히려 내려감 (0.1: 2914.7 → 0.7: 2891.9)
        - 0.1 은 5,000번에서 덜 수렴해 test 에서 조금 유리했던 것으로 보임
        - `losses` 를 그래프로 그려 반복 횟수 정하기 권장

- [ ]  **4. 회고를 잘 작성했나요?**
    - 주어진 문제를 해결하는 완성된 코드 내지 프로젝트 결과물에 대해
    배운점과 아쉬운점, 느낀점 등이 기록되어 있는지 확인
    - 전체 코드 실행 플로우를 그래프로 그려서 이해를 돕고 있는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 「결론」은 있으나 배운 점·아쉬운 점 회고와 흐름 그래프는 없음
    - 3번의 시도들을 노트북 끝에 짧게 정리하면 좋은 회고가 될 것 같음

- [x]  **5. 코드가 간결하고 효율적인가요?**
    - 파이썬 스타일 가이드 (PEP8) 를 준수하였는지 확인
    - 코드 중복을 최소화하고 범용적으로 사용할 수 있도록 함수화/모듈화했는지 확인
        - 중요! 잘 작성되었다고 생각되는 부분을 캡쳐해 근거로 첨부

    **리뷰결과**
    - 셀·함수 나눔이 잘 되어 있어 읽기 쉬움
    - `model()` 의 `for` 문 → `X.dot(W) + b` 한 줄로
    - 같은 학습 반복문이 두 번 나옴 → `train()` 함수로 묶기 (아래 코드 개선 1)
    - 오타 "형직으로" → "형식으로"

# 회고(참고 링크 및 코드 개선)

**리뷰어 회고**

- "이 그래프가 맞나?", "이 컬럼이 필요한가?"를 계속 묻는 과정에서 많이 배움
- 덜 수렴한 모델이 test 에서 더 좋게 나올 수 있다는 것을 새로 알게 됨

**참고 링크**

- [numpy.dot](https://numpy.org/doc/stable/reference/generated/numpy.dot.html): `X.dot(W) + b` (코드 개선 1)
- [pandas Series.dt.year](https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.year.html): `datetime` 에서 연도 꺼내기 (코드 개선 2)
- [pandas DataFrame.groupby](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html): 연도별 평균 구하기 (코드 개선 2)

**코드 개선 1. 학습 반복 함수화 (프로젝트 1)**

- 노트북과 같은 결과 (learning rate 0.1 → MSE 2866.93)

```python
def model(X, W, b):
    return X.dot(W) + b


def train(X, y, lr, n_iter=5000, seed=42):
    np.random.seed(seed)
    W, b = np.random.rand(X.shape[1]), np.random.rand()
    losses = []
    for _ in range(n_iter):
        dW, db = gradient(X, W, b, y)
        W, b = W - lr * dW, b - lr * db
        losses.append(loss(X, W, b, y))
    return W, b, losses
```


**코드 개선 2. `year` 다시 넣기 (프로젝트 2)**

- 노트북의 질문 "`year` 가 필요할까?" → 필요함
    - 연평균 대여 수: 2011년 144.2 → 2012년 238.6 (약 1.65배)
    - 값이 2개뿐이어도 선형회귀는 이 차이를 계수 하나로 잡음
- 바꾼 곳은 `features` 에 `'year'` 추가 하나뿐

```python
# 연도별 평균 대여 수
print(train.groupby('year')['count'].mean())
# 2011    144.223349
# 2012    238.560944

features = [
    'year', 'month', 'hour',  # 'year' 추가
    'season', 'holiday', 'workingday',
    'weather', 'temp', 'atemp',
    'humidity', 'windspeed'
]
```

| | RMSE |
|---|---|
| 지금 | 110.65 |
| `year` 추가 | **100.36** |
