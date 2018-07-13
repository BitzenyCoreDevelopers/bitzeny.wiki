## transfer alice's bitzeny blockchain data to bob via ssh

#### target server (`bob@222.222.222.222`)
```bash
ssh bob@222.222.222.222 # login
killall bitzenyd ; killall bitzeny-qt # stop bitzenyd
```
```bash
mv ~/.bitzeny/blocks/ ~/.bitzeny/blocks.old/ # backup
mv ~/.bitzeny/chainstate/ ~/.bitzeny/chainstate.old/ # backup
```

#### source server (`alice@111.111.111.111`)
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
