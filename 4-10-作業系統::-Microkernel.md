Mircokernel (微核心)是作業系統核心架構的一種，其設計理念是盡可能的精簡作業系統核心的體積，只保留最必要的基礎功能:
- 記憶體管理
- 系統呼叫
- 行程間通訊
- 執行緒管理

![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/67/OS-structure.svg/1200px-OS-structure.svg.png)
從上圖可以清楚看到 Microkernel 與 monolithic kernel 的差異， Microkernel 大量的精簡 Kernel 的工作，將檔案系統、設備驅動都挪到了 User space 並利用了 IPC 讓這些行程能夠做溝通。

本篇文會向大家介紹 Microkernel 的歷史與應用場景。
## Microkernel 的歷史
Microkernel 必定是多執行緒的，觀測其歷史可以得知 Microkernel 的發展分成了三個世代:
### 第一代 Microkernel
第一代的 Microkernel 只將部分功能挪到 User space 上面，其 system call 的數量與原始碼規模都還是遠比第二代要來的多。
其代表為 Mach (它是 GNU HURD 與 Mac OS X 採用的作業系統核心)。
### 第二代 Microkernel
提供最基本的 OS 服務，其典型代表是 BlackBerry 黑莓機採用的 QNX，此外， L4 Microkernel 也是著名的代表之一。
### 第三代 Microkernel
其代表為 seL4 Microkernel ，它將記憶體管理的機制也丟到了 User space 當中，比起前一代，它擁有了更優異的 IPC Performance 以及更少量的 system call 。
### IPC Performance
![](https://hackpad-attachments.s3.amazonaws.com/ntuoss.hackpad.com_wwvr6jaOay3_p.571700_1456711477265_undefined)
## Reference
- [維基百科](https://zh.wikipedia.org/wiki/%E5%BE%AE%E5%85%A7%E6%A0%B8)
- [COMP9242 Advanced OS](https://www.cs.hs-rm.de/~kaiser/1717_aos/09-ukinternals.pdf)
- [淺談 Microkernel 設計和真實世界中的應用](https://hackmd.io/@sysprog/microkernel-design)