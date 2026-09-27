<details>
<summary> <b> [9/9] 1차 회의 (Ideation) </b> </summary>

* [ideas for 소개원실](https://docs.google.com/document/d/17-QxB9OyPhM305Ng9INxEJYLYFXk76xVXviChqx6Weo/edit?tab=t.0)

* [Weak 2-2. Team Exercise 1 - Team 8](https://docs.google.com/spreadsheets/d/1Or4gNECHDzuyJYFmu272TR_VdilnZyGizV7VcpcdN-c/edit?usp=sharing)

* [배리어프리 앱 개발 (idea suggestion)](https://docs.google.com/document/u/4/d/1DDjLB8M_OqpCpUT5N7cUzlqXLAGITBvuBsRy1lRuE10/edit?tab=t.0#heading=h.5nh4pw87jkv)
</details>
<details>
<summary> <b> [9/16] 2차 회의 (Kickoff) </b> </summary>

### 아이디어 관련 자료들
> 
> [기트사 5월23일 미팅.pdf](attachment:53f8e345-06c7-4cb7-8145-6f9552a0e86f:%E1%84%80%E1%85%B5%E1%84%90%E1%85%B3%E1%84%89%E1%85%A1_5%E1%84%8B%E1%85%AF%E1%86%AF23%E1%84%8B%E1%85%B5%E1%86%AF_%E1%84%86%E1%85%B5%E1%84%90%E1%85%B5%E1%86%BC.pdf)
> 
> [박세은_기트사 기말 발표 리서치.pdf](attachment:287f6331-b9a8-4c6d-84f7-7926b4e2ab55:%E1%84%87%E1%85%A1%E1%86%A8%E1%84%89%E1%85%A6%E1%84%8B%E1%85%B3%E1%86%AB_%E1%84%80%E1%85%B5%E1%84%90%E1%85%B3%E1%84%89%E1%85%A1_%E1%84%80%E1%85%B5%E1%84%86%E1%85%A1%E1%86%AF_%E1%84%87%E1%85%A1%E1%86%AF%E1%84%91%E1%85%AD_%E1%84%85%E1%85%B5%E1%84%89%E1%85%A5%E1%84%8E%E1%85%B5.pdf)
> 

## 안건

### **아이디어 관련**

- **risk factor evaluation : ~1st iteration**
    - **80%+ accuracy** : meal-checkin과 after-meal review에 대해서만 risk 탐지 때 측정 (추천 관련 기능들은 이후 사용자 데이터 만족도 조사 같은 것으로 분석)
        - 실제 부모가 찍을만한 환경에서도 그 학습 데이터셋 기반의 inference가 잘 작동하는지 파악해야.
    - **학습 데이터셋** 있는지 확인 - `{사진 - 메뉴 이름, 재료, 영양소, 양}` , `{먹기 전 - 먹기 후}`
    - AI 성능 확인
        - finetuning 이전의 LLM이 얼마나 잘 할 수 있는지 파악 (모델 비교 → 가장 잘하는 모델 골라서 학습 시작)
        - 오픈소스 LLM이 사진을 토대로 메뉴, 재료, 영양소, 중량 같은 것을 잘 내뱉어줄 수 있는지 파악해보기
            
            > → pretrained 오픈소스  llm 모델 (가급적이면 무료인거) 학습(fine-tuning)시키고 서버에 endpoint 형태로 노출시키기 (llama, deepseek 등등)
            → 하는 김에 상용 LLM 모델의 성능은 어떤지도 확인해보기
            > 
            
            → finetuning 이전 모델 성능 검증이 잘 되면 학습은 iteration 2로 넘겨도 될듯
            
        - **사용자 데이터를 바탕으로 LLM 예측 성능 향상  (personalization ) 을 위한 loop 구현**이 가능할지 조사
            
            → llm 성능이 그다지 좋지 않은것으로 나온다면 (음식 사진 분석 등 비교적 간단한 task에 대해) ML 모델 이용도 고려해보기
            
    - **앱 테스터 분들을 미리 컨택해보기**
        - 가능하다면 문제상황이나 느끼는 점에 대한 유저 인터뷰 진행
        - 데이터수집에도 도움받을 수 있으면 좋을 듯
        - 이후에 테스터 늦게 구하지 말고 미리미리 연락관계 구축해두기
- **risk 중재 방안**
    - 사비로/or 비용 지원받아서 gpt mini 등 저렴한 api endpoint 쓰자
- **목표**
    - 실제 자폐 아동을 돌보는 부모님들이 사용한 데이터까지 수집
        - 빨리 앱을 사용 가능한 형태로 만들어서 / 사용자 수집 및 컨택
    - 구글플레이스토어로 만족할지 ~~아니면 앱스토어까지 할지?~~
        
        **→ 일단 구글플레이스토어만 ! (iOS는 여력 된다면 …)**
        
        - 부모님들이 iOS 많이 쓸 것 같긴 한데, 배포 심사까지 오래 걸릴까봐 걱정
            - → TestFlight로 보완은 가능
        - 해찬의 안드로이드 개발 경험 → 안드로이드에 강점 있음.
        

### **아이디어 scope - 어디까지 구현할지**

- **AI 모델의 목표**
    - 공통 - 꼭 온디바이스AI여야 할 필요 없을 것 같고, 성능을 우선하자.
        
        → pretrained 오픈소스  llm 모델 (가급적이면 무료인거) 학습(fine-tuning)시키고 서버에 endpoint 형태로 노출시키기 (llama, deepseek 등등)
        
    1. **meal-checkin :**  식사 사진 토대로 음식 양, 식재료, 메뉴, 영양성분 분석
    2. **after-meal review :** 식사 후의 사진 토대로 각 메뉴별 섭취 여부 및 섭취량 측정 (eaten / tasted / untouched / unclear 네개 중 하나로 분류)
    3. **recommendation** :  1,2 결과 및 사전 설문 데이터 등을 바탕으로 이후 식재료 추천으로 이어진다
    4. **weekly report** : 일주일동안의 식단 데이터 분석 결과(영양소 분석 등)를 정리해서 식재료를 넣어서 메뉴 추천으로 이어진다.
- **아이 개인에게 맞춰진 식단을 생성하는 것**
    - **분석을 위한 2가지 축** : 식재료의 식감(미각, 촉각), 음식의 색깔(시각)
    - **input** : 미리 설문으로 수집한 아이의 식습관 취향, 매 식사 때 수집하는 아이의 식사 사진 (식사 전, 식사 후 pair)
        - ex. 브로콜리 섭취량 부족 → 왜 불호인가요?(온도? 식감? 색깔?)
        - ex. 샌드위치 → 영양소 분석 → 균형 있는 식단 추천
- **Weekly Report**
    - 영양소 분석
    - ex. 다음에는 당근 주세요, 브로콜리 안 좋아하니 주지 마세요.
    - ⇒ After meal recommendation보다 좀 더 정밀해진

### **대략적인 타임라인**

- **iteration 날짜가 ~10/9**
    - **sprint 1** : 9/16 ~ 9/22
        - **risk 감지 관련**
            - testing 관련 수행한다면 내용 기록
        - project proposal 1차
    - **sprint 2** : 9/23 ~ 9/29
        - risk 감지 (이어서)
            - testing 관련 수행한다면 내용 넣기
        - project proposal 2차
        - 피그마 등으로 디자인
    - **sprint 3** : 9/30 ~ 10/6
        - 세부 requiremet specification 문서
        - working prototype
        - AI collaboration report
    - **buffer** : 10/7 ~ 10/9
- **업무분배 필요한 task**
    - **Risk 감지 관련**
        - **학습 데이터셋** 있는지 확인 - `{사진 - 메뉴 이름, 재료, 영양소, 양}` , `{먹기 전 - 먹기 후}`
        - AI 성능 확인
        - **앱 테스터 분들을 미리 컨택해보기**
    - Project Proposal 작성
    - User flow 문서 바탕으로 대충 디자인 초안 피그마로 짜보기
    - 교수/조교님 요청:
        - 오픈소스 llm 모델 (tbd긴 하지만) gpu 서버 지원 가능한지
    - **Iteration Deliverable (~10/9)**
        - project schedule
        - requirement specification
            - 기획서
        - design documentation
        - testing documentation
        - AI collaboration report
        - working prototype
        
        → 작성 및 제출
        
- [업무 분배](https://app.notion.com/p/3dd582b3bbeb80e4b979d7db1d942e90?pvs=21)
    
    업무 분배
    
- **필요한 팀 협업 규칙?**
    - 회의 말고 정기 스크럼이 따로 필요할지
        - **카톡으로 정기 스크럼 :** 토요일→일요일 00:00
            - 수시로 공유할 것 있으면 공유하되, 이때는 꼭 한다
- **project proposal 1차 작성**
    
    [Proposal / 기획서](https://app.notion.com/p/Proposal-3d6582b3bbeb80679200c0ded5203d79?pvs=21)

</details>
<details>
<summary><b>[9/21] 2.5차 중간점검</b></summary>

### 안건

- 어떤 방식으로 개발을 진행할지 / 개발 관련 협업 규칙
- 사용할 협업 툴?
    - Iteration 스케쥴 + TODO 공용 캘린더에 관리하면 좋을듯 ? 노션 캘린더 DB같은거 만들어도 괜찮을까요 아님 구글캘린더같은거 하나 만들까요
    - effort tracking을 위한 tool

### 진행상황

- 진행 경과
    - 도연
        - **앱 테스터분들 미리 컨택 (원래 마감기한대로 ~9/22)**
            - 어디서 컨택할 수 있을지 (창구)
                - 네이버 카페
                    - 규칙이 빡빡해서 뚫기는 어렵다
                    - 카페지기에게 다이렉트로 연락하는 방법이 있음
                        
                        → 연락해보면 좋을 듯
                        
                - reddit (r/autism, r/adultautism, r/autism_parenting, r/autisimparent) → 컨택해서 zoom call 진행
                    - 누구를 몇 명 컨택할지 기준?
        - **관련 네이버 카페에 자폐 아동 식이요법 관련 더 구체적인 상황 검색 (원래 마감기한대로 ~9/22)**
            
            [luna’s research - 우리가 생각한것보다 더 체계적이다 ](https://app.notion.com/p/luna-s-research-3de582b3bbeb80c1ab51d8d7744b8785?pvs=21)
            
            → 더 노션에 정리 필요
            
        - **figma ui 디자인 (sprint 2 — ~9/29)**
    
    - 재민 **(~9/23 17:00 | 중량 및 메뉴 예측 / 재료, 영양소 분석 - 가능한대로 시작)**
        - 일단 상용 LLM부터 먼저 시도해보는 중
            - 음식 저울로 재고 측정된 중량과 얼마나 일치하는지 측정해보는 중
                - ChatGPT / Gemini / Claude / Kimi-K3 / Qwen 계열
                    
                    (상용 3가지, 오픈소스 3가지)
                    
            - chatgpt 프론티어 모델 사용 결과 (탐색적 시도)
                - 같은 사진을 물어볼때마다 output에서 중량 오차가 있다,
                    - +- 70g 정도 (gpt 5.6 sol high)
                - 음식 종류 정도는 괜찮게 나온다
                - 영양소도 추정 중량 기반으로 추정해준다.
                
                → 가벼운 모델 API로 테스트 필요
                
            - 페이지 하나 만들어서 체계적으로 정리한 후 9/23 미팅 때 공유할 예정
    - **해찬**
        - 사용 가능한 datasets
            - [FLIC](https://boa.unimib.it/retrieve/b2859b17-2a0e-4581-b46c-b8d0d58c1079/Piccoli%20et%20al-2026-Applied%20Sciences%20(Switzerland)-VoR.pdf?utm_source=chatgpt.com)-VoR.pdf?utm_source=chatgpt.com) (n=400~500) **- 질량**
                - 이탈리아, 급식 상황에서
                - **식전 식후 질량, 각각의 질량**
            - AI Hub 음식 데이터 (n=) **- 메뉴**
                - 한국에서 제공하는 open dataset
                - 음식 사진을 보고 그 이름을 맞히는 모델
            - **재료 - 영양소 분석 / @2022-16228@snu.ac.kr 도연이랑 같이 하기**
                
                > (음식 사진 - 재료/영양소) 맵핑된 데이터셋
                > 
                
                **→ 9/23 (사실 근데 asap)**
                
        - user 수준에서의 문제 정의는 됐는데 AI가 풀어야 할 자세한 문제 정의가 부족한 것 같다
            - 고민하고 나름대로 정의해보려고 시도
            - 문서화하다가 뇌정지가 왔어요


<img width="588" height="652" alt="image" src="https://github.com/user-attachments/assets/0c972aa6-48df-4018-8aca-b554c7f3deaa" />


</details>


<details>
<summary><b>[9/23~24] 3차 회의</b></summary>

### 논의사항

- **기획 관련 검토**
    - 앱 이름 변경 : **NurtureBites / 한입자람**
        - **NurtureBites /** Track and Plan Sustainable Meals for Autistic Children
        - **한입자람 /** 자폐 아이 부모를 위한 건강한 한 입 기록 · 계획 서비스
            - 한국어 후보들
                - **자폐 아동의 지속 가능한 식사 기록 · 추천**
                - 자폐 아동의 지속 가능한 식사를 위한 기록 **·** 추천 앱
                - 자폐 아동의 건강한 식사를 위한 기록 **·** 추천 앱
                - 자폐 아이 한입이라도 더 먹이기 ← 식고문같다
                - 자폐 아이를 위한 건강한 한 입 기록 · 계획
                - 자폐 아이 부모를 위한 건강한 한 입을 기록 / 계획하는 앱
    - 우리가 제공하는 **핵심적인 기능**이 뭐지?
        - **핵심 문제인식** : 자폐 아동의 자극 민감성으로 인한 편식 습관, 음식으로 유발되는 자폐 증상의 악화
            
            → 자폐 아동의 보호자를 위한 식단 기록, 아동의 선호 패턴 인식, 추후 식단 추천
            
        - **식단 추천에 있어서 main이 되는 축**
            - 미리 온보딩에서 부모님이 입력한 아이의 선호 데이터 (식이요법 등)
            - **SOS protocol**의 진행상황  (많은 research, 이거 하는게 좋을 듯)
            - 실제 식사 데이터 (전-후 사진) 에서 학습할 수 있는 아이의 선호 패턴
            - 아이의 건강을 위한 영양학적 고려 (정확한 중량, 영양성분, 칼로리 정보 없이)
            
            → 실제 자폐 아동의 부모님들이 많이 시도하는 여러 식이요법들 (ex. 토마토, 키토 등) 의 탐색 : 추후의 확장가능성으로 남겨두기
            
    - 자폐 아동들의 부모님들이 아는 것보다 앱이 더 잘 알 수 있을까?
        
        → 그럴 필요 X — Decision-making을 앱이 맡기보다는, 최종 결정은 부모님이 맡으면서도 **식단 기록** / **기록-based 선호도 패턴 분석** / **다음 식단 추천** 기능을 통해 부모님이 할당하는 인지적 resource를 줄이는 방향.
        
        → 전지전능한 agent X, 부모님들이 편하게 사용할 수 있는 tool.
        
    - **중량, nutrition, macro calories 예측이 중요할까?**
        
        **→ 자폐 부모님의 focus :** “우리 얘가 너무 안먹어요” / 식단을 기록하는 것 자체를 중요시. / hyperfixation — ex. 오징어만 먹고 다른 것을 먹지 않는다
        
        → 실제 자폐 아동 부모님들이 식단 decision-making에 중량, nutrition, calories 정보를 쓰지 않는다면 우리가 그 기능을 넣을 필요가 없다고 생각.
        
        → **메뉴 인식, 식재료 분석, 음식별 남은 양 변화 추정(4단계 분류 정도), 아동 선호 패턴, 다음에 시도해볼 메뉴/식재료**가 주요 예측 대상.
        
    - UI 추가
        - 부모님께서 한눈에 현재 상황을 볼 수 있는 페이지
            - Meal Log + 그거에 대한 insight summary ?
        - SOS Protocol 진행상황 볼 수 있는 / 수동 기록 할 수 있는 페이지 ?
        - 식단 추천 모아보는 페이지
        - Meal Log action 취하는 페이지
        - 등등…
- Sprint 2, Sprint 3에서의 추가 task identify
    
    [업무 분배](https://app.notion.com/p/3dd582b3bbeb80e4b979d7db1d942e90?pvs=21)
    
- **TA Feedback Review**
    
    → final proposal 어떻게 수정?
    
    - **조교님 피드백 요약**
        - **Innovation/Usefulness**
            - 다양한 사용자에게 활용 vs. 자폐 아동과 보호자에게 특화 ← 둘 중 어느 성격이 더 강한지?
                - 특화한다면 Playful Eats와의 차별점?
                    
                    → 아이의 선호 분석 및 이를 바탕으로 한 탐색 지원
                    
                    편의성 (playful eats는 사진 X, 식재료 분류를 starch fruits vegetables protein으로만, 그리고 playful eats only tend to recommend ‘games’ to make the food more approachable, not have records of actual consumption of food.)
                    
                    개인화된 추천 
                    
                    자폐 아동에 대한 focus
                    
                    미리 사전 선호 정보 (따르는 식이요법 등) 를 추천에 반영
                    
        - Clarity
            - 음식 수준과 재료 수준 중 어느 단위의 추천인지?
                
                → meal-log 에서의 추천 : 식재료 추천
                
                → 주간 report (insight tab) : 메뉴 추천
                
        - **Technical Depth & Feasibility**
            
            > research 진행할거다
            이런 방향을 가졌다
            이런 노력들을 Iteration때 해볼예정이고 지금까지 진행된 리서치는 다음과 같다
            > 
            - 인식 결과를 추천에 어떻게 반영할 것인지?
            - 사용자별 기록을 활용한 추천 로직 고도화 or fine-tuning 방안을 고안해야
                - 추천 로직 : 코드를 통해서 deterministic하게, 혹은 빅데이터를 활용한 un-deterministic (generative?)한 로직?
                    
                    **⇒ 자폐 아동들에게 어떤 상황에서 어떤 식재료 / 메뉴를 추천해주는 것이 좋을지에 대한 우리 나름대로의 이해가 필요할 것 같다**
                    
                - 추천 품질 고도화를 위해 어떤 데이터를 어떻게 수집할 것인지 구체적인 계획 필요
                    - 개인화에 사용할 수 있는 개별 사용자의 데이터 :  식사 습관 …등등
                    - 머신러닝 모델 학습 등을 위한 큰 데이터셋 : research 필요 …
                - 추천 시스템을 잘 만들었다는 것을 증명하려면 evaluation을 위한 지표가 필요
                    - 방어 : science-backed up data를 바탕으로 기획하는 것 (식이요법, SOS protocol 등)
                        - but : 추천에 대한 science-backed data는 부족한듯 (마찬가지로 추가 조사 필요)
                    - 테스터 모집이 더 필요 ← 충분한 고민이 필요 (밑에서 더 얘기)
            - 참여자 모집과 지속적인 기록을 위해 사용자 어떻게 확보할 것인지 조기에 구체화 할 필요
                
                > → 일단은 앱 사용자 모집 목적, 컨택된 분의 추가 소통 의사에 따라 broad하게 문제상황을 탐색할 수 있는 인터뷰를 진행해볼 수 있어도 좋을 듯 (pivoting 가능성)
                > 
                - https://sgwga.or.kr/ 관악구장애인종합복지관 ← 자폐아동 부모 연결해줄 수 있는지 문의
                - reddit 답장 ← X …
                - 네이버 카페 ← 지금까지 한 2개 정도 가입해서 시도했는데 빠꾸, 하나 더 찾아서 시도 중
            - 소아 섭식 문제의 해결보다는 보호자의 관찰화 기록 검토 지원 도구로 초점을 명확히 하는 게 좋지 않을까 → O

---

- ~~사용할 협업 툴?~~ → google sheet 조교님들이 주셔서 해결 !
    - ~~Iteration 스케쥴 + TODO 공용 캘린더에 관리하면 좋을듯 ? 노션 캘린더 DB같은거 만들어도 괜찮을까요 아님 구글캘린더같은거 하나 만들까요~~
    - ~~effort tracking을 위한 tool~~
        
        
- 어떤 방식으로 개발을 진행할지 / 개발 관련 협업 규칙
    - main branch 보호
    - PR 템플릿 / Issue 템플릿
    - Commit message 작성 규칙 (한글? 영어? prefix?)

### 진행상황

**luna:** 

[luna’s research - 우리가 생각한것보다 더 체계적이다 (1)](https://app.notion.com/p/luna-s-research-1-3e3582b3bbeb80dca371f7fdfd320348?pvs=21)

[luna- recruiting people](https://app.notion.com/p/luna-recruiting-people-3e2582b3bbeb80eb957de009fb4db8b2?pvs=21)

[FIGMA PROTOTYPE ONE](https://app.notion.com/p/FIGMA-PROTOTYPE-ONE-3e2582b3bbeb802580a7cbdf32099ac4?pvs=21)

[TA 주신 피드백에서 내 생각 정리](https://app.notion.com/p/TA-3e3582b3bbeb8002b7c9f5d7d34170ea?pvs=21)

[재료/영양소 data set ](https://app.notion.com/p/data-set-3e2582b3bbeb8005929ec4504e5dd198?pvs=21)

- 기록과 추천
    - 자폐 아동들의 부모 입장에서 과거에 아이가 어떤 음식을 먹었고, 선호도가 어땠는지 기억을 못하는 경우가 다반사다. 그래서 이것을 기록하고자 하는 desire가 많다. → 이것을 기능의 독립적인 한 축으로 두어도 좋을 것 같다.
- https://sgwga.or.kr/ 관악구장애인종합복지관 ← 자폐아동 부모 연결해줄 수 있는지 문의

https://blog.naver.com/sarahwithyou/223611415341

재민:

[LLM 테스트 결과](https://app.notion.com/p/LLM-3e4582b3bbeb808aa800c5fe09d0ab24?pvs=21)

해찬:

[sensorybite_ai_task_drafts_and_alternatives.md](https://github.com/user-attachments/files/32696421/sensorybite_ai_task_drafts_and_alternatives.md)

</details>