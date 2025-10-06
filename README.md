# PL-assignment2--Anitha-Mushimiyimana
# Oracle Pluggable Database (PDB) Assignment

**Student Name:** Anitha Mushimiyimana  
**Student ID:** 27383  
**Course:** PL/SQL  

---

##  Executive Summary

This assignment demonstrates practical skills in **Oracle Multitenant Database Administration**, with a focus on:

- Creating and managing pluggable databases (PDBs)
- Handling the full PDB lifecycle (create, open, close, drop)
- Monitoring using **Oracle Enterprise Manager Express (EM Express)**

---

##  Tasks Completed

###  Task 1: Create Permanent PDB

- Created permanent PDB: `an_pdb_27383`
- Created admin user: `Anitha_plsqlaca_27383`
- Granted roles: `CONNECT`, `RESOURCE`, `DBA`, `UNLIMITED TABLESPACE`
- Verified with:
  - `v$pdbs` to confirm PDB open
  - `dba_users` to confirm user creation
- Configured auto-open at startup
![alt text](<Screenshot 2025-10-06 201643.png>)
![alt text](<Screenshot 2025-10-06 201022.png>)

---

###  Task 2: Create & Delete Temporary PDB

- Created temporary PDB: `an_to_delete_pdb_27383`
- Opened and verified using `v$pdbs`
- Closed and dropped using `INCLUDING DATAFILES`
- Verified only permanent PDB remains

![alt text](<Screenshot 2025-10-06 210459-1.png>)
![alt text](<Screenshot 2025-10-06 210710.png>)
![alt text](<Screenshot 2025-10-06 210459-1.png>)

4. Temporary PDB Created  
5. Both PDBs Displayed  
6. Drop Command Executed  
7. Temporary PDB Deleted  
8. Only Permanent PDB Remaining  

---

###  Task 3: Configure Enterprise Manager Express (EM Express)

- Enabled HTTPS port `5500`
- Logged in as `SYSDBA`
- Verified:
  - Configuration → Pluggable Databases → `an_pdb_27383` in OPEN state
  - Security → Users → `Anitha_plsqlaca_27383` listed
  - PDB details page accessible and functional
  ![alt text](<Screenshot 2025-10-06 205237.png>)
  ![alt text](<Screenshot 2025-10-06 205626-1.png>)
  ![alt text](<Screenshot 2025-10-06 210011-1.png>)

---

##  Issues & Solutions

| Issue | Solution |
|-------|----------|
| **Port Conflict** | EM Express was already using port 5500 → reused it |
| **Wrong Container Context** | Accidentally ran command in CDB → corrected with `ALTER SESSION SET CONTAINER` |

---

## Conclusion

-  **PDB Management Mastered:** Created, opened, dropped pluggable databases  
-  **User Setup Understood:** Created users, granted roles, configured quotas  
- **OEM Express Monitored:** Successfully logged in, verified users, viewed performance

The **permanent PDB `an_pdb_27383`** is fully functional and ready for PL/SQL coursework and future DB administration exercises.

---


**Anitha Mushimiyimana**  
Student ID: **27383**

---
