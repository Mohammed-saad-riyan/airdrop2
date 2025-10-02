This is my Rust prerequisites project for the Turbin3 Builders Cohort. It covers basic Solana blockchain operations and interactions on devnet.
i have created the following functions
1. keygen() - to create new solana wallet and display public key
2. base58_to_wallet() - convert base58 to json wallet format
3. wallet_to_base58() - json wallet format to base58
4. claim_airdrop() - request 2 sol from devnet faucet
5. transfer_sol() - Transfers all balance from dev wallet to Turbin3 wallet 
6. enroll() -  Submits on-chain proof to the Turbin3 program, a proof that i completed the pre-requisites