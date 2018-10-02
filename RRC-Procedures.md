## System information
- **MasterInformationBlock (MIB)**
  - most essential and frequently transmitted parameters that are needed to acquire other information from the cell
  - Mapped on BCCH→BCH→PBCH

- **SystemInformationBlocks (SIBs)**
  - SIB1
    - Carries cell ID, TAC, cell barring information, value tag (common for all scheduling units), scheduling information of other SIBs
  - Other SIBs (2~11) carried in SIs with scheduling and mapping info present in SIB1
    - Each SIB is contained in only one SI
    - SIBs of same periodicity can be packaged in one SI
  - Mapped on BCCH→DL-SCH→PDSCH
  - SIB 1~11:
    - SIB 1 – Cell ID, value tag, and scheduling info
    - SIB 2 – AC-barring and RACH info
    - SIB 3 – Cell reselection info
    - SIB 4 – Infra freq. cell reselection info
    - SIB 5 – Inter freq. cell reselection info
    - SIB 6 – UTRA cell reselection info
    - SIB 7 – GERAN cell reselection info
    - SIB 8 – cdma2000 cell reselection info
    - SIB 9 – Home eNB info
    - SIB 10 – ETWS primary notification
    - SIB 11 – ETWS second notification


## Connection control






---
Ref: 36.331, 80-VR075-1