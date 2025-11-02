# Testing Guide

Validation procedures and test cases for the Internal Talent Mobility workflow.

## Test Categories

1. [Structural Tests](#structural-tests) - JSON validity
2. [Import Tests](#import-tests) - Flowise import
3. [Functional Tests](#functional-tests) - Runtime behavior
4. [Integration Tests](#integration-tests) - Workday integration

---

## Structural Tests

Run automated validation:

```bash
./.context-foundry/validation-tests.sh
```

**Expected Results**: All 10 tests PASS

### Manual Validation

```bash
# Test 1: Node count
jq '.nodes | length' internal-talent-mobility-flow.json
# Expected: 9

# Test 2: Edge count
jq '.edges | length' internal-talent-mobility-flow.json
# Expected: 8

# Test 3: JSON validity
jq empty internal-talent-mobility-flow.json && echo "Valid JSON"
# Expected: Valid JSON
```

---

## Import Tests

### Test 1: Import into Flowise

1. Open Flowise UI
2. Navigate to Agentflows → Import
3. Select `internal-talent-mobility-flow.json`
4. **Expected**: "Agentflow imported successfully"
5. **Verify**: 9 nodes visible, 8 edges connecting them

### Test 2: Node Rendering

**Expected Layout**:
```
       [Start]
          ↓
       [Router]
       /  |  \  \
      /   |   \  \
   [A0][A1][A2][A3]
   [A4][A5][A6]
```

**Verify**:
- Start node (green) at top-left
- Router (pink) at center-top
- 7 agents (teal) in two rows

### Test 3: Node Configuration

Click on each node and verify:
- **Start**: Input type = chatInput
- **Router**: 7 scenarios listed
- **Agents**: Model, tools, knowledge configured

---

## Functional Tests

### Router Scenario Tests

**Test each routing scenario**:

| Input | Expected Agent |
|-------|---------------|
| "New Senior Engineer position open" | Agent.OpportunityIntake |
| "I want to grow my career" | Agent.EmployeeProfiling |
| "Find candidates with Python skills" | Agent.MatchingEngine |
| "Map career paths for engineers" | Agent.CareerPathAnalysis |
| "Is Sarah ready for promotion?" | Agent.ReadinessPerformance |
| "Recommend opportunities for John" | Agent.RecommendationEngine |
| "Schedule transfer interview" | Agent.NotificationCoordination |

**How to Test**:
1. Click "Test" button in Flowise
2. Enter input
3. Verify correct agent activates
4. Check agent label in response

---

## Integration Tests

### Workday HCM Integration

**Prerequisites**:
- Workday sandbox environment
- Valid API credentials
- Test employee data

**Test queryWorkdayHCM Tool**:

```javascript
// In Flowise tool test interface
{
  "employeeId": "TEST12345"
}

// Expected output:
{
  "id": "TEST12345",
  "name": "Test Employee",
  "title": "Software Engineer",
  "department": "Engineering"
}
```

**Test Sequence**:
1. Create test employee in Workday sandbox
2. Trigger Employee Profiling agent
3. Verify data retrieved correctly
4. Check skills, performance, certifications

---

## Performance Tests

### Response Time

**Expected Performance**:
- Router decision: < 2 seconds
- Agent tool execution: < 5 seconds
- Knowledge retrieval: < 3 seconds
- End-to-end response: < 10 seconds

**Test**:
```bash
time curl -X POST http://localhost:3000/api/v1/prediction/{chatflowId} \
  -H "Content-Type: application/json" \
  -d '{"question": "Find Python candidates"}'
```

### Load Testing

Test with concurrent requests:
```bash
# Using Apache Bench
ab -n 100 -c 10 -T 'application/json' \
  -p request.json \
  http://localhost:3000/api/v1/prediction/{chatflowId}
```

**Expected**: 95% requests complete within 15 seconds

---

## Validation Checklist

Before production deployment:

- [ ] All structural tests pass
- [ ] JSON imports without errors
- [ ] All 9 nodes render correctly
- [ ] All 8 edges connect properly
- [ ] Router routes to all 7 agents
- [ ] Memory persists for agents 1, 5, 6
- [ ] All 34 tools implemented
- [ ] Knowledge stores configured
- [ ] Workday API integration works
- [ ] Performance meets SLAs
- [ ] Error handling tested
- [ ] Security review completed

---

**Test Status**: ✅ All structural tests PASSED
**Next**: Functional testing in Flowise UI
