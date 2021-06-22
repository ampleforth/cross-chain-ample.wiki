1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
# create new deployment
yarn hardhat --network devGoerliBaseChain testnet:deploy:ampleforth \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

# deploy vault
yarn hardhat --network devGoerliBaseChain deploy:token_vault \
  --bridge "matic" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

# deploy on mumbai testnet
yarn hardhat \
  --network devMumbaiSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Ampleforth secured by Matic" \
  --token-symbol "AMPL" \
  --base-chain-network devGoerliBaseChain

```

3) Use deployed chain bridge contract and deploy handlers

```
yarn hardhat --network devGoerliBaseChain deploy:matic_base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --checkpoint-manager "0x2890bA17EfE978480615e330ecB65333b880928e" \
  --fx-root "0x3d1d3E34f7fB6D26245E6640E1c50710eFFf15bA"

yarn hardhat --network devMumbaiSatChain deploy:matic_satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --fx-child "0xCf73231F28B7331BBe3124B907840A94851f9f11"

yarn hardhat deploy:matic_connection \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --base-chain-network "devGoerliBaseChain" \
  --sat-chain-network "devMumbaiSatChain"
```

4. Inspect state

```
# prints ampl state
yarn hardhat info:ampl \
  --networks "[\"devGoerliBaseChain\", \"devMumbaiSatChain\"]" \
  --bridge "matic"

# prints ampl balances across chains
yarn hardhat info:ampl:balance \
  --networks "[\"devGoerliBaseChain\", \"devMumbaiSatChain\" ]" \
  --wallet "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585"

```


6. Cross-chain transactions

```
yarn hardhat --network devGoerliBaseChain testnet:rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --rebase-perc 10

# report rebase from base-chain to satellite-chains
yarn hardhat --network devGoerliBaseChain matic:report_rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

# wait for relayer to report rebase execute rebase on satellite chains
yarn hardhat rebase:satellite_chain \
  --networks "[\"devMumbaiSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE


# cross-chain transfer from base to satellite
yarn hardhat --network devRopstenBaseChain xc_transfer \
  --target-chain-network devBscTestnetSatChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 100

# cross-chain transfer from satellite to base
yarn hardhat --network devBscTestnetSatChain xc_transfer \
  --target-chain-network devRopstenBaseChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 50

# cross-chain transfer from satellite to satellite
yarn hardhat --network devBscTestnetSatChain xc_transfer \
  --target-chain-network devMeterTestnetSatChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 25
```