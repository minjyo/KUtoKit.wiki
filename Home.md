# Info


## 1. STPA step 1
* Loss(accident) : 시스템 자체에서 잠재적으로 발생 가능한 위험
* Hazard : loss 발생의 원인이 되는 요인들
* Safety constraint : loss가 방지하는 것을 막거나 줄이기 위한 제약 조건들 (<-> hazard)
> ※ System-level과 Component-level 두 종류가 존재함. 첫 번째 단계에서는 System-level에서 분석

> ※ Hazard에는 loss가, safety constraint에는 hazard가 [index]로 덧붙여져 traceability를 보장할 수 있어야 함

> ※ Hazard를 줄임으로써 loss의 발생을 줄일 수 있다는 관점


## 2. STPA step 2
* Control Structure : 시스템을 추상적으로 모델링한 것
* Controller : Control의 주체. Control Algorithm과 Process Model을 포함
* Control Algorithm : Controlled Process를 Control하기 위한 내부 algorithm
* Process Model : Control Action을 제공하기 위해 필요한 정보(variable)
* Controlled Process : Control의 대상
> ※ Safety constraint를 지키기 위한 각 Controller의 responsibility를 정의할 필요가 있음


## 3. STPA step 3
* UCA : Unsafe Control Action
* UCA의 4가지 유형
  * Not providing causes hazard : control action을 제공해야 하는 상황에서 제공하지 않아 위험 발생
  * Providing causes hazard : control action을 제공하지 말아야 하는 상황에서 제공해 위험 발생
  * Too late/too soon/out of order : control action을 제공했으나, 너무 늦게/너무 빨리/잘못된 순서로 제공하여 위험 발생
  * Stopped too soon/Applied too long : control action이 너무 이른 시점에 제공이 종료되어/너무 오랫동안 제공되어 위험 발생
> ※ UCA는 UCA type과 context(control action의 실행 조건)로 작성

> ※ Context는 process model과 대응되는 개념

> ※ UCA는 hazard가 [index]로 덧붙여져 있어 traceability를 보장할 수 있어야 함

## 4. STPA step 4
* Causal factor/scenario : UCA가 발생하는 원인/시나리오
***
Causal factor/scenario의 2가지 유형 : 도출 과정에 따라 구분
1.  왜 UCA가 발생했는지
* Controller의 문제 : control algorithm/process model이 부적절하거나 controller 자체에 결함이 있음
* Feedback의 문제 : sensor/controlled process로부터 받는 정보가 부적절하거나 필요한 정보가 존재하지 않음
2.  왜 control action이 부적절하게 수행되었는지/수행되지 않았는지
* Control path의 문제 : control path를 구성하는 actuator에 결함이 있거나 통신에 문제가 있음
* Controlled process의 문제 : input에 문제가 있거나 controlled process 자체에 문제가 있음
***
> ※ Causal factor/scenario는 UCA가 [index]로 덧붙여져 있어 traceability를 보장할 수 있어야 함

## 결론
Causal factor/scenario -> UCA -> Hazard -> loss 순서대로 되짚어가며 최종적으로 loss를 줄이기 위해 어떤 safety constraint가 필요한지 분석



# KUtoKit에서 지원해야 하는 기능
1. loss, hazard, safety constraint를 사용자가 분석한 후 입력할 수 있고, indexing할 수 있도록 지원
2. control structure를 그릴 수 있는 editor 지원
3. controller에 process model을 추가할 수 있도록 지원 : NuSCR로 작성한 requirement 문서 import 가능
4. context table을 작성할 수 있도록 지원 : MCS import 가능
> MCS : Minimal Cut Set. NuSCR로 작성한 requirement 문서를 NuFTA를 통해 backward analysis한 결과물
5. UCA table을 작성할 수 있도록 지원 : context 포함
6. (가능하다면) causal factor/scenario를 작성할 수 있고, indexing할 수 있도록 지원