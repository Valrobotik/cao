# 1

## Migration

```bash
git submodule deinit -f -- cao-cdf cao-pieces
rm -rf cao-cdf cao-pieces
git pull
git submodule update --init --recursive
```
