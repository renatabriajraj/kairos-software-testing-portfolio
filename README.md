# kairos-software-testing-portfolio

ISTQB CTFL portfolio demonstrating test design, system testing and defect reporting for an AI-driven coaching platform.

---

# About This Portfolio

This repository demonstrates **testing thinking, test design, and defect analysis**, rather than application development.

All test cases and defects are written to be:
- Clear
- Maintainable
- Understandable to both technical and non-technical stakeholders

This repository showcases my **practical application of ISTQB CTFL concepts** through a realistic AI-driven enterprise system called **Kairos**.

---

# Demo Environment

A **front-end prototype of Kairos** is available here:

https://kairos-hackathon2025.lovable.app/

The demo site is a **visual UI prototype only** and does **not contain a connected backend, database, or functional AI services**.

As a result:
- Authentication is simulated
- Data persistence is not implemented
- AI analysis and training generation modules are not connected
- Many functional workflows are **non-operational**

Because of these limitations, some test cases in this portfolio are marked as:

**Blocked – Backend functionality not implemented in demo environment**

This reflects **real-world QA practice**, where testers must document system limitations and adjust testing scope accordingly.

---

# About Kairos

Kairos is an **AI coaching platform** that:
- Analyses user calls using an **LLM-based analysis module**
- Generates **bespoke training** based on performance gaps and user-specific learning styles
- Delivers training via an **LMS**
- Monitors **post-training performance** to enable continuous improvement
- Provides **root cause analysis** on performance issues to identify underlying skill gaps

This portfolio focuses on **test design, test levels, and defect reporting**, rather than application development.

---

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
- Application of **ISTQB CTFL theory**

---

# 2. Test Artifacts Included

## 2.1 Unit Testing – Analysis Module

**Focus**

Validate LLM-based scoring logic.

**Scope**

- Interpretation of QA rubric
- Score consistency against human baseline
- Commentary relevance
- Training alignment

**Artifacts**

TC-UT-AN-001 – Rubric-Based Scoring Accuracy  
DEF-UT-AN-001 – Inconsistent scoring against QA rubric

---

## 2.2 System Integration Testing – HR System Integration

**Focus**

Identity mapping and performance data synchronisation.

**Scope**

- Employee identity linkage
- Correct performance data updates
- Data integrity across systems

**Artifacts**

TC-SI-HR-001 – Employee Linking & Performance Sync  
DEF-SIT-HR-001 – Performance data synchronised to incorrect employee profile

---

## 2.3 System Testing – End-to-End Continuous Learning Cycle

**Focus**

Full AI-driven continuous improvement loop.

**Scope**

- Weekly batch analysis
- Root cause identification
- Bespoke training generation
- LMS delivery
- Post-training performance tracking
- Adaptive training refinement

**Artifacts**

TC-ST-CL-001 – End-to-End Continuous Learning Lifecycle  
DEF-ST-CL-001 – Post-training data not influencing subsequent training

---

## 2.4 General Functional Test Cases

Foundational functional test cases covering:

- Authentication
- Session handling
- Navigation
- Validation
- Security
- Workflow stability

Includes:

TC-GF-001 to TC-GF-010

Some tests are marked **Blocked** due to missing backend functionality in the demo environment.

---

# 3. Defect Management

All defects are documented with:

- Clear reproduction steps
- Preconditions
- Expected vs Actual results
- Severity and priority
- Business and system impact
- Observations and behaviour analysis

---

# 4. Skills Demonstrated

- Test case design techniques
- Risk-based prioritisation
- Traceability thinking
- Integration testing strategy
- AI system validation awareness
- Clear stakeholder-friendly documentation
- Structured defect reporting
- Test scope management in constrained environments

---

# 5. Automation Framework

Playwright automation framework available here:

https://github.com/renatabriajraj/kairos-playwright-automation-framework

The automation repository demonstrates:

- UI automation using **Playwright**
- Automated navigation and UI validation tests
- Handling of **partially implemented systems**
- Automation reporting and test execution workflows

---

# Author

**Renata Briajraj**

ISTQB CTFL Certified  
Aspiring Software Tester | Quality Advocate
