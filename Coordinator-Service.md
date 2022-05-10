## What is coordinator service?


## How to use coordinator service

Step 1: Fork the repo
Fork this repository to set your own coordinator service.

Step 2: Set GitHub Action Secret
Create a secrets to protect sensitive data. (See: https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)

TODO: make table (key, description)
* `ETH_SK`
* `COORDINATOR_PRIVATE_KEY`
* `ALCHEMY_ARBITRUM_RINKEBY_API_KEY`


Step 3. Write a config to generate proofs

This step will configure coordinator service. Edit the `trigger.toml` file under `input/` directory to have your MACI contract address and `poll id`. Then push your change to GitHub to trigger coordinator service to generate proofs regarding to your submitted config.



## See Also