**# kairos-software-testing-portfolio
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

# 1. Testing Objectives
The goal of this repository is to demonstrate:
- Understanding of test levels:
  - Unit Testing
  - System Testing
  - System Integration Testing
  - Functional and integration test design
- Risk-based thinking
- Defect lifecycle management
- AI system validation considerations
- Traceability between test cases and defects
- Application of ISTQB CTFL theory

# 2. Test Artifacts Included**
## 2.1. Unit Testing – Analysis Module
**Focus:** 
Validate LLM-based scoring logic.
**Scope:**
- Interpretation of QA rubric
- Score consistency against human baseline
- Commentary relevance
- Training alignment
**Artifacts:**
TC-UT-AN-001 – Rubric-Based Scoring Accuracy
DEF-UT-AN-001 – Inconsistent scoring against QA rubric

## 2.2. System Integration Testing – HR System Integration
**Focus:**
Identity mapping and performance data synchronisation.
**Scope:**
- Employee identity linkage
- Correct performance data updates
- Data integrity across systems
**Artifacts:**
TC-SI-HR-001 – Employee Linking & Performance Sync
DEF-SIT-HR-001 – Performance data synchronised to incorrect employee profile

## 2.3. System Testing – End-to-End Continuous Learning Cycle
**Focus:** 
Full AI-driven continuous improvement loop.
**Scope**
- Weekly batch analysis
- Root cause identification
- Bespoke training generation
- LMS delivery
- Post-training performance tracking
- Adaptive training refinement
**Artifacts:**
TC-ST-CL-001 – End-to-End Continuous Learning Lifecycle
DEF-ST-CL-001 – Post-training data not influencing subsequent training

## 2.4. General Functional Test Cases
Foundational functional test cases covering:
- Authentication
- Session handling
- Navigation
- Validation
- Security
- Workflow stability
Includes:
TC-GF-001 to TC-GF-010

# 3. Defect Management
All defects are documented with:
- Clear reproduction steps
- Preconditions
- Expected vs actual results
- Severity and priority
- Business and system impact
- Observations and system behaviour analysis

# 4. Skills Demonstrated
- Test case design techniques
- Equivalence partitioning (conceptual)
- Risk-based prioritisation
- Traceability thinking
- Integration testing strategy
- AI system validation awareness
- Clear stakeholder-friendly documentation
- Structured defect reporting

#Automation Framework
Playwright automation framework available here:
https://github.com/renatabriajraj/kairos-playwright-automation-framework

**Author**
_Renata Briajraj_
ISTQB CTFL Certified
Aspiring Software Tester | Quality Advocate

[CTFL Concepts Demonstrated]
- Test levels and types
- Functional and integration testing
- Risk-based testing
- Defect lifecycle and prioritisation
- Testing of AI-assisted systems
Traceability between test cases and defects


**
