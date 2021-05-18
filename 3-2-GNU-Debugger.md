GNU Debugger ， 簡稱 **GDB** ，是 GNU 軟體系統中的除錯器，由於其具有可移植的優點，在現今的主流處理器架構與作業系統平台上都可以看見 GDB 的身影。

### 使用 GDB 進行除錯

如果要使用 GDB 對 C 程式進行除錯，需要在編譯時添加 `-g` 參數:
```shell=
$ gcc main.c -g -o main
```
等到 gcc 編譯完成後，我們便可以使用 gdb 打開可執行檔案進行除錯:
```shell=
gdb ./main
```
使用 `-g` 產生除錯訊息會大大的增加應用程式的檔案大小，一般在發佈應用程式時是不會以 `-g` 參數編譯的。
除錯完成後，我們可以使用 `strip` 指令清掉應用程式中的除錯資訊:
```shell=
strip main
```

### 常見指令
gdb 的常見指令如下:
- help `h`: 顯示指令簡短說明，如: `help breakpoint` 。
- file: 開啟檔案，等同於 `gdb filename` 。
- run `r`: 繼續或是重新執行程式。
- kill: 中止執行中的程式。
- backtrace `bt`: 追蹤 Stack ，會顯示出上層所有 frame 的簡略資訊。
- print `p`: 印出變數內容。
- list `l`: 印出程式碼。
- whatis：印出變數的型態。例： whatis i，印出變數 i 的型態。
- breakpoint `b`, `bre`, `break`: 設定中斷點
  - 使用 `info breakpoint` 或是 `info b` 查看已設定了哪些中斷點。
  - 在程式被中斷後，使用 `info line` 來查看正停在哪一行。
- continue `c`, `cont`: 由目前中斷的地方開始繼續執行。
- frame: 顯示正在執行的行數、副程式名稱、及其所傳送的參數等等 frame 資訊。
     　frame 2: 看到 #2，也就是上上一層的 frame 的資訊。
- next `n`: 單步執行，但遇到 frame 時不會進入 frame 中單步執行。
- step `s`: 單步執行。但遇到 frame 時則會進入 frame 中單步執行。
- until: 直接跑完一個 while 迴圈。
- return: 中止執行該 frame（視同該 frame 已執行完畢），
      　並返回上個 frame 的呼叫點。功用類似 C 裡的 return 指令。
- finish: 執行完這個 frame。當進入一個過深的 frame 時，如：C 函式庫，
      　可能必須下達多個 finish 才能回到原來的進入點。
- up: 直接回到上一層的 frame，並顯示其 stack 資訊，如進入點及傳入的參數等。
- `up 2`: 直接回到上三層的 frame，並顯示其 stack 資訊。
- down: 直接跳到下一層的 frame，並顯示其 stack 資訊。
  > 必須使用 up 回到上層的 frame 後，才能用 down 回到該層來。

- display: 在遇到中斷點時，自動顯示特定變數的內容。
- undisplay: 取消 `display` 。
- commands: 在遇到中斷點時要自動執行的指令。
- info: 顯示一些特定的資訊，如： 
  - `info break` 顯示中斷點，
  - `info share` 顯示共享函式庫資訊。
- disable: 暫時關閉某個 breakpoint 或 display 。
- enable: 將被暫時關閉的功能啟用。
- clear/delete: 刪除某個 breakpoint 。
- set: 設定特定參數，如: `set env` 設定/修改環境變數。
- unset: 取消特定參數，如: `unset env` 刪除環境變數。
- show: 顯示特定參數。如: `show environment` 顯示環境變數。
- attach PID: 載入已執行中的程式以進行除錯。其中的 PID 可由 ps 指令取得。
- detach PID: 釋放 attached program。
- shell: 執行 Shell 指令，例如: `shell ls` 會呼叫 shell 並執行 ls 指令。
- quit: 離開 gdb 。
- `<Enter>`: 直接執行上個指令。

### 在程式中產生中斷點

除了可以使用 `b` 設定中斷點外，透過下面程式碼中的方法，我們同樣可以在程式碼中設置中斷點:

```c
int main() {
    int val = 1;
    val = 42;
    asm("int $3"); // set a breakpoint here
    val = 7;
}
```
不只如此，我們還可以利用前置處理器讓除錯變得更容易:
```c
int main() {
    int val = 1;
    val = 42;
#ifdef DEBUG
    asm("int $3"); // set a breakpoint here
#endif
    val = 7;
}
```

```shell=
$ gcc main.c -g -DDEBUG -o main 
gdb ./main
(gdb) r
[...]
Program received signal SIGTRAP, Trace/breakpoint trap.
main () at main.c:6
6	    val = 7;
(gdb) p val
$1 = 42
```



#### Checking memory content

http://www.delorie.com/gnu/docs/gdb/gdb_56.html

For example,

```c
int main() {
    char bad_string[3] = {'C', 'a', 't'};
    printf("%s", bad_string);
}
```

```sh
$ gcc main.c -g -o main && ./main
$ Cat ZVQ� $
```

```sh
(gdb) l
1	#include <stdio.h>
2	int main() {
3	    char bad_string[3] = {'C', 'a', 't'};
4	    printf("%s", bad_string);
5	}
(gdb) b 4
Breakpoint 1 at 0x100000f57: file main.c, line 4.
(gdb) r
[...]
Breakpoint 1, main () at main.c:4
4	    printf("%s", bad_string);
(gdb) x/16xb bad_string
0x7fff5fbff9cd:	0x63	0x61	0x74	0xe0	0xf9	0xbf	0x5f	0xff
0x7fff5fbff9d5:	0x7f	0x00	0x00	0xfd	0xb5	0x23	0x89	0xff

(gdb)
```

Here, by using the `x` command with parameters `16xb`, we can see that starting at memory address `0x7fff5fbff9c` (value of `bad_string`), printf would actually see the following sequence of bytes as a string because we provided a malformed string without a null terminator.

```0x63 0x61 0x74 0xe0 0xf9 0xbf 0x5f 0xff 0x7f 0x00```

## Reference
- [[轉貼]GDB 介紹](https://b8807053.pixnet.net/blog/post/336154079-%5B%E8%BD%89%E8%B2%BC%5Dgdb-%E4%BB%8B%E7%B4%B9)
- [SystemProgramming](https://github.com/angrave/SystemProgramming)
- [Debugging Under Unix: gdb Tutorial](http://www.cs.cmu.edu/~gilpin/tutorial/)
