# AI Health & Nutrition Assistant - Complete Product Documentation

**Version:** 1.0
**Last Updated:** 2024
**Status:** Complete Specification Document

---

## Complete Features List

### Core Features

1. **User Profile & Health Setup**

   - Comprehensive health profile creation
   - Demographic and biometric data collection
   - Activity level and lifestyle assessment
   - Medical history tracking
2. **Smart Weight Goal Planner**

   - Weight loss/gain/muscle gain goal setting
   - Medical diet planning (diabetes, thyroid, PCOS, cholesterol)
   - Calorie and macro target calculation
   - Progress timeline estimation
3. **AI Food Scanner (Camera-Based Photo Scanning)**

   - **Click photo to scan calories** - Take a photo of any food and get a fast calorie & macro *estimate* (shown with a confidence level, not an exact figure)
   - Real-time food recognition from photos, with smart tap-chip questions to refine uncertain items (see Section 5.C "Smart Clarification & Adaptive Question Flow")
   - Automatic calorie and macro estimation
   - Multiple food item detection in single photo
   - Portion size estimation
   - Nutritional breakdown — macros estimated; micronutrients (vitamins, minerals) are database-derived estimates, not measured from the photo
   - Healthier alternatives suggestions
   - Food quality scoring
4. **Personalized Diet Plans**

   - Weight loss/gain plans
   - Medical condition-specific diets
   - Lifestyle diets (vegetarian, vegan, keto)
   - Custom meal plan generation
   - Weekly meal scheduling
5. **Daily Nutrition Tracker**

   - Real-time calorie tracking
   - Macro and micronutrient monitoring
   - Water intake tracking
   - Daily nutrition completeness indicator
   - Deficiency alerts
6. **Full Body Health Report Integration**

   - PDF health report upload
   - AI-powered report analysis
   - Home blood sample collection service
   - External lab report integration
   - Health trend tracking
7. **AI Medical Analysis & Recommendations**

   - High-risk condition detection
   - Deficiency identification
   - Lifestyle risk assessment
   - Medical-safe diet recommendations
   - Doctor consultation recommendations
8. **Health Dashboard**

   - Weight trend visualization
   - Nutrition completeness tracking
   - Health risk score
   - Progress charts and graphs
   - Weekly/monthly progress reports
9. **Expert Consultation**

   - Nutritionist booking
   - Dietitian consultations
   - Fitness trainer access
   - Doctor consultations (optional)
   - Video/audio call integration
10. **Product Store (Your Products)**

    - Curated product catalog
    - Personalized product recommendations
    - Products that fulfill specific health requirements
    - Product information and benefits
    - Expert video explanations
    - Shopping cart and checkout
11. **Smart Tools**

    - Water reminders
    - Sleep tracking
    - Step counter
    - Home exercise suggestions
    - Grocery list generator
    - Food budget planner
    - Cheat meal manager
    - Healthy recipe suggestions
    - AI meal generator
    - Barcode scanner
    - Photo library (food history)
    - Restaurant integration
    - Family profile management
    - Health alerts & emergency contacts
    - Meal prep planning
    - Smart notifications
12. **Age-Based Health Recommendations**

    - Adaptive recommendations by age group
    - Longevity-focused planning
    - Life-stage appropriate guidance

### Advanced Features

13. **Social & Engagement**

    - Community challenges
    - Social sharing
    - Friend connections
    - Support groups
    - Success stories
    - Leaderboards
    - Referral program
14. **Family Health Management**

    - Multiple family member profiles
    - Children's nutrition tracking
    - Family health dashboard
    - Shared meal planning
15. **Integration Features**

    - Google Fit / Apple HealthKit integration
    - Wearable device integration
    - Payment gateway integration
    - Lab partner API integration
    - Calendar integration
16. **Admin & Backend**

    - Admin dashboard
    - User management
    - Product catalog management
    - Expert management portal
    - Analytics dashboard
    - Order management system
17. **HealthCoins Reward & Redemption System (Coin System)**

    - Earn HealthCoins for using the app (engagement, healthy habits, milestones, social actions, purchases)
    - Spend coins at the Product Store via a hybrid **"Amount + Coin"** checkout (cash/card amount + coins)
    - Coins are reserved when an order is placed and deducted (burned) from the account on purchase/delivery
    - Fixed value (100 HC = $1.00), 30% per-order redemption cap, 12-month rolling FIFO expiry
    - Coin Wallet, "Ways to Earn" center, transaction ledger, anti-fraud controls, admin liability dashboard
    - Level-based earn multipliers tied to the existing Points & Levels tiers
    - Full specification in Section 5.M
18. **Wearable & Fitness-Band Health Tracking (First-Party Smart Watch & Band)**

    - Company's own smart watch + fitness band, plus universal compatibility (Apple Watch, Wear OS, Fitbit, Garmin, Samsung, Mi/Noise/boAt) and phone-only mode
    - All-day vitals (HR, HRV, SpO2, sleep, calories), exercise/workouts, and sports modes (cricket, football, badminton, kabaddi, etc.)
    - Derived calculations: real-activity TDEE, calories burned, VO2max, recovery/readiness
    - Feeds net calories (Tracker), real TDEE (Goal Planner), vitals into medical analysis, and activity rewards (HealthCoins)
    - Health alerts (high/low HR, low SpO2, irregular rhythm, fall detection) and companion devices (smart scale, BP cuff, CGM)
    - Full specification in Section 5.N
19. **Custom Nutrition Kit (Personalized Product Kit & Subscription)**

    - Auto-composes a kit of our products from the health report + AI analysis + dietitian suggestion to fill all deficiencies
    - Considers person details, deficiency severity, dietary preferences, medical conditions, and hard-excludes allergens
    - Dose-by-severity, no double-dosing, medication/nutrient interaction checks, dietitian-reviewed
    - Subscribable with monthly delivery and a re-test-and-adjust loop; HealthCoins usable; scheduled into the AI diet plan
    - Full specification in Section 5.O

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Vision &amp; Mission](#2-product-vision--mission)
3. [Target Audience &amp; User Personas](#3-target-audience--user-personas)
4. [Problem Statement &amp; Real-World Solutions](#4-problem-statement--real-world-solutions)
5. [Core Features (Enhanced)](#5-core-features-enhanced) — includes **5.M HealthCoins (Coin System)**, **5.N Wearable & Fitness-Band Health Tracking**, and **5.O Custom Nutrition Kit**
6. [Technical Architecture (Detailed)](#6-technical-architecture-detailed)
7. [AI/ML Modules (Detailed Specifications)](#7-aiml-modules-detailed-specifications)
8. [Data Models &amp; Database Schema](#8-data-models--database-schema)
9. [API Specifications](#9-api-specifications)
10. [Security &amp; Compliance](#10-security--compliance)
11. [Integration Requirements](#11-integration-requirements)
12. [Admin &amp; Backend Features](#12-admin--backend-features)
13. [User Experience &amp; Interface Design](#13-user-experience--interface-design)
14. [Product Store &amp; Monetization (Clarified)](#14-product-store--monetization-clarified)
15. [Social &amp; Engagement Features](#15-social--engagement-features)
16. [Testing &amp; Quality Assurance](#16-testing--quality-assurance)
17. [Deployment &amp; DevOps](#17-deployment--devops)
18. [Legal &amp; Regulatory](#18-legal--regulatory)
19. [Business Strategy &amp; Go-to-Market](#19-business-strategy--go-to-market)
20. [Competitive Analysis](#20-competitive-analysis)
21. [Risk Analysis &amp; Mitigation](#21-risk-analysis--mitigation)
22. [Success Metrics &amp; KPIs](#22-success-metrics--kpis)
23. [MVP &amp; Roadmap](#23-mvp--roadmap)
24. [Future Enhancements](#24-future-enhancements)
25. [Market Analysis, Risk Management, Marketing &amp; Growth Strategy (Researched)](#25-market-analysis-risk-management-marketing--growth-strategy-researched)
26. [Problem-Resolution Analysis, Coverage &amp; Gaps](#26-problem-resolution-analysis-coverage--gaps)

---

## 1. Executive Summary

The AI Health & Nutrition Assistant is a comprehensive mobile application that revolutionizes personal health management through intelligent, personalized, and medically-accurate guidance. The platform combines artificial intelligence, medical expertise, and user-centric design to create a complete wellness ecosystem.

### Key Value Propositions

- **AI-Powered Food Recognition**: Fast calorie & nutrition *estimates* from food photos, shown with confidence levels and refined by quick clarification questions
- **Personalized Diet Planning**: Customized meal plans based on health goals and medical conditions
- **Medical Report Analysis**: AI-powered analysis of health reports with actionable recommendations
- **Home Health Services**: Convenient home blood sample collection integrated with the platform
- **Product Ecosystem**: Curated health products that fulfill specific nutritional and health requirements
- **Expert Guidance**: Access to nutritionists, dieticians, and healthcare professionals

### Market Opportunity

The global wellness-app market is estimated at roughly $14.7 billion in 2026 (growing ~15% annually), and the diet & nutrition app segment we operate in is projected to expand from ~$6.94 billion in 2026 to ~$27.7 billion by 2035 (≈16.6% CAGR), with AI-personalized nutrition the fastest-growing slice (~28% CAGR). Demand for personalized, preventive healthcare continues to rise, and the app targets the intersection of nutrition technology, telemedicine, and e-commerce in the health sector. *(See Section 25 for the full, web-sourced market analysis.)*

### Business Model

- Product sales (supplements, health products)
- Subscription plans (premium features, advanced analytics)
- Consultation fees (expert sessions)
- Partnership revenue (lab services, corporate wellness)

---

## 2. Product Vision & Mission

### Vision Statement

"To become the world's most trusted AI-powered health companion, transforming how people manage their nutrition, monitor their health, and achieve their wellness goals through personalized, scientifically-backed solutions."

### Mission Statement

"To empower individuals with AI-driven tools that transform their health journey into a personalized, accurate, and sustainable experience — improving their quality of life and helping them live longer, healthier lives."

### Core Principles

1. **Accuracy & Transparency First**: Best-achievable accuracy with honest confidence levels and clear disclaimers on all health recommendations
2. **Personalization**: Every user receives a tailored experience based on their unique profile
3. **Privacy & Security**: Protecting user health data with industry-leading security standards
4. **Accessibility**: Making health management accessible to everyone, regardless of technical expertise
5. **Evidence-Based**: All recommendations backed by scientific research and medical expertise
6. **Long-term Focus**: Prioritizing sustainable health improvements over quick fixes

---

## 3. Target Audience & User Personas

### Primary Target Audience

**General Public (All Age Groups)** - The app is designed to serve users across all demographics, with features adapted to different life stages and health conditions.

### User Personas

#### Persona 1: Sarah - The Health-Conscious Professional (Age 28-35)

- **Demographics**: Urban professional, tech-savvy, high income
- **Goals**: Maintain healthy weight, manage stress, optimize nutrition
- **Pain Points**: Limited time, confusion about "healthy" foods, inconsistent tracking
- **Usage Pattern**: Daily food logging, weekly progress review, occasional expert consultation
- **Key Features**: Quick food scanning, personalized meal plans, progress tracking

#### Persona 2: Raj - The Weight Loss Seeker (Age 35-50)

- **Demographics**: Middle-aged, family-oriented, health concerns emerging
- **Goals**: Lose 15-20 kg safely, manage cholesterol, prevent diabetes
- **Pain Points**: Yo-yo dieting, lack of guidance, medical test results confusion
- **Usage Pattern**: Daily tracking, report uploads, regular consultations
- **Key Features**: Goal-based planning, health report analysis, product recommendations

#### Persona 3: Priya - The Medical Condition Manager (Age 25-45)

- **Demographics**: PCOS/diabetes/thyroid patient, health-conscious, needs medical compliance
- **Goals**: Manage condition through diet, monitor health markers, prevent complications
- **Pain Points**: Complex dietary restrictions, medical report anxiety, medication-diet interactions
- **Usage Pattern**: Frequent report uploads, strict tracking, regular expert sessions
- **Key Features**: Condition-specific diets, medical analysis, supplement recommendations

#### Persona 4: Anil - The Senior Health Maintainer (Age 55+)

- **Demographics**: Retired or semi-retired, health-focused, prefers simplicity
- **Goals**: Maintain heart health, manage medications, prevent age-related issues
- **Pain Points**: Technology complexity, medical jargon, family concern
- **Usage Pattern**: Family-assisted setup, periodic check-ins, simplified interface
- **Key Features**: Family profiles, health alerts, simplified UI, voice assistance

#### Persona 5: Kavita - The Family Health Manager (Age 30-40)

- **Demographics**: Parent, manages health for family including children
- **Goals**: Maintain family health, children's nutrition, prevent childhood obesity
- **Pain Points**: Managing multiple profiles, children's nutrition, meal planning for family
- **Usage Pattern**: Multiple profile management, weekly meal planning, family health monitoring
- **Key Features**: Family profiles, meal prep planning, children's nutrition tracking

---

## 4. Problem Statement & Real-World Solutions

### Core Problems Addressed

#### Problem 1: Food Confusion & Inaccurate Tracking

**Challenge**: Users struggle to accurately track calories and nutrition, leading to ineffective diet management.

**Solution**:

- AI-powered food recognition with camera-based scanning
- Fast nutritional *estimates* (calories, macros) with a confidence level; micronutrients shown as database-derived estimates
- Barcode scanning for packaged foods
- Restaurant menu database integration
- Photo library for quick re-logging

#### Problem 2: Generic Diet Plans Don't Work

**Challenge**: One-size-fits-all diets fail because they don't account for individual health conditions, preferences, and goals.

**Solution**:

- Personalized diet plans based on comprehensive health profile
- Medical condition-specific meal plans (diabetes, PCOS, thyroid, etc.)
- Age and lifestyle-adapted recommendations
- Cultural and dietary preference accommodation
- Dynamic plan adjustments based on progress

#### Problem 3: Health Report Complexity

**Challenge**: Medical reports contain technical jargon and values that users don't understand, leading to anxiety and inaction.

**Solution**:

- AI-powered report analysis with plain-language explanations
- Visual representation of health markers
- Risk identification and prioritization
- Actionable recommendations (diet, lifestyle, supplements)
- Doctor consultation routing for critical issues

#### Problem 4: Limited Access to Health Testing

**Challenge**: Convenience barriers prevent regular health monitoring, leading to late detection of issues.

**Solution**:

- Home blood sample collection service
- Integration with partner labs
- External report upload capability
- Trend tracking over time
- Automated reminders for regular testing

#### Problem 5: Nutritional Deficiencies Go Unnoticed

**Challenge**: Users suffer from deficiencies (Vitamin D, B12, Iron) without knowing until severe symptoms appear.

**Solution**:

- Proactive deficiency detection through report analysis
- Targeted product recommendations
- Dietary adjustments to address gaps
- Progress monitoring for deficiency correction
- Supplement guidance based on specific needs

#### Problem 6: Lack of Accountability & Motivation

**Challenge**: Users abandon health goals due to lack of support and motivation.

**Solution**:

- Expert consultation access
- Progress tracking and visualization
- Community challenges and support groups
- Gamification elements (badges, streaks)
- Social sharing and family connections

#### Problem 7: Meal Planning Overwhelm

**Challenge**: Users struggle with meal planning, grocery shopping, and meal prep, leading to unhealthy choices.

**Solution**:

- Weekly meal prep planning with shopping lists
- Budget-friendly meal suggestions
- Recipe database with nutritional information
- Batch cooking guides
- Integration with grocery delivery services

#### Problem 8: Product Confusion

**Challenge**: Users don't know which supplements or health products they need, leading to wasted money or ineffective purchases.

**Solution**:

- AI-powered product recommendations based on:
  - Health report deficiencies
  - User goals (weight loss, muscle gain, etc.)
  - Dietary restrictions
  - Medical conditions
- Detailed product information with expert explanations
- How products fulfill specific requirements clearly explained
- User reviews and ratings
- Bundle offers for comprehensive solutions

---

## 5. Core Features (Enhanced)

### A. User Profile & Health Setup

#### Feature Description

Comprehensive user onboarding that captures all necessary health information to create a personalized baseline profile.

#### Data Collected

- **Basic Demographics**

  - Age
  - Gender
  - Height
  - Weight
  - Body Fat Percentage (optional, can be estimated)
  - Location (for climate-based recommendations)
- **Activity Level**

  - Sedentary
  - Lightly active (1-3 days/week)
  - Moderately active (3-5 days/week)
  - Very active (6-7 days/week)
  - Extremely active (physical job + exercise)
- **Lifestyle Habits**

  - Sleep patterns (hours per night)
  - Work schedule (shift work, regular hours)
  - Stress levels (self-reported scale)
  - Alcohol consumption frequency
  - Smoking status
  - Exercise routine (if any)
- **Medical History**

  - Existing medical conditions (diabetes, PCOS, thyroid, heart disease, etc.)
  - Current medications
  - Allergies (food allergies, medication allergies)
  - Surgeries (especially gastrointestinal)
  - Family history of diseases
- **Dietary Preferences**

  - Vegetarian/Vegan/Pescatarian
  - Religious dietary restrictions (halal, kosher, etc.)
  - Food dislikes/allergies
  - Meal timing preferences
  - Cuisine preferences
- **Health Goals**

  - Primary goal (weight loss, weight gain, muscle building, maintenance, medical management)
  - Target weight (if applicable)
  - Timeline preference
  - Motivation level

#### Dietary Classification — Vegetarian / Non-Vegetarian (Primary)

##### The Two Primary Categories

**Hard primary toggle.** Every user is assigned to exactly one of two **primary dietary categories** during onboarding (Section A): **VEGETARIAN** or **NON-VEGETARIAN**. This is a mandatory, single-select toggle — it is not skippable and has no "unset" state once onboarding completes.

- **Prominence.** The toggle is presented as a prominent, full-width control early in the profile flow (immediately after basic profile, before goals in Section B), with clear iconography using the India green-dot (veg) / red-dot (non-veg) convention.
- **Default.** No silent default is applied. The user must make an explicit choice; the app does not pre-select a category to avoid biasing the answer.
- **Easy to change later.** The setting is editable at any time from **Profile → Dietary Classification** without re-running onboarding. Changing it triggers a (debounced) re-evaluation of active plans (see Section D Adaptation & Regeneration).
- **Drives everything.** This primary value is the single source of truth that filters and biases food content across the entire app (see *How It Propagates*). Sub-types and overlay modifiers refine it but never contradict it — e.g., a VEGETARIAN user can never be auto-suggested chicken regardless of sub-type.

##### Sub-Types within each

After choosing the primary category, the user selects a **sub-type** (single-select, with a sensible default of "Pure Veg" for Vegetarian and "Eats most non-veg" for Non-Vegetarian). Sub-types add nuance but are always subordinate to the primary toggle.

| Category | Sub-type | Definition | Notes |
|---|---|---|---|
| Vegetarian | **Pure Veg (Lacto)** | Plant-based foods plus dairy (milk, curd, paneer, ghee); no egg, no meat, no fish. | Most common Indian vegetarian profile. Dairy is central to protein/calcium suggestions. |
| Vegetarian | **Eggetarian** | Pure veg plus eggs. | In India, **egg is treated as non-veg by many** (religious/cultural). We keep eggetarian under *Vegetarian* but flag eggs distinctly so a pure-veg household member is never auto-suggested egg. Egg-containing items get a separate sub-indicator. |
| Vegetarian | **Vegan** | No animal products at all — no dairy, egg, honey, ghee, or animal-derived additives. | Forces plant-only swaps everywhere (plant milk, tofu/soy, nutritional yeast); also constrains Custom Kit product *forms* (see propagation table). |
| Vegetarian | **Jain** | Vegetarian excluding onion, garlic, and all root/underground vegetables (potato, carrot, beetroot, ginger, etc.); typically no honey; often no fermented foods. | Strong India relevance. Effectively a Vegetarian + "No-onion-garlic" + "No-root-veg" profile; treated as a sub-type with extra exclusions auto-enabled. |
| Vegetarian | **Sattvic** | Vegetarian diet emphasizing fresh, seasonal, light foods; excludes onion, garlic, and usually eggs, and minimizes very spicy/stale/processed foods. | Yogic/Ayurvedic framing. Biases suggestions toward fresh, freshly-cooked, minimally-processed items; de-prioritizes leftovers and heavy stimulants. |

| Category | Sub-type | Definition | Notes |
|---|---|---|---|
| Non-Vegetarian | **By food types eaten** | User multi-selects which non-veg foods they eat: **Chicken / poultry**, **Mutton / red meat**, **Fish / seafood**, **Eggs**. | Only selected types are ever suggested. A user who eats only chicken + egg is never shown mutton or seafood. |
| Non-Vegetarian | **By frequency** | User sets how often they eat non-veg: **Occasional**, **Weekly**, or **Daily** (optionally per food type). | Drives how often the AI Generator slots non-veg meals vs. veg meals, and respects day/context rules (see Overlay Modifiers). |
| Non-Vegetarian | **Pescatarian** | Vegetarian diet plus **fish/seafood only** — no chicken, mutton, or other meat (eggs optional). | Bridge type. Stored as Non-Vegetarian with food-types limited to fish/seafood (± egg). |
| Non-Vegetarian | **Flexitarian** | Primarily vegetarian, eats non-veg occasionally. | Bridge type. Stored as Non-Vegetarian with low frequency; plans are veg-dominant with occasional non-veg slots. |

##### Overlay Modifiers (independent of Veg / Non-Veg)

Overlay modifiers apply **on top of** the primary category and sub-type, and can stack. They never expand what is allowed — they only further restrict it. A modifier on a Vegetarian profile that references meat (e.g., Halal/No-beef) simply has no effect on suggestions but is retained for restaurant/grocery context and household sharing.

- **Multi-select exclusion modifiers:**
  - **Halal** — bias meat suggestions and restaurant/grocery results to Halal-certified sources; surface Halal labels.
  - **Kosher** — bias to Kosher-certified items; apply meat/dairy separation conventions in companion-dish logic.
  - **No-beef** — globally exclude beef and beef-derived items (high India relevance; on by default for many Indian users, but explicit, not assumed).
  - **No-pork** — globally exclude pork and pork-derived items (e.g., gelatin, lard).
  - **No-onion-garlic** — exclude onion/garlic from recipes and companions (auto-enabled for Jain and Sattvic).
  - **Allergen exclusions** — exclude user-declared allergens (e.g., peanut, tree nuts, soy, gluten, dairy, shellfish, sesame); these are hard, safety-critical filters and override all suggestion logic (see Section 18).

- **Day / context rules (auto-veg windows):** Even a Non-Vegetarian user can mark recurring or event-based windows during which only **Vegetarian** suggestions are produced:

| Rule type | Examples | Behavior |
|---|---|---|
| **Weekly veg days** | "Veg on Tuesdays / Mondays / Saturdays / Thursdays" | On the chosen weekday(s), the AI Generator, Scanner companions, recipes, and restaurant suggestions behave as if the user were Vegetarian for that day only. |
| **Festival / fasting windows** | **Navratri**, **Shravan / Sawan month**, **Ekadashi**, Paryushan, Lent, Ramadan-linked patterns | Auto-veg (or further-restricted, e.g., Navratri *vrat* food rules) for the configured date range; calendar-aware with India festival dates. |
| **Personal one-off** | "Veg today", "Veg this week" | Per-day / per-range exception (see Data Model). |

> Day/context rules never override safety floors (Section B) or eating-disorder safeguards (Section 26): a fasting window adjusts food *type*, not calorie targets, and is never framed as punishment or crash-compensation.

##### How It Propagates

The Veg / Non-Veg setting (plus sub-type and active overlay modifiers, including any day/context rule in effect) is the primary filter applied across every food-facing feature.

| Feature | How the Veg / Non-Veg setting changes its behavior |
|---|---|
| **Diet Plans & AI Generator (Section D)** | Only suggests foods matching the active category. For Vegetarian users, non-veg protein slots are swapped for **paneer, dal/legumes, soya chunks/tofu, rajma/chana, curd, milk** while preserving the macro/protein target from Section B. For Non-Vegetarian, only the selected food types appear, at the chosen frequency. On a day with an active veg-day/fasting window, the generator produces a veg plan for that day. Jain/Sattvic exclusions and overlay modifiers are applied to every generated item. |
| **Food Scanner & Meal Assistant (Section C)** | Recognition results and the conversational assistant are biased to the user's category: ambiguous scans default to the user's likely intent (e.g., "biryani" → veg biryani for a veg user), companion suggestions stay in-category, and the assistant proactively offers in-category alternatives. The scanner still *reports* what an item actually is (it will not mislabel a non-veg item as veg) and flags any cross-category or allergen content. |
| **Custom Nutrition Kit (Section O)** | Selects compliant **product forms**, not just flavors: **plant/pea/rice protein instead of whey** for vegan (whey allowed for lacto-veg), **algal omega-3 instead of fish oil**, **lichen-derived D3 instead of lanolin D3**, **vegetarian/HPMC capsules instead of gelatin**, plant-source iron/B12, no carmine/shellac. Kit composition respects allergen exclusions and Jain/no-onion-garlic constraints. |
| **Recipes / Grocery list** | Only in-category recipes are surfaced; generated grocery lists contain only compliant ingredients and substitute non-veg items with the user's category-appropriate swaps. Jain/no-onion-garlic recipes omit those ingredients and suggest alternatives (e.g., asafoetida/hing in place of onion-garlic). |
| **Restaurant suggestions** | Filters and ranks restaurants/dishes by category and active modifiers — e.g., pure-veg restaurants for veg users, Halal-certified for Halal users, Jain menus where available, fish-only options for pescatarians. |
| **Companion-dish suggestions** | "Goes well with" pairings stay in-category and respect modifiers — a veg main pairs only with veg sides; a no-onion-garlic profile gets compliant accompaniments; pairings honor any active veg-day/fasting window. |

##### Data Model & UX note

- **Storage (Section A profile / data model §8).** The classification is stored as a structured set of fields on the user profile:
  - `dietary.primary` — enum: `VEGETARIAN` | `NON_VEGETARIAN` (required).
  - `dietary.subType` — enum scoped to the primary (e.g., `PURE_VEG`, `EGGETARIAN`, `VEGAN`, `JAIN`, `SATTVIC`; or `PESCATARIAN`, `FLEXITARIAN`, `GENERAL_NONVEG`).
  - `dietary.nonVegFoods[]` — multi-select: `CHICKEN`, `RED_MEAT`, `FISH_SEAFOOD`, `EGG` (Non-Veg only).
  - `dietary.nonVegFrequency` — enum/per-type: `OCCASIONAL` | `WEEKLY` | `DAILY`.
  - `dietary.modifiers[]` — multi-select overlays: `HALAL`, `KOSHER`, `NO_BEEF`, `NO_PORK`, `NO_ONION_GARLIC`, `NO_ROOT_VEG`, allergen codes.
  - `dietary.dayRules[]` — recurring/event veg windows (weekday set, festival/fasting calendar refs).
  - `dietary.exceptions[]` — per-day or per-range overrides (date, scope, resulting effective category).
- **Effective category resolution.** At any meal/plan moment the app computes an **effective category** = primary, narrowed by sub-type, then by active modifiers, then overridden to Veg by any active day-rule or exception. Suggestion engines consume the effective category, never the raw primary alone.
- **Visual indicator.** Food cards and Custom Kit product listings show a clear **veg/non-veg indicator** using the India convention — **green dot/square = vegetarian**, **red/brown dot = non-vegetarian** — with an additional egg sub-indicator for eggetarian items. Indicators reflect what the item *is*, independent of the user's setting, so cross-category items remain honestly labeled.
- **Editable anytime.** The primary toggle, sub-type, and all modifiers are editable from Profile at any time; edits re-resolve the effective category and trigger plan re-evaluation (Section D).
- **Per-day exceptions supported.** Users can set quick one-off exceptions ("Veg today / this week", "non-veg this meal") without changing their primary setting; exceptions are time-boxed and auto-expire, and never alter calorie/macro floors (Sections B, 26).

#### Technical Implementation

- Multi-step wizard interface
- Data validation at each step
- Save progress functionality
- Profile editing capability
- Privacy controls for sensitive data
- Calculation of BMR (Basal Metabolic Rate) and TDEE (Total Daily Energy Expenditure)

#### User Flow

1. Account creation (email/phone/Social login)
2. Basic information collection
3. Health history intake
4. Goal setting
5. Initial plan generation
6. App tutorial

---

### B. Smart Weight Goal Planner

#### Feature Description

Intelligent goal setting and progress planning system that calculates safe, achievable targets based on user profile.

#### Goal Types Supported

1. **Weight Loss**

   - Safe rate: 0.5-1 kg per week
   - Calorie deficit calculation
   - Protein preservation focus
   - Metabolic health preservation
2. **Weight Gain**

   - Calorie surplus calculation
   - Muscle-building focus
   - Healthy fat inclusion
   - Strength training recommendations
3. **Muscle Gain**

   - High-protein requirements
   - Calorie surplus for muscle building
   - Macro ratios (40% protein, 30% carbs, 30% fats)
   - Exercise program suggestions
4. **Fat Loss**

   - Body recomposition approach
   - Moderate calorie deficit
   - High-protein maintenance
   - Strength training emphasis
5. **Medical Diets**

   - Diabetes management (glycemic control)
   - Thyroid support (metabolic optimization)
   - PCOS management (insulin sensitivity)
   - Cholesterol control (heart-healthy)
   - Blood pressure management (DASH diet principles)
   - Kidney disease support (protein/electrolyte management)
   - Liver health support (detox-friendly)
6. **Maintenance**

   - Calorie balance
   - Nutrient optimization
   - Lifestyle sustainability

#### Calculations Performed

- **BMR Calculation**: Using Mifflin-St Jeor Equation

  - Men: BMR = 10 × weight(kg) + 6.25 × height(cm) - 5 × age(years) + 5
  - Women: BMR = 10 × weight(kg) + 6.25 × height(cm) - 5 × age(years) - 161
- **TDEE Calculation**: BMR × Activity Multiplier
- **Goal Calorie Calculation**:

  - Weight Loss: TDEE - 500 to 750 kcal/day
  - Weight Gain: TDEE + 300 to 500 kcal/day
  - Maintenance: TDEE ± 100 kcal/day
- **Macro Targets**:

  - Protein: 1.6-2.2 g per kg body weight (higher for muscle gain)
  - Fats: 25-35% of total calories
  - Carbs: Remaining calories
- **Timeline Estimation**: Based on goal and safe rate of change

#### Safety Limits

- Minimum calorie threshold (1200 kcal for women, 1500 kcal for men)
- Maximum weekly weight loss (1% of body weight)
- Medical clearance recommendations for extreme goals
- Plateau detection and plan adjustment

#### Progress Tracking

- Weekly weight trend analysis
- Body measurement tracking (optional)
- Photo progress (optional)
- Timeline adjustments based on actual progress
- Success probability estimation

---

### C. AI Food Scanner (Camera-Based Food Recognition)

#### Feature Description

**Click Photo to Scan Calories** - Advanced AI-powered food recognition system that allows users to simply click/take a photo of any food item and instantly receive comprehensive nutritional information including calories, macros, vitamins, and minerals. This is the core feature that makes food tracking effortless and accurate.

#### Primary Functionality: Photo-to-Calorie Scanning

**How It Works:**

1. **User Action**: User clicks/taps the camera button in the app
2. **Photo Capture**: User takes a photo of their food (single item or complete meal)
3. **Instant Processing**: AI analyzes the photo in real-time
4. **Calorie Detection**: System instantly displays calorie count for the food
5. **Complete Nutrition**: Full nutritional breakdown is provided
6. **Quick Logging**: User can add to daily log with one tap

#### AI Technology Stack

- **Computer Vision Model**: Custom-trained CNN (Convolutional Neural Network) or Transformer-based model
- **Deep Learning Framework**: TensorFlow / PyTorch
- **Food Database**: Integration with USDA Food Database + Custom regional database (10,000+ foods)
- **Image Processing**:
  - Preprocessing (noise reduction, contrast enhancement)
  - Object detection and segmentation
  - Portion size estimation using reference objects
  - Multi-food item separation
- **Real-time Processing**: Optimized for mobile devices with cloud acceleration

#### Detection Capabilities

1. **Food Identification**

   - **Single Food Items**: Apple, banana, roti, rice, chicken, etc.
   - **Multiple Food Items**: Complete meals with multiple dishes
   - **Mixed Dishes**: Curry, biryani, salad, pasta, pizza
   - **Regional and Ethnic Foods**: Indian, Chinese, Italian, Mexican, etc.
   - **Restaurant Dishes**: Recognizes popular restaurant meals
   - **Packaged Foods**: If barcode visible, can cross-reference
   - **Homemade vs. Restaurant**: Distinguishes preparation style
2. **Instant Calorie Detection**

   - **Primary Output**: Total calories in the food/meal
   - **Per Item Calories**: If multiple items, shows calories for each
   - **Serving Size Calories**: Calories per standard serving
   - **Portion-Adjusted Calories**: Automatically adjusts based on estimated portion
   - **Confidence Score**: Shows accuracy level (High/Medium/Low)
3. **Complete Nutritional Information Extracted**

   - **Calories (kcal)**: Primary metric displayed prominently
   - **Macronutrients**:
     - Protein (grams) - with percentage of daily goal
     - Carbohydrates (grams) - with breakdown of simple/complex carbs
     - Fats (grams) - with saturated/unsaturated/trans fat breakdown
     - Fiber (grams)
   - **Micronutrients**:
     - Vitamins (A, B-complex, C, D, E, K) - with % daily value
     - Minerals (Iron, Calcium, Magnesium, Zinc, Potassium, etc.) - with % daily value
   - **Other Nutrients**:
     - Sugar content (grams)
     - Sodium content (mg)
     - Cholesterol (mg)
     - Saturated/Unsaturated fats breakdown
     - Trans fats (if any)
     - Water content
4. **Portion Size Estimation**

   - **Visual Analysis**: Uses reference objects (plate, hand, utensils) to estimate size
   - **Volume Estimation**: Calculates approximate volume/weight
   - **Manual Adjustment**: User can adjust portion size with slider
   - **Common Serving Sizes**: Suggests standard serving sizes (1 cup, 100g, etc.)
   - **Weight-Based Entry**: Option to enter exact weight for precision
   - **Portion Multiplier**: Easy adjustment (0.5x, 1x, 1.5x, 2x portions)

#### Additional Features

1. **Healthier Alternatives**

   - **Lower-Calorie Options**: Suggests similar foods with fewer calories
   - **Ingredient Substitutions**: Healthier ingredient alternatives
   - **Cooking Method Improvements**: Better cooking techniques
   - **Calorie Comparison**: Shows how many calories saved with alternatives
2. **Homemade vs. Restaurant Comparison**

   - **Calorie Difference**: Shows calorie variance between homemade and restaurant versions
   - **Health Impact**: Nutritional quality comparison
   - **Cost Comparison**: Estimated cost difference (optional)
   - **Recommendation**: Suggests which is better for user's goals
3. **Food Quality Score**

   - **Nutritional Density Score**: 1-10 rating based on nutrient content
   - **Health Impact Rating**: Positive/Neutral/Negative for user's goals
   - **Goal Alignment**: How well this food fits user's current goals
   - **Visual Indicator**: Color-coded score (Green/Yellow/Red)
4. **Meal Context**

   - **Meal Type Detection**: Automatically suggests Breakfast/Lunch/Dinner/Snack
   - **Meal Timing Recommendations**: Best time to eat based on user's schedule
   - **Macro Balance Check**: Shows how this meal fits daily macro targets
   - **Daily Impact Preview**: Shows how this food affects daily totals
5. **Photo Quality Enhancement**

   - **Auto-Enhancement**: Automatically improves photo quality if needed
   - **Multiple Angle Support**: Can process photos from different angles
   - **Low Light Handling**: Works in various lighting conditions
   - **Blur Detection**: Warns if photo is too blurry for accurate detection

#### Technical Specifications

**Performance Requirements:**

- **Response Time**: < 3 seconds for food recognition (target: < 2 seconds)
- **Accuracy Target**:
  - > 85% for common foods
    >
  - > 70% for mixed dishes
    >
  - > 90% for single, clear food items
    >
- **Offline Capability**: Basic recognition available offline (limited food database)
- **Online Mode**: Full database and advanced features require internet

**Image Requirements:**

- **Minimum Resolution**: 640x480 pixels
- **Optimal Resolution**: 1920x1080 or higher
- **Supported Formats**: JPEG, PNG, HEIC (iOS)
- **File Size Limit**: 10 MB per image
- **Multiple Photos**: Can process up to 5 photos per meal

**Camera Integration:**

- **Native Camera**: Direct access to device camera
- **Gallery Selection**: Option to select from photo gallery
- **Flash Support**: Automatic flash if low light detected
- **Focus Assistance**: Auto-focus with tap-to-focus option
- **Grid Overlay**: Optional grid for better composition

**Processing Requirements:**

- **Cloud Processing**: Primary processing on cloud servers for accuracy
- **Edge Processing**: Basic recognition on device for speed
- **Hybrid Approach**: Quick device preview, detailed cloud analysis
- **Caching**: Cached results for similar foods to speed up future scans

#### Detailed User Flow: Click Photo to Scan Calories

**Step-by-Step Process:**

1. **Access Camera**

   - User taps "Scan Food" button on home screen or food log screen
   - Camera interface opens with live preview
   - Optional: Grid overlay, flash toggle, gallery option visible
2. **Photo Capture**

   - User positions food in camera frame
   - Optional: Tap to focus on specific food item
   - User clicks/taps capture button
   - Photo is captured and displayed for review
3. **Photo Review (Optional)**

   - User can retake photo if not satisfied
   - User can proceed to scan
   - Photo is automatically uploaded to processing server
4. **AI Processing**

   - Loading indicator shows "Analyzing food..."
   - Progress: "Detecting food items..." → "Calculating nutrition..." → "Complete"
   - Processing happens in background (2-3 seconds)
5. **Results Display**

   - **Primary Display**: Large calorie count prominently shown (e.g., "450 kcal")
   - **Food Items Identified**: List of detected foods with confidence scores
   - **Nutritional Breakdown**: Expandable sections for macros, vitamins, minerals
   - **Portion Size**: Estimated portion with adjustment slider
6. **User Confirmation/Correction**

   - User can confirm detected foods (tap checkmark)
   - User can correct food items if wrong (tap to edit)
   - User can add missing food items manually
   - User can adjust portion size
7. **Portion Adjustment**

   - Visual slider to adjust portion (0.5x to 3x)
   - Calories and nutrition update in real-time as slider moves
   - Option to enter exact weight/volume
8. **Meal Context Selection**

   - User selects meal type: Breakfast/Lunch/Dinner/Snack
   - Optional: Time of meal entry
   - System shows how this meal fits daily goals
9. **Add to Daily Log**

   - One-tap "Add to Log" button
   - Food is added to daily nutrition tracker
   - Daily totals update automatically
   - Success confirmation shown
10. **Additional Actions**

    - **Save to Favorites**: Quick access for frequently eaten foods
    - **Share**: Share food scan results with friends/family
    - **View Details**: Expand to see full nutritional information
    - **Get Alternatives**: View healthier alternatives
    - **Add Notes**: Optional notes about the meal

#### Error Handling & Edge Cases

**Poor Photo Quality:**

- Blur detection: Warns user to retake photo
- Low light: Suggests better lighting or use flash
- Too close/far: Suggests optimal distance
- Multiple attempts: Allows up to 3 retakes

**Unrecognized Foods:**

- Shows "Food not recognized" message
- Offers manual entry option
- Suggests similar foods from database
- Option to submit for AI model improvement

**Multiple Food Items:**

- Separates and identifies each item
- Shows calories for each item individually
- Total calories for complete meal
- User can remove items or adjust portions individually

**Uncertain Recognition:**

- Shows confidence score (High/Medium/Low)
- Displays top 3 possible matches
- User selects correct match
- System learns from user corrections

#### Smart Clarification & Adaptive Question Flow (Accuracy Refinement)

##### Recognition Confidence Tiers & the Not-Recognized Flow

Because a photo cannot perfectly compute calories — hidden oil, ghee, sugar, cream, and true portion are largely invisible, especially in mixed and gravy dishes — the AI Food Scanner does not pretend to be exact. Instead it returns a **fast estimate plus a confidence band**, then asks the *fewest* possible tap-chip questions, and only when an answer would materially move the number (default threshold: **±15% kcal**). Confident scans log in a single tap with zero questions; when a dish is not recognized, the scanner first asks for a **cuisine/category**, then resolves the exact food via search rather than forcing a wrong label.

When a photo is captured, the vision model returns a ranked candidate list, each with a normalized **match score (0–100)**, plus a scene signal for **item count** (single dish vs. multi-item plate/thali). Two numbers drive the entire flow: the **top-1 score** and the **gap** between top-1 and top-2. A high score with a wide gap means the model is sure; a high score with a narrow gap means it is confused between look-alikes (e.g., *poha* vs. *upma*) and must disambiguate even though raw confidence looks good.

###### Tier definitions

| Tier                     | Trigger (heuristic)                                    | What the user sees                                                                     | Max questions               | Default action                      |
| ------------------------ | ------------------------------------------------------ | -------------------------------------------------------------------------------------- | --------------------------- | ----------------------------------- |
| **HIGH**           | Top-1 ≥ 85**and** gap to top-2 ≥ 20            | Result card with name, photo, est. calories + confidence badge                         | 0 (optional 1 portion chip) | 1-tap**Confirm & Log**        |
| **MEDIUM**         | Top-1 ≥ 60, or top-1 ≥ 85 with gap < 20              | "Is this**X**, **Y**, or **Z**?" — top-3 candidates with thumbnails | 1 tap to pick               | Pick one → log (or 1 portion chip) |
| **LOW**            | Top-1 < 60 but a food is clearly present               | Cuisine/category chips first, then likely items in that category                       | 1 category tap + 1 item tap | Pick category → pick item          |
| **NOT RECOGNIZED** | No food detected, or all candidates below floor (< 30) | Search screen (text + voice), pre-filtered if any cuisine hint                         | Search + select             | Search → select → log             |

The thresholds above are **defaults**; they self-tune per user (see *Smart defaults & memory*).

###### HIGH confidence — confirm in one tap

- **Display:** large result card — dish name + thumbnail, **estimated calories** as a range or single value, and a **confidence badge** (e.g., "High confidence"). A clarity disclaimer is implicit in the badge, not a question.
- **Questions:** none. The scan is logged on a single **Confirm & Log** tap.
- **Optional single portion chip:** shown only when portion materially changes kcal (gravy/rice/sweets/oily items). One row of size chips with a pre-highlighted smart default:
  - *Examples:* `Small` · **`Regular`** · `Large` — or item-specific: `1 dosa` · **`2 dosas`** · `3 dosas`; `½ katori` · **`1 katori`** · `2 katori` (dal/sabzi); `1 slice` · `2 slices` (cake/pizza).
  - The default chip is the user's remembered typical portion. Tapping Confirm without touching chips uses that default.
- **No portion chip** for items where size barely moves kcal (a single apple, plain chai by default cup) — straight to Confirm & Log.

###### MEDIUM confidence — disambiguate among top-3

- **Display:** a compact "**Is this X, Y, or Z?**" row of **up to 3 candidate chips, each with a thumbnail** and the per-candidate calorie estimate, ranked by score. A 4th chip **`None of these →`** drops the user into the LOW-tier category picker (then search).
- **Interaction:** one tap selects the correct item and logs it. If the selected item is portion-sensitive, the same one portion-chip row from HIGH may follow (still ≤ 2 taps total).
- **Look-alike handling:** when the top candidates differ mainly by hidden ingredients rather than appearance (e.g., **plain paratha vs. aloo paratha vs. paneer paratha**, or **dahi vs. raita vs. shrikhand**), the chips are framed as the disambiguating question because that single choice is what moves calories most.

###### LOW confidence — category first, then items

- **Step 1 — Cuisine/Category chips.** A wrapped chip grid, ordered by the user's history and region (India-first defaults surface first):
  - `South Indian` · `North Indian / Punjabi` · `Gujarati` · `Bengali` · `Maharashtrian` · `Mughlai / Biryani` · `Street / Chaat` · `South-East Asian` · `Chinese (Indo-Chinese)` · `Continental` · `Fast food` · `Bakery` · `Sweets / Mithai` · `Beverage` · `Other →`
- **Step 2 — Likely items within category.** After the category tap, show a short visual grid of the most probable items for that category, re-ranked using the (weak) vision signal + user history. Example after **South Indian**: `Plain dosa` · `Masala dosa` · `Idli` · `Vada` · `Uttapam` · `Pongal` · `Upma` · `More →`.
- **Interaction:** typically **2 taps** (category → item) then log. `More →` opens the same search experience as NOT RECOGNIZED, pre-filtered to that category.
- **Escape hatch:** a persistent `Search instead →` link skips straight to text/voice search at any point.

###### NOT RECOGNIZED — name the food via search

When nothing is recognized (or the user taps `None of these` / `Other`), open the **search experience**:

- **Input:** **text search + voice search** ("speak the dish name"), with **autocomplete** after the first characters and tolerance for transliteration (e.g., "rajma", "rajmah", "kidney bean curry" all resolve).
- **Cuisine/category filter:** if a category was already chosen, results are **pre-filtered** to it; the filter chip is editable/removable at the top.
- **Regional & multilingual aliases:** every result shows known **name aliases** so users recognize their term — e.g., `Curd / Dahi / Yogurt`, `Lady finger / Bhindi / Okra`, `Bottle gourd / Lauki / Doodhi`, `Flattened rice / Poha / Aval`, `Buttermilk / Chaas / Mattha`. Search matches against all aliases and across scripts (Hindi/Tamil/Telugu/Bengali etc.).
- **Fast-access lists** shown before/around typing:
  - **Recent** — the user's recently logged foods.
  - **Favorites** — pinned/most-logged foods for 1-tap re-log.
  - **Frequently logged by people near you** — popular nearby/regional dishes (privacy-safe, aggregated) to short-cut local foods (e.g., regional thalis, local snacks).
- **Barcode fallback (packaged foods):** a `Scan barcode` action reads the package and pulls verified label macros — the most accurate path for packaged/branded items, so it is offered prominently whenever the photo looks like packaging.
- **Can't find it → quick manual macro entry:** a `Can't find it?` link opens a minimal form — name + a few tap-chips/sliders for portion and approximate macros (or just calories) — designed to be completable in seconds, never a long form.
- **Improve-the-model submission (active-learning loop):** after a manual entry or a corrected guess, offer `Submit photo + name to improve recognition`. Submissions (photo + chosen/typed label + portion) feed the training pipeline so future scans of that dish land in HIGH/MEDIUM tiers. Opt-in, with clear privacy copy.

###### Multi-item plates (thali / combo)

- **Detect per item:** the model segments the plate into regions and scores each independently (e.g., a thali → *rice*, *dal*, *sabzi*, *roti*, *salad*, *pickle*).
- **Per-item confidence, per-item behavior:** apply the tiers **independently** to each detected item.
  - High-confidence items are auto-filled and shown as a checklist with estimates — **no questions**.
  - Only **low/ambiguous items** raise a chip question, and they are **batched** into a single review screen ("Confirm the 2 items we weren't sure about") rather than interrupting one at a time.
- **Plate summary:** a combined calorie total with a per-item breakdown; user can remove an item (not eaten), adjust one portion, then **Log all** in one tap.
- **Friction guard:** if more than N items are uncertain, fall back to "log the plate as a *[cuisine] thali* preset" with an editable component list, rather than asking many questions.

###### Smart defaults & memory (applies to all tiers)

- **Remembered portions & choices:** the user's typical portion per dish becomes the pre-selected chip; repeated corrections of a guess re-rank that user's candidates.
- **Adaptive thresholds:** if a user almost always accepts HIGH suggestions, marginal MEDIUM cases may be promoted to a 1-tap confirm; if a user frequently corrects, the app asks one more clarifying chip.
- **Material-change gate:** a question is only surfaced when the candidate answers differ by ≥ **±15% kcal** (configurable). Otherwise the smart default is applied silently and remains editable in the logged entry.

###### Flow diagram (text)

```
                         ┌─────────────┐
                         │    SCAN     │
                         └──────┬──────┘
                                ▼
                    ┌───────────────────────┐
                    │  Multi-item plate?     │──yes──▶ segment → run each region
                    └───────────┬───────────┘         through the same branch,
                                │ no                   batch only low-conf items
                                ▼
                    ┌───────────────────────┐
                    │  Score top candidates  │
                    │  (top-1 score + gap)   │
                    └───────────┬───────────┘
                                ▼
        ┌───────────────┬───────────────┬────────────────┬────────────────┐
        ▼               ▼               ▼                ▼
     HIGH            MEDIUM            LOW          NOT RECOGNIZED
  ≥85 & gap≥20    ≥60 / narrow gap   <60 (food)    none / <30 floor
        │               │               │                │
   show result    "Is this X/Y/Z?"  pick CUISINE      text + voice
   + confidence    top-3 thumbs      ▼                 SEARCH
        │          + None of these  pick ITEM         (filter, aliases,
   (opt. 1          │   │            in category       recent/fav/nearby,
   portion chip)    │   └──None──▶   │                 barcode, manual,
        │           ▼                ▼                 submit-to-improve)
        │        pick one ──────────────────────────────┤
        ▼           ▼                ▼                    ▼
   ┌─────────────────────────────────────────────────────────┐
   │            REFINE (portion chip only if material)         │
   └───────────────────────────┬───────────────────────────────┘
                                ▼
                          ┌───────────┐
                          │    LOG    │  (1 tap; remembers choices)
                          └───────────┘
```

##### Adaptive Clarification Questions — Rules & Question Types

A photo cannot resolve hidden oil/ghee, sugar, cream, or true portion — the levers that move calories most. So the scanner returns a fast estimate + confidence band, then asks the *fewest* tap-chip questions, and only when an answer would materially move the number. Confident scans log in one tap with zero questions.

###### Catalog of clarifying question types

Each type below is a chip-question (tappable options, never typing). "Refines" states what the answer changes; "Impact" is the typical calorie swing it can resolve.

| # | Question type                      | Example chip prompt                  | Example options (chips)                                                                       | Refines                               | Typical calorie impact                              |
| - | ---------------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------------- |
| 1 | **Identity disambiguation**  | "Is it this?"                        | Plain Dosa · Masala Dosa · Uttapam · "None of these → search"                             | Which food record / base macros       | Very high (wrong item = wrong everything)           |
| 2 | **Cuisine / category**       | "What kind of dish?"                 | South Indian · Punjabi/North Indian · Chinese · Continental · Mughlai                     | Narrows search space when ID fails    | High (only when unrecognized)                       |
| 3 | **Cooking method**           | "How was it cooked?"                 | Raw · Boiled · Steamed · Grilled · Shallow-fried · Deep-fried                            | Absorbed-fat & water content          | High (deep-fried vs steamed ≈ 1.4–2.0×)          |
| 4 | **Oil / ghee richness**      | "How rich is the gravy?"             | Light · Medium · Rich/Restaurant-style                                                      | Added fat per serving                 | **Highest for gravies** (see below)           |
| 5 | **Portion size**             | "How much?"                          | 1 katori · 2 katori · ½ plate · Full plate · Small/Medium/Large · Count (e.g., 2 rotis) | Total quantity (scales everything)    | **Highest overall** (linear scaler)           |
| 6 | **Homemade vs outside**      | "Where's it from?"                   | Homemade · Restaurant/Outside · Packaged                                                    | Default oil/ghee/sugar richness prior | Medium–high (sets defaults for #4, #8)             |
| 7 | **Base/gravy & protein**     | "What's the base?" / "Main protein?" | Tomato · Onion · Cream · Cashew · Coconut  //  Paneer · Chicken · Egg · Veg · Dal     | Macro profile of the dish core        | High (cashew/cream base ≈ +40–70% vs tomato)      |
| 8 | **Sweetened? / sugar level** | "How sweet?"                         | Unsweetened · Lightly sweet · Regular · Extra sweet                                        | Added sugar (drinks/desserts)         | High for chai/lassi/desserts (sugar ≈ 16 kcal/tsp) |
| 9 | **Add-ons / toppings**       | "Anything extra?"                    | Extra ghee · Butter · Cheese · Dressing · Nuts · None                                    | Surface/added fats                    | Medium (e.g., +1 tsp ghee on roti ≈ +40 kcal)      |

###### Why oil/ghee richness is the single biggest lever (for gravies)

- Fat carries **9 kcal/g** vs 4 kcal/g for carbs/protein, so small invisible volumes dominate calories.
- A paneer/dal gravy's *core ingredients* are nearly fixed, but **added oil/ghee swings from ~1 tsp (light) to 4–6 tsp (restaurant)** — that alone can be **+150–300 kcal per katori**.
- It is **optically invisible** in a photo (absorbed into gravy, pooled, or off-frame), so the model cannot infer it — making it the highest-value question to ask when confidence on richness is low.
- Therefore richness is asked *before* finer questions like base type or toppings whenever the dish is a gravy/curry.

###### Rules governing questions

- **Fewest-questions principle / hard cap.** Maximum **2–3 chip questions per scan** (target: 1). If more than 3 uncertainties exist, ask only the top-impact ones and apply smart defaults to the rest.
- **Materiality threshold.** Ask a question **only if the best-vs-worst answer would change the estimate by more than ~10–15% kcal** (configurable). If the swing is below threshold, **skip and use a smart default** silently.
- **Impact-ranked ordering.** Always prioritize by calorie impact: **Portion → Oil/Ghee richness → Cooking method → Base/protein → Sugar → Add-ons**. Identity/cuisine questions preempt all others (you must know *what* it is before refining *how much*).
- **Tap-chips only, never typing.** Every question is answerable in one tap. A persistent **"Looks right ✓"** one-tap button accepts all current defaults and logs immediately — no questions required for high-confidence scans.
- **Smart defaults + memory.** Pre-fill each chip with the user's most common prior answer for that food ("You usually log **medium oil**", "Usually **2 rotis**"). Defaults are also seeded by context (homemade vs restaurant, time of day, region = India → ghee/oil priors).
- **Per-food, per-user memory.** Store the user's typical answers keyed by food + context; after ~2–3 confirmations, **stop asking** that question for that food and apply the learned default (with an undo/edit affordance).
- **Live feedback on every tap.** Each chip selection updates the number and confidence in real time, e.g. *"Rich gravy → +120 kcal · Confidence: Medium → High"*. The user sees exactly what each answer is worth.
- **Confidence gating.** Questions are triggered by *per-attribute* confidence, not overall. A scan can be high-confidence on identity but low on portion → ask only portion.
- **Graceful unrecognized path.** If identity confidence is below threshold and top-3 fails: ask **Cuisine/category (Q2)** → search food name within that cuisine → then resume normal refinement. Never dead-end the user.

###### Worked logic — answers → multipliers → confidence

The estimate is built as a **base value times independent multipliers**, with each answered question both adjusting the value and raising confidence by collapsing that attribute's uncertainty range.

`Calories = Base_per_unit × Portion_multiplier × Method_multiplier × Richness_multiplier × Addons_delta`

**Example multiplier maps (illustrative):**

| Attribute         | Answer                               | Multiplier / delta      |
| ----------------- | ------------------------------------ | ----------------------- |
| Portion           | 1 katori / 2 katori / Full plate     | ×1.0 / ×2.0 / ×3.0   |
| Cooking method    | Steamed / Shallow-fried / Deep-fried | ×1.0 / ×1.3 / ×1.7   |
| Oil/ghee richness | Light / Medium / Rich                | ×0.85 / ×1.0 / ×1.35 |
| Sugar (drink)     | Unsweetened / Regular / Extra        | +0 / +60 / +110 kcal    |
| Add-on            | None / +1 tsp ghee / +cheese slice   | +0 / +40 / +70 kcal     |

**Confidence model.** Each unanswered high-impact attribute widens the estimate's range; each answer narrows it.

- Start: `Confidence = f(identity_conf, sum of open uncertainty ranges)`.
- Answering an attribute removes its range from the total → confidence rises a tier.
- Bands: **Low** (range > ±35%) → **Medium** (±15–35%) → **High** (< ±15%). Below threshold uncertainty, no further questions are asked.

**Worked example — "Paneer gravy" scan:**

1. **Initial scan:** Identity = Paneer Butter Masala (88% — high). Portion unknown, richness unknown. Estimate **≈ 350 kcal · Confidence Low (±40%)**.
2. **Q1 (highest impact) — Portion:** "How much?" → user taps **2 katori** → ×2.0 → **≈ 700 kcal · Confidence Medium**.
3. **Q2 — Oil/ghee richness:** "How rich?" (pre-filled *Medium*, user's usual) → user taps **Rich** → ×1.35 → live *"+245 kcal"* → **≈ 945 kcal · Confidence High (±12%)**.
4. **Stop:** Remaining attributes (base = cream already implied by item, no add-ons) are below the materiality threshold → **no more questions**; offer **"Looks right ✓"** to log.
5. **Memory write:** Save "Paneer Butter Masala → Rich, 2 katori" so next time it logs in **one tap** with these defaults and **zero questions**.

##### Category-Specific Question Sets

Across every category below, the firing logic is constant: the AI returns a fast estimate + confidence band, and only asks chip questions when the answer would move calories by a material amount (skip any question whose worst-case swing is under ~10–15% of the dish). All questions are tap-chips; the previously chosen answer becomes a remembered **smart default**, shown pre-selected, so a confident scan logs in one tap.

**Question-firing logic (applies to every table below)**

- **High confidence (≥80%)** + a remembered default → log in one tap, zero questions.
- **Medium confidence (60–80%)** → ask the single highest-leverage chip (usually portion or richness).
- **Low confidence (<60%)** → ask up to 3 chips, or fall back to the cuisine/category + search path.
- Never exceed 3 chips. Order chips by calorie leverage (biggest lever first) so an impatient user can stop early.

###### 1. Gravies / Curries

| Category                               | What the AI asks (1–3 chips)   | Options                                            | Why it matters (calorie lever)                                |
| -------------------------------------- | ------------------------------- | -------------------------------------------------- | ------------------------------------------------------------- |
| Paneer butter masala / makhani gravies | Richness of gravy?              | Home/light · Restaurant/rich · Extra creamy      | Butter + cream + cashew base swings 250–450 kcal/serving     |
| Chicken / mutton curry                 | Portion (pieces)? + Gravy type? | 2–3 pc · 4–5 pc / Thin/home · Thick/restaurant | Meat quantity and oil-floating gravy each shift 100–200 kcal |
| Dal makhani                            | Richness?                       | Light · Restaurant (butter+cream)                 | Cream + butter finish nearly doubles a plain dal              |
| Kadhai / dry sabzi (veg)               | Portion (katori)?               | 1 katori · 2 katori                               | Lower oil ceiling, so portion is the main lever               |

###### 2. Rice Dishes

| Category   | What the AI asks (1–3 chips) | Options                                            | Why it matters (calorie lever)                    |
| ---------- | ----------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| Biryani    | Veg or meat? + Portion?       | Veg · Chicken · Mutton / 1 plate · 1.5 plate    | Meat + ghee/oil-layered rice swings 200–400 kcal |
| Pulao      | Portion (katori/plate)?       | 1 katori · 1 plate                                | Mild oil; portion dominates                       |
| Fried rice | Egg/meat add-ins? + Portion?  | Plain veg · Egg · Chicken / 1 plate · 1.5 plate | Wok oil + protein add-ins shift 150–300 kcal     |
| Khichdi    | Plain or ghee/masala?         | Plain/light · Ghee/moong-masala                   | Added ghee is the only big lever                  |
| Curd rice  | Portion?                      | 1 katori · 1.5 katori                             | Low variance; ask only on low confidence          |

###### 3. Indian Breads

| Category                | What the AI asks (1–3 chips)              | Options                                             | Why it matters (calorie lever)                      |
| ----------------------- | ------------------------------------------ | --------------------------------------------------- | --------------------------------------------------- |
| Roti / chapati / phulka | How many? + Ghee/oil applied?              | 1 · 2 · 3 / Dry · Ghee-smeared                   | Each roti ~70–120 kcal; ghee adds ~45 kcal each    |
| Paratha                 | Plain or stuffed? + How many? + Cooked in? | Plain · Aloo/paneer stuffed / 1 · 2 / Oil · Ghee | Stuffing + cooking fat swings 100–250 kcal each    |
| Naan / butter naan      | Plain or butter? + How many?               | Plain · Butter / 1 · 2                            | Butter brush adds ~60–90 kcal each                 |
| Poori                   | How many?                                  | 2 · 3 · 4                                         | Deep-fried; each ~85–100 kcal, count is everything |

###### 4. South Indian

| Category       | What the AI asks (1–3 chips) | Options                              | Why it matters (calorie lever)                     |
| -------------- | ----------------------------- | ------------------------------------ | -------------------------------------------------- |
| Dosa           | Type?                         | Plain · Masala · Ghee/butter roast | Ghee roast + potato masala can double a plain dosa |
| Idli           | How many?                     | 2 · 3 · 4                          | Steamed/low-fat; only count varies                 |
| Vada (medu)    | How many?                     | 1 · 2                               | Deep-fried, ~130–180 kcal each                    |
| Uttapam        | Toppings?                     | Plain · Onion · Mixed veg          | Oil on griddle + toppings, modest swing            |
| Accompaniments | Sambar / chutney included?    | Sambar only · + Coconut chutney     | Coconut chutney adds ~90–120 kcal                 |

###### 5. Dals & Legumes

| Category        | What the AI asks (1–3 chips) | Options                                          | Why it matters (calorie lever)                    |
| --------------- | ----------------------------- | ------------------------------------------------ | ------------------------------------------------- |
| Dal tadka / fry | Tadka richness? + Portion?    | Light · Heavy ghee tadka / 1 katori · 2 katori | Ghee/oil tadka adds 60–150 kcal                  |
| Rajma / chole   | Portion? + Gravy richness?    | 1 katori · 2 katori / Home · Restaurant-rich   | Oil-heavy chole gravy swings 100–200 kcal        |
| Sambar          | Portion?                      | 1 katori · 2 katori                             | Low fat; portion only, ask only on low confidence |

###### 6. Snacks / Street Food / Fried

| Category       | What the AI asks (1–3 chips) | Options                          | Why it matters (calorie lever)              |
| -------------- | ----------------------------- | -------------------------------- | ------------------------------------------- |
| Samosa         | How many?                     | 1 · 2 · 3                      | Deep-fried, ~140–180 kcal each             |
| Pakora / bhaji | Portion?                      | Small plate · Large plate       | Oil-soaked; portion dominates 200–450 kcal |
| Vada pav       | How many?                     | 1 · 2                           | Fried vada + bun + chutney, ~290 kcal each  |
| Momos          | Steamed or fried? + How many? | Steamed · Fried / 4–5 · 8–10 | Frying adds ~40% kcal; count drives total   |
| Fries          | Portion?                      | Small · Medium · Large         | Portion swings 220–500 kcal                |

###### 7. Beverages

| Category      | What the AI asks (1–3 chips) | Options                                            | Why it matters (calorie lever)               |
| ------------- | ----------------------------- | -------------------------------------------------- | -------------------------------------------- |
| Tea / chai    | Sugar? + Milk type?           | No sugar · 1 tsp · 2 tsp / Regular · Toned/skim | Sugar + full-fat milk swings 40–120 kcal    |
| Coffee        | Sugar + milk style?           | Black · With milk · Latte/creamy                 | Milk + syrup can 5× a black coffee          |
| Lassi         | Sweet or salted? + Size?      | Sweet · Salted (chaas) / Glass · Tall            | Sugar + full-fat curd swings 120–300 kcal   |
| Chaas         | (none, smart default)         | —                                                 | Low-cal; auto-log                            |
| Fresh juice   | Added sugar? + Size?          | No sugar · Sweetened / Small · Large             | Added sugar adds 60–150 kcal                |
| Soft drink    | Regular or diet? + Size?      | Regular · Diet/zero / Can · Bottle               | Diet ~0 vs regular ~140–250 kcal            |
| Protein shake | Water or milk base? + Scoops? | Water · Milk / 1 · 2                             | Milk base + extra scoop swings 100–250 kcal |

###### 8. Sweets / Desserts

| Category      | What the AI asks (1–3 chips) | Options                                 | Why it matters (calorie lever)           |
| ------------- | ----------------------------- | --------------------------------------- | ---------------------------------------- |
| Gulab jamun   | How many?                     | 1 · 2 · 3                             | Syrup-soaked fried, ~120–150 kcal each  |
| Halwa         | Portion?                      | 1 katori · 2 katori                    | Ghee + sugar dense, 200–400 kcal/katori |
| Ice cream     | Scoops? + Type?               | 1 · 2 / Regular · Premium/kulfi       | Premium fat content swings 100–250 kcal |
| Kheer         | Portion?                      | 1 katori · 2 katori                    | Sugar + full-fat milk reduction          |
| Cake / pastry | Slice size? + Frosted?        | Small · Large / Plain · Cream-frosted | Frosting + size swings 150–400 kcal     |

###### 9. Salads / Raw / Fruit

| Category              | What the AI asks (1–3 chips) | Options                   | Why it matters (calorie lever)                   |
| --------------------- | ----------------------------- | ------------------------- | ------------------------------------------------ |
| Green / veg salad     | Dressing?                     | None/lemon · Creamy/mayo | Dressing is the only real lever (0 vs 150+ kcal) |
| Fruit bowl            | Portion?                      | Small · Large            | Naturally low; portion only                      |
| Sprouts / chaat-style | Topping/sev added?            | Plain · With sev/chutney | Fried sev + chutney adds 80–150 kcal            |

> For most raw/fruit items at high confidence, auto-log with no questions — variance is low.

###### 10. Continental / Chinese / Fast Food

| Category                | What the AI asks (1–3 chips)       | Options                                    | Why it matters (calorie lever)               |
| ----------------------- | ----------------------------------- | ------------------------------------------ | -------------------------------------------- |
| Pizza                   | Slices? + Crust?                    | 1 · 2 · 3 / Thin · Cheese-burst/deep    | Crust + cheese swings 100–300 kcal/slice    |
| Burger                  | Veg/chicken? + Single/double patty? | Veg · Chicken / Single · Double          | Patty + cheese swings 150–400 kcal          |
| Pasta                   | Sauce base? + Portion?              | Red/marinara · White/cream / Half · Full | Cream sauce nearly doubles red-sauce kcal    |
| Noodles (Hakka/Chinese) | Veg or meat? + Portion?             | Veg · Egg/chicken / 1 plate · 1.5 plate  | Wok oil + protein, 150–350 kcal swing       |
| Sandwich                | Grilled/buttered or plain?          | Plain · Grilled w/ butter-cheese          | Butter + cheese + grill swings 100–250 kcal |

###### 11. Packaged Foods (Barcode Path)

| Scenario                                            | What the AI does                                    | Questions                                     |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------- |
| Barcode scanned, match found                        | Pull exact label nutrition (per serving + per 100g) | **None** — log directly                |
| Multi-serving pack (chips, biscuits, ice cream tub) | Ask servings consumed                               | 1 chip only: Whole pack · Half · 1 serving  |
| Barcode unreadable / no match                       | Fall back to photo + cuisine/category path          | Standard chip flow                            |
| Label visible but no barcode                        | OCR the nutrition panel, confirm serving size       | 1 confirm chip: As-labelled · Custom portion |

**Rule: skip all questions when** a barcode resolves to a single-serve packaged item with a definitive label — the calorie value is known, so friction adds nothing.

##### Example Flows (End-to-End)

**Example 1 — "Masala Dosa" (recognized, medium confidence)**

- **Scan result:** Identified as *Masala Dosa*, confidence **72%**. Base estimate **385 kcal** (band: 330–480).
- **Chips shown (2):**
  - *Dosa type?* → Plain · **Masala** (pre-selected from image) · Ghee/butter roast
  - *Coconut chutney included?* → Sambar only · **+ Coconut chutney**
- **User taps:** Masala + Coconut chutney.
- **Adjustment:** Masala confirms potato filling (no change from default); coconut chutney **+110 kcal**.
- **Final logged estimate:** **495 kcal**, confidence raised to **88%**. One extra tap to confirm and log.

**Example 2 — "Paneer gravy" (oil / base / portion questions)**

- **Scan result:** Identified as *Paneer (gravy)*, confidence **64%**. Base estimate **320 kcal** (band: 250–560 — wide because richness unknown).
- **Chips shown (3, by leverage):**
  - *Richness of gravy?* → Home/light · **Restaurant/rich** · Extra creamy
  - *Portion?* → **1 katori** · 2 katori
  - *Paneer amount?* → Few cubes · **Loaded**
- **User taps:** Restaurant/rich + 1 katori + Loaded.
- **Adjustment:** Restaurant-rich (butter+cream+cashew) **+180 kcal**; loaded paneer **+70 kcal**; portion 1 katori (no change).
- **Final logged estimate:** **570 kcal**, confidence raised to **86%**, band tightened to 530–610.

**Example 3 — "Unrecognized homemade dish"**

- **Scan result:** No confident match (top guess <45%). The AI does **not** force a wrong label.
- **Step 1 — Pick cuisine/category (chips):** **South Indian** · Punjabi/North Indian · Chinese · Continental · Gujarati · Bengali
  - User taps **South Indian**.
- **Step 2 — Search within category:** User types/voice "av…" → autosuggest shows **Avial**, Aviyal-style mix veg.
  - User taps **Avial**.
- **Step 3 — Closest match + portion chip:** AI loads Avial profile (coconut + curd + veg, ~coconut oil). *Portion?* → **1 katori** · 2 katori.
  - User taps **1 katori**.
- **Step 4 — Log:** Estimate **180 kcal** (band 150–230), confidence **75%** (category-matched, not photo-matched). Logged in one tap; *Avial* is now remembered for faster future scans.

#### Conversational & Proactive Meal Logging (AI Meal Assistant)

Most people don't open the app or scan their food while they're eating — they're busy enjoying the meal — so tracking quietly fails. This feature solves that with a proactive, conversational AI Meal Assistant that comes to the user: it asks about meals when the app opens and gently reminds users who haven't opened it (default 1 hour, user-configurable) around their meal windows. Users simply tell the AI in natural language or voice ("I ate paneer butter masala"), and it identifies the food, asks how much and "what did you have it with?", auto-calculates calories, and adds them to the day's total consumed calories — back-dating when the user ate earlier and learning each user's habits so logging trends toward a single tap.

##### Proactive Meal Check-ins & Smart Reminders

The single biggest reason tracking fails is timing: people are busy *eating*, not logging. This module flips the model — instead of waiting for the user to remember, the AI Meal Assistant **comes to the user** at the right moments with a low-effort, conversational nudge that can be answered in one tap. Every prompt is designed to be dismissable, learnable, and forgiving. All proactive behavior reuses the existing notification-frequency governance (Section K) and feeds confirmed entries into the Daily Nutrition Tracker (Section E) and Dashboard (Section H), and awards streak/consistency HealthCoins (Section M).

###### Design Principles

- **Anti-friction first:** the ideal interaction is zero typing — a single chip tap ("Same as usual", "Skipped", "Log lunch").
- **Right moment, not fixed clock:** prompts fire on the user's *learned* meal windows, not hard-coded times.
- **Forgiving and back-dateable:** the user can always log late ("I ate this 2 hours ago") and the entry is back-dated.
- **Never annoying:** strict caps, quiet hours, auto-mute on already-logged meals, and politely-escalate-then-back-off behavior.
- **Reuse, don't reinvent:** portion and food-confidence clarification logic is shared with the AI Food Scanner (Section C); reminder delivery rides the existing notification governance (Section K).

###### App-Open Check-in (the primary capture moment)

When the user opens the app **during or shortly after** one of their learned meal windows, the assistant surfaces a single conversational greeting card at the top of the home/Dashboard with quick-reply chips. This is the highest-converting moment because the user is already in the app.

- **Trigger logic:** app foreground event + current time falls inside (or within a grace window of) a learned meal window + that meal is **not yet logged** for today.
- **Tone:** warm, time-aware, India-localized.
  - Morning: "Good morning! Did you have breakfast yet? 🌞"
  - Midday: "Lunch time — what did you eat?"
  - Evening: "Had your evening chai/snack?"
  - Night: "Did you have dinner? Let's log it before the day ends."
- **Quick-reply chips (one tap each):**

| Chip                                   | What it does                                                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Log lunch** (dynamic per meal) | Opens the conversational logger, pre-scoped to that meal slot.                                                      |
| **Same as usual**                | Re-logs the user's most frequent dish + companions for that meal/day-of-week; still asks a one-tap portion confirm. |
| **Skipped**                      | Marks the meal as intentionally skipped (no calories); silences further nudges for that meal today.                 |
| **Not yet**                      | Defers; assistant re-checks later in the window and may send a single gentle reminder.                              |
| **Something else**               | Opens free-text / voice input ("I ate paneer butter masala…").                                                     |

- **"Same as usual" intelligence:** built from the user's history (see Learned Schedule). E.g., if the user logs *idli + sambar + filter coffee* on most weekday mornings, the chip pre-fills that exact bundle with companions, and only asks "2 idlis or 3?" — a single portion tap.
- **Multi-meal catch-up on open:** if the user opens the app at 9 PM having logged nothing all day, the card stacks unlogged meals: "Looks like breakfast, lunch & a snack aren't logged — want to add them quickly?" with a compact list and per-row "Add / Skipped" chips.

###### Learned Meal Schedule (windows, not clock times)

The assistant **learns each user's typical meal times** rather than assuming fixed hours — critical in India where lunch may be 1–3 PM, dinner often 8:30–10:30 PM, plus a near-universal evening tea/snack slot.

- **What is learned per meal slot (breakfast, lunch, evening snack/chai, dinner, plus optional pre-workout / late-night):**
  - Median start time + typical spread → defines the **meal window** (e.g., lunch = 1:10 PM ± 50 min).
  - Day-of-week variation (weekend brunch, Sunday late lunch, fasting days).
  - Typical dishes + companions for that slot (powers "Same as usual" and companion suggestions).
- **Cold-start defaults (India-tuned), used until ~2 weeks of data:**

| Slot                 | Default window |
| -------------------- | -------------- |
| Breakfast            | 7:30–10:00 AM |
| Lunch                | 12:30–2:30 PM |
| Evening snack / chai | 4:30–6:00 PM  |
| Dinner               | 8:00–10:30 PM |

- **Adaptation:** windows shift with a rolling exponential-weighted average so recent habits dominate; sudden one-off changes (a single 11 PM dinner) don't permanently move the window.
- **Context awareness:** respects fasting patterns the user has declared (e.g., intermittent fasting, Navratri/Ekadashi fasts, Ramadan) — suppresses prompts during fasting hours and shifts to the user's eating window (e.g., post-sunset iftar/suhoor timing).
- **Cross-references:** meal windows are also consumed by Diet Plans (Section D) to time plan-vs-actual comparisons, and by the Tracker (Section E) for "calories remaining at this hour" pacing.

###### Inactivity-Based Reminder (the "you didn't open the app" nudge)

If the user has **not opened the app for a configurable period (default 1 hour)** during or after a meal window, and that meal is still unlogged, the assistant sends a single gentle push reminder.

- **Trigger conditions (all must hold):**
  - Current time is inside or just past a learned meal window.
  - The meal is **not yet logged** and **not marked skipped**.
  - The app has not been opened for ≥ the user's inactivity interval (default **1 hour**).
  - Daily nudge cap not exceeded, not in quiet hours, meal not auto-muted.
- **User-configurable:** the inactivity interval is a **slider** (15 min – 3 hours, default 1 hour), the meal windows are editable via **time pickers**, and the whole reminder system can be **turned off** (globally or per meal slot) in Settings.
- **Copy examples (gentle, never guilt-trippy):**
  - "Had lunch yet? Tap to log it in 5 seconds. 🍽️"
  - "Quick one — what did you have for dinner?"
  - "Don't lose your 6-day streak 🔥 — log lunch?" (only when a streak is actually at risk; ties to HealthCoins, Section M.)
- **Smart suppression:** if a passive signal indicates the user already ate and logged elsewhere (e.g., scanned a meal in Section C within the window), the inactivity reminder is auto-cancelled.

###### Notification Quick-Actions (log without opening the app)

Reminders are actionable so the user can log straight from the notification shade / lock screen.

- **Native push quick-actions:** the notification carries action buttons mirroring the app-open chips: **[Log] [Same as usual] [Skipped] [Snooze 30m]**. "Log" deep-links into the conversational logger pre-scoped to the meal; "Same as usual" logs the learned bundle and shows a confirmation toast with an **Undo**.
- **Inline reply (where OS supports):** "Reply to log" — the user types "2 rotis + dal + curd" directly in the notification and the AI parses it, asking only for any missing portion/companion via a follow-up notification.
- **WhatsApp quick-reply (where available / opted-in):** for users who live in WhatsApp, the assistant sends the same prompt as a WhatsApp message with quick-reply buttons (**Log** / **Same as usual** / **Skipped**) and accepts free-text and **voice notes** ("aaj maine rajma chawal khaya"). Replies are processed by the same NLU + calorie pipeline and synced back to the app. Honors WhatsApp opt-in and business-messaging frequency rules.
- **Channel fallback order (per user opt-in):** in-app card → push → WhatsApp → none. The user picks allowed channels in Settings; the assistant never duplicates the same nudge across channels.

###### Anti-Annoyance Controls

Proactive logging dies the moment it feels like nagging. Hard guardrails:

- **Quiet hours:** no proactive prompts during configured sleep and focus/work blocks (default sleep 11:00 PM–7:00 AM). A meal that falls in quiet hours is queued for the next safe moment (e.g., the next app open) rather than dropped — and never pushed.
- **Max nudges per day:** a hard cap on proactive meal-nudges (default **3/day**), counted within the global Section K notification budget so the app never feels spammy across features.
- **Per-meal mute on log:** the instant a meal is logged (via any channel, including the scanner or manual entry), all further nudges for that meal slot that day are auto-muted.
- **Snooze:** every prompt offers "Remind me in 30 min" (configurable 15/30/60 min). Snoozes are themselves capped (max 2 per meal) so snooze loops can't become spam.
- **Escalate-politely-then-back-off:** at most one reminder per meal window; if ignored, the assistant does **not** re-nudge that meal again that day. If a user ignores meal nudges several days running, the system automatically dials frequency *down* (3 → 1 nudge/day) and surfaces a one-time "Want fewer reminders? Adjust here" prompt — opting toward less, never more.
- **No double-counting risk:** if the user logs the same meal twice (e.g., once via notification, once via app), the assistant detects the likely duplicate and asks "Looks like you already logged lunch — keep both or merge?" before adding to total consumed calories (Section E).
- **Governance tie-in:** all of the above is enforced through the existing notification-frequency governance layer (Section K); this module registers as a budgeted notification source, not a separate uncapped channel.

###### End-of-Day "Catch-up" Prompt

A single, low-pressure sweep before the day closes so nothing silently goes unlogged.

- **Trigger:** a configurable time near end of day (default **9:30 PM**), checking which meals are still unlogged and not marked skipped.
- **Behavior:** one consolidated prompt (never one-per-meal at night):
  - "Did you eat dinner? Add it before midnight 🌙" (single unlogged meal), or
  - "Quick wrap-up: lunch & dinner aren't logged yet. Add them now?" with per-meal **Add / Skipped** chips.
- **Forgiving back-dating:** the user can say "I ate dinner around 8" or tap a time chip, and the entry is **back-dated** to the correct time and counted toward that day's total — supporting the "I ate this 2 hours ago" flow end-to-end.
- **Grace after midnight:** logging is still allowed shortly after midnight and attributed to the prior day, with a clear "Logging yesterday's dinner" label so totals stay accurate.
- **Reward hook:** completing the catch-up to fully log the day can earn a small consistency HealthCoin bonus (Section M) — a positive incentive rather than a guilt nudge.

###### Settings (user-configurable)

| Setting                                | Default                                                                             | Range / Options                                                                             |
| -------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **Proactive check-ins**          | On                                                                                  | On / Off                                                                                    |
| **Inactivity reminder interval** | 1 hour                                                                              | Slider: 15 min – 3 hours (15-min steps)                                                    |
| **Meal windows (per slot)**      | Learned (cold-start: B 7:30–10:00, L 12:30–2:30, Snack 4:30–6:00, D 8:00–10:30) | Time pickers per slot; auto-learn toggle on/off; add/remove slots (pre-workout, late-night) |
| **Per-meal reminders**           | All on                                                                              | On/Off per slot (breakfast, lunch, snack, dinner, custom)                                   |
| **Quiet hours**                  | 11:00 PM – 7:00 AM                                                                 | Time-range picker; add a second range (e.g., work focus block)                              |
| **Max meal-nudges / day**        | 3                                                                                   | 0 – 5                                                                                      |
| **Snooze duration**              | 30 min                                                                              | 15 / 30 / 60 min                                                                            |
| **Channels**                     | In-app + Push                                                                       | In-app card, Push, WhatsApp (opt-in), Email; multi-select with fallback order               |
| **End-of-day catch-up**          | On, 9:30 PM                                                                         | On/Off; time picker                                                                         |
| **"Same as usual" suggestions**  | On                                                                                  | On / Off                                                                                    |
| **Streak reminders**             | On                                                                                  | On / Off (only fires when a HealthCoins streak is at risk)                                  |

##### Conversational Natural-Language Logging ("I ate ___")

**Purpose.** Let users log meals by simply *telling* the AI what they ate — in their own words, by text or voice — instead of opening the scanner and tapping through screens. The AI extracts the items, fills the inevitable Indian-meal gaps (companion items, portions), computes calories, and posts to the day's total after a single confirmation. This is the lowest-friction logging path in Section C and the primary surface the proactive check-in / reminder engine routes into.

###### Input Modes

| Mode                                   | Entry point                                             | Best for                                       | Notes                                                                                                                                                               |
| -------------------------------------- | ------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Free-text chat**               | AI Meal Assistant chat box (Section C)                  | Detailed/multi-item meals                      | Full NLU; supports multi-item, quantity, meal type, and time in one sentence                                                                                        |
| **Voice ("speak what you ate")** | Mic button in chat + voice quick-reply on notifications | Eating-time / hands-busy / typing-averse users | Speech-to-text → same NLU pipeline; supports Hindi/regional + Hinglish speech; shows live transcript so user can correct mishears before parse                     |
| **Notification quick-reply**     | Proactive check-in & reminder push (Section K)          | "Did you have lunch?" moments                  | Inline reply box + tap-chips ("Yes, log it" / "Skip" / "Not yet"); a typed/spoken reply jumps straight into the parse-and-confirm flow without opening the app cold |

**Single-utterance richness.** One input can carry multiple items, quantities, a meal type, and a time. The NLU must decompose all of them in a single pass.

- *Example:* "I had 2 rotis and a katori of paneer butter masala for lunch around 1pm"
  - Items: `roti` (qty 2), `paneer butter masala` (1 katori)
  - Meal type: `lunch`
  - Time: `~13:00` today
- *Example (voice, Hinglish):* "Aaj subah do idli aur ek vada khaya tha" → 2 idli + 1 vada, breakfast, this morning.

###### NLU Extraction

The parser extracts four entity classes from every utterance and maps each food to the food database. It reuses the AI Food Scanner's confidence tiers and category→search fallback so behavior is consistent across scan and chat.

**Entities extracted**

| Entity                       | Examples                                                  | Behavior                                                                                        |
| ---------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Food item(s)**       | "paneer butter masala", "roti", "filter coffee", "dal"    | Mapped to DB; multiple items per sentence supported                                             |
| **Quantity / portion** | "2 rotis", "a katori", "half plate", "ek cup", "thoda sa" | Numeric + unit captured; vague quantifiers ("thoda", "a bit", "lots") flagged for portion chips |
| **Meal type**          | "for lunch", "breakfast", "as a snack"                    | If stated, used directly; if absent, inferred from time (see below)                             |
| **Time**               | "around 1pm", "2 hours ago", "this morning", "abhi"       | Resolved to a timestamp; see Time Handling                                                      |

**Language & transliteration handling**

- **Hinglish / code-mixing:** "2 roti khaya", "had chai with biscuit", "lunch mein rajma chawal."
- **Regional & transliterated terms:** Tamil/Telugu/Kannada/Bengali/Marathi/Gujarati dish names in Roman script (e.g., *pongal, pesarattu, misal pav, dhokla, luchi, bisi bele bath, thepla, poha, upma, khichdi*).
- **Synonyms & spelling variants:** *roti = chapati = phulka*; *curd = dahi = yogurt*; *brinjal = baingan = eggplant*; *lady finger = bhindi = okra*; *chana = chickpea = garbanzo*. Maintained in a synonym/alias map feeding the DB lookup.
- **Brand & outlet names:** "Maggi", "Amul lassi", "MTR sambar", "a McAloo Tikki" map to packaged/branded DB entries where available.

**Confidence tiers (reused from scanner)**

| Tier                    | Meaning                         | UI behavior                                                                                                                                                                   |
| ----------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **High**          | Single confident DB match       | Auto-fill item; no question                                                                                                                                                   |
| **Medium**        | Ambiguous between close matches | Show**top-3 chips** to disambiguate ("Did you mean: *Paneer Butter Masala* / *Paneer Tikka Masala* / *Shahi Paneer*?")                                            |
| **Low / unknown** | No confident match              | **Category → search fallback**: ask category chips ("Was it a *curry / dry sabzi / snack / sweet*?") then in-category search; offer "Add custom item" as last resort |

###### Time Handling / Back-dating

Because most logging happens *after* eating, time resolution is first-class.

- **Explicit relative time:** "2 hours ago", "30 min back" → `now − offset`.
- **Explicit clock time:** "at 1pm", "around 8:30" → today at that time (if the time is in the future relative to now, assume yesterday or ask).
- **Coarse time-of-day:** "this morning" → breakfast window midpoint; "afternoon" → lunch window; "tonight" → dinner window.
- **No time given:** default to **now**, but always offer one-tap correction.

**Time chips (always shown on the confirm card):**

`[ now ]  [ 1h ago ]  [ 2h ago ]  [ pick time ]`

- "pick time" opens a time picker for precise back-dating.
- Back-dated entries are written at the corrected timestamp so the Daily Nutrition Tracker (Section E) and Dashboard (H) place them in the right meal slot and time-series.

**Meal-type inference (from time, editable)**

| Time window (user-adjustable in profile) | Inferred meal type  |
| ---------------------------------------- | ------------------- |
| 04:00–10:30                             | Breakfast           |
| 10:30–12:00                             | Mid-morning snack   |
| 12:00–15:30                             | Lunch               |
| 15:30–18:30                             | Evening snack / tea |
| 18:30–23:00                             | Dinner              |
| 23:00–04:00                             | Late-night snack    |

Inferred meal type appears as an editable chip on the confirm card (`Lunch ▾`). User overrides stick and feed habit-learning.

###### How-Much (Portion) Questions

After items are identified, ask the **minimum** portion question needed, reusing the scanner's portion logic and units.

- **Portion chips by item type:** `katori` (curries/dal/sabzi), `plate` / `half plate` (rice/biryani/pulao), `pieces` (roti/idli/dosa/samosa), `cup` / `glass` (chai/coffee/lassi/juice), `tbsp/tsp` (ghee/butter/pickle), `bowl` (salad/cereal).
- **Remembered usual portion pre-selected:** if the user normally has 2 rotis and 1 katori dal, those are the default-selected chips — often the user just confirms.
- **Skip when stated:** if quantity was already in the utterance ("a katori of paneer butter masala"), don't ask again.
- **Visual portion aid (optional):** small reference images for katori/plate sizes (reused from scanner) behind a "?" to reduce over/under-estimation.

###### Vague / Uncertain Input

Forgiving handling for non-specific utterances so the user is never blocked.

| User says             | AI response                                                                                                                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "I had a heavy lunch" | 1–2 clarifying chips: "Roughly what —*thali / biryani / rice+curry / just rolls*?" then best-estimate; or "Log as **~700 kcal heavy lunch**?" with a **low-confidence flag** |
| "Some snacks"         | Chips: "*chips / biscuits / namkeen / fruit / sweets*?" + portion; if skipped, log a **best-estimate snack (~150 kcal, low-confidence)**                                             |
| "Lunch" (no items)    | "What did you have for lunch?" (free-text/voice)**or** offer the user's **usual lunch** as a one-tap chip (habit-learning)                                                       |
| "Normal dinner"       | Pre-fill the user's typical dinner from history for one-tap confirm/edit                                                                                                                     |

**Best-estimate behavior.** When the user opts for an estimate, log it with a **low-confidence flag** (visible tag on the entry in Section E), a calorie figure shown with `≈`, and a quick "Refine" affordance so the user (or the AI on next open) can sharpen it later. This keeps friction near zero while preserving data-quality signals for the tracker, dashboard, and coaching.

##### Meal-Completion & Companion-Dish Prompting

**Why this is the keystone feature.** In Indian (and most global) eating, naming a single dish almost never describes the whole plate. "Paneer butter masala" without roti/naan/rice is incomplete and under-counts calories by 200–600+ kcal — a curry alone is ~200 kcal, the same curry with 2 rotis + rice is ~3×. A logging assistant that records only the named dish is silently wrong every single meal. This module therefore treats every logged "main/gravy/snack" as a *seed* and proactively asks **"What did you have it with?"** — surfacing the most likely companion dishes as one-tap, multi-select chips, learning the user's personal pairings over time, and recomputing the day's **Total Consumed Calories** (Section E) live as items are added. It reuses the AI Food Scanner's confidence/portion-clarification logic (Section C) and feeds HealthCoins (Section M) for completed, confirmed meals.

###### Companion / Pairing Knowledge Base

A curated, India-first pairing graph maps each logged "seed" item to its most probable companions. The AI surfaces the **top 3–4** as quick-add chips (ranked by base probability, then re-ranked by the user's learned habits, time-of-day, and active Diet Plan from Section D). Each chip carries a default portion so a single tap adds a fully-costed item. Companion prompting fires **only when companions are not already stated** in the utterance — if the user said "2 rotis and paneer butter masala," the bread prompt is skipped.

| Logged (seed) item                    | Likely companions (shown as quick-add chips)                                               | Default portion on chip         |
| ------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------- |
| Paneer butter masala / any rich curry | Roti/chapati, Butter naan, Jeera rice, Plain rice, Green salad, Papad, Gulab jamun (sweet) | 2 roti / 1 naan / 1 katori rice |
| Chicken curry                         | Roti, Steamed rice, Jeera rice, Onion-lemon salad, Papad                                   | 2 roti / 1 katori rice          |
| Dal makhani                           | Butter naan, Roti, Jeera rice, Salad, Papad                                                | 2 roti / 1 katori rice          |
| Dal (tadka/fry)                       | Steamed rice, Roti, Ghee (tsp), Salad, Pickle                                              | 1 katori rice / 2 roti          |
| Rajma                                 | Steamed rice (rajma-chawal), Roti, Onion salad, Curd                                       | 1.5 katori rice                 |
| Chole                                 | Bhature, Rice, Kulcha, Onion-lemon, Pickle                                                 | 2 bhature                       |
| Sabzi (dry, e.g. aloo-gobi/bhindi)    | Roti/chapati, Phulka, Dal, Rice, Curd                                                      | 3 roti                          |
| Dosa (plain/masala)                   | Sambar, Coconut chutney, Tomato chutney, Podi (gunpowder) + ghee                           | 1 bowl sambar + chutney         |
| Idli                                  | Sambar, Coconut chutney, Podi + ghee, Vada (add-on)                                        | 2–3 idli + sambar              |
| Vada / Medu vada                      | Sambar, Coconut chutney                                                                    | 2 vada                          |
| Biryani (veg/chicken/mutton)          | Raita, Mirchi ka salan, Boiled egg, Shorba, Salad                                          | 1 bowl raita                    |
| Khichdi                               | Curd, Papad, Ghee, Pickle, Kadhi                                                           | 1 katori curd                   |
| Chai / Tea                            | Biscuits (Parle-G/Marie), Rusk, Khari, Namkeen, Toast                                      | 2 biscuits                      |
| Coffee (filter/instant)               | Biscuits, Cookie, Toast                                                                    | 2 biscuits                      |
| Poha                                  | Chai, Sev (topping), Lemon, Jalebi (combo)                                                 | 1 cup chai                      |
| Upma                                  | Chai, Coconut chutney, Sev                                                                 | 1 cup chai                      |
| Paratha (aloo/gobi/paneer)            | Curd, Butter (dollop), Pickle, Chai                                                        | 1 katori curd + 1 tsp butter    |
| Roti / chapati (logged alone)         | Dal, Sabzi, Curd, Pickle, Ghee                                                             | prompt for the gravy/sabzi      |
| Pav bhaji                             | Extra pav, Butter, Onion-lemon                                                             | 2 pav                           |
| Samosa                                | Chutney (mint/tamarind), Chai                                                              | tamarind + mint chutney         |
| Maggi / instant noodles               | Egg (add-on), Bread, Chai                                                                  | —                              |
| Curd rice                             | Pickle, Papad, Podi                                                                        | —                              |
| Pizza                                 | Coke/soft drink, Garlic bread, Dip                                                         | 1 glass cola                    |
| Burger                                | French fries, Coke/soft drink                                                              | 1 medium fries + 1 cola         |
| Sandwich                              | Chips, Ketchup, Coffee/tea                                                                 | —                              |
| Pasta                                 | Garlic bread, Soft drink, Salad                                                            | —                              |

**Notes on the graph:** companions are typed (carb-base, gravy, side, beverage, sweet) so the AI never suggests two carb-bases at once unless habitual; region tags (North/South/West/East) and veg/non-veg flags re-rank suggestions; the graph is server-driven and versioned, extensible without app releases (feeds Section C).

###### The Companion-Prompt UX

**Trigger and flow.** Immediately after the seed item is confirmed (food identified + portion set), the assistant asks a single, scannable follow-up:

- **Prompt copy:** "Got it — paneer butter masala. **What did you have it with?**"
- **Layout:** a horizontal row of **multi-select companion chips** (top 3–4 from the knowledge base, re-ranked by learned habits), so the user can tap **roti** AND **salad** AND **papad** in one screen without separate questions.
- **Always-present escape chips:**
  - **"Just this / Nothing else"** — closes the prompt instantly, logs only the seed (forgiving, anti-friction).
  - **"Add more →"** — opens search / voice / barcode (reuses scanner Section C) for companions not shown.
- **One-tap confirm:** a sticky **"Confirm meal"** button finalizes; nothing is silently added without it.

**Quantity for each selected companion.** When a companion chip is tapped, it expands inline (or queues a compact follow-up) using the **same portion chips as the scanner**:

- Discrete items: "How many rotis? **1 · 2 · 3 · 4 · +**"
- Volume/bowl items: "Rice — **½ · 1 · 1.5 · 2 katori**"; "Sambar — **small · medium · large bowl**"
- Each portion tap immediately attaches a calorie value (calorie calculator) to that line item.

**Learned personal pairings.** The system records confirmed (seed → companions + portions) tuples per user, time-of-day, and meal slot, then pre-fills future prompts:

- **Pre-selection:** chips the user "always" pairs are shown pre-checked with their usual quantity (e.g., roti chip already shows "×3").
- **Usual shortcut:** a single top chip — **"Add your usual: 3 roti + green salad?"** — that completes the whole companion step in one tap.
- **Confidence threshold:** a pairing is auto-pre-selected only after it recurs N times (default ≥3) at that meal slot; below that it is merely ranked higher, not pre-checked.
- Pre-fills are always editable/removable — learning never forces an entry.

**Meal-template shortcuts** (surface above the chip row when applicable):

| Shortcut                          | Behaviour                                                                                             |
| --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **"Repeat my usual lunch"** | Loads the user's most frequent lunch template (all items + portions); user confirms or edits.         |
| **"Same as yesterday"**     | Clones yesterday's same-slot meal in one tap.                                                         |
| **"Save as my usual"**      | After confirming, lets the user pin the current combo as a named template for future one-tap logging. |

**Anti-over-asking guardrails** (so the feature is never annoying):

- **Suggest few:** never show more than 4 companion chips at once; only the highest-probability companions for that seed.
- **Skip when already complete:** if the user's original utterance already named a carb-base + gravy (e.g., "dal chawal", "chole bhature", "roti sabzi"), skip the companion prompt or narrow it to a single missing axis (e.g., only ask about a beverage/side).
- **Cap per meal:** at most **one** companion-prompt round per logged meal; "Add more →" handles edge cases without re-prompting.
- **Easy dismiss:** the prompt is dismissible (swipe/"Just this"), and repeated dismissals for a given seed reduce future prompting for it (the AI learns "this user logs PBM solo").
- **Quiet for snacks/beverages:** trivial items (water, a single fruit, black coffee) skip companion prompting entirely unless a strong habit exists.
- **Respect notification settings:** companion prompts appear only in-session, never as separate push notifications (Section K).

**Live total recomputation.** As each companion and its portion are added, the running figures update in real time and stay in sync with the Daily Nutrition Tracker (Section E) and Dashboard (Section H):

- A persistent meal-card footer shows **"Meal total: 640 kcal"** updating with every chip/portion tap.
- On **Confirm meal**, the full set (seed + companions) is committed to **Total Consumed Calories** at the meal's timestamp (back-dateable per the time-adjustment rules), macros roll up to Section E, and a completed-meal log triggers HealthCoins (Section M).
- Removing a chip before confirm instantly subtracts its calories; nothing is persisted until confirm, so editing is free and consequence-light.

##### Additional Points, Integrations, Edge Cases & Settings

The conversational and proactive flows above cover the "happy path" (open app → AI asks → user replies in natural language → portion + companion clarification → confirm). This section completes the design: the remaining intent types, the learning engine, accuracy/confidence behaviour, daily reconciliation, cross-section integrations, privacy/consent, and the full edge-case matrix. Everything here reuses the AI Food Scanner's confidence + portion-clarification logic (Section C) and the smart-notification governance rules (Section K).

###### Snacks, Beverages & Water Prompts

Snacks and liquids are the most under-logged categories, so the assistant treats them as first-class, proactively prompted items — not afterthoughts.

- **Between-meal snack check-in:** in the gaps between logged main meals (e.g., 11:00–12:00, 16:00–18:00), the assistant proactively asks a single low-friction question: *"Had a snack or chai in between?"* — answerable in one tap.
- **Water tracking:** a lightweight, recurring water prompt (default every 2–3 hours during waking hours, user-configurable) — *"How many glasses of water since the last check-in?"* Water is logged as glasses/ml and feeds the Daily Nutrition Tracker (E) hydration metric; it never blocks meal logging.
- **Beverage calorie awareness:** beverages with meaningful calories (chai/coffee with sugar + milk, lassi, nimbu pani with sugar, soft drinks, fruit juice, buttermilk) are calorie-counted. The assistant asks the sugar/milk question once, then learns the default (e.g., "1 chai = 1 tsp sugar + toned milk").
- **Quick chips (snacks):** tap-first, no typing required.

| Category      | Example one-tap chips                                                             |
| ------------- | --------------------------------------------------------------------------------- |
| Indian snacks | Biscuits, Namkeen/Mixture, Samosa, Pakora, Dhokla, Murukku, Chivda, Roasted chana |
| Sweets        | Gulab jamun, Laddu, Barfi, Rasgulla, Halwa                                        |
| Fruit/healthy | Banana, Apple, Sprouts, Nuts/Dry fruits, Curd                                     |
| Beverages     | Chai, Coffee, Lassi, Buttermilk (chaas), Nimbu pani, Green tea, Soft drink, Juice |
| Water         | +1 glass, +2 glasses, +1 bottle (500ml), Custom ml                                |

- **"Nothing in between" chip:** always offered so the user can dismiss the prompt honestly in one tap, which also trains the learning engine (this user rarely snacks at 16:00).

###### Shortcuts & Quick Intents

Shortcuts collapse common situations into a single tap so the user almost never types.

| Shortcut                           | What it does                                                                                             | Companion / follow-up behaviour                                          |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Skipped this meal**        | Marks the meal window as intentionally skipped; logs 0 kcal; stops further prompts for that window today | No follow-up; optionally asks "skip this regularly?" to learn            |
| **Ate outside / Restaurant** | Flags entry as restaurant/estimated; widens calorie range + lowers confidence (oil/ghee/portion unknown) | Asks cuisine + rough portion; offers "add a photo for a better estimate" |
| **Repeat yesterday**         | Clones yesterday's same-slot meal (items + portions + companions) into today                             | One-tap confirm; user can edit any item before saving                    |
| **Same as usual**            | Pulls the learned default for this meal slot (most frequent items + portions + pairings)                 | Shows the learned combo as pre-checked chips; one-tap confirm            |
| **I'm fasting today**        | Sets a fasting state for the day (or selected window); suppresses meal nags, keeps water prompts         | Aligns with active fasting Diet Plan (D); see fasting handling below     |
| **Home-cooked (less oil)**   | Applies a "home/light" cooking modifier that lowers the oil/ghee assumption vs. restaurant default       | Adjusts calorie estimate downward; learns as preference                  |

- **Composability:** shortcuts combine with companion logic — e.g., "Same as usual" for lunch may pre-fill *dal + rice + 2 roti + salad* because that is the learned pairing.

###### "Didn't Eat / Not Hungry / Intermittent Fasting" Handling

The assistant is forgiving and never guilt-trips. Missing a meal is a valid, fully-supported answer.

- **Valid negative responses** (all one-tap or natural language): "Not hungry", "Skipped", "Didn't eat yet", "Still fasting", "I'll eat later".
- **Tone:** neutral and supportive — e.g., *"Got it, logged as skipped. I'll check in at dinner."* Never *"You missed a meal!"* or any loss-framed nag.
- **"I'll eat later" (snooze):** re-asks once after a user-set delay (default 45 min), then stops for that window. Respects notification caps in Section K.
- **Intermittent fasting alignment:** if the active Diet Plan (D) is a fasting protocol (e.g., 16:8, OMAD), the assistant:
  - Knows the eating window and only prompts inside it.
  - Treats the fasting window as expected zero-intake — no prompts, no "missed meal" flags.
  - Offers a fasting-aware water/electrolyte prompt instead of a food prompt during the fast.
  - Optionally logs fasting duration as a positive streak metric (feeds HealthCoins, Section M).
- **Anti-guilt rule (hard constraint):** no prompt, summary, or notification may use shaming, urgency, or scarcity language about missed/skipped meals.

###### Learning Engine

The learning engine makes future logging progressively 1-tap and sharpens proactive prompts. It is the core of the anti-friction philosophy.

**What it learns (per user):**

| Signal                    | Learned default                          | Used for                                        |
| ------------------------- | ---------------------------------------- | ----------------------------------------------- |
| Usual items per meal slot | "Breakfast = poha + chai"                | "Same as usual" chip, pre-checked defaults      |
| Usual portions            | "Rice = 1.5 katori", "Roti = 2"          | Skips/auto-answers the portion question         |
| Companion pairings        | "Paneer butter masala → 2 naan + salad" | Pre-selects companion chips                     |
| Meal times                | "Lunch ~13:30", "Dinner ~21:00"          | Times proactive prompts; sets default timestamp |
| Beverage prefs            | "Chai = 1 tsp sugar, toned milk"         | Auto-calculates beverage calories               |
| Snack patterns            | "Rarely snacks at 16:00"                 | Suppresses low-value prompts                    |
| Cooking style             | "Home-cooked, less oil"                  | Calorie estimate modifier                       |

- **Confidence-gated automation:** a default is only auto-applied (no question asked) once it crosses a learned-confidence threshold (e.g., same choice ≥ N times). Below threshold, it is shown pre-selected but still confirmable.
- **Decay & adaptation:** recent behaviour is weighted higher; defaults adapt when habits change (new job, diet plan switch, travel). Stale patterns decay.
- **Always overridable:** every learned default is a starting point, never a lock-in. One tap changes it, and the correction is itself a learning signal.
- **Cold start:** before enough data exists, the assistant leans on cuisine-/region-aware priors (e.g., North vs. South Indian defaults) and the scanner's food database, then personalizes.

###### Accuracy & Confidence

Reuses the AI Food Scanner's confidence model so the user always knows how trustworthy an estimate is and can refine it.

- **Ranges, not false precision:** calories shown as a range with a point estimate — e.g., *"Paneer butter masala (1 katori) ≈ 320 kcal (280–380)"*.
- **Confidence badge:** each entry carries a badge — **High** (known dish + known portion + learned habit), **Medium** (known dish, estimated portion), **Low** (restaurant/unknown recipe/vague portion).
- **Low-confidence flagging:** low-confidence entries are visibly tagged and collected in a "Refine later" list the user can revisit (e.g., at the daily summary) without interrupting the meal moment.
- **Photo nudge (links to Scanner, Section C):** when a text/voice entry is low-confidence and a photo would materially help, the assistant offers *"Want a sharper estimate? Snap a photo."* — optional, never required, one tap to open the scanner.
- **Portion clarification reuse:** the same portion units and clarification chips as the scanner (katori, roti count, spoons/tsp ghee, glass, plate, piece) keep estimates consistent across text, voice, and photo logging.
- **Transparency on assumptions:** a tappable "How was this calculated?" reveals assumed oil/ghee, portion, and cooking style, each editable — which also feeds the learning engine.

###### Daily Auto-Summary & Reconciliation

At a user-set time (default ~21:30, or end of eating window), the assistant delivers a non-intrusive recap and a last chance to fix gaps.

- **Recap contents:**
  - Total consumed vs. goal (kcal) with remaining/over amount.
  - Macro breakdown (protein / carbs / fat) vs. Diet Plan (D) targets, with remaining macros.
  - Water total vs. target.
  - Any **Low-confidence** entries flagged for optional refinement.
  - Any **un-logged meal windows** ("No dinner logged — add it or mark skipped?").
- **One-tap reconciliation:** "Mark remaining meals skipped", "Add missed dinner", "Looks good" — all single taps.
- **Forgiving framing:** celebrates consistency (logging streak) rather than penalizing over/under-eating; surfaces gentle, actionable insight (e.g., "Protein a little low today — paneer or dal at dinner helps").
- **Feeds Dashboard (H):** the reconciled daily total is the authoritative number written to the Dashboard and trends.

###### HealthCoins Integration (Section M)

Rewards reinforce the logging habit while respecting existing economy rules.

| Action                                      | Reward (illustrative, governed by Section M caps)   |
| ------------------------------------------- | --------------------------------------------------- |
| Log a meal via the assistant                | Coins per logged meal, up to the daily meal-log cap |
| Complete all meal slots for the day         | Daily completeness bonus                            |
| Maintain logging streak                     | Streak milestone bonuses (e.g., 7/30/100 days)      |
| Refine a low-confidence entry / add a photo | Small accuracy bonus                                |
| Hit water / hydration target                | Hydration bonus                                     |

- **Anti-abuse (reuse Section M rules):** daily earning caps enforced; duplicate/double-logged meals do not double-award; "skipped" and "fasting" still maintain the *engagement* streak (you stayed honest) without awarding food-log coins for empty entries.
- **No pay-to-log:** coins reward honest tracking, not inflated entries; deleting a fraudulent-looking pattern claws back unfairly earned coins per Section M policy.

###### Cross-Section Integrations

| Section                                    | Integration behaviour                                                                                                                                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **E — Daily Nutrition Tracker**     | Every confirmed entry (food, beverage, water) writes to the day's totals; the assistant is a primary input source feeding consumed calories and macros.                                                            |
| **D — Diet Plans**                  | Each entry is checked against the active plan; the assistant warns when over/under target or off-plan (e.g., "This is fried — plan suggests grilled"), and respects fasting windows. Non-blocking, advisory only. |
| **H — Dashboard**                   | Reconciled daily totals, streaks, and trends surface on the Dashboard; logging-source breakdown (assistant vs. scanner vs. manual) available.                                                                      |
| **K — Smart Tools / Notifications** | All proactive prompts route through notification governance: frequency caps, quiet hours, do-not-disturb, batching, and per-type opt-out are honoured. The assistant never exceeds the global notification budget. |
| **C — AI Food Scanner**             | Shares the food database, calorie calculator, portion units, and confidence model; the photo nudge hands off to the scanner and back.                                                                              |

###### Privacy & Consent

- **Notification permission:** proactive prompts require OS notification permission; if denied, the assistant degrades gracefully to in-app check-ins only (asks on open).
- **Opt-in for proactive prompts:** proactive asking and "no-open" reminders are explicitly opt-in during onboarding, separately toggleable from reminders vs. in-app check-ins.
- **Habit-learning consent:** the user is told that meal/portion/time data is used to personalize defaults; learning can be paused or reset without losing logged history.
- **Full off-switch:** the user can disable proactive logging entirely and use the assistant only on demand (manual logging still works). No feature is gated behind keeping prompts on.
- **Data handling:** voice inputs are transcribed for logging; the user controls whether raw audio is retained. All nutrition data follows the app's global privacy policy (with India data-handling considerations).

###### Edge Cases

| Edge case                              | Handling                                                                                                                                                                                                                                            |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Multiple meals at once**       | "I had breakfast and lunch" → assistant splits into two entries, asks/auto-assigns correct slots & times, confirms each.                                                                                                                           |
| **Duplicate detection**          | If a meal was logged from a notification and the user re-logs manually (or vice versa) within a short window, the assistant detects the overlap and asks "Same meal or another one?" — never silently double-logs (and never double-awards coins). |
| **Back-dating / time change**    | "I ate this 2 hours ago" → entry timestamp shifted; if it lands in a prior meal window or prior day, it is assigned there and totals recompute.                                                                                                    |
| **Correct / delete an entry**    | Natural language ("remove the samosa", "that was 2 rotis not 4") or tap-to-edit; totals, macros, and any awarded coins recompute immediately.                                                                                                       |
| **Offline capture**              | Entry is captured locally (text/voice/chips) and queued; calorie calc + sync complete when back online; user sees a "pending sync" state, never a blocked flow.                                                                                     |
| **Time zones / travel**          | Entries timestamp in the device's current local time; meal windows and prompt timing follow the current zone; daily boundaries recompute on zone change.                                                                                            |
| **Late-night crossing midnight** | A meal eaten at 00:30 can be assigned to the*previous* day if within that day's eating window (user-set "day ends at" boundary, default ~04:00) so a late dinner counts on the right day.                                                         |
| **Vague input**                  | "I had something light" → assistant asks one clarifying question with chips rather than guessing wildly; falls back to a low-confidence estimate if user can't specify.                                                                            |
| **Mixed/thali plates**           | "I had a thali" → expands into typical components (roti, rice, dal, sabzi, curd, sweet) as editable pre-checked chips, since a thali is inherently multi-item.                                                                                     |
| **Shared/family servings**       | "We ordered 2 plates for 3 people" → asks the user's share (portion fraction) so calories reflect what*they* ate.                                                                                                                                |
| **Wrong food identified**        | One-tap "Not that — did you mean…?" with alternatives from the food DB; correction feeds the learning engine.                                                                                                                                     |

###### Anti-Friction Principles (Recap)

- **One-tap confirm:** the default action is always a single tap; typing is optional, never required.
- **Chips over typing:** every question offers tap-chips (portions, companions, snacks, water, yes/no/skip).
- **Learn-and-default:** the system remembers and pre-fills; repeated logging trends toward zero questions.
- **Never block:** no prompt is mandatory; offline, low-confidence, or skipped states all proceed without stopping the user.
- **Forgiving & non-judgmental:** missed, late, vague, or "fasting" answers are all first-class and never shamed.
- **Respect attention:** proactive prompts are capped, batched, quiet-hours-aware, and fully opt-out per Section K.

##### Example Conversation (End-to-End)

A realistic dialogue using the product owner's exact scenario. It is now 4:15 PM; the user opens the app after a late lunch.

**AI (app-open check-in card):** "Lunch time was a while ago — what did you have? 🍽️"
`[ Log lunch ]  [ Same as usual ]  [ Skipped ]  [ Something else ]`

**User (taps "Something else", types or speaks):** "I ate paneer butter masala"

**AI (item identified, High confidence):** "Got it — **Paneer Butter Masala**. **How much did you have?**"
`[ ½ katori ]  [ 1 katori ]  [ 1.5 katori ]  [ 2 katori ]  [ ? portion sizes ]`

**User (taps "1 katori"):** *1 katori*

**AI (companion prompt — the crucial step):** "Paneer butter masala usually comes with something. **What did you have it with?** (tap all that apply)"
`[ Roti ]  [ Butter naan ]  [ Jeera rice ]  [ Plain rice ]  [ Green salad ]  [ Papad ]  [ Just this / Nothing else ]  [ Add more → ]`

**User (taps "Roti"):** *Roti chip expands inline*

**AI:** "How many rotis?"
`[ 1 ]  [ 2 ]  [ 3 ]  [ 4 ]  [ + ]`

**User (taps "3"):** *3 roti*

**AI (live meal card, footer updating in real time):**

> **Lunch · 1:00 pm ▾**
> • 1 katori Paneer Butter Masala — ≈ 320 kcal  `[edit] [✕]`
> • 3 × Roti — 360 kcal  `[edit] [✕]`
> **Meal total: ≈ 680 kcal** (P 24g · C 78g · F 32g)
> `[ + Add item ]`  Time: `[ now ] [ 1h ago ] [ 2h ago ] [ pick time ]`
> **[ ✓ Confirm & Log ]**

**User:** "Actually I ate this 2 hours ago"

**AI (taps register as "2h ago"; back-dates the entry):** "No problem — logging it for **~2:15 PM**, within your lunch window. 👍"

**User (taps "✓ Confirm & Log"):**

**AI (commits to the day's Total Consumed Calories; shows remaining):** "Logged lunch — **680 kcal** added. You're at **1,120 / 2,000 kcal** today, so **880 kcal left**. 🎯 Nice — that's a 6-day logging streak (+5 HealthCoins). Want me to check in at your evening chai?"
`[ Yes ]  [ Not today ]`

#### Integration with Other Features

**Daily Nutrition Tracker:**

- Scanned foods automatically added to daily log
- Real-time update of daily calorie and macro totals
- Progress indicators update immediately

**Diet Plans:**

- Scanned foods checked against current diet plan
- Alerts if food doesn't fit plan
- Suggests plan-compliant alternatives

**Health Reports:**

- Tracks food intake patterns
- Correlates nutrition with health metrics
- Identifies dietary patterns affecting health

**Product Recommendations:**

- If deficiency detected, suggests relevant products
- Recommends supplements based on scanned food patterns
- Shows how products complement diet

#### Success Metrics for Photo Scanning Feature

- **Adoption Rate**: % of users who use photo scanning vs. manual entry
- **Accuracy Rate**: % of correctly identified foods
- **User Satisfaction**: Rating for photo scanning feature
- **Scan Frequency**: Average scans per user per week
- **Processing Speed**: Average time from photo to results
- **Error Rate**: % of unrecognized or incorrect identifications

---

### D. Personalized Diet Plans

#### Feature Description

AI-generated personalized meal plans tailored to individual user profiles, goals, and preferences.

#### Plan Types

##### 1. Weight Loss Plans

- **Balanced Low-Calorie Plan**

  - Moderate calorie deficit (500-750 kcal/day)
  - Balanced macros (30% protein, 40% carbs, 30% fats)
  - High-fiber foods for satiety
  - Regular meal timing
- **High-Protein Weight Loss**

  - Protein: 30-35% of calories
  - Enhanced satiety
  - Muscle preservation
  - Metabolism support
- **Intermittent Fasting Plan**

  - 16:8 or 14:10 protocols
  - Meal timing optimization
  - Calorie distribution guidance

##### 2. Weight Gain Plans

- **Healthy Weight Gain**
  - Calorie surplus: +300-500 kcal/day
  - Nutrient-dense foods
  - Healthy fats emphasis
  - Muscle-building focus

##### 3. Medical-Specific Diets

**Diabetic-Friendly Plan**

- Low glycemic index foods
- Controlled carbohydrate distribution
- Sugar management
- Meal timing for insulin management
- Fiber-rich foods

**Thyroid Support Plan**

- Iodine-rich foods
- Selenium sources
- Anti-inflammatory foods
- Goitrogen management (if hypothyroid)
- Metabolism-supporting nutrients

**PCOS Management Plan**

- Low-glycemic index focus
- Anti-inflammatory diet
- Insulin sensitivity improvement
- Healthy fats emphasis
- Fiber-rich foods

**Heart-Healthy Plan**

- Low saturated fat
- Omega-3 rich foods
- Sodium control
- Fiber for cholesterol management
- Plant-based emphasis

**Cholesterol-Lowering Plan**

- Soluble fiber focus
- Plant sterols
- Omega-3 fatty acids
- Minimal saturated/trans fats

**Blood Pressure Control (DASH Diet)**

- Low sodium
- Potassium-rich foods
- Magnesium sources
- Whole grains
- Fruits and vegetables emphasis

**Liver Health Support**

- Antioxidant-rich foods
- Low processed foods
- Healthy fats
- Limited alcohol guidance
- Detox-supporting nutrients

**Kidney Disease Support**

- Protein moderation (if needed)
- Sodium control
- Potassium management (if needed)
- Phosphorus control (if needed)
- Fluid management

##### 4. Lifestyle Diets

- Vegetarian (lacto-ovo)
- Vegan (plant-based)
- Keto (low-carb, high-fat)
- High-Protein
- Low-Carb
- Mediterranean
- Paleo

#### Plan Components

1. **Daily Meal Structure**

   - Breakfast (20-25% of daily calories)
   - Mid-morning snack (5-10%)
   - Lunch (30-35%)
   - Evening snack (5-10%)
   - Dinner (25-30%)
2. **Meal Details**

   - Food items with quantities
   - Cooking methods
   - Recipe links
   - Preparation time
   - Nutritional breakdown per meal
3. **Weekly Meal Plan**

   - 7-day meal rotation
   - Variety to prevent boredom
   - Meal prep suggestions
   - Shopping list generation
4. **Hydration Plan**

   - Daily water intake goal
   - Timing recommendations
   - Herbal tea suggestions
   - Electrolyte balance (if needed)
5. **Supplement Recommendations** (if needed)

   - Based on deficiencies
   - Timing with meals
   - Dosage guidance

#### Personalization Factors

- Calorie requirements (BMR, TDEE)
- Macro targets
- Medical conditions
- Dietary restrictions
- Food preferences
- Cooking skill level
- Budget considerations
- Cultural preferences
- Meal timing preferences
- Activity level

#### Plan Generation Algorithm

1. Calculate calorie and macro targets
2. Filter foods based on restrictions
3. Generate meal combinations
4. Ensure nutritional completeness
5. Optimize for variety
6. Check alignment with goals
7. Generate shopping list
8. Provide preparation instructions

#### Plan Updates

- Weekly plan regeneration
- Progress-based adjustments
- Seasonal food availability
- User feedback incorporation
- Medical condition changes

---

#### AI Diet Plan Generator (Response-Driven, Timed, Kit-Aware)

##### Response-Driven Generation

The AI Diet Plan Generator builds every plan from the user's own **responses** rather than from static templates. It fuses an explicit intake questionnaire with implicit signals already captured elsewhere in the product, so the plan reflects both what the user *says* and what they actually *do*.

**Primary input — Intake Questionnaire (explicit):**

| Field group | Captured values | Used for |
|---|---|---|
| **Goals** | Weight loss / gain / maintenance, muscle gain, deficiency correction, condition management (e.g., diabetes, PCOS, hypertension), energy, gut health; target value + target date | Calorie/macro target direction; plan type selection (cross-ref Section D plan types) |
| **Dietary pattern** | Veg, Non-veg, Eggetarian, Vegan, Jain (no root veg), Halal, Sattvic | Hard filter on food pool; India-aware defaults |
| **Cuisine & region** | North/South/East/West Indian, regional sub-cuisines (e.g., Bengali, Punjabi, Tamil), plus global cuisines | Recipe/food selection; familiarity & adherence |
| **Likes / dislikes** | Preferred foods; disliked foods/textures | Boost / suppress items in selection ranking |
| **Allergies & intolerances** | Allergens (peanut, dairy, gluten, shellfish, soy, etc.), lactose/gluten intolerance | **Hard exclusion constraint** (see Section 26) |
| **Budget** | Monthly/weekly food budget band (INR), ingredient cost tier | Caps ingredient cost; favors affordable swaps |
| **Cooking skill & time** | Beginner/intermediate/advanced; minutes available per meal; access to kitchen/appliances | Recipe complexity & prep-time ceiling |
| **Schedule** | Wake/sleep time, work shift (day/night/rotational), commute | Meal-time bracketing; fasting feasibility |
| **Meal frequency** | Meals + snacks per day (e.g., 3+2); preferred largest meal | Number and size of plan slots |
| **Fasting** | None / 16:8 / 14:10 / OMAD / religious fasting (e.g., Ekadashi, Navratri, Ramadan) | Eating-window definition; meal scheduling |
| **Kit status** | Owns Custom Nutrition Kit (Section O): yes/no | Kit scheduling vs. food-first (see Custom-Kit Integration) |

**Secondary inputs — Profile & system signals (implicit / pre-computed):**

- **Profile & budget (Section B):** age, sex, height, weight, BMR/TDEE, calorie & macro budget — anchors the daily energy and macro targets.
- **Health reports & medical analysis (Sections F/G):** OCR'd lab values, detected deficiencies, risk flags, condition priorities, and supplement recommendations — drives **therapeutic food selection** (e.g., iron-rich foods for low ferritin) and **hard medical constraints** (e.g., low-sodium for hypertension, controlled-GI for high HbA1c).
- **Logging history (Section E):** consumed/net calories, macro/micro adherence, and **learned meal windows** (from Section C) — calibrates realistic portion sizes, identifies habitual eating times, and flags chronic gaps.
- **Wearable activity & real-TDEE (Section N):** all-day calories burned, workout type/timing, and the activity-adjusted **real-TDEE** — replaces estimated TDEE where available and positions pre/post-workout nutrition.

**Input precedence (when signals conflict):**

1. **Safety constraints** (allergies, medical conditions, interaction limits) — never overridden.
2. **Measured data** (reports F/G, real-TDEE from N, logged adherence E) — preferred over estimates.
3. **Stated preferences** (questionnaire likes/dislikes, cuisine, budget).
4. **Defaults** (India-aware, plan-type defaults from Section D).

**Honesty note:** where an input is estimated (e.g., TDEE without a wearable, portion sizes inferred from photos), the generator marks the corresponding target as an **estimate** and widens its tolerance band rather than presenting a false-precision number.

##### Generated Plan Report / Summary

On generation, the system produces a plain-language **Plan Report** that explains *what* the plan is and *why*, before listing any meals. It is the user-facing rationale layer over the algorithm in Section D.

**Plan Report contents:**

- **Your targets:** daily calories and macro split (protein / carbs / fat in g and %), key micros being targeted, and water target — each labelled *measured* or *estimated*.
- **Why these numbers:** brief derivation ("Your real-TDEE from your band is ~2,180 kcal/day; for ~0.5 kg/week loss we set a 400 kcal deficit → 1,780 kcal target").
- **Why these foods:** the logic linking food choices to goals, cuisine, and reports ("emphasis on rajma, palak, and dates to raise iron, since your last report flagged ferritin at 18 ng/mL").
- **What we're correcting:** deficiencies / risk flags being addressed (from G), each with the foods (and, if owned, the scheduled kit items from Section O) assigned to it.
- **What to expect & timeline:** realistic trajectory and milestones ("expect 1.5–2 kg over 4 weeks; energy improvements in ~2 weeks; re-test ferritin in ~8–12 weeks").
- **Trade-offs & assumptions:** explicit notes ("estimated TDEE — will tighten after 7 days of wearable data"; "budget tier kept ingredient cost under ₹X/day").
- **Safety & disclaimers:** allergens excluded, conditions respected, and the Section 18 medical disclaimer. Any product mention is **clearly marked as commercial** and decoupled from the medical rationale (Section 26).

**Format:** delivered as a scrollable in-app card stack (one card per section above) and exportable to PDF for sharing with a nutritionist (cross-ref Section I).

##### Daily Schedule with Meal Timing & Water Timing

The generator outputs a concrete, **time-bracketed day plan** — not just *what* to eat but *when* to eat it and *when* to drink water. Timings are anchored to:

- **Learned meal windows** (Section C) and the user's wake/sleep/shift schedule, so meals land when the user actually eats.
- **Workout times** (Section N) — meals positioned for pre-workout fuel and post-workout recovery.
- **Fasting window** (questionnaire) — all meals fit inside the eating window; water/zero-cal beverages allowed during fast.
- **Hydration schedule** — water spread across the day, with **pre-meal** (~30 min before) and **post-workout** boosts; **heat-aware**: on high-temperature/high-humidity days (or high sweat-loss workouts from N), the daily water target and per-slot amounts are increased and an electrolyte note is added.

**Example one-day timed schedule** (1,780 kcal target, 16:8 fast 12:00–20:00, evening workout, owns Custom Nutrition Kit, North-Indian veg, hot-weather day):

| Time | Item | Notes |
|---|---|---|
| 06:30 | 300 ml warm water | Wake-up hydration; start of day |
| 07:00 | Kit: Multivitamin + Vitamin D | From your Custom Nutrition Kit — take with first water; full dose timing per kit label |
| 07:15 | Light walk / mobility | Optional; pre-work movement |
| 08:00–11:30 | Water: 600 ml (sip) | During fasting window — water, black coffee, or plain tea only |
| 11:30 | 250 ml water | Pre-meal hydration (~30 min before first meal) |
| 12:00 | **Meal 1 — Breakfast/Brunch** (~520 kcal): 2 besan chilla + paneer bhurji + curd | Opens 16:8 eating window; protein-forward to anchor satiety |
| 13:00 | 300 ml water | Mid-window hydration |
| 14:30 | Kit: Iron + Vitamin C | Away from curd/tea — taken with citrus for absorption (addresses low ferritin) |
| 15:00 | **Snack** (~180 kcal): handful of roasted chana + 4 dates | Iron + fiber; pre-workout light carb |
| 16:00 | 250 ml water | Mid-afternoon; heat-aware top-up |
| 17:30 | 300 ml water | Pre-workout hydration |
| 18:00 | **Workout** (evening, ~45 min) | From your band; resistance + light cardio |
| 18:50 | 400 ml water + electrolyte pinch | Post-workout rehydration — extra on hot/high-sweat day |
| 19:00 | Kit: Whey/Plant protein (1 scoop) | Post-workout protein from your kit — counted in macro budget |
| 19:30 | **Meal 2 — Dinner** (~720 kcal): rajma + 2 phulka + palak sabzi + salad | Iron-rich; closes most of remaining macro budget before 20:00 |
| 20:00 | 200 ml water | Eating window closes |
| 22:00 | Kit: Magnesium | Bedtime — supports sleep/recovery (per kit label) |
| 22:30 | Sleep | — |

**Daily water total in this example:** ~3.1 L (base ~2.6 L + ~0.5 L heat/workout adjustment). On-wrist hydration nudges (Section N) fire at the scheduled water slots.

##### Custom-Kit Integration

The generator coordinates food and the **Custom Nutrition Kit (Section O)** so the two together hit targets without double-counting or gaps. The kit's *composition and dosing* are owned by Section O; here the generator only **schedules** the already-approved items into the day and reconciles them with the food plan.

**If the user OWNS the kit:**

- **Scheduled into the day:** each approved kit item is placed at its optimal time and context — e.g., *multivitamin/Vitamin D with breakfast*, *iron + Vitamin C away from tea/curd/calcium*, *protein post-workout*, *magnesium at bedtime* (see schedule above). Placement respects the absorption/interaction rules carried over from Section G.
- **Macro reconciliation:** nutrients delivered by the kit (e.g., protein from a kit scoop) are **subtracted from the food macro budget** so food + kit sum to the target — preventing overshoot. Conversely, micros the kit covers (e.g., iron, D3) reduce the *therapeutic-food* burden, freeing food choices for taste/variety.
- **No double-dosing at the day level:** if a deficiency is being addressed by both kit and food, the generator caps total scheduled intake to the safe ceiling and notes it in the Plan Report. (The kit's own composition step in Section O independently guarantees the kit never exceeds the per-nutrient UL.)
- **Commercial marking:** kit rows in the schedule and report are clearly tagged as the user's purchased products; the medical rationale is stated independently (Section 26).

**If the user does NOT own the kit:**

- **Food-first:** the plan meets targets through food alone wherever nutritionally feasible, including therapeutic-food emphasis for flagged deficiencies.
- **Optional, decoupled suggestion:** where food alone is impractical (e.g., Vitamin D, B12 for vegans, large iron gaps), the report adds a clearly-marked, non-blocking note suggesting the relevant kit items or bundles (cross-ref Sections J/O) — presented after, and separately from, the food plan so advice stays decoupled from sales (Section 26).

##### Adaptation & Regeneration

The plan is a **living document** that regenerates on defined triggers while always honoring hard constraints.

**Regeneration triggers:**

| Trigger | Source | Response |
|---|---|---|
| **Goal change** | User edits goal/target/date (B, questionnaire) | Recompute targets and plan type; full regenerate |
| **New report uploaded** | Section F/G | Re-evaluate deficiencies/risks; adjust therapeutic foods, re-schedule kit items, and update constraints |
| **Adherence drift** | Section E logging shows sustained deviation (e.g., skipped meals, macro under/over by threshold over N days) | Adjust portions, timing, and food choices toward what the user actually eats; nudge or simplify |
| **Activity change** | Section N (real-TDEE shift, new workout pattern, sustained step change) | Re-scale calories/macros and reposition pre/post-workout nutrition & hydration |
| **Weekly refresh** | Scheduled | Rotate meals for variety, rebalance to the week's logged data, refresh water target for season/heat |
| **Constraint change** | New allergy/condition/medication | Immediate regenerate with updated **hard exclusions** |

**Hard constraints (never relaxed during any regeneration):**

- **Allergies & intolerances** — excluded items never reintroduced (Section 26).
- **Medical conditions & interaction limits** — condition-driven caps (sodium, GI, potassium, etc.) and supplement/medication interaction limits from Section G enforced.
- **Dietary pattern** — veg/Jain/halal/vegan boundaries never crossed.

**Behavior:**

- **Diff-based updates:** minor drift produces a *partial* update (swap items, shift timing) with a short "what changed and why" note, rather than a disruptive full rebuild.
- **User control:** regenerations are previewed; the user can accept, tweak, or revert. Locked favorites are preserved across refreshes.
- **Continuity with disclaimers:** every regeneration re-attaches the Section 18 disclaimer and re-marks any commercial content (Section 26).

##### Next-Day Adaptive Plan (Learns from Yesterday's Summary)

The Next-Day Adaptive Plan converts every day's outcome into the starting point for the next day's plan. Instead of regenerating a fresh plan each morning, the AI Diet Plan Generator reads the prior night's **Daily AI Summary (Section H)**, computes how closely the user followed the plan and how well their nutrition targets were met, and produces a self-correcting plan that nudges the user back toward their **Goal Planner (Section B)** targets without ever resetting their progress. This builds directly on the existing **Adaptation & Regeneration** note in this subsection.

###### The Closed Loop (Summary -> Adherence Readout -> Next-Day Plan)

The loop runs once per 24-hour cycle and is fully automatic:

- **Night (Section H trigger):** The End-of-Day Digest finalizes the day's record from the **Daily Nutrition Tracker (Section E)** — meals logged, net calories, macros/micros, water, **Custom Kit (Section O)** items taken — and from the **wearable (Section N)** — calories burned and vitals.
- **Readout generation:** Section H emits a structured **Adherence + Nutrition-Fulfillment readout** (see scoring below). This readout, plus the current goal state from Section B and any multi-day trend, becomes the sole input contract for the next plan.
- **Morning (Section D generation):** The next day's timed, Kit-aware plan is generated *from the readout*, not from scratch. The prior plan's structure, meal timings, and food rotation are retained; only the deltas implied by the readout are applied.
- **Continuity:** Because each plan inherits the prior plan plus corrections, the system self-corrects gradually and preserves variety, timing habits, and India-specific food choices rather than oscillating.

**Readout contract (fields passed from H to D):**

| Field | Source | Used for |
|---|---|---|
| Meals/items eaten vs planned (%) | E | Adherence tier |
| Net calorie variance vs target | E + N | Calorie carry-over |
| Macro fulfillment (protein, carbs, fat, fibre) | E | Macro boost/trim |
| Micro fulfillment (iron, Vit-D, B12, calcium, etc.) | E + O | Micro boost, Kit flag |
| Water goal (%) | E | Hydration scheduling |
| Kit items taken vs scheduled | O | Reschedule/reminder |
| On-time vs late meals | E | Timing realism |
| Burn vs expected | N | Net-calorie coordination |
| Multi-day trend flags | H (rolling) | Structural change |

###### Adherence Scoring — "Did the User Follow It Perfectly?"

Adherence is a **composite, supportive estimate** — never a grade or a judgment. It is computed from the readout fields and is always shown as an approximation (see Safety & Tone).

**Signals and weights (indicative):**

- **Meal/item completion (from E):** % of planned meals and items actually eaten.
- **Calorie variance (from E + N):** net calories vs the Section B target, expressed as a signed % band.
- **Macro fulfillment (from E):** protein / carbs / fat / fibre met vs planned, with protein and fibre weighted highest for Indian vegetarian/vegan profiles.
- **Micro fulfillment (from E + O):** key micros (iron, Vit-D, B12, calcium) met vs planned.
- **Water goal (from E):** % of the hydration target reached.
- **Custom Kit adherence (from O):** scheduled Kit items actually taken.
- **Timing (from E):** on-time vs late meals (informational; affects realism, not score penalties).

**Adherence-tier table:**

| Tier | Criteria | Next-day response |
|---|---|---|
| **T1 — Followed Perfectly & Fulfilled** | >= 90% meals eaten; net calories within +/- 5% of target; all macros met; key micros met; water >= 90%; all Kit items taken | Maintain + **progress** the plan toward the goal; add variety; small progression step; positive reinforcement + HealthCoins/streak (Section M) |
| **T2 — On Track (Minor Gaps)** | 75-89% meals eaten; calories within +/- 10%; most macros met; water >= 75%; most Kit items taken | Keep plan; apply light same-direction nudges (e.g., small protein or water bump); encouraging tone |
| **T3 — Partial** | 50-74% meals eaten; calories off by 10-20%; one or more macros/micros short; water < 75%; some Kit items missed | Apply bounded carry-over & compensation rules (below); gentle re-anchoring; no guilt framing |
| **T4 — Largely Missed** | < 50% meals eaten; calories off by > 20%; multiple targets short; most Kit items missed | Do not "make up" deficits aggressively; simplify tomorrow's plan, reduce friction, supportive check-in; if recurring, trigger structural change / dietitian suggestion (Section I) |
| **T5 — Off / No Data** | Little or no logging | Assume the day happened; do not punish; offer an easy restart plan; prompt gentle re-engagement |

###### "Followed Perfectly & Fulfilled" Path (Maintain & Progress)

When the user lands in **T1**, the goal is to reward consistency and advance progress without making the plan harder than the user can sustain:

- **Progress toward the goal:** Apply one **small** progression step consistent with Section B (e.g., a modest calorie adjustment toward the target trajectory, or a small protein/fibre target increase) — bounded and never below the safe floor.
- **Variety to prevent boredom:** Rotate in new compliant dishes from the user's preferences (Section A) — e.g., swap paneer bhurji for a rajma or moong-dal preparation, or rotate millets (bajra/ragi/jowar rotis) — keeping macros and timing equivalent.
- **Maintain what works:** Preserve meal timings, portion sizes, and Kit schedule that the user proved they can follow.
- **Positive reinforcement:** Award **HealthCoins** and advance the **streak (Section M)**; surface an encouraging, specific message ("Protein and hydration both on point yesterday — nice."). Never imply the next day must be "even harder" as a condition of success.

###### Partial / Missed Path — Carry-Over & Compensation Rules

These rules apply mainly to **T3/T4** (and light versions to T2). Compensation is always **bounded, gradual, and floor-respecting** — the system never crash-corrects and never moves net calories below the Section B safe floor.

| What happened yesterday | Next-day adjustment | Guardrail |
|---|---|---|
| **Over calories** (ate more than target) | Modestly trim today (e.g., a lighter dinner or smaller snack); coordinate with the wearable "burn extra" nudge (Section N) so correction is shared between intake and activity | Trim is **bounded** (small % of surplus, not the full surplus); **never** below the safe calorie floor (Section B); no skipped meals; no crash compensation (§26) |
| **Under calories / skipped meals** | Gently increase today (add a balanced snack or slightly larger portions); spread any shortfall across upcoming days | **Never** pile all missed calories onto one day; respect appetite; do not force-feed; framed as nourishment, not catch-up |
| **Missed protein** | Add protein-dense compliant foods today (dal, paneer/tofu, curd, soy, sprouts, egg if applicable) and/or shift protein earlier | Stay within calorie band; recurring shortfall (3+ days) -> reinforce structurally + flag for the Kit (Section O) |
| **Missed fibre** | Add whole grains, legumes, vegetables, fruit, salad today | Increase gradually to avoid GI discomfort |
| **Missed iron / Vit-D / B12 / calcium** | Boost via food first (e.g., iron: spinach + lemon/amla for absorption; calcium: curd/ragi; B12/Vit-D where dietary sources are limited) | **Recurring** deficiency -> flag for the Custom Kit (Section O) and surface dietitian suggestion (Section I); never present supplements as mandatory medical advice (§18) |
| **Didn't take Kit items** | Reschedule the missed item into today at an appropriate time + add a reminder | **Never** double-dose to "make up" a missed dose; if repeatedly skipped, revisit timing/format with the user |
| **Low water** | Emphasize today's hydration schedule; front-load reminders earlier in the day | Keep within sensible limits; account for climate/heat (India-aware) without over-prompting |

###### Trend-Aware Adaptation (Multi-Day, Not Knee-Jerk)

A single off-day must **not** reshape the plan. The system distinguishes one-off variance from a real pattern:

- **Single off-day (1 day):** Apply only a **light nudge** via the carry-over table above. Tone stays encouraging; plan structure is unchanged.
- **Emerging pattern (3+ days):** A recurring signal — e.g., **chronically low protein**, **repeatedly skipping breakfast**, persistently low water, or routinely late dinners — triggers a **structural plan change** rather than another daily nudge. Examples:
  - Repeated skipped breakfast -> shift toward a lighter/portable or later first meal the user will actually eat (e.g., overnight soaked poha/oats, fruit + nuts) and redistribute calories/protein across meals the user does eat.
  - Chronic low protein -> rebuild meals around higher-protein staples the user accepts, rather than repeatedly "boosting" a plan they don't follow.
- **Dietitian suggestion (Section I):** Persistent deficiencies, chronically low adherence, or any safety-relevant trend surface a gentle prompt to consult a dietitian/clinician (Section I), with the disclaimers in §18.
- **Weekly rebalancing:** Once per week, the plan reconciles cumulative variance (e.g., a week-long protein shortfall) and resets the baseline so small daily corrections don't compound into an unrealistic plan.

###### Safety & Tone (Critical)

These constraints **override** any optimization toward the goal:

- **Supportive, never punitive:** No guilt, shame, punishment, or failure framing for missed meals, overeating, or skipped Kit items (§26). Messaging is encouraging and forward-looking.
- **Respect floors:** Any downward correction is **bounded** and **never** takes net calories below the safe floor defined in **Section B**. No crash compensation, no "earn back" or fasting-as-punishment mechanics (§26).
- **ED-safety alignment:** Fully consistent with §18 and §26 — no compensation framing that could reinforce disordered patterns; no streak/HealthCoins mechanic is ever tied to under-eating.
- **Make it easier, not stricter, when adherence is chronically low:** If the user consistently can't follow the plan, the correct response is a **simpler, more realistic plan** (fewer items, easier prep, foods they actually eat), not a stricter one.
- **Clearly an estimate:** Adherence scores, calorie variance, and burn-based corrections are **approximations** derived from logged data and wearable signals, and are surfaced as such — never as precise clinical measurements (§18).

###### Worked Example

**Yesterday (from Section H readout):** User ate **Paneer Bhurji + 3 roti**, finished **~+300 kcal over** target, **protein target met**, **water low (~60%)**, and **skipped the Vit-D Kit item (Section O)**. Adherence lands in **T3 — Partial** (calories over, water short, one Kit item missed; macros otherwise fine).

**Today's generated plan:**

- **Calories:** Trim **~-200 kcal** (a bounded fraction of the surplus, **not** the full +300), delivered via a **lighter dinner** — still keeping net calories **above the Section B floor**; no meals skipped.
- **Protein:** **Maintained** (it was met yesterday — no over-correction).
- **Hydration:** **Front-loaded hydration schedule** with earlier reminders to recover the water gap (India-aware for heat).
- **Kit:** **Vit-D reminder re-added** at an appropriate time today — **not** doubled to make up yesterday's missed dose.
- **Activity (Section N):** Optional light "burn extra" nudge so the small correction is shared between intake and movement.
- **Tone:** Encouraging and specific — *"Protein was right on target yesterday. Let's keep that going, add a bit more water early today, and go a little lighter at dinner."* No guilt, framed as a gentle adjustment and clearly an estimate.

### E. Daily Nutrition Tracker

#### Feature Description

Comprehensive daily nutrition tracking dashboard that monitors all aspects of nutritional intake.

#### Tracking Elements

##### 1. Calories

- Daily calorie goal
- Calories consumed
- Calories remaining
- Calories from each meal
- Calories burned (if activity tracked)
- Net calories (consumed - burned)

##### 2. Macronutrients

- **Protein**: Grams consumed vs. target, percentage of goal
- **Carbohydrates**: Grams consumed vs. target, percentage of goal
- **Fats**: Grams consumed vs. target, percentage of goal
- Macro distribution pie chart
- Macro balance indicator (ideal ratio vs. actual)

##### 3. Micronutrients

- **Vitamins**:
  - Vitamin A, B-complex (B1, B2, B3, B6, B12, Folate), C, D, E, K
- **Minerals**:
  - Calcium, Iron, Magnesium, Zinc, Potassium, Sodium
- Progress bars for each micronutrient
- Deficiency alerts

##### 4. Other Metrics

- **Fiber**: Grams consumed vs. target (25-30g recommended)
- **Sugar**: Grams consumed (WHO recommends <50g/day)
- **Sodium**: Milligrams consumed (WHO recommends <2g/day)
- **Water**: Liters consumed vs. goal
- **Alcohol**: Units consumed (if applicable)

#### Dashboard Features

1. **Real-Time Updates**

   - Instant update as food is logged
   - Visual progress indicators
   - Color-coded status (green: met, yellow: partial, red: deficit)
2. **Completeness Indicators**

   - Overall nutrition score (0-100%)
   - Nutrient-by-nutrient breakdown
   - Missing nutrients highlighted
   - Recommendations to complete daily needs
3. **Meal Breakdown**

   - Breakfast progress
   - Lunch progress
   - Dinner progress
   - Snacks progress
   - Meal-by-meal macro distribution
4. **Balancing Recommendations**

   - Suggestions to add specific foods for missing nutrients
   - Warnings for over-consumption
   - Tips to balance macros
5. **Trend Analysis**

   - 7-day average
   - 30-day average
   - Weekly comparison
   - Improvement indicators

#### Visualizations

- Circular progress rings for main metrics
- Bar charts for micronutrients
- Pie charts for macro distribution
- Line graphs for trends over time
- Heat maps for weekly patterns

#### Export Capability

- Daily summary export (PDF/CSV)
- Weekly report
- Share with healthcare provider
- Integration with health apps

---

### F. Full Body Health Report Integration

#### Feature Description

Comprehensive health report management system that allows users to upload, analyze, and track their medical reports over time.

#### Report Upload Methods

##### 1. PDF Upload

- Direct PDF upload from device
- Cloud storage integration (Google Drive, iCloud, etc.)
- Camera capture of physical reports
- Support for multiple pages
- Batch upload for multiple reports

##### 2. Home Sample Collection

- **Service Booking**

  - User schedules appointment via app
  - Time slot selection
  - Address confirmation
  - Contact details for phlebotomist
- **Sample Collection Process**

  - Certified phlebotomist visits home
  - Blood sample collection
  - Urine sample (if required)
  - Sample transportation to partner lab
- **Report Generation**

  - Lab processes samples
  - Reports generated (typically 24-48 hours)
  - Reports automatically uploaded to user's app account
  - Notification sent to user

##### 3. External Lab Upload

- User visits any lab
- Receives PDF report
- Uploads to app manually
- App processes and analyzes

#### Supported Report Types

1. **Complete Blood Count (CBC)**

   - Hemoglobin, RBC, WBC, Platelets
   - Detection of anemia, infections
2. **Lipid Profile**

   - Total Cholesterol, LDL, HDL, Triglycerides
   - Heart disease risk assessment
3. **Blood Sugar Tests**

   - Fasting Blood Sugar (FBS)
   - Postprandial Blood Sugar (PPBS)
   - HbA1c (3-month average)
   - Diabetes/prediabetes detection
4. **Thyroid Function Tests (TFT)**

   - TSH, T3, T4, Free T3, Free T4
   - Hypothyroidism/hyperthyroidism detection
5. **Vitamin Tests**

   - Vitamin D (25-OH Vitamin D)
   - Vitamin B12
   - Folate levels
6. **Liver Function Tests (LFT)**

   - ALT, AST, Bilirubin, Albumin
   - Liver health assessment
7. **Kidney Function Tests (KFT)**

   - Creatinine, Urea, Uric Acid
   - Kidney health assessment
8. **Hormonal Reports**

   - Testosterone, Estrogen, Progesterone
   - Cortisol, Insulin
   - PCOS markers
9. **Complete Body Check-up**

   - Comprehensive panel including multiple tests above

#### AI Report Analysis

##### 1. Data Extraction

- **OCR Technology**: Text extraction from PDF reports
- **Pattern Recognition**: Identification of test names and values
- **Value Parsing**: Extraction of numerical values and units
- **Normal Range Detection**: Comparison with standard reference ranges

##### 2. Analysis Categories

**High-Risk Conditions Identified:**

- High cholesterol (LDL > 100 mg/dL)
- High blood sugar (Prediabetic: 100-125 mg/dL, Diabetic: >126 mg/dL)
- High liver enzymes (ALT/AST elevated)
- Kidney function decline (elevated creatinine)
- High blood pressure markers
- Thyroid dysfunction
- Anemia (low hemoglobin)
- Heart disease risk factors

**Deficiencies Detected:**

- Vitamin D deficiency (<20 ng/mL)
- Vitamin B12 deficiency (<200 pg/mL)
- Iron deficiency (low ferritin, low hemoglobin)
- Calcium deficiency (if tested)
- Folate deficiency
- Other micronutrient deficiencies

**Lifestyle Risk Factors:**

- Obesity indicators (if BMI calculated)
- Metabolic syndrome markers
- Inflammation markers (if tested)
- Dehydration indicators
- Nutritional imbalances

##### 3. Report Generation

- Plain-language explanations of each test
- Visual representation (charts, graphs)
- Color-coding (green: normal, yellow: borderline, red: abnormal)
- Risk prioritization (high, medium, low)
- Trend analysis (if previous reports available)

##### 4. Recommendations Generated

- **Dietary Changes**

  - Specific foods to include/avoid
  - Meal plan adjustments
  - Nutrient focus areas
- **Lifestyle Modifications**

  - Exercise recommendations
  - Sleep improvements
  - Stress management
  - Hydration goals
- **Supplement Recommendations**

  - Specific supplements with dosages
  - Timing recommendations
  - Duration suggestions
  - Link to product store
- **Medical Consultation**

  - When to see a doctor
  - Specialist recommendations
  - Follow-up test suggestions
  - Emergency indicators

#### Report Storage & History

- Secure cloud storage
- Chronological organization
- Trend tracking over time
- Comparison view (current vs. previous)
- Export capability
- Sharing with healthcare providers

#### Privacy & Security

- HIPAA-compliant storage
- Encrypted data transmission
- Access controls
- Audit logs
- Data retention policies

---

### G. AI Medical Analysis & Recommendations

#### Feature Description

Advanced AI system that analyzes health reports and user data to provide personalized medical insights and actionable recommendations.

#### AI Analysis Modules

##### 1. Risk Assessment Engine

- Multi-factor risk scoring
- Pattern recognition across multiple tests
- Predictive modeling for disease risk
- Timeline estimation for risk progression

##### 2. Deficiency Prediction

- Proactive deficiency detection before severe symptoms
- Correlation analysis (e.g., Vitamin D and bone health)
- Dietary intake vs. test results analysis
- Supplement efficacy tracking

##### 3. Condition-Specific Analysis

**Diabetes Management:**

- Blood sugar trend analysis
- Glycemic control assessment
- Meal impact on blood sugar
- Medication-diet interaction warnings

**Thyroid Health:**

- Metabolic rate assessment
- Weight management correlation
- Energy level analysis
- Diet-thyroid medication interactions

**Heart Health:**

- Cardiovascular risk scoring
- Cholesterol management
- Blood pressure correlation
- Lifestyle factor analysis

**PCOS Management:**

- Hormonal imbalance assessment
- Insulin resistance detection
- Weight management correlation
- Fertility-related insights

##### 4. Personalized Recommendations Engine

**Diet Recommendations:**

- Foods to include (with specific quantities)
- Foods to avoid or limit
- Meal timing suggestions
- Cooking method recommendations
- Recipe suggestions

**Supplement Recommendations:**

- Specific supplements with scientific backing
- Dosage recommendations (based on deficiency level)
- Timing (with meals, time of day)
- Duration (short-term correction vs. maintenance)
- Product recommendations from store

**Lifestyle Recommendations:**

- Exercise type and frequency
- Sleep optimization
- Stress management techniques
- Hydration goals
- Meal timing adjustments

**Medical Recommendations:**

- When to consult a doctor
- Type of specialist needed
- Follow-up test suggestions
- Emergency indicators
- Medication review needs

#### Recommendation Priority System

1. **Critical (Red Alert)**: Immediate medical attention needed
2. **High Priority**: Significant changes recommended, consult expert
3. **Medium Priority**: Dietary/lifestyle changes recommended
4. **Low Priority**: Minor adjustments, maintenance focus

#### Continuous Learning

- User outcome tracking
- Recommendation effectiveness analysis
- Model improvement based on results
- Personalized recommendation refinement

---

### H. Health Dashboard

#### Feature Description

Comprehensive dashboard providing users with a holistic view of their health status, progress, and key metrics.

#### Dashboard Sections

##### 1. Weight Trend

- Line graph showing weight over time (daily, weekly, monthly views)
- Goal weight indicator
- Trend analysis (losing, gaining, maintaining)
- Projected timeline to goal
- Body measurement tracking (optional)

##### 2. Nutrition Overview

- Daily calorie progress (circular progress ring)
- Macro distribution (pie chart)
- Daily nutrition completeness score
- Key nutrient status (quick view)
- Weekly nutrition average

##### 3. Activity Tracking

- Calories burned (if integrated with fitness apps)
- Steps taken (if integrated)
- Exercise sessions logged
- Activity goal completion
- Weekly activity summary

##### 4. Health Metrics

- **Blood Sugar Trends** (if tracked)

  - Fasting blood sugar over time
  - Post-meal glucose (if CGM integrated)
  - HbA1c trend
- **Cholesterol Trends** (if tracked)

  - Total cholesterol, LDL, HDL over time
  - Risk level indicators
- **Blood Pressure** (if tracked)

  - Systolic and diastolic trends
  - Risk level indicators
- **Thyroid Levels** (if tracked)

  - TSH, T3, T4 trends
- **Vitamin Levels** (if tracked)

  - Vitamin D, B12 trends
  - Deficiency status

##### 5. Deficiency Reports

- Current deficiencies identified
- Progress on correction
- Supplement intake tracking
- Expected correction timeline

##### 6. Daily Summary Card

- Date display
- Total calories consumed
- Water intake progress
- Steps taken
- Nutrition score
- Sleep hours (if tracked)

##### 7. Weekly Progress Report

- Weight change
- Nutrition consistency score
- Goal progress percentage
- Achievements unlocked
- Areas for improvement

##### 8. Health Risk Score

- Overall health score (0-100)
- Risk factors identified
- Improvement areas
- Trend (improving, stable, declining)
- Comparison with previous month

##### 9. Goal Progress

- Primary goal status
- Sub-goals tracking
- Timeline progress
- Success probability
- Adjustments needed

##### 10. Quick Actions

- Log food
- Log water
- Upload report
- Book consultation
- View meal plan
- Check product recommendations

#### Customization Options

- Widget rearrangement
- Show/hide sections
- Time range selection (day, week, month, year)
- Metric preference settings
- Goal focus selection

#### Sharing Features

- Export dashboard as PDF
- Share progress with family
- Share with healthcare provider
- Social media sharing (optional)

---

#### Daily AI Summary (End-of-Day Digest)

##### What the Summary Includes

The End-of-Day Digest is a single AI-narrated recap compiled after the day closes. It **supersedes the simpler "Daily Summary Card"** (which showed only consumed calories, macros, and water at a glance) and builds on it by adding goals, adherence, wearable activity/vitals, HealthCoins, streaks, narrative insights, and forward-looking guidance. Every domain below is summarized; sections with no data are handled gracefully (see *Data Sources & Edge Cases*).

**Goal Progress (from Section B)** — for each active goal, the digest shows target vs. achieved with a pass/miss status.

| Goal | Target | Achieved | Status |
|---|---|---|---|
| Calories (net budget) | 2,000 kcal | 1,470 kcal net | Met (under budget) |
| Steps | 8,000 | 9,240 | Met |
| Active minutes | 30 min | 22 min | Missed |
| Water | 2.5 L | 1.8 L | Missed |
| Sleep | 7 h 30 m | 5 h 40 m | Missed |

- **Goal source of truth:** values and targets are read from the Goal Planner (B). Net-calorie budget reconciles with real-activity TDEE from N when a wearable is connected (see Calories below).
- Each goal row links back to its detail screen.

**Diet Follow-up / Adherence (from D, E, O)** — planned plan vs. what was actually logged.

- **Adherence score:** a 0–100% figure = (planned meal slots completed as planned) / (total planned slots), shown with a band (On track / Partial / Off plan).
- **Meal-by-meal table:** each planned slot from the active Personalized Diet Plan (D) compared to what was logged in the Daily Nutrition Tracker (E).

| Planned Meal (D) | Logged (E) | Status |
|---|---|---|
| Breakfast — Veg poha + sprouts (~350 kcal) | Poha logged (~340 kcal) | Followed |
| Mid-morning — Fruit + nuts | — not logged — | Missed / unlogged |
| Lunch — Dal, 2 roti, sabzi, curd (~520 kcal) | Logged as planned | Followed |
| Snack — Roasted chana | Replaced with biscuits (~180 kcal) | Substituted |
| Dinner — Paneer bhurji + salad (~480 kcal) | Logged (~510 kcal) | Followed |

- **Kit / product follow-up (Section O):** the digest **reports** which prescribed kit products were marked taken vs. skipped today (e.g., "Protein scoop — taken; Vitamin D — skipped"). Kit adherence is reported separately from food adherence so it can feed Tomorrow's Focus and the deficiency-correction loop (G/J/O). (Kit composition and dosing remain owned by Section O; the digest only reports adherence.)
- **Allergen/condition note:** if any logged substitution conflicts with the user's allergies or medical conditions (per safety posture, Section 18/26), the digest surfaces a clearly marked safety flag rather than a nutrition tip.

**Calories — Consumed vs. Burned vs. Budget = Net** — the day's energy reconciliation and verdict.

| Metric | Value | Source |
|---|---|---|
| Consumed | 1,950 kcal | E (logged meals) |
| Burned (active + BMR-adjusted) | 480 kcal active | N (wearable) |
| Budget | 2,000 kcal | B |
| **Net (consumed − burned)** | **1,470 kcal** | Derived |
| Verdict | Under budget by ~530 kcal | Derived |

- **Calorie-balance verdict:** plain-language classification — *Well under / On target / Slightly over / Over budget* — relative to the B budget, with the numeric delta.
- When no wearable is connected, "burned" falls back to the static TDEE estimate from B and is **clearly marked as an estimate** (no on-wrist activity data).

**Calories Burned & Activity from Watch / Fitness Band (Section N)**

- **Steps**, **active minutes**, **distance**.
- **Workouts / sports sessions:** type, duration, and calories per session (e.g., "Cricket — 45 min — 320 kcal; Walk — 20 min — 90 kcal").
- **Total calories burned** (active) feeds the Net calculation above.
- **Real-activity TDEE** for the day is noted when available, so the digest can explain why net differs from the static budget.

**Person Vitals from Band (Section N) — with plain-language read**

| Vital | Reading | Plain-language read |
|---|---|---|
| Resting HR | 62 bpm | Normal, in your usual range |
| Sleep | 5 h 40 m (light-heavy, deep 0 h 50 m, REM 1 h 05 m) | Short and light — below your 7 h 30 m goal |
| SpO2 (overnight avg) | 97% | Healthy |
| Stress (avg) | Elevated in evening | Higher than usual after 8 PM |

- All vitals are presented as **wellness signals, not diagnoses** (Section 18 disclaimer applies and is shown).
- Out-of-range readings are flagged neutrally and, where relevant, point to the Health Report (F) / Medical Analysis (G) rather than offering medical advice.

**Water Intake (from E)** — total logged (e.g., 1.8 L of 2.5 L goal), with the remaining gap surfaced for Tomorrow's Focus.

**HealthCoins Earned Today (Section M)** — coins earned today, the actions that earned them (e.g., "Logged all meals +20, Hit step goal +15, Completed digest review +5"), and running balance. Subject to the standard earn rules; redemption/30% checkout cap is not invoked here.

**Streak Status** — current streaks and whether each was kept or broken today (e.g., "Logging streak: 12 days kept; Step-goal streak: broken — last hit yesterday"), with the next milestone.

---

##### AI Narrative & Insights

A short, natural-language recap generated by the AI from the data above, written in second person and India-aware tone.

**Recap example:**
> "You ate 1,950 / 2,000 kcal and burned 480 — net 1,470, nicely under budget. Sleep was light at 5h 40m. You hit your step goal but came up short on water (1.8 / 2.5 L) and active minutes (22 / 30)."

**Personalized insights / correlations (1–3):** data-driven observations, each clearly labeled as a *correlation, not causation*.
- "On days you sleep under 6 h, you tend to log ~200 kcal more in evening snacks — that pattern showed up again today."
- "Your evening stress reading was elevated; it's coincided with skipped wind-down on 3 of the last 5 days."
- "Protein has been below target 3 days running."

**Concrete suggestions for tomorrow (1–2):** specific, low-friction actions.
- "Aim for 2 glasses of water before lunch to close yesterday's gap."
- "Front-load protein at breakfast — add the kit protein scoop you skipped today."

All narrative text is generated honestly from available data; if a domain is missing, the AI omits or hedges rather than fabricating (e.g., "No sleep data tonight, so I can't comment on recovery").

---

##### Tomorrow's Focus

How today's outcome feeds tomorrow's plan (D) and goals (B). This is the closed-loop, action-oriented tail of the digest.

| Today's Signal | Tomorrow's Adjustment | Owning Section |
|---|---|---|
| 300 kcal over budget | Tomorrow's plan trims one snack (~150–200 kcal) | D |
| Protein under target 3 days | Adds kit protein serving / protein-forward breakfast | D / O |
| Water missed (1.8 / 2.5 L) | Earlier hydration nudges scheduled | C / N |
| Active minutes missed | Suggests a 15-min walk window | N |
| Light sleep | Earlier wind-down reminder; lighter, earlier dinner | D / N |

- Adjustments are **proposed**, with plan changes routed through the Diet Plan engine (D, including K9 AI Meal Generator) and goal nudges through C/N. The user can accept or dismiss.
- Persistent multi-day patterns (e.g., a recurring deficiency) escalate to the Medical Analysis loop (G) and may surface a kit/bundle suggestion (J/O) — **clearly marked as a commercial recommendation and decoupled from the health advice** (Section 26).

---

##### Delivery & UX

**When it fires**
- Default: at **end of day** (e.g., 9:30 PM local) once the day's activity is largely complete; **configurable** time, or "smart" firing after the user logs dinner / the wearable detects sleep onset.
- A grace window allows late meal/water logging before final compilation; the digest can be **regenerated** if data is added afterward.

**Where it appears**

| Surface | Content depth |
|---|---|
| In-app **digest card** (Health Dashboard, H) | Full digest: all sections, tables, narrative, Tomorrow's Focus, accept/dismiss actions |
| **Push notification** | One-line headline + key verdict (e.g., "Net 1,470 kcal, under budget. Tap for your day.") |
| **On-wrist glance** (per N) | Compact: net calories, steps, sleep, one suggestion |

**Roll-ups**
- **Weekly** and **monthly** roll-ups aggregate daily digests: averages and trends (calories, adherence %, sleep, steps, active days), best/worst days, streaks, and net deficit/surplus over the period. Roll-ups cross-reference trend data in F where relevant.

**Sharing & export**
- **Shareable** (image/social-friendly summary card).
- **Export to PDF**.
- **Share with dietitian (Section I):** push the digest or a date-range roll-up to the booked nutritionist/dietitian, respecting consent and the same disclaimers.

---

##### Data Sources & Edge Cases

**Data sources** — the digest aggregates across:

| Section | Contribution |
|---|---|
| B — Goal Planner | Goal targets, calorie/macro budget, static TDEE fallback |
| D — Personalized Diet Plans | Planned meals, plan adjustments for tomorrow |
| E — Daily Nutrition Tracker | Logged meals, consumed calories, macros, water |
| F — Health Report Integration | Trend context for roll-ups, links for out-of-range vitals |
| G — Medical Analysis | Deficiency/risk escalation for multi-day patterns |
| M — HealthCoins | Coins earned today and balance |
| N — Wearable Tracking | Steps, active minutes, workouts, calories burned, vitals, real-activity TDEE |
| O — Kit / Products | Kit-product taken/skipped follow-up (adherence reporting only) |

**Edge cases & honesty**

- **No wearable connected:** activity and vitals sections collapse to "Not tracked"; "burned" uses the static TDEE estimate from B and is **clearly marked as an estimate**. The digest invites connecting a band (N) without nagging.
- **Unlogged meals:** flagged as "Some meals may be missing" with a one-tap prompt to fill them; adherence and consumed-calorie figures are shown as **minimums / lower bounds** until completed.
- **Partial day** (digest opened early, or device synced late): the digest labels itself "Partial — based on data so far" and offers regeneration once syncs complete.
- **Missing vitals / sync gaps:** any vital without data shows "No data," never an inferred value; the AI narrative omits commentary on missing domains rather than guessing.
- **Estimates vs. measured:** all derived or estimated figures (static-TDEE burn, calorie estimates from non-scanned foods) carry an explicit "estimate" marker, consistent with the app's honesty-about-estimates philosophy.
- **All medical/vital signals** carry the Section 18 disclaimer and are framed as wellness information, not diagnosis; commercial suggestions in Tomorrow's Focus are decoupled and clearly labeled per Section 26.

### I. Expert Consultation

#### Feature Description

Platform connecting users with qualified healthcare professionals for personalized guidance and support.

#### Expert Types Available

##### 1. Nutritionists

- Registered Nutritionists (RDN/LDN)
- Specialization in:
  - Weight management
  - Sports nutrition
  - Medical nutrition therapy
  - Pediatric nutrition

##### 2. Dietitians

- Clinical Dietitians
- Specialization in:
  - Diabetes management
  - Cardiovascular health
  - Gastrointestinal disorders
  - Renal nutrition

##### 3. Fitness Trainers

- Certified Personal Trainers
- Specialization in:
  - Weight loss programs
  - Muscle building
  - Rehabilitation
  - Senior fitness

##### 4. Doctors (Optional Module)

- General Physicians
- Endocrinologists (for diabetes, thyroid)
- Cardiologists (for heart health)
- Gynecologists (for PCOS, women's health)

#### Consultation Types

##### 1. Diet Explanation Session

- Understanding personalized meal plan
- Meal preparation guidance
- Macro/micronutrient education
- Recipe suggestions
- Duration: 30-45 minutes

##### 2. Report Explanation Session

- Detailed health report analysis
- Understanding test values
- Risk factor explanation
- Action plan creation
- Duration: 45-60 minutes

##### 3. Motivation & Counseling

- Goal setting and adjustment
- Behavioral change support
- Overcoming plateaus
- Lifestyle modification guidance
- Duration: 30 minutes

##### 4. Comprehensive Health Consultation

- Full health assessment
- Multiple goal planning
- Long-term strategy development
- Follow-up planning
- Duration: 60-90 minutes

##### Kit Review & Approval

- **Purpose:** Async (or live, on request) clinical review of an AI-composed **Custom Nutrition Kit** (Section O, Step 7). The dietitian validates the draft kit's items, doses, rationale, and safety flags, then approves, adjusts, swaps, or escalates — producing the **"Expert-reviewed"** sign-off that O requires before the badge is applied.
- **Who:** Registered Dietitian or Nutritionist (Expert Types 1–2); high-risk items route to a Doctor (Expert Type 4, §18).
- **Default mode:** **Asynchronous** — no live slot needed. Surfaces as a structured review task in the expert queue; user is notified when the verdict lands. Optional **live** modes (Video/Audio/Chat, per Consultation Modes) for users who want to walk through the kit with the reviewer.

**What the dietitian sees (review payload from O):**

- **Composed kit draft:** each SKU with form, dose, schedule, and the need it addresses (deficiency + severity bucket, or goal/condition).
- **Per-item rationale:** the F (labs) + G (severity/priority) + diet-gap (E) evidence behind each item — the same "Why you need this" panel the user sees.
- **Safety-filter results (Step 5):** allergen exclusions, UL/dose-ceiling checks, nutrient–nutrient antagonisms, medication–nutrient interactions, and any pregnancy/medical red flags — pre-computed, with the items they affected.
- **Context:** profile (age/sex/life stage/conditions), current meds/supplements, declared allergies, goal budget (B), and prior approved kit (for re-test adjustments).
- **Deferred list:** mild gaps O capped out, so the reviewer can promote one if clinically warranted.

**Reviewer actions (each writes back to O):**

| Action | Effect in Section O |
|---|---|
| **Approve** | Kit composition accepted as-is; marked **"Expert-reviewed"**; eligible to finalize/ship (Step 8 / subscription). |
| **Adjust dose** | Reviewer overrides a dose within UL; O re-runs overlap/UL checks on the new total before applying. |
| **Swap SKU** | Replace an item with a safe in-catalog alternative (e.g., different form, allergen-safe); O re-validates dietary-preference + allergen filters. |
| **Add (from deferred)** | Promote a deferred mild-gap item; passes full Step 5 safety filters before inclusion. |
| **Remove** | Drop an item with a reason note; surfaced to user in the verdict. |
| **Escalate to doctor** | Any pregnancy/medication/condition red flag (e.g., warfarin, CKD, pregnancy) is routed to Expert Type 4; those items stay **blocked** until clinician sign-off (§18); the safe remainder may still be approved. |
| **Sign off** | Final action that stamps the kit **"Expert-reviewed,"** records reviewer identity + timestamp, and unlocks the "Kit explained" framing. |

**SLA & turnaround:**

- **Standard async review:** verdict within **24 hours** of kit composition (target median < 6 business hours).
- **Re-test adjustment review (O re-test loop):** **48 hours**, timed to land before the next shipment cut-off; if the window is missed, O ships the last approved (maintenance-safe) composition and holds dose changes.
- **Doctor escalation:** routed immediately; the dietitian portion may be signed off in parallel so non-flagged items are not blocked by the escalation queue.
- **Breach handling:** on SLA breach the kit auto-falls back to **"Not expert-reviewed"** purchasability (per O Edge Cases) with strengthened disclaimers — never silently treated as reviewed.

**Async vs live:**

- **Async (default):** structured task; threaded notes to the user; no calendar booking. Lowest friction, scales with the expert network. Bundled into premium plans; à la carte for free-tier users.
- **Live (opt-in):** a scheduled session (Video/Audio/Chat) where the reviewer screen-shares the kit; useful for complex conditions, many SKUs, or anxious users. Produces the same sign-off plus a Post-Consultation summary.

**How it feeds Section O:**

- Satisfies **O Step 7** (Dietitian review/approval) and gates the **"Expert-reviewed"** badge; without sign-off the kit carries **"Not expert-reviewed"** (O Edge Cases).
- Drives the **re-test-and-adjust loop**: every auto-proposed adjustment (O Step 3 of the subscription loop) re-enters this workflow for **re-approval** before the next shipment.
- Reviewer notes and the removed/swapped reasons flow into the user-facing verdict and the **"Kit explained"** expert video framing.
- On-time completion and adherence to reviewed kits feed **HealthCoins (M)** earn events and the **Daily Summary (H)** kit-adherence digest.

#### Booking System

- Expert profiles with qualifications
- Availability calendar
- Time slot selection
- Reminder notifications
- Rescheduling capability
- Cancellation policy

#### Consultation Modes

- **Video Call**: Real-time video consultation
- **Audio Call**: Phone consultation
- **Chat**: Text-based consultation
- **In-Person**: Physical consultation (if available)

#### Post-Consultation

- Consultation summary document
- Action items list
- Follow-up recommendations
- Next appointment scheduling
- Feedback system

#### Pricing

- Per-session pricing
- Package deals (multiple sessions)
- Subscription inclusion (premium plans)
- Insurance integration (if applicable)

---

### J. Product Store (Your Products) - CLARIFIED

#### Feature Description

Integrated e-commerce platform featuring your curated health products that fulfill specific user requirements identified through health analysis, goals, and dietary needs.

#### Product Categories

##### 1. Weight Loss Products

- Meal replacement shakes
- Fat burners (natural ingredients)
- Metabolism boosters
- Appetite suppressants
- Detox drinks
- Green tea extracts
- Fiber supplements

**How They Fulfill Requirements:**

- Recommended when user has weight loss goal
- Suggested when metabolism analysis shows slow metabolism
- Prescribed when appetite control is needed
- Offered as meal replacement for calorie control

##### 2. Weight Gain Products

- Mass gainer powders
- High-calorie protein shakes
- Weight gain supplements
- Calorie-dense meal replacements
- Healthy fat supplements

**How They Fulfill Requirements:**

- Recommended for underweight users
- Suggested when muscle gain is the goal
- Prescribed when user struggles to eat enough calories
- Offered for healthy weight gain (not just fat)

##### 3. Protein Supplements

- Whey protein (multiple flavors)
- Plant-based protein (for vegetarians/vegans)
- Casein protein (slow-release)
- Protein bars
- Collagen peptides

**How They Fulfill Requirements:**

- Recommended when protein intake is below target
- Suggested for muscle building goals
- Prescribed for recovery after exercise
- Offered based on dietary preferences (whey vs. plant-based)

##### 4. Vitamin Supplements

- **Vitamin D Supplements**

  - Recommended when Vitamin D deficiency detected in reports (<20 ng/mL)
  - Dosage based on deficiency severity
  - Includes D3 form for better absorption
- **Vitamin B12 Supplements**

  - Recommended when B12 deficiency detected (<200 pg/mL)
  - Important for vegetarians/vegans
  - Different forms (methylcobalamin, cyanocobalamin)
- **Multivitamins**

  - General nutritional support
  - Age-specific formulations
  - Gender-specific options
- **Vitamin C Supplements**

  - Immunity support
  - Antioxidant support
  - Recommended during seasonal changes

##### 5. Mineral Supplements

- **Iron Supplements**

  - Recommended when iron deficiency/anemia detected
  - Different forms (ferrous sulfate, ferrous fumarate)
  - With or without Vitamin C for absorption
- **Calcium Supplements**

  - Bone health support
  - Recommended for women, seniors
  - With Vitamin D for absorption
- **Magnesium Supplements**

  - Muscle function, sleep support
  - Recommended for muscle cramps, sleep issues
- **Zinc Supplements**

  - Immunity, wound healing
  - Recommended for immune support

##### 6. Specialized Supplements

- **Omega-3 Supplements**

  - Heart health, brain health
  - Recommended for high cholesterol, inflammation
  - Fish oil or plant-based (algae)
- **Probiotics**

  - Gut health support
  - Recommended for digestive issues
  - Different strains for different needs
- **Digestive Enzymes**

  - Improved digestion
  - Recommended for bloating, indigestion
- **Antioxidant Supplements**

  - General health, anti-aging
  - Recommended for overall wellness

##### 7. Condition-Specific Products

- **Diabetes Support**

  - Blood sugar management supplements
  - Chromium, berberine-based products
  - Recommended when blood sugar levels are elevated
- **Thyroid Support**

  - Iodine supplements (if deficiency)
  - Selenium supplements
  - Recommended based on thyroid test results
- **PCOS Support**

  - Inositol supplements
  - Chromium supplements
  - Recommended for PCOS management
- **Heart Health Products**

  - CoQ10 supplements
  - Omega-3 for cholesterol
  - Recommended for cardiovascular risk

##### 8. Healthy Snacks

- Protein bars
- Nuts and seeds mixes
- Healthy chips (baked, low-oil)
- Granola bars
- Trail mixes

**How They Fulfill Requirements:**

- Recommended for healthy snacking options
- Suggested when user needs convenient healthy options
- Prescribed to meet daily calorie/macro targets

#### Product Recommendation Algorithm

##### Recommendation Triggers

1. **Health Report Analysis**

   - Deficiency detection → Specific supplement recommendation
   - High cholesterol → Omega-3 recommendation
   - Low protein markers → Protein supplement recommendation
   - Specific condition → Condition-specific product recommendation
2. **Goal-Based Recommendations**

   - Weight loss goal → Weight loss product suite
   - Muscle gain goal → Protein + mass gainer
   - General health → Multivitamin, basic supplements
3. **Dietary Analysis**

   - Low protein intake → Protein supplement
   - Missing vitamins in diet → Specific vitamin supplement
   - Incomplete nutrition → Multivitamin
4. **Lifestyle Factors**

   - Vegetarian/Vegan → Plant-based protein, B12 supplement
   - Active lifestyle → Recovery supplements, protein
   - Sedentary → Metabolism boosters, basic vitamins

##### Recommendation Display

- **"Recommended for You" Section**

  - Personalized product suggestions on dashboard
  - Explanation why each product is recommended
  - "Based on your Vitamin D deficiency" badge
  - "Aligns with your weight loss goal" badge
- **Product Detail Page**

  - Full product information
  - Nutritional facts
  - Health benefits explained
  - How it fulfills specific requirement
  - Expert video explanation
  - User reviews and ratings
  - Usage instructions
  - Dosage recommendations
  - Timing suggestions (with meals, time of day)
- **Comparison Feature**

  - Compare similar products
  - Price comparison
  - Ingredient comparison
  - Suitability comparison

#### Product Information Structure

##### Each Product Includes:

1. **Basic Information**

   - Product name
   - Brand/manufacturer
   - Product images (multiple angles)
   - Price and package size
2. **Nutritional Information**

   - Complete nutritional label
   - Active ingredients list
   - Dosage per serving
   - Number of servings per package
3. **Health Benefits**

   - Primary benefits
   - Scientific backing
   - Who should take it
   - Expected outcomes
   - Timeline for results
4. **How It Fulfills Requirements**

   - **Example for Vitamin D Supplement:**
     - "Your health report shows Vitamin D level of 12 ng/mL (normal: 20-50 ng/mL)"
     - "This supplement provides 2000 IU Vitamin D3 per capsule"
     - "Recommended dosage: 1 capsule daily with fatty meal for 3 months"
     - "Expected improvement: Levels should reach normal range in 8-12 weeks"
     - "Follow-up: Re-test Vitamin D levels after 3 months"
5. **Usage Instructions**

   - When to take (time of day)
   - How to take (with meals, with water)
   - Duration of use
   - Safety precautions
   - Interactions with medications (if any)
6. **Expert Content**

   - Video explanation by nutritionist
   - Article/blog post about the nutrient
   - Research studies reference
7. **Social Proof**

   - User reviews (verified purchases)
   - Ratings (1-5 stars)
   - Before/after stories (if applicable)
   - Testimonials
8. **Purchase Options**

   - One-time purchase
   - Subscription (monthly delivery)
   - Bundle deals (buy multiple, save)
   - Combo packs (related products together)

#### Product Bundles & Offers

##### 1. Deficiency Correction Bundles

- **Example: "Complete Vitamin Deficiency Pack"**
  - Vitamin D supplement
  - Vitamin B12 supplement
  - Multivitamin
  - Discounted price

##### 2. Goal-Based Bundles

- **Example: "Weight Loss Starter Pack"**
  - Meal replacement shake
  - Protein supplement
  - Multivitamin
  - Green tea extract
  - Discounted price

##### 3. Condition-Specific Bundles

- **Example: "PCOS Management Bundle"**
  - Inositol supplement
  - Chromium supplement
  - Omega-3 supplement
  - Protein supplement
  - Discounted price

##### 4. Subscription Products

- Monthly supplement delivery
- Discounted subscription price
- Auto-renewal option
- Easy cancellation
- Delivery tracking

#### Inventory Management Integration

- Real-time stock availability
- Low stock alerts
- Out-of-stock notifications
- Pre-order option for popular items
- Restock notifications

#### Order Management

- Shopping cart
- Secure checkout
- Multiple payment options (card, wallet, and **"Amount + Coin"** hybrid payment with HealthCoins — pay part in cash/card and part in earned coins; see Section 5.M)
- Coin redemption at checkout: coins are reserved on order placement and burned (deducted) on delivery; released/reversed on cancellation or return
- Order tracking
- Delivery updates
- Return/refund policy (includes proportional HealthCoin re-credit and cashback clawback on returns)
- Customer support integration

#### Product Review System

- Verified purchase reviews
- Rating system (1-5 stars)
- Photo reviews
- Helpful/not helpful voting
- Review moderation
- Response from product team

---

### K. Smart Tools (Real-World Problem Solvers)

#### Feature Description

Collection of practical tools that solve everyday health and nutrition challenges.

#### Tool List

##### 1. Water Reminders

- **Customizable Reminders**

  - Set daily water intake goal (based on weight, activity)
  - Reminder frequency (hourly, 2-hourly, etc.)
  - Quiet hours setting
  - Reminder sounds/messages
- **Tracking**

  - Log water intake (glasses, bottles, liters)
  - Visual progress indicator
  - Daily water intake history
  - Hydration score
  - Integration with health dashboard

##### 2. Sleep Tracking

- **Sleep Logging**

  - Bedtime and wake time recording
  - Sleep duration calculation
  - Sleep quality self-assessment
  - Sleep goal setting (7-9 hours recommended)
- **Integration with Wearables**

  - Apple Watch integration
  - Fitbit integration
  - Sleep cycle data import
  - REM/deep sleep tracking (if available)
- **Sleep Analysis**

  - Weekly sleep patterns
  - Sleep quality trends
  - Sleep debt calculation
  - Recommendations for better sleep
- **Sleep Reminders**

  - Bedtime reminders
  - Wind-down routine suggestions
  - Sleep hygiene tips

##### 3. Step Counter

- **Step Tracking**

  - Integration with phone's built-in pedometer
  - Google Fit / Apple HealthKit integration
  - Wearable device integration (smartwatches, fitness bands)
  - Manual step entry option
- **Goal Setting**

  - Daily step goal (default: 10,000 steps)
  - Customizable goals based on activity level
  - Weekly step challenges
- **Activity Analysis**

  - Steps per day/week/month
  - Calories burned estimation
  - Active minutes tracking
  - Distance covered calculation

##### 4. Home Exercise Suggestions

- **Exercise Library**

  - Bodyweight exercises (no equipment needed)
  - Equipment-based exercises (if user has equipment)
  - Exercise difficulty levels (beginner, intermediate, advanced)
  - Exercise categories (cardio, strength, flexibility, HIIT)
- **Personalized Recommendations**

  - Based on fitness level
  - Goal-specific exercises (weight loss, muscle gain)
  - Time-constrained workouts (15-min, 30-min, 45-min)
  - Injury-friendly modifications
- **Workout Plans**

  - Daily workout suggestions
  - Weekly workout schedule
  - Progressive difficulty increase
  - Rest day recommendations
- **Exercise Instructions**

  - Step-by-step guides
  - Video demonstrations
  - Form corrections
  - Safety precautions

##### 5. Grocery List Generator

- **Automated List Creation**

  - Generate from weekly meal plan
  - Organize by store sections (produce, dairy, meat, etc.)
  - Quantity calculations
  - Alternative item suggestions
- **Customization**

  - Add/remove items manually
  - Categorize by store section
  - Set quantities
  - Add notes/reminders
- **Integration**

  - Share with family members
  - Send to grocery delivery apps
  - Check off items as you shop
  - Price tracking (optional)

##### 6. Food Budget Planner

- **Budget Setting**

  - Monthly food budget
  - Per-person budget allocation
  - Meal cost tracking
- **Cost Analysis**

  - Meal plan cost estimation
  - Per-meal cost breakdown
  - Grocery list cost estimation
  - Budget-friendly alternatives
- **Money-Saving Tips**

  - Seasonal food suggestions
  - Bulk buying recommendations
  - Meal prep cost savings
  - Store brand alternatives

##### 7. Cheat Meal Manager

- **Cheat Meal Planning**

  - Schedule cheat meals (e.g., once per week)
  - Cheat meal calorie allocation
  - Pre-cheat meal preparation tips
- **Cheat Meal Tracking**

  - Log cheat meals
  - Calorie impact calculation
  - Weekly calorie balance adjustment
  - No guilt approach
- **Recovery Strategy**

  - Post-cheat meal plan adjustments
  - Getting back on track guidance
  - Mindset support

##### 8. Healthy Recipe Suggestions

- **Recipe Database**

  - Thousands of healthy recipes
  - Filter by dietary preferences (vegetarian, vegan, keto, etc.)
  - Filter by cuisine type
  - Filter by cooking time
  - Filter by difficulty level
- **Recipe Features**

  - Nutritional information per serving
  - Step-by-step instructions
  - Video tutorials
  - Ingredient substitutions
  - Scaling options (servings)
- **Personalized Recommendations**

  - Based on user goals
  - Based on dietary restrictions
  - Based on available ingredients
  - Based on meal plan requirements

##### 9. AI Meal Generator

- **Smart Meal Creation**

  - Generate meals based on:
    - Target calories
    - Target macros (protein, carbs, fats)
    - Available ingredients
    - Dietary restrictions
    - Time constraints
    - Cooking skill level
- **Customization Options**

  - Number of servings
  - Cuisine preference
  - Ingredient preferences
  - Exclude specific foods
- **Meal Variations**

  - Multiple meal options for same requirements
  - Swap ingredients easily
  - Adjust portion sizes
  - Modify cooking methods

##### 10. Barcode Scanner

- **Packaged Food Scanning**

  - Scan barcode of packaged foods
  - Instant nutritional information
  - Add to food log quickly
  - Product database integration
- **Product Recognition**

  - Brand name and product name
  - Full nutritional label
  - Serving size information
  - Allergen information
- **Smart Recommendations**

  - Healthier alternatives if available
  - Product quality score
  - Alignment with user goals

##### 11. Photo Library (Food History)

- **Photo Storage**

  - All scanned food photos saved
  - Organized by date
  - Search functionality
  - Favorite foods collection
- **Quick Re-logging**

  - Tap previous photo to log again
  - Adjust portion size
  - Copy to different meal time
  - Create meal templates

##### 12. Restaurant Integration

- **Restaurant Database**

  - Popular restaurant chains
  - Local restaurant menus
  - Nutritional information for menu items
  - Calorie and macro breakdowns
- **Features**

  - Search restaurants by location
  - Browse menu items
  - Filter by dietary preferences
  - Add restaurant meals to daily log
  - Healthier menu item suggestions

##### 13. Family Profile Management

- **Multiple Profiles**

  - Create profiles for family members
  - Switch between profiles easily
  - Parent/guardian controls for children
- **Children's Profiles**

  - Age-appropriate nutritional goals
  - Growth tracking
  - Pediatric nutrition focus
  - Fun, engaging interface
- **Family Health Overview**

  - Family health dashboard
  - Shared meal planning
  - Family challenges
  - Health insights for all members

##### 14. Health Alerts & Emergency Contacts

- **Critical Value Alerts**

  - Immediate notification for dangerous health values
  - Examples: Dangerously high blood sugar, critical cholesterol levels
  - Doctor consultation recommendations
  - Emergency indicators
- **Emergency Contacts**

  - Link family members
  - Link healthcare providers
  - Share health alerts (with permission)
  - Emergency health information access

##### 15. Meal Prep Planning

- **Weekly Meal Prep Guide**

  - Batch cooking suggestions
  - Prep-ahead items list
  - Storage instructions
  - Reheating guidelines
- **Shopping List Integration**

  - Generate from meal prep plan
  - Bulk buying suggestions
  - Storage requirement planning

##### 16. Smart Notifications

- **Context-Aware Reminders**

  - Meal time reminders (breakfast, lunch, dinner)
  - Water intake reminders
  - Medication reminders (if logged)
  - Exercise reminders
  - Sleep reminders
  - Report upload reminders
- **Personalized Messaging**

  - Motivational messages
  - Progress celebrations
  - Goal achievement notifications
  - Gentle nudges for consistency

---

### L. Age-Based Health Recommendations

#### Feature Description

Adaptive health recommendations that evolve based on user age to optimize longevity and age-appropriate wellness.

#### Age Categories & Focus Areas

##### 1. Young Adults (18-30)

**Primary Focus:**

- Foundation building
- Fitness and muscle building
- Energy optimization
- Prevention focus

**Recommendations:**

- High-protein diet for muscle building
- Strength training emphasis
- Sports nutrition guidance
- Energy balance optimization
- Preventive health screenings
- Sleep optimization for recovery

**Key Features:**

- Workout integration
- Sports performance tracking
- Social features (challenges, sharing)

##### 2. Middle-Aged Adults (30-50)

**Primary Focus:**

- Metabolic health
- Disease prevention
- Stress management
- Hormonal balance

**Recommendations:**

- Metabolism-supporting nutrients
- Heart health focus
- Stress-reducing dietary strategies
- Hormonal balance support (especially for women)
- Regular health screenings
- Weight management emphasis

**Key Features:**

- Metabolic rate tracking
- Cardiovascular risk assessment
- Stress management tools
- Hormone-friendly meal plans

##### 3. Older Adults (50-65)

**Primary Focus:**

- Chronic disease management
- Bone health
- Cognitive health
- Energy maintenance

**Recommendations:**

- Calcium and Vitamin D emphasis
- Anti-inflammatory diet
- Heart-protective nutrients
- Cognitive support nutrients (omega-3, antioxidants)
- Joint health support
- Energy-dense nutrition

**Key Features:**

- Bone health tracking
- Medication-nutrient interaction warnings
- Simplified interface options
- Family support integration

##### 4. Seniors (65+)

**Primary Focus:**

- Longevity
- Quality of life
- Disease management
- Safety

**Recommendations:**

- Easy-to-digest foods
- Nutrient-dense meals
- Hydration emphasis
- Medication compatibility
- Fall prevention (strength maintenance)
- Cognitive health support

**Key Features:**

- Large text options
- Voice assistance
- Family caregiver access
- Simplified tracking
- Emergency alerts
- Healthcare provider integration

#### Longevity Strategy

- **Long-term Health Planning**

  - 10-year health projection
  - Risk factor mitigation
  - Preventive care reminders
  - Age-appropriate goal setting
- **Adaptive Recommendations**

  - Automatically adjust as user ages
  - Shift focus areas based on life stage
  - Update risk assessments
  - Modify goals appropriately

---

### M. HealthCoins — Earn & Redeem Reward System (Coin System)

#### HealthCoins Overview & Coin Economy

HealthCoins (short code **HC**, glyph 🪙) are a redeemable virtual currency that users earn by engaging with the app — logging meals, building healthy habits, hitting milestones, contributing socially, and making purchases — and spend at the Product Store through a hybrid "Amount + Coin" checkout. Unlike Points/XP, which are a status-only signal, HealthCoins behave like spendable money: every coin carries a fixed cash-equivalent value (**100 HC = $1.00**, i.e. 1 HC = $0.01 ≈ ₹0.83) and reduces the cash the user pays on an order. The deliberate loop is **engagement → healthy-habit formation → retention → accumulated HealthCoins → Product Store purchases → revenue**, with a currency that is only meaningfully redeemable inside our own store, so every coin earned raises the probability of a margin-positive purchase rather than funding a pure cash discount.

##### HealthCoins vs Points/XP vs Referral Rewards

These three reward tracks coexist and must never be conflated. They are earned in parallel, stored separately, and serve different purposes.

- **HealthCoins (HC) — spendable currency:**
  - **What it is:** A money-equivalent virtual currency, 100 HC = $1.00 (≈ ₹0.83/coin).
  - **How earned:** Engagement, healthy-habit milestones, social actions, and purchases (cash portion only). Earnings are multiplied by the user's Level tier.
  - **How used:** Spent at Product Store checkout (always) and partially on consultations & lab tests (admin toggle). Coins reduce the cash portion of an order and are burned on use.
  - **Converts to/from Points:** No. HealthCoins and Points are never interconvertible in either direction.
  - **Expires:** Yes — 12 months after each coin is earned (rolling, FIFO).
- **Points / XP — status only:**
  - **What it is:** A non-spendable status score driving the existing Bronze/Silver/Gold/Platinum tier system.
  - **How earned:** Logging a meal (+10), completing daily nutrition (+50), exercise (+25), uploading a report (+100), weekly goal (+200), helping community (+50).
  - **How used:** Determines lifetime tier (Bronze 0–1,000, Silver 1,000–5,000, Gold 5,000–15,000, Platinum 15,000+). Cannot be spent.
  - **Converts to HealthCoins:** No — but a user's Level (derived from Points) acts as an **earn multiplier** on HealthCoins (Bronze 1.0×, Silver 1.1×, Gold 1.25×, Platinum 1.5×). This is the only link: Points never become coins, but climbing tiers makes future coins worth more.
  - **Expires:** No — lifetime points never decay.
- **Referral Rewards — free premium time:**
  - **What it is:** Subscription credit, not a currency or a balance.
  - **How earned:** Referrer receives 1 month free premium; referee receives 2 weeks free premium upon qualified signup. (A separate coin bonus is layered on top of this premium grant — see the Earning Map §6/§8 — but the premium grant itself is unchanged.)
  - **How used:** Applied automatically as subscription time. Not transferable, not redeemable for coins or cash.
  - **Converts to HealthCoins:** No.
  - **Expires:** Granted as a fixed premium window; no carry-over balance.

**Quick reference:**

| Track       | Type                   | Spendable?                         | Expires?          | Converts to coins?                    |
| ----------- | ---------------------- | ---------------------------------- | ----------------- | ------------------------------------- |
| HealthCoins | Currency (money-equiv) | Yes (store; partial consults/labs) | Yes — 12 mo FIFO | n/a                                   |
| Points / XP | Status score           | No                                 | No                | No (Level gives earn multiplier only) |
| Referral    | Free premium time      | No                                 | Fixed window      | No                                    |

##### The HealthCoins Wallet

The Wallet is the single source of truth the user sees for their coin economy. It is server-authoritative — the client only ever renders state returned by the backend and never computes a balance locally. It surfaces the following fields:

- **Current (Available) Balance:** Spendable coins only, e.g. `1,250 HC`. Excludes pending and on-hold coins.
- **Value Equivalent:** The cash value of the available balance, shown inline next to the coin count using the `≈` symbol to signal an approximate display value, e.g. `1,250 HC ≈ $12.50` (with INR equivalent for India users, `≈ ₹1,037`). Computed live at the configured 100 HC = $1.00 rate.
- **On-Hold / Reserved:** Coins currently locked against open (placed-but-not-delivered) orders or open coin-payable consults/labs, e.g. `400 HC ($4.00)`. Not spendable until the hold is released or burned.
- **Pending:** Coins earned but not yet matured to available — purchase-earned cashback (held until the order's return window closes) and moderation-gated social earns (e.g. an unapproved community story), e.g. `150 HC`.
- **Lifetime Earned:** Cumulative coins ever credited to this account (never decremented), e.g. `8,940 HC`.
- **Lifetime Redeemed:** Cumulative coins ever burned at checkout, e.g. `3,200 HC`.
- **Lifetime Expired:** Cumulative coins ever expired unspent (breakage), e.g. `420 HC`.
- **Expiring Soon:** A forward-looking bucket showing coins approaching their 12-month expiry, with the earliest expiry date, e.g. `300 HC expiring on 2026-07-08`. Drives the 30-day and 7-day "expiring soon" alerts.

The Wallet also exposes a chronological **ledger** (earn, redeem, reserve, release, burn, expire, reverse, adjust, plus gift/donate/perk-redeem channels) so every coin movement is auditable by the user. All wallet figures (`Available`, `On-Hold`, `Pending`, `Lifetime Earned/Redeemed/Expired`, `Expiring Soon`) are consistent across the Wallet screen, the `GET /api/coins/wallet` response, and the checkout chips.

##### Conversion Rate & UI Display

- **Fixed rate:** 100 HC = $1.00 (1 HC = $0.01 ≈ ₹0.83). Admin-configurable; changes apply prospectively to display and future redemptions only, and never retroactively re-price already-earned coins.
- **Display convention:** Coin counts are always shown as whole HC with thousands separators, immediately followed by the cash equivalent using the `≈` symbol: `1,250 HC ≈ $12.50`. For India locale, INR is substituted or shown alongside: `1,250 HC ≈ ₹1,037`.
- **Rounding:** Cash equivalents are rounded to 2 decimals for display; internal ledger math is performed in integer coins to avoid drift. INR figures use the current admin-set FX rate and are clearly marked approximate.
- **At checkout:** The coin slider/field shows both the coins to be spent and the cash discount they produce in real time, e.g. "Apply 600 HC → −$6.00", bounded by the per-order cap (below).

##### Coin Lifecycle States

Every coin is tracked as a FIFO **lot** stamped with its `earned_at` and `expires_at` (= `earned_at` + 12 months). A coin moves through a defined state machine:

1. **Pending → Available:** Coins from actions that require confirmation — purchase cashback (which matures when the order's return window closes), the first-purchase bonus (matures on delivery + return-window close), and moderation-gated social earns — sit in **pending** with a `mature_at`/`clears_at` timestamp. On the maturation event they become **available** and spendable. Most engagement/habit/streak coins skip pending and credit directly as available.
2. **Available → Reserved (On-Hold):** When an order (or a coin-payable consult/lab) is placed using coins, the redeemed amount moves from available to **reserved**, pinned to specific FIFO lots. Reserved coins are deducted from spendable balance but are not yet burned, protecting against double-spend while the order is in flight.
3. **Reserved → Burned:** On the burn-trigger event (Product Store: **delivery confirmation**; consult: **consult marked completed**; lab: **sample collected / report delivered**), reserved coins are permanently **burned** and added to Lifetime Redeemed. This is the terminal "spent" state.
4. **Reserved → Available (Released / Reversed):** If the order is **cancelled before shipment** (or a consult/lab is cancelled before its burn-trigger), the hold is **released** and the coins return to available, **restoring their original `earned_at`/`expires_at` lots** (no expiry reset). On a **partial return**, a proportional share of the redeemed coins is **reversed** back to available against their original lots.
5. **Available/Pending → Expired:** Any coins still un-spent **12 months** after their earn date are **expired** (burned without value), oldest lots first. Expired coins reduce the current balance and increment Lifetime Expired, but do not reduce Lifetime Earned.

State summary: `pending → available → reserved → burned`, with branches `reserved → available (released/reversed)` and `available/pending → expired`. Burned and expired are terminal; released/reversed returns to the available pool.

**One expiry-on-re-credit rule (applies to release, partial reversal, and full return alike):** re-credited coins **always restore their original `earned_at`/`expires_at` lots — the expiry clock is never reset.** This prevents "expiry-laundering" (buy → redeem → return to win a fresh 12-month clock). The single exception is a goodwill case: if a lot's original expiry has **already passed** during fulfilment, the re-credit may be issued as a fresh 12-month lot, and that exception is gated behind an admin flag (`allow_expired_recredit_goodwill`, default off). Reservation does **not** pause a coin's expiry clock; see *Economic Guardrails* below.

##### Economic Guardrails (and why each exists)

- **Minimum redemption — 100 HC ($1.00) per order:** Prevents micro-redemptions that add transaction noise and clutter the ledger; keeps redemptions meaningful.
- **Per-order redemption cap — 30% of product subtotal (admin-configurable):** Margin protection. Guarantees the majority of every order is paid in cash, so coins can never zero out an order or push it below margin. Computed on **product subtotal only** (excludes tax and shipping, which are always cash).
- **Coins earned on the CASH portion only:** Anti-inflation. If coins were earned on the coin-paid portion, redeeming coins would mint new coins, creating a self-feeding inflation loop. Earning only on cash spend keeps the currency backed by real revenue. This rule applies uniformly to cashback, the first-purchase bonus, and (if enabled) any coin-payable consult/lab earn.
- **12-month expiry, FIFO burn:** Anti-hoarding and liability control. Rolling expiry caps the outstanding coin liability and keeps the currency circulating (use-it-or-lose-it drives purchases); FIFO ensures the oldest, soonest-to-expire coins are always spent or expired first, which is predictable and fair.
- **Reservation does not pause expiry:** A coin's expiry clock keeps running while it is reserved against an order. If a reserved coin passes its 12-month mark during the hold and the hold is later released, the released coin is **immediately expired** rather than returned spendable. (The only expiry-pause case is an admin freeze-for-cause on the whole wallet — see UX/Admin §6 — never an order hold.)
- **Hold-then-burn deduction model:** Prevents double-spending coins across concurrent orders and ensures coins are only permanently consumed once value is actually delivered, with clean release/reversal paths for cancellations and returns.
- **Subscriptions not payable by coins:** Coins may be earned as subscription bonuses but never spend down recurring-revenue invoices, protecting predictable subscription cash flow.
- **Single per-user liability ceiling:** Across all sources, a user's combined monthly credited HC is hard-bounded (see the Earning Map *Global Earning Limits*), and a global admin **Max-Outstanding** ceiling backstops total program liability.

##### Core Principles of the Coin Economy

- **Predictable:** A fixed, transparent rate (100 HC = $1.00) and visible expiry dates mean users always know what their coins are worth and when they must use them.
- **Abuse-resistant:** Cash-only earning, FIFO expiry, hold-based deduction, server-authoritative awarding with idempotency keys, and per-action/per-source caps remove the obvious exploits (inflation loops, double-spends, farm-and-hoard, expiry-laundering).
- **Margin-safe:** The 30% per-order cap and exclusion of subscriptions ensure coins are a controlled discount lever, never a path to unprofitable orders. At a fully-maxed order the total program give-back is bounded at ≈33.5% of subtotal (30% redeemed + 5% cashback on the remaining 70% cash = 3.5%), which sits below the Product Store gross-margin floor (see the Margin note in the Redemption spec).
- **Motivating:** Level-based earn multipliers (1.0× → 1.5×) and steady, meaningful accrual reward sustained healthy behavior and tie the existing status system directly into real spendable value, reinforcing the engagement-to-revenue loop.

#### Earning HealthCoins — Complete Earning Map

HealthCoins (HC, 🪙) are earned by genuine engagement, healthy behavior, milestones, social contribution, and commerce. **100 HC = $1.00 (≈ ₹83)**. **This Earning Map is the single source of truth for every base reward value and cap** — the `coin_earning_rules` seed data in the Data Model references these numbers; they are not redefined anywhere else. Every base reward shown below is the *pre-multiplier* amount; the user's Level applies an earn multiplier (Bronze 1.0× / Silver 1.1× / Gold 1.25× / Platinum 1.5×) — see *Level Earn Multipliers*. All caps and rewards are admin-configurable; the values below are the launch defaults. HealthCoins are credited to the wallet ledger with a 12-month rolling expiry from the credit date.

> **Note on relationship to Points (XP):** Earning an action's XP (status) and its HealthCoins (spendable value) are independent ledger writes triggered by the same event. Points never convert to HealthCoins and vice-versa. An action can grant both, only one, or neither.

##### 1. Onboarding & Setup (one-time per account)

These are high-value, one-shot grants designed to drive first-week activation. Each fires at most once per account lifetime unless noted. Onboarding grants count against the **onboarding liability bucket** (not the daily/monthly engagement cap), but every onboarding grant is subject to the same device/install/network fingerprint and velocity checks as referrals (see Anti-Fraud) to prevent multi-account farming.

| Action                                                                | Reward (HC) | Frequency      | Cap          | Anti-abuse note                                                           |
| --------------------------------------------------------------------- | ----------- | -------------- | ------------ | ------------------------------------------------------------------------- |
| Create account                                                        | 50          | Once / account | 50 lifetime  | Requires verified email OR phone before credit posts (held until verify). |
| Verify email                                                          | 25          | Once / account | 25 lifetime  | One credit per unique, non-disposable domain-validated email.             |
| Verify phone (OTP)                                                    | 25          | Once / account | 25 lifetime  | One credit per unique phone; disposable/VOIP numbers blocked.             |
| Complete health profile (age, sex, height, weight, goals, conditions) | 100         | Once / account | 100 lifetime | Requires all mandatory fields + plausibility checks (e.g. BMI 10–80).    |
| Set first goal (weight/maintenance/muscle)                            | 30          | Once / account | 30 lifetime  | Goal must persist 24h; instant set-and-delete does not credit.            |
| First food scan (photo)                                               | 50          | Once / account | 50 lifetime  | Must resolve to a recognized food item with non-zero macros.              |
| Enable push notifications                                             | 20          | Once / account | 20 lifetime  | Credited only on confirmed OS-level permission grant.                     |
| Connect a wearable / health source (Google Fit, Apple Health, Fitbit) | 75          | Once / account | 75 lifetime  | One credit per account regardless of number of sources connected.         |
| Complete app tutorial / interactive walkthrough                       | 40          | Once / account | 40 lifetime  | Credited only on reaching final tutorial step, not on skip.               |

**Onboarding total available: 415 HC ($4.15 ≈ ₹344).**

##### 2. Daily Engagement & Healthy Habits

The core habit loop. Rewards are intentionally small so the daily ceiling maps to real, sustainable engagement. All "per day" windows are evaluated in the user's local timezone, midnight-to-midnight.

| Action                                                         | Reward (HC) | Frequency                | Cap            | Anti-abuse note                                                                 |
| -------------------------------------------------------------- | ----------- | ------------------------ | -------------- | ------------------------------------------------------------------------------- |
| Daily login / check-in                                         | 5           | 1× / day                | 5/day, 150/mo  | One device session per user/day; concurrent multi-device logins dedup'd.        |
| Log a meal                                                     | 3           | Per meal, max 4 credited | 12/day         | Identical duplicate entries within 5 min are not credited.                      |
| Log food via photo scan                                        | 5           | Per scan, max 3 credited | 15/day         | Must be a distinct recognized item; same photo re-uploaded does not credit.     |
| Meet daily water goal                                          | 8           | 1× / day                | 8/day, 240/mo  | Requires goal-volume logged across ≥3 separate entries (not one bulk log).     |
| Complete daily nutrition 100% (cal + all macros within target) | 25          | 1× / day                | 25/day, 750/mo | Requires ≥3 logged meals that day; single-entry full-day macro dumps rejected. |
| Log weight                                                     | 5           | 1× / day                | 5/day, 35/wk   | Multiple same-day weigh-ins credit once; implausible jumps flagged.             |
| Hit daily step goal (default 8,000)                            | 10          | 1× / day                | 10/day, 300/mo | Steps must come from a connected wearable/phone sensor, not manual entry.       |
| Log sleep (≥4h recorded)                                      | 5           | 1× / day                | 5/day, 150/mo  | Wearable-sourced or manual with start/end; overlapping logs dedup'd.            |
| Stay within calorie target for the day                         | 15          | 1× / day                | 15/day, 450/mo | Requires the day to be "closed" with ≥3 meals logged; back-dating disabled.    |

**Practical daily habit ceiling ≈ 90–100 HC**, hard-bounded by the Global Earning Limits below.

##### 3. Streaks & Consistency (escalating bonuses)

Streak bonuses are paid *on top of* the daily habit rewards, granted the moment the milestone day completes. A streak breaks if the qualifying action is missed for a full local day; a single "streak freeze" token (earned via spin-the-wheel) may protect one missed day per 30 days. **Streak milestone awards count toward the Global monthly engagement cap (4,000 HC/mo)** like all other non-commerce engagement earnings — they are not exempt — and a single milestone credit is itself subject to the all-source daily hard ceiling (below).

###### Login / Check-in Streak

| Action               | Reward (HC) | Frequency         | Cap                 | Anti-abuse note                                                   |
| -------------------- | ----------- | ----------------- | ------------------- | ----------------------------------------------------------------- |
| 7-day login streak   | 50          | Each time reached | 1× per 7-day cycle | Streak counter uses server date; clock-tampering reverts the day. |
| 14-day login streak  | 120         | Each time reached | 1× per cycle       | Must include the 7-day checkpoint; no skipping tiers.             |
| 30-day login streak  | 300         | Each time reached | 1× / 30-day cycle  | Resets to day 0 after award; freeze token usage logged.           |
| 60-day login streak  | 700         | Each time reached | 1× / 60-day cycle  | Anomaly review for >55-day perfect streaks on new accounts.       |
| 100-day login streak | 1,500       | Each time reached | 1× / 100-day cycle | Manual fraud review trigger before crediting large milestone.     |

###### Logging Streak (≥3 meals logged/day)

| Action                | Reward (HC) | Frequency  | Cap         | Anti-abuse note                                                  |
| --------------------- | ----------- | ---------- | ----------- | ---------------------------------------------------------------- |
| 7-day logging streak  | 60          | Each cycle | 1× / cycle | Requires a "complete nutrition" qualifying day, not empty logs.  |
| 14-day logging streak | 140         | Each cycle | 1× / cycle | Duplicate/auto-copied meal plans don't count toward the day.     |
| 30-day logging streak | 350         | Each cycle | 1× / cycle | Sudden bulk back-fill of past days is excluded from streak math. |

###### Water Streak (daily water goal met)

| Action              | Reward (HC) | Frequency  | Cap         | Anti-abuse note                                   |
| ------------------- | ----------- | ---------- | ----------- | ------------------------------------------------- |
| 7-day water streak  | 40          | Each cycle | 1× / cycle | Inherits water-goal anti-abuse (≥3 entries/day). |
| 30-day water streak | 250         | Each cycle | 1× / cycle | One active water-streak track per account.        |

##### 4. Goals & Milestones

Outcome rewards tied to real health progress. These are the highest-value habit-adjacent grants and carry stricter validation. They count toward the Global monthly engagement cap.

| Action                                          | Reward (HC) | Frequency                          | Cap      | Anti-abuse note                                                         |
| ----------------------------------------------- | ----------- | ---------------------------------- | -------- | ----------------------------------------------------------------------- |
| Hit weekly goal                                 | 100         | 1× / week                         | 100/wk   | Weekly goal must have been set ≥5 days before the week closes.         |
| Weight milestone — each 1 kg toward goal       | 50          | Per verified kg, in goal direction | 200/mo   | Requires ≥2 weigh-ins spanning ≥7 days; reversals don't re-pay.       |
| Weight milestone — each 5 kg toward goal       | 300 (bonus) | Per 5 kg band                      | 600/mo   | Stacks on the 1 kg awards; only counted once per band crossed.          |
| Complete a diet-plan week (all 7 days adhered)  | 150         | Per plan-week                      | 600/mo   | Requires ≥80% logged adherence across the 7 days.                      |
| Deficiency corrected (retest returns normal)    | 500         | Per deficiency resolved            | 1,500/yr | Requires a "before" abnormal report + a later "normal" report on file.  |
| Complete a community challenge                  | 200         | Per challenge                      | 800/mo   | Must meet the challenge's verified completion criteria; one entry/user. |
| Finish a habit challenge (e.g. 21-day no-sugar) | 250         | Per challenge                      | 750/mo   | Self-reported steps spot-audited; reward held until challenge close.    |

##### 5. Health Tracking

Drives the lab-test / report-analysis funnel, which feeds the Product Store recommendations.

| Action                                             | Reward (HC) | Frequency               | Cap           | Anti-abuse note                                                          |
| -------------------------------------------------- | ----------- | ----------------------- | ------------- | ------------------------------------------------------------------------ |
| Upload a health report (parsed successfully)       | 100         | Per distinct report     | 300/mo        | OCR/parse must succeed; same report file hash credits once.              |
| Book a home sample collection (lab test)           | 150         | Per completed booking   | 450/mo        | Credited on sample-collected status, not on booking placed.              |
| Re-test after a recommendation                     | 200         | Per recommended re-test | 600/yr        | Must link to a prior flagged biomarker recommendation.                   |
| Sync Google Fit / Apple Health (daily active sync) | 5           | 1× / day               | 5/day, 150/mo | One sync credit/day regardless of source count; stale data not credited. |

##### 6. Social & Community

Growth and retention loop. Referral coin rewards are layered on top of the existing Referral program (referrer: 1 month free premium; referee: 2 weeks free premium) and do not replace it. The referral coin bonus is held in **Pending** until the referee demonstrates genuine activity, and is subject to device/payment-instrument/IP fingerprint checks (see Anti-Fraud).

| Action                                                            | Reward (HC)               | Frequency                 | Cap               | Anti-abuse note                                                         |
| ----------------------------------------------------------------- | ------------------------- | ------------------------- | ----------------- | ----------------------------------------------------------------------- |
| Successful referral signup (referee verifies + completes profile) | 200                       | Per valid referee         | 2,000/mo          | Self-referrals, device-fingerprint, and IP-cluster matches blocked.     |
| Referred friend's first purchase                                  | 300                       | Per referee's first order | 3,000/mo          | Credited after order delivered + return window closed (anti-wash).      |
| Post a success story (approved by moderation)                     | 150                       | Per approved post         | 450/mo            | One approved story per 30 days; held Pending until moderation approves. |
| Answer/help in support group (per upvoted answer, ≥3 upvotes)    | 20                        | Per qualifying answer     | 100/day, 1,000/mo | Upvotes from unique non-colluding accounts; vote-rings nullified.       |
| Share progress (external/social share with valid attribution)     | 10                        | 1× / day                 | 10/day, 150/mo    | Verified share callback required; repeat shares same day dedup'd.       |
| Win / place in a leaderboard or challenge (top 3)                 | 100/250/500 (3rd/2nd/1st) | Per challenge cycle       | Per cycle         | Final standings audited before payout; ties resolved by timestamp.      |

##### 7. Reviews & Content

| Action                                                     | Reward (HC) | Frequency             | Cap    | Anti-abuse note                                                           |
| ---------------------------------------------------------- | ----------- | --------------------- | ------ | ------------------------------------------------------------------------- |
| Verified product review (text, ≥20 words, purchased item) | 50          | Per purchased product | 250/mo | Only for delivered orders; one review per order-line; edits don't re-pay. |
| Photo product review (verified purchase + original photo)  | 75          | Per purchased product | 300/mo | EXIF/dup-image checks; stock or recycled photos rejected.                 |
| Complete a nutrition quiz                                  | 25          | Per distinct quiz     | 100/mo | Pass threshold ≥70%; same quiz re-takes don't re-pay.                    |
| Watch an expert education video (≥90% watched)            | 15          | Per distinct video    | 90/mo  | Watch-time validated server-side; scrubbing to end doesn't credit.        |
| Rate a consultation (post-consult feedback)                | 20          | Per completed consult | 100/mo | Only after a consult marked "completed"; one rating per consult.          |

##### 8. Commerce & Loyalty

The revenue-aligned earning surface. Per the economy rules, **coins are earned ONLY on the cash portion** of any purchase (never on the coin-paid portion) to prevent an inflation loop. **Purchase-earned coins (cashback and the first-purchase bonus) are credited as Pending and mature to Available only when the order's return window closes** (`clears_at` = delivery + return window, default 14 days); on a return or chargeback within the window they are clawed back per-order before they ever mature (see *Returns & Clawback*).

| Action                                                     | Reward (HC)                | Frequency               | Cap                                       | Anti-abuse note                                                                                                                           |
| ---------------------------------------------------------- | -------------------------- | ----------------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| First purchase bonus                                       | 200                        | Once / account          | 200 lifetime                              | Credited Pending after delivery; matures on return-window close. Forfeited if the first order is cancelled OR returned within the window. |
| Coin cashback on cash purchase                             | 5% of cash subtotal, in HC | Per order               | 1,000 HC / order, 5,000/mo                | Computed on cash portion only; reversed proportionally on returns/chargebacks.                                                            |
| Subscribe to Premium / Pro (new subscription)              | 500                        | Per new subscription    | 500 / subscription type                   | Subscriptions are NOT payable by coins — this is an earn-only bonus.                                                                     |
| Subscription renewal                                       | 150                        | Per renewal cycle       | 1× / billing cycle                       | Credited on successful renewal charge; chargebacks claw back the HC.                                                                      |
| Refer-and-they-buy (your referee places first order)       | 300                        | Per referee first order | Shares the 3,000/mo referral-purchase cap | Same anti-wash window as §6; not double-paid with that row.                                                                              |
| Birthday bonus                                             | 100                        | 1× / year              | 100/yr                                    | Birthdate locked after first set; changes don't re-trigger.                                                                               |
| Festival / seasonal campaign bonus (e.g. Diwali, New Year) | Variable (admin-set)       | Per active campaign     | Per-campaign cap                          | Campaign coins may carry a shorter custom expiry; flagged in ledger.                                                                      |

**First-order interaction:** the **first-purchase bonus (200 HC) and the 5% cashback stack** — a user's first order earns both. The 200 HC bonus counts against the **onboarding liability bucket** (not the commerce cashback monthly bucket), while the 5% cashback counts against the commerce cashback bucket (1,000 HC/order, 5,000 HC/month). The 200 HC bonus is forfeited if the first order is cancelled before delivery **or** fully returned within the return window.

##### 9. Surprise & Variable Rewards

Variable-ratio rewards to sustain engagement. All draws use a server-side capped random table so expected value stays within the liability budget. **Variable rewards are NOT inside the 250 HC/day habits-and-streaks cap** — they are governed separately by (a) the blended-EV soft control and (b) the **all-source daily hard ceiling** defined in *Global Earning Limits*, which binds total credited HC per user per day across ALL non-onboarding/non-commerce sources, variable rewards included.

| Action                                       | Reward (HC)                  | Frequency              | Cap                                                               | Anti-abuse note                                                                                                                                                                            |
| -------------------------------------------- | ---------------------------- | ---------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Daily spin-the-wheel                         | 1–50 (weighted; EV ≈ 8)    | 1× / day              | 1 spin/day                                                        | Spin requires an active check-in that day; outcome server-determined.                                                                                                                      |
| Scratch card (unlocked by a milestone)       | 10–100 (weighted; EV ≈ 25) | Per milestone unlock   | Tied to milestone frequency                                       | One scratch per earned card; cards expire 7 days after unlock.                                                                                                                             |
| Surprise drop (random eligible-user grant)   | 25–250 (admin-set)          | Ad hoc                 | Per-drop budget cap (rolls up into the monthly liability ceiling) | Eligibility server-selected; non-claimable, non-transferable.                                                                                                                              |
| Limited-time multiplier ("2× Coin Weekend") | Multiplies base earnings ×2 | During campaign window | Applies under the 250 HC/day habits-and-streaks cap               | Multiplier applies to base earnings*before* the Level multiplier; both stack, and the 250 HC/day habits-and-streaks cap still binds (the 2× cannot push habit/streak earnings past it). |

---

##### Level Earn Multipliers

A user's Level (from the existing Points/XP tier system) acts as a permanent multiplier on **base** HealthCoin earnings. It is applied to engagement, habit, streak, milestone, social, content, and commerce-cashback base rewards. It does **not** apply to fixed campaign grants, variable-reward draws (spin/scratch/drops), or referral flat bonuses unless an admin enables it per-campaign.

| Tier     | Lifetime Points (XP) | Earn Multiplier |
| -------- | -------------------- | --------------- |
| Bronze   | 0 – 1,000           | 1.0×           |
| Silver   | 1,000 – 5,000       | 1.1×           |
| Gold     | 5,000 – 15,000      | 1.25×          |
| Platinum | 15,000+              | 1.5×           |

**Order of operations:** `final_HC = round( base_HC × campaign_multiplier × level_multiplier )`, then checked against remaining daily/monthly caps before crediting. Rounding is half-up to the nearest whole HC. Multipliers never change the cap definitions (caps are evaluated post-multiplier).

**Worked example — completing daily nutrition 100% (base 25 HC):**

- Bronze: 25 × 1.0 = **25 HC** ($0.25 ≈ ₹20.75)
- Silver: 25 × 1.1 = 27.5 → **28 HC** ($0.28 ≈ ₹23.24)
- Gold: 25 × 1.25 = 31.25 → **31 HC** ($0.31 ≈ ₹25.73)
- Platinum: 25 × 1.5 = 37.5 → **38 HC** ($0.38 ≈ ₹31.54)
- Platinum during a 2× Coin Weekend: 25 × 2 × 1.5 = **75 HC** ($0.75 ≈ ₹62.25), still subject to the 250 HC/day habits-and-streaks cap.

##### Global Earning Limits

To bound the company's outstanding coin liability and keep coins mapped to real engagement, the following ceilings apply. Each global cap covers an explicitly named set of buckets so there is no overlap ambiguity:

- **Habits-and-streaks daily cap — 250 HC/day:** covers **daily engagement + streaks + social + content** base earnings (post-Level-multiplier). Excess qualifying actions still log XP/progress but credit no further HC that day. Onboarding grants, commerce cashback, and variable rewards are **outside** this cap.
- **All-source daily hard ceiling — 300 HC/day:** a single hard ceiling on **total HC credited per user per day across ALL non-onboarding, non-commerce sources**, including habits, streaks, social, content, AND variable rewards (spin/scratch/surprise drops) and any 2× campaign uplift. Nothing in the engagement/variable space can push a user above this ceiling in a day. (Onboarding one-time grants and commerce cashback are tracked in their own buckets and are not counted against this ceiling.)
- **Global monthly engagement cap — 4,000 HC/month:** from non-commerce, non-onboarding sources combined (habits + streaks + milestones + social + content + variable rewards).
- **Commerce cashback cap — 1,000 HC/order and 5,000 HC/month:** separate bucket (see §8). Per-order × max plausible orders is bounded so it cannot exceed the monthly figure.
- **Referral earning cap — 5,000 HC/month:** combined across referral-signup and referee-purchase rows.
- **Per-account lifetime onboarding grants — 415 HC (§1):** one-time, not subject to the daily/monthly engagement caps.
- **Variable-reward EV budget:** spin/scratch/drop expected value is centrally rate-limited so the blended daily EV per user stays ≤ 35 HC; this is a soft average that sits *underneath* the hard 300 HC/day all-source ceiling, which is the true per-user bound.
- **Combined per-user monthly maximum:** engagement (4,000) + commerce cashback (5,000) + referral (5,000) = **14,000 HC/month ($140)**, plus the one-time 415 HC onboarding. Because variable rewards are counted inside the engagement bucket and hard-bounded by the 300 HC/day all-source ceiling, the true per-user monthly maximum cannot exceed this combined figure. The global admin **Max-Outstanding** ceiling (UX/Admin §5) is the program-wide backstop.
- **Reconciliation deficit (negative-balance protection):** clawbacks (chargebacks, fraud reversals, post-credit moderation removals) may drive a wallet to zero but never below. Any residual that would dip below zero is recorded as a `reconciliation_deficit` (a non-displayed owed amount), which nets against future earnings and **blocks redemption while > 0**. The user-visible balance always floors at 0.
- **Expiry interaction:** all credited coins, regardless of source, inherit the standard 12-month rolling expiry (FIFO burn) unless a campaign sets a shorter expiry flagged in the ledger.

##### Worked Example: A Week in the Life

*Priya is a **Silver** user (1.1× multiplier) in her second month. A realistic, non-maxed week:*

| Day | Activities                                                                                                        | Base HC                 | After 1.1×   |
| --- | ----------------------------------------------------------------------------------------------------------------- | ----------------------- | ------------- |
| Mon | Login 5, 3 meals (9), water goal 8, daily nutrition 25, steps 10, sleep 5                                         | 62                      | 68            |
| Tue | Login 5, photo scan ×2 (10), 3 meals (9), water 8, steps 10                                                      | 42                      | 46            |
| Wed | Login 5, daily nutrition 25, water 8, weight log 5, steps 10, sleep 5                                             | 58                      | 64            |
| Thu | Login 5, 4 meals (12), water 8, steps 10 + nutrition quiz 25                                                      | 60                      | 66            |
| Fri | Login 5, daily nutrition 25, water 8, steps 10,**7-day login streak +50**, **7-day water streak +40** | 138                     | 152           |
| Sat | Login 5, 3 meals (9), steps 10, spin-the-wheel (won 15),**2× Coin Weekend** on base habits                 | (24 base ×2) + 15 spin | 53 + 15 ≈ 68 |
| Sun | Login 5, daily nutrition 25, water 8, weekly goal hit**+100**, posted approved success story **+150** | 288                     | 317           |

**Approximate week total: ≈ 781 HC ≈ $7.81 (≈ ₹648).** Each day stays comfortably under the 300 HC/day all-source ceiling.

At checkout this lets Priya cover up to 30% of a product subtotal — e.g. on a $20 supplement order she could redeem up to **600 HC ($6.00 ≈ ₹498)** and pay the remaining $14.00 by card, earning 5% cashback (70 HC) on that cash portion. A typical engaged but non-maximizing user lands in the **600–900 HC/week** range; the Global Earning Limits cap a hyper-active user well before runaway liability accrues.

#### Redeeming HealthCoins — Amount + Coin Checkout

HealthCoins become spendable value at the Product Store through the **Amount + Coin** hybrid payment model. Instead of an all-or-nothing coupon, the user splits a single order across two tenders — a **cash/card amount** and a **coin-redeemed discount** — which always sum to the order total:

```
order_total      = cash_card_amount + coin_redeemed_value + shipping + tax
coin_redeemed_value = redeemed_coins / 100        (since 100 HC = $1.00)
```

Shipping and tax are **always cash** and are never reduced by coins.

##### The Hybrid Payment Concept

- **Two tenders, one order:** Every Amount + Coin order carries a `cash_amount` and a `coins_redeemed` field. The coin portion is treated as an instant discount on the payable amount, not as a separate transaction the payment gateway sees.
- **Conversion:** Coins convert at the fixed rate **100 HC = $1.00 (1 HC = $0.01 ≈ ₹0.83)**. Admin-configurable, but the rate at the moment of order placement is frozen onto the order record so later rate changes never retro-alter a placed order.
- **Discount, not gateway charge:** The gateway only ever charges the `cash_amount` (plus shipping and tax). The coin value is reconciled internally against the user's wallet (reserve → burn), keeping settlement and refunds clean.

**Worked example — $50 product subtotal order:**

1. Product subtotal = **$50.00** (≈ ₹4,150).
2. User holds **3,000 HC** and drags the slider toward max.
3. Per-order cap = 30% of subtotal = **$15.00 = 1,500 HC**. Even though the user owns 3,000 HC, only **1,500 HC** can apply.
4. Coin value applied = **$15.00**; cash/card payable on the product subtotal = **$50.00 − $15.00 = $35.00** (≈ ₹2,905), plus shipping and tax in cash.
5. User pays **$35.00 (+ shipping + tax) by card + 1,500 HC**. The remaining **1,500 HC** stay in the wallet.
6. Coins are earned only on the **$35.00 cash portion** of the subtotal (see Earning §8), never on the $15.00 coin-paid portion — this prevents an earn→redeem→earn inflation loop. Cashback on this order = 5% × $35.00 = **175 HC** (credited Pending, matures when the return window closes).

##### Redemption Rules (in context)

- **Minimum redemption:** **100 HC ($1.00)** per order. The slider snaps to 0 or ≥100 HC; values between 1–99 HC cannot be applied.
- **Per-order cap:** at most **30% of the product subtotal** may be paid with HealthCoins (margin protection, admin-configurable). The cap is computed on the **product subtotal** — i.e., after item-level coupons but **before shipping and taxes** — so coins never erode shipping/tax recovery.
- **FIFO burn:** redemption always consumes the **oldest-earned coins first**. This minimizes the chance that soon-to-expire coins are wasted and keeps the 12-month rolling expiry deterministic.
- **Earn only on cash:** base coin cashback for the order is calculated on `cash_amount` (the cash portion of the product subtotal) only.
- **Dead-band guard (minimum vs cap):** if `floor(0.30 × eligible_subtotal × 100) < 100 HC` (i.e. eligible subtotal < ≈ $3.33), the cap is below the 100 HC minimum and the coin redemption control is **hidden/disabled** — there is no valid redemption amount, so no dead band is presented to the user.
- **What coins can pay for:**
  - **Product Store orders:** always eligible.
  - **Consultations & lab tests:** partially eligible, gated by an **admin toggle** (`coins_payable_consults`, `coins_payable_labs`); when on, the same 30% cap and 100 HC minimum apply to the service subtotal. See *Consults & Labs Coin Lifecycle* below for the burn/refund rules.
  - **Subscriptions/premium plans:** **NOT payable by coins** — subscriptions can only *grant* coins as a bonus, never be bought with them.

##### Coin Redemption Slider (Checkout UX)

The redemption control appears in the **Payment** step of checkout, directly above the tender selector, only when the user's available balance ≥ 100 HC, the order contains coin-eligible items, AND `floor(0.30 × eligible_subtotal × 100) ≥ 100 HC`.

- **Header:** "Pay with HealthCoins 🪙 — Balance: 2,850 HC available" (reserved/pending/expired coins excluded from "available").
- **Slider track:** ranges from **0** to the **applicable maximum**, computed by the single canonical formula:

```
max_redeemable_HC = floor( min( available_balance_HC,
                                 eligible_subtotal_usd × cap_fraction × HC_per_usd ) )
   where cap_fraction = cap_percent / 100 = 0.30
         HC_per_usd   = 100
```

  The track is hard-stopped at this maximum; the user physically cannot drag past it. (Example: eligible subtotal $40 → `floor(min(balance, 40 × 0.30 × 100)) = floor(min(balance, 1,200)) = 1,200 HC` when balance ≥ 1,200.)

- **Live readout (recomputes on every drag tick):**
  - **Coins applied:** e.g. "1,500 HC"
  - **Discount:** "−$15.00 (≈ ₹1,245)"
  - **Cash/card payable:** "$35.00 (≈ ₹2,905)" (excludes shipping/tax, shown separately and always cash)
- **"Use Max" button:** snaps the slider to the applicable maximum in one tap.
- **Cap explainer:** when the cap rather than the balance is the limiting factor, a helper line shows: "Capped at 30% of items ($15.00). You have 3,000 HC; 1,500 HC max applies to this order." When the **balance** is the limiting factor, it instead reads: "Using your full available balance."
- **Minimum guard:** dragging into the 1–99 HC band displays "Minimum 100 HC to redeem" and the Apply control stays disabled until ≥100 HC or 0.
- **Expiry nudge:** if any coins within the applied amount expire in ≤30 days, an inline note appears: "Includes 600 HC expiring in 12 days — applied first." This reinforces FIFO and nudges redemption of at-risk coins.

##### Checkout Flow with Coins (step-by-step)

1. **Cart → Checkout:** user reviews cart; product subtotal, shipping, and tax are computed. Eligible-for-coins subtotal is flagged.
2. **Address & shipping:** user confirms delivery details; shipping/tax finalize the order total.
3. **Coin slider appears:** if balance ≥ 100 HC, eligible items exist, and `floor(0.30 × eligible_subtotal × 100) ≥ 100 HC`, the Coin Redemption Slider renders with max pre-computed via the canonical formula.
4. **Apply coins:** user drags the slider or taps **Use Max**. The UI live-recomputes coins applied, discount, and cash payable.
5. **Review split:** order summary shows two product-subtotal lines — "Card: $35.00" and "HealthCoins: 1,500 HC (−$15.00)" — plus shipping and tax (always cash).
6. **Place order:** on tap, the backend **atomically validates** the balance and cap, then **reserves (holds)** the 1,500 HC. The user's available balance immediately drops by 1,500 HC and a "Reserved: 1,500 HC" line shows in the wallet.
7. **Payment authorization:** the gateway is charged only the **cash_amount ($35.00 + shipping + tax)**. The reserved coins are *not* burned yet.
8. **Payment result:**
   - **Success →** order moves to *Confirmed*; reservation persists as a hold tied to the order.
   - **Failure/timeout →** the coin hold is **auto-released** back to available balance (see Edge Cases), and the user is returned to the payment step.
9. **Confirmation screen:** shows "Paid: $35.00 + 1,500 HC 🪙", the frozen conversion rate, and a note that coins finalize on delivery.
10. **Fulfilment → Delivery:** on **delivery confirmation**, the held 1,500 HC are permanently **burned** and the order's coin ledger entry flips from `RESERVED` to `BURNED`. A wallet event records "1,500 HC redeemed — Order #…". Cashback on the cash portion (credited Pending at order time) matures to Available when the return window closes.

##### Deduction / Hold Lifecycle

Redeemed coins move through a strict state machine tied to order events:

- **RESERVED (on order placement):** coins are debited from *available* balance into a *reserved* bucket. The FIFO lots that back the reservation are pinned (recorded by `lot_id`) so the exact coins — and their original earn/expiry dates — are tracked through the hold.
- **BURNED (on delivery confirmation):** the reserved coins are permanently removed; the backing lots are decremented. This is the only state in which coins truly leave the economy. Increments `lifetime_redeemed`.
- **RELEASED (on pre-shipment cancellation or payment failure):** the entire hold returns to available balance, **restoring the original lots with their original `earned_at`/`expires_at`** (a released coin does not get a fresh 12-month clock).
- **PROPORTIONAL REVERSAL (on partial return/refund after delivery):** the share of redeemed coins attributable to the returned items is **re-credited** to the wallet against their **original lots and expiry dates**; the rest stays burned.

**One expiry-on-re-credit rule (identical across release, partial reversal, and full return):** re-credited coins **always restore their original `earned_at`/`expires_at` lots — never a fresh 12-month clock** (anti-expiry-laundering). The sole exception: if a lot's original expiry has **already passed** during fulfilment, the re-credit may be issued as a fresh 12-month lot only when the admin goodwill flag `allow_expired_recredit_goodwill` is enabled (default off). This wording is mirrored verbatim in the Overview lifecycle, the Data Model `release`/`reverse` semantics, and UX/Admin §6.

**Reservation/burn balance display:** the wallet shows **Available**, **On-Hold (Reserved)**, and **Lifetime Redeemed (burned)**. Reserved coins cannot be spent on another order.

**Worked example — partial return reversal (with cashback clawback and tax/shipping):**

- Original order: product subtotal **$50.00**, paid **$35.00 card + 1,500 HC** ($15.00 coin value), plus $6.00 shipping + $4.20 tax (cash). Cashback originally earned on the cash portion = 5% × $35.00 = **175 HC** (still Pending, within return window).
- User returns one item worth **$20.00** of the product subtotal after delivery.
- **Coins re-credited (redemption reversal):** `1,500 HC × ($20.00 / $50.00)` = **600 HC**, re-credited to the wallet against their **original lots/expiry**. **900 HC remain burned** against the kept items.
- **Cash refunded:** `$35.00 × ($20.00 / $50.00)` = **$14.00** refunded to the original card.
- **Tax on the returned item refunded:** the tax collected attributable to the returned line is refunded to the card alongside the cash (e.g. proportional `$4.20 × ($20.00/$50.00) = $1.68`). **Shipping is refunded only if the entire order is returned** (per the standard store returns policy); on a partial return, shipping is not refunded.
- **Cashback clawback:** the cashback HC earned on the **returned cash portion** is clawed back proportionally = `cash_returned × cashback_rate × multiplier_as_originally_applied` = `$14.00 × 5% × 1.0` = **70 HC** (here 14.00 × 5 = 70 HC). Because the original 175 HC cashback was still Pending, the clawback simply reduces the Pending lot to **105 HC**.
- **Order of operations on return:** (1) compute returned-line share; (2) reverse the proportional **redeemed** coins back to original lots; (3) refund the proportional **cash + tax** to the card; (4) **claw back** the proportional **cashback** HC. If the cashback HC had **already matured and been spent** (driving available below the clawback), the residual is recorded as a `reconciliation_deficit` (non-displayed, nets against future earns, blocks redemption while > 0 — UX/Admin §4/§6).
- **Value-conservation invariant:** for every returned line, `cash_refund + tax_refund + coin_refund_value ≤ amount actually collected for that line (including its tax)` — no value is ever created by a return. Coin reversals round **down** to the nearest whole HC.

##### Coin Expiry Handling at Redemption

- **Oldest-first consumption:** redemption draws from the earliest-earned lots, so coins closest to their 12-month expiry are spent before newer ones.
- **Reservation does NOT pause expiry:** a coin's expiry clock keeps running while it is RESERVED for an order. A reserved coin can pass its 12-month mark during the hold.
- **Release after the original expiry date:** if a hold is RELEASED (cancellation/payment failure) *after* the coins' original expiry date has passed, the released coins are **immediately expired** rather than returned spendable, with a wallet note: "120 HC released but expired during hold." (The user is never charged cash for these — the order simply re-prices to full cash if they retry.)
- **Reversal / full return after the original expiry:** the proportional re-credit restores the original (now-passed) lots, which are then immediately expired — unless the admin goodwill flag `allow_expired_recredit_goodwill` is on, in which case a fresh 12-month lot is issued. This is the single goodwill exception described above; it is never the default.

##### Consults & Labs Coin Lifecycle (when admin toggle on)

Coin-payable consultations and lab tests follow the same reserve → burn → release → reverse machine as orders, with service-specific trigger events. Because these are non-order entities, they are recorded with `source = consult | lab` and `source_id = <booking_id>` on the redemption/ledger rows (the redemption record supports non-order sources; see Data Model).

- **Reserve:** held at booking, identical to order placement (atomic balance + 30% cap check, 100 HC minimum, FIFO lots pinned).
- **Burn trigger — Consultation:** held coins **burn when the consult is marked completed**. (Not at booking, not at consult start.)
- **Burn trigger — Lab test:** held coins **burn when the sample is collected / report delivered** (whichever the admin configures as the completion event; default sample-collected).
- **Cancellation before the burn trigger:** the hold is **released** in full to the wallet (original lots/expiry preserved), exactly like a pre-shipment order cancellation.
- **No-show policy:** for a user no-show on a coin-paid consult, the company's standard no-show fee policy governs the **cash** portion; the **coin** portion is treated per the same policy as the cash portion — i.e. if the no-show fee is fully retained, the reserved coins **burn** (user bears the loss); if the booking is waived/rescheduled, the hold is **released**. The applied no-show rule is recorded on the redemption row and surfaced in the user's ledger.
- **Refund on provider-side cancellation:** if the provider cancels, the hold is released in full (and any cash refunded), no coin loss to the user.

##### Edge Cases

- **Insufficient balance:** if available balance < requested redemption at place-order time (e.g., another order reserved coins seconds earlier), the order is rejected with "HealthCoins balance changed — only 900 HC available." The slider re-clamps to the new max and the user re-confirms.
- **Concurrent orders reserving the same coins:** reservations use a **row-locked, atomic debit** on the available balance plus an optimistic `version` check on the wallet. Two simultaneous place-order calls cannot both reserve the same coins; the second to commit fails the balance check and re-prices.
- **Coins expiring mid-checkout:** if a coin lot crosses its expiry between slider apply and place-order, the place-order validation recomputes the available balance; expired coins drop out, the max re-clamps, and the user sees a brief "Some coins expired — redemption updated to 1,400 HC" prompt before re-confirming.
- **Payment fails after reserve:** the hold is **auto-released** (RESERVED → RELEASED) within the same transaction scope as the failed authorization; no coins are stranded. A background sweeper also releases any hold whose order has no successful payment within **30 minutes** of placement. (For consults/labs the same 30-minute payment-failure sweeper applies to the booking hold.)
- **Refund routing — cash vs coin re-credit:** cash portions (and the proportional tax) always refund to the **original payment method**; coin portions **re-credit to the wallet** against original lots (never paid out as cash, since coins are non-cashable). A full pre-delivery cancellation releases 100% of held coins; a post-delivery full return re-credits 100% of burned coins to their original lots and **claws back 100% of the cashback** earned on the order's cash portion (subject to the goodwill expiry exception above).
- **Cashback clawback on any return/chargeback (operative rule):** on **any** return (partial or full) or a chargeback on the cash portion, in addition to re-crediting redeemed coins, the system **proportionally claws back the cashback HC earned on the returned cash portion** (`cash_returned × cashback_rate × level/campaign multiplier as originally applied`). If those cashback HC are still Pending, the Pending lot is reduced; if already matured and spent, the shortfall becomes a `reconciliation_deficit`. This closes the "keep the cashback after returning the item" money-leak.
- **Chargeback after burn (cash charged back post-delivery):** if a user redeems coins, takes delivery (coins already burned), then charges back the cash portion, the case is routed to **Finance manual review** rather than auto-re-crediting; the already-burned coins are not auto-restored, and any earn from that order's cash portion is reversed.
- **Zero-coin orders:** users with < 100 HC, or who set the slider to 0, simply pay 100% cash; the coin section collapses and the order proceeds as a standard purchase.
- **Eligibility mix:** if a cart contains both coin-eligible and ineligible line items, the 30% cap is computed only on the **eligible subtotal**, and the slider max reflects that reduced base; the dead-band guard above applies to the eligible subtotal.

##### Other Redemption Avenues (toggleable)

Beyond Product Store orders, coins may be redeemed through the following channels, each independently enabled by an admin toggle. All respect FIFO lot consumption and never earn coins back.

- **Partial pay for a consultation:** apply HealthCoins to an expert-consult fee (e.g., a $30 / ≈ ₹2,490 dietitian session), capped at 30% (≤ 900 HC) when `coins_payable_consults` is on. Lifecycle per *Consults & Labs* above.
- **Partial pay for a lab test:** apply coins to a lab/diagnostic booking under the same 30% cap and 100 HC minimum when `coins_payable_labs` is on. Lifecycle per *Consults & Labs* above.
- **In-app perks (catalog-priced):** redeem fixed coin amounts for digital unlocks. These **burn immediately on redemption** (no delivery hold), are recorded as `perk_redeem` transactions against a perk catalog, and are non-reversible once delivered:
  - **Unlock a premium health-report analysis:** 500 HC ($5.00 / ≈ ₹415).
  - **Extra AI-generated meal plan:** 300 HC ($3.00 / ≈ ₹249).
  - **One expedited photo-scan re-analysis:** 150 HC ($1.50 / ≈ ₹124).
- **Donate coins:** convert a chosen amount of HealthCoins into a charitable contribution (platform matches at the fixed rate to a partner nutrition cause). Donations **burn immediately** and are **final** — no reversal. Recorded as a `donate` transaction.
- **Gift / transfer to a family-profile member:** send coins to a linked family profile (e.g., Raj gifts 1,000 HC to Priya). Gifting is intra-account between linked profiles only, capped at **2,000 HC per 30-day rolling window** (tracked by a rolling counter, see Data Model), and gifted coins **carry their original `earned_at`/`expires_at`** (no expiry reset) to prevent farming. Recorded as paired `gift_out` (sender) / `gift_in` (recipient) transactions. **Family-profile linking, onboarding grants, and gifting are all subject to the same device/install/IP fingerprint and velocity checks as referrals** to prevent sock-puppet pooling (see Anti-Fraud).

#### HealthCoins Data Model & API

HealthCoins (HC, 🪙) are persisted in a dedicated wallet-plus-ledger structure kept separate from the existing Points/XP tables. Points measure status and live in their own `user_points` structures; HealthCoins are a money-equivalent and are modeled here as an append-only ledger with a derived, cached balance. The fixed economic constants apply throughout: `100 HC = $1.00` (1 HC = $0.01 ≈ ₹0.83, admin-configurable via `currency_rate`). **All concrete reward/cap values live solely in the `coin_earning_rules` seed data, which mirrors the Earning Map (the single source of truth); they are not re-listed here.**

##### New Tables

`coin_wallets` — exactly one row per user. Balance fields are a cache derived from `coin_transactions`; the ledger is the source of truth and the wallet can be rebuilt from it.

```
coin_wallets
- wallet_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, UNIQUE, one wallet per user)
- balance (bigint, available HC, >= 0; spendable now; excludes reserved & pending)
- reserved_balance (bigint, HC on hold for open orders/consults/labs, >= 0)
- pending_balance (bigint, HC earned but not yet matured to available, >= 0)
- reconciliation_deficit (bigint, >= 0; owed amount from clawbacks exceeding available;
          nets against future earns; blocks redemption while > 0; never displayed as negative)
- lifetime_earned (bigint, cumulative HC ever credited)
- lifetime_redeemed (bigint, cumulative HC ever burned via redemption)
- lifetime_expired (bigint, cumulative HC ever expired)
- gift_out_window_total (bigint, rolling 30-day HC gifted out; for the 2,000 HC/30d cap)
- gift_window_started_at (timestamp, anchor for the rolling 30-day gift window)
- currency_rate (decimal(10,4), HC per 1.00 USD, default 100.0000; admin-configurable)
- status (enum: active|frozen, default active; frozen blocks earn+redeem during dispute/fraud)
- freeze_started_at (timestamp, nullable; set when frozen-for-cause; drives expiry-pause)
- version (int, optimistic-lock token, incremented on every mutation)
- last_recompute_at (timestamp, last full ledger reconciliation)
- created_at (timestamp)
- updated_at (timestamp)
```

`coin_transactions` — immutable, append-only ledger. Every coin movement is one row; rows are never updated or deleted (corrections are made by writing a compensating `reverse`/`adjust` row). `balance_after` snapshots the available balance immediately after the row is applied. The `coin_wallets` balances are the cached projection of this ledger.

```
coin_transactions
- txn_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- wallet_id (uuid, FK -> coin_wallets.wallet_id)
- type (enum: earn|redeem|reserve|release|burn|expire|reverse|adjust
        |gift_out|gift_in|donate|perk_redeem)
- amount (bigint, signed; effect depends on (type,status) per the sign/balance table below)
- balance_after (bigint, available balance snapshot after this row)
- source (enum: earning_rule|order|consult|lab|perk|gift|donation|admin|campaign|referral|system)
- source_id (bigint/uuid; FK to earning_rule_id | order_id | consult_id | lab_id |
          perk_id | gift recipient/sender wallet_id | donation_id | campaign_id | admin_user_id)
- reference_id (uuid; links related rows: reserve<->release/burn, earn<->expire,
          txn<->reverse, gift_out<->gift_in)
- idempotency_key (varchar(80), UNIQUE nullable; dedupes event-driven earns/redeems)
- status (enum: pending|posted|reserved|settled|reversed|expired, default posted)
- mature_at (timestamp, nullable; when a pending earn becomes available — e.g. return-window close)
- clears_at (timestamp, nullable; alias used for order-cashback maturation = delivery + return window)
- description (varchar(255), human-readable note for the user ledger view)
- earned_at (timestamp, when the underlying HC were earned; copied onto burns/expiry for FIFO)
- expires_at (timestamp, earned_at + 12 months; null for non-expiring system rows)
- created_at (timestamp, immutable, indexed)
```

**Sign & balance-field convention by `(type, status)`** — defines exactly which balance field each row moves, so reconciliation is unambiguous:

- **earn (status=posted):** `+amount` to `balance`; `expires_at = earned_at + 12mo`; increments `lifetime_earned`.
- **earn (status=pending):** `+amount` to `pending_balance` (NOT `balance`); carries `mature_at`/`clears_at`. On maturation a follow-up transition moves the amount from `pending_balance` to `balance` (no new earn credit; reference-linked).
- **reserve (status=reserved):** `−amount` from `balance`, `+amount` to `reserved_balance`. Placed at order/consult/lab booking time.
- **release (status=posted):** `+amount` to `balance`, `−amount` from `reserved_balance` (pre-ship cancel / payment-failure / partial-return reversal). Restores original `earned_at`/`expires_at` lots.
- **burn (status=settled):** `−amount` from `reserved_balance` only (NOT from `balance` — `balance` was already debited at reserve, so burn must never touch `balance` to avoid double-counting). Increments `lifetime_redeemed`. Fires on delivery / consult-completed / sample-collected.
- **expire (status=expired):** `−amount` from `balance` (12-month rolling, FIFO). Increments `lifetime_expired`.
- **reverse (status=reversed):** offsetting row that nullifies a prior row (`reference_id` → original `txn_id`); used for chargebacks / clawbacks / error correction. Sign mirrors the original.
- **adjust:** admin manual credit (`+balance`) or debit (`−balance`) with mandatory `description` and `source=admin`. A debit exceeding `balance` writes the residual to `reconciliation_deficit`.
- **gift_out (status=posted):** `−amount` from sender `balance`; consumes sender's FIFO lots; increments `gift_out_window_total`.
- **gift_in (status=posted):** `+amount` to recipient `balance`, **carrying the sender's original `earned_at`/`expires_at`** (no expiry reset).
- **donate (status=settled):** `−amount` from `balance`, immediate burn, final.
- **perk_redeem (status=settled):** `−amount` from `balance`, immediate burn (no reservation hold).

**Explicit reconciliation invariants** (the cached wallet fields must always equal these sums over the ledger; replaces any prior "posted/settled/active" wording — those statuses do not all exist):

```
balance            = SUM(amount) over rows whose (type,status) move 'balance':
                       +earn(posted), -reserve, +release, -expire,
                       +gift_in, -gift_out, -donate, -perk_redeem, ±adjust, ±reverse(on balance)
reserved_balance   = SUM: +reserve(reserved) -release -burn(settled)
pending_balance    = SUM: +earn(pending) - (matured amounts moved to balance) - (pending clawbacks)
lifetime_earned    += each earn at credit time
lifetime_redeemed  += each burn (settled)
lifetime_expired   += each expire
```

Note: a `burn` debits `reserved_balance` only, because `reserve` already removed the coins from `balance`. `available = balance` (pending and reserved are separate fields and never counted as spendable).

**FIFO note:** earns are consumed oldest-`earned_at`-first for redemption burns, gifts, donations, perks, and expiry, so `redeem`/`burn`/`gift_out`/`expire` rows carry the `earned_at` of the lot they draw from. A single redemption spanning multiple lots produces multiple ledger rows sharing one `reference_id`.

`coin_earning_rules` — the catalog of "Ways to Earn." Defines base rewards, frequency caps, and whether the Level multiplier applies. **Seed values are loaded directly from the Earning Map (single source of truth) — see the per-category tables in *Earning HealthCoins*; reward/cap numbers are NOT duplicated here.**

```
coin_earning_rules
- rule_id (bigint, PK)
- code (varchar(50), UNIQUE; e.g. daily_login, log_meal, complete_daily_nutrition,
        log_step_goal, upload_report, weekly_goal, help_community, profile_complete,
        first_purchase, purchase_cashback, write_review, photo_review, share_social,
        login_streak_7, login_streak_30, logging_streak_30, ...)
- category (enum: onboarding|engagement|habit|streak|milestone|health|social|content|commerce|variable)
- action (varchar(80), event name emitted by the app that triggers the rule)
- base_reward (int, base HC before multiplier; value sourced from Earning Map)
- reward_type (enum: fixed|percent_of_cash; percent used for purchase cashback)
- percent_value (decimal(5,2), nullable; e.g. 5.00 = 5% of cash portion, per Earning Map §8)
- frequency (enum: once|once_per_day|once_per_event|once_per_week|unlimited)
- per_user_cap_period (enum: day|week|month|year|lifetime|none)
- cap_value (int, max HC awardable per period per user via this rule; null = uncapped)
- per_order_cap (int, nullable; e.g. 1,000 HC/order for purchase_cashback)
- multiplier_applies (bool; Level multiplier scales base_reward when true)
- pending_until (enum: none|delivery|return_window_close|moderation; maturation trigger)
- min_order_subtotal (decimal(10,2), nullable; gate for purchase rules)
- active (bool, default true)
- valid_from (timestamp)
- valid_to (timestamp, nullable)
- created_at (timestamp)
- updated_at (timestamp)
```

`coin_perks` — catalog of in-app perks purchasable with coins (burn immediately on redeem).

```
coin_perks
- perk_id (bigint, PK)
- code (varchar(50), UNIQUE; e.g. premium_report_analysis, extra_meal_plan, expedited_rescan)
- name (varchar(120))
- hc_price (int, fixed HC cost; e.g. 500 / 300 / 150)
- active (bool, default true)
- created_at (timestamp)
- updated_at (timestamp)
```

`coin_redemptions` — one row per coin-spend against an order OR a non-order source (consult/lab). Mirrors the reserve → burn / release state machine on `coin_transactions`. `order_id` is now **nullable**, with a polymorphic `(source, source_id)` so consults/labs can be represented.

```
coin_redemptions
- redemption_id (uuid, PK)
- source (enum: order|consult|lab, default order)
- source_id (bigint; order_id | consult_id | lab_id)
- order_id (bigint, FK -> orders.order_id, NULLABLE, UNIQUE-when-not-null; legacy 1:1 for store orders)
- user_id (bigint, FK -> users.user_id)
- coins_redeemed (bigint, HC reserved/redeemed for this source)
- coin_value_amount (decimal(10,2), USD value = coins_redeemed / currency_rate)
- currency_rate_snapshot (decimal(10,4), rate locked at preview/booking time)
- subtotal_snapshot (decimal(10,2), product/service subtotal the 30% cap was computed against)
- cap_percent_snapshot (decimal(5,2), redemption cap % in effect, default 30.00)
- reserve_txn_id (uuid, FK -> coin_transactions.txn_id; the reserve row)
- settle_txn_id (uuid, FK -> coin_transactions.txn_id, nullable; burn row on completion)
- status (enum: reserved|burned|released|reversed)
- burn_trigger (enum: delivery|consult_completed|sample_collected|report_delivered)
- no_show_rule_applied (enum: none|coins_burned|coins_released, nullable)
- reserved_at (timestamp)
- settled_at (timestamp, nullable; set on burn)
- released_at (timestamp, nullable; set on cancellation/return release)
- created_at (timestamp)
```

`coin_gifts` — record of gift/transfer between linked family profiles.

```
coin_gifts
- gift_id (uuid, PK)
- sender_user_id (bigint, FK -> users.user_id)
- recipient_user_id (bigint, FK -> users.user_id; must be a linked family profile)
- amount_hc (bigint)
- gift_out_txn_id (uuid, FK -> coin_transactions.txn_id)
- gift_in_txn_id (uuid, FK -> coin_transactions.txn_id)
- created_at (timestamp)
```

`coin_donations` — record of charitable donations (immediate, final burn).

```
coin_donations
- donation_id (uuid, PK)
- user_id (bigint, FK -> users.user_id)
- amount_hc (bigint)
- cause_code (varchar(50))
- donate_txn_id (uuid, FK -> coin_transactions.txn_id)
- created_at (timestamp)
```

`coin_campaigns` — optional, time-boxed boosts (e.g. "Double Coins Weekend," festive 2× for India). Applied on top of the Level multiplier during the campaign window.

```
coin_campaigns
- campaign_id (bigint, PK)
- name (varchar(120))
- multiplier (decimal(4,2), default 1.00; stacks multiplicatively with Level multiplier)
- bonus (int, flat HC bonus granted on qualifying action, default 0)
- applies_to_rule_codes (jsonb/array, rule codes the campaign boosts; null = all)
- audience_filter (jsonb; e.g. {"level":["Silver","Gold"],"country":["IN"],"new_users":true})
- max_bonus_per_user (int, nullable cap)
- custom_expiry_months (int, nullable; overrides the 12-month default for campaign coins)
- start (timestamp)
- end (timestamp)
- active (bool, default true)
- created_at (timestamp)
```

##### Modifications to Existing Tables

Add to `orders` (records the hybrid Amount + Coin split; the payable fields must satisfy `coin_discount_amount + cash_amount = product_subtotal`, with shipping/tax added in cash on top):

```
orders (added columns)
- coins_redeemed (bigint, default 0; HC applied to this order)
- coin_discount_amount (decimal(10,2), default 0.00; USD value of redeemed coins)
- cash_amount (decimal(10,2); product-subtotal cash charged (excl. shipping/tax))
- coin_redemption_id (uuid, FK -> coin_redemptions.redemption_id, nullable)
- coins_earned (bigint, default 0; HC cashback on this order's CASH portion,
          credited PENDING with clears_at = delivery + return window; matured then)
- coins_earn_txn_id (uuid, FK -> coin_transactions.txn_id, nullable;
          the pending earn row, for per-order clawback on return/chargeback)
```

`order_items` requires no structural change: coin discounts apply at the order/subtotal level for margin protection, not per line item. The 30% cap and cashback are computed against the product subtotal (sum of `order_items.total_price`), explicitly excluding shipping, tax, and any prior coin discount.

##### Database Relationships (additions)

- **users 1:1 coin_wallets:** `coin_wallets.user_id` UNIQUE FK.
- **users 1:many coin_transactions:** every ledger row carries `user_id` (and `wallet_id`).
- **orders 0..1:1 coin_redemptions:** `coin_redemptions.order_id` UNIQUE-when-not-null; `orders.coin_redemption_id` back-reference. Consult/lab redemptions use `(source, source_id)` with `order_id` null.
- **coin_earning_rules 1:many coin_transactions:** earn rows set `source=earning_rule`, `source_id=rule_id`.
- **coin_campaigns 1:many coin_transactions:** campaign-boosted earns set `source=campaign`, `source_id=campaign_id`.
- **coin_perks 1:many coin_transactions:** perk redemptions set `source=perk`, `source_id=perk_id`, `type=perk_redeem`.
- **coin_gifts 1:2 coin_transactions:** `gift_out_txn_id` / `gift_in_txn_id` link the paired transfer rows (also joined by `reference_id`).
- **coin_donations 1:1 coin_transactions:** `donate_txn_id`.
- **coin_redemptions 1:2 coin_transactions:** `reserve_txn_id` and `settle_txn_id` (plus any `release`/`reverse` rows via `reference_id`).

##### Concurrency, Idempotency & Audit

- **Wallet locking:** every balance mutation acquires a row-level lock on the user's `coin_wallets` row (`SELECT ... FOR UPDATE`) plus an optimistic `version` check. Reserve, burn, release, earn, expire, gift, donate, and perk-redeem are wrapped in a single DB transaction that (1) inserts the immutable `coin_transactions` row(s) and (2) updates the cached wallet balances; either both commit or neither.
- **No oversell:** reserve fails if `balance < coins_to_redeem`; redemption is re-validated against the live 30% cap at order placement (the preview value is advisory and may be stale). Redemption is also blocked while `reconciliation_deficit > 0`.
- **Idempotency:** all earn and redeem mutations require an `idempotency_key` (event id for internal earns, client-generated UUID for redeem). `coin_transactions.idempotency_key` is UNIQUE; a duplicate key returns the original result without double-crediting.
- **Append-only ledger:** rows are never mutated; corrections are compensating `reverse`/`adjust` rows. `balance_after` and the wallet cache must always reconcile to the explicit per-field summations above; a nightly job recomputes and writes `last_recompute_at`.
- **Expiry-pause while frozen-for-cause:** when a wallet is `frozen`, `freeze_started_at` is set; coins do not expire while frozen. On unfreeze, each affected lot's `expires_at` is extended by `(unfreeze_time − freeze_started_at)` so the freeze duration is not counted against the 12-month clock. This pause applies **only** to admin freeze-for-cause, never to order/consult holds.
- **Audit:** admin `adjust`, rule changes, and campaign creation are written with `source=admin`/`source_id=admin_user_id` and a mandatory `description`, mirrored to the global admin audit log. Frozen wallets reject all mutations **except** admin `adjust`/`reverse`.

##### API Endpoints

All endpoints require `Authorization: Bearer <jwt>` and `Content-Type: application/json`. Amounts are USD; clients render the INR equivalent client-side using `currency_rate` (≈ ₹0.83/HC).

**GET /api/coins/wallet** — current wallet snapshot.

```
GET /api/coins/wallet
Headers: Authorization: Bearer <jwt>
Response 200:
- balance (int, available HC)
- reserved_balance (int, HC on hold)
- pending_balance (int, HC earned but not yet matured)
- equivalent_value_usd (decimal; balance / currency_rate)
- equivalent_value_inr (decimal)
- currency_rate (decimal)
- lifetime_earned (int)
- lifetime_redeemed (int)
- lifetime_expired (int)
- expiring_soon ([ { amount, expires_at, days_left } ]; lots within 30 days)
- level (string) / earn_multiplier (decimal)   // mirrors Points tier, e.g. Gold=1.25
```

**GET /api/coins/transactions** — paginated ledger.

```
GET /api/coins/transactions?type=earn,redeem,burn&from=&to=&page=1&page_size=20
Headers: Authorization: Bearer <jwt>
Response 200:
- items ([ { txn_id, type, amount, balance_after, status, source, description,
             earned_at, expires_at, mature_at, created_at } ])
- page, page_size, total, total_pages
```

**GET /api/coins/earning-rules** — "Ways to Earn," including the caller's remaining caps for the current period. Effective rewards/caps derive from the Earning Map seed values.

```
GET /api/coins/earning-rules
Headers: Authorization: Bearer <jwt>
Response 200:
- earn_multiplier (decimal, from user's Level)
- active_campaigns ([ { name, multiplier, bonus, end } ])
- rules ([ {
    code, category, action, base_reward, effective_reward (after multiplier),
    frequency, per_user_cap_period, cap_value,
    earned_this_period, remaining_this_period
  } ])
```

**POST /api/coins/earn** — server-side award trigger. Normally invoked internally/event-driven, not by the client; enforces caps, frequency, multiplier, idempotency, and the pending/maturation rule for purchase earns.

```
POST /api/coins/earn        (internal / service-to-service)
Headers: Authorization: Bearer <service-jwt>, Idempotency-Key: <event-uuid>
Request:
- user_id (bigint)
- rule_code (string, e.g. "complete_daily_nutrition")
- event_id (string; mirrored to idempotency_key)
- context (object, optional; e.g. { order_id, cash_amount } for cashback)
Response 200:
- awarded (int, HC actually credited after caps & multiplier)
- base_reward (int)
- multiplier_applied (decimal)
- capped (bool; true if cap reduced the award)
- status ("posted" | "pending")          // pending for purchase cashback/first-purchase bonus
- mature_at (timestamp, nullable)          // set when status=pending
- new_balance (int)
- txn_id (uuid)
Response 409: duplicate Idempotency-Key (returns original award, no double credit)
```

**POST /api/coins/redeem/preview** — compute the hybrid split before checkout. Pure calculation; no wallet mutation. Enforces the 100 HC minimum and 30% subtotal cap.

```
POST /api/coins/redeem/preview
Headers: Authorization: Bearer <jwt>
Request:
- order_subtotal (decimal, eligible product subtotal in USD)
- desired_coins (int, HC the user wants to apply)
Response 200:
- max_redeemable_coins (int)
        // CANONICAL: floor( min( available_balance_HC,
        //                        order_subtotal_usd * cap_fraction * HC_per_usd ) )
        // cap_fraction = cap_percent/100 = 0.30 ; HC_per_usd = 100
- applied_coins (int; min(desired_coins, max_redeemable_coins); 0 if < 100, else >= 100)
- coin_value_amount (decimal; applied_coins / currency_rate)
- cash_payable (decimal; order_subtotal - coin_value_amount)   // excl. shipping/tax
- cap_percent (decimal, e.g. 30.00)
- min_redemption_coins (int, 100)
- below_minimum (bool; true if desired_coins between 1 and 99)
- control_hidden (bool; true when floor(0.30 * subtotal * 100) < 100 -> dead-band guard)
```

Example — `POST /api/coins/redeem/preview` (derived from the canonical formula):

```json
// Request
{
  "order_subtotal": 40.00,
  "desired_coins": 1500
}

// Response 200  (available_balance = 5000 HC; cap = 40 * 0.30 * 100 = 1200 HC)
{
  "max_redeemable_coins": 1200,
  "applied_coins": 1200,
  "coin_value_amount": 12.00,
  "cash_payable": 28.00,
  "cap_percent": 30.00,
  "min_redemption_coins": 100,
  "below_minimum": false,
  "control_hidden": false
}
```

**POST /api/orders** (modified) — accepts `coins_to_redeem`; re-validates against live balance, the 30% cap, and `reconciliation_deficit == 0`, reserves the coins, and returns the split. A `coin_redemptions` row (`status=reserved`) and a `reserve` ledger row are created atomically with the order.

```
POST /api/orders   (added/changed fields only)
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <client-uuid>
Request (additions):
- coins_to_redeem (int, default 0)
Response 201 (additions):
- coins_redeemed (int)
- coin_discount_amount (decimal)
- cash_amount (decimal, product-subtotal cash charged to gateway, excl. shipping/tax)
- coin_redemption_id (uuid)
- reservation_status ("reserved")
Errors:
- 400 coins_below_minimum (1..99 requested)
- 409 insufficient_coins | over_cap (re-validation failed; client should re-preview)
- 409 redemption_blocked_deficit (reconciliation_deficit > 0)
```

Example — `POST /api/orders` with coins:

```json
// Request
{
  "items": [{ "product_id": 8821, "quantity": 1 }],
  "shipping_address_id": 312,
  "payment_method": "card",
  "coins_to_redeem": 1200,
  "idempotency_key": "f1a2-checkout-9c4e"
}

// Response 201
{
  "order_id": 90734,
  "status": "pending_payment",
  "product_subtotal": 40.00,
  "coins_redeemed": 1200,
  "coin_discount_amount": 12.00,
  "cash_amount": 28.00,
  "coin_redemption_id": "b7d3e0a2-5f11-4c8a-9e21-77aa3c0f1d22",
  "reservation_status": "reserved",
  "payment_status": "awaiting"
}
```

**POST /api/coins/redeem/release** — releases reserved coins back to available balance when an order/consult/lab is cancelled pre-trigger, on payment failure, or on a partial/full return (proportional). Writes a `release` ledger row (restoring original lots/expiry), flips `coin_redemptions.status`, and on returns also triggers the proportional **cashback clawback** against the linked `coins_earn_txn_id`.

```
POST /api/coins/redeem/release
Headers: Authorization: Bearer <jwt>  (or service-jwt for system flows)
Request:
- source (enum: order|consult|lab, default order)
- source_id (bigint)            // order_id | consult_id | lab_id
- reason (enum: cancelled|payment_failed|partial_return|full_return|provider_cancelled|no_show)
- return_subtotal (decimal, optional; for partial_return -> proportional release & clawback)
Response 200:
- released_coins (int)                     // re-credited to original lots/expiry
- cashback_clawed_back (int)               // proportional cashback HC reversed
- reconciliation_deficit_added (int)       // residual if cashback already spent
- redemption_status ("released" | "reserved" | "reversed")
- new_balance (int)
- txn_id (uuid)
```

**Internal burn hook** — triggered by the completion event (delivery / consult-completed / sample-collected). No public client path. Converts the reservation into a permanent burn.

```
(event) order.delivered | consult.completed | lab.sample_collected -> internal burn handler
- Loads coin_redemptions by (source, source_id) where status=reserved
- Writes a 'burn' coin_transactions row (-amount from reserved_balance, status=settled)
- Sets coin_redemptions.status=burned, settled_at=now
- Increments wallet.lifetime_redeemed
- Idempotent on (redemption_id, type=burn)
```

**POST /api/coins/gift** — transfer coins to a linked family profile (subject to the 2,000 HC/30-day rolling cap and fingerprint/velocity checks).

```
POST /api/coins/gift
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <client-uuid>
Request: { recipient_user_id (bigint, must be linked), amount_hc (int) }
Response 200: { gift_id, gift_out_txn_id, gift_in_txn_id, sender_new_balance,
                gift_window_remaining_hc }
Errors: 409 gift_cap_exceeded (would exceed 2,000 HC/30d) | 403 not_linked_profile
```

**POST /api/coins/donate** — donate coins to a partner cause (immediate, final burn).

```
POST /api/coins/donate
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <client-uuid>
Request: { amount_hc (int, >= 100), cause_code (string) }
Response 200: { donation_id, donate_txn_id, new_balance }
```

**POST /api/coins/perks/redeem** — redeem a catalog perk (immediate burn, no hold).

```
POST /api/coins/perks/redeem
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <client-uuid>
Request: { perk_code (string) }
Response 200: { perk_id, hc_price, perk_redeem_txn_id, new_balance, unlock_token }
Errors: 409 insufficient_coins
```

**Admin endpoints** (require admin scope; all write an audit record):

```
POST /api/admin/coins/rules        // create/update a coin_earning_rules row (versioned)
  Request: { code, category, action, base_reward, reward_type, percent_value,
             frequency, per_user_cap_period, cap_value, per_order_cap, multiplier_applies,
             pending_until, min_order_subtotal, active, valid_from, valid_to }
  Response 200: { rule_id, ...persisted }

POST /api/admin/coins/adjust       // manual credit/debit (audited, mandatory reason)
  Request: { user_id, amount (signed int), reason_code (required), note (required),
             expires_at (optional) }
  Response 200: { txn_id, type:"adjust", new_balance, reconciliation_deficit }

POST /api/admin/coins/clawback     // { user_id, award_id|lot_id, amount_hc, reason_code }
  Response 200: { txn_id, new_balance, reconciliation_deficit_added }

POST /api/admin/coins/campaigns    // create a time-boxed boost
  Request: { name, multiplier, bonus, applies_to_rule_codes, audience_filter,
             max_bonus_per_user, custom_expiry_months, start, end }
  Response 200: { campaign_id, ...persisted }

GET  /api/admin/coins/liability    // outstanding-liability dashboard payload
GET  /api/admin/coins/wallet/{user_id}   // full inspector payload (lot-level FIFO ledger)
GET  /api/admin/coins/fraud-flags?status=open
```

Global config (admin): `currency_rate` (default 100 HC = $1.00), `redemption_cap_percent` (default 30%), `min_redemption_coins` (default 100), `coin_expiry_months` (default 12), `allow_expired_recredit_goodwill` (default off), the per-channel toggles for whether consultations and lab tests are partially coin-payable (Product Store always on; subscriptions never coin-payable, only coin-earning), and the `max_outstanding_liability` ceiling.

#### HealthCoins — UX, Admin Controls, Anti-Fraud & Metrics

This subsection specifies the user-facing surfaces, administrative tooling, fraud defenses, accounting treatment, edge-case handling, and success metrics for HealthCoins (HC, 🪙). All economic constants (100 HC = $1.00 ≈ ₹83.00, 100 HC minimum redemption, 30% per-order cap on product subtotal, coins earned on the cash portion only, 12-month rolling FIFO expiry, Level multipliers Bronze 1.0× / Silver 1.1× / Gold 1.25× / Platinum 1.5×) are defined once in the Overview/Earning subsections and are admin-configurable; this section consumes them and does not redefine them. Awarding, holds, burns, releases, and refunds are all **server-authoritative** — the client only renders state returned by the backend and never computes a balance locally.

##### 1. User-Facing Screens

###### 1.1 Coin Wallet Screen

The Wallet is the canonical home for a user's HealthCoins, reachable from the profile menu, the home dashboard widget, and the checkout "learn more" link.

- **Header — Balance:** large `🪙 {available_balance}` figure with the live cash equivalent beneath it, in the user's locale currency, e.g. "12,450 🪙 ≈ $124.50 (≈ ₹10,333)". The dollar value uses the current admin conversion rate, not a cached value.
- **Balance breakdown chips:** **Available** (spendable now), **On Hold** (reserved against open orders/consults/labs), and **Pending** (earned but awaiting maturation/moderation — e.g. purchase cashback within the return window, or an unapproved community story). Only Available counts toward redemption at checkout. (These three chips map 1:1 to the wallet's `balance` / `reserved_balance` / `pending_balance`; `Lifetime Earned/Redeemed/Expired` are shown in the history header.)
- **Expiring-soon banner:** if any lot expires within 30 days, a dismissible amber banner shows "🪙 {amount} expiring on {date} — worth ${value}. Spend before they're gone." Tapping deep-links to the Earning Center's "spend" tab and pre-fills the recommended product carousel.
- **Tier multiplier badge:** shows the user's current Level and active multiplier, e.g. "Gold member — you earn 1.25× coins." Links to the Points & Levels screen with a one-line clarifier: "Points measure your status; HealthCoins are spendable."
- **Quick actions:** "Ways to Earn", "View History", "Redeem at Store".
- **Empty/zero state:** when balance is 0, the screen swaps to an onboarding card explaining the 100 HC = $1.00 rate, the 30% checkout cap, and a primary CTA to the Earning Center.
- **Refresh:** pull-to-refresh re-fetches `GET /api/coins/wallet`; balance is also pushed via the realtime channel after any award/burn so the figure updates without manual refresh.

###### 1.2 "Ways to Earn" / Earning Center Screen

A scrollable catalog of every active earning action, grouped by category, each row driven by the admin-configured rule set so new campaigns appear without an app release.

- **Row anatomy:** action icon, action name, base reward in HC, the user's effective reward after their tier multiplier (e.g. "+10 🪙 base → +12 🪙 for you" for Silver on a 10-HC base, rounded), a daily/period **cap progress meter** (e.g. "2 of 3 meals logged today — 1 left"), and a CTA deep-link button.
- **Categories and representative actions** (exact reward values and caps come from the Earning Map / admin config):
  - **Daily Engagement:** Daily Login/streak, log a meal (capped meals/day), complete daily nutrition target, log exercise, hit water goal.
  - **Healthy Habits & Milestones:** N-day login streak milestones, weekly goal completion, first food scan of the day, body-metric check-in.
  - **Health Actions:** upload & analyze a health report, complete a consultation, complete a lab test.
  - **Social:** post a community story (rewarded only after moderation approval), helpful answer upvoted, complete a referral (premium grants unchanged; coin bonus is additive and fraud-gated).
  - **Purchases:** earn coins on the **cash portion** of any Product Store order (never on the coin-paid portion); shown as Pending until the return window closes.
- **Cap states:** a row whose cap is exhausted greys its CTA and shows "Come back tomorrow" with a reset countdown; a campaign-boosted row shows a "2× this weekend" ribbon.
- **Deep links:** each CTA routes to the exact action surface — "Log a meal" → camera/scan, "Upload report" → report uploader, "Complete a referral" → referral screen, "Shop & earn" → Product Store.
- **Sort/filter:** default sort by "most coins available to earn right now" (uncapped, highest effective reward first); toggle to "quickest" or "by category".

###### 1.3 Transaction History

A unified, paginated ledger of every coin movement with plain-language descriptions.

- **History header:** shows **Lifetime Earned**, **Lifetime Redeemed**, and **Lifetime Expired** totals above the list.
- **Row format:** signed amount with color (green credit `+`, red debit `−`, grey neutral for holds/releases), human-readable description, timestamp, resulting running balance, and a status tag (Cleared / Pending / On Hold / Released / Burned / Expired / Reversed / Clawed-back / Gifted / Donated / Perk).
- **Human-readable descriptions:** "+12 🪙 Logged breakfast", "+125 🪙 Uploaded blood report (Gold 1.25×)", "−500 🪙 Redeemed on order #A1043 ($5.00 off)", "+150 🪙 Returned: partial refund on order #A1043", "−70 🪙 Cashback clawed back (returned item)", "−300 🪙 Expired (earned 12 months ago)", "−1,000 🪙 Gifted to Priya", "−1,000 🪙 Adjustment: duplicate-event clawback".
- **Filters:** by type (Earned / Redeemed / Bonus / Refund / Expired / Adjustment / Gift / Donation / Perk), by date range, by source (Engagement / Health / Social / Purchase / Admin), and a search box matching order IDs and descriptions.
- **Drill-in:** tapping a redemption row opens the linked order with its hold/burn/refund history; tapping an earn row shows the originating event and idempotency reference.
- **Export:** "Email me my coin statement" generates a CSV/PDF for the selected range (used for support disputes).

###### 1.4 Checkout Coin Slider (cross-reference)

The redemption UI lives in the Product Store checkout and is specified in full in the Redemption subsection. Surfaced behavior recap:

- A slider/stepper lets the user apply HC from a **minimum of 100 🪙 ($1.00)** up to the **30% of product subtotal** cap, whichever band is available given their balance.
- The slider live-renders the split: "You pay $34.30 + 700 🪙 (saves $7.00)" against a $49.00 subtotal example (shipping/tax shown separately, always cash).
- Disabled with an inline reason when balance < 100 HC, when `floor(0.30 × eligible_subtotal × 100) < 100 HC`, when `reconciliation_deficit > 0`, or for ineligible line items (subscriptions never payable by coins; consultations/lab tests only if the admin toggle is on).
- On placing the order the applied coins move to **On Hold** immediately; the Wallet reflects the reduced Available balance.

###### 1.5 Earn Notifications & Celebratory Animations

- **In-app earn toast:** every server-confirmed award fires a lightweight toast "+12 🪙" with a coin-drop micro-animation; tapping opens the Wallet.
- **Milestone celebration:** larger full-card animation (confetti + coin shower) for milestones — streak milestones, first redemption, crossing 1,000 / 5,000 / 10,000 HC lifetime earned, and tier-multiplier upgrades.
- **Reduced-motion respect:** all animations honor the OS "reduce motion" accessibility setting and degrade to a static badge.
- **Batching:** rapid sequential awards within a short window are coalesced into a single summarized toast ("+34 🪙 from 3 actions") to avoid notification spam.

##### 2. Notifications (Push, In-App, Email)

All triggers are server-side and respect the user's notification preferences and quiet hours; each notification type is individually toggleable.

- **Coin earned (opt-in, low priority):** "+25 🪙 for logging today's exercise. Balance: 12,475 🪙." Default OFF for routine earns; ON for first-of-kind earns.
- **Milestone / bonus:** "Milestone unlocked — +200 🪙 for a 7-day streak! 🪙" Default ON.
- **2× weekend / campaign:** "Double coins all weekend — earn 2× on every meal you log." One send at campaign start, optional reminder at midpoint.
- **Coins expiring — 30 days:** "🪙 {amount} (${value}) expire in 30 days. Redeem at the Store before {date}."
- **Coins expiring — 7 days:** higher-urgency repeat with a one-tap deep link to the recommended-product carousel.
- **Coins matured:** "Your $X.XX cashback from order #A1043 is now spendable." Fired when a pending purchase earn matures.
- **Low-balance-to-reward nudge:** "You're only 80 🪙 away from $1.00 off your next order — log 2 more meals to get there."
- **Recommendation-attach nudge:** "You have enough coins to save $7.00 on {recommended product}." Fired when Available HC × cap ≥ a meaningful threshold against a recommended product.
- **Frequency governance:** a per-user cap (default max 1 coin-marketing push/day, max 3/week) prevents stacking expiry + nudge + campaign on the same day; transactional notices (hold placed, burn on delivery, refund, clawback, gift received) are exempt and always delivered.

##### 3. Admin & Backend Controls (Admin Dashboard)

A dedicated "HealthCoins" module in the existing Admin dashboard. All mutating actions are role-gated (Finance vs Marketing vs Support) and written to an immutable audit log.

- **Earning rules editor:** CRUD on each earning action — base HC reward, daily/weekly/lifetime cap, eligibility (tier, region, new-user-only), enabled/disabled, and effective date window. Changes are versioned; the live rule version ID is stamped onto every award. (Values seed from and stay in sync with the Earning Map, the single source of truth.)
- **Conversion rate:** set HC→USD (default 100 HC = $1.00) and the displayed INR rate; changes apply to *display and future redemptions* only and never retroactively re-price already-earned coins. Rate changes require a second-approver (maker-checker).
- **Redemption cap:** set per-order cap % (default 30%) and minimum redemption (default 100 HC); optional category-level overrides.
- **Eligible-spend toggles:** enable/disable coins as partial payment for Consultations and Lab Tests; Subscriptions remain non-payable by coins (earn-only bonus) and that toggle is hard-disabled.
- **Goodwill expiry flag:** `allow_expired_recredit_goodwill` (default OFF) — when on, re-credits whose original lot already expired during fulfilment are issued as a fresh 12-month lot; otherwise re-credits always preserve original expiry.
- **Campaigns & multipliers:** create time-boxed campaigns (e.g. "2× weekend", "+50 🪙 first scan this week") with audience targeting (tier, cohort, region, lapsed-user), start/end, optional custom expiry, and a global multiplier or per-action override. Campaign multipliers stack with tier multipliers per the configured stacking rule (Anti-Fraud §4) but never breach the all-source daily ceiling.
- **Manual grant / deduct:** Support can credit or debit a wallet with a **mandatory reason code + free-text note**; large adjustments (above a configurable threshold) require Finance approval. Every manual action is audited with actor, amount, reason, and ticket reference.
- **Liability dashboard:** real-time total outstanding coin liability in USD (and INR), broken down by Available vs On-Hold vs Pending, by tier, by age bucket (0-3 / 3-6 / 6-9 / 9-12 months to expiry), with trend charts and a projected 30/60/90-day expiry (breakage) forecast.
- **Per-user wallet inspector:** full balance breakdown (incl. `reconciliation_deficit`), lot-level FIFO ledger (each earn lot with earned-on and expires-on dates), every transaction, linked orders/consults/labs/gifts, device/account fingerprint summary, and current fraud-risk score.
- **Fraud flags queue:** prioritized list of flagged users/events with the triggering rule, evidence, and one-click actions — freeze wallet, reverse award, clawback, escalate, or dismiss (false positive).
- **Expire / clawback controls:** view upcoming auto-expiry batches; manually trigger clawback on a specific lot or award with reason; bulk clawback for an identified abuse ring (guarded by Finance approval).

###### 3.1 Representative Admin Endpoints

```
GET  /api/admin/coins/liability
  -> total_outstanding_hc (int)
  -> total_outstanding_usd (decimal)
  -> by_status { available_hc, on_hold_hc, pending_hc }
  -> by_tier [ { tier, hc, usd } ]
  -> by_age_bucket [ { bucket, hc, usd, projected_breakage_usd } ]

POST /api/admin/coins/adjust
  -> user_id (required), delta_hc (int, +credit / -debit, required),
     reason_code (required), note (required), ticket_ref (optional)
  <- { wallet_balance_hc, reconciliation_deficit, audit_id }

POST /api/admin/coins/rules           // create/update an earning rule (versioned)
POST /api/admin/coins/campaigns       // create a multiplier/bonus campaign
POST /api/admin/coins/clawback        // { user_id, award_id|lot_id, amount_hc, reason_code }
GET  /api/admin/coins/wallet/{user_id}  // full inspector payload
GET  /api/admin/coins/fraud-flags?status=open
```

##### 4. Anti-Fraud & Abuse Prevention

The coin economy is a money-equivalent system; defenses assume an adversarial client and award **only on server-validated, server-authoritative events**.

- **Server-authoritative awarding:** the client never asserts a coin amount. The server validates the event, applies the rule version, tier multiplier, and campaign multiplier, then writes the ledger entry. Client-sent "I earned X coins" payloads are rejected.
- **Idempotency / dedupe:** every awardable event carries a stable **idempotency key** (e.g. `meal_log:{meal_id}`, `report:{report_id}`, `order:{order_id}:cash`). The ledger enforces a unique constraint on (user_id, event_key); replays credit zero coins.
- **Velocity / rate limits per action:** each action has a per-minute and per-day server-side limit independent of the visible cap (e.g. meal logs faster than physiologically plausible are throttled and excess events are dropped, not just uncredited).
- **Device + account fingerprinting:** awards are correlated to device IDs, install IDs, and network fingerprints; multiple new accounts sharing a device/fingerprint trip a flag and have earning rate-limited pending review.
- **Multi-account / family-profile / onboarding / gifting farming defense:** onboarding grants (415 HC/account), family-profile linking, and the gift channel (2,000 HC/30-day rolling) are **all subject to the same device/install/IP fingerprint and velocity checks as referrals**. Pooling grants from many sock-puppet profiles into one redeemer trips the same fingerprint/velocity flags; linked-profile gifting between accounts that share a device/payment-instrument/IP cluster is blocked and flags every profile in the cluster.
- **Self-referral & fake-account detection:** referral coin bonuses are withheld (Pending) until the referee demonstrates genuine activity (completes onboarding + first logged action); shared device/payment-instrument/IP between referrer and referee blocks the coin bonus and flags both accounts. (Premium grants follow the existing Referral program rules; only the coin bonus is gated here.)
- **Fake-activity heuristics:**
  - **Fake food logs:** duplicate-image hashing, implausible logging cadence, and zero-variance entries are flagged; coins for flagged logs are held as Pending until cleared.
  - **GPS-spoof / fake-step detection:** location-jump and step-cadence anomalies are detected server-side; activity-based awards are withheld on detection.
  - **Story/review rewards:** awarded **only after moderation approval**; until then the coins sit in Pending and never enter Available.
- **Cap-stacking rules:** tier multiplier × campaign multiplier is the only permitted stack; campaigns do not stack with each other (highest applicable campaign wins), and no multiplier ever bypasses the per-action daily cap or the all-source daily ceiling (caps apply to post-multiplier totals).
- **Variable-reward tail control:** the blended daily EV soft control (≤ 35 HC) sits under the **hard all-source daily ceiling (300 HC/day)**, which caps spin/scratch/surprise-drop credits per user per day so an unlucky-for-the-house tail cannot exceed the ceiling; surprise-drop per-drop budgets roll up into the monthly liability ceiling.
- **Clawback & reconciliation deficit:** on confirmed fraud or a chargeback on the cash portion, the corresponding earned coins are clawed back; on any return, the proportional cashback HC on the returned cash portion is clawed back (operative rule, see Redemption). If Available is insufficient, the residual is recorded as `coin_wallets.reconciliation_deficit` (≥ 0, never displayed as negative) that **blocks future redemption until it nets to 0** against subsequent earns.
- **Chargeback linkage:** a chargeback on an order reverses any earn from that order's cash portion; if redeemed coins were already burned, it opens a Finance manual review rather than auto-re-crediting (the company has shipped goods discounted by burned coins — a known manual-review loss path).

##### 5. Accounting & Liability

- **Deferred liability:** outstanding HealthCoins are carried as a deferred liability valued at the current rate ((Available + On-Hold + Pending HC) × $0.01). Reduced by redemptions (burn on delivery) and expiry (breakage); increased by new awards.
- **Lot-level ledger:** every earn creates a **lot** with `earned_on`, `expires_on` (= earned_on + 12 months), original amount, and remaining amount. Spend, gift, donation, perk, and expiry consume lots **FIFO (oldest first)**.
- **Breakage recognition:** coins that reach `expires_on` unspent are burned in a scheduled expiry job and recognized as breakage (liability extinguished, recognized as program income/offset). Reported monthly; feeds the liability forecast.
- **Monthly liability reporting:** a reconciliation report — opening liability, + awarded, − redeemed (burned), − expired (breakage), ± adjustments (manual grants/clawbacks/gifts/donations) = closing liability — ties to the ledger to the cent.
- **Hold accounting:** On-Hold coins remain a liability but are excluded from Available; on the burn trigger they convert from Hold to Burned (liability removed), on cancellation back to Available (liability unchanged).
- **Per-user liability bound:** the per-source monthly caps bound a single user to ≤ **14,000 HC/month** ($140) of newly-credited coins (engagement 4,000 + commerce cashback 5,000 + referral 5,000), plus the one-time 415 HC onboarding; variable rewards are inside the engagement bucket and the 300 HC/day all-source ceiling, so the per-user monthly maximum does not exceed this figure.
- **Max-outstanding control:** an admin-set ceiling (`max_outstanding_liability`) on total program liability; when approached, the system auto-throttles non-essential earning campaigns and alerts Finance. (Cashback/engagement are governed by their own caps; the max-outstanding ceiling is the program-wide backstop.)

##### 6. Edge Cases

- **Refund / return reversal (recap; operative rules in Redemption):** order cancelled before shipment → On-Hold coins **released** to Available, **restoring original lots/expiry**. Full return after delivery → burned redeemed coins **re-credited to their original lots/expiry** (NOT a fresh clock) AND **100% of the cashback** earned on the order's cash portion clawed back. Partial return → **proportional** re-credit of redeemed coins to original lots (e.g. returning $20 of a $50 order in which 1,500 HC were redeemed re-credits 600 HC) AND proportional cashback clawback on the returned cash portion. The single goodwill exception (fresh 12-month lot) applies only if the original lot already expired during fulfilment and the admin flag `allow_expired_recredit_goodwill` is on.
- **Account deletion:** on user-initiated deletion, all coins are **forfeited** and removed from liability; the user is shown the forfeiture warning (with current cash value) before confirming. No cash-out is ever offered — coins are non-redeemable for money.
- **Account suspension / freeze-for-cause:** suspended/under-review accounts have their wallet `status=frozen` (no earning, no redemption, holds preserved). `freeze_started_at` is stamped; coins do not expire while frozen — on unfreeze each affected lot's `expires_at` is extended by the freeze duration. Expiry-pause applies **only** to admin freeze-for-cause, never to order/consult holds. Frozen wallets reject all mutations except admin `adjust`/`reverse`.
- **Merging family profiles:** balances are summed and **lots are preserved with their original earned/expiry dates** (no expiry reset); duplicate event keys across the merged accounts are reconciled so the same physical event is never double-counted.
- **Negative-balance prevention:** redemption and burn re-validate Available at commit; a user can never spend below zero or place a hold exceeding Available. A clawback that would dip below zero writes the residual to `reconciliation_deficit` (≥ 0, non-displayed), which nets against future earns and gates redemption while > 0; the user-visible balance floors at 0.
- **Concurrent redemption:** wallet writes use row-level locking + optimistic versioning so two simultaneous checkouts cannot double-spend the same coins.

##### 7. Success Metrics / KPIs

- **Earn rate:** average HC earned per active user per week, by tier and by earning category.
- **Redemption rate:** % of earned coins eventually redeemed (vs expired); target a healthy band — high enough to drive store conversion, not so high as to erode margin.
- **% orders using coins (attach rate):** share of Product Store orders that apply HC at checkout.
- **Coin-attach AOV uplift:** average order value of coin-applied orders vs non-coin orders, measuring whether coins increase basket size despite the 30% cap.
- **Breakage %:** % of issued coins that expire unspent; tracked because breakage reduces real liability cost but excessive breakage signals a broken value loop.
- **Coin-driven retention (D30 / D90):** retention of cohorts that earned/redeemed coins vs matched non-earner cohorts.
- **Cost per redeemed coin vs incremental margin:** realized discount cost of redeemed coins against incremental gross margin from coin-driven orders, confirming coins are subsidized by genuine incremental purchase behavior and that the ≈33.5% maxed give-back stays below the Product Store gross-margin floor.
- **Program ROI:** (incremental margin from coin-attributed orders + retention/LTV uplift) − (redemption discount cost + breakage-adjusted liability cost + operating cost); reported monthly alongside the liability statement.
- **Fraud loss rate:** value of clawed-back / blocked coins as a % of issued coins, with the false-positive rate from the fraud queue, plus a tracked count of post-delivery cash chargebacks on coin-discounted orders (the manual-review loss path).

##### 8. Integration Touchpoints

HealthCoins surface contextually wherever a user creates value or is about to spend, always read from the server-authoritative wallet.

- **Home dashboard:** a coin widget showing Available balance, cash value, and "expiring soon" pill; tapping opens the Wallet.
- **After a food scan:** the scan-result screen shows the earned toast ("+12 🪙 logged") and, if a relevant supplement is recommended, a "save with coins" hint on the product card.
- **After report upload:** the analysis screen confirms the report-upload earn (with tier multiplier shown) and links to recommended products redeemable with coins.
- **Product recommendation cards:** each card can show "Save up to ${X} with your 🪙" based on the user's Available balance and the 30% cap, deep-linking into the coin-enabled checkout.
- **Consultation booking & lab tests:** when the admin partial-payment toggle is on, the coin slider appears in the booking checkout with the same cap rules and the consult/lab burn-trigger lifecycle; otherwise the screen shows coins-earned-only messaging.
- **Referral screen:** alongside the existing premium-grant offers (referrer 1 month free, referee 2 weeks free), a coin bonus line item is shown with its fraud-gating note ("bonus credited after your friend's first logged action").
- **Checkout:** the coin slider (see §1.4 and the Redemption subsection) is the primary spend surface.
- **Points & Levels screen:** a clarifying cross-link distinguishes status Points (XP) from spendable HealthCoins, and shows how the user's Level multiplier boosts coin earning.

#### HealthCoins — Market & Competitor Analysis & Recommended Features

This subsection benchmarks the HealthCoins design against real-world coin/rewards programs (web research, June 2026) and lists evidence-backed features recommended for the app. It complements Section 15 (gamification) and Section 20 (Competitive Analysis), focusing specifically on the coin/loyalty economy.

##### Comparable Programs (Coin / Rewards → Redemption)

| Program                                                  | Model                                                                     | Earning                                                                                                        | Redemption                                                                                                           | Expiry            | Relevance to HealthCoins                                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Flipkart SuperCoins**                            | E-commerce coin wallet (closest analogue to our "Amount + Coin")          | 2–4 coins per ₹100 spent,**capped per order** (50–100/order); also games, brand partners, credit card | **1 SuperCoin = ₹1**, applied as a direct discount toggle on the payment page; also vouchers/partners         | ~12 months        | Validates our exact mechanic: fixed value, checkout discount toggle, per-order cap, ~12-month expiry |
| **HealthifyMe** (direct competitor)                | Purchase-based health coins                                               | Earned on orders + referral credits                                                                            | **Capped at ~4% of order value**; "no cash value," non-transferable; not earned on gift-card purchases         | **30 days** | Direct competitor — their redemption cap (4%) is far lower than our 30% default                     |
| **Vitality** (Discovery / John Hancock / Manulife) | **Two-track: Vitality Points (status) + Vitality Bucks (currency)** | Health activities, screenings, weekly workout targets                                                          | Bucks → gift cards/devices; weekly**Vitality Wheel** spin; Bronze→Platinum status affects rewards & premiums | Program-defined   | Validates our Points-vs-Coins separation, spin wheel, and tiered status                              |
| **Sweatcoin** (~120M users)                        | Tokenized steps                                                           | 1,000 verified steps = 1 coin (−5% fee)                                                                       | Marketplace of**600+ partners**, gift cards, charity, occasional cash                                          | Program-defined   | Earn-on-activity + partner-marketplace redemption                                                    |
| **StepBet**                                        | Commitment / "bet-on-yourself"                                            | Wager $40–80, hit personalized step goals                                                                     | Win cash from the pooled pot (~25% platform fee)                                                                     | Per challenge     | Optional commitment-device mechanic for deep engagement                                              |
| **Evidation** (Achievement)                        | Points for tracked health actions                                         | Steps, sleep, food logging, meditation (via Apple Health/Fitbit/etc.)                                          | ~$10 per 10,000 points                                                                                               | Program-defined   | Multi-source health-action earning model                                                             |

##### Where HealthCoins Already Aligns With the Market

- **Two-track currency:** HealthCoins (currency) vs Points/XP (status) mirrors Vitality's Vitality Bucks vs Vitality Points — a proven separation.
- **Fixed value + checkout discount + per-order cap + 12-month expiry:** matches Flipkart SuperCoins almost exactly (1 coin = fixed currency value, applied as a checkout discount, capped per order, ~1-year expiry).
- **Variable rewards, streaks, tiered earn multipliers:** spin-the-wheel (Vitality), streaks/badges (MyFitnessPal), and status tiers are all standard in-market mechanics.
- **Loyalty accounting discipline:** industry best practice confirms our approach — rolling expiry, breakage tracking, the liability formula `Liability = Outstanding Points × Cost-Per-Point × Ultimate Redemption Rate (URR)`, a healthy redemption band of **20–40%**, and the principle of raising the **earn** rate (not the redemption discount %) at higher tiers — which is exactly what our Level earn multipliers do.

##### Calibration Recommendation: Redemption Cap

- **Current spec default:** 30% of product subtotal (admin-configurable via `redemption_cap_percent`).
- **Market reality:** HealthifyMe caps redemption at ~4% of order value; Flipkart caps coins-per-order rather than using a percentage.
- **Recommendation:** consider lowering the default cap to **10–15%** to better protect gross margin while remaining more generous than the closest competitor. This is a **default-value change only** — no structural change to the engine, since the cap is already admin-configurable. (Left at 30% in the spec pending product decision.)

##### Recommended Features to Implement (evidence-backed, prioritized)

1. **Challenges & competitions** — the most engaging mechanic; e.g. "Lose It! Challenge" increases adherence by making repetitive tracking competitive. Tie challenge completion to HealthCoin payouts (already in the Earning Map, §4/§6). *(High impact)*
2. **Badges + progress bars** — achievement badges boost engagement by ~40%; progress bars/goals are users' most-preferred gamification element. Surface coin progress as a bar in the Earning Center.
3. **Spin-the-wheel / variable rewards** — proven by Vitality's Wheel; already specified (§9) under a server-capped EV budget.
4. **Social sharing** — sharing progress drives ~25% higher engagement; reward shares with coins (already in §6) and add shareable coin-milestone cards.
5. **Partner marketplace redemption** — Sweatcoin's 600+ partners extend coin utility beyond our own store; a phased "redeem with partners" catalog increases perceived value (future enhancement).
6. **"Bet-on-yourself" commitment challenges** (StepBet-style) — optional, opt-in stake-and-win challenges for the deepest engagement segment.
7. **Streak-fatigue protection** — MyFitnessPal users often disengage after a broken streak; our **streak-freeze token** (§3) already mitigates this — keep it and surface it prominently.

##### Sources

- [9 Apps That Pay You to Exercise (Sweatcoin, Paceline, Evidation, Runtopia)](https://thinksaveretire.com/get-paid-to-workout-9-apps-that-pay-you-to-exercise/)
- [How Vitality Works — Vitality Group](https://www.vitalitygroup.com/insights/how-vitality-works/)
- [Flipkart SuperCoins — multi-brand reward ecosystem](https://stories.flipkart.com/flipkart-supercoins)
- [HealthifyMe — refund/coins policy (redemption cap, expiry)](https://store.healthifyme.com/en-us/policies/refund-policy)
- [Sweatcoin vs StepBet — models compared](https://www.alibaba.com/product-insights/sweatcoin-app-vs-stepbet-for-turning-steps-into-real-world-weight-loss-motivation.html)
- [Gamification features for mHealth — StriveCloud](https://www.strivecloud.io/blog/gamification-features-mhealth)
- [How MyFitnessPal leverages gamification for retention — Trophy](https://trophy.so/blog/myfitnesspal-gamification-case-study)
- [Loyalty program liability &amp; breakage — Brandmovers](https://blog.brandmovers.com/what-cfos-need-to-know-about-loyalty-program-liability-in-2026)

---

### N. Wearable & Fitness-Band Health Tracking (First-Party Smart Watch & Band + Universal Compatibility)

> **Naming note:** "Vitala Watch" and "Vitala Band" are working placeholder names for the company's first-party devices — replace with the final brand at productization.

#### Feature Description

This feature delivers our own **first-party wearable hardware** — a premium **Vitala Watch** and an affordable **Vitala Band** — together with a companion experience that also offers **universal compatibility** with Apple Watch (HealthKit), Wear OS / Google Health Connect, Fitbit, Garmin, Samsung Health, and popular India brands (Mi/Xiaomi, Noise, boAt, Amazfit), down to a fully functional phone-only mode. It tracks everything measurable across three contexts — all-day passive vitals, exercise/workouts, and sports (cricket, football, badminton, kabaddi, tennis, and more) — and from those signals calculates derived values such as real-activity TDEE, calories burned, VO2max, training load, and recovery/readiness. That continuous, real-world data closes the high-value loop at the heart of the app: real activity feeds **net calories** (E) and **real TDEE** (B), making nutrition guidance (C, E), medical analysis (G), goals (B), dashboards (H), and HealthCoins rewards (M) materially more accurate. Throughout, we are explicit about what is **sensor-measured** versus **algorithm-estimated**.

#### First-Party Devices — Our Smart Watch & Fitness Band

Our platform ships **first-party wearable hardware** — a premium **Vitala Watch** and an affordable **Vitala Band** — built and tuned for this app. Owning the hardware lets us guarantee a clean, high-frequency stream of health data (heart rate, HRV, SpO2, sleep, skin temperature, activity) directly into the nutrition and medical engines, with no third-party rate limits or data gaps. First-party devices are the *recommended* path for the best accuracy, but they are never required — the Universal Compatibility layer (below) means a user on any Apple Watch, Wear OS, Fitbit, Garmin, Samsung, or Mi/Noise/boAt/Amazfit device can connect equally.

The hardware is designed for the **India market first**: aggressive price tiers against Mi/Noise/boAt, made-for-India sizing and straps, regional-language watch faces and voice, UPI-based checkout in the Product Store (Section J), and tolerance for Indian conditions (heat, humidity, dust, sweat-heavy sports like cricket and kabaddi).

##### Product Line & Positioning

We sell **two device families**, each in tiers, to cover the full Indian price ladder from budget bands to premium smart watches.

- **Fitness Band line ("Vitala Band")** — lightweight, long battery, AMOLED strip display, no built-in GPS (uses connected-GPS via phone). Targets the Mi Smart Band / Noise / boAt band segment. The mass-market entry point and the device most likely bundled with a subscription.
- **Smart Watch line ("Vitala Watch")** — full round AMOLED display, built-in GPS, the full sensor suite including ECG and skin temperature, on-wrist workout/sport tracking, contactless payments-ready. Competes with Noise/boAt/Amazfit smart watches at the value end and Samsung/Apple at the premium end.

**Positioning vs the India market**

| Our model        | Roughly competes with                                  | Our angle                                                                                  |
| ---------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Vitala Band      | Mi Smart Band, Noise, boAt bands                       | Same price band, but data feeds a real AI nutrition + medical engine, not just step counts |
| Vitala Watch SE  | Noise/boAt/Amazfit smart watches                       | Built-in GPS + medical-grade analysis integration at value pricing                         |
| Vitala Watch Pro | Samsung Galaxy Watch, Apple Watch SE/lower Apple Watch | Premium sensors (ECG, SpO2, skin temp) at well below Apple pricing, India-localized        |

##### Device Comparison Table

| Model                      | Form factor                                                     | Key sensors                                                                                                                               | Display                                           | Battery (typical)                         | Water resistance     | GPS                                                   | Price tier (INR)             |
| -------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------------------- | -------------------- | ----------------------------------------------------- | ---------------------------- |
| **Vitala Band**      | Slim band, swappable strap (~20–24g)                           | Optical HR (PPG), SpO2, 3-axis accelerometer, skin-temperature                                                                            | 1.5" AMOLED strip, up to 200 nits                 | 10–14 days (≈5 days always-on)          | 5 ATM                | Connected GPS (via phone)                             | Budget — ₹1,999–₹3,499   |
| **Vitala Watch SE**  | Round watch, 42mm                                               | Optical HR (PPG), SpO2, accelerometer + gyroscope, skin-temperature, altimeter                                                            | 1.32" round AMOLED, up to 600 nits                | 7–10 days (≈2 days always-on)           | 5 ATM                | Built-in GNSS (GPS/GLONASS)                           | Mid — ₹4,999–₹7,999      |
| **Vitala Watch Pro** | Round watch, 46mm, premium build (metal frame, sapphire option) | Optical HR (PPG),**ECG**, SpO2, accelerometer + gyroscope, skin-temperature, altimeter/barometer, ambient light, optional always-on | 1.43" round AMOLED, up to 1000 nits, optional AOD | 4–6 days (≈1.5–2 days always-on + GPS) | 5 ATM (swim-tracked) | Built-in multi-band GNSS (GPS/GLONASS/Galileo/BeiDou) | Premium — ₹9,999–₹15,999 |

> **Note:** Battery figures are *typical-use* estimates; heavy GPS, always-on display, and continuous SpO2/HR raise drain. The companion app shows a live battery estimate and a "days remaining" projection based on the user's actual usage pattern.

##### Sensor Suite — What Each Sensor Enables

| Sensor                             | Devices          | Status                    | What it enables in the app                                                                                                               |
| ---------------------------------- | ---------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Optical heart-rate (PPG)** | All              | Measured                  | Continuous & resting HR, HR zones in workouts, input to HRV, stress, calorie-burn and VO2max estimates                                   |
| **SpO2 (blood oxygen)**      | All              | Measured (wellness-grade) | Spot + overnight blood-oxygen trends; altitude/sleep-quality signals; flags for clinician review (not a diagnosis)                       |
| **3-axis accelerometer**     | All              | Measured                  | Steps, distance (estimated), floors, sleep movement, auto activity/workout detection, sets/reps cadence                                  |
| **Gyroscope**                | Watches          | Measured                  | Better stroke/rep detection, swimming laps, gesture controls, motion-rich sports (cricket/badminton/tennis swings)                       |
| **Skin-temperature**         | All              | Measured (relative)       | Overnight skin-temp*baseline deviation*; recovery/illness and (for users who opt in) cycle-tracking signals                            |
| **ECG (electrical heart)**   | Vitala Watch Pro | Measured                  | On-demand single-lead ECG; rhythm classification incl. possible atrial-fibrillation flag for clinician review (screening, not diagnosis) |
| **Altimeter / barometer**    | Watches          | Measured                  | Floors climbed, elevation gain on routes, more accurate stair/hike effort                                                                |
| **Built-in GNSS / GPS**      | Watches          | Measured                  | Standalone route maps, pace, distance for outdoor runs/cycling/walks without a phone                                                     |
| **Ambient light**            | Vitala Watch Pro | Measured                  | Auto-brightness, display battery savings                                                                                                 |

**Estimated (algorithm-derived) values — not directly sensed:** calories burned / active energy, real-activity **TDEE**, **VO2max**, training load, recovery/readiness score, stress score, and sleep-stage breakdown. These are computed from the measured signals above (HR, HRV, motion, skin temp) plus the user's profile (age, sex, height, weight, fitness level from Goal Planner, Section B). The honesty labeling carries through to every screen — see the closing honesty note.

##### Companion App Role

The companion app (this same AI Health & Nutrition app) is the control center for every first-party device and the hub through which all wearable data — first-party or third-party — flows into Daily Nutrition Tracker (E), Health Reports (F), AI Medical Analysis (G), and the Health Dashboard (H).

- **Pairing & onboarding flow:** Bluetooth LE pairing via QR/serial scan or "nearby device" detection → guided setup (wrist hand, dominant hand, skin tone calibration for PPG, regional language) → permission grants (HealthKit / Health Connect where relevant) → baseline calibration walk → device added to Health Dashboard. Typical pairing under 60 seconds.
- **Firmware OTA updates:** Background download of signed firmware; user-approved install over Wi-Fi/BLE with battery and "keep on charger" safeguards; changelog and rollback shown in-app; staged rollout so issues are caught early.
- **Watch faces / band display customization:** Library of watch faces and band layouts (including India-festival and regional-language faces); user picks complications/widgets — e.g., net calories (from E), steps, HR, next meal/hydration reminder, HealthCoins balance (M).
- **On-device workout start:** Start/stop any workout or sport from the wrist or the phone; auto-detect for common activities; live HR-zone and pace glances during the session.
- **Notifications / alerts mirroring:** Mirror phone calls, messages, and app notifications to the wrist (watches; glanceable on band); health alerts (high/low HR, irregular-rhythm flag, SpO2 dip, inactivity).
- **Find-my-device:** Ring/vibrate the device from the phone (and locate the phone from the watch); last-known location for GPS watches.
- **Battery & sync status:** Live battery %, projected days remaining, last-sync time, and a manual "sync now"; clear indicator if data is stale so the engines never silently use old data.

##### Sold via the Product Store (Section J)

First-party devices are sold and fulfilled through the in-app **Product Store (Section J)**, with India-friendly checkout (UPI, cards, EMI, COD where available).

- **Bundles:** "Device + Premium Subscription" packs — e.g., Vitala Band + 6/12 months Premium, Vitala Watch SE/Pro + 12 months Premium — priced below buying separately. Premium unlocks the deepest derived analytics (real-activity TDEE, recovery/readiness, advanced reports).
- **HealthCoins toward the device (Section M):** Earned HealthCoins are redeemable against device purchase, subject to the **standard 30% cap** — HealthCoins may cover at most **30% of the device price**, with the remainder paid via normal payment methods. The cap and live INR value are shown at checkout.
- **Warranty & returns:** Standard manufacturer warranty (e.g., 1 year on the device, 6 months on straps/accessories), India-serviceable; defined return/replacement window per the Product Store policy; OTA-supported lifecycle so devices keep improving after purchase.

##### On-Device Experience

The device is useful on its own and richer when paired to the phone.

- **Quick stats at a glance:** Steps, HR, SpO2 (on demand), calories burned (estimated), active minutes, sleep summary, net-calorie tile (synced from E), HealthCoins balance.
- **Start a workout / sport:** One-tap start for running, cycling, walking, gym, yoga, HIIT, swimming, and India-popular sports (cricket, football, badminton, tennis, kabaddi, basketball, dance); GPS route on watches, HR zones live.
- **Reminders:** Move/stand reminders, hydration nudges, stress/breathe prompts, medication/meal reminders (tied to E and the meal assistant in C).
- **Call / message glances:** Caller ID, message previews, quick replies/emojis (watches); call/notification buzz on the band.
- **Standalone vs paired:** Works **standalone** for core tracking (steps, HR, SpO2, sleep, on-device workouts; GPS on watches) and stores data locally; on next sync, everything flows to the app. **Paired**, it gains live notifications, real-time engine feedback (e.g., "you've hit your move goal — net calories updated"), and full medical/nutrition analysis.

##### Honesty Note — Measured vs Estimated

We are explicit, on every device and screen, about what is **sensor-measured** versus **algorithm-estimated**. Estimates are useful and improve with more of your data, but they are not lab measurements.

| Category                                | Examples                                                                                                                                                                          | How we treat it                                                                                                                       |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Measured (directly sensed)**    | Heart rate, resting HR, raw SpO2, steps, ECG trace (Pro), skin temperature, GPS distance/pace, elevation                                                                          | Reported as data; medical signals (SpO2, ECG/irregular rhythm) are**screening flags for clinician review, not diagnoses**       |
| **Estimated (algorithm-derived)** | Calories burned / active energy, real-activity**TDEE**, **VO2max**, training load, recovery/readiness, stress score, sleep stages, distance from steps (band, no GPS) | Labeled "**estimate**" in the UI; accuracy improves as the engine learns your HR/motion patterns and confirmed profile data (B) |

This honesty is the whole point of owning the data pipeline: continuous, well-labeled **measured** signals make the **estimated** values — and therefore net calories (E), real TDEE (B), and deficiency/risk signals (G) — meaningfully more accurate than profile-only guesses.

#### Universal Compatibility & Data Sync

**Design promise — "Bring any device."** Section N is hardware-agnostic. We sell our own first-party Vitala Watch and Vitala Band (Section J), but the feature is engineered so that *any* user — on Apple Watch, a Wear OS device, Fitbit, Garmin, Samsung, a budget India band (Mi/Xiaomi, Noise, boAt, Amazfit), or no wearable at all — can connect and get a working Health Dashboard (H), real-activity TDEE (B), net-calorie tracking (E), and the deficiency/risk signals that feed AI Medical Analysis (G). The more continuous data we receive, the more accurate the guidance; but the floor is "phone-only still works."

##### Supported Platforms & Brands — Compatibility Matrix

The table below states **how we connect** to each ecosystem and **what metrics we can read** from it. Availability of any given metric depends on the user's specific device model and sensor set; see "Graceful Degradation" below.

| Platform / Brand                                         | How we connect                                                                                                                                        | Metrics we read                                                                                                                                                                                                                                                                 |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Vitala Watch / Vitala Band** (first-party)       | **Native BLE GATT** (direct pairing) + cloud account sync; OTA firmware channel                                                                 | Full set: steps, distance, floors, HR, resting HR, HRV, SpO2, skin temperature, sleep stages, stress, active minutes, calories (active + total), workouts with GPS + HR zones, sports auto-detect, battery/firmware state. Highest fidelity, near-real-time.                    |
| **Apple Watch / iPhone**                           | **Apple HealthKit** (on-device read; user grants per-type scopes)                                                                               | Steps, distance, flights climbed, HR, resting HR, HRV (SDNN), SpO2, sleep analysis, active energy, basal energy, workouts (type + route via HealthKit), VO2max (Apple estimate), respiratory rate, wrist temperature (where exposed).                                           |
| **Wear OS** (Pixel Watch, OnePlus, TicWatch, etc.) | **Google Health Connect** (Android system data layer)                                                                                           | Steps, distance, floors, HR, resting HR, HRV, SpO2, sleep sessions + stages, active calories, total calories, exercise sessions, VO2max (where written), respiratory rate.                                                                                                      |
| **Fitbit**                                         | **Fitbit Web API** (OAuth 2.0, cloud)                                                                                                           | Steps, distance, floors, HR + resting HR, HRV, SpO2, sleep stages, active zone minutes, calories, exercise/activity logs, skin temp variation (where available).                                                                                                                |
| **Garmin**                                         | **Garmin Health API** (OAuth, cloud push/pull)                                                                                                  | Steps, distance, floors, HR, resting HR, HRV, SpO2 (Pulse Ox), Body Battery, stress, sleep stages, calories, detailed activities with GPS + HR zones + laps, VO2max + training load + recovery (Garmin estimates).                                                              |
| **Samsung**                                        | **Samsung Health** (Android; via Health Connect bridge + Samsung Health SDK where available)                                                    | Steps, distance, floors, HR, resting HR, SpO2, sleep stages, stress, active calories, exercises/workouts, body composition (if Galaxy scale paired).                                                                                                                            |
| **Amazfit / Zepp**                                 | **Zepp / Zepp Health Connect integration** (Health Connect on Android; cloud where exposed)                                                     | Steps, distance, HR, resting HR, SpO2 (blood oxygen), sleep stages, PAI/stress, calories, workout sessions, VO2max (Zepp estimate).                                                                                                                                             |
| **Mi / Xiaomi**                                    | **Mi Fitness (Xiaomi Wear) → Google Health Connect**                                                                                           | Steps, distance, HR, resting HR, SpO2, sleep, calories, workout sessions (subject to what the Mi app writes to Health Connect).                                                                                                                                                 |
| **Noise / boAt** (India brands)                    | **Google Health Connect** where the companion app writes to it (NoiseFit / boAt Crest); **partner SDK** where a direct integration exists | Steps, distance, HR (where exposed), SpO2 (where exposed), sleep, calories, basic workout logs. Coverage varies by model and app version.                                                                                                                                       |
| **Generic Android wearable**                       | **Google Fit / Google Health Connect** aggregation                                                                                              | Whatever the device's app contributes to Health Connect — typically steps, HR, sleep, calories.                                                                                                                                                                                |
| **Generic Apple ecosystem**                        | **Apple Health** aggregation                                                                                                                    | Whatever any app/device contributes to Apple Health — steps, HR, sleep, energy, workouts.                                                                                                                                                                                      |
| **Phone-only — no wearable**                      | **Built-in phone pedometer / motion sensors** (Apple CoreMotion, Android Sensor/Health Connect)                                                 | Steps, distance (motion-derived), floors (barometer where present), active minutes (motion classification), GPS-based outdoor workout distance/pace/route, manually logged workouts and sports.**No HR, SpO2, HRV, sleep stages, or skin temperature** (no wrist sensor). |

> **Connection types at a glance.** *Native BLE* = our hardware only (lowest latency, richest data). *On-device platform store* (HealthKit / Health Connect) = no cloud round-trip, user grants scopes locally. *Cloud API* (Fitbit, Garmin) = server-to-server via OAuth, periodic sync. *Phone sensors* = always available, no wearable required.

##### Aggregation Layer — One Normalized Health Model

All sources feed a single **Normalized Health Data Model (NHDM)**: a canonical schema with fixed units (steps as count, distance in metres, energy in kcal, HR in bpm, temperature in degrees C, timestamps in UTC with the user's IANA timezone retained). Every raw sample is tagged with **provenance**: `source_device`, `source_platform`, `metric_type`, `start_time`, `end_time`, `value`, `granularity` (instantaneous vs interval vs daily-summary), and `confidence`. This is the single layer that Goal Planner (B), Daily Nutrition Tracker (E), Health Reports (F), AI Medical Analysis (G), and the Health Dashboard (H) read from — they never touch raw vendor payloads.

**Source-of-truth priority.** When multiple sources report the same metric for an overlapping window, we resolve by a per-metric priority order, defaulting to:

1. **Vitala Watch / Band** (we know the exact sensor, firmware, and sampling rate).
2. **A worn wrist wearable** the user has marked as primary (Apple Watch, Garmin, Fitbit, etc.).
3. **Other connected wearables.**
4. **Phone sensors / platform aggregator** (Google Fit, Apple Health daily summaries).

The user can override the primary device per category (e.g., "use Garmin for workouts, use Vitala Band for sleep").

**Deduplication.** The core risk in any multi-source health model is double-counting (phone reports ~4,000 steps while the watch also reports ~4,200 for the same hour). NHDM deduplicates by:

- **Same-metric, overlapping-window collapse:** for any metric + time window, keep exactly one contributing source per the priority order; suppress the rest from totals (they remain stored and visible as "alternate sources," never summed).
- **Workout vs passive de-overlap:** a logged/auto-detected workout (e.g., a 30-min run) takes precedence over passive step/calorie counting for the same window, so a run is not counted both as "steps calories" and "workout calories."
- **Daily-summary vs sample reconciliation:** if a source provides only a daily total (some budget bands) while another provides minute-level samples, the higher-granularity source wins for the overlap and the summary is used only to backfill gaps.

**Conflict resolution.** When values disagree but neither clearly supersedes the other (e.g., two wrist wearables both worn), we (a) prefer the higher-priority / higher-`confidence` source for the displayed value, (b) flag large divergences (configurable threshold) in Health Reports (F) rather than silently picking, and (c) never average physiologically distinct signals (we don't average two HRV readings into a fictional third).

**Gap-filling.** Continuity matters for TDEE and trends, so gaps are filled with clearly labelled, lower-confidence estimates:

- **Step / calorie gaps** (watch off-wrist, charging): backfill from phone motion sensors for the same window where available.
- **Resting metabolic baseline:** when no device reports basal energy, compute BMR from the Goal Planner (B) profile and apply it for uncovered hours, marked `estimated`.
- **Sleep gaps:** if the wrist device wasn't worn, sleep is shown as "not recorded" rather than guessed.
- Every gap-filled value carries a visible **"estimated"** tag and is down-weighted in confidence so downstream features (B/E/G) can treat it accordingly.

##### Sync Mechanics

| Source type                                       | Sync model                                                                                                       | Latency              | Notes                                                                       |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------- | --------------------------------------------------------------------------- |
| **Vitala Watch / Band**                     | **Real-time / near-real-time over BLE** while connected; cloud mirror on reconnect                         | Seconds              | Live HR during workouts, instant ring updates.                              |
| **Apple HealthKit / Google Health Connect** | **Background observers** (HealthKit background delivery / Health Connect change tokens) + on-app-open pull | Minutes              | On-device; no vendor cloud dependency.                                      |
| **Fitbit / Garmin (cloud APIs)**            | **Periodic background sync** (scheduled pulls + webhook/push where supported)                              | Typically 15–60 min | Respects vendor rate limits and OAuth token refresh.                        |
| **All sources**                             | **Manual pull-to-sync**                                                                                    | On demand            | "Sync now" forces an immediate refresh.                                     |
| **Vitala device offline**                   | **On-device buffering**, then sync on reconnect                                                            | Deferred             | Watch/Band store data locally (multi-day) and flush when BLE/Wi-Fi returns. |

- **Offline buffering:** our hardware records continuously without a phone nearby and uploads on reconnect; the companion app also queues outbound writes (e.g., manual sport logs) when the phone is offline and reconciles later.
- **Multi-device per user:** a single account may have several connected sources simultaneously (e.g., Vitala Band for sleep + iPhone steps + Garmin for cycling). The aggregation layer dedupes across all of them under one identity, and the user manages the device list and per-category primaries in settings.

##### Permissions, Scopes & Graceful Degradation

**Per-platform permission model.** We request the **minimum read scopes** needed for the metrics a user enables, with a clear explanation of why each is used (TDEE accuracy, net calories, medical signals). Scopes are read-only unless the user explicitly enables write-back (e.g., logging a meal's calories back into Apple Health).

| Platform                                      | Permission mechanism                                                     | Scopes / data types requested (read)                                                                                                                      |
| --------------------------------------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Apple HealthKit**                     | Per-type iOS consent sheet                                               | Steps, distance, flights, active + basal energy, HR, resting HR, HRV, SpO2, sleep analysis, workouts + route, respiratory rate, wrist temperature, VO2max |
| **Google Health Connect**               | Per-type Android consent + Health Connect permission screen              | Steps, distance, floors, active + total calories, HR, resting HR, HRV, SpO2, sleep + stages, exercise sessions, VO2max, respiratory rate                  |
| **Fitbit Web API**                      | OAuth 2.0 consent                                                        | `activity`, `heartrate`, `sleep`, `oxygen_saturation`, `respiratory_rate`, `temperature`, `profile`                                         |
| **Garmin Health API**                   | OAuth consent + partner approval                                         | Dailies, epochs, sleeps, stress, body-battery, HRV, Pulse Ox, activities (GPS/HR), user metrics (VO2max)                                                  |
| **Samsung Health**                      | Samsung Health permission dialog / Health Connect                        | Steps, HR, resting HR, SpO2, sleep, exercise, body composition                                                                                            |
| **Amazfit/Zepp, Mi/Xiaomi, Noise/boAt** | Google Health Connect consent (and partner SDK consent where applicable) | Whatever the companion app writes to Health Connect (typically steps, HR, SpO2, sleep, calories, workouts)                                                |
| **Phone sensors**                       | OS motion/activity + location (for GPS workouts) permission              | Steps/motion, distance, floors (barometer), GPS route during active workouts only                                                                         |

**Graceful degradation.** The app never blocks on a missing capability — it adapts:

- **Metric not supported by the device** (e.g., a band with no SpO2 sensor, or any phone-only user for HR/HRV/sleep): the metric tile is shown as **"Not available on your device"** with a one-tap path to add a compatible device or buy a Vitala Watch/Band (Section J). It is *not* shown as zero.
- **Scope denied:** the corresponding feature degrades to the next-best source (e.g., HR denied on phone path → HR-based calorie estimate falls back to step/MET-based estimate, clearly labelled `estimated`).
- **Confidence cascades downstream:** every derived value (real-activity TDEE in B, net calories in E, readiness/recovery, deficiency signals in G) inherits the confidence of its weakest input, so guidance is appropriately hedged when data is sparse.

##### India Reality — Phone-Only & Budget-Band Mode

A large share of Indian users have **no wearable** or a **budget band** that exposes limited data. Section N is explicitly designed for this floor, not just the premium case.

- **Phone-only mode is a first-class experience, not a fallback.** Using only the phone's built-in pedometer and motion sensors (Apple CoreMotion / Android Health Connect + Sensor APIs), we deliver: **steps, walking/running distance, floors (where a barometer exists), active minutes, GPS-tracked outdoor workouts (walk/run/cycle with route, pace, distance), and manual logging of any sport or activity** (cricket, football, badminton, kabaddi, gym, yoga, etc.) with MET-based calorie estimates.
- **What you get without a wearable — stated up front:**

| Available phone-only                            | Requires a wrist wearable                          |
| ----------------------------------------------- | -------------------------------------------------- |
| Steps, distance, floors, active minutes         | Continuous & resting heart rate                    |
| GPS outdoor workout (route/pace/distance)       | HRV, stress, readiness/recovery                    |
| Manual sport/workout logging + MET calories     | SpO2 (blood oxygen)                                |
| Real-activity calorie estimate (step/MET-based) | Sleep stages & sleep tracking                      |
| TDEE refined by daily movement (B)              | Skin temperature, continuous workout HR & HR zones |
| Net calories (E) using movement-based burn      | Measured (vs estimated) workout calorie burn       |

- **Budget-band mode (Mi/Noise/boAt/Amazfit):** when such a band only writes a subset (often steps, HR, sleep, calories) to Health Connect, we ingest exactly that subset, label everything by source, and fill the rest from phone sensors and Goal Planner (B) baselines — again with visible confidence so AI guidance stays honest.
- **Low-friction onboarding:** no purchase required to start; users connect Google Health Connect / Apple Health or run pure phone-only in a couple of taps. An always-available, non-blocking upsell explains how adding a Vitala Band/Watch (Section J) unlocks HR, HRV, SpO2, and sleep — and earns HealthCoins (M) for consistent syncing — without ever gating the core nutrition experience behind hardware.

#### What We Track & Calculate — Metric Catalog (All-Day, Exercise, Sports)

This catalog defines the full set of health and fitness data points the app ingests from first-party devices (the **Vitala Watch** and **Vitala Band**) and from connected third-party devices, plus the derived values the app computes from them. Throughout, we are explicit about whether a value is **Measured** (read more or less directly from a sensor) or **Estimated** (modeled/derived using algorithms, demographics, and assumptions). Sensor availability differs by device tier and brand, so any individual metric may be unavailable, lower-fidelity, or vendor-restricted on a given user's hardware; the app gracefully degrades and labels confidence accordingly.

**Honesty principle:** Step counts, heart rate, GPS distance, and time-in-zone are close to measured. **Calorie burn, VO2max, TDEE, training load, recovery/readiness, and fitness age are all estimates** — directionally useful and great for tracking trends over time, but not clinical or lab-grade. We surface them with appropriate caveats and never treat them as medical measurements.

##### 1) All-Day / Passive Metrics

These run continuously in the background from wrist-worn sensors and the phone, requiring no user action. They feed real-activity TDEE, net-calorie accuracy (cross-references E), the Health Dashboard (H), Health Reports (F), and risk/deficiency signals in AI Medical Analysis (G).

| Metric                                         | Measured or Estimated                                                          | Used for                                                               |
| ---------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Steps                                          | Measured (accelerometer step-counting; small algorithmic component)            | Daily activity, move goals, NEAT contribution to TDEE, HealthCoins (M) |
| Distance (walk/run, all-day)                   | Estimated (steps x stride model; GPS-corrected when available)                 | Activity volume, calorie estimation, goal progress                     |
| Floors climbed / elevation                     | Measured (barometric altimeter) where hardware present; else Estimated         | Activity intensity, NEAT, cardio load                                  |
| Active calories                                | Estimated (HR + motion + user profile model)                                   | Net calories (E), real-activity TDEE, deficit/surplus tracking         |
| Total calories (active + BMR)                  | Estimated (BMR formula + active calories)                                      | Real TDEE, Goal Planner (B), net-calorie balance (E)                   |
| Active minutes (moderate/vigorous)             | Estimated (HR + motion thresholds, MET-based)                                  | WHO/ICMR activity targets, weekly goals, HealthCoins (M)               |
| Resting heart rate (RHR)                       | Measured (optical PPG during rest/sleep)                                       | Cardio-fitness trend, recovery, illness/overtraining signal (G)        |
| Continuous heart rate                          | Measured (optical PPG, periodic/continuous sampling)                           | Zones, stress, calorie modeling, anomaly alerts                        |
| Heart-rate variability (HRV)                   | Measured (PPG-derived beat-to-beat intervals)                                  | Recovery/readiness score, stress, autonomic-balance trend              |
| SpO2 / blood oxygen                            | Measured (red/IR optical sensor) — wellness-grade, not medical                | Sleep quality, altitude/respiratory wellness signals (G)               |
| Respiratory rate                               | Estimated (derived from PPG/HRV/motion during rest)                            | Sleep quality, stress, illness/recovery signal                         |
| Skin temperature                               | Measured (peripheral skin-temp sensor; relative deviation, not core temp)      | Sleep, illness onset, menstrual-cycle context                          |
| Stress / relaxation                            | Estimated (HRV + RHR model)                                                    | Stress trends, guided-breathing prompts, recovery context              |
| Sleep duration + stages (light/deep/REM/awake) | Duration Measured; stage classification Estimated (HR/HRV/motion model)        | Sleep quality, recovery/readiness, deficiency/risk context (G)         |
| Inactivity / move reminders                    | Measured trigger (no recent step/motion within window)                         | Sedentary-break nudges, NEAT improvement, HealthCoins (M)              |
| Menstrual-cycle logging                        | Logged + Estimated predictions (self-report; temp/HR-assisted where available) | Cycle-aware nutrition/iron guidance, symptom and phase context (G)     |

##### 2) Exercise / Workout Metrics

Captured per session, in either of two ways:

- **Auto-detection:** The device recognizes when sustained activity begins (e.g., a brisk walk, run, cycle, or elliptical session) using HR + motion signatures and prompts to start/confirm a workout; it can also retroactively log a detected session. Common auto-detected modes: walking, running, outdoor cycling, elliptical, rowing, and generic high-HR cardio.
- **Manual start:** The user selects a sport/activity mode before beginning (recommended for strength, sports, swimming, and anything GPS- or rep-based) for the richest, most accurate per-session data.

| Per-session metric                    | Measured or Estimated                                               | Used for                                               |
| ------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------ |
| Duration / total time                 | Measured (session clock)                                            | Session logging, active minutes, training load         |
| Calories burned (per workout)         | Estimated (HR + MET + motion + profile model)                       | Net calories (E), real-activity TDEE, Goal Planner (B) |
| Average / max heart rate              | Measured (optical PPG, or chest-strap if paired)                    | Intensity, zone analysis, recovery                     |
| HR zones (time in each: Z1–Z5)       | Estimated zone boundaries; Measured time-in-zone                    | Training load, intensity balance, VO2max/fitness trend |
| Pace / speed                          | Measured (GPS) outdoors; Estimated indoors (motion model)           | Performance tracking, splits, calorie modeling         |
| Distance                              | Measured (GPS) outdoors; Estimated (treadmill/indoor model)         | Volume, pacing, calorie estimation                     |
| GPS route / map                       | Measured (GNSS: GPS/GLONASS/Galileo/BeiDou)                         | Route map, elevation profile, segment review           |
| Cadence (steps/min, RPM, strokes/min) | Measured (accelerometer/gyro)                                       | Running form, cycling/swim efficiency                  |
| Laps / splits                         | Measured (auto by distance/lap or manual)                           | Pacing analysis, interval performance                  |
| Elevation gain                        | Measured (barometric altimeter) where present; else Estimated (GPS) | Effort/load, hill performance, calorie adjustment      |
| Sets / reps / weight (strength)       | Auto-rep Estimated (motion pattern); weight user-logged             | Strength volume, progressive-overload tracking         |
| Recovery heart rate (post-exercise)   | Measured (HR drop in first 1–2 min after stop)                     | Cardio-fitness indicator, readiness, fitness-age input |

##### 3) Sports & Activities

A broad, India-aware library of sport modes. Each mode tunes HR-zone weighting, motion/GPS handling, and the calorie model to the activity. For team and racquet sports, the device cannot reliably count goals, runs, or points — it tracks the physiological and movement load of playing, with the activity-specific primary metric below. Calorie burn for every mode is an **estimate**.

| Sport / Activity         | What's tracked                                                                    | Primary metric                   |
| ------------------------ | --------------------------------------------------------------------------------- | -------------------------------- |
| Cricket                  | Duration, HR, HR zones, active vs idle time, estimated calories, steps            | Active minutes + calories (est.) |
| Football / Soccer        | Duration, HR zones, GPS distance covered, sprints/high-intensity bursts, calories | GPS distance + HR zones          |
| Badminton                | Duration, HR, HR zones, active minutes, calories                                  | HR zones + calories (est.)       |
| Tennis                   | Duration, HR, HR zones, active minutes, calories                                  | HR zones + calories (est.)       |
| Table tennis             | Duration, HR, active minutes, calories                                            | Active minutes + calories (est.) |
| Kabaddi                  | Duration, HR, HR zones, high-intensity bursts, calories                           | HR zones + calories (est.)       |
| Basketball               | Duration, HR zones, GPS distance (outdoor), bursts, calories                      | HR zones + calories (est.)       |
| Volleyball               | Duration, HR, HR zones, active minutes, calories                                  | HR zones + calories (est.)       |
| Running — outdoor       | Duration, GPS distance, pace, splits, cadence, HR zones, elevation, calories      | GPS pace + distance              |
| Running — treadmill     | Duration, distance (est.), pace (est.), cadence, HR zones, calories               | HR zones + cadence               |
| Walking                  | Duration, steps, distance, pace, HR, calories                                     | Steps + distance                 |
| Cycling — outdoor       | Duration, GPS distance, speed, route, elevation gain, HR zones, calories          | GPS distance + speed             |
| Cycling — indoor / spin | Duration, cadence (RPM), HR zones, calories                                       | HR zones + cadence               |
| Swimming (water-lock on) | Duration, laps, distance (pool length), strokes/cadence, SWOLF, calories          | Laps/distance + SWOLF            |
| Gym / Strength           | Duration, sets/reps (auto-est.), weight (logged), HR, rest time, calories         | Sets/reps + volume               |
| Yoga                     | Duration, HR, HRV/relaxation, calories                                            | Duration + HR/relaxation         |
| HIIT                     | Duration, HR zones, work/rest intervals, peak HR, calories                        | HR zones + interval count        |
| Dance / Zumba            | Duration, HR zones, active minutes, calories                                      | HR zones + calories (est.)       |
| Skipping / Jump rope     | Duration, jump count (est.), HR zones, calories                                   | Jump count + HR zones            |
| Hiking                   | Duration, GPS distance, elevation gain, HR, calories                              | GPS distance + elevation         |
| Cardio (generic)         | Duration, HR zones, calories                                                      | HR zones + calories (est.)       |
| Other workout            | Duration, HR, HR zones, motion, calories                                          | Duration + HR zones              |

##### Derived Calculations

From the measured signals above, the app computes higher-level health and fitness values. **Every metric in this subsection is an estimate.** They are most valuable as personalized trends tracked over weeks and months, not as single-point absolute truths. We display confidence/quality indicators and explain accuracy limits in-app.

**Real-activity TDEE (Total Daily Energy Expenditure)** — *Estimate*

- **What it is:** Your true daily calorie expenditure built from measured activity rather than a static formula: BMR (Mifflin-St Jeor / ICMR-aware) + measured all-day movement + logged workouts/sports + NEAT.
- **Feeds:** Goal Planner (B) replaces or refines its static TDEE with this rolling real-activity value; Daily Nutrition Tracker (E) uses it for accurate net calories (intake − expenditure).
- **Accuracy limits:** Active-calorie estimation has typical error bands of roughly ±10–20% depending on sensor quality, fit, and activity type. We recommend using a trailing 7–14 day average rather than reacting to any single day.

**Total Daily Energy Expenditure (daily roll-up)** — *Estimate*

- **What it is:** The per-day sum of BMR + active calories + exercise/sport calories, surfaced on the Health Dashboard (H) and in Health Reports (F).
- **Accuracy limits:** Inherits the calorie-model error band above; most reliable when the device is worn consistently, including during sleep and workouts.

**VO2max estimate (cardio-fitness)** — *Estimate*

- **What it is:** A modeled estimate of maximal oxygen uptake derived from the HR-to-pace relationship during outdoor walks/runs (with GPS), plus RHR, age, sex, and weight.
- **Used for:** Cardio-fitness level, fitness-age, training guidance, longitudinal fitness tracking.
- **Accuracy limits:** Wrist-based VO2max is an approximation, not a lab graded-exercise test (which is the true gold standard). It needs GPS-based outdoor effort to calibrate; treadmill-only or low-effort users get lower-confidence values. Best read as a trend.

**Training load / intensity** — *Estimate*

- **What it is:** A weighted measure of recent training stress combining duration, time-in-HR-zone, and intensity across workouts and sports, typically aggregated over a rolling 7-day window.
- **Used for:** Balancing easy/hard days, flagging over- or under-training, contextualizing recovery.
- **Accuracy limits:** Depends on consistent HR capture; strength and intermittent sports (cricket, kabaddi) are harder to load-score accurately than steady cardio.

**Recovery & readiness score** — *Estimate*

- **What it is:** A daily 0–100 style score blending overnight HRV, RHR, sleep duration/stages, skin-temperature deviation, respiratory rate, and recent training load.
- **Used for:** Guiding workout intensity for the day, recovery-aware nutrition prompts (cross-references C/E), illness/overtraining early signals (G).
- **Accuracy limits:** Requires consistent overnight wear; highly individual, so the personalized baseline matters more than the absolute number. Not a medical diagnostic.

**Fitness age / cardio-fitness level** — *Estimate*

- **What it is:** Your estimated VO2max mapped against population norms for your age and sex, expressed as a "fitness age" and a cardio-fitness category (e.g., below average → excellent).
- **Used for:** Motivational framing, long-term progress, risk context in Health Reports (F).
- **Accuracy limits:** As reliable as the underlying VO2max estimate; intended as motivational and directional, not a clinical risk score.

**Cross-feature note:** All measured and derived values flow through the Integration Requirements (Section 11) data pipeline into the Health Dashboard (H), Health Reports (F), and AI Medical Analysis (G), and make nutrition guidance (C, E) and goal-setting (B) materially more accurate by grounding them in real, continuous activity data. First-party devices are sold via the Product Store (J), and consistent wear/syncing earns HealthCoins (M).

#### Intelligence, Integration, Health Alerts, Privacy & Edge Cases

This subsection defines how raw and derived wearable data flows into the rest of the platform, the safety and alerting layer, the rewards and dashboard integrations, and the privacy, consent, and edge-case handling that govern continuous biometric data. The design principle throughout: **real, continuous, sensor-sourced data makes nutrition and medical guidance dramatically more accurate** — replacing static guesses (activity multipliers, self-reported activity) with measured signals, while remaining **honest about what is measured versus estimated**.

##### N.1 The Nutrition Loop (Primary High-Value Tie-In)

The single most valuable outcome of wearable integration is closing the **energy-balance loop**: the app no longer guesses how much the user moves — it measures it, and feeds that into calorie targets, net-calorie accounting, and proactive meal guidance.

**1. Real Calories Burned → Net Calories (Daily Nutrition Tracker, E)**

- Calories burned (all-day passive burn + per-workout active burn) flow continuously into the Daily Nutrition Tracker.
- **Net Calories = Calories Consumed (from C/E) − Calories Burned (from connected device)**, surfaced as a live figure that updates through the day.
- The tracker shows three clearly labelled numbers: **Consumed** (measured from logged food), **Burned** (estimated from sensors), **Net** (derived).
- Burn is split into **Resting / BMR burn** and **Active burn** so the user understands the difference between "alive" calories and "earned" calories.

**2. Real-Activity TDEE → Dynamic Targets (Goal Planner, B)**

- The Goal Planner currently estimates TDEE using a **static activity multiplier** (e.g., BMR × 1.2–1.9 based on a self-selected "sedentary / active" label). This is the largest single source of error in calorie targets.
- With a connected device, the planner switches to **Measured TDEE**: a rolling 7–14 day average of actual total daily energy expenditure (BMR + measured active burn).
- Calorie and macro targets become **dynamic** — they recompute as real activity rises or falls (e.g., a user who plays cricket on weekends gets a higher weekend allowance automatically).
- The UI explicitly labels the source: **"TDEE: 2,480 kcal — based on your real activity (last 14 days)"** vs the fallback **"TDEE: 2,200 kcal — estimated from your profile (connect a device for accuracy)."**

| TDEE Source         | Method                                          | Accuracy           | When Used                       |
| ------------------- | ----------------------------------------------- | ------------------ | ------------------------------- |
| Profile estimate    | BMR × static activity multiplier               | Low (guess)        | No device connected             |
| Measured (adaptive) | BMR + rolling avg of real active burn           | High (data-driven) | Device connected, ≥7 days data |
| Blended             | Measured where available, estimate to fill gaps | Medium             | Partial data / new connection   |

**3. Burn-Aware Conversational Meal Assistant (C)**

- The Meal Assistant reads live burn data and proactively offers **headroom** in natural language:
  - *"You burned ~500 kcal playing badminton this evening — that gives you about +300 kcal of headroom tonight. Want a high-protein snack suggestion?"*
  - *"Big step day (14,200 steps). You're 400 kcal under target — a paneer roll or a bowl of curd with fruit would top you up without breaking your goal."*
- Burn figures shown to the user in conversation are always framed as **estimates** ("~500 kcal", "about"), never as precise truths.
- The assistant respects the active goal (cut/maintain/bulk): in a deficit it may *not* offer to "spend" all burned calories, instead protecting the planned deficit.

##### N.2 Medical & Health Intelligence

Continuous vitals turn one-off snapshots into **trends**, which is where most early health signals live. These feed AI Medical Analysis (G) and the Health Dashboard (H), and are correlated against lab markers in Health Reports (F).

**Signals fed into AI Medical Analysis (G) and Dashboard (H):**

- **Resting Heart Rate (RHR)** trend — a rising baseline RHR over weeks can indicate stress, illness onset, overtraining, or deconditioning.
- **Heart Rate Variability (HRV)** trend — a key recovery and autonomic-balance signal; sustained low HRV correlates with stress/fatigue/illness.
- **SpO2** (overnight and spot) — low or dipping values flagged for review.
- **Sleep** — duration, stages (light/deep/REM), consistency, and disruptions.
- **Continuous & exercise HR** — trends, zones, and abnormal responses.

**Correlation with Health Reports (F):**

- The system overlays activity/sleep/vitals against uploaded lab markers to surface plausible, non-diagnostic correlations:
  - Low activity + high HbA1c → reinforce movement in the diabetes plan.
  - Poor sleep + elevated RHR + high reported stress → recovery and lifestyle nudges.
  - Low SpO2 trend + relevant report findings → prompt to consult a physician.
- These correlations are presented as **observations and questions to raise with a clinician**, never as conclusions.

**Trend Flagging (examples):**

| Signal     | Concerning Pattern                                  | App Response                                        |
| ---------- | --------------------------------------------------- | --------------------------------------------------- |
| Resting HR | Sustained rise (e.g., +7 bpm over 2 weeks baseline) | Wellness flag + "discuss with doctor if persistent" |
| HRV        | Sustained drop vs personal baseline                 | Recovery nudge, reduce training-load suggestion     |
| SpO2       | Repeated nights below threshold                     | Flag + suggest clinical review                      |
| Sleep      | Chronic short/fragmented sleep                      | Sleep-hygiene guidance, correlate with RHR/HRV      |

All medical intelligence is **personalised to the user's own baseline**, not just population thresholds, because individual resting values vary widely.

##### N.3 Health Alerts & Safety

The app provides **real-time wellness alerts**. These are explicitly **not diagnoses**. Every alert carries a disclaimer per **Section 18 (Liability/Disclaimers)** and routes potentially serious signals toward a medical professional.

**Alert types:**

- **High heart-rate alert** — HR above a user/age-configured threshold while inactive.
- **Low heart-rate alert** — HR below threshold while awake/inactive.
- **Irregular-rhythm / possible AFib notification** — flagged where the device supports rhythm analysis (e.g., the Vitala Watch Pro ECG); clearly labelled as a *possible* irregularity requiring clinical confirmation (e.g., ECG/physician).
- **Low SpO2 alert** — oxygen saturation below threshold.
- **Fall detection + SOS** — on supported devices; triggers a countdown, then can auto-contact **emergency contacts** and share location (cross-references the platform's health-alerts/emergency-contact system). India-aware: configurable to dial local emergency services and pre-set family contacts.
- **Inactivity alerts** — gentle "time to move" nudges after prolonged sitting.
- **Overtraining warning** — derived from training load + falling HRV + rising RHR + poor sleep; suggests rest/recovery.

**Safety framing (mandatory):**

- Each alert UI states clearly: **"This is a wellness alert, not a medical diagnosis."**
- Serious-category alerts (AFib, low SpO2, very high/low HR, fall) include a **prominent "Contact a doctor / emergency services" action**.
- Alerts are **configurable** (thresholds, on/off per type) but safety-critical defaults are sensible and on where the device supports them.
- The platform does not claim regulatory medical-device status for estimates; any clinically-cleared sensor features (e.g., certain ECG functions) are surfaced only where the underlying hardware/region certification permits.

##### N.4 HealthCoins Rewards (Section M)

Wearable data unlocks **verifiable, anti-fraud** reward mechanics — the user is rewarded for *real* activity, not typed-in claims.

**Earnable actions (must be sensor-sourced):**

- Hitting the **daily step goal** (e.g., 8,000–10,000 steps).
- Reaching the **active-minutes / move goal**.
- **Completing a workout** (auto-detected or device-tracked, with HR/GPS evidence).
- **Sleep consistency** (regular sleep/wake window over N days).
- Streaks for sustained goal achievement.

**Anti-fraud rules:**

- **No HealthCoins for manually entered steps/activity** — coins require data from a connected device or phone motion sensor with plausibility checks.
- **Plausibility / anti-spoofing checks**: implausible spikes (e.g., 50,000 steps in an hour, impossible cadence, GPS teleport) are rejected for reward purposes.
- Rewards respect **existing HealthCoins earning caps** (daily/weekly limits defined in Section M) — wearable activity is an additional source within those caps, not a bypass.
- One physical user per reward stream; shared-device usage (see Edge Cases) is detected and excluded from coin grants where attribution is ambiguous.

##### N.5 Health Dashboard Integration (Section H)

New **activity & vitals widgets** are added to the Health Dashboard:

- **Steps ring** (progress vs goal) + distance/floors.
- **Heart-rate graph** (resting, daily range, exercise zones).
- **Sleep card** (last night duration + stages + trend).
- **Workouts card** (recent sessions, calories, type, GPS map snippet).
- **Readiness / Recovery score** (composite of HRV, RHR, sleep, prior load) — clearly labelled as an **estimate**.
- **Net-calorie widget** linking burn (this feature) to consumption (E).
- **Vitals tiles** (SpO2, HRV, RHR, skin temp) with personal-baseline context.

Every estimated metric on the dashboard carries a small **"est."** tag and a tap-through explanation of how it is derived and its limitations.

##### N.6 Privacy & Consent

Continuous biometric data is among the **most sensitive** data the platform handles. Consent is **explicit, granular, and revocable**, aligned with **Section 10 / Section 25** and applicable law: **India's DPDP Act**, **HIPAA** (where applicable to US/PHI contexts), and **GDPR** (EU users).

**Principles:**

- **Explicit opt-in per data type** — separate toggles for heart rate, SpO2, sleep, location/GPS routes, etc. Connecting a device does not blanket-authorise everything; the user chooses what flows in.
- **Purpose transparency** — each data type explains *why* it is collected (e.g., "Heart rate is used for calorie estimates, recovery, and alerts").
- **Data localization** — Indian users' health data stored/processed in-region per DPDP/localization requirements (Section 25); region-appropriate residency for other jurisdictions.
- **Disconnect & delete** — the user can **disconnect any device at any time** and choose to **delete all data originating from that device**; deletion propagates to derived metrics where required.
- **Granular sharing controls** — the user controls what is shared with a coach, family member, or doctor, and can share a read-only health summary without exposing raw streams.
- **No sale of biometric data**; third-party platform connections (HealthKit, Health Connect, etc.) are used strictly under their terms and the user's consent.
- **Children/minors and consent-of-guardian** handling per applicable law.

##### N.7 Edge Cases

| Edge Case                                                      | Handling                                                                                                                                                                                                                     |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Multiple devices connected**                           | User sets a**priority/source-of-truth per metric** (e.g., Garmin for workouts, Apple Watch for all-day HR). System de-duplicates overlapping data to avoid double-counting steps/calories.                             |
| **Device battery dead / data gaps**                      | Gaps are shown honestly as**"no data"** (not zero). TDEE falls back to **blended/estimated** for the gap; net-calorie burn for missing hours uses BMR-only baseline, clearly marked.                             |
| **Traveling / timezone changes**                         | Activity, sleep, and "daily" boundaries follow the device/phone timezone; day rollovers reconciled so a flight across zones doesn't create a double or missing day.                                                          |
| **Shared device** (one band, multiple family members)    | Detected via implausible profile mismatch; data attributed to the account owner only.**No HealthCoins** granted when attribution is ambiguous; prompt to use separate accounts.                                        |
| **Manual override**                                      | User may manually log a workout/steps for their own tracking, but manual entries are**flagged "manual"**, excluded from HealthCoins, and treated as lower-confidence for TDEE.                                         |
| **Wearable removed mid-day**                             | Passive burn continues at**BMR baseline** for unworn periods, marked estimated; the day is not invalidated.                                                                                                            |
| **Conflicting calorie numbers** (device vs app estimate) | App shows**one reconciled figure** using the source-priority rules, with a tap-through breakdown; never silently sums conflicting sources.                                                                             |
| **Estimate vs measured labeling**                        | Consistent UI convention:**measured** values (steps from sensor, HR samples) shown plainly; **estimated/derived** values (calorie burn, VO2max, readiness, TDEE) carry an **"est."** tag with explanation. |
| **Sensor not supported on device**                       | If a connected wearable lacks a sensor (e.g., no SpO2), the related metric/alert is hidden or marked**"not available on your device"** rather than faked.                                                              |

##### N.8 Scope Note — Upgrade from Future Enhancements (Section 24)

This feature **promotes into core** the items previously parked in **Section 24 (Future Enhancements)**: wearables, **CGM (continuous glucose monitoring)**, **smart scale**, and **blood-pressure (BP) monitoring**. It also formally supports **first-party and third-party companion devices**:

- **Smart scale** — weight and body-fat/composition readings sync automatically into the **weight log** (B/E/H), removing manual entry and improving trend accuracy.
- **BP cuff** — blood-pressure readings flow into vitals (H) and AI Medical Analysis (G), with trend flagging and clinician-referral framing.
- **CGM** — continuous glucose data **ties directly into diabetes plans** (G/F), enabling food-vs-glucose correlation with the Meal Assistant (C) and Nutrition Tracker (E), surfaced as estimates/observations with strong medical-disclaimer framing.

All companion-device data is governed by the same **consent, localization, labeling (measured vs estimated), anti-fraud, and disconnect/delete** rules defined above, and integrates through the platform's **Integration Requirements (Section 11)**.

#### On-Wrist Notifications & Smart Nudges (First-Party Device)

The first-party Vitala Watch / Vitala Band turns passive tracking into timely, glanceable action by delivering smart, actionable nudges directly on the wrist — reminding the user to eat (meal reminders on learned windows), drink water (hydration reminders), close whatever goal they have set in the Goal Planner, and gently move off any extra calories when they go over budget. Every nudge is supportive, one-tap actionable, frequency-capped, and quiet-hours-aware — encouragement, never pressure. These rich on-wrist experiences are a benefit of owning a Vitala device; users on third-party wearables or phone-only always receive the same nudges as graceful phone-notification fallbacks (with a one-tap deep-link to log), losing only the glanceable rings, haptics, and wrist quick-actions.

##### Meal & Hydration Reminders (On-Wrist)

This subsection specifies the **meal/eat** and **hydration/water** nudges delivered directly on the **Vitala Watch / Vitala Band**. These are *actionable wrist cards* — the user can act (log, snooze, dismiss) in a single tap without opening their phone. The richer wrist experience is a **first-party benefit of owning a Vitala device**; users on third-party wearables or phone-only receive a graceful phone-notification fallback (see *First-Party Advantage vs. Fallback* below).

> **Design philosophy:** anti-friction (act from the wrist in one tap), respect quiet hours and frequency caps, fully customizable per notification type, and never annoying. All nudges are *supportive, not nagging*. Eating-disorder and medical-safety guardrails apply per **Section 18** and are enforced before any nudge is queued.

**Cross-references:** Conversational & Proactive Meal Assistant (**Section C**, learned meal windows), Daily Nutrition Tracker (**Section E**, consumed/net calories, water log), Goal Planner (**Section B**, calorie budget/TDEE), wearable metric engine (**this Section N**, calories burned), HealthCoins (**Section M**, reward goals), Smart Tools / notification governance + water tracking (**Section K**), medical-safety/disclaimer posture (**Section 18**).

###### Meal / Eat Reminders on the Wrist

Meal reminders fire on the user's **learned meal windows**, sourced from the Proactive Meal Assistant (**Section C**), so the wrist never guesses cold — it nudges when the user *usually* eats. India-aware windows are first-class (see table).

**Core behavior**

- **Window-based firing:** A wrist card appears at the start of the user's learned window for each meal (e.g., *"Time for lunch? Tap to log."*). If no personalized window exists yet, the system falls back to region-default windows (below) and refines as it learns.
- **"Haven't eaten in X hours" gentle reminder:** If the Tracker (**Section E**) shows no logged intake for a configurable gap (default 5 hours during waking hours), the band shows a soft prompt — *"It's been a while since your last meal. Everything okay? Tap to log."* Tone is caring, never scolding. This reminder is **suppressed entirely** if a Section 18 eating-disorder safety flag is active for the user and "haven't eaten" prompts are not clinically appropriate.
- **Medication / with-food reminders (optional, pre-set):** If the user has configured a medication that must be taken *with food* or at a meal, the meal card can carry an attached reminder — *"Lunch + take [med] with food."* These are user-configured only; the app never infers medication schedules.
- **Logging flows into the Tracker (Section E):** Any action taken on the wrist (voice dictation or tap-chips) writes directly to the Daily Nutrition Tracker, updating consumed/net calories in real time.

**Wrist quick-actions (meal card)**

| Action                    | What it does                                                                             | Downstream effect                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| **[Log]**           | Opens wrist logging: voice (*"two rotis and dal"*) or quick chips (recent/usual items) | Creates a meal entry in Tracker (**E**); may award HealthCoins (**M**)           |
| **[Same as usual]** | Logs the user's habitual item for this window (learned from**Section C**)          | One-tap entry into Tracker (**E**); no phone needed                                    |
| **[Skipped]**       | Marks the meal intentionally skipped                                                     | Tracker (**E**) records skip; suppresses the "haven't eaten" follow-up for this window |
| **[Snooze]**        | Re-presents the card after a user-set interval (default 30 min)                          | Re-queues once; respects daily frequency cap (no infinite re-prompt)                         |

**India-aware default meal & snack windows**

| Window                | Default time band (local) | Notes                                                                             |
| --------------------- | ------------------------- | --------------------------------------------------------------------------------- |
| Breakfast /*nashta* | 07:00–09:30              | Adjusts to learned wake time                                                      |
| Mid-morning snack     | 10:30–11:30              | Optional; off by default                                                          |
| Lunch                 | 13:00–14:30              | Core window                                                                       |
| Evening chai + snack  | 16:30–18:00              | India-default*chai/snack* window; culturally common, on by default in IN region |
| Dinner                | 20:00–22:00              | Later default for IN vs. global; learned per user                                 |

> All windows are **per-user learned** and **regionally seeded**. Users can edit, add, or remove windows; festivals/fasting patterns (e.g., Navratri, Ramadan, *vrat* days) can shift or pause meal nudges via Section C preferences.

###### Hydration / Water Reminders on the Wrist

Water reminders pace the user toward their **daily water goal** (set in the Tracker **Section E** and governed by Smart Tools **Section K**), spread intelligently across waking hours.

**Core behavior**

- **Spaced toward the daily goal:** Reminders are distributed across the user's active hours to reach the goal by a target end-of-day time — not bunched. Default cadence and total count derive from the remaining goal and hours left in the day.
- **Quiet-hours / sleep skip:** No hydration nudges during sleep windows or user-set quiet hours (synced with wearable sleep detection in **this Section N** and governance in **Section K**).
- **Smart spacing (no double-nudge):** If the user just logged a glass (on wrist or phone), the next reminder is pushed back — the band won't nudge right after intake.
- **Weather / heat-aware bump (India summers):** On hot/high-heat-index days (location + weather signal), the system *increases* the water target prompt and adds gentle extra reminders — *"Hot day — sip some water?"* Especially relevant for Indian summers and high-humidity regions.
- **Post-workout hydration prompt:** After the wearable metric engine (**this Section N**) detects a completed workout/elevated exertion, a one-time rehydration card appears — *"Nice session — rehydrate?"*

**Wrist quick-action (hydration card)**

| Action               | What it does                              | Downstream effect                                                                                                               |
| -------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **[+1 glass]** | Instantly logs one glass/serving of water | Writes to Tracker (**E**) water log; advances daily goal; resets smart-spacing timer; may award HealthCoins (**M**) |

> Hydration nudges respect the global frequency cap. The user can set glass size, daily target, reminder interval, and active hours; heat-aware bumps can be toggled independently.

###### First-Party Advantage vs. Fallback

The on-wrist experience is a **benefit of owning a Vitala device**. Functionality degrades gracefully for everyone else.

| Capability                        | Vitala Watch / Band (first-party)                                       | Third-party wearable / phone-only (fallback)                          |
| --------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Delivery surface                  | Rich, actionable**wrist card**                                    | **Phone push** notification                                     |
| Logging                           | One-tap on wrist: voice or chips ([Log] / [Same as usual] / [+1 glass]) | Tap notification →**deep-links** into app screen to log        |
| Quick-actions                     | Full set ([Log], [Same as usual], [Skipped], [Snooze], [+1 glass])      | Limited / OS-dependent action buttons; primary path is deep-link      |
| Heat-aware & post-workout prompts | Native, sensor-driven on-wrist                                          | Available as phone push (sensor data quality may vary on third-party) |
| Friction                          | Act without touching the phone                                          | Requires opening phone / app                                          |

> No feature is *withheld* punitively — phone-only users always get the nudge and a one-tap deep-link to log. The wrist simply removes friction, which is the purchased advantage.

##### Goal Progress & Completion Alerts (On-Wrist)

This subsection covers how the **Vitala Band / Vitala Watch** surfaces *goal progress* and *goal completion* directly on the wrist, turning passive tracking into timely, one-tap-actionable nudges. It works for **whatever goal the user has configured** in the **Goal Planner (Section B)** — not just steps — and closes the loop with **HealthCoins rewards (Section M)** on completion. These richer, actionable on-wrist goal alerts are a **benefit of owning a Vitala device**; users without our hardware still receive the equivalent goal updates as **phone notifications** (graceful fallback, see *Device Benefit & Graceful Fallback* below), but lose the glanceable ring animation, haptic celebration, and one-tap wrist actions. Progress nudges are encouragement, never pressure.

###### Supported Goal Types

Goal definitions are pulled live from the **Goal Planner (B)** and adapt to the user's real activity data from the wearable metric engine (this Section N) and the **Daily Nutrition Tracker (E)**. Every goal type below can drive on-wrist progress and completion alerts.

| Goal Type                        | Source / Metric Engine                  | Example Target     | Primary Section Ref |
| -------------------------------- | --------------------------------------- | ------------------ | ------------------- |
| Daily steps                      | Wearable step counter (N)               | 8,000 steps        | N, B                |
| Active minutes                   | Heart-rate / motion (N)                 | 30 active min      | N, B                |
| Calories burned (active energy)  | Active-energy engine (N)                | 400 kcal active    | N, B                |
| Stand / move hours               | Hourly movement detection (N)           | 10 stand hours     | N                   |
| Distance                         | GPS / step-stride (N)                   | 5 km               | N                   |
| Workout target                   | Logged workout sessions (N)             | 3 workouts/week    | N, B                |
| Sleep target                     | Sleep staging (N)                       | 7h 30m             | N                   |
| Water target                     | Hydration tracker (K)                   | 8 glasses / 2.5 L  | K                   |
| Calorie-intake adherence         | Net/consumed calories (E) vs budget (B) | Stay within budget | E, B                |
| Weight / body goal (longer-term) | Weigh-ins + trend (B)                   | -4 kg in 8 weeks   | B                   |
| Streaks                          | Any goal, consecutive-day count         | 14-day step streak | B, M                |

Users may run multiple goals concurrently; the wrist surfaces only the most relevant 1–2 at any moment (see *Multi-Goal Handling*).

###### Progress Nudges (Mid-Stream Encouragement)

Progress nudges keep a goal top-of-mind *before* the day runs out, framed as "you've got this" with a concrete, achievable next action. They are scheduled around India-aware activity windows so they land when action is realistic.

**Nudge tiers:**

- **Mid-day check-in** — fired once at a personalized "natural break" window (default post-lunch, ~3:30–4:00 PM, aligning with the typical evening **chai/snack break** when a short walk is easy).
  - Example: *"6,200 / 8,000 steps — 1,800 to go. A brisk 15-min walk does it."*
- **Almost-there nudge** — fired when the user crosses a high completion threshold (default ≥ 90%), with a small, specific ask.
  - Example: *"200 steps to close your ring!"*
- **At-risk-streak nudge** — fired in the evening (default ~8:30 PM, after dinner) only if a goal/streak is still incomplete and at risk of breaking, and only if outside quiet hours.
  - Example: *"You're at 7,100 steps — 900 more keeps your 14-day streak alive. Quick post-dinner stroll?"*

**India-aware timing defaults** (all user-adjustable):

| Window           | Default Time  | Rationale                                |
| ---------------- | ------------- | ---------------------------------------- |
| Morning prime    | 7:00–8:30 AM | Pre-work walk / yoga window              |
| Post-lunch check | 3:30–4:00 PM | Chai/snack break; light movement         |
| Evening close    | 8:30–9:00 PM | Post-dinner walk (common across regions) |

**Tone & framing rules:**

- Always pair a number with an *achievable* next step ("a 15-min walk", "one flight of stairs"), never a bare deficit.
- Encouraging, second-person, present-focused. Never guilt-based ("you failed to…", "you're behind…" are prohibited phrasings).
- One-tap wrist actions: **Start a walk/workout**, **Snooze 1 hr**, **Mute today**.
- Progress nudges for any single goal are capped (default max 2/day) and respect global frequency caps and quiet hours (Section K).

###### Completion Celebration (On-Wrist)

When a goal is met, the wrist celebrates immediately and rewards the user.

**On-completion experience:**

- **Ring-close animation** with a distinct **completion haptic** (short triple-buzz), plus optional chime if the device is unmuted.
- Celebratory message tuned to the goal, e.g. *"Goal complete! 8,000 steps done."*
- **HealthCoins awarded (Section M)** shown inline on the wrist: *"+25 HealthCoins earned."* Tapping opens the HealthCoins balance / reward detail.
- For **streak goals**, the celebration calls out the streak length: *"Day 15 streak! Your best yet."*

**Weekly goal-completion summary:**

- Delivered once weekly (default **Sunday evening, ~7:00 PM**, user-adjustable) as a glanceable wrist card with phone deep-link.
- Contents: goals completed vs set, best streak, total HealthCoins earned that week, and one forward-looking encouragement.
- Example wrist card:

| This Week      | Result     |
| -------------- | ---------- |
| Step goal      | 6 / 7 days |
| Active minutes | 7 / 7 days |
| Best streak    | 15 days    |
| HealthCoins    | +180       |

###### Multi-Goal Handling (Anti-Spam)

- The wrist surfaces at most **1–2 goals at any moment**, ranked by relevance: at-risk streaks first, then closest-to-completion, then highest-priority per the user's Goal Planner ordering.
- A single consolidated nudge may bundle two near-complete goals (*"2 rings left to close — 900 steps & 1 stand hour"*) rather than firing two separate notifications.
- Users explicitly choose **which goals are allowed to push to the wrist** vs. remain phone/in-app only (see *Customization & Governance* toggle matrix).
- No more than the global per-day notification ceiling (Section K); goal nudges share that budget and are de-duplicated against meal, water, and burn nudges so the wrist never feels noisy.

###### Customization & Governance

Every goal-alert behavior is user-controllable, inheriting the notification-governance framework of **Section K**.

| Control                | Granularity       | Default            | Notes                                                              |
| ---------------------- | ----------------- | ------------------ | ------------------------------------------------------------------ |
| Push to wrist          | Per goal          | On for top 2 goals | Others stay phone/in-app only                                      |
| Progress nudges        | Per goal type     | On                 | Toggle progress vs completion independently                        |
| Completion celebration | Per goal type     | On                 | Haptic + ring + HealthCoins                                        |
| Almost-there threshold | Per goal          | 90%                | User can set 75–95%                                               |
| At-risk-streak nudge   | Per goal          | On for streaks     | Off disables evening reminder                                      |
| Frequency cap          | Per goal / global | 2/goal/day         | Shares global ceiling (K)                                          |
| Quiet hours            | Global            | 10:00 PM–7:00 AM  | No nudges fire in window (urgent-safety exceptions per Section 18) |
| Weekly summary         | Global            | On, Sun 7 PM       | Day/time adjustable                                                |
| Haptic intensity       | Global            | Medium             | Light / Medium / Strong / Off                                      |

**Governance guarantees:**

- Goals always originate from the **Goal Planner (B)** and adapt to real activity data — the wrist never invents or escalates a target on its own.
- Quiet hours and frequency caps are enforced centrally (Section K); a goal nudge suppressed by quiet hours is silently dropped, not queued to fire at wake-up unless the user opts into a morning digest.
- This subsection coordinates with the **calorie-balance "burn the extra" nudge**, **meal reminders**, and **water reminders** through shared de-duplication so the combined on-wrist nudge volume stays within the user's chosen limits.

###### Device Benefit & Graceful Fallback

| Capability                                       | Vitala Band / Watch (owned) | Phone-only (no device)      |
| ------------------------------------------------ | --------------------------- | --------------------------- |
| Glanceable ring progress                         | Yes (on-wrist)              | App widget only             |
| Ring-close animation + haptic celebration        | Yes                         | Visual phone notification   |
| One-tap wrist actions (start walk, snooze, mute) | Yes                         | Tap-through to app          |
| At-risk-streak evening haptic                    | Yes                         | Silent phone notification   |
| HealthCoins shown on-wrist                       | Yes                         | Shown in-app                |
| Weekly summary wrist card                        | Yes                         | In-app / phone notification |

Owning a Vitala device unlocks the full glanceable, haptic, one-tap goal experience; non-owners retain complete goal tracking and parity of *information* via the phone app, with on-wrist richness as the upgrade incentive.

##### Calorie-Balance Nudges — "Burn the Extra Calories"

This subsection defines the **calorie-balance-aware nudge engine** delivered on the wrist via the **Vitala Band / Vitala Watch**. The band continuously reconciles three numbers in real time — calories **consumed** (Daily Nutrition Tracker, Section E / meal logging via Section C), the user's daily **budget/TDEE** (Goal Planner, Section B), and calories **burned** (the Section N wearable metric engine) — and, when the user is trending **over budget**, offers a gentle, one-tap path to "move a little of it off." When the user is **under budget**, the same engine flips to positive reinforcement ("you've earned a snack"). The richer, actionable on-wrist nudges below are a **benefit of owning a Vitala device**; users without our hardware receive the equivalent (less interactive) **phone notifications** as a graceful fallback. The entire feature is **opt-in**, frequency-capped, quiet-hours-aware, and governed by the eating-disorder and medical-safety rules in the *Safety* section below — it is framed around **balance, never punishment**.

> **Design philosophy:** anti-friction (act from the wrist in one tap), supportive tone, fully customizable per notification type, and *never* annoying. The goal is awareness and a healthy, voluntary "close the gap" — not guilt, not compulsion.

###### The Logic: Defining "Over Budget" and Computing the Surplus

**Inputs (live, per user):**

| Symbol           | Meaning                                                                      | Source                                                     |
| ---------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `Budget`       | Daily calorie target / TDEE-adjusted goal                                    | Goal Planner (Section B)                                   |
| `Consumed`     | Calories logged so far today                                                 | Tracker (Section E), via Section C logging                 |
| `Burned_extra` | Active calories burned via exercise (above resting baseline already in TDEE) | Wearable engine (Section N)                                |
| `Projected`    | Estimated end-of-day intake                                                  | Forecast from logged + typical remaining meals (see below) |
| `Net`          | `Consumed − Burned_extra`                                                 | Tracker (Section E) net-calorie field                      |

**Projected end-of-day intake.** Rather than reacting only to the moment, the engine projects forward:

`Projected = Consumed + ExpectedRemainingIntake`

where `ExpectedRemainingIntake` is derived from the user's typical meal pattern for the time of day (e.g., if it is 2 PM and the user normally logs dinner + an evening chai/snack, those typical kcal are added). This prevents premature nudging right after a single big meal when the day's other meals haven't happened yet.

**"Over budget" definition.** The user is flagged as trending over only when **both** conditions hold, to avoid false alarms:

- `Projected > Budget + Threshold_abs` **and** `Projected > Budget × (1 + Threshold_pct)`
- Defaults: `Threshold_abs = 150 kcal`, `Threshold_pct = 5%` (both user-tunable).

**Surplus computation.** The actionable number shown on the wrist is the *currently realized* surplus, not the projection (so the user is never asked to burn calories they haven't eaten yet):

`Surplus = max(0, Net − Budget_elapsed_to_now)`

where `Budget_elapsed_to_now` is the budget pro-rated to the current time of day. The nudge presents `Surplus` (e.g., **+300 kcal over**) and translates it into concrete activity options personalized to the user.

**Personalized burn estimate.** Minutes-to-burn are computed from the user's own **weight** and, where available, **real-time heart rate** (Section N), using MET-based estimates:

`kcal/min ≈ (MET × 3.5 × weight_kg) / 200`

So the same "+300 kcal" yields different durations for a 55 kg vs. an 85 kg user, and the live workout burn (measured by HR) is what actually counts down the surplus — the table below is only the up-front estimate.

###### Activity → Minutes-to-Burn Table

**Example: clearing a ~300 kcal surplus** (e.g., *paneer butter masala + 3 rotis* logged as a cheat meal). Values shown for an illustrative **70 kg** user; the band recomputes per the user's actual weight/HR.

| Activity                    | Approx. MET | kcal/min (70 kg) | Minutes to burn ~300 kcal | Intensity tier |
| --------------------------- | ----------- | ---------------- | ------------------------- | -------------- |
| Brisk walk (~5.5 km/h)      | 4.3         | ~5.3             | **~35 min**         | Gentle         |
| Cycling (leisure, ~16 km/h) | 6.8         | ~8.3             | **~20 min**         | Moderate       |
| Badminton (casual)          | 5.5         | ~6.7             | **~25 min**         | Moderate       |
| Jogging (~8 km/h)           | 8.3         | ~10.2            | **~18 min**         | Higher         |
| Dancing / Zumba             | 6.5         | ~8.0             | **~22 min**         | Moderate       |
| Skipping rope               | 11.0        | ~13.5            | **~14 min**         | Higher         |
| Household/yard work         | 3.5         | ~4.3             | **~50 min**         | Gentle         |
| Yoga (active flow)          | 3.0         | ~3.7             | **~55 min**         | Gentle         |

**Notes:**

- The wrist card surfaces **2–3 options** by default, ranked toward the user's preferred/known activities and **filtered by their medical/intensity profile** (see *Safety* — at-risk users see only **Gentle** tier; intense options are suppressed).
- Durations round to friendly increments ("~20 min," not "19.4 min").
- India-aware framing: options reference familiar activities — **evening walk**, **badminton**, **garba/dance**, **skipping**, plus low-impact **yoga**.

###### Wrist UX (Vitala Band / Watch)

**The core "over budget" card.** Supportive, low-pressure, one-tap:

> 🟢 **Balance check**
> *"You're ~300 kcal over today. Want to move a bit? No pressure."*
> **[ Start a walk ]  [ Start workout ]  [ Remind me later ]  [ Not today ]**

**Quick-action behavior:**

| Action                    | What happens                                                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Start a walk**    | Begins**live walk tracking** (Section N) immediately from the wrist; HR-based burn starts counting against the surplus. |
| **Start workout**   | Opens the activity picker (the table above, pre-filtered by safety profile), then starts live tracking.                       |
| **Remind me later** | Snoozes to a smart later window (e.g., after the user's typical work hours); counts against the daily nudge cap.              |
| **Not today**       | Dismisses for the rest of the day;**no re-nudge** until tomorrow.                                                       |

**Live burn-down.** Once a session starts, the watch shows a **countdown ring** against the surplus, updating in real time from measured HR:

> **150 / 300 kcal burned** · ring 50% · *"Halfway there — nice."*
> On completion: *"Surplus cleared. Balanced for today."* (No nag if the user stops early — partial credit is celebrated, e.g., *"100 kcal off — every bit counts."*)

**Positive / under-budget framing.** When `Net` is comfortably **under** budget, the same engine delivers encouragement instead of a burn nudge:

- **Headroom:** *"You've got ~250 kcal of headroom — you've earned a snack if you want one."*
- **On track:** *"Right on track today. Nice balance."*
- **Goal completion:** when the user hits the goal they set (steps, active calories, workout, water, etc.), the watch celebrates: *"Goal complete! [day's goal]"* with an optional **HealthCoins** award (see *Goal Progress & Completion Alerts* above).

**India-aware timing windows (defaults, fully editable):**

| Window                  | Typical time   | Nudge                                       |
| ----------------------- | -------------- | ------------------------------------------- |
| Breakfast               | 7:30–9:30 AM  | Eat reminder                                |
| Mid-morning             | ~11:00 AM      | Hydration                                   |
| Lunch                   | 12:30–2:00 PM | Eat reminder                                |
| Afternoon chai/snack    | 4:00–5:30 PM  | Headroom / "earned a snack" if under budget |
| Evening "close the gap" | 6:00–8:00 PM  | Burn-the-extra (if trending over)           |
| Dinner                  | 8:00–9:30 PM  | Eat reminder                                |

###### Integration Loop

- **Burned → Net (Section E):** calories burned in a wrist-started session **immediately update Net calories** in the Tracker and on the live dashboard; the surplus shrinks in real time.
- **Budget/TDEE (Section B):** all thresholds and the budget itself read from the Goal Planner; if the user changes their goal, nudges re-tune automatically.
- **Meal logging (Sections C, E):** a freshly logged heavy meal is the primary trigger for the **post-heavy-meal** nudge.
- **HealthCoins (Section M):** completing a suggested burn (or a healthy under-budget day) can **earn HealthCoins** as a reward-goal — but rewards are tuned so they **never incentivize over-exercising** (capped, and never granted for burns beyond the daily safety cap).
- **Notification governance (Section K):** all nudges respect the global notification governance, quiet hours, and per-type frequency caps; water and meal reminders share that scheduler.

###### Safety (Critical, Non-Negotiable)

This feature touches eating behavior and exercise, so it is bounded by **hard safety rules**. These override product/engagement goals and align with the medical-safety and disclaimer posture in **Section 18**.

**Tone & framing:**

- **Supportive and encouraging — never guilt, shame, blame, or "punishment" language.** Forbidden framings: "you cheated," "make up for it," "you overate," calorie "debt," before/after body comparisons.
- Always voluntary: every card includes a no-friction **[Not today]** and **[Not now]**; declining is acknowledged neutrally ("All good — balance over the week matters more than any one day.").
- Frame around **balance and movement you might enjoy**, not compensation.

**Eating-disorder safety:**

- **Hard daily cap** on burn-nudges: **maximum 1 per day** by default (configurable down to 0; cannot be raised without an explicit, friction-ful setting change).
- **No compulsive-exercise pressure:** no streaks, no escalating reminders, no "you didn't finish" re-nudges, no penalizing partial sessions. Stopping early is always celebrated.
- **Never nudge to burn below healthy intake.** The engine will **not** issue burn nudges if doing so would push `Net` below the user's medically appropriate floor (a function of their Goal Planner profile / BMR-based minimum). If the user is already at/under a healthy intake, burn-nudges are suppressed entirely and only positive/neutral framing is shown.
- **No nudging on already-low intake days** or when the user has under-eaten.
- **Auto-disable on risk flags:** if the user shows risk patterns (e.g., rapidly tightening calorie limits, excessive logged exercise relative to intake, very low intake, or self-reported flags), the burn-nudge feature **auto-disables**, surfaces a supportive message, and routes to the **Section 18** safety/resources pathway. Re-enabling requires deliberate user action.

**Medical-condition safety:**

- **Do not push intense exercise on at-risk users.** For users with cardiac conditions, pregnancy, hypertension, diabetes-with-complications, mobility limitations, recent surgery, or other flagged conditions, the engine **only suggests Gentle-tier activities** (walk, light yoga, household movement) or **defers entirely**, with a "check with your doctor about exercise intensity" note per **Section 18**.
- Real-time **HR ceilings** from the wearable: if measured HR exceeds the user's safe zone during a wrist-started session, the watch prompts the user to slow down/stop — it never urges them to push for the full surplus.
- All burn estimates and suggestions carry the standard **non-medical-advice disclaimer** (Section 18); the feature is informational, not a prescription.

**Control & consent:**

- **Opt-in by default** — the burn-the-extra nudge is **OFF until the user explicitly enables it.**
- **Fully customizable per notification type** (eat, water, goal-complete, burn-the-extra): each can be independently toggled, rescheduled, capped, or muted.
- **One-tap global off** and per-type off from both wrist and phone; respects **quiet hours** and the global frequency caps in Section K.
- **Device benefit + graceful fallback:** the rich one-tap, live-burn-down experience requires a **Vitala device**; users without one receive equivalent **phone notifications** (informational nudge + deep-link into the app), with the **identical safety rules applied**.

> **Summary safety stance:** awareness, not pressure. The band's job is to *offer* a healthy, enjoyable way to balance an occasional indulgence — capped, gentle, opt-in, medically aware, and instantly dismissible. If in doubt, the engine stays quiet.

##### Notification Governance & Customization

All on-wrist nudges in this subsection — meal/eat, hydration, goal progress and completion, and the calorie-balance "burn the extra" card — ride the **existing notification-frequency governance defined in Section K** and inherit the medical-safety and eating-disorder guardrails of **Section 18**. Nothing here introduces a new notification pathway; it layers actionable wrist delivery on top of governed phone notifications.

- **Per-type toggles:** Every notification type is independently enable/disable-able — breakfast, lunch, evening chai/snack, dinner, "haven't eaten," medication-with-food, hydration, heat-bump, post-workout hydration, per-goal progress, per-goal completion, weekly summary, and burn-the-extra. The burn-the-extra nudge is **opt-in (OFF by default)**; all others are individually rescheduled, capped, or muted.
- **Quiet hours:** A single global quiet-hours window (default 10:00 PM–7:00 AM) suppresses all wrist nudges; suppressed nudges are silently dropped, not queued for wake-up (unless the user opts into a morning digest). The only exceptions are user-configured critical medication reminders and urgent-safety exceptions per **Section 18**.
- **Daily caps & de-duplication:** Per-day frequency caps prevent notification fatigue, with independent sub-caps per stream (meal, hydration, goal: default 2/goal/day, burn-the-extra: hard max 1/day). Snoozes never bypass a cap. Meal, water, goal, and burn nudges are **de-duplicated against each other** and share the global per-day ceiling (Section K), so the combined wrist volume stays within the user's chosen limits and the wrist never feels noisy.
- **First-party vs. phone fallback:** The rich, one-tap, glanceable, haptic wrist experience (voice/chip logging, ring animations, live burn-down, celebration haptics) is a **benefit of owning a Vitala device**. Users on third-party wearables or phone-only always receive the **same nudges as governed phone notifications** with a one-tap deep-link to act in-app — full informational parity, with identical safety rules applied; only the on-wrist richness is the purchased upgrade.
- **Safety overrides (Section 18 + ED guardrails):** Eating-disorder safety flags can suppress "haven't eaten" prompts, intake-pressure language, and burn-the-extra nudges entirely (auto-disable on risk patterns); medical-condition profiles throttle or disable exertion-linked prompts and restrict suggestions to the Gentle tier. These overrides take precedence over all engagement and product goals; when in doubt, the engine stays quiet.

#### Success Metrics

- **Device attach rate** — % of active users who purchase a first-party Vitala Watch or Vitala Band (and bundle attach rate via the Product Store, Section J).
- **Connected-wearable penetration** — % of active users with at least one connected data source (first-party, third-party, or phone-only motion), and % with a *wrist* wearable supplying HR/sleep.
- **Sync reliability** — successful-sync rate and median sync latency per source type; % of days with continuous (gap-free) coverage for connected users.
- **Activity-goal completion** — % of users hitting daily step / active-minute / move goals, and workout/sport sessions logged per active user per week.
- **Accuracy uplift** — share of users on **Measured TDEE** (vs profile estimate), and measured reduction in calorie-target error / improvement in goal-prediction accuracy versus profile-only users.
- **Retention & engagement impact** — retention, DAU/MAU, and nutrition-logging consistency for users with a connected wearable vs without; HealthCoins (M) earned from verified activity.

---

### O. Custom Nutrition Kit (Personalized Product Kit & Subscription)

#### Feature Description

**What it is:** The **Custom Nutrition Kit** is a personalized, auto-composed, subscribable set of *our* curated products (Section J) that, taken together, fulfil **all** of the user's identified nutrition needs and correct **all** detected deficiencies — sized to the individual person and verified safe. It is the intelligent, individualized evolution of the static Section J bundles ("Deficiency Correction", "Goal-Based", "Condition-Specific"): instead of a fixed pre-packed bundle, the kit is assembled per-user, per-report, and re-assembles itself over time.

**What it is built from (three evidence sources):**

| Source | Section | What it contributes to the kit |
|---|---|---|
| **Health Report** | F | Objective lab values (e.g., Vit D = 12 ng/mL, B12 = 180 pg/mL, Ferritin, HbA1c, lipid panel), trends across uploads |
| **AI Medical Analysis** | G | Deficiency detection, severity/"intensity" grading, health risks, supplement recommendations, priority ranking |
| **Dietitian Suggestion** | I | Human expert review, approval, manual add/remove/substitute, condition-aware adjustments |

**Core promise:** One subscription box that contains exactly what *this* person needs — nothing they are allergic to, nothing that double-doses or interacts dangerously, and nothing that a clinician hasn't been able to review. The kit is explicitly framed (per §26) as a **commercial recommendation** that is **decoupled from the medical advice** that justifies it: the user always sees *why* each item is in the kit (the deficiency/goal it addresses) separately from the *buy* action.

**Honesty posture:** Doses, timelines, and "expected correction" estimates are presented as estimates with ranges, never as guarantees. Diagnosis and treatment of medical conditions are deferred to clinicians (§18).

---

#### How the Kit Is Composed (the algorithm)

**Pipeline overview:** `Gather inputs → Map needs to products → Dose by severity → De-duplicate overlaps → Apply hard safety filters → Prioritize/cap → Dietitian review → Finalize kit`.

**Step 0 — Gather inputs**

| Input | Source | Example |
|---|---|---|
| Detected deficiencies + severity ("intensity") | G (derived from F) | Vit D 12 ng/mL → *Severe*; B12 180 pg/mL → *Low/borderline* |
| Goals (calorie/macro budget, target) | B | Muscle gain, +1.0 g/kg protein gap |
| Dietary preferences | User profile | Vegetarian / Vegan / Jain / Halal |
| Medical conditions | F/G + profile | PCOS, hypothyroid, CKD, pregnancy |
| Current diet gaps | E | Avg protein intake 0.6 g/kg vs 1.4 target; chronic low fibre |
| Current medications/supplements | Profile/I | Levothyroxine, metformin, existing multivitamin |
| Person details | B profile | Age, sex, weight, height, life stage |

**Step 1 — Severity grading ("intensity").** Each deficiency from G is bucketed, and the bucket drives the target corrective dose.

| Nutrient | Severe | Moderate | Mild/Borderline | Optimal (exclude) |
|---|---|---|---|---|
| Vitamin D (25-OH) | < 20 ng/mL | 20–29 | 30–40 (low-normal) | > 40 |
| Vitamin B12 | < 200 pg/mL | 200–300 | 300–400 | > 400 |
| Ferritin (iron stores) | < 15 ng/mL | 15–30 | 30–50 | > 50 |
| Protein (vs target) | gap > 0.8 g/kg | 0.4–0.8 | < 0.4 | meets target |

*(Thresholds are configurable and lab-reference-range-aware; G owns the canonical grading.)*

**Step 2 — Map each need to candidate products (J).** For every unmet need, query the catalog for products whose *active nutrient* covers it, filtered by the user's dietary preference (e.g., vegan D3 from lichen, not lanolin).

**Step 3 — Dose by severity.** Target dose scales with the severity bucket, clamped to the per-nutrient **upper safe limit (UL)**.

| Severity | Dosing logic (illustrative, Vit D) | Target |
|---|---|---|
| Severe | Aggressive correction phase | 60,000 IU/week (loading) → 2,000 IU/day maintenance |
| Moderate | Standard correction | 2,000 IU/day |
| Mild | Top-up / maintenance | 1,000 IU/day |

**Step 4 — Resolve overlaps (no double-dosing).** Build a per-nutrient running total across all selected products (including multivitamins and the user's *existing* supplements). If a multivitamin already supplies 1,000 IU Vit D, the standalone D product is sized to fill only the remainder. Overlapping items are merged or down-sized so that **total daily delivered ≤ UL** for every nutrient.

**Step 5 — Hard safety filters (non-negotiable, run before anything is shown):**
- **Allergen exclusion (hard stop):** any product whose ingredients/derivation match a profile allergen is removed entirely (e.g., soy-based, fish-oil, dairy-whey, gluten, shellfish-derived). Never substituted silently — gap is flagged (see Edge cases).
- **Nutrient–nutrient & dose ceilings:** enforce ULs (e.g., total iron, total Vit A, total zinc) and known antagonisms (e.g., calcium impairs iron absorption → schedule apart, not co-dose).
- **Medication–nutrient interactions:** flag/exclude per interaction table.

| Medication | Interacting nutrient | Action |
|---|---|---|
| Levothyroxine | Calcium, Iron | Separate by 4 h (scheduling note, not exclusion) |
| Metformin | B12 | *Boost* B12 (depletion risk) |
| Warfarin / anticoagulants | Vitamin K, high-dose Vit E, fish oil | Exclude → dietitian/doctor referral |
| SSRIs / triptans | High-dose St. John's-type botanicals | Exclude |

- **Pregnancy/medical flags:** if pregnant/breastfeeding or flagged condition (CKD, liver disease), high-risk items (e.g., high-dose Vit A, certain herbals) are withheld and routed to clinician (§18).

**Step 6 — Prioritize & cap.** Rank by G's priority score (severity × health risk). Cap the kit at a sensible item count (e.g., 5–6 SKUs) to avoid pill fatigue; lower-priority mild gaps are deferred to food-based advice (D) or a later kit.

**Step 7 — Dietitian review/approval (I).** The assembled draft kit (items, doses, rationale, flags) is routed to a nutritionist/dietitian who can approve, adjust doses, swap SKUs, or escalate to a doctor. Kit is marked **"Expert-reviewed"** only after sign-off. (User may decline — see Edge cases.)

**Step 8 — Finalize.** Present the kit with per-item rationale, schedule, price, savings, and disclaimers.

**Worked example kit**

*Profile:* Female, 29, vegetarian, PCOS. Report: **Vit D 12 ng/mL (severe)**, **B12 195 pg/mL (low)**, **Ferritin 18 (moderate-low)**; diet log (E) shows **protein 0.6 g/kg vs 1.3 target**; goal (B) weight management. Medication: metformin. No allergies declared.

| # | Product (J) | Addresses | Dose / form | Why this item |
|---|---|---|---|---|
| 1 | Vitamin D3 (vegan, lichen) 60k IU sachets + 2,000 IU daily | Vit D 12 → severe | Weekly loading ×8 wks, then daily | Severe deficiency needs loading then maintenance; vegan form respects veg pref |
| 2 | Methylcobalamin B12 1,500 mcg | B12 195 → low | 1 tablet/day | Vegetarian diet + metformin both deplete B12 — boosted dose |
| 3 | Iron bisglycinate (gentle, low-constipation) 25 mg + Vit C | Ferritin 18 | 1/day, away from #4 & coffee | Moderate-low stores; Vit C aids absorption; scheduled apart from calcium |
| 4 | Plant protein blend (pea+rice), unsweetened | Protein gap 0.7 g/kg | 1–2 scoops/day | Closes diet-log protein gap; supports PCOS weight goal; veg-friendly |
| 5 | Myo-inositol + D-chiro (40:1) | PCOS support | 2 g BID | Condition-specific (PCOS); flagged as supportive, dietitian-confirmed |

*Flags shown to user:* metformin → B12 boosted (good); iron scheduled apart from any calcium; inositol is supportive, not a PCOS cure (§18). **Status: Pending dietitian review.**

---

#### Personalization & Safety

**Person-level personalization.** Composition and dosing adapt to:
- **Age / sex / life stage:** e.g., higher iron need for menstruating women; senior B12 absorption; pediatric exclusions.
- **Weight / body metrics:** per-kg dosing where relevant (protein in g/kg; some weight-banded doses).
- **Conditions:** condition-specific add-ons (PCOS → inositol; hypothyroid → selenium-aware) and condition-driven exclusions.
- **Goals (B):** muscle gain biases protein/creatine; weight loss biases fibre/protein satiety; the kit never pushes calories that conflict with the B budget.

**Severity-scaled dosing.** Dose is a function of deficiency intensity (Step 1/3): **Vit D 12 ng/mL (severe) → loading protocol**, whereas **35 ng/mL (low-normal) → maintenance only**. Doses are always clamped to the upper safe limit.

**Allergies — hard exclusion.** Declared allergens cause **outright removal** of any matching product (by ingredient and by derivation, e.g., fish-oil omega-3 for a fish allergy). The kit will *never* silently substitute an allergen-bearing item; if no safe product exists for a need, the gap is surfaced with a food-based alternative and a flag (Edge cases).

**Pregnancy / medical flags — defer to doctor (§18).** Pregnancy, breastfeeding, CKD, liver disease, anticoagulant use, or any G-flagged red flag cause high-risk items to be **withheld** and the user routed to clinician confirmation before those items can be added. The kit clearly states what was withheld and why.

**Commercial transparency (§26).** Every kit screen separates **advice** from **sale**:
- A non-commercial **"Why you need this"** panel (sourced from F/G/I) is shown distinctly from the **"Add to kit / Subscribe"** commercial action.
- Items are labelled **"Sponsored by our store"** / **"This is a product recommendation."**
- Where a food-first option exists, it is shown *first or alongside* (e.g., "You can also raise B12 via fortified foods"), so the product is a convenience, not the only path.

**Disclaimers (§18).** Persistent: *"Supplements are not a substitute for medical treatment. Dosing estimates are based on your reported labs and may change. Consult your doctor before starting, especially if pregnant, breastfeeding, or on medication."* Estimated correction timelines are shown as ranges ("Vit D typically normalizes in ~8–12 weeks").

---

#### The Custom Kit Subscription

**Auto-delivery.** Once approved, the kit ships **monthly** (cadence configurable; some items quarterly). Each shipment matches the *current* approved composition.

**Re-test-and-adjust loop (the key differentiator).** The kit is not static — it tracks the user's labs:
1. App **prompts a re-test** at the clinically appropriate interval per nutrient (e.g., Vit D recheck ~12 weeks).
2. User uploads the new report (F) → G re-grades severity.
3. Kit **auto-proposes adjustments**: corrected nutrient → drop the item or step down to maintenance dose; worsened/new deficiency → add/scale up.
4. Changes are routed through the same safety filters + **dietitian re-approval** before the next shipment.

| Re-test result | Kit action |
|---|---|
| Vit D 12 → 38 ng/mL (corrected) | Drop loading dose; step down to 1,000 IU maintenance or remove |
| B12 still low | Continue / escalate dose; check adherence |
| New low ferritin | Add iron item (after safety + review) |
| All optimal | Offer downgrade to **Maintenance Kit** or pause |

**Subscription controls.** Pause, skip a delivery, swap a SKU (within safe alternatives), change cadence, or cancel — all self-service, no lock-in.

**Pricing & savings.** The kit is priced **below the sum of buying items individually** (bundle discount, e.g., 10–20% off + subscriber discount). The UI shows a transparent breakdown:

| Line | À la carte | In kit |
|---|---|---|
| Vit D3 | ₹599 | — |
| B12 | ₹449 | — |
| Iron + C | ₹399 | — |
| Plant protein | ₹1,299 | — |
| Inositol | ₹899 | — |
| **Total** | **₹3,645** | **₹2,999 (save ₹646, ~18%)** |

**HealthCoins (M).** Redeemable at checkout, capped at **30%** of order value per §M. Earned HealthCoins (e.g., for logging, re-testing on time) can offset subscription cost.

**Delivery tracking.** Standard order tracking via J/orders; shipment notifications and ETA.

**"Kit explained" expert video.** Each kit includes a short clinician/dietitian video walking through *what's in your kit and why*, reinforcing the expert-reviewed, advice-first framing.

---

#### Integration

| Integrates with | Section | Link / behavior |
|---|---|---|
| Health Report | F | Kit is generated from uploaded labs; re-test loop re-reads new reports |
| AI Medical Analysis | G | Source of deficiencies, severity, priorities, interaction checks |
| Diet Plan | D | The generator **schedules** each approved kit item into the day (timing, absorption/interaction context) and reconciles kit-delivered macros/micros against the B budget; kit composition is owned here, scheduling is owned by D |
| Dietitian | I | Review/approval step; manual edits; re-approval on adjustment; "kit explained" video |
| Store / Orders | J | Kit is a composed order/subscription product; fulfilment, tracking, returns |
| HealthCoins | M | Earn (adherence, on-time re-test) and redeem (30% cap) |
| Daily Summary | H | Kit-item intake (taken/skipped) is **reported** in the digest as kit adherence; on-time-re-test and adherence-based HealthCoins are reflected there; on-wrist nudges via N |

---

#### Edge Cases

| Case | Behavior |
|---|---|
| **Nothing deficient** | No corrective kit is forced. Offer an optional **Maintenance Kit** (e.g., baseline D3 + omega-3 + protein top-up aligned to goals) clearly marked optional, or simply confirm "no supplements needed — here's a food-first plan (D)." |
| **Too many products** | Cap kit size (e.g., 5–6 SKUs); prioritize by G's severity × risk score. Lower-priority mild gaps deferred to diet plan (D) or a future kit; user can see the full deferred list. |
| **Allergy leaves a gap** | If every product for a needed nutrient is excluded by an allergen, **never substitute silently**. Surface the gap, recommend a **food-based alternative** (D) and/or a dietitian-sourced safe option, and **flag** it prominently: "We couldn't safely include an iron supplement due to your shellfish allergy — here are food sources and a dietitian referral." |
| **User declines dietitian review** | Kit can still be purchased, but is labelled **"Not expert-reviewed"** (vs "Expert-reviewed"). High-risk items (pregnancy/medication flags) remain **blocked** until clinician sign-off regardless of decline. Disclaimers strengthened. |
| **Conflicting medication (e.g., warfarin)** | Interacting items excluded and user routed to doctor; kit proceeds with the safe remainder. |
| **Stale labs** | If the report is older than the validity window for a nutrient, prompt re-test before shipping dose changes; ship maintenance-safe defaults meanwhile. |

---

## 6. Technical Architecture (Detailed)

### System Architecture Overview

#### Architecture Pattern

**Hybrid Microservices Architecture**

- Core services as microservices (AI, Analytics, Payment)
- Shared database for related services
- API Gateway for unified access
- Event-driven communication for async operations

### Technology Stack

#### Frontend

- **Mobile Application**
  - Framework: Flutter (Android + iOS)
  - State Management: Provider / Riverpod / Bloc
  - Local Storage: SQLite / Hive
  - Image Handling: Cached Network Image
  - Camera: Camera Plugin
  - Push Notifications: Firebase Cloud Messaging (FCM)

#### Backend

- **API Server**

  - Framework: Django REST Framework / Node.js (Express)
  - Language: Python / TypeScript
  - Authentication: JWT (JSON Web Tokens)
  - API Documentation: Swagger/OpenAPI
- **AI/ML Services**

  - Framework: Python (TensorFlow / PyTorch)
  - Model Serving: TensorFlow Serving / TorchServe
  - Image Processing: OpenCV, PIL
  - OCR: Tesseract / Google Cloud Vision API
  - NLP: spaCy / BERT for report analysis

#### Database

- **Primary Database**

  - PostgreSQL (relational data: users, orders, products)
- **NoSQL Database**

  - MongoDB / Firebase Firestore (unstructured data: logs, analytics)
- **Cache**

  - Redis (session management, frequent queries)
- **Search**

  - Elasticsearch (food database, product search)

#### Storage

- **File Storage**
  - AWS S3 / Google Cloud Storage (images, PDFs)
  - CDN: CloudFront / Cloudflare (content delivery)

#### Infrastructure

- **Cloud Provider**

  - AWS / Google Cloud Platform / Azure
- **Containerization**

  - Docker
  - Kubernetes (orchestration)
- **CI/CD**

  - GitHub Actions / GitLab CI / Jenkins

### System Components

#### 1. User Management Service

- User registration/authentication
- Profile management
- Session management
- Role-based access control

#### 2. Food Recognition Service

- Image upload handling
- AI model inference
- Food database lookup
- Nutritional calculation

#### 3. Diet Planning Service

- Plan generation algorithm
- Meal database management
- Personalization engine
- Plan updates and adjustments

#### 4. Health Report Service

- PDF upload and storage
- OCR processing
- Data extraction
- Report analysis
- Trend tracking

#### 5. Analytics Service

- User behavior tracking
- Progress calculations
- Dashboard data aggregation
- Report generation

#### 6. Recommendation Engine

- Product recommendations
- Meal recommendations
- Content recommendations
- ML-based personalization

#### 7. Notification Service

- Push notifications
- Email notifications
- SMS notifications
- In-app notifications

#### 8. E-commerce Service

- Product catalog
- Shopping cart
- Order management
- Payment processing
- Inventory management

#### 9. Expert Consultation Service

- Expert profiles
- Booking system
- Video/audio call integration
- Consultation records

#### 10. Lab Integration Service

- Home sample collection booking
- Lab partner API integration
- Report retrieval
- Status updates

### Data Flow Architecture

#### Food Recognition Flow

1. User takes photo → Mobile app
2. Image uploaded → API Gateway
3. Image stored → Cloud Storage
4. Image sent → Food Recognition Service
5. AI model processes → Returns food items
6. Nutritional data fetched → Food Database
7. Response sent → Mobile app
8. User confirms/logs → Nutrition Tracker updated

#### Health Report Analysis Flow

1. User uploads PDF → API Gateway
2. PDF stored → Cloud Storage
3. PDF sent → Report Processing Service
4. OCR extracts text → Text extraction
5. Data parsed → Structured data
6. AI analyzes → Risk assessment
7. Recommendations generated → Recommendation Engine
8. Report stored → Database
9. Results sent → Mobile app

### Scalability Design

#### Horizontal Scaling

- Stateless API services (can scale horizontally)
- Load balancer distribution
- Database read replicas
- CDN for static content

#### Vertical Scaling

- Database optimization
- AI model inference servers (GPU-enabled)
- Caching layers

#### Performance Optimization

- Database indexing
- Query optimization
- Caching frequently accessed data
- Lazy loading for images
- Pagination for large datasets

### Security Architecture

#### Authentication & Authorization

- JWT tokens with expiration
- Refresh token mechanism
- Multi-factor authentication (optional)
- OAuth integration (Google, Apple, Facebook)

#### Data Encryption

- HTTPS/TLS for data in transit
- AES-256 encryption for data at rest
- Encrypted database fields for sensitive data
- Secure key management (AWS KMS / HashiCorp Vault)

#### API Security

- Rate limiting
- API key management
- Input validation and sanitization
- SQL injection prevention
- XSS protection

#### 11. Device/Wearable Ingestion Service

- First-party Vitala watch/band pairing and BLE/sync handling
- Universal connector adapters (Apple HealthKit, Google Health Connect/Wear OS, Fitbit, Garmin, Samsung Health, Mi/Noise/boAt/Amazfit, CGM, smart-scale, BP monitor)
- Raw device payload ingestion, dedup, and OAuth/token refresh per provider
- Writes to devices and triggers normalization; backfill and webhook intake

#### 12. Health-Data Normalization (NHDM) Service

- Maps heterogeneous provider payloads into the Normalized Health Data Model (NHDM)
- Unit conversion, timezone alignment, and conflict resolution across overlapping sources
- Persists canonical health_metrics stream and workouts; emits events for analytics and digests

#### 13. Coin Ledger Service

- Authoritative HealthCoins balance and double-entry transaction ledger
- Accrual rules for logging, adherence, and device sync; redemption against kits and store
- Idempotent earn/spend operations with audit trail

#### 14. Meal-Assistant NLU Service

- Natural-language meal parsing for text, voice, and WhatsApp channels
- Smart clarification (disambiguation prompts) and conversational logging flows
- Resolves portions/units, applies learned_preferences, and writes daily_nutrition_logs via assistant source

#### 15. Daily-Digest Service

- Composes the Daily AI Summary digest from nutrition, health_metrics, workouts, and adherence
- Scheduled per-user generation respecting meal_windows and timezone; persists daily_digests
- Hands off to Notification Service for delivery (push/email/WhatsApp)

#### 16. Kit Composition Service

- Composes Custom Nutrition Kits (kits/kit_items) from user dietary profile, plan, and health signals
- Veg/Non-Veg filtering, dosage/quantity computation, and approval workflow
- Manages kit_subscriptions lifecycle (create, approve, renew, pause) and Coin Ledger redemption

#### 17. Adaptive Diet-Plan Service

- AI Diet Plan Generator using user_dietary_profile, health_metrics, and goals
- Next-Day Adaptive recalculation from prior-day plan_adherence and logged intake
- Records diet_plan_generations and adherence; emits plan updates to clients

#### Wearable Data Ingestion Flow

1. Device records data (Vitala or third-party) → Wearable/app SDK
2. Data pushed/synced → API Gateway (/api/devices/{id}/sync or provider webhook)
3. Raw payload received → Device/Wearable Ingestion Service
4. Provider adapter authenticates and dedups → devices updated (last_synced)
5. Raw metrics forwarded → Health-Data Normalization (NHDM) Service
6. Payload normalized (units, timezone, conflicts) → health_metrics and workouts persisted
7. Normalization events emitted → Analytics Service, Daily-Digest Service, Adaptive Diet-Plan Service
8. Eligible activity scored → Coin Ledger Service accrues HealthCoins
9. Updated metrics/trends sent → Mobile app

#### Conversational Meal-Logging Flow

1. User describes meal via text/voice/WhatsApp → Channel adapter
2. Message routed → API Gateway (/api/food/assistant)
3. Utterance parsed → Meal-Assistant NLU Service (intent, food items, portions)
4. Ambiguity detected → Clarification prompt returned (/api/food/clarify) → User replies
5. Resolved items enriched → Food Recognition Service / Food Database (nutrition, Veg/Non-Veg, confidence, estimate_low/high)
6. learned_preferences applied → Portions/defaults personalized
7. Entry written → daily_nutrition_logs (source=assistant, logged_via channel, eaten_at for back-dating)
8. Logging rewarded → Coin Ledger Service accrues HealthCoins
9. Confirmation + running totals returned → User; signals forwarded to Daily-Digest and Adaptive Diet-Plan Services
```

---

## 7. AI/ML Modules (Detailed Specifications)

### AI Module 1: Food Recognition System

#### Model Architecture

- **Base Model**: Custom CNN or Vision Transformer (ViT)
- **Training Data**:
  - Public datasets (Food-101, UEC Food-256)
  - Custom dataset (regional foods, restaurant dishes)
  - User-contributed data (with permission)

#### Model Specifications

- **Input**: Image (640x480 or higher resolution)
- **Output**:
  - Food items with confidence scores
  - Portion size estimates
  - Bounding boxes for multiple foods

#### Performance Targets

- **Accuracy**: >85% for common foods
- **Latency**: <3 seconds per image
- **Multiple Foods**: Detect up to 5 food items per image
- **Regional Foods**: >70% accuracy for regional dishes

#### Model Training

- **Dataset Size**: 100,000+ food images
- **Data Augmentation**: Rotation, brightness, contrast adjustments
- **Training Framework**: TensorFlow/PyTorch
- **Deployment**: TensorFlow Serving / ONNX Runtime

#### Continuous Improvement

- User feedback loop (correct/incorrect identifications)
- Regular model retraining
- A/B testing for model improvements
- Accuracy monitoring and alerts

### AI Module 2: Health Report Analysis

#### OCR System

- **Technology**: Tesseract OCR + Custom preprocessing
- **Alternative**: Google Cloud Vision API / AWS Textract
- **Accuracy Target**: >95% text extraction accuracy

#### Data Extraction

- **Pattern Recognition**:
  - Regex patterns for test names
  - Value extraction (numbers, units)
  - Reference range identification
  - Date extraction

#### Analysis Models

- **Risk Classification Model**

  - Input: Test values, user profile
  - Output: Risk level (low, medium, high, critical)
  - Method: Rule-based + ML classification
- **Deficiency Detection Model**

  - Input: Test values vs. reference ranges
  - Output: Deficiency identification and severity
  - Method: Rule-based thresholds + pattern recognition

#### Recommendation Generation

- **Rule-Based Engine**

  - Medical guidelines integration
  - Condition-specific rules
  - Safety checks
- **ML Enhancement**

  - Personalization based on user history
  - Success rate prediction
  - Recommendation ranking

### AI Module 3: Personalized Diet Plan Generator

#### Algorithm Components

1. **Calorie & Macro Calculator**

   - BMR/TDEE calculation
   - Goal-based adjustments
   - Medical condition modifications
2. **Food Selection Algorithm**

   - Database filtering (preferences, restrictions)
   - Nutritional completeness check
   - Variety optimization
   - Cost considerations (optional)
3. **Meal Combination Generator**

   - Constraint satisfaction problem (CSP)
   - Nutritional optimization
   - Taste preference learning (if data available)
4. **Plan Optimization**

   - Macro balance optimization
   - Micronutrient completeness
   - Meal timing optimization
   - Preparation time consideration

#### Personalization Factors

- User preferences (learned from history)
- Cultural food preferences
- Budget constraints
- Cooking skill level
- Time availability
- Past plan effectiveness

### AI Module 4: Product Recommendation System

#### Recommendation Approaches

1. **Content-Based Filtering**

   - Match product features to user needs
   - Deficiency-based recommendations
   - Goal-based recommendations
2. **Collaborative Filtering**

   - Users with similar profiles
   - Popular products in user segment
   - User reviews and ratings
3. **Hybrid Approach**

   - Combine content-based and collaborative
   - Boost recommendations based on multiple factors
   - Explanation generation (why recommended)

#### Recommendation Ranking

- Relevance score (how well product matches need)
- User preference score (historical behavior)
- Popularity score (other users' success)
- Trust score (expert validation, reviews)

### AI Module 5: Meal Generation AI

#### Model Inputs

- Target calories
- Target macros (protein, carbs, fats)
- Available ingredients (optional)
- Dietary restrictions
- Cuisine preferences
- Time constraints

#### Model Outputs

- Meal composition (foods with quantities)
- Nutritional breakdown
- Recipe instructions
- Preparation time
- Cooking difficulty

#### Approach

- **Rule-Based Generation** (primary)

  - Food database filtering
  - Macro optimization
  - Ingredient combination rules
- **ML Enhancement** (future)

  - Flavor pairing learning
  - User preference prediction
  - Recipe generation from ingredients

### AI Module 6: Conversational Meal-Assistant NLU

#### Purpose

- Powers `/api/food/assistant` (natural-language meal logging), `/api/food/clarify`, and the WhatsApp + in-app voice channels.
- Converts free-text, Hinglish, and transcribed-voice utterances into structured `daily_nutrition_logs` entries, populating `logged_via` (assistant), `source` (assistant), `confidence`, and `eaten_at` for back-dated meals.

#### Pipeline

1. **Channel Normalization**

   - Input from in-app chat, voice (ASR transcript), or WhatsApp Business webhook
   - Speech-to-text via Whisper (en-IN, hi-IN) for voice; emoji/sticker stripping for WhatsApp
2. **Intent Classification**

   - Intents: `log_meal`, `edit_log`, `delete_log`, `ask_nutrition`, `ask_plan`, `swap_food`, `set_dietary_pref`, `smalltalk`
   - Method: fine-tuned transformer classifier + few-shot LLM fallback for low-confidence intents
3. **Entity / Slot Extraction**

   - Slots: food_item, quantity, unit, meal_type, time_reference ("yesterday dinner", "kal subah"), veg_nonveg_hint
   - NER tuned for code-mixed Hinglish and regional dish names; normalizes to canonical food-database IDs
4. **Slot Resolution & Smart Clarification**

   - Resolves time_reference to `eaten_at` (supports back-dating distinct from `created_at`)
   - When required slots are missing or ambiguous, emits a clarification turn via `/api/food/clarify` rather than guessing (e.g., "Was the dal made with ghee or plain?")
   - Cross-references `user_dietary_profile` to flag veg/non-veg conflicts before logging
5. **Structured Output**

   - Returns normalized log payload with per-item confidence; values below the clarification threshold trigger step 4

#### Inputs

- Raw utterance (text / voice transcript), channel, user_id
- User context: `user_dietary_profile`, recent `daily_nutrition_logs`, active `meal_windows`, `learned_preferences`

#### Outputs

- Intent + confidence
- Resolved slots mapped to food-database entities with quantities and `eaten_at`
- Clarification question (when confidence below threshold) or committed log reference

#### Language & Voice Handling

- **Code-Mixing**: Hinglish tokenizer; transliteration layer (Devanagari ↔ Latin)
- **Voice**: streaming ASR with partial-transcript intent preview; confidence penalty applied to ASR-sourced logs
- **Disambiguation Memory**: persists user corrections to `learned_preferences` (e.g., "roti" → user's default size/flour)

#### Performance Targets

- **Intent Accuracy**: >92% on top intents; >85% on Hinglish utterances
- **Slot F1**: >0.88 for food_item + quantity
- **Latency**: <1.5s text, <3s voice (including ASR)
- **Clarification Rate**: <20% of log_meal turns require a clarification round

#### Continuous Improvement

- Logs accepted vs. corrected slots back into training set
- Active-learning queue for low-confidence and clarified turns
- A/B testing of clarification-threshold tuning

### AI Module 7: Adaptive Diet-Plan Generator

#### Purpose

- Powers the enriched `/api/diet/plan/generate` and `/api/diet/plan/next-day`.
- Generates response-driven plans and runs a daily adherence loop that adapts the next day's plan from observed behavior (`plan_adherence`) rather than only the static profile.
- Persists each generation to `diet_plan_generations` for reproducibility and adherence attribution.

#### Inputs

- Static: `user_profiles`, `user_dietary_profile` (veg/non-veg, restrictions, kit subscription via `kit_subscriptions`)
- Dynamic: yesterday's `daily_nutrition_logs`, `plan_adherence` history, `health_metrics` (NHDM stream), `workouts`
- Derived energy targets from AI Module 9 (TDEE / activity) when wearables are paired

#### Generation Components

1. **Target Computation**

   - Pulls TDEE estimate (wearable-derived if available, else BMR/activity formula)
   - Goal + medical-condition adjustments
2. **Constraint-Satisfaction Meal Selection**

   - Hard constraints: dietary classification, allergens, kit availability
   - Soft constraints: `learned_preferences`, cuisine, cost, prep time
3. **Adherence-Aware Re-Planning (Next-Day Loop)**

   - Reads previous-day `plan_adherence` (which meals logged, skipped, swapped, over/under target)
   - Reallocates macros to compensate for surplus/deficit (carry-over budgeting)
   - Down-weights repeatedly-skipped foods; up-weights consistently-logged ones
   - Adjusts portion realism using the confidence/estimate range on logged items
4. **Plan Optimization**

   - Macro + micronutrient completeness, meal-timing alignment to `meal_windows`

#### Outputs

- Day plan (meals → foods + quantities) tagged with the `diet_plan_generations` id
- Per-meal rationale ("higher protein today to offset yesterday's deficit")
- Adherence-prediction score per meal (likelihood the user will follow it)

#### Adaptive Loop Mechanics

| Signal (prior day) | Plan response (next day) |
| --- | --- |
| Calorie surplus | Reduce next-day target within safe bounds |
| Meal consistently skipped | Replace slot or shift to `meal_windows` the user actually logs in |
| Frequent food swaps | Promote swapped-in foods into the candidate set |
| High workout load (from `workouts`) | Increase carb/protein allotment |

#### Performance Targets

- **Plan Generation Latency**: <5s
- **Constraint Satisfaction**: 100% hard-constraint compliance
- **Adherence Lift**: measurable improvement in 7-day `plan_adherence` vs. non-adaptive baseline

### AI Module 8: Daily Digest Narrative Generator

#### Purpose

- Powers the Daily-Digest Service and `/api/summary/daily`.
- Produces the natural-language Daily AI Summary persisted to `daily_digests`, combining nutrition, activity, plan adherence, and wearable signals into a single readable digest.

#### Inputs

- `daily_nutrition_logs` (totals, source mix, confidence)
- `plan_adherence` for the day vs. `diet_plan_generations` targets
- `health_metrics` + `workouts` (steps, sleep, heart-rate, active energy)
- Wearable-derived signals (recovery, TDEE) from AI Module 9
- HealthCoins earned (via Coin Ledger Service)

#### Generation Approach

- **Structured Aggregation** (deterministic): computes the day's facts — totals, deltas vs. goal, streaks, coins earned
- **Templated + LLM Narrative**: facts passed to a constrained LLM prompt that produces a concise, encouraging digest with grounded numbers only (no hallucinated metrics)
- **Insight Selection**: ranks candidate insights (e.g., "protein 18g below target", "best sleep this week") and surfaces the top 2-3
- **Next-Step Hook**: appends one actionable suggestion sourced from AI Module 7's next-day plan

#### Outputs

- Digest record in `daily_digests`: title, narrative body, highlighted metrics, suggested action, coin summary
- Push/WhatsApp-ready short form + expanded in-app form

#### Guardrails

- All numeric claims must trace to a source row; ungrounded figures are dropped
- Tone/medical-safety filter (no diagnostic language)
- Per-user delivery time aligned to `meal_windows` / quiet hours

#### Performance Targets

- **Generation Latency**: <2s per digest (batchable for scheduled delivery)
- **Factual Grounding**: 100% of cited numbers match source aggregates
- **Latency Budget**: digest batch for all active users completed within the pre-delivery window

### AI Module 9: Wearable Signal Derivation

#### Purpose

- Consumes the normalized `health_metrics` (NHDM) stream produced by the Health-Data Normalization Service from the first-party Vitala watch/band and universal sources (Apple HealthKit, Google Health Connect / Wear OS, Fitbit, Garmin, Samsung, Mi/Noise/boAt/Amazfit, CGM, smart-scale, BP monitor).
- Derives higher-order estimates — TDEE, VO2max, recovery/readiness — that feed AI Modules 7 and 8.
- All outputs are estimates (non-diagnostic) and are persisted with confidence back into `health_metrics`.

#### Inputs

- NHDM-normalized streams: heart-rate (resting + continuous), HRV, steps, active/basal energy, sleep stages, SpO2, workout sessions (`workouts`), weight (smart-scale), glucose (CGM), blood pressure
- Device provenance + `companion_pairings` to dedupe overlapping sources (e.g., phone steps vs. band steps)
- `user_profiles` (age, sex, height, weight) for formula baselines

#### Derived Signals

1. **TDEE Estimate**

   - Fuses active energy from wearables with BMR baseline; reconciles multi-device overlap via `companion_pairings` priority
   - Feeds the target computation in AI Module 7
2. **VO2max Estimate**

   - Submaximal estimation from HR response during `workouts` + demographic baseline
   - Trended over time; flagged low-confidence when no qualifying activity sessions exist
3. **Recovery / Readiness**

   - Combines HRV, resting HR trend, and sleep quality into a 0-100 readiness score
   - Drives workout-load adjustments in the adaptive plan and a digest insight

#### Source Reconciliation

- **Deduplication**: collapses duplicate metrics from multiple paired devices; first-party Vitala signals preferred when fidelity is higher
- **Gap Handling**: interpolation flags + reduced confidence for missing windows
- **Unit/Schema Normalization**: handled upstream by NHDM Service; this module assumes canonical units

#### Outputs

- Derived metrics written to `health_metrics` with `source` provenance, confidence, and estimate range (low/high)
- Readiness/TDEE/VO2max series exposed via `/api/health-metrics` and `/api/devices/{id}/metrics`

#### Guardrails & Performance Targets

- **Non-Diagnostic**: presented as estimates; out-of-range vitals routed to advisory copy, not diagnosis
- **TDEE Error**: target <10% vs. reference for users with consistent wearable data
- **Derivation Latency**: near-real-time on sync; batch backfill for historical imports

### AI Module 1 Update: Food Recognition Confidence Tiers & Clarification

- The Food Recognition System (`/api/food/recognize`, enriched) now emits a **confidence tier** per detected item and writes `confidence`, `estimate_low`, and `estimate_high` (portion/calorie range) to `daily_nutrition_logs`, with `source = scan`.
- **Confidence Tiers**:
  - **High** (auto-log): item + portion logged directly with the point estimate.
  - **Medium** (confirm): item logged but flagged for one-tap confirmation; estimate range surfaced to the user.
  - **Low** (clarify): handed off to the Smart Clarification flow (`/api/food/clarify` and AI Module 6) to resolve the item, portion, or veg/non-veg classification before commit.
- Recognition output is also enriched with veg/non-veg classification (cross-checked against `user_dietary_profile`) and suggested **companions** surfaced via `/api/food/companions`.
- User confirmations and clarifications feed back into both the recognition retraining set and `learned_preferences`.
```

---

## 8. Data Models & Database Schema

### Core Database Tables

#### Users Table

```
- user_id (PK, UUID)
- email (unique)
- phone (unique, optional)
- password_hash
- created_at
- updated_at
- last_login
- status (active, inactive, suspended)
- email_verified
- phone_verified
```

#### User Profiles Table

```
- profile_id (PK)
- user_id (FK)
- age
- gender
- height (cm)
- weight (kg)
- body_fat_percentage (optional)
- activity_level
- medical_conditions (JSON array)
- medications (JSON array)
- allergies (JSON array)
- dietary_preferences (JSON)
- created_at
- updated_at
```

#### Health Goals Table

```
- goal_id (PK)
- user_id (FK)
- goal_type (weight_loss, weight_gain, muscle_gain, medical, maintenance)
- target_weight (optional)
- start_date
- target_date
- current_weight
- status (active, completed, paused)
- created_at
- updated_at
```

#### Daily Nutrition Logs Table

```
- log_id (PK)
- user_id (FK)
- date
- meal_type (breakfast, lunch, dinner, snack)
- food_name
- quantity (grams)
- calories
- protein (grams)
- carbs (grams)
- fats (grams)
- fiber (grams)
- sugar (grams)
- sodium (mg)
- vitamins (JSON)
- minerals (JSON)
- created_at
```

#### Health Reports Table

```
- report_id (PK)
- user_id (FK)
- report_type (CBC, lipid, sugar, thyroid, vitamin, etc.)
- upload_date
- test_date
- file_path (S3 URL)
- extracted_data (JSON)
- analysis_results (JSON)
- risk_level
- created_at
- updated_at
```

#### Diet Plans Table

```
- plan_id (PK)
- user_id (FK)
- plan_type
- start_date
- end_date
- daily_calories
- daily_protein
- daily_carbs
- daily_fats
- meals (JSON array)
- status (active, completed, paused)
- created_at
- updated_at
```

#### Products Table

```
- product_id (PK)
- name
- category
- description
- price
- images (JSON array)
- nutritional_info (JSON)
- health_benefits (JSON)
- usage_instructions (text)
- stock_quantity
- status (active, discontinued, out_of_stock)
- created_at
- updated_at
```

#### Orders Table

```
- order_id (PK)
- user_id (FK)
- order_date
- total_amount
- status (pending, confirmed, shipped, delivered, cancelled)
- shipping_address (JSON)
- payment_status
- payment_method
- coins_redeemed (default 0; HealthCoins applied to this order)
- coin_discount_amount (USD value of redeemed coins = coins_redeemed / 100)
- cash_amount (product-subtotal cash charged, excludes shipping/tax)
- coin_redemption_id (FK -> coin_redemptions, nullable)
- coins_earned (HC cashback on the cash portion; credited Pending until return window closes)
- created_at
- updated_at
```

> **Coin System tables:** the HealthCoins reward/redemption system adds `coin_wallets`, `coin_transactions` (append-only ledger), `coin_earning_rules`, `coin_redemptions`, `coin_perks`, `coin_gifts`, `coin_donations`, and `coin_campaigns`. Full column definitions, ledger semantics, and reconciliation invariants are specified in **Section 5.M (HealthCoins Data Model & API)**.

#### Order Items Table

```
- order_item_id (PK)
- order_id (FK)
- product_id (FK)
- quantity
- price_per_unit
- total_price
```

#### Expert Consultations Table

```
- consultation_id (PK)
- user_id (FK)
- expert_id (FK)
- consultation_type
- scheduled_date
- scheduled_time
- status (scheduled, completed, cancelled)
- mode (video, audio, chat, in_person)
- notes (text)
- rating (1-5)
- feedback (text)
- created_at
- updated_at
```

### Database Relationships

- Users → User Profiles (1:1)
- Users → Health Goals (1:many)
- Users → Daily Nutrition Logs (1:many)
- Users → Health Reports (1:many)
- Users → Diet Plans (1:many)
- Users → Orders (1:many)
- Orders → Order Items (1:many)
- Products → Order Items (1:many)
- Users → Coin Wallets (1:1)
- Users → Coin Transactions (1:many)
- Orders → Coin Redemptions (0..1:1; consult/lab redemptions use a polymorphic source)
- Coin Earning Rules → Coin Transactions (1:many)

#### User Dietary Profile Table

Stores the Veg/Non-Veg classification (Section 5.A). Exactly one row per user; `user_profiles.dietary_profile_id` back-references it. The suggestion engines read the resolved **effective category** computed from these fields plus any active day-rule/exception.

```
user_dietary_profile
- dietary_profile_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, UNIQUE, one per user)
- primary_category (enum: VEGETARIAN|NON_VEGETARIAN, required, no default)
- sub_type (enum scoped to primary: PURE_VEG|EGGETARIAN|VEGAN|JAIN|SATTVIC
        |PESCATARIAN|FLEXITARIAN|GENERAL_NONVEG)
- non_veg_foods (jsonb/array; subset of [CHICKEN, RED_MEAT, FISH_SEAFOOD, EGG]; Non-Veg only)
- non_veg_frequency (enum: OCCASIONAL|WEEKLY|DAILY; or per-type jsonb override, nullable)
- modifiers (jsonb/array; overlays: HALAL, KOSHER, NO_BEEF, NO_PORK, NO_ONION_GARLIC,
        NO_ROOT_VEG, plus allergen codes; never expand allowed foods, only restrict)
- day_rules (jsonb/array; recurring/event veg windows: weekday sets,
        festival/fasting calendar refs e.g. NAVRATRI, SHRAVAN, EKADASHI)
- exceptions (jsonb/array; per-day/per-range overrides: {date|range, scope, effective_category};
        time-boxed, auto-expire, never alter calorie/macro floors)
- effective_category_cache (enum: VEGETARIAN|NON_VEGETARIAN; resolved value for "now", recomputed on edit)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Devices Table

One row per connected source (Section 5.N): first-party Vitala Watch/Band, platform aggregators (Apple HealthKit, Google Health Connect / Wear OS), cloud OAuth devices (Fitbit, Garmin), India bands (Mi/Noise/boAt/Amazfit), CGM / smart-scale / BP cuffs, and the phone-only pseudo-device. A user may have several simultaneously; per-category primaries are stored here.

```
devices
- device_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- vendor (enum: vitala|apple|wear_os|google|samsung|fitbit|garmin|amazfit_zepp
        |mi_xiaomi|noise|boat|generic_android|cgm|smart_scale|bp_monitor|phone)
- model (varchar(120); e.g. Vitala Watch Pro, Vitala Band, Apple Watch SE)
- connection_type (enum: native_ble|healthkit|health_connect|cloud_oauth|partner_sdk|phone_sensors)
- platform (enum: ios|android|cloud|first_party)
- serial_or_account_ref (varchar(160), nullable; BLE serial or vendor account id, encrypted)
- oauth_token_ref (varchar(160), nullable; vault ref for Fitbit/Garmin server-to-server tokens)
- firmware_version (varchar(40), nullable; Vitala OTA channel state)
- supported_metrics (jsonb/array; metric_types this device can emit)
- primary_for_categories (jsonb/array; categories this device wins dedup for,
        e.g. ["sleep"], ["workouts"]; user-overridable per category)
- granted_scopes (jsonb/array; HealthKit/Health Connect scopes the user consented to)
- sync_mode (enum: realtime_ble|background_observer|cloud_poll|on_app_open|on_reconnect_buffer)
- last_synced_at (timestamp, nullable)
- battery_pct (int, nullable; Vitala devices)
- status (enum: connected|disconnected|revoked|error, default connected)
- paired_at (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Health Metrics Table (NHDM)

The single **Normalized Health Data Model** stream (Section 5.N). Every raw vendor sample lands here in canonical units (steps as count, distance in metres, energy in kcal, HR in bpm, temperature in degrees C, UTC timestamps with IANA tz retained), tagged with provenance and a dedup decision. This is the only layer Sections B, E, F, G, H read from — they never touch raw vendor payloads.

```
health_metrics
- metric_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- device_id (uuid, FK -> devices.device_id; the source_device)
- source_platform (enum: native_ble|healthkit|health_connect|cloud_oauth|partner_sdk|phone_sensors)
- metric_type (enum: steps|distance_m|floors|active_kcal|total_kcal|hr_bpm|resting_hr
        |hrv_ms|spo2_pct|skin_temp_c|sleep_stage|stress|respiratory_rate|vo2max
        |ecg|blood_glucose_mgdl|body_weight_kg|body_fat_pct|bp_systolic|bp_diastolic
        |active_minutes|training_load|recovery_readiness|real_tdee_kcal)
- value (decimal; canonical-unit value)
- unit (varchar(20); fixed canonical unit for the metric_type)
- start_time (timestamptz, UTC)
- end_time (timestamptz, UTC; = start_time for instantaneous)
- timezone (varchar(40); user IANA tz at capture, e.g. Asia/Kolkata)
- granularity (enum: instantaneous|interval|daily_summary)
- measurement (enum: measured|estimated; sensor-measured vs algorithm-derived, per N transparency)
- confidence (decimal(3,2), 0.00-1.00)
- dedup_status (enum: kept|superseded; loser of a cross-source overlap is superseded, not deleted)
- dedup_group_id (uuid, nullable; links samples competing for the same time window/metric)
- raw_payload_ref (varchar(160), nullable; pointer to archived vendor blob, never read downstream)
- ingested_at (timestamp, indexed)
```

#### Workouts Table

Structured exercise/sport sessions (Section 5.N) — manual, phone-GPS, or device-reported — distinct from the continuous `health_metrics` stream. Per-session aggregates and zone breakdowns; underlying samples (HR series, route) reference back via `health_metrics`.

```
workouts
- workout_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- device_id (uuid, FK -> devices.device_id, nullable; null for manual logs)
- activity_type (enum: walk|run|cycle|swim|strength|yoga|cricket|football|badminton
        |kabaddi|tennis|hiit|other)
- detection (enum: auto_detected|device_logged|phone_gps|manual)
- start_time (timestamptz, UTC)
- end_time (timestamptz, UTC)
- duration_s (int)
- distance_m (decimal, nullable)
- active_kcal (decimal; calories burned, measured or estimated)
- avg_hr_bpm (int, nullable)
- max_hr_bpm (int, nullable)
- hr_zones (jsonb, nullable; seconds per zone)
- vo2max_estimate (decimal, nullable)
- training_load (decimal, nullable)
- route_ref (varchar(160), nullable; GPS polyline blob pointer)
- measurement (enum: measured|estimated)
- confidence (decimal(3,2))
- created_at (timestamp)
- updated_at (timestamp)
```

#### Kits Table

A user's Custom Nutrition Kit (Section 5.O) — the composed, approved bundle of products addressing their deficiencies/targets. One active kit per user (history retained via `status`). Composition and per-nutrient UL guarantees are owned by the Kit Composition Service; this table records the resulting kit and its approval state.

```
kits
- kit_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- name (varchar(120); e.g. "Priya's June Kit")
- composed_by (enum: ai|dietitian|admin; Kit Composition Service or override)
- target_deficiencies (jsonb/array; nutrients/risk flags this kit addresses, sourced from G/H)
- dietary_constraints_snapshot (jsonb; effective_category + modifiers used at compose time,
        e.g. plant/pea protein for vegan, algal omega-3, HPMC capsules, allergen exclusions)
- status (enum: draft|pending_approval|active|superseded|cancelled, default draft)
- approved_at (timestamp, nullable)
- approved_by (bigint, nullable; user_id who approved)
- effective_from (date, nullable)
- effective_to (date, nullable)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Kit Items Table

Line items of a kit: each product, its form, dose, and intake schedule. The schedule feeds the Adaptive Diet-Plan Service (which only *schedules* approved items) and the Daily-Digest adherence readout.

```
kit_items
- kit_item_id (uuid, PK)
- kit_id (uuid, FK -> kits.kit_id, indexed)
- product_id (bigint, FK -> products.product_id)
- nutrient_focus (jsonb/array; e.g. ["vitamin_d","b12"])
- form (enum: scoop|capsule|tablet|sachet|gummy|liquid; veg/non-veg-compliant form)
- dose_amount (decimal)
- dose_unit (varchar(20); g|mg|mcg|IU|ml|unit)
- per_nutrient_contribution (jsonb; nutrient -> amount, for UL ceiling reconciliation with food)
- schedule (jsonb/array; intake slots e.g. [{time:"08:00",with:"breakfast"}])
- veg_indicator (enum: veg|non_veg|egg; honest item label per A convention)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Kit Subscriptions Table

The recurring Custom Nutrition Kit subscription (Section 5.O). Subscriptions are **NOT payable by HealthCoins** (coins may only grant bonuses), consistent with Section 5.M; billing flows through the standard payment path, not the coin ledger.

```
kit_subscriptions
- subscription_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- kit_id (uuid, FK -> kits.kit_id; the kit being shipped each cycle)
- plan (enum: monthly|bimonthly|quarterly)
- billing_amount (decimal(10,2))
- currency (varchar(3), default INR)
- status (enum: active|paused|cancelled|past_due, default active)
- next_billing_date (date)
- next_ship_date (date)
- payment_method_ref (varchar(160); vault ref; coins never charged here)
- coin_bonus_granted (bigint, default 0; earn-only bonus per M, never a spend)
- started_at (timestamp)
- paused_at (timestamp, nullable)
- cancelled_at (timestamp, nullable)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Meal Windows Table

The learned, per-user meal schedule (Section 5.C) — stored as windows (ranges), not fixed clock times — that drives proactive check-ins, app-open capture, and the Conversational Meal Assistant's time handling.

```
meal_windows
- meal_window_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- meal_type (enum: breakfast|lunch|dinner|snack)
- window_start (time; local, in user's tz)
- window_end (time; local)
- typical_time (time; learned median within the window)
- days_of_week (jsonb/array; e.g. [0..6]; supports different weekend windows)
- confidence (decimal(3,2); strengthens as the learning engine observes more logs)
- source (enum: learned|user_set, default learned)
- last_reinforced_at (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Companion Pairings Table

The "goes well with" knowledge base (Section 5.C) used by meal-completion / companion-dish prompting. Pairings are filtered to the user's effective dietary category and active modifiers at prompt time.

```
companion_pairings
- pairing_id (bigint, PK)
- base_food_id (bigint, FK -> foods/food-database id, indexed)
- companion_food_id (bigint, FK -> foods/food-database id)
- relation (enum: typically_with|side|beverage|dessert|condiment)
- strength (decimal(3,2); how commonly the pair co-occurs; ranks the prompt)
- veg_class (enum: veg|non_veg|egg; companion's honest class, for in-category filtering)
- modifier_flags (jsonb/array; e.g. contains_onion_garlic, contains_beef; for overlay filtering)
- region (varchar(40), nullable; India-region bias, e.g. south_indian)
- active (bool, default true)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Learned Preferences Table

Per-user signals learned by the Meal-Assistant learning engine and scanner (Sections 5.C / 5.A) — smart defaults, accepted/corrected suggestions, portion habits, and confidence-tier adaptation. Distinct from the declared `user_dietary_profile` (which is authoritative); these only bias suggestions, never override safety filters.

```
learned_preferences
- preference_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- preference_type (enum: portion_default|oil_richness|companion_accept|companion_decline
        |dish_disambiguation|confidence_tier_bias|reminder_tolerance|favorite_food)
- subject_ref (varchar(160); e.g. food id, dish name, or category the preference applies to)
- value (jsonb; learned value, e.g. {"default_portion":"1 katori"} or {"promote_medium":true})
- observation_count (int; how many events support this preference)
- confidence (decimal(3,2))
- last_observed_at (timestamp)
- created_at (timestamp)
- updated_at (timestamp)
```

#### Daily Digests Table

One finalized End-of-Day Digest per user per day (Section 5.H). It aggregates E/N/O/B/M for the day and emits the structured **Adherence + Nutrition-Fulfillment readout** that is the sole input contract to the Next-Day Adaptive plan (Section 5.D). Regeneratable while the grace window is open or late data syncs.

```
daily_digests
- digest_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- digest_date (date; the local day summarized)
- status (enum: partial|final, default partial)
- net_calories (decimal; intake - burn for the day)
- calorie_target (decimal; from B)
- macro_fulfillment (jsonb; protein/carbs/fat/fibre met vs planned)
- micro_fulfillment (jsonb; iron/vit_d/b12/calcium etc. met vs planned)
- water_pct (decimal(5,2))
- meals_eaten_vs_planned_pct (decimal(5,2))
- on_time_meals_pct (decimal(5,2))
- kit_items_taken (jsonb; scheduled vs taken, per O)
- burn_vs_expected (jsonb; from N; flags estimate when no wearable)
- adherence_tier (enum: T1|T2|T3|T4|T5)
- readout (jsonb; the full H->D input contract: all fields above + multi-day trend flags)
- coins_earned_today (bigint, default 0; mirrors M ledger, display only)
- safety_flags (jsonb/array; allergen/condition conflicts surfaced per §18/§26)
- delivered_channels (jsonb/array; e.g. ["in_app_card","push","whatsapp"])
- generated_at (timestamp)
- regenerated_at (timestamp, nullable; set when late data triggers recompile)
- created_at (timestamp)
```

#### Diet Plan Generations Table

An append-only audit of each run of the AI Diet Plan Generator (Section 5.D), including next-day adaptive runs. Records the input readout, mode, and the produced plan, so adaptation is explainable and reversible. The resulting plan body continues to live in the existing `diet_plans` table; this row links the generation event to it.

```
diet_plan_generations
- generation_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- plan_id (bigint, FK -> diet_plans.plan_id; the plan this run produced)
- plan_date (date; the day the generated plan is for)
- mode (enum: initial|regenerate|next_day_adaptive)
- input_digest_id (uuid, FK -> daily_digests.digest_id, nullable; the prior-day readout consumed)
- prior_plan_id (bigint, FK -> diet_plans.plan_id, nullable; plan inherited/corrected from)
- dietary_snapshot (jsonb; effective_category + modifiers + active day-rule used)
- adherence_tier_in (enum: T1|T2|T3|T4|T5, nullable; tier that drove the adaptation)
- adjustments_applied (jsonb/array; bounded deltas, e.g. [{"calories":-200,"reason":"surplus_carryover"}])
- trend_flags (jsonb/array; multi-day patterns triggering structural change)
- floor_respected (bool; assertion that net calories stayed above the Section B safe floor)
- model_version (varchar(40); Adaptive Diet-Plan Service version)
- created_at (timestamp, immutable, indexed)
```

#### Plan Adherence Table

Per-plan-day adherence record (Section 5.D / 5.H) linking the planned day to its measured outcome. One row per user per plan-day; supports the trend-aware, multi-day adaptation and weekly rebalancing.

```
plan_adherence
- adherence_id (uuid, PK)
- user_id (bigint, FK -> users.user_id, indexed)
- plan_id (bigint, FK -> diet_plans.plan_id)
- digest_id (uuid, FK -> daily_digests.digest_id; the day's finalized digest)
- adherence_date (date)
- tier (enum: T1|T2|T3|T4|T5)
- meal_completion_pct (decimal(5,2))
- calorie_variance_pct (decimal(5,2); signed)
- macro_met (jsonb)
- micro_met (jsonb)
- water_pct (decimal(5,2))
- kit_adherence_pct (decimal(5,2))
- carryover_applied (jsonb, nullable; bounded compensation passed to next-day generation)
- created_at (timestamp)
```

#### Modifications to Existing Tables

Add to `daily_nutrition_logs` (Sections 5.A / 5.C) — the existing per-meal log gains estimate/confidence, capture-source, and back-dating fields so scanner, conversational assistant, manual, and barcode logs are uniformly tracked. Note the distinction between **`eaten_at`** (when the food was actually consumed; user-settable for back-dated "I ate ___ at lunch" entries) and **`created_at`** (immutable insert time):

```
daily_nutrition_logs (added columns)
- confidence (decimal(3,2), 0.00-1.00; recognition/estimate confidence for this entry)
- estimate_low (decimal; lower bound of the calorie/portion estimate range)
- estimate_high (decimal; upper bound of the calorie/portion estimate range)
- source (enum: scan|assistant|manual|barcode; how the item was identified)
- logged_via (enum: app|notification_quick_action|voice|whatsapp|web; capture channel)
- eaten_at (timestamptz; when the food was actually eaten; back-datable, used for meal-window learning)
- veg_class (enum: veg|non_veg|egg; honest item classification, independent of user setting)
- effective_category_at_log (enum: VEGETARIAN|NON_VEGETARIAN; resolved category in effect when logged)
```

> `created_at` is retained unchanged as the immutable record-creation timestamp; all time-of-day and meal-window logic now reads `eaten_at`, falling back to `created_at` only for legacy rows.

Add to `user_profiles` (Section 5.A) — reference the normalized dietary profile instead of storing classification inline. The legacy `dietary_preferences (JSON)` column is retained for backward compatibility but is superseded by `user_dietary_profile`:

```
user_profiles (added columns)
- dietary_profile_id (uuid, FK -> user_dietary_profile.dietary_profile_id, nullable until migrated)
- timezone (varchar(40); IANA tz, e.g. Asia/Kolkata; used by N/E/C time handling)
```

#### Database Relationships (additions)

- **users 1:1 user_dietary_profile:** `user_dietary_profile.user_id` UNIQUE FK; `user_profiles.dietary_profile_id` back-reference.
- **users 1:many devices:** a single account may have several connected sources; per-category primaries stored on `devices.primary_for_categories`.
- **users 1:many health_metrics:** every NHDM sample carries `user_id`; **devices 1:many health_metrics** via `health_metrics.device_id` (source_device provenance).
- **users 1:many workouts:** **devices 0..1:many workouts** (`device_id` null for manual logs); workout HR/route samples reference back into `health_metrics`.
- **users 1:many kits; kits 1:many kit_items:** `kit_items.kit_id`; **products 1:many kit_items** via `kit_items.product_id`.
- **users 1:many kit_subscriptions; kits 1:1 active kit_subscriptions:** `kit_subscriptions.kit_id`; subscriptions never reference `coin_redemptions` (not coin-payable).
- **users 1:many meal_windows:** one row per (user, meal_type, day-set); consumed by the Meal-Assistant NLU Service.
- **foods many:many foods via companion_pairings:** `base_food_id` / `companion_food_id` (a global catalog, not per-user).
- **users 1:many learned_preferences:** per-user suggestion biases; never override `user_dietary_profile` safety filters.
- **users 1:many daily_digests:** UNIQUE (user_id, digest_date); the finalized digest is the H->D readout source.
- **daily_digests 1:1 diet_plan_generations.input_digest_id:** the next-day adaptive run consumes exactly one prior-day digest.
- **diet_plans 1:many diet_plan_generations:** each run links to the `diet_plans` row it produced and (optionally) the `prior_plan_id` it inherited.
- **diet_plans 1:many plan_adherence; daily_digests 1:1 plan_adherence:** UNIQUE (user_id, plan_id, adherence_date), each joined to that day's `digest_id`.

---

## 9. API Specifications

### Authentication Endpoints

#### POST /api/auth/register

- Register new user
- Request: email, password, phone (optional)
- Response: user_id, JWT token

#### POST /api/auth/login

- User login
- Request: email/phone, password
- Response: JWT token, refresh token, user info

#### POST /api/auth/refresh

- Refresh access token
- Request: refresh token
- Response: new JWT token

### User Profile Endpoints

#### GET /api/users/profile

- Get user profile
- Headers: Authorization (JWT)
- Response: Complete profile data

#### PUT /api/users/profile

- Update user profile
- Headers: Authorization (JWT)
- Request: Profile fields to update
- Response: Updated profile

### Food Recognition Endpoints

#### POST /api/food/recognize

- Upload food image for recognition
- Headers: Authorization (JWT), Content-Type: multipart/form-data
- Request: image file
- Response: Food items array with nutritional info

#### POST /api/food/log

- Log food to daily nutrition
- Headers: Authorization (JWT)
- Request: food_id, quantity, meal_type, date
- Response: Log entry confirmation

### Diet Plan Endpoints

#### GET /api/diet/plan/current

- Get current active diet plan
- Headers: Authorization (JWT)
- Response: Complete diet plan with meals

#### POST /api/diet/plan/generate

- Generate new diet plan
- Headers: Authorization (JWT)
- Request: goal_type, preferences (optional)
- Response: Generated diet plan

#### PUT /api/diet/plan/

- Update existing diet plan
- Headers: Authorization (JWT)
- Request: Modifications
- Response: Updated plan

### Health Report Endpoints

#### POST /api/reports/upload

- Upload health report PDF
- Headers: Authorization (JWT), Content-Type: multipart/form-data
- Request: PDF file, report_type
- Response: report_id, processing status

#### GET /api/reports/

- Get report details and analysis
- Headers: Authorization (JWT)
- Response: Report data, analysis results, recommendations

#### GET /api/reports/history

- Get all user reports
- Headers: Authorization (JWT)
- Query params: limit, offset
- Response: Array of reports

### Product Endpoints

#### GET /api/products

- Get product list
- Query params: category, search, limit, offset
- Response: Products array

#### GET /api/products/

- Get product details
- Response: Complete product information

#### GET /api/products/recommendations

- Get personalized product recommendations
- Headers: Authorization (JWT)
- Response: Recommended products with explanations

### Order Endpoints

#### POST /api/orders

- Create new order
- Headers: Authorization (JWT)
- Request: items array, shipping_address
- Response: order_id, payment details

#### GET /api/orders/

- Get order details
- Headers: Authorization (JWT)
- Response: Order information

#### GET /api/orders

- Get user's order history
- Headers: Authorization (JWT)
- Response: Orders array

### HealthCoins Endpoints (Coin System)

Full request/response schemas, the Amount + Coin order changes, and admin endpoints are specified in **Section 5.M**.

#### GET /api/coins/wallet

- Get wallet snapshot: available balance, reserved, pending, value equivalent ($/₹), expiring-soon, tier multiplier
- Headers: Authorization (JWT)

#### GET /api/coins/transactions

- Paginated coin ledger; filter by type/date/source
- Headers: Authorization (JWT)

#### GET /api/coins/earning-rules

- "Ways to Earn" list with the caller's remaining caps for the current period
- Headers: Authorization (JWT)

#### POST /api/coins/redeem/preview

- Compute the Amount + Coin split before checkout (enforces 100 HC minimum and 30% product-subtotal cap)
- Request: order_subtotal, desired_coins
- Response: max_redeemable_coins, applied_coins, coin_value_amount, cash_payable

#### POST /api/orders (modified)

- Accepts `coins_to_redeem`; re-validates balance + cap, reserves the coins, and returns the split
- Response adds: coins_redeemed, coin_discount_amount, cash_amount, coin_redemption_id, reservation_status

#### POST /api/coins/redeem/release

- Releases/reverses reserved coins on cancellation, payment failure, or return (with proportional cashback clawback)

#### Additional Coin Endpoints

- POST /api/coins/gift, POST /api/coins/donate, POST /api/coins/perks/redeem
- Admin: POST /api/admin/coins/rules, /adjust, /campaigns, /clawback; GET /api/admin/coins/liability, /wallet/{user_id}, /fraud-flags

### Analytics Endpoints

#### GET /api/analytics/dashboard

- Get dashboard data
- Headers: Authorization (JWT)
- Query params: date_range
- Response: Dashboard metrics

#### GET /api/analytics/nutrition/summary

- Get nutrition summary
- Headers: Authorization (JWT)
- Query params: start_date, end_date
- Response: Daily nutrition summaries

### Dietary Classification Endpoints

#### GET /api/users/dietary
- Returns the caller's dietary profile (veg/non-veg classification, restrictions, allergens).
- Headers: Authorization (JWT)
- Request: none
- Response: `user_dietary_profile` { id, user_id, diet_type [veg|non_veg|vegan|eggetarian|jain|pescatarian], strictness [strict|flexible], excluded_ingredients[], allergens[], cuisine_prefs[], updated_at }

#### PUT /api/users/dietary
- Creates or updates the caller's dietary profile; referenced by `user_profiles.dietary_profile_id`.
- Headers: Authorization (JWT)
- Request: { diet_type, strictness, excluded_ingredients[], allergens[], cuisine_prefs[] }
- Response: updated `user_dietary_profile` object
- Notes: A change to `diet_type` triggers re-tagging of cached recognition candidates and invalidates the active diet plan's veg/non-veg filter.

### Wearable & Device Endpoints

#### GET /api/devices
- Lists the caller's paired devices (first-party Vitala watch/band and universal-compat integrations).
- Headers: Authorization (JWT)
- Request: optional query `?status=active|revoked&vendor=vitala|apple_healthkit|google_health_connect|wear_os|fitbit|garmin|samsung|mi|noise|boat|amazfit|cgm|smart_scale|bp_monitor`
- Response: `devices[]` { id, user_id, vendor, model, device_class [watch|band|cgm|smart_scale|bp_monitor|phone_platform], capabilities[] [hr|hrv|spo2|steps|sleep|glucose|weight|bp|workout], auth_kind [oauth|companion_sdk|ble], status, last_sync_at, created_at }

#### POST /api/devices
- Registers/pairs a new device. For OAuth vendors returns an authorization redirect; for Vitala BLE pairing returns a pairing challenge.
- Headers: Authorization (JWT)
- Request: { vendor, model, device_class, auth_kind, oauth_redirect_uri?, ble_pairing_token? }
- Response: { device: devices, next_action [redirect|ble_confirm|ready], oauth_url? }
- Notes: Routed to the Device/Wearable Ingestion Service which provisions the vendor connector.

#### POST /api/devices/{id}/sync
- Triggers an on-demand pull-sync from the vendor for the given device (push connectors ignore but return last cursor).
- Headers: Authorization (JWT)
- Request: { since? (ISO8601, default = last_sync_at), data_classes? [] }
- Response: { sync_id, status [queued|running|complete], pulled_counts { health_metrics, workouts }, last_sync_at }
- Notes: Raw vendor payloads are normalized into the NHDM stream by the Health-Data Normalization (NHDM) Service before being written to `health_metrics` / `workouts`.

#### GET /api/devices/{id}/metrics
- Returns the normalized metric stream contributed by a single device (convenience filter over `/api/health-metrics`).
- Headers: Authorization (JWT)
- Request: query `?metric=hr|hrv|spo2|steps|sleep|glucose|weight|bp&from=&to=&granularity=raw|hourly|daily`
- Response: { device_id, series[] { metric, unit, points[] { t, value, value_secondary?, quality } } }

#### DELETE /api/devices/{id}
- Revokes/unpairs a device and stops ingestion; retained `health_metrics` are preserved but flagged `source_active=false`.
- Headers: Authorization (JWT)
- Request: none
- Response: { id, status: "revoked" }

### Health-Metrics Endpoints

#### GET /api/health-metrics
- Queries the unified normalized health data stream (NHDM) across all of the caller's devices and manual entries.
- Headers: Authorization (JWT)
- Request: query `?metric=hr|hrv|spo2|steps|sleep|glucose|weight|bp&from=&to=&granularity=raw|hourly|daily&source=device|manual`
- Response: `health_metrics[]` { id, user_id, device_id?, metric, value, value_secondary?, unit, quality, recorded_at, normalized_at, source }
- Notes: Deduplicated and unit-normalized; overlapping multi-device readings are merged with a priority order (CGM/medical-grade > watch > band > phone).

#### POST /api/health-metrics
- Manually records a single health metric reading (e.g., a non-connected BP cuff or weigh-in).
- Headers: Authorization (JWT)
- Request: { metric, value, value_secondary?, unit, recorded_at }
- Response: created `health_metrics` row with `source: "manual"`

### Workout Endpoints

#### GET /api/workouts
- Lists normalized workout/activity sessions ingested from wearables or logged manually.
- Headers: Authorization (JWT)
- Request: query `?from=&to=&type=&source=device|manual&page=`
- Response: `workouts[]` { id, user_id, device_id?, type, started_at, ended_at, duration_s, active_kcal, total_kcal, avg_hr, max_hr, distance_m?, steps?, source }

#### POST /api/workouts
- Logs a manual workout session; calories feed the day's energy balance used by the Adaptive Diet-Plan Service.
- Headers: Authorization (JWT)
- Request: { type, started_at, ended_at, active_kcal?, avg_hr?, distance_m?, steps? }
- Response: created `workouts` row with `source: "manual"`

#### GET /api/workouts/{id}
- Returns a single workout session with its per-metric `health_metrics` time-series.
- Headers: Authorization (JWT)
- Request: none
- Response: `workouts` object + { series[] { metric, points[] } }

### Custom Nutrition Kit Endpoints

#### GET /api/kit
- Lists the caller's nutrition kits and their composed items.
- Headers: Authorization (JWT)
- Request: query `?status=draft|approved|fulfilled`
- Response: `kits[]` { id, user_id, name, status, target_macros { kcal, protein_g, carb_g, fat_g }, dietary_profile_snapshot, kit_items[] { id, sku, name, qty, serving, macros, is_veg }, created_at }

#### POST /api/kit/compose
- Auto-composes a kit from the caller's dietary profile, active diet plan, and recent adherence via the Kit Composition Service.
- Headers: Authorization (JWT)
- Request: { goal [weight_loss|muscle_gain|maintenance], duration_days, budget_cap?, exclude_skus?[] }
- Response: { kit: kits (status `draft`), rationale[], substitutions[] { for_sku, reason } }
- Notes: Respects `user_dietary_profile.diet_type`; every `kit_items.is_veg` is set from the ingredient classifier.

#### POST /api/kit/{id}/approve
- Approves a draft kit, locking its `kit_items` and making it eligible for subscription/fulfillment.
- Headers: Authorization (JWT)
- Request: { edits?[] { kit_item_id, qty } }
- Response: `kits` object with `status: "approved"`

#### GET /api/kit/subscription
- Returns the caller's active kit subscription, if any.
- Headers: Authorization (JWT)
- Request: none
- Response: `kit_subscriptions` { id, user_id, kit_id, cadence [weekly|biweekly|monthly], next_renewal_at, status [active|paused|cancelled], price, currency, coins_applied }

#### POST /api/kit/subscription
- Starts or updates a recurring kit subscription for an approved kit.
- Headers: Authorization (JWT)
- Request: { kit_id, cadence, payment_method_id, apply_coins? (bool) }
- Response: created/updated `kit_subscriptions`; when `apply_coins` is true the discount is reserved via the Coin Ledger Service.

#### POST /api/kit/subscription/pause
- Pauses or resumes the active subscription.
- Headers: Authorization (JWT)
- Request: { action [pause|resume], resume_at? }
- Response: `kit_subscriptions` with updated `status`

### Food Recognition & Logging Endpoints

#### POST /api/food/recognize
- Enriched image/scan recognition. Returns ranked candidates with confidence, a calorie/macro estimate band, veg/non-veg tags, and an optional clarification prompt when ambiguous.
- Headers: Authorization (JWT)
- Request: multipart { image, meal_window? [breakfast|lunch|dinner|snack], hint_text? }
- Response: { scan_id, candidates[] { rank, food_id, name, is_veg [veg|non_veg|unknown], confidence (0-1), portion { qty, unit }, estimate { kcal, kcal_low, kcal_high, protein_g, carb_g, fat_g } }, estimate_band { kcal_low, kcal_high }, needs_clarification (bool), clarification? { question, options[] } }
- Notes: When `needs_clarification` is true the client should call `/api/food/clarify` before logging. A confirmed candidate is written to `daily_nutrition_logs` with `source: "scan"`, plus `confidence`, `estimate_low`, `estimate_high`, `logged_via`.

#### POST /api/food/clarify
- Resolves a recognition ambiguity (Smart Clarification) by submitting the user's answer to the prior clarification prompt; returns the refined candidate + estimate.
- Headers: Authorization (JWT)
- Request: { scan_id, answer { option_id? , free_text? }, portion_override? { qty, unit } }
- Response: { food_id, name, is_veg, confidence, estimate { kcal, kcal_low, kcal_high, protein_g, carb_g, fat_g }, ready_to_log (bool) }
- Notes: The answer is persisted to `learned_preferences` to improve future recognition for this user.

#### POST /api/food/assistant
- Conversational/NL meal logging (Meal-Assistant NLU Service). Accepts free text, transcribed voice, or WhatsApp message text and returns parsed, structured meal items ready to confirm or auto-logged.
- Headers: Authorization (JWT)
- Request: { input_kind [text|voice|whatsapp], text?, audio_ref?, channel [app|whatsapp|voice], eaten_at? (for back-dating), auto_log? (bool) }
- Response: parsed items with confidence, estimate band, clarification, and resulting log ids.
- Example Request:
```json
{
  "input_kind": "voice",
  "text": "I had two rotis, a bowl of dal and some paneer butter masala for lunch yesterday",
  "channel": "whatsapp",
  "eaten_at": "2026-06-09T13:30:00+05:30",
  "auto_log": false
}
```
- Example Response:
```json
{
  "assistant_session_id": "asst_8f21c",
  "meal_window": "lunch",
  "eaten_at": "2026-06-09T13:30:00+05:30",
  "parsed_items": [
    {
      "food_id": "fd_roti",
      "name": "Roti",
      "is_veg": "veg",
      "portion": { "qty": 2, "unit": "piece" },
      "confidence": 0.94,
      "estimate": { "kcal": 240, "kcal_low": 210, "kcal_high": 270, "protein_g": 6, "carb_g": 46, "fat_g": 4 }
    },
    {
      "food_id": "fd_dal",
      "name": "Dal (bowl)",
      "is_veg": "veg",
      "portion": { "qty": 1, "unit": "bowl" },
      "confidence": 0.88,
      "estimate": { "kcal": 180, "kcal_low": 150, "kcal_high": 220, "protein_g": 9, "carb_g": 24, "fat_g": 5 }
    },
    {
      "food_id": "fd_paneer_bm",
      "name": "Paneer Butter Masala",
      "is_veg": "veg",
      "portion": { "qty": 1, "unit": "serving" },
      "confidence": 0.61,
      "estimate": { "kcal": 350, "kcal_low": 280, "kcal_high": 430, "protein_g": 14, "carb_g": 18, "fat_g": 26 }
    }
  ],
  "estimate_band": { "kcal_low": 640, "kcal_high": 920 },
  "needs_clarification": true,
  "clarification": {
    "question": "Was the paneer butter masala homemade or restaurant-style?",
    "options": [
      { "option_id": "home", "label": "Homemade (less oil)" },
      { "option_id": "rest", "label": "Restaurant-style (richer)" }
    ]
  },
  "logged_ids": []
}
```
- Notes: When `auto_log` is true and all items clear the confidence threshold, rows are written to `daily_nutrition_logs` with `source: "assistant"`, `logged_via: <channel>`, and `eaten_at` separate from `created_at` for back-dated entries; `logged_ids` is then populated. Unresolved items defer to `/api/food/clarify`.

#### GET /api/food/companions
- Returns suggested companion/pairing foods for a logged or candidate item (e.g., a complementary protein), respecting the dietary profile.
- Headers: Authorization (JWT)
- Request: query `?food_id=&meal_window=&max=`
- Response: `companion_pairings[]` { food_id, name, is_veg, reason [macro_balance|micronutrient|cultural_pairing], adds { kcal, protein_g, carb_g, fat_g }, confidence }

### Daily AI Summary Endpoints

#### GET /api/summary/daily
- Returns the Daily AI Summary digest for a given date (generated by the Daily-Digest Service): nutrition totals vs targets, plan adherence, wearable highlights, coins earned, and coaching insights.
- Headers: Authorization (JWT)
- Request: query `?date=YYYY-MM-DD` (default = today)
- Response: a `daily_digests` document (see example).
- Example Response:
```json
{
  "digest_id": "dig_2026_06_09_u412",
  "user_id": "u412",
  "date": "2026-06-09",
  "generated_at": "2026-06-09T22:05:00+05:30",
  "nutrition": {
    "consumed": { "kcal": 1880, "protein_g": 92, "carb_g": 210, "fat_g": 61 },
    "target": { "kcal": 1900, "protein_g": 110, "carb_g": 200, "fat_g": 60 },
    "delta": { "kcal": -20, "protein_g": -18 },
    "veg_ratio": 1.0,
    "logs_count": 5,
    "logged_via_breakdown": { "scan": 2, "assistant": 2, "manual": 1 }
  },
  "plan_adherence": { "plan_id": "dp_771", "adherence_pct": 86, "missed_targets": ["protein_g"] },
  "wearables": {
    "steps": 8420,
    "active_kcal": 410,
    "sleep_h": 6.8,
    "avg_resting_hr": 62,
    "highlights": ["Sleep below your 7.5h goal", "Step goal 84% met"]
  },
  "coins": { "earned_today": 35, "reason": ["meal_logging_streak", "step_goal_partial"], "balance": 1240 },
  "insights": [
    "You were 18g short on protein - tomorrow's plan adds a paneer/greek-yogurt snack.",
    "Carbs trended high at dinner; consider shifting the roti portion to lunch."
  ],
  "tomorrow_preview": { "plan_id": "dp_772", "headline": "Higher-protein, lighter dinner" }
}
```
- Notes: The digest aggregates `daily_nutrition_logs`, `health_metrics`, `workouts`, `plan_adherence`, and the Coin Ledger Service; it is precomputed nightly and cached in `daily_digests`, regenerated on demand if logs changed.

### Diet-Plan Endpoints

#### POST /api/diet/plan/generate
- Enriched AI Diet Plan generation (Adaptive Diet-Plan Service). Accepts a rich intake payload and returns a structured multi-day plan plus a human-readable plan_report.
- Headers: Authorization (JWT)
- Request: { goal [weight_loss|muscle_gain|maintenance], target_kcal?, duration_days, intake { age, sex, height_cm, weight_kg, activity_level, medical_flags[], dislikes[], cuisine_prefs[] }, use_dietary_profile? (bool, default true), use_wearable_baseline? (bool) }
- Response: { plan: diet_plan_generations { id, user_id, goal, days[] { date, meals[] { meal_window, items[] { food_id, name, is_veg, portion, macros } }, day_macros } }, plan_report { summary, rationale[], weekly_macro_curve[], shopping_list[] }, generation_meta { model_version, used_wearable_baseline (bool), dietary_profile_id } }
- Notes: All `items.is_veg` honor `user_dietary_profile`; energy baseline can be calibrated from `workouts` + `health_metrics`. Generation is recorded in `diet_plan_generations`.

#### POST /api/diet/plan/next-day
- Next-Day Adaptive regeneration: produces tomorrow's plan by adapting the active plan to today's actual `daily_nutrition_logs`, `plan_adherence`, and wearable energy expenditure.
- Headers: Authorization (JWT)
- Request: { plan_id, for_date? (default = tomorrow) }
- Response: { plan_id (new), based_on_plan_id, day { date, meals[], day_macros }, adaptations[] { type [macro_shift|portion_change|swap], reason, from, to }, adherence_input: plan_adherence { adherence_pct, deficits } }
- Notes: Writes a new row to `diet_plan_generations` linked to `based_on_plan_id`; the previous day's `plan_adherence` is the primary adaptation signal. Surfaced to the user via the next day's `daily_digests.tomorrow_preview`.

---

## 10. Security & Compliance

### Data Security

#### Encryption

- **Data in Transit**: TLS 1.3 for all API communications
- **Data at Rest**: AES-256 encryption for sensitive data
- **Database Encryption**: Encrypted database fields for PII
- **File Storage**: Encrypted S3 buckets for reports and images

#### Authentication Security

- **Password Requirements**:
  - Minimum 8 characters
  - Must include uppercase, lowercase, number, special character
  - Password hashing: bcrypt (cost factor 12)
- **JWT Tokens**:
  - Access tokens: 15-minute expiration
  - Refresh tokens: 7-day expiration, stored securely
  - Token rotation on refresh
- **Multi-Factor Authentication**: Optional 2FA via SMS/Email/Authenticator app

#### Authorization

- **Role-Based Access Control (RBAC)**:
  - User roles: user, premium_user, expert, admin
  - Permission-based access to features
- **Data Isolation**: Users can only access their own data
- **API Rate Limiting**: Prevent abuse (e.g., 100 requests/minute per user)

### Healthcare Compliance

#### HIPAA Compliance (US Market)

- **Administrative Safeguards**:

  - Security officer appointment
  - Workforce training
  - Access management procedures
  - Audit logs and monitoring
- **Physical Safeguards**:

  - Data center security
  - Workstation security
  - Device controls
- **Technical Safeguards**:

  - Access control
  - Audit controls
  - Integrity controls
  - Transmission security
- **PHI (Protected Health Information) Handling**:

  - Minimum necessary rule
  - Business Associate Agreements (BAAs) with third-party vendors
  - User consent management
  - Right to access and amend records

#### GDPR Compliance (EU Market)

- **Data Processing Principles**:

  - Lawfulness, fairness, transparency
  - Purpose limitation
  - Data minimization
  - Accuracy
  - Storage limitation
  - Integrity and confidentiality
- **User Rights**:

  - Right to access personal data
  - Right to rectification
  - Right to erasure ("right to be forgotten")
  - Right to data portability
  - Right to object to processing
  - Right to restrict processing
- **Requirements**:

  - Privacy policy and terms of service
  - Cookie consent (if applicable)
  - Data Processing Agreement (DPA) with processors
  - Data Protection Impact Assessment (DPIA)
  - Breach notification (72 hours to authorities)

### Privacy Measures

#### Data Collection Transparency

- Clear privacy policy
- Explicit consent for data collection
- Purpose disclosure for each data type
- Opt-out options where applicable

#### Data Minimization

- Collect only necessary data
- Automatic data deletion after retention period
- Anonymization of analytics data
- Pseudonymization where possible

#### User Control

- Privacy settings dashboard
- Data export functionality
- Account deletion with data removal
- Consent management portal

### Audit & Monitoring

#### Audit Logging

- All access to sensitive data logged
- User actions tracked (who, what, when)
- System events logged
- Log retention: 7 years (HIPAA requirement)

#### Security Monitoring

- Intrusion detection system (IDS)
- Anomaly detection
- Failed login attempt monitoring
- Unusual access pattern alerts

#### Incident Response

- Security incident response plan
- Breach notification procedures
- Data recovery procedures
- Communication protocols

### Data Retention & Deletion

#### Retention Policies

- **Active User Data**: Retained while account is active
- **Inactive Accounts**: Deleted after 3 years of inactivity
- **Health Reports**: Retained for 7 years (medical record requirement)
- **Financial Records**: Retained for 7 years (tax/legal requirement)
- **Analytics Data**: Anonymized after 2 years

#### Deletion Process

- Secure data deletion (overwriting)
- Backup deletion procedures
- Third-party data deletion
- User confirmation of deletion

#### Continuous Biometric-Stream Handling & Consent

- **Per-data-type granular consent**: Wearable and companion-device data is never ingested under a single blanket opt-in. The user grants and revokes consent **per metric category** (heart rate, HRV, SpO2, sleep stages, steps/activity, continuous glucose [CGM], blood pressure, body composition/smart-scale, skin temperature, ECG/electro-cardiac, stress/EDA). Each category maps to a consent record keyed by `user_id` + `metric_type` and is enforced at the **Device/Wearable Ingestion Service** boundary — a stream for a non-consented category is dropped at ingest and never written to `health_metrics`.
- **Just-in-time consent prompts**: First time a paired device (`devices`, `companion_pairings`) offers a new metric category, the app surfaces an explicit purpose-disclosed prompt before the **Health-Data Normalization (NHDM) Service** persists any normalized record for that category.
- **High-frequency stream minimization**: Continuous streams (e.g., second-level HR, CGM at 1–5 min cadence) are down-sampled and aggregated at the NHDM layer per the configured retention tier; raw high-resolution samples are retained only for the minimum window needed for analysis, then collapsed to summary records in `health_metrics`.
- **Source provenance & integrity tagging**: Every `health_metrics` row records its `source` device/platform (first-party Vitala vs Apple HealthKit, Google Health Connect/Wear OS, Fitbit, Garmin, Samsung, Mi/Noise/boAt/Amazfit, CGM/smart-scale/BP) so consent revocation, deletion, and audit can be scoped to an exact origin.
- **Sensitive-category treatment**: CGM, blood pressure, and ECG-derived metrics are treated as elevated-sensitivity PHI — encrypted at rest with the same AES-256 field encryption as medical reports, access-logged on every read, and excluded from anonymized analytics datasets unless separately de-identified.
- **Consent ledger & audit**: All grant/revoke events are immutable audit entries (who, what metric_type, when, via which device/app surface), retained per the §10 audit-logging retention policy.

#### BLE Pairing & Companion-Device Security

- **Authenticated pairing only**: First-party Vitala watch/band and companion sensors pair via BLE using LE Secure Connections (numeric comparison / passkey entry); "Just Works" pairing without MITM protection is rejected for any device that transmits health metrics.
- **Bonded, per-user binding**: A successful pairing creates a `companion_pairings` record binding the device's resolvable identity to a single `user_id`; bonding keys are stored in the platform secure enclave/keystore, never in application storage or logs.
- **Mutual authentication for first-party devices**: The Vitala watch/band authenticates to the **Device/Wearable Ingestion Service** with a device-provisioned key/certificate, and the app verifies the device identity, preventing spoofed devices from injecting fabricated `health_metrics` (which would also distort HealthCoins activity rewards).
- **Resolvable private addresses (RPA)**: BLE advertising uses rotating randomized addresses to prevent passive tracking of the wearer between sessions.
- **Encrypted link + encrypted payloads**: All BLE GATT traffic carrying biometric data is link-layer encrypted; sensitive payloads (e.g., CGM, BP) are additionally application-layer encrypted end-to-end to the ingestion service.
- **Pairing-event auditing & anomaly alerts**: New pairings, re-pairings, and bond deletions are logged; an unexpected new device pairing on an account triggers a security notification to the user.

#### Signed & Verified OTA Firmware Integrity (Vitala Devices)

- **Code-signed firmware**: All Vitala watch/band firmware images are signed with an Anthropic-organization-controlled private signing key held in an HSM; the device bootloader verifies the signature against an embedded public key before flashing.
- **Anti-rollback protection**: Firmware carries a monotonically increasing version counter; the bootloader refuses to install an image with a lower counter than the currently installed version, preventing downgrade-to-vulnerable attacks.
- **Secure/verified boot chain**: Each boot stage cryptographically verifies the next; a failed signature check halts boot and forces recovery rather than running unverified code.
- **Encrypted, integrity-checked delivery**: OTA images are delivered over TLS 1.3, with a hash (and signature) verified post-download and again pre-flash; partial or tampered images are discarded.
- **Staged rollout & rollback safety**: Updates roll out in canary cohorts with health telemetry monitoring; an A/B (dual-bank) update scheme allows automatic fallback to the last-good firmware on boot failure.
- **Update provenance auditing**: Firmware version, signing-key ID, and update timestamp are recorded against the `devices` record so the fleet's firmware state and update history are auditable.

#### HealthCoins Ledger Integrity, Anti-Fraud & Audit

- **Append-only, double-entry ledger**: The **Coin Ledger Service** records every earn, redemption, adjustment, clawback, and re-credit as an immutable append-only entry; balances are derived from the ledger rather than stored as a mutable counter. No row is ever updated or deleted in place — corrections are posted as compensating entries.
- **Idempotent, double-spend-safe transactions**: Every earn and redemption carries a client-supplied idempotency key and is committed in a single atomic transaction with a balance/availability check, preventing duplicate awards (e.g., replayed "meal confirmed" events) and over-spend at the hybrid "Amount + Coin" checkout.
- **Server-authoritative earn rules**: Coins are minted only by the server from verified events (confirmed `daily_nutrition_logs` with `source` in [scan|assistant|barcode|manual], validated workout/step data from `health_metrics`/`workouts`, digest-review completion). Client requests can never assert a coin balance or directly credit coins.
- **Anti-fraud controls**:
  - Device-attested and de-duplicated activity data — fabricated step/workout streams from spoofed or unauthenticated devices are rejected at the ingestion boundary (see BLE pairing) and excluded from earn calculations.
  - Velocity and anomaly limits on earn rate per action type and per day; outliers are flagged for review and held in a pending state rather than auto-credited.
  - Self-dealing and collusion checks on social/referral earns.
  - Clawback on returns/refunds (proportional HealthCoin re-credit and cashback clawback) posted as ledger entries, keeping wallet balances reconcilable.
- **Reconciliation & liability dashboard**: The total outstanding coin liability is continuously reconciled against the ledger sum and surfaced to the admin liability dashboard; any drift triggers an alert.
- **Full audit trail**: Every ledger entry captures actor, event source, idempotency key, pre/post balance, and timestamp; entries are retained per the §10 audit retention policy and are user-viewable via the wallet transaction ledger.

#### Data Localization for Device Data (India DPDP)

- **In-region storage of Indian device data**: Biometric and device streams (`health_metrics`, `devices`, `companion_pairings`, `workouts`) for users determined to be in India are stored and primarily processed within India-region infrastructure, in line with the Digital Personal Data Protection Act (DPDP) and its data-localization expectations for sensitive personal data.
- **Consent & notice under DPDP**: Collection of biometric/health data presents a clear, itemized notice and obtains explicit consent per the per-data-type model above; consent is as easy to withdraw as it is to give, and withdrawal halts further processing of that category.
- **Data Principal rights**: Indian users can request access, correction, and erasure of their device data, and can nominate a representative; requests are fulfilled within statutory timelines and logged.
- **Cross-border transfer controls**: Any transfer of Indian device data outside India is restricted to government-permitted destinations and governed by contractual safeguards; sensitive categories (CGM, BP, ECG) are not transferred for analytics unless de-identified.
- **Breach notification**: Personal-data breaches involving device/biometric data are reported to the Data Protection Board of India and affected users per DPDP timelines, in addition to GDPR/HIPAA obligations for those markets.
- **Children's data**: For users under 18, verifiable parental consent is required before processing device/biometric data, with behavioral-tracking and targeted-content restrictions applied.

#### Granular Device-Data Disconnect & Delete

- **Per-device disconnect**: From the privacy/devices dashboard the user can unlink any device (`DELETE /api/devices/{id}`), which revokes its `companion_pairings` bond, deletes stored bonding keys, and immediately stops ingestion of new `health_metrics` from that source.
- **Per-metric-category disconnect**: Independently of unlinking the device, the user can revoke consent for a single metric category, which stops persistence of that category at the **Health-Data Normalization (NHDM) Service** while other categories from the same device continue.
- **Scoped deletion**: Deletion can be scoped to (a) a single device's contributed data, (b) a single metric category across devices, or (c) all device-sourced data. Because every `health_metrics` row carries its `source` and `metric_type`, deletion is precise and verifiable.
- **Cascade & downstream cleanup**: Device-data deletion cascades to derived artifacts — affected `plan_adherence`, `daily_digests`, and `learned_preferences` records are recomputed or purged of the deleted inputs, and any provisional HealthCoins earned from now-deleted activity are reconciled via compensating Coin Ledger entries (never silently kept).
- **Secure erasure & confirmation**: Deletion uses the standard §10 secure-deletion process (active stores, backups within the next backup cycle, and third-party platform connections via revoked OAuth/HealthKit/Health-Connect scopes), and the user receives an explicit confirmation of completion.
- **Full account deletion**: Account-level deletion removes all device, biometric, pairing, and coin-ledger PII (retaining only legally mandated, anonymized aggregates) consistent with the GDPR right to erasure and DPDP erasure rights.

---

## 11. Integration Requirements

### Payment Gateway Integration

#### Supported Payment Methods

- Credit/Debit cards (Visa, Mastercard, Amex)
- Digital wallets (PayPal, Apple Pay, Google Pay)
- UPI (for Indian market)
- Net banking
- Bank transfers

#### Payment Gateway Options

- **Primary**: Stripe / Razorpay
- **Features Required**:
  - Recurring payments (subscriptions)
  - Refund processing
  - Payment webhooks
  - Multi-currency support
  - PCI DSS compliance

#### Implementation

- Secure payment tokenization
- PCI DSS compliant handling (no card data storage)
- Payment status tracking
- Invoice generation
- Receipt delivery

### Communication Services

#### Email Service

- **Provider**: SendGrid / AWS SES / Mailgun
- **Use Cases**:
  - Account verification
  - Password reset
  - Order confirmations
  - Newsletter (opt-in)
  - Health report notifications
  - Consultation reminders

#### SMS Service

- **Provider**: Twilio / AWS SNS / TextLocal
- **Use Cases**:
  - OTP verification
  - Appointment reminders
  - Critical health alerts
  - Order updates

#### Push Notifications

- **Provider**: Firebase Cloud Messaging (FCM) / OneSignal
- **Use Cases**:
  - Water reminders
  - Meal reminders
  - Progress updates
  - Product recommendations
  - Report analysis completion

### Health & Fitness Integrations

#### Google Fit Integration

- Sync step count
- Sync activity data
- Sync weight (optional)
- Sync heart rate (if available)

#### Apple HealthKit Integration

- Sync step count
- Sync activity data
- Sync weight (optional)
- Sync heart rate (if available)
- Sync sleep data

#### Wearable Device APIs

- Fitbit API
- Garmin API
- Samsung Health API
- Other fitness tracker APIs

### Lab Partner Integration

#### Lab Partner API

- **Home Sample Collection Booking**:

  - Send booking request to lab
  - Receive confirmation
  - Status updates
  - Phlebotomist assignment
- **Report Retrieval**:

  - Automated report upload when ready
  - Report status tracking
  - Quality checks
- **Data Format**:

  - Standardized report format (HL7 FHIR or custom)
  - Secure data transmission
  - Authentication and authorization

### Food Database APIs

#### USDA Food Database

- Nutritional information for US foods
- API integration for food lookup
- Fallback for unrecognized foods

#### Custom Food Database

- Regional food database
- Restaurant menu database
- User-contributed foods (moderated)

### Third-Party Services

#### Cloud Storage

- **AWS S3** / **Google Cloud Storage**
  - Image storage
  - PDF storage
  - CDN integration

#### OCR Services

- **Google Cloud Vision API** / **AWS Textract**
  - Health report text extraction
  - Fallback for Tesseract OCR

#### Video Call Services (for Consultations)

- **Zoom API** / **Twilio Video** / **Agora**
  - Video consultation integration
  - Recording (with consent)
  - Screen sharing (optional)

#### Calendar Integration

- **Google Calendar** / **Apple Calendar**
  - Consultation scheduling
  - Meal reminders
  - Health check reminders

### Wearable & Device Integrations (Section N)

These integrations feed the **NHDM normalized stream** (`health_metrics`) and `workouts` tables via the **Device/Wearable Ingestion Service** and the **Health-Data Normalization (NHDM) Service**. All inbound device data is deduplicated and time-aligned before it reaches Daily Nutrition Tracker (E), real-TDEE (B), Health Dashboard (H), and HealthCoins (M).

#### First-Party Vitala Device Integration

- **Connectivity**: Bluetooth LE (GATT) for pairing, live glances, and sync; Wi-Fi for bulk sync and OTA on Vitala Watch SE/Pro.
- **Pairing**: BLE pairing via QR/serial scan or nearby-device detection; bonded keys stored in `devices` (per `companion_pairings`); pairing target under 60 seconds.
- **Firmware OTA**:
  - **Signed firmware** packages (code-signed, version-pinned); device verifies signature before flashing.
  - Background download, user-approved install over Wi-Fi/BLE with battery and "keep on charger" safeguards.
  - Staged rollout, changelog, and rollback support.
- **Data Ingested** (written to `health_metrics` / `workouts`): HR, HRV, SpO2, skin temperature, ECG (Pro), steps, sleep stages, GNSS routes, workout/sport sessions; honesty flag per metric (`measured` vs `estimated`).
- **Sync**: Pushed on connect and on schedule; `/api/devices/{id}/sync` forces a manual pull; last-sync and staleness surfaced so engines never use stale data.

#### Apple HealthKit Integration

- **Platform**: iOS / watchOS via HealthKit framework (on-device read authorization, no public REST API).
- **Data Read**: Steps, distance, active energy, resting/active HR, HRV, SpO2, sleep analysis, workouts, body mass, VO2max.
- **Data Written (opt-in)**: Dietary energy and macros from `daily_nutrition_logs`, body mass, water intake.
- **Normalization**: HealthKit samples mapped to NHDM units and deduplicated against first-party and other-source samples by `source` + `eaten_at`/timestamp window.
- **Permissions**: Granular per-type authorization requested during device onboarding; revocation handled gracefully (phone-only fallback).

#### Google Health Connect / Wear OS Integration

- **Platform**: Android via Health Connect APIs; Wear OS companion for first-party and third-party watches.
- **Data Read**: Steps, distance, total/active calories, HR, HR variability, SpO2, sleep sessions, exercise sessions, weight.
- **Data Written (opt-in)**: Nutrition (energy + macros), hydration, weight.
- **Permissions**: Health Connect permission contracts requested per data type; background read where granted.
- **Normalization**: Records routed through the NHDM Service for unit conversion and cross-source dedup.

#### Fitbit / Garmin / Samsung Health Integration

| Platform | Mechanism | Auth | Key Data | Notes |
| -------- | --------- | ---- | -------- | ----- |
| Fitbit | Web API (cloud REST) | OAuth 2.0 + subscription webhooks | Steps, HR, sleep, SpO2, activities, weight | Rate-limited; webhook-driven incremental sync |
| Garmin | Health API / Connect | OAuth 1.0a + ping notifications | Activities, HR, stress, body battery, sleep, GNSS | Partner-approved API access required |
| Samsung Health | Health SDK (Android) | On-device SDK authorization | Steps, HR, sleep, exercise, weight | Read-on-device, no public cloud REST |

- **Ingestion**: Cloud platforms (Fitbit, Garmin) ingested via webhook → Device/Wearable Ingestion Service; on-device platforms (Samsung) ingested through the Android companion.
- **Normalization**: All three normalized into `health_metrics` (NHDM) with `source` tagging for dedup and provenance.

#### India Fitness-Band Integration (Mi/Xiaomi, Noise, boAt, Amazfit)

- **Strategy**: Most India bands lack open developer APIs; ingest indirectly via **Google Health Connect** (where the OEM app writes to it) or Apple HealthKit, with direct OEM SDK/BLE support added per partner as available.
- **Supported brands**: Mi/Xiaomi (Mi Fitness / Zepp), Noise, boAt (boAt Crest), Amazfit (Zepp).
- **Data**: Steps, HR, SpO2, sleep, basic workouts — mapped to NHDM and flagged as wellness-grade.
- **Fallback**: If a brand exposes no readable stream, the user is guided to phone-only mode or to enable OEM-app sync into Health Connect/HealthKit; companion pairing recorded in `companion_pairings`.

#### Companion Health Devices (CGM, Smart Scale, BP Cuff)

| Device type | Mechanism | Data → `health_metrics` | Use |
| ----------- | --------- | ----------------------- | --- |
| CGM (continuous glucose monitor) | Partner cloud API / BLE | Interstitial glucose series, time-in-range | Diabetic guidance (C/G), meal-response insights |
| Smart scale | BLE / OEM cloud (via Health Connect/HealthKit) | Weight, body fat %, BMI, muscle/water | Goal tracking (B), real-TDEE recalibration |
| BP cuff (blood-pressure monitor) | BLE / OEM cloud | Systolic/diastolic, pulse | Medical analysis (G), hypertension flags |

- **Pairing**: Recorded in `companion_pairings`; each physical device row stored in `devices`.
- **Normalization**: All companion readings flow through the NHDM Service; clinical thresholds surface as Health Alerts (Section N intelligence layer), never as diagnoses.

#### NHDM Normalization & Dedup Layer

- **Service**: Health-Data Normalization (NHDM) Service, fed by the Device/Wearable Ingestion Service.
- **Responsibilities**:
  - **Unit normalization**: Convert all source units to a single canonical model written to `health_metrics`.
  - **Deduplication**: Collapse overlapping samples from multiple sources (e.g., Vitala Watch + HealthKit + phone) using timestamp windows and `source` priority.
  - **Source priority**: First-party Vitala > dedicated wearable (Garmin/Fitbit/Samsung) > platform aggregate (HealthKit/Health Connect) > phone-only — highest-priority source wins on conflict.
  - **Provenance & honesty**: Each normalized metric retains `source` and a `measured` vs `estimated` flag.
  - **Gap/staleness handling**: Mark stale streams so downstream engines (B, E, H, M) do not silently consume outdated data.

### Conversational & Messaging Integrations (Sections C, H)

#### WhatsApp Business API Integration

- **Provider**: WhatsApp Business Platform (via Meta Cloud API or a BSP such as Twilio / Gupshup).
- **Use Cases**:
  - Conversational Meal Assistant — natural-language meal logging routed to the **Meal-Assistant NLU Service** and `/api/food/assistant`.
  - Smart Clarification prompts (`/api/food/clarify`) when a logged meal is ambiguous.
  - Daily AI Summary digest delivery (Section H) from the **Daily-Digest Service**.
- **Consent & Frequency**:
  - Explicit opt-in required and recorded before any WhatsApp message; opt-out honored immediately.
  - Per-user **frequency caps** (e.g., one digest/day, clarifications only in response to user activity) to respect Meta messaging policy and the 24-hour customer-service window.
  - Template messages used for proactive/outside-window sends; session messages for in-window conversation.
- **Routing**: Inbound messages → Meal-Assistant NLU Service → write to `daily_nutrition_logs` (`logged_via = whatsapp`, `source = assistant`); outbound digests sourced from `daily_digests`.

#### Speech-to-Text Integration (Voice Meal Assistant)

- **Provider**: Google Cloud Speech-to-Text / Azure Speech / Whisper-class STT, selected for Indian-language coverage.
- **Languages**: **Hindi, Hinglish (code-mixed), and regional languages** (e.g., Tamil, Telugu, Marathi, Bengali, Kannada, Gujarati) in addition to English.
- **Use Cases**:
  - In-app and on-wrist voice meal logging ("I had two rotis and dal") → STT → Meal-Assistant NLU Service → `/api/food/assistant`.
  - Voice-driven Smart Clarification responses.
- **Pipeline**: Audio captured (app or Vitala Watch) → STT transcription → NLU intent/entity extraction → meal resolution → `daily_nutrition_logs` (`logged_via = voice`, `source = assistant`).
- **Notes**: Code-mixed Hinglish handled with custom vocabulary/phrase hints for Indian food terms; transcription confidence carried into the meal-log `confidence` field.

The relevant file is `/Users/mac/Desktop/untitled folder 3/project.md`; §11 begins at line 6827 and ends before line 6977 (`---`), so the above content should be appended there (before the `---` separator).

---

## 12. Admin & Backend Features

### Admin Dashboard

#### User Management

- User list with search/filter
- User profile view/edit
- User status management (activate, suspend, delete)
- User activity monitoring
- User support ticket access

#### Product Management

- Product catalog management
- Add/edit/delete products
- Product image upload
- Inventory management
- Price management
- Product categories management

#### Order Management

- Order list and status tracking
- Order details view
- Order status updates
- Refund processing
- Shipping management
- Order analytics

#### Content Management System (CMS)

- **Diet Plans Management**

  - Create/edit meal plans
  - Meal templates
  - Recipe database management
- **Article/Blog Management**

  - Health articles
  - Recipe posts
  - Educational content
- **Notification Templates**

  - Email templates
  - SMS templates
  - Push notification templates

#### Expert/Consultant Management

- Expert profiles management
- Expert availability management
- Consultation scheduling
- Expert performance analytics
- Payment processing for experts

#### Analytics Dashboard

- **User Analytics**

  - User registration trends
  - Active users (DAU, MAU)
  - User retention rates
  - User churn analysis
- **Product Analytics**

  - Product sales reports
  - Product performance
  - Inventory reports
  - Revenue analytics
- **Health Analytics** (Aggregated, Anonymized)

  - Common health conditions
  - Deficiency trends
  - Goal achievement rates
  - Average progress metrics

#### AI Model Management

- Model version management
- Model performance monitoring
- Accuracy metrics dashboard
- Model deployment controls
- A/B testing configuration

#### Report Processing Queue

- Health report processing status
- Failed processing handling
- Manual review queue
- OCR accuracy monitoring
- Processing time analytics

#### System Configuration

- App settings
- Feature flags
- Maintenance mode
- API key management
- Third-party service configuration

### Backend Services

#### Scheduled Jobs

- Daily nutrition summary generation
- Weekly progress report generation
- Email/SMS reminder sending
- Data backup jobs
- Report processing queue processing
- AI model retraining (scheduled)

#### Background Tasks

- Image processing (food recognition)
- PDF processing (health reports)
- Email sending
- Notification sending
- Analytics aggregation

#### Monitoring & Logging

- Application performance monitoring (APM)
- Error tracking (Sentry, Rollbar)
- Log aggregation (ELK stack, CloudWatch)
- System health checks
- Alert configuration

#### HealthCoins Console

A dedicated "HealthCoins" module in the Admin dashboard (specified in full under 5.M §3); all mutating actions are role-gated (Finance / Marketing / Support) and written to an immutable audit log. Surfaced here for the §12 admin map; backed by `/api/admin/coins/*`.

- **Rules & rates** — versioned earning-rule CRUD (base reward, caps, eligibility, effective window), HC→USD/INR conversion rate (maker-checker), per-order redemption cap % and minimum redemption, eligible-spend toggles (Consultations / Lab Tests on/off; Subscriptions hard-disabled).
- **Campaigns** — time-boxed multiplier/bonus campaigns with audience targeting (tier, cohort, region, lapsed-user), start/end, optional custom expiry; stacking governed by the all-source daily ceiling.
- **Liability** — real-time outstanding-liability dashboard in USD/INR, broken down by Available / On-Hold / Pending, by tier, and by age bucket (0-3 / 3-6 / 6-9 / 9-12 months) with 30/60/90-day breakage forecast.
- **Fraud** — prioritized fraud-flags queue with triggering rule, evidence, and one-click freeze / reverse / clawback / escalate / dismiss; per-user wallet inspector (lot-level FIFO ledger, `reconciliation_deficit`, fraud-risk score).
- **Manual grant/deduct & clawback** — mandatory reason code + note; large adjustments require Finance approval; bulk clawback for abuse rings guarded by second-approver.
- **Endpoints:** `POST /api/admin/coins/rules`, `/adjust`, `/campaigns`, `/clawback`; `GET /api/admin/coins/liability`, `/wallet/{user_id}`, `/fraud-flags?status=open`.

#### Device & Firmware / OTA Management

Console for the first-party Vitala watch/band fleet and for the universal-compatibility integrations (Apple HealthKit, Google Health Connect / Wear OS, Fitbit, Garmin, Samsung Health, Mi / Noise / boAt / Amazfit, CGM / smart-scale / BP). Backed by the Device/Wearable Ingestion Service and surfaced over `/api/admin/devices/*`.

- **Device fleet view** — list/search registered `devices` by user, vendor, model, firmware version, pairing status (active / unpaired / revoked), last-sync timestamp, and battery/health where reported.
- **Firmware & OTA** — upload and stage Vitala firmware images, define rollout rings (canary / staged % / general availability), schedule and pause/resume OTA campaigns, monitor per-ring adoption and failure/rollback rates, and pin a minimum-supported firmware version.
- **Integration health** — per-provider connector status, token-refresh failures, and rate-limit/backoff state for HealthKit / Health Connect / Fitbit / Garmin / Samsung / CGM / smart-scale / BP; toggle a provider connector on/off or into degraded read-only mode.
- **Sync diagnostics** — inspect a device's recent `health_metrics` (NHDM) ingestion stream and `workouts`, view normalization/dedupe outcomes from the Health-Data Normalization (NHDM) Service, and trigger a manual re-sync or reconciliation for a single device.
- **Revocation & compliance** — revoke a device pairing, force-expire its tokens, and trigger metric purge on user request.
- **Endpoints:** `GET /api/admin/devices`, `GET /api/admin/devices/{id}`; `POST /api/admin/firmware`, `POST /api/admin/firmware/{version}/rollout`, `POST /api/admin/firmware/{version}/pause`; `POST /api/admin/devices/{id}/resync`; `GET /api/admin/integrations/health`, `POST /api/admin/integrations/{provider}/toggle`.

#### Custom-Kit Management & Dietitian Kit-Review Queue

Console for the Custom Nutrition Kit catalog, AI-composed kit drafts, and the subscription lifecycle, plus the dietitian review queue that gates every kit before fulfilment. Backed by the Kit Composition Service over `/api/admin/kit/*`.

- **Kit catalog** — manage `kits` and their `kit_items` (product, dose, nutrient contribution, per-nutrient UL ceiling), composition rules, dose-by-severity tables, and medication/nutrient interaction lists used by the composer.
- **Dietitian Kit-Review queue** — prioritized queue of AI-composed `kits` (status `pending_review`) showing the source report, deficiency map, AI rationale, and per-item dose-vs-UL check; reviewer can approve, edit doses/items, add a clinical note, or reject with reason. Approval is required before a kit becomes orderable.
- **Subscription management** — view/manage `kit_subscriptions` (cadence, next delivery, re-test-and-adjust loop, pause/skip/cancel, HealthCoins applied to the cash portion), and surface re-test-due and adjust-pending states.
- **Safety guardrails** — surface flags where composition approached or hit a per-nutrient UL, double-dosing detected against the active diet plan, or a flagged interaction; block fulfilment until resolved.
- **Endpoints:** `GET /api/admin/kit/review-queue`, `POST /api/admin/kit/{id}/review` (approve | edit | reject), `GET /api/admin/kit/subscriptions`, `POST /api/admin/kit/subscription/{id}/adjust`; underlying user-facing flows use `/api/kit/compose`, `/api/kit/{id}/approve`, `/api/kit/subscription`.

#### CMS — Companion Graph, Clarification Thresholds & Meal-Window Defaults

Extends the Content Management System with the editable knowledge bases that drive the conversational meal assistant, clarification flow, and proactive check-ins. Backed by the Meal-Assistant NLU Service over `/api/admin/cms/*`.

- **Companion-pairing graph** — curate the `companion_pairings` knowledge base (seed dish → likely companion dishes, default portions, regional weighting, veg/non-veg eligibility from `user_dietary_profile`); add/edit/retire edges, set default chip ordering, and review the most-applied pairings. Personal `learned_preferences` are read-only here (per-user, surfaced for support).
- **Clarification confidence thresholds** — configure the HIGH / MEDIUM / LOW / NOT-RECOGNIZED confidence-tier cut-offs and the attribute-multiplier tables (oil/ghee richness, portion scalers, type variants) consumed by `/api/food/clarify`; changes are versioned and the active version is stamped onto each recognition.
- **Meal-window defaults** — set the default `meal_windows` (breakfast/lunch/dinner/snack brackets) and proactive check-in / inactivity-reminder defaults per region and shift pattern; per-user learned windows override defaults and are read-only here.
- **Dietary classification** — manage the veg / non-veg taxonomy, sub-types (e.g. Jain), and overlay modifiers referenced by `user_dietary_profile` and propagated into recognition, companions, and diet-plan generation.
- **Endpoints:** `GET/POST /api/admin/cms/companions`, `GET/PUT /api/admin/cms/clarification-thresholds`, `GET/PUT /api/admin/cms/meal-windows`, `GET/PUT /api/admin/cms/dietary-taxonomy`.

#### Scheduled Jobs (updated)

- Daily nutrition summary generation
- Weekly progress report generation
- Email/SMS reminder sending
- Data backup jobs
- Report processing queue processing
- AI model retraining (scheduled)
- **Daily-Digest generation job** — nightly run of the Daily-Digest Service that builds each user's `daily_digests` row (consumed vs. goal, macro/micro gaps, activity from `health_metrics`/`workouts`, streaks, plan adherence) and queues the morning push/email; idempotent per (user_id, digest_date).
- **HealthCoin expiry & pending-maturation jobs** — daily FIFO expiry sweep that burns lots past their 12-month rolling window and re-credits goodwill where flagged; companion maturation job that clears Pending purchase-cashback lots once the return window closes and fires the "coins matured" notification (Coin Ledger Service).
- **Wearable-sync reconciliation job** — periodic pass over the Device/Wearable Ingestion Service that re-pulls and reconciles missed/late provider deltas into the `health_metrics` (NHDM) stream and `workouts`, dedupes overlapping samples across providers, flags stale `devices` (no sync past threshold), and retries failed connector token refreshes.
- **Next-day adaptive diet-plan job** — overnight run of the Adaptive Diet-Plan Service that reads the prior day's `plan_adherence`, writes the next `diet_plan_generations` row, and queues it for the morning (per 5.D Next-Day Adaptive).

---

## 13. User Experience & Interface Design

### Design Principles

- **Simplicity**: Clean, uncluttered interface
- **Accessibility**: WCAG 2.1 AA compliance
- **Consistency**: Uniform design language
- **Feedback**: Clear user feedback for actions
- **Intuitive Navigation**: Easy to find features

### Mobile App Design

#### Color Scheme

- Primary: Health-focused green/blue
- Secondary: Complementary colors
- Accent: Call-to-action colors
- Background: Light/dark mode support

#### Typography

- Readable fonts (system fonts preferred)
- Hierarchy (headings, body, captions)
- Accessibility: Adjustable text size
- Multi-language font support

#### Key Screens

##### 1. Onboarding Flow

- Welcome screen
- Account creation
- Health profile setup (multi-step)
- Goal setting
- App tutorial
- Permission requests (camera, notifications)

##### 2. Dashboard/Home Screen

- Daily summary card
- Quick actions (log food, log water)
- Progress overview
- Today's meal plan preview
- Recommended products
- Health score display

##### 3. Food Logging Screen

- Camera button (prominent)
- Manual entry option
- Recent foods
- Barcode scanner
- Meal time selection
- Daily log view

##### 4. Nutrition Tracker Screen

- Circular progress rings (calories, macros)
- Micronutrient bars
- Meal breakdown
- Recommendations section
- Daily/weekly/monthly views

##### 5. Health Reports Screen

- Upload report button
- Report list (chronological)
- Report detail view
- Analysis visualization
- Recommendations display
- Trend charts

##### 6. Diet Plan Screen

- Weekly meal plan view
- Daily meal breakdown
- Recipe details
- Shopping list
- Meal prep guide
- Plan adjustments

##### 7. Product Store Screen

- Product categories
- Recommended products section
- Product search
- Product detail page
- Shopping cart
- Checkout flow

##### 8. Profile/Settings Screen

- Profile information
- Health goals
- Preferences
- Notifications settings
- Privacy settings
- Account management

### Accessibility Features

- **Screen Reader Support**: Full VoiceOver/TalkBack compatibility
- **Text Scaling**: Support for system font size settings
- **Color Contrast**: WCAG AA compliant (4.5:1 ratio)
- **Touch Targets**: Minimum 44x44 points
- **Keyboard Navigation**: Full keyboard support (web/tablets)
- **Captions**: Video content with captions
- **Alt Text**: Images with descriptive alt text

### Offline Capability

- **Offline Food Database**: Core foods available offline
- **Offline Logging**: Log foods offline, sync when online
- **Cached Data**: Previously viewed content cached
- **Offline Indicators**: Clear indicators when offline

### Dark Mode Support

- System theme detection
- Manual toggle option
- Consistent dark theme across all screens
- Proper contrast in dark mode

### Multi-Language Support

- **Supported Languages** (Phase 1):

  - English
  - Hindi (for Indian market)
  - Spanish (for US market expansion)
- **Future Languages**: Based on market expansion
- **Localization**:

  - Date/time formats
  - Number formats
  - Currency formats
  - Cultural adaptations

### Performance Targets

- **App Launch Time**: <2 seconds
- **Screen Transition**: <300ms
- **Image Load Time**: <1 second (with caching)
- **API Response Time**: <500ms (average)
- **Offline Mode**: Instant response for cached data

#### Key Screens — Section 5 Feature Additions

These screens extend the Mobile App Design "Key Screens" set above. Numbering continues from the existing list (1–8). On-wrist screens render on first-party Vitala Watch/Band and, where the platform allows, on companion watch faces/complications for Apple Watch and Wear OS.

##### 9. Device Pairing & Management Screen

- **Add device** entry point ("Connect a wearable or health device"), launching the platform picker: first-party Vitala Watch / Vitala Band (BLE GATT pairing), then Apple HealthKit, Google Health Connect / Wear OS, Fitbit, Garmin, Samsung Health, Mi/Xiaomi, Noise, boAt, Amazfit, and CGM / smart-scale / BP cuff
- **BLE pairing flow** for Vitala devices: scan, select, on-wrist confirmation code, firmware/OTA check
- **OAuth/consent flow** for third-party platforms (per-scope permission summary before granting)
- **Connected devices list:** one row per linked source (`devices`) with name, battery/firmware state, last-sync time, connection status, and a manual "Sync now" action (`POST /api/devices/{id}/sync`)
- **Per-category primary source picker** (steps, heart rate, sleep, workouts, SpO2): "use Garmin for workouts, Vitala Band for sleep"; resolves duplicate streams in `health_metrics`
- **Per-metric availability state:** unsupported metrics shown as "Not available on your device" with a one-tap path to add a compatible device or buy a Vitala Watch/Band (never shown as zero)
- **Disconnect / remove device** with a clear note on what historical data is retained vs. stopped

##### 10. Conversational Meal Assistant Screen (Chat + Voice)

- **Chat thread** for natural-language logging: "I had two rotis, a katori of dal, and a glass of milk" creates entries via `POST /api/food/assistant`
- **Voice input** mic button with live transcription; same NLU pipeline as text (Meal-Assistant NLU Service)
- **Smart Clarification chips:** when an item is ambiguous, inline chips ask the minimum needed question — portion units (katori, roti count, spoons/tsp ghee, glass, plate, piece), preparation, or veg/non-veg — reusing the scanner's clarification chips for cross-surface consistency
- **Assistant message cards** echo the parsed log with estimated calories/macros, a **confidence indicator**, and an **estimate range** (low–high), each editable before confirm
- **Veg/Non-Veg dot** on every recognized item card (green = veg, red = non-veg), flagged from `user_dietary_profile`
- **Companion suggestions** ("people usually add curd with this") surfaced from `/api/food/companions` / `learned_preferences`
- **Back-date control:** "When did you eat this?" sets `eaten_at` independently of `created_at`
- **WhatsApp parity note:** the same assistant is reachable over WhatsApp; this screen mirrors that conversation in-app
- **Source tag** on each created entry (`assistant`) for transparency in the daily log

##### 11. Daily AI Summary Digest Card

- **Digest card** on the dashboard and as a standalone screen, generated by the Daily-Digest Service (`GET /api/summary/daily`, backed by `daily_digests`)
- **Narrative summary:** plain-language recap of the day — calories in vs. out (net), macro balance, hydration, sleep and activity from `health_metrics`/`workouts`, and adherence to the active diet plan
- **Highlights & gaps:** "You hit your protein target" / "Low on fiber and water today" with one-tap fixes
- **Tomorrow's nudge:** preview of next-day adaptive plan adjustments and any coin-earning actions still open
- **Delivery options:** in-app card plus optional push/WhatsApp digest at a user-set time; "regenerate" and "share" actions
- **Estimate honesty:** clearly marks sensor-measured vs. algorithm-estimated values (e.g., burned calories falling back to static TDEE when no wearable is connected)

##### 12. HealthCoins Wallet & "Ways to Earn"

- **Cross-reference:** full specification in *HealthCoins — UX, Admin Controls, Anti-Fraud & Metrics* (Coin Wallet Screen, "Ways to Earn" / Earning Center, Transaction History). Listed here for completeness in the Key Screens set
- **Wallet entry:** balance header (`🪙 {available_balance}` + live cash equivalent), Available / On Hold / Pending chips, expiring-soon banner, tier multiplier badge, and quick actions "Ways to Earn" / "View History" / "Redeem at Store"
- **Ways to Earn:** scrollable catalog of active earning actions grouped by category, each with effective per-tier reward and cap progress; deep-links to the relevant action surface
- All balances are server-authoritative (Coin Ledger Service); the client renders state only

##### 13. Custom Nutrition Kit Screen

- **Kit overview:** the user's composed Custom Nutrition Kit (`kits` / `kit_items`) with each item's role, serving, and contribution to daily targets
- **Compose / recompose flow:** "Build my kit" generates a recommended kit from the user's profile, goals, and dietary classification (Kit Composition Service, `POST /api/kit/compose`); user can swap, add, or remove items, then **Approve** (`POST /api/kit/{id}/approve`)
- **Veg/Non-Veg filtering:** items respect `user_dietary_profile`; non-veg items hidden or flagged per preference, with green/red dots on each item
- **Subscription management:** subscribe to recurring kit delivery (`kit_subscriptions`, `/api/kit/subscription`) — cadence, next-delivery date, pause/skip/cancel, and price summary
- **Why these items:** rationale chips linking kit contents to detected deficiencies/goals (ties to AI Medical Analysis and Diet Plan)

##### 14. Veg/Non-Veg Dietary Classification

- **Onboarding toggle:** during health profile setup, a dietary-classification selector (Vegetarian / Non-Vegetarian / Vegan / Eggetarian / Jain, plus allergen/avoid list) writes `user_dietary_profile`, referenced from `user_profiles`
- **Green/red-dot indicators:** the FSSAI-style green-dot (veg) / red-dot (non-veg) marker appears consistently on food cards across scan results, assistant logs, diet plans, kit items, and the store
- **Filtering behavior:** recommendations, recognized-food companions, diet plans, and kit composition honor the classification by default; non-conforming items are filtered or shown with a clear "doesn't match your preference" flag
- **Editable anytime:** changeable from Profile/Settings; changes re-flow downstream recommendations and the next adaptive plan

##### 15. On-Wrist Screens (Vitala Watch / Band)

- **Activity rings / tiles:** live calories (active + total), steps, heart rate, and net-calorie ring mirrored from the phone; updates in near-real-time over BLE
- **Workout & sport tracking:** start/stop on-wrist workouts and auto-detected sports (cricket, football, badminton, kabaddi, tennis), with HR zones and GPS (Watch) feeding `workouts`
- **Quick meal log:** one-tap "log a planned meal" / voice snippet that hands off to the Meal-Assistant NLU Service on sync
- **Glanceable digest:** condensed Daily AI Summary complication/face — net calories, next meal, hydration nudge
- **Vitals & readiness:** resting HR, HRV, SpO2 (supported models), sleep recap, and recovery/readiness score; clearly labeled sensor-measured vs. estimated
- **Coin nudge:** lightweight "+🪙" earn toasts on the wrist for confirmed actions, honoring reduce-motion settings

Returned content is in `/Users/mac/Desktop/untitled folder 3/project.md` context; the markdown above is the new §13 content to append (no file was modified).

---

## 14. Product Store & Monetization (Clarified)

### Product Store - Complete Clarification

#### Your Products Fulfilling User Requirements

The product store is **NOT** a generic marketplace. It is a **curated collection of YOUR products** that are specifically recommended to users based on their:

1. **Health Report Analysis**

   - Example: User has Vitamin D level of 15 ng/mL (deficient)
   - System recommends: "Your Vitamin D Supplement - 2000 IU"
   - Explanation: "Based on your test showing Vitamin D deficiency, this supplement provides the exact dosage needed to correct your levels"
2. **Nutritional Gaps in Diet**

   - Example: User's daily protein intake is consistently 40g (target: 80g)
   - System recommends: "Your Protein Powder - 25g protein per serving"
   - Explanation: "Add one serving to meet your daily protein goal"
3. **Health Goals**

   - Example: User's goal is weight loss
   - System recommends: "Your Weight Loss Shake - Meal replacement for calorie control"
   - Explanation: "This meal replacement shake helps you stay within your calorie target while ensuring complete nutrition"
4. **Medical Conditions**

   - Example: User has PCOS (detected in profile)
   - System recommends: "Your PCOS Support Bundle - Inositol + Chromium"
   - Explanation: "These supplements are specifically formulated to support PCOS management through improved insulin sensitivity"
5. **Dietary Restrictions**

   - Example: User is vegetarian
   - System recommends: "Your Plant-Based Protein - 100% vegetarian"
   - Explanation: "Perfect for meeting your protein needs while maintaining your vegetarian diet"

#### Product Recommendation Display

When a product is recommended, users see:

- **"Why This Product?"** badge explaining the specific need
- **"Based on Your [Health Report/Goal/Diet]"** indicator
- **"How It Helps"** section with clear explanation
- **"Expected Results"** with timeline
- **"How to Use"** instructions
- **Expert Video** explaining the need and product

### Monetization Strategy

#### Revenue Stream 1: Product Sales

- **Margin**: 40-60% on product sales
- **Volume Drivers**: Personalized recommendations
- **Repeat Purchases**: Subscription model for supplements
- **Product Categories**:
  - Supplements (highest margin)
  - Health products (moderate margin)
  - Healthy snacks (lower margin, higher volume)

#### Revenue Stream 2: Subscription Plans

##### Free Tier

- Basic food logging
- Basic nutrition tracking
- Limited diet plans
- Basic health report upload (limited)

##### Premium Tier - $9.99/month

- Unlimited food logging
- Advanced nutrition tracking
- Unlimited personalized diet plans
- Unlimited health report analysis
- Priority AI meal generation
- Ad-free experience
- Advanced analytics
- Expert consultation discount (10% off)

##### Pro Tier - $19.99/month

- Everything in Premium
- Unlimited expert consultations (2 per month included)
- Advanced AI recommendations
- Family profile support (up to 4 members)
- Priority customer support
- Exclusive products access
- Lab partner discounts (10% off home sample collection)

##### Family Plan - $29.99/month

- Everything in Pro
- Up to 6 family members
- Family health dashboard
- Shared meal planning
- Children's nutrition tracking

#### Revenue Stream 3: Consultation Fees

- **Pricing**:

  - Nutritionist session: $49-79
  - Dietitian session: $79-129
  - Fitness trainer session: $39-69
  - Doctor consultation: $99-199
- **Revenue Share**:

  - Platform fee: 20-30%
  - Expert receives: 70-80%

#### Revenue Stream 4: Home Sample Collection Service

- **Pricing**: $29-99 per test (depending on test type)
- **Revenue Model**:
  - Lab partner revenue share
  - Platform convenience fee
  - Subscription discounts for regular users

#### Revenue Stream 5: Corporate Wellness Programs

- **B2B Offering**:
  - Employee health programs
  - Corporate subscriptions
  - Bulk pricing
  - Custom features

#### Revenue Stream 6: Advertising (Optional, Future)

- Health product advertisements
- Sponsored content (clearly marked)
- Premium users: Ad-free

### Pricing Strategy

#### Product Pricing

- Competitive with market prices
- Volume discounts for bundles
- Subscription discounts (10-15% off)
- Loyalty program discounts
- **HealthCoins redemption:** hybrid "Amount + Coin" checkout lets users pay up to 30% of an order's product subtotal with coins earned through app engagement (100 HC = $1.00). Coins are a controlled, margin-safe discount lever that drives repeat purchases and retention — full economics in Section 5.M.

#### Subscription Pricing Psychology

- Annual plans: 2 months free (better value)
- Free trial: 7-14 days
- Student discounts: 25% off
- Senior discounts: 20% off
- Promotional pricing for early adopters

### Revenue Projections (Sample)

#### Year 1 Targets

- **Users**: 50,000 active users
- **Premium Subscribers**: 5,000 (10% conversion)
- **Average Product Order**: $45 (monthly)
- **Product Purchasers**: 15,000 users (30% of users)
- **Consultations**: 2,000 sessions/month

**Estimated Monthly Revenue**:

- Subscriptions: 5,000 × $15 (avg) = $75,000
- Products: 15,000 × $45 × 50% margin = $337,500
- Consultations: 2,000 × $70 × 25% platform fee = $35,000
- **Total**: ~$447,500/month = ~$5.4M/year

---

#### Revenue Stream 7: First-Party Device Hardware Sales (Vitala Band & Watch)

One-time hardware revenue from selling our own **Vitala Band** and **Vitala Watch** (Section 5.N) through the Product Store (Section J), with India-first price tiers and UPI/EMI/COD checkout. Unlike supplements, devices are a **lower-margin, higher-ticket** line whose strategic value is the recurring data stream and subscription pull-through they create — every device sold raises real-activity TDEE accuracy (B/E) and deepens the engagement loop that drives subscriptions, Store repeat-purchase, and HealthCoins.

##### Device Tiers, Pricing & Margin

| Device | Price tier (INR) | Competes with | Target gross margin | Margin role |
|---|---|---|---|---|
| **Vitala Band** | ₹1,999–₹3,499 | Mi Smart Band, Noise, boAt bands | ~15–22% | Loss-leader / volume entry; subsidized in bundles to drive subscription attach |
| **Vitala Watch SE** | ₹4,999–₹7,999 | Noise/boAt/Amazfit watches | ~22–30% | Mid-margin volume; the highest-attach bundle anchor |
| **Vitala Watch Pro** | ₹9,999–₹15,999 | Samsung/Apple Watch SE | ~30–38% | Premium-margin halo SKU; ECG/sensor differentiation justifies price |
| **Straps & accessories** | ₹299–₹999 | Generic OEM straps | ~50–60% | High-margin attach / replacement-cycle revenue |

- **Hardware margin discipline:** Devices carry a deliberately thinner gross margin than supplements (40–60% per Stream 1). The hardware P&L is run **near-breakeven on the entry Band by design**, recovering economics through (a) the subscription attached at point of sale, (b) the supplement/Custom-Kit purchases the data unlocks, and (c) high-margin accessory and strap re-purchase over the device's 2–3 year life.

##### Device + Premium Bundles (the primary motion)

Devices are sold standalone but pushed hardest as **"Device + Premium"** bundles, priced below buying the two separately, because the bundle converts a one-time hardware buyer into a recurring subscriber:

| Bundle | Components | Why it wins |
|---|---|---|
| **Band + 6/12-mo Premium** | Vitala Band + Premium ($9.99/mo value) | Lowest entry price; turns a budget-band buyer into a payer; Premium unlocks the derived analytics (real-activity TDEE, recovery) the Band's sensors feed |
| **Watch SE + 12-mo Premium** | Vitala Watch SE + 12 mo Premium | Best-value mid bundle; highest expected attach and LTV |
| **Watch Pro + 12-mo Pro** | Vitala Watch Pro + Pro tier ($19.99/mo) | Premium hardware + consults/family; maximizes blended ARPU and LTV |

- **Attach-rate logic:** Hardware is the **CAC-efficient front door**, not the profit center. With Health & Fitness payer LTV at a ~$16.44 median and our LTV:CAC ≥ 3:1 discipline, a bundled subscription attached at the point of device sale lifts payer LTV well above the hardware's thin contribution margin, so a near-breakeven Band that attaches 12 months of Premium clears the LTV:CAC bar on the subscription alone — the device contribution is incremental. We therefore optimize for **subscription attach rate**, not per-unit hardware margin: target ≥ 60% of Band sales and ≥ 75% of Watch sales to ship as a Premium/Pro bundle, and track **device attach rate** (% of active users who own a Vitala device) and **bundle attach rate** as primary KPIs.
- **HealthCoins on devices:** Earned HealthCoins are redeemable against device price at the **standard 30% cap** (Section 5.M) — coins lower the effective entry price, pulling engaged free users across the hardware-purchase threshold without funding a cash discount, since coins are only redeemable in our own Store.
- **Post-sale annuity:** Each device seeds an ongoing **accessory/strap replacement cycle** (high margin, Stream-7 accessory line) and continuously feeds the data that powers Custom-Kit (Stream 8) and supplement (Stream 1) recommendations — the device is the acquisition event that compounds into every other recurring line.

#### Revenue Stream 8: Custom Nutrition Kit Subscription

Recurring subscription revenue from the **Custom Nutrition Kit** (Section 5.O) — a per-user, auto-composed monthly box of our curated supplements (Section J) priced **below the à-la-carte sum** (e.g., a ₹3,645 basket sold as a **₹2,999/mo** kit). This is our highest-retention recurring physical-product line: it converts the one-time supplement buyer (Stream 1) into durable **MRR**, and rides the structurally tailwinded India supplement demand pool (~INR 201B; >30% shifting online) and the ~28% CAGR AI-personalized-nutrition wedge cited in §25.

##### Subscription Economics

- **MRR, not transactions:** Each active kit is recognized as **monthly recurring revenue** at the kit price (illustrative **₹2,999/mo**, varying by SKU count and dosing), shipped on a configurable monthly/quarterly cadence. Blended supplement margin (Stream 1) applies, net of the 10–20% bundle discount and subscriber discount that make the kit cheaper than buying items individually.
- **Re-test-and-adjust as the retention engine:** The kit's defining loop — prompt a clinically-timed **re-test**, re-read the new lab (F/G), and auto-propose dose adjustments under dietitian re-approval (Section 5.O) — is what makes the subscription **sticky rather than churn-prone**. Because the box visibly evolves with the user's biomarkers (loading dose → maintenance → drop corrected nutrients → add new gaps), the user has a recurring, evidence-based reason to stay subscribed across re-test cycles. When everything normalizes, we **down-sell to a Maintenance Kit or pause** instead of forcing churn — preserving the relationship and the option to re-activate. This re-test cadence directly lengthens subscription lifetime and lifts LTV against our ≥ 3:1 LTV:CAC discipline.
- **Self-service controls reduce involuntary churn:** Pause, skip, swap-SKU, change cadence, and no-lock-in cancel keep the kit a "downgrade, not cancel" decision — protecting MRR.

##### HealthCoins in the Kit Subscription

- **30% redemption cap:** HealthCoins are redeemable against each kit shipment at the **standard 30% cap** of order value (Section 5.M) — coins can offset up to ~₹900 of an illustrative ₹2,999 kit, reducing the cash a user pays while keeping the order margin-positive.
- **Earn-to-stay loop:** Users earn HealthCoins for the very behaviors that improve outcomes and retention — **logging adherence, taking kit items on time, and completing on-time re-tests** — so accumulated coins lower the effective price of *next* month's box. This couples the loyalty currency to subscription continuation: staying engaged literally pays down the recurring bill, reinforcing renewal.

##### How HealthCoins Drive Store Repeat-Purchase (cross-stream)

HealthCoins are redeemable **only inside our own Product Store** (100 HC = $1.00, 30% per-order cap, margin-safe per Section 5.M), so every coin earned across the app is a standing incentive to return and buy. The deliberate loop — **engagement → habit formation → accumulated coins → Store checkout → revenue** — raises **attach rate** on supplement re-orders (Stream 1), device and accessory purchases (Stream 7), and Custom-Kit shipments (Stream 8) alike, converting a churn-prone category into repeat, margin-positive Store transactions rather than a cash discount the user could spend elsewhere.

---

## 15. Social & Engagement Features

### Feature Description

Community-driven features that enhance user engagement, motivation, and long-term adherence to health goals.

### Social Features

#### 1. Community Challenges

- **Challenge Types**:

  - Weight loss challenges (4-week, 8-week, 12-week)
  - Step challenges (daily, weekly)
  - Nutrition challenges (vegetable intake, water intake)
  - Meal prep challenges
  - Habit-building challenges (30-day challenges)
- **Challenge Features**:

  - Join/create challenges
  - Progress leaderboards
  - Team challenges (groups competing)
  - Individual challenges
  - Milestone celebrations
  - Challenge badges and rewards

#### 2. Social Sharing

- **Shareable Content**:

  - Progress photos (with privacy controls)
  - Weight loss milestones
  - Goal achievements
  - Meal photos
  - Workout achievements
  - Health improvements
- **Sharing Platforms**:

  - In-app feed
  - Social media integration (Facebook, Instagram, Twitter)
  - WhatsApp sharing
  - Export as image/PDF

#### 3. Friend/Family Connections

- **Connection Features**:

  - Add friends by username/email
  - Family member linking
  - Connection requests and approvals
  - Privacy controls (what to share)
- **Shared Features**:

  - View friend's progress (with permission)
  - Mutual encouragement
  - Group challenges
  - Shared meal planning (families)

#### 4. Support Groups

- **Group Types**:

  - Condition-specific groups (PCOS, Diabetes, Thyroid)
  - Goal-specific groups (Weight Loss, Muscle Gain)
  - Age-based groups (Seniors, Young Adults)
  - Lifestyle groups (Vegetarians, Vegans)
- **Group Features**:

  - Discussion forums
  - Success stories
  - Q&A with experts
  - Group challenges
  - Resource sharing
  - Moderation and safety

#### 5. Success Stories & Testimonials

- **Content**:

  - User transformation stories
  - Before/after photos (with consent)
  - Video testimonials
  - Case studies
  - Expert-verified success stories
- **Display**:

  - Featured stories on dashboard
  - Category-based stories
  - Searchable story database
  - Inspiration section

#### 6. Leaderboards

- **Leaderboard Types**:

  - Global leaderboards (opt-in)
  - Friend leaderboards
  - Challenge-specific leaderboards
  - Category leaderboards (weight loss, steps, consistency)
- **Privacy**:

  - Opt-in/opt-out controls
  - Anonymous participation option
  - Pseudonym support

#### 7. Gamification Elements

##### Badges & Achievements

- **Achievement Categories**:

  - Consistency badges (7-day streak, 30-day streak)
  - Goal achievement badges
  - Nutrition badges (balanced day, vitamin completion)
  - Activity badges (10K steps, workout completion)
  - Health improvement badges (cholesterol improvement, weight loss milestones)
  - Community badges (helping others, sharing)
- **Badge Display**:

  - Profile badge collection
  - Achievement timeline
  - Shareable badge cards
  - Exclusive badges for premium users

##### Points & Levels

- **Points System**:

  - Log meals: +10 points
  - Complete daily nutrition: +50 points
  - Exercise logged: +25 points
  - Upload health report: +100 points
  - Achieve weekly goal: +200 points
  - Help community: +50 points
- **Level System**:

  - Bronze (0-1000 points)
  - Silver (1000-5000 points)
  - Gold (5000-15000 points)
  - Platinum (15000+ points)
  - Special titles for high levels

##### Streaks

- **Streak Types**:

  - Daily logging streak
  - Goal consistency streak
  - Exercise streak
  - Water intake streak
  - Report upload streak
- **Streak Features**:

  - Visual streak counter
  - Streak milestones (7, 14, 30, 60, 100 days)
  - Streak recovery (grace period)
  - Streak sharing

#### 8. Referral Program

- **Referral Mechanics**:

  - Unique referral code/link
  - Track referrals and rewards
  - Both referrer and referee get benefits
- **Rewards**:

  - Referrer: 1 month free premium per successful referral
  - Referee: 2 weeks free premium
  - Product discounts for both
  - Referral milestones (10 referrals = lifetime discount)
- **Tracking**:

  - Referral dashboard
  - Reward redemption
  - Referral status (pending, completed, redeemed)

### Engagement Strategies

#### 1. Personalized Notifications

- Progress celebrations
- Milestone reminders
- Gentle nudges for inactive users
- Motivational messages
- Goal deadline reminders

#### 2. Content Engagement

- Daily health tips
- Recipe of the day
- Nutrition education articles
- Expert blog posts
- Video content

#### 3. Interactive Features

- Polls and surveys
- Quizzes (nutrition knowledge)
- Interactive calculators (BMI, BMR, TDEE)
- Health assessments

#### 4. Event & Webinars

- Monthly expert webinars
- Live Q&A sessions
- Cooking demonstrations
- Health workshops
- Community meetups (optional)

---

## 16. Testing & Quality Assurance

### Testing Strategy Overview

#### Testing Levels

1. **Unit Testing**
2. **Integration Testing**
3. **System Testing**
4. **User Acceptance Testing (UAT)**
5. **Performance Testing**
6. **Security Testing**
7. **AI Model Testing**

### Unit Testing

#### Frontend Testing

- **Framework**: Flutter Test / Widget Testing
- **Coverage Target**: >80% code coverage
- **Test Areas**:
  - Widget functionality
  - State management
  - Form validations
  - Navigation flows
  - UI component rendering

#### Backend Testing

- **Framework**: pytest (Python) / Jest (Node.js)
- **Coverage Target**: >85% code coverage
- **Test Areas**:
  - API endpoints
  - Business logic
  - Data validation
  - Database operations
  - Service integrations

### Integration Testing

#### API Integration Tests

- End-to-end API workflows
- External service integrations (payment, notifications)
- Database integration
- Authentication flows
- Error handling

#### Mobile Integration Tests

- Camera integration
- Push notifications
- Offline/online sync
- Third-party SDKs (Firebase, Analytics)

### System Testing

#### Functional Testing

- **Test Cases**: 500+ test cases covering all features
- **Test Areas**:
  - User registration/login
  - Profile management
  - Food scanning and logging
  - Diet plan generation
  - Health report upload and analysis
  - Product browsing and purchase
  - Expert consultation booking
  - Payment processing

#### Non-Functional Testing

##### Performance Testing

- **Load Testing**:

  - 1000+ concurrent users
  - API response time <500ms (95th percentile)
  - Database query optimization
- **Stress Testing**:

  - System breaking point identification
  - Resource utilization monitoring
  - Recovery testing
- **Scalability Testing**:

  - Horizontal scaling validation
  - Database read replica performance
  - CDN effectiveness

##### Security Testing

- **Penetration Testing**:

  - Vulnerability scanning
  - SQL injection testing
  - XSS testing
  - Authentication bypass attempts
  - API security testing
- **Data Security Testing**:

  - Encryption validation
  - Secure storage verification
  - Data transmission security
  - Access control testing

##### Usability Testing

- **User Testing Sessions**:

  - 20+ users across different personas
  - Task completion rates
  - User satisfaction scores
  - Accessibility compliance (WCAG 2.1 AA)
- **A/B Testing**:

  - UI/UX variations
  - Feature adoption
  - Conversion optimization

### AI Model Testing

#### Food Recognition Model

- **Accuracy Testing**:

  - Test dataset: 10,000+ labeled food images
  - Target accuracy: >85% for common foods
  - Target accuracy: >70% for mixed dishes
  - Regional food testing
  - Edge case testing (poor lighting, angles)
- **Performance Testing**:

  - Inference time <3 seconds
  - Model size optimization
  - Mobile device compatibility

#### Health Report Analysis

- **OCR Accuracy**:

  - Test dataset: 1,000+ different report formats
  - Text extraction accuracy: >95%
  - Value parsing accuracy: >90%
  - Multiple language support
- **Analysis Accuracy**:

  - Medical professional validation
  - Risk assessment accuracy
  - Recommendation relevance testing

#### Recommendation Engine

- **Personalization Testing**:
  - Recommendation relevance scores
  - User preference alignment
  - A/B testing for recommendation algorithms

### Test Automation

#### Continuous Integration

- Automated test execution on code commits
- Pre-merge testing requirements
- Automated test reports
- Coverage reporting

#### Regression Testing

- Automated regression test suite
- Critical path testing
- Smoke testing before releases

### Quality Assurance Process

#### Pre-Release Checklist

- All critical bugs fixed
- Test coverage requirements met
- Performance benchmarks met
- Security audit passed
- Accessibility compliance verified
- Legal review completed
- Documentation updated

#### Release Testing

- Staging environment validation
- Production smoke tests
- Rollback procedures tested
- Monitoring and alerting verified

### Bug Tracking & Management

- Issue tracking system (Jira, GitHub Issues)
- Bug severity classification (Critical, High, Medium, Low)
- Bug triage process
- Resolution timeline SLAs

---

## 17. Deployment & DevOps

### Deployment Strategy

#### Environment Strategy

1. **Development Environment**

   - Local development setup
   - Developer testing
   - Feature development
2. **Staging Environment**

   - Production-like environment
   - Integration testing
   - QA testing
   - Pre-production validation
3. **Production Environment**

   - Live user environment
   - High availability setup
   - Monitoring and alerting

### CI/CD Pipeline

#### Continuous Integration (CI)

- **Triggers**:

  - Code push to repository
  - Pull request creation
  - Scheduled builds (nightly)
- **Pipeline Steps**:

  1. Code checkout
  2. Dependency installation
  3. Linting and code quality checks
  4. Unit tests execution
  5. Security scanning
  6. Build creation
  7. Artifact storage

#### Continuous Deployment (CD)

- **Automated Deployment**:

  - Staging: Auto-deploy on merge to develop branch
  - Production: Manual approval required
- **Deployment Steps**:

  1. Environment preparation
  2. Database migrations (if any)
  3. Application deployment
  4. Health checks
  5. Smoke tests
  6. Monitoring verification

### Containerization

#### Docker

- **Container Strategy**:
  - Multi-stage builds for optimization
  - Base image security scanning
  - Container image versioning
  - Container registry (Docker Hub, AWS ECR)

#### Kubernetes (Optional for Scale)

- **Orchestration**:
  - Pod management
  - Service discovery
  - Load balancing
  - Auto-scaling
  - Rolling updates

### Infrastructure as Code (IaC)

#### Tools

- **Terraform / CloudFormation**: Infrastructure provisioning
- **Ansible**: Configuration management
- **Version Control**: Infrastructure code in Git

#### Infrastructure Components

- Compute resources (EC2, ECS, Lambda)
- Database instances
- Storage buckets
- Networking (VPC, load balancers)
- CDN configuration
- DNS setup

### Monitoring & Observability

#### Application Monitoring

- **APM Tools**: New Relic, Datadog, or AWS CloudWatch
- **Metrics Tracked**:
  - Response times
  - Error rates
  - Request throughput
  - Resource utilization (CPU, memory, disk)
  - Database performance

#### Log Management

- **Centralized Logging**: ELK Stack (Elasticsearch, Logstash, Kibana) or CloudWatch Logs
- **Log Levels**: DEBUG, INFO, WARN, ERROR
- **Log Retention**: 30-90 days depending on type
- **Log Aggregation**: From all services to central location

#### Error Tracking

- **Tools**: Sentry, Rollbar, or Bugsnag
- **Error Monitoring**:
  - Real-time error alerts
  - Error grouping and analysis
  - Stack trace capture
  - User impact assessment

#### Performance Monitoring

- **Real User Monitoring (RUM)**:

  - Page load times
  - User interaction metrics
  - Mobile app performance
- **Synthetic Monitoring**:

  - Scheduled health checks
  - Uptime monitoring
  - Transaction monitoring

### Alerting System

#### Alert Channels

- Email notifications
- SMS alerts (for critical issues)
- Slack/Teams integration
- PagerDuty (for on-call)

#### Alert Severity Levels

1. **Critical**: System down, data breach, payment failure
2. **High**: High error rate, performance degradation
3. **Medium**: Warning conditions, non-critical failures
4. **Low**: Informational alerts, maintenance notices

### Backup & Disaster Recovery

#### Backup Strategy

- **Database Backups**:

  - Daily full backups
  - Hourly incremental backups
  - Backup retention: 30 days
  - Offsite backup storage
  - Backup encryption
- **File Storage Backups**:

  - Image and PDF backups
  - Versioning enabled
  - Cross-region replication

#### Disaster Recovery Plan

- **Recovery Time Objective (RTO)**: 4 hours
- **Recovery Point Objective (RPO)**: 1 hour
- **Failover Procedures**:
  - Database failover to replica
  - Application deployment to secondary region
  - DNS failover
  - Communication plan

#### Disaster Recovery Testing

- Quarterly DR drills
- Backup restoration testing
- Failover procedure validation

### Scalability & Auto-Scaling

#### Auto-Scaling Configuration

- **Scale Triggers**:

  - CPU utilization >70%
  - Memory utilization >80%
  - Request queue depth
  - Custom metrics
- **Scaling Policies**:

  - Scale-out: Add instances when load increases
  - Scale-in: Remove instances when load decreases
  - Cooldown periods to prevent thrashing

#### Database Scaling

- **Read Replicas**: For read-heavy operations
- **Connection Pooling**: Optimize database connections
- **Query Optimization**: Index tuning, query analysis
- **Caching**: Redis for frequent queries

### Security in Deployment

#### Secrets Management

- **Tools**: AWS Secrets Manager, HashiCorp Vault
- **Secrets Stored**:
  - API keys
  - Database credentials
  - Third-party service credentials
  - Encryption keys

#### Network Security

- **VPC Configuration**:
  - Private subnets for databases
  - Public subnets for load balancers
  - Security groups (firewall rules)
  - Network ACLs

#### SSL/TLS Certificates

- **Certificate Management**: Let's Encrypt, AWS Certificate Manager
- **Certificate Renewal**: Automated renewal
- **HTTPS Enforcement**: Redirect HTTP to HTTPS

### Rollback Procedures

#### Rollback Triggers

- High error rate after deployment
- Performance degradation
- Critical bug discovery
- User complaints

#### Rollback Process

1. Stop traffic to new version
2. Route traffic back to previous version
3. Investigate issues
4. Fix and redeploy
5. Document lessons learned

### Deployment Checklist

- [ ] Code review completed
- [ ] Tests passed (unit, integration, system)
- [ ] Security scan passed
- [ ] Performance benchmarks met
- [ ] Database migrations tested
- [ ] Environment variables updated
- [ ] Documentation updated
- [ ] Monitoring configured
- [ ] Rollback plan ready
- [ ] Team notified of deployment

---

## 18. Legal & Regulatory

### Healthcare Compliance

#### HIPAA Compliance (US)

- **Covered Entities**: Health information handling
- **Requirements**:
  - Administrative safeguards (policies, procedures)
  - Physical safeguards (data center security)
  - Technical safeguards (encryption, access controls)
  - Breach notification procedures
  - Business Associate Agreements (BAAs) with vendors

#### GDPR Compliance (EU)

- **Data Subject Rights**:

  - Right to access
  - Right to rectification
  - Right to erasure ("right to be forgotten")
  - Right to data portability
  - Right to object to processing
- **Requirements**:

  - Privacy by design
  - Data protection impact assessments (DPIAs)
  - Consent management
  - Data breach notification (72 hours)
  - Data protection officer (DPO) if required

#### Health Data Regulations (Other Regions)

- **India**: Digital Personal Data Protection Act compliance
- **Canada**: PIPEDA compliance
- **Australia**: Privacy Act compliance
- **Regional Adaptations**: Based on market expansion

### Privacy Policy

#### Policy Components

1. **Data Collection**:

   - What data is collected
   - How data is collected
   - Purpose of data collection
2. **Data Usage**:

   - How data is used
   - Data sharing policies
   - Third-party integrations
3. **Data Storage**:

   - Where data is stored
   - Data retention periods
   - Data security measures
4. **User Rights**:

   - Access rights
   - Deletion rights
   - Data export rights
   - Consent withdrawal
5. **Cookies and Tracking**:

   - Cookie usage
   - Analytics tracking
   - Advertising (if applicable)
6. **Children's Privacy**:

   - COPPA compliance (if applicable)
   - Parental consent requirements
   - Age restrictions
7. **Updates to Policy**:

   - How users are notified
   - Policy version history

### Terms of Service

#### Service Terms

1. **Service Description**:

   - What the app provides
   - Service limitations
   - Service availability
2. **User Obligations**:

   - Accurate information provision
   - Account security responsibility
   - Acceptable use policy
   - Prohibited activities
3. **Intellectual Property**:

   - App ownership
   - User content ownership
   - License grants
4. **Payment Terms**:

   - Subscription terms
   - Refund policy
   - Payment processing
   - Price changes
5. **Limitation of Liability**:

   - Service disclaimers
   - Medical advice disclaimers
   - Liability limitations
   - Indemnification
6. **Termination**:

   - Termination by user
   - Termination by company
   - Data deletion on termination

### Medical Disclaimers

#### Important Disclaimers

1. **Not Medical Advice**:

   - App provides information, not medical diagnosis/treatment
   - Not a substitute for professional medical advice
   - Always consult healthcare providers for medical decisions
2. **Health Report Analysis**:

   - AI analysis is informational only
   - Not a replacement for doctor consultation
   - Critical values require immediate medical attention
3. **Diet Plans**:

   - Diet plans are general guidance
   - Not medical prescriptions
   - Individual results may vary
   - Consult healthcare provider for medical conditions
4. **Supplements/Products**:

   - Product information is educational
   - Not FDA-approved medical treatments (where applicable)
   - Consult healthcare provider before starting supplements
   - Drug interactions should be checked with healthcare provider

### Data Protection

#### Data Minimization

- Collect only necessary data
- Regular data audit and cleanup
- Anonymization for analytics where possible

#### Consent Management

- Explicit consent for health data collection
- Granular consent options
- Easy consent withdrawal
- Consent records maintained

#### Data Breach Procedures

- Incident response plan
- Breach detection and containment
- Notification procedures (regulatory and users)
- Post-breach review and improvements

### Intellectual Property

#### Company IP

- App code and design
- Brand name and logo
- AI models (proprietary)
- Database structures
- Content and documentation

#### Third-Party IP

- Open-source licenses compliance
- Third-party API usage terms
- Image and content licensing
- Font and design asset licensing

### Partnership Agreements

#### Lab Partnerships

- Service level agreements (SLAs)
- Data sharing agreements
- Quality standards
- Liability and insurance

#### Expert Partnerships

- Consultant agreements
- Payment terms
- Service standards
- Non-disclosure agreements (NDAs)

#### Vendor Agreements

- Cloud service provider agreements
- Payment processor agreements
- Analytics service agreements
- Software licensing agreements

### Regulatory Approvals (If Required)

#### Medical Device Regulations

- FDA regulations (if applicable)
- CE marking (EU, if applicable)
- Country-specific medical device regulations

#### Food/Supplement Regulations

- FDA dietary supplement regulations (US)
- FSSAI regulations (India)
- Country-specific supplement regulations

### Compliance Audits

#### Regular Audits

- Annual HIPAA compliance audit
- Annual GDPR compliance review
- Security audits (quarterly)
- Third-party compliance certifications

#### Documentation

- Compliance documentation maintained
- Audit trails preserved
- Policy version control
- Training records

---

## 19. Business Strategy & Go-to-Market

### Market Analysis

#### Target Market Size

- **Total Addressable Market (TAM)**: Global wellness-app market ~$14.7B in 2026, and the diet & nutrition app segment ~$6.94B (2026) → ~$27.7B (2035); see the detailed "Market Sizing (TAM/SAM/SOM)" subsection below and Section 25.1 for sources.
- **Serviceable Addressable Market (SAM)**: AI-personalized nutrition (~$2.0–2.1B, ~28% CAGR) plus India digital fitness (~$4.12B, 2025) and India dietary supplements (~INR 201B) — the segments our AI + Store address.
- **Serviceable Obtainable Market (SOM)**: India-first beachhead — a single-digit % share of the India nutrition-app + supplement spend in the initial launch geographies (quantified in the "Market Sizing (TAM/SAM/SOM)" subsection below).

#### Market Trends

- Increasing health consciousness post-COVID-19
- Growing adoption of digital health solutions
- Rising prevalence of lifestyle diseases (diabetes, obesity)
- Increased smartphone penetration
- Growing disposable income for health products

#### Market Segmentation

1. **Primary Segment**: Health-conscious individuals (25-55 years)
2. **Secondary Segment**: Medical condition management (all ages)
3. **Tertiary Segment**: Fitness enthusiasts (18-40 years)

### Competitive Analysis

#### Direct Competitors

##### MyFitnessPal

- **Strengths**: Large user base, extensive food database
- **Weaknesses**: Generic approach, limited personalization, no health report integration
- **Differentiation**: AI-powered analysis, health report integration, personalized product recommendations

##### Noom

- **Strengths**: Psychology-based approach, coaching support
- **Weaknesses**: Expensive, limited AI features, no product ecosystem
- **Differentiation**: AI food recognition, comprehensive health analysis, product store integration

##### HealthifyMe

- **Strengths**: Regional focus (India), expert consultations
- **Weaknesses**: Limited AI capabilities, basic food recognition
- **Differentiation**: Advanced AI models, health report analysis, home sample collection

##### Lifesum

- **Strengths**: Simple interface, good UX
- **Weaknesses**: Limited features, basic tracking only
- **Differentiation**: Comprehensive health ecosystem, AI-powered features

#### Competitive Advantages (Differentiators)

1. **AI-Powered Health Report Analysis**: Unique feature combining OCR, AI analysis, and actionable recommendations
2. **Home Sample Collection Integration**: Convenient health testing service
3. **Product Ecosystem**: Curated products that fulfill specific requirements
4. **Comprehensive Personalization**: AI-driven personalization across all features
5. **Medical Condition Focus**: Deep support for diabetes, PCOS, thyroid, etc.

### Go-to-Market Strategy

#### Phase 1: Launch (Months 1-3)

**Objective**: Establish product-market fit, acquire initial users

**Strategy**:

- Soft launch in select cities/regions
- Beta testing program (1,000 users)
- Early adopter incentives (free premium for 6 months)
- Press releases and media coverage
- Social media marketing
- Influencer partnerships (health and fitness influencers)

**Target**: 10,000 registered users, 1,000 active daily users

#### Phase 2: Growth (Months 4-12)

**Objective**: Scale user base, optimize conversion

**Strategy**:

- Paid advertising (Google Ads, Facebook/Instagram Ads)
- Content marketing (blog, SEO, health articles)
- Referral program launch
- App store optimization (ASO)
- Partnership with gyms and fitness centers
- Corporate wellness program launch
- Health blogger partnerships

**Target**: 50,000 registered users, 10,000 active daily users, 5,000 premium subscribers

#### Phase 3: Expansion (Year 2)

**Objective**: Geographic expansion, feature expansion

**Strategy**:

- Expand to new cities/regions
- International market entry (if applicable)
- Additional language support
- Enhanced features based on user feedback
- Enterprise sales team
- Healthcare provider partnerships

**Target**: 200,000 registered users, 50,000 active daily users, 25,000 premium subscribers

### Customer Acquisition Strategy

#### Acquisition Channels

##### 1. Digital Marketing

- **Search Engine Marketing (SEM)**: Google Ads for health-related keywords
- **Social Media Marketing**: Facebook, Instagram, YouTube campaigns
- **Content Marketing**: SEO-optimized blog posts, videos, infographics
- **Influencer Marketing**: Health and fitness influencers
- **App Store Marketing**: ASO optimization, featured app placement

##### 2. Partnerships

- **Gyms and Fitness Centers**: Co-marketing, referral programs
- **Healthcare Providers**: Doctor referrals, clinic partnerships
- **Corporate Wellness**: B2B sales to companies
- **Lab Partners**: Cross-promotion with lab services
- **Health Brands**: Co-marketing with supplement brands (non-competing)

##### 3. Referral Program

- User referral incentives (as detailed in Social Features section)
- Viral growth mechanisms
- Referral tracking and analytics

##### 4. PR and Media

- Press releases for major milestones
- Health media coverage
- Podcast appearances
- Thought leadership content

### Customer Retention Strategy

#### Retention Mechanisms

1. **High Engagement Features**: Daily logging, challenges, community
2. **Personalization**: Continuously improving recommendations
3. **Progress Tracking**: Visual progress, milestone celebrations
4. **Expert Support**: Easy access to consultations
5. **Regular Updates**: New features, improvements
6. **Loyalty Rewards**: Points, badges, exclusive content

#### Churn Reduction

- **Win-Back Campaigns**: Targeted emails/SMS for inactive users
- **Exit Surveys**: Understand why users leave
- **Product Improvements**: Address common pain points
- **Customer Support**: Quick issue resolution

### Pricing Strategy (Detailed)

#### Subscription Tiers (As detailed in Section 14)

- Free tier (with limitations)
- Premium: $9.99/month
- Pro: $19.99/month
- Family: $29.99/month

#### Pricing Psychology

- **Annual Plans**: 2 months free (better value perception)
- **Free Trial**: 7-14 days (risk-free trial)
- **Student Discounts**: 25% off (expand user base)
- **Senior Discounts**: 20% off (inclusive pricing)
- **Early Adopter Pricing**: Special launch pricing

#### Dynamic Pricing (Future)

- Regional pricing adjustments
- Promotional pricing for new users
- Bundle pricing (subscription + products)

### Partnership Strategy

#### Strategic Partnerships

1. **Healthcare Providers**:

   - Doctor referral programs
   - Clinic partnerships
   - Hospital wellness programs
2. **Fitness Industry**:

   - Gym partnerships
   - Personal trainer network
   - Fitness equipment brands
3. **Corporate Sector**:

   - Employee wellness programs
   - HR partnerships
   - Insurance company partnerships
4. **Lab and Diagnostic Centers**:

   - Exclusive partnerships
   - Revenue sharing models
   - Integrated services
5. **Health Product Manufacturers**:

   - White-label partnerships
   - Co-branded products
   - Supply chain partnerships

### Revenue Projections (Detailed)

#### Year 1 Projections

- **User Base**: 50,000 registered users
- **Active Users**: 15,000 monthly active users (MAU)
- **Premium Subscribers**: 5,000 (10% conversion)
- **Product Purchasers**: 15,000 users (30% of user base)
- **Average Order Value**: $45 per order
- **Consultations**: 2,000 sessions/month

**Revenue Breakdown**:

- Subscriptions: $900,000/year
- Products: $4,050,000/year (at 50% margin = $2,025,000 profit)
- Consultations: $420,000/year (at 25% platform fee = $105,000)
- **Total Revenue**: ~$5.37M/year
- **Gross Profit**: ~$3.03M/year (after product costs)

#### Year 2 Projections

- **User Base**: 200,000 registered users
- **Active Users**: 60,000 MAU
- **Premium Subscribers**: 25,000 (12.5% conversion)
- **Product Purchasers**: 75,000 users (37.5% of user base)
- **Consultations**: 8,000 sessions/month

**Revenue Breakdown**:

- Subscriptions: $4.5M/year
- Products: $20.25M/year (at 50% margin = $10.125M profit)
- Consultations: $1.68M/year (at 25% platform fee = $420,000)
- Corporate Programs: $500,000/year
- **Total Revenue**: ~$26.93M/year
- **Gross Profit**: ~$15.545M/year

### Unit Economics

#### Customer Acquisition Cost (CAC)

- **Target CAC**: $15-25 per user
- **Premium CAC**: $50-75 per premium subscriber
- **Lifetime Value (LTV)**: $150-300 per user
- **LTV:CAC Ratio**: Target 4:1 or higher

#### Revenue per User (ARPU)

- **Free Users**: $0 (monetized through product sales)
- **Premium Users**: $120/year (subscription)
- **Product Purchasers**: $180/year average (3-4 orders)
- **Overall ARPU**: $35-50/year

### Key Performance Indicators (KPIs)

#### User Metrics

- Monthly Active Users (MAU)
- Daily Active Users (DAU)
- User Retention Rate (Day 1, Day 7, Day 30)
- Churn Rate (monthly)
- User Lifetime Value (LTV)

#### Engagement Metrics

- Average sessions per user per week
- Features used per user
- Food logs per user per week
- Report uploads per user per month
- Community engagement rate

#### Business Metrics

- Conversion Rate (free to premium)
- Average Revenue Per User (ARPU)
- Customer Acquisition Cost (CAC)
- Monthly Recurring Revenue (MRR)
- Product sales conversion rate
- Consultation booking rate

#### Health Outcome Metrics

- Goal achievement rate
- Average weight loss/gain per user
- Health improvement indicators
- User satisfaction scores (NPS)

#### Market Sizing (TAM/SAM/SOM)

The placeholder figures above are superseded by the following bottom-line sizing, derived from the researched market figures in §25.1 (which carries the full citations and ranges). All figures are 2026 unless noted; INR is converted at ~₹83/USD where needed. We deliberately size **conservatively** (core category, not the broad wellness umbrella) and present a **distinct India-first SOM**, since India is our strategic focus market (§25.3.4).

| Layer | Definition (assumptions) | 2026 Size | Growth |
| ----- | ------------------------ | --------- | ------ |
| **TAM** | Global diet & nutrition apps — our true core category, not the broader ~$14.7B wellness-app or ~$14.6B fitness-app umbrellas | **~$6.94B** | 16.64% CAGR → ~$27.7B by 2035 |
| **TAM (wedge)** | Global AI-personalized nutrition — the differentiated slice our AI Diet Plan Generator (5.D), Meal Assistant (5.C), and Daily Summary (5.H) actually compete in | **~$2.0–2.1B** | ~28% CAGR (fastest segment we touch) |
| **SAM** | India-focused, digitally addressable demand: India Digital Fitness & Well-Being (~$4.12B, 2025) **plus** the online-shifting slice of India dietary supplements (~INR 201B ≈ ~$2.4B, with >30% moving online by 2026 → ~$0.7B+ online) — the two pools our app + Custom Nutrition Kit (5.O) + Product Store address | **~$4.8–5.0B** | 12–13% CAGR (fitness/well-being) layered on 12.31% CAGR (supplements) |
| **SOM (India-first, Year 1–2)** | Realistic obtainable share at <0.2% of the India digital-fitness/well-being pool given a 700M+ smartphone base at only ~10–12% category penetration; aligns with the §19 GTM targets (50K → 200K registered users) and blended ARPU across subscriptions, kit, device, Store, and consults | **~$5–27M revenue run-rate** (Y1 → Y2) | Scales with the staged GTM and channel-validation gates in §25.3.5 |

**Assumptions & guardrails:**

- SOM is **revenue-based, not user-share-based**, because hybrid monetization (§25.4.1) means one acquired user is monetized across subscription, Custom Nutrition Kit, first-party device, Product Store, and consults — so blended LTV, not category install share, governs obtainable value.
- We anchor SOM growth to the **LTV:CAC ≥ 3:1** discipline (§25.2.5): spend that cannot demonstrate a path to 3:1 on 12-month LTV is capped, so SOM expands only as fast as unit economics allow.
- The India SAM intentionally **excludes** the pure-software global TAM tail; we treat global/non-India revenue as upside, not committed SOM, in the first two years.

#### New Revenue Lines (additions to the projections above)

The Year 1 / Year 2 breakdowns above predate the hardware and kit features and should be read as **software + Store + consults only**. Two new first-party lines now stack on top of that base, each monetizing the **same acquired user** (consistent with the hybrid engine in §25.4.1):

- **Device hardware (Vitala Watch + Band, 5.N).** A one-time hardware margin line plus a powerful retention/attach lever. Pricing spans the full India ladder — **Vitala Band ₹1,999–₹3,499**, **Vitala Watch SE ₹4,999–₹7,999**, **Vitala Watch Pro ₹9,999–₹15,999** — and "Device + Premium" bundles convert hardware buyers into higher-LTV subscribers. Conservative modeling: even at a **3–5% device-attach rate** on the Year 2 200K registered base (~6,000–10,000 units) at a blended ~₹5,000 net, this is a **~₹30–50M (~$0.4–0.6M)** hardware line, with the larger value being the subscription uplift and the continuous first-party data stream that improves every other feature's accuracy.
- **Custom Nutrition Kit subscription (5.O).** A recurring, high-margin physical-product line that monetizes the report→kit personalization loop and rides the India dietary-supplements tailwind (~INR 201B market, >30% shifting online). Modeled as a **recurring monthly kit** layered onto the Product Store: at a **10–15% attach** of the active base by Year 2 it materially raises ARPU above the subscription-only ceiling (Health & Fitness median payer LTV is only **~$16.44**, §25.4.1), because the kit is a repeat, auto-replenishing purchase rather than a one-off order.

Both lines are deliberately structured so that **HealthCoins (5.M)** can be earned and redeemed against them (hybrid "Amount + Coin" payment), feeding the closed-loop economy detailed below and in §25.4.3. Net effect: blended ARPU rises and the per-user value ceiling that constrains subscription-only competitors is broken.

#### Differentiation Moats

These compound over time and are progressively harder for competitors to replicate; they map directly onto the competitive positioning in §20 and the growth flywheel in §25.4.3.

1. **First-party hardware + proprietary data (5.N).** Owning the Vitala Watch/Band gives us a clean, high-frequency, no-rate-limit stream of vitals (HR, HRV, SpO2, sleep, skin temp, ECG on Pro) that feeds real-activity TDEE, net-calorie tracking, medical analysis, and reward accuracy. Universal compatibility means we lose nothing from users on Apple/Wear OS/Fitbit/Garmin/Samsung/Mi/Noise/boAt, but our own devices deepen the data moat that no software-only competitor (MyFitnessPal, Noom, HealthifyMe, Lifesum) can match.
2. **HealthCoins closed-loop economy (5.M).** A first-party loyalty currency converts engagement (daily scans via 5.A veg/non-veg classification, plan adherence, logging) into a self-reinforcing cycle — *earn → redeem in Product Store/kit/device → revenue → fund further rewards* — that both lowers referral CAC (§25.3.2) and raises switching costs, with server-authoritative awarding, caps, and FIFO expiry containing the loyalty-liability risk (§25.2).
3. **Report → kit personalization (5.O + 5.D).** Health-report analysis and the AI Diet Plan Generator drive a Custom Nutrition Kit selected at the **product-form level** (e.g., plant/algal/lichen-derived forms for veg/vegan, Jain/no-onion-garlic constraints) — a personalization depth that turns a generic supplement catalog into a recurring, individualized, compliance-aware subscription competitors cannot trivially copy.
4. **Conversational, proactive logging (5.C + 5.H).** The Conversational Meal Assistant and Daily AI Summary lower logging friction and deliver continuous proof-of-value, directly attacking the strongest churn predictor (low first-14-day engagement) and the "lack of personalization/visible progress" churn driver quantified in §25.2.4 — turning a habit-forming surface into a retention moat.
5. **AI personalization depth, not mere presence (5.D Next-Day Adaptive).** With >50% of nutrition apps now embedding AI, the battleground is *quality* of personalization; our next-day adaptive plan that learns from yesterday's summary competes in the ~28% CAGR AI-personalized-nutrition wedge (§25.1), the highest-growth, highest-differentiation slice of the market.

---

## 20. Competitive Analysis

### Competitive Landscape Overview

#### Market Positioning

**Position**: Premium AI-powered health and nutrition platform combining personalized diet planning, health report analysis, and curated product ecosystem.

### Detailed Competitor Analysis

#### 1. MyFitnessPal

##### Overview

- Largest food tracking app globally
- 200+ million users
- Extensive food database (14+ million foods)

##### Strengths

- Massive user base and brand recognition
- Comprehensive food database
- Simple calorie tracking interface
- Free tier with good functionality
- Strong community features

##### Weaknesses

- Generic, one-size-fits-all approach
- Limited AI capabilities
- No health report integration
- Basic nutrition analysis only
- No product ecosystem
- Limited personalization
- Older technology stack

##### Market Share

- Dominant player in calorie tracking
- ~60% market share in nutrition apps

##### Our Differentiation

- AI-powered food recognition (vs. manual entry)
- Health report analysis (unique feature)
- Deep personalization (vs. generic approach)
- Product ecosystem integration
- Medical condition-specific features
- Home sample collection service

#### 2. Noom

##### Overview

- Psychology-based weight loss app
- Subscription-based model
- Human coaching support

##### Strengths

- Behavior change focus
- Human coaching element
- Strong branding and marketing
- Good user engagement
- Science-backed approach

##### Weaknesses

- Expensive ($60/month)
- Limited AI/automation
- No health report integration
- No product store
- Limited food database
- Long commitment required

##### Market Share

- Premium segment leader
- ~5% market share (premium users)

##### Our Differentiation

- More affordable pricing
- AI-powered automation (vs. human-only)
- Health report integration
- Product ecosystem
- Flexible subscription options
- Food recognition technology

#### 3. HealthifyMe

##### Overview

- Leading health app in India
- Expert consultations
- Regional food database

##### Strengths

- Strong regional presence (India)
- Expert consultation integration
- Regional food database
- Affordable pricing
- Good user base in target market

##### Weaknesses

- Limited AI capabilities
- Basic food recognition
- No health report analysis
- Limited product ecosystem
- Technology not cutting-edge

##### Market Share

- Market leader in India
- ~40% market share in Indian nutrition apps

##### Our Differentiation

- Advanced AI models
- Health report analysis feature
- Better food recognition technology
- Comprehensive product ecosystem
- Home sample collection
- More sophisticated personalization

#### 4. Lifesum

##### Overview

- Simple, user-friendly health app
- Good design and UX
- Basic tracking features

##### Strengths

- Excellent user interface
- Simple and intuitive
- Good design aesthetics
- Affordable pricing
- Quick setup

##### Weaknesses

- Limited advanced features
- Basic tracking only
- No AI capabilities
- No health report integration
- Limited personalization
- Small user base

##### Market Share

- Niche player
- ~2% market share

##### Our Differentiation

- Comprehensive feature set
- AI-powered capabilities
- Health report integration
- Product ecosystem
- Advanced analytics

#### 5. Lose It!

##### Overview

- Calorie counting app
- Simple interface
- Free and premium tiers

##### Strengths

- Simple calorie tracking
- Good for beginners
- Affordable premium tier
- Active community

##### Weaknesses

- Basic features only
- No AI capabilities
- Limited personalization
- No health report integration
- Older technology

##### Market Share

- Small but loyal user base
- ~3% market share

##### Our Differentiation

- AI-powered features
- Health report analysis
- Product ecosystem
- Advanced personalization

### Competitive Advantages Summary

#### Unique Value Propositions

1. **AI-Powered Health Report Analysis**: No competitor offers comprehensive health report analysis with AI
2. **Home Sample Collection**: Convenient health testing integration (unique)
3. **Product Ecosystem**: Curated products fulfilling specific requirements (differentiated)
4. **Advanced AI Food Recognition**: Superior to basic barcode scanning or manual entry
5. **Medical Condition Depth**: Deep support for specific conditions (PCOS, diabetes, thyroid)
6. **Comprehensive Personalization**: AI-driven personalization across all features

#### Competitive Moat

- **Technology Moat**: Proprietary AI models, food recognition technology
- **Data Moat**: Health report database, user health data insights
- **Network Moat**: Community features, expert network
- **Brand Moat**: Trust and credibility in health space (to be built)

### Market Gaps Identified

#### Unmet Needs

1. **Health Report Integration**: No major player offers comprehensive health report analysis
2. **Product-Personalization Link**: No app links products directly to health analysis
3. **Home Health Services**: Limited integration of health testing services
4. **Medical Condition Focus**: Most apps are generic, not condition-specific
5. **AI Sophistication**: Most apps use basic algorithms, not advanced AI

#### Opportunity Areas

1. **B2B Market**: Corporate wellness programs (under-served)
2. **Senior Market**: Age-appropriate health management (under-served)
3. **Family Health**: Family health management features (limited)
4. **Preventive Health**: Proactive health management (reactive focus currently)

### Competitive Response Strategy

#### Defensive Strategies

1. **Continuous Innovation**: Regular feature updates, AI model improvements
2. **User Lock-in**: High engagement features, data accumulation value
3. **Partnerships**: Exclusive partnerships with labs, experts
4. **Brand Building**: Trust and credibility in health space

#### Offensive Strategies

1. **Aggressive Marketing**: Highlight unique features
2. **Pricing**: Competitive pricing, value proposition
3. **Feature Differentiation**: Continuously add unique features
4. **Market Expansion**: Enter under-served segments

---

## 21. Risk Analysis & Mitigation

### Risk Categories

#### 1. Technical Risks

##### Risk: AI Model Accuracy Issues

**Description**: Food recognition or health report analysis may have accuracy issues leading to incorrect recommendations.

**Impact**: High - Could affect user health, trust, and legal liability

**Probability**: Medium

**Mitigation**:

- Extensive testing and validation
- Medical professional review of analysis
- Continuous model improvement
- User feedback loops
- Clear disclaimers about AI limitations
- Human expert oversight for critical recommendations

##### Risk: System Scalability Challenges

**Description**: System may not handle rapid user growth, leading to performance issues.

**Impact**: High - Poor user experience, user churn

**Probability**: Medium

**Mitigation**:

- Scalable architecture from start (cloud-based, microservices)
- Load testing before launch
- Auto-scaling configurations
- Performance monitoring and alerts
- Regular capacity planning
- CDN for content delivery

##### Risk: Data Breach or Security Incidents

**Description**: Unauthorized access to user health data.

**Impact**: Critical - Legal liability, reputation damage, user trust loss

**Probability**: Low-Medium

**Mitigation**:

- Strong encryption (at rest and in transit)
- Regular security audits
- Penetration testing
- Access controls and authentication
- Security monitoring and incident response plan
- Employee security training
- Cyber insurance

##### Risk: Third-Party Service Failures

**Description**: Dependency on external services (cloud providers, payment processors, APIs) failing.

**Impact**: High - Service disruption

**Probability**: Low

**Mitigation**:

- Multi-provider strategy where possible
- Service level agreements (SLAs) with providers
- Fallback mechanisms
- Monitoring of third-party services
- Incident response procedures

##### Risk: AI Model Bias

**Description**: AI models may have biases affecting certain user groups unfairly.

**Impact**: Medium - Ethical concerns, user dissatisfaction

**Probability**: Medium

**Mitigation**:

- Diverse training datasets
- Bias testing and mitigation
- Regular model audits
- Feedback mechanisms
- Diverse development team

#### 2. Business Risks

##### Risk: Low User Adoption

**Description**: Users may not adopt the app or convert to paid plans.

**Impact**: Critical - Business sustainability

**Probability**: Medium

**Mitigation**:

- Strong go-to-market strategy
- User research and feedback
- Continuous product improvement
- Competitive pricing
- Strong value proposition communication
- Referral programs
- Free trial period

##### Risk: High Customer Acquisition Cost (CAC)

**Description**: Cost to acquire users may be too high relative to lifetime value.

**Impact**: High - Profitability concerns

**Probability**: Medium

**Mitigation**:

- Multiple acquisition channels
- Organic growth strategies (SEO, referrals)
- Conversion rate optimization
- Retention focus (reduces need for new acquisitions)
- Partnership channels (lower CAC)
- Viral features

##### Risk: Strong Competition

**Description**: Established competitors may respond aggressively or new competitors emerge.

**Impact**: High - Market share loss

**Probability**: High

**Mitigation**:

- Continuous innovation and differentiation
- Unique features that are hard to replicate
- Strong brand building
- User lock-in through engagement
- Exclusive partnerships
- Rapid feature development

##### Risk: Regulatory Changes

**Description**: Healthcare regulations may change, requiring compliance updates.

**Impact**: Medium - Compliance costs, feature changes

**Probability**: Medium

**Mitigation**:

- Compliance monitoring
- Legal counsel engagement
- Flexible architecture for compliance changes
- Regular compliance audits
- Industry association participation

##### Risk: Product-Market Fit Issues

**Description**: Product may not solve real user problems effectively.

**Impact**: Critical - Business failure

**Probability**: Low-Medium

**Mitigation**:

- Extensive user research before development
- MVP testing and iteration
- User feedback integration
- Regular user interviews
- A/B testing
- Data-driven product decisions

#### 3. Operational Risks

##### Risk: Key Personnel Dependency

**Description**: Loss of key team members (founders, key developers, medical advisors).

**Impact**: High - Knowledge loss, development delays

**Probability**: Low

**Mitigation**:

- Documentation and knowledge sharing
- Team redundancy
- Key person insurance
- Succession planning
- Strong company culture and retention

##### Risk: Supply Chain Issues (Products)

**Description**: Issues with product suppliers, inventory management, or delivery.

**Impact**: Medium - Revenue impact, user dissatisfaction

**Probability**: Medium

**Mitigation**:

- Multiple supplier relationships
- Inventory management systems
- Quality control processes
- Backup suppliers
- Logistics partnerships

##### Risk: Expert Network Management

**Description**: Difficulty in recruiting, retaining, or managing expert consultants.

**Impact**: Medium - Service quality, user satisfaction

**Probability**: Medium

**Mitigation**:

- Competitive compensation
- Clear service standards
- Training and support
- Quality monitoring
- Multiple experts per category
- Expert feedback systems

#### 4. Financial Risks

##### Risk: Insufficient Funding

**Description**: May not secure adequate funding for development and growth.

**Impact**: High - Growth limitations, business sustainability

**Probability**: Medium

**Mitigation**:

- Clear financial projections
- Multiple funding sources
- Bootstrapping where possible
- Revenue generation focus
- Cost optimization
- Investor relationship building

##### Risk: Cash Flow Issues

**Description**: Revenue may not cover operational costs, especially early stage.

**Impact**: Critical - Business continuity

**Probability**: Medium

**Mitigation**:

- Careful financial planning
- Cost management
- Revenue diversification
- Emergency fund
- Funding runway planning

##### Risk: Payment Processing Issues

**Description**: Payment failures, fraud, or chargebacks.

**Impact**: Medium - Revenue loss, user dissatisfaction

**Probability**: Low-Medium

**Mitigation**:

- Reliable payment processors
- Fraud detection systems
- Clear refund policies
- Payment method diversification
- User communication

#### 5. Legal and Compliance Risks

##### Risk: Data Privacy Violations

**Description**: Failure to comply with HIPAA, GDPR, or other data protection regulations.

**Impact**: Critical - Legal penalties, reputation damage

**Probability**: Low

**Mitigation**:

- Strong compliance program
- Regular compliance audits
- Legal counsel
- Employee training
- Privacy by design
- Data protection officer (if required)

##### Risk: Medical Liability Claims

**Description**: Users may claim harm from app recommendations.

**Impact**: Critical - Legal liability, reputation damage

**Probability**: Low

**Mitigation**:

- Clear medical disclaimers
- Terms of service protection
- Professional liability insurance
- Not positioning as medical device
- Expert oversight
- User education

##### Risk: Intellectual Property Disputes

**Description**: Claims of IP infringement or need to protect own IP.

**Impact**: Medium - Legal costs, feature changes

**Probability**: Low

**Mitigation**:

- IP audits
- Patent research
- Trademark registration
- Legal counsel
- Documentation of original work

#### 6. Market Risks

##### Risk: Market Saturation

**Description**: Health app market may become oversaturated.

**Impact**: Medium - Difficulty standing out

**Probability**: Medium

**Mitigation**:

- Strong differentiation
- Niche focus
- Continuous innovation
- Brand building
- Unique value propositions

##### Risk: Economic Downturn

**Description**: Economic recession may reduce consumer spending on health apps.

**Impact**: Medium - Revenue reduction

**Probability**: Low-Medium

**Mitigation**:

- Flexible pricing
- Value demonstration
- Essential service positioning
- Cost optimization
- Diverse revenue streams

### Risk Monitoring and Review

#### Risk Assessment Process

- **Quarterly Risk Reviews**: Assess and update risk register
- **Risk Scoring**: Impact × Probability matrix
- **Risk Owners**: Assign ownership for each risk
- **Mitigation Tracking**: Monitor mitigation effectiveness

#### Risk Escalation

- **Low Risk**: Monitor and manage at team level
- **Medium Risk**: Management attention, regular review
- **High Risk**: Executive attention, active mitigation
- **Critical Risk**: Board-level attention, immediate action

#### 7. Hardware Risks (Vitala Smart Watch & Fitness Band — Section 5.N)

The Vitala first-party wearable line (smart watch and fitness band, with universal compatibility across third-party wearables) introduces a physical-product risk class absent from a software-only model: we now carry inventory, manufacturing dependencies, firmware that ships to users' wrists, and regulated medical-signal sensors (ECG, SpO2). These risks are graded High / Medium / Low and reviewed quarterly alongside the master register (Section 25.2.1).

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| **Supply-chain & manufacturing disruption** — component shortages (sensors, MCUs, batteries), single-CM dependency, lead-time volatility, tariff/customs exposure on imported components, and India-side assembly/QC ramp delays affecting launch and Custom Nutrition Kit (5.O) bundling | Medium-High | High | Dual-source critical components and qualify a backup contract manufacturer; 12–16 week safety-stock buffer on long-lead parts; staged purchase commitments tied to validated demand signals; explore PLI/"Make in India" assembly to reduce import dependency and tariff exposure; contractual lead-time and yield SLAs with the CM |
| **Firmware / OTA update failure** — a bad over-the-air update bricks devices in the field, corrupts sensor calibration, or drains battery, causing mass returns and reputational damage | Low-Medium | High | Staged/canary OTA rollouts (1% -> 10% -> 100%) with automated health-metric gating; mandatory A/B dual-bank firmware with automatic rollback and recovery (anti-brick) partition; pre-release certification on the full SKU/OS matrix; kill-switch to halt a rollout; signed firmware images to prevent tampering |
| **Sensor-accuracy & medical-signal liability (ECG / SpO2)** — inaccurate ECG or SpO2 readings are interpreted as clinical fact, leading to missed/false alarms, user harm claims, and crossing the wellness-vs-medical-device line (see Section 25.2.3) | Medium | Critical | Position ECG/SpO2 as **general-wellness, not diagnostic**; pursue required clearances (e.g., FDA/CDSCO) before any disease-specific claim; on-device confidence scoring with "consult a doctor" escalation on anomalies; documented clinical-validation studies and accuracy thresholds vs. reference devices; explicit disclaimers and product-liability insurance; never auto-trigger medical action on a single reading |
| **Warranty, returns & RMA cost** — DOA units, in-warranty failures, and elevated return rates erode hardware margin and strain reverse-logistics, especially across India Tier 2/3 serviceability | Medium | Medium | Define warranty terms and reserve a warranty-cost provision per unit in COGS; pre-ship QC/burn-in and incoming-inspection sampling; regional RMA/refurbishment hubs and partner service network for India coverage; track DOA/return-rate and field-failure KPIs with supplier charge-back clauses |
| **Inventory & obsolescence** — overstock ties up capital and ages into write-downs as newer SKUs launch; understock causes stockouts and lost bundled-subscription attach | Medium | Medium | Demand-driven, phased production runs gated on pre-orders/engagement signals; SKU rationalization and end-of-life planning; markdown/clearance and trade-in pathways to clear aging stock; align hardware availability with Custom Nutrition Kit (5.O) and subscription attach forecasts to avoid stranded inventory |

#### 8. HealthCoins Loyalty-Liability Risks (Section 5.M)

HealthCoins is a redeemable in-app loyalty currency, which creates an accumulating **deferred liability** on the balance sheet and an attack surface for abuse — risk dynamics distinct from one-off promotions. Awarding and redemption are server-authoritative, and outstanding liability is capped and reviewed quarterly.

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| **Deferred-liability accumulation** — unredeemed HealthCoins build an open-ended obligation that, if unmanaged, distorts margin and creates a balance-sheet overhang and breakage-accounting complexity | Medium | High | Recognize outstanding coins as a deferred liability with a defined unit redemption value; enforce a **maximum-outstanding-liability ceiling** and FIFO expiry on earned coins; model breakage and reconcile redemption rates monthly; cap redemption value as a percentage of any single transaction to bound exposure |
| **Fraud, farming & exploit abuse** — users farm coins via fake accounts, self-referrals, duplicate/synthetic activity logs, or client-side tampering, inflating liability without genuine engagement | Medium-High | Medium | Server-authoritative awarding (never client-trusted) with idempotent, audited earn events; per-user/per-action **earning caps** and velocity limits; device/identity and referral-abuse fingerprinting; anomaly detection on earn/redeem patterns with clawback and account-action policy; tie high-value earns to verified, hard-to-fake actions |
| **Margin erosion from redemption** — aggressive coin discounts against Product Store, Custom Nutrition Kit (5.O), or hardware (5.N) compress already-thin physical-goods margins, especially if redemption concentrates on low-margin SKUs | Medium | Medium | Set redemption value below gross-margin headroom; exclude or rate-limit redemption on thin-margin/loss-leader SKUs; fund coin value primarily from high-margin subscription/digital revenue; per-order redemption caps; monitor coin-driven margin impact as a KPI and re-tune the earn/burn ratio quarterly |

---

## 22. Success Metrics & KPIs

### Metrics Framework

#### Categories of Metrics

1. **User Acquisition Metrics**

   - New user registrations (daily, weekly, monthly)
   - User acquisition cost (CAC)
   - Acquisition channels performance
   - Conversion rate (visitor to signup)
   - Referral rate
   - App store ratings and downloads
2. **User Engagement Metrics**

   - Daily Active Users (DAU)
   - Monthly Active Users (MAU)
   - DAU/MAU ratio (stickiness)
   - Session frequency (sessions per user per week)
   - Session duration (average time in app)
   - Feature adoption rates
   - Food logging frequency
   - Report upload frequency
   - Consultation booking rate
3. **User Retention Metrics**

   - Day 1, 7, 30, 90 retention rates
   - Churn rate (monthly)
   - User lifetime value (LTV)
   - LTV/CAC ratio (target: >3:1)
   - Cohort analysis
   - Time to first value (TTFV)
4. **Health Outcome Metrics**

   - Goal achievement rate (weight loss, gain, maintenance)
   - Average weight change per user
   - Health report improvement rates
   - Deficiency correction rates
   - Blood sugar/cholesterol improvement rates
   - User-reported health improvements
   - Goal completion timeline
5. **Product Usage Metrics**

   - Food scans per user per week
   - Diet plans generated per user
   - Reports uploaded per user
   - AI meal generations per user
   - Dashboard views per user
   - Notification open rates
6. **Monetization Metrics**

   - Subscription conversion rate (free to paid)
   - Average Revenue Per User (ARPU)
   - Monthly Recurring Revenue (MRR)
   - Product purchase rate
   - Average order value (AOV)
   - Product margin per order
   - Consultation booking conversion
   - Revenue by source breakdown
7. **Content & Engagement Metrics**

   - Product recommendation click-through rate
   - Product purchase conversion (from recommendation)
   - Expert consultation satisfaction scores
   - Content consumption (videos, articles)
   - Social feature engagement (challenges, sharing)
8. **Technical Performance Metrics**

   - App crash rate (target: <0.1%)
   - API response time (target: <500ms)
   - Food recognition accuracy rate
   - Report parsing accuracy rate
   - Image upload success rate
   - Payment success rate
9. **Customer Satisfaction Metrics**

   - Net Promoter Score (NPS)
   - Customer Satisfaction Score (CSAT)
   - App store rating (target: >4.5)
   - Support ticket volume
   - Support resolution time
   - User feedback sentiment analysis

### Key Performance Indicators (KPIs)

#### Primary KPIs (North Star Metrics)

**Health Impact KPI**

- **Goal Achievement Rate**: % of users who achieve their primary health goal within timeline
- **Target**: 60%+ goal achievement rate

**User Engagement KPI**

- **Weekly Active Food Loggers**: % of users who log food at least 3 times per week
- **Target**: 70%+ of active users

**Business Health KPI**

- **LTV/CAC Ratio**: Lifetime value to customer acquisition cost
- **Target**: >3:1

#### Secondary KPIs

**Product Metrics**

- Food recognition accuracy: tiered — >90% single clear items, ~70% mixed/gravy dishes — reported with confidence calibration
- Report parsing accuracy: >90%
- App performance: <2s load time
- Uptime: >99.5%

**Business Metrics**

- Subscription conversion: >10% (free to paid)
- Product purchase rate: >25% of users
- Monthly churn rate: <5%
- Customer support satisfaction: >85%

**Engagement Metrics**

- Daily active users: >40% of MAU
- Average sessions per week: >5
- Feature adoption: >50% for core features

### Measurement Framework

#### Data Collection

- **Analytics Platform**: Google Analytics, Mixpanel, Amplitude
- **Event Tracking**: All user actions tracked as events
- **User Surveys**: Regular NPS and satisfaction surveys
- **A/B Testing**: Feature testing framework
- **Health Data**: Anonymized aggregate health outcomes

#### Reporting Cadence

- **Daily**: Core metrics dashboard (DAU, revenue, crashes)
- **Weekly**: Engagement metrics, feature usage
- **Monthly**: Comprehensive metrics review, cohort analysis
- **Quarterly**: Business review, goal setting, strategy adjustment

#### Dashboard Structure

- **Executive Dashboard**: High-level KPIs, revenue, user growth
- **Product Dashboard**: Feature usage, engagement, retention
- **Health Dashboard**: Health outcomes, goal achievement
- **Business Dashboard**: Revenue, CAC, LTV, margins
- **Operational Dashboard**: Technical performance, support metrics

### Success Criteria

#### Year 1 Success Criteria

- **User Base**: 50,000+ active users
- **Retention**: 40%+ Month 1 retention, 25%+ Month 3 retention
- **Revenue**: $5M+ annual revenue
- **Health Impact**: 60%+ goal achievement rate
- **User Satisfaction**: 4.5+ app store rating, NPS >40

#### Year 2 Success Criteria

- **User Base**: 200,000+ active users
- **Retention**: 45%+ Month 1 retention, 30%+ Month 3 retention
- **Revenue**: $20M+ annual revenue
- **Health Impact**: 65%+ goal achievement rate
- **Market Position**: Top 3 in health & nutrition app category

### Continuous Improvement

- Regular metric review meetings
- Data-driven decision making
- A/B testing for feature optimization
- User feedback integration
- Competitive benchmarking

#### NEW-Feature KPI Pillars (HealthCoins, Devices, Custom Kit, AI Engagement)

These KPI blocks extend the Section 22 framework to the new feature lines. They are reported in the **Business** and **Product** dashboards above; feature-local instrumentation detail lives in the respective §5 subsections, while the targets and review thresholds below are the company-level commitments tied to the LTV:CAC ≥ 3:1 north star and the §25 market sizing.

##### HealthCoins Loyalty Economy KPIs

| KPI | Definition | Target / Healthy Band | Cadence |
|---|---|---|---|
| **Earn rate** | Mean HC earned per active user per week | 8–15 HC/wk; flag if <5 (weak loop) or >25 (over-issuance) | Weekly |
| **Redemption rate** | % of issued coins redeemed before expiry | 55–70% (drives store conversion without eroding margin) | Monthly |
| **% orders using coins** | Share of Product Store orders applying HC at checkout | ≥ 35% within 6 months of launch | Weekly |
| **Breakage %** | Issued coins that expire unspent | 25–40% (funds the program; alert if <15% margin risk, >55% broken value) | Monthly |
| **Outstanding liability** | ₹/$ value of unredeemed coins on balance sheet, net of expected breakage | Held < 2% of trailing-12-mo Product Store GMV | Monthly (with finance) |
| **Fraud loss rate** | Clawed-back / blocked coin value as % of issued coins | < 1.5%, with fraud-queue false-positive rate < 5% | Weekly |

- **Guardrail metric:** cost per redeemed coin must stay below the Product Store gross-margin floor; any week breaching it auto-escalates to the loyalty owner.
- **India lens:** redemption-rate and attach targets are tracked separately for INR wallets vs. international, since price sensitivity and the ~INR 201B supplement market shape coin-to-purchase conversion differently.

##### Vitala Devices & Wearable Connectivity KPIs

| KPI | Definition | Target | Cadence |
|---|---|---|---|
| **Attach rate** | % of paid subscribers who purchase a Vitala watch/band | ≥ 8% Y1, ≥ 15% Y2 | Monthly |
| **% users with connected wearable** | Active users with any synced wearable (Vitala or third-party — Apple Watch, Fitbit, Wear OS, Mi/Noise/boAt) | ≥ 45% of active users | Weekly |
| **Sync uptime** | Successful background sync sessions / attempted, across device types | ≥ 99.0% | Daily |
| **Sync freshness** | Median lag from on-device capture to dashboard availability | < 15 min for all-day metrics | Weekly |
| **Activity-goal completion** | % of wearable-connected users hitting their daily activity goal (steps/active-minutes) | ≥ 50% of connected users on a given day | Weekly |

- **Compatibility coverage:** track the count and share of distinct third-party device models actively syncing; universal compatibility is a product promise, so a rising long-tail of supported models is a leading indicator.
- **Hardware halo:** measure D90 retention and ARPU uplift of wearable-connected cohorts vs. matched non-connected cohorts to validate the India digital-fitness (~$4.12B, 2025) hardware-to-engagement thesis.

##### Custom Nutrition Kit Subscription KPIs

| KPI | Definition | Target | Cadence |
|---|---|---|---|
| **Kit conversion** | % of eligible users (post-report / post-plan) who start a Custom Kit subscription | ≥ 6% Y1, ≥ 12% Y2 | Monthly |
| **Subscription retention** | Active Kit subscribers retained at M3 / M6 / M12 | M3 ≥ 65%, M6 ≥ 50%, M12 ≥ 38% | Monthly cohort |
| **Kit MRR** | Monthly recurring revenue from active Kit subscriptions | Tracked toward Kit share ≥ 25% of total MRR by Y2 | Monthly |
| **Re-test rate** | % of subscribers who complete a follow-up health test driving kit re-formulation | ≥ 40% per renewal cycle | Quarterly |
| **Kit churn** | Monthly subscription cancellation rate | < 6% | Monthly |
| **Net revenue retention (Kit)** | Expansion (upsell/larger kit) − contraction − churn, on the Kit base | ≥ 100% | Quarterly |

- **Outcome linkage:** correlate re-test results (deficiency correction) with retention; demonstrable improvement is the primary retention lever and the differentiator against the AI-personalized-nutrition field (~$2.0–2.1B @ ~28% CAGR).
- **Unit economics:** Kit subscriber LTV must clear the LTV:CAC ≥ 3:1 bar and exceed the Health & Fitness payer LTV median (~$16.44) by a wide margin, given physical-goods COGS and fulfillment.

##### AI Engagement KPIs (Diet Plan Generator, Daily Summary, Meal Assistant)

| KPI | Definition | Target | Cadence |
|---|---|---|---|
| **AI-plan adherence** | % of plan-days where logged intake matches the generated plan within tolerance | ≥ 55% of active plan-holders | Weekly |
| **Next-Day adaptation uptake** | % of users who accept/keep the next-day adaptive plan adjustments | ≥ 70% acceptance | Weekly |
| **Daily-summary open rate** | % of delivered Daily AI Summaries opened | ≥ 45% | Daily |
| **Daily-summary action rate** | % of opened summaries that lead to an in-app action (log, swap, reorder) | ≥ 20% | Weekly |
| **Meal-assistant logs/user** | Mean conversational meal logs per active user per week | ≥ 4/wk | Weekly |
| **Clarification-flow completion** | % of started smart-clarification dialogs completed (not abandoned) | ≥ 80% | Weekly |
| **Veg/Non-Veg classification accuracy** | % of items correctly auto-classified (validated vs. user correction rate) | ≥ 97%; user-correction rate < 3% | Monthly |

- **Adherence as north star for AI:** AI-plan adherence is the engagement metric most predictive of the §22 Goal Achievement Rate (target 60%+); it is reported on the Health Dashboard alongside outcomes.
- **Assistant quality guardrail:** track misclassification escalations and clarification-flow abandonment as inverse quality signals; a rising abandonment rate gates further proactive-prompt expansion.

---

## 23. MVP & Roadmap

### MVP (Minimum Viable Product) Scope

#### Core MVP Features (Phase 1 - Launch Ready)

**1. User Onboarding & Profile**

- Basic registration (email/phone)
- Health profile setup (age, gender, height, weight, activity level)
- Goal setting (weight loss/gain/maintenance)
- BMR/TDEE calculation

**2. Food Logging**

- Manual food entry
- Basic food database (500+ common foods)
- Daily calorie tracking
- Basic macro tracking (protein, carbs, fats)
- Simple dashboard with daily progress

**3. Basic Diet Plans**

- 3-5 pre-built diet plan templates
- Goal-based plan selection
- Weekly meal suggestions
- Basic shopping list generation

**4. Health Report Upload**

- PDF upload functionality
- Manual report entry (key health metrics)
- Basic health metric tracking (weight, blood sugar, cholesterol)
- Simple trend visualization

**5. Basic Product Store**

- Product catalog (20-30 core products)
- Shopping cart and checkout
- Payment integration
- Basic product information

**6. Expert Consultation Booking**

- Expert profiles
- Basic booking system
- Video call integration
- Consultation scheduling

**7. User Dashboard**

- Daily nutrition summary
- Progress tracking (weight)
- Goal progress indicator
- Basic notifications

#### MVP Technical Requirements

- Mobile app (iOS and Android via Flutter)
- Backend API (Django/Node.js)
- PostgreSQL database
- Cloud storage (S3/GCS) for files
- Payment gateway integration
- Basic authentication (JWT)
- Push notifications (FCM)

#### MVP Exclusions (Post-MVP)

- AI food recognition (start with manual entry)
- Advanced AI report analysis (start with manual tracking)
- Social features
- Advanced analytics
- Family profiles
- Complex meal generation

### Development Roadmap

#### Phase 1: MVP Development (Months 1-4)

**Month 1: Foundation**

- Project setup and architecture
- Database design and implementation
- User authentication system
- Basic API endpoints
- Mobile app setup and navigation

**Month 2: Core Features**

- User profile and onboarding
- Food logging and database
- Basic diet plan system
- Daily tracking dashboard

**Month 3: Additional Features**

- Health report upload and tracking
- Product store (basic catalog)
- Expert booking system
- Payment integration

**Month 4: Testing & Launch Prep**

- Internal testing
- Beta testing with limited users
- Bug fixes and refinements
- App store submissions
- Launch preparation

**Phase 1 Deliverables**

- Functional mobile app (iOS & Android)
- Basic backend API
- Admin panel (basic)
- Launch-ready product

---

#### Phase 2: Enhancement & AI Integration (Months 5-8)

**Month 5: AI Food Recognition**

- Food recognition AI model development
- Image upload and processing
- Integration with food database
- Accuracy testing and improvement

**Month 6: Advanced Health Analysis**

- OCR integration for report parsing
- Health report AI analysis
- Risk detection algorithms
- Recommendation engine

**Month 7: Advanced Features**

- Personalized diet plan generation
- AI meal generation
- Advanced analytics dashboard
- Product recommendation algorithm

**Month 8: Refinement & Scaling**

- Performance optimization
- Scalability improvements
- User feedback integration
- Feature refinements

**Phase 2 Deliverables**

- AI-powered food recognition
- Automated health report analysis
- Advanced personalization
- Improved user experience

---

#### Phase 3: Growth & Expansion (Months 9-12)

**Month 9: Social Features**

- User profiles and sharing
- Community challenges
- Social connections
- Leaderboards

**Month 10: Advanced Tools**

- Barcode scanning
- Restaurant integration
- Meal prep planning
- Advanced nutrition tracking (micronutrients)

**Month 11: Family & Multi-User**

- Family profile management
- Children's nutrition tracking
- Family health dashboard
- Shared meal planning

**Month 12: Platform Expansion**

- Web application (optional)
- API for third-party integrations
- Corporate wellness features
- Partnership integrations

**Phase 3 Deliverables**

- Full-featured platform
- Social engagement features
- Family support
- Expanded market reach

---

#### Phase 4: Advanced Features & Scale (Months 13-18)

**Advanced AI Features**

- Predictive health analytics
- Disease risk prediction
- Advanced deficiency detection
- Personalized supplement recommendations

**Integration Expansions**

- Wearable device integrations (fitness trackers, smartwatches)
- Continuous glucose monitoring (CGM) integration
- Smart scale integration
- Kitchen device integrations

**Enterprise Features**

- Corporate wellness platform
- Healthcare provider integrations
- Insurance integrations
- B2B API offerings

**Market Expansion**

- Multi-language support
- Regional customization
- International payment methods
- Local partnerships

---

#### Phase 5: Innovation & Future (Months 19-24)

**Innovation Features**

- DNA-based diet recommendations
- Personalized supplement creation
- Advanced meal generation (recipe creation)
- Smart kitchen integration

**Advanced Health**

- Predictive disease prevention
- Long-term health projections
- Personalized longevity plans
- Advanced biomarker tracking

**Platform Evolution**

- White-label solutions
- Healthcare provider partnerships
- Research collaborations
- Data insights platform

### Feature Prioritization Framework

#### Priority Levels

**P0 (Critical - MVP)**

- User authentication and profile
- Food logging and tracking
- Basic diet plans
- Payment and checkout
- Core mobile app functionality

**P1 (High Priority - Phase 2)**

- AI food recognition
- Health report analysis
- Personalized recommendations
- Advanced dashboard

**P2 (Medium Priority - Phase 3)**

- Social features
- Family profiles
- Advanced tools (barcode, restaurant)
- Enhanced analytics

**P3 (Low Priority - Phase 4+)**

- DNA-based recommendations
- Wearable integrations
- Enterprise features
- Advanced innovations

#### Prioritization Criteria

1. **User Value**: How much value does this provide to users?
2. **Business Impact**: How does this drive revenue/growth?
3. **Technical Feasibility**: Can we build this with current resources?
4. **Market Demand**: Is there strong user demand for this?
5. **Competitive Advantage**: Does this differentiate us?

### Release Strategy

#### Release Types

**Major Releases** (Quarterly)

- Significant new features
- Major improvements
- Marketing campaigns
- App store feature highlights

**Minor Releases** (Monthly)

- New features
- Improvements
- Bug fixes
- Performance enhancements

**Patch Releases** (As needed)

- Critical bug fixes
- Security updates
- Emergency fixes

#### Beta Testing Program

- **Closed Beta**: Internal team and selected users
- **Open Beta**: Public beta with limited features
- **A/B Testing**: Feature variations for optimization
- **Staged Rollout**: Gradual release to user base

### Success Metrics for Each Phase

**Phase 1 (MVP)**

- Launch with 1,000+ beta users
- App store approval
- Basic functionality working
- Zero critical bugs

**Phase 2 (AI Integration)**

- 10,000+ active users
- Food recognition accuracy >80%
- Report analysis adoption >30%
- Positive user feedback

**Phase 3 (Growth)**

- 50,000+ active users
- 10%+ subscription conversion
- Social feature engagement >40%
- Strong retention rates

**Phase 4 (Scale)**

- 200,000+ active users
- Multiple revenue streams active
- Enterprise partnerships
- Market leadership position

**Phase 5 (Innovation)**

- 500,000+ active users
- Innovative features launched
- Research collaborations
- Industry recognition

#### Roadmap Placement of New Features

The features introduced in §5.A, §5.C, §5.D, §5.H, §5.M, §5.N, and §5.O are sequenced below against the existing phase model. Software-side features front-load into the early phases (overlapping Phase 1-2) because they amplify retention and the LTV:CAC ≥ 3:1 target; the **Vitala** hardware runs as a parallel, gated **HARDWARE track** with its own long-lead milestones (industrial design, manufacturing, certification) that must clear before any device launch.

| Feature | Phase | Dependencies / Notes |
| --- | --- | --- |
| **Veg / Non-Veg Classification (§5.A)** | Early — Phase 1 (MVP) | Foundational profile attribute; must ship at onboarding because it propagates into diet plans, scanner results, the Custom Kit, and store filtering. No upstream dependency. INDIA-critical for trust. |
| **HealthCoins Loyalty Currency (§5.M)** | Early — Phase 1→2 | Earn/burn ledger and wallet shipped early to seed habit loops and offset CAC. Initial earn rules tie to logging streaks and report uploads; burn surface expands as store (§14) and Custom Kit mature. |
| **Conversational Meal Assistant + Smart Clarification (§5.C)** | Early — Phase 2 | Layers on AI Food Scanner and the clarification/confidence flow. Drives daily active logging that feeds plan adaptation and the Daily Summary. |
| **Daily AI Summary (§5.H)** | Early — Phase 2 | Depends on a populated logging stream (scanner + conversational logging) and profile goals. Becomes the primary daily-retention and push-notification surface. |
| **AI Diet Plan Generator + Next-Day Adaptive (§5.D)** | Early — Phase 2 | Requires Veg/Non-Veg attribute, logging history, and goal/BMR-TDEE data. Adaptive loop consumes the prior day's intake + Daily Summary to regenerate the next day's plan. |
| **Custom Nutrition Kit Subscription (§5.O)** | Mid — Phase 3 | Gated on **report analysis maturity** (deficiency/biomarker detection from Phase 2 health-report AI) so kit composition is evidence-based. Anchors recurring revenue (taps INR 201B India supplements market); priced and bundled with HealthCoins burn. |
| **Vitala Smart Watch + Fitness Band — Hardware (§5.N)** | HARDWARE track — gated, launches Phase 4 | Parallel long-lead workstream: (1) industrial/PCB design and firmware, (2) manufacturing & supply chain (NPI, tooling, contract manufacturer), (3) certification (BIS for India, FCC/CE, and any regulatory clearance for health sensors) — all completed **before** device launch. App-side telemetry ingestion built ahead of GA. |
| **Universal Third-Party Wearable Compatibility (§5.N)** | Early/Mid — ships ahead of Vitala (Phase 2→3) | Integrations with existing smartwatches, fitness trackers, CGM, and smart scales ship well before first-party hardware, so the data/health-graph layer is proven on third-party devices first and Vitala plugs into an existing pipeline. |

**Supersession note:** Wearable device, CGM, and smart-scale integrations are now treated as **CORE** roadmap items (third-party compatibility in Phase 2-3; first-party Vitala via the gated hardware track) and **supersede** their prior placement as Phase 4 "Integration Expansions" (§23) and §24 future enhancements — those earlier listings are no longer the governing plan.

---

## 24. Future Enhancements

> **Reconciliation note:** Several items once listed here as "future" are now **core, shipping features** — wearables, CGM, smart scale, and BP-cuff integration are specified in **Section 5.N**, the HealthCoins loyalty currency in **Section 5.M**, and the Custom Nutrition Kit in **Section 5.O**. Where entries below mention these, they refer to *further expansion* beyond the now-core baseline (see the roadmap reconciliation in Section 23).

### Short-Term Enhancements (6-12 Months)

#### 1. Enhanced AI Capabilities

- **Improved Food Recognition**

  - Higher accuracy (>90%)
  - Better portion size estimation
  - Support for more cuisines and regional foods
  - Real-time recognition (video scanning)
- **Advanced Report Analysis**

  - Multi-report correlation analysis
  - Predictive health modeling
  - Trend predictions
  - Comparative analysis with population data

#### 2. Integration Expansions

- **Wearable Devices**

  - Fitbit integration
  - Apple Watch integration
  - Garmin integration
  - Continuous health monitoring
- **Health Apps**

  - MyFitnessPal data import
  - Integration with other nutrition apps
  - Electronic health record (EHR) integration
  - Lab result API integrations
- **Smart Devices**

  - Smart scale integration (weight, body fat, muscle mass)
  - Blood pressure monitor integration
  - Continuous glucose monitor (CGM) integration
  - Smart fridge integration

#### 3. User Experience Enhancements

- **Voice Commands**

  - Voice-activated food logging
  - Voice-based navigation
  - Voice report reading
- **Offline Mode**

  - Complete offline functionality
  - Sync when online
  - Offline food database
- **Accessibility Improvements**

  - Screen reader optimization
  - High contrast mode
  - Larger text options
  - One-handed mode

#### 4. Social & Community

- **Enhanced Social Features**

  - Friend connections and sharing
  - Group challenges
  - Community support groups
  - Success story sharing
- **Gamification**

  - Achievement badges
  - Level system
  - Streak rewards
  - Challenges and competitions

---

### Medium-Term Enhancements (12-24 Months)

#### 1. Personalized Medicine Integration

**DNA-Based Recommendations**

- Genetic testing integration
- DNA-based diet optimization
- Nutrient metabolism insights
- Disease risk based on genetics
- Personalized supplement formulation

**Nutrigenomics**

- How genes affect nutrition response
- Personalized macro ratios based on genetics
- Food intolerance predictions
- Optimal meal timing based on genetics

#### 2. Advanced Health Monitoring

**Continuous Monitoring**

- Continuous glucose monitoring (CGM) integration
- Real-time blood sugar tracking
- Meal impact on glucose
- Personalized meal timing recommendations

**Biomarker Tracking**

- Advanced biomarker monitoring
- Hormone level tracking
- Inflammation markers
- Comprehensive health score

**Predictive Health Analytics**

- Disease risk prediction models
- Early warning systems
- Preventive intervention recommendations
- Long-term health projections

#### 3. Smart Kitchen Integration

**Smart Appliances**

- Smart fridge integration (inventory tracking)
- Smart oven integration (cooking instructions)
- Smart scale integration (automatic logging)
- Recipe display on smart screens

**Meal Prep Automation**

- Automated meal prep scheduling
- Shopping list generation with delivery integration
- Cooking instruction integration
- Batch cooking optimization

#### 4. Advanced Personalization

**Behavioral Analysis**

- Eating pattern recognition
- Habit formation tracking
- Behavioral intervention suggestions
- Personalized motivation strategies

**Context-Aware Recommendations**

- Location-based suggestions (restaurants nearby)
- Time-based recommendations (meal timing)
- Activity-based adjustments (pre/post workout)
- Mood-based food suggestions

#### 5. Healthcare Provider Integration

**Clinical Integration**

- Healthcare provider portal
- Patient data sharing (with consent)
- Doctor recommendations integration
- Treatment plan alignment

**Telemedicine Integration**

- Built-in telemedicine platform
- Doctor consultations via app
- Prescription management
- Medication tracking and reminders

---

### Long-Term Vision (2-5 Years)

#### 1. AI & Machine Learning Evolution

**Advanced AI Models**

- GPT-style nutrition coaching
- Conversational AI nutritionist
- Predictive meal planning
- Self-learning recommendation engine

**Federated Learning**

- Privacy-preserving model training
- Improved accuracy through distributed learning
- User data privacy while improving models

#### 2. Comprehensive Health Ecosystem

**Complete Health Platform**

- Mental health integration
- Sleep optimization
- Stress management
- Fitness integration
- Comprehensive wellness tracking

**Preventive Medicine Focus**

- Disease prevention algorithms
- Longevity optimization
- Anti-aging nutrition
- Life-stage health management

#### 3. Research & Development

**Clinical Research**

- User data insights (anonymized)
- Nutrition research collaborations
- Health outcome studies
- Evidence-based feature development

**Academic Partnerships**

- University research collaborations
- Clinical trial participation
- Scientific publication contributions
- Medical advisory board

#### 4. Global Expansion

**International Markets**

- Multi-language support (10+ languages)
- Regional cuisine databases
- Local health metric standards
- Cultural dietary adaptations

**Localization**

- Regional payment methods
- Local product catalog
- Regional expert networks
- Local lab partnerships
- Regulatory compliance per region

#### 5. Innovative Technologies

**AR/VR Integration**

- Augmented reality food scanning
- Virtual nutrition coaching
- 3D meal visualization
- Immersive health education

**Blockchain & Data Ownership**

- User data ownership via blockchain
- Secure health data sharing
- Transparent supplement sourcing
- Smart contracts for subscriptions

**IoT Integration**

- Internet of Things device ecosystem
- Automated health data collection
- Smart home integration
- Seamless health monitoring

#### 6. Business Model Evolution

**Platform Ecosystem**

- Third-party developer API
- App marketplace for health tools
- White-label solutions
- B2B enterprise offerings

**Healthcare Partnerships**

- Insurance company partnerships
- Hospital system integrations
- Pharmacy partnerships
- Healthcare provider networks

**Research & Data Insights**

- Anonymized health insights platform
- Population health analytics
- Research data licensing
- Public health contributions

---

### Innovation Roadmap

#### Year 1: Foundation & Core Features

- MVP launch
- AI food recognition
- Health report analysis
- Basic personalization

#### Year 2: Intelligence & Integration

- Advanced AI recommendations
- Wearable integrations
- Social features
- Enhanced analytics

#### Year 3: Personalization & Prevention

- DNA-based recommendations
- Predictive health analytics
- Advanced personalization
- Preventive medicine focus

#### Year 4: Ecosystem & Scale

- Complete health platform
- Healthcare provider integration
- Global expansion
- Platform ecosystem

#### Year 5: Innovation & Leadership

- Cutting-edge AI
- Research leadership
- Industry standards
- Market leadership

---

### Technology Trends to Watch

**Emerging Technologies**

- Quantum computing for complex health calculations
- Advanced AI models (GPT-4+, specialized nutrition models)
- Edge computing for faster on-device processing
- 5G for real-time health monitoring
- Biometric sensors (wearable expansion)

**Health Tech Trends**

- Continuous health monitoring
- Preventive medicine focus
- Personalized medicine growth
- Digital therapeutics
- Health data interoperability

**User Behavior Trends**

- Increased health consciousness
- Demand for convenience
- Preference for personalized solutions
- Trust in AI recommendations
- Social health engagement

---

## 25. Market Analysis, Risk Management, Marketing & Growth Strategy (Researched)

This section is a researched market, risk, marketing, and growth deep-dive that complements the Business Strategy/GTM (Section 19), Competitive Analysis (Section 20), Risk Analysis (Section 21), and KPIs (Section 22) by grounding each in current, web-cited evidence. All figures are drawn from June 2026 web research; where independent research firms disagree, we present the range rather than a single point estimate, and money is given in USD with INR where the source provides it. Together the four subsections quantify the opportunity (25.1), set out our risk register and mitigations (25.2), define how we acquire users efficiently (25.3), and detail the engine that compounds this into durable revenue (25.4).

### 25.1 Market Analysis

This subsection quantifies the global and India-specific opportunity that our AI Health & Nutrition app addresses, and ties those market signals directly to our product positioning (AI food scan, personalized plans, a curated Product Store, and the HealthCoins loyalty program in Section 5.M). Our app sits at the intersection of four overlapping and fast-growing markets: broad wellness apps, fitness apps, diet & nutrition apps, and the emerging AI-personalized-nutrition category.

#### 25.1.1 Global Opportunity

Headline sizing varies materially by research firm and scope, so we treat these as directional ranges rather than precise totals.

- **Wellness apps (broad category).** Estimated at roughly **USD 14.71B in 2026**, growing at a **CAGR of ~15.1% (2026–2033)**. Across firms, estimates vary widely (**USD 4.4B–14.7B**) depending on how "wellness" is scoped. A separate projection puts the category at a **17.7% CAGR, reaching ~USD 21.96B by 2035**. ([Coherent Market Insights](https://www.coherentmarketinsights.com/industry-reports/wellness-apps-market), [Global Growth Insights](https://www.globalgrowthinsights.com/market-reports/wellness-app-market-123561))
- **Fitness apps.** Approximately **USD 14.62B in 2026**, growing at a **CAGR of ~13.5% (2026–2034)**. ([Polaris Market Research](https://www.polarismarketresearch.com/industry-analysis/fitness-app-market))
- **Diet & nutrition apps (our core category).** Approximately **USD 6.94B in 2026**, projected to reach **~USD 27.73B by 2035** at a **CAGR of 16.64%** — roughly a 4x expansion over the period. ([Towards Healthcare](https://www.towardshealthcare.com/insights/diet-and-nutrition-apps-market-sizing))
- **AI in personalized nutrition (our differentiated wedge).** The smallest but fastest-growing segment: approximately **USD 2.01–2.12B in 2026**, growing at a **CAGR of ~28.15%** — nearly double the growth rate of the broader nutrition-app category. ([The Business Research Company](https://www.thebusinessresearchcompany.com/report/artificial-intelligence-ai-in-personalized-nutrition-global-market-report))

##### The AI-personalization trend

AI is moving from differentiator to table stakes: **over 50% of diet/nutrition apps were expected to include AI-driven features by 2025**. ([Market.us](https://media.market.us/diet-and-nutrition-apps-statistics/)) This validates our core thesis — AI food scanning and personalized planning are the direction of travel for the category — while also signaling that *quality and depth* of personalization (not the mere presence of AI) will be the competitive battleground going forward.

#### 25.1.2 India Market

India is our strategic focus market, combining a large and rapidly digitizing user base with double-digit category growth.

- **Digital Fitness & Well-Being (India).** Revenue of approximately **US$4.12B in 2025**, growing at a **CAGR of 12.93% (2025–2029)** to reach **~US$6.70B by 2029**. User penetration is expanding from **10.10% in 2025 to 12.28% by 2029** — meaning the addressable user pool is still early and growing. ([Statista](https://www.statista.com/outlook/hmo/digital-health/digital-fitness-well-being/india))
- **India fitness app market (sizing varies).** One estimate puts it at **~USD 463.2M in 2024**, growing to **~USD 1,164.8M by 2030 at a 16.4% CAGR**. A second estimate cites **Rs 3,881.65 cr (~US$436M) in 2024**, reaching **US$2.45B by 2033 at a 19.47% CAGR**. Estimates vary, but both point to mid-to-high-teens compounding growth. ([IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india))
- **Smartphone base.** India's smartphone user base now exceeds **700 million**, providing the distribution substrate for health-tech adoption — particularly relevant to our mobile-first, AI-scan-driven product. ([IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india))
- **Segment shares.** Exercise/weight-loss apps hold approximately **62% share** of the India fitness-app market, while **activity tracking is the fastest-growing segment**, driven by wearable integration. ([IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india))

#### 25.1.3 Adjacent Product Store Opportunity

Beyond apps, India's nutraceutical and dietary-supplement market is a large, fast-growing, and increasingly online-distributed category — the demand pool that underpins our curated Product Store revenue (Section 5).

- **India nutraceutical market.** Approximately **USD 38.77B in 2025**, growing to **~USD 42.72B in 2026**, representing **~10.3% growth**. ([Foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/))
- **India dietary supplements.** Approximately **INR 201.46B in 2025**, growing at a **CAGR of 12.31% (2026–2034)**; vitamins/minerals account for the largest share at **~38%**. ([IMARC Group](https://www.imarcgroup.com/india-dietary-supplements-market))
- **The online shift.** The **online channel could exceed 30% of total supplement sales by 2026** — a structural tailwind for a digitally native, AI-recommendation-driven store like ours. ([Foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/))

#### 25.1.4 Compact Market-Size Reference Table

| Market                       | Geography | 2026 Size (USD)             | CAGR                | Forecast / Notes                                    | Source                           |
| ---------------------------- | --------- | --------------------------- | ------------------- | --------------------------------------------------- | -------------------------------- |
| Wellness apps                | Global    | ~14.71B (range 4.4B–14.7B) | ~15.1% (2026–2033) | Alt. view: 17.7% CAGR to ~21.96B by 2035            | Coherent; Global Growth Insights |
| Fitness apps                 | Global    | ~14.62B                     | ~13.5% (2026–2034) | —                                                  | Polaris                          |
| Diet & nutrition apps        | Global    | ~6.94B                      | 16.64%              | ~27.73B by 2035                                     | Towards Healthcare               |
| AI in personalized nutrition | Global    | ~2.01–2.12B                | ~28.15%             | Fastest-growing segment                             | TBRC                             |
| Digital Fitness & Well-Being | India     | ~4.12B (2025)               | 12.93% (2025–2029) | ~6.70B by 2029; penetration 10.10%→12.28%          | Statista                         |
| Fitness apps                 | India     | ~463.2M / ~436M (2024)      | 16.4% / 19.47%      | ~1,164.8M by 2030 / ~2.45B by 2033 (estimates vary) | IBEF                             |
| Nutraceuticals               | India     | ~42.72B (2026)              | ~10.3%              | ~38.77B in 2025                                     | Foodsure                         |
| Dietary supplements          | India     | ~INR 201.46B (2025)         | 12.31% (2026–2034) | Vitamins/minerals ~38% share                        | IMARC                            |

#### 25.1.5 Why Now / Tailwinds

- **AI is becoming standard in nutrition apps** (>50% adding AI features by 2025), and the AI-personalized-nutrition segment is compounding at **~28% CAGR** — the fastest of any segment we touch.
- **India's digital base is deep and still under-penetrated**: a **700M+ smartphone** base with Digital Fitness & Well-Being penetration of only **~10–12%**, leaving substantial headroom.
- **Double-digit category growth in India** across fitness apps (**~16–19% CAGR**), nutraceuticals (**~10.3%**), and dietary supplements (**12.31% CAGR**).
- **A structural channel shift to online** for supplements (**>30% of sales by 2026**), favoring a digitally native, AI-recommendation-led store.
- **Wearable-driven activity tracking is the fastest-growing India fitness segment**, aligning with integrations that feed richer personalization.

#### 25.1.6 What This Means for Us

We are positioned at the convergence of the four markets above, and our differentiation maps directly onto where growth is concentrated. The broad nutrition-app market (**~USD 6.94B in 2026, 16.64% CAGR**) is our base category, but our **AI food scan and personalized plans** plug us into the **~28% CAGR** AI-personalized-nutrition wedge — the highest-growth, highest-differentiation slice — at a moment when AI is shifting from novelty to expectation (>50% of apps adopting it). In India specifically, an under-penetrated **700M+ smartphone** base and double-digit category growth give us a large, early-stage addressable market, while the **>30% online shift in supplements** turns our **curated Product Store** from an add-on into a structurally tailwinded revenue line rather than a bet against retail. Finally, **HealthCoins** is designed to convert this growth-rich but churn-prone category (addressed in Section 21) into durable engagement, rewarding the repeat behaviors — daily scans, plan adherence, store purchases — that compound across every one of the markets sized above. In short: we are selling the fastest-growing capability (AI personalization), into the largest under-penetrated geography (India), across both software (subscriptions/consults) and physical-product (Store) demand pools that are themselves shifting online.

### 25.2 Business Risk Management & Mitigation

This subsection sets out the structured approach we apply to identifying, quantifying, and containing the principal risks facing the platform across regulatory, AI/medical-safety, commercial, and operational domains. Our risk philosophy follows a continuous four-stage loop: **identify** the risk and its root cause, **assess** its likelihood and impact, **mitigate** through preventive and corrective controls, and **monitor** with leading indicators so that mitigations are tested and re-tuned over time. Because we operate globally with a strong India focus, our register treats cross-jurisdictional data-privacy obligations and India-specific market dynamics (Tier 2/3 acquisition, the HealthCoins program in Section 5.M) as first-class concerns rather than afterthoughts.

The register below is the master view; the highest-priority mitigations are then expanded into dedicated prose subsections. Likelihood and Impact are graded High / Medium / Low on current evidence; ratings are reviewed quarterly against the KPIs in Section 22.

#### 25.2.1 Risk Register

| Risk                                                                                                                                                                                                                                                                          | Category                  | Likelihood | Impact | Mitigation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | ---------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Non-compliance with HIPAA (US), GDPR (EU), and India's DPDP Act 2023 — including data-localization, informed consent, breach reporting, and DPO requirements; penalties up to**₹250 crore** under DPDP, with substantive provisions effective **~May 13, 2027** | Regulatory / Data Privacy | High       | High   | Cross-jurisdiction compliance program: data minimization, role-based access, AES-256 encryption, India data localization, appointed DPO, documented breach response, defined retention (medical records often 7 years), product-liability insurance, and continuous regulatory monitoring with legal counsel ([dhweberman](https://www.dhweberman.com/post/navigating-data-privacy-laws-for-health-tech-startups), [ricago](https://www.ricago.com/blog/legal-guidelines-for-digital-health-and-telemedicine-under-the-dpdpa), [truecopy](https://truecopy.in/blog/dpdp-act-2023-guide-for-the-healthcare-industry/))        |
| AI / medical liability and misinformation — crossing the "wellness vs. medical device" line via disease-specific or "medical-grade" claims; inaccurate AI outputs (e.g., food-scan errors) presented as clinical advice                                                      | AI / Medical Safety       | Medium     | High   | Stay firmly in general-wellness/low-risk use; clear medical disclaimers and "not a substitute for professional advice" messaging; confidence scores and accuracy thresholds on AI outputs; human-expert review; escalation of critical findings to doctors; conservative claims ([Hogan Lovells](https://www.hoganlovells.com/en/publications/ai-wellness-or-regulated-medical-device-a-lawyers-guide-to-navigating-fda-rulesand-what-could), [HealthExec](https://healthexec.com/topics/healthcare-management/healthcare-policy/fda-ai-powered-medical-devices-simply-providing-information-are-not-subject-regulation)) |
| User churn and weak retention — fitness-app monthly churn benchmark**~9.2%**; users with **<3 workouts in first 14 days churn at 3–4x** the rate; "resolutioner" January cohorts drop **50–70% by March**; involuntary churn from failed payments        | Retention / Commercial    | High       | High   | Strong first-two-week onboarding; social features, challenges, and leaderboards (cut monthly churn**20–35%**); fresh content drops; dunning/retry logic for failed payments ([retentioncheck](https://retentioncheck.com/churn-benchmarks/fitness-apps), [digitalyieldgroup](https://digitalyieldgroup.com/blog/health-fitness-apps-the-resolutioner-churn-problem/), [CleverTap](https://clevertap.com/blog/fitness-apps-retain-new-users/))                                                                                                                                                                         |
| CAC exceeding LTV / unit-economics deterioration — CAC up**40–60%** (2023–2025); ATT opt-in **<30% loses ~58%** of ad revenue                                                                                                                                  | Financial                 | High       | High   | Enforce**LTV:CAC >= 3:1** guardrail (investors increasingly expect 4:1–5:1) on 12-month LTV; diversify channels away from paid social toward ASO, referral, and influencer; retention-first investment (retention costs up to 5x less than acquisition) ([Phoenix Strategy Group](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025), [Adapty](https://adapty.io/blog/customer-acquisition-cost/), [Admiral Media](https://admiral.media/fitness-app-marketing-strategies/))                                                                                                                      |
| Competitive pressure from established hybrid-monetization players — e.g., MyFitnessPal (freemium + subscription) and Teladoc (subscription telehealth)                                                                                                                       | Competitive / Market      | High       | Medium | Hybrid monetization (subscriptions + freemium + consults + Product Store + B2B partnerships), differentiated AI personalization, India Tier 2/3 vernacular reach, and continuous proof-of-value content (cross-ref Sections 19–20)                                                                                                                                                                                                                                                                                                                                                                                 |
| Product Store supplement supply — sourcing and availability for the curated, increasingly online-distributed supplement assortment that underpins Store revenue                                                                                                              | Operational / Commercial  | Medium     | Medium | Curated, AI-recommendation-driven assortment aligned to the online-supplement channel shift (>30% of supplement sales by 2026); demand-led catalog management tied to engagement signals (cross-ref Section 5.M) ([foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/))                                                                                                                                                                                                                                                                                                                                |
| HealthCoins loyalty risk — fraud/farming, deferred-liability accumulation, margin erosion                                                                                                                                                                                    | Loyalty / Financial       | Medium     | Medium | Server-authoritative awarding, earning caps, FIFO expiry, and a maximum-outstanding-liability ceiling (cross-ref Section 5.M guardrails)                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

#### 25.2.2 Regulatory & Data-Privacy Compliance

Health data is among the most heavily regulated data classes globally, and our platform must satisfy three overlapping regimes simultaneously: **HIPAA** in the US, **GDPR** in the EU, and India's **DPDP Act 2023** ([dhweberman](https://www.dhweberman.com/post/navigating-data-privacy-laws-for-health-tech-startups)). We treat the strictest applicable requirement as the baseline rather than maintaining divergent minimums per region.

The DPDP Act 2023 is the most consequential India-specific obligation in our compliance roadmap. It explicitly covers health data and imposes the following requirements, with substantive provisions becoming effective around **May 13, 2027** (18 months from the November 13, 2025 notification) — meaning the obligation is firmly on the planning horizon even though the effective date is staged out ([ricago](https://www.ricago.com/blog/legal-guidelines-for-digital-health-and-telemedicine-under-the-dpdpa), [truecopy](https://truecopy.in/blog/dpdp-act-2023-guide-for-the-healthcare-industry/)):

- **Data minimization** — collect only the personal and health data strictly needed to deliver the service.
- **Informed consent** — obtain clear, purpose-specific consent before processing health data.
- **Data localization** — store covered data within India.
- **Data Protection Officer (DPO)** — appoint a DPO as a large handler of health data.
- **Prompt breach reporting** — notify the relevant authority promptly on any breach.
- **Penalties** — non-compliance carries fines of up to **₹250 crore**.
- **Retention** — medical records are often retained for **7 years**, which our retention schedule must accommodate.

Our compliance program implements these obligations through concrete controls: **data minimization** at collection; **role-based access** scoped strictly by job function; **AES-256+ encryption** for data at rest and in transit; **India data localization** for covered records; a designated **DPO**; a documented **breach-response** runbook with prompt notification; defined **retention** policies aligned to the 7-year medical-record norm; **product-liability insurance**; and **continuous regulatory monitoring** with legal counsel to track the staged DPDP rollout and any GDPR/HIPAA developments ([dhweberman](https://www.dhweberman.com/post/navigating-data-privacy-laws-for-health-tech-startups)). These same controls — AES-256+ encryption, strict role-based access, and data minimization to shrink the attack surface — are also our first line of defense against any security incident exposing sensitive health data, alongside the prompt breach reporting the DPDP Act requires.

#### 25.2.3 AI & Medical-Safety Guardrails

The boundary between an unregulated wellness product and a regulated medical device is determined by **intended use and claims, not by the underlying technology**. General-wellness and low-risk tools — fitness tracking, weight logging, reminders — fall outside medical-device rules, and the FDA applies enforcement discretion to low-risk software. Regulatory exposure arises specifically from over-stretching the wellness label or making disease-specific or "medical-grade" claims; the safe posture is to provide general information rather than a clinical action plan, and never to purport to replace doctors ([Hogan Lovells](https://www.hoganlovells.com/en/publications/ai-wellness-or-regulated-medical-device-a-lawyers-guide-to-navigating-fda-rulesand-what-could), [HealthExec](https://healthexec.com/topics/healthcare-management/healthcare-policy/fda-ai-powered-medical-devices-simply-providing-information-are-not-subject-regulation)).

Accordingly, our AI and medical-safety guardrails include:

- **Clear medical disclaimers** and explicit **"not a substitute for professional advice"** messaging across AI-generated guidance.
- **Confidence scores and accuracy thresholds** on AI outputs (including food-scan results), so low-confidence results are flagged rather than presented as fact.
- **Human-expert review** of AI guidance and **escalation of critical findings to doctors** through our consult pathway.
- **Conservative claims** that keep the product positioned as general-wellness and clear of medical-device classification.

#### 25.2.4 Retention / Churn Defense

Retention is both a commercial and a financial control: retaining users costs **up to 5x less** than acquiring them ([Admiral Media](https://admiral.media/fitness-app-marketing-strategies/)). The churn evidence is unambiguous — the fitness-app monthly churn benchmark is **~9.2%**, users completing **fewer than 3 workouts in their first 14 days churn at 3–4x** the baseline rate, and "resolutioner" cohorts acquired in January drop **50–70% by March**; failed payments add a layer of involuntary churn ([retentioncheck](https://retentioncheck.com/churn-benchmarks/fitness-apps), [digitalyieldgroup](https://digitalyieldgroup.com/blog/health-fitness-apps-the-resolutioner-churn-problem/)). Reported churn drivers include cost relative to a gym (18%), lack of personalization or visible progress (12%), and technical issues (7%) ([retentioncheck](https://retentioncheck.com/churn-benchmarks/fitness-apps), [digitalyieldgroup](https://digitalyieldgroup.com/blog/health-fitness-apps-the-resolutioner-churn-problem/)).

Our defense targets these drivers directly:

- **First-two-week onboarding** engineered to drive at least three early workouts/sessions, neutralizing the strongest churn predictor.
- **Social features, challenges, and leaderboards**, which cut monthly churn by **20–35%** ([CleverTap](https://clevertap.com/blog/fitness-apps-retain-new-users/)).
- **Fresh content drops** and personalized content to sustain continuous proof of value.
- **Dunning and retry logic** for failed payments to recover involuntary churn.

#### 25.2.5 Financial / Unit-Economics Controls

Acquisition economics have tightened sharply: CAC rose **40–60%** between 2023 and 2025, and privacy changes mean an ATT opt-in rate **below 30% loses roughly 58% of ad revenue** ([Phoenix Strategy Group](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025), [Adapty](https://adapty.io/blog/customer-acquisition-cost/)). The core financial risk is CAC outrunning LTV. Our controls are:

- **LTV:CAC >= 3:1 guardrail** on 12-month LTV, with awareness that investors increasingly expect **4:1–5:1**; new spend is gated against this threshold ([financialmodelslab](https://financialmodelslab.com/blogs/kpi-metrics/personal-fitness-mobile-application)).
- **Diversified channels** — reducing reliance on paid social (Facebook CAC ~$230 vs. email-acquired ~$12) by leaning into ASO (59% of installs come from App Store search), referral programs ($0.50–$2.00 per user), and influencer marketing (~$5.78 ROI per $1) ([Admiral Media](https://admiral.media/fitness-app-marketing-strategies/), [Phoenix Strategy Group](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025)).
- **Retention-first investment**, prioritizing the churn defenses above given that retention is up to 5x cheaper than acquisition and that hybrid monetization (subscriptions, consults, Product Store, B2B partnerships) compounds payer LTV (Health & Fitness median payer LTV ~$16.44, upper quartile ~$31.12) ([Admiral Media](https://admiral.media/fitness-app-marketing-strategies/), [RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/)).

### 25.3 Marketing & User-Acquisition Strategy

#### 25.3.1 Guiding Principle

The marketing function exists not merely to drive installs but to **acquire the right users efficiently and retain them**. Because [retention costs up to 5x less than acquisition](https://admiral.media/fitness-app-marketing-strategies/), every acquisition dollar must be evaluated against downstream retention and monetization — not raw install volume.

- **North-star efficiency ratio:** We target an **LTV:CAC of at least 3:1**, with the **4:1–5:1 band as the ideal** that institutional investors increasingly expect, measured against [12-month LTV](https://financialmodelslab.com/blogs/kpi-metrics/personal-fitness-mobile-application).
- **Why this matters for us:** Our hybrid monetization (subscriptions, freemium, consults, Product Store in-app purchases, and B2B partnerships) means a single acquired user can be monetized across multiple surfaces, so we optimize blended LTV rather than per-product CAC. Health & Fitness payer LTV runs at a [median ~$16.44 and an upper quartile of ~$31.12](https://www.revenuecat.com/state-of-subscription-apps-2025/), setting the realistic ceiling on what we can profitably spend to acquire.
- **Operating discipline:** Channels that cannot demonstrate a path to 3:1 on 12-month LTV are capped or paused; retention and reactivation budget is protected before incremental paid spend is unlocked.

#### 25.3.2 Channel Mix

The strategy is a portfolio, sequencing the cheapest scalable channels first and treating high-CAC paid social as a scale lever only after unit economics are validated. Benchmark CAC/CPI for 2025 sits at roughly [$4.70 (iOS) / $3.70 (Android)](https://admiral.media/fitness-app-marketing-strategies/), with health/fitness subscription apps typically in the $3–$6 range and US startup UA spanning $5–$25 ([Business of Apps](https://www.businessofapps.com/marketplace/user-acquisition/research/user-acquisition-costs/)).

| Channel                                | Typical cost / efficiency                                                                                                                                                                                                                                                                                                                    | Role & notes                                                                                                                                                                                                                                                   |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ASO (App Store Optimization)** | Effectively organic; lowest marginal cost                                                                                                                                                                                                                                                                                                    | [59% of app installs come from App Store search](https://admiral.media/fitness-app-marketing-strategies/) — the cheapest scalable early channel. Foundation layer; funded before paid spend.                                                                     |
| **Influencer**                   | ~**$5.78 ROI per $1** spent                                                                                                                                                                                                                                                                                                                  | [75.6% of marketers plan a standalone influencer budget in 2025](https://admiral.media/fitness-app-marketing-strategies/); peer validation outperforms ads in health/fitness. High priority for credibility-driven categories (supplements, consults).            |
| **Referral**                     | ~**$0.50–$2.00 per user**                                                                                                                                                                                                                                                                                                                   | [Among the lowest-cost channels](https://admiral.media/fitness-app-marketing-strategies/). Powered directly by **HealthCoins referral bonuses (Section 5.M)** — server-authoritative awarding with caps and FIFO expiry to contain farming/liability risk. |
| **Paid social**                  | Facebook CAC ~**$230**; CPI ~$4.70 iOS / ~$3.70 Android | Highest-cost channel;[Facebook paid-social CAC (~$230) vs ~$12 for email-acquired users](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025), and privacy changes have reduced efficiency. Scale lever, not a foundation — unlocked only after LTV:CAC is proven. |                                                                                                                                                                                                                                                                |
| **Email**                        | ~**$12 per acquired user**                                                                                                                                                                                                                                                                                                                   | Dramatically cheaper than paid social ([Phoenix Strategy](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025)); used to nurture and convert freemium signups and reactivate lapsed users.                                                      |
| **Content / community**          | Low marginal cost; compounding                                                                                                                                                                                                                                                                                                               | Social features, challenges and leaderboards[cut monthly churn 20–35%](https://clevertap.com/blog/fitness-apps-retain-new-users/), doubling as both an acquisition (shareable content) and retention surface.                                                    |

#### 25.3.3 Creative Strategy

In modern paid acquisition, **creative is the single biggest growth lever** — targeting and bidding are increasingly automated by the platforms, so differentiated, high-velocity creative is where advantage is built.

- **High-volume creative testing:** We adopt a systematic, always-on testing cadence. The benchmark example is [Runna, which produces ~400 creative variations per month and reviews performance every two weeks](https://blog.funnelfox.com/health-fitness-app-growth-playbook-expert-talk-recap/).
- **Implications for our pipeline:** A scalable creative operation (modular templates, localized variants, fast review loops) is a prerequisite for — not an afterthought to — scaling paid spend.
- **Category fit:** Because peer validation beats ads in health/fitness, influencer-generated and user-generated content should feed the paid creative library, not run in a separate silo.

#### 25.3.4 India Go-to-Market (Tier 2/3 Focus)

Tier 2 and Tier 3 cities represent **~65% of India's population** and are the structural growth frontier, supported by a [smartphone base now exceeding 700 million](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india). These markets reward a fundamentally different playbook from metro/English-first acquisition.

- **Vernacular & regional-language SEO:** Discovery and content in regional languages rather than English-only ([SocialChamps](https://socialchamps.com/marketing-healthcare-services-in-tier-2-3-indian-cities-strategies-for-2025/)).
- **Messaging-led channels:** **WhatsApp**, **voice search**, and **SMS/IVR** are primary reach and engagement surfaces, not afterthoughts ([Digidarts](https://www.digidarts.com/blog/how-you-can-use-hyperlocal-performance-marketing-in-indian-regional-languages-to-reach-tier-2-and-tier-3-cities/)).
- **Favorable economics:** These markets typically deliver **lower CPC and higher engagement** than metros ([SocialChamps](https://socialchamps.com/marketing-healthcare-services-in-tier-2-3-indian-cities-strategies-for-2025/)).
- **Trust signals:** Users rely heavily on **Google reviews and WhatsApp referrals** — mapping naturally onto our HealthCoins-powered referral mechanics.
- **On-the-ground presence:** **Hyperlocal doctor partnerships and local (regional) influencers** build the credibility that national campaigns cannot ([Digidarts](https://www.digidarts.com/blog/how-you-can-use-hyperlocal-performance-marketing-in-indian-regional-languages-to-reach-tier-2-and-tier-3-cities/)).

This positions us against a large and fast-growing India opportunity: Digital Fitness & Well-Being revenue of [~US$4.12B in 2025 growing at 12.93% CAGR to ~US$6.70B by 2029](https://www.statista.com/outlook/hmo/digital-health/digital-fitness-well-being/india), with the online supplement channel projected to exceed [30% of total supplement sales by 2026](https://foodsure.co.in/blog/nutraceutical-market-trends/).

#### 25.3.5 Phased Launch Sequencing

Spend is unlocked in stages, gated by validated unit economics rather than calendar dates.

- **Phase 1 — Organic foundation:** Lead with **ASO** (59% of installs originate from store search) and **referral** ($0.50–$2.00/user via HealthCoins), the two lowest-cost scalable channels. Build the creative pipeline and instrument LTV tracking in parallel.
- **Phase 2 — Validate:** Confirm a path to **LTV:CAC >= 3:1** on 12-month LTV before committing material paid-social budget. Layer in influencer (peer validation, ~$5.78 ROI/$1) as a credibility bridge.
- **Phase 3 — Scale paid:** Only after validation, scale paid social — the highest-CAC channel (Facebook ~$230) — backed by the high-volume creative engine.

**Headwinds to monitor throughout:**

- **Rising acquisition costs:** CAC rose [40–60% across 2023–2025](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025); budgets and bids must be re-baselined accordingly.
- **ATT opt-in:** With [ATT opt-in below 30%, apps lose ~58% of ad revenue](https://adapty.io/blog/customer-acquisition-cost/), degrading paid-social targeting — a further reason to over-index on owned and organic channels (ASO, referral, email, community) early.

### 25.4 Business Growth Strategy

This subsection details the engine that turns the market opportunity quantified in Section 19 (GTM) and 22 (KPIs) into durable, compounding revenue. It is grounded in 2026 industry benchmarks: the diet & nutrition apps market is projected at ~USD 6.94B in 2026 growing to ~USD 27.73B by 2035 (CAGR 16.64%), with over 50% of diet/nutrition apps expected to embed AI-driven features ([towardshealthcare](https://www.towardshealthcare.com/insights/diet-and-nutrition-apps-market-sizing), [market.us](https://media.market.us/diet-and-nutrition-apps-statistics/)). In India specifically, the Digital Fitness & Well-Being segment reaches ~US$4.12B in 2025 with a 12.93% CAGR to ~US$6.70B by 2029 ([Statista](https://www.statista.com/outlook/hmo/digital-health/digital-fitness-well-being/india)), while online channels are set to exceed 30% of supplement sales by 2026 ([foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/)) — directly validating our Product Store (Section 5.M).

#### 25.4.1 Hybrid Monetization Engine

The single most important strategic choice for 2026 is to **not** rely on one revenue stream. The recommended best-practice model is **hybrid**: subscriptions + freemium + pay-per-visit/consults + in-app purchases (our Product Store) + B2B partnerships ([inceptivesdigital](https://inceptivesdigital.com/blog/healthcare-app-monetization-strategies)).

**Why hybrid wins in 2026:**

- **Subscription LTV alone is thin and leaky.** In Health & Fitness, the lead payer LTV has a median of only ~$16.44 and an upper quartile of ~$31.12 ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/)), and annual subscriptions retain only ~33% of subscribers per year ([Adapty](https://adapty.io/blog/health-fitness-app-subscription-benchmarks/)). A subscription-only business therefore bleeds two-thirds of its annual cohort and caps per-user value at roughly the price of a coffee per month.
- **Multiple streams stack value on the same acquired user.** Because acquisition is the expensive part (see 25.4.4), every additional monetization surface layered onto an already-acquired user is high-margin incremental revenue. Consults/pay-per-visit, Product Store purchases, and B2B contracts each extend effective LTV well beyond the ~$16–31 subscription ceiling.
- **Diversification hedges churn and platform risk.** A user who lapses on subscription may still buy supplements or book a consult, and B2B partnerships add revenue that does not depend on the same individual-subscriber dynamics that drive the seasonal "resolutioner" volatility (January cohorts drop 50–70% by March — see Section 21).

**The five streams and their roles:**

| Stream                                    | Role in the engine                          | Benchmark / note                                                                                                                                                                                                                  |
| ----------------------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Subscription (annual + monthly)** | Predictable recurring base                  | Median lead payer LTV ~$16.44; upper quartile ~$31.12; annual retains ~33%/yr ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/), [Adapty](https://adapty.io/blog/health-fitness-app-subscription-benchmarks/)) |
| **Freemium**                        | Top-of-funnel; lowers signup resistance     | Conversion is the hard part — solved via onboarding + gating (25.4.2) ([FunnelFox](https://blog.funnelfox.com/how-app-monetization-strategies-impact-user-acquisition-and-retention/))                                              |
| **Consults / pay-per-visit**        | High-ticket, on-demand revenue              | Model proven by Teladoc (subscription telehealth) ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/))                                                                                                        |
| **Product Store IAP**               | Margin expansion + supplement tailwind      | Online supplement channel >30% of sales by 2026 ([foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/)); see Section 5.M                                                                                              |
| **B2B partnerships**                | Core pillar of the recommended hybrid model | Part of the recommended 2026 hybrid model ([inceptivesdigital](https://inceptivesdigital.com/blog/healthcare-app-monetization-strategies))                                                                                           |

Proven hybrid precedents include **MyFitnessPal** (freemium + subscription) and **Teladoc** (subscription telehealth) ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/)).

#### 25.4.2 Freemium → Paid Conversion Playbook

Freemium **lowers signup resistance** and feeds the funnel cheaply; the genuinely hard part is converting free users to payers, which is achieved through **smart onboarding plus deliberate feature gating** ([FunnelFox](https://blog.funnelfox.com/how-app-monetization-strategies-impact-user-acquisition-and-retention/)).

**Smart onboarding.** The first two weeks are decisive. Users with fewer than 3 workouts in their first 14 days churn at **3–4x** the rate of more active users (see Section 21, [retentioncheck](https://retentioncheck.com/churn-benchmarks/fitness-apps)). Onboarding must therefore drive a personalized first "win" fast — for example by guiding the user to log a first meal or run a first AI report — before any paywall is encountered.

**Deliberate feature gating.** Gate on the features that demonstrably correlate with value (e.g., deep AI report analysis, personalized plans, consult booking) while keeping core logging and tracking free to build habit. The objective is to let the user establish the early-engagement habit for free, then gate the premium proof-of-value behind the paywall once habit is established.

- **Free tier:** core tracking/logging, basic AI insights, habit loop — designed to clear the early-workout / first-14-day engagement bar that predicts retention.
- **Paid tier:** full AI report analysis with recommendations, personalized plans, priority consults, advanced content.
- **Sequencing:** value first, paywall second — never paywall the early-engagement moment.

#### 25.4.3 Retention & Expansion Flywheel

Retention is the economic core: **retention costs up to 5x less than acquisition** ([Admiral](https://admiral.media/fitness-app-marketing-strategies/)). The flywheel has three reinforcing loops.

**Loop 1 — Continuous proof of value.** Retention hinges on continuous proof of value delivered through **new features, personalized content, and smart notifications** ([Purchasely](https://www.purchasely.com/blog/health-wellness-app-monetization)). Fresh content drops and social features (challenges, leaderboards) are not cosmetic — social features can cut monthly churn by **20–35%** against the ~9.2% fitness-app monthly churn benchmark (Section 21, [CleverTap](https://clevertap.com/blog/fitness-apps-retain-new-users/), [retentioncheck](https://retentioncheck.com/churn-benchmarks/fitness-apps)).

**Loop 2 — HealthCoins loyalty loop (cross-ref Section 5.M).** Engagement is converted into a self-reinforcing economic cycle:

> **Engagement → earn HealthCoins → redeem in Product Store → store revenue → funds further engagement rewards.**

Coins reward the exact behaviors (logging, streaks, completing plans) that also drive early engagement and retention, then channel that engagement into Product Store purchases — monetizing the supplement tailwind (online channel >30% of supplement sales by 2026, [foodsure](https://foodsure.co.in/blog/nutraceutical-market-trends/)). Program economics are protected per Section 5.M and Section 21 via caps, FIFO expiry, server-authoritative awarding, and a max-outstanding ceiling to contain fraud/farming and deferred-liability risk.

**Loop 3 — AI-driven cross-sell.** The **AI report analysis** is the highest-intent cross-sell surface in the product: a personalized report that surfaces, e.g., a micronutrient gap naturally recommends a relevant Store product or a consult to interpret results. This converts the AI's analytical output directly into Product Store and consult revenue — extending LTV beyond the subscription ceiling and reinforcing Loop 2 when purchases are made with HealthCoins.

#### 25.4.4 Growth Levers

| Lever                          | Mechanism                                                                | Evidence / economics                                                                                                                                                                                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Referrals / virality** | Peer validation beats ads in health/fitness; in-app referral loops       | Referral programs deliver users at ~$0.50–$2.00 each — far below paid CAC ([Admiral](https://admiral.media/fitness-app-marketing-strategies/))                                                                                                                                                                       |
| **Partner marketplace**  | Supplements and wearables integrated into the Store and AI flows         | Activity tracking is India's fastest-growing segment via wearable integration ([IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india))                                                                                                                                  |
| **Data network effects** | More users → better AI personalization → higher retention → more data | >50% of diet/nutrition apps to embed AI by 2025; AI personalized-nutrition market growing ~28.15% CAGR ([market.us](https://media.market.us/diet-and-nutrition-apps-statistics/), [TBRC](https://www.thebusinessresearchcompany.com/report/artificial-intelligence-ai-in-personalized-nutrition-global-market-report))    |
| **Geographic expansion** | India Tier 2/3 first, then SEA                                           | Tier 2/3 = ~65% of India's population; lower CPC, higher engagement; >700M smartphone base ([socialchamps](https://socialchamps.com/marketing-healthcare-services-in-tier-2-3-indian-cities-strategies-for-2025/), [IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india)) |
| **B2B partnerships**     | Bulk/organizational distribution as a fifth revenue stream               | Core pillar of the recommended 2026 hybrid model ([inceptivesdigital](https://inceptivesdigital.com/blog/healthcare-app-monetization-strategies))                                                                                                                                                                      |

**On geographic expansion (India Tier 2/3 → SEA):** Tier 2/3 cities represent ~65% of India's population and offer **lower CPC with higher engagement**, but require a distinct playbook — vernacular/regional-language SEO, WhatsApp, voice search, SMS/IVR, hyperlocal doctor partnerships, and local influencers; these users rely heavily on Google reviews and WhatsApp referrals ([socialchamps](https://socialchamps.com/marketing-healthcare-services-in-tier-2-3-indian-cities-strategies-for-2025/), [digidarts](https://www.digidarts.com/blog/how-you-can-use-hyperlocal-performance-marketing-in-indian-regional-languages-to-reach-tier-2-and-tier-3-cities/)). This dovetails with the referral lever above. The >700M India smartphone base is the underlying tailwind ([IBEF](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india)).

**On acquisition economics anchoring the levers:** CAC has risen 40–60% (2023–2025) and the imperative is keeping CAC below LTV, targeting **LTV:CAC ≥ 3:1** (investors increasingly expect 4:1–5:1 on a 12-month LTV) ([phoenixstrategy](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025), [financialmodelslab](https://financialmodelslab.com/blogs/kpi-metrics/personal-fitness-mobile-application)). This is why low-cost levers — referrals (~$0.50–$2.00/user), ASO (59% of installs come from App Store search), and B2B partnerships — are prioritized over pure paid social, where Facebook CAC can run ~$230 versus ~$12 for email-acquired users ([Admiral](https://admiral.media/fitness-app-marketing-strategies/), [phoenixstrategy](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025)).

#### 25.4.5 Staged Growth Roadmap

A simple five-stage loop, each with the single key metric to watch:

| Stage                 | Objective                          | Primary tactics                                                                                                                        | Key metric to watch                                                                                  |
| --------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **1. Acquire**  | Fill the funnel at low cost        | ASO (59% of installs from search), referrals (~$0.50–$2.00/user), influencer (~$5.78 ROI per $1), India Tier 2/3 vernacular/WhatsApp | **CAC** vs target (health/fitness sub apps ~$3–$6) and **LTV:CAC ≥ 3:1**               |
| **2. Activate** | Drive the first "win" in <14 days  | Smart onboarding, first AI report, first log                                                                                           | **% of early engagement in first 14 days** (sub-3-workout users churn 3–4x)                   |
| **3. Retain**   | Make value continuous              | Fresh features/content, smart notifications, social challenges, dunning/retry for failed payments                                      | **Monthly churn** (benchmark ~9.2%; social features cut it 20–35%)                            |
| **4. Monetize** | Convert and stack revenue          | Deliberate feature gating, consults, Product Store IAP, HealthCoins redemption, AI cross-sell                                          | **Payer LTV** (median ~$16.44 → push toward/above upper quartile ~$31.12 via stacked streams) |
| **5. Expand**   | Grow value per user and per market | Cross-sell, partner marketplace, B2B partnerships, geographic expansion (India Tier 2/3 → SEA)                                        | **Net revenue retention / expansion revenue per account**                                      |

Stages 3–5 compound: retention (5x cheaper than acquisition) feeds the flywheel of 25.4.3, the hybrid streams of 25.4.1 lift monetization, and the data network effect from AI personalization improves early engagement and retention on the next cohort — closing the loop back to Stage 1.

### 25.5 Sources

- [Coherent Market Insights — Wellness Apps Market](https://www.coherentmarketinsights.com/industry-reports/wellness-apps-market)
- [Global Growth Insights — Wellness App Market](https://www.globalgrowthinsights.com/market-reports/wellness-app-market-123561)
- [Polaris Market Research — Fitness App Market](https://www.polarismarketresearch.com/industry-analysis/fitness-app-market)
- [Towards Healthcare — Diet and Nutrition Apps Market Sizing](https://www.towardshealthcare.com/insights/diet-and-nutrition-apps-market-sizing)
- [The Business Research Company — AI in Personalized Nutrition Global Market Report](https://www.thebusinessresearchcompany.com/report/artificial-intelligence-ai-in-personalized-nutrition-global-market-report)
- [Market.us — Diet and Nutrition Apps Statistics](https://media.market.us/diet-and-nutrition-apps-statistics/)
- [Statista — India Digital Fitness &amp; Well-Being](https://www.statista.com/outlook/hmo/digital-health/digital-fitness-well-being/india)
- [IBEF — How Fitness Apps Are Reshaping Health and Wellness Habits in India](https://www.ibef.org/blogs/how-fitness-apps-are-reshaping-health-and-wellness-habits-in-india)
- [Foodsure — Nutraceutical Market Trends](https://foodsure.co.in/blog/nutraceutical-market-trends/)
- [IMARC Group — India Dietary Supplements Market](https://www.imarcgroup.com/india-dietary-supplements-market)
- [D.H. Weberman — Navigating Data Privacy Laws for Health-Tech Startups](https://www.dhweberman.com/post/navigating-data-privacy-laws-for-health-tech-startups)
- [Ricago — Legal Guidelines for Digital Health and Telemedicine under the DPDPA](https://www.ricago.com/blog/legal-guidelines-for-digital-health-and-telemedicine-under-the-dpdpa)
- [Truecopy — DPDP Act 2023 Guide for the Healthcare Industry](https://truecopy.in/blog/dpdp-act-2023-guide-for-the-healthcare-industry/)
- [Hogan Lovells — AI Wellness or Regulated Medical Device?](https://www.hoganlovells.com/en/publications/ai-wellness-or-regulated-medical-device-a-lawyers-guide-to-navigating-fda-rulesand-what-could)
- [HealthExec — FDA: AI-Powered Devices Simply Providing Information Are Not Subject to Regulation](https://healthexec.com/topics/healthcare-management/healthcare-policy/fda-ai-powered-medical-devices-simply-providing-information-are-not-subject-regulation)
- [RetentionCheck — Fitness App Churn Benchmarks](https://retentioncheck.com/churn-benchmarks/fitness-apps)
- [Digital Yield Group — The Resolutioner Churn Problem](https://digitalyieldgroup.com/blog/health-fitness-apps-the-resolutioner-churn-problem/)
- [CleverTap — How Fitness Apps Retain New Users](https://clevertap.com/blog/fitness-apps-retain-new-users/)
- [Phoenix Strategy Group — CAC Benchmarks by Channel 2025](https://www.phoenixstrategy.group/blog/cac-benchmarks-by-channel-2025)
- [Adapty — Customer Acquisition Cost](https://adapty.io/blog/customer-acquisition-cost/)
- [Adapty — Health &amp; Fitness App Subscription Benchmarks](https://adapty.io/blog/health-fitness-app-subscription-benchmarks/)
- [Admiral Media — Fitness App Marketing Strategies](https://admiral.media/fitness-app-marketing-strategies/)
- [Financial Models Lab — Personal Fitness Mobile Application KPI Metrics](https://financialmodelslab.com/blogs/kpi-metrics/personal-fitness-mobile-application)
- [RevenueCat — State of Subscription Apps 2025](https://www.revenuecat.com/state-of-subscription-apps-2025/)
- [Business of Apps — User Acquisition Costs](https://www.businessofapps.com/marketplace/user-acquisition/research/user-acquisition-costs/)
- [FunnelFox — Health &amp; Fitness App Growth Playbook (Expert Talk Recap)](https://blog.funnelfox.com/health-fitness-app-growth-playbook-expert-talk-recap/)
- [FunnelFox — How App Monetization Strategies Impact User Acquisition and Retention](https://blog.funnelfox.com/how-app-monetization-strategies-impact-user-acquisition-and-retention/)
- [Purchasely — Health &amp; Wellness App Monetization](https://www.purchasely.com/blog/health-wellness-app-monetization)
- [Inceptives Digital — Healthcare App Monetization Strategies](https://inceptivesdigital.com/blog/healthcare-app-monetization-strategies)
- [SocialChamps — Marketing Healthcare Services in Tier 2/3 Indian Cities](https://socialchamps.com/marketing-healthcare-services-in-tier-2-3-indian-cities-strategies-for-2025/)
- [Digidarts — Hyperlocal Performance Marketing in Indian Regional Languages](https://www.digidarts.com/blog/how-you-can-use-hyperlocal-performance-marketing-in-indian-regional-languages-to-reach-tier-2-and-tier-3-cities/)

---

## 26. Problem-Resolution Analysis, Coverage & Gaps

This section is an honest, internal assessment of how many real user problems the app actually resolves — and how well. It maps the documented features (Section 5.A–M) to concrete user problems and persona pain points (Sections 3–4), rates the depth of each solution (Strong / Partial / Weak), and surfaces the gaps and over-claims that must be addressed for the product to deliver on its breadth. It complements the Risk Analysis (Section 21) and the researched market/risk section (Section 25), and feeds the roadmap (Section 23).

### 26.1 Verdict

The app addresses a **genuinely broad set of user problems** — wider than any single mainstream competitor (MyFitnessPal, Noom, HealthifyMe, Lifesum). Read accurately, "a large number of problems" is best understood as **~9 distinct problem domains spanning ~38 specific problems**, not the 30+ standalone "features" the feature list implies (the 16 "Smart Tools" in Section K re-slice the same log-food/reminder core in several ways).

The breadth is real at the domain level — everyday nutrition tracking, weight/fitness goals, medical-condition management, lab-report comprehension, diagnostics access, deficiency/supplement guidance, meal planning/grocery/budget, motivation/accountability, family health, and a commerce/loyalty layer — but the depth is uneven.

| Depth                  | Count | Share | Meaning                                                    |
| ---------------------- | ----- | ----- | ---------------------------------------------------------- |
| **Strong**       | ~11   | ~29%  | Well-specified, defensible, differentiated                 |
| **Partial**      | ~22   | ~58%  | Addressed but shallow, generic, or execution-dependent     |
| **Weak / risky** | ~5    | ~13%  | Named but barely built, or clinically unsafe to ship as-is |

**Conclusion:** broad coverage is justified, but most problems are currently touched at "Partial" depth, and a handful of the most valuable/hardest problems (medication interactions, kidney/liver diets, childhood nutrition, mental-health/stress) are weak or absent.

### 26.2 Problem → Solution Coverage Matrix

| #  | Problem cluster                                    | Key feature(s)                                                  | Depth                                                                                                     |
| -- | -------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 1  | Effortless + accurate calorie/nutrition tracking   | C (AI Food Scanner), E (Tracker), K10 barcode, K11 photo re-log | **Partial** — spec admits ~70% accuracy on mixed dishes; "effortless AND accurate" is over-claimed |
| 2  | Knowing the right calories/macros for me           | B (BMR/TDEE/macro math), A (profile)                            | **Strong** — transparent Mifflin-St Jeor + safety floors                                           |
| 3  | Personalized vs one-size-fits-all diets            | D (Personalized Plans), K9 (AI Meal Gen)                        | **Strong** — comprehensive personalization factors                                                 |
| 4  | Safe weight loss (no crash dieting)                | B (0.5–1 kg/wk cap, kcal floors, plateau detection), D         | **Strong** — genuine safety design                                                                 |
| 5  | Diabetes / PCOS / thyroid via diet                 | B5/D (condition plans), F/G (lab analysis)                      | **Partial** — decision-support, not care; disclaimer-bound (§18)                                  |
| 6  | Heart health / cholesterol / BP                    | D (DASH/low-sat-fat), F (lipids), G (risk scoring)              | **Partial** — diet evidence-based; "risk score" is not a validated clinical model                  |
| 7  | Kidney / liver disease diets                       | B5, D (renal/hepatic plans), F (KFT/LFT)                        | **Weak** — clinically delicate; risky without tight clinician oversight                            |
| 8  | Lab reports full of jargon → anxiety              | F (plain-language analysis), G (prioritization), I2             | **Strong** — genuinely differentiated comprehension win                                            |
| 9  | Tracking health markers / trends over time         | F (chronological store), H4/H8 (trends, risk score)             | **Strong** — clear advantage over snapshot PDFs                                                    |
| 10 | Limited access to lab testing                      | F2 (home sample collection), §11 lab partners                  | **Partial** — strong concept, but operationally hard (geography/partners)                          |
| 11 | Deficiencies (Vit D, B12, iron) unnoticed          | F/G (detection), E (alerts)                                     | **Partial** — "proactive" overstated; reactive (needs an uploaded report)                          |
| 12 | Which supplements do I actually need               | J (Product Store recs), G                                       | **Partial** — works, but built-in conflict of interest (own products)                              |
| 13 | Meal-planning overwhelm + grocery/budget           | D, K9, K5 (grocery list), K6 (budget), K15 (prep)               | **Strong** (planning) / **Partial** (budget, delivery)                                        |
| 14 | Accountability, motivation, retention              | §15 gamification/social, K16, M (HealthCoins)                  | **Strong** for engagement; risks rewarding logging over outcomes                                    |
| 15 | Access to experts (nutritionists/doctors)          | I (video/audio/chat, packages)                                  | **Strong** — comprehensive booking; quality hinges on expert vetting                               |
| 16 | Whole-family / childhood nutrition                 | K13 (family profiles), §15#3                                   | **Partial** (multi-profile) / **Weak** (pediatric depth)                                      |
| 17 | Medication management & drug-nutrient interactions | A (capture), K16 (reminder "if logged"), G ("warnings")         | **Weak** — stubs only; real interaction-checking punted to provider (§18)                         |

### 26.3 Per-Persona Coverage

- **Sarah (busy professional)** — time, food confusion, inconsistent tracking → **3/3 solved.** Strongest fit; the core daily-loop user (C, E, K11, M streaks).
- **Raj (weight-loss seeker)** — yo-yo dieting, lack of guidance, test confusion → **3/3 solved.** The stack is effectively built around him (B, D, I, F+G).
- **Priya (PCOS/diabetes/thyroid)** — dietary restrictions, report anxiety, medication-diet interactions → **~2.5/3.** First two solid; medication-diet interactions are named but not built (only a reminder + generic "warnings"), and §18/§25 guardrails structurally cap how clinical it can get.
- **Anil (senior, 55+)** — tech complexity, medical jargon, family concern → **3/3 on paper.** Jargon (G) and family (K13/K14) are real; "voice assistance / simplified UI" (L, §13) is aspirational intent, not a specified feature — broad but thin in depth.
- **Kavita (family manager)** — multiple profiles, children's nutrition, family meal planning → **~2.5/3.** Profiles and meal planning covered; children's nutrition is a profile variant, not a real pediatric module (no WHO/CDC growth percentiles, no picky-eater tooling).

**Scorecard:** all 5 personas get nominal 3/3 mapping, and every persona pain maps to a feature that actually exists (the persona/feature mapping is internally consistent) — but only **Sarah and Raj are credibly fully solved**. Priya, Anil, and Kavita each carry one shallow or over-reached pain point.

### 26.4 Where the App Is Strongest

1. **Lab-report comprehension (F/G).** Plain-language explanations + color-coding + trend comparison + expert routing is a real, differentiated value prop — few consumer nutrition apps do this well.
2. **Longitudinal health-marker tracking (F, H4/H8).** Chronological storage with current-vs-previous comparison beats static lab PDFs.
3. **Safe, transparent weight/calorie planning (B).** Explicit safe-rate caps, calorie floors, and medical-clearance prompts show genuine safety design rather than marketing.
4. **Personalized diet + meal planning + grocery (D, K9, K5).** A coherent end-to-end answer to decision fatigue: plan → recipes → auto grocery list organized by store section.
5. **Engagement/loyalty machinery (§15, M).** Gamification plus a spendable HealthCoins currency is unusually well-engineered economically (caps, FIFO expiry, anti-fraud) — a real retention lever, even if closed-loop to the company's own store.

### 26.5 Gaps & Over-Claims

**Unaddressed or barely-built problems:**

- **Mental health / stress** is a stated persona need (Sarah) but exists only as advice text; real integration is deferred to the 2–5-year vision.
- **Eating-disorder safety guardrails** are absent — a calorie-deficit, cheat-meal, streak-gamified app has no screening or escalation path (a safety gap by omission).
- **Medication management & drug-nutrient interaction checking** is promised to Priya/Anil but is a reminder stub; interactions are explicitly punted to the user's provider (§18).
- **Allergen safety** is read only from packaged-food barcodes — the flagship photo scanner (C), diet plans (D), and restaurant mode do nothing with the allergies collected at onboarding (A).
- **Real grocery fulfilment** is "send to grocery apps," not ordering — the hard last mile is unsolved.
- **CGM / smart-scale / BP-cuff integration** — *now addressed in Section 5.N (Wearable & Fitness-Band Health Tracking)*: first-party devices, universal compatibility, and companion CGM/smart-scale/BP devices feed the continuous data most valuable to the diabetes/PCOS personas. (Was a gap at the time of the original analysis.)
- **Vernacular reach:** Phase 1 ships only English/Hindi/Spanish, but the India go-to-market targets Tamil/Telugu/Bengali/Marathi Tier 2/3 users the product cannot yet serve in-language.

**Over-claims / execution risks that could prevent real problem-resolution:**

- **The two headline solvers are excluded from the MVP (§23):** AI food recognition and advanced report analysis both "start with manual entry." At launch the app is a manual logger + PDF store — solving *fewer* problems than incumbents until the AI ships.
- **Photo-derived micronutrients are not credible.** Extracting individual vitamins/minerals from a 2D photo (Section C) is technically implausible; even portion calories on high-variance regional dishes (biryani, curry) at ~70% accuracy undercut the "effortless and accurate" promise.
- **Offline AI recognition (C, §13) contradicts the cloud-primary architecture** — likely to ship degraded or not at all.
- **Medical-alert vs liability tension is unresolved.** "Critical (Red Alert)" tiers (G, K14) edge into regulated medical-device territory while §18 simultaneously disclaims medical advice — the conservative posture guts usefulness; the aggressive one creates liability.
- **Conflict of interest erodes trust:** the same AI that "detects" a deficiency recommends the company's own supplements (G → J), with HealthCoins (M) engineered (in-store-only, 30% cap, 12-month expiry) to funnel engagement into purchases. Trust-sensitive medical personas may read findings as sales pressure.
- **Onboarding + paywall friction:** a heavy multi-step intake (A) front-loads effort before any "first win," and the paid tier gates the very problems users came for (report analysis, condition plans, deficiency action) — so "resolves many problems" is largely true only for the minority who convert.

### 26.6 Recommended Additions (Prioritized)

1. **Ship a genuine "first win" before the full intake and paywall.** Let a user scan one meal or upload one report and get value in under 60 seconds; defer the full medical/lifestyle questionnaire (A). Directly attacks the activation/churn risk the spec itself flags (§25.2.4).
2. **Add eating-disorder and aggressive-deficit guardrails.** Onboarding screening, BMI/age safety lockouts beyond the generic kcal floor, and an escalation path. Cheap to build; removes a real safety and reputational liability.
3. **Build allergen safety into the scanner, diet plans, and restaurant mode.** Use the allergies already collected in A to flag risks everywhere food is suggested or recognized — not just on barcoded packages.
4. **Decouple advice from sales to protect trust.** Show independent, generic options (food-first, third-party/generic supplements) alongside own-store products in deficiency recommendations (G/J); be explicit when a recommendation is commercial.
5. **Either build real medication-interaction support or drop the promise.** Integrate a licensed drug-nutrient interaction database, or stop listing "medication-diet interactions" as a persona-solving feature and route clearly to a pharmacist/clinician.
6. **Device integrations for the medical personas — DONE (Section 5.N):** CGM, smart scale, and BP cuff are now core, turning condition "plans" into condition "management" (closes the gap on Priya).
7. **Down-scope clinically risky diets and pediatric nutrition, or gate them behind a clinician.** Treat kidney/liver diets and children's nutrition as clinician-supervised modules (with WHO/CDC growth charts for kids) rather than generic AI templates — converting the two weakest, highest-risk areas into credible, safe ones.

---

## Document Conclusion

This comprehensive product documentation provides a complete specification for the AI Health & Nutrition Assistant application. It covers all aspects from core features to technical architecture, business strategy, and future vision.

### Key Highlights

**Complete Feature Set**: 15 core features (A–O) with detailed specifications, user flows, and technical requirements.

**Technical Foundation**: Detailed architecture, database design, API specifications, and security compliance.

**Business Strategy**: Comprehensive monetization model, competitive analysis, go-to-market strategy, and revenue projections.

**User-Centric Design**: Detailed user personas, problem statements, real-world solutions, and UX considerations.

**Future-Ready**: Clear roadmap from MVP to innovative future features, ensuring long-term growth and evolution.

### Implementation Readiness

This documentation is ready for:

- **Development Teams**: Complete technical specifications for implementation
- **Investors**: Comprehensive business case and financial projections
- **Designers**: User flows, personas, and UX requirements
- **Stakeholders**: Complete product vision and strategy
- **Partners**: Integration requirements and partnership opportunities

### Next Steps

1. **Review and Approval**: Stakeholder review and approval
2. **Resource Planning**: Team allocation and timeline finalization
3. **MVP Development**: Begin Phase 1 development
4. **Design Phase**: UI/UX design based on specifications
5. **Technical Setup**: Infrastructure and development environment setup
6. **Beta Testing**: Recruit beta users for testing
7. **Launch Preparation**: Marketing, app store optimization, launch planning

---

**Document Status**: Complete
**Version**: 1.0
**Last Updated**: 2024
**Prepared For**: AI Health & Nutrition Assistant Project
**Confidentiality**: Internal Use

---

*This document represents a comprehensive specification for the AI Health & Nutrition Assistant application. All features, technical specifications, and business strategies outlined herein are subject to refinement based on user feedback, market conditions, and technical feasibility assessments during the development process.*
