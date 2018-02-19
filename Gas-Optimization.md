# Gas Optimization Techniques

To minimalizes gas usage on the public Ethereum network we will try to use as much of these optimization techniques as possible to keep the cost low for us and for users.

## Structs

Structs can be used to store data more efficient then when storing them separately.
Elements which are less then 32 bytes are packed into storage as best as they fit. Packed meaning that the data type is stored with the element itself. Every element will at least take up one slot.

```solidity
// 6 elements packed into 5 32 byte slots
struct User {
    uint40 time; // cast to 5 bytes - packed with user
    address user; // 20 bytes - packed with time
    address myAddress; // 20 bytes - unpacked, one slot
    address owner; // 20 bytes - unpacked, one slot

    // Strings are 32byte minimum to store length
    string message; // 32 bytes minimum to store length
    string response; // 32 bytes minimum to store length
}
```

As you can see, the three addresses are not all packed. Meaning that only for the first address the data type is stored and the others is just the address. This saves storage space and gas when the state of the contract is changed.

So a best practice for structs is to pack the same types of variables together to minimalize gas usage.