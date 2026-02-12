**Linux day-3 assignment**

**Overview:**

Skills including:
 - User and group management
 - Ownership configuration
 - Permission handling
 - Verification and auditing


**User & Group configuration:**

**Create system user**

 sudo useradd -r -s /usr/sbin/nologin -M webapp_user
 
 - System account
 - No login shell
 - No home directory



 **Create support group**

 sudo groupadd webapp_support



 **Create support user**
 
 sudo useradd support1
 sudo usermod -aG webapp_support support1


 **Directory structure**
 
   Created under /opt/webapp:
     sudo mkdir -p /opt/webapp/{bin,config,logs}
 
   Result:
        /opt/webapp 
        ├── bin 
        ├── config
        └── logs


 **Ownership configuration**
 
 sudo chown -R webapp_user:webapp_support /opt/webapp

   - Owner → webapp_user
   - Group → webapp_support


 **Permission configuration**
  **bin (Restricted)**
      sudo chmod 700 /opt/webapp/bin
      
     - Only owner access
     - No group access
  **Config & logs (Read-only for group)**
     
    - sudo chmod 750 /opt/webapp/config
    - sudo chmod 750 /opt/webapp/logs

   Group can:
	- List files
	- Read files
   
   Cannot:
	- Modify files


 
 **Others access**

  All other users have no access to /opt/webapp


 **Verification**
 
  Commands used:

     ls -lR /opt/webapp > verification.txt
     id webapp_user >> verification.txt
     groups support1 >> verification.txt


  Output stored in:

     verification.txt

 


 **Repository structure**

 	
	Devops-Linux-Day3-Assignment/ 
	├── README.md 
	└── verification.txt

 
** ✅ Assignment Status**

All requirements implemented and verified successfully.
