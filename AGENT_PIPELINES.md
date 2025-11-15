# Agent Pipelines and Workflow Schemas

This document details how AI prompts are orchestrated in sequential and parallel workflows within the Mastra framework. Each pipeline shows the flow of data, prompt invocations, and decision points.

## Table of Contents

1. [Evaluation Pipelines](#evaluation-pipelines)
2. [Workflow Builder Pipeline](#workflow-builder-pipeline)
3. [Task Planning Pipeline](#task-planning-pipeline)
4. [Research Agent Pipeline](#research-agent-pipeline)
5. [RAG Pipeline with Reranking](#rag-pipeline-with-reranking)

---

## Evaluation Pipelines

Evaluation scorers assess LLM outputs using multi-stage prompting patterns. Most scorers follow a three-stage pipeline: Extract → Analyze → Reason.

### General Evaluation Pipeline Schema

```
┌─────────────────┐
│  User Input +   │
│  Agent Output + │
│  Context (opt)  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│ STAGE 1: EXTRACTION                                 │
│ ─────────────────────────────────────────────────── │
│ Prompt: createExtractPrompt(output)                 │
│ Purpose: Break output into analyzable units         │
│ Output: JSON with claims/statements/opinions array  │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│ STAGE 2: ANALYSIS                                   │
│ ─────────────────────────────────────────────────── │
│ Prompt: createAnalyzePrompt({                       │
│   extractedUnits,                                   │
│   context,                                          │
│   userQuery                                         │
│ })                                                  │
│ Purpose: Evaluate each unit against criteria        │
│ Output: JSON with verdicts/scores array            │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│ STAGE 3: REASONING                                  │
│ ─────────────────────────────────────────────────── │
│ Prompt: createReasonPrompt({                        │
│   score,                                            │
│   verdicts,                                         │
│   scale                                             │
│ })                                                  │
│ Purpose: Generate human-readable explanation        │
│ Output: Natural language explanation string         │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│ Final Result:   │
│ - Score (0-1)   │
│ - Explanation   │
│ - Metadata      │
└─────────────────┘
```

### Specific Scorer Pipelines

#### 1. Faithfulness Scorer Pipeline

**Purpose:** Verify LLM outputs are factually consistent with provided context.

```
Input: {userInput, agentOutput, context[]}
   │
   ▼
┌──────────────────────────────────────────┐
│ EXTRACT CLAIMS                           │
│ ──────────────────────────────────────── │
│ Agent: Faithfulness Extract Agent       │
│ Prompt: createFaithfulnessExtractPrompt │
│ Input: agentOutput                       │
│ Output: {claims: string[]}               │
│                                          │
│ Example output:                          │
│ {                                        │
│   "claims": [                            │
│     "Tesla Model S launched in 2012",    │
│     "Model S has 405 mile range",        │
│     "Accelerates 0-60 in 1.99 seconds"   │
│   ]                                      │
│ }                                        │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│ ANALYZE CLAIMS                           │
│ ──────────────────────────────────────── │
│ Agent: Faithfulness Analyze Agent       │
│ Prompt: createFaithfulnessAnalyzePrompt │
│ Input: {claims, context}                 │
│ Output: {verdicts: [...]}                │
│                                          │
│ For each claim, determine:              │
│ - "yes": Supported by context           │
│ - "no": Contradicts context              │
│ - "unsure": Not mentioned in context     │
│                                          │
│ Example output:                          │
│ {                                        │
│   "verdicts": [                          │
│     {                                    │
│       "claim": "...",                    │
│       "verdict": "yes",                  │
│       "reason": "Explicitly stated..."   │
│     },                                   │
│     ...                                  │
│   ]                                      │
│ }                                        │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│ CALCULATE SCORE                          │
│ ──────────────────────────────────────── │
│ Logic: score = (yes_count / total)      │
│                                          │
│ Example:                                 │
│ 2 "yes" + 1 "unsure" = 2/3 = 0.67       │
└──────────┬───────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────┐
│ GENERATE EXPLANATION                     │
│ ──────────────────────────────────────── │
│ Agent: Faithfulness Reason Agent        │
│ Prompt: createFaithfulnessReasonPrompt  │
│ Input: {score, verdicts, context}        │
│ Output: explanation string               │
│                                          │
│ Example:                                 │
│ "The score is 0.67 because 2 out of 3   │
│  claims are supported by context..."     │
└──────────┬───────────────────────────────┘
           │
           ▼
Final Result: {score: 0.67, reason: "...", verdicts: [...]}
```

**Data Flow:**
1. **Extract:** agentOutput → claims[]
2. **Analyze:** claims[] + context[] → verdicts[]
3. **Score:** verdicts[] → numeric score (0-1)
4. **Reason:** score + verdicts + context → explanation

---

#### 2. Prompt Alignment Scorer Pipeline

**Purpose:** Evaluate how well responses align with user/system prompts.

```
Input: {userPrompt?, systemPrompt?, agentResponse, evaluationMode}
   │
   ▼
┌──────────────────────────────────────────────────┐
│ ANALYZE ALIGNMENT                                │
│ ────────────────────────────────────────────────  │
│ Agent: Prompt Alignment Analyzer                │
│ Prompt: createAnalyzePrompt({                    │
│   userPrompt,                                    │
│   systemPrompt,                                  │
│   agentResponse,                                 │
│   evaluationMode: 'user'|'system'|'both'         │
│ })                                               │
│                                                  │
│ Evaluates 4 dimensions:                         │
│ 1. Intent Alignment (40% weight)                │
│ 2. Requirements Fulfillment (30% weight)        │
│ 3. Completeness (20% weight)                    │
│ 4. Response Appropriateness (10% weight)        │
│                                                  │
│ Output Structure:                                │
│ {                                                │
│   "intentAlignment": {                           │
│     "score": 0.0-1.0,                            │
│     "primaryIntent": "...",                      │
│     "isAddressed": true/false,                   │
│     "reasoning": "..."                           │
│   },                                             │
│   "requirementsFulfillment": {                   │
│     "requirements": [                            │
│       {                                          │
│         "requirement": "...",                    │
│         "isFulfilled": true/false,               │
│         "reasoning": "..."                       │
│       }                                          │
│     ],                                           │
│     "overallScore": 0.0-1.0                      │
│   },                                             │
│   "completeness": {...},                         │
│   "responseAppropriateness": {...},              │
│   "overallAssessment": "..."                     │
│ }                                                │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ CALCULATE WEIGHTED SCORE                         │
│ ────────────────────────────────────────────────  │
│ score = (intentAlignment × 0.40) +               │
│         (requirementsFulfillment × 0.30) +       │
│         (completeness × 0.20) +                  │
│         (responseAppropriateness × 0.10)         │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ GENERATE EXPLANATION                             │
│ ────────────────────────────────────────────────  │
│ Agent: Prompt Alignment Reason Agent             │
│ Prompt: createReasonPrompt({                     │
│   score,                                         │
│   analysis,                                      │
│   userPrompt,                                    │
│   systemPrompt,                                  │
│   evaluationMode                                 │
│ })                                               │
│                                                  │
│ Output:                                          │
│ "The score is 0.95 because the response          │
│  perfectly addresses the primary intent and      │
│  fulfills all requirements, with only minor      │
│  gaps in documentation completeness."            │
└──────────┬───────────────────────────────────────┘
           │
           ▼
Final Result: {score, analysis, reason}
```

**Evaluation Mode Differences:**
- **user:** Evaluates against user's prompt only
- **system:** Evaluates against system behavioral guidelines only
- **both:** Evaluates against both user prompt AND system guidelines

---

#### 3. Tool Call Accuracy Scorer Pipeline

**Purpose:** Assess whether agent selected appropriate tools for user requests.

```
Input: {userInput, agentResponse, toolsCalled[], availableTools}
   │
   ▼
┌──────────────────────────────────────────────────┐
│ EXTRACT TOOL CALLS                               │
│ ────────────────────────────────────────────────  │
│ Agent: Tool Call Extractor                      │
│ Prompt: createExtractToolsPrompt(agentOutput)   │
│ Input: agentResponse                             │
│ Output: toolsCalled: string[]                    │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ ANALYZE TOOL APPROPRIATENESS                     │
│ ────────────────────────────────────────────────  │
│ Agent: Tool Call Accuracy Analyzer               │
│ Prompt: createAnalyzePrompt({                    │
│   userInput,                                     │
│   agentResponse,                                 │
│   toolsCalled,                                   │
│   availableTools                                 │
│ })                                               │
│                                                  │
│ Decision Tree:                                   │
│                                                  │
│ IF toolsCalled.length === 0:                     │
│   ├─ Did user make actionable request?          │
│   ├─ Did agent appropriately ask clarification? │
│   └─ Output: {                                   │
│        appropriateNotToCall: true/false,         │
│        missingTools: []                          │
│      }                                           │
│                                                  │
│ ELSE (tools were called):                        │
│   ├─ For each tool in toolsCalled:              │
│   │   ├─ Does it DIRECTLY address explicit      │
│   │   │   user request?                          │
│   │   └─ wasAppropriate: yes/no + reasoning     │
│   └─ Identify tools that SHOULD have been       │
│       called but weren't                         │
│                                                  │
│ Output: {                                        │
│   evaluations: [                                 │
│     {                                            │
│       toolCalled: "searchCryptoCoins",           │
│       wasAppropriate: true,                      │
│       reasoning: "User explicitly asked for..."  │
│     }                                            │
│   ],                                             │
│   missingTools: ["getCryptoPrice"]               │
│ }                                                │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ CALCULATE SCORE                                  │
│ ────────────────────────────────────────────────  │
│ appropriateCount = evaluations.filter(           │
│   e => e.wasAppropriate                          │
│ ).length                                         │
│                                                  │
│ totalTools = toolsCalled.length +               │
│              missingTools.length                 │
│                                                  │
│ score = appropriateCount / totalTools            │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────┐
│ GENERATE ONE-SENTENCE EXPLANATION                │
│ ────────────────────────────────────────────────  │
│ Agent: Tool Call Reason Agent                    │
│ Prompt: createReasonPrompt({                     │
│   userInput,                                     │
│   score,                                         │
│   evaluations,                                   │
│   missingTools                                   │
│ })                                               │
│                                                  │
│ Requirement: ONE concise sentence only           │
└──────────┬───────────────────────────────────────┘
           │
           ▼
Final Result: {score, evaluations, missingTools, reason}
```

**Key Evaluation Rules:**
- Only mark tools as appropriate if they DIRECTLY address explicit user request
- Tools that are "helpful" but not requested = inappropriate
- Distinguish between: acting immediately vs. gathering more information
- Asking clarifying questions for vague requests = appropriate (missingTools: [])

---

