# Devkit

A full stack Web3 development boilerplate with client, server, and smart contract setup.

---

## Tech Stack Overview

### Client
- Vite with React 19  
- Tailwind CSS configured with shadcn/ui  
- Path aliases configured (`@/components`, `@/lib`, etc.)  
- Example `Button` component included  
- ESLint configured  

### Server
- Express 5  
- Nodemon for development  
- Basic hello world endpoint on port 3000  

### Contracts
- Hardhat 2.27  
- Hardhat Toolbox included  
- Solidity 0.8.28 with optimizer enabled  
- Configured for localhost and Sepolia networks  
- Example Lock contract included  
- Deploy script included  

---

## Getting Started

### Client
```sh
cd client
npm install
npm run dev
```

### Server
```sh
cd server
npm install
npm start
```

### Contracts
```sh
cd contracts
npm install
npx hardhat compile
npx hardhat test
```

---

## If you want to use this

Clone the repository.

Remove the `.git` folder (it may be hidden on Windows).

Then run:

```sh
git init
git remote add origin <your-repo-url>
```
and yeah do your thing!