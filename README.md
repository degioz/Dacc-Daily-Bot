# Dacc Daily Bot 🤖

Automated daily bot for [Dacc](https://inception.dachain.io), built by **DEGIO**.

Runs every 24 hours — performs wallet login, faucet claim, and crate opening automatically.

---

> 💰 **This is a Paid Bot — Price: $1**
>
> To purchase, contact: [@degiozz](https://t.me/degiozz) on Telegram

---

## Features

- ✅ Daily faucet claim automation
- ✅ Daily login streak automation
- ✅ Crate opening automation (up to 5x/day)
- ✅ Auto rechecking crate open
- ✅ Multi-wallet support
- ✅ Optional proxy support
- ✅ Loops every 24 hours automatically

---

## Requirements

- Python 3.8+
- pip packages (see `requirements.txt`)

---

## Installation

**1. Download & Extract zip**

Download the zip file and extract it. You will get these files:

```
bot.py
keys.txt
proxy.txt         (optional)
requirements.txt
```

**2. Connect to VPS via Termius**

Open Termius and SSH into your VPS.

**3. Install Python & Screen**

```bash
sudo apt update
sudo apt install python3 python3-pip screen -y
```

**4. Create a Screen session**

```bash
screen -S dacc
```

**5. Create a folder & enter it**

```bash
mkdir dacc-bot
cd dacc-bot
```

**6. Upload files via SFTP**

Open Termius SFTP, navigate to `/root/dacc-bot/` and upload all extracted files.

**7. Check files are uploaded**

```bash
ls -la
```

**8. Create virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**9. Install dependencies**

```bash
pip install -r requirements.txt
```

---

## Configuration

### 1. `keys.txt` — Private Keys (required)

One Ethereum private key per line:

```
0xYOUR_PRIVATE_KEY_1
0xYOUR_PRIVATE_KEY_2
```

> ⚠️ **Never share your private keys or commit `keys.txt` to GitHub.** It is already in `.gitignore`.

### 2. `proxy.txt` — Proxies (optional)

One proxy per line:

```
http://user:pass@host:port
socks5://user:pass@host:port
ip:port
```

Leave the file empty or omit it entirely to run without proxies.

---

## Usage

```bash
python3 bot.py  or  python bot.py
```

The bot will:
1. Run immediately on start
2. Repeat every 24 hours automatically

---

## Running in Background

**Linux/macOS (screen):**
```bash
screen -S dacc
python3 bot.py
# Detach: Ctrl+A then D
# Reattach: screen -r dacc
```

**Linux (nohup):**
```bash
nohup python3 bot.py > bot.log 2>&1 &
```

---

## File Structure

```
dacc-daily-bot/
├── bot.py               # Main bot script
├── keys.txt             # Private keys (not committed)
├── proxy.txt            # Proxies (not committed, optional)
├── keys.example.txt     # Sample keys format
├── proxy.example.txt    # Sample proxy format
├── requirements.txt
└── README.md
```

---

## Disclaimer

This bot is for educational purposes only. Use at your own risk. The author is not responsible for any loss of funds or account bans. Always keep your private keys safe.

---

## License

MIT License
