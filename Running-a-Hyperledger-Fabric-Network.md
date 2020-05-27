# Running a Hyperledger Fabric Network

## Updating the Keys sk
For update the keys
```console
export SK_NAME=$(cd crypto-config/peerOrganizations/org1.example.com/ca && ls *_sk)

SK_NAME=$SK_NAME docker-compose -f docker-compose.yml up -d ca.org1.example.com orderer.example.com peer0.org1.example.com couchdb cli peer1.org1.example.com orderer2.example.com orderer3.example.com

```