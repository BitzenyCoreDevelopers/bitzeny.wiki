# transfer alice's bitzeny blockchain data to bob via ssh
Except `private key` and personal data of `wallet.dat`, only blockchain data is transfered to speed up wallet sync. It usually takes more than four days, but this can shorten the time to less than 30 minutes.

### target server (bob@222.222.222.222)
You must exit bitzenyd before transfering.

```bash
ssh bob@222.222.222.222 # login
killall bitzenyd ; killall bitzeny-qt # stop bitzenyd
```
```bash
mv ~/.bitzeny/blocks/ ~/.bitzeny/blocks.old/ # backup
mv ~/.bitzeny/chainstate/ ~/.bitzeny/chainstate.old/ # backup
```


### source server (alice@111.111.111.111)

BitZeny's blockchain data is in `~/.bitzeny/blocks/` and `~/.bitzeny/chainstate/`. You must exit bitzenyd before transfering.


```bash
ssh alice@111.111.111.111 # login
killall bitzenyd ; killall bitzeny-qt # stop bitzenyd
```
```bash
rsync -avzu -e 'ssh' \
~/.bitzeny/blocks/ \
bob@222.222.222.222:~/.bitzeny/blocks/ && \
rsync -avzu -e 'ssh' \
~/.bitzeny/chainstate/ \
bob@222.222.222.222:~/.bitzeny/chainstate/
```
