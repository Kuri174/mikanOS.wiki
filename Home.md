2022/12/12

実行コマンド  
p51付近  
`source edksetup.sh`  
`cd ~/workspace/edk2`  
`build`  
`~/workspace/osbook/devenv/run_qemu.sh ~/workspace/edk2/Build/MikanLoaderX64/DEBUG_CLANG38/X64/Loader.efi`  
  
` ~/workspace/osbook/devenv/run_qemu.sh ~/workspace/edk2/Build/MikanLoaderX64/DEBUG_CLANG38/X64/Loader.efi ~/workspace/mikanos/kernel/kernel.elf`

ディスクの中身見る
xxd disk.img | less

エディタコマンド  
nano -wlimv

~/workspace/mikanosで`git checkout tag`名  

p61~