## What is a coordinator service?

Since generating MACI proof is a lots of resource(i.e. computing power, time) consuming job, coordinator service is here to ease the burden of doing such a job. All you need to generate proof is providing on-going MACI information to this service and trigger it by push the `.toml` file to GitHub.

### Supported network

* Arbitrum test network

### Supported zkeys

| | State tree depth | Message tree depth | Message batch tree depth | Vote option tree depth |
| --- | --- | --- | --- | ---- |
| Set 1 | 10 | 2 | 1 | 2 | 
| Set 2 | 10 | 3 | 1 | 2 | 

See [this](https://appliedzkp.github.io/maci/circuits.html) for more information about circuit.


## How to use coordinator service

### Generate a proofs using coordinator service

#### 1. Fork the repo

Fork this repository to set your own coordinator service.

#### 2. Set GitHub Action Secret

Create a secrets to protect a sensitive data (See: https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository).

* `ETH_SK`: A private key of EOA which used to deploy your MACI contract
* `COORDINATOR_PRIVATE_KEY`: A private key of coordinator which used to deploy your poll contract
* `ALCHEMY_ARBITRUM_RINKEBY_API_KEY`: An API key of Alchemy Arbitrum-Rinkeby JSON-RPC endpoint


#### 3. Write a config to generate proofs

This step will configure coordinator service. Edit the [`trigger.toml`](https://github.com/gurrpi/maci/blob/caas/input/trigger.toml) file under `input/` directory to have your MACI contract address, `poll_processor_and_tallyer_address` and `poll id`. Then push your change to GitHub to trigger coordinator service to generate proofs regarding to your submitted config.

#### 4. Retrieve generated proof
<img width="1000" alt="Screen Shot 2022-05-10 at 16 54 55" src="https://user-images.githubusercontent.com/1610146/167578198-ae6e7e5f-4216-4311-8cf6-6495cf3bbb74.png">

Check your GitHub Actions run according to your push. You can find the `proofs.tar` file that contains `tally.json` file and proofs files.

### Submit a generated proof to network

You can run `proveOnchain` command locally by using a generated proof from above steps.

#### 1. Install MACI CLI
```
git clone https://github.com/gurrpi/maci
cd maci
git checkout caas

git clone https://github.com/appliedzkp/maci
cd maci
git checkout a069145cc339c92689c3c2793c70b1b93f208572

cd ..
npm install
npm run prepare:proveOnchain
```

#### 2. Place a proof files

Make sure the proof files generated from above step to reside in `maci/maci/cli/proofs` directory

#### 3. Submit a proof

Before running a submit command, you should provide a variables to submit a proof. `ETH_PRIVATE_KEY` should be what used to create MACI contract. You can get a `ALCHEMY_ARBITRUM_RINKEBY_API_KEY` from [here](https://dashboard.alchemyapi.io).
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