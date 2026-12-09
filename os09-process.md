# O1 目标：深入理解 OS kernel 进程管理的原理与实现

> 
> 课程：2026 fall・数据科学 2401・操作系统
> 姓名：贾可欣 学号：202423030106
> 说明：本文以 Linux (2.6~6.x) 为主要观察对象，结合 x86-64 硬件行为，梳理 “进程” 从抽象概念到内核数据结构的落地过程。

## 1. 进程是什么：从抽象到实体

### 1.1 程序与进程

- **程序（program）**：存放在磁盘上静态指令与数据集合，属于静态实体，没有生命周期，不占用 CPU、内存运行资源。
- **进程（process）**：程序的一次执行实例，是操作系统**资源分配的基本单位**。

简单理解：进程是内核对一次执行所需全部资源（独立地址空间、打开文件、信号处理方式、权限凭证、CPU 时间份额）的完整描述。**同一个程序，可以多次加载生成多个相互独立的进程**，各自拥有独立资源，互不干扰。

进程四组分：

表格

| 组成部分 | 作用说明 |
| --- | --- |
| 代码段 | 只读可执行指令，多个进程可共享 |
| 数据段 | 全局、静态变量 |
| 栈段 | 局部变量、函数调用上下文，动态伸缩 |
| PCB 进程控制块 | 内核描述进程的核心结构体，Linux 为`struct task_struct`，位于内核空间 |

### 1.2 进程生命周期

创建（fork）→ 就绪 → 运行 → 阻塞 / 睡眠 → 终止（exit）→ 资源回收

## 2. Linux PCB：struct task_struct

定义头文件：`include/linux/sched.h`，是内核中尺寸为几 KB 的庞大结构体。内核中所有进程通过 task_struct 串联成双向链表，内核遍历链表管理全部进程。关键字段分为 6 大类：

```
struct task_struct {
    /* 1. 状态与调度 */
    volatile long state;        /* TASK_RUNNING / TASK_INTERRUPTIBLE / TASK_UNINTERRUPTIBLE ... */
    int prio, static_prio, normal_prio;
    unsigned int rt_priority;
    const struct sched_class *sched_class; // 调度类，区分CFS/实时调度
    struct sched_entity se;     /* CFS调度实体，内含vruntime虚拟运行时间 */
    struct sched_rt_entity rt;  /* 实时进程调度实体 */
    unsigned int policy;        // 调度策略：SCHED_OTHER、SCHED_FIFO、SCHED_RR

    /* 2. 标识信息 */
    pid_t pid;                  /* 内核线程ID，内核内部使用 */
    pid_t tgid;                 /* 线程组ID，即用户层看到的PID，线程组主线程tgid=pid */
    struct task_struct __rcu *real_parent, *parent; // 亲生父进程 / 当前父进程
    struct list_head children, sibling; // 子进程链表、兄弟进程链表

    /* 3. 处理器上下文状态 */
    struct thread_struct thread;/* 架构相关：通用寄存器、FPU浮点单元、TLS线程本地存储等，进程切换时保存/恢复 */

    /* 4. 内存管理 */
    struct mm_struct *mm, *active_mm; // mm:进程虚拟内存描述符；active_mm:切换时临时使用

    /* 5. 打开资源 */
    struct files_struct *files; /* 打开文件表，存放fd到文件对象映射 */

    /* 6. 信号、权限、时间统计等其他字段 */
    struct signal_struct *signal; // 进程信号结构体
    struct cred *cred;            // 用户、用户组权限凭证
    u64 utime, stime;             // 用户态CPU时间、内核态CPU时间
};
```

## 3. 进程状态与状态转换

### 3.1 Linux 进程状态表

表格

| 状态宏 | 含义 | 特点 |
| --- | --- | --- |
| TASK_RUNNING | 运行 / 就绪态 | 正在 CPU 执行，或在就绪队列等待调度 |
| TASK_INTERRUPTIBLE | 可中断睡眠 | 等待事件，可被信号唤醒 |
| TASK_UNINTERRUPTIBLE | 不可中断睡眠 | 等待硬件 IO，**不能被信号打断** |
| EXIT_ZOMBIE | 僵尸态 | 进程已 exit，资源释放，PCB 保留等待父进程回收 |
| EXIT_DEAD | 消亡态 | 父进程回收完成，task_struct 释放 |
| TASK_IDLE | 内核空闲线程 | 内核 idle 进程专用，不计负载 |

### 3.2 状态流转

```
fork() 创建进程 → TASK_RUNNING →【调度器选中】→ 运行中

运行中 → 时间片用完 / 被高优先级进程抢占 → 回到TASK_RUNNING就绪队列
运行中 → wait_event() 等待事件 → 进入睡眠(S/D)
睡眠状态 → 事件到达，wake_up()唤醒 → TASK_RUNNING

运行中 → exit() → EXIT_ZOMBIE → 父进程wait() → EXIT_DEAD → 内核释放task_struct
```

实现要点：

- 状态切换函数：`set_current_state()` / `__set_current_state()`
- 经典安全写法：**先设置状态，再检查等待条件，再调用 schedule ()**，配合 wait 系列睡眠接口，防止竞态条件。
- wake_up ()：修改进程 state 为 TASK_RUNNING，加入就绪队列，等待调度。

## 4. 进程创建：fork 与写时复制 COW

`fork()` 系统调用，用于创建子进程：

1. 分配新的`task_struct`，复制父进程 task_struct 大部分内容
2. 分配唯一 PID，继承父进程文件描述符、信号处理、权限凭证
3. 复制内存地址空间：现代 Linux 采用**写时复制 COW（Copy-On-Write）**。父子进程初期共享同一份物理页面，页面标记为只读；任意一方修改页面内容时，内核才单独拷贝该页面，避免 fork 瞬间大量内存拷贝开销。
4. 子进程加入就绪队列，等待调度
5. 返回值区分：对父进程返回子进程 PID，对子进程返回 0。

> 
> 扩展：vfork ()，不拷贝地址空间，子进程直接复用父进程内存，子进程 exec 或 exit 前父进程阻塞。

## 5. 进程调度基础

Linux 调度类别对比表

表格

| 调度类 | 策略 | 适用进程 | 核心机制 |
| --- | --- | --- | --- |
| CFS | SCHED_OTHER | 普通用户进程 | vruntime 虚拟运行时间，保证公平 |
| RT | SCHED_FIFO | 实时进程 | 先进先出，不主动让出 CPU |
| RT | SCHED_RR | 实时进程 | 时间片轮转 |

- 抢占机制：支持内核抢占，高优先级任务到来，可以抢占当前正在运行进程，打断执行。
- 调度时机：时间片耗尽、进程主动 sleep、中断返回、新高优先级进程就绪。

## 6. 线程：轻量级进程 LWP

线程是**CPU 调度的基本单位**，Linux 内核中线程本质是共享 mm 的轻量级进程。

表格

| 项目 | 共享资源 | 线程私有资源 |
| --- | --- | --- |
| 同进程多线程 | 虚拟地址空间、fd、信号、uid/gid | 栈、寄存器、TLS、task_struct |

线程切换只需要切换寄存器、栈，不需要切换页表，开销远小于完整进程切换。

## 7. 进程终止与僵尸进程回收

进程调用 exit_group () 退出：释放内存、关闭打开文件、将状态置为 EXIT_ZOMBIE，保留 task_struct。
父进程调用`wait()` / `waitpid()`读取子进程退出码，内核释放 task_struct，子进程变为 EXIT_DEAD。
如果父进程提前退出，孤儿进程会被 init 进程收养，由 init 负责 wait 回收，避免僵尸堆积。

## 8. 小结

`task_struct`是 Linux 内核管理进程的核心 PCB；fork+COW、进程状态流转、CFS 调度、僵尸进程回收是进程管理核心实现；区分进程（资源分配单位）与线程（调度单位），理解内核如何通过链表统一管理系统全部进程。
