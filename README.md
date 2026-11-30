# Hostel Mess Feedback, Menu and Rebate Management System

Software Engineering Laboratory Project  
Thapar Institute of Engineering and Technology, Patiala  
Department of Computer Science and Engineering

**Student:** Hardhavan Singh  
**Roll No:** 1025180013 | **Semester:** 3 | **Batch:** COBS (2R11)  
**Subject:** Software Engineering (UCT305) | **Faculty:** Dr. Vinay Arora  
**Academic Year:** 2026–27  
**Repository:** [GitHub](https://github.com/Hardhavan-Singh/Hostel-Mess-Management--Software-Engineering)

---

## Domain

Hostel Management → Mess Management

## Problem Context

Mess operations at Hostel D (Neeram Hall) serving approximately 800 students across three meals daily are handled through three disconnected channels — the menu via WhatsApp, rebates on paper forms and feedback through a QR-linked web form. These channels share no common data store. So, requests cannot be tracked and feedback cannot be linked to the meal it concerns.

## Proposed System

A single role-based application in which students view the daily menu, rate meals, submit complaints, apply for rebates and vote in menu polls. The mess committee publishes and revises the menu, acts on feedback and manages complaints. The warden approves rebates. The contractor receives consolidated reports.

## Actors

Student · Mess Committee Member · Warden · Mess Contractor · Administrator

## Modules

1. User Management
2. Menu Management
3. Meal Feedback and Rating
4. Rebate Management
5. Complaint Management
6. Menu Poll
7. Reports and Analytics

## Repository Structure

| Folder | Contents |
|---|---|
| `docs/` | Written sections — domain intro, problem identification, requirements, use case narratives, class diagram notes |
| `diagrams/` | draw.io source files (.drawio) |
| `diagrams/exports/` | Exported PNG diagrams for the report |
| `survey/` | Requirement gathering questionnaire and responses |

## Progress

### Design Phase
- [x] Repository setup
- [x] Introduction to the domain
- [x] Sub-domain and problem identification
- [x] Requirement gathering and analysis (51 survey responses)
- [x] SRS (functional requirements, non-functional requirements, constraints)
- [x] Use case narratives (11 use cases)
- [x] Use case diagram
- [x] Class diagram
- [x] Activity diagrams (rebate workflow; menu poll with fork, join and loop)
- [x] Sequence diagram (rebate application and processing)
- [x] Collaboration diagram (corresponds to the sequence diagram)
- [x] Data flow diagrams (Context, Level-0, Level-1 for rebate management)
- [x] State chart for RebateApplication (other relevant diagram)
- [x] Traceability matrix
- [ ] Feasibility analysis
- [ ] Conclusion

### Implementation Phase 
- [ ] Database schema
- [ ] Backend API
- [ ] Mobile application
- [ ] Testing and deployment

## Tools

draw.io · Git and GitHub · Microsoft Word