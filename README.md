# DEEV CLI

Use [DEEV](https://deevapp.com) from your terminal to inspect models, quote a request and create media. This repository contains the public command guide and examples. The CLI is distributed on [npm as deevapp](https://www.npmjs.com/package/deevapp).

## Install and sign in

Use Node.js 20 or newer.

```sh
npm install -g deevapp
deev help
deev login
```

Complete sign-in in your browser. Keep login codes and credentials private.

## Price your first image

```sh
deev models image
deev show nano-banana-2
deev price nano-banana-2 "An amber perfume bottle on brushed steel in soft morning light"
```

Use a model ID from the current list if the example is unavailable. Inspect its required inputs with `deev show`. The price command requests a quote. It does not start generation.

## Create after reviewing the price

Run this separately in an interactive terminal. Check the final amount before confirming. Generation spends DEEV coins.

```sh
deev make nano-banana-2 "An amber perfume bottle on brushed steel in soft morning light"
```

| Command | Purpose |
| --- | --- |
| `deev models video` | Find video models |
| `deev presets` | Browse available effects |
| `deev coins` | Check your balance |
| `deev gallery` | Find previous results before retrying |
| `deev mcp` | Start a local MCP server for a compatible host |
| `deev logout` | Disconnect this CLI session |

## Agents and versions

Use [DEEV MCP](https://github.com/vrtmis-ai/deev-mcp) to connect your assistant. The [creative guides](https://github.com/vrtmis-ai/deev-skills) can also be installed separately.

Version 1.0.0 does not include automatic guide updates, `deev recommend` or `deev batch`. Check `deev help` for the commands in your installation.

## راهنمای فارسی

بعد از نصب و ورود، با `deev models image` مدل‌ها را ببینید. دستور `deev price` فقط هزینه را اعلام می‌کند. برای ساخت، دستور `deev make` را جداگانه اجرا کنید و قبل از تأیید، مبلغ نهایی را بخوانید. اگر ارتباط قطع شد ابتدا گالری را بررسی کنید تا سفارش تکراری ثبت نشود.
