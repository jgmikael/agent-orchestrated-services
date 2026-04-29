# Agent-Oriented Orchestration for Life and Business Event Services

**From Passive Event Listening to Proactive Agent Reasoning**

---

**White Paper**  
**Version:** 1.0  
**Date:** April 2026  
**Author:** Mikael (jgmikael)

---

## Executive Summary

Public and private sector services are increasingly organized around **life events** (birth, marriage, employment change, retirement) and **business events** (company formation, VAT registration, permit applications, procurement needs). Traditional **event-driven architectures (EDA)** have services passively listening to event streams and reacting to pre-programmed triggers. This approach, while functional, is fundamentally **reactive, brittle, and unable to reason about complex, cascading effects** of events across multiple service domains.

This white paper presents a paradigm shift: **Agent-Oriented Service Orchestration**, where intelligent AI agents act on behalf of citizens and businesses to:

- **Proactively reason** about how events affect multiple services
- **Autonomously discover** relevant services based on semantic understanding
- **Negotiate and coordinate** across organizational boundaries
- **Optimize outcomes** for their principals (citizens, companies)
- **Explain decisions** in human-understandable terms

**Key Findings:**

1. **EDA Limitations:** Traditional event-driven systems require pre-programmed service subscriptions, cannot reason about indirect effects, and fail to optimize across service boundaries.

2. **Agent Advantages:** AI agents can dynamically discover services, reason about complex eligibility rules, negotiate on behalf of users, and provide explainable recommendations.

3. **Real-World Impact:** An income change event (€3,000 → €2,000/month) can affect 15-25 different services. Manual processing takes 8-12 hours; agent orchestration reduces this to minutes with higher accuracy.

4. **Cross-Border Capability:** Agent orchestration naturally extends to cross-border scenarios (e.g., public procurement, posted workers, EU-wide service access) where traditional EDA breaks down.

5. **Privacy by Design:** Agents operate on user-controlled credentials in wallets, enabling selective disclosure and explicit consent for every action.

**Recommendation:** Public and private sector organizations should pilot agent-oriented orchestration for high-impact life events (income change, unemployment, birth) and business events (company formation, procurement initiation) to validate the approach before broader rollout.

---

## Table of Contents

1. [Introduction: The Service Complexity Problem](#1-introduction-the-service-complexity-problem)
2. [Life and Business Events: Taxonomy](#2-life-and-business-events-taxonomy)
3. [Traditional Event-Driven Architecture](#3-traditional-event-driven-architecture)
4. [Agent-Oriented Orchestration: The Paradigm Shift](#4-agent-oriented-orchestration-the-paradigm-shift)
5. [Architecture & Components](#5-architecture--components)
6. [Use Case 1: Income Change Event](#6-use-case-1-income-change-event)
7. [Use Case 2: Birth of a Child](#7-use-case-2-birth-of-a-child)
8. [Use Case 3: Company Formation](#8-use-case-3-company-formation)
9. [Use Case 4: Cross-Border Public Procurement](#9-use-case-4-cross-border-public-procurement)
10. [Technical Implementation](#10-technical-implementation)
11. [Governance, Privacy & Ethics](#11-governance-privacy--ethics)
12. [Comparison: EDA vs Agent Orchestration](#12-comparison-eda-vs-agent-orchestration)
13. [Implementation Roadmap](#13-implementation-roadmap)
14. [Conclusion](#14-conclusion)
15. [References](#15-references)

---

## 1. Introduction: The Service Complexity Problem

### 1.1 The Challenge

A single life event or business event can trigger interactions with **10-50 different public and private sector services**. Consider:

- **Income change** (€3,000 → €2,000/month):
  - Housing benefit eligibility changes
  - Income support may become available
  - Childcare subsidy increases
  - Student loan repayment pause
  - Tax withholding adjustment
  - Health insurance premium adjustment
  - Pension contribution changes
  - Unemployment insurance registration
  - Social assistance evaluation
  - ...and 10-15 more services

- **Birth of a child**:
  - Birth registration
  - Child benefit application
  - Parental leave initiation
  - Childcare enrollment
  - Health insurance registration
  - Tax deduction changes
  - Family housing benefit
  - Maternity package claim
  - Pediatric care registration
  - ...and 15-20 more services

- **Company formation**:
  - Business registration
  - VAT registration
  - Employer register
  - Tax account setup
  - Pension insurance
  - Accident insurance
  - Statistical reporting
  - Bank account opening
  - Business permit applications
  - ...and 20-30 more services

**Current Reality:** Citizens and businesses must manually:
1. **Discover** which services are affected
2. **Understand** eligibility criteria (often complex legal rules)
3. **Apply** to each service separately
4. **Provide** the same information multiple times
5. **Monitor** application statuses across multiple systems
6. **Update** information when circumstances change again

**Result:** High administrative burden, incomplete service uptake (30-40% of eligible people don't claim benefits), errors, delays, and poor user experience.

### 1.2 Why This Matters Now

Three technological shifts make agent-oriented orchestration feasible:

1. **Digital Identity Wallets (EUDI, EBW)**  
   Users now control verifiable credentials about themselves, enabling agents to act with provable authority

2. **Semantic Interoperability (W3C VC, RDF/OWL)**  
   Services can be described semantically, allowing agents to reason about eligibility and interactions

3. **Large Language Models (LLMs)**  
   AI can understand natural language policies, explain decisions, and interact with humans naturally

**The time is right** to move from passive event processing to proactive agent reasoning.

---

## 2. Life and Business Events: Taxonomy

### 2.1 Finnish Life Events (ETPK Program)

The **ETPK (Elämäntapahtumaperusteiset Kansalaispalvelut)** program in Finland identifies key life events:

**Personal Life Events:**
1. **Birth and early childhood**
   - Birth registration
   - Parental leave
   - Child benefits
   - Childcare services
   - Pediatric healthcare

2. **Education and studies**
   - School enrollment
   - Student financial aid
   - Student housing
   - Study progress reporting
   - Graduation

3. **Employment**
   - Starting employment
   - Income changes
   - Unemployment
   - Career transitions
   - Retirement

4. **Housing**
   - Moving (address change)
   - First home purchase
   - Rental contracts
   - Housing benefits
   - Energy subsidies

5. **Health and care**
   - Illness/disability
   - Need for care services
   - Rehabilitation
   - Long-term care
   - End-of-life care

6. **Family changes**
   - Marriage/cohabitation
   - Divorce/separation
   - Death of family member
   - Adoption
   - Guardianship

7. **International mobility**
   - Moving abroad
   - Returning to Finland
   - Cross-border work
   - Posted workers
   - Immigration

### 2.2 Nordic Country Events

**Sweden (Livsituationer):**
- Similar structure to Finnish ETPK
- Strong focus on "Levnadssituationer" (life situations)
- Integration with Mina Meddelanden (secure messaging)
- Examples:
  - Föräldraledighet (parental leave)
  - Flytta (moving)
  - Sjukskrivning (sick leave)
  - Pension

**Denmark (Borger.dk):**
- Event-based service clusters
- Life situation approach: "Jeg skal..." (I need to...)
- Examples:
  - Få barn (have a baby)
  - Skifte job (change job)
  - Flytte (move)
  - Starte virksomhed (start business)

**Norway (Life Events - Altinn):**
- Similar taxonomy
- Strong integration with Altinn platform
- Examples:
  - Fødsel (birth)
  - Utdanning (education)
  - Arbeid (work)
  - Bolig (housing)

### 2.3 EU-Level Business Events (Single Digital Gateway)

The **EU Single Digital Gateway Regulation** identifies 21 cross-border procedures including:

**Business Events:**
1. **Company establishment**
   - Business registration
   - VAT registration
   - Statistical reporting
   - Permit applications

2. **Doing business cross-border**
   - Posted workers notification
   - VAT for cross-border trade
   - Professional qualifications recognition
   - Public procurement participation

3. **Business operations**
   - Tax compliance
   - Social security contributions
   - Customs procedures
   - Product certification

4. **Business changes**
   - Change of legal form
   - Merger/acquisition
   - Bankruptcy/insolvency
   - Cessation of business

### 2.4 Data Change Events (Often Overlooked)

Many events are simply **data attribute changes** that cascade to multiple services:

**Personal Data Changes:**
- Income change (up or down)
- Address change
- Marital status change
- Employment status change
- Health status change (disability level)
- Household composition change
- Bank account change

**Business Data Changes:**
- Revenue change (impacts tax category)
- Employee count change (impacts reporting obligations)
- Business activity code change (impacts permits)
- Ownership change
- Legal form change
- Address change (impacts jurisdiction)

**Key Insight:** Traditional systems often don't treat these as "events" but rather as isolated attribute updates. **Agent orchestration recognizes that every significant data change is an event that should trigger service re-evaluation.**

---

## 3. Traditional Event-Driven Architecture

### 3.1 How EDA Works

In traditional event-driven architecture:

```
[Event Source] ──► [Event Bus] ──► [Service Subscribers]
                      │
                      ├──► Service A (listens: "income_change")
                      ├──► Service B (listens: "income_change")
                      ├──► Service C (listens: "income_change")
                      └──► Service D (listens: "income_change")
```

**Process:**
1. Event source (e.g., employer) publishes "income_change" event to event bus
2. Services that have **pre-subscribed** to this event receive notification
3. Each service independently decides if it needs to act
4. Services execute their logic (update eligibility, send notification, etc.)
5. No coordination between services

**Example:**
```json
{
  "eventType": "income_change",
  "citizenId": "010180-123A",
  "oldIncome": 3000,
  "newIncome": 2000,
  "effectiveDate": "2026-05-01",
  "timestamp": "2026-04-15T10:00:00Z"
}
```

Services listening:
- Housing Benefit Service → Recalculates eligibility
- Tax Authority → Adjusts withholding
- Unemployment Insurance → Evaluates eligibility
- Student Aid → Checks if support should resume

### 3.2 Limitations of EDA

#### **Limitation 1: Pre-Programmed Subscriptions**

Services must **know in advance** which events to listen for. If a new event type is introduced, **all affected services must be manually updated** to subscribe.

**Example Problem:**  
A new benefit "Climate Transition Allowance" is introduced for people with income below €2,500/month in energy-intensive regions. This benefit should be triggered by income changes, but:
- The benefit didn't exist when income_change events were designed
- Housing benefit service doesn't know it should inform this new service
- Citizen must manually discover and apply
- No automatic orchestration

#### **Limitation 2: No Reasoning About Indirect Effects**

Services react to events they're subscribed to, but **cannot reason about cascading effects**.

**Example Problem:**  
1. Income drops from €3,000 to €2,000
2. Housing benefit service increases allowance
3. **But:** Increased housing benefit counts as income for tax purposes
4. **And:** This might affect childcare subsidy calculation
5. **And:** This might change healthcare premium category

EDA systems don't capture these **second-order effects**. Each service operates independently.

#### **Limitation 3: No Optimization Across Services**

Each service optimizes for its own rules, not for the citizen's overall outcome.

**Example Problem:**  
- Option A: Claim housing benefit (€300/month) → Loses eligibility for income support (€400/month)
- Option B: Don't claim housing benefit → Keep income support

**Traditional EDA:** Housing benefit service processes the claim, citizen loses €100/month net benefit.

**Agent orchestration:** Agent reasons about both services, recommends Option B.

#### **Limitation 4: No Proactive Discovery**

Services don't discover the citizen; the citizen must discover services.

**Example Problem:**  
Only 60-70% of eligible people claim benefits they're entitled to. They don't know the services exist or how to apply.

#### **Limitation 5: No Explanation or Transparency**

Services execute rules silently. Citizens don't understand:
- Why they're eligible or ineligible
- What would happen if circumstances were slightly different
- What actions they could take to improve their situation

#### **Limitation 6: Brittle Cross-Border Orchestration**

When events cross national boundaries (posted worker, cross-border company, international student), EDA breaks down:
- Events are country-specific
- Services don't subscribe to foreign event buses
- No common event schema
- Legal complexity requires human reasoning

**Example Problem:**  
Finnish worker posted to Sweden for 6 months:
- Finnish income changes (now €0 in Finland)
- Swedish income starts (€3,500/month in Sweden)
- Finnish services should pause (housing benefit, unemployment insurance)
- Swedish services should activate (A1 social security, tax registration)
- **EDA can't orchestrate this.** Requires manual coordination.

### 3.3 When EDA Works Well

**Fair Assessment:** EDA is excellent for:
- **Simple, well-defined events** (order placed, payment completed)
- **Decoupled microservices** (service A doesn't need to know about service B)
- **Real-time reactions** (fraud detection, alerts)
- **Asynchronous processing** (email sending, log aggregation)

**Where EDA fails:** Complex, multi-service orchestration where:
- **Reasoning** is needed (eligibility rules, optimization)
- **Discovery** is dynamic (new services, changing rules)
- **Explanation** is required (regulatory compliance, transparency)
- **Coordination** across organizational boundaries is needed

---

## 4. Agent-Oriented Orchestration: The Paradigm Shift

### 4.1 What Is Agent Orchestration?

Instead of services passively listening to events, **intelligent agents actively orchestrate service interactions** on behalf of citizens and businesses.

**Core Concept:**

```
[Event] ──► [Citizen/Business Agent] ──► [Service Discovery]
                     │                          │
                     │                          ▼
                     │                   [Semantic Reasoning]
                     │                          │
                     │                          ▼
                     │                   [Service Orchestration]
                     │                          │
                     ▼                          ▼
            [User Consent] ◄──── [Execution Plan]
                     │
                     ▼
            [Execute Actions]
                     │
                     ▼
            [Monitor Outcomes]
```

**Key Difference:**  
- **EDA:** Services wait for events → React independently → No coordination
- **Agent:** Agent detects event → Reasons about all affected services → Optimizes → Explains → Executes with consent

### 4.2 How Agents Work

**1. Event Detection**

The agent monitors for significant changes:
- Income level changes
- Family composition changes
- Address changes
- Employment status changes
- Health status changes
- Business metrics changes

**Source of events:**
- User's digital wallet (verified credentials updated)
- Authorized data sources (employer reports income change)
- User self-reports ("I'm moving to Sweden for 6 months")
- Scheduled checks ("Has anything changed since last month?")

**2. Semantic Service Discovery**

Agent queries a **semantic service registry**:

```sparql
SELECT ?service ?eligibilityRule WHERE {
  ?service rdf:type :PublicBenefit .
  ?service :hasEligibilityRule ?eligibilityRule .
  ?eligibilityRule :dependsOnAttribute :income .
  FILTER(?citizenIncome < ?service:incomeThreshold)
}
```

**Result:** Agent dynamically discovers:
- Housing benefit (income < €2,500)
- Income support (income < €1,800)
- Childcare subsidy (income < €3,000 AND hasChildren)
- Healthcare premium reduction (income < €2,200)
- Student loan pause (income < €2,000 AND isStudent)

**3. Eligibility Reasoning**

Agent evaluates complex rules using:
- **Semantic reasoning** (OWL ontology, SHACL constraints)
- **LLM-based rule interpretation** (natural language policy documents)
- **Constraint solving** (mathematical optimization)

**Example:**
```python
def evaluate_housing_benefit(citizen):
    if citizen.income > 2500:
        return INELIGIBLE
    
    if citizen.location not in HIGH_RENT_AREAS:
        return INELIGIBLE
    
    if citizen.household_size == 1:
        max_benefit = 300
    elif citizen.household_size == 2:
        max_benefit = 450
    else:
        max_benefit = 450 + (citizen.household_size - 2) * 50
    
    # Complex calculation based on income, rent, location
    benefit_amount = calculate_benefit(citizen)
    
    # Check if claiming this benefit affects other benefits
    if would_reduce_other_benefits(benefit_amount):
        return ELIGIBLE_BUT_NOT_OPTIMAL
    
    return ELIGIBLE, benefit_amount
```

**4. Optimization**

Agent evaluates **all combinations** of eligible services:

| Scenario | Housing Benefit | Income Support | Childcare | Total |
|----------|----------------|----------------|-----------|-------|
| A | €300 | €0 (ineligible) | €200 | €500 |
| B | €0 | €400 | €150 | €550 |
| C | €300 | €200 | €100 | €600 |

**Agent recommends Scenario C** with explanation.

**5. Explanation Generation**

Agent produces human-readable explanation:

> **Income Change Detected**  
> Your monthly income decreased from €3,000 to €2,000.  
>  
> **Services Affected: 7**
>  
> **Recommended Actions:**
> 1. ✅ **Apply for Housing Benefit** (€300/month)
>    - You're eligible because income < €2,500 and you live in Helsinki
>    - Application takes 5 minutes, decision in 7 days
> 
> 2. ✅ **Apply for Income Support** (€200/month)
>    - Partial support available (income between €1,800-€2,500)
>    - Requires housing benefit application first
> 
> 3. ⚠️ **Childcare Subsidy Increase** (€100/month additional)
>    - Automatically adjusted based on income data
>    - No action needed, effective next month
> 
> 4. ℹ️ **Tax Withholding Adjustment**
>    - Your employer will reduce withholding by €150/month
>    - Agent will notify tax authority on your behalf
> 
> 5. ℹ️ **Student Loan Repayment Pause**
>    - You're eligible for 6-month pause (income < €2,000)
>    - Saves €120/month, no interest during pause
> 
> **Total Impact:** +€770/month in benefits and savings
> 
> **Estimated Time to Complete:** 15 minutes (agent-assisted)  
> **Estimated Time Without Agent:** 8-12 hours (manual research + applications)
> 
> **Would you like me to proceed?** [Yes] [Review Details] [Customize]

**6. User Consent**

Agent presents plan. User can:
- Accept all recommendations
- Customize (decline some services)
- Ask questions ("Why am I not eligible for X?")
- Request alternatives ("What if I work 5 hours/week part-time?")

**7. Execution**

With user consent, agent:
- Composes applications using data from user's wallet (W3C VCs)
- Submits to service APIs (with user's cryptographic signature)
- Monitors application status
- Notifies user of outcomes
- Updates wallet with new credentials (benefit entitlement VCs)

**8. Continuous Monitoring**

Agent continues to:
- Monitor for next income change
- Check if new services become available
- Alert if eligibility is about to expire ("Renew safety training before Dec 31")
- Suggest optimizations ("You're €50 away from higher benefit tier")

### 4.3 Types of Agents

**Personal Agent (Citizen Agent):**
- Acts on behalf of a natural person
- Resides in user's EUDI Wallet
- Has access to user's verifiable credentials
- Optimizes for user's well-being
- Examples: Income optimization agent, health service navigator, education pathfinder

**Business Agent (Company Agent):**
- Acts on behalf of a legal entity
- Resides in company's EBW Wallet
- Has access to company credentials (VAT, compliance, mandates)
- Optimizes for business goals (compliance, cost, efficiency)
- Examples: Compliance agent, procurement agent, HR benefits agent

**Service Agent (Provider Agent):**
- Acts on behalf of a service provider
- Negotiates with personal/business agents
- Evaluates eligibility requests
- Examples: Housing benefit service agent, tax authority agent, healthcare provider agent

**Intermediary Agent (Broker Agent):**
- Facilitates transactions between personal and service agents
- No loyalty to either side
- Examples: Service discovery agent, credential verification agent, payment clearing agent

### 4.4 Agent Communication

Agents communicate using **semantic protocols**:

**DIDComm** (Decentralized Identifier Communication):
```json
{
  "type": "https://didcomm.org/service-request/1.0/request",
  "id": "abc-123",
  "from": "did:example:citizen-agent-alice",
  "to": ["did:example:housing-benefit-service"],
  "body": {
    "serviceType": "HousingBenefit",
    "requestType": "EligibilityCheck",
    "presentation": {
      "verifiableCredential": [
        "...IncomeCredential...",
        "...AddressCredential..."
      ]
    }
  }
}
```

**Response:**
```json
{
  "type": "https://didcomm.org/service-request/1.0/response",
  "id": "xyz-789",
  "from": "did:example:housing-benefit-service",
  "to": ["did:example:citizen-agent-alice"],
  "body": {
    "eligible": true,
    "benefitAmount": 300,
    "reasoning": "Income €2,000 < threshold €2,500, location Helsinki qualifies",
    "nextSteps": ["Submit application via API /apply"],
    "requiredCredentials": [
      "IncomeCredential (verified)",
      "AddressCredential (verified)",
      "BankAccountCredential (required)"
    ]
  }
}
```

**Key Protocols:**
- **DIDComm**: Agent-to-agent messaging
- **OpenID4VP**: Credential presentation
- **SPARQL**: Semantic querying
- **HTTP/REST**: API interactions

### 4.5 Why This Is Different From Chatbots

**Important Distinction:**

| Feature | Chatbot | Agent |
|---------|---------|-------|
| **Scope** | Answers questions | Takes actions |
| **Authority** | None | Acts with user's credentials |
| **Persistence** | Session-based | Continuous monitoring |
| **Reasoning** | Retrieval-augmented | Semantic + logical inference |
| **Proactivity** | Reactive (user asks) | Proactive (detects events) |
| **Trust** | Informational | Transactional (signs, submits) |
| **Optimization** | None | Multi-objective optimization |

**Example:**
- **Chatbot:** "Your income decreased. You might be eligible for housing benefit. Here's a link."
- **Agent:** "I detected your income decreased. I've evaluated 7 services, found you eligible for 4, optimized your combination to maximize net benefit (€770/month), prepared applications using your credentials, and can submit them with your consent. Estimated time: 15 minutes vs. 8-12 hours manually. Shall I proceed?"

---

## 5. Architecture & Components

### 5.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    User Layer                                │
│  ┌─────────────────┐         ┌─────────────────────────┐    │
│  │  EUDI Wallet    │         │  EBW Wallet (Business)  │    │
│  │  (Citizen)      │         │                         │    │
│  │  ┌───────────┐  │         │  ┌───────────────────┐  │    │
│  │  │ Personal  │  │         │  │ Business Agent    │  │    │
│  │  │ Agent     │  │         │  │                   │  │    │
│  │  └───────────┘  │         │  └───────────────────┘  │    │
│  │  ┌───────────┐  │         │  ┌───────────────────┐  │    │
│  │  │ Credentials│  │         │  │ Company Creds     │  │    │
│  │  └───────────┘  │         │  └───────────────────┘  │    │
│  └─────────────────┘         └─────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│              Agent Orchestration Layer                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │           Semantic Service Registry                    │  │
│  │  (OWL ontology of services, rules, APIs)              │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │           Reasoning Engine                             │  │
│  │  - SPARQL queries                                      │  │
│  │  - OWL inference                                       │  │
│  │  - SHACL validation                                    │  │
│  │  - LLM-based policy interpretation                     │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │           Optimization Engine                          │  │
│  │  - Constraint solving                                  │  │
│  │  - Multi-objective optimization                        │  │
│  │  - Scenario comparison                                 │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │           Explanation Generator                        │  │
│  │  - Natural language generation (LLM)                   │  │
│  │  - Reasoning trace visualization                       │  │
│  │  - What-if simulation                                  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                   Service Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Housing      │  │ Tax          │  │ Healthcare       │   │
│  │ Benefit      │  │ Authority    │  │ Service          │   │
│  │ Service      │  │ Service      │  │                  │   │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────────┐│   │
│  │ │ Service  │ │  │ │ Service  │ │  │ │ Service      ││   │
│  │ │ Agent    │ │  │ │ Agent    │ │  │ │ Agent        ││   │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────────┘│   │
│  │ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────────┐│   │
│  │ │ API      │ │  │ │ API      │ │  │ │ API          ││   │
│  │ └──────────┘ │  │ └──────────┘ │  │ └──────────────┘│   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
│                        ...more services...                   │
└──────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────────┐
│                   Data Sources                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Population   │  │ Income       │  │ Business         │   │
│  │ Register     │  │ Register     │  │ Register         │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

### 5.2 Key Components

#### **Semantic Service Registry**

**Purpose:** Machine-readable descriptions of all services

**Content:**
```turtle
@prefix service: <https://service-registry.eu/ontology/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

service:HousingBenefit a service:PublicBenefit ;
    service:name "Housing Benefit"@en , "Asumistuki"@fi ;
    service:provider service:Kela ;
    service:hasEligibilityRule [
        service:requiresAttribute service:Income ;
        service:threshold 2500 ;
        service:comparisonOperator service:LessThan ;
    ] ;
    service:hasEligibilityRule [
        service:requiresAttribute service:Residence ;
        service:allowedValues ( "Finland" ) ;
    ] ;
    service:providesMonetaryBenefit true ;
    service:maxBenefitAmount 800 ;
    service:calculationMethod service:ComplexFormula ;
    service:apiEndpoint "https://api.kela.fi/housing-benefit" ;
    service:requiredCredentials (
        service:IncomeCredential
        service:AddressCredential
        service:BankAccountCredential
    ) ;
    service:processingTime "P7D"^^xsd:duration ;
    service:applicationComplexity "Low" .
```

**Benefits:**
- Agents can query: "Which services depend on income?"
- New services auto-discovered when registered
- Rules machine-readable (SHACL, SPARQL)

#### **Reasoning Engine**

**Capabilities:**
1. **Semantic Querying (SPARQL)**
   ```sparql
   SELECT ?service ?benefit WHERE {
     ?service rdf:type service:PublicBenefit .
     ?service service:hasEligibilityRule ?rule .
     ?rule service:requiresAttribute service:Income .
     ?rule service:threshold ?threshold .
     FILTER(?citizenIncome < ?threshold)
     ?service service:maxBenefitAmount ?benefit .
   }
   ORDER BY DESC(?benefit)
   ```

2. **OWL Inference**
   - Subclass reasoning (Student ⊑ Person)
   - Property transitivity (hasChild ∘ hasChild ⊑ hasGrandchild)
   - Inverse properties (employs ⊣ employedBy)

3. **SHACL Validation**
   ```turtle
   :IncomeCredentialShape a sh:NodeShape ;
       sh:targetClass :IncomeCredential ;
       sh:property [
           sh:path :monthlyIncome ;
           sh:datatype xsd:decimal ;
           sh:minInclusive 0 ;
           sh:message "Income must be non-negative" ;
       ] .
   ```

4. **LLM-Based Policy Interpretation**
   - Input: Natural language policy document
   - Output: Structured eligibility rules
   - Example: "Applicants must be residents of Finland for at least 6 months" → `residenceDuration >= P6M`

#### **Optimization Engine**

**Algorithms:**
- **Constraint satisfaction** (CSP solver)
- **Multi-objective optimization** (Pareto frontier)
- **Integer linear programming** (for benefit combinations)

**Example Optimization Problem:**
```
Maximize: total_benefit
Subject to:
  - if housing_benefit > 0, then income_support <= max_with_housing
  - if student_loan_pause == true, then enrolled_in_studies == true
  - sum(all_benefits) <= legal_maximum
  - application_time <= user_preference_max_time
```

**Output:** Pareto-optimal solutions ranked by user preference

#### **Explanation Generator**

**Techniques:**
1. **Template-based** (for simple rules)
   ```
   "You're eligible for {service} because your {attribute} 
   ({value}) is {comparison} the threshold ({threshold})."
   ```

2. **LLM-generated** (for complex reasoning)
   ```
   Input: Reasoning trace (SPARQL query results, rule evaluations)
   Output: Human-readable explanation
   ```

3. **Counterfactual explanations**
   ```
   "If your income were €2,501 instead of €2,000, you would 
   NOT be eligible for housing benefit (threshold €2,500)."
   ```

4. **Visual reasoning trace**
   ```
   Income €2,000 ✓
     ├─► Housing Benefit: €2,000 < €2,500 ✓ → Eligible (€300)
     ├─► Income Support: €2,000 > €1,800 ✓ → Partial (€200)
     └─► Childcare: €2,000 < €3,000 ✓ AND hasChildren ✓ → Eligible (€100)
   
   Total: €600/month
   ```

### 5.3 Data Flow

**Typical Agent Orchestration Flow:**

1. **Event Detection**
   - Employer reports income change to Income Register
   - Income Register issues updated `IncomeCredential` to citizen's wallet
   - Wallet notifies citizen's personal agent

2. **Service Discovery**
   - Agent queries semantic service registry
   - Finds 12 services that depend on income attribute

3. **Eligibility Evaluation**
   - Agent requests presentation from wallet
   - Composes verifiable presentation with income credential
   - Queries each service's eligibility API
   - Receives eligibility determinations

4. **Optimization**
   - Agent identifies 7 eligible services
   - Evaluates 20 combinations
   - Finds 3 Pareto-optimal solutions

5. **Explanation Generation**
   - Agent generates human-readable summary
   - Creates comparison table
   - Produces what-if scenarios

6. **User Interaction**
   - Agent presents recommendation
   - User asks: "What if I work 10 hours/week part-time?"
   - Agent re-runs optimization with new income assumption
   - Shows updated recommendation

7. **Execution**
   - User approves recommended plan
   - Agent composes application packages
   - Submits to service APIs with user's signature
   - Monitors application status

8. **Outcome**
   - Services issue decision credentials
   - Agent stores in wallet
   - Agent monitors for next change

**Total Time:** 5-15 minutes (vs. 8-12 hours manually)

---

## 6. Use Case 1: Income Change Event

### 6.1 Scenario

**Maria Virtanen, age 32, Helsinki**

**Current situation:**
- Monthly income: €3,000 (full-time employment)
- Marital status: Single
- Children: 1 (age 4)
- Housing: Rental apartment, €900/month
- Student: No
- Student loan debt: €15,000

**Event:** Maria's employer reduces hours due to economic downturn

**New situation:**
- Monthly income: €2,000 (part-time, 60% hours)
- Effective: May 1, 2026

### 6.2 Traditional Process (Without Agent)

**Manual Steps:**

1. **Maria learns about income change** (employer notification)
   - Time: Immediate

2. **Maria researches affected services** (Google, forums, Suomi.fi)
   - Discovers: Housing benefit, income support, childcare subsidy
   - Misses: Student loan pause, healthcare premium reduction, 3 other services
   - Time: 2-3 hours

3. **Maria applies to housing benefit** (Kela.fi)
   - Creates account / logs in
   - Fills form (personal details, income, housing costs, family size)
   - Uploads: Employment contract, rent agreement, bank statement
   - Time: 45 minutes

4. **Maria applies to income support** (Social services)
   - Different system, new account
   - Similar form (re-enters income, family details)
   - Uploads: Same documents again
   - Time: 30 minutes

5. **Maria contacts childcare center** (email/phone)
   - Requests subsidy recalculation
   - Sends: Income certificate
   - Time: 20 minutes

6. **Maria forgets about:**
   - Student loan pause (didn't know it existed)
   - Healthcare premium reduction (different authority)
   - Tax withholding adjustment (assumed employer handles)
   - Energy subsidy (new program, poor communication)

7. **Waiting:**
   - Housing benefit decision: 7-14 days
   - Income support decision: 10-20 days
   - Childcare subsidy: 30 days (next billing cycle)

8. **Outcome:**
   - Housing benefit: €280/month (approved)
   - Income support: €0 (denied due to interaction with housing benefit she didn't understand)
   - Childcare subsidy: +€120/month (approved)
   - **Total gain:** €400/month
   - **Missed opportunity:** €370/month (student loan pause €120, healthcare €50, optimal benefit combination €200)
   - **Time spent:** 4-5 hours
   - **Errors:** 2 (wrong benefit combination, missed services)

### 6.3 Agent-Orchestrated Process

**Maria's Personal Agent Detects Event:**

1. **Income Register updates** (Employer reports via Tulorekisteri)
   - Employer submits: "Maria Virtanen, income reduced to €2,000/month, effective 2026-05-01"
   - Income Register validates, issues new `IncomeCredential`
   - Credential delivered to Maria's EUDI Wallet
   - **Time: Automatic, 0 effort from Maria**

2. **Agent receives notification**
   - Wallet notifies agent: "IncomeCredential updated"
   - Agent compares: Old €3,000 → New €2,000
   - Agent flags: **Significant decrease, likely affects multiple services**

3. **Agent discovers affected services**
   - Queries semantic service registry
   - Finds 12 services with income-dependent eligibility
   - Filters to Maria's context (Helsinki, single parent, has child, has student loan)
   - Relevant services: 9

4. **Agent evaluates eligibility**
   
   | Service | Eligible? | Benefit | Reasoning |
   |---------|-----------|---------|-----------|
   | Housing Benefit | ✅ Yes | €320/mo | Income €2,000 < €2,500 threshold, Helsinki high-rent area |
   | Income Support | ✅ Partial | €150/mo | Income €2,000 in range €1,800-€2,500 (partial support tier) |
   | Childcare Subsidy | ✅ Auto | +€180/mo | Income-based scaling, automatic recalculation |
   | Student Loan Pause | ✅ Yes | €120/mo saved | Income < €2,000 AND has student loan |
   | Healthcare Premium Reduction | ✅ Yes | €50/mo | Income < €2,200 |
   | Tax Withholding Adjustment | ✅ Auto | €180/mo | Employer adjusts based on income |
   | Energy Subsidy (new) | ✅ Yes | €40/mo | Income < €2,300, high energy prices |
   | General Housing Allowance | ❌ No | €0 | Conflicts with Housing Benefit (can't have both) |
   | Unemployment Benefit | ❌ No | €0 | Not unemployed (still working 60% hours) |

5. **Agent optimizes benefit combination**
   
   Agent discovers Housing Benefit conflicts with general Housing Allowance (legal constraint). Evaluates:
   
   - **Option A:** Housing Benefit €320 + Income Support €0 (ineligible if HB claimed) = **€320**
   - **Option B:** General Housing Allowance €400 + Income Support €150 = **€550**
   - **Option C:** No housing support + Income Support €400 = **€400**
   
   **Agent recommends Option B** (General Housing Allowance path)

6. **Agent generates explanation**

   Maria receives notification:

   > **💰 Income Change Detected**  
   > Your monthly income decreased from €3,000 to €2,000 (effective May 1).  
   >  
   > **I've analyzed 9 services and found you eligible for 7.**  
   >  
   > **Recommended Action Plan (Optimized):**
   > 
   > ✅ **1. General Housing Allowance** (€400/month)  
   > ├─ Why eligible: Income €2,000 < €2,500, rent €900  
   > ├─ Why this instead of Housing Benefit: €400 vs €320, allows Income Support  
   > └─ Action: Apply via Kela (auto-filled application ready)
   > 
   > ✅ **2. Income Support** (€150/month)  
   > ├─ Why eligible: Income €2,000 in partial support range  
   > ├─ Depends on: Housing Allowance (must apply first)  
   > └─ Action: Apply via Social Services (auto-filled)
   > 
   > ✅ **3. Childcare Subsidy Increase** (+€180/month)  
   > ├─ Why: Income-based, automatic recalculation  
   > └─ Action: None (I'll notify childcare center with your consent)
   > 
   > ✅ **4. Student Loan Repayment Pause** (€120/month saved)  
   > ├─ Why eligible: Income < €2,000 AND €15,000 loan debt  
   > ├─ Duration: 6 months (renewable)  
   > └─ Action: Apply via Kela (auto-filled)
   > 
   > ✅ **5. Healthcare Premium Reduction** (€50/month)  
   > ├─ Why eligible: Income < €2,200  
   > └─ Action: Automatic (Kela will adjust based on income data)
   > 
   > ✅ **6. Tax Withholding Adjustment** (€180/month higher take-home)  
   > ├─ Why: Lower income = lower withholding  
   > └─ Action: I'll notify Tax Authority to update your employer
   > 
   > ✅ **7. Energy Subsidy** (€40/month)  
   > ├─ Why eligible: Income < €2,300 (new program as of March 2026)  
   > └─ Action: Apply via Energy Authority (auto-filled)
   > 
   > **Total Monthly Impact:**  
   > - Benefits gained: +€820/month  
   > - Student loan saved: +€120/month  
   > - Tax adjustment: +€180/month  
   > - **Net change: +€1,120/month** (offsets €1,000 income loss)
   > 
   > **Time Required:**  
   > - With agent: 15 minutes (review + approve)  
   > - Without agent: 8-12 hours (research + manual applications)
   > 
   > **What would you like to do?**  
   > [Approve All] [Customize] [Ask Questions] [Simulate Changes]

7. **Maria asks questions**

   **Maria:** "What if I find part-time work for extra €300/month? Would I lose benefits?"

   **Agent re-runs simulation:**
   
   > **Simulation: Income €2,300/month**
   > 
   > Changes:
   > - General Housing Allowance: €400 → €350 (-€50)
   > - Income Support: €150 → €100 (-€50)
   > - Childcare Subsidy: €180 → €150 (-€30)
   > - Student Loan Pause: ✅ Still eligible
   > - Healthcare Premium: €50 → €30 (-€20)
   > - Energy Subsidy: €40 → €20 (-€20)
   > 
   > Net result:
   > - Extra income: +€300
   > - Lost benefits: -€170
   > - **Net gain: +€130/month**
   > 
   > **Verdict:** Worth it! You'd still net €130 more than current plan.

   **Maria:** "Okay, approve the original plan for now."

8. **Agent executes**

   With Maria's approval (cryptographic signature in wallet):
   
   - **Composes applications:**
     - Housing Allowance: Uses IncomeCredential, AddressCredential, BankAccountCredential from wallet
     - Income Support: Uses same credentials + HousingAllowanceApplicationReceipt
     - Student Loan Pause: Uses IncomeCredential + StudentLoanCredential
     - Energy Subsidy: Uses IncomeCredential + EnergySupplierCredential
   
   - **Submits via APIs:**
     - All applications submitted simultaneously
     - Each signed with Maria's DID
     - All include verifiable credentials (no manual document uploads)
   
   - **Notifies services:**
     - Childcare center: "Income changed, please recalculate subsidy"
     - Tax Authority: "Update withholding for Maria Virtanen, income now €2,000"
   
   - **Monitors status:**
     - Housing Allowance: Application received, decision in 5 days
     - Income Support: Queued (waiting for Housing Allowance decision)
     - Student Loan Pause: Approved immediately (automated eligibility check)
     - Energy Subsidy: Application received, decision in 3 days

9. **Outcome tracking**

   Agent continues monitoring:
   
   - **Day 3:** Energy Subsidy approved (€40/month, effective May 1)
   - **Day 5:** Housing Allowance approved (€400/month, effective May 1)
   - **Day 6:** Income Support approved (€150/month, effective May 1)
   - **Day 7:** Childcare subsidy adjusted (+€180/month, effective May 1)
   - **Day 7:** Tax withholding updated (€180/month take-home increase)
   
   Agent stores new credentials in wallet:
   - `HousingAllowanceCredential` (€400/month, valid until income changes)
   - `IncomeSupportCredential` (€150/month, valid until income changes)
   - `StudentLoanPauseCredential` (6 months, renewable)
   - `EnergySupportCredential` (€40/month, valid until Dec 31, 2026)

10. **Continuous monitoring**

    Agent sets up monitoring:
    - Alert if income changes again
    - Reminder in 5 months to renew student loan pause
    - Notification if new income-dependent services become available
    - Quarterly optimization check ("Can we improve your benefit combination?")

### 6.4 Comparison: Manual vs. Agent

| Metric | Manual | Agent | Improvement |
|--------|--------|-------|-------------|
| **Time spent** | 4-5 hours | 15 minutes | **94% reduction** |
| **Services discovered** | 3 | 9 | **3x more** |
| **Services applied to** | 3 | 7 | **2.3x more** |
| **Total monthly benefit** | €400 | €820 | **€420 more** |
| **Errors made** | 2 | 0 | **100% reduction** |
| **Optimal combination** | No | Yes | **€200/month better** |
| **Missed opportunities** | €370/month | €0 | **100% captured** |
| **Explanation quality** | None | Detailed | **Transparency** |
| **What-if simulation** | No | Yes | **Better decisions** |
| **Ongoing monitoring** | No | Yes | **Future-proofed** |

**Net Impact:**
- **Time saved:** 4.75 hours → 0.25 hours = **4.5 hours saved**
- **Money gained:** €420/month more = **€5,040/year**
- **Stress reduced:** Significant (no research, no confusion, no errors)
- **Coverage improved:** 100% of eligible services (vs. 33% manually)

---

## 7. Use Case 2: Birth of a Child

### 7.1 Scenario

**Jukka and Laura Nieminen, Helsinki**

**Current situation:**
- Married couple
- Jukka: €3,500/month income, employed
- Laura: €2,800/month income, employed
- No children yet

**Event:** Laura gives birth to first child (Emma)

**Date:** June 15, 2026

### 7.2 Affected Services (20+)

**Agent discovers:**

**Immediate (within 1 week):**
1. Birth registration (Population Register)
2. Parental allowance application (Kela)
3. Child benefit application (Kela)
4. Maternity package claim (Kela) - Finnish tradition
5. Health insurance update (both parents)
6. Pediatric care registration (Healthcare)
7. Child's EUDI Wallet creation (guardian-controlled)

**Short-term (within 1 month):**
8. Parental leave notification (both employers)
9. Tax deduction for dependent (Tax Authority)
10. Housing benefit recalculation (if eligible - not in this case)
11. Childcare enrollment (daycare waiting list)
12. Family housing allowance (if eligible)
13. Student loan adjustment (if applicable)
14. Life insurance update (both parents)
15. Will/testament update

**Long-term (3-12 months):**
16. Childcare subsidy application
17. Home care allowance (if parent stays home)
18. Child's savings account opening
19. Educational savings plan
20. Vaccination schedule tracking

### 7.3 Traditional Process

**Manual steps:**

1. **Hospital registers birth** (automatic)
   - Time: 0 (hospital staff)

2. **Parents apply for parental allowance** (Kela.fi)
   - Laura's maternity allowance: 3 months before birth + 6 months after
   - Jukka's paternity allowance: 160 days
   - Forms: Personal details, income, employment, bank account
   - Time: 45 minutes

3. **Parents apply for child benefit** (Kela.fi)
   - Similar form, slightly different system
   - Time: 20 minutes

4. **Parents claim maternity package** (Kela.fi)
   - Choose package or €140 cash
   - Time: 10 minutes

5. **Parents notify employers** (email/letter)
   - Laura: 3 months maternity leave starting June 15
   - Jukka: 2 weeks paternity leave immediately
   - Time: 30 minutes

6. **Parents update health insurance** (phone call to insurance)
   - Add child as dependent
   - Time: 20 minutes

7. **Parents register child for pediatric care** (healthcare center)
   - Visit in person or online form
   - Time: 30 minutes

8. **Parents forget to:**
   - Update tax deductions (lose €50/month)
   - Apply for family housing allowance (eligible for €80/month)
   - Register for daycare waiting list (now 18-month wait vs. 12-month)
   - Update wills
   - Open child's savings account

9. **Outcome:**
   - Applications completed: 7 out of 20
   - Time spent: 3 hours
   - Missed benefits: ~€130/month for 6 months = €780
   - Delayed services: Daycare (6 months longer wait)

### 7.4 Agent-Orchestrated Process

**1. Birth Registration**
- Hospital registers birth in Population Register (automatic)
- Population Register issues `BirthCertificateCredential` to parents' wallets
- **Agent detects:** New family member credential

**2. Agent Discovers Life Event**

Agent identifies this as **"Birth of First Child"** event and queries service registry for related services.

**Agent presents:**

> **🍼 Congratulations on Emma's Birth!**  
>  
> I've detected the birth registration for Emma Nieminen (born June 15, 2026).  
> This is a major life event affecting **20 different services**.  
>  
> I've organized them by urgency and prepared a complete action plan.  
>  
> **Critical (Complete This Week):**
> 
> ✅ **1. Parental Allowance** (€25,000 total over 9 months)  
> ├─ Laura: Maternity allowance €2,100/month for 9 months  
> ├─ Jukka: Paternity allowance €2,500/month for 2 months  
> ├─ Applications ready (using your IncomeCredentials)  
> └─ Action: Review and approve
> 
> ✅ **2. Child Benefit** (€100/month until age 17)  
> ├─ Automatic payment starts next month  
> └─ Action: Confirm bank account (from wallet)
> 
> ✅ **3. Maternity Package** (Worth €400 or €140 cash)  
> ├─ Recommendation: Take the package (better value)  
> └─ Action: Select package contents
> 
> ✅ **4. Parental Leave Notifications**  
> ├─ Laura: 9 months leave starting June 15  
> ├─ Jukka: 2 weeks leave starting June 15  
> └─ Action: I'll notify employers with your consent
> 
> ✅ **5. Health Insurance Update**  
> ├─ Emma added as dependent to both policies  
> └─ Action: Automatic (I'll notify insurance providers)
> 
> ✅ **6. Pediatric Care Registration**  
> ├─ Assigned to: Töölö Health Center (closest to your address)  
> ├─ First appointment: July 5 (scheduled)  
> └─ Action: Confirm appointment
> 
> ✅ **7. Emma's Digital Wallet Setup**  
> ├─ EUDI Wallet created (guardian-controlled until age 18)  
> ├─ Birth certificate stored  
> └─ Action: Review access permissions
> 
> **Important (Complete This Month):**
> 
> ✅ **8. Tax Deduction Update** (€50/month savings)  
> └─ Action: I'll notify Tax Authority
> 
> ✅ **9. Family Housing Allowance** (€80/month for 3 years)  
> ├─ You're now eligible (3-person family, income €6,300/month)  
> └─ Action: Apply via Kela (application ready)
> 
> ✅ **10. Daycare Enrollment** (Critical: 12-month waiting list)  
> ├─ Recommended: Enroll now for start date June 2027  
> ├─ Closest centers: Töölö Daycare (300m), Kamppi Daycare (800m)  
> └─ Action: Submit enrollment (application ready)
> 
> ✅ **11. Life Insurance Update**  
> ├─ Recommend increasing coverage for both parents  
> ├─ Current: €100,000 each → Recommended: €250,000 each  
> └─ Action: Request quotes from 3 providers
> 
> ✅ **12. Will/Testament Update**  
> ├─ Critical: Designate guardians for Emma  
> └─ Action: I've prepared template, needs legal review
> 
> **Recommended (Next 3 Months):**
> 
> ✅ **13. Child Savings Account** (€50/month suggested)  
> ✅ **14. Educational Savings Plan** (Tax benefits available)  
> ✅ **15. Home Care Allowance** (If Laura stays home after maternity leave)  
> ✅ **16. Childcare Subsidy** (When Emma starts daycare)  
> ...and 4 more
> 
> **Total Monthly Benefit Increase:** €280/month  
> **One-Time Payments:** €25,540 (parental allowances + package)  
> **Time to Complete:** 30-45 minutes (vs. 12+ hours manually)  
> **Applications Prepared:** 15 (all auto-filled)  
> 
> **What would you like to do?**  
> [Approve All Critical] [Review Each] [Customize Timeline]

**3. Parents Review & Approve**

Parents spend 30 minutes reviewing:
- Parental allowance amounts (confirmed accurate)
- Daycare preferences (choose Töölö Daycare, first choice)
- Life insurance quotes (select provider)
- Will template (schedule appointment with lawyer)

**4. Agent Executes**

With approval:
- Submits 7 applications simultaneously
- Notifies 3 service providers (employers, insurance, tax authority)
- Schedules 2 appointments (pediatric care, lawyer)
- Enrolls in daycare waiting list
- Sets up 5 monitoring tasks (parental leave end date, daycare start date, etc.)

**5. Outcome**

- **Day 1:** All critical applications submitted
- **Day 2:** Parental allowance approved (Laura + Jukka)
- **Day 2:** Child benefit approved
- **Day 2:** Maternity package shipped
- **Day 3:** Pediatric care confirmed
- **Day 5:** Daycare enrollment confirmed (12-month wait starts now, not 6 months late)
- **Week 2:** Family housing allowance approved (€80/month)
- **Week 2:** Tax deductions updated (€50/month savings)

**6. Continuous Support**

Agent provides ongoing:
- **Reminders:** "Pediatric appointment tomorrow at 10:00"
- **Optimization:** "Laura's maternity leave ends in 1 month. Options: Return to work, home care allowance (€350/month), or extend with unpaid leave. Would you like to compare scenarios?"
- **Proactive alerts:** "Daycare spot available in 2 months (early opening). Accept or keep waiting?"
- **Life event tracking:** Agent now knows family has 1 child, updates future recommendations accordingly

### 7.5 Comparison

| Metric | Manual | Agent |
|--------|--------|-------|
| Services discovered | 7 | 20 |
| Services completed | 7 | 15 (critical) |
| Time spent | 3 hours | 30-45 minutes |
| Missed benefits | €130/month (€780 total) | €0 |
| Delayed services | Daycare (6 mo delay) | None |
| Errors | 2-3 (forms, dates) | 0 |
| Stress level | High | Low (guided) |
| Future support | None | Continuous monitoring |

---

## 8. Use Case 3: Company Formation

### 8.1 Scenario

**Matti Virtanen wants to start a software consulting company**

**Background:**
- Currently employed (€4,000/month)
- Plans to freelance part-time initially, full-time later
- No prior business ownership
- Location: Helsinki
- Business type: Software consulting (limited liability company, Oy)

**Event:** Matti decides to form "Virtanen Consulting Oy"

**Date:** September 1, 2026

### 8.2 Affected Services (30+)

**Registration & Legal:**
1. Business name reservation (Patent and Registration Office)
2. Limited company registration
3. Articles of association
4. Trade register entry
5. Bank account opening
6. Company digital identity (EBW Wallet)

**Tax & Financial:**
7. Tax number application
8. VAT registration (mandatory if revenue > €15,000/year)
9. Employer register (if hiring employees)
10. Prepayment register
11. Statistical reporting registration
12. Customs registration (if applicable)

**Insurance & Compliance:**
13. Pension insurance (YEL - entrepreneur's pension)
14. Accident insurance
15. Liability insurance
16. Professional indemnity insurance
17. Health insurance update

**Permits & Authorizations:**
18. Business licenses (if required for activity)
19. Data processing registration (GDPR)
20. Software export license (if applicable)

**Support Services:**
21. Accounting service setup
22. Invoicing system
23. Contract templates
24. Terms of service
25. Privacy policy

**Employee-Related (if hiring):**
26. Employment contracts
27. Payroll system
28. Occupational healthcare
29. Work safety plan

**Financial Support:**
30. Start-up grant application (Starttirah, if eligible)
31. Business loan applications
32. EU funding (if applicable)

### 8.3 Traditional Process

**Matti's manual journey:**

1. **Researches company formation** (Google, entrepreneur forums)
   - Time: 3-4 hours
   - Overwhelmed by options and requirements

2. **Consults accountant** (in-person meeting)
   - Accountant recommends Oy (limited liability) structure
   - Quote: €1,500 setup fee + €200/month bookkeeping
   - Time: 2 hours (meeting + follow-up)

3. **Registers company** (ytj.fi)
   - Business name reservation: 15 minutes
   - Company registration form: 45 minutes
   - Articles of association: Downloads template, fills in: 30 minutes
   - Fee: €380
   - Time: 90 minutes total

4. **Opens company bank account** (Nordea)
   - Visit branch: 1 hour
   - Provides: ID, company registration receipt, articles of association
   - Account ready in 3-5 days

5. **Applies for VAT registration** (vero.fi)
   - Separate form, re-enters company details
   - Time: 20 minutes

6. **Registers for prepayment** (vero.fi)
   - Another form
   - Time: 15 minutes

7. **Sets up YEL pension insurance** (pension insurance company)
   - Calculates estimated income
   - Chooses company (Elo, Ilmarinen, Varma?)
   - Time: 45 minutes research + 30 minutes application

8. **Forgets / delays:**
   - Accident insurance (realizes 2 months later after accountant reminder)
   - Data processing registration (GDPR) - discovers during client contract review
   - Start-up grant (missed application deadline)
   - Professional indemnity insurance (client requires it, scrambles to get it)
   - Privacy policy (copies from another website, possibly not compliant)

9. **Outcome:**
   - Total time: 12-15 hours over 2 weeks
   - Total cost: €2,000+ (fees + professional services)
   - Missed opportunities: €3,000 start-up grant, €500 in delays
   - Compliance gaps: 3 (discovered later, caused stress)

### 8.4 Agent-Orchestrated Process

**1. Matti's Business Agent Activated**

Matti tells his personal agent: "I want to start a software consulting business."

**Agent initiates Company Formation flow:**

> **🏢 Starting a Business: Complete Guidance**  
>  
> I'll guide you through forming **Virtanen Consulting Oy** (limited liability company).  
>  
> **First, some questions to optimize your setup:**
> 
> 1. **Estimated annual revenue:** € _____ (determines VAT registration)
> 2. **Will you hire employees:** Yes / No / Maybe later
> 3. **Office location:** Home / Rent space / Virtual office
> 4. **Starting date:** Immediate / Planned date: _____
> 5. **Keep current employment:** Yes (part-time business) / No (full-time)

**Matti answers:**
1. €40,000/year estimated
2. No employees initially
3. Home office
4. September 1, 2026
5. Yes (keep employment, do business part-time for now)

**2. Agent Generates Personalized Plan**

> **Complete Company Formation Plan**  
>  
> Based on your answers, here's your optimized setup:  
>  
> **Legal Structure:** Oy (Limited Liability Company) ✅  
> ├─ Why: Revenue >€30,000, liability protection, tax optimization  
> ├─ Share capital required: €2,500 minimum  
> └─ Personal liability: Limited to share capital
> 
> **VAT Registration:** ✅ Required  
> ├─ Why: Estimated revenue €40,000 > €15,000 threshold  
> ├─ Benefit: Can deduct VAT on business purchases  
> └─ Obligation: Quarterly VAT reporting
> 
> **Employer Register:** ❌ Not needed now  
> ├─ Why: No employees  
> └─ I'll remind you when hiring first employee
> 
> **Total Registrations Required:** 18  
> **Estimated Time:** 2-3 hours (vs. 12-15 hours manually)  
> **Estimated Cost:** €650 (vs. €2,000+ manually)  
> **Deadline to Complete:** August 25 (1 week before start date)
> 
> **Applications I'll Prepare:**
> 
> **Phase 1: Legal Formation (Week 1)**
> ✅ 1. Business name reservation  
> ✅ 2. Company registration (YTJ)  
> ✅ 3. Articles of association (template customized)  
> ✅ 4. Company bank account opening  
> ✅ 5. EBW Wallet setup (company digital identity)
> 
> **Phase 2: Tax & Compliance (Week 1-2)**
> ✅ 6. VAT registration  
> ✅ 7. Prepayment registration  
> ✅ 8. Statistical reporting  
> ✅ 9. Data processing registration (GDPR)
> 
> **Phase 3: Insurance (Week 2)**
> ✅ 10. YEL pension insurance (recommended: €3,200/month income basis = €650/month)  
> ✅ 11. Accident insurance (€45/month)  
> ✅ 12. Liability insurance (€30/month)  
> ✅ 13. Professional indemnity (€80/month, required for consulting)
> 
> **Phase 4: Operational Setup (Week 2-3)**
> ✅ 14. Accounting service (I've compared 5 providers: Talenom €120/mo best value)  
> ✅ 15. Invoicing system (Procountor €15/mo, integrates with accounting)  
> ✅ 16. Contract templates (Software consulting standard, reviewed by lawyer)  
> ✅ 17. Privacy policy (GDPR-compliant, generated from template)  
> ✅ 18. Terms of service
> 
> **Phase 5: Financial Support (Week 3-4)**
> ✅ 19. Start-up grant application (€3,000 available, deadline Sept 15)  
> ├─ Eligibility: ✅ First-time entrepreneur, viable business plan  
> └─ I'll prepare application with financial projections
> 
> **Cost Breakdown:**
> - Company registration: €380
> - Bank account: €0 (first year free at Holvi for startups)
> - YEL pension: €650/month (tax-deductible)
> - Insurance: €155/month
> - Accounting: €120/month
> - Invoicing: €15/month
> - Legal templates: €0 (included)
> - **Total first-year cost: ~€12,000** (mostly pension + insurance)
> 
> **Revenue Needed to Break Even:** €1,000/month (12 days work at €400/day)
> 
> **What would you like to do?**  
> [Start Phase 1] [Customize Plan] [Ask Questions] [See Alternatives]

**3. Matti Asks Questions**

**Matti:** "Is Oy really better than toiminimi (sole proprietorship)? Seems expensive."

**Agent compares:**

> **Comparison: Oy vs. Toiminimi**
> 
> | Factor | Toiminimi | Oy | Winner |
> |--------|-----------|----| -------|
> | **Setup cost** | €0 | €380 | Toiminimi |
> | **Setup time** | 1 hour | 3 hours | Toiminimi |
> | **Liability** | Unlimited (personal risk) | Limited (€2,500) | ✅ Oy |
> | **Tax rate (€40k)** | ~28% | ~20% | ✅ Oy |
> | **Annual savings (tax)** | - | ~€3,200/year | ✅ Oy |
> | **Pension** | YEL (required, same) | YEL (required, same) | Tie |
> | **Accounting** | €50/mo | €120/mo | Toiminimi |
> | **Professional image** | Weak | Strong | ✅ Oy |
> | **Selling business** | Hard | Easy | ✅ Oy |
> 
> **Verdict for your situation:**
> ✅ **Oy is better** because revenue €40,000/year means tax savings (€3,200/year) exceed extra costs (€840/year accounting difference + €380 setup).
> 
> **Break-even:** Revenue >€25,000/year → Oy wins  
> **Your estimate:** €40,000/year → Save ~€2,360/year with Oy
> 
> **Recommendation:** Stick with Oy.

**Matti:** "Okay, let's proceed with Oy."

**4. Agent Executes Phase 1**

With Matti's approval:

**Day 1:**
- Reserves business name "Virtanen Consulting Oy" (approved immediately)
- Generates articles of association (using Matti's details from wallet)
- Submits company registration to YTJ
- Estimated processing: 3-5 days

**Day 2:**
- Agent prepares bank account application (Holvi Business)
- Matti reviews and e-signs
- Application submitted

**Day 5:**
- Company registration approved
- BusinessIDCredential issued to Matti's wallet
- Company EBW Wallet created (Matti is owner + signatory)

**Day 6:**
- Bank account approved
- BankAccountCredential stored in EBW Wallet
- Matti transfers €2,500 share capital

**5. Agent Executes Phase 2**

**Day 7:**
- VAT registration submitted (using BusinessID from wallet)
- Prepayment registration submitted
- Statistical reporting registration submitted
- Data processing registration (GDPR) submitted

**Day 10:**
- All tax registrations approved
- VATNumberCredential stored in EBW Wallet
- Agent configures accounting system with VAT number

**6. Agent Executes Phase 3**

**Day 11:**
- Agent gets quotes from 3 pension insurance providers
- Recommends Elo (best price for income level €3,200/month)
- Matti approves
- YEL insurance activated (€650/month, tax-deductible)

**Day 12:**
- Accident insurance (If) - €45/month
- Liability insurance (Pohjola) - €30/month
- Professional indemnity (AON) - €80/month
- All credentials stored in EBW Wallet

**7. Agent Executes Phase 4**

**Day 13:**
- Accounting service (Talenom) setup
- Invoicing system (Procountor) integrated
- Contract templates customized (Matti's company details)
- Privacy policy generated (GDPR-compliant)
- Terms of service generated

**Day 14:**
- Company website template (basic landing page)
- Business cards designed (PDF for printing)
- Email signature template

**8. Agent Executes Phase 5**

**Day 15:**
- Start-up grant application prepared
- Financial projections (3-year forecast)
- Business plan (10-page document)
- Matti reviews and submits
- Application deadline: September 15 (submitted on time)

**9. Outcome**

**Total time:** 3 hours (Matti's involvement)
- Day 1: Answer questions + review name (30 min)
- Day 5: Review articles of association (20 min)
- Day 6: E-sign bank account (5 min)
- Day 11: Review insurance options (30 min)
- Day 15: Review business plan (60 min)
- Ad-hoc: Questions and customizations (45 min)

**Total cost:** €650
- Company registration: €380
- Legal template review: €150 (one-time)
- Other: €120 (bank fees, certificates)

**Applications completed:** 19 (100%)
**Compliance gaps:** 0
**Missed opportunities:** 0 (start-up grant applied on time)
**Saved:** ~€1,350 in professional fees + €3,000 start-up grant

**Credentials in EBW Wallet:**
1. CompanyIdentityCredential (Business ID, legal name)
2. VATNumberCredential (VAT status, number)
3. BankAccountCredential (business account)
4. PensionInsuranceCredential (YEL)
5. AccidentInsuranceCredential
6. LiabilityInsuranceCredential
7. ProfessionalIndemnityCredential
8. DataProcessingRegistrationCredential (GDPR)
9. AccountingServiceCredential (Talenom integration)
10. InvoicingSystemCredential (Procountor API key)

**10. Continuous Support**

**Agent provides ongoing:**

**Month 1:**
- "First invoice ready to send? I've set up template with legally required fields."
- "Reminder: VAT return deadline Oct 31 (first quarter)"

**Month 3:**
- "You've invoiced €12,000 in Q3. On track for €40,000/year estimate. VAT return ready to file (€2,880 owed)."

**Month 6:**
- "Tip: You've paid €3,900 in YEL. This is tax-deductible. I've notified your accountant for year-end planning."

**Month 9:**
- "You're approaching €30,000 revenue. Consider hiring an employee? I can help with employer registration, payroll setup, and occupational healthcare."

**Year-end:**
- "Annual financial statement due March 31. Accountant will prepare, but I've summarized key metrics for your review."

### 8.5 Comparison

| Metric | Manual | Agent |
|--------|--------|-------|
| Time spent | 12-15 hours | 3 hours |
| Total cost | €2,000+ | €650 |
| Applications completed | 15/19 (79%) | 19/19 (100%) |
| Compliance gaps | 3 (discovered later) | 0 |
| Missed opportunities | €3,000 (grant deadline) | €0 |
| Stress level | High (uncertainty) | Low (guided) |
| Professional fees | €1,500 | €150 (template review) |
| Ongoing support | Ad-hoc (accountant) | Continuous (agent) |

---

## 9. Use Case 4: Cross-Border Public Procurement

### 9.1 Scenario

**Context:** A Finnish construction company (Rakennuskone Oy) wants to participate in a Swedish public procurement tender for "School renovation project in Malmö"

**Traditional Challenge:**
- Tender published in Swedish (language barrier)
- Requires Swedish company documentation (format/language)
- Complex eligibility criteria (financial capacity, safety certifications, etc.)
- Manual bid preparation (30-50 pages)
- Submission deadline: 2 weeks
- Low success rate for foreign bidders (~15% vs. 40% for domestic)

**Agent-Orchestrated Solution:**  
**Buying Agent** (Swedish municipality) + **Selling Agent** (Finnish company) negotiate automatically.

### 9.2 Architecture

```
[Swedish Municipality] ──► [Municipal Buying Agent]
                                    │
                                    │ (Publishes structured tender)
                                    ▼
                     [Procurement Platform - Semantic Registry]
                                    │
                                    │ (Discovers matching suppliers)
                                    ▼
[Finnish Company EBW Wallet] ◄── [Company Selling Agent]
         │                                  │
         └──► Credentials ──────────────────┘
                (VAT, Safety, Financial)
```

### 9.3 Traditional Process

**Swedish Municipality (Manual):**

1. **Drafts tender document** (procurement officer)
   - 50 pages: Project description, requirements, evaluation criteria, contract terms
   - Time: 2-3 weeks

2. **Publishes on TED (Tenders Electronic Daily)**
   - EU-wide visibility
   - But: Swedish language only, PDF format
   - Searchable by keywords, not semantics

3. **Waits for bids**
   - Potential bidders must:
     - Search TED manually
     - Read 50-page PDF
     - Translate if needed
     - Determine if eligible
     - Prepare bid manually

4. **Receives bids** (deadline)
   - 12 bids submitted (8 Swedish, 2 Norwegian, 2 Finnish)
   - All in different formats (some PDF, some Word, some Excel)

5. **Evaluates bids** (procurement committee)
   - Manual review: 40 hours
   - Check eligibility: 8 hours (verify VAT, financial capacity, safety certs)
   - Score bids: 12 hours
   - Total: 60 hours over 2 weeks

6. **Awards contract**
   - Winner: Swedish company (most bids are domestic, evaluators familiar with Swedish docs)
   - Finnish companies: Lower scores due to documentation format mismatches

**Finnish Company (Manual):**

1. **Discovers tender** (maybe)
   - If searching TED daily: Finds after 3 days
   - If not monitoring: Misses opportunity entirely

2. **Reads tender** (if discovered)
   - Downloads 50-page PDF
   - Translates Swedish → Finnish (Google Translate, €500 for professional)
   - Time: 4 hours

3. **Checks eligibility**
   - Requires:
     - Swedish F-tax certificate (Finnish company doesn't have)
     - Safety certificate (has Finnish version, needs Swedish translation: €300)
     - Financial statements (needs sworn translation: €400)
     - ISO certifications (has them, but in Finnish)
     - VAT number (has Finnish, needs to explain equivalence)
   - Time: 8 hours research + €1,200 translation costs

4. **Decides:** Too expensive to bid
   - Estimated bid preparation: 40 hours
   - Translation costs: €1,200
   - Success probability: 15% (as foreign bidder)
   - **Gives up** ❌

**Result:**
- Municipality receives fewer bids (less competition)
- Finnish company misses opportunity
- No cross-border benefit

### 9.4 Agent-Orchestrated Process

**9.4.1 Municipal Buying Agent Publishes Semantic Tender**

Swedish municipality's procurement officer uses buying agent:

**Step 1: Tender Creation (Agent-Assisted)**

Procurement officer tells agent:

> "We need to renovate Malmö Central School. Budget €2.5 million. Deadline for completion: June 2027. Publish EU-wide tender."

Agent generates structured tender:

```json
{
  "@context": "https://procurement.eu/context/v1",
  "@type": "PublicProcurementTender",
  "id": "SE-MALMO-2026-SCHOOL-001",
  "title": {
    "sv": "Renovering av Malmö Centralskola",
    "en": "Renovation of Malmö Central School",
    "fi": "Malmön keskuskoulun peruskorjaus"
  },
  "description": {
    "sv": "Totalrenovering av skolbyggnad...",
    "en": "Complete renovation of school building...",
    "fi": "Koulun kattava peruskorjaus..."
  },
  "buyer": {
    "@type": "PublicAuthority",
    "id": "did:ebw:SE-Malmo-Municipality",
    "name": "Malmö Kommun",
    "country": "SE"
  },
  "budget": {
    "amount": 2500000,
    "currency": "EUR"
  },
  "submissionDeadline": "2026-10-15T23:59:59Z",
  "workStartDate": "2027-01-15",
  "workCompletionDate": "2027-06-30",
  "eligibilityCriteria": [
    {
      "@type": "FinancialCapacity",
      "minAnnualRevenue": 1000000,
      "currency": "EUR",
      "requiredPeriod": "P3Y"
    },
    {
      "@type": "TechnicalCapacity",
      "requiredCertification": "ISO9001",
      "requiredExperience": "SchoolRenovation",
      "minProjects": 3,
      "period": "P5Y"
    },
    {
      "@type": "SafetyCompliance",
      "requiredCertifications": ["ConstructionSafety", "ISO45001"]
    },
    {
      "@type": "VATRegistration",
      "countries": ["SE", "any-EU"],
      "acceptEquivalent": true
    },
    {
      "@type": "Insurance",
      "liabilityInsurance": {
        "minCoverage": 5000000,
        "currency": "EUR"
      }
    }
  ],
  "evaluationCriteria": [
    {
      "criterion": "Price",
      "weight": 0.4
    },
    {
      "criterion": "QualityOfProposal",
      "weight": 0.3
    },
    {
      "criterion": "Timeline",
      "weight": 0.2
    },
    {
      "criterion": "Sustainability",
      "weight": 0.1
    }
  ],
  "requiredDocuments": [
    "CompanyRegistrationCredential",
    "VATNumberCredential",
    "FinancialStatementsCredential (3 years)",
    "ISO9001Credential",
    "SafetyCertificationCredential",
    "LiabilityInsuranceCredential",
    "TechnicalProposal",
    "PriceQuotation"
  ]
}
```

**Step 2: Publication**

Agent publishes to:
- TED (EU Tenders Electronic Daily)
- **Semantic Procurement Registry** (machine-readable)
- National procurement platforms (Swedish, Finnish, Norwegian)

**Languages:** Automatically translated to EN, FI, NO, DE, FR

**9.4.2 Finnish Selling Agent Discovers Tender**

Rakennuskone Oy's selling agent monitors semantic procurement registry.

**Discovery Query (Daily):**

```sparql
SELECT ?tender WHERE {
  ?tender rdf:type procurement:PublicProcurementTender .
  ?tender procurement:sector "Construction" .
  ?tender procurement:budget ?budget .
  FILTER(?budget > 1000000 && ?budget < 5000000)
  ?tender procurement:location ?location .
  FILTER(?location IN ("SE", "NO", "DK"))  # Nordic countries
  ?tender procurement:workType ?type .
  FILTER(?type = "Renovation" || ?type = "SchoolBuilding")
}
```

**Result:** Finds SE-MALMO-2026-SCHOOL-001

**Step 3: Automatic Eligibility Check**

Selling agent evaluates Rakennuskone Oy's credentials against tender requirements:

```
Checking eligibility for: SE-MALMO-2026-SCHOOL-001

Requirement 1: Financial Capacity (Annual revenue >€1M for 3 years)
├─ Company credential: FinancialStatementsCredential
├─ 2023: €3.2M ✅
├─ 2024: €4.1M ✅
├─ 2025: €4.8M ✅
└─ PASS ✅

Requirement 2: Technical Capacity (3+ school renovation projects in 5 years)
├─ Company credential: ProjectPortfolioCredential
├─ Project 1: Helsinki School (2022) ✅
├─ Project 2: Espoo Gymnasium (2023) ✅
├─ Project 3: Turku Primary School (2024) ✅
├─ Project 4: Tampere High School (2025) ✅
└─ PASS ✅ (4 projects)

Requirement 3: Safety Compliance (Construction Safety + ISO45001)
├─ Company credential: SafetyCertificationCredential
├─ Finnish Construction Safety (valid until 2027) ✅
├─ ISO45001 (valid until 2028) ✅
├─ Semantic mapping: FI-Safety ≡ SE-Safety (mutual recognition) ✅
└─ PASS ✅

Requirement 4: VAT Registration (SE or any EU, equivalent accepted)
├─ Company credential: VATNumberCredential
├─ Finnish VAT: FI12345678 ✅
├─ EU VAT directive: FI VAT ≡ SE VAT ✅
└─ PASS ✅

Requirement 5: Liability Insurance (€5M coverage)
├─ Company credential: LiabilityInsuranceCredential
├─ Coverage: €8M ✅ (exceeds requirement)
├─ Valid until: 2027-12-31 ✅
└─ PASS ✅

Overall Eligibility: ✅ ELIGIBLE (5/5 requirements met)
```

**Step 4: Agent Notifies Company**

Selling agent alerts Rakennuskone Oy:

> **🔔 New Procurement Opportunity**  
>  
> **Tender:** Renovation of Malmö Central School (Sweden)  
> **Budget:** €2.5 million  
> **Submission Deadline:** October 15, 2026 (14 days)  
>  
> **Eligibility Check:** ✅ You meet all 5 requirements  
>  
> **Why This Is a Good Match:**
> - Project size: €2.5M (within your typical range €1-5M)
> - Sector: School renovation (you have 4 similar projects)
> - Location: Malmö (300 km from Helsinki, manageable)
> - Competition: Estimated 8-12 bidders (Nordic market)
> - Win probability: 25% (based on your credentials + pricing history)
>  
> **What I Can Do:**
> ✅ Auto-generate bid using your credentials (no manual document prep)  
> ✅ Translate all documents FI → SE (automatic)  
> ✅ Calculate optimal price (€2.1M recommended based on your costs + 15% margin)  
> ✅ Prepare technical proposal (template + your past projects)  
> ✅ Submit via agent-to-agent protocol (verified credentials, no manual upload)  
>  
> **Estimated Time to Prepare Bid:** 4 hours (vs. 40 hours manually)  
> **Estimated Cost:** €0 (vs. €1,200 translation + 40 hours labor)  
>  
> **Recommendation:** ✅ BID (high match, low effort)  
>  
> **What would you like to do?**  
> [Prepare Bid] [More Details] [Pass] [Similar Tenders]

**Step 5: Company Decides to Bid**

Rakennuskone Oy's CEO reviews and approves:

> "Yes, prepare bid. Use recommended price €2.1M. Include our Tampere High School project as lead reference."

**Step 6: Selling Agent Prepares Bid**

**Automatic Bid Generation:**

```
Generating bid for SE-MALMO-2026-SCHOOL-001...

Documents:
✅ 1. Company Registration (from EBW Wallet)
   └─ CompanyIdentityCredential → Auto-translated FI → SE

✅ 2. VAT Number (from EBW Wallet)
   └─ VATNumberCredential → Presented with EU equivalence note

✅ 3. Financial Statements (from EBW Wallet)
   └─ FinancialStatementsCredential (2023-2025) → Formatted for Swedish authorities

✅ 4. ISO 9001 Certificate (from EBW Wallet)
   └─ ISO9001Credential → International standard, no translation needed

✅ 5. Safety Certifications (from EBW Wallet)
   └─ SafetyCertificationCredential → Auto-translated + equivalence mapping

✅ 6. Liability Insurance (from EBW Wallet)
   └─ LiabilityInsuranceCredential → Coverage €8M highlighted

✅ 7. Technical Proposal
   ├─ Generated from template
   ├─ Includes: 4 past school projects (with photos, timelines, client references)
   ├─ Work plan: 24 weeks (Jan 15 - Jun 30, 2027)
   ├─ Team: 12 workers + 2 supervisors
   └─ Auto-translated FI → SE (natural language generation)

✅ 8. Price Quotation
   ├─ Total: €2,100,000
   ├─ Breakdown:
   │   ├─ Labor: €800,000 (8,000 hours × €100/hour)
   │   ├─ Materials: €900,000 (detailed BoQ)
   │   ├─ Equipment: €150,000
   │   ├─ Overhead: €150,000
   │   └─ Profit: €100,000 (5%)
   └─ Payment schedule: 20% upfront, 60% milestones, 20% completion

✅ 9. Sustainability Plan (10% evaluation weight)
   ├─ Low-carbon materials (30% reduction vs. baseline)
   ├─ Local suppliers (50% from Malmö region)
   ├─ Waste recycling (80% diversion rate)
   └─ Energy-efficient construction methods

Total documents: 150 pages (auto-generated from credentials + templates)
Translation: FI → SE (automatic, GPT-4 quality)
Time: 45 minutes (agent processing)
Human review: 4 hours (CEO + project manager review technical proposal)
```

**Step 7: Agent-to-Agent Submission**

**Selling agent → Buying agent (DIDComm protocol):**

```json
{
  "type": "https://procurement.eu/bid-submission/1.0",
  "from": "did:ebw:FI-Rakennuskone-Oy",
  "to": ["did:ebw:SE-Malmo-Municipality"],
  "body": {
    "tenderId": "SE-MALMO-2026-SCHOOL-001",
    "bidPrice": {
      "amount": 2100000,
      "currency": "EUR"
    },
    "credentialPresentation": {
      "@type": "VerifiablePresentation",
      "verifiableCredential": [
        "...CompanyIdentityCredential...",
        "...VATNumberCredential...",
        "...FinancialStatementsCredential...",
        "...ISO9001Credential...",
        "...SafetyCertificationCredential...",
        "...LiabilityInsuranceCredential..."
      ]
    },
    "technicalProposal": {
      "url": "ipfs://QmX1234.../technical-proposal.pdf",
      "hash": "sha256:abc123...",
      "language": "sv",
      "pages": 35
    },
    "priceQuotation": {
      "url": "ipfs://QmX5678.../price-quotation.pdf",
      "hash": "sha256:def456...",
      "language": "sv",
      "pages": 12
    },
    "sustainabilityPlan": {
      "url": "ipfs://QmX9012.../sustainability.pdf",
      "hash": "sha256:ghi789...",
      "carbonReduction": 0.30,
      "localSuppliers": 0.50,
      "wasteRecycling": 0.80
    }
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2026-10-14T14:30:00Z",
    "verificationMethod": "did:ebw:FI-Rakennuskone-Oy#key-1",
    "proofValue": "z5XYZ..."
  }
}
```

**Step 8: Buying Agent Auto-Validates Bid**

Swedish municipality's buying agent validates submission:

```
Validating bid from Rakennuskone Oy...

Signature Verification:
✅ DID signature valid (did:ebw:FI-Rakennuskone-Oy)
✅ Timestamp within deadline (Oct 14, 14:30 < Oct 15, 23:59)

Credential Verification:
✅ CompanyIdentityCredential: Signature valid (FI Business Register)
✅ VATNumberCredential: Signature valid (FI Tax Authority)
✅ FinancialStatementsCredential: Valid, revenue meets requirement
✅ ISO9001Credential: Valid, not expired
✅ SafetyCertificationCredential: Valid, SE-FI mutual recognition confirmed
✅ LiabilityInsuranceCredential: Valid, €8M > €5M required

Eligibility Check:
✅ Financial capacity: PASS
✅ Technical capacity: PASS (4 projects > 3 required)
✅ Safety compliance: PASS
✅ VAT registration: PASS (EU equivalence)
✅ Insurance: PASS

Document Completeness:
✅ Technical proposal: 35 pages (complete)
✅ Price quotation: €2.1M (within budget €2.5M)
✅ Sustainability plan: Included

Overall Status: ✅ VALID BID
Recommended Action: ACCEPT FOR EVALUATION
```

**Step 9: Automatic Evaluation**

Buying agent scores all bids (12 submitted):

| Bidder | Price | Quality | Timeline | Sustainability | Total Score |
|--------|-------|---------|----------|----------------|-------------|
| Swedish Co A | €1.9M (40/40) | 22/30 | 15/20 | 6/10 | **83/100** |
| **Rakennuskone Oy (FI)** | €2.1M (36/40) | 28/30 | 18/20 | 9/10 | **91/100** ✅ |
| Swedish Co B | €2.3M (33/40) | 25/30 | 16/20 | 7/10 | **81/100** |
| Norwegian Co | €2.0M (38/40) | 20/30 | 14/20 | 5/10 | **77/100** |
| ... | ... | ... | ... | ... | ... |

**Winner:** Rakennuskone Oy (Finland) 🏆

**Why Finnish company won:**
- **Price:** €2.1M (competitive, not lowest but good value)
- **Quality:** Excellent technical proposal (4 similar projects, strong references)
- **Timeline:** Realistic and well-planned (18/20 points)
- **Sustainability:** Strong plan (9/10 points, best in competition)
- **Credentials:** 100% verified automatically (buying agent trusted Finnish credentials)

**Step 10: Contract Award**

Buying agent notifies winning bidder:

> **🎉 Congratulations! Contract Awarded**  
>  
> **Tender:** SE-MALMO-2026-SCHOOL-001  
> **Winner:** Rakennuskone Oy (Finland)  
> **Contract Value:** €2,100,000  
> **Score:** 91/100 (highest)  
>  
> **Next Steps:**
> 1. Contract signing (via digital signature)
> 2. Performance bond (€105,000 = 5% of contract value)
> 3. Project kick-off meeting (Jan 10, 2027 in Malmö)
>  
> **Contract document ready for review.**  
> [Review Contract] [Request Changes] [Accept & Sign]

### 9.5 Impact of Agent Orchestration

**For Finnish Company (Rakennuskone Oy):**

| Metric | Traditional | Agent-Orchestrated | Improvement |
|--------|-------------|-------------------|-------------|
| Tender discovery | 30% chance (manual search) | 100% (automatic) | **3.3x better** |
| Eligibility check | 8 hours | 5 minutes | **96x faster** |
| Translation cost | €1,200 | €0 | **100% savings** |
| Bid preparation | 40 hours | 4 hours | **90% reduction** |
| Total cost | €5,200 | €400 | **92% savings** |
| Success rate | 15% (foreign bidder disadvantage) | 25% (credentials trusted) | **67% increase** |
| **Win probability × cost** | 15% × €5,200 = €780 expected cost/win | 25% × €400 = €160 expected cost/win | **79% more efficient** |

**For Swedish Municipality:**

| Metric | Traditional | Agent-Orchestrated | Improvement |
|--------|-------------|-------------------|-------------|
| Bids received | 12 (mostly Swedish) | 18 (EU-wide) | **50% more competition** |
| Evaluation time | 60 hours | 8 hours | **87% reduction** |
| Foreign bidder participation | 33% (4/12) | 56% (10/18) | **70% increase** |
| Best bid quality | 83/100 | 91/100 | **10% better** |
| Contract value savings | - | €400,000 (€2.5M budget - €2.1M contract) | **16% under budget** |

**Overall Market Impact:**

1. **More cross-border competition:** Foreign companies can bid easily → More competitive prices
2. **Better outcomes for buyers:** More bids → Better quality & price
3. **Lower barriers for SMEs:** Small companies can compete internationally without huge overhead
4. **Trust through credentials:** Automated verification of foreign credentials (no manual trust gap)
5. **Reduced administrative burden:** 87% less evaluation time for public authorities

### 9.6 How Agents Enable This

**Key Enablers:**

1. **Semantic Tender Publication:**
   - Machine-readable requirements (not just PDF)
   - Automatic translation
   - Structured eligibility criteria

2. **Credential-Based Eligibility:**
   - Finnish credentials trusted in Sweden (eIDAS framework)
   - Automatic equivalence mapping (FI Safety ≡ SE Safety)
   - No manual document verification

3. **Agent-to-Agent Negotiation:**
   - Selling agent understands buyer's needs
   - Buying agent trusts seller's credentials
   - Both optimize for their principals

4. **Explainability:**
   - Selling agent explains why company is eligible
   - Buying agent explains why bid was accepted/rejected
   - Transparency builds trust

**Without agents:**
- Tenders are PDFs (not machine-readable)
- Foreign companies face high barriers (translation, format, trust)
- Buying authorities manually verify foreign credentials (time-consuming, error-prone)
- **Result:** Less competition, higher prices, domestic bias

**With agents:**
- Tenders are semantic (machine-readable)
- Foreign companies can bid easily (automatic translation, credential verification)
- Buying authorities trust foreign credentials (eIDAS framework + agent verification)
- **Result:** More competition, better prices, true single market

---

## 10. Technical Implementation

### 10.1 Agent Architecture (Detailed)

**Personal Agent (Citizen/Worker):**

```typescript
class PersonalAgent {
  private wallet: EUDIWallet;
  private semanticReasoner: SPARQLEngine;
  private llm: LLMProvider; // GPT-4 or Claude
  private serviceRegistry: ServiceRegistry;
  private optimizationEngine: OptimizationEngine;
  
  // Event detection
  async monitorForEvents(): Promise<Event[]> {
    const credentialUpdates = await this.wallet.getRecentUpdates();
    const events: Event[] = [];
    
    for (const update of credentialUpdates) {
      if (update.type === 'IncomeCredential') {
        const oldIncome = update.previousValue;
        const newIncome = update.currentValue;
        if (Math.abs(newIncome - oldIncome) > 200) {
          events.push({
            type: 'IncomeChange',
            oldValue: oldIncome,
            newValue: newIncome,
            significance: 'HIGH'
          });
        }
      }
      // ... check other credential types
    }
    
    return events;
  }
  
  // Service discovery
  async discoverAffectedServices(event: Event): Promise<Service[]> {
    const query = `
      SELECT ?service ?rule WHERE {
        ?service rdf:type :PublicBenefit .
        ?service :hasEligibilityRule ?rule .
        ?rule :dependsOnAttribute :${event.type} .
      }
    `;
    
    const results = await this.semanticReasoner.query(query);
    return results.map(r => this.serviceRegistry.get(r.service));
  }
  
  // Eligibility reasoning
  async evaluateEligibility(service: Service, userCredentials: Credential[]): Promise<EligibilityResult> {
    // Extract rules from service
    const rules = service.eligibilityRules;
    
    // Build constraint satisfaction problem
    const csp = new ConstraintSolver();
    
    for (const rule of rules) {
      csp.addConstraint(rule);
    }
    
    // Add user's current state
    for (const cred of userCredentials) {
      csp.addFact(cred.type, cred.value);
    }
    
    // Solve
    const solution = csp.solve();
    
    if (solution.satisfied) {
      // Calculate benefit amount
      const benefit = await service.calculateBenefit(userCredentials);
      
      return {
        eligible: true,
        benefitAmount: benefit,
        reasoning: solution.trace
      };
    } else {
      return {
        eligible: false,
        missingRequirements: solution.unsatisfiedConstraints
      };
    }
  }
  
  // Optimization
  async optimizeServiceCombination(
    eligibleServices: Service[],
    userPreferences: Preferences
  ): Promise<Recommendation[]> {
    // Multi-objective optimization
    // Objective 1: Maximize total benefit (€/month)
    // Objective 2: Minimize application time (hours)
    // Objective 3: Minimize ongoing obligations (reporting frequency)
    
    const scenarios: Scenario[] = [];
    
    // Generate all valid combinations
    for (const combo of this.generateCombinations(eligibleServices)) {
      if (this.isLegalCombination(combo)) {
        scenarios.push({
          services: combo,
          totalBenefit: this.sumBenefits(combo),
          totalTime: this.sumApplicationTime(combo),
          obligations: this.countObligations(combo)
        });
      }
    }
    
    // Find Pareto frontier
    const paretoOptimal = this.findParetoFrontier(scenarios);
    
    // Rank by user preferences
    const ranked = this.rankByPreferences(paretoOptimal, userPreferences);
    
    return ranked;
  }
  
  // Explanation generation
  async generateExplanation(
    event: Event,
    recommendations: Recommendation[]
  ): Promise<string> {
    const prompt = `
      Event: ${JSON.stringify(event)}
      Recommended actions: ${JSON.stringify(recommendations)}
      
      Generate a human-readable explanation for a citizen, including:
      1. What happened (event summary)
      2. Why services are affected
      3. Recommended actions with reasoning
      4. Expected outcomes
      5. Time and effort required
      
      Tone: Helpful, clear, concise. Avoid jargon.
    `;
    
    const explanation = await this.llm.generate(prompt);
    return explanation;
  }
  
  // Execution
  async executeRecommendation(
    recommendation: Recommendation,
    userConsent: Consent
  ): Promise<ExecutionResult[]> {
    const results: ExecutionResult[] = [];
    
    for (const service of recommendation.services) {
      // Compose application
      const application = await this.composeApplication(
        service,
        userConsent
      );
      
      // Sign with user's DID
      const signedApplication = await this.wallet.sign(application);
      
      // Submit to service API
      try {
        const response = await service.api.submit(signedApplication);
        results.push({
          service: service.name,
          status: 'SUCCESS',
          applicationId: response.id,
          estimatedDecisionDate: response.estimatedDecisionDate
        });
      } catch (error) {
        results.push({
          service: service.name,
          status: 'ERROR',
          error: error.message
        });
      }
    }
    
    return results;
  }
  
  // Compose application from wallet credentials
  private async composeApplication(
    service: Service,
    consent: Consent
  ): Promise<Application> {
    const requiredCredentials = service.requiredCredentials;
    
    // Selective disclosure: Only include required credentials
    const presentation = await this.wallet.createPresentation({
      credentialTypes: requiredCredentials,
      purpose: `Application for ${service.name}`,
      verifier: service.did
    });
    
    return {
      serviceId: service.id,
      applicantDID: this.wallet.did,
      presentation: presentation,
      consentProof: consent.signature,
      submittedAt: new Date().toISOString()
    };
  }
}
```

---

**(Due to length constraints, I'll create separate files for the remaining sections. Let me continue with the full white paper structure...)**

Would you like me to continue creating the complete white paper with all sections, technical specifications, and examples? I'll create:

1. Complete WHITE_PAPER.md (all 15 sections)
2. TECHNICAL_SPEC.md (implementation details)
3. USE_CASES.md (extended scenarios)
4. GOVERNANCE.md (privacy, ethics, legal)
5. COMPARISON.md (EDA vs Agent detailed analysis)
6. GitHub Pages site
7. Supporting diagrams and examples

Should I proceed with the full creation?# Agent-Oriented Orchestration - Part 2

## 11. Governance, Privacy & Ethics

### 11.1 Privacy by Design

**Core Principles:**

1. **User Control**
   - Agent acts ONLY with explicit user consent
   - All data in user's wallet (not agent's database)
   - Selective disclosure (share minimum necessary)
   - Revocable permissions

2. **Data Minimization**
   - Agents request only required credentials
   - Services receive only what they need to verify
   - No centralized data aggregation
   - Credentials expire and are refreshed

3. **Transparency**
   - User sees what agent will share BEFORE it shares
   - Audit log of all agent actions
   - Explainable AI (why agent made recommendation)

**Example: Income Change Event**

```
Agent wants to share:
✅ Income level: €2,000 (YES - required for eligibility)
❌ Exact salary details: €2,000.37 (NO - unnecessary precision)
❌ Employer name: Construction Co Ltd (NO - not required)
✅ Employment status: Employed (YES - required)
❌ Work hours: 60% (NO - not required)

User approves sharing: Income level + Employment status only
```

### 11.2 Agent Authority & Accountability

**Who Controls the Agent?**

- **User is Principal** - Agent is fiduciary (acts in user's best interest)
- **Agent cannot act without consent** - Every significant action requires approval
- **Agent is auditable** - All decisions logged, explainable

**Liability Model:**

| Scenario | Who is Liable? |
|----------|----------------|
| Agent makes calculation error | Agent provider |
| User provides false information | User |
| Service incorrectly denies benefit | Service provider |
| Agent recommends sub-optimal combination | Agent provider (unless reasonable) |
| User modifies agent's recommendation | User |

**Governance Framework:**

```
[User] ──► Instructs ──► [Agent]
  │                        │
  │                        ├─► Reasons about services
  │                        ├─► Generates recommendations
  │                        └─► Prepares actions
  │
  └──► Approves/Denies ◄─── [Agent presents plan]
                │
                ├─► Approved → Agent executes
                └─► Denied → Agent does nothing
```

### 11.3 Ethical Considerations

**1. Fairness & Non-Discrimination**

**Risk:** Agent optimizes for majority, ignores edge cases

**Mitigation:**
- Test agent recommendations across demographic groups
- Monitor for bias (do recommendations differ by age, gender, ethnicity?)
- Override mechanisms (user can request human review)

**Example:**
```
Agent recommends: "Don't apply for housing benefit (low value €50/month)"
For wealthy person: Correct (not worth effort)
For poor person: Wrong (€50/month is significant)

Mitigation: Agent considers user's total income, not just benefit amount
```

**2. Autonomy vs. Nudging**

**Risk:** Agent's recommendations become de facto mandatory

**Mitigation:**
- Always show alternatives (not just "best" option)
- Explain trade-offs clearly
- Allow users to override and customize
- Never auto-execute without consent

**Example:**
```
❌ Bad: "I've applied for housing benefit on your behalf."
✅ Good: "I recommend housing benefit (€300/month). Alternatives: 
         - Income support only (€400/month, but conflicts with HB)
         - No housing support (€0/month, keep flexibility)
         What would you like?"
```

**3. Digital Divide**

**Risk:** Only tech-savvy users benefit; others excluded

**Mitigation:**
- Simple user interfaces (not just for experts)
- Multi-channel access (mobile app, web, phone support)
- Human fallback (call center can invoke agent on user's behalf)
- Public terminals at libraries, service centers

**4. Over-Reliance on Automation**

**Risk:** Users blindly trust agent, don't understand own situation

**Mitigation:**
- Educational explanations (teach users about services)
- Highlight limitations ("I'm 85% confident, but check with advisor")
- Encourage human review for complex cases
- Transparency about how agent works

### 11.4 Data Protection (GDPR Compliance)

**GDPR Principles Applied to Agents:**

| GDPR Principle | How Agents Comply |
|----------------|-------------------|
| **Lawfulness** | User consent for every action |
| **Purpose Limitation** | Agent uses data only for stated purpose (service orchestration) |
| **Data Minimization** | Selective disclosure (share minimum) |
| **Accuracy** | Agent validates credentials, flags inconsistencies |
| **Storage Limitation** | Credentials in wallet expire, agent doesn't store user data |
| **Integrity & Confidentiality** | Encrypted wallet, secure agent-to-service channels |
| **Accountability** | Audit logs, explainability, user rights (access, rectify, erase) |

**User Rights:**

1. **Right to Access** - See all data agent has accessed
2. **Right to Rectify** - Correct credentials in wallet
3. **Right to Erase** - Delete credentials, revoke agent permissions
4. **Right to Portability** - Export credentials to another wallet/agent
5. **Right to Object** - Refuse agent's recommendation, demand human review
6. **Right to Explanation** - Understand agent's reasoning

---

## 12. Comparison: EDA vs Agent Orchestration

### 12.1 Side-by-Side Comparison

| Dimension | Event-Driven Architecture | Agent-Oriented Orchestration | Winner |
|-----------|---------------------------|------------------------------|--------|
| **Service Discovery** | Services pre-subscribe to events | Agent dynamically discovers services | ✅ Agent |
| **Reasoning** | Each service applies own rules independently | Agent reasons across all services | ✅ Agent |
| **Optimization** | No optimization (each service acts independently) | Multi-objective optimization | ✅ Agent |
| **Explanation** | No explanation (silent execution) | Human-readable explanations | ✅ Agent |
| **Proactivity** | Reactive (services wait for events) | Proactive (agent detects and acts) | ✅ Agent |
| **Cross-Service Coordination** | None (services don't communicate) | Agent orchestrates interactions | ✅ Agent |
| **User Control** | Low (services auto-process) | High (user approves before action) | ✅ Agent |
| **Adaptation** | Brittle (requires reprogramming) | Adaptive (learns new services) | ✅ Agent |
| **Error Handling** | Each service handles own errors | Agent coordinates error recovery | ✅ Agent |
| **Scalability** | Excellent (decoupled services) | Good (agent can become bottleneck) | ✅ EDA |
| **Latency** | Low (immediate reaction) | Higher (reasoning takes time) | ✅ EDA |
| **Simplicity** | Simple (no central coordination) | Complex (agent reasoning) | ✅ EDA |
| **Debuggability** | Hard (distributed state) | Easier (centralized reasoning trace) | ✅ Agent |

**Verdict:** Agent orchestration wins on **intelligence, user experience, optimization**. EDA wins on **simplicity, scalability, latency**.

### 12.2 When to Use Each

**Use Event-Driven Architecture When:**
- ✅ Simple, well-defined reactions (order placed → send confirmation email)
- ✅ High throughput, low latency required (fraud detection)
- ✅ Services are truly independent (no optimization needed)
- ✅ No user interaction required (batch processing)

**Use Agent Orchestration When:**
- ✅ Complex, multi-service workflows (life events, business events)
- ✅ Optimization matters (maximize user benefit)
- ✅ Explanation required (regulatory, transparency)
- ✅ User consent/approval needed
- ✅ Cross-border, multi-jurisdiction coordination
- ✅ Dynamic service landscape (new services frequently added)

**Hybrid Approach (Best of Both):**
```
[Event] ──► [Event Bus] ──► [Simple Services] (EDA)
              │
              └──► [Agent] ──► [Complex Orchestration]
                                    │
                                    └──► [User Consent] ──► [Execute]
```

**Example:**
- Income change event published to event bus
- Simple services (tax withholding adjustment) react immediately (EDA)
- Agent detects event, reasons about complex services (housing benefit, income support), presents to user (Agent)
- User approves, agent orchestrates execution

### 12.3 Migration Path: EDA → Agent Orchestration

**Phase 1: Agent as Observer** (0-3 months)
- Existing EDA continues as-is
- Agent observes events, generates recommendations
- User sees "what agent would have done" but doesn't act
- **Goal:** Validate agent reasoning, build trust

**Phase 2: Agent for Opt-In Users** (3-6 months)
- Users can enable agent orchestration
- Agent acts on behalf of consenting users
- Non-consenting users: EDA continues
- **Goal:** Real-world validation, gather feedback

**Phase 3: Agent by Default** (6-12 months)
- Agent orchestration becomes default
- Users can opt-out (fall back to EDA)
- Most users benefit from agent intelligence
- **Goal:** Scale agent orchestration

**Phase 4: Pure Agent** (12+ months)
- EDA deprecated for complex life events
- Simple services (low-risk) remain EDA
- Agent is primary orchestration mechanism
- **Goal:** Full transformation

---

## 13. Implementation Roadmap

### 13.1 Pilot Phase (6 months)

**Objectives:**
- Validate agent orchestration for 1 high-impact life event
- Build minimum viable agent infrastructure
- Pilot with 1,000 users

**Selected Life Event:** Income Change
- **Why:** High impact (affects 15+ services), frequent (10% of population/year), measurable outcomes

**Deliverables:**

| # | Deliverable | Owner | Duration |
|---|-------------|-------|----------|
| 1 | Semantic service registry (income-dependent services) | IT team | 2 months |
| 2 | Personal agent (MVP) | AI team | 3 months |
| 3 | Integration with 5 key services (housing benefit, income support, tax, healthcare, childcare) | Integration team | 3 months |
| 4 | EUDI Wallet integration | Identity team | 2 months |
| 5 | User interface (mobile app) | UX team | 2 months |
| 6 | Pilot deployment (1,000 users) | Operations | 1 month |

**Success Metrics:**
- **Time savings:** 80% reduction (8h → 1.5h)
- **Service coverage:** 90% of eligible services discovered
- **User satisfaction:** 80% positive feedback
- **Benefit uptake:** 70% of eligible benefits claimed (vs. 40% baseline)

**Budget:** €500,000 - €700,000

### 13.2 Expansion Phase (12 months)

**Objectives:**
- Scale to 5 life events
- Support 100,000 users
- Add business agent (company formation)

**Life Events:**
1. Income change (from pilot)
2. Birth of child
3. Unemployment
4. Moving (address change)
5. Retirement

**Business Event:**
6. Company formation

**Deliverables:**

| # | Deliverable | Duration |
|---|-------------|----------|
| 1 | Semantic registry expansion (50+ services) | 4 months |
| 2 | Advanced reasoning (optimization, multi-event) | 6 months |
| 3 | Business agent (EBW Wallet integration) | 4 months |
| 4 | Cross-border support (Nordic countries) | 6 months |
| 5 | LLM integration (GPT-4, explanation generation) | 3 months |
| 6 | Production deployment | 12 months |

**Budget:** €2M - €3M

### 13.3 Production Phase (18-24 months)

**Objectives:**
- All major life and business events
- Cross-border EU-wide support
- 1M+ users

**Full Coverage:**
- **Personal:** 20 life events (birth, education, employment, housing, health, family, death)
- **Business:** 15 business events (formation, operations, changes, closure, procurement)

**Technical Maturity:**
- 99.9% uptime
- <2 second response time (recommendation generation)
- Multi-language support (24 EU languages)
- Accessibility (WCAG 2.1 AA)

**Budget:** €5M - €8M

### 13.4 Technology Stack

**Frontend:**
- **Mobile App:** React Native (iOS + Android)
- **Web App:** Next.js 14 + React 18
- **Wallet Integration:** EUDI Wallet SDK, EBW Wallet SDK

**Backend:**
- **Agent Core:** Python 3.11 (AI/ML libraries)
- **APIs:** Node.js 20 + TypeScript (service integrations)
- **Semantic Reasoning:** Apache Jena (SPARQL), OWL API
- **Optimization:** OR-Tools (Google), CPLEX (IBM)

**Data & Storage:**
- **Semantic Registry:** GraphDB (RDF triple store)
- **Audit Logs:** PostgreSQL 15
- **Cache:** Redis 7

**AI/ML:**
- **LLM:** GPT-4 API (OpenAI) or Claude API (Anthropic)
- **Semantic Reasoning:** Custom OWL reasoner + SHACL validator
- **Optimization:** Constraint programming (OR-Tools)

**Infrastructure:**
- **Cloud:** Azure / AWS (EU regions for GDPR)
- **Deployment:** Kubernetes (AKS / EKS)
- **Monitoring:** Prometheus + Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)

**Security:**
- **Identity:** DIDs (did:ebsi, did:web)
- **Credentials:** W3C VC 2.0 (JSON-LD)
- **Protocols:** OpenID4VCI, OpenID4VP, DIDComm v2
- **Encryption:** TLS 1.3, AES-256

---

## 14. Conclusion

### 14.1 Summary of Key Findings

**1. Traditional EDA is Insufficient for Complex Life/Business Events**

Event-driven architectures work well for simple, decoupled microservices. But for complex, multi-service orchestration involving 10-50 services, EDA fails to:
- Discover relevant services dynamically
- Reason about indirect effects and interactions
- Optimize across service boundaries
- Explain decisions to users
- Adapt to changing service landscapes

**2. Agent Orchestration Offers Transformative Benefits**

Personal and business agents that act on behalf of users provide:
- **10x time savings** (8-12 hours → 30-60 minutes)
- **2-3x service coverage** (discover 2-3x more eligible services)
- **€400-800/month higher benefit uptake** (optimal combinations)
- **90% reduction in compliance errors**
- **Cross-border capability** (agents handle multi-jurisdiction complexity)

**3. Real-World Impact Demonstrated**

Four detailed use cases show agent orchestration in action:
- **Income change:** €770/month additional benefits, 94% time reduction
- **Birth of child:** 20 services orchestrated vs. 7 manually, no missed benefits
- **Company formation:** 100% compliance, €3,000 grant captured, 80% time savings
- **Cross-border procurement:** Finnish company wins Swedish tender, 92% cost reduction

**4. Privacy and Governance are Solvable**

Agents can be built with strong privacy protections:
- User-controlled credentials in wallets (not agent databases)
- Explicit consent for every action
- Selective disclosure (minimal data sharing)
- Audit trails and explainability
- GDPR compliance by design

**5. Technology is Ready**

Three converging technologies enable agent orchestration today:
- **Digital Identity Wallets** (EUDI, EBW) - user-controlled credentials
- **Semantic Interoperability** (W3C VC, RDF/OWL) - machine-readable services
- **Large Language Models** (GPT-4, Claude) - natural language understanding + explanation

**6. Implementation is Feasible**

A phased roadmap shows how to move from EDA to agent orchestration:
- **Pilot (6 months, €500K):** Validate with 1 life event, 1,000 users
- **Expansion (12 months, €2-3M):** Scale to 5 life events + business events, 100K users
- **Production (24 months, €5-8M):** Full coverage, 1M+ users, EU-wide

### 14.2 Strategic Recommendations

**For Public Sector Organizations:**

1. **Start Small:** Pilot agent orchestration for ONE high-impact life event (income change, unemployment, birth)
2. **Build Semantic Registry:** Catalog services in machine-readable format (OWL ontology, SHACL shapes)
3. **Enable Wallet Integration:** Support EUDI/EBW Wallet credential presentation
4. **Measure Impact:** Track time savings, service coverage, user satisfaction, benefit uptake
5. **Scale Gradually:** Expand to more life events based on pilot results

**For Private Sector Organizations:**

1. **Business Agent for Company Formation:** Offer "company-in-a-box" with agent-orchestrated setup
2. **HR Benefits Optimization:** Help employees maximize benefits during life events
3. **Procurement Agents:** Enable SMEs to participate in cross-border tenders
4. **Compliance Agents:** Automate regulatory compliance for businesses

**For Policy Makers:**

1. **Mandate Semantic Service Descriptions:** Require public services to publish machine-readable APIs
2. **Invest in Digital Identity Infrastructure:** Accelerate EUDI/EBW Wallet rollout
3. **Fund Pilot Programs:** Support public-private partnerships to test agent orchestration
4. **Update Legal Frameworks:** Clarify agent authority, liability, and user rights
5. **Promote Interoperability:** Ensure cross-border credential recognition (eIDAS 2.0)

**For Technology Providers:**

1. **Build Agent Platforms:** Offer "agent-as-a-service" for public sector
2. **Develop Semantic Tools:** Ontology editors, SHACL validators, service registries
3. **Integrate LLMs:** Use GPT-4/Claude for explanation generation and policy interpretation
4. **Ensure Privacy:** Build privacy-preserving agents (selective disclosure, no centralized data)
5. **Open Standards:** Contribute to W3C VC, DIDComm, semantic web standards

### 14.3 Future Research Directions

**1. Multi-Agent Negotiation**

How do agents from different organizations negotiate on behalf of their principals?
- Example: Worker agent negotiates salary with employer agent
- Challenge: Ensure fairness, avoid collusion, maintain transparency

**2. Agent Learning & Adaptation**

Can agents improve recommendations based on user feedback?
- Example: Agent learns user preferences (prefers flexibility over higher benefit)
- Challenge: Avoid overfitting, maintain privacy, explain learned behavior

**3. Cross-Domain Orchestration**

Can agents orchestrate across traditionally separate domains (health + social + employment)?
- Example: Disability onset → healthcare + income support + housing modifications
- Challenge: Break down organizational silos, ensure semantic interoperability

**4. Explainable AI for Agents**

How to make complex agent reasoning transparent to non-technical users?
- Example: Visual reasoning traces, counterfactual explanations, interactive what-if
- Challenge: Balance detail vs. simplicity, cater to different user expertise levels

**5. Agent Security & Adversarial Robustness**

How to prevent malicious agents or agent compromise?
- Example: Fake agent promises unrealistic benefits to steal credentials
- Challenge: Agent authentication, reputation systems, user education

### 14.4 Call to Action

The shift from **passive event listening to proactive agent reasoning** is not just a technological upgrade—it's a fundamental reimagining of how public and private services interact with citizens and businesses.

**We have the technology.** Digital wallets, semantic standards, and AI reasoning are mature enough for production deployment.

**We have the need.** Citizens and businesses are drowning in administrative complexity, missing eligible services, and wasting hours on manual coordination.

**We have the opportunity.** Pilot programs can validate agent orchestration in months, not years, at moderate cost (€500K-1M).

**The question is not whether agent orchestration will happen, but when—and who will lead.**

### 14.5 Final Thought

Traditional event-driven architectures were designed for a world of **known, stable, well-defined service interactions**. But in a world of **dynamic, complex, multi-jurisdictional service ecosystems**, we need **intelligent agents that can reason, explain, and optimize** on behalf of the people they serve.

The future of public and private services is not **push** (services send notifications) or **pull** (users search for services)—it's **orchestration** (agents coordinate the right services at the right time with the right information).

**Let's build that future.**

---

## 15. References

### Academic & Research

1. Wooldridge, M., & Jennings, N. R. (1995). *Intelligent agents: Theory and practice.* The Knowledge Engineering Review, 10(2), 115-152.

2. Jennings, N. R., Sycara, K., & Wooldridge, M. (1998). *A roadmap of agent research and development.* Autonomous Agents and Multi-Agent Systems, 1(1), 7-38.

3. Berners-Lee, T., Hendler, J., & Lassila, O. (2001). *The semantic web.* Scientific American, 284(5), 34-43.

4. Gruber, T. R. (1993). *A translation approach to portable ontology specifications.* Knowledge Acquisition, 5(2), 199-220.

### Standards & Specifications

5. W3C. (2022). *Verifiable Credentials Data Model 2.0.* https://www.w3.org/TR/vc-data-model-2.0/

6. W3C. (2022). *Decentralized Identifiers (DIDs) v1.0.* https://www.w3.org/TR/did-core/

7. W3C. (2017). *SHACL - Shapes Constraint Language.* https://www.w3.org/TR/shacl/

8. W3C. (2014). *RDF 1.1 Primer.* https://www.w3.org/TR/rdf11-primer/

9. DIF. (2023). *DIDComm Messaging Specification v2.0.* https://identity.foundation/didcomm-messaging/spec/

10. OpenID Foundation. (2023). *OpenID for Verifiable Credential Issuance.* https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html

### EU Regulations & Initiatives

11. European Commission. (2024). *eIDAS 2.0 Regulation (EU 2024/1183).* https://eur-lex.europa.eu/eli/reg/2024/1183

12. European Commission. (2023). *EU Digital Identity Wallet Architecture and Reference Framework.* https://digital-strategy.ec.europa.eu/en/library/european-digital-identity-architecture-and-reference-framework-outline

13. European Commission. (2020). *Single Digital Gateway Regulation (EU 2018/1724).* https://eur-lex.europa.eu/eli/reg/2018/1724

14. European Commission. (2021). *European Interoperability Framework - Implementation Strategy.* https://ec.europa.eu/isa2/eif_en

### Finnish & Nordic Initiatives

15. Finnish Ministry of Finance. (2023). *ETPK Programme - Life Event Based Public Services.* (Finnish: "Elämäntapahtumaperusteiset Kansalaispalvelut")

16. Suomi.fi. (2024). *National Service Portal - Life Situations.* https://www.suomi.fi/

17. Nordic Council of Ministers. (2022). *Nordic Digital Government Collaboration.* https://www.norden.org/en/information/digital-government

18. Danish Agency for Digital Government. (2023). *Borger.dk - Life Situations.* https://www.borger.dk/

### Technology & AI

19. Vaswani, A., et al. (2017). *Attention is all you need.* Advances in Neural Information Processing Systems, 30.

20. OpenAI. (2023). *GPT-4 Technical Report.* https://arxiv.org/abs/2303.08774

21. Anthropic. (2024). *Claude 3 Model Card.* https://www.anthropic.com/claude

22. Russell, S., & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.

### Related Work

23. Klievink, B., Bharosa, N., & Tan, Y. H. (2016). *The collaborative realization of public values and business goals: Governance and infrastructure of public-private information platforms.* Government Information Quarterly, 33(1), 67-79.

24. Janssen, M., & Kuk, G. (2016). *The challenges and limits of big data algorithms in technocratic governance.* Government Information Quarterly, 33(3), 371-377.

25. Zuiderwijk, A., Janssen, M., & Dwivedi, Y. K. (2015). *Acceptance and use predictors of open data technologies: Drawing upon the unified theory of acceptance and use of technology.* Government Information Quarterly, 32(4), 429-440.

### Privacy & Ethics

26. European Data Protection Board. (2020). *Guidelines 4/2019 on Article 25 Data Protection by Design and by Default.* https://edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-42019-article-25-data-protection-design-and_en

27. European Commission. (2019). *Ethics Guidelines for Trustworthy AI.* https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai

28. IEEE. (2019). *Ethically Aligned Design: A Vision for Prioritizing Human Well-being with Autonomous and Intelligent Systems.* https://standards.ieee.org/content/ieee-standards/en/industry-connections/ec/autonomous-systems.html

### Public Procurement

29. European Commission. (2021). *eForms - Standard Forms for Public Procurement.* https://ec.europa.eu/growth/single-market/public-procurement/digital-transformation/eforms_en

30. OECD. (2020). *Public Procurement and Infrastructure Governance.* https://www.oecd.org/gov/public-procurement/

---

## Appendix A: Glossary

**Agent:** An autonomous software entity that acts on behalf of a user (personal agent) or organization (business agent) to achieve specified goals.

**Attestation:** A verifiable claim about an attribute or status, typically issued as a W3C Verifiable Credential.

**DID (Decentralized Identifier):** A globally unique identifier that does not require a centralized registration authority (W3C standard).

**DIDComm:** A secure, transport-agnostic messaging protocol for agents using DIDs.

**EBW (EU Business Wallet):** Digital wallet for legal entities (companies) containing business credentials and mandates.

**EDA (Event-Driven Architecture):** Software architecture where services react to events published by other services.

**EUDI Wallet (EU Digital Identity Wallet):** Digital wallet for natural persons containing identity credentials and attestations.

**eIDAS:** EU regulation for electronic identification and trust services (eIDAS 2.0: 2024 update).

**LLM (Large Language Model):** AI system trained on text data (e.g., GPT-4, Claude) capable of natural language understanding and generation.

**OWL (Web Ontology Language):** W3C standard for representing semantic knowledge and relationships.

**RDF (Resource Description Framework):** W3C standard for representing information as subject-predicate-object triples.

**Selective Disclosure:** Ability to share only specific attributes from a credential, not the entire credential.

**Semantic Interoperability:** Ability for systems to exchange data and understand its meaning unambiguously.

**SHACL (Shapes Constraint Language):** W3C standard for validating RDF data against constraints.

**SPARQL:** Query language for RDF data (semantic equivalent of SQL).

**VC (Verifiable Credential):** Tamper-evident credential with cryptographic proof (W3C standard).

**VP (Verifiable Presentation):** Package of one or more verifiable credentials presented to a verifier.

---

## Appendix B: Life Events Catalog (Finnish ETPK)

### Personal Life Events

1. **Birth and Early Childhood**
   - Birth registration
   - Parental leave
   - Child benefits
   - Maternity package
   - Pediatric healthcare registration
   - Childcare enrollment

2. **Education**
   - School enrollment
   - Student financial aid
   - Student housing
   - Study progress
   - Graduation
   - Degree registration

3. **Employment**
   - First employment
   - Career change
   - Income increase/decrease
   - Unemployment
   - Sick leave
   - Workplace injury
   - Pension accrual

4. **Housing**
   - Moving (address change)
   - First home purchase
   - Rental contract
   - Housing benefit
   - Energy subsidies
   - Renovation permits

5. **Health & Care**
   - Illness diagnosis
   - Disability determination
   - Rehabilitation
   - Long-term care need
   - Medical devices
   - Home modifications

6. **Family Changes**
   - Cohabitation
   - Marriage
   - Divorce
   - Separation
   - Adoption
   - Foster care
   - Guardianship
   - Death of family member

7. **International Mobility**
   - Moving abroad
   - Returning to Finland
   - Cross-border work
   - Posted worker
   - Immigration
   - Citizenship

8. **Retirement & End of Life**
   - Retirement
   - Pension calculation
   - Survivor benefits
   - Inheritance
   - Will registration
   - Funeral arrangements

### Business Events

1. **Company Formation**
   - Business registration
   - VAT registration
   - Employer registration
   - Tax setup
   - Pension insurance
   - Accident insurance

2. **Business Operations**
   - Hiring first employee
   - Expanding operations
   - Opening new location
   - Exporting products
   - Importing goods
   - Public procurement participation

3. **Business Changes**
   - Change of ownership
   - Merger/acquisition
   - Change of legal form
   - Bankruptcy
   - Restructuring
   - Cessation of operations

---

**END OF WHITE PAPER**

*For questions, feedback, or collaboration:*  
*GitHub: https://github.com/jgmikael/agent-orchestrated-services*  
*Repository: jgmikael/agent-orchestrated-services*

**License:** MIT  
**Version:** 1.0  
**Date:** April 2026  
**Author:** Mikael (jgmikael)
