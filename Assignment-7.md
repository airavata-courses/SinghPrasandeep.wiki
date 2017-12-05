# User Interface for Allocation Manager feature

### Goal  
Create a user interface for allocation manager using Django framework

## Description     
The user interface will consist of dashboards for both Community and Campus Allocations.
Each of the allocations will have dashboards with respect to the user which is accessing the allocation.
Typically, there will be 3 dashboards, namely :
1) User Dashboard ( for Principal Investigator, PI )
2) Review Dashboard
3) Admin Dashboard  

## Tasks Completed  
##### Screens for User Dashboard/Principal Investigator
Added model for Request, basic UI to Create Request  
Updated Request Model, Added forms for Create Request  
Updated Create Request Form  
Previous/Next buttons working on Create Request Form  
Created landing page for User Dashboard, updated Request Model  

##### Created screen for new user registrations  
User registration is simple and requires only 3 fields. The user is routed to the dashboard on successful creation of the account. URL endpoint : dashboard/register/


## References    
https://issues.apache.org/jira/browse/AIRAVATA-2108  
https://cwiki.apache.org/confluence/display/AIRAVATA/%5BGsoc+Proposal%5D+Resource+Allocation+Manager+for+Apache+Airavata 

JIRA :   
https://issues.apache.org/jira/browse/AIRAVATA-2593

Pull request : https://github.com/apache/airavata-sandbox/pull/13