## Team Members

- 김도연 (Doyeon Kim), 2022-16228
- 김재민 (Jaemin Kim), 2018-15042
- 정해찬 (Haechan Jung), 2024-15532
- 허서연 (Seoyeon Heo), 2023-19290

## Project Overview

- **Project Title:** NurtureBites | Track and Plan Sustainable Meals for Autistic Children
- **Target User:** Parents or caregivers of autistic children who have difficulty planning meals due to sensory sensitivities, dietary restrictions, or strong food preferences.

### Motivation

Autistic children often have selective eating patterns due to their sensitivity to sensory cues such as texture, smell, taste, appearance, and temperature. As a result, caregivers may struggle to prepare meals that the child can comfortably accept while also maintaining a varied diet.

Caregivers also need to keep track of which foods were accepted or refused and what may have caused the refusal. NurtureBites reduces this effort by helping caregivers record meals, identify eating patterns, and decide what food to try next.

### Proposed Solution

NurtureBites combines **AI-assisted meal logging, preference analysis, and personalized meal recommendations**.

Caregivers take photos before and after each meal. AI identifies the menu and ingredients and classifies each food as `eaten`, `tasted`, `untouched`, or `unclear`. Caregivers can confirm or correct the result and record a possible sensory reason when a food is refused.

As meal records accumulate, the app learns the child’s food preferences, sensory barriers, and exposure history. Based on this information and the caregiver’s dietary preferences or restrictions, the app recommends:

- an **ingredient or preparation to try next** after each meal, and
- a **menu to try** through the weekly insight report.

## Core User Flow

1. **Child Profile**
    - During onboarding, caregivers enter the child’s dietary restrictions or allergies, preferred foods, dietary preferences, and sensory tendencies related to texture, taste/smell, appearance, temperature, and familiarity.
2. **Meal Check-in**
    - The caregiver selects the meal type and setting and takes a **before-meal photo**.
    - AI identifies the menu and ingredients, which the caregiver can confirm or edit.
    - Based on previous records, ingredients can be labeled as `safe`, `learning`, or `new`.
3. **After-meal Review**
    - The caregiver takes an **after-meal photo**.
    - AI compares the before and after photos and classifies each food as `eaten`, `tasted`, `untouched`, or `unclear`.
    - For foods that were mostly untouched, the caregiver can select a possible reason, such as texture, taste/smell, appearance, temperature, or unfamiliarity.
4. **Personalized Recommendation and Exposure**
    - Based on the child’s sensory barriers, meal history, and dietary preferences, the app recommends an ingredient or preparation that may be easier to try.
    - For unfamiliar foods, the app suggests a small exposure goal, such as looking at, touching, smelling, or tasting the food before expecting the child to eat it.
    - Caregivers can select **Try next time**, **Save**, or **Not for us**, and this feedback is reflected in future recommendations.
5. **Meal History and Weekly Insights**
    - Caregivers can review past meals and the child’s eating patterns in one place.
    - The weekly report summarizes food acceptance, refusal patterns, sensory barriers, and previous trials, and suggests a menu to try the following week.

## Implementation Plan

- **Client Application:** Kotlin, Android
- **Server:** FastAPI-based backend
- **AI Components:**
    - A pretrained multimodal/vision-language model for:
        - menu and ingredient recognition from meal photos
        - before/after image analysis and four-level consumption-state classification
    - A personalized recommendation system that uses meal history, sensory barriers, caregiver feedback, exposure progress, and dietary preferences.
    - We will investigate whether ML, LLM, or a hybrid approach is most suitable for the recommendation system. The recommendation logic will use structured information about the child and foods rather than relying only on free-form LLM generation.

## Testing / Demo Plan

- Our initial risk analysis showed that precise weight, calorie, and macronutrient estimation is technically demanding but less relevant to our target users. We therefore excluded these features from the project scope.
- We will focus on **menu and ingredient recognition** and **before/after consumption-state classification**. Pretrained multimodal open-source models will be tested on realistic meal images, with an initial target of **80%+ accuracy**.
- For personalized recommendations, we will first define clear rules for what foods should be suggested based on sensory preferences, previous meal responses, and dietary restrictions. We will then compare ML, LLM, and hybrid approaches to determine which is most suitable for implementation.
- Recommendation quality will be evaluated by whether the suggested foods match the child’s sensory preferences, dietary restrictions, past meal responses, and caregiver feedback.
- We will recruit early caregiver testers through relevant communities and organizations to evaluate usability and whether meal logging is practical for continued use.
- The final demo will cover the full flow from profile setup and meal logging to after-meal analysis, personalized recommendations, exposure tracking, and weekly insights.