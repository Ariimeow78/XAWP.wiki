### With make
Installing with `make` is easy as pie, the only command needed is the following:
```bash
root# make install
```
### Manually
However, there is another manual option that requires copying by the final build to the system and making it executable:
```bash
root# cp ./build/xawp /usr/bin/ # Copies the build to /usr/bin
root# chmod +x /usr/bin/xawp    # Changes the permissions of the file to be executable
```