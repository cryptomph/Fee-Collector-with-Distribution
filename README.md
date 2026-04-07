# Fee-Collector-with-Distribution
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract FeeCollector is Ownable {
    mapping(address => uint256) public shares;
    address[] public recipients;

    event FeesDistributed(uint256 total);

    constructor() Ownable(msg.sender) {}

    function addRecipient(address recipient, uint256 share) external onlyOwner {
        shares[recipient] = share;
        recipients.push(recipient);
    }

    function distribute() external onlyOwner {
        uint256 balance = address(this).balance;
        uint256 totalShares = 0;
        for (uint i = 0; i < recipients.length; i++) {
            totalShares += shares[recipients[i]];
        }

        for (uint i = 0; i < recipients.length; i++) {
            uint256 amount = (balance * shares[recipients[i]]) / totalShares;
            payable(recipients[i]).transfer(amount);
        }

        emit FeesDistributed(balance);
    }

    receive() external payable {}
}
