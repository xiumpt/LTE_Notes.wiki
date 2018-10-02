## Architecture

## Services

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
- ### Transfer of NAS and non-3GPP dedicated information




---
Ref: 36.331, 80-VR075-1