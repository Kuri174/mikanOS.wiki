qemu-img create -f raw disk.img 200M
mkfs.fat -n 'MIKAN OS' -s 2 -f 2 -R 32 -F 32 disk.img
mkdir -p mnt 
sudo mount -o loop disk.img mnt
sudo mkdir -p mnt/EFI/BOOT
sudo cp BOOTX64.EFI mnt/EFI/BOOT/BOOTX64.EFI
sudo umount mnt

qemu-system-x86_64 \
-drive if=pflash,file=$HOME/osbook/devenv/OVMF_CODE.fd \
-drive if=pflash,file=$HOME/osbook/devenv/OVMF_VARS.fd \
-hda disk.img

$HOME/osbook/devenv/run_qemu.sh BOOTX64.EFI

clang -target x86_64-pc-win32-coff \
-mno-red-zone -fno-stack-protector -fshort-wchar -Wall -c hello.c

lld-link /subsystem:efi_application /entry:EfiMain /out:hello.efi hello.o

$HOME/osbook/devenv/run_qemu.sh hello.efi

----------------------------

clang++ -O2 -Wall -g --target=x86_64-elf -ffreestanding -mno-red-zone -fno-exceptions -fno
-rtti -std=c++17 -c main.cpp

cstdintのインクルード  
source /$HOME/workspace/osbook/devenv/buildenv.sh  
echo $CPPFLAGS  
clang++ $CPPFLAGS -O2 --target=x86_64-elf -fno-exceptions -fno-rtti -ffreestanding -c main.cpp  
ld.lld $LDFLAGS --entry KernelMain -z norelro --image-base 0x100000 --static -o kernel.elf main.o
