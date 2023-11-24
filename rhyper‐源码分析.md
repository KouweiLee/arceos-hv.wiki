# rhyper-源码分析

## virtio device

rhyper实现的两种virtio device，virtio-blk和virtio-net，在收到driver的请求后，都会将其添加到一个异步任务队列，并向MVM发送SGI（或称IPI）核间中断，MVM读取异步任务后会将其下放到真实设备（直通给MVM）处理，处理完成后再通知GVM。流程可见：

![image-20231124104643782](https://mdpics4lgw.oss-cn-beijing.aliyuncs.com/aliyun/image-20231124104643782.png)

### virtio-blk device

rhyper实现了一个完整的virtio-blk device，主要代码位于`src/device/virtio/blk.rs`。其初始化是在vmm_init_emulated_device函数：

* emu_register_dev：注册设备的异常处理函数`emu_virtio_mmio_handler`
* emu_virtio_mmio_init：进行一系列数据结构初始化

当el1访问配置空间时，发生data abort，此时函数调用流程为：

lower_aarch64_synchronous-->

data_abort_handler-->

emu_handler-->

**emu_virtio_mmio_handler**-->：该函数会根据访问的配置空间寄存器作出相应反应

notify_handler-->

call_notify_handler-->

virtio_blk_notify_handler：该函数中会将IO请求添加到异步任务队列，并向MVM发送核间中断。MVM会读取任务并下放到真实的disk，处理完成后会通过中断注入通知GVM。

### virtio-net device

rhyper的设计理念类似微内核，MVM连接真实的net设备，可以与外网通信。其他GVM要想与外网通信，可以将数据通过rhyper内部的virtio-net设备发送给MVM，由MVM发送给外网。当MVM从外网收到报文时，根据其mac地址就可以转发给指定VM。即virtio-net设备用于内网通信，MVM承担着交换机的作用。

其初始化与blk类似，不过发生data abort后的异常处理函数有所不同：

...-->

call_notify_handler-->

virtio_net_notify_handler（队列index不为2）

virtio_net_handle_ctrl（index为2）

## virtio-blk driver

rhyper实现了一个简单的virtio-blk设备的驱动程序，目测是可以通过这个driver与qemu上的virtio-blk设备进行数据传输。代码位于src/driver/

## 参考资料

1. [[rust_shyper](https://gitee.com/openeuler/rust_shyper/tree/master)](https://gitee.com/openeuler/rust_shyper/tree/master)