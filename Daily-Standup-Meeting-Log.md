# Daily Standup Meeting Log
## Iteration 1
<details>
<summary> <b> [9/9] 1차 회의 (Ideation) </b> </summary>

### links
* [ideas for 소개원실](https://docs.google.com/document/d/17-QxB9OyPhM305Ng9INxEJYLYFXk76xVXviChqx6Weo/edit?tab=t.0)

* [Weak 2-2. Team Exercise 1 - Team 8](https://docs.google.com/spreadsheets/d/1Or4gNECHDzuyJYFmu272TR_VdilnZyGizV7VcpcdN-c/edit?usp=sharing)

* [배리어프리 앱 개발 (idea suggestion)](https://docs.google.com/document/u/4/d/1DDjLB8M_OqpCpUT5N7cUzlqXLAGITBvuBsRy1lRuE10/edit?tab=t.0#heading=h.5nh4pw87jkv)
</details>
<details>
<summary> <b> [9/16] 2차 회의 (Kickoff) </b> </summary>

### 아이디어 관련 자료들
> [기트사 5월23일 미팅.pdf](attachment:53f8e345-06c7-4cb7-8145-6f9552a0e86f:%E1%84%80%E1%85%B5%E1%84%90%E1%85%B3%E1%84%89%E1%85%A1_5%E1%84%8B%E1%85%AF%E1%86%AF23%E1%84%8B%E1%85%B5%E1%86%AF_%E1%84%86%E1%85%B5%E1%84%90%E1%85%B5%E1%86%BC.pdf)
> 
> [박세은_기트사 기말 발표 리서치.pdf](attachment:287f6331-b9a8-4c6d-84f7-7926b4e2ab55:%E1%84%87%E1%85%A1%E1%86%A8%E1%84%89%E1%85%A6%E1%84%8B%E1%85%B3%E1%86%AB_%E1%84%80%E1%85%B5%E1%84%90%E1%85%B3%E1%84%89%E1%85%A1_%E1%84%80%E1%85%B5%E1%84%86%E1%85%A1%E1%86%AF_%E1%84%87%E1%85%A1%E1%86%AF%E1%84%91%E1%85%AD_%E1%84%85%E1%85%B5%E1%84%89%E1%85%A5%E1%84%8E%E1%85%B5.pdf)
> 

### 안건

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

<details>
<summary><b>[9/28] 3.5차 중간점검</b></summary>

### 논의사항

- **Schedule Sheet**에 token 사용량 / 실제 human hour / agent hour 기록 잊지 말아주세요
    - https://docs.google.com/spreadsheets/d/1_FlG39gu8-VdVFu_CZG4f8Imu1R_0dQQj5OCtbxIcsU/edit?gid=866179715#gid=866179715
- **PRD (기획서)**
    - 너무 길다 … presentation 방식 추천받습니다
    - PRD 사용 추천법 : GPT 6 Astra 마크다운 문서 넣고 궁금한 것 묻기
    - [Product Requirements Document (ver1)](https://app.notion.com/p/Product-Requirements-Document-ver1-3e7582b3bbeb80209a66cd9d47c7aee0?pvs=21) 를 보충하는 목적으로 [User flow ver2 (Abstract)](https://app.notion.com/p/User-flow-ver2-Abstract-3e7582b3bbeb808a998feabcf2d2a289?pvs=21) 를 참고할 것!
        - 충돌하는 경우 PRD가 우선이고, PM에게 질문!
- AI Collabotration Report는 각자의 활용 사례를 [AI Collaboration Report v1](https://app.notion.com/p/AI-Collaboration-Report-v1-3e8582b3bbeb80758cc5cbae57f75f69?pvs=21) 에 일단 모아둘 것
- Design documentation도 개발하면서 architecture, data schema, interface 등 기획 시 각자 파트 모아주기
    
    [Design Documentation v1](https://app.notion.com/p/Design-Documentation-v1-3e8582b3bbeb803da248d40d20308502?pvs=21)
    

### 회의 잡기

<aside>
💡

- **9/30 수** : sprint 2 정리 / sprint 3 kickoff
    - **회의 내용 :** PRD 구두 설명
    - **회의 전까지 task :** 와이어프레임 확정 목표 (도연 & 서연 대면 sync)
- **10/2 금 오후 22:30** : 비대면 sync - 조사 진행상황 공유
- **10/4 일 오전 9시 ~ 11시** : 비대면 점검 - 조사 결과 공유
    - **회의 내용 :** 기획 방향성 결정
    - **회의 전까지 task :**
        - visual 포함 wireframe 제작 완료 (도연)
        - recommendation 이외의 AI 활용 features (vision A / B) 관련 조사 및 계획 (해찬)
        - 관련 background 지식 조사 + Personalized Recommendation 기능 구현 방향 조사 (재민)
        - Requirement Spec 문서 작성, PRD 변경사항 (댓글 등) 문서에 반영 (서연)
        - 개발 협업 규칙 확정 (서연)
- **10/7 수** : prototype checkpoint
    - **회의 내용 :** task 진행상황 점검 + sync
        - feat. 소개원실 퀴즈 …
    - **회의 전까지 task :**
        - 안드 working prototype 제작 (해찬)
        - 조사 기반 사용자 확보 진행 (도연)
- **10/9 (금)** :  runnable prototype + documentation + demo 완성물 있어야 함
    - **회의 내용 :**
        - 19:00 ~ 대면 모각작
            
            → 최대한 회의 이전에 task 완료하고, 만나서는 결과물 sync + 점검 + 수정 + 최종 검토 ⇒ 제출을 목표로
            
        - 새벽 - iteration 2 kickoff
    - **회의 전까지 task :**
        - 추천 기능 실현가능성 확인 · 구현 계획 (재민)
            
            → design documentation까지 대충 반영되면 좋을듯합니다!!
            
        - Design documentation 작성 (해찬)
        - 안드 working prototype QA (도연)
        - iteration 제출물 정리 (서연)
</aside>

→ 10/5 월 대면 중간 점검을 대체할 주말동안의 회의 일정 fix ✔️

- **TA Checkin - 10/7**
    - 큰일났네 이때까지 deliverable 최대한 준비하라고 하네요 (왤케빡셈)
        
        → 근데 “reasonably” ? → 그냥 너무 벼락치기하지 마라
        
        → OK 우리 페이스대로 갑니다
        
- **Iteration Review meeting  → Kickoff 미팅이랑 동일하게**
    
    > 
    > 
    > - 전원 참여: working prototype 시연 및 목표 대비 완료 항목 확인
    > - 잘된 점·개선점·미완료 작업과 원인을 회고하고 다음 Iteration 조치 정리
    > - 완료 기준: 팀 전원이 진행 상황에 합의하고 회고·후속 작업·제출물 점검 결과를 회의록에 기록
    > - 진행 날짜: 10/9; 시작 시각은 추후 확정
    > - 예상 진행 시간: 2시간; 전원 4명 참여 기준 총 8인시
    
    → 일단 10/9로 잡아두었는데, 세부 일정 조정
    
- **Iteration Kickoff Meeting**
    
    > **iteration 1 마무리 + Review미팅 + kickoff meeting :** 10/9 19:00 ~
    > 
    - 10/10부터 새 Iteration 시작! kickoff meeting 필요 (여기서부턴 재민님이 PM)
        - [x]  @김재민 October 7, 2026 9:00 AM Kickoff meeting 준비

### AI (포함) Feature 종류들 명시

| AI stream | 기능 | 우선 시도해볼 접근법  |
| --- | --- | --- |
| **Vision A** | before photo → food / ingredient recognition | ex. pretrained multimodal/VLM |
| **Vision B** | before + after → `eaten` / `tasted` / `untouched` / `unclear` | ex. pretrained multimodal/VLM + structured output |
| **Recommendation** | sensory profile + history + restriction + feedback → next food/preparation/micro-goal | ex. rule/score + LLM hybrid부터 시작 |

### AI Feature 구현 계획

- **Iteration 1 (~10/9) : Research + Planning** - 어떻게 AI 기능을 구현할지 조사하고, 실제로 가능할지 테스트
    - AI feature 관련 기술 결정(무슨 approach를 사용할지)
    - 실제 feasibility 확인
    - implementation 계획 수립
    - prototype : AI mock result — model 대신 fixed mock result 반환
    - **iteration 1의 목표 상태**
        
        
        | Iteration 1에서 해야 할 것 | 완료 기준 |
        | --- | --- |
        | **vision A/B 기능에 대해 무슨 모델을 사용할지 조사** | 2~3개 후보 비교 |
        | **선택한 모델에 대해 Vision A/B 기능이 가능할지 테스트** | 실제 meal image 몇 장으로 실행 성공 |
        | **recommendation 방식 비교** | ML / LLM / hybrid 중 v1 방향 결정 |
        | 작은 evaluation set 제작 | 대표 case + expected output 존재 |
        | **AI feature별 모델 input/output 정의** | JSON/data schema 확정 |
        | **server AI endpoint interface 설계** | Android/server가 같은 contract 사용 |
        | fallback 설계 | AI 실패/낮은 confidence/`unclear` 처리 정의 |
        | Iteration 2 구현 계획  (이건 iteration 1 이후 kickoff 때) | 어떤 기능을 언제 실제 통합할지  |
        
- **Iteration 2 (~10/23) : AI feature Implementation / Integration**
    - prototype에 Vision A / Vision B / Recommendation 3개 기능 모두 작동 가능한 형태로 통합시키기
    - **Iteration 2가 끝났을 때 목표 상태 :**
        - meal check-in 기능에 Vision A 모델을 / After-Meal Review 기능에 Vision B 모델을 사용
        - **Personalized Recommendation** 모델이 실제 child profile 데이터 + meal 데이터를 사용한다
        - 
- **Iteration 3 (~11/6) : AI feature evaluation**
    - 각 AI feature에 대해 expected behavior, success criteria, metrics, representative/edge cases 정의
    - 실제 failure pattern, mitigation 기록
    - ex.
        
        
        | Feature | Evaluation Example |
        | --- | --- |
        | Food/menu recognition | correct food identification, hallucinated ingredient rate, caregiver correction rate |
        | Before-After photo comparison | 4-class (`eaten`, `tasted`, `untouched`, `unclear`) accuracy / macro-F1 |
        | Recommendation | dietary constraint violation, sensory compatibility, meal-history consistency, caregiver feedback consistency |
        | System | inference latency, model/API failure rate |
- **Iteration 4 (~11/20) : AI feature stabilization**
    - Iteration 3의 evaluation 기반으로 예측 정확도 개선
    - AI feature + UX integration 마무리
        - timeout/retry 를 위한 ui 요소
        - low-confidence 예측을 ux에 어떻게 반영할지
        - ai가 이상한 output을 산출했을 때의 validation
        - constraint enforcement : recommendation에서 allergy등의 child profile의 hard constraint 정보를 어떻게 더 강력하게 모델 결과에 반영할지
        - UI/UX 상 crash/error handling
    - 목표 : 전체 프로덕트를 largely complete and usable 상태로 만든다
- **Iteration 5 (~12/4) : 배포 + 실제 사용자에게서 피드백**
    - deployment, alpha testing, 실사용자 beta testing, telemetry, interview + evaluation

### **이번 Iteration 제출물**

**~ 10/7 윤곽, 10/9 제출**

- Design Document
- Requirements & Spec
    
    [Requirement Specification v1](https://app.notion.com/p/Requirement-Specification-v1-3e8582b3bbeb80299a2acba9ac6b01fd?pvs=21)
    
- Project Schedule ✔️
- AI Collab Report
    
    [AI Collaboration Report v1](https://app.notion.com/p/AI-Collaboration-Report-v1-3e8582b3bbeb80758cc5cbae57f75f69?pvs=21)
    

### 프로토타입 개발

- 서버 Framework
    - ~~Django?~~ FastAPI?
        
        → simple, fast to onboard, learning curve 낮음, 재민님이 고수(실력자)
        
- 서버 호스팅을 어떻게 할지? (Cloud service?)
    - AWS free tier, OCI, etc …
    
    → AWS free tier 계정 도연이가 개설 후 재민님께 넘겨드리기
    

---

참고사항들

- 생각보다 Recommendation 에서, code-based deterministic rule이 많은 비중을 차지하고, 그 결과를 보기 좋게 wrapping하는 말단에만 llm이 사용될 수도 있다.
    
    → 그렇다면 Recommendation 개발은 logic 정하는 것이 대부분의 시간을 차지할지도
    
    → “*Iteration 2 구현 계획  (이건 iteration 1 이후 kickoff 때)*” 단계에서 이런 것들을 명시.
    

### 진행상황

### Sprint 2 진행상황

| **담당자** | **task** | **비고** |
| --- | --- | --- |
| 김도연 |   • **UI DESIGN 초안 제작** (~9/27 00:00)<br>• 피드백 및 **PRD** 토대로 수정된 **wireframe** (~9/30 수 17:00)<br>•  wireframe에 디자인 요소 반영 (~10/2 금 17:00)<br>• 지금까지 조사된 사용자 확보 후보 소스들 컨택 (~9/27 00:00)<br><br>**• 추가 task** : 9/29 (화) 까지 사회봉사 담당자 분께 전달할 홍보 자료 만들어서 전달드리기<br>◦ 전달 전에 한번만 공유 부탁!<br>◦ 포스터 + 문구 형태로 단순하게 |  |
| 김재민 |   • Personalized Recommendation 기능 구현을 위한 background 지식 사전 조사 + 기획 방향 점검 (~9/30 수 17:00) |  |
| 정해찬 |   **1. 참여자 모집 및 지속적인 기록을 위한 사용자 확보 후보 추가 조사 (~9/30 수 17:00)<br>◦** 특수학교, 발달센터, 부모 커뮤니티, 관련 기관 등 실제 연락 가능한 후보 추가 발굴<br>◦ 기존 후보와 중복되지 않도록 contact channel 정리<br><br>2. **PRD 기반 Dietary Rule & Food Data 활용 가능성 조사 (~9/30 수 17:00)<br>•** 현재 PRD - A Onboarding 에서 수집하는 초child profile의 dietary restrictions / practices / approaches 중 실제 recommendation filtering으로 지원 가능한 항목 검토<br>• 각 항목별 필요한 food data와 filtering rule 정리<br>• 해당 정보를 제공할 수 있는 dataset / API 후보 조사<br>• MVP에서 `지원 / 제한적 지원 / 보류`할 항목 제안<br>• 전체 메뉴 데이터셋을 직접 구축하기보다, 현재 PRD의 recommendation logic을 지원할 수 있는 데이터 source가 있는지 검증 | **Expected result<br>1 →**<br>• 후보 기관/커뮤니티 **우선순위 포함 목록**<br>• contact method / URL / 담당자 정보(가능한 경우)<br>• 접근 가능성 및 예상 난이도<br>**2 →**<br>**•** `dietary rule × required data × source × MVP feasibility`  matrix<br>• dataset/API 후보 2~3개<br>• PRD에서 유지/제외/추가 검토해야 할 dietary option 목록<br>• Sprint 3에서 실제 사용할 food-data source 후보 |
| 허서연 |   • project proposal 2차 작성 (~9/25 금 23:59)<br>• Product Requirement Document 문서 초안 작성 (~9/27 일 23:59)<br>• ~~PRD를 디자인, 개발에 더 잘 활용할 수 있도록 ver2. ver3. 문서 작성 (~9/30 수 23:59)~~<br>• Schedule sheet + iteration task breakdown 작성 (~ 9/27 일 23:59) |  |

### task 진행상황들

<aside>
💡

- Sprint 2 끝 (수요일 17:00) 까지 예정된 task들을 진행할 수 있는지?
- Task를 진행하면서 예측하지 못한 Dependency는 없는지?
    - ex. PRD handoff 문서를 이때까지는 줘야 할 것 같아요
</aside>

- @김재민 - **Personalized Recommendation 기능 구현 방향 조사 및 정리 (~9/30 수 17:00)**
    
    → 완벽한 보고서 형태 X , raw material 형태도 괜찮으니 그냥 의사 결정을 할 수 있는 기반이 되는 문서 ! 최대한 작업
    
- @정해찬 / 학생 / 컴퓨터공학부   **1. <참여자 모집 및 지속적인 기록>을 위한 사용자 확보 후보 추가 조사 (~9/30 수 17:00)**
- @정해찬 / 학생 / 컴퓨터공학부  **PRD 기반 Dietary Rule & Food Data 활용 가능성 조사 (~9/30 수 17:00)**
    
    → 가능할 것 같다
    
    → 재민님 조사랑 겹치지 않을까?
    
    recommendation 에 dietary rule / food data 반영을 어떻게 할지 ~ 의 부분을 분담하는 느낌으로
    
    → 조사 결과 바탕으로 scope out 할 수도 있음
    ****
    

### TO-DO 변경사항들?

- PRD 한국어 버전 만들기
- [ ]  @김재민 식감에 따른 데이터셋 같은 것이 존재해서 recommnedation logic에 적용할 수 있는지 등 중점으로 조사해야
    - [ ]  해찬이 2번 task (dietary rule 등 추천 시스템에 반영하는) 는 해찬이에게 맡기고 재민님은 X (분담)
- [ ]  **@2022-16228@snu.ac.kr  : 추가 task** — 9/29 (화) 까지 사회봉사 담당자 분께 전달할 홍보 자료 만들어서 전달드리기
- [ ]  @허서연 ~~PRD를 디자인, 개발에 더 잘 활용할 수 있도록 ver2. ver3. 문서 작성 (~9/30 수 23:59)~~
    
    → TODO 삭제
    
- ~~자폐 관련해 프로덕트 개발하고 계신 분 박도현님께 소개받을 수 있을지도~~

</details>

<details>
<summary><b>[9/29] 중간 회의</b></summary>

### 논의사항

#### 결론

<aside>
💡

- 추천을 치료적 솔루션이 아니라 **개인별 탐색 지원**으로 포지셔닝, 프로덕트 scope 제한
- but 탐색 방향이 완전히 random하지는 않도록 최소한의 근거 기반 기준은 먼저 마련해야 한다
    
    → 네비게이션 장치보다는 나침반으로 생각
    
    → but 나침반이 random한 방향을 가리키지는 않도록 해야 한다.
    

⇒ 제한된 프로덕트 scope 내에서의 추가 조사가 필요.

- **스프린트별 업무분배 및 타임라인 재조정 :**
    1. **server prototype**는 iteration 1 내 구현 대상으로 명시하지 않는다
    2. iter 1때 재민님의 주요 task는 recommendation logic 조사 및 제안 + 필요한 배경지식에 대한 조사로, 조사 scope를 확장하는 대신 iter 1에서 해야 하는 범위를 이것만으로 제한.
    - ~~android prototype 또한 구현 범위를 제한.~~
        
        → iteration 1에서의 해찬 task를 prototype scope 확정 및 이를 기반으로 한 working prototype 제작으로 변경 
        
    1. 도연이 task인 design 시안 완성을 일요일까지로 널널히 연장,
    대신 이것에 dependent한 안드로이드 프로토타입 제작도 일요일부터로 시작 시간을 미룸.
    → 그 이전 해찬 task는 recommendation 이외의 AI 활용 features (vision A / B) 관련 조사 및 계획 조사.
    2. 금요일 22:30 회의 추가 : 이때까지 task 완수가 목표기보다는 각자 task 진행의 checkpoint로 삼기 - 진행상황 보고 및 sync
- **구두로 PRD 설명이 필요 / 잦은 sync가 중요할 듯하다**
    
    → 9/30 회의 때 PRD 구두 설명 및 sync를 주요 컨텐츠로, 
    회의 이전 도연-서연 대면으로 sync 맞추며 figma wireframe 짜기
    
</aside>

#### 채팅 논의 context

1. **추천 기준의 근거 부족**
    - 현재 `Texture / Temperature / Taste·smell / Familiarity` 등의 분류가 실제 편식 원인과 개입 방향을 충분히 설명하는지 불확실함.
    - 어떤 food property를 중요한 축으로 볼지 기준이 없으면 추천 로직과 데이터셋 정의도 어려움.
    
    → **자폐 아동 편식에 실제로 주요하게 작용하는 요인과 유의한 개입 방법을 추가 조사할 필요**
    
2. **추천 시스템 구현 방식과 무관하게 판단 기준은 필요**
    - Rule-based라면 추천 규칙 자체가 필요하고,
    - ML이라면 적절한 학습 데이터가 필요하며,
    - LLM이라도 어떤 기준으로 추천해야 하는지 prompt 및 evaluation 기준이 필요함.
    
    → **LLM을 쓰더라도 최소한의 evidence-based recommendation framework는 필요**
    
3. **앱의 포지셔닝**
    - 앱을 편식을 “치료”하거나 정답을 제시하는 솔루션으로 보기에는 scope와 risk가 큼.
    - 대신 `기록 → 패턴/원인 파악 → 작은 변화 제안 → 결과 기록`을 반복하며 보호자의 탐색을 돕는 도구로 보는 방향이 제안됨.
    
    → 추천은 **solution보다 “다음 탐색 방향”을 제시하는 기능**으로 정의
    
4. **그래도 ‘탐색 방향’에는 근거가 필요**
    - 탐색 도구라고 하더라도 어떤 변화를 우선 제안할지는 결정해야 함.
    - 근거가 없으면 추천이 단순한 랜덤 변화 제안이 될 수 있음.
    
    → **“치료 규칙”까지는 아니더라도, 탐색 우선순위를 정할 최소한의 기준 필요 (**
    
5. **일정과 기획 완성도 간 trade-off**
    - 추천 taxonomy와 과학적 근거를 완전히 정리한 뒤 개발하면 현재 일정이 밀릴 위험이 있음.
    - 반대로 기준 없이 개발하면 이후 recommendation logic·dataset·evaluation 단계에서 blocker가 될 수 있음.
    
    → **리서치와 프로토타입 개발을 병렬적으로 진행하되, 구현에 필요한 최소 기준부터 우선 확정**
    

#### 회의록

[식단 추천 로직 관련 조사 결과](https://app.notion.com/p/3e8582b3bbeb803a9e08e1c52737d04d?pvs=21) 

- After meal review
    - 식감이 문제가 되었다 → 2차 Input : 식감이 어떻게 느껴졌길래 별로였는지 입력하게 해서 그에 반대되는 추천을 해준다.
- Food Card
    - 우리가 음식의 특성을 일일이 데이터로 가지고 있기보다는, 사용자가 그 특성을 채워넣어가도록

### TO-DO

- 금요일 회의 22:30~
- [ ]  [**Input** : Multi-select](https://app.notion.com/p/Input-Multi-select-3e7582b3bbeb805086b5cca602d68ad2?pvs=21) 이런 기준으로 정리된 데이터셋이 있는지 조사해보기
- [ ]  추천 방향 구체화

</details>

<details>
<summary><b>[9/30] 4차 회의</b></summary>

### 논의사항

### AI Feature 구현 계획

- **Iteration 1 (~10/9) : Research + Planning** - 어떻게 AI 기능을 구현할지 조사하고, 실제로 가능할지 테스트
    - AI feature 관련 기술 결정(무슨 approach를 사용할지)
    - 실제 feasibility 확인
    - implementation 계획 수립
    - prototype : AI mock result — model 대신 fixed mock result 반환
- **Iteration 2 (~10/23) : AI feature Implementation / Integration**
    - prototype에 Vision A / Vision B / Recommendation 3개 기능 모두 작동 가능한 형태로 통합시키기
    - **Iteration 2가 끝났을 때 목표 상태 :**
        - meal check-in 기능에 Vision A 모델을 / After-Meal Review 기능에 Vision B 모델을 사용
        - **Personalized Recommendation** 모델이 실제 child profile 데이터 + meal 데이터를 사용한다
        - 
- **Iteration 3 (~11/6) : AI feature evaluation**
    - 각 AI feature에 대해 expected behavior, success criteria, metrics, representative/edge cases 정의
    - 실제 failure pattern, mitigation 기록
- **Iteration 4 (~11/20) : AI feature stabilization**
    - Iteration 3의 evaluation 기반으로 예측 정확도 개선
    - AI feature + UX integration 마무리
        - timeout/retry 를 위한 ui 요소
        - low-confidence 예측을 ux에 어떻게 반영할지
        - ai가 이상한 output을 산출했을 때의 validation
        - constraint enforcement : recommendation에서 allergy등의 child profile의 hard constraint 정보를 어떻게 더 강력하게 모델 결과에 반영할지
        - UI/UX 상 crash/error handling
    - 목표 : 전체 프로덕트를 largely complete and usable 상태로 만든다
- **Iteration 5 (~12/4) : 배포 + 실제 사용자에게서 피드백**
    - deployment, alpha testing, 실사용자 beta testing, telemetry, interview + evaluation

- [](https://app.notion.com/p/3eb582b3bbeb80b7ba39da7f972c7fa3?pvs=21)
- https://www.figma.com/design/vmxsYQYcn0HnAbvNUBrpS6/Nurture-Bites-%25E2%2580%2594-Pediatric-Sensory---Meal-Tracker?node-id=0-1&p=f&t=anDFk0CQdvQGyS3d-0

- Food - 하나의 Ingredient or 여러 Ingredient로 이루어진 Menu/Dish 중 하나
    - 육회라는 육류라는 점은 Ingredient로 식별하는 게 아니라 Food Trait을 통해 취급한다.
        - Food Trait
            - Food Group
                - Red meat
    - 소세지야채볶음
        - 소세지 → Ingredient였다가, trait이나 history에 대한 추적 필요성이 생길 때 Food Item으로 격상이 될 수도 있다.
    
    - Food, Ingredient는 Meal을 분석하고 저장된 Meal을 보여줄 때에만 쓰는 걸로…Before → After analysis할 때 쓰는 거…
    - 식재료 DB는 독립적으로 있되, 기록과의 연동은 동일한 Entity 간에 ID를 공유하는 걸로
        - 식재료 DB에는 사용자 레퍼런스가 필요하지 않다.
    
- Recommendation
    - ex) 단호박샐러드가 싫은 해찬이
        
        Texture → Soft, Lumpy
        
        Smell → Difficulty in Strong smell? Yes
        
        Food Presentation → Specific Colors, Foods kept separate, Other presentation preference - hate ugly looking
        
        [7. Sensory Profile](https://app.notion.com/p/7-Sensory-Profile-3e7582b3bbeb8017b12cfd41cc56b026?pvs=21) 
        

### 진행상황

### 디자인 문서 (figma)

> @2022-16228@snu.ac.kr
> 
- 

### 추천 시스템 관련 조사

> @김재민
> 

[식단 추천 로직 관련 조사 결과](https://app.notion.com/p/3e8582b3bbeb803a9e08e1c52737d04d?pvs=21)

→ 어제보다 큰 변화 없음

### 사용자 추가 모집 방안 관련 조사

> @정해찬 / 학생 / 컴퓨터공학부
> 

[사용자 추가 모집 창구 조사](https://app.notion.com/p/3e9582b3bbeb800cb7b7ea22e1b79273?pvs=21)

### **PRD 기반 Dietary Rule & Food Data 활용 가능성 조사**

> @정해찬 / 학생 / 컴퓨터공학부
> 

[Dietary Rule & Food Data 확인](https://app.notion.com/p/Dietary-Rule-Food-Data-3ea582b3bbeb80f8abc3ed6b4986bd0c?pvs=21)

### 기획서 (PRD) 작성

> @허서연
> 

### TO-DO

- **Timeline Table (v1)**
    - **9/30 수** : sprint 2 정리 / sprint 3 kickoff
        - research 열심히
    - **10/4 일 오전 9시 ~ 11시** : 비대면 중간점검 - 조사 결과 공유 → 어느 방향성으로 시도해볼지 결정
        - **일요일 오전 9시 ~ 11시**
        - (10/5 휴일이므로 중간점검 대체)
        - 10/5 ~ 7 : Android + Server prototype
    - **10/7 수** : prototype checkpoint
        - feat. 소개원실 퀴즈 …
    - 10/8 : 통합 + QA / bug fix
    - **10/9 (금)** :  runnable prototype + documentation + demo 완성물 있어야 함
- **Timeline Table (v2)**
    
    
    - **9/30 수** : sprint 2 정리 / sprint 3 kickoff
        - **회의 내용 :** PRD 구두 설명
        - **회의 전까지 task :** 와이어프레임 확정 목표 (도연 & 서연 대면 sync)
    - **10/2 금 오후 22:30** : 비대면 sync - 조사 진행상황 공유
    - **10/4 일 오전 9시 ~ 11시** : 비대면 점검 - 조사 결과 공유
        - **회의 내용 :** 기획 방향성 결정
        - **회의 전까지 task :**
            - visual 포함 wireframe 제작 완료 (도연)
            - recommendation 이외의 AI 활용 features (vision A / B) 관련 조사 및 계획 (해찬)
            - 관련 background 지식 조사 + Personalized Recommendation 기능 구현 방향 조사 (재민)
            - Requirement Spec 문서 작성, PRD 변경사항 (댓글 등) 문서에 반영 (서연)
            - 개발 협업 규칙 확정 (서연)
    - **10/7 수** : prototype checkpoint
        - **회의 내용 :** task 진행상황 점검 + sync
            - feat. 소개원실 퀴즈 …
        - **회의 전까지 task :**
            - 안드 working prototype 제작 (해찬)
            - 조사 기반 사용자 확보 진행 (도연)
    - **10/9 (금)** :  runnable prototype + documentation + demo 완성물 있어야 함
        - **회의 내용 :**
            - 19:00 ~ 대면 모각작
                
                → 최대한 회의 이전에 task 완료하고, 만나서는 결과물 sync + 점검 + 수정 + 최종 검토 ⇒ 제출을 목표로
                
            - 새벽 - iteration 2 kickoff
        - **회의 전까지 task :**
            - 추천 기능 실현가능성 확인 · 구현 계획 (재민)
                
                → design documentation까지 대충 반영되면 좋을듯합니다!!
                
            - Design documentation 작성 (해찬)
            - 안드 working prototype QA (도연)
            - iteration 제출물 정리 (서연)

</details>

<details>

<summary><b>[10/2] 4.5차 회의</b></summary>

### 진행상황

- 서연 :
    - 기획서 대면 설명 (9/30) ✔️
    - 디자인을 위한 대면 sync (9/30, 10/1) ✔️
    - PRD 변경사항 문서에 반영 (~10/4)
    - Requirement specification 문서 작성 (~10/4)
    - 개발 협업 규칙 및 Repository Workflow 확정 (~10/4)
- 해찬 :
    - recommendation 이외의 AI 활용 features (vision A / B) 관련 조사 및 계획 (~10/4)
        
        → PRD 바탕으로 문제를 자세히 정의하는 작업 중, 검토가 덜 끝나서 공유하지는 못하지만 내일 낮 중으로 끝날 것 같다!
        
- 재민 :
    - 관련 background 지식 조사 + Personalized Recommendation 기능 구현 방향 조사  (~10/4)
        
        [식단 추천 로직 관련 조사 결과](https://app.notion.com/p/3e8582b3bbeb803a9e08e1c52737d04d?pvs=21) 
        
- 도연 :
    - PRD + 완성된 Figma 디자인 토대로, *디자인 + user flow* 합쳐진 wireflow diagram 만들기 (~10/4)
    - 선행 조사 기반 사용자 확보 진행 (~10/7)
        
        > 서울대 사회봉사 기관이 우리가 소개글 + 포스터뿐만이 아니라 소개서 (..?)를 작성해야된다고 해서 이것도 주말때 작성해서 월요일때 광고가 될수있도록하겠습니다 (사회봉사가 오늘 답장 왔음)
        > 

### TO-DO

- @김재민 ~10/4 현재 사용하고 있는 음식 데이터의 범주, 혹은 사용자에게서 받고 있는 데이터의 종류/범주를 조사 기반으로 어떻게 더 타당성 보충할수있을지
    
    > 우리가 보호자에게 선택지로 제시하는 편식의 요인(ex. Texture, Temperature, Taste/smell, Not familiar yet)들이 원인 진단 및 해결에 있어 실제로 얼마나 체계적이고 설명력 있는 것들인지 재점검이 필요
    > 
- @김재민 (~10/9에 있는  task에 합치는 걸로) : First Iteration~2nd Iteration에서 구사할 수 있는 naive한 추천 로직의 구체화
    - Food Chaining을 반영하면 좋을 것 같아요
- available한 데이터셋(들)을 정규화해서 하나의 Food Feature Knowledge Base 만들기
    
    참고 : [**해당 특성별로 재료 또는 음식이 분석되어 있는 데이터셋이 존재하는가?**](https://app.notion.com/p/3ed582b3bbeb803abe85fc695de548fa?pvs=21) 
    
    → 일단 이런 작업이 필요하다! 라고 Queue에 추가
    
- @2022-16228@snu.ac.kr 선행 조사 기반 사용자 확보 진행에 추가 (~10/7)
    
    > 서울대 사회봉사 기관이 우리가 소개글 + 포스터뿐만이 아니라 소개서 (..?)를 작성해야된다고 해서 이것도 주말때 작성해서 월요일때 광고가 될수있도록하겠습니다 (사회봉사가 오늘 답장 왔음)
    >

</details>

<details>
<summary><b>[10/4] 5차 회의</b></summary>

### 논의사항

- Iteration 1 : A, B, C, D까지만 디자인 및 prototype 제작.
    - 여유가 된다면 E, F, G도 미리 제작해두면 좋을듯!
- **PRD 검토**
    - **TBD Privacy and Data Usage Policy** → 플레이스토어에 국제적으로 출시한다는 가정 하에 데이터 처리 방침 재검토 해보면 좋을듯
    - 추천 요인 중
        - Food Internal Traits를 변형하는 것에 초점을 두고
        - External Factors(ex. Arrangement - 밥과 요거트를 완전히 떼놓은 채로 식판 위에 제시 등)은 일단 scope out!
    - Weekly Review에서는 메뉴 추천 제외하고
        - Personal Recommendation에서 메뉴의 요소 중 하나를 바꾼다라는 점은 그대로 유지하기
- 10/7 : TA meeting
    - 이때 물어볼 거 있으면 대충 정리

### 진행상황

- 서연
    - PRD 변경사항 반영 (~10/4) ✔️
        
        [기획서 (한국어 ver)](https://app.notion.com/p/ver-3ee582b3bbeb808a8b88d01b81557f24?pvs=21)
        
        - 가독성 개선
        - D, E, F, G → 내용 추가 구체화
        - UI/UX 적으로 화면 구성에 대한 내용이 없었는데 화면을 상상할 수 있도록 내용 추가
    - Requirement Specification 작성 (~10/7 수)
    - 개발 협업 규칙 … (~10/7 수)
- Luna
    
    [important changes from PRD 1 ](https://app.notion.com/p/important-changes-from-PRD-1-3ee582b3bbeb80aead97c6964d865c33?pvs=21)
    
- 재민: [PRD 반영 방안](https://app.notion.com/p/PRD-3ee582b3bbeb809881cbdbc02c1684bb?pvs=21)
- 해찬: **recommendation 이외의 AI 활용 features (vision A / B) 관련 조사 및 계획**
    
    
    1. 문제 정의
        - Vision A:
            - 입력: 식전 사진 한 장
            - 출력: list of (food item, list of its suggested ingredients, optional food form and traits)
                - 단, food item은 실제로 제공된 음식 단위이며, ingredient는 해당 food item에 연결한다. 재료에는 주요 가시적 재료와 음식명에서 추론한 추가 재료 후보를 포함할 수 있다. 조리 방식·형태·특성은 근거가 있는 경우에만 제안하며, 판단할 수 없는 정보는 비워 둔다.
        - Vision B:
            - 입력: 식전 사진 한 장, 식후 사진 한 장, 사용자가 확인·수정한 현재 food item 목록과 연결된 ingredient 정보 및 각 정보의 확인 상태, 재료별 별도 추적 여부.
                - 각 항목은 기존 ID를 포함한다.
            - 출력: 각 food item에 대한 list of (food item ID, suggested outcome), 그리고 시각적으로 구분 가능하고 별도 추적 대상으로 지정된 ingredient에 대한 optional list of (parent food item ID, ingredient ID, suggested outcome).
                - Suggested Outcome: Eaten / Tasted / Untouched / Unclear 중 하나
                - 특정 재료만 먹거나 남긴 경우에는 기존 food item 아래에 재료별 결과를 연결한다.
    
    1. Plan
        - 우리의 golden dataset 만들기
            - 인터넷에서 크롤링 및 LLM 시키기… 인간이 라벨링하기..
            - 밥 먹고 찍기
            - 계속 시간 들여야 함
        - Vision A
            - Gemini 3.8 Flash, Qwen3-VL-8B-Instruct에 대해 few shot, CoT, 프롬프팅 잘 해서 테스트하기
            - 음식 위치 발견, 그 음식 추론, 재료 추론, 형태 특성을 중간 단계에서 로깅해 부족하다고 판단된 부분을 보완한다.
                - 음식 위치를 잘 찾지 못하는 경우
                    - 작아서 못 봄 / 여러 음식을 하나로 합침 / 하나의 음식을 여러 개로 나눔 / 가려짐
                    - crop해서 입력해보기
                - 음식 이름을 잘 찾지 못하는 경우
                    - 흔한 반찬의 표준 이름, 동의어 세팅하기
                    - 판단 어려움 선택지 추가하기
                    - [AI Hub](https://aihub.or.kr/aihubdata/data/view.do?dataSetSn=74) Data로 이미지 → 음식 이름 학습시키기
                - 재료를 잘 찾지 못하는 경우
                    - 보이는 재료: 확대해서 넣어보고, AI Hub Data 추가해보기, [FoodSeg103](https://huggingface.co/datasets/EduardoPacheco/FoodSeg103) 등 활용하여 Segmentation 하기
                    - 안 보이는 재료: COOKRCP01 데이터 등 파싱하여 적용.
                - 전체적으로 별로인 경우
                    - 만든 데이터셋과 LLM으로 증강한 데이터를 이용해 fine tuning 시작(아마 LoRA)
        - Vision B
            - 같은 VLM 사용하여 프롬프팅으로 시도해보기
            - A에서 같은 음식끼리 대조만 하면 되니까 은근 안 어려운 태스크일 수도
            - 역시 로깅해보고, 잘 안 되는 부분을 보완
                - 주어진 음식을 못 찾는 경우: 이미지 → 음식 이름 학습시키기, 위치 변화 대응하는 법??
                - 재료를 못 찾는 경우: 위와 동일
                - 전체적으로 별로인 경우: fine tuning 시도
            - Feasibility: VLM + structured output으로 초기 baseline 구축 가능할 것 같음
            - Limitation: 외부 공개된 데이터를 우리 task와 정확히 대응해서 사용 불가
            - Risk:
                - LLM의 불확실성
                - 데이터 수집: 우리 식사로 하면 편향될 수 있음, 라벨링에 걸리는 시간이 긺

### TO-DO

- @everyone : 식사 시, `먹기 전` | `1/3 먹은 후` | `2/3 먹은 후` | `3/3 먹은 후` 사진을 총 4장 찍기 ‼️
    - 어디에 업로드 / 분류하지? → 노션 데이터베이스 따로 만들기 @허서연
- 서연
    - GPU 서버 이용 vs. endpoint 쓰는 거 ← 두 개 중 비용 지원 가능한거 , 뭘 추천하는지 슬랙에 물어보기 ✔️
    - figma ↔ PRD A, B, C 대조하면서 없는 부분 댓글
    - Requirement Specification 작성 (~10/7 수)
    - 개발 rules …
- 재민
    - ~10/9 : 1st iteration ~ 2nd iteration에서 구사할 수 있는 naive한 추천 로직의 구체화, 실현 가능성 확인 및 대략적 계획 수립 - Food Chaining을 반영하여
    - [ ]  @김재민 [Requirement Specification v1](https://app.notion.com/p/Requirement-Specification-v1-3e8582b3bbeb80299a2acba9ac6b01fd?pvs=21)  ⇒ Implementation Feature List 파악 October 8, 2026 9:00 AM
        - [ ]  @김재민 기능별 구현 현황 Notion Tracker 정리 October 8, 2026 9:00 AM
    - [ ]  @김재민 Iteration 2 Timeline 계획 October 8, 2026 9:00 AM
- 해찬
    - ~10/9 Working Prototype - Android 구현
        - Figma 참고, 피그마에서 안된것들은 임의로 구현하거나 기다리거나
- 도연
    - **서울대 사회봉사 기관에 홍보하기 위한 소개서 (한글 파일) 작성** (~10/5 월 24:00)
    - **선행 조사 기반 사용자 확보 진행** (~10/7 수 17:00)
        - Sprint 2에서 정리한 기관/커뮤니티 우선순위에 따라 실제 contact 진행
    - PRD A, B, C, D 까지만 어느정도 디자인 구체화 (10/9 오후 7시)

</details>

<details>
<summary><b>[10/7] 6차 회의</b></summary>

### 논의사항

- 10월 9일까지 task 진행이 저희가 합의한 스코프대로 가능할까? → Yes!
- **오늘 TA미팅때 물어봐야할 것들**
    - **TA미팅 PPT**
        
        https://docs.google.com/presentation/u/4/d/1wZQ2Scj8ohqbCWmd2haaAQMj9BwQCtpyq6t_17el1Kw/edit?slide=id.iter1_scope_20261007#slide=id.iter1_scope_20261007
        
    - **스케쥴표의 비효율성**
        
        현재 스케쥴표 너무 보기 불편하고, 노션에서 자체적으로 잘 쓰고 있는데…이걸로 대체할 수는 없을지? 너무 문서화만을 위한 문서 작업이어서 소모적으로 느껴짐.
        
        → 일단 조교님 이메일 받아서 노션에 초대, 조교진 회의 후 안내 기다림
        
    - **User 찾기**
        - **실사용자 평가 체계를 마련한다.**
            
            가능하면 보호자–자녀 2쌍 이상을 모집해 앱의 작동 여부와 추천의 유용성을 검증한다. 모집이 어려우면 대체 평가 방법을 마련한다. 전문가 인터뷰만으로는 충분하지 않다.
            
        - **한 아이에게만 맞는 추천을 피한다.**
            
             공통 추천 체계에 아이별 기록과 선호를 반영하는 방향을 검토하고, AI 추천이 자폐 아동에게 적절한지 분석한다.
            
        - **기록 항목(Onboarding, Food Card 등)은 전문가 의견을 받아 정한다.** 어떤 정보를 수집해야 추천에 도움이 되는지 구분한다.
        - **ㅣ개발 범위는 iOS만으로도 가능하다.** OS보다 일관된 구현과 충분한 기술적 깊이가 중요하다. 서버 프로토타입은 현재 단계에서 필수는 아니다.
    - **사용자 평가 및 개선 방향**
        - **구현 후 평가와 개선을 최소 한 차례 진행한다.** 초기 목표를 달성했는지 검증할 평가 기준을 세우고, 테스트 결과를 앱에 반영한다. 특히 데이터가 적은 상황에서 AI 추천 기능을 어떻게 평가할지에 집중한다.
        - **보호자 피드백을 일찍 받는다.** 앱 전체 사용 경험뿐 아니라 일부 기능만 먼저 보여주고 의견을 받아도 된다. 그 결과를 바탕으로 개발 우선순위를 정한다.
- **모바일 스택 변경**
    - 모바일 앱 개발 스택을 Kotlin에서 **React Native(Expo)**로 변경하고, iOS와 Android를 모두 지원한다.
    - AI 모델을 기기에서 직접 실행하지 않고 API endpoint를 통해 연동한다고 생각했을때, 기존에 RN을 사용하지 않았던 이유가 사라짐.
    - 앞으로 모집에 Android. iOS 제한을 두지 않는 것으로 @2022-16228@snu.ac.kr
    - on-device 모델 쓰게될 경우에도 각 네이티브 모듈 디버깅만 꼼꼼하게 하면 괜찮을듯!
- [ ]  스케쥴표 업데이트

### 진행상황

- 도연
    
    [luna 진행상황 ](https://app.notion.com/p/luna-3f0582b3bbeb809fb680d535f6b2bfd5?pvs=21)
    
    → 이번 iteration에서
    
     A,B,C 디자인 확정 (미구현 부분 확인)
    
    D, E, F wireframe 정도로 구상해보는 것 일단 목표
    
- 재민
    - 추가 진행상황 없지만 10/9까지 할수있을듯
    - 도연한테 free-tier 계정 받아다가 healthcheck API 뚫어보기
- 해찬
    - 디자인 나온데까지 core functionality 있는 프로토타입 구현완
    - run-through 가능
- 서연
    
    [Requirement Specification v1](https://app.notion.com/p/Requirement-Specification-v1-3e8582b3bbeb80299a2acba9ac6b01fd?pvs=21)
    
    - 개발규칙 못함 ㅜㅜ
    - gpu server / openai credit 관련 문의, 받아냈다

##@ TO-DO

- 프로젝트 관련 자문을 구할 수 있는 자폐 관련 교수진 or 전문가 찾아보기
    - 추후 컨택

### 조교님 Feedback

- 잘 작동하는지를 평가할 수 있는 체계를 마련을 해서 앱을 점검해서 보여주는 걸 요구하고 있고, 모아지면 좋겠다는 생각이 드는데, 어려울 것 같다는 건 인지를 하고있다(모으기) 한 pair가 구해진 거죠? 미국인
- 선호가 너무 제각각인데 한 아이를 위해서 맞춰져서 디자인이 되면 다른 자폐아에게 추천이 나갈지 알 수 없기 때문에, 부모를 위한 것이라고 하면 이해는 되지만 추천 기능이 좋다고 인식이 되어야 할 것 같은데, 적어도 2 pair 정도는 되면 좋겟다. 전문가만으로는 어렵다.
- 진짜진짜 못 구했다 << 그에 상응하는 무언가를 하면 그걸 고려해서 평가를 할텐데. 너무 특수한 사용자를 위한 앱이다보니 우리도 판단하기 어렵다
- iOS로 개발해도 된다
- mass customization같은 거로 할 수밖에 없다 데이터를 많이 못 모으기 때문에
- AI에 많이 의존을 할텐데, 그게 자폐아들에게 정말로 괜찮은지 분석을 잘 할 수 있었으면 좋겠다
- 기록하는 정보들이 어떤 게 중요하고 어떤 게 안 중요한지 coaching을 받으면 좋겠다

- 딱 잘라 말씀드리기 어렵긴 한데, 전문가와 인터뷰를 해서 디자인 하는 것은 권장되나, 수업이다보니 잘 작동하는지 평가할 수 있는 체계가 있어야 하고, 그것을 요구하고 있음. 그런데 평가셋 구하기 어려울 것이라고 예상됨. 가장 걸리는 것은, 자폐 아동의 선호 양상이 제각각인데, 한 아이를 위해서 디자인이 맞춰진다면 다른 자폐 아동들에게 잘 추천이 될지 알 수 없어서. 기록이 유효하게 쓰이려면 추천 기능이 괜찮다고 생각이 되어야 할 텐데. 적어도 두 Pair 정도는 모였으면 좋겠다. 전문가 의견 만으로는 테스트하기가 힘들다. 못 구해진 상태에서 프로젝트를 하게 되면 그것에 상응하는 무언가를 하게 되면 그것을 고려해서 평가하긴 하겠지만 너무 특수한 사용자를 위한 앱이다 보니 쉽게 얘기해드리기 어렵다.
- iOS로만 해도 된다. 일관적으로 구현할 수 있으면 됨. 구현의 양과 기술이 충분하다고 하면 OS는 상관이 없다.
- 결국 되게 특수한 대상을 사용자로 하기 때문에, 니즈가 얼마나 있을지도 모르고. 실제 새로운 게 들어왔을 때 잘 받아들이고 하는 분들은 biased된 집단임. 다양한 기능들에 대해 관심있고, 열려있을 텐데 그런 걸 고려했을 때, 너무 특수하다보니 특수함에 갇혀서 일부 사용자에게만 맞춰지지 않으면 좋겠다.
    - 추천의 두 가지
        - 추천의 System은 모두가 같은데 History가 들어가는 게 있음. mass customization.
        - 추천의 알고리즘 자체가 달라질 수 있음.
        - 추천 알고리즘 로직이 LLM에 의존 많이 하게 될 것 같은데, 자폐 아동들한테도 괜찮은 건지 확실히 할 필요가 있음. 이 부분에서 깊이를 확보하는 게 중요해보임.
- 디자인, 프로토타입은 잘 만들어진 것 같음.
- 기록하는 정보의 종류가
    - 어떤 걸 수집할지 어떤 걸 수집하지 않을지 잘 구분하는 게 필요한데, 거기서 전문가 의견을 많이 받을 것
- 서버 프로토타입은 지금 당장은 없어도 된다.
- 노션 등으로 문서 대체하여 작성할 수 있는지? ⇒ 내일 조교들간 미팅 이후 결정 사항 공유될 듯

#### Summary (Wrap-up)

- 만들고 나서초기 목표를 잘 달성하는지, 평가 체계를 만듥 테스팅을 잘 해서 그 결과를 반영하는 cycle이 돌았는지가 앱의 퀄리티에 큰 영향을 준다. 그 cycle을 한 번이라도 돌릴 수 있으면 된다. 그걸 목표로 하라.
    - AI 기능 자체를 잘 평가하는 걸 목표로 하자..
- 초기 구현을 잘 하는 건 spec을 잘 세우면 빠르게 할 수 있다. 신경 써야 하는 것은 만들고 나서 초기의 목적을 달성하는지 평가 체계를 잘 구축하는 것. 그 테스팅의 결과를 잘 반영하는 그 cycle이 돌았는지 여부가 중요하다. 테스팅의 3번째 수업 자료 - AI가 테스트 코드를 짜는 게 있고, AI의 기능을 어떻게 테스트해야 하는가 후자가 어렵다. 데이터가 많지 않기 때문에… 그것을 신경을 많이 쓰는 게 좋겠다.
- 우리 팀이 보호자들 먼저 컨택하고 있는 게 바람직하다.
- 앱 전체의 사용 리뷰를 물어볼 수도 있고, 기능 일부에 대한 피드백을 먼저 받는 것도 하나의 방법. 빠르게 피드백 받아서 어디에 자원을 집중할지를 결정하는 것도 하나의 방법.

- 평가지표
    - 제출물마다 기준이 딱 있어서 맞췄냐를 평가하진 않고
    - 개선점을 피드백 줄 것인데, 그것이 서로 잘 소통해서 개선이 필요하다고 인정이 되었는데 잘 반영되었는가
    - 마지막의 앱 퀄리티
    - 마일스톤으로 신경쓰면 좋을 게
        - 누적테스팅
        - Heuristic Evaluation, UAT, 그 때 나온 결과 바
        - UAT는 숫자로 볼 수 있는데 그것이 반영되었는가가 숫자로 반영될 수 있어서, 항목별로 순위 매기면 따라간다.
        - UAT를 하는 시점에서는 그냥 객관적으로 성공 실패를 따지게 되고, 그것의 결과에 따라 개선이 되었는지를 중점으로 보게 된다.
        - Final 프로포절 기준으로 평가하게 됨.
        - 어떤 부분이 어려울지 조교들이 파악하고 있는데, 그걸 기준으로 정량적으로 들어가는 부분이 있을 것
    - 
- 팀당 200불 크레딧. AI 사용량 많지 않을 듯한데…

</details>

<details>
<summary><b>[10/9] Iter1 마감 / Iter 2 Kickoff</b></summary>

### 논의사항

- 기획 검토
    - Meal-checkin에서 Track Separately를 빼고
    ->
    여기서 재료를 먼저 선택하게 한 다음 (What ingredient do you want to compare?)
    ex. 계란말이에서 5개 선택지 (Egg, .., Butter)
    ->
    선택한 재료에 대해서만 Eaten / Tasted ... 분류 input 이 생긴다.
    ex. egg를 선택해야 계란에 대해서 Eaten / Tasted / Untouched / Unclear row가 생기고, 그걸 선택할 수 있다.
    - food entity는 food item 전체로서 sensory trait + ingredient 크게 두 축의 정보를 가진다
        - Food Feature ⇒ 같은 Food에 대해서라도 사용자마다 다르게 기록되고 (중앙 Food DB가 없다, 중앙 식재료 Ingredient DB만 있다)
            - 결국 사용자의 불호와 관련된 요인을 식별하는 게 목표이기 때문에, After-meal Review에서 편식에 관여한 요인만 입력받는 걸로.
            - Sensory + Ingredients + Food Presentation + Serving Note
            - Ingredients
                - 불호라고 밝힌 Ingredient까지 받는다.
                - Ingredients가 송송 썰렸는지 깍둑 썰렸는지까지는 받지 않고,
        - ingredient 개별에 대한 정보 (serving note? 대파가 송송썰렸는지 깍둑 썰렸는지) 까지는 받지 않고,
        - ingredient의 불호 / 선호 유무는 알아야 하므로 이 ingredient를 after-meal review단계에서 비교 대상(Eaten/Untouched…등 분류)이 될 수 있도록 한다
    - Ingredient
        - 중앙 Ingredient DB : 이게 어떤 음식 종류인지,
            - allergy / gluten-free 등의 hard filtering rule을 식재료에 적용할 수 있게 하기 위한 그런 식재료에 대한 객관적인 정보들만
        - Ingredients별로 사용자의 선호도
            - Eaten / Uneaten 비교 데이터 형식으로.
    - Food Item 추천 시에는 LLM의 parameterized knowledge에 의존
        - Meal check-in에서 개별 Food item의 trait을 받을 필요는 없다.
        - 어떤 Food 안에 어떤 Ingredient가 있는지는 우리가 가지고 있지 않고 그에 대한 것은 LLM의 판단을 믿는다.
    

- **Iteration 1 마감** : 10/9 (금)
    
    → 할 일이 더 남았는지 확인 필요 (buffer)
    
- **Iteration 2 Kickoff**
    - 기간: 10/10~10/23
    - **Goal given**: Implementation and Testing
        - Implementation and Version Control
        - Tracking and Documentation
            - Write Design Documentation, Testing Documentation, AI Collaboration Report
        - AI Feature Evaluation
    - **주요 일정**
        - ~10/19 Midterm Presentation Submission
            - Presentation on 10/21 or 10/26
            - Demonstrate the core user flow end-to-end
            - Present what you have built, tested, learned so far
    - **유의사항**
        - Implementation & Testing을 위한 코드는 동시에 PR하도록 유념해주세요!
            - 나중에 test code만 따로 짜야할 필요 없도록…
        - Record what you have built, tested, **learned so far**
            
            ⇒ 매 회의별로 진행 상황 공유하실 때 AI Collaboration 사례도 함께 공유 부탁드려!
            
    - [ ]  각자 시험기간 파악
    - [ ]  정기 회의 일정 조율
        - 매주 월, 수 17:00 대면
        - 매주 토 24:00 비대면, 비동기 스크럼
    - PRD를 더 가독성 높게 작성할 방법?
        - 와피스 템플릿
            
            [기능 명세서 작성 가이드라인 (1)](https://app.notion.com/p/1-3f4582b3bbeb80bcb94af70b39ad0f4c?pvs=21)
            
            [팀원 일괄 수정 (2)](https://app.notion.com/p/2-3f4582b3bbeb803aaaaec8f823f54897?pvs=21)
            
    - Data Source를 하나로 정해두자
        
        → Notion의 개별 조사 문서들을 Github docs로 자동화?
        
- task identification, task breakdown
    - Main Consideration Factors
        - 10/19 Midterm Presenation slides submission
            - Demonstrate the core user flow end-to-end
        - Implementation
        - Version Control
        - Tracking and Documentation
    - [ ]  @김재민 노션 문서와 Github 레포 Wiki 동기화 파이프라인
    - [ ]  기능 목록 특정
    - [ ]  CI/CD 파이프라인 구축
- [ ]  PM 인수인계
- 계획 공유 및 조율
- 이번 Iteration의 목표 설정

### 진행상황

- 서연
    - ta meeting 준비 및 발표
    - 추가 문서 제출물 준비
        
        [AI Collaboration Report v1](https://app.notion.com/p/AI-Collaboration-Report-v1-3e8582b3bbeb80758cc5cbae57f75f69?pvs=21)
        
- 재민
    
    [Personal Recommendation Implementation](https://app.notion.com/p/Personal-Recommendation-Implementation-3f4582b3bbeb80418aa9c81fa85276fc?pvs=21)
    
- 해찬
    - Design Documentation
        - https://github.com/snuhcs-course/swpp-2026-project-team-08/wiki/Design-Documentation
    - Prototype 제작
        - “RN으로 바꾸자”를 “RN으로 프로토타입을 다시 만들자”로 받아들였는데 아니었나..?
            - 근데 마침 목요일이 한가해서 프로토타입을 만들어왔어요
        - RN: https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/2
            - WEB 미리보기: https://nurturebites.netlify.app/
            - Android APK: https://drive.google.com/drive/folders/12CwzV3tQxwRe6z4KVRdWUtB65CEEom2e?usp=sharing
        - Android: https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/3
    - 협업 규칙, Git Workflow 제작
        - https://github.com/snuhcs-course/swpp-2026-project-team-08/pull/1
- 도연:
    - figma section ABC implemented → need to go through it together as a group
        - bought 3000+5000credits.. 피그마 오늘부터 new ai credit policy is implemented
    - contact list of professionals that we actually CAN contact

### TO-DO

</details>
<hr>

## Iteration 2
<details>
<summary><b>[10/12] Iter2 1차 회의</b></summary>

### 논의사항

#### 온보딩 Sensory Profile

- **온보딩에서 Sensory Profile 정보를 어느 정도까지 입력받을지**
    - 현재 조사 결과 (식단 추천 로직 관련 조사 결과 ) 를 바탕으로 음식의 냄새·식감·소리·표면 특성 등을 세분화해 질문할 필요가 있는가?
        - 냄새를 현재 조사처럼 여러 유형으로 나누거나
            
            !image.png
            
        - *chemosthesis*, *composition*, 음식 표면의 구멍 같은 특성을 묻는 것들이 실제로 도움이 될까?
    
    ⇒ 사용자가 답하기 어렵거나 기능 상 불필요한 항목은?
    
- **현재 sensory profile에서 음식 정보 없이 감각 특성만 묻는 방식 →**
    - 일반적인 감각 선호를 먼저 입력받는 방식이 추천 결과를 왜곡할 가능성은 없는가?
    
    **→** 
    
    - 특정 음식에 대한 반응이 두드러진 경우, 해당 음식과 반응을 `After meal review`처럼 사후에 (그치만 마찬가지로 온보딩 / 마이페이지에서?) 기록하도록 하는 방안
        - 음식 정보와 반응을 함께 저장하면 추천에 필요한 맥락을 더 정확히 확보할 수 있는가?

KakaoTalk_Snapshot_20261012_131919.png

KakaoTalk_Snapshot_20261012_131935.png

⇒ Sensory profile 온보딩에서 제외, reasons for refusal ? rejection ? 에서 따로 이유로 받기

(선택지가 너무 많은 이슈 → 나중에 전문가 자문 / or 유저 인터뷰 후 생각해보고 일단 모두 반영)

#### Exposure Tracker

Exposure tracker 기능을 기획에서 제외하는 것의 제안

→ 아예 기획 상에서, 혹은 일단 iteration 2의 scope에서

- 이유 :
    - 특정 음식에 더 친숙해지는 것이 사실 추천 시스템에 있는 food chain logic으로도 가능함. 부모 유저가 따로 이 exposure tracker을 이용할까?
        - 기존에 SOS protocol을 이용하는 유저 케이스들이 충분히 관측되는가?
    - D. Recommendation / B. Meal Check-in / C. After-meal review 등의 기능들과 Exposure Tracker이 연결되면서 해당 기능들이 상당히 무거워지는 (복잡해지는) 느낌.
    - Exposure Tracker 기능으로 인해, 한 문제에 대한 solution이 두 가지로 나뉘어 제시되는 듯한 느낌. / 기존 기능과 별도로 노는 느낌
        - 첨언 : 앱의 core user flow에도 포함되지 않는다

⇒ 일단 기획에서 제외, 이후 testing 과정에서 유저 피드백 상 필요하다고 판단되면 (ex. sos protocol을 개인적으로 이용하는 부모들의 case가 많이 관측된다는 등) 이후에 포함할 것을 고려

### TO-DO

luna’s random page (10/14 meeting창이 만들었으면 거기로 옴길께)  

E. Meal History — 기능 명세서

F. Meal History — 기능 명세서 (1)

F- **My Page & Child Profile — 마이페이지 및 아동 프로필 관리**

questions to ask: (F) 

1. better ui of the page→ time
2. the possiibility from ‘**미완성 meal log draft가 있는 경우 possibility’**
3. what does category - text mean


</details>

<details>
<summary><b>[10/14] Iter2 2차 회의</b></summary>

### 논의사항

- **기능 축소**
    - **after-meal review :** 사진 입력 후 ai analysis 아예 제외
        
        → 사유 :
        
        1. 의미있는 4개의 분류 중 사실상 `eaten`, `untouched` 만 ai가 정확하게 분류할 수 있을 것 같으며 해당 분류는 chip 형태로 선택하는 것이라, 별로 입력이 그렇게 번거롭지도 않음. 또 아이가 무슨 음식을 얼마만큼 먹었는지는 부모가 가장 잘 앎.
        2. 해당 기능을 구현하는데 드는 / analysis 단계가 user flow에서 발생시키는 추가적인 overhead 비용에 비해 제공되는 value가 적음. 
    - **meal-check in :** *사진 입력 후 ai analysis를 iteration 2에서 제외* → 이후 여력이 된다면 포함시키기
- **Task 추가, 재배분**
    - Ingredient DB 구축의 필요성 → @정해찬 / 학생 / 컴퓨터공학부
    - wireframe 토대로 PRD 수정 → @허서연
        
        → PRD 공통된 db schema → @정해찬 / 학생 / 컴퓨터공학부 
        
    - A, B, C figma 확인 + 추가 수정사항 반영 → @허서연
        
        → A, B, C 변경사항 prototype에 재반영 및 server 구현 → @정해찬 / 학생 / 컴퓨터공학부 
        
- 루나 e wireframe question

### TO-DO

- 추가 :
    
    Ingredient DB 구축 계획  - @정해찬 / 학생 / 컴퓨터공학부 
    
    → ~10/17

</details>

<details>
<summary><b>[10/16] 중간점검</b></summary>

#### 10/16 논의
luna: 
1. G: 1. tutorial → we can’t implement it since our features are not run through, wait until everything is done / its not important as well b. data privacy page is hard to implement since we didnt discuss through 
    
    → 미루기 ✔️
    
2. ai collab report→ make another page on notion? or is there other place to right
</details>

<details>
<summary><b>[10/17] 중간 점검</b></summary>
간단하게 진행 상황 점검
</details>

<details>
<summary><b>[10/21] Sync</b></summary>

#### 10/21 논의
- testing document?
    - 우리 무슨 testing을 하고있죠?
- **프로젝트 전체 진행상황 점검**
    - **iteration 2 목표** : 뾰족해진 기획/디자인 + end-to-end working prototype
    - 프로젝트 전체 타임라인
        - ~11/2 : Heuristic Evaluation
            - ~11/1 : APK file with all core features
        - 11/16, 11/18 : UAT
            - ~11/13 : APK file with all promised features
        
        → 1일 ~ 13일 사이에 테스터 피드백을 들을 수 있으면 좋을듯
        
- **cover하지 못한 부분 / iter 3에서 커버할 부분**
    
    <aside>
    ⭐
    
    iteration 1~2에 모두가 갈려나간 (?) 덕분에 … 현재 나머지 iteration들은 더 여유 있게 진행할 수 있을 듯
    
    </aside>
    
    - personal recommendation logic의 testing 기준 마련
    - 단순 unit test code가 아닌 testing pipeline
    - tester 추가 모집
        - user interview
            - coffee chat ?
    - 앱 배포를 위한 데이터 사용 약관 등 확정
        - 배포 시점 → 배포를 처음 하는게 오래 걸리니까 원활한 유저 인터뷰를 위해 일단 배포 신청부터?
    - Product QA + 개선사항 정리
- **남은 iter 2에서 보완할 부분들**
    
    → 밑에 TODO들만 마무리, 새로 일 진행 X
    
- 우리도 AI 코드 리뷰?
    - 코파일럿?

- 10/21 조교님 피드백
    - 발표 요지
        - 식재료라도 DB를 갖춰서 restriction을 지키도록 할 예정
    - 기획이 Iteration 1~2에서 많은 비중을 차지하게 되었는데, 그렇게 하게 된 이유나 동기가 있는지?
        - 기획 흐름 구체화하는 게 중요하다고 생각되어서…
        - 서연님이 PM일 때 최대한 구체화…
    - AI 기능을 빼는 것은 긍정적으로 봄.
        - 굳이 사람이 쉽게 할 수 있으면 Accuracy 떨어지는 걸 넣을 필요 없는 것 같다.
            - 은행앱에서 신분증 인식, 그 정도 돼야 쓰는 게 낫지 사람이 고치게 할 거면 안 쓰는 게 차라리 좋은 듯
    - 코드 리뷰할 때 어떤 점을 중점적으로 보았는지 발표 때 언급해주면 좋겠다.
        - test 케이스의 경우에는 human manual review 필요한 것 같다.
        - 코드 리뷰 프로세스도 잘 정해보면 좋겠다.
        - 문제가 발생했을 때 리뷰 프로세스를 되돌아보게 될 수도 있다.
    - 테스팅 기준을 마련하는 게
        - 한 팀이라도 섭외를 잘 해서, 앞으로의 개선점을 잘 뽑아내는 걸 중점적으로 해야할 것 같다.
        - 진짜 좋다라는 걸 보여주기는 쉽지 않다고 생각하는데, 유익한 유저 개선점을 받아서 그걸 반영하는 게 중요할 것 같다.
    - Final Presentation 가서도
        - 다른 팀들이랑 동일 선상에서 평가하기가 쉽지 않다.
        - 중요한 부분을 잘 인식하고 있다고 본다.
            - UI/UX가 중요하다는 점을 잘 인식해서 개선한 것으로 보임.
    - 좋다고 생각하는 앱이 뭔지를 서로 얘기하는 게 중요하다
    - 중요한 건, 유저 테스트를 받아서 나온 지적들을 잘 반영하는 것
        - 조교들이 꼼꼼하게 체크한다.
            - UI/UX가 쓸만한가
            - AI의 성능이 괜찮은가
                - AI가 성능이 안 괜찮다면 그 앱을 내면 안 됐어야 하는 것.
                - 스코프를 잘 좁히는 게 중요.
</details>

<details>
<summary><b>[10/23] iter 2 마무리 + iter 3 kickoff</b></summary>

# [10/23] Iter 2 마감 / Iter 3 Kickoff

Date: October 23, 2026

### 진행상황

#### 제출물

- [x]  Req Spec
- [x]  Design docs
    - [x]  Client
    - [x]  Server
    - [x]  AI
- [x]  Testing docs
    - [x]  Responsibility & Schedule
    - [x]  Client
    - [x]  Server
- [x]  Daily Standup Meeting Log
- [x]  Working Demo
    
    Create a separate branch named `iteration-2-demo` and push your working demo code to this branch.Include a `README.md` file in the root of the branch containing:
    
    - **How to run your demo**
        - Clear setup and execution instructions
        - The development/execution environment you used
    - **What your demo demonstrates**
        - Features implemented
        - Major progress made during Iteration 2
    - **A short demo video**
        - Show the key functionalities of your implementation.
        - The video does not need to be polished or professionally edited. It just needs to clearly demonstrate that the key features are working.
- [x]  **eTL Submission**
    - **Requirements & Specifications (PDF)**
        - Filename: `team{X}-iter2-reqspec.pdf`
        - Example: `team7-iter2-reqspec.pdf`
    - **Design Documents (PDF)**
        - Filename: `team{X}-iter2-design.pdf`
        - Example: `team7-iter2-design.pdf`
    - **Testing Documentation (PDF)**
        - Filename: `team{X}-iter2-testing.pdf`
        - Example: `team7-iter2-testing.pdf`
    - **Project Schedule (XLSX)**
        - Filename: `team{X}-iter2-schedule.xlsx`
        - Example: `team7-iter2-schedule.xlsx`
    - **AI Collaboration Report (PDF)**
        - Filename: `team{X}-iter2-AI-collaboration-report.pdf`
        - Example: `team7-iter2-AI-collaboration-report.pdf`

### 논의사항

- AI Module Testing
- Test Responsibility / Schedule
    - For each component (or architectural layer), name the team member responsible for writing and maintaining its tests.
    - State your policy for new code (e.g., the author of a feature writes its tests and submits them in the same PR).
- Iteration 2 목표 달성 여부 및 회고
    - [ ]  구체화된 기획 / 디자인
    - [ ]  end-to-end working prototype
- Iteration 2 남은 Task들
    - [ ]  Ingredient DB 구축 - @정해찬 / 학생 / 컴퓨터공학부
    - [ ]  AI suggestion 구현 마무리 - @김재민
    
    → Iteration 3으로 넘기기
    
- 주석을 AI가 매 커밋마다 새로 달고 있어서 좀 통일하면 좋겠다~

### Iter 3 TO-DO
<aside>
⭐

**iteration 3 기간 (Testing, Evaluation) : 10/24~11/6**

- **11/1** 핵심 기능 포함 APK ****
    - **→ 11/2 Heuristic Evaluation**
- **11/13** 약속한 전체 기능 포함 APK ****
    - **→ 11/16·11/18 UAT**

**Iter 4 :** 11/7 ~ 11/20

</aside>

#### Timeline

> 
> 
> - Sprint 1 — 10/24 ~ 10/28
> - Sprint 2 — 10/29 ~ 11/4
> - Buffer (Spurt) — 11/5 ~ 11/6

<aside>
⭐

**주요 회의 일정 - @김재민** 

- 10/26 (월) 강의 끝나고 바로 대면 - 테스팅 + 코드 리뷰 분담
- 10/28 (수) 오후 5시~7시 대면
- 10/31 (토) 비대면 점검
    - 29~30 도연 안된다고 함
- 11/2 (월) 오후 5시~7시 대면
- 11/4 (수) 오후 5시 대면
- 11/5 (목)  대면 모각작 + wrap-up
    - 금요일에 제가 안되어서..
</aside>

#### Iter 3 Goal & Tasks

**Iteration 3의 목표 및 Task들**

- 핵심 기능 갖춘 APK 완성 — 핵심 사용자 흐름이 end-to-end로 동작
    - [ ]  현재 확인된 Critical 버그들 고치기
    - [ ]  기획 및 디자인 추가 수정사항 반영
    - [ ]  클라이언트 CD
    - [ ]  Personal Recommendation 개발 마무리
    - [ ]  식재료 DB 개발 마무리
    - [ ]  데이터 활용 방침 및 약관 마련
    - [ ]  Demo 배포 시작 - Google play store, App store
- 평가 체계 마련
    - [ ]  Personal Recommendation 평가 체계 마련
        - 추천의 유용성, 기록과의 정합성, restriction 준수 등을 어떻게 평가할지?
    - [ ]  Requirement specification에 있는 user scenario 바탕으로 demo QA checklist 마련
- 사용자 feedback 수집 및 반영
    - [ ]  실사용자 추가 모집 노력 — tiktok에 추가 사용자 모집하기
    - [ ]  현재 모집된 사용자 다시 연락
        - [ ]  이 유저 통해서 추가 테스터 모집 불가할까?
    - [ ]  테스터 모집 시 실제 테스터에게 무엇을 요청할 것인지, 앱을 어떻게 전달할지 등 checklist 및 guideline 마련
- 테스팅 / 코드 리뷰 체계 수립
    - [ ]  각자 테스팅 담당 업무 분담, 수행
    - [ ]  10/26 월 회의에서 코드리뷰 체계 관련 논의
        - [ ]  코드 리뷰에서 중점적으로 확인할 항목 및 역할을 iter 3때 정하기
        - [ ]  Test case의 적절성을 사람이 검토 (from TA feedback) 하는 것?

**Iteration 4로 넘길 Task들**

- [ ]  한국어 번역 UX 점검 — 토스 ux 라이팅 참고
- [ ]  UI/UX 검토 및 최적화
- [ ]  Personal Recommendation 평가 수행
- [ ]  Iter 3 Demo QA checklist 수행 후 수정, 재검토
- [ ]  실제 사용자 feedback 수집 및 반영

</details>

<hr>

## Iteration 3

<details>
<summary><b>[10/26] Iter3 1차 회의 (Kickoff)</b></summary>

### 진행상황

- 인터뷰 참여자에게 주말 인터뷰 가능 여부와 보상 방안을 전달했다.
- 조교님께 피드백받을 핵심 기능 영상과 인터뷰 질문지 초안을 마련했다.
- `iteration-2-demo` 브랜치의 변경을 `main`으로 반영하기 위한 PR을 진행했다.

### 논의사항

#### Iteration 3 목표 및 사용자 인터뷰

- 회의 사이의 기간을 짧은 작업 단위로 삼아 진행상황을 점검한다.
- Iteration 3에서는 핵심 기능의 유용성을 확인하고, Iteration 4에서는 실제 앱 사용 후 피드백을 받는 방안을 논의했다.
- 주말 인터뷰를 목표로 데모 영상과 질문지를 준비하고, 수요일에 TA 피드백을 받는다.
- 참여자에게 요청할 활동과 보상 조건을 구체화한다.

#### Heuristic Evaluation 및 배포 준비

- 핵심 사용자 흐름의 치명적인 오류를 수정하고, 변경된 기획을 PRD와 코드에 반영한다.
- 사용자 시나리오와 PRD를 바탕으로 데모 QA 체크리스트를 마련한다.
- 앱 배포를 위한 데이터 활용 방침·약관과 클라이언트 CD를 준비한다.

#### 코드 리뷰 및 테스트

- 코드 작성자는 자신이 작성한 코드를 설명할 수 있어야 하며, PR 전에 가독성·역할 분리·로직 오류·테스트 누락을 점검한다.
- 도연의 구현을 재민이, 재민의 구현을 해찬이, 해찬의 구현을 서연이, 서연의 구현을 도연이 검토하는 순환 리뷰안을 논의했다.
- 기존 코드의 테스트 범위를 보강하고, 커버리지 측정 방법과 개선 방안을 다음 회의에서 논의한다.
- AI 이력 주석은 수정 위치마다 남기는 대신, 한 PR에서 파일별로 하나씩 최상단에 기록하기로 했다.

### TO-DO

- [ ] 도연: 주말 인터뷰 일정 조율 및 TA 피드백을 반영한 질문지 준비
- [ ] 재민: A~C 기능의 오류 목록 정리 및 데모 QA 체크리스트 마련
- [ ] 서연: Iteration 2 데모에서 확인된 오류 수정, 추천 로직·식재료 DB 리뷰
- [ ] 재민: 테스트 커버리지 개선 방안과 문서 관리 방안 정리
- [ ] 팀: 데이터 활용 방침·약관 및 클라이언트 CD 준비

원문: [10/26 Notion 회의록](https://app.notion.com/p/405582b3bbeb80a5910df20e8cbbac23)

</details>

<details>
<summary><b>[10/28] Iter3 2차 회의</b></summary>

### 진행상황

- 데모 영상과 인터뷰 질문지 초안을 준비했으며, 중요한 질문을 10개 내외로 추리는 방안을 논의했다.
- 인터뷰 예정 참여자의 응답이 늦어 대체 참여자와 전문가 섭외를 진행 중이다.
- 발표 피드백으로 음식에 대한 최종 확인 책임을 보호자에게 안내할 필요성과, LLM의 대상 사용자군에 대한 편향 가능성을 공유했다.

### 논의사항

#### 인터뷰 질문 및 TA 피드백

- 인터뷰의 목적을 구체화하고, 일반적인 식사 어려움과 해당 아동이 특별히 겪는 어려움을 구분해 질문한다.
- 보호자가 현재 식사를 준비하는 기준과 문제 해결 방식을 먼저 파악한다.
- 기능을 나열해 의견을 묻기보다, 실제로 겪는 문제와 연결해 어떤 기록이 도움이 될지 질문한다.
- 식사 기록을 남길 여유가 있는지, 보호자가 어떤 기준으로 잘 먹었다고 판단하는지 확인한다.
- 상세 사용 흐름에 대한 평가는 앱을 직접 사용한 뒤 진행하는 방향으로 준비한다.

#### 구현 및 테스트 준비

- 모집된 사용자가 영어권인 점을 고려해 영어를 우선하고, Iteration 4에 한국어 지원을 보강하는 방안을 논의했다.
- 채식 유형 질문의 표현을 다듬고, 클라이언트의 다국어 지원 구조와 패턴을 확인한다.
- DB ERD에 대한 공통 이해가 필요하므로 다음 날 별도 설명회를 진행한다.
- 커버리지 지표의 의미와 목표 설정 방법을 정리해 테스트 지침을 마련한다.
- 추천 평가를 위해 가상 사용자와 시나리오에 따른 모범 사례 5건을 준비한다.

### TO-DO

- [ ] 재민·서연·해찬: 10/29 DB ERD 설명회 진행
- [ ] 재민: ERD 충돌 해결, 추천 서버 코드 리뷰 반영 및 A~C 기능 작업
- [ ] 도연: 해찬과 코드 리뷰 진행 및 인터뷰 참여자 추가 연락
- [ ] 해찬: 커버리지 측정 지표와 테스트 지침 정리
- [ ] 서연: 다음 수요일까지 추천 모범 사례 5건 준비
- [ ] 재민: 업무 분배표·Project Schedule·Meeting Log 갱신

원문: [10/28 Notion 회의록](https://app.notion.com/p/406582b3bbeb8022ae5cf7df6b21e6e5)

</details>

<details>
<summary><b>[10/29] Iter3 DB ERD Sync 회의</b></summary>

### 논의사항

#### 식전·식후 기록 흐름

- 음식 등록과 식후 결과 입력을 한 단계로 합치는 방안을 논의했다.
- 현재 변경 비용이 크고 통합 시 오히려 복잡해질 수 있어, 사용자 인터뷰와 사용 관찰 후 판단하기로 했다.
- 식전·식후 중 언제 기록하는지, 나누어 기록하는 방식이 불편하지 않은지 확인한다.
- Meal Check-in은 간단하게 유지하고, After-meal Review에서는 편식에 관여한 요인 위주로 입력받는 방향을 재확인했다.

#### 식재료 DB와 추천 입력

- 중앙 Ingredient DB는 알레르기·식이 제한 판정에 필요한 객관적인 정보를 관리한다.
- 코드에서 제한에 해당하는 식재료를 제외한 허용 목록을 구성해 LLM에 전달하는 방식을 논의했다.
- 판정 관계는 `ALWAYS`, `NEVER`, `DEPENDS_ON_PRODUCT`로 구분한다.
- 허용 목록에 필요한 재료가 빠지지 않도록 데이터 범위를 점차 확대한다.
- 온보딩의 Food Allergies와 Other Dietary Restrictions에서 `Other` 항목을 제거하기로 했다.
- 추천 대상은 개별 식재료가 아닌 음식이며, 식사 기록·리뷰에서 발급된 `food_id`를 `target_ids`로 전달한다.
- 특정 음식 안의 어떤 재료를 싫어했는지에 대한 맥락은 추천에 반영할 수 있어야 한다.

#### 데이터 구조와 용어

- `Presentation`은 `Cooking Method`, `Serving Note`는 `Additional Details`로 명칭을 정리한다.
- 분리된 `meal_foods`와 `review_food_results`를 합치고, 리뷰 상태와 결과를 함께 관리하는 방향으로 정리한다.
- 자주 발생하거나 사용 흐름상 예상 가능한 오류에는 일반적인 실패 문구보다 구체적인 대처 방법을 안내한다.
- 공통 모델을 공유하고, 각 구현은 해당 모델을 기준으로 맞춘다.

### TO-DO

- [ ] 서연: PR 리뷰 반영 및 병합
- [ ] 재민: DB ERD 통일 및 공통 모델 공유
- [ ] 해찬: 식재료 DB 구축
- [ ] 재민: 10/31까지 추천 로직 구현

원문: [10/29 Notion 회의록](https://app.notion.com/p/408582b3bbeb80f0be85fb1953ced48f)

</details>

<details>
<summary><b>[10/31] Iter3 3차 회의</b></summary>

### 진행상황

- DB ERD 설명회와 PR 동영상 확인, 도연·해찬의 코드 리뷰를 진행했다.
- 사용자 인터뷰는 일정 확정에 어려움이 있어 추가 연락을 진행 중이다.
  - 실시간 인터뷰가 부담스러운 참여자에게는 데모 영상과 구글폼으로 의견을 받는 방안을 논의했다.
- 테스트 커버리지의 line, branch, function 지표를 공유했다.
  - 지표를 고르게 개선하되, 입력과 출력이 있는 로직의 테스트를 우선 보강한다.
  - 클라이언트는 Provider·API·UI 계층을 구분해 테스트 문서를 작성 중이며, 서버 테스트 지침도 마련할 예정이다.

### 논의사항

#### Heuristic Evaluation 준비

- APK 제출 기한은 11/3이며, 11/2~11/3에 QA와 오류 수정을 집중적으로 진행한다.
- 추가로 DB 구조를 크게 바꾸기보다 사용자에게 드러나는 문제를 먼저 수정한다.
- 이미 합의한 ERD 변경은 `refc/db-migration-1030` 브랜치를 기준으로 반영한다.
- QA 항목의 우선순위를 정하고, 사용자 피드백에 따른 추가 구조 개선은 이후에 검토한다.

#### 추천용 식재료 허용 목록

- 제품에 따라 식이 제한 해당 여부가 달라지는 `DEPENDS_ON_PRODUCT` 재료의 처리 방식을 논의했다.
- 우선 해당 재료는 허용 목록에서 제외하고, 적용할 식이 제한에 대해 `NEVER`로 분류된 재료만 LLM에 전달한다.
- 채식 유형도 먹을 수 있는 범주를 고르는 방식보다 먹지 못하는 항목을 선택하는 방안을 검토했다.

### TO-DO

- [ ] 재민: 11/1까지 QA 항목의 우선순위 정리
- [ ] 재민: A~D 기능 작업 및 추천 서버 코드의 리뷰 반영
- [ ] 해찬: 식재료 DB 구축 및 테스트 지침 정리
- [ ] 서연: 다음 수요일까지 가상 사용자·시나리오 기반 추천 모범 사례 5건 준비
- [ ] 도연: 사용자 연락 지속 및 인터뷰를 대체할 구글폼 작성 시작
- [ ] 재민: 전문가 자문을 위한 연락처 확인

원문: [10/31 Notion 회의록](https://app.notion.com/p/408582b3bbeb80599527e23ceeb8f50e)

</details>

<details>
<summary><b>[11/2] Iter3 4차 회의</b></summary>

### 진행상황

- 일부 인터뷰 후보의 응답 지연·참여 거절로 일정 확정이 어려워, 데모 영상과 설문을 활용하는 방안 및 추가 전문가 연락을 진행 중이다.
- QA 과정에서 식재료 관련 테이블과 구현 간의 관계를 파악하기 어려운 문제가 확인됐다.
- 추천 모범 사례를 공유하고 채식 관련 내용과 한국어 표현을 점검했다.

### 논의사항

#### Heuristic Evaluation 및 실기기 QA

- 사진 촬영, 사진 보관함·파일 선택, APK 빌드를 실제 휴대폰에서 확인한다.
- HE에 사용할 기기를 준비하고, 재민·도연은 11/4에 휴대폰을 지참한다.
- HE의 노트북 준비 사항은 조교님께 질문했다.

#### 식재료 데이터 전달

- 해찬은 별도 PR 대신 `ingredient`, `ingredient_restriction` 원시 데이터를 JSONL 파일로 정리해 재민에게 전달한다.
- 식재료 DB 형식을 맞추고, 이를 사용하는 구현을 정리한다.

### TO-DO

- [ ] 팀: 막판 QA 및 확인된 오류 수정
- [ ] 팀: 실기기 사진 촬영·선택 및 APK 빌드 확인
- [ ] 해찬: 식재료·식이 제한 판정 JSONL 데이터 전달
- [ ] 재민·도연: HE용 휴대폰 준비
- [ ] 해찬: 전문가 자문을 위한 연락처 확인 및 미국 앱스토어 출시 관련 요건 조사

원문: [11/2 Notion 회의록](https://app.notion.com/p/40b582b3bbeb80838eade6f3493471b9)

</details>

<details>
<summary><b>[11/5] Iter3 5차 회의 (마감 준비)</b></summary>

### 진행상황

- HE와 TA 미팅에서 받은 피드백을 공유했다.
- AI 추천 평가를 위한 모범 사례와 판정 기준 초안을 검토했다.
- 11/6 23:59 제출에 맞춰 Wiki 문서, 평가 자료, 일정표와 데모를 정리한다.

### 논의사항

#### Heuristic Evaluation 피드백

- Meal History의 Difficulty를 태그로 표시하고, 태그 제목을 일관되게 보여줄 필요가 있다.
- 추천을 거부한 경우 대안 추천을 제시할 필요가 있는지 검토한다.
- Meal Log에서 기록을 이어 작성한 뒤 뒤로가기를 누르면 Home으로 이동하는 동작을 점검한다.
- Saved Suggestion 상세 화면에서 핸들을 잡아 움직일 수 없는 문제를 수정한다.

#### AI 추천 평가 준비

- 가상 사용자 정보와 모범 추천을 바탕으로 평가 사례를 마련한다.
- 먼저 5건을 검토한 뒤 30건으로 확장하는 순서로 준비한다.
- 출력 형식은 스키마 검증으로, 알레르기·식이 제한 준수는 재료 정보에 기반한 규칙으로 확인하는 방안을 정리한다.
- 추천의 작은 변화, 선호·거부 기록과의 정합성, 설명의 근거와 시도 방법은 고정된 기준에 따라 평가한다.
- 정확히 같은 문장을 생성하는지만으로 통과 여부를 판단하지 않는다.
- 평가 사례·판정 기준·통과 기준을 실행 전에 확정하고, 실행 설정과 결과를 재현할 수 있도록 문서화한다.

#### UAT 및 TA 피드백

- UAT 대상으로 온보딩, 식사 기록, 추천 생성, 저장된 추천 활용, Meal Log 캘린더의 5개 흐름을 후보로 정리했다.
- 각 사용자 시나리오의 통과 조건과 테스트 절차를 구체화한다.
- TA 피드백에 따라 구현을 통합할 때 기준이 되는 명세를 명확히 하고, 테스트 커버리지 목표는 품질과 투입 시간을 함께 고려한다.
- 화면의 일관성과 디자인 정합성은 자동화된 테스트 외에 사람이 직접 사용하며 검토한다.
- 사용자 모집이 어려운 상황에서는 문헌·설문을 활용하고, 전문가 미팅을 통해 추가 개선하는 방향을 논의했다.

### TO-DO

- [ ] 재민: 요구사항·설계 문서와 DB ERD 갱신, PDF 준비
- [ ] 재민: UAT 사용자 시나리오 5개 구체화
- [ ] 서연: Testing Documentation에 AI 평가·UAT 계획과 HE 주요 결과 정리
- [ ] 도연: 검토된 모범 사례를 바탕으로 AI 평가 사례 30건 준비
- [ ] 팀: HE 결과 XLSX와 AI Collaboration Report 취합
- [ ] 해찬: Daily Standup Meeting Log 및 Project Schedule 갱신
- [ ] 해찬: `iteration-3-demo` 브랜치, 실행 안내 README 및 데모 영상 준비
- [ ] 팀: 제출 파일 형식과 이름을 확인하고 `team8-iter3.zip`으로 취합

원문: [11/5 Notion 회의록](https://app.notion.com/p/40c582b3bbeb80a9b9cdfbed8db97acc)

</details>

<hr>

## Iteration 4

<details>
<summary><b>[11/9] Iter4 1차 회의 (Kickoff)</b></summary>

### 진행상황

- Iteration 3 잔여 과제(HE QA 보완, 인터뷰, 마켓 배포 조사, 테스트 기준, 추천 로직)를 점검했다.
- Iteration 4를 UAT 중심 기간(11/9–11/20)으로 잡고, UAT 일정을 11/16·11/18로 확정했다.
- 제출물(AI Collaboration Report, Project Schedule 등)을 11/19까지 미리 분담하기로 했다.

### 논의사항

#### Iteration 4 목표

- HE·자체 테스트에서 나온 QA를 반영하고 구현한다.
- 추천 로직을 구체화하고, 좋은 추천이 되도록 프롬프트를 다듬는다.
- Unit / Integration / AI Module / UAT 기준을 Testing Documentation과 맞춰 정교화한다.
- 이정은 교수님 면담은 11/23 14:00–14:30 Zoom, 김소윤 교수님·자폐 당사자 연구원 면담은 11/26 Zoom이다.

#### 스프린트와 역할

- Sprint 1 (11/9–11/15): HE QA 구현과 테스트 코드. 회의는 11/9 14:40 대면, 11/11 첫 수업 후 대면.
- Sprint 2 (11/16–11/20): 추천 관련 UAT. 회의는 11/16 수업 후, 11/18 첫 수업 후 대면.
- 11/13에 APK와 UAT Sheet를 제출한다.
- 재민은 해결된 QA Ticket을 확인하고 종결하며, AI Module·가드레일 로직을 점검한다.
- 도연은 QA Ticket을 검토하고, 교수님 면담 자료와 질문지를 준비한다.
- 해찬은 QA Ticket 32–36을 반영하고, 식재료 DB를 영어화하며 서양 재료를 보강한다.
- 서연은 Google Play / App Store 배포를 시작하고, 추천 품질 테스트 기준을 세운다. 와플 애플 계정 사용은 허용됐다.
- 코드 리뷰는 해찬·재민·서연이 함께 진행한다.

### TO-DO

- [ ] 재민: QA Ticket 점검 및 종결, AI Module·가드레일 점검
- [ ] 해찬: QA Ticket 32–36 반영, 식재료 DB 영어화
- [ ] 서연: 앱 마켓 배포 시작, 추천 테스트 기준 정리
- [ ] 도연: QA 검토, 교수님 면담 질문지·자료 정리 및 발송
- [ ] 팀: 11/19까지 제출물 분담 초안 준비

원문: [11/9 Notion 회의록](https://app.notion.com/p/2b2238f2407c82bca514810024292dc8)

</details>

<details>
<summary><b>[11/11] Iter4 2차 회의 (빼빼로 데이)</b></summary>

### 진행상황

- QA Ticket 32–36 반영은 완료했다.
- 식재료 DB 영어화는 동작은 되나 시간이 더 걸려, 다음 날까지 이어가기로 했다.
- UAT Sheet는 리스크 우선순위로 작성 중이다.
- 교수님 면담 PPT는 컨펌 후 목요일에 발송한다.

### 논의사항

#### UI와 UAT

- 식전 음식 목록(review food items) UI/UX를 개선하고, 도연이 구상·구현을 이어간다.
- UAT Sheet를 작성한 뒤 TA에게 연락한다.
- 같은 저장 추천을 두 끼에 연결한 뒤 추천을 삭제해도 식사 기록에 남는지 확인한다.
- Safe Food를 20개 이상 넣으면 프롬프트만 길어지고, 추천 품질은 LLM에 달려 있다.
- 자폐 관련 커피챗 연락을 진행한다.

#### 일정

- 11/13 APK + UAT Sheet 제출, 11/16 UAT #1, 11/18 UAT #2.

### TO-DO

- [ ] 도연: 교수님 PPT 컨펌 후 목요일 발송, UAT Sheet 작성 및 TA 연락, 식전 음식 UI 개선
- [ ] 재민: QA Ticket 점검, AI Module 프롬프트·가드레일 디버깅(가드레일 워크플로는 11/15까지 동작 확인)
- [ ] 해찬: 식재료 DB 영어화 완료, Meal Check-in 테스트 자동화 시도 후 11/12 공유
- [ ] 서연: 앱 마켓 배포 진행
- [ ] 팀: 자폐 커피챗 연락

원문: [11/11 Notion 회의록](https://app.notion.com/p/854238f2407c82a4b833014724d063fb)

</details>

<details>
<summary><b>[11/16] Iter4 3차 회의</b></summary>

### 진행상황

- 교수님 PPT 발송, UAT Sheet 작성, QA Ticket 점검, Ticket 32–36 반영, 배포 착수, Meal Check-in 테스트 시도를 마쳤다.
- 도연이 식전·식후 저장 6화면, 어려움 사유, 식전 음식 추가 UI를 급히 수정했다.
- 가드레일 LLM 워크플로 디버깅이 통과해, 서연이 PR을 확인하면 머지할 수 있다.
- 온보딩 테스트는 요구사항에 맞춰 갱신했고, 식후 검토 테스트는 이어서 검토한다.

### 논의사항

#### UAT와 제출

- 오늘 UAT에서 급한 항목부터 코드에 반영한다(서연·해찬).
- UAT Sheet는 목요일까지 작성하고 컨펌받는다(도연). TA 안내에 따라 Before/During/After UAT 절차를 지킨다.
- AI Collaboration Report는 목요일까지 작성한다.
- 수요일 TA 미팅 PPT는 화요일 23:59까지 채운다. 재민은 LLM 워크플로·가드레일·프롬프트·피처 테스트, 서연은 배포 현황, 해찬은 식재료 DB와 테스트 케이스를 적는다.

#### 기술 작업

- Iteration 4에 필요한 데이터 로그 위치를 코드에 남긴다(해찬).
- 가드레일 워크플로는 공용 LangSmith 계정으로 확인한다.
- 테스트 스킬 자동화는 한계가 있어 사람이 검토한다. 식전 기록까지 됐고, 식후 검토 테스트를 이어서 본다.
- AI Module은 목요일 교수님 면담 이후 갱신한다.

#### 일정

- 김소윤 교수님 미팅은 목요일 13:00–13:30 Zoom으로 변경됐다.
- 커피챗은 금요일 오후 10시 블록이다.
- 시험 기간 전에 작업을 끝낸다. 도연은 12/9 21시–12/10 종일 일정이 있어 그 전에 담당 작업을 마친다. 포스터는 12/8–12/9쯤 완료를 목표로 한다.

#### UAT 피드백

- 온보딩에서 기타 알레르기 입력, 알레르기와 식이 제한 구분, Safe Food 중 원인 미상의 크래시, 같은 음식 중복 추가를 점검한다.
- Caregiver 조리법에서 `baked_roasted`처럼 값이 합쳐져 나온 사례를 확인한다.

### TO-DO

- [ ] 서연·해찬: UAT에서 급한 이슈 코드 반영
- [ ] 도연: UAT Sheet 목요일 컨펌, TA PPT 한국어 스크립트 준비
- [ ] 팀: AI Collaboration Report 목요일까지 작성
- [ ] 해찬: Iteration 4 데이터 로그 위치 정리, 식후 검토 테스트 검토, 식재료 DB 영어화
- [ ] 재민: 가드레일 PR 머지 가능 여부 확인, TA PPT에 LLM 작업 현황 기록
- [ ] 팀: 금요일 커피챗, 목요일 교수님 면담

원문: [11/16 Notion 회의록](https://app.notion.com/p/661238f2407c8260889b0102dcae26c7)

</details>

<details>
<summary><b>[11/18] Iter4 4차 회의</b></summary>

### 진행상황

- UAT #2와 TA 미팅을 진행했다.
- Iteration 4 제출 파일과 Wiki 갱신 담당을 나눴다.

### 논의사항

#### Alpha testing 시나리오

- 현재 5개 시나리오를 그대로 갈지 검토한다.

#### Iteration 4 제출물

- Requirements & Specifications PDF `team8-iter4-reqspec.pdf` — 서연
- Design Documents PDF `team8-iter4-design.pdf` — 재민
- Testing Documentation PDF `team8-iter4-testing.pdf` — 해찬
- UAT XLSX/PDF `team8-iter4-uat.xlsx`, `team8-iter4-uat-analysis.pdf` — 도연
- Project Schedule XLSX `team8-iter4-schedule.xlsx` — 도연
- AI Collaboration Report PDF — 도연

#### GitHub Wiki 갱신

- AI Module 업데이트 — 재민
- 완료된 UAT Sheet와 acceptance testing — 도연
- Unit / Integration testing — 서연·해찬

#### 다음 일정

- 11/19 제출 자료를 완료한다.
- 내일(11/19) 오후 11–12시 미팅 전에, 도연이 TA 피드백을 어떤 방향으로 반영할지와 역할 배분을 정리한다.

### TO-DO

- [ ] 서연: Requirements & Specifications, unit/integration 테스트 정리
- [ ] 재민: Design Documents, Wiki AI Module 업데이트
- [ ] 해찬: Testing Documentation, unit/integration 테스트 정리
- [ ] 도연: UAT 시트·분석, Project Schedule, AI Collaboration Report, 피드백 반영 방향·역할 배분 초안
- [ ] 팀: 11/19 11–12시 미팅 및 제출 자료 완료

원문: [11/18 Notion 회의록](https://app.notion.com/p/fba238f2407c83d1a343014a6bc0866e)

</details>

<details>
<summary><b>김소윤 교수님 인터뷰 11/19</b></summary>

### 진행상황

- 김소윤 교수님과 NurtureBites의 목적, 사용 흐름, 추천 로직, 프로필 입력 항목을 자문했다.
- 대상 연령(2–13세), 왜 자폐 아동 부모를 위한 앱인지, 감각 이슈와 에이전시, 당사자·부모 인터뷰 필요성을 논의했다.

### 논의사항

#### 앱의 목적

- 아이디어는 좋으나, 앱이 부모의 기록 도구인지, 다음 식사 추천인지, 다양한 음식을 먹이는 교정 도구인지 목적을 다시 정해야 한다.
- 무조건 다양한 음식을 먹이는 방향은 잘못된 마음이다. 목표는 아이가 무엇을 좋아하는지 탐색하는 과정이어야 하고, 부모의 압박 없이 아이의 에이전시가 들어가야 한다.
- 부모가 아닌 당사자 인터뷰도 필요하다. 한 명이라도 구해 타당도를 보는 것을 권했다.

#### 프로필과 감각

- 편식의 주된 축은 알레르기가 아니라 감각, 특히 식감이다. 프로필에 감각 항목이 부족하다.
- Safe Food는 가족 식생활보다 감각적으로 괜찮은 음식군에 가깝다.
- 카세인·글루텐 제한은 유행이 지난 편이며, 의학적 이유가 있을 때만 반영한다. 자폐를 줄이려고 유지하는 식단은 앱이 따라갈 내용이 아니다.

#### 추천 방식

- 해산물 냄새 → 생강 찜처럼 조리 한 단계는, 감각이 강한 아이에게 같은 거부로 남을 수 있다.
- 작은 변화가 “싫어하는 음식을 어떻게 먹일까”가 되면 위험하다. 다음 한 끼를 고르는 쪽에 가깝게 가야 한다.
- 13–14세 상한은 높다. 연령대를 낮추라고 했다.

### TO-DO

- [ ] 팀: 앱 목적(탐색·기록 vs 교정)을 다시 정리한다
- [ ] 팀: 감각(식감)을 프로필에 반영하고, 불필요한 식이 선호를 줄인다
- [ ] 팀: 추천을 작은 조리 변화에서 한 끼 후보 쪽으로 재검토한다
- [ ] 팀: 연령 상한을 낮출지 정하고, 당사자·부모 인터뷰를 계속 구한다

원문: [김소윤 교수님 인터뷰 11/19](https://app.notion.com/p/3c4238f2407c8215ace4017f8f93a355)

</details>

<details>
<summary><b>[11/19] interview insight meeting + final iteration 4</b></summary>

### 진행상황

- 교수님 인터뷰 인사이트를 정리하고, Iteration 4 제출물 남은 파일을 나눴다.
- 앱 목표를 “아이가 좋아하는 것을 탐색하는 과정(부모 압박 없이)”으로 맞추기로 했다.

### 논의사항

#### 고칠 점 (인터뷰 반영)

- 프로필을 알레르기·식이 제한·식생활·세이프푸드 중심에서, 감각(특히 식감) 앞으로 옮긴다.
- 쓸모 없는 식이 선호(예: 글루텐프리)는 줄이고, 알레르기와 해외용 비건 등은 남긴다. 식감 허용/비허용 화면과 optional hate-food 이유를 추가한다.
- 추천에서 강제·허위를 뺀다. 작은 조리 변화 대신, 어려움 이유와 감각 프로필을 바탕으로 한 끼 전체를 제안하는 쪽으로 간다.
- 카드 앞면: 음식 이름, why this may help(탐색 제안·해당 나이대에 왜 이 음식인지), serving tip. 뒷면: 재료와 조리 과정.
- 식후 리뷰 직후 추천을 빼고, 메인에서 “오늘 뭐 하지” 진입을 둔다.
- 연령 상한(13–14세)을 낮춘다. 2세처럼 선택이 어려운 나이와 초등 이후를 나눈다.

#### 역할

- 재민: Iteration 5에서 한 끼 추천 로직과 감각 프로필 반영
- 해찬: 메인 “준비 전에 오늘 뭐 하지”, 식후 체크인에서 추천 제거
- 서연: 온보딩 감각 프로필과 연령 변경
- 도연: 연령·감각 프로필 브레인스토밍

#### Iteration 4 제출

- Requirements & Specifications PDF — 도연·서연 (UAT 피드백을 Notion에 반영)
- Design Documents PDF — 재민
- Testing Documentation PDF — 해찬, 테스트 기준은 서연
- UAT XLSX/PDF, Project Schedule, AI Collaboration Report — 도연

### TO-DO

- [ ] 도연: 연령 범위와 감각 프로필 브레인스토밍
- [ ] 재민: 한 끼 추천 로직 + 감각 프로필 반영
- [ ] 해찬: 메인 “오늘 뭐 하지”, 식후 추천 제거
- [ ] 서연: 온보딩 감각 프로필·연령, Testing 기준, reqspec UAT 반영
- [ ] 팀: 남은 Iteration 4 제출 파일 완료

원문: [11/19 interview insight meeting](https://app.notion.com/p/94f238f2407c83b09a9e814b44f3d88d)

</details>

<hr>

## Iteration 5

<details>
<summary><b>[11/20] Iter5 1차 회의 (Kickoff)</b></summary>

### 진행상황

- Iteration 5 목표를 UAT Round 2, Alpha testing, 김소윤 교수님 인터뷰 반영으로 정했다.
- 기간을 Sprint 1(11/20–11/22), Sprint 2(11/23–11/29), Sprint 3(11/30–12/4)로 나눴다.
- 제출물은 Req-Spec, Design Doc, Testing Doc, UAT Round 2, Project Schedule, AI Collaboration Report다.

### 논의사항

#### Iteration 5 목표

- UAT Round 2를 준비하고 결과를 반영한다.
- Alpha testing을 진행하고 결과를 반영한다.
- 김소윤 교수님 인터뷰를 반영한다. 추천을 받고 바로 음식을 만들기는 어려우므로, 메뉴 추천은 saved suggestion으로 둔다.
- 유저 모집은 지금 해도 앱에 크게 반영하기 어렵지만 도움은 된다. 자폐 아동과 부모 LLM Persona를 민감도·요리 실력 등에 따라 단계별로 만들고, 앱을 사용·평가하게 하는 시스템을 검토한다.

#### 추천 로직 재설계

- 재민이 추천 로직을 다시 만들고, 필요한 변경과 소요 시간을 가늠한다.
- 추천 근거는 After Meal Review outcome에서 안 먹은 음식의 특성, Hate Food와 그 재료의 특성을 피하는 것이다.
- “이 나이대에 맞는 음식”은 씹기, 영양, 선호하는 맛 등을 조사해야 한다.
- 프롬프트만 고치는 방안도 검토한다. 이때 LLM이 판단한 아이 분석과 무작위로 고른 부분을 함께 남긴다.

#### 역할

- 재민: 추천 로직 재설계
- 해찬: Suggestion 위치 이동, Round 2 UAT Sheet 제작(uat-analysis 참고), Feature Testing 마무리
- 서연: 온보딩을 sensory profile·hate food 중심으로 수정, LLM Persona 활용 방안 조사
- 도연: User Story를 Testing Document·Req-Spec에 반영, 새 suggestion 기능 Figma
- Age Range는 Req-Spec에서 명확히 정한다.
- 11/23(월) 14:00–14:30 이정은 교수님 면담은 도연이 진행한다.

#### 일정

- 11/23 UAT Cycle 2, 11/24 Lab 9 제출, 11/25 TA 미팅, 11/29 Beta Testing Plan·One Store 등록 완료
- 11/30 Alpha testing, 12/2 Quiz 3·Alpha/beta slot 신청, 12/4 Iteration 5 제출물 완성·UAT Round 2 snapshot
- Sprint 1: UAT 준비, Feature Testing, 열린 PR 2개 정리, User Story 갱신, Figma, Persona 조사
- Sprint 2: 김소윤 교수님 피드백 구현(온보딩, 추천 로직, 기능 변경), Alpha testing 준비, UAT Round 2 반영
- Sprint 3: 제출물 완료, Alpha 결과 반영

### TO-DO

- [ ] 재민: 추천 로직 재설계, 변경 범위와 소요 시간 산정
- [ ] 해찬: Round 2 UAT Sheet 제작, Feature Testing 마무리, Suggestion 이동
- [ ] 서연: 온보딩 sensory profile·hate food 수정, 주말 중 LLM Persona 활용 방안 조사
- [ ] 도연: User Story를 Testing Document·Req-Spec에 반영, 새 suggestion Figma(11/23 자정까지)
- [ ] 팀: 열린 PR 2개 정리, Age Range 확정

원문: [11/20 Notion 회의록](https://app.notion.com/p/41e582b3bbeb80f9b7dbecd535ef11c6)

</details>

<details>
<summary><b>이정은 교수님 인터뷰 11/23</b></summary>

### 진행상황

- 이정은 교수님께 NurtureBites의 앱 플로우, 추천 로직, 입력 항목을 설명하고 자문했다. 진행은 도연이 맡았다.
- 프로필 입력 항목의 부담, 좋은 추천의 기준, reasons for difficulty 선택지, 추천 표현의 주의점, 식후 반응 구분을 질문했다.
- 교수님은 동생이 자폐 당사자인 가족 경험을 바탕으로 의견을 주셨고, 김소윤 교수님 피드백과 변경 방향에 동의하셨다.

### 논의사항

#### 편식 원인

- 식감, 냄새, 색 같은 감각 때문에 안 먹는 음식이 많다. 야채가 조금만 들어가도 골라내는 경우가 있었고, 높은 확률로 식감이 원인이었다.
- 잘라 넣거나 숨기는 방법은 실제로 어렵다. 탄산음료만 먹는 등 식생활 균형이 맞지 않는 아이도 많다.
- Food chaining도 틀리지 않지만, 싫어하는 특성을 배제하는 바뀐 방향이 더 낫다. 견딜 수 있는 정도면 아이들은 먹는다.

#### 입력과 분석

- 부모도 아이가 왜 그 음식을 못 먹는지 모르는 경우가 많다. 가족인 교수님도 difficulty 이유에 답하기 어렵다고 했다.
- 따라서 reasons for difficulty·hate food 응답을 원하는 만큼 받기 어렵다. LLM이 식사 기록과 아이 데이터로 못 먹은 이유를 분석하고 추천까지 해야 한다.
- Difficulty는 대부분 optional로 두고, “모른다”도 쓸 수 있는 주관식으로 받는다.
- 탐색과 높은 점수 사이의 균형은 contextual bandit 문제로 볼 수 있다.

#### 앱의 목표

- 전문가 평가보다 앱의 사용성 평가가 훨씬 중요하다.
- 지금은 목표가 섞여 있고, 방향을 바꾸는 과정에서 목적과 framework가 흐려졌다. 작더라도 확실한 목표와 선행연구를 가지고 가야 한다.
- 목표를 “식사 기록 → 싫어하는 특성(식감, 냄새, 색 등) 분석 → 시도해볼 음식 추천”으로 좁힌다. 분석과 추천에는 food chaining처럼 최소한의 근거가 필요하다.
- 추천 음식에 대한 피드백으로 가설을 반복 검증해, 아이가 말로 하지 못하는 편식 원인을 찾도록 돕는다. 최종 목표는 caregiver가 편하게 음식을 탐색하게 하는 것이다.

### TO-DO

- [ ] 팀: Difficulty에 큰 “I don't know” 버튼을 넣고 서술형 입력으로 바꾼다
- [ ] 팀: 편식 이유를 카테고리로 추정하고 이유별 confidence를 다음 추천 LLM에 넣는 구조를 검토한다
- [ ] 팀: 앱 목표를 기록 → 특성 분석 → 추천으로 좁히고, 근거가 되는 선행연구를 찾는다

원문: [이정은 교수님 인터뷰 11/23](https://app.notion.com/p/421582b3bbeb80258c6ccc2373e96477)

</details>

<details>
<summary><b>[11/23] Iter5 2차 회의</b></summary>

### 진행상황

- 해찬: 온보딩부터 After Meal Review까지 Feature Testing을 보강하고 Req-Spec과 맞췄다. 클라이언트 커버리지는 74.15%에서 91.33%가 됐다.
- 도연: Req-Spec 초안을 수정했고, 해찬이 리뷰한다.
- 서연: Sprint 2 범위를 뺀 LLM Persona 조사 방법 설계를 마치고, LLM 테스트를 진행 중이다.
- 이정은 교수님 면담과 UAT Cycle 2를 진행했다.

### 논의사항

#### 이정은 교수님 피드백 반영

- Difficulty에 “I don't know” 버튼을 크게 넣고 서술형으로 바꾼다.
- 식사 기록을 바탕으로 LLM이 편식 이유를 카테고리로 나누고 이유별 confidence를 반환하면, 다음 LLM이 이를 반영해 음식을 생성한다.

#### LLM 수정 방향

- Profile 입력에서도 편식 성향을 추정한다.
- Meal-log Review의 Difficulty Reason을 객관식+주관식으로 받고, 카테고리만 들어온 응답은 LLM workflow가 세부 내용을 추정한다.
- 추천 시점에 지금까지 먹은 음식과 못 먹은 음식을 보고, 가능한 편식 이유별 확신도를 추정한다.
- 편식 성향 추정이 목표라면 confidence와 이유를 보여주는 Explore 탭이 필요할 수 있다. 품질이 좋으면 진행한다.

#### UAT Cycle 2

- 피드백은 Notion UAT ticket 2 페이지에 정리했다.
- 도연이 시트를 보고 QA Ticket을 만들어 배분하고, 각자 수정한 뒤 PR을 올린다.

#### 회의 일정

- 수요일–월요일 사이가 길어, 현황 공유와 방향 조정을 위해 금요일 21:00 비대면 회의를 추가했다.

### TO-DO

- [ ] 해찬: 신기능 디자인(도연 Figma)·Req-Spec 수요일까지 리뷰·확정, Suggestion 이동(~금), TA 미팅 준비(~수), APK 아이콘 깨짐 확인
- [ ] 서연: 온보딩 sensory profile·hate food 수정(~수), Difficulty 서술형 입력(~수), LLM Persona 테스팅(~다음 주 월)
- [ ] 재민: LLM 수정(~금), 추천 로직 Phase 1(선행연구 조사, 프롬프트 다듬기, 로그)
- [ ] 도연: UAT Cycle 2 QA Ticket 생성·배분, Telemetry 수집 항목 정리
- [ ] 팀: 금요일 21:00 비대면 회의

원문: [11/23 Notion 회의록](https://app.notion.com/p/421582b3bbeb80e6913eee9e7293b4de)

</details>

<details>
<summary><b>[11/25] Iter5 3차 회의</b></summary>

### 진행상황

- 재민: 음식 추천 로직 v2를 정리했다.
- 서연: Onboarding·Difficulty 기능과 Child Age를 수정했다. 재민의 리뷰·승인 후 배포에 반영한다.
- 도연: Telemetry 계획을 정리했다.
- 해찬: Home에서 Suggestion을 하는 신기능의 Req-Spec을 확정했다. APK 빌드 아이콘 깨짐은 이어서 처리한다.
- TA 미팅을 진행했다.

### 논의사항

#### 추천 로직 v2

- 온보딩에서 아이의 추정 편식 성향을 받지 않으므로, 우선 Meal Log 내용만으로 추정한다.
- 프로필 나이대 구간을 세밀하게 나누고, 나이대별 추천 음식 특성은 우선 LLM 프롬프트로 다룬다.
- 편식 성향을 Jev 모델이 따로 확률로 내는 대신, 추천 LLM이 한 컨텍스트에서 성향 추정과 이유 작성을 함께 한다.
- Jev 결과를 넘기면 Why this may help가 “확률이 높게 나왔기 때문에”처럼 쓰일 수 있다. 보호자의 추정과 실제 식사 기록의 공통점을 근거로 설명하는 쪽이 낫다.
- 추천은 요청당 1개를 만들고, 횟수 제한 없이 다시 시도할 수 있게 한다.

#### 조교님 피드백

- Parent agent에 초점을 맞춘다. 이 앱은 부모를 위한 앱이고 아이는 앱의 존재를 모를 수도 있으므로, Child Persona는 일반적인 자폐 아동 특성 정도로만 둔다.
- 네트워크가 끊겼을 때 이상 동작이 없는지 꼼꼼히 점검한다.
- LLM으로도 해결되지 않을 때의 대안과 A/B 테스트 근거를 준비한다.
- 발표 포스터는 섹션마다 강조점이 드러나야 하고, AI 기능으로 무엇이 어떻게 개선됐는지 Before/After를 직접 보여준다.

#### Telemetry 방향

- 사용자가 앱을 안 쓰는 이유(추천이 도움이 안 됨, 입력이 귀찮음, 잊어버림)를 구분할 수 있어야 한다. 입력 도중 나갔다면 그 기능이 귀찮은 것으로 본다.
- 기능별 사용 시간처럼 개선 방향을 이끌어낼 수 있는 데이터를 수집한다.
- 화면 간 비교, 통계를 보여주는 추천과 보여주지 않는 추천의 비교를 검토한다.

#### 일정

- 금요일까지 기능 개발을 끝내고 배포한다. 금요일 21:00 비대면 회의에서 확인한다.
- Persona 기반 User Acceptance Test는 Alpha·Beta 이후에 진행해도 된다(~월).
- AI Module Test는 LLM 분석 로그를 바탕으로 아이 persona 테스트 케이스와 평가 기준을 설계한 뒤 구현한다(금–월).

### TO-DO

- [ ] 재민: Onboarding·Difficulty PR 리뷰, 해찬 작업 리뷰 후 그 위에서 LLM 개발을 마쳐 main에 머지(~금)
- [ ] 해찬: Home Suggestion 이동, Testing Document의 User Story·UAT를 Req-Spec에 맞게 갱신, Beta Testing Plan(~일)
- [ ] 서연: 리뷰 후 수정 버전 배포
- [ ] 도연: 조교님 피드백으로 Telemetry 계획 갱신(~금), 구현(~주말)
- [ ] 팀: Firebase 로그인 후 설정 json 공유, Persona Test(~월), AI Module Test 설계

원문: [11/25 Notion 회의록](https://app.notion.com/p/422582b3bbeb8080803fe5ea3863dc62)

</details>

<details>
<summary><b>[11/27] Iter5 4차 회의</b></summary>

### 진행상황

- 재민: LLM 기능을 갱신했다. 다음 날 점심 전 완료를 목표로 하며, confidence는 95%다.
- 도연: Telemetry 계획을 갱신했다.
- 해찬: 담당 기능 구현을 마쳤다.

### 논의사항

#### 테스트 범위

- 여러 UI의 A/B Test는 사람 대상 Alpha에서는 하지 않는다. Beta의 LLM Persona Testing에서 할지는 Alpha 이후 정한다.
- 아이 persona 기반 AI Module Test는 “부모가 효용을 느끼게 하는 데 집중”하라는 피드백에 따라 우선순위를 낮춘다.

#### Persona 스크린샷 테스트

- 해찬이 페르소나를 설정하고, 서연이 페르소나별 Testing Module을 만든다(~수).
- 결과로 Telemetry, 사후 인터뷰, 추천 기능 리뷰를 뽑고, 추천 평가 기준을 함께 정한다.
- 월요일에 의문이 생기면 회의로 논의하고, 작업 분할이 필요하면 언제든 요청한다.

#### Telemetry

- Firebase Analytics·Crashlytics를 설정하고, 앱에서 찍어야 할 로그를 구현한다.
- Firebase 설정 파일은 git에 올리지 않고 압축해서 메신저로 공유한다.

### TO-DO

- [ ] 재민: 신기능 구현 완료(다음 날 점심 전)
- [ ] 서연: 신기능 배포, 페르소나별 Testing Module(~수)
- [ ] 해찬: 홈과 기능별 오프라인 동작 점검·개선, Req-Spec 갱신, 페르소나 설정, Beta Testing Plan(~일)
- [ ] 도연: Firebase 계정 생성, Analytics·Crashlytics 설정, Telemetry 로그 구현

원문: [11/27 Notion 회의록](https://app.notion.com/p/425582b3bbeb8048ad7ef440112f4269)

</details>

<details>
<summary><b>[11/30] Iter5 5차 회의</b></summary>

### 진행상황

- Alpha testing을 진행하고 피드백을 정리했다.
- Telemetry 최종 기록: 기존 필수 개인정보 동의로 tracking을 켜고, Alpha용 결과를 확정했다.
- Beta LLM Persona Test 준비와 Parent Personas를 정리했다.
- 오프라인으로 접속하면 앱이 왜 동작하지 않는지 알 수 없어, 네트워크 문제임을 명확히 표시하기로 했다.

### 논의사항

#### E2E 테스트 부재

- 클라이언트 테스트가 Mock 서버 응답에 기반해, 서버 API가 바뀌어 앱이 마비되는 코드여도 테스트는 통과한다.

#### Alpha testing 피드백 반영

- Dietary Pattern 버튼을 Radio 버튼으로 바꾼다.
- Suggestion으로 기록을 진행하거나 suggestion을 연결하면, 음식 정보와 재료를 자동으로 채운다.
- 추천을 한 번에 세 개 받고 원하는 것을 모두 저장할 수 있게 한다. 카드 스와이프 기능은 없앤다.
- `soft-set rice and egg squares`처럼 낯선 메뉴명이 비직관적이었다. 프롬프트를 영어로 쓰고, 레시피 제공은 보류한다.
- Sensory Profile은 뜻이 잘 와닿지 않아 Sensory Traits로 바꾼다. Oily와 겹치는 Greasy를 빼고, 비슷한 옵션이 더 있는지 점검한다.
- 상단 설명 문구(What made this food diff...)가 잘리는 문제를 고친다.
- Meal Calendar에 아이가 얼마나 잘 먹었는지 기준의 필터를 추가하고, 기본 날짜 선택을 해제한다. 검색창 placeholder에 음식명·재료명 검색이 잘 드러나는지 점검한다.
- After-meal 사진 화면에는 식후 사진만 두고, 섭취 평가 단계에서 식전·식후 사진을 비교해 보여준다. 사진이 없으면 빈 placeholder를 숨긴다.
- Use Now를 잘못 눌렀다가 돌아가도 suggestion이 사라지지 않도록 백스택을 유지한다.
- Acceptance History에서 meal check-in을 지운다.

#### 반영하지 않는 피드백

- 음식 자동 제안 요청이 많았지만, 향후 확장으로 둔다.
- Sensory Profile 대신 Safe Food를 넣자는 의견은 교수님 면담을 거쳐 설계한 부분이고, 프롬프트도 sensory profile을 절대 기준으로 보지 않으므로 유지한다.
- Meal Record 로딩이 길어 기록이 없어 보이는 문제는 넘어간다.
- 어떤 재료 때문에 잘 먹었는지 부모가 분석할 수 있는지에 대한 질문도 나왔다.

### TO-DO

- [ ] 도연: Telemetry 기록 확인·분석, Beta 대비 디버깅, metric 계산(~수)
- [ ] 서연: LLM Persona Testing 구현(~수)과 이후 인터뷰 방식 구상. 금요일까지 리뷰 결과를 담아 제출하고, 변화는 Iteration 6에 반영
- [ ] 해찬: 오프라인 접속 시 원인 표시(~수), Alpha testing 피드백 반영(~수, 늦어도 목)
- [ ] 재민: E2E Testing(~수, confidence 0.5, critical path는 아님)
- [ ] 재민: Testing Document(Jev 이미지 누락 확인)·Design Document를 바뀐 LLM에 맞게 수정, architecture 그림 개선(~금)
- [ ] 팀: 수요일에 문서 작성 배정

원문: [11/30 Notion 회의록](https://app.notion.com/p/426582b3bbeb80bfa356c00ab188b9a3)

</details>

<details>
<summary><b>[12/2] Iter5 6차 회의</b></summary>

### 진행상황

- 도연: Telemetry를 사후 분석하고, 동작하지 않던 부분을 고쳤다.
- 재민: E2E Testing과 문서 업데이트를 진행했다.
- 해찬: Alpha 피드백을 반영 중이다. 카드 크기를 키워 스크롤과 겹치지 않게 해 보고, 안 되면 카드를 가로로 넘긴다.
- 해찬: 오프라인에서는 기록을 Saved on this device 대신 draft로 남긴다.

### 논의사항

#### 머지와 일정

- 머지는 목요일 밤까지 끝낸다. PR #54(오프라인 사용 지원)는 재민, PR #57(페르소나 테스트 러너)은 해찬이 맡는다.
- Alpha 반영은 도연이 Claude 작업과 디자인 검토로 마무리한다.
- 토요일 21:00–22:00 비대면 회의에서 포스터 제작까지 태스크를 나눈다.

#### Iteration 5 제출물

- Testing Document (GitHub): UAT Cycle 2·Alpha testing·LLM Beta — 서연, E2E — 재민, Telemetry — 도연
- Req-Spec (Notion) — 해찬
- Design Document — 재민
- Demo Branch (머지 후) — 도연
- Daily Meeting Log, Project Schedule — 해찬
- AI Collaboration Report — 각자
- 제출 문서는 목요일 밤까지, Demo Branch·Daily Meeting Log·Project Schedule·AI Collaboration Report는 금요일까지 완료한다.

### TO-DO

- [ ] 재민: PR #54 머지(~목), Testing Document E2E, Design Document
- [ ] 해찬: PR #57 머지(~목), Req-Spec, Daily Meeting Log·Project Schedule(~금)
- [ ] 서연: Testing Document의 UAT Cycle 2·Alpha testing·LLM Beta
- [ ] 도연: Alpha 반영 머지(~목), Testing Document Telemetry, 머지 후 Demo Branch(~금)
- [ ] 팀: 토요일 21:00 회의, 각자 AI Collaboration Report(~금)

원문: [12/2 Notion 회의록](https://app.notion.com/p/42a582b3bbeb807b8df0f89ba6d1ed54)

</details>
