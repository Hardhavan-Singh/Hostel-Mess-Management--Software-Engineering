# Appendix A: Requirements Traceability Matrix

A tick means the requirement shows up in that diagram. AD-R is the rebate activity diagram (Figure 5.3) and AD-P the poll activity diagram (Figure 5.4). The sequence column covers both sequence diagrams (Figures 5.5 and 5.6). Every FR maps to at least one use case, and every DFD process covers at least one FR. Table A.1 covers the functional requirements and Table A.2 the NFRs and constraints.

| Req. ID | Use Case(s) | Class Diag. | Activity | Sequence | Comm. | DFD Process | Problem |
|---|---|---|---|---|---|---|---|
| FR-01 | UC-01, UC-11 | ✓ |  |  |  | 1.0 | All |
| FR-02 | UC-11 | ✓ |  |  |  | 1.0 | All |
| FR-03 | UC-02 | ✓ |  |  |  | 2.0 | P1 |
| FR-04 | UC-03 | ✓ |  |  |  | 2.0 | P1 |
| FR-05 | UC-03 | ✓ |  |  |  | 2.0 | P1 |
| FR-06 | UC-04 | ✓ |  |  |  | 3.0 | P3 |
| FR-07 | UC-04 | ✓ |  |  |  | 3.0 | P1, P3 |
| FR-08 | UC-09 | ✓ | ✓ AD-P | ✓ |  | 6.0 | P4 |
| FR-09 | UC-09 | ✓ | ✓ AD-P | ✓ |  | 6.0, 2.0 | P4 |
| FR-10 | UC-05 | ✓ | ✓ AD-R | ✓ | ✓ | 4.1, 4.3 | P2 |
| FR-11 | UC-05 | ✓ | ✓ AD-R | ✓ | ✓ | 4.2 | P2 |
| FR-12 | UC-06 | ✓ | ✓ AD-R | ✓ | ✓ | 4.4, 4.5 | P2 |
| FR-13 | UC-05, UC-06 | ✓ | ✓ AD-R | ✓ | ✓ | 4.6 | P2 |
| FR-14 | UC-07 | ✓ |  |  |  | 5.0 | P3 |
| FR-15 | UC-07, UC-08 | ✓ |  |  |  | 5.0 | P3 |
| FR-16 | UC-08, UC-10 | ✓ |  |  |  | 7.0 | P2, P3 |
| FR-17 | UC-10 | ✓ |  |  |  | 7.0 | P3 |

**Table A.1: Traceability of functional requirements**

| ID | Where it is handled in the design |
|---|---|
| NFR-01 | Today's menu is read from a single store, D2 Menus (UC-02) |
| NFR-02 | User.passwordHash; approveRebate() exists only in Warden; Warden lane in Figure 5.3 |
| NFR-03 | UC-04 needs only a score; comment is optional (survey Q14) |
| NFR-04 | Acknowledgement is sent only after the record is stored (Figure 5.3, DFD 4.3) |
| NFR-05 | decidedOn, decisionRemark and handledBy attributes; UC-06, UC-08, UC-11 |
| NFR-06 | Report shows aggregates only (UC-10) |
| C1 | UC-11, exception E2 |
| C2 | validateNotice(); first check in Figures 5.3, 5.5 and 7.1 |
| C3 | Rating.isDuplicate(); UC-04 exceptions E1 and E2 |
| C4 | Free tools and institute hosting (Table 8.1) |
| C5 | Approval exists only in the Warden class |
| C6 | Legal feasibility (Table 8.1); NFR-02 and NFR-06 |

**Table A.2: Where non-functional requirements and constraints are handled**
