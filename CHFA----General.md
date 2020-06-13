# CHFA Domains & Competencies v1.0  

## Application Lifecycle Management – 20%  

* Install and Instantiate chaincode package
* Configure endorsement policy
* Define collection policy for private data
* Modify or upgrade chaincode

## Install and Configure Network – 25%  

* Modify the world state database configuration
* Define initial multi-org configuration policy
* Configure Ordering service (Raft)
* Configure Hyperledger Fabric containers
* Define network config options (block creation options, etc)
* Enable TLS for communication
* Generate genesis block
* Configure service discovery node (e.g. peer and orderer addresses)

## Diagnostics and Troubleshooting – 15%  

* Query and analyse peer logs
* Query and analyse CA logs
* Query and analyse Orderer logs
* Query and analyse chaincode logs

## Membership Service Provider – 20%  

* Configure ACL
* Create end user identity
* Revoke an identity
* Configure and start Hyperledger Fabric CA
* Configure Hyperledger Fabric for hardware security module

## Network Maintenance and Operations – 20%  

* Add a peer to existing organization
* Create a channel
* Add an org to a channel
* Update channel configuration
* Update a Hyperledger Fabric Instance

## Links
* Candidate Handbook[https://training.linuxfoundation.org/wp-content/uploads/2019/08/Hyperledger-Fabric-Candidate-Handbook-v1.5.pdf](https://training.linuxfoundation.org/wp-content/uploads/2019/08/Hyperledger-Fabric-Candidate-Handbook-v1.5.pdf)
* Exam tips ([https://training.linuxfoundation.org/wp-content/uploads/2019/08/CHFA-Important-Tips-v1.5.pdf](https://training.linuxfoundation.org/wp-content/uploads/2019/08/CHFA-Important-Tips-v1.5.pdf))
* Exam FAQ ([https://training.linuxfoundation.org/wp-content/uploads/2019/08/CHFA-FAQ-v1.5.pdf](https://training.linuxfoundation.org/wp-content/uploads/2019/08/CHFA-FAQ-v1.5.pdf))
* Certification & Confidentiality Agreement ([https://training.linuxfoundation.org/wp-content/uploads/2019/05/HL-Certification-and-Confidentiality-Agreement-May-2019.pdf](https://training.linuxfoundation.org/wp-content/uploads/2019/05/HL-Certification-and-Confidentiality-Agreement-May-2019.pdf))


# CHFA Environment  

* Each task on this exam must be completed on a designated Fabric node, most of which run Fabric under ​docker/docker-compose​.  
* Most​ of the networks are based off of ​byfn​ with configuration files located under /srv/fabric-samples​, unless otherwise noted in the instructions.  
* For most tasks, you can connect to the CLI node with a command such as:  

```
docker exec -it cli bash
```

* At the start of each task, you will be directed to which Fabric node you should ​ssh​ to in order to complete the task.  
* You can ssh to a Fabric node with a command such as:  
```
ssh fabadm@<nodename>
```

* The ​fabadm​ user should be used for all tasks, unless otherwise indicated.  
* You can assume elevated privileges on any node by issuing the following command:  
```
sudo -i
```
* You can also use ​sudo​ to execute commands with elevated privileges at any time.  
* You must return to the base node (hostname ​node-1​) after completing each task.  
* The exam is based on Fabric v1.4  