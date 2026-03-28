# StoreString
Deploy a contract on Base StoreString
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract StoreString {
    string public text;

    function set(string memory _t) public {
        text = _t;
    }
}
