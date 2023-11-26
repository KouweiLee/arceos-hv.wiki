### 1.5练习

1. 在arceos中运行nimbos：

![image-20231119162428130](https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/image-20231119162428130.png)

2. hypercraft需要运行在一个host os上，故是一个type 2型。

### 2.4练习

```
[  0.040402 0 hypercraft::arch::vm:28] Before init vcpu
[  0.040658 0 hypercraft::arch::vm:29] Aarch64ContextFrame { gpr: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], sp: 0, elr: 0, spsr: 965 }
[  0.042917 0 hypercraft::arch::vm:30] VmContext { cntvoff_el2: 0, cntp_cval_el0: 0, cntv_cval_el0: 0, cntkctl_el1: 0, cntvct_el0: 0, cntp_ctl_el0: 0, cntv_ctl_el0: 0, cntp_tval_el0: 0, cntv_tval_el0: 0, vpidr_el2: 0, vmpidr_el2: 0, sp_el0: 0, sp_el1: 0, elr_el1: 0, spsr_el1: 0, sctlr_el1: 0, actlr_el1: 0, cpacr_el1: 0, ttbr0_el1: 0, ttbr1_el1: 0, tcr_el1: 0, esr_el1: 0, far_el1: 0, par_el1: 0, mair_el1: 0, amair_el1: 0, vbar_el1: 0, contextidr_el1: 0, tpidr_el0: 0, tpidr_el1: 0, tpidrro_el0: 0, hcr_el2: 0, cptr_el2: 0, hstr_el2: 0, pmcr_el0: 0, vtcr_el2: 0, far_el2: 0, hpfar_el2: 0, gic_state: GicState { saved_hcr: 0, saved_eisr: [0, 0], saved_elrsr: [0, 0], saved_apr: 0, saved_lr: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], saved_ctlr: 0 } }
[  0.046257 0 hypercraft::arch::vm:32] After init vcpu
[  0.046525 0 hypercraft::arch::vm:33] Aarch64ContextFrame { gpr: [1879048192, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], sp: 0, elr: 1881145344, spsr: 965 }
[  0.047543 0 hypercraft::arch::vm:34] VmContext { cntvoff_el2: 0, cntp_cval_el0: 0, cntv_cval_el0: 0, cntkctl_el1: 0, cntvct_el0: 0, cntp_ctl_el0: 0, cntv_ctl_el0: 0, cntp_tval_el0: 0, cntv_tval_el0: 0, vpidr_el2: 0, vmpidr_el2: 2147483648, sp_el0: 0, sp_el1: 0, elr_el1: 0, spsr_el1: 0, sctlr_el1: 818219056, actlr_el1: 0, cpacr_el1: 0, ttbr0_el1: 0, ttbr1_el1: 0, tcr_el1: 0, esr_el1: 0, far_el1: 0, par_el1: 0, mair_el1: 0, amair_el1: 0, vbar_el1: 0, contextidr_el1: 0, tpidr_el0: 0, tpidr_el1: 0, tpidrro_el0: 0, hcr_el2: 2147483649, cptr_el2: 0, hstr_el2: 0, pmcr_el0: 0, vtcr_el2: 144728, far_el2: 0, hpfar_el2: 0, gic_state: GicState { saved_hcr: 0, saved_eisr: [0, 0], saved_elrsr: [0, 0], saved_apr: 0, saved_lr: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], saved_ctlr: 0 } }

```

gpr[0]和elr寄存器发生了改变。gpr[0]保存device tree的ipa，使得进入guest时guest可以根据device tree初始化设备。elr则保存了返回guest的入口地址。

 vmpidr_el2、sctlr_el1、hcr_el2、vtcr_el2发生了改变。

vmpidr_el2：保存VCPU的id，当EL1读取MPIDR_EL1会返回这个值。

sctlr_el1：对整个系统的控制寄存器

hcr_el2：对hypervisor的控制寄存器

vtcr_el2：stage2地址转换的控制寄存器

### 3.4练习

#### 1.

<img src="https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/arceos-hvc%E6%B5%81%E7%A8%8B2.svg" alt="arceos-hvc流程2" style="zoom:50%;" />

### 4.3练习

1. 假设在 guest OS 中启用了 3 级页表，如果 guest 的一次访存 (使用 guest 虚拟地址) 发生了 TLB 缺失，请问以aarch64 stage2 translation的方法实现内存虚拟化时，最多会导致多少次内存访问？(均为 3 级页表)。

~首先访问stage 1页表得到ipa最多需要3次访存，之后访问stage 2页表也需要3次，得到pa后再访存需要1次，故总共7次。~
之前想错了，应该这么想:
1. 从gva到gpa：每查一级页表，需要一次访存得到下一级页表的gpa，还需要stage 2的地址转换，故查3级页表共需要3*3=9次访存。
2. 从gpa到pa：每查一级页表，获得的是下一级页表的pa，故查3级页表共需要3次访存。
故得到最终的pa，需要9+3=12次，好牛，好慢

### 5.3练习

在qemu.mk中指定了dtb和bin载入的pa。故修改这里和main.rs中对应位置即可。

<img src="https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/image-20231121085702864.png" alt="image-20231121085702864" style="zoom:50%;" />

不能将dtb等放在0x40000000，因为这里是bootloader的内存区域：

![image-20231121091436599](https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/image-20231121091436599.png)

## 