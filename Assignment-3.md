# Containerize Airavata components   
![](https://github.com/SinghPrasandeep/airavata/blob/develop/Design.png)

### Goal  
Individual components should be separated and put inside separate VMs. Communication and configuration of VMs should occur through a single command. Orchestration of components could be achieved through Docker Swarm, Mesos, or Kubernetes which suits best. Dependencies and order of deployment should be handled in order to achieve successful deployment of all components

## Research so far  
Design Proposed  
Separate VMs for airavata components in progress

## Future Work  
Orchestration using Kubernetes, Docker Swarm or Mesos

JIRA :   
 https://issues.apache.org/jira/browse/AIRAVATA-2547  
 https://issues.apache.org/jira/browse/AIRAVATA-2545   
 https://issues.apache.org/jira/browse/AIRAVATA-2544   
 https://issues.apache.org/jira/browse/AIRAVATA-2550

Pull request : #120 https://github.com/apache/airavata/pull/120