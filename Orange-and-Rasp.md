## Image 
for H5 ubuntu_desktop_xenial_zeroplus_H5

## dd
>gunzip ubuntu.iso.gz | sudo dd of=/dev/sdb
>sudo dd if=/dev/sdb bs=4K | gzip > ./ubuntu.iso.gz

## Mount iso image
sudo fdisk -l image.iso

Important info: 
- Units: sectors of 1 * 512 = 512 bytes
- Starting point of partitions
offset=starting_point*sector_size

>mount -v -o offset=4194304 -t vfat whatever.img /mnt/img/one

>mount -v -o offset=62914560 -t ext4 whatever.img /mnt/img/two


