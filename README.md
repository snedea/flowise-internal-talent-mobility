# Internal Talent Mobility & Career Matching - Flowise Workflow

AI-powered internal career coach that matches employees to new opportunities within the organization. Uses Workday Skills Cloud to analyze employee capabilities, recommend personalized career paths, and facilitate internal mobility instead of external hiring.

![Flowise Multi-Agent Workflow](https://img.shields.io/badge/Flowise-Multi--Agent-blue)
![Agents](https://img.shields.io/badge/Agents-7-green)
![Tools](https://img.shields.io/badge/Custom_Tools-20+-orange)

## Features

✅ **7 Specialized AI Agents** for comprehensive talent mobility
✅ **Intelligent Router** with scenario-based intent detection
✅ **20+ Custom Tools** for Workday HCM/Skills Cloud integration
✅ **Memory-Enabled Agents** for contextual conversations
✅ **Multi-Factor Matching** - skills, experience, aspirations, performance
✅ **Personalized Recommendations** with explainable AI
✅ **Automated Coordination** for internal transfers and transitions

## Quick Start

### Prerequisites

- [Flowise](https://flowiseai.com/) instance (v1.4.0+)
- Workday HCM access (for custom tools implementation)
- Workday Skills Cloud integration (optional but recommended)

### Installation

1. **Import Workflow into Flowise**
   ```bash
   # In Flowise UI:
   # 1. Navigate to "Agentflows"
   # 2. Click "Import"
   # 3. Select "internal-talent-mobility-flow.json"
   # 4. Verify all 9 nodes and 8 edges imported successfully
   ```

2. **Implement Custom Tools** (See [TOOLS.md](docs/TOOLS.md))

   The workflow references 20+ custom tools for Workday integration. You must create these tools in Flowise:
   - Workday HCM queries
   - Skills Cloud analysis
   - Matching algorithms
   - Notification systems

3. **Configure Knowledge Stores** (Optional)

   Configure document stores and vector embeddings for:
   - Job descriptions library
   - Skills taxonomy
   - Career frameworks
   - Performance criteria
   - Communication templates

4. **Test the Workflow**
   ```
   User: "We have a new Senior Engineer position open"
   → Routes to Opportunity Intake Agent

   User: "I want to grow my career at this company"
   → Routes to Employee Profiling Agent

   User: "Find candidates with Python skills"
   → Routes to Matching Engine Agent
   ```

## Architecture

### System Overview

```
User Input
    ↓
Start Node (Entry Point)
    ↓
Opportunity & Growth Router (Intent Detection)
    ├─[Scenario 0]─> Opportunity Intake Agent
    ├─[Scenario 1]─> Employee Profiling Agent
    ├─[Scenario 2]─> Matching Engine Agent
    ├─[Scenario 3]─> Career Path Analysis Agent
    ├─[Scenario 4]─> Readiness & Performance Agent
    ├─[Scenario 5]─> Recommendation Engine Agent
    └─[Scenario 6]─> Notification & Coordination Agent
```

### Specialized Agents

| Agent | Purpose | Tools | Memory |
|-------|---------|-------|--------|
| **Opportunity Intake** | Analyzes job postings, extracts requirements | 4 | No |
| **Employee Profiling** | Builds comprehensive employee profiles | 6 | ✅ Yes |
| **Matching Engine** | Multi-factor employee-opportunity matching | 5 | No |
| **Career Path Analysis** | Maps career trajectories and growth paths | 4 | No |
| **Readiness & Performance** | Assesses employee readiness for roles | 5 | No |
| **Recommendation Engine** | Generates personalized recommendations | 4 | ✅ Yes |
| **Notification & Coordination** | Manages communications and transitions | 6 | ✅ Yes |

## Use Cases

### 1. New Internal Job Posting
```
Input: "We have a new Senior Data Scientist position open in the Analytics team"
→ Opportunity Intake Agent analyzes the role
→ Extracts: Python, ML, 5+ years experience, Analytics domain
→ Standardizes skills using Workday ontology
→ Identifies growth path and readiness level
```

### 2. Employee Career Development
```
Input: "I want to explore career growth opportunities"
→ Employee Profiling Agent builds comprehensive profile
→ Retrieves: Skills history, performance, certifications
→ Identifies: Career interests and aspirations
→ Generates: Rich employee profile with explicit and inferred skills
```

### 3. Skills-Based Matching
```
Input: "Find internal candidates for a machine learning role"
→ Matching Engine Agent performs multi-factor analysis
→ Scores: Skills alignment, experience fit, career goals
→ Identifies: Hidden candidates (employees who may not have applied)
→ Returns: Ranked list of top candidates with fit scores
```

### 4. Performance Review Readiness
```
Input: "Is Sarah ready for a promotion to Team Lead?"
→ Readiness & Performance Agent assesses readiness
→ Evaluates: Performance history, skill proficiency, feedback
→ Identifies: Readiness gaps (e.g., needs leadership training)
→ Recommends: Preparation steps before promotion
```

### 5. Personalized Recommendations
```
Input: "What opportunities match my skills and goals?"
→ Recommendation Engine Agent generates suggestions
→ Analyzes: Employee profile, preferences, engagement history
→ Presents: Opportunities the employee may not have considered
→ Explains: Why each opportunity is a good fit
```

### 6. Internal Transfer Coordination
```
Input: "Coordinate transfer for John to the Product team"
→ Notification & Coordination Agent manages process
→ Notifies: Employee, hiring manager, current manager
→ Schedules: Interview and transition meetings
→ Updates: Workday HCM status throughout process
```

## Trigger Conditions

The workflow can be triggered by:

1. **New role/position opens** (internal job posting)
2. **Employee indicates career growth interest**
3. **Skills gap identified** in workforce planning
4. **Performance review milestone** reached
5. **Employee profile updated** (new skills, certifications)
6. **Succession planning** triggered for critical roles
7. **Internal transfer/rotation request** initiated

## Custom Tools Reference

### Workday HCM Integration (6 tools)
- `queryWorkdayHCM` - Fetch employee data
- `analyzeSkillsHistory` - Analyze skills over time
- `getPerformanceData` - Retrieve performance reviews
- `getCertifications` - Get employee certifications
- `extractCompetencies` - Extract skills from employee data
- `updateHCMStatus` - Update employee status

### Skills Cloud Integration (3 tools)
- `standardizeSkills` - Normalize skills using Workday ontology
- `identifyCareerInterests` - Infer career aspirations
- `calculateSkillsMatch` - Match skills to role requirements

### Matching & Ranking (5 tools)
- `analyzeCareerFit` - Score employee-role alignment
- `scoreOpportunityAlignment` - Multi-factor opportunity score
- `identifyHiddenCandidates` - Find non-obvious matches
- `rankCandidates` - Order candidates by fit score
- `identifyGrowthPath` - Identify career progression

### Career Planning (4 tools)
- `mapCareerPaths` - Generate career trajectories
- `identifySkillGaps` - Find skill development needs
- `suggestDevelopmentPlans` - Recommend training/development
- `analyzeSuccessionOptions` - Evaluate succession scenarios

### Assessment (5 tools)
- `evaluatePerformance` - Assess performance readiness
- `assessReadiness` - Holistic readiness evaluation
- `identifyGaps` - Identify preparation gaps
- `recommendPreparation` - Suggest readiness actions
- `checkManagerFeedback` - Get manager assessment
- `estimateReadinessLevel` - Estimate role readiness

### Recommendations (4 tools)
- `generateRecommendations` - Create personalized suggestions
- `explainFit` - Explain why opportunity matches
- `prioritizeOpportunities` - Rank opportunities for employee
- `createPersonalizedMessage` - Craft engagement message

### Coordination (4 tools)
- `sendEmployeeNotification` - Notify employee of opportunity
- `notifyHiringManager` - Inform hiring manager of candidate
- `trackInterest` - Record candidate interest level
- `scheduleInterview` - Coordinate interview scheduling
- `coordinateTransition` - Manage internal transfer process

**Note**: Tools are placeholders in the workflow. You must implement them in Flowise with actual Workday API integration.

## Documentation

- **[Architecture](docs/ARCHITECTURE.md)** - Detailed system architecture and node specifications
- **[Tools Reference](docs/TOOLS.md)** - Complete custom tools documentation
- **[Testing Guide](docs/TESTING.md)** - Validation procedures and test cases
- **[Installation Guide](docs/INSTALLATION.md)** - Step-by-step setup instructions

## Project Structure

```
internal-talent-mobility-flowise/
├── internal-talent-mobility-flow.json    # Main Flowise workflow (3,743 lines)
├── README.md                              # This file
├── docs/
│   ├── INSTALLATION.md                    # Setup instructions
│   ├── USAGE.md                           # Usage guide
│   ├── ARCHITECTURE.md                    # Technical architecture
│   ├── TOOLS.md                           # Custom tools reference
│   └── TESTING.md                         # Validation procedures
└── .context-foundry/                      # Build artifacts
    ├── scout-report.md
    ├── architecture.md
    ├── build-log.md
    └── validation-tests.sh
```

## Technologies

- **Platform**: Flowise (No-code AI workflow builder)
- **Node Types**: startAgentflow, conditionAgentAgentflow, agentAgentflow
- **AI Models**: GPT-4o-mini (configurable)
- **Integration**: Workday HCM, Workday Skills Cloud
- **Memory**: Enabled for Employee Profiling, Recommendation, Notification agents

## License

This workflow is provided as-is. Customize for your organization's needs.

## Support

For issues or questions:
1. Verify all nodes imported correctly in Flowise UI
2. Check that custom tools are implemented
3. Validate knowledge stores are configured
4. Review [TESTING.md](docs/TESTING.md) for troubleshooting

---

🤖 Built autonomously by [Context Foundry](https://github.com/context-foundry/context-foundry)

**Want to improve internal mobility?** This workflow helps companies like MSD (Merck & Co.) tap existing talent for new roles and improve retention through AI-powered career matching.
