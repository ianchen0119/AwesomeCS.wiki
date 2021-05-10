Windows Subsystem for Linux (WSL) 是一個讓 Windows 10 和 Windows Server 2019 的使用者能夠原生執行 Linux 二進位可執行檔的相容層。

## 使用 WSL 安裝 Linux

使用 WSL 安裝 Linux 作業系統之前，需要確保你的 Windows 10 版本 >= 1903 。

### 啟用 WSL

以系統管理員身分開啟 PowerShell 後，輸入以下命令並執行:
```shell=
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

## Reference

- [Windows 10 上適用於 Linux 的 Windows 子系統安裝指南](https://docs.microsoft.com/zh-tw/windows/wsl/install-win10)