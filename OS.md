## RAMDISK
> su -s /bin/bash -c '/home/pi/_Metrology/metro > /tmp/ramdisk/log.metro 2>&1 &' pi

## PDF
>sudo apt-get install pdftk

to make a new pdf with just pages 1, 2, 4, and 5 from the old pdf, do this:

>pdftk myoldfile.pdf cat 1 2 4 5 output mynewfile.pdf


You can specify page ranges like this:

>pdftk myoldfile.pdf cat 1-2 4-5 output mynewfile.pdf

you can specify a burst operation to split each page in the input file into a separate output file.

>pdftk myoldfile.pdf burst 


pdftk is also capable of merging multiple pdf files into one pdf.

>pdftk pg_0001.pdf pg_0002.pdf pg_0004.pdf pg_0005.pdf output mynewfile.pdf

# RSYNC
>/usr/bin/rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -p 10022" --progress /home/netik_robot/PROCESSED/ netik_robot@netik.uk.to:~/PROCESSED > /dev/null

>/usr/bin/rsync -avz -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -p 10022" --progress ljcd@netik.uk.to:~/BACKUP/Ubuntu0/ /home/ljcd/BACKUP/Ubuntu0/ > /dev/null

## HASH
>mkpasswd -m sha-512 PASSWORD [SALT]

>mkpasswd is part of whois package