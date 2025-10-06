## Student: Ndaruhutse Moise
## ID: 28340
## DEPARTMENT: SOFTWARE Engineering
## Course:  Database Development with PL/SQL (INSY 8311)
## Instructor: Eric Maniraguha
## Date: 04/10/2025

## Introduction of assignment

In modern database management, efficiency, scalability, and isolation are key requirements. Oracle Database introduced the concept of Multitenant Architecture, which allows multiple pluggable databases (PDBs) to exist within a single container database (CDB). This structure enables database administrators to manage many databases as one while maintaining isolation and security for each PDB.

This assignment focuses on creating and managing Pluggable Databases (PDBs) within Oracle. The goal is to understand how to create, open, close, delete, and manage PDBs, as well as how to monitor them using Oracle Enterprise Manager (OEM). Through this practical task, students gain hands-on experience with Oracle’s database container model and basic administrative operations.
## Problem Study / Background

Traditional Oracle databases were standalone, meaning each database instance required its own memory, background processes, and maintenance. As organizations grew and required multiple databases for different applications, managing these separate instances became resource-intensive and complex.

To solve these challenges, Oracle introduced Multitenant Architecture, where:

A single Container Database (CDB) hosts multiple Pluggable Databases (PDBs).

Each PDB acts as an independent database with its own schemas, users, and objects.

Administrators can create, clone, plug, unplug, and drop PDBs easily, improving flexibility and reducing overhead.

In this assignment, the problem being addressed is how to:

Create a new PDB for class work (plsql_class2025db),

Create and delete another PDB (mo_to_delete_pdb_2025106) to demonstrate management operations,

Configure and monitor the environment using Oracle Enterprise Manager (OEM).


Assignment II: Database Creation, Deletion & OEM (with Comments)
Task 1: Create a New Pluggable Database (PDB)
> sqlplus sys as sysdba  
-- Connect to the Container Database (CDB) as the SYSDBA user.

> SHOW PDBS;  
-- Displays all existing pluggable databases in the container.

CREATE PLUGGABLE DATABASE plsql_class2025db
ADMIN USER moise_plsqlauca_28340 IDENTIFIED BY auca

ALTER PLUGGABLE DATABASE plsql_class2025db OPEN;  
-- Opens the new pluggable database so it becomes active and usable.

ALTER PLUGGABLE DATABASE plsql_class2025db SAVE STATE;  
-- Saves the PDB’s open state so it automatically opens next time the CDB starts.

SHOW PDBS;  
-- Confirms that 'plsql_class2025db' is created and open.
![alttext](images/screen%20shoot.jpg)
![alttext](images/screen%20shoot%202.jpg)
Task 2: Create and Delete Another PDB
-- Creates another PDB (temporary one) to demonstrate deletion.
-- The name includes 'to_delete' to show it will be removed later.

ALTER PLUGGABLE DATABASE mo_to_delete_pdb_2025106 OPEN;  
-- Opens the second PDB to verify it was created successfully.
SHOW PDBS;  
-- Shows both PDBs ('plsql_class2025db' and 'mo_to_delete_pdb_2025106') are active.
![alttext](images/Mo_to_delete_pdb_28340.jpg)

ALTER PLUGGABLE DATABASE mo_to_delete_pdb_2025106 CLOSE IMMEDIATE;  
-- Closes the PDB before deleting it (mandatory step).

DROP PLUGGABLE DATABASE mo_to_delete_pdb_2025106 INCLUDING DATAFILES;  
-- Permanently deletes the PDB and removes its datafiles from storage.

SHOW PDBS;  
-- Confirms that the PDB to delete is no longer listed.
![alttext](images/Mo_to_delete_pdb_28340.jpg)

Task 3: Oracle Enterprise Manager (OEM)

No SQL commands here — done in browser.

Steps:

Open your browser → https://localhost:5500/em this localhost was used to login
Verify your created PDB (plsql_class2025db) is listed.
![altext](images/Screenshot%202025-10-05%20155608.jpg)
![altext](images/Screenshot%202025-10-05%20155800.jpg)

References

Oracle Corporation. (2023). Oracle Database 19c Multitenant Architecture Concepts and Administration Guide. Retrieved from https://docs.oracle.com/en/database/oracle/oracle-database/19/multi

Oracle Corporation. (2023). Oracle Enterprise Manager Cloud Control Documentation. Retrieved from https://docs.oracle.com/en/enterprise-manager

W3Schools. (2024). Oracle SQL Tutorial. Retrieved from https://www.w3schools.com/sql

TutorialsPoint. (2024). Oracle PDB Administration Tutorial. Retrieved from https://www.tutorialspoint.com/oracle/oracle_pdbs.htm

Stack Overflow. (n.d.). Community discussions on Oracle PDB creation and deletion errors. Retrieved from https://stackoverflow.com