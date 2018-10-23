## Architecture
### IDLE, Connected, and Procedures
- IDLE

- CONNECTED

- Proecedures

<br>



### Signalling radio bearers
> Used only for the transmission of RRC and NAS messages* 

- SRB0: for **RRC** messages using the **CCCH** logical channel
- SRB1: for **RRC**(or + piggybacked **NAS** /  **NAS** prior to the establishment of SRB2) messages,  
using **DCCH** logical channel
- SRB2: for **RRC** messages(include **NAS**, but without RRC protocol control info.)
 using **DCCH** logical channel
  - lower-priority than SRB1
  - configured by E-UTRAN after security activation
<br>

## Services
- RRC provided to **upper layers**
  - Broadcast of common control information
  - Notification of UEs in RRC_IDLE, e.g. PWS(ETWS, CMAS)
  - Transfer of dedicated control information, i.e. specific UE

- Services from **lower layers**
  - PDCP: integrity protection and ciphering
  - RLC: reliable and in-sequence transfer of information, without introducing duplicates and with support for segmentation and concatenation.
<br>

## Functions
- ### Broadcast of system information
  - NAS common information
  - Information applicable for UEs 
    - in RRC_IDLE: cell (re-)selection parameters, neighbouring cell information    
    - in RRC_CONNECTED: common channel configuration information
  - ETWS, CMAS notification

- ### RRC connection control
  - Paging
  - Establishment/ modification/ suspension / resumption / release of RRC connection
  - Initial security activation
  - RRC connection mobility
    - intra/inter-frequency handover
    - associated security handling, i.e. key/ algorithm change, specification of RRC context information transferred between network nodes;
  - Establishment/ modification/ release of RBs carrying user data (DRBs)
  - Radio configuration control: assignment/ modification of ARQ / HARQ / DRX configuration
  - Cell management: change of PCell, addition/ modification/ release of SCell(s) 
  - QoS control
  - Recovery from radio link failure

- ### Measurement configuration and reporting
  - Establishment/ modification/ release of measurements 
    - e.g. intra/inter-frequency, and inter-RAT measurements
  - Setup and release of measurement gaps
  - Measurement reporting
<br>

- ### Transfer of NAS and non-3GPP dedicated information




---
Ref: 36.331, 80-VR075-1