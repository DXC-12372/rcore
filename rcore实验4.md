# 实验4

> 注：部分的变量类型转换、拿锁的过程等可能跳过，和实验3重复的部分省略，为了更好理解，涉及到的代码只部分粘贴或只是伪代码

代码模块顺序：linker.ld → mm::init() → trap::init() → task::run_first_task() → 陷入 → 切换 / 系统调用

过程中内存变化：①划分物理空间 → ②堆初始化（静态数组）→ ③帧分配器接管 ekernel 之后部分 → ④new_kernel（内核各段 + ekernel..MEMORY_END 恒等映射 + 跳板） → ⑤from_elf 建独立用户空间（ELF/用户栈/堆/TrapContext/跳板）→ ⑥每个任务向内核空间加内核栈映射

## linker.ld 划分物理空间

```
BASE_ADDRESS = 0x80200000;
.text : {
        *(.text.entry)内核启动入口
        . = ALIGN(4K);
        strampoline = .;
        *(.text.trampoline);跳板页，独占一页且 __alltraps 位于页首
        . = ALIGN(4K);
        *(.text .text.*)内核其他代码
}
.rodata只读常量const/static
.data 可变常量有初始值
.bss : {
        *(.bss.stack)预留内存，上电后 entry.asm 会把 sp 设到栈顶
        sbss_with_stack = .;
        *(.bss .bss.*)包含[0; KERNEL_HEAP_SIZE]堆内存，初始化全为0
        ebss = .;
    }
ekernel = . 以上为内核镜像（初始化FRAME_ALLOCATOR时从这里开始）
```

### 此时的物理空间分布

0x80200000  BASE_ADDRESS 内核镜像起始

```
┌───────────────────────┐
│ .text                 │
│   ├─ .text.entry      │  上电执行的第一条指令 _start
│   ├─ .text.trampoline │  跳板页汇编 __alltraps / __restore
│   └─ .text .text.*    │  内核其余 Rust 代码
├───────────────────────┤
│ .rodata               │  const / static 只读常量
├───────────────────────┤
│ .data                 │  有初始值的可读写全局变量
├───────────────────────┤
│ .bss                  │  文件中不占空间，运行时清 0
│   ├─ .bss.stack       │  内核启动栈，entry.asm 把 sp 设到栈顶
│   └─ .bss .bss.*      │  含 [0; KERNEL_HEAP_SIZE] 内核堆预留空间
├───────────────────────┤  ← ekernel = .（内核镜像结束）
│ 空闲物理内存          │  FRAME_ALLOCATOR 从此处开始管理空闲页
│                       │
└───────────────────────┘  ← MEMORY_END = 0x8800_0000（物理内存最大地址）
```

## mm::init()

→ init_heap（内核堆）  
→ init_frame_allocator（帧分配器）  
→ KERNEL_SPACE  
→ exclusive_access 拿到内核的 MemorySet（内核地址空间全局唯一；内核各段与 ekernel..MEMORY_END 恒等映射在低 256GiB，跳板在高 256GiB，各任务内核栈要到阶段⑥才逐个追加；用户页表不映射内核空间）

### 1. init_heap（初始化堆空间）

-> HEAP_ALLOCATOR（LockedHeap结构体实例（Mutex<Heap>）empty新建空分配器）  
->lock拿到Heap

```
{
free_list: [linked_list::LinkedList; 32]，空闲链表数组，一个索引对应一个链表LinkedList
head: *mut usize，链表头（节点1的地址，指向节点1）
节点1存在堆空间，是节点2的地址，指向节点2。以此类推，直到节点的值是null，一条链结束
user: usize,   用户申请大小
allocated: usize,  实际分配大小
total: usize, 堆总大小
}
```

->init（\&mut self，start，size ）在空分配器里插入初始堆空间  
->add_to_heap(\&mut self, mut start mut end){ 用KERNEL_HEAP_SIZE入参，把预留的空间交给堆分配器（挂进free_list）}

### 2. init_frame_allocator

-> FRAME_ALLOCATOR（空分配器实例；lazy_static 全局量未初始化时为零值、位于 .bss，Arc::new 出的实例放在内核堆上，故必须先 init_heap）

```
->exclusive_access 拿到 StackFrameAllocator  {
    current: usize, 当前要分配的物理页(下一个空页)
    end: usize, 管理区间末
    recycled: Vec<usize>, 被回收的页号
}
```

->init(ekernel内核镜像末向上取整得到下一页(页对齐不影响ekernel), MEMORY_END自定义物理空间末向下取整得到上一页物理页(页对齐不能超出end) )

#### 分配器工作过程

frame_alloc（分配物理页）

```
{
 FRAME_ALLOCATOR.exclusive_access()
->StackFrameAllocator.alloc分配空闲物理页帧1.从recycled拿页  2.回收栈空,current=end,null  3. ppn=current,current+1(新分配)
-> .map(FrameTracker::new)
{
ppn->pa->4096字节切片->清空物理页->包装到FrameTracker
}
为什么把ppn包装在FrameTracker：
ppn是一个数字类型（可以copy）不实现drop，而ppn指向的物理页需要实现drop；如果直接给ppn实现drop，ppn又copy给其他变量，会导致多次drop而内存崩溃；所以把ppn包装到结构体（不实现copy），再给FrameTracker结构体实现drop
FrameTracker销毁时自动执行drop-> frame_dealloc回收物理页
}
```

frame_dealloc(ppn: PhysPageNum)回收物理页

```
{StackFrameAllocator.dealloc(ppn)如果物理页未分配或已经回收panic
recycled.push（ppn）回收到Vec回收栈
}
```

### 3. KERNEL_SPACE（初始化内核虚拟空间）

-> exclusive_access拿到MemorySet (可以看作是虚拟空间的管理器；内核和每一个用户程序各有独立地址空间，内核地址空间全局唯一，但不映射进用户页表)

```
{
page_table: PageTable,(三级页表,交给mmu,mmu进行翻译)
{
    root_ppn: PhysPageNum,根页表的物理页号(一级页表)
    frames: Vec<FrameTracker>,全部页表帧：根页表 + 各级中间页表，每张页表 512 项
}
areas: Vec<MapArea>,(记录虚拟空间的空间分配情况,多块不连续) 其中一块:
{
    vpn_range: VPNRange,(l,r)空间首地址,尾地址
    data_frames: BTreeMap<VirtPageNum, FrameTracker>,虚拟页号-物理页号（BTree：root 下挂 (V1,P1)/(V2,P2)，再往下是 (V3,P3)~(V6,P6)）
    map_type: MapType,映射类型(恒等ppn=vpn / 动态)
    map_perm: MapPermission,权限
}
}
```

#### MemorySet::new_kernel() 构造内核虚拟空间

```
{1. new_bare()构造空MemorySet
2. 建立跳板页映射map_trampoline()->page_table.map(vpn，ppn，flags)
  参数
  {
  TRAMPOLINE跳板页虚拟地址，into（）转换成虚拟页；64位最高页 0xFFFF_FFFF_FFFF_F000 ~ 0xFFFF_FFFF_FFFF_FFFF
  PhysAddr::from(strampoline as usize).into()从链接脚本中拿物理地址标签，转换成物理页
  R，X允许读和执行  }
  -> find_pte_create(vpn).unwrap()拿vpn遍历PageTable查找对应页表项，路径上不存在的中间页表由frame_alloc()分配物理页创建，并把新页表帧的物理页号回填进上一级页表项
  *pte = PageTableEntry::new（）在叶子页表项中写入物理页和标志位R，X，V
3. 把内核镜像各段恒等映射到内核虚拟空间（MapType::Identical，va=pa），按段设置权限：
   .text = R|X；.rodata = R；.data/.bss = R|W（均无 U）
4. 把 ekernel..MEMORY_END 的物理内存恒等映射到内核虚拟空间（R|W），使内核开启分页后仍能直接访问空闲物理页
memory_set.push
{
map_area.map->map_one范围内循环-> page_table.map建立页表映射mmu查看
如果有data-> map_area.copy_data把data（&[u8]）复制到刚映射的物理页上
areas.push(map_area) 插入Vec<MapArea>进程自己检查、维护
}
}
```

#### 此时的内核虚拟空间

```
低地址  0x80200000
┌──────────────────────┐
│ .text                │  RX
│ .rodata              │  R
│ .data                │  RW
│ .bss                 │  RW
├──────────────────────┤
│ ekernel ~ MEMORY_END │  R|W，物理内存恒等映射
├──────────────────────┤
│ （空洞）             │  未映射；各任务内核栈在阶段⑥才逐个追加到跳板下方
├──────────────────────┤
│ Trampoline           │  RX，0xFFFF_FFFF_FFFF_F000
└──────────────────────┘  高地址
```

```
->activate()
{
page_table.token()->8usize << 60 | self.root_ppn.0拼接得到satp值
写入satp寄存器切换页表系统(内核虚拟空间),清理TLB缓存
}
```

## trap::init()：陷入初始化

```
-> set_kernel_trap_entry设置入口为内核陷入入口
__trap_from_kernel:
 la sp, __emergency_end
 j trap_from_kernel
初始化过程为内核态，此后若在内核中再次陷入，会加载应急栈并跳转到 trap_from_kernel；后者直接 panic（ch4 简化了 S→S 陷入处理）
```

## task::run_first_task()

```
-> TASK_MANAGER(TaskManager实例,管理所有用户进程)
TaskManager {
    num_app: usize, 任务数量
    inner: UPSafeCell<TaskManagerInner>, TaskManagerInner {
    tasks: Vec<TaskControlBlock>,任务表单-> TaskControlBlock任务控制块,记录一个任务的情况 {
    pub task_cx: TaskContext,任务上下文，作为字段保存在 TCB 内（内核堆），初始 sp 指向当前任务内核栈顶
    pub task_status: TaskStatus,状态(运行/就绪/未初始化/退出)
    pub memory_set: MemorySet,任务的专属虚拟空间
    pub trap_cx_ppn: PhysPageNum,TrapContext 所在物理页的物理页号；TrapContext 位于应用地址空间次高页，内核通过该物理页号访问
    pub base_size: usize,用户栈顶（0x0 到用户栈顶的字节数，ch4 中未使用）
    pub heap_bottom: usize,堆底
    pub program_brk: usize,堆顶 (堆向上增长,初始堆为空,堆顶等于堆底)
}
current_task: usize, 正在运行的程序
}
}
```

#### 新建一个 TaskControlBlock 过程 new(elf_data: &[u8], app_id: usize)

1. (memory_set, user_sp, entry_point) = MemorySet::from_elf(elf_data)
2. trap_cx_ppn（要获得陷入上下文物理页号）地址常量->vpn  
   -> memory_set. translate查询PageTable返回Some（pte页表项）->得到ppn
3. 任务状态：就绪
4. 内核栈顶 = 跳板地址 - app_id *（KERNEL_STACK_SIZE + PAGE_SIZE）；内核栈底 = 栈顶 - KERNEL_STACK_SIZE
5. 向内核的虚拟空间KERNEL_SPACE加上这个内核栈映射1分配物理页帧，2建立映射

#### 此时的内核空间

```
低地址
┌──────────────────────┐
│ .text                │
│ .rodata              │
│ .data                │
│ .bss                 │
├──────────────────────┤
│ ekernel ~ MEMORY_END │  R|W，恒等映射物理内存
├──────────────────────┤
│ （空洞）             │  未映射
├──────────────────────┤
│ 各任务内核栈         │  R|W，每一个用户一个，用保护页分割
├──────────────────────┤
│ Trampoline           │  最高页 0xFFFF_FFFF_FFFF_F000
└──────────────────────┘  高地址
```

TCB::new 续（接上面步骤 1–5）：

1. task_cx{ ra：存函数入口，就绪态随时准备运行  
   ->trap_return返回用户态{stvec切换用户陷入入口\_\_alltraps；准备用用户陷入上下文，用户根页表satp值；restore恢复}  
   内核栈：当前任务自己的内核栈顶  
   寄存器s：全0  
   }
2. base_size、堆顶、堆底 = user_sp（用户栈顶）
3. trap_cx = \&mut trap_cx（trap_cx_ppn->get_mut）；解引用，init上下文{入口（sepc）；用户栈（x2）；内核根页表（kernel_satp）；内核栈（同第4步）；trap_handler入口函数 }

### 第1步补充：MemorySet::from_elf(elf_data) 构造用户的虚拟空间

```
{新建MemorySet；建立跳板页映射（与内核相同）
映射elf：遍历 LOAD 型 program header，权限由 ph.flags() 转换而来并默认带 U
映射用户栈
栈底=elf末加PAGE_SIZE（保护页）；栈顶=栈底+USER_STACK_SIZE（栈大小）
memory_set.push（Framed动态映射；R，W，U权限）
映射堆，堆顶=堆底=栈顶（堆向上增长，堆初始为空）
映射陷入上下文，
范围：TRAP_CONTEXT_BASE（0xFFFF_FFFF_FFFF_E000 = usize::MAX - 2*PAGE_SIZE + 1）~ 跳板页起始地址（0xFFFF_FFFF_FFFF_F000），共 1 页
用户无权访问
返回（虚拟空间，用户栈，用户程序入口）
}
```

#### 此时的用户虚拟空间

```
低地址
┌────────────────────────┐
│ ELF LOAD 段            │  text / rodata / data / bss
├────────────────────────┤
│ Guard Page（无映射）   │  隔开 ELF 和栈，防止栈溢出踩到 ELF
├────────────────────────┤
│ 用户栈 [bottom, top)   │  栈向下：sp 从 top 往 bottom 走
├────────────────────────┤
│ 堆（初始 0 长度 area） │  堆向上：从 stack_top 继续往后扩张
├────────────────────────┤
│ （空洞）               │  通常很大，未映射
├────────────────────────┤
│ TrapContext 页         │  次高页 0xFFFF_FFFF_FFFF_E000
├────────────────────────┤
│ Trampoline 页          │  最高页 0xFFFF_FFFF_FFFF_F000
└────────────────────────┘  高地址
```

注：堆与 TrapContext 之间通常有很大未映射空洞；TrapContext 和跳板位于 64 位地址空间最高两页，并非紧邻堆。

run_first_task();函数执行之前已经完成TaskManager初始化（TCB已建立），此时只需要改  
status改为运行态，拿到task_cx指针给switch上下文切换

## 陷入流程：用户态 U → 内核态 S，硬件自动触发 + 跳板汇编\_\_alltraps + 内核 trap 处理 + 返回\_\_restore

1. 硬件处理——U->S；CPU现场状态写入CSR{ sepc（陷入前pc）；scause（陷入原因）；sstatus（SPP陷入前状态；SPIE中断使能）；pc跳转到stvec（\_\_alltraps）陷入入口
2. \_\_alltraps 汇编——进入用户态时 sscratch 保存的是 TrapContext 地址；陷入后执行 csrrw sp, sscratch, sp，使 sp 指向 TrapContext（此时仍在应用地址空间），保存通用寄存器、sepc、sstatus，并把交换后 sscratch 里的用户栈顶存入 TrapContext 的 x[2]（TrapContext 没有单独的 sscratch 字段）；随后读取 kernel_satp、kernel_sp、trap_handler，将 sp 切到内核栈，写 satp 并 sfence.vma 切到内核地址空间，最后 jr 进入 trap_handler
3. trap_handler——切换陷入入口为内核陷入入口；match scause匹配陷入类型；处理完成进入trap_return——切换陷入入口为用户陷入入口；准备用用户陷入上下文，用户根页表satp值；restore恢复

## 切换流程

### 情况1：程序出错，被动调度

mark_current_exited()——当前任务status改为退出态  
run_next_task—— next任务状态改为运行；TaskManagerInner. current_task = next（find_next_task——从current下一个编号开始遍历map取模循环；find直到下一个Ready态）；current、next上下文指针传给switch交换  
switch——交换current、next上下文（寄存器 <-> TCB 内的 task_cx 字段）

### 情况2：时钟中断，主动调度

set_next_trigger——设置下一次时钟中断（当前时间+时钟频率/中断频率）  
mark_current_suspended()——当前任务status改为就绪态；  
run_next_task……

## 系统调用流程（yield / exit 会在系统调用内直接切走任务）

1. cx.sepc += 4;返回后跳入ecall指令的下一条
2. cx.x[10] = syscall(cx.x[17]a7系统调用号, [cx.x[10]a0, cx.x[11]a1, cx.x[12]a2]三个参数) as usize；syscall 函数的返回值存入 TrapContext 里的 x10，等\_\_restore恢复寄存器，回到用户态，用户程序就能拿到返回值；

## 实验：完成四个系统调用

### 1. sys_get_time(\_ts: *mut TimeVal, \_tz: usize)——从内核向用户写数据

```
//内核态获取当前时间（TimeVal结构体）
let time_us = get_time();
    let tv = TimeVal {
        sec: time_us / 1_000_000,
        usec: time_us % 1_000_000,
    };
//字节指针构造切片(数据源缓冲区)指向内核数据TimeVal
let src: &[u8] = unsafe { core::slice::from_raw_parts(core::ptr::addr_of!(tv) as *const u8, 16) };
//dst Vec<&mut [u8]> 切片数组，每一个切片指向一块物理空间（不连续）
//translated_byte_buffer——翻译虚拟页找到物理页，构造指向物理空间的切片
let dst: alloc::vec::Vec<&mut [u8]> = translated_byte_buffer(current_user_token(), _ts as *const u8, 16);
//循环flatten迭代vec内部切片，enumerate()拿索引和值，把src指向的数据存入dst指向的物理空间
for (i, d) in dst.into_iter().flatten().enumerate() {
        *d= src[i as usize];
}
```


### 2. sys_trace(\_trace_request: usize, \_id: usize, \_data: usize) -> isize

```
//获得当前用户PageTable，查找ppn用
let page_table = PageTable::from_token(current_user_token());
//通过id虚拟地址获得vpn，offset，buf（指向物理地址的切片）
let vpn = VirtAddr(_id).floor();
let offset = VirtAddr(_id).page_offset();
let buf;——只读写一个字节，直接遍历页表找到一个字节物理空间
translated_byte_buffer的作用：翻译连续的一段虚拟空间，处理跨页
if let Some(pte) = page_table.translate(vpn) {
buf = pte.ppn().get_bytes_array();
}
//读，if pte.readable()  返回buf[offset] as isize
//写if pte.writable()  buf[offset] = _data as u8;
//查系统调用次数
current_get_systemcall_count(_id)-> 返回当前任务的systemcall_count
```

### 3. sys_mmap(\_start: usize, \_len: usize)建立映射

前面初始化内核空间用户空间也建立过映射；  
给MemorySet实现方法mmap(\&mut self, start_va, end_va, permission)  
判断不能有重叠（靠后的start不能在靠前的end的前面）

```
if self.areas.iter().any(|area| {
start_va.floor().max(area.vpn_range.get_start())
      < end_va.ceil().min(area.vpn_range.get_end())
}) {  return -1;  }
//新建一个area，建立映射，插入MemorySet
let mut new_area = MapArea::new(start_va, end_va, MapType::Framed, perm);
new_area.map(&mut self.page_table);
self.areas.push(new_area);
```

给TaskManager实现方法current_map_new_area(\&self, \_start, \_len, \_port)  
->获取当前任务块TaskControlBlock.memory_set.mmap  
sys_mmap

1. 判断参数合法

```
if _start & (PAGE_SIZE - 1) != 0 || _port & 0x7 == 0 || _port & !0x7 != 0  {return -1;}
```

1. 调用TaskManager方法current_map_new_area

### 4. sys_munmap(\_start: usize, \_len: usize)解除映射

给MemorySet实现munmap：  
//找到area和下标（用来remove）

```
let Some(idx) = self.areas.iter().position(|area| area.vpn_range.get_start() == vpn_st)
else {return -1;};
let area = &mut self.areas[idx];
```

判断回收的区域不能大于总区域

```
 if area.vpn_range.get_end() < vpn_ed {  return -1;}
```

解除段内映射area.unmap(\&mut self.page_table);  
清除段self.areas.remove(idx);  
给实现current_unmap(\&self, \_start: usize, \_len: usize)  
获取当前任务.memory_set.munmap（）  
sys_munmap

1. 判断页对齐_start & (PAGE_SIZE - 1) != 0
2. 调用TaskManager方法 current_unmap(\_start, \_len)
