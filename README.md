# index-watch-releases

index-watch 的安裝檔和執行檔放在這裡的 [Releases](https://github.com/FengSheng-co/index-watch-releases/releases)：

| Release 的名字 | 是什麼 | 誰要抓 |
|---|---|---|
| `index-watch-gui <版號>`（tag `gui-v…`） | 畫面的安裝檔：看 watcher 的狀態和 log | 要看的那台電腦，照下面的步驟裝 |
| `index-watch <版號>`（tag `v…`） | watcher 的執行檔和簽章 | 不用自己抓：畫面上按「更新 watcher」會下載、換上去 |

## 在一台新電腦裝畫面

要先有的：伺服器的位址、SFTPGo 的 port 和主機指紋（跟管理員要，或照已經裝好的那台抄，見第 3 步），和進得了 SFTPGo 管理網頁的人幫忙貼金鑰。

### 1. 下載

到 <https://github.com/FengSheng-co/index-watch-releases/releases/latest>，抓 `index-watch-gui_<版號>_x64-setup.exe`。

`.sig`、`latest.json` 是給自動更新用的，不用抓。

### 2. 安裝

點兩下安裝檔。裝在自己的帳號底下（`%LOCALAPPDATA%\index-watch-gui\`），不用管理員權限。

### 3. 填連線設定

第一次開程式會直接到「連線設定」。之後要改，按標題列的「連線設定」。

| 格子 | 填什麼 |
|---|---|
| 內網位址、Tailscale 位址、外網位址 | 伺服器的位址，至少填一個 |
| 內網 port、外網 port | SFTPGo 的 port，兩個都要填。Tailscale 用內網 port |
| 主機指紋 | SFTPGo 的主機指紋，`SHA256:` 開頭那一整串 |
| 帳號 | 空著就是 `watch` |

這幾格每台電腦都填一樣的。已經有一台裝好了，就照它的 `%APPDATA%\index-watch-gui\settings.ini` 裡 `[WATCH]` 那一段抄。

沒有別台可以抄時，主機指紋在 SFTPGo 管理網頁的 Server Manager → Status，「SFTP/SSH server」那一塊。主機金鑰有好幾把就抄 **ED25519** 那一把的 Fingerprint。

### 4. 把這台的金鑰貼到 SFTPGo

金鑰每台電腦不一樣，每台都要貼一次。

1. 在「連線設定」的「本機金鑰」那一行按「複製金鑰」。
2. 到 SFTPGo 管理網頁，打開 `watch` 帳號，找到 Public keys。
3. 按 Public keys 旁邊的＋多開一格，貼上，存檔。

一格只能放一把。兩把貼在同一格，SFTPGo 認不得，畫面會寫「帳號 watch 被拒」。

### 5. 連線

回到畫面按「儲存並連線」。少填了哪一格，下面紅字會講，不存、不連。

連上之後底列寫走的是哪一條路（內網、Tailscale 或外網），模組表和 log 開始更新。

## 連不上

底列是紅點，原因寫在通知條。每 5 秒會自己再連一次（主機指紋不對除外）。

| 通知條寫 | 查什麼 |
|---|---|
| 每條路都不通 | 網路：在不在公司、Tailscale 有沒有連上。位址、port 打錯也是這樣 |
| 帳號 watch 被拒 | 這台的金鑰還沒貼到 `watch` 帳號，或跟別把貼在同一格。帳號打錯也是這樣 |
| 主機指紋不對 | 指紋填錯了：通知條把填的和伺服器給的兩串都列出來，對一下。到「連線設定」改，存了就重新連 |
| 逾時 | 網路很慢，或 SFTPGo 沒回應 |
| 還沒有連線設定 | 到「連線設定」填 |

## 更新

每次開程式會查一次有沒有新版。有的話多一條通知條「gui 有新版本」，按「更新」就下載、安裝，裝好自己重開。

連線設定更新、重裝都會留著，金鑰也不用重貼。
