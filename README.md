# ZERACH Token ▲

**ERC-20 implementation of the ZERACH token ▲ — simple, secure, and standard-compliant.**

---

## Overview
This repository contains a lightweight implementation of the ERC-20 token standard in Solidity.  
It includes the **ZERACH Token**, which uses the symbol ▲.

The contract is designed for learning and experimentation, providing all the core ERC-20 functions:
- Minting (restricted to owner)
- Transfer
- Approval & allowance
- TransferFrom

---

## Token Details
- **Name:** ZERACH  
- **Symbol:** ▲ (branding, consider ASCII fallback `ZERA`)  
- **Decimals:** 18  
- **Standard:** ERC-20  

---

## Contract
`src/ZerachToken.sol`:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract ZerachToken {
    string public name = "ZERACH";
    string public symbol = "▲";
    uint8 public decimals = 18;

    uint256 public totalSupply;
    address public owner;

    mapping(address => uint256) public balanceOf;
    mapping(address => mapping(address => uint256)) public allowance;

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);

    constructor() {
        owner = msg.sender;
    }

    function mint(address to, uint256 amount) public {
        require(msg.sender == owner, "only owner can mint");
        require(to != address(0), "cannot mint to zero address");

        totalSupply += amount;
        balanceOf[to] += amount;
        emit Transfer(address(0), to, amount);
    }

    function transfer(address to, uint256 amount) public returns (bool) {
        _transfer(msg.sender, to, amount);
        return true;
    }

    function approve(address spender, uint256 amount) public returns (bool) {
        allowance[msg.sender][spender] = amount;
        emit Approval(msg.sender, spender, amount);
        return true;
    }

    function transferFrom(address from, address to, uint256 amount) public returns (bool) {
        require(allowance[from][msg.sender] >= amount, "allowance exceeded");
        allowance[from][msg.sender] -= amount;
        _transfer(from, to, amount);
        return true;
    }

    function _transfer(address from, address to, uint256 amount) internal {
        require(to != address(0), "cannot send to zero address");
        require(balanceOf[from] >= amount, "insufficient balance");

        balanceOf[from] -= amount;
        balanceOf[to] += amount;
        emit Transfer(from, to, amount);
    }
}
```

---

## Project Structure
```
zerach-token/
├─ src/
│  └─ ZerachToken.sol
├─ test/
│  └─ ZerachToken.t.sol
├─ foundry.toml
└─ README.md
```

---

## Quickstart

### Install Foundry
Follow [Foundry installation guide](https://book.getfoundry.sh/getting-started/installation).

### Build
```bash
forge build
```

### Test
```bash
forge test -vvv
```

---

## Example Usage

- **Mint tokens** (owner only):
```solidity
token.mint(0xAbC..., 1000 ether);
```

- **Transfer tokens**:
```solidity
token.transfer(0xDef..., 100 ether);
```

- **Approve spender**:
```solidity
token.approve(0xSpender, 500 ether);
```

- **Transfer on behalf of another account**:
```solidity
token.transferFrom(0xAbC..., 0xDef..., 50 ether);
```

---

## License
MIT © ZERACH contributors
