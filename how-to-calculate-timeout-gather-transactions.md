## Background
The `SEBAK` system should have an average block confirmation time of 5 seconds (configurable). Because the BOScoin blockchain has to issue a certain amount of coins periodically according to the white paper, such as the Bitcoin blockchain, and the criterion is block height. Therefore, if the average time for confirming a block is not constant, then the coin issuance is not constant so various problems arise.

### Solution
`SEBAK`은 평균 블록 컨펌 시간을 일정하게 만들기 위해서 합의가 이뤄진 직후 TIMEOUT_GATHER_TX 만큼 시간이 지난 후에 블록을 컨펌하고 저장한다.

### TIMEOUT_GATHER_TX
예를 들어 간단하게 설명하자면, 시스템이 5초의 블록 컨펌 시간을 가져야한다고 할 때, 지금까지 블록 생성 시간의 평균이 5초보다 길면 이 변수를 최대한 작게 해서 이번 블록 생성 시간을 줄이고, 5초보다 짧으면 이 변수를 길게 해서 이번 블록 생성 시간을 늘리는 것이다.
세세한 부분을 알고싶지 않다면 다음은 건너 뛰어도 좋다.
이 변수는 다음의 네 가지 feature로 계산된다.
* Goal(G): 목표 평균 블록 생성 시간.
* Average(A): 특정 시작점 부터 지금까지의 평균 블록 생성 시간. 1일 단위로 평균 블록 생성 시간을 맞춘다면, 특정 시작점은 1일 동안 쌓이는 block height(60(sec) * 60(min) * 24(hour) / 5(G) == 17280)로 나눈 나머지가 0이 되는 블록이 제안된 시각일 것이다(ex. 이번 합의된 블록 height가 17300이라면, 17280번째 블록이 제안된 시각).
* Start(S): 이번 블록이 제안된 시각.
* Delta(D): 평균 블록 생성 시간을 맞추기 위해 사용하는 시간 범위.

TIMEOUT_GATHER_TX = (G - D)(now() - S)
예를 들어, G == 5sec, A == 7sec, now() - S == 3sec 이라면, 

### TIMEOUT_GATHER_TRANSACTIONS
