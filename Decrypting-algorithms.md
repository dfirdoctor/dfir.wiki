# Decrypting algorithms
Some command lines and information about regular alogrithms.

## Truecrypt 
Standard algorithm container:
Standard algorithm boot-mode:
### Extract hash for container 
<code>dd if=container.dd of=TC-hash.hash bs=512 count=1</code>

### Extract hash for **hidden** container
<code>dd if=hashcat_ripemd160_AES_hidden.raw of=hashcat_ripemd160_AES_hidden.tc bs=1 skip=65536 count=512</code>

### Extract hash for boot-mode 
<code>dd if=container.dd of=TC-hash.hash bs=512 skip=31744 count=1</code>

## Veracrypt 
Standard algorithm container:
Standard algorithm boot-mode:

### Extract hash for container 
<code>dd if=container.dd of=VC-hash.hash bs=512 count=1</code>

### Extract hash for boot-mode / system drive
<code>dd if=container.dd of=VC-hash.hash bs=1 skip=31744 count=512</code>

