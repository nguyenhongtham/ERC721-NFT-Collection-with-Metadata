# ERC721-NFT-Collection-with-Metadata
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract BaseNFT is ERC721, Ownable {
    uint256 public tokenCounter;
    string public baseURI;

    constructor() ERC721("BaseNFT Collection", "BNFT") Ownable(msg.sender) {}

    function mintNFT(address recipient, string memory uri) public onlyOwner {
        tokenCounter++;
        _safeMint(recipient, tokenCounter);
        // You can set tokenURI here if needed
    }

    function setBaseURI(string memory _baseURI) public onlyOwner {
        baseURI = _baseURI;
    }
}
