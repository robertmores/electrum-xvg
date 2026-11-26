# Electrum XVG

> Lightweight desktop wallet for Verge (XVG).

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENCE)
[![Runtime: Python 2](https://img.shields.io/badge/runtime-Python%202.7-3776AB.svg)](https://www.python.org/)

Electrum XVG is the historical Verge port of Electrum. It keeps wallet keys on the local machine while connecting to Electrum servers for blockchain data and transaction broadcast.

## Status

This is legacy software built for Python 2 and PyQt4. It is preserved for historical and recovery use; run it only in an isolated environment and verify every download independently.

## Included

- Deterministic seed-based XVG wallets
- Desktop interface built with PyQt4
- Networked balance, history, and transaction support
- Optional plugins and platform packaging scripts

## Run from source

Install the Python 2 dependencies listed in [`setup.py`](setup.py), generate the Qt resource module, then start the client:

```bash
pyrcc4 icons.qrc -o gui/qt/icons_rc.py
python2 electrum-xvg
```

## Security

Keep the seed phrase and private keys offline. Anyone with either can control the wallet. Test recovery and outgoing transactions with a small amount first.

## License & provenance

Released under [GNU GPL v3](LICENCE). This codebase originates from the [Verge Electrum XVG project](https://github.com/vergecurrency/electrum-xvg).
