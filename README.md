# PanCred

PanCred is a Web3 microfinance prototype that connects borrower and lender workflows. The application combines wallet onboarding, liveness checks, trust scoring, and smart contracts for lending on the Ethereum Sepolia test network.

**[Open the testnet application](https://www.pancred.space/)**

## Project structure

| Component | Responsibilities |
| --- | --- |
| [Frontend](frontend/) | React and Vite application for onboarding, profile, borrowing, and lending |
| [Backend](backend/) | Express API with MongoDB, Redis, and services for matching and trust scoring |
| [Smart contracts](blockchain/) | Solidity contracts, Hardhat scripts, and tests for loan agreements and identity |
| [Deployment workflow](.github/workflows/deploy.yml) | AWS deployment configuration |

## Run locally

Use Node.js 20, npm, MongoDB, and Redis. From the repository root, install and start the backend in one terminal.

~~~bash
cd backend
npm ci
~~~

Add a `backend/.env` with `MONGO_URI`, `REDIS_URL`, and the integration settings for the features you’re using. Configure a testnet RPC and a dedicated development wallet for blockchain workflows. Start the API with `npm run dev`.

In a second terminal, start the frontend.

~~~bash
cd frontend
npm ci
npm run dev
~~~

Open the local URL printed by Vite. To run the contract tests from a separate terminal:

~~~bash
cd blockchain
npm ci
npx hardhat test
~~~

## License

[MIT](LICENSE)
