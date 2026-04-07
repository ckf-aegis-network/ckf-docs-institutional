## elliptic dependency (ethers v5)

- Source: ethers@5.8.0 → @ethersproject/signing-key → elliptic@6.6.1
- Context: Node.js only (no browser, no user-supplied signing)
- Exposure: internal cryptographic operations only
- Mitigation: controlled inputs, no arbitrary message signing
- Decision: accepted risk (Aegis++++), ethers v6 migration deferred
