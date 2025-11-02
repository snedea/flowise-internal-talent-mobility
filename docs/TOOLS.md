# Custom Tools Reference

Complete specifications for all 34 custom tools required by the Internal Talent Mobility workflow.

## Tool Categories

1. [Workday HCM Integration](#workday-hcm-integration) (6 tools)
2. [Skills Cloud Integration](#skills-cloud-integration) (3 tools)
3. [Job Analysis](#job-analysis) (3 tools)
4. [Matching & Ranking](#matching--ranking) (5 tools)
5. [Career Planning](#career-planning) (4 tools)
6. [Assessment](#assessment) (5 tools)
7. [Recommendations](#recommendations) (4 tools)
8. [Coordination](#coordination) (4 tools)

---

## Workday HCM Integration

### 1. queryWorkdayHCM

**Purpose**: Fetch employee data from Workday HCM

**Inputs**:
- `employeeId` (string): Workday employee ID

**Output**:
```json
{
  "id": "12345",
  "name": "John Smith",
  "email": "john.smith@company.com",
  "title": "Software Engineer II",
  "department": "Engineering",
  "manager": "Sarah Chen",
  "startDate": "2020-01-15",
  "location": "San Francisco, CA"
}
```

**API Endpoint**: `GET /hcm/v1/employees/{employeeId}`

---

### 2. analyzeSkillsHistory

**Purpose**: Analyze employee skills progression over time

**Inputs**:
- `employeeId` (string): Workday employee ID
- `timeRange` (string): "6m", "1y", "2y", "all"

**Output**:
```json
{
  "employeeId": "12345",
  "skillsTimeline": [
    {"date": "2023-01", "skills": ["JavaScript", "React", "Node.js"]},
    {"date": "2024-01", "skills": ["JavaScript", "React", "Node.js", "Python", "AWS"]}
  ],
  "newSkills": ["Python", "AWS"],
  "growthRate": "15% skill expansion per year"
}
```

---

### 3. getPerformanceData

**Purpose**: Retrieve performance review history

**Inputs**:
- `employeeId` (string)
- `reviewCount` (number): Number of recent reviews (default: 3)

**Output**:
```json
{
  "employeeId": "12345",
  "reviews": [
    {"date": "2024-06", "rating": "Exceeds Expectations", "score": 4.5},
    {"date": "2023-12", "rating": "Meets Expectations", "score": 3.8}
  ],
  "average": 4.15,
  "trend": "improving"
}
```

---

### 4. getCertifications

**Purpose**: Get employee certifications and training

**Inputs**:
- `employeeId` (string)

**Output**:
```json
{
  "certifications": [
    {"name": "AWS Solutions Architect", "issuer": "Amazon", "date": "2023-08"},
    {"name": "Scrum Master (CSM)", "issuer": "Scrum Alliance", "date": "2022-03"}
  ],
  "training": [
    {"course": "Leadership Fundamentals", "completed": "2024-01"},
    {"course": "Advanced Python", "completed": "2023-09"}
  ]
}
```

---

### 5. extractCompetencies

**Purpose**: Extract skills/competencies from employee data

**Inputs**:
- `employeeId` (string)

**Output**:
```json
{
  "technical": ["Python", "JavaScript", "SQL", "React"],
  "soft": ["Communication", "Leadership", "Problem Solving"],
  "domain": ["E-commerce", "Payments", "APIs"],
  "proficiency": {
    "Python": "Advanced",
    "JavaScript": "Expert",
    "Leadership": "Intermediate"
  }
}
```

---

### 6. updateHCMStatus

**Purpose**: Update employee status in Workday

**Inputs**:
- `employeeId` (string)
- `status` (string): "Transfer In Progress", "Promotion Pending", etc.
- `notes` (string): Optional notes

**Output**:
```json
{
  "success": true,
  "employeeId": "12345",
  "previousStatus": "Active",
  "newStatus": "Transfer In Progress",
  "updatedAt": "2025-01-13T10:30:00Z"
}
```

---

## Skills Cloud Integration

### 7. standardizeSkills

**Purpose**: Normalize skills using Workday ontology

**Inputs**:
- `skills` (array): Raw skill names

**Output**:
```json
{
  "input": ["js", "node", "react.js"],
  "standardized": [
    {"original": "js", "standard": "JavaScript", "category": "Programming Language"},
    {"original": "node", "standard": "Node.js", "category": "Framework"},
    {"original": "react.js", "standard": "React", "category": "Framework"}
  ]
}
```

---

### 8. identifyCareerInterests

**Purpose**: Infer career aspirations from employee data

**Inputs**:
- `employeeId` (string)

**Output**:
```json
{
  "interests": ["Backend Engineering", "Technical Leadership", "Distributed Systems"],
  "preferredPath": "Individual Contributor",
  "willingnessToRelocate": false,
  "desiredGrowth": "Technical depth over management"
}
```

---

### 9. calculateSkillsMatch

**Purpose**: Match employee skills to role requirements

**Inputs**:
- `employeeSkills` (array): Employee's skills
- `roleRequirements` (array): Required skills for role

**Output**:
```json
{
  "matchScore": 85,
  "matchedSkills": ["Python", "React", "SQL"],
  "missingSkills": ["Kubernetes", "Terraform"],
  "transferableSkills": ["JavaScript → TypeScript"],
  "readiness": "High"
}
```

---

## Job Analysis

### 10. extractJobRequirements

**Purpose**: Parse job posting and extract structured requirements

**Inputs**:
- `jobDescription` (string): Raw job posting text

**Output**:
```json
{
  "title": "Senior Data Scientist",
  "requiredSkills": ["Python", "Machine Learning", "Statistics"],
  "preferredSkills": ["TensorFlow", "PyTorch", "SQL"],
  "experienceYears": 5,
  "education": "Bachelor's in Computer Science or related",
  "responsibilities": ["Build ML models", "Analyze data", "Present insights"]
}
```

---

### 11. identifyGrowthPath

**Purpose**: Identify career progression for role

**Inputs**:
- `role` (string): Job title

**Output**:
```json
{
  "currentLevel": "Senior Data Scientist",
  "track": "Individual Contributor",
  "nextSteps": [
    {"level": "Principal Data Scientist", "timeframe": "18-24 months"},
    {"level": "Staff Data Scientist", "timeframe": "3-4 years"}
  ],
  "alternativePaths": ["Data Science Manager", "ML Engineer"]
}
```

---

### 12. estimateReadinessLevel

**Purpose**: Estimate experience level required for role

**Inputs**:
- `jobDescription` (string)

**Output**:
```json
{
  "level": "Mid-Senior (L4-L5)",
  "yearsExperience": "5-8 years",
  "complexity": "High",
  "leadershipRequired": false,
  "specialization": "Machine Learning"
}
```

---

(Continuing in next message due to length...)
