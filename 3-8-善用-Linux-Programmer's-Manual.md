Linux man-pages 詳述了 Linux kernel 以及 GNU C library 提供的 user-space API ，其主要分為 8 個章節，章節的主題如下:

1\. User commands (Programs)

2\. System calls


3\. Library calls

4\. Special files (devices)

5\. File formats and configuration files

6\. Games

7\. Overview, conventions, and miscellaneous

8\. System management commands

## 實際案例
UNIX-Like 的作業系統幾乎都內建了 Programmer's Manual ，它可以幫助我們查找 C 語言函式的定義。
假設，我想知道 `sem_init()` 的定義，我們可以直接在終端機輸入:
```
man sem_init
```
![](https://i.imgur.com/vZkWa4a.png)

透過上圖可得知， `sem_init()` 屬於函式庫呼叫，因為其標記為 **SEM_INIT(3)** ，且詳述了它被實作於哪一個函示庫以及該如何使用 (填入函式參數等等)。

## 安裝
如果你無法在 Linux 作業系統查閱 Man pages ，請使用以下命令安裝:
```sh=
$ sudo apt-get install manpages # 涵蓋 GNU/Linux 的基本操作
$ sudo apt-get install manpages-dev # GNU/Linux 的相關 API
$ sudo apt-get install manpages-posix # POSIX 所定義公用程式的方法
$ sudo apt-get install manpages-posix-dev # POSIX 的標頭檔以及函式庫呼叫的方法
```

## 小技巧

1\. 開啟符合關鍵字的 man page:
```sh
man -a keyword
```

2\. 列出符合關鍵字的檔案路徑，並詢問是否要開啟該檔案:
```sh
man -K keyword
```
## Reference
- [man-pages(7) — Linux manual page](https://man7.org/linux/man-pages/man7/man-pages.7.html)
- [Linux C/C++编程手册查阅方法](https://www.shangmayuan.com/a/1c325d76c68f4ed8afb5a46e.html)
