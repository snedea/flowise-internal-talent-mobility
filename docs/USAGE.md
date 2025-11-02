# Usage Guide

How to use the Internal Talent Mobility workflow for various career-matching scenarios.

## Quick Start

1. Open Flowise chat interface
2. Enter your query about internal opportunities
3. Router automatically detects intent and routes to appropriate agent
4. Agent processes request using tools and knowledge stores
5. Receive personalized recommendations or actions

---

## Use Case Scenarios

### Scenario 1: New Internal Job Posting

**When**: HR posts a new role internally

**Input Example**:
```
"We have a new Senior Data Scientist position open in the Analytics team. Requirements: Python, ML, 5+ years experience."
```

**What Happens**:
1. Router detects "new position" keywords → Routes to **Opportunity Intake Agent**
2. Agent extracts job requirements using `extractJobRequirements` tool
3. Skills standardized with `standardizeSkills` (maps to Workday ontology)
4. Growth path identified with `identifyGrowthPath`
5. Readiness level estimated with `estimateReadinessLevel`

**Output**:
```
✅ Job posting analyzed successfully!

**Role**: Senior Data Scientist
**Department**: Analytics
**Key Skills**: Python (Advanced), Machine Learning (Expert), Statistics (Advanced)
**Experience Required**: 5+ years in data science
**Growth Path**: IC track, Senior → Principal → Staff
**Readiness Level**: Mid-Senior (L4-L5)

**Next Steps**: Run matching to find qualified internal candidates.
```

---

### Scenario 2: Employee Career Development

**When**: Employee wants to explore growth opportunities

**Input Example**:
```
"I want to explore career growth opportunities within the company."
```

**What Happens**:
1. Router detects "career growth" intent → Routes to **Employee Profiling Agent**
2. Agent queries Workday HCM with `queryWorkdayHCM`
3. Analyzes skills history with `analyzeSkillsHistory`
4. Extracts competencies with `extractCompetencies`
5. Identifies interests with `identifyCareerInterests`
6. Retrieves performance data and certifications

**Output**:
```
✅ Employee profile built successfully!

**Employee**: John Smith (ID: 12345)
**Current Role**: Software Engineer II
**Skills**: JavaScript (Expert), React (Advanced), Node.js (Intermediate), Python (Beginner)
**Performance**: Exceeds Expectations (last 2 reviews)
**Career Interests**: Technical leadership, Backend engineering
**Certifications**: AWS Solutions Architect, Scrum Master

**Growth Opportunities Available**:
- Senior Software Engineer (Backend)
- Tech Lead - Platform Team
- Engineering Manager (with leadership training)

Would you like detailed recommendations for any of these paths?
```

---

### Scenario 3: Skills-Based Matching

**When**: Hiring manager needs internal candidates

**Input Example**:
```
"Find internal candidates who have machine learning and Python skills for the Data Science team."
```

**What Happens**:
1. Router detects "find candidates" + "skills" → Routes to **Matching Engine Agent**
2. Calculates skills match with `calculateSkillsMatch`
3. Analyzes career fit with `analyzeCareerFit`
4. Scores opportunity alignment with `scoreOpportunityAlignment`
5. Identifies hidden candidates with `identifyHiddenCandidates`
6. Ranks candidates with `rankCandidates`

**Output**:
```
✅ Found 8 internal candidates matching criteria!

**Top Matches**:

1. **Sarah Johnson** (Software Engineer III)
   - Match Score: 92%
   - Skills: Python (Expert), ML (Advanced), TensorFlow (Intermediate)
   - Current Team: Backend Engineering
   - Interest in Data Science: High
   - Ready for move: Yes (performance: Exceeds)

2. **Michael Chen** (Data Analyst II)
   - Match Score: 85%
   - Skills: Python (Advanced), ML (Intermediate), SQL (Expert)
   - Current Team: Analytics
   - Interest in Data Science: High
   - Needs development: ML expertise (6 months training recommended)

3. **Hidden Candidate: Emily Rodriguez** (QA Engineer)
   - Match Score: 78%
   - Skills: Python (Expert), Automation (Expert), Statistics (Beginner)
   - Current Team: Quality Assurance
   - Why flagged: Strong Python skills, expressed interest in career change
   - Recommendation: Consider for junior Data Science role with ML training

Would you like to notify any of these candidates?
```

---

### Scenario 4: Performance Review Readiness Assessment

**When**: Manager wants to assess promotion readiness

**Input Example**:
```
"Is Sarah ready for promotion to Team Lead?"
```

**What Happens**:
1. Router detects "ready" + "promotion" → Routes to **Readiness & Performance Agent**
2. Evaluates performance with `evaluatePerformance`
3. Assesses readiness with `assessReadiness`
4. Identifies gaps with `identifyGaps`
5. Recommends preparation with `recommendPreparation`
6. Checks manager feedback with `checkManagerFeedback`

**Output**:
```
✅ Readiness assessment complete!

**Employee**: Sarah Johnson
**Target Role**: Team Lead (Engineering)

**Performance Evaluation**:
- Last 3 reviews: Exceeds Expectations
- Leadership impact: Strong (mentored 2 junior engineers)
- Technical skills: Meets requirements
- Communication: Excellent

**Readiness Assessment**: 🟡 NEARLY READY (85%)

**Gaps Identified**:
1. ❌ Formal leadership training (required for Team Lead)
2. ⚠️  Limited experience with budget/planning
3. ✅ Technical skills: Fully qualified
4. ✅ Team collaboration: Excellent

**Recommended Preparation** (3-6 months):
- [ ] Complete "Leading Teams" training program
- [ ] Shadow current Team Lead for 1 quarter
- [ ] Lead 1-2 cross-team projects
- [ ] Present quarterly planning to leadership

**Manager Feedback**: "Sarah shows strong leadership potential. Recommend training before promotion."

**Timeline**: Ready for promotion in Q3 2025 with recommended preparation.
```

---

### Scenario 5: Personalized Opportunity Recommendations

**When**: Employee asks for role suggestions

**Input Example**:
```
"What opportunities match my skills and career goals?"
```

**What Happens**:
1. Router detects "opportunities" + "match" → Routes to **Recommendation Engine Agent**
2. Generates recommendations with `generateRecommendations`
3. Explains fit with `explainFit`
4. Prioritizes opportunities with `prioritizeOpportunities`
5. Creates message with `createPersonalizedMessage`

**Output**:
```
✅ Personalized recommendations ready!

**For**: John Smith (Software Engineer II)

**🔥 Top Recommendation: Senior Backend Engineer - Payments Team**
**Match Score**: 94%
**Why this fits you**:
- Your Node.js expertise (Advanced) matches perfectly
- Team needs your API design experience
- Payments domain aligns with your interest in fintech
- Natural progression from your current role

**Growth Potential**: Tech Lead path within 18 months

---

**🌟 Hidden Gem: Platform Engineer - Infrastructure Team**
**Match Score**: 78%
**Why you should consider this**:
- Leverages your backend skills in new domain
- Opportunity to learn Kubernetes (you expressed interest last review)
- Cross-functional role (aligns with your career goal)
- Less competitive (only 2 internal applicants)

**Growth Potential**: Principal Engineer track

---

**💡 Stretch Role: Engineering Manager - Mobile Team**
**Match Score**: 65%
**Why this could work**:
- You've mentored 3 junior engineers successfully
- Mobile team needs technical leadership
- Gap: Requires leadership training (6 months)
- Your communication skills are strong

**Preparation Needed**: Complete leadership fundamentals course

---

Would you like to learn more about any of these opportunities?
```

---

### Scenario 6: Internal Transfer Coordination

**When**: Transfer approved, need to coordinate

**Input Example**:
```
"Coordinate internal transfer for John Smith to the Platform team."
```

**What Happens**:
1. Router detects "coordinate transfer" → Routes to **Notification & Coordination Agent**
2. Sends notifications with `sendEmployeeNotification`, `notifyHiringManager`
3. Tracks interest with `trackInterest`
4. Schedules interview with `scheduleInterview`
5. Coordinates transition with `coordinateTransition`
6. Updates HCM with `updateHCMStatus`

**Output**:
```
✅ Transfer coordination initiated!

**Employee**: John Smith
**From**: Backend Engineering Team
**To**: Platform Team (Infrastructure)
**Transfer Type**: Lateral move
**Effective Date**: 2025-02-01

**Notifications Sent**:
- ✅ John Smith (employee notification)
- ✅ Sarah Chen (hiring manager, Platform team)
- ✅ Mike Johnson (current manager)
- ✅ HR Department

**Timeline**:
- Jan 15: Interview scheduled (Sarah Chen + Platform team)
- Jan 22: Transition planning meeting
- Jan 29: Knowledge transfer begins
- Feb 1: Official transfer date

**Workday HCM Status**: Updated to "Transfer in Progress"

**Next Steps**:
1. John to complete interview on Jan 15
2. Hiring manager to confirm role acceptance
3. Current manager to plan backfill
4. HR to process official transfer

**Tracking ID**: TR-2025-00123
**Status**: In Progress
```

---

## Memory-Enabled Agents

Three agents retain conversation context:

### Agent 1: Employee Profiling
**Memory**: Enabled
**Context Window**: 20 messages

**Example Multi-Turn Conversation**:
```
User: "Build my employee profile"
Agent: [Builds profile for John Smith]

User: "What skills am I missing for senior roles?"
Agent: [Remembers John's profile, analyzes gaps]

User: "Recommend training for those skills"
Agent: [Uses previous context to suggest specific training]
```

### Agent 5: Recommendation Engine
**Memory**: Enabled
**Context Window**: 20 messages

**Example**:
```
User: "Recommend opportunities for me"
Agent: [Generates 3 recommendations]

User: "Tell me more about the Platform Engineer role"
Agent: [Remembers previous recommendations, provides details]

User: "I'm interested - what are the next steps?"
Agent: [Provides application steps based on context]
```

### Agent 6: Notification & Coordination
**Memory**: Enabled
**Context Window**: 20 messages

**Example**:
```
User: "Schedule transfer for John to Platform team"
Agent: [Initiates coordination]

User: "What's the status?"
Agent: [Remembers transfer request, provides update]

User: "Reschedule interview to Jan 20"
Agent: [Updates based on context]
```

---

## Best Practices

1. **Be Specific**: More details = better matches
   - ❌ "Find candidates"
   - ✅ "Find candidates with Python and ML skills for Data Science team"

2. **Use Natural Language**: Router understands conversational queries
   - "I want to grow my career"
   - "Who can fill this role internally?"
   - "Is Sarah ready for promotion?"

3. **Follow Up**: Use memory-enabled agents for multi-turn conversations
   - Initial query → Follow-up questions → Action steps

4. **Leverage Explainability**: Ask "why" for recommendations
   - "Why do you recommend this role?"
   - "What skills am I missing?"

5. **Track Progress**: Use coordination agent for ongoing transfers
   - Check status
   - Update timeline
   - Reschedule meetings

---

## Advanced Features

### State Management

Workflow tracks state across agents:
- `current_opportunity_id`: Active job posting
- `candidate_list`: Matched employees
- `engagement_status`: Tracking responses
- `transition_phase`: Transfer stage

Access state:
```
User: "What's the status of opportunity #12345?"
Agent: [Retrieves state, provides update]
```

### Tool Chaining

Agents can use multiple tools sequentially:
```
1. extractJobRequirements (get requirements)
2. standardizeSkills (normalize to ontology)
3. calculateSkillsMatch (find candidates)
4. rankCandidates (order by fit)
```

### Knowledge Retrieval

Agents retrieve relevant context from knowledge stores:
- Job descriptions
- Skills taxonomy
- Career frameworks
- Performance criteria
- Communication templates

---

See [INSTALLATION.md](INSTALLATION.md) for setup and [TOOLS.md](TOOLS.md) for tool reference.
