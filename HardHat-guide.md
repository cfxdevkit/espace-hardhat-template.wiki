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

This launches an interactive interface for generating or entering a mnemonic passphrase. After creating a wallet, activate it following the instructions on the screen.

The wallet configuration is persistent, so this step is only required when adding or changing wallets.

To select a different wallet, run:

```bash
devkit wallet select
```

For more wallet commands, run:

```bash
devkit wallet -h
```
Or refer to the [Devkit CLI Wiki](https://github.com/cfxdevkit/deno-cli/wiki).

>**Important**: After changing the wallet using `devkit wallet select`, you need to update the Hardhat environment variables to use the new mnemonic. Run the following command:
>```bash
>hardhat-var-update
>```
>This updates the `HARDHAT_VAR_DEPLOYER_MNEMONIC` environment variable with the currently selected wallet's mnemonic. Without running this command, you would need to open a new terminal for the changes to take effect.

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

>**Important**: In case of deployer change or redeployment, ignition will detect incongruences in the deploy, to force the redeploy, use the `--reset` flag, be careful with this flag as it will force the redeploy and the initial deploy will be lost:

```bash
hh ignition deploy ignition/modules/Lock.ts --network confluxESpaceLocal --reset
```


To deploy to other networks like testnet (confluxESpaceTestnet) or mainnet (confluxESpace), follow the same steps, ensuring you have sufficient funds:


```bash
hh balance --network confluxESpaceTestnet
```

### 5. Testing Contract ABI and Interactions
After deploying your contract, you can test its ABI and interact with its methods using the `test-abi` task. This task allows you to:
- View all available methods in the contract
- See method signatures and their mutability
- Automatically call view methods to check current values

Use the following command syntax:

```bash
hh test-abi --artifact NAME --address 0xADDRESS --network NETWORK
```

Where:
- `NAME`: The name of your contract artifact (e.g., "Lock")
- `0xADDRESS`: The deployed contract address
- `NETWORK`: The network where the contract is deployed (e.g., confluxESpaceLocal, confluxESpaceTestnet)

Example usage:
```bash
hh test-abi --artifact Lock --address 0x5FbDB2315678afecb367f032d93F642f64180aa3 --network confluxESpaceLocal
```

This will display:
- All available methods in the contract
- Input and output types for each method
- Method mutability (view, pure, payable, etc.)
- Current values for view methods (automatically called)

This task is particularly useful for:
- Verifying contract deployment
- Debugging contract interactions
- Checking current contract state
- Understanding available contract functionality

----

With these steps, you're now ready to test and deploy smart contracts on Conflux ESpace!