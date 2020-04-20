## Quickstart

TODO(sean)

### From Releases
**Download the releases and run the server**
```
wget https://github.com/darcys22/godbledger/releases/download/0.2.0/godbledger-linux-x64-v0.2.0.tar.gz
tar -xvzf godbledger-linux-x64-v0.0.2.tar.gz 
ln -s godbledger-linux-x64-v0.2.0 ~/godbledger

~/godbledger/godbledger init
~/godbledger/godbledger
```
This will start the server running a sqlite database backend. This will utilise a config file in ~/.ledger and the sqlite file will be contained in ledgerdata.

** Send transactions to the server**
```
~/godbledger/ledger_cli single
```
This will send an example transaction to the server. If all goes well you should have a transaction in your database now for a 7500 expense and decreasing the bank account also by 7500

To view this transaction run
```
~/godbledger/reporter trialbalance
```
