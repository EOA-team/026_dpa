# Drone Pipeline Automation

[![Python](https://img.shields.io/badge/python-3.12-blue)](.python-version)
[![License: AGPL v3](https://img.shields.io/badge/license-AGPL%20v3-blue)](LICENSE)


## What is it?

**dpa** is a data pipeline that allows for a fully automatic data processing of uav hyperspectral imagery. It replaces an internal labour intensive and error-prone manual processing workflow including 6x different proprietary software tools, 2x services and more than 100 parameters that need to be set per uav flight. 

- **Why UI Automation and no API?** :  UI Automation is definetely less reliable but current licensing cost forces us to stay with UI-based software. To increase reliability of Pipeline we tried to reduce UI-Interactions to a minimum (e.g using PospacUAV Batch-Manager, XML Files)

- **Can I run this pipeline on my computer?** :  No currently this pipeline only runs on a dedicated server (windows 11) with dedicated software versions installed. Step by Step the UI Automation should be replaced with API so that in future this pipeline can run on any linux server (docker).

<p align="center">
<img width="620" height="402" alt="image" src="https://github.com/user-attachments/assets/44932fd7-6e19-40d8-8f25-2aface7dbf56" />
</p>

## Dependencies

- services: [swipos](https://www.swisstopo.admin.ch/de/swipos-der-swiss-positioning-service), apx20-service (drone onboard computer)
- proprietary software: [pospac uav 9.3](https://applanix.trimble.com/en/software/applanix-pospac-uav-complete), [hyspxrad v3.5](https://www.hyspex.com/), [hyspexnav v2.6.1](https://www.hyspex.com/), [intacor](https://intacor.com/),
  [parge](https://www.rese-apps.com/parge/), [droacor](https://droacor.com/)
  

## Main Features
- **Data Preparation**: File Hhndling and folder structure (copy, move, regex, ...)
- **Modular Architecture**: Each Pipeline-Step can be replaced with new SW-Versions, different SW-Tools or even internal developed python algorithms.
- **Configurable Runner Scripts**: Processes and data structure changes fast in Research. Our researchers need a simple script (high abstraction) to adjust the pipeline to their specific needs without understanding every detail of the code.
- **Batch Processing**: Process batches of flights within one go (Speed-Up)
- **Data Scraping** : Swiss Positioning Service Swipos
- **End-to-End Pipeline** including all pipeline steps from raw hyperspectral imagery to final radinace and reflectance orthomosaics.

## Current State

All issues can be found here : https://github.com/EOA-team/026_dpa/issues

### Bugs
- **UI Automation instable in Multi-Monitor-Mode** : Sometimes pywinauto fails to detect auto_ids in PospacUAV
- **UI Automation does not work in background**: UI needs to be in foreground all the time (no Screensaver or minimizing of window!)
- **UI Automation instable** : Now and then pipeline fails because it cannot find a UI Control (temporary solve: restart drone station)

Note: If your batch process fails midway , have a look at the processing log and see at which pipelinestep the process failed. Simply uncomment the run-functions in runner.py which were already successfull and restart process. 

### Features and Updates (Coming soon)
- **Update to PospacUAV 9.4**
- **Update to IDL 91** 

## How to use it?

**1. Make sure you are logged in to the drone workstation**

**2. Clone repo**
```
git clone git@github.com:EOA-team/026_dpa.git
```
**3. Create Conda Env**
```
conda env create -f environment.yml
```

**4. Activate Env**
```
conda activate 026_dpa_py312
```

**5. Adjust the code/pipeline/runner.py file :**
- Select #Lines, Trial and Jobs that should be processed 
  ```
  NR_OF_FLIGHT_LINES = 5
  SELECTED_TRIAL = AvailableTrials.ZOFE
  SELECTED_JOBS = [
    "ZOFE_260529_80_1",
    "ZOFE_260529_80_3",
    ]
  ```
  
**6. (Optional) Change processing folder on Drone Workstation**
  ```
  LOCAL_PROCESSING_FOLDER = Path("E:/mjolnir_processing") 
  ```
**8. (Optional): Change NAS folder (raw, processing, processed)**
  ```
  NAS_PATH = Path(f"Z:/drone/DERIS/RE/{SELECTED_TRIAL.value}/hypSpec")
  ```

**7. Run Pipeline**
```
python -m code.pipeline.runner
```

## Where to find custom configurations for proprietary software?

### Intacor
  ```
  code/configs/conf_intacor_radiance.json
  code/configs/conf_intacor_reflectance.json
  ```
### HyspexNAV
  ```
  code/configs/conf_hyspex_nav.ini
  ```
### Pospac 
Pospac can be configured via batch files (e.g. LeverArm settings) : 
  ```
  code/apps/templates/extract_only_template.posbat
  code/apps/templates/full_processing_template.posbat
  ```