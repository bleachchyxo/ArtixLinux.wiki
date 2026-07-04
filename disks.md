### Wipe old filesystem signatures

```
sudo wipefs -a /dev/sda
```

fdisk take the whole disk

```
sudo mkfs.ext4 -L games /dev/sda1
sudo mkdir -p /mnt/games
sudo mount /dev/sda1 /mnt/games
```

check

```
df -h | grep games
```

uuid

```
blkid /dev/sda1