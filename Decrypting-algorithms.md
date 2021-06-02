# Decrypting algorithms
Some command lines and information about regular alogrithms.

## Truecrypt 
Standard algorithm container:
Standard algorithm boot-mode:
### Extract hash for container 
dd if=container.dd of=TC-hash.hash bs=512 count=1

### Extract hash for **hidden** container
dd if=hashcat_ripemd160_AES_hidden.raw of=hashcat_ripemd160_AES_hidden.tc bs=1 skip=65536 count=512

### Extract hash for boot-mode 
dd if=container.dd of=TC-hash.hash bs=512 skip=31744 count=1

## Veracrypt 
Standard algorithm container:
Standard algorithm boot-mode:

### Extract hash for container 
dd if=container.dd of=VC-hash.hash bs=512 count=1

### Extract hash for boot-mode 
dd if=container.dd of=VC-hash.hash bs=512 skip=31744 count=1

