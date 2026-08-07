#  Restaurant Ingredient Tracker DApp

##  Description

This project is a decentralized application (DApp) that records ingredient purchases from suppliers using blockchain technology. It ensures secure, transparent, and tamper-proof storage of supplier and purchase data.



##  Features

* Add supplier details
* Record ingredient purchases
* Retrieve supplier and purchase data from blockchain
* MetaMask-based transaction authentication


##  Technologies Used

* **Solidity** – Smart contract development
* **Truffle** – Contract compilation & deployment
* **Ganache** – Local Ethereum blockchain
* **Web3.js** – Interaction between frontend & blockchain
* **MetaMask** – Wallet for signing transactions
* **HTML, CSS, JavaScript** – Frontend



##  Project Structure

```
restaurant-ingredient-dapp/
│
├── contracts/              # Solidity smart contracts
├── migrations/             # Deployment scripts
├── build/contracts/        # Compiled contract files
├── src/
│   ├── index.html         # Frontend UI
│   ├── app.js             # Web3 interaction logic
│   └── style.css          # Styling
├── truffle-config.js
└── README.md
```


##  Setup & Installation

### 1. Clone the Repository

```
git clone https://github.com/your-username/restaurant-ingredient-dapp.git
cd restaurant-ingredient-dapp
```


### 2. Install Dependencies

```
npm install
```



### 3. Start Ganache

* Open Ganache GUI
* RPC URL: `http://127.0.0.1:7545`
* Network ID: `5777`



### 4. Deploy Smart Contract

```
truffle migrate --reset
```

Copy the deployed **contract address**


### 5. Configure MetaMask

* Add custom network:

  * RPC URL: `http://127.0.0.1:7545`
  * Chain ID: `1337`
* Import account using Ganache private key
* Ensure balance (~100 ETH)


### 6. Update Contract Address

In `src/app.js`, update:

```js
const contractAddress = "YOUR_DEPLOYED_ADDRESS";
```



### 7. Run the Application

Open in browser:

```
http://127.0.0.1:5500/src/index.html
```



##  How It Works

1. User enters supplier or purchase details
2. Web3.js sends request to MetaMask
3. MetaMask asks for transaction confirmation
4. Transaction is stored in Ganache blockchain
5. Data is fetched and displayed in UI



##  Important Notes

* Restarting Ganache will reset all data
* You must redeploy the contract after restart
* Always update contract address after deployment



##  Author

**Rachabattuni Sai Sindhu**
MCA Student

**Reddy Akkamma Chandana**
MCA Student 




##  License

This project is developed for academic purposes.
