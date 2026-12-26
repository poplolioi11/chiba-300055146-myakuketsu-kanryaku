# 《脈訣簡略》（卷首題《脉譯簡略》，延寶八年，千葉大學附屬圖書館亥鼻分館，國書 300055146） / Myakuketsu kanryaku (Myakuyaku kanryaku) — A Japanese Guide to Pulse Diagnosis, 1680

《脈訣簡略》是日本江戶時代的脈診讀本，千葉大學藏本卷首題「脉譯簡略」，卷末有延寶八年（1680）刊記。書中以漢字和片假名解說寸、關、尺及不同脈象，以「私云」引出說明，並用分岔線連接術語與短句。書中夾有手寫附紙，可用來研究脈學知識的傳授、和漢醫學用語與讀者如何使用刻本。

一冊 22 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Myakuketsu kanryaku is an Edo-period Japanese guide to pulse diagnosis. The Chiba University copy opens with the title 脉譯簡略 (Myakuyaku kanryaku) and carries a 1680 imprint. It combines Chinese characters and katakana, explains the three pulse positions, and uses branching diagrams to connect terms with short descriptions. A handwritten insert offers evidence for the study of medical reading practices.

All 22 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055146-myakuketsu-kanryaku/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055146) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055146/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055146-myakuketsu-kanryaku)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 22 幅。002 為題簽，003 左面題「脉譯簡略」。閱讀本從 003 讀至 014，再接 017 至 021。015 和 016 分別拍下附紙正反面，017 移開附紙後可見原印字。逐欄本保留各幅所見印文，附紙手書與透字情形見 [逐幅註](frames.tsv) 的 note 欄。021 收延寶八年刊記，版面索引另列小字附記、圖記及圖記下字的位置。

The 22 frames include the cover slip in 002 and the opening title 脉譯簡略 in 003. The reading edition follows 003–014 and 017–021. The insert appears on both sides in 015 and 016. The printed opening is read once from 017, where the insert has been moved aside. The column edition keeps the visible print in each exposure. The notes in frames.tsv distinguish handwriting from show-through. Frame 021 includes the dated imprint.

〖 〗為暫讀，□ 為未辨。逐欄本以〔 〕標小字，以｜隔左右小行。閱讀本收 003–014、017–021。015、016 附紙與透字見逐幅註，重攝印文只讀 017。保留正文假名、合文、重文、圈點及旁批，略去訓點和純假名旁訓。圖中枝頭及連線見幅註。 逐欄本共 481 欄，閱讀本 450 欄。先右面再左面，各由右至左。PDF 每行對應原書一欄，頁邊列欄號。005L09、005L10 等處的弧線旁批用圓括號保留。圖表按直欄排列，請對照 007–009、011–012、019–021 的幅註及原圖。020 的「伏」與 021 的「代」各跨書縫。版面索引中的 021 左面將三列小字分別計欄，圖記下字另標，因此觀察序號與轉錄欄號可有差異。

Read the right side before the left and the columns on each side from right to left. Each PDF line identifies its original column. The reading text retains kana in the main text, ligatures, repetition signs, printed marks and marginal notes such as those joined by arcs in 005L09 and 005L10. Kana-only glosses and reading marks remain in the column edition. The symbols 〖 〗 indicate tentative readings and □ marks a gap. Frame notes document the diagrams in 007–009, 011–012 and 019–021, including the branches crossing the gutter under 伏 in 020 and 代 in 021. Region numbers in 021 L count three small inscriptions separately and exclude the character beneath the device.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 363 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 72 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 75 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055146-myakuketsu-kanryaku/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄記錄片假名、左右旁訓、重文記號和圈點。圖式按實體欄分錄，連線見幅註。將附紙與露出的印字分開記錄，閱讀版不重排重攝的正文，不加現代標點。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column transcription records katakana, glosses on both sides, repetition signs and printed circles. Frame notes describe diagram branches and distinguish the insert from the printed text. The reading edition avoids duplicating rephotographed text and adds no modern punctuation.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-10771，77934。國書資料庫題「脈訣簡略」，作者欄作「今大路／」。卷首題字與館目有別，兩者均保留。第 015、016 幅為附紙正反面，第 017 幅可見被覆印文。卷末刊記「延寶八年申五月中旬」。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10771, 77934. Source DOI 10.20730/300055146. The NIJL author field reads 今大路／. The catalogue and opening titles are retained separately. Frames 015 and 016 show opposite sides of the insert. Frame 017 reveals the print beneath it. The imprint is dated to the fifth month of Enpō 8. No library scans are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《脈訣簡略》（卷首題《脉譯簡略》，延寶八年，千葉大學附屬圖書館亥鼻分館，國書 300055146） / Myakuketsu kanryaku (Myakuyaku kanryaku) — A Japanese Guide to Pulse Diagnosis, 1680*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055146-myakuketsu-kanryaku/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055146-myakuketsu-kanryaku/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
