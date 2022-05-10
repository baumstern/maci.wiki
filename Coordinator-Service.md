## What is coordinator service?

Coordinator service uses GitHub Actions to generate proofs for your MACI deployment.

### Default zkeys

Currently, it uses parameter of `10-2-1-2` with following upperbound:

| Parameter | Value | Description |
|-----------|-------| ----------- |
| State tree depth | 10 | Allows 9,765,625 signups. | 
| Message tree depth | 2 | Allows 25 votes or key-change messages. | 
| Message batch tree depth | 1 |  Allows 5 messages to be processed per batch. |
| Vote option tree depth | 2 | Allows 25 vote options. |

### Supported network

* Arbitrum test network

## How to use coordinator service

### Pre-requisite
You have to know
* A private key of EOA which used to deploy your MACI contract
* A private key of coordinator which used to deploy yor poll contract
* An API key of Alchemy Arbitrum-Rinkeby JSON-RPC endpoint


### Generate a proofs using coordinator service

#### 1. Fork the repo

Fork this repository to set your own coordinator service.

#### 2. Set GitHub Action Secret

Create a secrets to protect sensitive data. (See: https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)

* `ETH_SK`
* `COORDINATOR_PRIVATE_KEY`
* `ALCHEMY_ARBITRUM_RINKEBY_API_KEY`


#### 3. Write a config to generate proofs

This step will configure coordinator service. Edit the [`trigger.toml`](https://github.com/gurrpi/maci/blob/caas/input/trigger.toml) file under `input/` directory to have your MACI contract address and `poll id`. Then push your change to GitHub to trigger coordinator service to generate proofs regarding to your submitted config.

#### 4. Retrieve generated proof
<img width="1000" alt="Screen Shot 2022-05-10 at 16 54 55" src="https://user-images.githubusercontent.com/1610146/167578198-ae6e7e5f-4216-4311-8cf6-6495cf3bbb74.png">

Check your GitHub Actions run according to your push. You can find the `proofs.tar` file that contains `tally.json` file and proofs files.

## See Also

* [Create an Ethereum API Key with Alchemy](https://www.youtube.com/watch?v=tfggWxfG9o0)