1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
# create new deployment
yarn hardhat --network dev3RinkebyBaseChain testnet:deploy:ampleforth \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

# deploy vault
yarn hardhat --network dev3RinkebyBaseChain deploy:token_vault \
  --bridge "arbitrum" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

# deploy on rinkeby arbitrum testnet
yarn hardhat \
  --network dev3RinkebyArbitrumSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Ampleforth secured by Arbitrum" \
  --token-symbol "AMPL" \
  --base-chain-network dev3RinkebyBaseChain

```

3) Deploy gateway contracts

```
yarn hardhat --network dev3RinkebyBaseChain deploy:arbitrum_base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

yarn hardhat --network dev3RinkebyArbitrumSatChain deploy:arbitrum_satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

yarn hardhat deploy:arbitrum_connection \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --base-chain-network "dev3RinkebyBaseChain" \
  --sat-chain-network "dev3RinkebyArbitrumSatChain" \
  --inbox "0x578BAde599406A8fE3d24Fd7f7211c0911F5B29e"
```


4. Deploy and setup rebase report batcher utility if not already deployed

```
yarn hardhat --network dev3RinkebyBaseChain deploy:rebase_reporter \
  --keyfile $KEYFILE --passphrase $PASSPHRASE 

yarn hardhat --network dev3RinkebyBaseChain deploy:rebase_reporter:prep_tx \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --bridge "matic" \
  --satellite-chain-networks "[\"dev3RinkebyArbitrumSatChain\" ]"
```


5. Inspect state

```
# prints ampl state
yarn hardhat info:ampl \
  --networks "[\"dev3RinkebyBaseChain\", \"dev3RinkebyArbitrumSatChain\"]" \
  --bridge "matic"

# prints ampl balances across chains
yarn hardhat info:ampl:balance \
  --networks "[\"dev3RinkebyBaseChain\", \"dev3RinkebyArbitrumSatChain\" ]" \
  --wallet "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585"

```


6. Cross-chain transactions

```
yarn hardhat --network dev3RinkebyBaseChain testnet:rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --rebase-perc 10

# report rebase from base-chain to satellite-chains
yarn hardhat --network dev3RinkebyBaseChain matic:report_rebase:base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

# wait for relayer to report rebase execute rebase on satellite chains
yarn hardhat rebase:satellite_chain \
  --networks "[\"dev3RinkebyArbitrumSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE


# cross-chain transfer from base to satellite
yarn hardhat --network dev3RinkebyBaseChain matic:xc_transfer \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 100

# cross-chain transfer from satellite to base
yarn hardhat --network dev3RinkebyArbitrumSatChain matic:xc_transfer \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 50

yarn hardhat matic:xc_transfer:commit \
 --keyfile $KEYFILE --passphrase $PASSPHRASE \
 --base-chain-network "dev3RinkebyBaseChain" \
 --sat-chain-network "dev3RinkebyArbitrumSatChain" \
 --tx-hash "PASTE_FROM_PREV"
```