# virtio基础学习

## virtio是什么？

virtio设备是hypervisor提供的一种设备（虚拟设备），guest如果想使用这种设备，需要实现virtio设备的驱动程序。整个virtio的组织结构为：

<img src="https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/image-20231123095459931.png" alt="image-20231123095459931" style="zoom:50%;" />

其中driver和device之间存在一层transport层，该层利用共享内存的方式(virtqueue)进行driver和device之间的数据传输。

## guest如何发现virtio设备？

设备让驱动看到和访问设备的方式，称为设备的呈现模式。virtio根据呈现模式可以分为2种：

1. 基于MMIO的virtio设备：virtio设备直接挂载到系统总线上，driver通过对特定的mmio区域进行读写，就可以驱动virtio设备。
2. 基于PCI的virtio设备：virtio设备挂在到PCI总线上，用于x86。

对于Arm，virtio设备的呈现模式为MMIO，此时需要在设备树中提供virtio设备所在内存区域的地址、中断号等信息。若hypervisor提供了一种新的virtio设备，则需要将这些信息添加到设备树。guest解析设备树时就会发现该设备。

## virtio-driver和device之间如何交互？

* 读写配置空间发生data abort

设备树提供的virtio mmio内存区域称为**配置空间**。guest没有配置空间的stage 2地址映射，当driver读写配置空间，就会导致data abort，陷入el2。hypervisor即可根据driver读写的内容和寄存器进行处理。

* driver通知device进行IO请求

driver**写QueueNotify寄存器**，发生data abort后el2便可得知有数据请求，device可以将该请求下放到真实的物理设备，或进行仿真模拟。

* device通知driver完成IO请求

device完成IO请求后，有2种方式通知driver：

1. 中断注入：将设备树中virtio设备的中断号对应的**中断注入**guest。
2. 直接返回结果：driver通过**轮询**的方式确定device是否完成io操作。

* 共享内存virtqueue的实现

最初，driver会读写配置空间的寄存器与device进行协商。此时driver会为virtqueue分配内存空间，并将其ipa写入QueueDescLow等多个IO寄存器，使device获知virtqueue的地址，这样便建立了guest和hypervisor之间的共享内存区域。

## 参考资料

1. [[Virtio 原理与实现-知乎](https://zhuanlan.zhihu.com/p/639301753?utm_psn=1704906158266068992)](https://zhuanlan.zhihu.com/p/639301753?utm_psn=1704906158266068992)
2. [[virtio设备驱动程序](https://rcore-os.cn/rCore-Tutorial-Book-v3/chapter9/2device-driver-2.html#)](https://rcore-os.cn/rCore-Tutorial-Book-v3/chapter9/2device-driver-2.html#)
3. [[virtio-官方规范](http://docs.oasis-open.org/virtio/virtio/v1.0/cs04/virtio-v1.0-cs04.pdf)](http://docs.oasis-open.org/virtio/virtio/v1.0/cs04/virtio-v1.0-cs04.pdf)