Welcome to AwesomeCS wiki page, this wiki is established by Ian Chen, cause Ian hopes all you guys can know deeper about Computer Science via this wiki page.

![](https://i.imgur.com/Dxhq5DX.png)

> 此 Wiki 尚在構建中，構建進度可以參考 [AwesomeCS/issues/1](https://github.com/ianchen0119/AwesomeCS/issues/1)。

## 緣起
在 2020 年底，隨著推甄告一段落，閒來無事的我看到了一個有趣的東西:由金門大學資工系陳鍾誠教授開源的作業系統專案: [mini risc-v os](https://github.com/cccriscv/mini-riscv-os/blob/master/01-HelloOs/Makefile) 以及麻省理工學院開發的 xv6 os。
在嘗試閱讀專案原始程式碼時，我發現自己對計算機科學領域的認知與 C 語言程式能力都有嚴重的不足。
Jserv 也曾說過本科生的定義:
> 不要強調自己「非本科」，在這個世紀只要沒強度都是非本科。

我想，這世界上最可怕的事情莫過於**知道自己的不足卻坐以待斃**。
就算自己在大學時並不是正資工系也不能作為逃避的藉口，因此我買了幾本書並參考大量文獻，在空閒時研讀、整理成筆記，實踐 [Teach Yourself Computer Science](https://teachyourselfcs.com/) 的精神。

## 主題
本系列文名為**計算機科學之美**，所以它包含了非常廣大的領域，主要應該包含了:
- 數位邏輯: 邏輯閘、數值系統、補數概念。
- 計算機組織: 管線、 CPU 快取、 MMIO 、中斷與異常、冒險 (hazards) 、組合語言。
- 作業系統: 中斷、排程、上下文交換、執行緒、檔案系統...。
- 資工人必須會用的基本工具: `gdb`, `Makefile`, `gcc`, `vim`, `git` 等。

其中，**作業系統**是一門綜合性的 CS 學科。我想，比起直接閱讀，修讀過資料結構與演算法和計算機概論、計算機組織後再來研讀會有更深的感觸。
本系列文會圍繞在 RISC-V 上建構，介紹導讀作業系統原始程式碼所需要的工具、 RISC-V ISA 介紹、作業系統原始程式碼導讀，在介紹 RISC-V 以及計算機組織的相關知識時也會用到 [rv32emu](https://github.com/sysprog21/rv32emu) 的原始程式碼方便解說。

## 受眾

目標讀者需要有以下條件:
- 熟悉 C 語言:
    - 指標操作 (記憶體概念)
    - 前置處理器
    - C 語言的物件導向概念
- 喜愛計算機科學並對其有一定的認知
- 熟悉最基本的資料結構
- [了解發問的正確起手式](https://ithelp.ithome.com.tw/articles/10258042)

## 目錄

本系列文採取**先理論後實作**的策略，先補足計算機科學的基本知識，再探討作業系統設計並嘗試研讀開源專案的原始程式碼。

### 知己知彼百戰百勝
學習 System programming 以及 Operation system 之前，我們需要對計算機有更進一步的認知:
- [一次搞懂 ISA、CISC 與 RISC](https://github.com/ianchen0119/AwesomeCS/wiki/1-1-%E4%B8%80%E6%AC%A1%E6%90%9E%E6%87%82-ISA%E3%80%81CISC-%E8%88%87-RISC)
- [數值系統與補數](https://github.com/ianchen0119/AwesomeCS/wiki/1-2-%E6%95%B8%E5%80%BC%E7%B3%BB%E7%B5%B1%E8%88%87%E8%A3%9C%E6%95%B8)
- [關於計算機，你必須知道的事 -- CPU 快取](https://github.com/ianchen0119/AwesomeCS/wiki/1-3-%E9%97%9C%E6%96%BC%E8%A8%88%E7%AE%97%E6%A9%9F%EF%BC%8C%E4%BD%A0%E5%BF%85%E9%A0%88%E7%9F%A5%E9%81%93%E7%9A%84%E4%BA%8B----CPU-%E5%BF%AB%E5%8F%96)
- [透過數位邏輯電路學習 Bitwise 操作](https://github.com/ianchen0119/AwesomeCS/wiki/1-4-%E9%80%8F%E9%81%8E%E6%95%B8%E4%BD%8D%E9%82%8F%E8%BC%AF%E9%9B%BB%E8%B7%AF%E5%AD%B8%E7%BF%92-Bitwise-%E6%93%8D%E4%BD%9C)
- [透過 RISC-V 模擬器搞懂指令管線化](https://github.com/ianchen0119/AwesomeCS/wiki/1-5-%E9%80%8F%E9%81%8E-RISC-V-%E6%A8%A1%E6%93%AC%E5%99%A8%E6%90%9E%E6%87%82%E6%8C%87%E4%BB%A4%E7%AE%A1%E7%B7%9A%E5%8C%96)
- [淺談分支預測與 Hazards 議題](https://github.com/ianchen0119/AwesomeCS/wiki/1-6-%E6%B7%BA%E8%AB%87%E5%88%86%E6%94%AF%E9%A0%90%E6%B8%AC%E8%88%87-Hazards-%E8%AD%B0%E9%A1%8C)
- [goto die？ 那個 goto 到底能不能用啊？](https://github.com/ianchen0119/AwesomeCS/wiki/1-7-goto-die%EF%BC%9F-%E9%82%A3%E5%80%8B-goto-%E5%88%B0%E5%BA%95%E8%83%BD%E4%B8%8D%E8%83%BD%E7%94%A8%E5%95%8A%EF%BC%9F)
- [IEEE-754 與浮點數運算](https://github.com/ianchen0119/AwesomeCS/wiki/1-8-IEEE-754-%E8%88%87%E6%B5%AE%E9%BB%9E%E6%95%B8%E9%81%8B%E7%AE%97)
- [組譯器與連結器 (上)](https://github.com/ianchen0119/AwesomeCS/wiki/1-9-%E7%B5%84%E8%AD%AF%E5%99%A8%E8%88%87%E9%80%A3%E7%B5%90%E5%99%A8-(%E4%B8%8A))
- [組譯器與連結器 (下)](https://github.com/ianchen0119/AwesomeCS/wiki/1-10-%E7%B5%84%E8%AD%AF%E5%99%A8%E8%88%87%E9%80%A3%E7%B5%90%E5%99%A8-(%E4%B8%8B))

### ISA 是什麼? 能吃嗎?
RISC-V 是由 UC Berkeley 發展的 ISA，其官方規格書僅有 200 多頁的長度，相比 ARM 以及 MIPS，是更容易學習的 ISA，本系列文將利用 RISC-V 讓讀者對計算機組織有更**深入**的暸解。
- [RISC-V::關於基本暫存器](https://github.com/ianchen0119/AwesomeCS/wiki/2-1-RISC-V::%E9%97%9C%E6%96%BC%E5%9F%BA%E6%9C%AC%E6%9A%AB%E5%AD%98%E5%99%A8)
- [RISC-V::RV32I 指令介紹](https://github.com/ianchen0119/AwesomeCS/wiki/2-2-RISC-V::RV32I-%E6%8C%87%E4%BB%A4%E4%BB%8B%E7%B4%B9)
- [RISC-V::中斷與異常處理 -- 異常篇](https://github.com/ianchen0119/AwesomeCS/wiki/2-3-RISC-V::%E4%B8%AD%E6%96%B7%E8%88%87%E7%95%B0%E5%B8%B8%E8%99%95%E7%90%86----%E7%95%B0%E5%B8%B8%E7%AF%87)
- [RISC-V::中斷與異常處理 -- 中斷篇](https://github.com/ianchen0119/AwesomeCS/wiki/2-4-RISC-V::%E4%B8%AD%E6%96%B7%E8%88%87%E7%95%B0%E5%B8%B8%E8%99%95%E7%90%86----%E4%B8%AD%E6%96%B7%E7%AF%87)
- [RISC-V::中斷與異常處理 -- PLIC 介紹](https://github.com/ianchen0119/AwesomeCS/wiki/2-5-RISC-V::%E4%B8%AD%E6%96%B7%E8%88%87%E7%95%B0%E5%B8%B8%E8%99%95%E7%90%86----PLIC-%E4%BB%8B%E7%B4%B9)
- [窺探 ISA 的精妙設計](https://github.com/ianchen0119/AwesomeCS/wiki/2-6-%E7%AA%BA%E6%8E%A2-ISA-%E7%9A%84%E7%B2%BE%E5%A6%99%E8%A8%AD%E8%A8%88)

### 必須要會的實用工具
受到微中子的[拯救資工系學生的基本素養](https://ithelp.ithome.com.tw/users/20103745/ironman/3078)影響，我也整理了一些文章來教大家資工人必須要會的基本工具/技巧。
- [GNU Debugger](https://github.com/ianchen0119/AwesomeCS/wiki/3-2-GNU-Debugger)
- [GNU Compiler Collection](https://github.com/ianchen0119/AwesomeCS/wiki/3-3-GNU-Compiler-Collection)
- [Valgrind](https://github.com/ianchen0119/AwesomeCS/wiki/3-4-Valgrind)
- [Git](https://github.com/ianchen0119/AwesomeCS/wiki/3-1-Git)
- [Makefile](https://github.com/ianchen0119/AwesomeCS/wiki/3-6-Makefile)
- [Vim](https://github.com/ianchen0119/AwesomeCS/wiki/3-7-Vim)
- [善用 Linux Programmer's Manual](https://github.com/ianchen0119/AwesomeCS/wiki/3-8-%E5%96%84%E7%94%A8-Linux-Programmer's-Manual)
- [那些多人混戰的開發經驗談](https://github.com/ianchen0119/AwesomeCS/wiki/3-5-%E9%82%A3%E4%BA%9B%E5%A4%9A%E4%BA%BA%E6%B7%B7%E6%88%B0%E7%9A%84%E9%96%8B%E7%99%BC%E7%B6%93%E9%A9%97%E8%AB%87)

### 學習作業系統，從自幹開始!
以自幹作業系統為目標，學習作業系統的導論並閱讀作業系統的專案原始程式碼理解實作原理。

- [教練，我想自幹作業系統!](https://github.com/ianchen0119/AwesomeCS/wiki/%E6%95%99%E7%B7%B4%EF%BC%8C%E6%88%91%E6%83%B3%E8%87%AA%E5%B9%B9%E4%BD%9C%E6%A5%AD%E7%B3%BB%E7%B5%B1!)
- [UNIX、BSD 與 Linux 的愛恨情仇](https://github.com/ianchen0119/AwesomeCS/wiki/UNIX%E3%80%81BSD-%E8%88%87-Linux-%E7%9A%84%E6%84%9B%E6%81%A8%E6%83%85%E4%BB%87)
- [Hello, OS!](https://github.com/ianchen0119/AwesomeCS/wiki/Hello,-OS!)
- [動態記憶體分配](https://github.com/ianchen0119/AwesomeCS/wiki/%E5%8B%95%E6%85%8B%E8%A8%98%E6%86%B6%E9%AB%94%E5%88%86%E9%85%8D)
- [學習上下文交換](https://github.com/ianchen0119/AwesomeCS/wiki/%E5%AD%B8%E7%BF%92%E4%B8%8A%E4%B8%8B%E6%96%87%E4%BA%A4%E6%8F%9B)
- [關於任務排程](https://github.com/ianchen0119/AwesomeCS/wiki/%E9%97%9C%E6%96%BC%E4%BB%BB%E5%8B%99%E6%8E%92%E7%A8%8B)
- [中斷與異常](https://github.com/ianchen0119/AwesomeCS/wiki/%E4%B8%AD%E6%96%B7%E8%88%87%E7%95%B0%E5%B8%B8)
- [軟體與硬體的距離](https://github.com/ianchen0119/AwesomeCS/wiki/%E8%BB%9F%E9%AB%94%E8%88%87%E7%A1%AC%E9%AB%94%E7%9A%84%E8%B7%9D%E9%9B%A2)
- [淺談檔案系統](https://github.com/ianchen0119/AwesomeCS/wiki/%E6%B7%BA%E8%AB%87%E6%AA%94%E6%A1%88%E7%B3%BB%E7%B5%B1)
- [Shell](https://github.com/ianchen0119/AwesomeCS/wiki/Shell)
- [淺談特權模式與模式切換](https://github.com/ianchen0119/AwesomeCS/wiki/%E6%B7%BA%E8%AB%87%E7%89%B9%E6%AC%8A%E6%A8%A1%E5%BC%8F%E8%88%87%E6%A8%A1%E5%BC%8F%E5%88%87%E6%8F%9B)
- [Microkernel](https://github.com/ianchen0119/AwesomeCS/wiki/Microkernel)
- [實作系統呼叫與簡易的 Shell](https://github.com/ianchen0119/AwesomeCS/wiki/%E5%AF%A6%E4%BD%9C%E7%B3%BB%E7%B5%B1%E5%91%BC%E5%8F%AB%E8%88%87%E7%B0%A1%E6%98%93%E7%9A%84-Shell)


### 並行程式設計 (使用 C 語言)
之前修讀學校開的作業系統時，因為作業要求，用了 Node.js 寫一個非常基礎的多執行緒程式，筆者自認為沒有**真正的搞懂**多執行緒。
剛好藉由這次機會，可以學習多執行緒的同步問題以及使用 POSIX Thread 開發多執行緒程式。

- [PPT in Operating system](https://github.com/ianchen0119/AwesomeCS/wiki/5-1-PPT-in-Operating-system)
- [POSIX Thread 介紹](https://github.com/ianchen0119/AwesomeCS/wiki/5-2-POSIX-Thread-%E4%BB%8B%E7%B4%B9)
- [並行程式的潛在問題(一)](https://github.com/ianchen0119/AwesomeCS/wiki/5-3-%E4%B8%A6%E8%A1%8C%E7%A8%8B%E5%BC%8F%E7%9A%84%E6%BD%9B%E5%9C%A8%E5%95%8F%E9%A1%8C(%E4%B8%80))
- [並行程式的潛在問題(二)](https://github.com/ianchen0119/AwesomeCS/wiki/5-4-%E4%B8%A6%E8%A1%8C%E7%A8%8B%E5%BC%8F%E7%9A%84%E6%BD%9B%E5%9C%A8%E5%95%8F%E9%A1%8C(%E4%BA%8C))
- [並行程式的潛在問題(三)](https://github.com/ianchen0119/AwesomeCS/wiki/5-5-%E4%B8%A6%E8%A1%8C%E7%A8%8B%E5%BC%8F%E7%9A%84%E6%BD%9B%E5%9C%A8%E5%95%8F%E9%A1%8C(%E4%B8%89))

## RTOS associated resource [整理中]
筆者修讀由交通大學張立平老師開設的**嵌入式即時系統**所寫的筆記，希望能夠將 RM 排程算法與相關的估量機制整合至 mini-riscv-os 當中。
### Independent Task Scheduling
- [Rate-Monotonic Scheduling](https://github.com/ianchen0119/AwesomeCS/wiki/Rate-Monotonic-Scheduling)
- [Earliest-Deadline First](https://github.com/ianchen0119/AwesomeCS/wiki/Earliest-Deadline-First)
### UCOSII
- [System concepts](https://github.com/ianchen0119/AwesomeCS/wiki/UCOSII-System-Concepts)

## 推薦教材 & 好文分享

- [「你所不知道的 C 語言」系列講座](https://hackmd.io/@sysprog/c-programming?type=view)
- [成大資工 wiki](http://wiki.csie.ncku.edu.tw/)
- [交大 OCW](https://ocw.nctu.edu.tw/course.php)
- [陳鍾誠的網站](http://ccckmit.wikidot.com/)
- [cplusplus.com](http://www.cplusplus.com/)
- [SystemProgramming Wiki](https://github.com/angrave/SystemProgramming)
- [nctuos](https://grasslab.github.io/osdi/en/labs/lab7.html)
- [我應該怎麼快速掌握 C 語言專案架構](https://hackmd.io/@chenishi/HJlN9J5iQ?type=view)
- [xv6: a simple, Unix-like teaching operating system](https://pdos.csail.mit.edu/6.828/2019/xv6/book-riscv-rev0.pdf)
- [The Adventures of OS: Making a RISC-V Operating System using Rust](https://osblog.stephenmarz.com/index.html)
- [中文電子書 -- 從 RISC-V 處理器到 UNIX 作業系統](https://github.com/riscv2os/riscv2os)

## 特別感謝
- 陳鍾誠教授
感謝陳鍾誠教授願意在平常抽空與我分享作業系統相關的專案，提供了我許多有用的建議。
- Jserv
感謝 Jserv 抽出時間閱讀小弟的拙作，並針對一些專業術語的翻譯提出建議 `<(_ _)>`
- ei498
感謝這位不具名網友協助勘誤內文提出的錯誤論述。
- 耕銘
感謝央大電神在我最初開始編寫文章時就提醒我修正文章中的錯誤內容。

## 關於我
- [AwesomeCS](https://www.facebook.com/AwesomeCS-100681602024246/) 站長
- Google DSC Lead @NCTU 2021
- Deno.tw 版主
- COSCUP 2021 IT Team lead
- SITCON/COSCUP/GDG DevFest/六角學院 講者
- 熱愛計算機科學，略懂網頁全端開發、網頁安全、區塊鏈，目前嘗試將觸角延伸到系統程式上，希望在進入職場前具備垂直整合的能力。
- 因為興趣接觸全端開發以及系統程式，卻準備做 5G 研究的碩一新生。

文章相關問題或勘誤歡迎留言或是發信到我的信箱: `ychen.desl@gmail.com`。
