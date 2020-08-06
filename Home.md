# RVM: Rcore Virtual Machine

[RVM](https://github.com/rcore-os/RVM) (Rcore Virtual Machine) 是一个用 [Rust](https://www.rust-lang.org/) 语言编写的轻量级 [hypervisor](https://en.wikipedia.org/wiki/Hypervisor) (虚拟机管理器，也叫 Virtual Machine Monitor、VMM) 模块，可用于构建各类虚拟机应用程序，实现在一台计算机上同时运行多个操作系统；由于其轻量性也可用于 hypervisor 的教学。

<!-- more -->

RVM 的设计参考 Google [Fuchsia](https://fuchsia.dev/) 操作系统 Zircon 内核的 hypervior 模块，其设计非常简洁、精巧，代码量远远小于 [KVM](https://www.linux-kvm.org/page/Main_Page)，具备完整运行一些 Guest OS 的能力。利用 RVM API 可构建完全兼容 Zircon 系统调用的 hypervisor (例如 [zCore](https://github.com/rcore-os/zCore))，以便能直接运行 Fuchisa 中复杂的用户态虚拟机应用。

RVM 源于清华大学 2020 年春研究生《高级操作系统》课程项目，最初是 [rCore OS](https://github.com/equation314/rCore/tree/rvm) 中的一个子模块，当初成功实现了在 rCore 中运行无修改的 [μCore OS](https://github.com/chyyuu/os_kernel_lab/tree/master)。现在已从中独立出来成为一个 crate，可供其他 Rust 应用调用，例如 zCore 的 hypervisor 模块就基于 RVM 实现。

## 目录

* [Hypervisor 基本概念]()
* [RVM 整体架构]()
* [CPU 虚拟化]()
* [内存 虚拟化]()
* [I/O 虚拟化]()
* [中断 虚拟化]()