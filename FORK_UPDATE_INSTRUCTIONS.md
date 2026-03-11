libstemmer_c

Sources:

- https://github.com/snowballstem/snowball
- https://snowballstem.org/dist/libstemmer_c-3.0.1.tar.gz
- https://snowballstem.org/download.html

## Update steps:

0. Clone this repo

```Bash
git clone https://github.com/ClickHouse/libstemmer_c
cd libstemmer_c
```

1. Create a new branch for the version:

```Bash
git checkout -b "Clickhouse/Clickhouse/release/vX.X.X"
```

2. Get the tarball (in a different location) using one of the following methods:

### Download distribution tarball

```Bash
wget https://snowballstem.org/dist/libstemmer_c-X.X.X.tar.gz
```

### Generate tarball from sources:

```Bash
git clone https://github.com/snowballstem/snowball
cd snowball
make dist_libstemmer_c
```

3. Uncompress and override

```Bash
tar -xvzf --overwrite libstemmer_c-X.X.X.tar.gz -C /path/to/this/repo/clone
cd /path/to/this/repo/clone
```

4. Commit the changes

```Bash 
git add .
git commit -m "Snapshot to version vX.X.X"
git push --set-upstream origin Clickhouse/release/vX.X.X
```

