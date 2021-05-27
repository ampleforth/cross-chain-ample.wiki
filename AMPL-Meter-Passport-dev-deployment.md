1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
# use existing deployment
yarn hardhat --network devRopstenBaseChain deploy:use_deployed \
  --ampleforth-deployment-yaml "https://raw.githubusercontent.com/ampleforth/uFragments-eth-integration/master/migrations/deployments/rinkeby-staging.yaml?token=ABPZMDWFRG2VQF4Y47CTA2DAMHWGW"

# create new deployment
yarn hardhat --network devRopstenBaseChain testnet:deploy:ampleforth \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

yarn hardhat --network devRopstenBaseChain deploy:token_vault \
  --bridge "chainBridge" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

# deploy on bsc testnet
yarn hardhat \
  --network devBscTestnetSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "BSC ChainBridge Ample" \
  --token-symbol "BSC-CB-AMPL" \
  --base-chain-network devRopstenBaseChain

# deploy on meter testnet
yarn hardhat \
  --network devMeterTestnetSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Meter ChainBridge Ample" \
  --token-symbol "Meter-CB-AMPL" \
  --base-chain-network devRopstenBaseChain
```

3) Use deployed chain bridge contract and deploy handlers

```
yarn hardhat --network devRopstenBaseChain deploy:chain_bridge_use_deployed \
  --bridge-address "0xf137D4391bb510a6bDd7F486980D5a3F8639A56E" \
  --generic-handler-address "0xBAb8402E278F45d51BB342525716611fE1090027"

yarn hardhat --network devRopstenBaseChain deploy:chain_bridge_base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --use-deployed true

yarn hardhat --network devBscTestnetSatChain deploy:chain_bridge_use_deployed \
  --bridge-address "0xD58A75F1217E0e5c8776e5178dCe9050B3A82aC9" \
  --generic-handler-address "0xb264Cf6be02f17BF638Cd59F63C68Ec3036b32b5"

yarn hardhat --network devBscTestnetSatChain deploy:chain_bridge_satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --use-deployed true

yarn hardhat --network devMeterTestnetSatChain deploy:chain_bridge_use_deployed \
  --bridge-address "0x8411Abf226C67c566Ca53Db06F206174b2d908cd" \
  --generic-handler-address "0x56f03E0B73fa6Ff6704CA399CE88282EDcF9FeEA"

yarn hardhat --network devMeterTestnetSatChain deploy:chain_bridge_satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --use-deployed true
```

4. Generate the chain-bridge config file required to run relayers

```
# the following command generates the chain-bridge config-staging.json
yarn hardhat config:chain_bridge \
  --networks "[\"devRopstenBaseChain\",\"devBscTestnetSatChain\", \"devMeterTestnetSatChain\"]" \
  --relayer-address "0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590"

chainbridge --config config-staging.json
```

5. Inspect state

```
# prints ampl state
yarn hardhat info:ampl \
  --networks "[\"devRopstenBaseChain\", \"devBscTestnetSatChain\", \"devMeterTestnetSatChain\" ]"

# prints ampl balances across chains
yarn hardhat info:ampl:balance \
  --networks "[\"devRopstenBaseChain\", \"devBscTestnetSatChain\", \"devMeterTestnetSatChain\" ]" \
  --wallet "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585"

# prints bridge state
yarn hardhat info:chain_bridge \
  --networks "[\"devRopstenBaseChain\", \"devBscTestnetSatChain\", \"devMeterTestnetSatChain\" ]"

# get transaction history
yarn hardhat info:cb_ampl_tx --networks "[\"devRopstenBaseChain\", \"devBscTestnetSatChain\", \"devMeterTestnetSatChain\"]" --output-csv-path dev-tx.csv
```


6. Cross-chain transactions

```
yarn hardhat --network devRopstenBaseChain testnet:rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --rebase-perc 10

# report rebase from base-chain to satellite-chains
yarn hardhat --network devRopstenBaseChain report_rebase:base_chain \
  --satellite-chain-networks "[\"devBscTestnetSatChain\", \"devMeterTestnetSatChain\" ]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

# wait for relayer to report rebase execute rebase on satellite chains
yarn hardhat rebase:satellite_chain \
  --networks "[\"devBscTestnetSatChain\", \"devMeterTestnetSatChain\" ]" \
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