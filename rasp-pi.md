## download image
`wget https://downloads.raspberrypi.org/raspios_lite_armhf/images/raspios_lite_armhf-2023-05-03/2023-05-03-raspios-bullseye-armhf-lite.img.xz`
`$xz -dv xxx.tar.xz`
`$tar xfv xxx.tar`

## SDカードのデバイス名を調べる
`$ df -h`
`$ lsblk`

## アンマウントする
$ umount /dev/sdb1

## 書き込みを行う
`$ sudo dd bs=4M if=2015-05-05-raspbian-wheezy.img of=/dev/sdb conv=fsync status=progress`
`xzcat kali-1.1.0-rpi.img.xz | dd of=/dev/SDCARDNAMEGOESHERE`

## copy file
scp <ressource_a_envoyer> <destination>