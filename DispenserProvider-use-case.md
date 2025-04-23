# Mainnet Example
 This document provides a full overview of the token distribution and refund process on the **COTI** and **BNB** chains. It includes contract addresses, transaction links, interface previews and back-end side.

## 🎯 Token for Distribution

This is the **ERC20 token** distributed to participants based on allocation criteria for the **IDO**.

* **Token address**: 0x0F5606B008Ac9f510c7936c49cDB7E28ea8C619F
* **Coti Scanner:** **[View on COTI Scan](https://mainnet.cotiscan.io/address/0x0F5606B008Ac9f510c7936c49cDB7E28ea8C619F)**

## 🪙 Participation Token  
A **synthetic USD** token issued on the **BNB Chain**, used for participating in **IDOs** and processing refunds with USD-equivalent value.

* **Token address:** 0xf3c5ab07ab706f2d47a1f39a04c80c8d71a0ab31
* **BNB Scanner:** **[View on BscScan](https://bscscan.com/address/0xf3c5ab07ab706f2d47a1f39a04c80c8d71a0ab31)**

> **[`InvestProvider`](https://github.com/The-Poolz/LockDealNFT.InvestProvider)** is a smart contract required for creating new **IDO pools**. It enables the setup and management of investment pools within the **Poolz ecosystem**.


## 🏦 Vault Creation

**Vaults** are deployed to securely hold and manage tokens for distribution and refund operations.

* **COTI Vault Creation Tx:** **[View on COTI Scan](https://mainnet.cotiscan.io/tx/0x212fd3e51784834893a434ccce36ddcf87902765384b99c3d6cc83d7beda2073)**
* **Refund Vault Creation Tx:** **[View on BscScan](https://bscscan.com/tx/0x8d9c592f944346dbd70edfa48ac8aad9dd15bf63e91198ccf9bf37e3f1e62dd5)**

## 🔄DispenserProvider pool creation
Token pools are created and tokens are locked for distribution according conditions.
* **Coti Dispenser Pool:** **[View on COTI Scan](https://mainnet.cotiscan.io/tx/0x477c65db01857c48b9f3f012643c4856033023021ea29570d4bf4b1565f8deb9)**
* **BNB Refund Dispenser Pool:** **[View on BscScan](https://bscscan.com/tx/0xfa58f41656511e073089cea17e506c604e263657bb2d12d390b96da9a1803b18)**

## 🖥️ User Interface
A dedicated front-end interface was deployed to allow users to interact with the distribution and refund system. The **UI** provides real-time updates and transaction confirmations.

![image](https://github.com/user-attachments/assets/1400467f-d7e5-49fc-bdf4-6300a7071f36)

## 💼 Withdraw Example
A sample transaction showing a withdrawal from the pool:

* **dispenseLock call:** **[View on COTI Scan](https://mainnet.cotiscan.io/tx/0xdff6426ad894a7059e248a7ae26ce1c9ba9882f4722d207a7de00987fcb29b61)**

This demonstrates the secure retrieval of funds from the distribution system when conditions are met.

## 🔁 Refund transaction
An example transaction where a user calls dispenseLock to claim a refund via the BNB DispenserProvider pool.
* **dispenseLock call:**  **[View on BscScan](https://bscscan.com/tx/0xb2bf538d2afa573635412315aa7fd6ca9b0f868871e8be5cd9dbb18da6a7f4cd)**

This transaction ensures secure and verifiable disbursement of the refund amount to the eligible user.

## Back-End Side

Layer for the Lock-Deal-NFT system within the Poolz ecosystem. It manages off-chain data to support secure and efficient token distribution across multiple EVM-compatible networks. One of the key changes is the ability to make a refund at a time convenient for the users.

JSON examples of data which storage in the database:
```json
{
   "Assets":[
      {
         "ChainId":56,
         "PoolId":68796,
         "Dispensers":[
            {
               "IsTaken":false,
               "RefundFinishTime":1745496000,
               "Builders":[
                  {
                     "ProviderAddress":"0x09B158Df31Ec4eDf2dcD2c1dBDa60b69DAd01347",
                     "WeiAmount":"10000000000000000000"
                  }
               ],
               "UserAddress":"0x"
            }
         ]
      },
      {
         "ChainId":2632500,
         "PoolId":1,
         "Dispensers":[
            {
               "IsTaken":false,
               "RefundFinishTime":1745496000,
               "Builders":[
                  {
                     "ProviderAddress":"0x756CD0834C2610f583B8324934A0269E3fef6f72",
                     "WeiAmount":"50000000000000000000",
                     "StartTime":1745323200
                  }
               ],
               "UserAddress":"0x"
            }
         ]
      }
   ]
}
```

**Links:**
- Open source code of back-end side [DispenserProvider.BackEnd](https://github.com/The-Poolz/DispenserProvider.BackEnd).
- Open source code of database side [DispenserProvider.DataBase](https://github.com/The-Poolz/DispenserProvider.DataBase).