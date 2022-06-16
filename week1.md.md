# 環境設定

安裝 gcc (codeblock有)、MSYS2、WSL

硬體空間不夠可以先不裝WSL (裝WSL電腦可能會變沒有授權，所以最好先設定還原點)

MSYS2和WSL都是用window模擬Linux功能，WSL會高度類似Linux，不過空間較大

課程到後面有些會不能用，WSL可以用到最後，不過他沒辦法寫視窗: WSL > MSYS2 > Visual Studio Code

這門課主要使用 gcc 和 C 語言 !

* 產生.exe檔(可執行檔)的順序

    高階語言 -> 編譯器 -> 組合語言

    組合語言 -> 組譯器 -> 目的碼

    目的碼 -> 連結器 -> 可執行檔

    可執行檔 -> 載入器 -> 記憶體，開始執行