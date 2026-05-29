# Simple Polymarket Bid Follower

>If you want open source, contact to [S.E.I](https://t.me/@sei_dev)

A high-performance Rust bot that:
1. Discovers the active 15-minute BTC market.
2. Listens to WebSocket price updates.
3. Automatically places limit orders to matching the **Best Bid** on both UP and DOWN outcomes.
4. Moves orders instantly when the best bid changes.

## Prerequisites

- Rust (latest stable)
- Polygon (MATIC) Private Key with some MATIC for gas (though Poly uses meta-tx so usually gasless, but good to have).
- Polymarket API Credentials (CLOB API Key).

## Setup for Live Trading

1. **Get API Keys**:
   - Go to [Polymarket.com](https://polymarket.com).
   - Log in and go to Settings > API Keys.
   - Create a new API Key (you will get Key, Secret, Passphrase).
   - **Important**: You also need your **Proxy Wallet Address** (Funder). You can find this in the API settings or by checking your profile. It is DIFFERENT from your EOA (MetaMask) address.

2. **Wait, Polymarket uses Proxy Wallets?**:
   - Yes. Your "Polymarket Funder" address is the proxy wallet.
   - Your "Polygon Private Key" is the key for your EOA (MetaMask) that owns the proxy.

3. **Create `.env` File**:
   Create a `.env` file in this directory with the following:

   ```bash
   # Set to true to use REAL MONEY
   LIVE_MODE=true

   # Coin to trade (default btc)
   COIN=btc

   # Your Polygon Private Key (starts with 0x...)
   POLYGON_PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

   # Your Polymarket Proxy Wallet Address (Start with 0x...)
   POLYMARKET_FUNDER=0xYOUR_PROXY_WALLET_ADDRESS

   # API Credentials
   CLOB_API_KEY=your_api_key_uuid
   CLOB_API_SECRET=your_api_secret_base64
   CLOB_API_PASSPHRASE=your_passphrase
   ```

4. **Run the Bot**:
   ```bash
   cargo run --release
   ```

## How it Works

- **Startup**: It finds the current BTC 15m market active now.
- **Cleanup**: It cancels ALL your existing orders for that market to start fresh.
- **Loop**:
  - It listens for price updates via WebSocket.
  - If the Best Bid price changes, it:
    1. Cancels your old order.
    2. Places a new BUY order at the new Best Bid price.
  - Size is fixed at **5 contracts**.
  - It does this for both UP and DOWN tokens independently.

## Safety

- **Ctrl+C**: If you press Ctrl+C, the bot attempts to CANCEL ALL orders before exiting.
- **Dry Run**: If `LIVE_MODE` is not set or false, it runs in simulation mode (logs only).

## Verification

To verify it is working:
1. Run in Dry Run first (`LIVE_MODE=false`).
2. Watch the logs. You should see "New Best Bid: 0.XX. Placing initial order...".
3. Check Polymarket UI to see if the prices match what the bot is seeing.
https://polymarket.com/
