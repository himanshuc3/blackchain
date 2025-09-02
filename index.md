# Topics Covered

- Blockchain
- Ethereum
- Solidity
- ERC20

## Course

- 190 lessons
- ~25 lessons/day :: Theoretical Completion in a week

## Blockchain

- Enables decetralized concensus for ledgers which is tamper proof.
- O(n\*m) redundancy - where n is the number of blocks in the blackchain and m is the number of peers on the network.
- Bigger use case: Decentralized finance (crypto is one of the services).
- No master slave relationship in consensus algorithm.
- Byzantine Generals Algorithm - consensus.
- Shirley mason - developed 16 different personlities, was any of them fun? CIBIL attack - owning a bulk of computers to gain majority in the network.
- The consensus is achieved by solving the cryptographic puzzle/minning/calculating hash. Not sure why 51% of the computing makes sure, you are the one you will be able to compute the required hash if it's a random hash value.
- Bitcoin uses SHA256 and it calculates hash of the data or the transaction payload. Now, we require a certain number of prefix 0s for the hash to be valid and therefore a random value (nonce) is added to the data to generate it (nonce being random - if sequentially generated, more vertical power is obviously going to be faster).
- Disagreement in ledgers are forks. If two forks eventually merge again, won't some transactions/blocks be lost?
- Difficulty of finding the hash (# of prefix 0s) is dynamically set to around 10 minutes for mining a block of transactions.
- Uses asymmetric public key cryptography for signing transactions:
  - Bitcoin public key = bitcoin address
  - Bicoin private key (random string)
- Bitcoin address collision is apparently very different.
- Proof of work vs proof of stake (lower computational complexity).
- Smart contracts - automated, immutable, verifiable.
- Ethereum - more services on top of digital currency and transfers.
- Smart contracts runs on EVM (smart contracts converted into code intermediate representation).
- Blockchain + smart contracts :: Distributed state machine
- Smart contracts example: Escrow account. Does smart contracts also have a dedicated adress?
- Can a machine be part of multiple blockchain networks and therefore each of them has a different address allocated to it?
- Every transaction has a gas (cost function) attached to it so as to regulate the transactions (in ethereum, measured in Gwei = 1e-1 ether)
- Decentralized application - implemented using smart contracts
- (frontend <--> Smart contracts) (Smart contracts deployed on the ethereum network using tools like foundry, hardhat etc.) (Wallets for sending/recieving transactions)
- mainnet vs testnet (Ethereum mainnet and testnets) (EVM mainnets and testnets)
- ethereum vs EVM - many public and enterprise networks use EVM
- Digital wallets - metamask and more
