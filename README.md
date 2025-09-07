Event Organization Smart Contract

This project is a Solidity smart contract for creating and managing events on the Ethereum blockchain.

#Features

1- Create events with a name, date, ticket price, and ticket count
2- Buy tickets by paying the exact price in Ether
3- Automatically update remaining ticket count
4- Transfer tickets to another wallet
5- Public mappings to check events and ticket ownership

# Tech Stack

Language: Solidity   
IDE: Remix IDE  
Network: Sepolia Testnet  

# Usage

1. Deploy the contract in Remix IDE using Sepolia network.
2. Call createEvent() with event details.
3. Buy tickets by calling buyTicket() and sending Ether equal to price × quantity.
4. Transfer tickets with transferTicket() to any valid address.

#Example

Create an event  
createEvent("Music Concert", 1736200000, 1000000000000000, 10)

Buy 2 tickets  
buyTicket(0, 2)

Transfer 1 ticket to another address  
transferTicket(0, 1, "0xReceiverAddress")

# Author

Created by [Your Name] for learning Solidity and smart contract development on Sepolia Testnet.
