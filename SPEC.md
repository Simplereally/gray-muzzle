# ACT AS: Principal Full-Stack Software Architect (2026 Standards)

## PROJECT CODENAME: "Gray Muzzle" — Autonomous Pet Health Encyclopedia

---

## EXECUTIVE BRIEF

Build a production-grade **pet health information platform** targeting adults aged 45-70. This demographic has the highest pet ownership rates, often has older/senior pets, and searches obsessively for pet health information. They search for "[breed] health problems", "[pet symptom] meaning", "is [food] safe for dogs", "[condition] treatment options", and "[breed] life expectancy".

**Revenue Model:** Premium display advertising (pet insurance, veterinary services, pet food brands, pet pharmacies, pet supplements). This is an extremely high-CPM vertical ($30-60) due to commercial intent and emotional investment.

**Content Formula:** `[Species] × [Breed] × [Health Topic] × [Life Stage] = Infinite Pages`

**Core Insight:** Pet owners trust specialized content over generic WebMD-style sites. They want breed-specific, age-appropriate guidance written for humans who love their pets like family.

---

## CRITICAL SUCCESS FACTORS

1. **Massive Content Matrix:** 2 species × 400 breeds × 100 conditions × 3 life stages = **240,000 potential pages**, plus symptom checkers, food safety guides, and care guides.
2. **SEO Dominance:** Target "[breed] health issues", "[symptom] in [dogs/cats]", "is [food] toxic to [dogs/cats]", "[breed] senior care", "[condition] treatment".
3. **Zero Runtime AI:** All health content pre-generated into PostgreSQL. Pure SSR.
4. **Trust & Authority:** Clear sourcing, veterinary review badges, emergency warning callouts.
5. **Emotional Design:** Warm, supportive tone that acknowledges the human-animal bond.

---

## CORE TECH STACK (STRICT 2026 STANDARDS)

| Layer | Technology | Version | Notes |
|-------|------------|---------|-------|
| Framework | Next.js | 16.1+ | App Router, `use cache`, ISR |
| Runtime | React | 19 | Server Components |
| Language | TypeScript | 5.7+ | Strict mode |
| Styling | Tailwind CSS | 4.0 | CSS-native `@theme` |
| UI Components | ShadCN/UI | CLI 3.0 | Cards, Accordion, Alert, Tabs |
| Database | PostgreSQL | 16+ | Neon Serverless |
| ORM | Prisma | 6.x | With Accelerate |
| Search | Meilisearch | 1.x | Symptom and condition search |
| Content Gen | External Scripts | - | Claude API with veterinary prompts |

---

## DATABASE ARCHITECTURE

### Primary Models

1. **Species** — Dog, Cat (expandable to birds, rabbits, etc.)
   - Fields: slug, name, latinName, averageLifespan, seniorAge

2. **Breed** — Individual breed profiles
   - Identity: slug, name, speciesId, alternateNames (JSON)
   - Physical: sizeCategory (SMALL, MEDIUM, LARGE, GIANT), weightRange, heightRange
   - Lifespan: averageLifespan, seniorAgeStart
   - Health: geneticPredispositions (JSON array of condition slugs), healthScore (1-10)
   - Care: exerciseNeeds, groomingNeeds, specialConsiderations
   - Content: overview, history, temperament, breedSpecificAdvice
   - Media: imageUrl, galleryImages (JSON)
   - SEO: seo (JSON)

3. **HealthCondition** — Diseases, conditions, issues
   - Identity: slug, name, alternateNames (JSON), speciesIds (array—some affect both)
   - Classification: category (ENUM: ORTHOPEDIC, CARDIAC, DIGESTIVE, NEUROLOGICAL, SKIN, EYE, EAR, DENTAL, CANCER, ENDOCRINE, RESPIRATORY, URINARY, BEHAVIORAL)
   - Severity: severityLevel (MILD, MODERATE, SERIOUS, CRITICAL, EMERGENCY)
   - Content: overview, causes, symptoms (JSON array), diagnosis, treatmentOptions, prognosis, prevention
   - Flags: isEmergency (boolean), requiresVetVisit (boolean)
   - Related: relatedConditions (JSON array of slugs)
   - Media: diagramUrl, symptomsImages (JSON)

4. **BreedCondition** — Junction with breed-specific information
   - Fields: breedId, conditionId
   - Content: breedSpecificNotes, prevalenceRate (percentage), typicalOnsetAge
   - Risk: riskLevel (LOW, MODERATE, HIGH, VERY_HIGH)

5. **Symptom** — Individual symptoms for symptom checker
   - Identity: slug, name, alternateNames (JSON)
   - Classification: bodyArea (HEAD, CHEST, ABDOMEN, LIMBS, SKIN, BEHAVIORAL)
   - Content: description, possibleCauses (JSON array of condition slugs), whenToWorry
   - Flags: isEmergency (boolean)

6. **FoodSafety** — Is [food] safe for pets?
   - Identity: slug, foodName, alternateNames (JSON)
   - Safety: safeForDogs (SAFE, CAUTION, TOXIC, DEADLY), safeForCats (same enum)
   - Content: explanation, symptoms if ingested, whatToDo
   - Dosing: toxicDose (if applicable), safeDose (if applicable)

7. **LifeStageGuide** — Age-specific care guides
   - Fields: breedId, lifeStage (PUPPY_KITTEN, ADULT, SENIOR, GERIATRIC)
   - Content: overview, nutritionGuide, exerciseGuide, healthScreenings, behaviorChanges
   - Milestones: ageRange, typicalMilestones (JSON)

8. **CareGuide** — General care topics
   - Fields: slug, title, speciesId (or null for both), category
   - Categories: NUTRITION, EXERCISE, GROOMING, DENTAL, VACCINATION, BEHAVIOR, END_OF_LIFE
   - Content: overview, stepByStep (JSON), tips, warnings
   - Media: images (JSON), videoUrl

9. **EmergencyProtocol** — What to do in emergencies
   - Fields: slug, title, speciesIds
   - Content: recognizingSigns, immediateActions, whenToCallVet, whatNotToDo
   - Flags: isLifeThreatening (boolean)

### Architectural Notes

- Use JSONB for flexible symptom arrays, treatment options
- Create composite indexes on (speciesId, category), (breedId, conditionId)
- Denormalize species onto breed-level tables for efficient queries
- Full-text search index on condition names, symptoms, food names

---

## EXTERNAL CONTENT GENERATION SYSTEM

### Directory Structure

```
gray-muzzle-generator/
├── src/
│   ├── index.ts
│   ├── generators/
│   │   ├── breed-generator.ts        # Breed profiles
│   │   ├── condition-generator.ts    # Health condition pages
│   │   ├── breed-condition-generator.ts # Breed-specific condition info
│   │   ├── symptom-generator.ts      # Symptom checker entries
│   │   ├── food-safety-generator.ts  # Food toxicity database
│   │   ├── life-stage-generator.ts   # Age-specific guides
│   │   └── care-guide-generator.ts   # General care content
│   ├── prompts/
│   │   ├── system-prompt.ts          # Veterinary writer persona
│   │   ├── condition-prompts/
│   │   │   ├── orthopedic.ts
│   │   │   ├── cardiac.ts
│   │   │   ├── cancer.ts
│   │   │   └── ...
│   │   ├── breed-prompts/
│   │   │   ├── dogs.ts
│   │   │   └── cats.ts
│   │   └── safety-guidelines.ts      # Medical accuracy rules
│   ├── data/
│   │   ├── dog-breeds.json           # AKC + other registries
│   │   ├── cat-breeds.json           # CFA + TICA breeds
│   │   ├── conditions-master.json    # Comprehensive condition list
│   │   ├── toxic-foods.json          # ASPCA poison control data
│   │   └── symptoms-taxonomy.json
│   ├── validators/
│   │   └── schemas.ts                # Strict medical content validation
│   └── db/
│       └── client.ts
├── scripts/
│   ├── seed-breeds.ts
│   ├── seed-conditions.ts
│   ├── generate-breed.ts
│   ├── generate-condition.ts
│   ├── bulk-generate-species.ts
│   └── generate-food-safety.ts
└── package.json
```

### Generation Strategy

1. **Seed Data First:** Import all recognized breeds, conditions, toxic foods
2. **Breed Profiles:** Generate comprehensive breed pages with health predispositions
3. **Condition Pages:** Create condition pages with symptoms, treatment, prevention
4. **Cross-Reference:** Generate breed-specific condition pages (e.g., "Hip Dysplasia in German Shepherds")
5. **Symptom Checker:** Build symptom → condition mapping
6. **Food Safety:** Complete food toxicity database

### System Prompt Guidance

The AI should act as a veterinary health writer with:
- Accurate medical terminology with plain-language explanations
- Clear emergency warnings and "when to see a vet" guidance
- Breed-specific awareness (some breeds have unique considerations)
- Compassionate tone for difficult topics (cancer, end-of-life)
- Conservative advice that errs on the side of "consult your vet"
- NO diagnosis—always guide toward professional veterinary care

### Medical Safety Requirements

- Every emergency condition MUST have prominent warning callout
- Never provide dosing for medications (defer to vet)
- Always include "consult your veterinarian" disclaimers
- Flag content that could be misused to avoid vet visits
- Source claims to veterinary literature where possible

---

## NEXT.JS 16 APPLICATION ARCHITECTURE

### Directory Structure

```
gray-muzzle-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                      # Homepage with search + emergency banner
│   ├── globals.css
│   ├── sitemap.ts
│   │
│   ├── [species]/                    # /dogs or /cats
│   │   ├── page.tsx                  # Species landing
│   │   ├── breeds/
│   │   │   ├── page.tsx              # All breeds listing
│   │   │   └── [breed]/
│   │   │       ├── page.tsx          # Breed profile
│   │   │       ├── health/
│   │   │       │   └── page.tsx      # Breed health overview
│   │   │       └── [condition]/
│   │   │           └── page.tsx      # Breed + condition specific
│   │   ├── conditions/
│   │   │   ├── page.tsx              # All conditions
│   │   │   └── [condition]/
│   │   │       └── page.tsx          # Condition detail
│   │   ├── symptoms/
│   │   │   ├── page.tsx              # Symptom checker landing
│   │   │   └── [symptom]/
│   │   │       └── page.tsx          # Symptom detail
│   │   └── care/
│   │       ├── page.tsx              # Care guides index
│   │       └── [guide]/
│   │           └── page.tsx          # Individual care guide
│   │
│   ├── food-safety/
│   │   ├── page.tsx                  # Food safety search
│   │   └── [food]/
│   │       └── page.tsx              # Individual food page
│   │
│   ├── emergency/
│   │   └── page.tsx                  # Emergency protocols
│   │
│   ├── search/
│   │   └── page.tsx
│   │
│   └── api/
│       ├── search/
│       │   └── route.ts
│       └── revalidate/
│           └── route.ts
│
├── components/
│   ├── ui/                           # ShadCN primitives
│   │
│   ├── features/
│   │   ├── symptom-checker/
│   │   │   ├── symptom-checker.tsx   # Interactive symptom flow
│   │   │   ├── symptom-selector.tsx
│   │   │   └── results-panel.tsx
│   │   ├── food-search/
│   │   │   ├── food-search.tsx       # "Is [x] safe?" search
│   │   │   └── food-results.tsx
│   │   ├── breed-explorer/
│   │   │   ├── breed-grid.tsx
│   │   │   ├── breed-filters.tsx     # Size, life stage, health needs
│   │   │   └── breed-comparison.tsx
│   │   └── condition-navigator/
│   │       ├── condition-list.tsx
│   │       └── body-map.tsx          # Visual symptom selector (future)
│   │
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── species-nav.tsx           # Dogs | Cats toggle
│   │   ├── emergency-banner.tsx      # Persistent emergency CTA
│   │   └── breadcrumbs.tsx
│   │
│   └── presentational/               # Pure leaf components
│       ├── breed-card.tsx
│       ├── condition-card.tsx
│       ├── symptom-tag.tsx
│       ├── severity-badge.tsx        # Mild / Moderate / Serious / Emergency
│       ├── safety-badge.tsx          # Safe ✓ / Caution ⚠ / Toxic ✗
│       ├── species-icon.tsx          # Dog or cat icon
│       ├── life-stage-badge.tsx
│       ├── emergency-callout.tsx     # Red alert box
│       ├── vet-disclaimer.tsx        # Standard disclaimer component
│       ├── treatment-option.tsx
│       └── prevention-tip.tsx
│
├── lib/
│   ├── db.ts
│   ├── queries/
│   │   ├── breeds.ts
│   │   ├── conditions.ts
│   │   ├── symptoms.ts
│   │   └── food-safety.ts
│   └── utils.ts
│
├── stores/
│   ├── symptom-checker-store.ts      # Multi-step symptom flow state
│   └── species-store.ts              # Selected species preference
│
└── prisma/
    └── schema.prisma
```

### Component Architecture

**Feature Components:**
- `symptom-checker/` — Multi-step flow: select symptoms → show possible causes → recommend action
- `food-search/` — Instant search with safety results
- `breed-explorer/` — Filterable grid with health predisposition sorting
- `condition-navigator/` — Category navigation, body-area filtering

**Presentational Components (Pure):**
- `severity-badge.tsx` — Props: level → Renders colored badge
- `safety-badge.tsx` — Props: safety → Renders ✓ / ⚠ / ✗
- `emergency-callout.tsx` — Props: title, message → Renders red alert
- `vet-disclaimer.tsx` — Static disclaimer text (no props)

**State Management:**
- URL State: Species, breed, condition filters
- Server State: All content via Server Components
- Client State: Symptom checker flow, species preference

### Key Page Templates

**Breed Health Page (`/[species]/breeds/[breed]/health`):**
```
┌─────────────────────────────────────────────────┐
│ 🐕 [BREED NAME] Health Guide                    │
│ Understanding common health concerns            │
├─────────────────────────────────────────────────┤
│ HEALTH OVERVIEW                                 │
│ Life Expectancy: X-Y years                      │
│ Senior Age: Starts at X years                   │
│ Overall Health Score: ★★★★☆                    │
├─────────────────────────────────────────────────┤
│ ⚠️ BREED-SPECIFIC CONCERNS                      │
│ ┌─────────────────────────────────────────────┐ │
│ │ [Condition] - HIGH RISK                     │ │
│ │ Brief description, typical onset age        │ │
│ │ [Learn More →]                              │ │
│ └─────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────┐ │
│ │ [Condition] - MODERATE RISK                 │ │
│ │ ...                                         │ │
│ └─────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────┤
│ 🔍 RECOMMENDED HEALTH SCREENINGS               │
│ • Annual: [Tests]                              │
│ • For seniors: [Additional tests]              │
├─────────────────────────────────────────────────┤
│ [AD: Pet Insurance Quote]                       │
├─────────────────────────────────────────────────┤
│ LIFE STAGE GUIDES                              │
│ [Puppy/Kitten] [Adult] [Senior]                │
└─────────────────────────────────────────────────┘
```

**Condition Page (`/[species]/conditions/[condition]`):**
```
┌─────────────────────────────────────────────────┐
│ [CONDITION NAME] in [Dogs/Cats]                 │
│ [Severity Badge: Serious]                       │
├─────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────┐ │
│ │ 🚨 WHEN TO SEEK EMERGENCY CARE              │ │
│ │ [Emergency symptoms that require immediate  │ │
│ │  veterinary attention]                      │ │
│ └─────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────┤
│ OVERVIEW                                        │
│ [What this condition is, who it affects]        │
├─────────────────────────────────────────────────┤
│ SYMPTOMS TO WATCH FOR                           │
│ • [Symptom] • [Symptom] • [Symptom]            │
├─────────────────────────────────────────────────┤
│ CAUSES                                          │
│ [Why this happens]                              │
├─────────────────────────────────────────────────┤
│ DIAGNOSIS                                       │
│ [How vets identify this condition]              │
├─────────────────────────────────────────────────┤
│ TREATMENT OPTIONS                               │
│ [Medical and supportive care options]           │
├─────────────────────────────────────────────────┤
│ PROGNOSIS                                       │
│ [What to expect]                                │
├─────────────────────────────────────────────────┤
│ BREEDS AT HIGHER RISK                           │
│ [Breed Cards with risk levels]                  │
├─────────────────────────────────────────────────┤
│ ⚕️ Always consult your veterinarian for         │
│ diagnosis and treatment of this condition.      │
└─────────────────────────────────────────────────┘
```

**Food Safety Page (`/food-safety/[food]`):**
```
┌─────────────────────────────────────────────────┐
│ Can Dogs/Cats Eat [FOOD]?                       │
├─────────────────────────────────────────────────┤
│ ┌──────────────────┐ ┌──────────────────┐       │
│ │ 🐕 DOGS          │ │ 🐱 CATS          │       │
│ │ [SAFE ✓]         │ │ [TOXIC ✗]        │       │
│ └──────────────────┘ └──────────────────┘       │
├─────────────────────────────────────────────────┤
│ THE DETAILS                                     │
│ [Explanation of why safe/unsafe]                │
├─────────────────────────────────────────────────┤
│ IF YOUR PET ATE [FOOD]                          │
│ [What symptoms to watch for]                    │
│ [When to call poison control]                   │
├─────────────────────────────────────────────────┤
│ 📞 ASPCA Poison Control: 888-426-4435           │
└─────────────────────────────────────────────────┘
```

---

## STYLING REQUIREMENTS (TAILWIND V4)

### Theme Configuration

```css
@import "tailwindcss";

@theme {
  /* Warm, trustworthy palette */
  --color-paw-50: #faf8f6;
  --color-paw-100: #f5f0eb;
  --color-paw-200: #e8ddd2;
  --color-paw-300: #d6c4b2;
  --color-paw-400: #c0a68a;
  --color-paw-500: #a98a6a;
  --color-paw-600: #8f7355;
  --color-paw-700: #765e46;
  --color-paw-800: #614d3b;
  --color-paw-900: #4f4031;
  
  /* Safety/severity colors */
  --color-safe: #059669;
  --color-caution: #d97706;
  --color-danger: #dc2626;
  --color-emergency: #991b1b;
  
  /* Species accent colors */
  --color-dog: #3b82f6;
  --color-cat: #8b5cf6;
}

/* Emergency callout styling */
.emergency-callout {
  background: linear-gradient(135deg, #fef2f2, #fee2e2);
  border-left: 4px solid var(--color-emergency);
}
```

---

## DEPLOYMENT & AUTOMATION

### GitHub Actions Workflow

```yaml
name: Generate Pet Health Content

on:
  schedule:
    - cron: '0 2 * * 3'  # Weekly on Wednesday
  workflow_dispatch:
    inputs:
      species:
        description: 'Species (dogs/cats)'
        required: true
      type:
        description: 'Content type (breed/condition/food)'
        required: true

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - name: Generate content
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          npx tsx scripts/bulk-generate-species.ts ${{ inputs.species }} ${{ inputs.type }}
```

---

## REVENUE OPTIMIZATION

- **Pet Insurance Leads:** High-value lead gen for pet insurance quotes
- **Vet Finder:** Integration with veterinary directory services
- **Pet Pharmacy Affiliates:** Chewy, Petco, 1-800-PetMeds
- **Pet Food Affiliates:** Prescription diet recommendations
- **Emergency Hotline:** Prominent placement of poison control numbers (trust building)

---

## EXPECTED OUTPUT

When executing this prompt, the AI agent should produce:

1. Complete Prisma schema with all pet health models
2. Generator scripts with veterinary-accurate prompts
3. Next.js 16 app with species/breed/condition routes
4. Symptom checker feature component
5. Food safety search feature
6. Component library with medical UI patterns (severity badges, emergency callouts)
7. Tailwind v4 theme with safety-focused colors

**START BUILDING.**
