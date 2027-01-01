# 시각화 기법 사전

각 행의 기법은 대안 또는 조합 후보다. 시간에 따라 달라지는 부분이 학습에 중요하면 정적 표현에 움직임을 더한다. 아래 영문은 공개 자료 검색에도 쓸 수 있다.

| 관찰할 대상 | 기법과 검색어 | 구별 기준 |
|---|---|---|
| 가려진 부품 | 절개도 Cutaway View, 반투명 표현 Ghosting, 투시 표현 X-ray View | 외형 일부를 걷어 낼지, 외형과 내부를 겹쳐 볼지 정한다 |
| 절단 위치 | 단면도 Cross-sectional View, 연속 단면 Serial Sections, 체적 렌더링 Volume Rendering | 한 평면, 여러 평면, 공간 전체의 값 분포를 구별한다 |
| 부품과 층 | 분해도 Exploded View, 계층별 분리도 Layered Diagram | 부품의 결합 위치 또는 층의 순서를 보인다 |
| 외형과 세부 | 등각투영도 Isometric View, 다중 시점도 Multiview Drawing, 부분 확대도 Detail View, 주석 일러스트 Annotated Illustration | 전체 위치와 국소 특징을 연결한다 |
| 정보 전개 | 모션 그래픽 Motion Graphics, 모션 인포그래픽 Animated Infographic | 그래픽의 이동으로 관계를 보여 주거나 수치와 정보의 변화를 설명한다 |
| 내부 동작 | 절개 애니메이션 Cutaway Animation, 단면 애니메이션 Cross-section Animation, 분해·조립 애니메이션 Exploded View Animation | 작동 중인 내부, 절단면의 변화, 부품 결합을 구별한다 |
| 움직임과 경로 | 운동학 애니메이션 Kinematic Animation, 궤적 Trajectory Visualization, 잔상 Onion Skinning | 부품의 제약, 이동 경로, 이전 위치를 구별한다 |
| 시간의 차이 | 단계별 연속 그림 Sequential Illustration, 시간 압축 Time-lapse, 슬로 모션 Slow Motion, 프레임별 탐색 Frame-by-frame Playback | 나란히 비교하거나 관찰 속도를 조절한다 |
| 방향과 힘 | 벡터장 Vector Field, 장선 Field Lines, 자유물체도 Free-body Diagram | 공간의 방향·크기와 특정 물체에 작용하는 힘을 구분한다 |
| 유동 | 유선 Streamlines, 입자 추적 Particle Tracing | 한 시점의 방향과 시간에 따른 입자 경로를 구별한다 |
| 값의 공간 분포 | 열지도 Heatmap, 등치선 Contour Plot | 밀도 차이 또는 같은 값의 경계를 읽는다 |
| 진동과 상태 | 파동 애니메이션 Wave Animation, 위상 공간도 Phase Portrait, 광선도 Ray Diagram, 에너지 준위도 Energy Level Diagram | 전파, 상태의 궤적, 빛의 경로, 에너지 전이를 구분한다 |
| 추상 개념 | 시각적 모델링 Visual Modeling, 도식화 Schematization, 시각적 구체화 Visual Concretization | 개념과 기호의 대응 및 모델의 한계를 설명한다 |
| 개념 관계 | 개념도 Concept Map, 마인드맵 Mind Map, 벤 다이어그램 Venn Diagram | 의미 관계, 주제 확장, 집합의 중첩을 구분한다 |
| 시스템 연결 | 의존성 그래프 Dependency Graph, 네트워크 그래프 Network Graph, 인과 순환도 Causal Loop Diagram | 선행 조건, 연결, 피드백을 구분한다 |
| 절차와 역할 | 스윔레인 Swimlane Diagram, 시퀀스 도식 Sequence Diagram, 데이터 흐름도 Data Flow Diagram | 책임, 메시지 순서, 데이터 이동을 구분한다 |
| 조건과 시간 | 의사결정 트리 Decision Tree, 상태 전이도 State Transition Diagram, 타이밍 도식 Timing Diagram | 조건 분기, 상태 변화, 신호의 시간 대응을 구분한다 |
| 크기와 추세 | 막대그래프 Bar Chart, 선 그래프 Line Chart, 범프 차트 Bump Chart, 폭포 차트 Waterfall Chart | 크기, 추세, 순위, 누적 증감을 구분한다 |
| 분포와 관계 | 산점도 Scatter Plot, 히스토그램 Histogram, 상자그림 Box Plot, 바이올린 플롯 Violin Plot | 두 변수 관계, 구간 빈도, 사분위수, 분포 형태를 구분한다 |
| 구성과 분배 | 누적 영역 그래프 Stacked Area Chart, 트리맵 Treemap, 생키 다이어그램 Sankey Diagram | 시간에 따른 구성, 계층별 비중, 이동량을 구분한다 |
| 비교와 해석 | 소형 다중 그래프 Small Multiples, 불확실성 구간 Uncertainty Band, 단계별 공개 Progressive Reveal | 같은 축의 비교, 추정 범위, 정보 공개 순서를 설계한다 |
| 조건 실험 | 시뮬레이션 Interactive Simulation, 매개변수 슬라이더 Parameter Slider, 직접 조작 Direct Manipulation, 가상 실험 Virtual Experiment, 예측 후 확인 Predict–Observe | 바꿀 변수와 고정할 조건을 정한다 |
| 실행 탐색 | 단계별 실행 Step-through Visualization, 시간축 탐색 Timeline Scrubbing | 한 번의 연산 또는 원하는 시점으로 이동한다 |
| 공간 탐색 | 레이어 전환 Layer Toggle, 시점 회전 Interactive 3D Rotation, 절단면 이동 Interactive Slicing | 가려진 구조를 선택적으로 드러낸다 |
| 연동 비교 | 전후 비교 슬라이더 Before/After Slider, 병렬 비교 Side-by-side Comparison, 동기화된 다중 화면 Coordinated Multiple Views, 연동 강조 Linked Highlighting | 같은 대상이나 조건을 두 표현에서 추적한다 |
