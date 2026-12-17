# V95《幾何變分與幾何分析》

第 1030–1041 章。暖底閱讀與白底列印兩版各 440 頁，含 107 題與 26 張向量圖。

- [暖底閱讀 PDF](V95-Warm-Reading.pdf)
- [白底列印 PDF](V95-White-Print.pdf)
- [可編輯 LaTeX 原始碼](V95-Editable-LaTeX.zip)
- [SHA-256 校驗表](SHA256SUMS)

正式兩版均經獨立排版及數學終審。原始碼不含第三方參考書、字型或私人審查資料。

## 編譯

解壓縮原始碼。在解壓目錄的 `fonts/` 放入 Noto Serif CJK TC 與 Noto Sans CJK TC 的 Regular、Bold OTF（檔名依 `bookstyle.sty`）；並安裝 Latin Modern Math 及 TeX Live 的 XeLaTeX、TikZ 等套件。新增 `driver.tex`：

```tex
\def\VEdition{warm}\def\VView{full}\input{main.tex}
```

白底用 `white` 代替 `warm`。編譯 `driver.tex` 三次以穩定交叉連結。字型、工具版本和時間設定不同時，重編 PDF 的位元組可能與發行版不同。
