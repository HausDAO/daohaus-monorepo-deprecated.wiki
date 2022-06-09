# Vaults

There will be 2 types of vaults available for v3 DAOs.

# Main treasury
- Safe created at summoning
- No signers
- Baal as the module
- All assets are rage quitable

## SDK implications
- SDK and any idexers we make will rely heavily on the [gnosis safe api](https://safe-transaction.gnosis.io/)
- Limited to [these networks](https://docs.gnosis-safe.io/backend/available-services)

# Extra vaults
- add and existing safe or create anew one
- baal as the module
- could have extra signers
- assets are not ragequitable

More notes on implementation:
https://hackmd.io/1WnlklNhTxWMiQJo7GfhFQ