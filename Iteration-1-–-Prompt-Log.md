**Iteration 1 – Team Prompt Log**

**Team:** Team 8 (AZT) · **Project:** NurtureBites

Each member adds significant AI interactions below and cites their IDs in the team report. Seoyeon’s section contains three selected examples; the other sections are ready to fill. A placeholder means **pending input**, not “no AI use.”

**Shared recording rules**

- Preserve actual prompt wording. Label excerpts and missing replies; include the tool/model, date, output, review, and evidence.
- Current document text can show the resulting artifact, but does not establish the exact original AI response or sole authorship. Seoyeon’s entries use this distinction.
- Add direct manual edits and errors only when documented. For no AI use, say so and remove the unused entry template.

### Seoyeon Heo

**Contributor:** @허서연 · **Tool:** ChatGPT · **Model:** not recorded

#### SY-01 · Requirements specification — content and readability

**Date:** Conversation dated October 4, 2026; follow-up timestamp unavailable. **Task:** refine the specification and competitive landscape.

**Initial prompt — verbatim excerpt**

```
이 Final Project Proposal 의 내용을 Competitive Landscape에 반영해줘.
```

**Follow-up — complete visible text**

```
View the documents and make the contents more concrete (**but not verbose**), the text more **intuitive, organized and comprehensible**. Regard **readability** very highly. **Refrain from using abstract sentences**.
```

**Output / evidence:** Requirement Specification v1 — §1.1 records an editorial revision; US-16 and AC-16.1–16.4 specify trial behavior. Original assistant replies are unavailable.

**Review / lesson:** The follow-up added concrete readability criteria. A revision is documented, but the exact effect of this prompt is not isolated by a diff. Manual edits and time saved are unrecorded.

#### SY-02 · Clarify “trial link”

**Date:** October 4, 2026 · **Task:** explain how using a suggestion connects to a later record.

**Prompt — verbatim excerpt**

```
Here, what does creating trial link mean?
```

**Output / evidence:** Product Requirements Document (ver1) — D.6 “Record a try” defines confirmed use linked to a meal review or qualifying exposure attempt; saving an idea alone creates no trial. This is current artifact evidence; the original reply is unavailable.

**Review / lesson:** Seoyeon questioned an unclear term. This is a clarification case, with no confirmed factual hallucination or direct manual edit.

#### SY-03 · Check food-form matching

**Date:** October 4, 2026 · **Task:** clarify reuse of an existing Exposure Goal entry.

**Prompt — verbatim excerpt**

```
here, should checking for an existing Exposure Goal entry match be purely by simple string match or something more complex? if then, how?
```

**Output / evidence:** Product Requirements Document (ver1) — B.6 checks food identity and relevant preparation/form, with confirmation for uncertain matches. Name similarity alone creates no automatic link.

**Review / lesson:** Seoyeon challenged an underspecified matching rule. Original reply, exact revision diff, and manual edits are unavailable.

### Doyeon Kim

**Contributor:** @2022-16228@snu.ac.kr  · **Tool:** Figma · **Model:** not recorded

#### DY-01 · TO FILL — task / feature

- DY-01
    - **Date / tool / model:** October 2, 2026, tool: figma, model: undefined
    
    **Context supplied:** First made design by myself with figma for the ‘a’ section on child onboarding. Later realized that just by giving context to figma and designing is not sufficient and unaesthetic. Told figma to use the design provided by myself to implement the design for the other section parts.  
    
    - screenshot of the context 1:
        
        !Screenshot 2026-10-09 at 7.03.47 PM.png
        
    - screenshot of the context 2:
        
        !Screenshot 2026-10-09 at 7.04.01 PM.png
        
    - screenshot of the context 3:
        
        !Screenshot 2026-10-09 at 7.04.13 PM.png
        
    
    **Original prompt — paste verbatim**
    
    ```
    this is the prototype (screenshot 1 and 2) that i outlined with figma. i don't like it- not visually attractive. Follow the design (screenshot 3) i made and implement that design into the other sections of the screenshots. also this is the userflow as outlined in notion 
    ```
    
    **AI output / evidence:** 
    
    - ai output: ”I’ll first review all three references, then I’ll craft the complete meal check-in, review, recommendations, and weekly insights flow using the typography from pic 3.”
    
    **Human review / errors:** 
    
    - rejected some of the design features that figma gave (for example. font and color)
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    “okay i like it but follow the color scheme of blue. same font and style as the pic 3
    ```
    
    **Revision result:** 
    
    - the screenshot of the result (with the returned response “Done — I copied the orange/yellow version exactly into the blue palette, preserving its Poppins typography, layout, content, and all 12 screens.”):
        
        !Screenshot 2026-10-09 at 7.06.35 PM.png
        
    
    **Manual edits:** 
    
    - furthur edits were perfomed such as not following the exact logic outlined in notion
    
    **Benefit / limitation:** 
    
    - benefit: gives a general structure
    - limitation: doesn’t follow exact logic and wording
- DY-02
    - **Date / tool / model:** September 30, 2026, tool: Chatgpt, model: GPT-6 luna medium
    
    **Context supplied:** 
    
    - we have list of contacts to find the user; however, we need more professionals that was already not in the first 10 page of the google search
    
    **Original prompt — paste verbatim**
    
    ```
    i need to find out people in seoul natioanl unviersity- professionals such as 교수님들 who worked on 1. 자폐 식사 관련 2. 자폐 식이요법 등등 -> 이메일 하고 뭐하는 사람ㅇ니지 알려줘
    ```
    
    **AI output / evidence:** 
    
    - the chart shown:
    
    | 이름 | 서울대 소속·분야 | 관련성 | 이메일·연락 방법 |
    | --- | --- | --- | --- |
    | **홍순범 교수** | 서울대학교병원 소아청소년정신과 부교수 | 병원 진료 분야에 **자폐스펙트럼과 섭식장애**가 함께 명시되어 있어, 자폐 아동의 식사 어려움에 관한 임상적 관점을 문의하기 가장 적합한 후보입니다. 다만 병원 페이지에서 자폐 아동 섭식만을 전문 연구한다고 확인되지는 않았습니다. (snuh.org) | 공개 이메일은 공식 페이지에서 확인하지 못했습니다. 서울대병원 예약·문의 **1588-5700**으로 소아청소년정신과에 연락해 문의하는 방법이 있습니다. (search.snuh.org) |
    | **최형진 교수** | 서울대학교 의과대학 의과학과 교수 | 자폐 아동·청소년의 문제적 섭식 행동과 평가 방법을 다룬 **2024년 논문**의 공동저자입니다. 연구 분야는 뇌의 대사 조절과 음식 섭취 행동입니다. 자폐 관련 논문에 참여했지만, 임상 진료 담당자로 확인되지는 않았습니다. (LikeSNU) | **hjchoi@snu.ac.kr** (biomed.snu.ac.kr) |
    
    **Human review / errors:** 
    
    - there was professionals who weren’t engaged in autism research much. For example, 최형진 교수 ‘s reserach paper wasn’t focused on autisitic children or food consumption. it was related to brain research
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    list 3 more. the people you listed doesn't reflect autism research
    ```
    
    **Revision result:** 
    
    - “앞서 언급한 세 분을 제외하고, **추가 후보 3명**입니다. 다만 세 분 모두 자폐·식사 문제와 연결되는 정도가 다르므로 그 차이를 표시했어요…. *shows chart*
    
    **Manual edits:** 
    
    - no manual edits for the revised prompt was needed
    
    **Benefit / limitation:** 
    
    - benefit: people who didn’t popup at google search were all in the chatgpt. Made information accessible
    - limitation: some of the professors were not heavily related to autism in children or food habits. I had to manually filter out by researching their resarch paper
- DY-03
    - **Date / tool / model:** October 9, 2026, tool: chatgpt, model: chatgpt-6 luna medium
    
    **Context supplied:** 
    
    - i already made an explanation page regarding who we are and what we are trying to do. I needed the agent to write me a polite email in korean to reflect what we are doing
    
    **Original prompt — paste verbatim**
    
    ```
    i want to generate a korean email that im going to contact 기관들 to recruit for the interviews. can you write me an email to introduce us + what we are doign + why we ened them? in korean. ill send you a pdf about who we are and what we are lookign for.
    ```
    
    **AI output / evidence:** 
    
    - it outputted: 저희는 자폐 스펙트럼 아동의 식사 기록과 식단 계획을 돕는 안드로이드 앱 ‘한입자람(NurtureBites)’을 기획하고 있는 팀입니다. 아이의 식사 반응과 감각적 특성을 기록하고, 이를 바탕으로 보호자가 일상에서 참고할 수 있는 맞춤형 조리법과 식단을 제안하는 서비스를 준비하고 있습니다. 현재 서비스 기획에 보호자분들의 실제 경험을 반영하기 위해 사용자 인터뷰 참여자를 모집하고 있습니다. 감각 민감성, 식사 거부, 편식 등으로 어려움을 겪는 자폐 스펙트럼 아동의 보호자를 대상으로 약 30분간 이야기를 나누고자 합니다. 인터뷰에서는 평소 아이의 식사와 반응을 기록·관리하며 느낀 점, 매일 식단을 준비할 때의 어려움, 새로운 음식을 시도하는 과정과 한입자람의 서비스 아이디어에 대한 의견을 여쭙고자 합니다. 인터뷰는 보호자분의 선택에 따라 Zoom 또는 오프라인으로 진행할 수 있으며, 일정과 장소는 서로 협의해 정합니다. 보호자분들의 일상적인 경험을 듣는 것은 실제로 도움이 되는 기능과 식단 제안을 기획하는 데 중요합니다. 귀 기관에서 가능하시다면 관련 보호자분들께 모집 안내를 전달해 주시거나, 기관에서 허용하는 안내 방법을 알려주시면 감사하겠습니다. 참여 여부는 보호자분께서 직접 결정하실 수 있도록 안내하겠습니다.
    
    **Human review / errors:** 
    
    - some transitional parts were not cohesive
    - didn’t clearly define what university we are
    - didn’t clearly define what we are asking for them to do
    
    **Revised prompt — paste verbatim if applicable**
    
    ```
    thees some things, say that 1. 우리는 서울대 컴퓨터 공학 들 학생이다 2. shorten the description of what we are + interview. say that loook at 소개서 if anyones inteested 3. is it possible to upload the 공지 / within your group, who is experiencing this discomfort, please contact us
    ```
    
    **Revision result:** 
    
    - the chatgpt output: 안녕하세요, [기관명] [담당자명]님. 저희는 서울대학교 컴퓨터공학부 학생들로 이루어진 팀으로, 자폐 스펙트럼 아동의 식사 기록과 식단 계획을 돕는 앱 ‘한입자람’을 기획하고 있습니다. 서비스 기획에 보호자분들의 실제 경험을 반영하고자 인터뷰 참여자를 모집하고 있습니다. 혹시 귀 기관의 보호자 단체방이나 게시판 등에 모집 공지를 올리거나 공유해 주실 수 있을까요? 감각 민감성, 식사 거부, 편식 등으로 어려움을 겪고 계신 보호자분께서 관심이 있으시면, 첨부한 소개서를 살펴보신 뒤 저희에게 직접 연락해 주시도록 안내 부탁드립니다. 인터뷰는 약 30분이며 Zoom 또는 오프라인으로 진행할 수 있습니다. 일정과 장소는 참여자와 협의해 정합니다. 자세한 서비스 및 인터뷰 내용은 첨부한 소개서를 참고해 주세요. 공지 공유 가능 여부와 필요한 절차나 형식이 있다면 알려주시면 감사하겠습니다. 감사합니다.
    
    **Manual edits:** 
    
    - there were multiple manual edits made such as changing the tone. It sounded oppressive so i manually changed the phrasing of some parts such as us asking the person to upload the poster
    
    **Benefit / limitation:** 
    
    - benefit: fast, know that it won’t grammar mmistake
    - limitation: the transitional sentence, the level of politeness that it has to have

### Jaemin Kim

**Contributor:** @김재민

### JM-01 — To search the scholarstic grounding of the recommendation methods

**Date / tool / model:** 10.03. / ChatGPT / 5.6 High

**Context supplied:** PRD

**Original prompt — paste verbatim**

```
자폐 아동의 편식을 완화하기 위한 대안적 요법에 대해 이론적으로 탐구한 사례가 있는지 찾아줘
```

- **AI output / evidence:**
    
    네. 찾아보니 **자폐 아동의 편식을 “먹도록 강제하는 문제”가 아니라 감각적 회피·불안·새로움에 대한 회피 학습을 점진적으로 완화하는 문제로 재구성한 대안적 접근**이 여러 갈래로 연구되어 있습니다. 특히 지금 구상 중인 것처럼 음식별로 노출 수준을 기록하고 다음의 작은 단계를 제안하는 방식과 상당히 가까운 연구들이 있습니다.
    
    | 접근 | 핵심 이론 | 실제 연구 사례 | 현재 근거 수준 |
    | --- | --- | --- | --- |
    | **Graduated Exposure / Systematic Desensitization** | 먹는 것을 바로 요구하지 않고 `보기 → 가까이 두기 → 만지기 → 냄새 → 맛보기 → 먹기`처럼 공포·혐오 자극을 단계적으로 노출 | 한 ASD 아동에게 12단계 노출 hierarchy를 사용. 처음 **4개 음식 → 9개월 뒤 50개 이상**으로 repertoire가 증가했고, escape extinction을 사용하지 않았습니다. PMC | 유망하지만 주로 single-case 연구 |
    | **SOS (Sequential Oral Sensory)** | 감각 과민을 문제의 핵심으로 보고 **visual tolerance → interaction → smell → touch → taste → eating**으로 감각 경험을 점진적으로 확장 | 학교 기반 **Sensory Snack Time**에서 자폐 아동 19명을 12주간 중재하자 먹는 음식 종류가 증가하고 food refusal·mealtime difficulties가 감소했습니다. Frontiers | 이론적 타당성은 높지만 효과 연구는 혼재 |
    | **Food Chaining** | 이미 먹는 `safe food`와 맛·질감·색·온도 등이 조금씩 비슷한 음식을 연결해 “다리”를 놓음 | Fishbein 등은 극심한 편식 아동을 대상으로 **비위협적·가정 기반** food chaining을 제안했습니다. PubMed | 임상적으로 널리 쓰이나 강한 실험 근거는 아직 제한적 Sage Journals |
    | **FBT + CBT/Unified Protocol for ARFID** | 편식의 원인이 감각뿐 아니라 **불안·질식 공포·혐오·회피**라면 exposure와 정서 조절을 함께 다룸 | ASD+ARFID 아동·청소년 2명을 대상으로 가족치료(FBT)와 불안치료(UP)를 결합한 사례가 보고됐고, exposure hierarchy가 핵심 요소였습니다. 음식 다양성과 oral intake 개선이 관찰되었습니다. PubMed | 매우 흥미롭지만 case evidence 중심 |
    | **저압적 OT / 환경 조정** | 아이를 변화시키기 전에 식기·제시방식·환경을 조정해 불안과 sensory load를 낮춤 | 2026년 일본 특수학교 사례에서 7세 비언어 ASD 아동에게 익숙한 식기, 선호식과의 pairing, 저압적 접근 등을 사용해 학교에서 수용하는 음식이 **4종→24종**으로 증가했습니다. Taylor & Francis Online | 최신 single-case라 일반화에는 주의 |
    
    ### 특히 이론적으로 흥미로운 것은 “섭취”를 최종 목표가 아니라 연속적인 학습 상태로 보는 관점입니다
    
    전통적인 feeding intervention에서는 흔히 결과 변수를 **“한 입 먹었는가?”**로 잡습니다. 그런데 graduated exposure나 SOS 계열에서는 음식과의 관계를 대략
    
    **회피 → 존재 허용 → 상호작용 → 냄새 → 접촉 → 맛보기 → 삼키기**
    
    라는 연속적인 상태로 모델링합니다. SOS 자체도 `visual tolerance → interaction → smell → touch → taste → eating`이라는 6단계 hierarchy를 사용하며, 그 이론적 기제는 **systematic desensitization**, 즉 충분히 감당 가능한 강도의 자극부터 반복 경험시켜 회피 반응을 점진적으로 감소시키는 것입니다. Frontiers
    
    특히 흥미로운 single-case 연구에서는 이 논리를 더 명시적으로 사용했습니다. 기존의 `escape extinction`—아이가 거부해도 음식을 계속 제시하여 회피를 통한 탈출을 차단하는 방식—대신, **음식을 먹지 않아도 성공할 수 있는 단계**를 만들었습니다. 처음에는 단지 음식이 같은 방에 있는 것을 견디는 것부터 시작해 점차 접촉 단계를 올렸습니다. 연구자는 이런 접근이 아이와 보호자에게 덜 혐오적일 가능성이 있다는 이론적 장점을 제시합니다. PMC
    
    ### Sensory Snack Time은 꽤 좋은 실증적 예입니다
    
    이 연구에서는 음식의 texture·taste·temperature·smell 등이 ASD의 food selectivity와 관련된다는 가설에서 출발했습니다. 그래서 음식 거부를 단순히 “문제행동”으로 보는 대신, **불쾌한 감각 경험에 대한 적응적 반응일 수도 있다**고 해석합니다. Frontiers
    
    실제 중재에서도 아이에게 음식을 먹으라고 요구하지 않았습니다. 선호 음식에서 시작해 감각적으로 연결되는 음식을 순차적으로 보여주고, 교사가 음식을 만지거나 가지고 노는 행동을 모델링했습니다. 아이가 음식에 상호작용할 의무도 없었습니다. 12주 뒤 전체적으로 먹는 음식의 범위가 넓어졌습니다. Frontiers
    
    다만 여기에는 중요한 반례도 있습니다. **M-SOS와 ABA를 직접 비교한 6명 연구에서는 ABA군에서는 섭취가 증가했지만 M-SOS군에서는 증가하지 않았습니다.** 따라서 “감각 기반 접근이 이론적으로 매력적이다 → 효과가 입증됐다”라고 넘어가면 안 됩니다. 연구자들도 sensory/SOS 계열의 근거가 아직 충분하지 않다고 평가합니다. PubMed
    
    ### Food Chaining은 추천 알고리즘으로 옮기기 특히 좋은 아이디어입니다
    
    Food Chaining의 개념은 아주 단순합니다.
    
    **현재 먹는 음식 A → A와 거의 비슷한 B → B와 비슷한 C → … → 목표 음식**
    
    입니다.
    
    예를 들어 아이가 바삭한 감자튀김만 좋아한다면 전혀 다른 브로콜리를 바로 제안하기보다는, **맛·색·온도·texture·shape 중 일부만 한 번에 바꾸는 음식**을 중간 단계로 사용합니다. Food Chaining 자체가 “accepted food와 target food 사이의 유사한 특성을 이용해 음식 repertoire를 확장하는 individualized, non-threatening approach”로 제안되었습니다. PubMed
    
    그래서 머신러닝/추천시스템 관점에서는 꽤 재미있는 문제가 됩니다. 각 음식을
    
    \[
    x_f=(texture,\ taste,\ smell,\ temperature,\ color,\ shape,\ preparation,\ldots)
    \]
    
    라는 feature vector로 보고, 현재 safe food \(s\)에서 목표 음식 \(t\)까지 **sensory distance가 작은 경로**
    
    \[
    s\rightarrow f_1\rightarrow f_2\rightarrow\cdots\rightarrow t
    \]
    
    를 찾아주는 문제로 바꿀 수 있습니다.
    
    즉 단순한 **“새 음식 추천 시스템”**이 아니라 **“food-transition path recommendation”**으로 정의할 수 있습니다. 이 부분은 기존 Food Chaining 이론을 상당히 자연스럽게 계산적으로 확장한 형태입니다.
    
    ### 현재 PRD와도 상당히 맞닿아 있습니다
    
    올려둔 NurtureBites PRD의 Exposure Tracker가 이미
    
    **Look → Interact → Smell → Touch → Taste/Lick → Swallow**
    
    이라는 6단계 ladder를 사용하도록 되어 있습니다.    Product Requirements Documentat…
    
    이 구조는 우연히 비슷한 정도가 아니라 **SOS의 6단계 eating hierarchy와 거의 같은 이론적 계보**라고 볼 수 있습니다. SOS 역시 visual tolerance → interaction → smell → touch → taste → eating 순서를 사용합니다. Frontiers
    
    따라서 이 제품을 연구적으로 정교화한다면 단순히 “편식 관리 앱”보다 다음과 같은 모델이 더 탄탄해 보입니다.
    
    > **아동의 음식별 sensory profile과 실제 exposure history를 이용하여, 현재 편안하게 수행할 수 있는 행동에서 한 단계 정도 떨어진 food × exposure action을 추천한다.**
    > 
    
    여기서 중요한 건 **음식 축과 행동 축을 분리하는 것**입니다. 예를 들어 broccoli에 대해 `Touch`까지 가능하다고 해서 carrot도 Touch 가능한 것은 아닙니다. 지금 PRD 역시 progress를 food-specific으로 저장하도록 하고 있는데, 이 설계가 exposure/desensitization 이론과 잘 맞습니다.
    
    반면 PRD에 있는 GFCF, ketogenic, GAPS, low-histamine 같은 dietary approach들은    Product Requirements Documentat… **편식 완화를 위한 exposure therapy와는 완전히 다른 범주**로 두는 것이 좋습니다. 최근 리뷰에서도 이런 제한식·보충제 접근은 자폐 핵심 증상이나 GI 증상을 대상으로 연구되며 근거가 혼재하고, food selectivity 자체의 1차적 치료로 보기는 어렵습니다. Springer
    
    결국 문헌을 종합하면 **가장 연구적으로 재미있는 대안적 방향은 “먹게 만들기”보다 `sensory-aware graded exposure + food chaining + parent-mediated learning`을 하나의 계산 모델로 통합하는 것**입니다. 특히 이 분야는 2026년의 작업치료 분야 state-of-the-science에서도 SOS, food chaining 등의 **이론·임상 기반은 존재하지만 효과성 연구가 아직 제한적**이라고 정리하고 있어, 오히려 새로운 연구 주제로 들어갈 여지가 꽤 큽니다. Sage Journals
    
    원한다면 다음 단계로는 이 문헌들을 바탕으로 **“NurtureBites의 추천 알고리즘을 어떤 이론적 모델로 정의할 수 있는지”를 논문 수준으로 정리해서**, `sensory distance × exposure level × observed acceptance`를 이용한 구체적인 수학적 추천 모델까지 설계해볼 수 있습니다.
    

**Human review / errors:** Grounding references were reviewed and confirmed throughly by human.

**Benefit / limitation:** I had to feed more specific prompt to deliver the nuiance of what we needed.

### JM-02 — To deeply research about the specific article

**Date / tool / model:** 10.03. / ChatGPT / 5.6 High

**Context supplied:** previous chat messages

**Original prompt** 

```
2023 Byrska et al 논문 좋은데? 좀 더 자세히 설명해 줘
```

- **AI output / evidence:**
    
    응. 이 논문은 지금 하려는 작업에 꽤 직접적으로 쓸 수 있습니다. 다만 먼저 성격을 정확히 잡으면, **Food Chaining 중재 효과를 시험한 논문이 아니라 “자폐 아동의 음식 선택성을 어떤 food feature들로 분해할 수 있는가?”를 탐색한 관찰 연구**입니다.
    
    논문은 **Byrska et al. (2023), *Patterns of Food Selectivity among Children with Autism Spectrum Disorder*, Journal of Clinical Medicine 12(17):5469**입니다. DOI는 10.3390/jcm12175469이고, 최종 분석에는 ASD 진단 아동 115명과 비ASD 대조군 92명, 총 207명이 들어갔습니다. 연령은 3–18세였습니다. PubMed
    
    ## 이 연구가 무엇을 하려 했나
    
    저자들이 문제를 이렇게 봅니다.
    
    > 자폐 아동이 음식에 선택적이라는 것은 알려져 있는데, 그 선택성이 주로 **감각 특성 때문인지**, 아니면 **동일성·배치·새로움 등에 관한 경직된 선호 때문인지** 명확하지 않다.
    > 
    
    그래서 단순히
    
    \[
    \text{“편식 있음 / 없음”}
    \]
    
    을 조사하지 않고 음식 경험을 여러 속성으로 분해했습니다.
    
    연구자들이 직접 만든 **37문항 부모 설문**에서 음식의 crunchiness/structure, appearance, taste, smell, temperature, color, moisture, consistency, ingredient mixing, 채소·과일 섭취, 새로운 음식 시도 등을 물었습니다. 각각에 대해 부모가 아이가 얼마나 잘 먹는지를 5점으로 평가했습니다.
    
    \[
    1=\text{전혀 먹지 않음}
    \]\[
    2=\text{마지못해 먹음}
    \]\[
    3=\text{특별한 영향 없음}
    \]\[
    4=\text{잘 먹음}
    \]\[
    5=\text{매우 잘 먹음}
    \]
    
    입니다. PMC
    
    이 설계가 재미있는 이유는 **음식 이름이 아니라 음식의 속성을 평가한다**는 것입니다.
    
    ---
    
    # 37개 문항이 어떤 구조였나
    
    논문 표를 보면 상당히 구체적입니다. 제가 알고리즘 설계 관점에서 묶으면 다음처럼 볼 수 있습니다.
    
    | Dimension | 실제 조사된 feature 예 |
    | --- | --- |
    | **Texture / oral structure** | hard, sticky, easy to chew, crumbly, crispy |
    | **Appearance** | 특정 appearance |
    | **Taste** | 특정 taste, sweet, salty, sour, bitter, spicy |
    | **Smell** | 특정 smell |
    | **Temperature** | 특정 temperature, warm, room-temperature, cold |
    | **Color** | 특정 color, red/orange, green, white, yellow, grey |
    | **Moisture** | moist, dry |
    | **Consistency** | 특정 texture, liquid, semi-liquid, solid |
    | **Ingredient configuration** | ingredients mixed, ingredients separated |
    | **Food category** | vegetables, fruits |
    | **Processing/form** | foods pressed through a sieve |
    | **Presentation** | ingredients touching each other |
    | **Novelty** | trying food for the first time |
    | 기타 | vitamins/supplements |
    
    실제 논문의 표에 이 항목들과 ASD·대조군 평균이 제시돼 있습니다. PMC
    
    그래서 이 논문은 **완성된 food ontology**라고 하기는 어렵지만, 우리가 만들려는 food-feature vector의 선행 연구로 쓰기 매우 좋습니다.
    
    ---
    
    ## 가장 중요한 발견 1: 모든 sensory feature가 ASD를 구별한 것은 아니다
    
    이게 굉장히 중요합니다.
    
    “ASD → 모든 texture/color/temperature에 더 민감하다”는 단순한 결과가 나온 게 아닙니다.
    
    실제로 crispy food 같은 경우:
    
    \[
    ASD \approx 2.95,\qquad Control \approx 3.01
    \]
    
    이고,
    
    room-temperature food도:
    
    \[
    ASD \approx 2.65,\qquad Control \approx 2.72
    \]
    
    정도로 큰 차이가 아닙니다. 여러 color나 consistency 변수 역시 ASD와 대조군을 뚜렷하게 구분하지 못했습니다. PMC
    
    반면 몇몇 feature에서는 차이가 상당했습니다.
    
    ### Sticky
    
    \[
    ASD=1.71,\qquad Control=2.31
    \]
    
    ### Sour
    
    \[
    ASD=1.56,\qquad Control=2.09
    \]
    
    ### Mixed ingredients
    
    \[
    ASD=1.78,\qquad Control=2.43
    \]
    
    ### Ingredients touching
    
    \[
    ASD=1.82,\qquad Control=2.34
    \]
    
    ### Trying a new food
    
    \[
    ASD=1.36,\qquad Control=2.36
    \]
    
    특히 **새 음식 시도**에서 약 1점 차이가 납니다. 이 척도가 1–5라는 것을 생각하면 꽤 큰 차이입니다. MDPI
    
    ---
    
    # 가장 흥미로운 부분은 `Sensory vs. Stereotypical` 분리
    
    연구자들은 37개 문항 중 일부를 다시 두 그룹으로 분류했습니다.
    
    | 저자들의 분류 | 포함된 내용 |
    | --- | --- |
    | **Sensory preferences — 15문항** | color, structure, temperature, consistency 등 |
    | **Stereotypical preferences — 8문항** | 음식의 종류, 재료의 plate상 organization, mixed/separated 등 |
    
    여기서 `stereotypical`은 일상적인 의미의 “고정관념”이 아닙니다.
    
    자폐 연구에서 말하는 **stereotyped/repetitive patterns**, 즉
    
    > “음식은 이런 형태여야 한다”
    > 
    > 
    > “서로 닿으면 안 된다”
    > 
    > “섞이면 안 된다”
    > 
    > “익숙하지 않은 형태는 싫다”
    > 
    
    와 같은 **동일성·배치·형태에 대한 경직된 선호** 쪽입니다.
    
    저자들은 두 종류 모두 ASD의 food selectivity와 관련되지만, 최종적으로 **stereotypical characteristics가 ASD와 비ASD를 구분하는 데 특히 중요할 가능성**을 강조합니다. PubMed
    
    이건 Food Chaining 관점에서 상당히 큰 의미가 있습니다.
    
    ---
    
    # 예를 들어 “당근 → 당근”도 거리가 클 수 있다는 뜻
    
    일반적인 음식 추천 시스템은
    
    \[
    ingredient(A)=ingredient(B)
    \]
    
    이면 A와 B가 거의 같은 음식이라고 생각할 가능성이 큽니다.
    
    그런데 Byrska의 결과를 받아들이면
    
    > 삶은 당근 조각
    > 
    > 
    > 잘게 으깬 당근
    > 
    > 밥과 섞인 당근
    > 
    > 밥 옆에 떨어져 있는 당근
    > 
    > 다른 반찬과 닿은 당근
    > 
    
    은 전부 다른 **food experience**입니다.
    
    즉
    
    \[
    Food \neq Ingredient
    \]
    
    이고 오히려
    
    \[
    FoodExperience =
    Ingredient
    +
    Texture
    +
    Taste
    +
    Temperature
    +
    Appearance
    +
    Presentation
    +
    Novelty
    \]
    
    에 가깝습니다.
    
    이건 지금 PRD에서 이미 상당 부분 반영돼 있습니다. 실제로 현재 데이터 모델도 texture, taste, smell, color, shape/size, ingredient visibility, temperature를 따로 저장하고, **foods touching을 food-level이 아닌 meal-level presentation 정보로 별도 보존**하도록 되어 있습니다.    Product Requirements Documentat…
    
    Byrska 연구를 보면 이 구분을 유지하는 게 꽤 합리적입니다.
    
    ---
    
    # 특히 `mixed`와 `touching`을 구분한 게 좋습니다
    
    둘은 비슷해 보이지만 다릅니다.
    
    ### Mixed ingredients
    
    예를 들어:
    
    \[
    rice + curry \rightarrow mixed
    \]
    
    혹은
    
    \[
    yogurt + fruit\ pieces
    \]
    
    입니다.
    
    음식 자체의 내부 구조가 heterogeneous해집니다.
    
    ### Touching
    
    반면
    
    ```
    Rice | Carrot
           ↑
         touching
    ```
    
    처럼 각각의 음식 identity는 그대로인데 plate에서 접촉하는 것입니다.
    
    Byrska 연구에서는 둘 다 ASD군에서 acceptance가 더 낮았습니다.
    
    \[
    Mixed:\quad 1.78 \text{ vs } 2.43
    \]\[
    Touching:\quad 1.82 \text{ vs } 2.34
    \] :chatgpt-content-reference{index="8"}
    
    즉 알고리즘적으로도
    
    ```text
    mixed_with
    ```
    
    와
    
    ```text
    touching
    ```
    
    을 같은 변수로 합치면 안 된다는 강한 힌트가 됩니다.
    
    현재 PRD에도 정확히 이 원칙이 들어 있습니다.
    
    > dish 내부에서 ingredients가 섞인 상태와, plate 위에서 서로 다른 food item이 닿은 상태를 동일하게 취급하지 않는다.
    
    :chatgpt-content-reference{index="9"}
    
    이 부분은 Byrska 결과로 꽤 좋은 연구적 근거를 붙일 수 있습니다.
    
    ---
    
    # `Novelty`가 독립적인 feature라는 것도 매우 중요합니다
    
    Food Chaining에서는 특히 이 부분이 중요합니다.
    
    전통적인 sensory similarity만 보면
    
    \[
    D(A,B)
    =
    D_{texture}
    +
    D_{taste}
    +
    D_{smell}
    +\cdots
    \]
    
    라고 생각하기 쉽습니다.
    
    그런데 Byrska에서는 **“처음 먹어보는 음식” 자체**가 매우 강한 변수가 됩니다.
    
    ASD:
    
    \[
    1.36
    \]
    
    대조군:
    
    \[
    2.36
    \] :chatgpt-content-reference{index="10"}
    
    즉 아이에게는 음식 B가 기존 음식 A와 물리적으로 아주 비슷하더라도
    
    \[
    Novel(B)=1
    \]
    
    이라는 사실 자체가 difficulty를 크게 올릴 가능성이 있습니다.
    
    따라서 Food Chaining 거리에는
    
    \[
    D_{sensory}(A,B)
    \]
    
    뿐 아니라
    
    \[
    D_{familiarity}(B)
    \]
    
    가 있어야 합니다.
    
    그래서 예를 들어
    
    \[
    D_i(A,B)=
    w_tD_{texture}
    +w_fD_{flavor}
    +w_vD_{visual}
    +w_pD_{presentation}
    +w_nD_{novelty}
    \]
    
    처럼 하는 것이 더 자연스럽습니다.
    
    ---
    
    # 이 논문이 Food Chaining에 특히 좋은 이유
    
    원래 Food Chaining은 대략
    
    > accepted food와 sensory characteristic이 비슷한 음식을 이어간다
    > 
    
    는 아이디어입니다.
    
    그런데 “sensory characteristic이 정확히 뭔데?”라고 들어가면 애매해집니다.
    
    Byrska는 적어도 이것을 실제 조사 가능한 변수로 떨어뜨렸습니다.
    
    예를 들어 safe food가
    
    > **바삭하고, 건조하고, 따뜻하지 않고, 재료가 섞이지 않은 감자칩**
    > 
    
    이라고 해봅시다.
    
    그러면 새 음식 후보에 대해
    
    \[
    x=
    [
    hardness,
    stickiness,
    crispness,
    taste,
    temperature,
    color,
    moisture,
    consistency,
    mixing,
    touching,
    novelty
    ]
    \]
    
    같은 vector를 만들 수 있습니다.
    
    그러면 safe food \(A\)와 candidate \(B\) 사이에
    
    \[
    d(A,B)
    \]
    
    를 계산할 수 있죠.
    
    그런데 한 단계 더 나아가면 **모든 축을 똑같이 weighting하면 안 됩니다.**
    
    Byrska의 평균 population-level 결과는 “sticky/mixed/touching/novelty가 중요해 보인다”는 prior를 줄 수 있지만,
    
    실제 아이는 다릅니다.
    
    예를 들어 아이가 실제 meal history에서
    
    ```
    crunchy → soft        실패
    brand A → brand B     성공
    separate → touching   실패
    green → yellow        성공
    ```
    
    이라는 결과를 보였다면
    
    \[
    w_{texture}\uparrow
    \]\[
    w_{touching}\uparrow
    \]\[
    w_{brand}\downarrow
    \]\[
    w_{color}\downarrow
    \]
    
    로 개인화하면 됩니다.
    
    그래서 Byrska 데이터는 **초기 population prior**, 아이의 실제 식사 기록은 **personal posterior**로 쓰는 구성이 좋습니다.
    
    ---
    
    ## 그런데 논문을 그대로 알고리즘으로 쓰면 안 되는 이유도 있습니다
    
    여기가 꽤 중요합니다.
    
    첫째, **37문항 설문은 저자들이 직접 만든 설문**입니다. 널리 확립된 임상 진단 척도를 사용해 food feature ontology를 검증한 연구가 아닙니다. 따라서 `sticky=0.2`, `touching=0.4` 같은 weight를 이 논문의 집단 평균에서 바로 만드는 것은 타당하지 않습니다. PMC
    
    둘째, 부모 보고식 연구입니다. 실제 음식 자극을 제시하고 아이의 반응을 측정한 실험이 아닙니다. 저자들도 recall bias, 질문 해석 차이, social desirability 같은 한계를 명시합니다. PMC
    
    셋째, ASD severity를 통제하지 않았습니다. 자폐 스펙트럼의 이질성이 상당한데 이를 모델에 넣지 못했습니다. 또 표본도 무작위로 추출된 것이 아니라 특정 기관과 온라인 모집을 사용했습니다. PMC
    
    넷째, **상관/집단차 연구이지 치료 연구가 아닙니다.**
    
    따라서
    
    > mixed food를 피하면 자폐가 개선된다
    > 
    
    거나
    
    > touching을 줄이면 편식이 치료된다
    > 
    
    는 결론은 이 논문으로 내릴 수 없습니다.
    
    정확한 결론은
    
    > **ASD군에서 특정 음식 특성과 food presentation에 따른 선택성이 비ASD군보다 더 강하게 관찰되었다**
    > 
    
    정도입니다.
    
    ---
    
    # 그래서 이 논문에서 우리가 가져올 것은 “weight”가 아니라 “feature space”입니다
    
    이 구분이 가장 중요하다고 생각합니다.
    
    Byrska 논문에서 직접 얻기 좋은 것은
    
    \[
    \boxed{\text{어떤 변수를 관찰해야 하는가}}
    \]
    
    입니다.
    
    반면
    
    \[
    \boxed{\text{각 변수가 특정 아이에게 얼마나 중요한가}}
    \]
    
    는 실제 NurtureBites 데이터에서 학습해야 합니다.
    
    그래서 저는 구조를 이렇게 잡는 게 좋다고 봅니다.
    
    \[
    \text{Population evidence}
    \rightarrow
    \text{Feature ontology}
    \]\[
    \text{Child onboarding}
    \rightarrow
    \text{Initial sensitivity prior}
    \]\[
    \text{Meal history}
    \rightarrow
    \text{Personalized weights}
    \]\[
    \text{Food chaining}
    \rightarrow
    \text{Next low-distance candidate}
    \]
    
    현재 PRD에서도 sensory profile은 **prior information일 뿐이고 실제 meal response가 쌓일수록 그것을 우선해야 한다**고 이미 정의돼 있습니다.    Product Requirements Documentat… 이게 Byrska 같은 population study를 제품에 쓰는 방식과 정확히 잘 맞습니다.
    
    그리고 recommendation도 한 번에 **하나의 주요 요소만 바꾼다**고 되어 있습니다.    Product Requirements Documentat… 이 원칙까지 결합하면 사실상 실험 설계가 됩니다.
    
    예컨대
    
    \[
    A=(crunchy,\ mild,\ separate)
    \]
    
    에서
    
    \[
    B=(soft,\ mild,\ separate)
    \]
    
    를 시도했을 때 실패하면 **texture 변화의 효과에 대한 정보**를 얻기 쉽습니다.
    
    반대로 texture, taste, color, presentation을 한 번에 모두 바꾸면
    
    \[
    A\rightarrow B
    \]
    
    가 실패했을 때 무엇 때문인지 알 수 없습니다.
    
    즉 Byrska 논문을 단순한 “편식 논문”이 아니라 **Food Chaining용 feature engineering 논문**으로 보는 게 꽤 적절합니다.
    
    제가 다음으로 찾아볼 만하다고 보는 건 **Byrska보다 더 엄밀하게 texture·taste·appearance·presentation을 정량화한 척도나 validated questionnaire**입니다. 특히 이게 하나 더 있으면, Byrska의 37개 문항을 그대로 가져오는 대신 여러 연구를 교차해서 **실제로 사용할 Food Feature Ontology v1을 근거 있게 확정**할 수 있습니다.
    

**Human review / errors:** The prompt requesting deep explanation for specific partws was fed.

**Revised prompt — paste verbatim if applicable**

```markdown
각 Dimension과 feature는 직접 논문에서 제시된 건가?
이 부분 좀 더 자세히 설명해 줘
```

- **Revision result**
    
    맞습니다. 정확히 구분하면 **feature의 상당수는 논문이 실제 설문 문항으로 제시한 것이고, 제가 붙인 상위 `Dimension` 이름들은 일부가 재구성**입니다.
    
    Byrska et al. 논문 자체는 먼저 **37개 문항의 저자 제작 설문(author’s questionnaire)**을 만들었습니다. 논문의 Methods는 이 문항들이 음식의 `crunchiness, appearance, taste, smell, temperature, color, moisture, consistency, degree of mixing of ingredients`, 그리고 채소·과일·비타민/보충제 섭취, 새 음식 시도 등을 다룬다고 명시합니다. PMC
    
    ### 논문이 직접 제시한 것 vs 제가 재구성한 것
    
    | 제가 앞서 쓴 Dimension | 논문에 그 이름 그대로 있는가? | 논문에서 실제 측정한 내용 |
    | --- | --- | --- |
    | **Texture / oral structure** | ❌ 제가 묶음 | hard, sticky, easy-to-chew, crumbly, crispy 등 |
    | **Appearance** | ✅ 거의 직접적 | certain appearance |
    | **Taste** | ✅ 직접적 | certain taste/flavor, sweet, salty, sour/acidic, bitter, spicy |
    | **Smell** | ✅ 직접적 | certain smell |
    | **Temperature** | ✅ 직접적 | certain temperature, warm, room-temperature, cold |
    | **Color** | ✅ 직접적 | certain color, red/orange, green, white, yellow, grey |
    | **Moisture** | ✅ 직접적 | moist, dry |
    | **Consistency** | ✅ 직접적 | certain texture/consistency, liquid, semi-liquid, solid |
    | **Ingredient configuration / Presentation** | ❌ 제가 붙인 상위명 | mixed ingredients, separated ingredients, ingredients touching |
    | **Food category** | ❌ 제가 붙인 상위명 | vegetables, fruit, vitamins/supplements |
    | **Processing / form** | ❌ 제가 붙인 상위명 | food pressed through a sieve |
    | **Novelty** | ❌ 제가 붙인 상위명 | trying foods for the first time |
    
    따라서 **아래쪽 feature들은 대부분 실제 설문 문항에 매우 가깝지만, 위쪽 계층 구조는 논문이 저렇게 ontology 형태로 선언한 것이 아닙니다.** PMC
    
    ---
    
    ## 논문이 실제로 정의한 상위 분류는 따로 있습니다
    
    여기가 핵심입니다.
    
    저자들은 37개 문항 전체를 제가 만든 것처럼 10개 Dimension으로 분류하지 않았습니다. 통계 분석을 위해 일부 문항을 크게 두 집단으로 묶었습니다.
    
    ### 1. `Sensory preferences` — 15문항
    
    논문 표현 그대로는 다음 특성과 관련된 질문들입니다.
    
    > color, structure, temperature, consistency of food
    > 
    
    즉 대략
    
    \[
    Sensory\ Preferences
    =
    Color + Structure + Temperature + Consistency
    \]
    
    입니다.
    
    논문이 명시적으로 **15 questions**라고 말합니다. PMC
    
    다만 여기서 중요한 점이 하나 있습니다. 본문 Methods에는 **“이 15개가 각각 정확히 어느 문항인지”를 하나씩 매핑한 표는 없습니다.** 전체 설문은 Supplementary Table S1에 있고, 본문에서는 범주만 설명합니다.
    
    ---
    
    ### 2. `Stereotypical preferences` — 8문항
    
    이것도 논문 저자들이 직접 쓴 분류입니다.
    
    저자 설명은:
    
    > organization of ingredients on the plate
    > 
    > 
    > (e.g. ingredients mixed/separated)
    > 
    > or type of food
    > 
    
    즉 대략
    
    \[
    Stereotypical\ Preferences
    =
    Ingredient\ Organization + Food\ Type
    \]
    
    입니다. 역시 **8 questions**라고 명시돼 있습니다. PMC
    
    여기서 `stereotypical`은 “음식에 대한 편견” 같은 의미가 아니라 ASD 문헌에서 말하는 **stereotyped/repetitive preference, sameness·rigidity와 관련된 성향**을 가리킵니다.
    
    예를 들어:
    
    - 재료가 섞여 있는가
    - 재료가 따로 떨어져 있는가
    - 서로 닿아 있는가
    - 특정 종류의 음식인가
    
    같은 것이죠.
    
    이 부분이 Food Chaining 관점에서 특히 재미있습니다.
    
    ---
    
    ## 그런데 Taste는 좀 특이합니다
    
    논문이 처음부터 모든 변수를 단순히
    
    \[
    Sensory + Stereotypical
    \]
    
    두 개로만 처리한 것은 아닙니다.
    
    Table 3을 보면 저자들이 별도로
    
    - mean sensory preference
    - mean stereotypical preference
    - **mean taste preference**
    
    를 계산합니다. PMC
    
    즉 taste는 감각 특성이지만 분석에서는 별도 aggregate로도 다뤄졌습니다.
    
    그래서 이 논문을 기반으로 ontology를 만들 때 단순히
    
    ```
    Sensory
     ├ Texture
     ├ Taste
     ├ Smell
     ...
    ```
    
    라고 만드는 것은 **합리적인 재구성**이지만, 그 트리 자체가 Byrska 논문에 그대로 실린 것은 아닙니다.
    
    ---
    
    # 실제 37문항을 보면 훨씬 명확합니다
    
    논문의 결과표와 supplementary questionnaire를 통해 확인되는 문항들을 실제 feature 관점에서 보면 이런 식입니다.
    
    ### 구조·texture 쪽
    
    실제 항목으로:
    
    - hard foods
    - sticky foods
    - foods easy to chew
    - crumbly foods
    - crispy foods
    
    가 있습니다. PMC
    
    여기서 제가
    
    > **Texture / Oral structure**
    > 
    
    라고 묶은 겁니다.
    
    하지만 Byrska가 논문에서 `Texture / Oral structure`라는 Dimension을 만들지는 않았습니다.
    
    특히 `easy to chew`는 사실 texture뿐 아니라 oral-motor demand도 섞인 변수이기 때문에, 나중에 우리 ontology에서는 분리하는 게 더 좋을 수도 있습니다.
    
    ---
    
    ### Taste
    
    여기는 논문의 feature가 아주 명확합니다.
    
    - foods of certain taste/flavor
    - sweet
    - salty
    - sour/acidic
    - bitter
    - spicy
    
    가 들어갑니다. PMC
    
    따라서 여기서는
    
    \[
    Taste =
    \{sweet,salty,sour,bitter,spicy\}
    \]
    
    라고 ontology로 만드는 것이 논문을 꽤 직접적으로 반영합니다.
    
    다만 `certain taste`라는 질문은 특정 맛을 선호하는지를 묻는 좀 더 일반적인 문항이고, 나머지는 구체적인 taste type입니다.
    
    ---
    
    ### Temperature
    
    실제 설문에는:
    
    - foods of certain temperature
    - warm foods
    - room-temperature foods
    - cold foods
    
    가 있습니다. PMC
    
    이건 정말 바로
    
    ```
    temperature:
      warm
      room_temperature
      cold
    ```
    
    로 만들기 좋습니다.
    
    ---
    
    ### Color
    
    이쪽도 상당히 명확합니다.
    
    실제 항목:
    
    - foods of certain color
    - red/orange
    - green
    - white
    - yellow
    - grey
    
    입니다. PMC
    
    즉
    
    \[
    ColorPreference
    \]
    
    라는 latent variable이 있고 구체적 color category가 있는 구조로 해석할 수 있습니다.
    
    하지만 이것도 **논문이 hierarchical ontology라고 선언한 것은 아니고**, questionnaire 구조에서 우리가 그런 관계를 읽어낼 수 있다는 것입니다.
    
    ---
    
    ### Moisture
    
    이건 아주 간단합니다.
    
    - moist foods
    - dry foods
    
    두 feature가 실제 설문에 들어갑니다. PMC
    
    알고리즘 관점에서는 이것을 연속축으로 바꾸는 것도 가능하겠죠.
    
    \[
    dry \longleftrightarrow moist
    \]
    
    ---
    
    ### Consistency
    
    실제 항목에는:
    
    - foods of certain texture/consistency
    - liquid
    - semi-liquid
    - solid
    
    가 들어갑니다. PMC
    
    그래서 제가 앞서 `Consistency`라는 Dimension을 둔 것은 거의 논문의 구조를 그대로 따른 것입니다.
    
    특히
    
    \[
    liquid \rightarrow semi-liquid \rightarrow solid
    \]
    
    처럼 **ordinal axis**로 만들 수 있다는 점이 Food Chaining에서 유용합니다.
    
    ---
    
    # Presentation은 논문의 공식 Dimension은 아닙니다
    
    이 부분은 제가 명확히 재구성했습니다.
    
    Byrska 설문에는 실제로 다음 문항이 있습니다.
    
    - foods with **mixed ingredients**
    - foods in which ingredients are **separated**
    - foods in which ingredients have **come into contact** PMC
    
    논문은 이들을 일부 `stereotypical preferences`와 연결합니다.
    
    제가 이 셋을 보고
    
    \[
    Presentation / Configuration
    \]
    
    이라고 하나의 상위 Dimension으로 묶은 것입니다.
    
    즉:
    
    ```
    Ingredient configuration
    ├─ mixed
    ├─ separated
    └─ touching
    ```
    
    이라는 ontology는 **제안된 모델**이지 Byrska가 직접 제시한 taxonomy는 아닙니다.
    
    하지만 개인적으로는 이 재구성이 꽤 중요하다고 봅니다.
    
    왜냐하면
    
    \[
    Mixed \neq Touching
    \]
    
    이기 때문입니다.
    
    `mixed`는 한 dish 내부에서 구성요소가 섞여 있는 것이고,
    
    `touching`은 서로 별개의 food가 접촉하고 있는 겁니다.
    
    당신의 현재 PRD도 이 둘을 의도적으로 구분하고 있습니다. sensory detail과 별도로 meal-level presentation에서 `Foods kept separate / Some foods touching`을 저장하고, **dish 내부에서 ingredients가 섞인 것과 plate에서 음식끼리 닿은 것은 같은 상태로 취급하지 말라**고 되어 있습니다.    Product Requirements Documentat…
    
    Byrska 논문의 문항 구조는 이 구분을 뒷받침하기 좋은 근거입니다.
    
    ---
    
    # `Novelty` 역시 제가 붙인 이름입니다
    
    논문의 실제 문항은 훨씬 단순합니다.
    
    > trying foods for the first time
    > 
    
    입니다. PMC
    
    그런데 이 문항에서 ASD군과 대조군 차이가 특히 컸습니다.
    
    ASD군 평균:
    
    \[
    1.36
    \]
    
    대조군:
    
    \[
    2.36
    \]
    
    이었습니다. MDPI
    
    그래서 제가 알고리즘 관점에서 이것을
    
    \[
    Novelty
    \]
    
    또는
    
    \[
    Familiarity
    \]
    
    라는 별도 dimension으로 승격시킨 것입니다.
    
    하지만 **Byrska가 `Novelty Dimension`이라고 이름 붙인 것은 아닙니다.**
    
    ---
    
    # 따라서 가장 정확하게 표현하면 이렇게 됩니다
    
    Byrska 논문의 구조는 사실 이겁니다.
    
    \[
    \boxed{
    37\ questionnaire\ items
    }
    \]
    
    그 37개가 음식의
    
    \[
    \{
    crunchiness,
    appearance,
    taste,
    smell,
    temperature,
    color,
    moisture,
    consistency,
    mixing,
    food\ type,
    novelty,\ldots
    \}
    \]
    
    등을 조사합니다. PMC
    
    그리고 저자들은 분석을 위해 일부를
    
    \[
    \boxed{Sensory\ Preferences\;(15)}
    \]
    
    과
    
    \[
    \boxed{Stereotypical\ Preferences\;(8)}
    \]
    
    으로 묶습니다. PMC
    
    반면 제가 제안한 것은 그 원자료를 **Food Chaining에 쓰기 좋도록 다시 구조화한 것**입니다.
    
    \[
    \boxed{
    FoodFeature
    }
    \]
    
    을
    
    \[
    \begin{aligned}
    &Texture\\
    &Taste\\
    &Smell\\
    &Temperature\\
    &Color/Appearance\\
    &Moisture\\
    &Consistency\\
    &Ingredient\ Configuration\\
    &Novelty/Familiarity
    \end{aligned}
    \]
    
    같은 orthogonal-ish dimensions로 재구성하는 것이죠.
    
    ### 둘의 관계를 그리면
    
    ```
    Byrska 논문의 실제 측정
    │
    ├─ hard
    ├─ sticky
    ├─ crispy
    ├─ sweet
    ├─ sour
    ├─ warm
    ├─ cold
    ├─ green
    ├─ white
    ├─ dry
    ├─ moist
    ├─ liquid
    ├─ semi-liquid
    ├─ solid
    ├─ mixed ingredients
    ├─ separated ingredients
    ├─ ingredients touching
    ├─ trying food first time
    └─ ...
            │
            ▼
    우리의 알고리즘용 ontology
    │
    ├─ Texture
    ├─ Taste
    ├─ Temperature
    ├─ Color
    ├─ Moisture
    ├─ Consistency
    ├─ Configuration
    └─ Novelty
    ```
    
    즉 **feature 후보는 Byrska에서 가져오고, ontology 구조는 우리가 설계한다**가 정확한 표현입니다.
    
    그리고 이게 오히려 좋습니다. Byrska 연구의 목적은 음식 ontology를 만드는 것이 아니었기 때문에, 그 논문의 분류를 억지로 그대로 DB schema로 쓰기보다는 **실제로 측정했던 feature를 empirical basis로 삼고, Miyajima·CHAMPS 같은 다른 연구와 교차시켜 taxonomy를 새로 만드는 것**이 훨씬 타당합니다.
    
    다음 단계에서는 Byrska의 **37개 문항을 하나씩 전부 꺼내서**, 각 항목을 `논문 원문 feature → proposed ontology dimension → data type(binary/ordinal/categorical/continuous) → Food Chaining distance로 사용할 방법`까지 매핑해보면 상당히 좋은 설계표가 나올 것 같습니다.
    

**Limitation:** Taxonomy explained in the LLM’s answer was not exactly the same with the one actually suggested in the article. LLM didn’t clearly explain that it was reconstructed by the model  based on the one used by the article’s author and the one we introduced in the draft PRD, leading to the confusion that the author was providing strong scholarstic background on the taxonomy we drafted on the PRD.

Duplicate this entry for JM-02, JM-03, and further significant cases.

### Haechan Jung

**Contributor:** @정해찬 / 학생 / 컴퓨터공학부

#### HC-01 · Reframing dietary filtering for a menu recommendation

**Date / tool / model:** 2026/9/30, Web Search, gpt-6 Astra

**Context supplied:** The NurtureBites PRD, previous dietary-rule tables, and the agreed product scope: menu recommendations that reduce caregivers’ planning effort. The discussion had already distinguished mandatory filtering from preference-based ranking.

**Original prompt**

```
우리는 메뉴 추천 앱이야. 
그 메뉴를 먹었을 때 일반적으로 조건을 만족하는지, 
재료에서 신경써야 할 부분이 있는지 여부를 판단하는 법을 알려줘.
```

**Revised prompt — paste verbatim if applicable**

```
우리는 메뉴 추천 앱이야. 
메뉴 리스트에 대해 이 식이들을 만족하는지 필터링하는 작업이 필요한 거야.
이걸 어떻게 구현 가능한지 고민해서 제안하고, 그 안전도가 얼마나 되는지 간단하게 정리해줘.
```

**Output / evidence:** Both assistant replies are visible in this chat. The first classified **individual menus** as generally compatible, ingredient-dependent, or generally incompatible. After the follow-up, the assistant proposed attaching ingredient information to **each candidate in a menu list**, applying dietary checks, and excluding conflicting or insufficiently documented candidates.

**Review / lesson:** The user caught a mismatch between the requested **list-filtering operation** and the AI’s individual-menu examples. The follow-up improved the result by naming the input (*a menu list*), the operation (*filter its candidates*), and the requested evaluation (*implementation and safety*). This moved the project discussion toward a recommendation pipeline.

#### HC-02 · Simplifying the React Native architecture to fit the team

**Date / tool / model:** 2026/10/7, None, gpt-6 Sol

**Context supplied:** A React Native app with many screens, one server, and local storage. The discussion had established feature-based organization and separation of UI, business logic, and data access.

**Original prompt**

```
근데 앱 전체에서 계속 반복적으로 쓰일 것 같은 타입이나 컴포넌트도 있지 않아? 
그거 고려해서 다시 설계해봐
```

**Revised prompt — paste verbatim if applicable**

```
1. 폴더 구조 shared를 버리고
data types features components util 정도로 둬.

2. 상태 관리는 tanstack query 사용

3. 새 기능을 개발할 agent를 위해, 어떻게 작업해야 되는지를 안내하는, 
혹은 각 계층이 어떻게 분리되어 있는지 정리해둔 문서가 필요해. 
이 문서의 초안을 채팅으로 먼저 제시해.
```

**Output / evidence:** Because the user had not specified how shared code should be organized, the AI independently introduced a `shared` folder as a common location for shared code. The user then explicitly requested `data / types / features / components / util`, and the assistant revised the development-guide draft to follow that structure.

**Review / lesson:** I learned that when I leave an architectural choice unspecified, the AI may fill the gap with its own preferred structure. I should explicitly state the organization I want, what should remain flexible, and how much abstraction is appropriate, then check whether the proposal fits those boundaries.

#### HC-03 · Grounding feature implementation in the spec and Figma

**Date / tool / model:** 2026/10/08, Codex desktop and Figma browser, GPT-6 Sol

**Context supplied:** The existing client code, the architecture rules, and the After-meal Review spec.

**Original prompt**

```
이제 After Meal Review 기능을 구현해. spec.md 읽고 앞까지의 코드, 아키텍처 문서 보고 구현 계획을 먼저 세우고, (컴포넌트 -> 화면 -> ...) 그에 맞춰서 구현해.
```

**Output / evidence:** The After-meal Review and Personalized Recommendation implementation was committed as `e38a740`. The resulting test suite contained 21 passing tests.

**Review / lesson:** The initial prompt established requirements and implementation order; the follow-up supplied a concrete visual reference. The later Expo web comparison error also showed the limit of that guidance: build and unit-test success did not replace an end-to-end interaction test.