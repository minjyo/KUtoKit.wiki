# Info

loss: 시스템 자체에서 잠재적으로 발생 가능한 위험
hazard: loss의 원인이 되는 요인들
constraint: loss를 방지하기 위한 사항들 (<-> hazard)

ts, fsm, sdt 각각을 variable로 생각. 얘네들은 무조건 들어감. 그에 들어가는 input들을 거르거나 간략화 해야함. 

NuSCR에서 컨트롤러가 정하는 output 이 control action (f_LO_SGI_LEVEL_Trip_Out, f_LO_SGI_LEVEL_PTrip_Out)

mcs은 process model로 구성되어야함. control action이 되는 output이 되기까지에 필요한 노드들이 process model의 변수가 됨 (p.14)

NuSCR의 abstraction 필요 -> control action이 되는 output만 뽑고, 그와 관련된 노드들만 봐야함 (p.19)

특정 값(ex trip_out)이 true가 되도록 NuFTA 이용하여 나온 MCS로 context table 생성
