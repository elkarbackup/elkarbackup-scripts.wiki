# Ideas for scripts

* report.ebs: script to save backup stats in an external DB-app...
* glacier.ebs: script to upload a backup to the Amazon Glacier
* dropbox.ebs: script to upload a backup to Dropbox
* encrypt.ebs: script to encrypt a backup (with [encfs](http://www.linuxandubuntu.com/home/how-to-encrypt-cloud-storage-files-folders-in-linux))

## EB Encrypt2Cloud idea

Two scrits:
* encrypt.ebs
 * Default volume_path: /var/lib/elkarbackup/Dropbox
 * Default volume_mount: /mnt/elkarbackup-encrypt
 * Copy data from: upload-dir/<client-id>/<job-id>
* dropbox.ebs
 * Default dropbox_home: /var/lib/elkarbackup/Dropbox
 * Default dropboxd_bin: /var/lib/elkarbackup/.dropbox-dist/dropboxd
 * Default dropbox_bin: /var/lib/elkarbackup/.dropbox-dist/dropbox.py