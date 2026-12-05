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

The mess at Hostel D (Neeram Hall) feeds about 800 students three meals a day, but it runs on three separate channels: the menu on WhatsApp, rebates on paper forms and feedback through a QR form. None of them share data, so requests can't be tracked and feedback can't be linked to the meal it is about.

## Proposed System

One app with five roles. Students view the daily menu, rate meals, raise complaints, apply for rebates and vote in menu polls. The mess committee publishes the menu, runs polls and handles complaints. The warden approves rebates, the contractor gets summary reports, and the administrator manages accounts.

## Actors

Student · Mess Committee Member · Warden · Mess Contractor · Administrator

## Modules

1. User Management
2. Menu Management
3. Meal Feedback and Rating
4. Menu Poll
5. Rebate Management
6. Complaint Management
7. Reports and Analytics

## Repository Structure

| Folder | Contents |
|---|---|
| `docs/` | Report chapters 1 to 9, references and appendices A and B, one file each |
| `diagrams/` | draw.io source files (.drawio) |
| `diagrams/exports/` | Exported PNG diagrams for the report |
| `survey/` | Questionnaire (full responses and charts in docs/appendix-b) |
| `report/` | Final report in the department template (PDF and Word) |

## Progress

### Design Phase
- [x] Repository setup
- [x] Introduction to the domain
- [x] Sub-domain and problem identification
- [x] Requirement gathering and analysis (51 survey responses)
- [x] SRS (17 functional requirements, 6 non-functional requirements, 6 constraints)
- [x] Use case narratives (11 use cases)
- [x] Use case diagram
- [x] Class diagram
- [x] Activity diagrams (rebate workflow; menu poll with fork, join and loop)
- [x] Sequence diagrams (rebate application and processing; conducting a menu poll)
- [x] Collaboration diagram (corresponds to the rebate sequence diagram)
- [x] Data flow diagrams (Context, Level-0, Level-1 for rebate management)
- [x] State chart for RebateApplication (other relevant diagram)
- [x] Traceability matrix
- [x] Feasibility analysis
- [x] Conclusion

### Implementation Phase 
- [ ] Database schema
- [ ] Backend API
- [ ] Mobile application
- [ ] Testing and deployment

## Tools

draw.io · Git and GitHub · Microsoft Word