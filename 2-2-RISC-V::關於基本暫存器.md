前一篇文章向讀者介紹了 RV32I 的指令操作，在我們寫組合語言時除了需要了解指令以外，我們還須熟悉處理器中多種暫存器的用途。

下方列表列舉了 RISC-V 處理器中的常見的暫存器:

| Register | ABI Name | Description | Preserved across call? |
| -------- | -------- | -------- |-------- |
| x0     | zero | Hard-wired zero | - |
| x1 | ra | Return Address | No |
| x2 | sp | Stack pointer | Yes |
| x3 | gp | Global pointer | - |
| x4 | tp | Thread pointer | - |
| x5 | t0 | Temporary/alternate link register | No     |
| x6-7 | t1-t2 | Temporaries | No |
| x8 | s0/fp | Saved register/frame pointer | Yes     |
| x9 | s1 | Saved register | Yes |
| x10-11 | a0-1 | Function arguments/return values | No     |
| x12-17 | a2-7 | Function arguments | No |
| x18-27 | s2-11 | Saved registers | Yes |
| x28-31 | t3-6 | Temporaries | No |

> 如果 `Preserved across call` 為 yes ，代表該暫存器的內容值在函式被呼叫前後應該保持一致。
> 反之 (`Preserved across call` 為 no)，則代表該暫存器在呼叫函式之前需先將其內容值存放至 stack 中，因為呼叫函式所返回的值會被存放到該暫存器中。

針對上圖，筆者針對一些可能會有疑問的點進行補充:

- x0 暫存器
  x0 暫存器的數值為 0 且無法更動，我們可以利用他做到類似 mov 的作用:
  ```assembly=
  add a0 a1, x0  # a0 = a1
  ```
- Return Address
  Return Address 存放函式執行結束時返回的位置，假設，有兩個函式 a,b : 
  ```
  main() -> a()
  a() -> b()
  ```
  因為 main 函式呼叫了函式 a ，當函式 a 執行時 ra 暫存器便會指向 main 的位置。
  不過，如果函式 a 中呼叫了函式 b ，在呼叫之前我們必須將函式 a 的 return address 儲存到其他地方，避免 ra 暫存器被函式 b 複寫後無法返回到 main() 繼續執行。
- Stack pointer
  每個 Process 都會有屬於自己的區域變數，這些變數會被存放在 Stack 中， Stack pointer 會指向 Stack 中屬於此 Process 的位址。
  > 需要注意的是: 
  > sp 暫存器為 Callee save，當被呼叫的函式修改 sp 暫存器的內容之前，必須先將內容保存下來，並在函式返回前恢復原本的值。

- Function args: a0-a7 (x10-x17)
  a0-a7 共 8 個暫存器可供我們用於存取函式的參數值，當我們呼叫函式時，函式的參數會依序的存放到這些暫存器中。
- Return values: a0-a1
  a0, a1 暫存器除了會被當作 args 使用，當函式需要有 return value 時，我們可以將 return value 存放至 a0 與 a1 暫存器，供其他函式取得返回值。

## Reference

- [RISC-V 指令集架構介紹 - Integer Calling convention](https://tclin914.github.io/77838749/)
- [RISC-V 中文手冊](http://crva.ict.ac.cn/documents/RISC-V-Reader-Chinese-v2p1.pdf)
