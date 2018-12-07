Welcome to the l4re-imx6-cubox wiki!

gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf.tar.xz(linaro toolchain)

```shell
tar Jxvf gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf.tar.xz
export PATH=`pwd`/gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf/bin:$PATH

$ cd l4re-imx6-cubox
$ make setup (select arm architecture, arm-imx6-cubox)
$ make

$ cd obj/l4/arm-imx6
$ make uimage E=L4Linux-basic
$ ls images
bootstrap.elf        bootstrap_hello-shared      bootstrap_L4Linux-basic.elf     bootstrap.raw
bootstrap_hello      bootstrap_hello-shared.elf  bootstrap_L4Linux-basic.raw     bootstrap.uimage
bootstrap_hello.elf  bootstrap_L4Linux-basic     bootstrap_L4Linux-basic.uimage

