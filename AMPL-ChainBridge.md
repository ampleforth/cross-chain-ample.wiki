## ChainBridge

### Reference Material

* [Introduction to Chain bridge](https://www.notion.so/Introduction-to-ChainBridge-f1b783317e464f61909c743e1e934e99)
* [Chain bridge solidity](https://www.notion.so/ChainBridge-Solidity-ad0b0e53e5204e7c8e5e850cbd40392b)
* [Chainsafe relayer](https://github.com/ChainSafe/ChainBridge)
* [Steps to run Chain bridge relayer](https://www.notion.so/Step-by-Step-Usage-Guide-ethereum-62fc70f1c39e45a48f9079d6b027d4ca)

### Architecture

Chain-Bridge realyers listen to event logs on the one chain and report it to the other chain. Chain-Bridge implements custom ERC20, ERC721 handlers for token transfers, and a [GenericHandler](https://github.com/ChainSafe/chainbridge-spec/blob/master/ethereum.md#generic-handler) to transmit an arbitrary piece of data between chains.

<img src="https://raw.githubusercontent.com/ampleforth/ampl-bridge-solidity/master/assets/generic-bridge-arch.png?token=ABPZMDSVZXV7ORMZL6YDCKK77ZOQO" height="400" />

***

## AMPL-ChainBridge

We use chain-bridge's GenericHandler to propagate information of AMPL transfers and rebases across multiple chains.

### AMPL Rebase

![ampl-chain-bridge-rebase-arch](https://raw.githubusercontent.com/ampleforth/ampl-bridge-solidity/master/assets/ampl-chain-bridge-rebase-arch.png?token=ABPZMDTN5J7HEUVPLYN5EUTAACUA6)

### AMPL Transfer

![ampl-chain-bridge-transfer-arch](https://raw.githubusercontent.com/ampleforth/ampl-bridge-solidity/master/assets/ampl-chain-bridge-transfer-arch.png?token=ABPZMDT33UYDCX73DTH2JM3AACUE4)

