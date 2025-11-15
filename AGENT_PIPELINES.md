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


## Workflow Builder Pipeline

The Workflow Builder creates Mastra workflows through a multi-agent orchestration with research, planning, and execution phases.

### Overall Workflow Builder Architecture

```
User Request: "Create workflow for email automation"
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ PHASE 1: RESEARCH                                       │
│ ─────────────────────────────────────────────────────── │
│ Agent: Research Agent                                   │
│ Prompt: researchAgent.prompt({                          │
│   projectStructure,                                     │
│   dependencies,                                         │
│   hasWorkflowsDir                                       │
│ })                                                      │
│                                                         │
│ Instructions: workflowResearch (comprehensive guide)    │
│                                                         │
│ Gathers information about:                              │
│ - createWorkflow(), createStep() usage                  │
│ - Workflow patterns and conventions                     │
│ - Schema definitions and types                          │
│ - Best practices and examples                           │
│                                                         │
│ Uses: Docs and examples tools                           │
│                                                         │
│ Output: {                                               │
│   coreC│oncepts: {...},                                 │
│   bestPractices: {...},                                 │
│   codeExamples: {...},                                  │
│   technicalDetails: {...}                               │
│ }                                                       │
└────────┬────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ PHASE 2: TASK PLANNING                                 │
│ ─────────────────────────────────────────────────────── │
│ Agent: Planning Agent                                   │
│ Prompt: planningAgent.initialPrompt({                   │
│   action: 'create',                                     │
│   workflowName,                                         │
│   description,                                          │
│   requirements,                                         │
│   discoveredWorkflows,                                  │
│   projectStructure,                                     │
│   research (from Phase 1)                               │
│ })                                                      │
│                                                         │
│ Responsibilities:                                       │
│ 1. Analyze requirements thoroughly                      │
│ 2. Identify decision points needing user input          │
│ 3. Create specific, actionable tasks                    │
│ 4. Formulate clarifying questions                       │
│                                                         │
│ Output: {                                               │
│   tasks: [                                              │
│     {                                                   │
│       id: "task-1",                                     │
│       content: "Create types.ts with schemas",          │
│       priority: 1,                                      │
│       dependencies: []                                  │
│     },                                                  │
│     ...                                                 │
│   ],                                                    │
│   questions: [                                          │
│     {                                                   │
│       question: "Which email provider?",                │
│       type: "choice",                                   │
│       options: ["sendgrid", "mailgun", "ses"],          │
│       context: "For sending emails"                     │
│     }                                                   │
│   ]                                                     │
│ }                                                       │
└────────┬────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ USER INTERACTION: Answer Questions                     │
│ ─────────────────────────────────────────────────────── │
│ IF questions.length > 0:                                │
│   ├─ Present questions to user                         │
│   ├─ Collect answers                                   │
│   ├─ Store in QA pairs with timestamps                 │
│   └─ Refine task plan with answers                     │
│                                                         │
│ Refinement Prompt: planningAgent.refinementPrompt({    │
│   storedQAPairs,                                        │
│   userAnswers,                                          │
│   hasTaskFeedback                                       │
│ })                                                      │
│                                                         │
│ Loop until no more questions OR user approves tasks     │
└────────┬────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│ PHASE 3: EXECUTION                                      │
│ ─────────────────────────────────────────────────────── │
│ Agent: Execution Agent                                  │
│ Prompt: executionAgent.prompt({                         │
│   action: 'create',                                     │
│   workflowName,                                         │
│   tasks (pre-loaded in taskManager),                    │
│   resumeData (if continuing)                            │
│ })                                                      │
│                                                         │
│ Critical Instructions:                                  │
│ 1. EXPLORE PROJECT STRUCTURE FIRST                      │
│    └─ listDirectory, readFile to understand layout      │
│                                                         │
│ 2. FOLLOW PROJECT CONVENTIONS                           │
│    └─ Examine existing workflows/agents                 │
│                                                         │
│ 3. USE PRE-LOADED TASK LIST                            │
│    └─ taskManager.list() to see all tasks              │
│                                                         │
│ 4. COMPLETE EVERY SINGLE TASK                          │
│    └─ taskManager.update() to mark progress            │
│                                                         │
│ 5. MANDATORY FOLDER STRUCTURE                          │
│    src/mastra/workflows/workflow-name/                  │
│    ├── types.ts (all Zod schemas)                       │
│    ├── steps.ts (all step definitions)                  │
│    ├── workflow.ts (main composition)                   │
│    └── utils.ts (helper functions, if needed)           │
│                                                         │
│ Execution Loop:                                         │
│ ┌────────────────────────────────┐                      │
│ │ WHILE tasks_pending:           │                      │
│ │   1. Get next task             │                      │
│ │   2. Mark task in_progress     │                      │
│ │   3. Execute task              │                      │
│ │   4. Validate with tools       │                      │
│ │   5. Mark task completed       │                      │
│ │   6. IF needs user input:      │                      │
│ │      └─ Return questions       │                      │
│ │   7. IF all tasks complete:    │                      │
│ │      └─ Return status=complete │                      │
│ └────────────────────────────────┘                      │
│                                                         │
│ Validation: validateCode({                              │
│   validationType: ['types', 'lint'],                    │
│   files: ['src/workflows/...']                          │
│ })                                                      │
│                                                         │
│ Output: {                                               │
│   status: 'completed'|'needs_input',                    │
│   completedTasks: [...],                                │
│   questions: [...] (if needs input)                     │
│ }                                                       │
└────────┬────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────┐
│ RESULT: Workflow Created        │
│ ─────────────────────────────── │
│ Files created:                  │
│ - types.ts (schemas)            │
│ - steps.ts (step definitions)   │
│ - workflow.ts (composition)     │
│ - utils.ts (helpers, optional)  │
│                                 │
│ All validated and ready to use  │
└─────────────────────────────────┘
```

### Task Planning Question Management

**QA Pair Tracking:**
```typescript
{
  askedAt: timestamp,
  question: {
    question: "Which email provider?",
    type: "choice"|"text"|"boolean",
    options: ["sendgrid", "mailgun"],
    context: "For sending emails"
  },
  answer: "sendgrid",
  answeredAt: timestamp
}
```

**Rules:**
- NEVER ask questions that have already been asked
- Track all QA pairs with timestamps
- Use storedQAPairs to avoid duplicates
- Refine task plan based on accumulated answers

---

## Task Planning Pipeline

Detailed view of the task planning phase with question-answer iterations.

```
Initial Input: {
  action: 'create'|'edit',
  workflowName: 'email-automation',
  description: 'Automate email sending',
  requirements: 'Send emails via API'
}
   │
   ▼
┌──────────────────────────────────────────────────────┐
│ ITERATION 1: Initial Planning                       │
│ ────────────────────────────────────────────────────  │
│ Prompt: initialPrompt(context)                      │
│                                                      │
│ Analysis:                                            │
│ - Parse user description and requirements           │
│ - Identify ambiguous choices:                        │
│   • Email provider not specified                     │
│   • No database mentioned for tracking               │
│   • Authentication method unclear                    │
│                                                      │
│ Generate:                                            │
│ - Preliminary task list (high-level)                │
│ - Clarifying questions                               │
│                                                      │
│ Output: {                                            │
│   tasks: [                                           │
│     "Set up email provider integration",             │
│     "Create email sending step",                     │
│     "Add error handling",                            │
│     ...                                              │
│   ],                                                 │
│   questions: [                                       │
│     Q1: "Which email provider? (sendgrid/mailgun)",  │
│     Q2: "Store sent emails? (yes/no)"                │
│   ]                                                  │
│ }                                                    │
└──────────┬───────────────────────────────────────────┘
           │
           ▼
User answers: {Q1: "sendgrid", Q2: "yes"}
           │
           ▼
┌──────────────────────────────────────────────────────┐
│ ITERATION 2: Refinement with Answers                │
│ ────────────────────────────────────────────────────  │
│ Prompt: refinementPrompt({                           │
│   storedQAPairs: [                                   │
│     {Q: "Which email provider?", A: "sendgrid"},     │
│     {Q: "Store sent emails?", A: "yes"}              │
│   ],                                                 │
│   previousTasks                                      │
│ })                                                   │
│                                                      │
│ Analysis:                                            │
│ - Incorporate sendgrid-specific implementation       │
│ - Add database storage tasks                         │
│ - Check for remaining ambiguities                    │
│                                                      │
│ Refined Tasks:                                       │
│ 1. "Install @sendgrid/mail dependency"              │
│ 2. "Create sendgrid config in types.ts"             │
│ 3. "Create email-sending step with sendgrid"        │
│ 4. "Create database storage step"                   │
│ 5. "Create workflow composition"                    │
│ 6. "Add error handling and validation"              │
│                                                      │
│ New Questions (if any):                              │
│ - "Which database? (postgres/mysql/libsql)"          │
│                                                      │
│ Output: {                                            │
│   tasks: [...detailed tasks],                        │
│   questions: [Q3] (if new ambiguities found)         │
│ }                                                    │
└──────────┬───────────────────────────────────────────┘
           │
           ▼
User answers Q3 OR approves task list
           │
           ▼
┌──────────────────────────────────────────────────────┐
│ FINAL: Complete Task Plan                           │
│ ────────────────────────────────────────────────────  │
│ All questions answered                               │
│ All ambiguities resolved                             │
│ Tasks are specific and executable                    │
│                                                      │
│ Ready for execution phase                            │
│                                                      │
│ Output: {                                            │
│   tasks: [                                           │
│     {                                                │
│       id: "install-deps",                            │
│       content: "Install @sendgrid/mail",             │
│       priority: 1,                                   │
│       dependencies: []                               │
│     },                                               │
│     {                                                │
│       id: "create-types",                            │
│       content: "Create types.ts with schemas",       │
│       priority: 2,                                   │
│       dependencies: ["install-deps"]                 │
│     },                                               │
│     ...                                              │
│   ],                                                 │
│   questionsAnswered: {                               │
│     "email-provider": "sendgrid",                    │
│     "store-emails": "yes",                           │
│     "database": "libsql"                             │
│   }                                                  │
│ }                                                    │
└──────────────────────────────────────────────────────┘
```

**Key Features:**
- **Iterative Refinement**: Multiple rounds until all ambiguities resolved
- **Question Deduplication**: Never ask same question twice (tracked via storedQAPairs)
- **Dependency Management**: Tasks have priority and dependencies
- **Context Preservation**: All QA pairs retained for reference

---

## Research Agent Pipeline

The Deep Research Agent uses a two-phase systematic approach with explicit loop termination.

```
User Query: "Research quantum computing applications"
   │
   ▼
┌────────────────────────────────────────────────────────┐
│ PHASE 1: INITIAL RESEARCH                             │
│ ──────────────────────────────────────────────────────  │
│ Step 1: Break down topic into 2 focused queries       │
│                                                        │
│ Generated Queries:                                     │
│ Q1: "quantum computing applications in cryptography"  │
│ Q2: "quantum computing applications in drug discovery"│
│                                                        │
│ ┌────────────────────────────────────┐                │
│ │ FOR EACH query:                    │                │
│ │                                    │                │
│ │   ┌─────────────────────────┐     │                │
│ │   │ Search Web              │     │                │
│ │   │ Tool: webSearchTool     │     │                │
│ │   │ Input: query            │     │                │
│ │   │ Output: search_results  │     │                │
│ │   └───────┬─────────────────┘     │                │
│ │           │                        │                │
│ │           ▼                        │                │
│ │   ┌─────────────────────────┐     │                │
│ │   │ Evaluate Relevance      │     │                │
│ │   │ Tool: evaluateResultTool│     │                │
│ │   │ Input: search_results   │     │                │
│ │   │ Output: relevance_score │     │                │
│ │   │ Decision: keep if >0.7  │     │                │
│ │   └───────┬─────────────────┘     │                │
│ │           │                        │                │
│ │           ▼ (IF relevant)          │                │
│ │   ┌─────────────────────────┐     │                │
│ │   │ Extract Learnings       │     │                │
│ │   │ Tool: extractLearningsTool│   │                │
│ │   │ Input: relevant_results │     │                │
│ │   │ Output: {               │     │                │
│ │   │   keyLearnings: [...],  │     │                │
│ │   │   followUpQuestions: [  │     │                │
│ │   │     "How does...",      │     │                │
│ │   │     "What are..."       │     │                │
│ │   │   ]                     │     │                │
│ │   │ }                       │     │                │
│ │   └─────────────────────────┘     │                │
│ │                                    │                │
│ └────────────────────────────────────┘                │
│                                                        │
│ Phase 1 Output:                                       │
│ {                                                      │
│   phase: "initial",                                    │
│   queries: [Q1, Q2],                                   │
│   searchResults: [...relevant results],                │
│   learnings: [                                         │
│     {                                                  │
│       query: Q1,                                       │
│       keyPoints: [...],                                │
│       followUpQuestions: [...]                         │
│     },                                                 │
│     {                                                  │
│       query: Q2,                                       │
│       keyPoints: [...],                                │
│       followUpQuestions: [...]                         │
│     }                                                  │
│   ],                                                   │
│   completedQueries: [Q1, Q2]                           │
│ }                                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ PHASE 2: FOLLOW-UP RESEARCH                           │
│ ──────────────────────────────────────────────────────  │
│ Step 1: Collect ALL follow-up questions from Phase 1  │
│                                                        │
│ Collected Questions:                                   │
│ FQ1: "How does quantum key distribution work?"        │
│ FQ2: "What are current quantum computing limitations?"│
│ FQ3: "How is quantum computing used in molecule sim?" │
│                                                        │
│ ┌────────────────────────────────────┐                │
│ │ FOR EACH follow-up question:       │                │
│ │                                    │                │
│ │   [Same 3-step process as Phase 1] │                │
│ │   1. Search Web                    │                │
│ │   2. Evaluate Relevance            │                │
│ │   3. Extract Learnings             │                │
│ │                                    │                │
│ │   ⚠️  CRITICAL: Do NOT extract     │                │
│ │      follow-up questions from      │                │
│ │      Phase 2 results!              │                │
│ │                                    │                │
│ └────────────────────────────────────┘                │
│                                                        │
│ Phase 2 Output:                                       │
│ {                                                      │
│   phase: "follow-up",                                  │
│   queries: [Q1, Q2, FQ1, FQ2, FQ3],                   │
│   searchResults: [...all results],                     │
│   learnings: [...Phase 1 + Phase 2 learnings],        │
│   completedQueries: [Q1, Q2, FQ1, FQ2, FQ3]           │
│ }                                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼ **STOP HERE - DO NOT CONTINUE**
         │
┌────────────────────────────────────┐
│ FINAL RESEARCH RESULTS             │
│ ──────────────────────────────────  │
│ - 2 initial queries researched     │
│ - 3 follow-up queries researched   │
│ - All learnings extracted          │
│ - Ready for report generation      │
│                                    │
│ Output: JSON with complete         │
│ research findings                  │
└────────────────────────────────────┘
```

**Critical Loop Prevention:**
- **Phase 1:** Extract follow-up questions from learnings
- **Phase 2:** Research those follow-up questions
- **STOP:** Do NOT extract/research follow-up questions from Phase 2 results
- This prevents infinite research loops

**Error Handling:**
- IF all searches fail: Use agent's knowledge to provide basic information
- Always complete the research process even if some searches fail
- Track completedQueries to avoid redundant searches

---


## RAG Pipeline with Reranking

Retrieval-Augmented Generation (RAG) pipeline with relevance-based reranking.

```
User Query: "How does photosynthesis work?"
   │
   ▼
┌────────────────────────────────────────────────────────┐
│ STAGE 1: VECTOR RETRIEVAL                             │
│ ──────────────────────────────────────────────────────  │
│ Process:                                               │
│ 1. Embed query using embedding model                  │
│ 2. Search vector store for similar embeddings         │
│ 3. Retrieve top K documents (e.g., K=10)              │
│                                                        │
│ Input: "How does photosynthesis work?"                │
│                                                        │
│ ┌──────────────────────┐                              │
│ │ Embed Query          │                              │
│ │ Model: text-embedding │                             │
│ │ Output: [0.1, 0.3,...]│                             │
│ └──────┬───────────────┘                              │
│        │                                                │
│        ▼                                                │
│ ┌──────────────────────┐                              │
│ │ Vector Search        │                              │
│ │ Store: Pinecone/     │                              │
│ │        Chroma/       │                              │
│ │        LibSQLVector  │                              │
│ │                      │                              │
│ │ Query: embedding     │                              │
│ │ Top K: 10            │                              │
│ └──────┬───────────────┘                              │
│        │                                                │
│        ▼                                                │
│ Retrieved Documents: [                                 │
│   {                                                    │
│     id: "doc1",                                        │
│     text: "Photosynthesis is the process...",         │
│     score: 0.85,                                       │
│     metadata: {...}                                    │
│   },                                                   │
│   {id: "doc2", text: "...", score: 0.82, ...},        │
│   {id: "doc3", text: "...", score: 0.79, ...},        │
│   ...                                                  │
│   {id: "doc10", text: "...", score: 0.65, ...}        │
│ ]                                                      │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STAGE 2: RELEVANCE RERANKING                          │
│ ──────────────────────────────────────────────────────  │
│ Purpose: Improve precision by reranking with LLM      │
│                                                        │
│ Method: MastraAgentRelevanceScorer                    │
│                                                        │
│ Agent Instructions:                                    │
│ "You are a specialized agent for evaluating the       │
│  relevance of text to queries. Rate how well a text   │
│  passage answers a given query. Output only a number  │
│  between 0 and 1, where 1.0 = Perfectly relevant,     │
│  0.0 = Completely irrelevant. Consider: Direct        │
│  relevance, Completeness, Quality and specificity."   │
│                                                        │
│ ┌────────────────────────────────────────┐            │
│ │ FOR EACH retrieved document:           │            │
│ │                                        │            │
│ │   ┌──────────────────────────┐        │            │
│ │   │ Generate Similarity      │        │            │
│ │   │ Prompt                   │        │            │
│ │   │ ──────────────────────   │        │            │
│ │   │ Prompt Template:         │        │            │
│ │   │ "Rate the semantic       │        │            │
│ │   │  similarity between      │        │            │
│ │   │  the query and text      │        │            │
│ │   │  on a scale from 0-1:    │        │            │
│ │   │                          │        │            │
│ │   │  Query: {userQuery}      │        │            │
│ │   │  Text: {document.text}   │        │            │
│ │   │                          │        │            │
│ │   │  Relevance score (0-1):" │        │            │
│ │   └──────┬───────────────────┘        │            │
│ │          │                             │            │
│ │          ▼                             │            │
│ │   ┌──────────────────────────┐        │            │
│ │   │ LLM Evaluation           │        │            │
│ │   │ Model: gpt-4 / claude    │        │            │
│ │   │ Output: "0.92"           │        │            │
│ │   │ Parsed: 0.92             │        │            │
│ │   └──────────────────────────┘        │            │
│ │                                        │            │
│ └────────────────────────────────────────┘            │
│                                                        │
│ Reranked Results:                                     │
│ [                                                      │
│   {id: "doc3", text: "...", rerankScore: 0.95},       │
│   {id: "doc1", text: "...", rerankScore: 0.92},       │
│   {id: "doc5", text: "...", rerankScore: 0.88},       │
│   {id: "doc2", text: "...", rerankScore: 0.85},       │
│   ...                                                  │
│   {id: "doc8", text: "...", rerankScore: 0.45}        │
│ ]                                                      │
│                                                        │
│ Filter: Keep documents with rerankScore > threshold   │
│ (e.g., threshold = 0.7)                                │
│                                                        │
│ Final Context: Top 5 documents after reranking        │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────┐
│ STAGE 3: GENERATION                                   │
│ ──────────────────────────────────────────────────────  │
│ Construct Augmented Prompt:                           │
│                                                        │
│ System: "You are a helpful assistant. Use the         │
│          provided context to answer questions."       │
│                                                        │
│ Context:                                               │
│ """                                                    │
│ [Document 1]: Photosynthesis is the process by        │
│ which plants convert light energy into chemical       │
│ energy...                                              │
│                                                        │
│ [Document 2]: The light-dependent reactions occur     │
│ in the thylakoid membranes...                         │
│                                                        │
│ [Document 3]: Carbon dioxide is fixed during the      │
│ Calvin cycle...                                        │
│ """                                                    │
│                                                        │
│ User Query: "How does photosynthesis work?"           │
│                                                        │
│ ┌──────────────────────┐                              │
│ │ LLM Generation       │                              │
│ │ ──────────────────   │                              │
│ │ Model: gpt-4 / claude│                              │
│ │ Temperature: 0.7     │                              │
│ │ Max tokens: 500      │                              │
│ └──────┬───────────────┘                              │
│        │                                                │
│        ▼                                                │
│ Generated Response:                                    │
│ "Photosynthesis is the process by which plants        │
│  convert light energy into chemical energy.           │
│  It occurs in two main stages: the light-dependent    │
│  reactions in the thylakoid membranes, and the        │
│  Calvin cycle where CO2 is fixed..."                  │
└────────┬───────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────┐
│ OPTIONAL: Post-Processing      │
│ ──────────────────────────────  │
│ - Citation extraction          │
│ - Fact verification            │
│ - Hallucination detection      │
│   (using Faithfulness scorer)  │
│ - System prompt scrubbing      │
└────────┬───────────────────────┘
         │
         ▼
Final Response with Citations
```

### Reranking Comparison

**Without Reranking:**
```
Vector Search (cosine similarity):
1. doc3 (0.85) - Talks about chlorophyll
2. doc1 (0.82) - Photosynthesis overview ✓ (relevant)
3. doc7 (0.79) - Plant cell structure
4. doc2 (0.75) - Light-dependent reactions ✓ (relevant)
5. doc9 (0.72) - Plant taxonomy

Top 3 include 2 less relevant docs
```

**With LLM Reranking:**
```
Relevance Scoring (semantic understanding):
1. doc1 (0.95) - Photosynthesis overview ✓
2. doc2 (0.92) - Light-dependent reactions ✓
3. doc5 (0.88) - Calvin cycle ✓
4. doc3 (0.75) - Chlorophyll (supporting detail)
5. doc7 (0.45) - Cell structure (tangential)

Top 3 are all highly relevant to query
```

**Advantages of Reranking:**
- Better semantic understanding vs. embedding similarity
- Considers query context and intent
- Filters out tangentially related documents
- Improves final generation quality

---

## Summary

This document cataloged **5 major agent pipelines**:

1. **Evaluation Pipelines** (Extract → Analyze → Reason)
   - Multi-stage prompting for systematic assessment
   - Structured JSON outputs at each stage
   - Weighted scoring and natural language explanations

2. **Workflow Builder Pipeline** (Research → Plan → Execute)
   - Three-phase orchestration with multiple agents
   - Iterative question-answer cycles
   - Mandatory file structure enforcement

3. **Task Planning Pipeline** (Iterative Refinement)
   - Question deduplication tracking
   - Dependency management
   - Context-aware task generation

4. **Research Agent Pipeline** (Two-Phase with Loop Prevention)
   - Explicit phase termination (no infinite loops)
   - Tool orchestration (search → evaluate → extract)
   - Systematic query tracking

5. **RAG Pipeline** (Retrieve → Rerank → Generate)
   - Vector similarity retrieval
   - LLM-based relevance reranking
   - Context-augmented generation

**Common Patterns:**
- **Structured Outputs**: JSON schemas for inter-stage data flow
- **Iterative Refinement**: Loops with explicit termination conditions
- **Validation**: Post-processing steps to ensure quality
- **Error Handling**: Fallback strategies for tool failures
- **Tracking**: State management (completed queries, tasks, QA pairs)

**Data Flow Principles:**
- Each stage produces well-defined outputs
- Outputs become inputs for subsequent stages
- Immutable tracking (never lose information)
- Explicit decision points (if/else, loop conditions)

For specific prompt implementations, refer to [PROMPTS_DOCUMENTATION.md](./PROMPTS_DOCUMENTATION.md).
