Downloads SNAP dataset(s).

<br>

```bash
$ snap-data clone [options] [directory]
# directory: path of output directory
# -i, --id: id of dataset
# -n, --name: name of dataset(s)
# -t, --type: type of dataset(s)
```

```bash
## Clone soc-LiveJournal1
## : save in current directory
$ snap-data clone --id soc-LiveJournal1


## Clone all temporal datasets
## : save in "/home/user/temporal-networks" directory
$ snap-data clone --type temporal "/home/user/temporal-networks"


## Clone all temporal & directed datasets
## : save in current directory
$ snap-data clone --type "temporal,directed"
```
