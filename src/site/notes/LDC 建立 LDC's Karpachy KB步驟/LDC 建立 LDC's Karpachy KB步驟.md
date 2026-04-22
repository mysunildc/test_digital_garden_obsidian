---
{"dg-publish":true,"permalink":"/ldc-ldc-s-karpachy-kb/ldc-ldc-s-karpachy-kb/","title":"在Obsian內建一個資料夾以使得之後在此內建立KB","tags":["gardenEntry"],"created":"2026-04-18T16:41:01.902+08:00","updated":"2026-04-22T15:54:06.703+08:00","dg-note-properties":{"date created":"2026-04-18 16:41:01","date modified":"2026-04-22 15:54:06","created":"2026-04-18T16:41","updated":"2026-04-22T15:54","title":"在Obsian內建一個資料夾以使得之後在此內建立KB","aliases":["在Obsian內建一個資料夾以使得之後在此內建立KB"],"linter-yaml-title-alias":"在Obsian內建一個資料夾以使得之後在此內建立KB"}}
---

最後更新：{{DATE:YYYY-MM-DD}} {{TIME:HH:mm:ss}}

date modified: 2026-04-22 13:52
[date modified:: ]
[date created:: ]
最後更新：{{DATE:YYYY-MM-DD}} {{TIME:HH:mm:ss}}

2026-04-18 16:41:01
近來很熱門的Karpachy KB管理，我把它復刻一下，重點就是利用工具將知識整合，他是用Obsidian+Cluade Code。網上很多人也復刻了，我參考一些網路上各家方式。用一個不花錢的方式，盡量復刻了一下 

![Pasted image 20260418171323.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418171323.png)
https://x.com/karpathy/status/2039805659525644595?s=20

# 在Obsian內建一個資料夾以使得之後在此內建立KB
此處為LDC's Karpachy KB，因為同步版的要花錢，所以該資料夾建立在雲端硬碟，就可在不同電腦(平台)上打開了![Pasted image 20260418173405.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418173405.png)


# 取得mark down
取得大神的md放在剛建的資料夾內，以讓LLM幫我建立目錄結構及確立未來建立wiki式的KB。
[**llm-wiki.md**](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f#file-llm-wiki-md)
https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

# LLM建立目錄結構
我用google OAuth 認證(目前只能用私人帳戶，學校的不行)Antigravity 中的AGENT讀取llm-wiki.md幫我做建立目錄結構工作。此處用別的LLM或AGNET都行，用Antigravity 純粹是因現在可媷的羊毛比較多(模型高階，可使用量也大，週更新使用量)。
用Antigravity AGENT需要將「將資料夾新增至工作區」，也就是剛在Obsian內建的LDC's Karpachy KB資料夾，可免除很多確認訊息要確認(重要!!)![Pasted image 20260418175206.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418175206.png)
此時就可在AGENT的CLI中輸入:
G:\我的雲端硬碟\LDC's Obsidian\LDC's Obsidian\LDC's Karpachy KB\llm-wiki.md依此幫我建立知識庫的資料架構
如此就產生好了資料架構。
![Pasted image 20260418175657.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418175657.png)

# 在raw資料夾中放入資料以建立KB
至此可以將想建立KB的資料，PDF、圖片什麼的都行，丟到raw資料夾內，在Obsidian內也可看到這些資料了，之後就可用LLM做知識整合KB了。
# 將網頁擷至raw中
但最好用方便的，是直接在看網頁將其資訊擷入，這也是Karpachy最愛用的，此時就要裝Obsidian Web Clipper plug in了。裝好後的重點就是Edit Template ->Note Location。![Pasted image 20260418181642.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418181642.png)
Template name用在Obsidain 建的資料夾LDC's Karpachy KB，比較不會搞錯，但最重要的是Note location:LDC's Karpachy KB/raw，這個"\"很重要，這樣才能正確的將網頁擷至raw。![Pasted image 20260419100448.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260419100448.png)
設定好後，在網頁內按右鍵->Obsidian Web Clipper ->上方選定剛設定的LDC's Karpachy KB，就會把網頁擷至raw了。


![Pasted image 20260419100213.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260419100213.png)

# LLM製作KB
在AGENT的CLI中輸入:
==ingest== G:\我的雲端硬碟\LDC's Obsidian\LDC's Obsidian\LDC's Karpachy KB\raw
如此就製作好了。
日後再有新的資料放入raw內，再ingest，就會將新資料與先前做好的wiki，再迭代產生新的wiki，而不用把全部的新舊資料再做一次了，時間及token可以省很多。![Pasted image 20260419101409.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260419101409.png)
而在llm-wiki.md中還有其他的Operation:Query, Lint(就是KB的健檢)，詳細之後再看。![Pasted image 20260418183349.png](/img/user/LDC%20%E5%BB%BA%E7%AB%8B%20LDC's%20Karpachy%20KB%E6%AD%A5%E9%A9%9F/Pasted%20image%2020260418183349.png)
