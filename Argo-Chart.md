This page describes the statistics display in the section Argo > Chart > Data Flow

# Data flow
## [Delay Grids](https://github.com/OceanOPS/helpdesk/wiki/Delay-Grids)

# Performance
## [survival rate](https://github.com/OceanOPS/helpdesk/wiki/survival_rate)
## [survival rate 2](https://github.com/OceanOPS/helpdesk/wiki/survival_rate_2)

## Sensor Activity
**SQL procedure** <br><br>
The OBS_INFO.update_sensor_cycle_activity procedure runs daily to insert new rows to the oceanops.SENSOR_CYCLE table.
1. Selection of the records from the OBS_ARGO_GDAC and OBS_ARGO_GDAC_VARIABLE tables: 
* where cycle <= 150 (OBS_ARGO_GDAC.cycle_nb) 
* and obs_data_status_id is not null (OBS_ARGO_GDAC_VARIABLE.obs_data_status_id)
* and obs update_date is recent (in the last 5 days) (OBS_ARGO_GDAC.update_date)

Fields resulting from this selection: 
* OBS_ARGO_GDAC_VARIABLE.QC
* OBS_ARGO_GDAC_VARIABLE.OBS_DATA_STATUS_ID
* OBS_ARGO_GDAC_VARIABLE.VARIABLE_ID
* OBS_ARGO_GDAC.CYCLE_NB
* OBS_ARGO_GDAC.PTF_ID

2. Based on the content of this selection, only records for which a unique link can be established between the measured variable (OBS_ARGO_GDAC_VARIABLE.VARIABLE_ID) and the declared variable (PTF_VARIABLE.variable_id) are selected. 
The goal is to link the measured variable to a declared sensor model. e.g., if the measured variable is 'Ocean Temperature' and the corresponding float is registered in OceanOPS with 2 'Ocean Temperature' sensors, we are not able to link the measured variable to the right sensor model: these raws are ignored. 
 
4. Insertion in the oceanops.SENSOR_CYCLE table
The values inserted in the oceanops.SENSOR_CYCLE table are based on the check detailled above. Fields of the table: 
* PTF_VARIABLE_ID
* CYCLE 
* IS_ACTIVE (0/1, if QC = 'F' then 0 else 1)
* DATA_STATUS_ID