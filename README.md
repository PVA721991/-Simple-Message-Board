# Simple-Message-Board
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MessageBoard {
    struct Message {
        address sender;
        string content;
        uint256 timestamp;
    }

    Message[] public messages;

    function postMessage(string memory content) public {
        messages.push(Message(msg.sender, content, block.timestamp));
    }

    function getMessageCount() public view returns (uint256) {
        return messages.length;
    }

    function getMessage(uint256 index) public view returns (address, string memory, uint256) {
        Message memory m = messages[index];
        return (m.sender, m.content, m.timestamp);
    }
}
