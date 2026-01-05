# lab6实验报告
## 练习1
### 调度类结构体 sched_class 的分析
sched_class 结构体定义了一套统一的调度接口，使得操作系统内核能够通过一套通用的代码逻辑来支持不同的调度算法。

函数指针的作用与调用时机 ：
  
  - *void (\*init)(struct run_queue \*rq)* :
    - 作用 ：初始化运行队列（run_queue）。例如在 Round Robin 算法中，初始化链表头；在 Stride 算法中，初始化斜堆。
    - 调用时机 ：在内核启动时的 sched_init() 函数中被调用。
  - *void (\*enqueue)(struct run_queue \*rq, struct proc_struct \*proc)* :
    - 作用 ：将一个进程加入到运行队列中。具体实现取决于算法（如插入链表尾部或插入优先队列）。
    - 调用时机 ：当进程状态变为 PROC_RUNNABLE （如被唤醒 wakeup_proc ）或进程被调度出 CPU 但仍可运行（ schedule 中）时。
  - *void (\*dequeue)(struct run_queue \*rq, struct proc_struct \*proc)* :
    - 作用 ：将一个进程从运行队列中移除。
    - 调用时机 ：当调度器选定了一个进程准备运行时，会将其从队列中取出（ schedule 中）。
  - *struct proc_struct \*(\*pick_next)(struct run_queue \*rq)* :
    - 作用 ：根据调度算法从运行队列中选择下一个要执行的进程（如选择链表头或优先队列中 stride 最小的进程）。
    - 调用时机 ：在 schedule() 函数中，需要决定下一个运行谁时调用。
  - *void (\*proc_tick)(struct run_queue \*rq, struct proc_struct \*proc)* :
    - 作用 ：处理时钟中断事件，通常用于递减当前进程的时间片。如果时间片耗尽，则置 need_resched 标志。
    - 调用时机 ：在时钟中断处理例程中（trap_dispatch->interrupt_handler->sched_class_proc_tick ）。

为什么使用函数指针 ：
  
  - 这是 C 语言中实现 多态 （Polymorphism）的一种方式。
  - 它将 调度器的接口（sched.c）与具体实现（default_sched.c, default_sched_stride.c）解耦 。
  - 内核核心代码 sched.c 只需要调用 sched_class->enqueue 等抽象接口，而不需要知道底层是使用链表还是斜堆。这使得在不修改核心代码的情况下，通过改变 sched_class 指向的实例，就能轻松切换调度算法。
### 运行队列结构体 run_queue 的分析
- Lab5 与 Lab6 的差异 ：
  - Lab5 的 run_queue 可能仅包含 list_entry_t run_list （用于 FIFO 队列）及统计信息。
  - Lab6 的 run_queue 新增了 skew_heap_entry_t *lab6_run_pool 。
- 为什么支持两种数据结构 ：
  - 为了 同时支持多种调度算法 。
  - run_list （链表）是为 Round Robin (RR) 调度器准备的，它只需要简单的 FIFO 操作。
  - lab6_run_pool （斜堆/优先队列）是为 Stride 调度器准备的，它需要高效地O(log N)选出 stride 最小的进程。
  - run_queue 作为通用容器，必须包含所有支持的调度算法所需的数据结构成员。
### 调度器框架函数分析
这些函数在 Lab6 中通过调用 sched_class 的接口实现了与具体算法的解耦：

- sched_init() :
  - 不再硬编码初始化逻辑，而是设置 sched_class = &default_sched_class （或 stride_sched_class），然后调用 sched_class->init(rq) 。这意味着初始化的具体行为由当前生效的调度类决定。
- wakeup_proc() :
  - 当需要唤醒进程时，调用 sched_class_enqueue(proc) ，最终通过 sched_class->enqueue 将进程放入队列。它不需要知道进程是放进了链表还是斜堆。
- schedule() :
  - 核心逻辑变为：
    1. sched_class_enqueue(current) : 如果当前进程还活着，放回队列。
    2. sched_class_pick_next(rq) : 问调度器谁是下一个。
    3. sched_class_dequeue(next) : 把选中的进程拿出来。
  - 整个流程完全不依赖具体的队列实现，实现了逻辑与算法的完全分离。
### 调度器框架的使用流程 调度类的初始化流程
1. 内核入口 ： kern_init() 被调用（在 kern/init/init.c ）。
2. 调度子系统初始化 ： kern_init() 调用 sched_init() 。
3. 绑定调度类 ：在 sched_init() 中，全局变量 sched_class 被赋值为 &default_sched_class （即 Round Robin 调度器）。
4. 初始化队列 ： sched_init() 调用 sched_class->init(rq) 。对于 RR 调度器，这会调用 RR_init() ，它初始化 run_list 链表并将 proc_num 置零。 进程调度流程图与说明
```
graph TD
    A[时钟中断触发 (Hardware Timer IRQ)] --> B[trap() -> interrupt_handler()]
    B --> C[sched_class_proc_tick (current)]
    C --> D[sched_class->proc_tick (e.g., RR_proc_tick)]
    D --> E{时间片耗尽?}
    E -- Yes --> F[current->need_resched = 1]
    E -- No --> G[继续运行]
    F --> G
    G --> H[中断处理返回 (trap函数末尾)]
    H --> I{current->need_resched == 1?}
    I -- Yes --> J[schedule()]
    J --> K[sched_class->enqueue(current)]
    K --> L[sched_class->pick_next()]
    L --> M[sched_class->dequeue(next)]
    M --> N[proc_run(next) // 切换上下文]
```
- need_resched 的作用 ：
  - 它是一个 延迟调度的标志位 。
  - 在中断处理（如时钟中断）中，我们不能直接进行上下文切换（因为当前可能处于临界区或复杂的内核栈状态）。
  - 因此， proc_tick 只是将此标志置为 1。
  - 真正的调度发生在 从中断/异常返回用户态之前 （在 trap() 函数的末尾），检查到该标志位时才调用 schedule() ，从而安全地释放 CPU。 调度算法的切换机制
### 调度算法的切换机制：
1. 需要修改的代码
如果要将默认的 Round Robin (RR) 调度算法切换为 Stride 调度算法，你只需要修改 kern/schedule/sched.c 文件中的 sched_init 函数。

- 文件路径 : kern/schedule/sched.c
- 修改内容 : 将 sched_class 指针指向 stride_sched_class 。
修改前 (使用 RR 调度器):

```
void sched_init(void) {
    list_init(&timer_list);

    // 设置调度算法为默认的 Round 
    Robin
    sched_class = &
    default_sched_class; 

    rq = &__rq;
    rq->max_time_slice = 
    MAX_TIME_SLICE;
    sched_class->init(rq);
    // ...
}
```
修改后 (切换为 Stride 调度器):

```
void sched_init(void) {
    list_init(&timer_list);

    // 切换调度算法为 Stride
    // stride_sched_class 已经在 
    default_sched.h 中声明
    sched_class = &
    stride_sched_class; 

    rq = &__rq;
    rq->max_time_slice = 
    MAX_TIME_SLICE;
    sched_class->init(rq);
    // ...
}
```
注意 : 你不需要手动添加 extern struct sched_class stride_sched_class; ，因为 kern/schedule/default_sched.h 头文件中已经声明了该变量，而 sched.c 已经包含了这个头文件。
 2. 为什么当前设计使得切换变得容易？
这种设计的核心思想是 “机制与策略分离” (Mechanism vs. Policy) 和 “多态” (Polymorphism) 。

- 统一的接口抽象 ( sched_class ) :
   
   - 操作系统内核定义了一套标准的调度接口（ init , enqueue , dequeue , pick_next , proc_tick ）。
   - 无论是什么复杂的调度算法（如 Stride, CFS, O(1)），都必须封装在这些标准接口之后。
   - 代码体现 : kern/schedule/sched.h 中的 struct sched_class 定义。
- 运行时多态 :
   
   - 内核核心代码（如 schedule , wakeup_proc ） 只与 sched_class 指针交互，而不直接调用具体的函数名（如 RR_enqueue ）。
   - 这意味着核心逻辑不需要知道当前具体运行的是哪个算法。只需改变指针的指向，整个内核的调度行为就会随之改变。
   - 代码体现 : kern/schedule/sched.c 中的 sched_class->enqueue(rq, proc) 调用。
- 通用的数据结构容器 ( run_queue ) :
   
   - run_queue 结构体被设计为可以容纳不同算法所需的数据结构。
   - 它既有用于 RR 的链表 ( run_list )，又有用于 Stride 的斜堆指针 ( lab6_run_pool )。
   - 切换算法时，不需要重新定义进程控制块 (PCB) 或队列结构，复用现有的容器即可。
   - 代码体现 : kern/schedule/sched.h 中的 struct run_queue 定义。
   
总结 : 这种设计使得添加新算法只需要编写一个新的.c文件实现接口，并在初始化时更改一行指针赋值即可，完全不需要侵入式地修改内核的核心调度逻辑。
## 练习2
### lab5 与 lab6 中 schedule() 函数的比较与分析
lab5 中的 schedule() 函数：
```
void schedule(void) {
    bool intr_flag;
    list_entry_t *le, *last;
    struct proc_struct *next = NULL;
    local_intr_save(intr_flag);
    {
        current->need_resched = 0;
        last = (current == idleproc) ? &proc_list : &(current->list_link);
        le = last;
        do {
            if ((le = list_next(le)) != &proc_list) {
                next = le2proc(le, list_link);
                if (next->state == PROC_RUNNABLE) {
                    break;
                }
            }
        } while (le != last);
        if (next == NULL || next->state != PROC_RUNNABLE) {
            next = idleproc;
        }
        next->runs++;
        if (next != current) {
            proc_run(next);
        }
    }
    local_intr_restore(intr_flag);
}
```
lab6 中的 schedule() 函数：
```
void schedule(void) {
    bool intr_flag;
    struct proc_struct *next;
    local_intr_save(intr_flag);
    {
        current->need_resched = 0;
        if (current->state == PROC_RUNNABLE) {
            sched_class_enqueue(current);
        }
        if ((next = sched_class_pick_next()) != NULL) {
            sched_class_dequeue(next);
        }
        if (next == NULL) {
            next = idleproc;
        }
        next->runs++;
        if (next != current) {
            proc_run(next);
        }
    }
    local_intr_restore(intr_flag);
}
```
改动分析：
1. 调度策略的抽象与解耦

lab5 的 schedule() 直接遍历全局进程链表 proc_list寻找下一个可运行进程，调度策略硬编码在函数中

lab6 的 schedule() 通过调度器类（sched_class）的接口函数（enqueue、dequeue、pick_next）进行调度，实现了策略与机制的分离

2. 调度器框架的引入

lab6 引入了统一的调度器框架，支持多种调度算法的灵活切换,通过函数指针表实现了面向对象的设计思想，增强了代码的可扩展性

3. 当前进程的处理

lab5 中当前进程不会被重新加入调度队列

lab6 中如果当前进程仍为可运行状态（PROC_RUNNABLE），会调用sched_class_enqueue(current)将其重新加入就绪队列，确保进程能再次获得调度机会

4. 不做改动的后果：
如果不做此改动，将无法实现时间片轮转调度，因为：
- 进程执行完一个时间片后无法重新加入就绪队列尾部
- 无法支持多种调度算法的灵活切换
- 调度逻辑与特定算法耦合，不利于系统扩展
### RR 调度算法函数实现详解
1. RR_init() 函数
```
static void RR_init(struct run_queue *rq) {
    list_init(&rq->run_list);
    rq->proc_num = 0;
    rq->lab6_run_pool = NULL;
}
```
实现思路：初始化就绪队列的数据结构

关键代码说明：
- list_init(&rq->run_list)：初始化循环链表为空
- rq->proc_num = 0：设置队列中进程数为0
- rq->lab6_run_pool = NULL：RR算法不需要优先队列，设为NULL
- 边界处理：确保初始状态为空队列
2. RR_enqueue() 函数
```
static void RR_enqueue(struct run_queue *rq, struct proc_struct *proc) {
    list_add_before(&rq->run_list, &proc->run_link);
    proc->time_slice = rq->max_time_slice;
    proc->rq = rq;
    rq->proc_num++;
}
```
实现思路：将进程插入就绪队列尾部

关键代码说明：
- list_add_before(&rq->run_list, &proc->run_link)：在头节点前插入，相当于插入尾部
- proc->time_slice = rq->max_time_slice：重置进程时间片
- proc->rq = rq：设置进程所属运行队列

链表操作选择原因：
- 使用 list_add_before而非 list_add_after确保FIFO顺序
- 队列为循环链表，头节点前插入即尾部插入
- 边界处理：自动处理空队列情况
3. RR_dequeue() 函数
```
static void RR_dequeue(struct run_queue *rq, struct proc_struct *proc) {
    list_del_init(&proc->run_link);
    if (rq->proc_num > 0) {
        rq->proc_num--;
    }
    proc->rq = NULL;
}
```
实现思路：从就绪队列中移除指定进程

关键代码说明：
- list_del_init(&proc->run_link)：从链表中删除并初始化节点
- rq->proc_num--：更新队列进程数
- proc->rq = NULL：清除进程的队列指针

边界处理：
- 检查 rq->proc_num > 0防止下溢
- 即使进程不在队列中也能安全处理
4. RR_pick_next() 函数
```
static struct proc_struct *RR_pick_next(struct run_queue *rq) {
    if (list_empty(&rq->run_list)) {
        return NULL;
    }
    list_entry_t *le = list_next(&rq->run_list);
    return le2proc(le, run_link);
}
```
实现思路：选择队列头部的进程作为下一个运行进程

关键代码说明：
- list_empty(&rq->run_list)：检查队列是否为空
- list_next(&rq->run_list)：获取头节点的下一个节点（队首）
- le2proc(le, run_link)：通过链表节点获取进程结构体

边界处理：队列为空时返回NULL，由调用者处理

5. RR_proc_tick() 函数
```
static void RR_proc_tick(struct run_queue *rq, struct proc_struct *proc) {
    if (proc->time_slice > 0) {
        proc->time_slice--;
    }
    if (proc->time_slice == 0) {
        proc->need_resched = 1;
    }
}
```
实现思路：每次时钟中断减少时间片，耗尽时请求重新调度

关键代码说明：
- proc->time_slice--：递减时间片
- proc->need_resched = 1：时间片耗尽时设置重调度标志

边界处理：
- 避免时间片减到负值
- 只在时间片为0时设置重调度标志
## OS原理对比
### lab6对应教材知识点

对应内容：进程调度、调度算法、调度器实现

具体章节：进程状态转换中的调度部分、调度算法概念

本实验重要知识点对比分析
1. 调度器框架与策略分离

OS原理知识点：
- 机制与策略分离的设计原则
- 可扩展的调度框架概念
实验实现：
- sched_class结构体定义统一的调度接口
- 函数指针实现多态调度算法
- 调度器框架（schedule()）与具体算法解耦
2. 时间片轮转(RR)调度算法
OS原理知识点：
- 公平调度、防止进程饥饿
- 时间片概念与调度频率
实验实现：
- run_queue管理就绪进程链表
- 时间片递减与重置机制
- need_resched标志触发调度
3. Stride调度算法
OS原理知识点：
与公平份额调度相关概念

实验实现：
- 基于票据(ticket)的优先级表示
- 斜堆数据结构选择最小stride进程
- stride增量与优先级成反比
4. 调度时机与中断处理
OS原理知识点：
- 调度发生的时机（进程阻塞、时间片用完等）
- 中断在调度中的作用

实验实现：
- 时钟中断触发proc_tick
- need_resched标志的检查与设置
- schedule()在适当位置被调用
### OS原理中重要但在lab6中缺失的知识点
1. 完整的进程状态模型
原理重要性：调度决策的基础

缺失内容：
- 阻塞状态的具体原因（I/O等待、同步等待等）
- 状态转换的完整条件
- 挂起状态与交换区管理
2. 实时调度算法
原理重要性：嵌入式系统和关键任务系统的核心

缺失内容：
- 速率单调调度(RMS)
- 最早截止时间优先(EDF)
- 硬实时与软实时的区别
- 可调度性分析

3. 多处理器/多核调度
原理重要性：现代计算机系统的必备能力

缺失内容：
- 负载均衡策略
- 亲和性与缓存考虑
- 同步与通信开销
- 异构核心调度

4. 交互式系统的调度优化
原理重要性：桌面和服务器系统的用户体验关键

缺失内容：
- I/O密集与CPU密集进程的区分
- 响应时间优化策略
- 交互进程的优先级提升

5. 调度器参数调优
原理重要性：实际系统部署的关键技能

缺失内容：
- 时间片大小的选择依据
- 优先级计算与动态调整
- 调度器参数对系统行为的影响
- 自适应调度策略

6. 能耗感知调度
原理重要性：移动设备和数据中心的关键需求

缺失内容：
- 功耗与性能的权衡
- 动态电压频率调整(DVFS)与调度的协同
- 核心休眠与唤醒策略
