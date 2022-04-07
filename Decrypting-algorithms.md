# Decrypting algorithms
Some command lines and information about regular alogrithms.
Easy extraction method to obtain the hashes. 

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

## LUKS
Same command for system drive and non system drive.

<code>dd if=container.dd of=header.luks bs=512 count=4097</code>

<code>dd if=/dev/sda1 of=header.luks bs=512 count=4097</code>

## Bitlocker
Check for TPM with a raw image

### Check where the partition starts
<code>mmls imaged-drive.d </code>

Check for the start offset in the partition.

### Get the bitlocker hash
Insert the start partition offset in the bold area
 
<code>dislocker-metadata -V ./imaged-drive.d -o $((**1492992***512))</code>

### Check 
<code>dislocker-metadata -V ./imaged-drive.d -o $((1492992*512)) | grep -i tpm </code>
