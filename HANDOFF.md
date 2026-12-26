# Handoff：感染症期刊擴充還缺什麼

更新日期：2026-12-25（PST）。分支：`add-infectious-diseases`。

本分支新增 23 本感染症與移植期刊。其中 14 本有出版社官網的投稿資料，9 本的條目目前只有 OpenAlex 基本資料。

## 一、官網資料還沒查到（3 本）

出版社網站回 HTTP 503，待重試。

| 期刊 | 條目檔案 |
|---|---|
| BMC Infectious Diseases | `bmc-infectious-diseases.md` |
| European Journal of Clinical Microbiology & Infectious Diseases | `european-journal-of-clinical-microbiology-and-infectious-diseases.md` |
| Infection | `infection.md` |

## 二、已查到、還沒寫進條目（6 本）

查閱日期 2026-12-26 UTC，金額未稅。「未載明」表示該次查閱未見上限。除 Lancet Infectious Diseases 的字數、摘要、文獻、圖表外，以下數字來自另一次代查的回報，寫進條目前請打開網址逐項核對。

| 期刊 | 字數 | 摘要 | 圖表 | 文獻 | 費用 | 來源 |
|---|---|---|---|---|---|---|
| Lancet Infectious Diseases | 3,500（RCT 4,500），只計正文 | 250 | 未載明 | 30 | APC USD 8,810，可走訂閱制 | [投稿須知 PDF](https://www.thelancet.com/pb-assets/Lancet/authors/tlid-info-for-authors.pdf)（August 2026 版）、[open access](https://www.thelancet.com/open-access) |
| Antimicrobial Agents and Chemotherapy | 未載明 | 250 | 未載明 | 未載明 | APC 0，頁面費每頁 USD 131–233 | [ASM fees](https://journals.asm.org/publication-fees) |
| Journal of Clinical Microbiology | 3,000（不含摘要、方法、文獻、圖表） | 250 | 未載明 | 未載明 | APC 0，頁面費每頁 USD 131–233 | [ASM fees](https://journals.asm.org/publication-fees) |
| Mycoses | 未載明 | 少於 250 | 未載明 | 未載明 | APC USD 3,520，不能走訂閱制 | [Wiley](https://onlinelibrary.wiley.com/page/journal/14390507/homepage/fundedaccess.html) |
| Transplant Infectious Disease | 4,000（不含摘要） | 250 | 圖加表 4 | 無上限 | APC USD 4,330，可走訂閱制 | [for authors](https://onlinelibrary.wiley.com/page/journal/13993062/homepage/forauthors.html) |
| Transplantation | 4,000（含摘要） | 250 | 圖 N/A，表未載明 | 50 | APC USD 4,763–5,096；可走訂閱制，每頁 USD 80 | [Instructions PDF](https://edmgr.ovid.com/tpa/accounts/Instructions_for_Authors_Transplantation.pdf) |

字數與摘要欄的來源若不在上表網址內，需另外找到該期刊的 author guidelines 頁面。

## 三、既有條目可補的費用

| 期刊 | 費用 | 來源 |
|---|---|---|
| Open Forum Infectious Diseases | APC USD 4,448 | [OUP charges](https://academic.oup.com/pages/open-research/open-access/charges-licences-and-self-archiving) |
| Journal of Antimicrobial Chemotherapy | APC GBP 3,132，可免費走訂閱制 | 同上 |

## 四、寫入條目時

- 依本 repo 規則：每個事實附來源網址，查不到就留空並寫明原因。
- 改完重跑產生腳本（`build_topic_words.py`、`demo/backend/build_topic_vocabulary.py`、`build_method_vocabulary.py`、`sync_counts.py`）與各項檢查。
- PLOS One 不在語料庫內，也不在本分支新增的 23 本之中。
