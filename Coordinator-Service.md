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

### Submit a generated proof to network

You can run `proveOnchain` command by using a generated proof from above steps.

#### 1. Install MACI CLI
```
git clone https://github.com/gurrpi/maci
cd maci
git checkout caas

npm install
npm run prepare:proveOnchain
```

#### 2. Submit a proof

You should provide a variables to submit a proof. `ETH_PRIVATE_KEY` should be what used to create MACI contract. You can get a `ALCHEMY_ARBITRUM_RINKEBY_API_KEY` from [here](https://dashboard.alchemyapi.io).
```
ETH_PRIVATE_KEY=<YOUR_PRIVATE_KEY> ALCHEMY_ARBITRUM_RINKEBY_API_KEY=<YOUR_API_KEY> npm run proveOnchain
```

The output should looks like following logs:
```
Submitting proofs of message processing...
Transaction hash: 0x4d31df6bc6a81c593089030bf751753fe49713bf1fc9e4296f7ecf6c9172d9f1
Progress: 1 / 1
All message processing proofs have been submitted.

Submitting proofs of vote tallying...
Progress: 1 / 1
Transaction hash: 0x1c5990f85354255c40b77bf856f9c1cf64517fbae3057349574a32cb25cca49e
All vote tallying proofs have been submitted.

OK
```

## See Also

* [Create an Ethereum API Key with Alchemy](https://www.youtube.com/watch?v=tfggWxfG9o0)