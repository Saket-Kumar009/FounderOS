# FounderOS on Windows

This runs the FounderOS web app and the Brain on a Windows 10 or 11 PC. They run inside WSL, Microsoft's built-in Linux, and you open them in your normal Windows browser. The Mac desktop app, the `workspace/` app, Content Lab's own service and Canopy aren't part of this setup.

**Tested on** Ubuntu 24.04 in a Linux container, as a new user, on 2026-12-30. The Windows side (steps 1 and 6) hasn't been tested on a real PC.

**You need** an Intel or AMD PC with 16 GB of memory and about 15 GB of free disk. Steps 2 to 4 download and compile a lot, so allow time for them.

Copy one block at a time, paste it into the window named in the step, and wait for it to finish before the next one.

## 1. Install Ubuntu

Open **PowerShell as administrator** (Start, type `powershell`, right-click, Run as administrator):

```powershell
wsl --install -d Ubuntu-24.04
```

Restart Windows if it asks. Then open **Ubuntu 24.04** from the Start menu and choose a username and password. The password stays invisible while you type it.

Everything from here on goes in the **Ubuntu** window.

## 2. Install the tools

Ubuntu packages (asks for your Ubuntu password):

```bash
sudo apt-get update && sudo apt-get install -y build-essential cmake git curl unzip xz-utils lsof python3 golang-go postgresql-16 postgresql-16-pgvector redis-server libzstd-dev liblz4-dev libsnappy-dev libssl-dev libncurses-dev
```

Node, Erlang and Elixir, because Ubuntu's own versions are too old:

```bash
mkdir -p ~/.local/founderos && cd ~/.local/founderos &&
curl -fL https://nodejs.org/dist/v22.24.0/node-v22.24.0-linux-x64.tar.xz | tar xJ &&
curl -fL https://builds.hex.pm/builds/otp/amd64/ubuntu-24.04/OTP-29.1.2.tar.gz | tar xz &&
(cd OTP-29.1.2 && ./Install -minimal "$PWD") &&
curl -fLo elixir.zip https://builds.hex.pm/builds/elixir/v1.20.5-otp-29.zip &&
unzip -qo elixir.zip -d elixir && rm elixir.zip
```

Settings FounderOS needs on Linux, loaded each time you open Ubuntu:

```bash
cat > ~/.founderos-env <<'EOF'
export PATH="$HOME/.local/founderos/node-v22.24.0-linux-x64/bin:$HOME/.local/founderos/OTP-29.1.2/bin:$HOME/.local/founderos/elixir/bin:$PATH"
export BUSINESSOS_PG_BIN=/usr/lib/postgresql/16/bin
export FOS_HEADLESS=1 FOS_CANOPY=off FOS_DESKTOP=off
EOF
grep -q founderos-env ~/.bashrc || echo '. ~/.founderos-env' >> ~/.bashrc
. ~/.founderos-env
```

Check them. You should see Node 22, Elixir 1.20.5 and PostgreSQL 16:

```bash
node -v && elixir --version | tail -1 && $BUSINESSOS_PG_BIN/postgres --version
```

## 3. Download FounderOS

Keep it in your Ubuntu home folder, not under `/mnt/c`: Windows folders are slow from Linux and can't hold the private file permissions FounderOS checks for.

```bash
cd ~ && git clone --depth 1 https://github.com/Saket-Kumar009/FounderOS.git && cd FounderOS
```

## 4. Build the Brain engine

This is the slow step (about 5 minutes on a 4-core test machine), and long stretches of compiler output are normal. It's done when the prompt comes back.

```bash
cd ~/FounderOS/optimal-engine && mix local.hex --force && mix local.rebar --force && mix deps.get && MAKEFLAGS=-j4 mix compile
```

## 5. Start FounderOS

```bash
cd ~/FounderOS && make fos-dev
```

The first start also builds the server and the web app's packages. At the end, `postgres`, `redis`, `optimal-engine`, `backend` and `web` should say `running`. `frontend`, `electron`, Desktop and Canopy stay off.

If it says OptimalEngine did not become ready in 90s, run the same command again.

## 6. Open it

In your Windows browser, go to <http://127.0.0.1:5300>. There's no sign-in: it opens as the owner.

To look around with sample data, open **Settings**, turn on **Demo workspace**, wait for **Ready**, then choose **Open**.

## Everyday use

| To | Run in Ubuntu |
|---|---|
| Start | `cd ~/FounderOS && make fos-dev` |
| Stop | `cd ~/FounderOS && make fos-stop` |
| See what's running | `cd ~/FounderOS && make fos-status` |

Keep the Ubuntu window open while you use FounderOS, because Windows can shut Linux down once it's closed. Start it again after restarting your PC. Your data stays in `~/FounderOS/.run` and `~/FounderOS/.fos-data`, so don't delete that folder.

## Connect an AI model (optional)

Without this, AI replies are simulated. This uses [OpenRouter](https://openrouter.ai/keys), which charges per use, so set a small limit on the key itself.

Run this, paste the key, and press Enter. The key stays invisible:

```bash
read -rsp 'OpenRouter key: ' KEY
```

Then:

```bash
cd ~/FounderOS && F=desktop/backend-go/.env &&
sed -i -E '/^(FOS_FAKES|LLM_|FOS_LIVE_SPEND_)/d' "$F" &&
cat >> "$F" <<EOF
FOS_FAKES=miosa,cintel,zernio,apify,stripe,worker,drive
LLM_PROVIDER=openai_compat
LLM_GATEWAY_URL=https://openrouter.ai/api/v1
LLM_GATEWAY_KEY=$KEY
LLM_MODEL_AGENT=anthropic/claude-haiku-5-5
LLM_MODEL_ROUTER=anthropic/claude-haiku-5-5
LLM_MODEL_CHEAP=anthropic/claude-haiku-5-5
LLM_MODEL_DEEP=anthropic/claude-opus-5-5
FOS_LIVE_SPEND_OK=1
FOS_LIVE_SPEND_CAP_USD=1
EOF
unset KEY; bash scripts/fos/dev.sh restart
```

FounderOS stops at about $1 of AI use, but that count starts again at zero on every restart, so the limit on the key is the real one. Keep the dashes in the model names (`5-5`, not `5.5`): FounderOS uses them to work out prices for its limit.

## If something goes wrong

| You see | Do this |
|---|---|
| `mix: command not found`, or the wrong Node version | Run `. ~/.founderos-env` |
| OptimalEngine doesn't start | Look at the end of `~/FounderOS/.run/optimal-engine.log` |
| The build stops with `Killed` | It ran out of memory. Close other programs and repeat step 4 with `MAKEFLAGS=-j1` |
| The page doesn't open in Windows | Run `make fos-status` in Ubuntu. If `web` is running, run `wsl --shutdown` in PowerShell, open Ubuntu and start FounderOS again |
| Search says "Keyword search" | That's expected. Search by meaning needs [Ollama](https://ollama.com) with the `nomic-embed-text` model |

The full reference, written for Mac, is [`SETUP.md`](SETUP.md).
