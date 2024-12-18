## Hardhat Overview and Usage Guide

This guide provides a concise introduction to Hardhat's structure and basic functionality. For more comprehensive documentation and tutorials, please refer to the official Hardhat resources:

[Hardhat Documentation](https://hardhat.org/docs)

[Hardhat Tutorial](https://hardhat.org/tutorial)

[Hardhat Ignition](https://hardhat.org/ignition/docs/getting-started#overview)

---

### Repository Structure

When you create a new repository using the espace-hardhat-template, the following folder structure is provided:

```
.
├── contracts
│   └── Lock.sol
├── hardhat.config.ts
├── ignition
│   └── modules
│       └── Lock.ts
├── scripts
└── test
    └── Lock.ts
```
Here's what each folder or file is for:

**contracts**: Contains [Solidity](https://soliditylang.org/) contracts. Your project logic is written here.

**hardhat.config.ts**: The main configuration file for Hardhat, specifying available networks and other required settings.

**ignition**: Holds deployment logic for your contracts.

**scripts**: For additional scripts. Historically used for deployment logic, now mainly supports other tasks.

**test**: Contains tests for your contracts.

---

## Steps to Deploy a Contract
This guide demonstrates how to deploy the provided Lock.sol contract.

### Prerequisite: Install Dependencies
Ensure all dependencies are installed by running:

```bash
npm install
```

---

### 1. Test the Code
Run all tests in the test folder against the in-process instance of Hardhat Network with this command:

```bash
hh test
```

A successful output should look like this:

```
Downloading compiler 0.8.28
Compiled 1 Solidity file successfully (evm target: paris).


  Lock
    Deployment
      ✔ Should set the right unlockTime (698ms)
      ✔ Should set the right owner
      ✔ Should receive and store the funds to lock
      ✔ Should fail if the unlockTime is not in the future
    Withdrawals
      Validations
        ✔ Should revert with the right error if called too soon
        ✔ Should revert with the right error if called from another account
        ✔ Shouldn't fail if the unlockTime has arrived and the owner calls it
      Events
        ✔ Should emit an event on withdrawals


  8 passing (734ms)
```
If all tests pass, proceed to the next step.

---

### 2. Configure Your Wallet
>⚠️ Warning: The default mnemonic is publicly known. Do not use it on public networks. Any funds transferred using this mnemonic will be at risk of being stolen. Use it only for local testing and development purposes.

Before deploying to public networks, ensure your wallet is configured and has sufficient CFX for deployment.

Add a new wallet with:

```bash
devkit wallet add
```

This launches an interactive interface for generating or entering a mnemonic passphrase. After creating a wallet, activate it with:

```bash
devkit wallet select
```

The wallet configuration is persistent, so this step is only required when adding or changing wallets.

For more wallet commands, run:

```bash
devkit wallet -h
```
Or refer to the [Devkit CLI Wiki](https://github.com/cfxdevkit/deno-cli/wiki).

---

### 3. Start the Conflux Node
The Conflux blockchain has two partitions:

Core Space: The native partition.
ESpace: An EVM-compatible partition, used in this guide.
To start the Conflux node, use:

```bash
hh node
```

After a few seconds, you should see output similar to this:

```
√ Node started successfully!
⠦ 12/18/2024, 9:21:52 PM | Core Block: 33 | Espace Block: 29 | Default Keystore | [f]: Faucet [q]: Quit
```

The block count will increment as the node processes blocks. You can leave this terminal open and use a new terminal to continue.

---

### 4. Deploy Your Contract
To deploy the contract with Ignition, run:

```bash
hh ignition deploy ignition/modules/Lock.ts
```

If run against the default Hardhat Network, the deployment will perform a dry-run without persistence:

```
You are running Hardhat Ignition against an in-process instance of Hardhat Network.
This will execute the deployment, but the results will be lost.
You can use --network <network-name> to deploy to a different network.
To deploy to a specific network, use the --network parameter:
```

To deploy to a specific network, use the --network parameter:

```bash
hh ignition deploy ignition/modules/Lock.ts --network confluxESpaceLocal
```

Example output:

```
✔ Confirm deploy to network confluxESpaceLocal (2030)? … yes
Hardhat Ignition 🚀

Deploying [ LockModule ]

Batch #1
  Executed LockModule#Lock

[ LockModule ] successfully deployed 🚀

Deployed Addresses

LockModule#Lock - 0x5FbDB2315678afecb367f032d93F642f64180aa3
```

The contract address (e.g., 0x5FbDB2315678afecb367f032d93F642f64180aa3) can be used in your frontend or client applications.

To deploy to other networks like testnet (confluxESpaceTestnet) or mainnet (confluxESpace), follow the same steps, ensuring you have sufficient funds:


```bash
hh balance --network confluxESpaceTestnet
```

----

With these steps, you’re now ready to test and deploy smart contracts on Conflux ESpace!