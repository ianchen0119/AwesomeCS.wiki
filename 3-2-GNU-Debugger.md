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
### 設置中斷點


#### 在程式中產生中斷點

透過下面程式碼中的方法，我們可以在程式碼中設置中斷點:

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
