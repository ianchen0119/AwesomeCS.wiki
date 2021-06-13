### PIC
PIC (Programmable Interrupt Controller) 是一個特殊用途的電路，可以幫助處理器處理不同來源的(同時)發生的中斷請求。它有助於確定 IRQ 的優先級，讓 CPU 執行切換到最合適的中斷處理程序。
### Interrupt
先重新複習 RISC-V 的中斷種類，可細分為幾大項:
- Local Interrupt
  - Software Interrupt
  - Timer Interrupt
- Global Interrupt
  - External Interrupt

各種中斷的 Exception Code 也都有被規格書詳細的定義:

![](https://camo.githubusercontent.com/9f3e34c3f929a4b693a1c198586e0a67c78f8e3d42773fafde0746355196030d/68747470733a2f2f692e696d6775722e636f6d2f7a6d756b6e51722e706e67)

> Exception code 會被紀錄在 mcause 暫存器當中。

若我們要讓運行在 RISC-V 中的系統程式支援中斷處理，也需要設定 MIE Register 的域值:
```c=
// Machine-mode Interrupt Enable
#define MIE_MEIE (1 << 11) // external
#define MIE_MTIE (1 << 7)  // timer
#define MIE_MSIE (1 << 3)  // software
// enable machine-mode timer interrupts.
w_mie(r_mie() | MIE_MTIE);
```
### PLIC
大致複習了先前介紹的中斷處理後，讓我們回到本文的重點: **PLIC** 來看。
PLIC (Platform-Level Interrupt Controller) 就是為了 RISC-V 平台所打造的 PIC 。
實際上，會有多個中斷源(鍵盤、滑鼠、硬碟...)接上 PLIC ， PLIC 會判別這些中斷的優先級，再分配給處理器的 Hart (RISC-V 中 hardware thread 的最小單位) 進行中斷處理。
### IRQ
> 在電腦科學中，中斷是指處理器接收到來自硬體或軟體的訊號，提示發生了某個事件，應該被注意，這種情況就稱為中斷。 通常，在接收到來自外圍硬體的非同步訊號，或來自軟體的同步訊號之後，處理器將會進行相應的硬體／軟體處理。發出這樣的訊號稱為進行中斷請求 (IRQ) 。 -- wikipedia

以 Qemu 中的 RISC-V 虛擬機器 - Virt 為例，它的[原始碼](https://github.com/qemu/qemu/blob/master/include/hw/riscv/virt.h)就定義了不同中斷的 IRQ :
```c=
enum {
    UART0_IRQ = 10,
    RTC_IRQ = 11,
    VIRTIO_IRQ = 1, /* 1 to 8 */
    VIRTIO_COUNT = 8,
    PCIE_IRQ = 0x20, /* 32 to 35 */
    VIRTIO_NDEV = 0x35 /* Arbitrary maximum number of interrupts */
};
```
當我們在撰寫作業系統時，就可以利用 IRQ 的代號去判別外部中斷的類型，達成鍵盤輸入、磁碟讀寫的問題，關於這些內容，筆者會在之後的文章做更深入的介紹。
### PLIC 的 Memory Map
至於我們到底該如何與 PLIC 進行溝通呢?
PLIC 是採取 Memory Map 的機制，它會將一些重要的資訊映射到 Main Memory 當中，如此一來，我們就可以透過存取記憶體的方式做到與 PLIC 的溝通。
我們可以繼續看到 [Virt 的原始碼](https://github.com/qemu/qemu/blob/master/hw/riscv/virt.c) ，它定義了 PLIC 的虛擬位置:
```c=
static const MemMapEntry virt_memmap[] = {
    [VIRT_DEBUG] =       {        0x0,         0x100 },
    [VIRT_MROM] =        {     0x1000,        0xf000 },
    [VIRT_TEST] =        {   0x100000,        0x1000 },
    [VIRT_RTC] =         {   0x101000,        0x1000 },
    [VIRT_CLINT] =       {  0x2000000,       0x10000 },
    [VIRT_PCIE_PIO] =    {  0x3000000,       0x10000 },
    [VIRT_PLIC] =        {  0xc000000, VIRT_PLIC_SIZE(VIRT_CPUS_MAX * 2) },
    [VIRT_UART0] =       { 0x10000000,         0x100 },
    [VIRT_VIRTIO] =      { 0x10001000,        0x1000 },
    [VIRT_FW_CFG] =      { 0x10100000,          0x18 },
    [VIRT_FLASH] =       { 0x20000000,     0x4000000 },
    [VIRT_PCIE_ECAM] =   { 0x30000000,    0x10000000 },
    [VIRT_PCIE_MMIO] =   { 0x40000000,    0x40000000 },
    [VIRT_DRAM] =        { 0x80000000,           0x0 },
};
```
每一個 PLIC 的中斷源都會由一個暫存器作為代表，將 `PLIC_BASE` 加上暫存器的偏移量 `offset`我們就可以知道暫存器映射到主記憶體的位置。
```
0xc000000 (PLIC_BASE) + offset = Mapped Address of register
```

## Reference
- [Step by step, learn to develop an operating system on RISC-V](https://github.com/plctlab/riscv-operating-system-mooc)
- [Qemu](https://github.com/qemu/qemu)
