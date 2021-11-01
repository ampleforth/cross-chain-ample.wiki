## Upgrade XCAmple

```
export ETHERSCAN_API_KEY=BSCSCAN_API_KEY
yarn hardhat --network prodBscSatChain upgrade:xc_ample \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

yarn hardhat --network prodAvaxSatChain upgrade:xc_ample \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

yarn hardhat --network prodMeterSatChain upgrade:xc_ample \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

export ETHERSCAN_API_KEY=POLYGONSCAN_API_KEY
yarn hardhat --network prodMaticSatChain upgrade:xc_ample \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 
```