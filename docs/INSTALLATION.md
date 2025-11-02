# Installation Guide

Step-by-step instructions for importing and configuring the Internal Talent Mobility workflow in Flowise.

## Prerequisites

### Required

- **Flowise Instance** (v1.4.0 or later)
  - Self-hosted or cloud-hosted
  - Admin access required
  - [Installation Guide](https://docs.flowiseai.com/getting-started)

- **Node.js** (v18+ recommended for Flowise)
- **Database** (PostgreSQL, MySQL, or SQLite for Flowise storage)

### Optional but Recommended

- **Workday HCM Access** - For employee data integration
- **Workday Skills Cloud** - For skills taxonomy and matching
- **OpenAI API Key** - For GPT-4o-mini model (or alternative LLM provider)
- **Vector Database** - For knowledge store embeddings (Pinecone, Weaviate, etc.)

---

## Installation Steps

### Step 1: Import Workflow into Flowise

1. **Access Flowise UI**
   ```
   http://localhost:3000  (or your Flowise URL)
   ```

2. **Navigate to Agentflows**
   - Click "Agentflows" in the left sidebar
   - Click "+ Add New" or "Import" button

3. **Import JSON File**
   - Select `internal-talent-mobility-flow.json`
   - Wait for import confirmation
   - You should see: "Agentflow imported successfully"

4. **Verify Import**
   - Check that 9 nodes are visible:
     * 1 green Start node (top-left)
     * 1 pink Router node (center)
     * 7 teal Agent nodes (two rows)
   - Check that 8 edges connect the nodes
   - Verify no error messages appear

---

### Step 2: Configure LLM Model Credentials

Each agent requires an LLM model. The workflow uses OpenAI GPT-4o-mini by default.

1. **Add OpenAI Credentials**
   - Click "Settings" → "API Keys" → "+ Add New"
   - Name: "OpenAI API Key"
   - Provider: OpenAI
   - API Key: `sk-...` (your OpenAI API key)
   - Save

2. **Alternative LLM Providers** (Optional)

   You can switch to other models:
   - **Anthropic Claude**: Configure Anthropic credentials
   - **Google Gemini**: Configure Google credentials
   - **Azure OpenAI**: Configure Azure credentials
   - **Ollama (Local)**: No API key required

   To switch models:
   - Click on each agent node
   - Change "Model" from `chatOpenAI` to your preferred provider
   - Update model name (e.g., `claude-sonnet-4-0`)

---

### Step 3: Implement Custom Tools

The workflow references 34 custom tools for Workday integration. You must create these tools.

#### Create a Custom Tool (Example: queryWorkdayHCM)

1. **Navigate to Tools**
   - Click "Tools" in left sidebar
   - Click "+ Add New Tool"

2. **Configure Tool**
   - Name: `queryWorkdayHCM`
   - Description: "Fetch employee data from Workday HCM"
   - Type: HTTP Request (or Custom Function)

3. **Add Tool Code/Configuration**

   **Option A: HTTP Request Tool**
   ```javascript
   // URL: https://api.workday.com/hcm/v1/employees/{employeeId}
   // Method: GET
   // Headers:
   //   Authorization: Bearer {WORKDAY_API_TOKEN}
   //   Content-Type: application/json

   const response = await fetch($url, {
       headers: {
           'Authorization': `Bearer ${process.env.WORKDAY_API_TOKEN}`,
           'Content-Type': 'application/json'
       }
   });
   return await response.json();
   ```

   **Option B: Custom Function Tool**
   ```javascript
   // Tool inputs: employeeId
   const workdayClient = require('./workday-client');

   async function queryWorkdayHCM(employeeId) {
       try {
           const employee = await workdayClient.getEmployee(employeeId);
           return {
               id: employee.id,
               name: employee.name,
               title: employee.jobTitle,
               department: employee.department,
               skills: employee.skills || [],
               performance: employee.lastReview || {}
           };
       } catch (error) {
           return { error: error.message };
       }
   }

   return queryWorkdayHCM;
   ```

4. **Save Tool**

5. **Repeat for All 34 Tools**

   See [TOOLS.md](TOOLS.md) for complete tool specifications.

#### Tool Implementation Checklist

- [ ] Workday HCM Integration (6 tools)
  - [ ] queryWorkdayHCM
  - [ ] analyzeSkillsHistory
  - [ ] getPerformanceData
  - [ ] getCertifications
  - [ ] extractCompetencies
  - [ ] updateHCMStatus

- [ ] Skills Cloud Integration (3 tools)
  - [ ] standardizeSkills
  - [ ] identifyCareerInterests
  - [ ] calculateSkillsMatch

- [ ] Job Analysis (3 tools)
  - [ ] extractJobRequirements
  - [ ] identifyGrowthPath
  - [ ] estimateReadinessLevel

- [ ] Matching & Ranking (5 tools)
  - [ ] analyzeCareerFit
  - [ ] scoreOpportunityAlignment
  - [ ] identifyHiddenCandidates
  - [ ] rankCandidates

- [ ] Career Planning (4 tools)
  - [ ] mapCareerPaths
  - [ ] identifySkillGaps
  - [ ] suggestDevelopmentPlans
  - [ ] analyzeSuccessionOptions

- [ ] Assessment (5 tools)
  - [ ] evaluatePerformance
  - [ ] assessReadiness
  - [ ] identifyGaps
  - [ ] recommendPreparation
  - [ ] checkManagerFeedback

- [ ] Recommendations (4 tools)
  - [ ] generateRecommendations
  - [ ] explainFit
  - [ ] prioritizeOpportunities
  - [ ] createPersonalizedMessage

- [ ] Coordination (4 tools)
  - [ ] sendEmployeeNotification
  - [ ] notifyHiringManager
  - [ ] trackInterest
  - [ ] scheduleInterview
  - [ ] coordinateTransition

---

### Step 4: Configure Knowledge Stores

#### Document Stores (4 stores)

1. **Create Document Store: job_descriptions_library**
   - Navigate to "Document Stores"
   - Click "+ Add New"
   - Name: `job_descriptions_library`
   - Upload: Job description documents (PDF, DOCX, TXT)
   - Click "Upsert" to index documents

2. **Repeat for:**
   - `matching_algorithms` - Matching algorithm docs
   - `performance_criteria` - Performance review criteria
   - `communication_protocols` - Transfer/notification templates

#### Vector Stores (3 stores)

1. **Create Vector Store: workday_skills_cloud**
   - Navigate to "Vector Stores"
   - Click "+ Add New"
   - Type: Choose provider (Pinecone, Weaviate, Chroma, etc.)
   - Name: `workday_skills_cloud`
   - Upload: Skills taxonomy documents
   - Embedding Model: `text-embedding-3-small` (OpenAI)
   - Click "Upsert" to create embeddings

2. **Repeat for:**
   - `career_frameworks` - Career path data
   - `communication_templates` - Recommendation message templates

#### Connect Knowledge to Agents

After creating stores:

1. **Click on Agent Node**
2. **Scroll to Knowledge Section**
3. **Select Document Store** or **Vector Store** from dropdown
4. **Description**: Pre-filled placeholder text
5. **Save**

Agents with knowledge:
- Agent 0: job_descriptions_library (document)
- Agent 1: workday_skills_cloud (vector)
- Agent 2: matching_algorithms (document)
- Agent 3: career_frameworks (vector)
- Agent 4: performance_criteria (document)
- Agent 5: communication_templates (vector)
- Agent 6: communication_protocols (document)

---

### Step 5: Connect Tools to Agents

For each agent:

1. **Click on Agent Node**
2. **Scroll to Tools Section**
3. **Click "+ Add Tool"**
4. **Select Tool** from dropdown (custom tools you created)
5. **Repeat** for all tools assigned to that agent
6. **Save**

Tool assignments (see architecture.md for details):
- Agent 0: 4 tools
- Agent 1: 6 tools
- Agent 2: 5 tools
- Agent 3: 4 tools
- Agent 4: 5 tools
- Agent 5: 4 tools
- Agent 6: 6 tools

---

### Step 6: Test the Workflow

1. **Click "Test" Button** (top-right of Flowise UI)

2. **Test Router Scenarios**

   **Test 1: New Job Posting**
   ```
   Input: "We have a new Senior Engineer position open"
   Expected: Routes to Agent.OpportunityIntake
   ```

   **Test 2: Career Development**
   ```
   Input: "I want to grow my career at this company"
   Expected: Routes to Agent.EmployeeProfiling
   ```

   **Test 3: Skills Matching**
   ```
   Input: "Find candidates with Python skills"
   Expected: Routes to Agent.MatchingEngine
   ```

3. **Verify Agent Responses**
   - Check that correct agent activates
   - Verify tools are available (may show errors if not implemented)
   - Confirm knowledge retrieval works

4. **Check Memory Persistence**
   - Test agents with memory (1, 5, 6)
   - Send multiple messages
   - Verify conversation context retained

---

### Step 7: Deploy to Production

1. **Environment Variables**
   Create `.env` file:
   ```bash
   OPENAI_API_KEY=sk-...
   WORKDAY_API_URL=https://api.workday.com
   WORKDAY_API_TOKEN=...
   WORKDAY_TENANT=your_tenant
   DATABASE_URL=postgresql://...
   ```

2. **Configure Flowise**
   ```bash
   npm run start
   ```

3. **Enable Authentication** (Production)
   - Set `FLOWISE_USERNAME` and `FLOWISE_PASSWORD`
   - Or configure OAuth/SSO

4. **Set Up Monitoring**
   - Enable logging
   - Configure error tracking (Sentry, etc.)
   - Set up analytics

---

## Troubleshooting

### Import Errors

**Problem**: "Invalid JSON format"
**Solution**: Validate JSON at jsonlint.com

**Problem**: "Missing node type"
**Solution**: Update Flowise to v1.4.0+

### Tool Errors

**Problem**: "Tool not found"
**Solution**: Create custom tool in Tools section first

**Problem**: "API authentication failed"
**Solution**: Check Workday API credentials

### Knowledge Store Errors

**Problem**: "Document store not found"
**Solution**: Create and upsert documents first

**Problem**: "Embedding failed"
**Solution**: Check OpenAI API key for embeddings

---

## Next Steps

- [Usage Guide](USAGE.md) - How to use the workflow
- [Architecture](ARCHITECTURE.md) - Technical details
- [Tools Reference](TOOLS.md) - Custom tool specifications
- [Testing](TESTING.md) - Validation procedures

---

**Need Help?** Check Flowise documentation: https://docs.flowiseai.com/
