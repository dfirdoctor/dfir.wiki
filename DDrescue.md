# DDRescue
Commands to mirror the data from a bad drive, works really great if you do the first pass normal and the other pass backwards (reverse).

## Check which drives you are interested in
lsblk 

## Commands
### First command to try
sudo ddrescue -r 1 /dev/sdb /media/imagedrive.dd /media/imagedrive.log

### Second command to try
sudo ddrescue -r 1 /dev/sdb --no-scrape --no-trim /media/imagedrive.dd /media/imagedrive.log

### Third command to try (backwards/reverse)
sudo ddrescue -r 1 /dev/sdb --reverse --no-scrape --no-trim /media/imagedrive.dd /media/imagedrive.log

If this doesn't work you might need to send it away
