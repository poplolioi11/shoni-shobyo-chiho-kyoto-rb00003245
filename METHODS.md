# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、18 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。保留漢字、片假名、欄側小字、句讀圓圈及處方分列。比較鄰面及筆畫方向來分出透墨，依紙面所見保留改字與摺角墨記。

本機古籍 OCR 在 18 幅中為 17 幅提供候選，未書寫的封底沒有候選。所有影幅皆回到館方原圖覆核。逐幅評估本面筆跡、可辨訓點和朱墨標記及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 18 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates for 17 of 18 canvases. The unwritten back cover returned no candidate. All canvases were reviewed against the Kyoto images. The transcription retains kanji and katakana, side notes, circles and short columns. It records annotations and a folded-corner inscription separately and uses opposite faces as evidence when distinguishing show-through. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00003245) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00003245/manifest.json)
