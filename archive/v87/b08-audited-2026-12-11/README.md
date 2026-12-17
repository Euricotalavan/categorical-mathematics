# MathForge V87：叢、分類空間與特徵類

第 954–961 章。從向量叢的局部框和主叢的右作用出發，經分類空間、特徵類與障礙，再用聯絡與曲率重算複射影平面上的特徵數。整係數、模二與實係數各自能看見什麼，卷內有具體比較。

- V87-Warm-Reading.pdf：暖底閱讀版。
- V87-White-Print.pdf：白紙印刷版。兩版各 178 頁，紙張 180 × 252 mm，頁碼與導覽相同。印頁 1 是 PDF 第 7 頁。
- V87-Editable-LaTeX.zip：兩版共用的可編輯來源，入口為 main.tex。
- SHA256SUMS：在檔案所在目錄執行 sha256sum -c SHA256SUMS，可核對其餘四檔。

全卷有 64 道章練習、6 個整合專題、5 組評量，共 75 題。題面、提示與詳解可以來回跳轉，紙本也標有目的頁碼。參考書目列在卷末；不附第三方原著、掃描或獨立字型檔。

## 編譯可編來源

在有 XeLaTeX、Noto Serif CJK TC、Noto Sans CJK TC、Latin Modern（含 Math）與 DejaVu Sans Mono 的環境，解開可編來源後，在 main.tex 所在目錄執行。每個指令各跑三遍，才會更新完整的目次與紙本連結：

    xelatex -no-shell-escape -interaction=nonstopmode -halt-on-error -jobname=reading '\input{main.tex}'
    xelatex -no-shell-escape -interaction=nonstopmode -halt-on-error -jobname=white '\def\WhitePaper{1}\input{main.tex}'

暖版輸出 reading.pdf，白版輸出 white.pdf。題面、提示與詳解已在 main.tex；editable-items.json 是同一批題目的可編輯資料副本，修改 JSON 不會自動重寫 TeX。不同版本的字型與 TeX 套件可能造成輸出差異。
