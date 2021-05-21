1) Setup deployer key

```
# create keyfile
export KEYFILE=[Path to key file]
export PASSPHRASE=
```

2) Deploy AMPL contracts

```
# use existing deployment
yarn hardhat --network ethereumBaseChain deploy:use_deployed \
  --ampleforth-deployment-yaml "https://raw.githubusercontent.com/ampleforth/uFragments-eth-integration/master/migrations/deployments/mainnet-prod.yaml?token=ABPZMDVRUTAMJAQJVMZO7M3AVZRYA"

# deploy on bsc
export ETHERSCAN_API_KEY=7W2WWJ25WP8VTYMR25NH1IN2K2UU182HNT
yarn hardhat \
  --network bscSatChain \
  deploy:ampleforth_xc \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --token-name "Ample BSC (BRG Meter Passport)" \
  --token-symbol "AMPL-BSC-mp" \
  --base-chain-network ethereumBaseChain
```

3) Use deployed chain bridge contract and deploy handlers

```
source .env
yarn hardhat --network ethereumBaseChain deploy:chain_bridge_use_deployed \
  --bridge-address "0x0682642d18ebb4bb5e759AF07A7DE4eADAE8E8c5" \
  --generic-handler-address "0x30b7026e9E5b35C844F6B115Ab4558c3F7e7e3B1"

yarn hardhat --network ethereumBaseChain deploy:chain_bridge_base_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --use-deployed true

#deploy on bsc
export ETHERSCAN_API_KEY=7W2WWJ25WP8VTYMR25NH1IN2K2UU182HNT  
yarn hardhat --network bscSatChain deploy:chain_bridge_use_deployed \
  --bridge-address "0x39fCb6203cf870F5E37DcCabF99F9bC39108CA70" \
  --generic-handler-address "0x047B69380FD7257274361ED9BEc137Ddf0dfc75e"

yarn hardhat --network bscSatChain deploy:chain_bridge_satellite_chain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --use-deployed true
```

4. Generate the chain-bridge config file required to run relayers

```
# the following command generates the chain-bridge config-staging.json
yarn hardhat config:chain_bridge \
  --networks "[\"ethereumBaseChain\",\"bscSatChain\"]" \
  --relayer-address "0x70C76Fa963F2d6D06BB9c640Ab843C96Bd48c590"

chainbridge --config config-staging.json
```

5. Inspect state

```
# prints ampl state
yarn hardhat info:ampl \
  --networks "[\"ethereumBaseChain\", \"bscSatChain\"]"

# prints ampl balances across chains
yarn hardhat info:ampl:balance \
  --networks "[\"ethereumBaseChain\", \"bscSatChain\"]" \
  --wallet "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585"

# prints bridge state
yarn hardhat info:chain_bridge \
  --networks "[\"ethereumBaseChain\", \"bscSatChain\"]"
```


6. Cross-chain transactions

```
# report rebase from base-chain to satellite-chains
yarn hardhat --network ethereumBaseChain report_rebase:base_chain \
  --satellite-chain-networks "[\"bscSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE

# wait for relayer to report rebase execute rebase on satellite chains
yarn hardhat rebase:satellite_chain \
  --networks "[\"bscSatChain\"]" \
  --keyfile $KEYFILE --passphrase $PASSPHRASE


# cross-chain transfer from base to satellite
yarn hardhat --network ethereumBaseChain xc_transfer \
  --target-chain-network bscSatChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 100

# cross-chain transfer from satellite to base
yarn hardhat --network bscSatChain xc_transfer \
  --target-chain-network ethereumBaseChain \
  --keyfile $KEYFILE --passphrase $PASSPHRASE \
  --recipient-address "0x3b2b9EfdaE5291F3Bb9C7e6508C7e67534511585" \
  --amount 50
```