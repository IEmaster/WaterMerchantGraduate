[简体中文](README.md) · [繁體中文](README.zh-Hant.md) · [English](README.en.md)

王爾德給你的水龍頭增加了過濾器！現在你的水龍頭可以解鎖純水材質了！

[Steam 創意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3841987033) · [GitHub](https://github.com/IEmaster/WaterMerchantGraduate) · [最新下載](https://github.com/IEmaster/WaterMerchantGraduate/releases/latest)

![cover](docs/cover-landscape.png)

# 水商一鍵畢業 1.1.1

**支援遊戲 1.0.1.5**

模組啟動時不再同步讀取 Unity 的語言設定。選擇「跟隨遊戲」時，會等遊戲載入語言資源後再更新文字。手動指定的語言可獨立生效。可繼續使用原有存檔。

水龍頭直接輸出100%純水，一次接滿容器剩餘容量。

畢業前提醒
可能破壞淨水與資源管理的遊戲體驗，縮短遊戲壽命；也可能延長玩家壽命——畢竟少肝一點。

使用方式
訂閱並啟用模組，依提示重新啟動遊戲。按照原版方式將容器對水龍頭使用即可，無需額外快捷鍵、面板、AI或配套模組。

功能

- 水龍頭新增的水統一為100%純水。
- 取消原版單次約10L的接水限制，一次接滿容器剩餘空間。
- 一般懸停與進階詳情同步顯示「出水水質：純水／水100.00%」。
- 獨立運作；與「物品詳情」同時啟用時，以符合實際出水的純水提示替換舊水質表。
- 不連網、不接AI，無需額外權限。

注意事項

- 保留原版解鎖條件，須先接通任一供水管線。
- 不會刪除容器中既有液體或污染物，新水會與其混合。要取得整瓶100%純水，請使用空容器。
- 不改變容器容量、其他水源及化學品。
- 停用後恢復原版行為，已接的水會保留。

語言
支援簡體中文、繁體中文與英文，預設跟隨遊戲。可在遊戲模組選單中開啟本模組設定，於Language選擇「繁體中文」，立即生效。其他語言回退至英文。工坊封面採中英雙語。

## GitHub 手動安裝

從 Releases 下載 ZIP，將內容解壓縮至 `Probably Stolen/Mods/WaterMerchantGraduate/`，確保 `manifest.xml` 和 DLL 直接放在該目錄中。在遊戲內啟用模組，依提示重新啟動。工坊訂閱和手動安裝擇一即可。

## 建置與測試

需要 Windows、PowerShell、Visual Studio Build Tools 的 C# 編譯器與已安裝的遊戲。建置時會從遊戲目錄參照遊戲、Unity 與 Harmony 組件，這些組件不隨專案散布。

```powershell
.\build.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Probably Stolen" -Tests
```

可使用 `-CompilerPath` 指定編譯器。建置指令碼會將檔案輸出至 `package/`，執行原生權限掃描與程式模擬測試，然後產生 `dist/WaterMerchantGraduate-1.1.1.zip`。測試不會控制遊戲視窗。

`src/` 為原始碼，`tests/` 為測試，`package/` 為安裝內容。編輯 `localization/strings.json` 後，執行 `python tools/generate-localization.py` 再重新建置。請保留模組及物品 ID，以相容於既有存檔。

## 封面與圖庫

主封面採用16:9橫版；原正方形封面保留於工坊附加圖片。

[Original square artwork](https://raw.githubusercontent.com/IEmaster/WaterMerchantGraduate/main/docs/cover.png)
