# tar file location
- tar file: `/home/haps01/git/u-boot-image/uboot_cmd/uboot_e21.tar`
Computer Name:   `hapsxa1` 
IP address:`10.13.1.72`
username:              `haps01`
password:               `xxx`(ask me)
---
# steps to start toolchain：
1. config HAPS for E21
1.1   通过`confpro_gui` 对HAPS 进行配置，选择：
*/home/zzq/Public/haps_release/work_E21_NOC_0204_1/confpro/prj_conf_auto/designs/project.conf*
1.2 `cd /home/zzq/Public/haps_release/test_script/`
1.3 `confprosh load_e21openocd.tcl` 允许通过**openocd** debug
2. **openocd**:  */home/haps01/git/freedom-e-sdk/toolchain/centos/riscv-openocd-0.10.0-2019.08.2-x86_64-linux-centos6*
`./openocd -f openocd_E21.cfg`  启动 openocd
3. **gdb**: */home/haps01/git/freedom-e-sdk/toolchain/centos/riscv64-unknown-elf-gcc-8.3.0-2019.08.0-x86_64-linux-centos6/bin*
3.1 `./riscv64-unknown-elf-gdb` 启动gdb
3.2 `source init-for-e21.gdb`  配置gdb为32-bit，来支持E21
3.3 `file /home/haps01/git/u-boot-image/uboot_cmd/uboot_e21/u-boot` 指定要debug/run的文件
3.4 `source standard-sequence.gdb` load file到haps

---
# steps to compile
1. `scp haps01@10.13.1.72:/home/haps01/git/u-boot-image/uboot_cmd/uboot_e21.tar` .
2. `tar xf uboot_e21.tar`
3. `cd uboot_e21/temp`
4. `./run.do_compile`
 