# kairos-software-testing-portfolio
ISTQB CTFL portfolio demonstrating test design, system testing and defect reporting for an AI-driven coaching platform.

**About This Portfolio**
This repository is intended to demonstrate testing thinking, not automation or code.
All test cases and defects are written to be:
- Clear
- Maintainable
- Understandable to technical and non-technical stakeholders
This repository showcases my practical application of ISTQB CTFL concepts through a realistic AI-driven enterprise system called Kairos.

**About Kairos**
Kairos is an AI coaching platform that:
- Analyses user calls using an LLM-based analysis module
- Generates bespoke training based on performance gaps and user specific learning styles
- Delivers training via an LMS
- Monitors post-training performance to enable continuous improvement
- Provides root cause analysis on post-training performance to determine base issue to improve overall skill
This portfolio focuses on test design, test levels, and defect reporting, rather than application development.

**1. Testing Objectives**
The goal of this repository is to demonstrate:
- Understanding of test levels (Unit, System, System Integration)
- Ability to design high-quality test cases
- Ability to identify and document meaningful defects
- Application of CTFL theory to practical examples

**2. Test Artifacts Included**
**2.1. Unit Testing – Analysis Module**
**Scope**
Validates that the LLM-based analysis module correctly:
- Interprets a QA rubric and scoring guidelines
- Produces scores and feedback consistent with human-evaluated calls
**Key Focus Areas**
- Accuracy of scoring
- Consistent application of rubric criteria
- Alignment with expected outputs
**Artifacts:**
Unit Test Case: Analysis Module Scoring Validation
Defect Report: DEF-UT-AN-001 – Inconsistent scoring against QA rubric

**2.2. System Integration Testing – HR System Integration**
**Scope**
Validates integration between Kairos and the HR platform to ensure:
- Correct employee identity linkage
- Accurate upload of performance data
**Key Focus Areas**
- Data integrity
- Correct system-to-system mapping
- Prevention of duplicate or incorrect employee records
**Artifacts:**
System Integration Test Case: HR Profile Linking & Performance Sync
Defect Report: DEF-SIT-HR-001 - Wrong User Metrics Updated

**2.3. System Testing – Continuous Learning Cycle**
**Scope**
Validates the full end-to-end continuous improvement workflow:
- Batch analysis of historical calls
- Performance scoring and root cause analysis
- Bespoke training generation
- Training delivery via LMS
- Post-training performance monitoring
- Improved training recommendations over time
**Key Focus Areas**
- End-to-end data flow
- Feedback loop effectiveness
- Business value of AI-driven recommendations
**Artifacts:**
System Test Case: Continuous Learning Lifecycle
Defect Report: DEF-ST-CL-001 – Post-training data not influencing subsequent training

**3. Defect Management**
All defects are documented with:
- Clear reproduction steps
- Expected vs actual results
- Severity and priority
- Business and system impact

**Author**
Renata Briajraj
ISTQB CTFL Certified
Aspiring Software Tester | Quality Advocate

[CTFL Concepts Demonstrated]
- Test levels and types
- Functional and integration testing
- Risk-based testing
- Defect lifecycle and prioritisation
- Testing of AI-assisted systems
Traceability between test cases and defects


