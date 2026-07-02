// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract QuaitumToken is ERC20 {
    constructor() ERC20("Quaitum token", "QTM") {
        // Mint 200 million tokens to the deployer address
        _mint(msg.sender, 200000000 * 10 ** decimals());
    }
}
