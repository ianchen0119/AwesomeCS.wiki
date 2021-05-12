西元 2002 年， Linux kernel 的主要貢獻者 - Linus Torvalds 為了更方便的維護 Linux kernel 的原始碼，開始為其打造版本控制系統，也就是當今廣為人知的 Git 。
> The name "git" was given by Linus Torvalds when he wrote the very first version. He described the tool as "the stupid content tracker" and the name as (depending on your way):
> - random three-letter combination that is pronounceable, and not actually used by any common UNIX command. The fact that it is a mispronunciation of "get" may or may not be relevant.
> - "global information tracker": you're in a good mood, and it actually works for you. Angels sing, and a light suddenly fills the room.
> - stupid. contemptible and despicable. simple. Take your pick from the dictionary of slang.

## Git 的資料流與儲存層

![](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d8/Git_operations.svg/600px-Git_operations.svg.png)
> 圖片取自維基百科。

- 本地數據庫
  - 工作目錄
    一般來說，工作目錄就是指你的專案資料夾，假設專案尚未使用 Git 進行版本控制，我們可以在安裝 Git 以後使用以下指令進行初始化：
    ```shell=
    git init
    ```
  - 索引
    在專案資料夾中進行初始化後， Git 會在工作目錄中擔任觀察者的角色 （觀察每個檔案的整體性是否有改變），不過，在預設情況下， Git 是不會留意這些檔案的。
    因此，我們需要將想要被版本控制的檔案做索引，索引檔案的指令如下：
    ```shell=
    git add index.py
    ```
    當然，我們也可以一次索引多個檔案：
    ```shell=
    git add .
    ```
    索引後，我們可以利用 `git status` 查看專案的當前狀態， Git 便會告訴我們檔案已經從 `Untracked files` 變成 `Changes to be committed` （可以提交至數據庫的狀態了）。
  - 數據庫
    將檔案進行索引後，如果我們覺得目前專案已經到達了某個段落，我們可以使用 `git commit` 將專案提交至數據庫，成為專案的第一個版本。
    不只如此，好的工程師會留下一些資訊供其他開發者參考，我們可以在提交時使用 `-m` 參數補充提交訊息：
    ```shell=
    git commit -m"我完成了 index.py 啦 QWQ"
    ```
- 遠端數據庫
  既然專案開發都會是多人協作的，我們就會需要有一個地方能夠存放整個專案的數據庫，現今較為熱門的遠端數據庫有兩個選項：
  - Github
  - Gitlab

  如果要將本地數據庫推至遠端數據庫，我們需要使用 `git push` 指令，在 push 之前，我們還需要先讓 Git 知道這些資料要推到哪裡：
  ```shell=
  git remote add origin xxx.xxx.git
  ```
  新增遠端節點 `origin` 以後，我們就可以將本地資料推至遠端數據庫啦～
  ```shell=
  git push origin master
  ```
  上面的指令代表： 將 master 分支送至遠端數據庫 origin 節點的 master 分支，如果遠端不存在 origin 分支，你就自動幫我建立一個吧！
  > master 是 Git 本地數據庫預設的**分支**名稱，至於分支是什麼，可以在本文的後半部看到。

## 多人協作的世界

### 分支的概念

### PR 是什麼？能吃嗎？

### 檔案衝突與處理

### 常見的開發流程

- Git flow
- Github flow

## 命令列好難用怎麼辦？

## Reference
- [連猴子都能懂的 Git 入門指南](https://backlog.com/git-tutorial/tw/)
- [git](https://git-scm.com/)
- [為你自己學 Git](https://gitbook.tw/)