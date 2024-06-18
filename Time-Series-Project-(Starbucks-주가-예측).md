### Time Series(시계열 데이터 프로젝트)
- yfinance를 사용하여 Starbucks의 주식 데이터를 가져온 뒤, 향후 주가를 예측해보고자 한다.

### 데이터 분석
#### 1. 데이터 불러오기  
- 변동폭이 상대적으로 적은 금 데이터와 비교해보기 위해 SBUX와 GLD 종목을 함께 불러왔다.
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/75b72c0c-2865-4177-92e8-a49edd9184e4" width="600px">  

#### 2. 불러온 데이터 시각화
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/4c9aeaf5-080b-45fc-b33f-e2f1f6fe86ec" width="600px">  

#### 2-1. 차분한 뒤, 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/348683a3-191d-4ff1-8fde-671248294a41" width="600px"> 
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/337f78a0-a0dc-4016-98d5-088f814106d6" width="400px">

#### 결과
- 차분한 뒤, 변화값을 시각화해보았다.   
- 분산이 일정한 금에 비해 스타벅스의 분산이 조금 더 퍼져있는 것으로 보아 안정성이 조금 낮다는 것을 확인할 수 있었다.  
- 금에 비해 스타벅스의 변동율이 더 높다는 것을 바그래프을 통해서도 확인하였다.

#### 3. 수익률 계산
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/e2d33982-d8f8-4df7-8398-8e689dcbd942" width="600px"> 

- 현재 시점에서 다음날을 통해 현재의 수익률을 계산하기 위해 shift를 사용, 계산하기 편하게 수를 낮춰주며 정규분포에 가까운 형태를 띄게해주는 log를 취하였다.

#### 3-1. 수익률 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/1bb162f7-681d-4503-9e67-304f3e96307d" width="600px">

- 금과 스타벅스의 일간 수익률의 차이를 보았을 때,  
수익률이 일정한 금에 비해 스타벅스는 2020년 상반기와 2024년 중반기에 큰 차이가 나타남을 볼 수 있었다. 

#### 3-2. 연간 수익률 확인  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/890f50f7-bd68-44c4-a46f-7889d7de6801" width="200px">  

- 연간 영업일인 252일을 기준으로 수익률을 내보았을 때, 평균값에 큰 차이는 없었지만 스타벅스보다 0.01정도 더 높은 수치를 보였다.

#### 4. 공분산성 확인  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/b43447ad-46d3-486d-b916-eafdd7f02107" width="200px">  

#### 결과
- 금과 스타벅스의 상관관계를 파악하기 위해 둘의 다중 공산성을 확인해보았다.  
수치가 낮은 것으로 보아 둘은 독립적이며 큰 상관관계는 없음을 확인할 수 있었다.

#### 5. 각 종복의 분포 확인(정규 분포를 띄는지)
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/b13da275-55e1-416c-89a5-55346ce1bc1a" width="600px">   

#### 결과
- 로그를 취하기 전(1열)과 후(2열)의 그래프이다.  
확실히 로그를 취한 후의 분포가 상대적으로 정규분포 형태를 띄고 있다. 로그를 취해서 분포를 맞춰주는 것이 좋다는 것을 확인했다.

#### 6. 일간 수익률 / 월간 수익률 시각화  
- 일간 수익률  
 <img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/f2585eaf-2c4d-49e9-b4d6-5b007ccccced" width="600px">  

- 그래프
 <img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/7f45344a-c43f-44a8-bdf3-349d69f1f1a8" width="600px">    

- 월간 수익률
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/9efc895d-f00c-40f5-8b45-c9a81bd4b870" width="600px">  

- 그래프  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/922bc528-4599-4826-8b87-002a0ff8894b" width="600px">    

#### 결과
- cumsum을 사용해 일자별로 수익률을 누적한 값으로 일간 및 월간 수익률 그래프를 시각화해 보았다.  
- 일자별 과정 중 가장 마지막 값을 사용하기 위해 last를 사용하여 월간 수익률을 나타냈으며, 확실히 조금 더 스무딩된 것을 볼 수 있었다.  

> 2020년에 확 낮아졌다가 2021년 중반까지 최고치로 증가하였다.  
> 이는 코로나19 영향으로 인해 수익이 감소하였었으나, 배달과 테이크아웃 비중을 늘리며 차차 회복했으며,  
> 백신이 나온 이후 회복을 하여 좋은 매출을 기록한 것으로 보인다.  
> 2024년 상반기에는 갑작스런 하락을 볼 수 있었는데, 이는 중동 전쟁이후 친이스라엘 기업으로 분류되며 불매운동이 진행된 탓으로 보인다.  
> 아래는 실제 기사 내용이다.

- 코로나19로 인한 매출 감소에 대한 기사  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/42417699-c2cf-4ba6-8c3c-b3e7fb21d5a3" width="600px">
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/22415f5c-c779-4aeb-a49b-d483f51bb001" width="600px">
<br><br>

- 회복하는 과정의 기사  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/f5598cd3-f5d2-4362-beee-de4ba8ef7e14" width="600px">
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/0f89c05c-d911-4bfc-af71-2ff909628214" width="600px">
<br><br>  

- 2024년 상반기 매출 감소에 대한 기사   
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/542c0430-a697-4188-8b41-a09d57f8c415" width="600px">  
<br>
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/bfef8925-6dc5-45c8-8a64-461a83985185" width="600px">

#### 7. SBUX 주가의 이동 평균 시각화  
- 20일 단위로 최소값, 평균값, 최대값 구하기  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/2a285e2f-891f-45b6-92bb-4663e6d4df27" width="600px">  

- 해당 이동 평균값 시각화하기  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/81b3f804-f742-43aa-ae5d-e18786a7d31b" width="600px">  

- 차분한 뒤 시각화하기
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/5e1055d8-1a3e-4d35-ad8c-5142c3fb4f88" width="600px">  

#### 결과  
- <상단 그래프>  
SBUX 주가의 20일 이동 평균을 bias에 민감하지 않도록 평균값을 사용하여 시각화하였다.   
2023년 11월에는 실제 주가가 이동 평균보다 높은 것으로 보아 상승세를 나타냈으며, 2024년 5월에는 실제 주가가 이동 평균보다 낮은 수치를 보이는 것으로 보아 하락세를 나타냄을 확인했다.    
- <하단 그래프>  
주가의 일간 변화를 나타내는 차분값(diff)을 보여주는 그래프이다.  
이를 통해 변동량이 큰 2023년 11월과 2024년 5월에 초점을 맞추어 보았다.  
2023년 11월에는 변동량이 양수 값을 보였다. 이는 주가가 전날보다 큰 폭으로 상승했음을 보여준다.  
2024년 5월에는 변동량이 음수 값을 보였으며, 이는 주가가 전날보다 큰 폭으로 하락했음을 보여준다.

#### 8. SMA 이용하여 단기/장기 이동 평균 그래프 시각화  
- 1달 영업일을 21일로 가정, 1년 영업일을 252일로 가정
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/26546a44-142e-42f0-98d2-5adc36a2d9e2" width="600px">  

- 골든 크로스와 데드 크로스가 표시된 시각화 그래프  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/ec8f2d79-d000-438a-ae2e-18057d7abd46" width="600px">  

#### 결과
- 일정 기간동안의 가격의 평균을 나타내는 보조지표인 SMA(Simple Moving Average)을 이용하여 단기(21일)와 장기(252일) 이동 평균 그래프를 시각화하였다.  
해당 그래프가 교차하는 지점을 통해 골든 크로스 인지, 데드 크로스 인지를 확인할 수 있었다.  
> [마지막 그래프의 빨간선 하단 시기]  
> 단기 이동 평균선(SMA1)이 장기 이동 평균선(SMA2)을 위에서 아래로 교차할 때 발생하는 데드 크로스 시기에 주식을 사고,  

> [마지막 그래프의 빨간선 상단 시기]  
> 단기 이동 평균선(SMA1)이 장기 이동 평균선(SMA2)을 아래에서 위로 교차할 때 발생하는 골든 크로스 시기에 이를 팔아야한다.   


---

### 예측 진행  
- 최근 1년의 데이터만 가져와서 예측을 진행해보고자 한다.

#### 1. train, test 나누기
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/02c4404c-c4a6-4e51-8ebb-f5113cbb8da6" width="600px">  

- 전체 그래프 확인
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/64a716b8-2ed7-4713-a859-eeac4fd2075d" width="400px">  

#### 2. acf, pacf 사용하여 전처리 진행
- 차분하기 전 acf와 pacf 그래프 확인  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/1f26aeaa-6ad9-4e34-b7fd-724e90802648" width="700px">  

> acf그래프를 통해 비정상 데이터임을 확인했으며, 차분을 한뒤 정상성을 띄는지 pacf 그래프를 확인해보고자 한다.  

- 1차 자분 후 pacf 그래프
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/5e681364-8ec7-4d70-b970-b30222b3351b" width="500px">  

#### 결과
- 차분한 뒤의 그래프가 첫번째 이후로 급격히 0에 수렴하며,  
대부분의 수치가 범위내에 들어가는 것으로 보아 1차 차분 후에 분포가 일정하며 정상성을 보인다는 것을 확인할 수 있었다. 

#### 3. ARIMA 모델을 사용한 모델 평가(acf, pacf를 통해 찾은 차분회수 이용)     
- 1차 차분 후, 정상성을 띄는 것을 확인했으므로 d=1로 두고 fit과 예측을 진행했다.
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/dad6db90-0e08-4fcd-bcc7-a3d1edc53cae" width="600px">  

- 예측 그래프 시각화
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/3b0ea663-67f1-4e98-a356-c9228bd7685f" width="600px">  

- order의 파라미터 바꾸면서 mse와 msle 확인
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/ceccb237-5c34-4c90-a40e-5e37d5890617" width="300px">  

#### 결과  
- order=(4, 1, 21) 일때가 가장 낮은 손실값을 보였으며, 이 모델이 가장 좋은 모델이라고 판단된다.  
> p=4: 현재 시점의 데이터가 이전 4개의 시차 데이터에 의존한다. 즉, 이전 시점의 값이 현재 값에 영향을 미친다.    
> d=1: 1차 차분을 수행하여 데이터의 정상성을 유지합니다.  
> q=21: 21차 이동 평균 항을 포함하여 이전 21개의 오차 항이 현재 값에 영향을 미친다.

#### 4. ARIMA 모델을 사용한 모델 평가(ndiff를 통해 찾은 차분회수 이용)  
- 적절한 차분회수 찾기  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/8ff0392c-0530-46b9-807f-95ebd05a0c8b" width="600px">  

- 찾은 차분회수(1)를 auto_arima에 적용하고 best model 찾기 
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/906d9c0a-740c-43ca-8a2f-bceededfe8a9" width="600px">  

- best model로 fit 진행 후, summary 확인
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/308ae3ed-4bb9-441f-b120-8e52d7d4d82b" width="600px">  

#### summary 결과 분석
- Prob(Q), 융-박스 검정 통계량  
  > 0.64로 0.05 이상의 값을 가진다.  
  > 이 데이터는 서로 독립이고 동일한 분포를 따른다고 할 수 있다.  
- Prob(H), 이분산성 검정 통계량  
  > 0.71로 0.05 이상의 값을 가진다.  
  > 이 데이터는 잔차의 분산이 일정하다고 할 수 있다.  
  > Low risk-low return 상품으로 보인다.  
- Prob(JB), 자크-베라 검정 통계량  
  > 0으로 0.05이하의 값을 가진다.  
  > 이 데이터는 평균과 분산이 일정하지 않다는 것을 알 수 있다.  
  > 일정부분의 잔차가 큰 것으로 보인다.  
- Skew, 왜도/쏠린정도  
  > 1.84로 0에 가까운 정도를 보인다.  
  > 일정 부분에 쏠리지 않은 데이터임을 알 수 있다.  
- Kurtosis, 첨도/뾰족한 정도  
  > 14.32로 3보다 큰 값을 가진다.  
  > 몇 부분의 수익률이 매우 높거나 낮은 곳이 있을 것으로 보인다.   

- 위의 summary에 관한 시각화 진행
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/eb237a05-d66d-4f43-b5d0-1ab937cd876d" width="600px">  

#### 그래프 분석
- 잔차 그래프: 90일 이전 시점에 잔차의 분산이 확 오른 부분이 있지만, 대부분 일정한 분산을 지니고 있다.
- 정규 분포 그래프에 비해서 현재 데이터가 더 첨도가 높다.
- Noraml Q-Q plot 그래프를 살펴보면, fat-tail이 나타나는 부분은 크게 없는 것으로 보인다.  
  > 현재 모델의 분포 그래프와 정규 분포 그래프를 비교해보면, 왼편과 오른편에서 현재 모델과 정규 분포 그래프의 모델의 차이가 별로 없어서로 보인다.
- 자기상관 그래프를 보면, 첫번째 이후 급격히 0에 가까워지며, 범위에서 벗어나는 부분이 거의 없는 것을 볼 수 있다.  
  > 해당 그래프를 통해 현재 모델은 정상성을 띄고 있는 모델임을 알 수 있다.  

- y_test 주기로 예측 진행  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/3bf79131-8adc-48fd-9a24-fd19bfec3f40" width="150px">  
<br><br>

- 신뢰구간과 예측값 확인  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/7b40a264-c634-4fa7-9d54-4f6b92bd6c6e" width="600px">  

> 모두 같은 수치만 예측하는 것을 확인했다.  
> 이는, 신뢰구간의 평균값이 예측값으로 나오기 때문이였으며, 한 스텝씩 가야만 예측이 매일 다르게 진행될 수 있으므로  
> predict한 것을 리턴하여 해당 값으로 다시 업데이트를 하여 예측하는 모델 학습을 진행했다.    

<br>

- 한 스텝씩 예측하는 함수  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/86bce72f-cc02-4e43-a4b4-a91453c9998b" width="400px">  

- 예측 그래프 시각화
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/a7b14840-51b1-4b27-8d78-82e1b1122c15" width="600px">  

- MAPE 결과값 : 1.3606%  

#### 결과  
- 예측한 값과 실제 값 사이의 평균 절대 백분율 오차(MAPE)가 1.3606%이다.  
- 이는 평균적으로 예측 값이 실제 값의 1.3606% 정도 벗어난다는 것을 의미한다.  
- 해당 모델은 예측을 잘 수행하였지만, 실제 데이터와 모델의 예측값을 비교하여 잔차를 파악하는 모델로, 실제 예측을 한다기 보다는 모델 평가 정도에 불가하다.  
- 따라서 prophet을 사용해서 딥러닝을 진행한 모델로 실제 예측을 진행해보고자 한다.

---

### 딥러닝 진행 (Prophet 이용)

#### 1. 2018-01-01 이후의 데이터 불러온 뒤, Date컬럼 -> ds / SBUX컬럼 -> y로 변경  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/08ffe72f-dcf6-4032-a6a4-1f4bfad01c24" width="600px">  

#### 2. 앞에서부터 80% 가져와서 훈련데이터 프레임으로 만들고, make_future_dataframe 메소드 이용하여 미래 예측  

<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/d7ee39f7-1bb4-46cc-bd89-0928f21640c0" width="600px"><br>  

- 오늘 주가와 예측한 주가 일치 정도 확인해보기
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/5242c9aa-e4f7-4322-ace9-1351e0f1f3b7" width="400px"> 
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/a7fdca45-29aa-40ef-9ae4-37d0725a2b21" width="300px"> 

> 예측값: 79.2, 실제값: 79.6으로 비슷하게 예측한 것을 확인했다.

#### 3. 파라미터들을 설정하고, 각 요소들의 모든 조합을 이용해 모델 교차검증을 진행한다.  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/ab06561e-d7e7-47b5-8a31-5d5e263e39db" width="600px">  

- mape 수치로 정렬하여 해당 파라미터들을 확인   
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/0c40072d-fca0-43de-942c-6dab45e99cde" width="600px">  

- mape 수치가 가장 낮은 첫번째 파라미터들을 이용해 예측 진행  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/f688f35c-1ecf-4c96-bb03-3197ed747d95" width="600px"> 

#### 4. 예측된 결과로 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/67b8368d-19bf-4fbf-bb57-06b52923ebb9" width="800px">

- 신뢰 구간까지 함께 보기  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/cfe64f50-0e9b-4281-bc60-db54ea99f02d" width="800px">

-  plot_components() 메소드를 통한 추세 그래프 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/775a3eef-089d-4270-908f-2d1539412b3f" width="800px">  

-  plot_components() 메소드를 통한 연간 계절성 그래프 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/797d5ef7-96ac-406c-84f4-ee8816e7c921" width="800px">  

-  plot_components() 메소드를 통한 주간 계절성 그래프 시각화  
<img src="https://github.com/SOYOUNGdev/project_deep_learning/assets/115638411/9c919636-f66f-4d57-90da-811fee76d70c" width="800px"> 

### 📍 예측 결과 분석
- 2018년부터 현재까지의 스타벅스 주식을 통해 향후 1년간의 주가를 예측해보았다.
- 코로나19로 인해 갑작스럽게 감소했던 2020년 상반기와 중동전쟁으로 인한 불매 운동으로 갑작스레 감소한 최근 2024년 상반기를 제외하고는
  대부분 신뢰구간안에 실제값이 들어가 있는 모델이 학습되었다.
- 해당 모델로 향후 1년의 주가를 예측해보니, 조금의 상승과 하강을 반복하지만 전체적으로는 소폭 감소하는 것으로 나타났다.
- Prophet 모델의 예측 결과를 구성하는 여러 요소들을 시각화하는 기능을 제공하는 plot_components() 메소드를 통해 추세(Trend), 연간 계절적 패턴(Yearly Seasonality), 주간 계절적 패턴(Weekly Seasonality)을 시각화하였다.
  > 시각화 그래프를 분석한 결과, 전체적으로 별 다른 추세를 나타나는 데이터가 아니며, 우연 변동 시계열임을 확인할 수 있었으며  
  > 향후 1년의 주가는 소폭 하락할 것이라 예상되지만 7월의 어느 수요일에 사고 12월의 어느 토요일에 파는 것이 가장 희망이 있어보인다. 