# Project Pseudo-code: NHS Governance Assessment Tool

This document outlines the logical flow and architectural structure of the NHS Governance Assessment Tool, designed to evaluate Zero Trust Architecture (ZTA) compliance within remote healthcare project environments.

---

## 1. System Initialization
```text
START
    IMPORT Flask, SQLite3, and required libraries
    DEFINE DB_PATH as "governance_assessments.db"
    
    FUNCTION init_db():
        CONNECT to SQLite database
        CREATE TABLE 'assessments' IF NOT EXISTS:
            (id: INT, project_name: TEXT, stage: TEXT, score: INT, risk_level: TEXT)
        CLOSE connection
END
```

---

## 2. Core Logic Engine

### A. Compliance Scoring Logic
```text
FUNCTION calculate_score(user_responses):
    SET yes_count = 0
    FOR EACH control IN user_responses:
        IF response is "yes":
            INCREMENT yes_count
    
    // Total 8 controls: MFA, Verify, Privilege, RBAC, Logging, Monitoring, Audit, Compliance
    // Each 'Yes' = 12.5%
    COMPUTE score = (yes_count / 8) * 100
    RETURN score as integer
```

### B. Risk Classification Logic
```text
FUNCTION classify_risk(score):
    IF score >= 80:
        RETURN "Low Risk" (Zero Trust Mature State)
    ELSE IF score >= 50:
        RETURN "Medium Risk" (Residual Trust Risks)
    ELSE:
        RETURN "High Risk" (Critical Governance Deficiency)
```

### C. Recommendation Generation
```text
FUNCTION generate_recommendations(user_responses):
    DEFINE control_map = {
        'mfa': "Implement Multi-factor Authentication",
        'verify': "Enable Continuous Session Verification",
        ... (mapping for all 8 controls)
    }
    
    INITIALIZE missing_list
    INITIALIZE recommendations_list
    
    FOR EACH key, advice IN control_map:
        IF user_responses[key] is NOT "yes":
            ADD key name TO missing_list
            ADD advice TO recommendations_list
            
    RETURN missing_list, recommendations_list
```

---

## 3. Application Flow & Routing

### Route: Home Page (`/`)
```text
ON REQUEST (GET):
    DISPLAY "index.html" (Input form for Project Details and ZTA Controls)
```

### Route: Assessment Handler (`/assess`)
```text
ON REQUEST (POST):
    1. EXTRACT project_name and stage from form
    2. EXTRACT responses for all 8 ZTA security controls
    
    3. CALL calculate_score(responses)
    4. CALL classify_risk(score)
    5. CALL generate_recommendations(responses)
    
    6. PERSISTENCE LAYER:
        CONNECT to DB
        INSERT (project_name, stage, score, risk_level) INTO assessments table
        CLOSE connection
        
    7. PRESENTATION LAYER:
        DISPLAY "result.html" with:
            - Compliance Score
            - Risk Classification
            - List of Missing Controls
            - Actionable Recommendations
```

---

## 4. Execution Entry Point
```text
IF script IS main:
    CALL init_db()
    START Flask Server on port 5000
```
