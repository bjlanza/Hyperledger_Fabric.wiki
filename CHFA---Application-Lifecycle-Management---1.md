# Application Lifecycle Management
***

## Install and Instantiate chaincode package

``` console
peer chaincode install -n mycc -v ${VERSION} -l ${LANGUAGE} -p ${CC_SRC_PATH}
# go env
peer chaincode  install -n mycc -v 1.0 -p github.com/chaincode/chaincode_example02/go/
peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C $CHANNEL_NAME -n mycc -v 1.0 -c '{"Args":["init","a", "100", "b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"
# node
peer chaincode install -n nodecc -v 1.0 -l node -p /opt/gopath/src/github.com/chaincode/chaincode_example02/node/
peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C $CHANNEL_NAME -n mycc -l node -v 1.0 -c '{"Args":["init","a", "100", "b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"
# java
peer chaincode install -n javacc -v 1.0 -l java -p /opt/gopath/src/github.com/chaincode/chaincode_example02/java/
peer chaincode instantiate -o orderer.example.com:7050 --tls --cafile /opt/gopath/src/github.com/hyperledger/fabric/peer/crypto/ordererOrganizations/example.com/orderers/orderer.example.com/msp/tlscacerts/tlsca.example.com-cert.pem -C $CHANNEL_NAME -n mycc -l java -v 1.0 -c '{"Args":["init","a", "100", "b","200"]}' -P "AND ('Org1MSP.peer','Org2MSP.peer')"

peer chaincode package -n mycc -p github.com/chaincode/chaincode_example02/go -v 1.1 mycc-1.1.out

```

## Configure endorsement policy

### chaincode-level 
* **AND**('Org1.member', 'Org2.member', 'Org3.member') 
* **OR**('Org1.member', AND('Org2.member', 'Org3.member')) 
* **OutOf**(2, 'Org1.member', 'Org2.member', 'Org3.member') //Guaranteed to two of 1,2,3
* **EXPR**(E[, E...]) Expression (AND,OR,OutOf)".
* MSP.ROLE "MSP ID" and defined Rol (member,admin,client,peer)".
* For reference... In "MSP Settings" 'identity classification' I need to set, peer It seems to be able to act as a back.
* // TODO : MSP id class

### key-level 
'Endorsement Policy'
* API shim In terms of dimensions, functions are provided to subdivide the'endorsement policy' by specific key units.
* SetStateValidationParameter(key string, ep []byte)
* GetStateValidationParameter(key string)
* SetPrivateDataValidationParameter(collection, key string, ep []byte) // private-data collection용
* GetPrivateDataValidationParameter(collection, key string) // private-data collection용
* type KeyEndorsementPolicy interface { 
> * Policy() ([]byte, error)
> * AddOrgs(roleType RoleType, organizations ...string)
> * DelOrgs(organizations ...string)
> * ListOrgs() ([]string) }


## Define collection policy for private data
[Docs » Tutorials » Using Private Data in Fabric](https://hyperledger-fabric.readthedocs.io/en/release-1.4/private_data_tutorial.html)  

```yaml
[
 {
    "name": "collectionMarbles",
    "policy": "OR('Org1MSP.member', 'Org2MSP.member')",
    "requiredPeerCount": 0,
    "maxPeerCount": 3,
    "blockToLive": 1000000,
    "memberOnlyRead": true,
    "memberOnlyWrite": true
 },
 {
    "name": "collectionMarblePrivateDetails",
    "policy": "OR('Org1MSP.member')",
    "requiredPeerCount": 0,
    "maxPeerCount": 3,
    "blockToLive": 3,
    "memberOnlyRead": true,
    "memberOnlyWrite": true,
    "endorsementPolicy": {
      "signaturePolicy": "OR('Org1MSP.member')"
    }
 }
]

```

* **name:** Collection name  
* **policy:** Defines the peers of the organization that can have a collection  
* **requiredPeerCount:** The minimum number of peers to which the endorse-peer should distribute private-data (if less, error return)  
* **maxPeerCount:** The maximum number of peers that endorser-peer tries to distribute private-date  
* **blockToLive:** Auto-discard after TTL time in private-database  
* **memberOnlyRead:** Clients belonging to the collention's organization are allowed access to private-data  

Likewise  
* peer chaincode instantiate ... --collections-config collection.json
* peer chaincode invoke ... -c '{"Args":["write"]}' --transient '{"key1":{"price":99, ... }} | base64'
* peer chaincode query ... -c '{"Args":["read","key1"]}'