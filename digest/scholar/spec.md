# Scholar digest — standing specification and memory

The second digest. Audience: **Sonya herself, as an academic** — not the children. Entirely
separate from the children's daily digest: its own trigger, its own spec file, its own archive
folder. Do not merge them. Do not skip the children's digest because this one ran.

- **Trigger:** `trig_01KWMdi4qGUKxbLaVhqEcm2P`, cron `CRON_TZ=Asia/Taipei 46 7 * * 1,4`,
  self-bound to `session_01CgzbwYxFdHLs6WB51eT3dt`.
- **Cadence:** Mondays and Thursdays, 07:46 Taipei. Her choice, from four options offered.
  (07:46 rather than 08:00 by the jitter rule: most schedules fire on minute 0 and get queued.)
- **Recipient:** sonya.fan@gmail.com.
- **Subject:** `Scholar Digest — D Month YYYY`.
- **Archive:** `digest/scholar/archive/YYYY-MM-DD.md`.
- **Branch:** `claude/daily-digest-email-pyp38v`. **Never open a pull request.**
- **Reply:** one short line naming the most time-critical item in the issue.

---

## Language: 繁體中文 (from issue 1, 30 Nov 2026)

She asked for Chinese on 30 Nov, after issue 1 had already gone out in English. Issue 1 was
re-sent the same day as 中文版, and that re-send carried a correction, so the Chinese version is
the authoritative archive of issue 1.

- **Traditional Chinese**, Taiwan usage. Section headings numbered 一、二、三…
- **Subject:** `學術通訊 — YYYY年M月D日`.
- **KEEP IN THE ORIGINAL:** proper nouns, institution names, scheme names in English,
  English-language job boards, and any technical term she would type into a search box or write
  on an application — NSTC alongside 國科會, EMI, tenure-track, PI/Co-PI, Spencer Foundation,
  Fulbright, jobs.ac.uk, journal and book titles, form numbers such as 表I120.
  **Translating a source name she needs to search for makes it less useful, not more.**
- Everything else — analysis, warnings, advice, limits — in Chinese prose.
- The children's daily digest **stays in English for now**: its sources are nearly all
  English-language. Offered on 30 Nov; she did not take it up either way, so it stays as it is
  until she says otherwise.

## Every resource carries a link, and never a guessed one

Asked for on 30 Nov 2026, in the same breath as Chinese.

- Link every scheme, centre, job board and organisation named: `<a href>` in `#0b6bcb` in the
  HTML body, bare URL in the plain-text body.
- **NEVER INVENT OR GUESS A URL.** Link only an address from a page read or a search result in
  that session, or one in the table below. Where only the organisation's name is in hand,
  **name it without a link** and say in one clause that the address is unconfirmed.
  A fabricated URL is worse than no URL, and this digest's credibility rests on the links
  being real.
- Worked instance, issue 1: AERA's and AILA's job-board paths were **not** linked, because the
  exact paths were never confirmed — said so in the email rather than guessing.

### Verified URL table

Confirmed in-session. Re-check any entry that stops resolving; add a row whenever a new one is
confirmed.

| What | URL | Confirmed |
|---|---|---|
| 國科會 (NSTC) — 學術研發服務網 entered from the homepage | https://www.nstc.gov.tw | 30 Nov 2026 |
| Spencer Foundation — Small Research Grants | https://www.spencer.org/small-research-grants | 30 Nov 2026 |
| Fulbright Taiwan — 資深學者研究獎助金 | https://www.fulbright.org.tw/zh-hant/senior-research-award-zh/ | 30 Nov 2026 |
| 臺師大 EMI 教學資源中心 (RCEMI) | https://rcemi.ntnu.edu.tw/ | 30 Nov 2026 |
| 臺大雙語教育中心 (CBE) | https://cbe.ntu.edu.tw/ | 30 Nov 2026 |
| 教育部 全國大專教師人才網 — 前台 | https://tjn.moe.edu.tw/EduJin/ | 30 Nov 2026 |
| jobs.ac.uk **（17 Dec 2026：此網域今日無法從容器解析。這是容器端的證據，不是網址的證據；條目保留）** | https://www.jobs.ac.uk/ | 30 Nov 2026 |
| HigherEdJobs | https://www.higheredjobs.com/ | 30 Nov 2026 |
| The Chronicle — jobs | https://jobs.chronicle.com/ | 30 Nov 2026 |
| EURAXESS | https://euraxess.ec.europa.eu/ | 30 Nov 2026 |
| AERA — Research Grants（**她不符資格**） | https://www.aera.net/Professional-Opportunities-Funding/AERA-Funding-Opportunities/Grants-Program/Research-Grants | 7 Dec 2026 |
| Harvard-Yenching Institute — About（夥伴機構規模） | https://harvard-yenching.org/about | 7 Dec 2026 |
| 國家教育研究院 NAER | https://www.naer.edu.tw | 7 Dec 2026 |
| 教育部法規 — 國家教育研究院委託研究計畫作業要點（101年舊版） | https://edu.law.moe.gov.tw/LawContentHistory.aspx?hid=2038&media=print | 7 Dec 2026 |
| 屏東科技大學 人事室 | https://personnel.npust.edu.tw | 7 Dec 2026 |
| 臺北大學 師資培育中心 | https://tec.ntpu.edu.tw | 7 Dec 2026 |
| 臺南大學 人事室 | https://www.nutn.edu.tw/personnel | 7 Dec 2026 |
| 臺師大 教育學院 | https://www.ed.ntnu.edu.tw | 7 Dec 2026 |
| 臺師大 師資培育處 | https://tecs.otecs.ntnu.edu.tw | 7 Dec 2026 |
| 政大 師培相關 | https://cd.nccu.edu.tw | 7 Dec 2026 |
| Harvard-Yenching Institute — Visiting Scholars Program | https://harvard-yenching.org/visiting-scholars-program | 3 Dec 2026 |
| 教育部 法規 — 大專校院推動雙語化計畫補助暨經費使用原則 | https://edu.law.moe.gov.tw/LawContent.aspx?id=GL002094 | 3 Dec 2026 |
| 南臺科大 研發處 — NSTC 徵求轉知（可讀的轉知範例） | https://aric.stust.edu.tw/tc/news/225-92529-n | 3 Dec 2026 |
| 同上，校園新聞版 | https://news.stust.edu.tw/id/92529 | 3 Dec 2026 |
| 臺大師培中心徵才轉知（2027年2月起聘，已截止） | https://tc.edu.tw/page/6ea0d0a0-c3e7-4485-9925-ac95271ad618/news-content?id=247372 | 3 Dec 2026 |
| 臺師大英語學系 教學組徵才（依篩選條件排除） | https://www.eng.ntnu.edu.tw/?p=27673 | 3 Dec 2026 |
| 中央大學英文系 tenure-track（領域不符） | https://english.ncu.edu.tw/?p=14431 | 3 Dec 2026 |
| HYI 窗口（不受理個人申請） | hyiprog@fas.harvard.edu | 3 Dec 2026 |
| 蔣經國基金會 — 獎助業務 | http://www.cckf.org/zh/programs | 10 Dec 2026 |
| 蔣經國基金會 — 基金會簡介 | http://www.cckf.org/zh/about | 10 Dec 2026 |
| 蔣經國基金會 — 獎助名單 2022-2023 | http://www.cckf.org.tw/zh/programs/recipients/734e52a9540d55ae-2022-20235e74 | 10 Dec 2026 |
| 蔣經國基金會 電話（官網頁面所載） | +886-2-27045333 ext 219 | 10 Dec 2026 |
| Fulbright Taiwan — Senior Research Award（英文頁，期限來源） | https://www.fulbright.org.tw/senior-research-award/ | 10 Dec 2026 |
| 臺大 國際事務處 — 傅爾布萊特獎助計畫（校內推薦截止日來源） | https://oia.ntu.edu.tw/cooperation-with-ntu/international-funding/Fulbright | 10 Dec 2026 |
| 國科會 — 求才訊息（輔仁職缺出處） | https://www.nstc.gov.tw/division/list/ba3d22f3-96fd-4adf-a078-91a05b8f0166?l=ch | 10 Dec 2026 |
| 全國大專教師人才網 — 職缺查詢 | https://tjn.moe.edu.tw/EduJin/Opening/Index | 10 Dec 2026 |
| 國科會 — 2027年臺灣獎助金（**方向相反，非她可申請**） | https://www.nstc.gov.tw/dc/ch/detail/d978075b-d723-4236-bfa3-03ae344975f6 | 10 Dec 2026 |
| 國科會 — 計畫徵求專區（**雙邊案的正規索引，比搜尋可靠**） | https://www.nstc.gov.tw/folksonomy/rfpOverview?l=ch | 14 Dec 2026 |
| 國科會 — 科教發展及國際合作處 最新公告（**她的領域與國際合作同一個處**） | https://www.nstc.gov.tw/sci/ch/list/b3aa92b4-989b-43a9-b21d-0122c2ab4bc9 | 14 Dec 2026 |
| 臺大研發處 — 2028-2033 臺荷 NSTC-NWO 公告 | https://ord.ntu.edu.tw/w/ordntu/news_plan_26080712100426032 | 14 Dec 2026 |
| 臺大研發處 — 2028 臺法 NSTC-ANR 公告 | https://ord.ntu.edu.tw/w/ordntu/news_plan_26080712064259716 | 14 Dec 2026 |
| jobs.ac.uk — assistant professor 分類 | https://www.jobs.ac.uk/categories/assistant-professor-jobs | 14 Dec 2026 |
| jobs.ac.uk — 語言與文學分類 | https://www.jobs.ac.uk/search/languages-literature-and-culture | 14 Dec 2026 |

| 國科會法規 — 補助人文學及社會科學**學術性專書寫作**計畫作業要點 | https://law.nstc.gov.tw/LawContent.aspx?id=FL036905 | 17 Dec 2026 |
| 國科會法規 — 補助人文學及社會科學**經典譯注**研究計畫作業要點 | https://law.nstc.gov.tw/LawContent.aspx?id=GL000135 | 17 Dec 2026 |
| 成大研發處 — 116年度經典譯注「暫不徵求構想表」公告 | https://ord.ncku.edu.tw/news-1642.html | 17 Dec 2026 |
| **FWF — Project Finder 學科分類**（503 Educational Sciences 列於社會科學群）*(搜尋索引取得，未直接開啟)* | https://m.pf.fwf.ac.at/en/research-in-practice/science-disciplines | 17 Dec 2026 |
| **NWO — 研究領域與學科清單 PDF**（教育科學列於社會科學）*(搜尋索引取得)* | https://www.nwo.nl/sites/nwo/files/media-files/Research%20areas%20and%20disciplines.pdf | 17 Dec 2026 |
| NWO — 社會科學與人文學領域 審查小組總覽 *(搜尋索引取得)* | https://www.nwo.nl/en/overview-panels-domain-social-sciences-and-humanities | 17 Dec 2026 |
| CityU HRO — 學術職缺頁 *(搜尋索引取得；17 Dec 無法解析該網域)* | https://www.cityu.edu.hk/hro/en/job/current/academic.asp | 17 Dec 2026 |
| **STSS 官方常見問題**（STPI 承辦） | https://stss.stpi.narl.org.tw/project/stss/faq/index | 21 Dec 2026 |
| **2027-28STSS 簡章**（屏科大轉知之PDF，抬頭為「人文社會領域海外人才佈局策略計畫」） | https://www.npust.edu.tw/portaldoc/news/116087_2.pdf | 21 Dec 2026 |
| 2026-27STSS 簡章（中國醫藥大學研發處PDF） | https://cmurdc.cmu.edu.tw/doc/202510031449353.pdf | 21 Dec 2026 |
| STSS 113年簡章（**舊名稱版本**，供比對用） | https://ord.nccu.edu.tw/upfiles/%E8%A8%88%E7%95%AB%E5%BE%B5%E6%B1%82/%E5%9C%8B%E7%A7%91%E6%9C%83/20230908/113%E5%B9%B4%E7%B0%A1%E7%AB%A0.pdf | 21 Dec 2026 |
| STSS 政大研發處轉知（116年度） | https://ord.nccu.edu.tw/zh-tw/News/levy/other-levy/20260922-3 | 21 Dec 2026 |
| STSS 雲科大國際處轉知（**截止時間出處**：115/10/23 中午12時） | https://tdx.yuntech.edu.tw/index.php/newsclass/2020-03-05-07-13-35/item/1452-115-115-10-23 | 21 Dec 2026 |
| STSS 朝陽科大研發處轉知 | https://rdoffice.cyut.edu.tw/p/404-1005-66670.php | 21 Dec 2026 |
| **長庚大學 — 卓越計畫轉知（「個別型或單一整合型」的出處，本期更正依據）** | https://www.cgu.edu.tw/ch/Subject/Detail/85491?nodeId=18190 | 21 Dec 2026 |
| 卓越計畫 校內公告（截止 116-01-21 17時，標示文號 1150010826） | https://research.tcu.edu.tw/?p=16070 | 21 Dec 2026 |
| 世新研發處 — 卓越計畫轉知（校內 116/1/22） | https://rd.web.shu.edu.tw/%E5%9C%8B%E7%A7%91%E6%9C%83%E5%BE%B5%E6%B1%82116%E5%B9%B4%E5%BA%A6%E3%80%8C%E4%BA%BA%E6%96%87%E5%8F%8A%E7%A4%BE%E6%9C%83%E7%A7%91%E5%AD%B8%E7%A0%94%E7%A9%B6%E5%8D%93%E8%B6%8A%E8%A8%88%E7%95%AB/ | 21 Dec 2026 |
| 116年度**學術攻頂研究計畫**徵求公告（轉載PDF，**僅讀到第一頁**） | https://otc.nutc.edu.tw/var/file/23/1023/attach/18/pta_101787_7582682_51108.pdf | 21 Dec 2026 |
| **國科會求才訊息 — 輔仁教發所該筆職缺詳細頁（載 2026-11-30）** | https://www.nstc.gov.tw/folksonomy/detail/547ccdf3-4107-4473-a3ff-a855e6c97077?l=CH | 21 Dec 2026 |
| 104 — 輔仁大學徵才（載 2026-12-31） | https://www.104.com.tw/company/1a2x6biqtf | 21 Dec 2026 |
| 輔仁大學 人事室 | https://hrweb.fju.edu.tw/ | 21 Dec 2026 |
| **臺南大學人事室 — 114年度「課程與教學領域」新聘公告（去年版本，標記為不可套用於2027那一則）** | https://nutn.edu.tw/personnel/mode05_02.asp?c=&num=20250421165848302&page=1&t=list | 21 Dec 2026 |
| 臺大 學術補助彙整頁 — 蔣經國基金會條目（**10月15日一般期限的出處，大學彙整頁而非基金會公告**） | https://gscholar.ntu.edu.tw/?p=9598 | 31 Dec 2026 |
| **南臺科大轉知 — 國科會116年度「人文及社會科學領域學者國內訪問研究計畫」** | https://news.stust.edu.tw/id/95301 | 31 Dec 2026 |
| 雲科大轉知 — 同案（英文標題版，載國科會截止 8/31 17:00） | https://www.yuntech.edu.tw/index.php/2019-07-25-11-32-12/2019-04-10-08-05-51/2019-04-23-06-05-58/item/14542-116-nstc-116th-year-domestic-visiting-research-program-for-scholars-in-the-humanities-and-social-sciences-now-open-for-applications | 31 Dec 2026 |
| 中興大學 — 同案校內公告（**互斥條文與兩年期條件的出處**） | https://www2.nchu.edu.tw/news-detail/id/62156 | 31 Dec 2026 |
| 容器網路設定說明（本期更正二的補救路徑） | https://code.claude.com/docs/en/cloud-environments#network-access | 31 Dec 2026 |
| 國立臺北教育大學 — 徵才（**納入固定巡查名單**） | https://www.ntue.edu.tw/p/403-1000-495-1.php?Lang=zh-tw | 21 Dec 2026 |
| ANR — AAC PR AAPG 2027（**教育／培訓／教育政策歸於SHS部門的出處**） | https://anr.fr/fileadmin/documents/2026/ANR-AAC-PR-AAPG-2027-16072026.pdf | 21 Dec 2026 |
| ANR — 行動計畫 2027 | https://anr.fr/fr/pa2027/ | 21 Dec 2026 |
| ANR — AAPG 2027 指引（**附錄二＝各軸對應CES，未讀到內容**） | https://anr.fr/fileadmin/aap/2027/anr-aapg-2027-guide-v1.0.pdf | 21 Dec 2026 |
| ANR — 各軸介紹頁（ANR 自家網域） | https://les-rendez-vous-de-l-anr-2026.anr.fr/les-axes-de-l-aapg | 21 Dec 2026 |
| University of Iowa — Open Rank TT English Education *(搜尋索引取得；jobs.chronicle.com 21 Dec 仍無法解析)* | https://jobs.chronicle.com/job/38041093/open-rank-tenure-track-faculty-in-english-education/ | 21 Dec 2026 |
| Assumption University — TT Assistant Professor in Education（**2026/11/29 已截止**） | https://recruiting.paylocity.com/Recruiting/Jobs/Details/4621090 | 21 Dec 2026 |
| **輔仁大學 人事室 — 教師徵聘頁** | https://hrweb.fju.edu.tw/teachingServices.jsp?labelID=8 | 24 Dec 2026 |
| **輔仁大學 徵才系統（該職缺頁 /#/vacaDtl/751；真正的發布端，載 2026-12-31）** | job.fju.edu.tw | 24 Dec 2026 |
| 國科會 — **116年度學術攻頂研究計畫 徵求公告（自家頁）** | https://www.nstc.gov.tw/folksonomy/rfpDetail/7a9d650a-0ea0-4a9d-8c0e-dac5288a4b3f | 24 Dec 2026 |
| 臺大研發處 — 學術攻頂構想書轉知 | https://ord.ntu.edu.tw/w/ordntu/news_plan_26083116395177721 | 24 Dec 2026 |
| 雲科大 — 學術攻頂構想書轉知 | https://www.yuntech.edu.tw/index.php/2019-07-25-11-32-12/2019-04-10-08-05-51/2019-04-23-06-05-58/item/14772-116 | 24 Dec 2026 |
| **佛光大學研發處 — 卓越計畫（校內截止 116/1/20，目前已知最早）** | https://rdoffice.fgu.edu.tw/zh_tw/announcements/-%E5%9C%8B%E7%A7%91%E6%9C%83-116%E5%B9%B4%E5%BA%A6-%E4%BA%BA%E6%96%87%E5%8F%8A%E7%A4%BE%E6%9C%83%E7%A7%91%E5%AD%B8%E7%A0%94%E7%A9%B6%E5%8D%93%E8%B6%8A%E8%A8%88%E7%95%AB-%E6%A0%A1%E5%85%A7%E5%85%AC%E5%91%8A%E6%88%AA%E6%AD%A2%E6%97%A5116%E5%B9%B41%E6%9C%8820%E6%97%A5-23636035 | 24 Dec 2026 |
| 屏東大學 — 國科會研究計畫頁 | https://ads.nptu.edu.tw/p/403-1088-1068-1.php?Lang=zh-tw | 24 Dec 2026 |
| 成大研發處 — 國科會計畫頁 | https://ord.ncku.edu.tw/news9.html | 24 Dec 2026 |
| **國家實驗研究院 函（STSS 承辦窗口：卓乃瑜 / (02)27377087 / 10636台北市大安區和平東路二段106號3樓）** | https://ncu.edu.tw/rd/upload/news/news_20251003091600_1.pdf | 24 Dec 2026 |
| 弘光科大 — 海外人才佈局策略計畫轉知（114年度） | https://www.hk.edu.tw/remote/HKD_23315373/ | 24 Dec 2026 |
| 政大研發處 — 同上（115年度） | https://ord.nccu.edu.tw/zh-tw/News/levy/nstc-levy/20251021-2 | 24 Dec 2026 |
| 海洋大學研發處 — 同上（明寫「赴美國史丹佛CASBS研究交流」） | https://research.ntou.edu.tw/p/405-1021-117613,c9802.php?Lang=zh-tw | 24 Dec 2026 |
| 高雄餐旅大學 — 同上（116年度，至115/10/23） | https://rd.nkuht.edu.tw/p/406-1009-43812,r330.php?Lang=zh-tw | 24 Dec 2026 |
| 臺中科大 — 同上（116年度） | https://otc.nutc.edu.tw/p/406-1023-136463,r302.php | 24 Dec 2026 |
| 高雄大學 — 同上（113年度） | https://ord.nuk.edu.tw/p/406-1015-79356,r276.php?Lang=zh-tw | 24 Dec 2026 |
| **中國醫藥大學 — 教育學系徵才公告（與臺南大學的易混淆件）** | https://news.cmu.edu.tw/ann_detail.php?sn=127364 | 24 Dec 2026 |
| **全國大專教師人才網 — 職缺明細直接網址格式** | https://tjn.moe.edu.tw/EduJin/Opening/Detail?num=20771 · https://tjn.moe.edu.tw/EduJin/Opening/FrontDetail?num=24019 | 24 Dec 2026 |
| **東華大學 教育與潛能開發學系 職缺（國科會求才訊息）** | https://www.nstc.gov.tw/folksonomy/detail/ce762bff-9123-44b2-95ac-5d359f1a2fea?l=CH | 24 Dec 2026 |
| 東華大學 — 校外徵才頁 | https://www.ndhu.edu.tw/p/422-1000-1185.php?Lang=zh-tw | 24 Dec 2026 |
| 東華大學 — 人事室 | https://personnel.ndhu.edu.tw | 24 Dec 2026 |
| 臺中教育大學 語文教育學系 職缺（只讀到標題） | https://www.nstc.gov.tw/folksonomy/detail/c517f3ae-2236-4cc3-bb43-48ef4cb032a3?l=CH | 24 Dec 2026 |
| **台北駐大阪經濟文化辦事處 — 臺灣各大學徵才彙整（新常設來源）** | https://www.taiwanembassy.org/jposa/post/19064.html | 24 Dec 2026 |
| **長庚大學 — 116年度專題研究計畫校內截止 115/12/28 17:00（目前已知最早）** | https://www.cgu.edu.tw/ch/Subject/Detail/85829?nodeId=18190 | 28 Dec 2026 |
| **成功大學研發處 — 116年度專題研究計畫（大批）校內截止 115/12/31 10:00** | https://ord.ncku.edu.tw/news-1722.html | 28 Dec 2026 |
| 成功大學研發處 — **延攬研究學者暨執行專題研究計畫**（不同方案，校內 115/12/22 10:00，已過） | https://ord.ncku.edu.tw/news-1711.html | 28 Dec 2026 |
| 中興大學 — **特約研究計畫**（又一不同方案，校內 115/12/30 10:00） | https://www2.nchu.edu.tw/news-detail/id/62809 | 28 Dec 2026 |
| 政治大學研發處（116年度專題校內 116/1/14 12:00，公告載為延長收件） | https://ord.nccu.edu.tw/ | 28 Dec 2026 |
| **臺灣師範大學 — 116年度專題研究計畫大批申請（校內 116/1/18 09:00，目前已知最晚）** | https://www.acad.ntnu.edu.tw/zh_tw/showepaper/-%E5%9C%8B%E7%A7%91%E6%9C%83-116%E5%B9%B4%E5%BA%A6-%E5%B0%88%E9%A1%8C%E7%A0%94%E7%A9%B6%E8%A8%88%E7%95%AB-%E5%A4%A7%E6%89%B9%E7%94%B3%E8%AB%8B-63298260 | 28 Dec 2026 |
| 中國醫藥大學 — **轉知臺南大學教育學系徵才（sn=127032）** | https://news.cmu.edu.tw/ann_detail.php?sn=127032 | 28 Dec 2026 |
| 東華大學師資培育中心 — 徵聘專任助理教授1名（第二次公告，**擬聘115/2/1，屬前一學年度，已非現行**） | https://littletree.ndhu.edu.tw/p/404-1023-244060.php?Lang=zh-tw | 28 Dec 2026 |

**Not yet confirmed, so not yet linked:** AERA job board path, AILA job board path, Academic
Positions, 臺科大 EMI centre, 中興大學 EMI centre. The 全國大專教師人才網 back end
(`tjn.moe.edu.tw/EduJinBack/`) is for institutions posting vacancies — she does not need it.

---

## Who this is for, and the filters that follow from it

Established by direct question on 30 Nov 2026, not inferred:

- **Taiwanese national, tenured or tenure-track at a Taiwanese university.**
- Field: **education** — curriculum and instruction, EMI (English-medium instruction),
  faculty professional development.
- Has a **UT Austin connection** (from the children's digest: summer camps there are a
  standing section, so a stay in Austin is a live possibility rather than a cold approach).

### The three-filter rule

**Citizenship, residence and current affiliation are three separate filters, and a scheme can
pass one while failing another.** Conflating them is the single most likely way to make a wrong
recommendation in this digest. Worked examples:

- NSTC schemes: pass on all three (national, resident, affiliated full-time).
- Fulbright Taiwan's **scholar** awards: pass. Its awards **for US citizens** fail on
  citizenship even though they appear on the same site under similar names.
- Spencer Foundation: passes on citizenship and residence (explicitly international), but
  **requires an institution to administer the grant** — so it passes only *through* her
  university, never as an individual.
- EU schemes requiring a **host employment contract**: fail on affiliation, because the
  affiliation that matters is the host's, not hers.

**The Fulbright family is the standing worked example, and it got worse on closer look.** Four
things with similar names surfaced in one batch of search results on 30 Nov:

| Item | Verdict |
|---|---|
| 資深學者研究獎助金 / **Senior Research Award** | **Hers.** The one to apply for |
| 博士後研究獎助金 (Experience America) | Not hers — requires a doctorate plus one year's work since |
| fulbrightscholars.org **"Taiwan Award"**, deadline 15 Sep 2026 | **Runs the opposite way** — for US scholars coming to Taiwan |
| Research Partnership Award (with 中央研究院) | Doctorate only, 10 months |

Three of the four share a deadline month with the one that fits. **This is exactly why the
three filters stay separate.**

### What section 3 covers, and what it does not

She selected, from a multi-select list:

- **Tenure-track and tenured professorial posts** — assistant, associate, full.
- **EMI and professional-development leadership roles.**

She did **not** select, and these stay excluded unless she says otherwise:

- Teaching-track / lecturer posts.
- Postdoctoral and research-fellow positions.

**Say which of the two a posting is, every time.** A centre directorship and a coordinator's
desk are not comparable, and neither is a professorial line and an administrative specialist
post. The 30 Nov issue reported NTU's 專員 vacancy explicitly as administrative and below the
level asked for, because it maps the territory even though it is not a match.

---

## Standing rules

Carried over from the children's digest, where each was earned by a specific failure, plus the
ones this digest adds.

1. **Lead with a correction.** When an earlier issue was wrong, the correction is the first
   thing in the email, not a footnote.
2. **Verify against the organisation's own page.** Not last year's pattern, not an aggregator,
   not a search snippet. Where only a snippet was readable, say so beside the item.
3. **Report conflicts, never pick silently.** Applied on day 1 to Spencer: the foundation says
   paused, an aggregator says January 2027. Both printed, with the reason for believing the
   foundation.
4. **State the limit beside every recommendation.**
5. **A DEADLINE TABLE IS A SENTENCE.** Every row carries its condition or it carries no date.
   This rule cost the children's digest twelve days of a wrong AMC 8 fee and window. In this
   digest it has a specific and permanent application, below.
6. **Search in Chinese** for Taiwanese schemes, and convert ROC years (民國116 = 2027,
   115 = 2026, 114 = 2025).
7. **A closed window is still worth reporting, once, with its next expected date.** Then it
   becomes a watch row, not a section.
8. **Do not pad a section.** If a section has little, say so plainly and say what the next
   issue will cover instead. The 30 Nov issue did this in all three sections and is a better
   email for it.

### Rule 5, as it applies here: the institutional deadline precedes the funder's

**SCOPE CORRECTED 10 DEC 2026 — READ THIS FIRST. This rule was originally written as applying
to "every NSTC and MOE scheme", i.e. as a property of Taiwanese funders. THAT WAS TOO NARROW
AND IT COST A WRONG DEADLINE. It applies to ANY scheme requiring institutional nomination,
FOREIGN ONES INCLUDED. Evidenced on Fulbright, an American scheme: funder 31 Oct 2026, NTU's
internal cutoff 12 Oct 2026 — nineteen days, and individual submission is not accepted at all.
The test is not "who funds it" but "does the institution have to nominate".**

**For every NSTC and MOE scheme — and for every nomination-based foreign scheme — the
operative deadline is HER UNIVERSITY'S internal cutoff, not the funder's.** The 研發處 reviews and batch-forwards applications, so it closes earlier,
and the gap differs between institutions. Verified instances:

- **專題研究計畫 116年度:** NCKU's internal cutoff 115/12/31 (31 Dec 2026) 10:00am, system
  closing at that moment with no further uploads or edits. Other universities sit at various
  points in late December.
- **國外短期研究 116年度:** NSTC's own cutoff was 12 Aug 2026. One university's internal cutoff
  was 11 Aug; another closed its online system on 5 Aug. **A week's gap, and in one case
  a full week.**

So a deadline row giving only the funder's date is **wrong**, not merely incomplete — it tells
her she has time she does not have. Every such row must say that her own 研發處 governs.

### Rule 2, as it applies here: the acronym collision

**"EMI" collides badly and poisons the search.** A bare query returned, on 30 Nov, in this
order: EMIS coordinator posts at American school districts (education management information
systems), Engineering Ministries International (a Christian engineering charity), and
electromagnetic-interference engineering roles. **Not one English-medium-instruction result.**

Search instead: `"English medium instruction"` in full, plus **雙語** and **英語授課**, plus
institution-level portals. The field's own English vocabulary is also worth searching directly,
because American postings use it where a Taiwanese reader would say EMI:
**"multilingual learners"**, **"secondary English education"**, **"TESOL"**, **"bilingual
education"**.

---

## Verified findings

Dated. Re-verify anything older than one cycle before repeating it in an email.

### 1 — Research funding

**NSTC 116年度 專題研究計畫 — verified 30 Nov 2026. LIVE.**

- Annual general research grant call (一般型研究計畫, with the 新進人員 track alongside).
  116年度 = **2027 execution year**.
- Fully online through 學術研發服務網; no paper submission.
- **Deadline: her own university's internal cutoff, late December 2026.** NCKU's is
  115/12/31 10:00am. See rule 5 above — this is the row that must never carry a bare date.
- **學術倫理教育: at least six hours within the past three years**, required of *every listed
  project participant*, not only the PI. A co-investigator's lapsed certificate can hold up
  an otherwise finished submission. This is an NSTC-side requirement surfaced through NCKU's
  announcement.
- **Limit as printed:** read through institutional announcement pages, not NSTC's own call
  document, which did not surface in readable form. The structure and the end-of-December shape
  are consistent across several universities' notices.

**Spencer Foundation Small Research Grants — verified 30 Nov 2026. PAUSED.**

- Its own programme document: **will not open new competitions January–June 2027**, not
  currently accepting applications, refreshed grantmaking approach and future schedules to be
  **announced June 2027**.
- **Conflict reported, not resolved:** the aggregator Atomgrants lists "anticipated" dates of
  January 2027 and July 2027. Contradicts the foundation. Believe the foundation; the
  aggregator generates plausible dates rather than reporting them.
- Standing eligibility, stable and favourable: **international applicants eligible**; PI and
  co-PI need an **earned doctorate**; must be **administered by a non-profit or public
  institution**, never paid to an individual; **up to US$50,000 over 1–5 years**; USD budget,
  English proposal.
- Added on verification, 30 Nov: **no indirect costs may be budgeted**; projects **may not
  exceed five years**; a PI or Co-PI **may hold only one proposal with Spencer at a time**;
  proposals must be *research* (a programme evaluation with no significant research component
  is ineligible); programme contact **smallgrants@spencer.org**. The official page itself
  currently reads as closed, which corroborates the pause. Third-party pages list an
  **15 Apr 2026** sponsor deadline for the last cycle — consistent with a pause beginning after
  it.
- **Limit as printed:** the readable version of the document is not freshly dated; confirm on
  spencer.org before building a timeline around June.

### 2 — Funded visiting scholar

**The honest headline of issue 1: both main routes closed within the last four months.** That
is a reason to put two dates in a calendar, not to search harder. Printed as the lead of the
section rather than buried.

**NSTC 補助科學與技術人員國外短期研究 — verified 30 Nov 2026, CORRECTED the same day.
CLOSED; next cycle mid-2027.**

> **CORRECTION, issued 30 Nov 2026 in the Chinese re-send of issue 1.** The English issue said
> the next round would "open around June and close in early August 2027." **The second half was
> wrong, and wrong in the direction that costs her time.** The current 作業要點 gives the normal
> cycle as 約6月來函、**7月底申請截止**、11月公布核定名單. The 116年度 round's 12 August was
> *later than the standing pattern, not the pattern itself*. Told "early August," she would have
> lost two to three weeks. **Report the earlier of two conflicting dates and say why** — now a
> general rule, in the standing rules above.

- 116年度 round closed **115/8/12 = 12 Aug 2026**. One round per year.
- **Next: 117年度, 約6月來函, 截止 END OF JULY 2027** (not early August), 11月公布核定名單, for
  travel in 2028. Plan to the end of July; her university's date is earlier still.
- **Conflict, reported not resolved:** the 作業要點 says end of July; 116年度 actually closed
  12 August. Work to the end of July — the earlier date is the safe one.
- Legal basis, worth citing because versions are in circulation:
  〈補助科學與技術人員國外短期研究作業要點〉, 111年10月13日科會科字第1110063980F號函修正,
  112年5月23日科會科字第1120029834B號函再修正. Several universities host older copies.
- Internal cutoffs ran 5–11 August against NSTC's 12th. See rule 5.
- **THREE LEVELS OF COMMITTEE REVIEW: 系所、院、校教評會**, before 研發處 forwards the batch.
  This is the hardest constraint in the whole item — committee calendars cannot be joined late.
- **Application documents** include a **語言能力證明** and a **國外研究計畫書**, plus 申請書
  (表I120, containing 計畫摘要 表I121 and 計畫說明 表I122), 個人資料表, and **at most three**
  publications from the last five years (表I127). Neither the language certificate nor the
  five-year publication record can be produced in the week of the deadline.
- **During and after:** 抵達通知 filed in NSTC's 短研系統 within **two weeks** of arriving;
  撥款 requested 3–6 weeks before the research starts; 核銷 within two months of returning.
  **返國停留累計不得超過30日** unless NSTC specifically agrees — this shapes any mid-stay trip
  home, and is the kind of condition that only matters once it has been broken.
- **Eligibility: full-time status.** Anyone who previously held NSTC funding for domestic or
  overseas study must have **discharged the resulting service obligation by 31 December of the
  preceding year.** This is the condition that cannot be fixed in August, so it is the one to
  check first.
- A **personnel review inside her own university** is also required before departure, separate
  from the NSTC application.
- **The long-lead item is the host invitation**, not the application. An application in
  August 2027 needs a host agreed by then. Printed advice: ask UT Austin now whether the
  department would host a stay longer than a summer — an agreement in hand in spring beats an
  enquiry in July.

**Fulbright Taiwan Senior Research Award — verified 30 Nov 2026. CLOSED; next ~31 Oct 2027.**

- Administered locally by the **Foundation for Scholarly Exchange**.
- 2027-28 competition closed **31 Oct 2026**. Next deadline ~**31 Oct 2027** for 2028-29.
- Full timeline, which explains the year's lead: nomination follows a Board meeting, **final
  approval from the US Foreign Scholarship Board ~March** of the following year, grant may
  start **any time between 1 Aug 2027 and 31 May 2028**, ending no later than 31 Aug 2028.
- **Eligibility, found 30 Nov and printed with its limit:** the applicant must be **serving at
  a domestic (Taiwanese) university or research institution**, and must have held the rank of
  **助理教授 or 助研究員 (inclusive) or above for a full three years** at the time of
  application. Listed fields include **社會科學與教育**. *Limit as printed:* this comes from a
  university's compiled 2025-26 獎助總覽, not the foundation's own page — she was asked to check
  it against fulbright.org.tw.
- **Naming trap, printed:** Fulbright Taiwan names categories by award, not by rank, and
  **there is no page called "senior scholar"**. The relevant one is the **Senior Research
  Award**. The September and October 2026 deadlines that also surface belong to the
  postdoctoral and student awards and to the awards for US citizens — a live instance of the
  three-filter rule.

**NTNU EMI 教學資源中心 (RCEMI) 國外移地訓練 OUTA — verified 30 Nov 2026. 2026 round closed.
WATCH.** https://rcemi.ntnu.edu.tw/

- An overseas training placement, not a fellowship, and domestic in administration. The centre's
  own name for it is **國外移地訓練 OUTA** — use that, not a description.
- The centre was established in **2022**. Its programme areas: 跨校支持系統, 教師培訓,
  教師專業社群, 學術英語人才與領導課程, 國外移地訓練 OUTA, 成果發表, 影音資源. It has hosted an
  international conference, *Reimagining EMI Practices*.
- **Eligibility: currently teaching at a tertiary institution in Taiwan AND having actually
  taught EMI courses within the past five years.**
- Printed consequence: if she has taught EMI courses this is a short funded overseas placement
  with a far lower barrier than a fellowship. **If she has not, that five-year clause is an
  argument for teaching one.** — an eligibility condition that is also career advice, which is
  the most useful shape an item in this digest can take.
- No 2027 call read yet.

### 3 — Faculty vacancies

**Issue 1 did not produce a vacancies list, and said so.** The reason is structural and worth
keeping:

1. The job boards holding these postings **do not render in this container**. Only what a
   search index has captured is reachable — partial, stale, weighted to what is most linked
   rather than most relevant. This is the same egress limitation the children's digest
   documents for ~30 domains.
2. **The EMI acronym collision**, above.

**NTU 雙語教育中心 資源組 (EMI 教學資源中心) 專員 — verified 30 Nov 2026. Current.**

- **Administrative specialist, not a faculty line.** Printed as such, explicitly below the
  level she asked about, and kept because it maps where Taiwan's EMI money is going.
- ~60% planning and running workshops, lectures and sharing sessions; 30% helping build EMI
  systems and structures; remainder assigned projects. **CEFR B2+** English.

**Near-misses, printed for the pattern rather than as options.** Both closed:

- **Assumption University** — tenure-track, secondary English education and/or multilingual
  learners, Fall 2027 start, materials due 29 Nov 2026.
- **Regis University** — assistant or associate, secondary education, Aug 2027 start,
  preferred date 12 Oct 2026.
- **What they establish:** the field says "multilingual learners" and "secondary English
  education" where she would say EMI; and **deadlines land in October and November for an
  August start.** That is the recruitment rhythm to plan around, and it is the most useful
  thing the two dead postings gave.

**Taiwan's own EMI infrastructure is the standing lead**, and it would not have been found by
searching for jobs. Established EMI centres, built out under the bilingual policy, at:

- **National Taiwan Normal University** (EMI 教學資源中心 — runs training, including the 移地培訓)
- **National Taiwan University of Science and Technology** (EMI TA and mentor training)
- **National Chung Hsing University**
- **National Taiwan University** (雙語教育中心)

These centres run training, they hire, and they are the natural institutional home for work at
the intersection of curriculum and instruction, EMI and faculty development. For her they are
also **domestic — no visa, no relocation, and a policy tailwind.**

---

## The source set

Established 30 Nov 2026 so that section 3 stops being methodological and becomes a list. Where
a board cannot be read from here, **name it and say why** rather than quietly omitting it.

| Region | Source |
|---|---|
| Taiwan | 全國大專教師人才網; the 人事室 pages of the universities with EMI centres |
| UK / Ireland | jobs.ac.uk |
| North America | HigherEdJobs; jobs.chronicle.com |
| Europe | Academic Positions; EURAXESS |
| Disciplinary | AERA and AILA job listings — curriculum-and-instruction and applied-linguistics posts appear here before the general boards |

**Funding sources still to work through**, in this order, as announced in issue 1:

1. MOE schemes alongside NSTC's.
2. Bilateral programmes pairing Taiwan with a specific country — NSTC's joint calls, JSPS,
   DAAD, the British Academy.
3. Discipline-specific education funders beyond Spencer.

Where a scheme needs an EU host contract or US residence, **say so and drop it** rather than
listing it.

---

## Issue log

| Date | Lead item | Notes |
|---|---|---|
| 2026-11-30 | NSTC 116年度 專題研究計畫, closing late Dec, her university's date governs | Issue 1, English. Sent on a Monday rather than making her wait for Thursday. Three sections. Both visiting-scholar routes reported closed with next dates. Section 3 reported honestly as not yet a list, with the collision and the source set documented. |
| 2026-12-07 | **師培中心 116年8月1日 起聘職缺的公告窗口是NOW** — and AERA is closed to her on all three filters | Issue 3. Led with a NEGATIVE result: AERA Research Grants require US citizenship, US permanent residence, or **US institutional affiliation** — the three-filter rule's first complete triggering on a funder. Established that the international education-funder route is structurally narrow (AERA closed by eligibility, Spencer paused), so the strategy shifts to NOMINATION-BASED schemes. Added NAER 委託研究 as a new item with its nature stated plainly (procurement, not a grant). Section 3 pinned the Taiwan hiring lead time at **6–9 months** from six real closed postings, which places the 2027-08-01 window at **now through Feb 2027** — and nothing for that start date has appeared yet, meaning not-yet rather than missed. |
| 2026-12-03 | **Harvard-Yenching Institute 訪問學者** — the first genuinely open route in two issues | Issue 2. Led with a correction to an EXPECTATION rather than a fact: issue 1 promised MOE schemes, and MOE has no individual-faculty bilingual research grant. Established that NSTC's bilateral calls are a dozen separate country windows that institutional 轉知 catches and search does not. Section 3 became a real list and the list's honest answer was "nothing open that fits" — plus the Taiwan hiring rhythm (Feb 1 / Aug 1 starts, deadlines six months earlier) and the finding that EMI requirements attach to disciplinary posts, not education-discipline posts. |
| 2026-11-30 | Same, re-sent as 中文版 with links | She asked for Chinese and for links on every resource. The re-send **led with a correction**: the next 國外短期研究 round closes **end of July**, not early August. Verification for the links also produced the three-level 教評會 requirement, the 表I120/I127 document list, the 30-day return limit, Fulbright's three-years-at-rank condition, the reverse-direction fulbrightscholars.org "Taiwan Award", and Spencer's no-indirect-costs and one-proposal-at-a-time rules. **The link rule paid for itself on the first issue** — verifying addresses is what surfaced all of it. |


---

## 2026-12-03 — standing findings

### THE UNIFYING FINDING OF THIS DIGEST SO FAR: HER INSTITUTION IS THE GATEKEEPER, IN FOUR DIFFERENT OFFICES

Two issues in, the single most useful thing this digest has learned is not about any one scheme.
**Almost nothing here is applied for directly. Her own university stands between her and the
opportunity — but a DIFFERENT OFFICE each time, and knowing which office is most of the work.**

| Opportunity | The office that gates it | What it does |
|---|---|---|
| NSTC 專題研究計畫 | **研發處** | Sets an internal deadline earlier than NSTC's; batch-forwards |
| NSTC 國外短期研究 | **研發處 + 系所／院／校三層教評會** | Three committee levels before forwarding — the hardest scheduling constraint found |
| **Harvard-Yenching 訪問學者** | **國際處** | **Nominates. Direct applications are not accepted at all** |
| 教育部 BEST（雙語化學習計畫） | **院 / the university's BEST project team** | There is no individual application; the money flows through the college's plan |
| NSTC 雙邊協議 | **研發處's 計畫徵求 bulletin** | The only practical way to learn a country window exists |

**So the highest-value question in this digest is rarely "am I eligible?" It is "which office
in my own university handles this, and when is its internal round?"** That question is cheap —
usually one phone call — and it is the one that cannot be answered by any amount of searching
from here. Lead with it whenever a new scheme appears.

**Corollary for how to write this digest:** when an item is institution-gated, the actionable
step is never "apply by X." It is "ask office Y before X." State the office by name.

### HARVARD-YENCHING INSTITUTE VISITING SCHOLARS — the first open route in two issues

https://harvard-yenching.org/visiting-scholars-program

- **Partner-nomination only.** Exclusively for full-time faculty at HYI's partner institutions
  in Asia, and **direct applications are not accepted** — the nomination comes through the
  university's international office.
- **Taiwan has partner institutions: NTHU's international office hosts a 2027-28 HYI invitation
  letter.** So the route is open to Taiwanese scholars; whether it is open to *her* depends on
  whether her university is a partner. **That is the first question, and only her 國際處 can
  answer it.**
- **Ineligible: anyone whose non-Asian PhD was obtained within the past five years.** Reads
  backwards as favourable to a mid-career or senior scholar.
- One partner's (Macau) materials mention a **three-years-full-time-faculty** service
  requirement; **unconfirmed as an HYI-wide rule** and recorded as that partner's document.
- Visit period, 2027-28 cycle: **August 2027 – June 2028**; programme begins 1 August;
  notification **late February**.
- Contact **hyiprog@fas.harvard.edu**, but it does not take individual applications.
- Field fit: humanities and social sciences in Asia — education research sits inside that.

**DEADLINE CONFLICT, THREE-WAY AND UNRESOLVED FROM HERE.** HYI's own general page says the
annual deadline is **15 September**; older partner invitation letters say **30 September**; and
CUHK's page was still advertising "now inviting applications for 2027-28" in December 2026,
which cannot be reconciled with a 15 September 2026 deadline for that cycle. **Work to
15 September** — the earlier of two conflicting dates, per the standing rule — and note that
the conflict points at the same answer as everything else here: **the binding date is her
國際處's internal nomination round, not HYI's.**

### MOE HAS NO INDIVIDUAL-FACULTY BILINGUAL RESEARCH GRANT — AND THE MONEY IS STILL RELEVANT

Issue 1 promised to work outward to "MOE schemes." The honest result is that the promise was
built on a wrong assumption, which is why issue 2 **led with a correction to an expectation
rather than to a fact** — a new kind of lead for this digest and worth keeping as a pattern:
*a statement about what the next issue will cover is a claim, and it gets corrected like any
other.*

**大專校院學生雙語化學習計畫 (BEST)** is MOE's main bilingual instrument and it is
**institutional**:
- Universities apply as 全校型 or 領域型; tracks are 標竿計畫 and 重點培育計畫; 領域型 picks at
  most two fields. Stated target included 6 全校型標竿學校.
- **Phase 2 runs 115–121 學年度 in three stages (2+2+3); 115–116 學年度 is stage 1.**
- Applications require the phase-1 (110–114) self-evaluation plus the phase-2 plan, with
  **college-level faculty and course data**.
- Legal basis: 〈大專校院推動雙語化計畫補助暨經費使用原則〉, amended 114年5月 —
  https://edu.law.moe.gov.tw/LawContent.aspx?id=GL002094
- Documents are hosted at `best.twaea.org.tw` (台灣評鑑協會 administers). **Only documents were
  read, not the site's landing page**, so it was not presented as the official portal.

**Why it still matters to her, and this is the advice that replaced the missing grant:** the
money buys faculty expansion and EMI teaching capacity, and the plan is written in
**college-level** faculty and course data. So EMI resource inside her university flows through
**the college's plan**, not through anyone's application form. The route in is to join the
BEST project team or to get her courses counted in the college's EMI data. **Internal politics,
not a form** — harder to act on than a deadline, but better than a non-existent application
route.

### NSTC BILATERAL CALLS ARE A DOZEN WINDOWS, AND SEARCH CANNOT TRACK THEM

- **臺加 (NSTC–NSERC) 2027年度**: internal cutoff 115年3月23日, **past**. Execution
  1 Jan 2027 – 31 Dec 2029, three years.
- **臺菲 2026年度**: two-stage — the Philippine side submits to DOST first, then NSTC receives
  full proposals roughly late April to mid-June 2026.
- 臺捷 and 臺以 calls also exist.
- **No 116年度 call for Japan, Germany or the UK surfaced. Recorded as "not found", NOT as
  "does not exist"** — the distinction this digest holds itself to.
  *(**CLARIFIED 14 DEC 2026 — THE YEAR WAS THE PROBLEM, NOT THE COUNTRIES. The open calls are for
  2028年度 and 2028-2033年度: this programme's calls run ONE TO TWO YEARS AHEAD of the execution
  year, so searching "116年度" could not find the windows that were open. Not a search failure —
  the right question asked of the wrong column.** See the 14 Dec findings block.)*

**THE MECHANISM FINDING, which is worth more than any one date: these are not one annual window
but a dozen country-specific ones scattered through the year, and the thing that reliably
catches them is the 研發處's 計畫徵求 bulletin, not searching.** University research-office
relay pages ARE readable from here — 南臺科大's carried the 臺菲 call in full
(https://aric.stust.edu.tw/tc/news/225-92529-n · https://news.stust.edu.tw/id/92529).
**Action given: check whether her own 研發處 bulletin offers email subscription or RSS.** If it
does, this section converts from "I go looking" to "the system notifies her," which is the
correct division of labour and should be said plainly rather than quietly preserving a job for
this digest.
**Limit:** every timetable above came from university relay pages; NSTC's own 徵求專區 has never
rendered here.

### TAIWAN'S FACULTY HIRING RHYTHM — AND IT MIRRORS THE AMERICAN ONE

Every vacancy found on 3 Dec started on **2月1日 or 8月1日**, with application deadlines roughly
**six months earlier**. The 2027年2月1日 starts closed in July–August 2026.

**So postings for 2027年8月1日 starts appear between now and spring 2027** — that is the window
to watch, not the summer. And it is the **same shape as the American finding in issue 1**
(October/November deadlines for August starts): **hiring is decided in the autumn and begins the
following summer**, on both sides. Plan recruitment-watching around autumn, not around the start
date.

### THE EMI / EDUCATION SPLIT IN TAIWANESE VACANCIES — the most practical search finding yet

The postings found split into two groups that **barely overlap**:

| Group | Examples | EMI? | Field? |
|---|---|---|---|
| English-medium teaching required | 臺大生物科技與食品營養學程 (營養生化 taught in English); 陽明交大材料系 (rolling call, 2027年2月1日 or 8月1日 starts) | **Yes** | **Not education** |
| Education / 課程與教學 | 臺大師資培育中心 (2027年2月1日 start; STEM 跨領域教學 and AI 在教育上的應用; its course list for teaching plans **includes 課程與教學**) | **Not mentioned** | **Yes** |

**THE GENERALISATION: in Taiwan, "英語授課" is currently a staffing condition attached to
DISCIPLINARY department posts, not a condition on EDUCATION-discipline posts.** Consequences for
how to search, and they are concrete:
- Searching 英語授課 returns science and engineering lines.
- Searching 課程與教學 returns posts that never mention EMI.
- **The overlap, where it exists at all, lives in 師培中心, 雙語教育中心 and 教學發展中心 — not
  in academic departments.** Watch those units' 人事 announcements directly.

**師資培育中心 is the natural institutional home for 課程與教學 in Taiwan, and it does open
tenure-track lines** — NTU's was a 助理教授(含)以上 line. Add 各校師培中心 to the source set as a
first-class target rather than relying on keyword sweeps of the 人才網.

### THE EXCLUSION FILTER IS WORKING, AND IT WAS SHOWN RATHER THAN CLAIMED

臺師大英語學系's 誠徵**教學組**專任(案)教師 (https://www.eng.ntnu.edu.tw/?p=27673) was found and
**excluded**, because 教學組 is a teaching-track line and she ruled out lecturer/teaching-track
posts when she set this digest up. 東海大學英語中心's post (2026年8月1日 start, past) is the same
category. **Printing the exclusion with its reason is better than silently dropping it** — it
shows her the filter is real, and it teaches the vocabulary (教學組 = teaching track) she needs
to filter for herself.

Also recorded as shape-right/field-wrong: 中央大學英文系's **Tenure Track Position in Literary
and Cultural Studies** (https://english.ncu.edu.tw/?p=14431) — correct rank type, wrong field.

### 全國大專教師人才網 IS NAVIGABLE, AND THE LIMIT IS MINE NOT THE SITE'S

The front end (https://tjn.moe.edu.tw/EduJin/) works and individual vacancies have their own
pages, in the form `tjn.moe.edu.tw/EduJin/Opening/Detail?num=28481`. So it can be read
posting-by-posting.

**But filtering on the site cannot be done from this container — only what a search index
captured is reachable.** Said plainly in the email: **this is my limitation, not a shortage of
vacancies, and she will get a more complete list by filtering the site herself** with
課程與教學 / 雙語 / 英語授課 / 師資培育. **What this digest can contribute instead is the rhythm,
the likely institutional homes, and the keywords** — and those three were delivered. That
division of labour should be stated whenever a source is better used by her than by me, rather
than pretending to a completeness this container cannot reach.


---

## 2026-12-07 — standing findings

### AERA RESEARCH GRANTS ARE CLOSED TO HER — the three-filter rule's first complete triggering

https://www.aera.net/Professional-Opportunities-Funding/AERA-Funding-Opportunities/Grants-Program/Research-Grants

**Eligibility: US citizens, US permanent residents, or non-US citizens AFFILIATED WITH A US
UNIVERSITY OR INSTITUTION.** For a Taiwanese national at a Taiwanese university: **citizenship
fails, residence fails, and affiliation fails.** This is the first time since the digest began
that the three-filter rule (issue 1) has knocked out all three conditions on a single funder, and
it is worth keeping as the worked example for American funders generally.

**A second gate behind the first:** the programme supports international datasets (PISA, PIAAC,
TIMSS) **but requires that a study using them INCLUDE US EDUCATION.** So the data route is closed
too — useful because that is the obvious workaround and it does not exist.

Other terms, recorded for judging other US funders: up to **US$35,000**, one to two years; PI
needs a doctorate by the award start; prior AERA Research Grant recipients (PI or Co-PI) may not
reapply; most recent cycle closed **20 May 2026** and the page marks it passed; **no 2027 date
announced**. The **AERA-NSF** joint programme follows NSF money and therefore serves US research —
same conclusion.

**DO NOT RE-REPORT AERA AS A POSSIBILITY.** Add to a dead-leads list for this digest.

### THE STRATEGIC CONCLUSION OF ISSUE 3, and it should steer the next several issues

Issue 2 promised to work outward to "education-specific funders beyond Spencer." Walking that
line to its end produced a **narrower answer than expected, and the narrowness is the finding:**

| Funder | Status for her |
|---|---|
| **AERA** | **Closed by eligibility** — all three filters fail |
| **Spencer** | **Paused** — no new competitions Jan–Jun 2027; refreshed approach announced Jun 2027 |

**This is not a search failure. The education-research funding structure is built around
researchers employed at American institutions.** So:

**HER RESEARCH MONEY IS NSTC AND MOE. HER INTERNATIONAL MONEY MUST COME FROM SCHEMES THAT REQUIRE
A HOME INSTITUTION TO NOMINATE OR A HOST INSTITUTION TO INVITE — not from open calls.** That is
exactly the category Harvard-Yenching occupies, which is why it is worth the effort.

**Next issue's section 1 follows directly from this** and should NOT start a fresh list: look for
nomination- and invitation-based international schemes — NSTC bilateral calls aside, the national
academic-exchange bodies that operate nomination programmes in Taiwan. **A stated plan derived
from a conclusion is better than a stated plan derived from a category.**

### NAER (國家教育研究院) 委託研究 — new item, and its NATURE matters more than its existence

https://www.naer.edu.tw

**Why it belongs:** NAER is Taiwan's official curriculum-research body, running national
curriculum development and international assessments — a **PIRLS 2026** application-form template
surfaced in the same search. **Almost exactly aligned with 課程與教學.**

**But it is procurement, not a grant, and saying so is the whole value of the entry.** Per the
〈國家教育研究院委託研究計畫作業要點〉 on the MOE's law system: 委託研究 is NAER units **spending
public budget** to commission research from schools, academic institutions, groups, legal persons
**or individuals**, with results serving **政府機關業務改進或政策研擬**; above a threshold it runs
under the **政府採購法**.
https://edu.law.moe.gov.tw/LawContentHistory.aspx?hid=2038&media=print

**In plain terms: a commissioned project with a client and a deliverable, not a
self-defined research grant.** The money is real and the field fit is real, but the logic is
**policy need rather than academic curiosity**, and the writing and reporting differ accordingly.
**Knowing that difference matters more than knowing the body exists** — and it is the kind of
thing an aggregator would never tell her.

**Three limits, all recorded as incomplete:**
- The 作業要點 read was the **101年 version**; the current one may be amended.
- The current 〈研究計畫管理作業要點〉 (113年修正) governs **in-house** budget projects but mentions
  staff applying for and executing 院外公開徵求之研究計畫 — so both routes coexist.
- **No open 公開徵求 announcement was found.** Real tenders live in the site's 標案／公告 area.

**Excluded in the same breath, because it appears in the same search results:** NAER also recruits
**in-house 研究人員** (e.g. 教育制度及政策研究中心 徵助理研究員〈含〉以上, posted to 115/6/30,
requiring an MOE-recognised doctorate). **That is a POST, not funding**, and it falls inside the
research-fellow category she excluded when setting this digest up — so it does not enter section 3.
**Printing the exclusion with its reason is better than silently dropping it.**

### THE TAIWAN HIRING LEAD TIME IS 6–9 MONTHS, EVIDENCED FROM SIX CLOSED POSTINGS

Issue 2 inferred the rhythm (starts on 2月1日 or 8月1日, deadlines about six months earlier).
Issue 3 pinned it with actual 師培中心 postings — **and every one of them is closed, which is
precisely why the evidence is trustworthy:**

| School | Deadline → start | Lead time |
|---|---|---|
| 臺大師資培育中心 (STEM 教育/AI 教學應用, 助理教授含以上 1名) | 2026/8/18 → **2027/2/1** | **~6 months** |
| 屏東科技大學師培中心 (幼兒園教育學程, 助理教授以上) | 115/1/23 → **115/8/1** | **~6 months** |
| 臺北大學師培中心 (教授／副教授／助理教授 2名) | 114/4/30 → **115/2/1** | **~9 months** |
| 臺南大學師培中心 | — (starts 114/8/1 and 115/8/1) | — |
| 臺師大 師資培育學院 / 教育系所 | — (starts 115/2/1 and 115/8/1) | — |

**THE OPERATIVE CONCLUSION: a 116年8月1日 (2027-08-01) start means announcements and deadlines
falling between November 2026 and February 2027 — i.e. NOW.** And **no 116/8/1 師培中心 posting
has surfaced yet**, which under a 6–9 month lead time means **not yet published rather than
already missed.** That distinction is the most actionable sentence in issue 3 and should be
restated while the window is open.

### 師培中心 IS CONFIRMED AS THE INSTITUTIONAL HOME — six for six

Issue 2's structural finding gained strong support: **all six postings found on 7 Dec sit in
師資培育中心 or 教育系所. Not one was in a disciplinary department.** Combined with issue 2's
finding that 英語授課 attaches to disciplinary posts rather than education-discipline posts:

**The overlap of 課程與教學 + EMI lives in 師培中心, 雙語教育中心 and 教學發展中心 — and 師培中心
demonstrably opens tenure-track lines, up to 教授 level** (臺北大's posting ran 教授／副教授／
助理教授).

**So section 3's deliverable changed shape, deliberately: a WATCH LIST rather than a job list**,
because a job list expires and a watch list does not. The six schools' 師培中心 and 人事室 pages
plus 全國大專教師人才網, checked every two or three weeks from now to February 2027.

**And the division of labour was restated: she can filter the 人才網 on site and this digest
cannot** (only search-index fragments are reachable here). **What this digest contributes is the
rhythm, the institutional homes and the keywords.** Say that rather than implying a completeness
this container cannot deliver.

### HARVARD-YENCHING — PROGRESS IS "KNOWING WHICH PAGE", AND A PRECISION UPGRADE ON ISSUE 2

**New today:**
- **Scale, from HYI's own About page** (https://harvard-yenching.org/about): **more than sixty**
  universities and research centres across mainland China, Hong Kong, Japan, South Korea,
  **Taiwan**, Singapore, Thailand, Vietnam, Cambodia and India.
  **NUMBER CONFLICT REPORTED:** a Harvard-side page says "more than 50". Neither is the partner
  list; **prefer HYI's own page**, per the standing rule.
- **There is a page that IS the answer, and it was not retrievable: "Partner Institutions in
  Asia"**, linked from HYI's own navigation. **Named to her rather than guessed at** — this is
  Standing Rule 8 working in the useful direction: naming the page beats inventing its URL.
- **NTU has the clearest documented tie:** HYI supports the **"NTU & HYI Academic Book Series"**
  published by 臺大出版中心 with 臺大文學院; NTU faculty have held HYI fellowships (a 2004 NTU
  History assistant professor as visiting scholar).

**PRECISION UPGRADE, not a correction, on issue 2's NTHU claim.** Issue 2 said NTHU's 國際處 hosts
a 2027-28 HYI invitation letter. **That document's existence remains the strongest evidence
available**, because invitation letters go to partner institutions. **But the claim is now stated
exactly: what was read is THAT THE DOCUMENT IS HOSTED on NTHU's 國際處 site — it was never opened,
its contents were never read, and no internal nomination deadline was read.** Today's search
independently found only a 2004 visiting scholar who taught at Tsing Hua, which evidences a
scholar's affiliation, not the institution's partner status.

**The distinction to keep: a document's PRESENCE at an institution is weaker evidence than its
CONTENTS, and both are weaker than the organisation's own list.** Issue 2 did not overclaim, but
it did not mark the gradation — and marking it is what lets her judge how hard to lean on it.

### ADDRESSES CONFIRMED 7 DEC

AERA Research Grants · HYI About · NAER · the MOE law page for NAER's 委託研究要點 ·
屏科大人事室 · 臺北大師培中心 · 臺南大人事室 · 臺師大教育學院 · 臺師大師培處 · 政大 cd.nccu.edu.tw
— all added to the verified URL table above.

**Named but deliberately NOT linked:** HYI's "Partner Institutions in Asia" page (exists in HYI's
navigation, content not retrieved); AERA and AILA job-board paths (still unconfirmed — and the
email explicitly separated this from AERA's *funding* ineligibility, so the two are not confused).

### THE HEADING CHECK RAN IN THREE STEPS, per the children's-digest fix of 6 Dec

The children's digest failed this on 6 Dec by confirming the expected set was *present* in both
bodies without comparing the two bodies to each other. Applied here properly: **plain-text
headings listed (一…五); HTML h2 headings listed (一…五); the two lists confirmed IDENTICAL; then
confirmed they contain the three required content sections.** Passed. **The fix transfers between
the two digests and should be applied in both.**


---

## 2026-12-10 — standing findings（第四期）

Gmail id `1a25d3a061a0a24c`. Section count run separately on each body: 一、二、三 in both.

### THE CORRECTION: THE INSTITUTIONAL-DEADLINE RULE WAS SCOPED TOO NARROWLY

**Issue 1 recorded the Fulbright Senior Research Award as "closed; next ~31 Oct 2027" and
said nothing about institutional nomination.** It is right about the funder's date and wrong
about her deadline.

**The fact:** 資深學者獎助須由機關統一推薦 — the institution nominates as a body and
**individual submission is not accepted.** NTU's 國際事務處 therefore set its own internal
cutoff at **2026年10月12日**, complete materials out by **10月21日**, against the foundation's
**31 Oct** — **nineteen days.**

**The cost, stated in the email:** working to 31 Oct 2027 would put her ~3 weeks past her own
university's cutoff and, with no individual route, **she could not submit at all.** A lost
year, not a missing detail.

**ROOT CAUSE AND THE FIX, which is the issue's most durable output: Rule 5's application note
said "for every NSTC and MOE scheme". I had generalised the institutional-cutoff hazard to
the wrong category — funder nationality instead of application mechanism.** The rule's scope
is now corrected in place above. **THE TEST IS NOT "WHO FUNDS IT" BUT "DOES THE INSTITUTION
HAVE TO NOMINATE".** Any scheme answering yes has a hidden earlier deadline set by an office,
published nowhere near the funder's announcement.

### THE REGULARITY THIS ISSUE ESTABLISHED, with three independent instances

**NEARLY ALL INTERNATIONAL MONEY AVAILABLE TO HER IS NOMINATION-BASED, AND EVERY
NOMINATION-BASED SCHEME HAS AN INTERNAL DEADLINE EARLIER THAN THE FUNDER'S.**

| Scheme | Funder's date | Institutional date | Gap |
|---|---|---|---|
| Fulbright 資深學者 2027-28 | 31 Oct 2026 | NTU 12 Oct 2026 | **19 days** |
| 國科會 國外短期研究 116 | 12 Aug 2026 | one school 11 Aug; another's system closed 5 Aug | 1–7 days, plus 三級教評會 |
| 蔣經國基金會 all categories | varies | 機構同意函 required | unknown |

**This is the strategic conclusion of issue 3 arriving with a price tag attached.** Issue 3
concluded her international money must come from nomination- or invitation-based schemes.
**Issue 4 establishes what that costs: every such scheme moves her real deadline earlier by
an amount only her own university can tell her.**

**SO THE SECTION-2 ACTION IS NO LONGER "FIND A SCHEME" BUT "GET THE LIST".** Ask 研發處 and
國際處 for the international awards each administers, each internal cutoff, and whether 教評會
review applies. **That list exists in no public announcement — it is internal rule — and it
determines her real calendar.** Honest framing used in the email: nothing in section 2 is open
to her individually right now, so the section's content is what to do now so that next year
has something.

### 蔣經國國際學術交流基金會 (CCKF) — NEW, and the verdict is split in a specific way

Addresses added to the table above. **It runs TWO domains, cckf.org and cckf.org.tw, both
live in search results; application PDFs sit on application.cckf.org.tw.**

**ELIGIBILITY PASSES.** Awards go to 大學院校或學術機構的專任學者 plus degree students.
Applicants are classified by **the region of their institution** — 國內, 美洲, 歐洲, 亞太,
新興 — so a Taiwan-based scholar applies under **國內**. (Note the regional URL structure:
`/zh/programs/american/...` and `/zh/programs/apac/...` are OTHER regions' pages, so do not
link them as hers.)

**WHY IT LANDS EXACTLY ON ISSUE 3'S PREDICTION — the reason this entry matters beyond itself.**
The 國內 categories recurring in the award lists are **國際合作研究計畫類, 國際合作學術研討會類,
國際合作出版補助類**. A Taiwanese scholar's money from this foundation is substantially
**earmarked for international collaboration** — precisely the nomination/institution-anchored
international category issue 3 said to look for. Not symbolic: a **2016 國內 國際合作學術研討會類
award of NT$500,000 over six months** is on record. Other historical categories seen:
學術機構補助, 資料蒐集, 研討會, 編著出版, 資深學者補助.

**DATE CONFLICT BETWEEN THE FOUNDATION'S OWN TWO PAGES — the same-organisation-contradicts-
itself case, now with a second instance in this digest's history (Brilliant was the first, in
the children's digest).**
- 獎助業務 page: 研討會/出版 two rounds, **8/1–9/15** and **12/1–次年1/15**; 歐洲 doctoral and
  postdoc **12/1–次年1/15**; **其餘地區各類別 8/1–10/15**.
- 基金會簡介 page: all categories close **10月15日**, with **1月15日** and **9月15日**
  additionally for 研討會/出版.

Same structure, conflicting detail; **searching cannot settle it and only the foundation can.**
Per the standing corollary, **work to the earlier date**, with the reason given plainly in the
email: **treat the earlier date as real and the worst case is submitting early; treat the later
one as real and the worst case is not submitting.** Keep that sentence — it is the clearest
statement of the corollary this digest has produced.

**Mechanics:** 研究計畫類 and 學者補助類 go through an online system that **opens 8月1日 each
year**; documents are **機構同意函**, 計畫摘要, 計畫書 (≤7 pages), 經費預算, 主持人履歷,
近五年著作目錄. 研究計畫 ≤2 years in principle. Explicitly encourages scholars studying
**Taiwan's political, economic, social and cultural development of recent decades.**

**THE RESERVATION, AND IT IS THE ISSUE'S MOST IMPORTANT ONE: DISCIPLINE FIT IS DOUBTFUL AND
THAT IS NOT THE SAME AS INELIGIBILITY.** The foundation publishes **《漢學研究通訊》** and its
國內 recipients run to history and intellectual history (e.g. 蔡龍保, 呂妙芬). **Its centre of
gravity is 漢學 and Taiwan studies, not 課程與教學.** The "encourages Taiwan's recent social
development" clause could in principle hold Taiwanese education or bilingual policy research,
**but that is my inference, not the foundation's words.** Email framing to preserve: **she
passes eligibility, I do not know about discipline, and those are different things** — one
letter or the phone number settles it, and **no proposal-writing time should go in before the
answer does.**

**NEW STANDING DISTINCTION, worth carrying: SEPARATE THE ELIGIBILITY FILTER FROM THE
DISCIPLINE FILTER.** The three-filter rule (citizenship / residence / affiliation) decides
whether she MAY apply. It says nothing about whether a funder wants her FIELD. CCKF is the
first case where all three eligibility filters pass and the field is the open question —
and reporting it as "eligible" without the field caveat would have sent her to write a
seven-page proposal for a sinology foundation.

**Second limit recorded:** most pages read were 2013–2022 award lists and older rules; the
project term and ceiling appear as both **two years** and **three years / up to US$120,000**
in different versions. 2027 rules must come from the foundation's current announcement.

### THE "WRONG DIRECTION" TRAP HAS A THIRD INSTANCE, so it is now a habit not an anecdote

1. **fulbrightscholars.org's "Taiwan Award"** — US scholars coming to Taiwan (issue 1).
2. **Fulbright Taiwan's Sept/Oct deadlines** — postdoctoral, student, and US-citizen awards.
3. **NEW: 2027年臺灣獎助金** — open online to 6月30日, announced ON NSTC'S OWN SITE by
   **駐美國台北經濟文化代表處科技組**, for **foreign scholars coming to Taiwan.**

**The third is the most dangerous of the three, because it is published by her own national
funder in Chinese** — every surface cue says "domestic call" and the direction is reversed.
**STANDING HABIT: when a scheme's name contains "Taiwan" or 臺灣, check its direction before
anything else.**

### 輔仁大學 教育領導與發展研究所 — the only field-adjacent open posting, 2026/12/31

Found on NSTC's 求才訊息 page (link in the table). **The institute's own URL was not confirmed,
so it was named without a link**, per the link rule.

**Field adjacency is real:** 教育領導與發展 sits on the **教師專業發展** line, the third
category she included when setting up this digest.

**EXCLUSION FILTER APPLIED, AND THE POSTING DEFEATS A CLEAN VERDICT — which is itself the
finding.** The notice reads **「專任／專案教學人員」, two appointment types in one posting.**
專任助理教授級(含)以上 qualifies; **專案** is a fixed-term project appointment and **教學人員**
points at teaching-track, both inside her stated exclusions. **So it cannot be judged either
way from the notice.** The email gave the first question to ask rather than a verdict: **is
this line 專任教研, or 專案教學?**

**NEW HAZARD: A SINGLE POSTING CAN STRADDLE THE INCLUSION BOUNDARY.** Until now the exclusion
filter worked by reading a posting and deciding. Taiwanese notices frequently advertise
**專任／專案** together to keep options open, so the filter cannot always return a verdict from
the text — and **"cannot tell from the notice" must be reported as such, with the
disambiguating question, rather than resolved by guessing either way.**

### THE DECEMBER TIMING READ, derived rather than searched

Issue 3's 6–9 month lead time with starts on 2月1日 and 8月1日 means **December is the posting
season for 2027年8月1日 starts.** Confirmed in shape: 全國大專教師人才網 carries many Nov–Dec
postings at assistant professor and above with deadlines spread across **Dec 2026 – Apr 2027**.
**So this is the month to check the board weekly** — a conclusion drawn from the established
rhythm, not from a new search, and said as such.

**Section limit unchanged and still mine:** the board cannot be enumerated by 課程與教學 or
師資培育 keyword from this environment, only paginated lists and scattered entries. **Coverage
here is a floor, not the real count, and the email said so.**

### WHAT WAS DELIBERATELY NOT DONE, AND WHAT NEXT ISSUE OWES

Per the no-padding rule, both stated in the email:
- **MOE competitive programmes not re-searched** (issue 3 settled that MOE has no
  individual-faculty bilingual research grant; BEST is institutional).
- **No overseas vacancies this issue** — the search budget went to the nomination problem.
  **Next issue's section 3 owes a sweep of all four boards** (jobs.ac.uk, HigherEdJobs, The
  Chronicle, EURAXESS) using "English medium instruction" in full plus multilingual learners,
  secondary English education, TESOL, bilingual education.
- **Next issue's section 1 owes NSTC's bilateral windows as a single dedicated subject** —
  carried from issue 3 and not yet done.


---

## 2026-12-14 — standing findings（第五期）

Gmail id `1a271d0f80e6bcb1`. Section count run separately on each body: 一、二、三 in both.
**Both items issue 4 owed were delivered** — bilateral calls as a dedicated subject, and the
four-board overseas sweep.

### THE YEAR-OFFSET CLARIFICATION, led with as a 釐清 rather than a correction

Issues 3 and 4 recorded that no **116年度** bilateral call surfaced for Japan, Germany or the UK,
honestly marked "not found". **The countries were never the issue: the open calls are 2028年度 and
2028-2033年度, because this programme's calls run ONE TO TWO YEARS AHEAD of the execution year.**

**Framed to her as what it is — not a search failure but the right question asked of the wrong
column — and with the practical consequence stated: if she wants a bilateral route abroad, the
things to look at now are the 2028 calls, and the lead time is far longer than this digest had
implied.** The 506-line entry is annotated in place.

**GENERALISATION WORTH CARRYING: BEFORE RECORDING A SCHEME AS "NOT FOUND FOR YEAR X", CHECK WHAT
YEAR ITS CALLS ARE CURRENTLY LABELLED WITH.** A call cycle that runs ahead of its execution year
makes a correctly-performed search return nothing, and the nothing looks like absence.

### SECTION 1 — NSTC BILATERAL CALLS, THE OWED SUBJECT, DONE

**Canonical index (more reliable than searching):** 計畫徵求專區,
`https://www.nstc.gov.tw/folksonomy/rfpOverview?l=ch`

**AND A STRUCTURAL FIND WORTH MORE THAN ANY ONE CALL: 科教發展及國際合作處 covers BOTH 科學教育
and 國際合作.** Her field's counterpart office at NSTC *is* the office that runs international
cooperation. `https://www.nstc.gov.tw/sci/ch/list/b3aa92b4-989b-43a9-b21d-0122c2ab4bc9`

| Call | Funder's date | Institutional date | Note |
|---|---|---|---|
| **2028 臺奧 (NSTC-FWF)** | 116/2/17 | **校內 116/2/10(三)** | **Cleanest instance yet — exactly one week, both dates in writing** |
| **2028-2033 臺荷 (NSTC-NWO)** | not read | **NTU 116/3/2(二) 17:00** | Requires 「國科會國合計畫校內申請書」 **signature flow completed — not an email** |
| **2028 臺法 (NSTC-ANR)** | not read | — | **Stage one received by the French ANR**; flow differs from an ordinary NSTC case |

**THE SECTION'S MOST IMPORTANT FINDING — THE DISCIPLINARY GATE SITS ON THE COUNTERPART, NOT ON
NSTC.** No bilateral call aimed at 人文社會 or 教育 was found, **and the email was careful about
what that means: not that education is ineligible, but that a bilateral call's scope is set by
the COUNTERPART AGENCY'S OWN REMIT, and counterparts differ by country.**

- **Canada's counterpart is NSERC — Natural Sciences and Engineering Research Council — which by
  its own name excludes education.** That inference is safe because it is in the name.
- **Austria's FWF, France's ANR and the Netherlands' NWO are general research councils** normally
  covering humanities and social science — **but that was my inference from what kind of body each
  is, and their remits were NOT checked one by one today. Printed as "worth checking", not
  "confirmed".**

**OPERATIONAL RULE GIVEN, and it is a new one for this digest: when looking at a bilateral call,
the first thing to check is not the deadline but whether the counterpart agency accepts education
projects. That decides the outcome earlier than anything on the NSTC side.** This is the
three-filter discipline turned around — applied to the FUNDER's scope rather than to her status.

**TWO DOMESTIC CALLS SURFACED IN THE SAME SEARCH AND WERE REPORTED AS NOT-BILATERAL:**
**116年度人文學及社會科學學術性專書寫作及經典譯注計畫** and **116年度「人文及社會科學研究卓越計畫」**.
**Neither's deadline or eligibility was read, so the names went out without dates.**

**AND THE 專書寫作 LINE IS THE LEAD TO FOLLOW — flagged in the email as the least-mentioned and
most output-aligned route this section has produced**, for a scholar wanting to turn years of
curriculum-and-instruction work into a book. **NEXT ISSUE OWES both calls' deadlines and
eligibility.**

### SECTION 2 — THE REGULARITY NOW HAS FIVE INDEPENDENT INSTANCES

| Scheme | Funder | Institutional | Gap |
|---|---|---|---|
| Fulbright 資深學者 2027-28 | 31 Oct 2026 | NTU 12 Oct 2026 | **19 days** |
| 國科會 國外短期研究 116 | 12 Aug 2026 | one school 11 Aug; another's system closed 5 Aug | 1–7 days + 三級教評會 |
| 蔣經國基金會 (all categories) | varies | 機構同意函 required | unknown |
| **2028 臺奧 FWF** *(new)* | 116/2/17 | **116/2/10** | **1 week** |
| **2028-2033 臺荷 NWO** *(new)* | not read | **NTU 116/3/2 17:00, signed off** | unknown |

**THE ONE-SENTENCE FORM THESE FIVE NOW SUPPORT, and the most reusable line of the issue:
國科會與基金會公告的是「最後收件日」，貴校公告的是「您的截止日」，而兩者之間平均差了一到三週.**
Keep this sentence — it compresses four issues of evidence into something she can act on without
reading the table.

Nothing newly open; said plainly. The action is unchanged from issue 4 (**get the list from
研發處 and 國際處**) but now rests on five instances rather than three.

### SECTION 3 — THE FOUR-BOARD SWEEP: NO MATCH, AND THE ABSENCE IS THE FINDING

Swept jobs.ac.uk, HigherEdJobs, The Chronicle, EURAXESS with **"English medium instruction" in
full** plus multilingual learners / secondary English education / TESOL / bilingual education,
**never the acronym**.

**Near-misses, each with its problem printed:** CityU Hong Kong (English Applied Linguistics,
**all three professorial ranks — usually a real tenure line**; cached page, date may have passed);
**HKUST (Guangzhou)** (Associate／Assistant Professor of Education **plus** Senior Lecturer／
Lecturer in English Language Education); Nottingham Ningbo (assistant rank, posted July 2026);
Leeds (Associate Professor of **Medical** Education, MBChB **Curriculum Lead**, closing Jan 2027 —
**curriculum leadership in the wrong discipline**).

**THE STRADDLING-POSTING HAZARD REACHED A SECOND INSTANCE — AND THE FIRST DIAGNOSIS WAS WRONG.**
On 10 Dec, 輔仁's 「專任／專案教學人員」 was recorded as **"a habit of Taiwanese notices"**. HKUST
(Guangzhou) does the same thing **in English**. **Two instances overturn the first reading: it is
a habit of the academic hiring market, not of Chinese-language notices — institutions advertise
several ranks together to keep their options open.** **So the first question about any posting is
which rank and which appointment type, never an inference from the job title.** Corrected in the
email explicitly rather than quietly.

**THE SECTION'S REAL FINDING — GEOGRAPHY, AND IT SHOULD STEER HER SEARCH FROM NOW ON.** Nearly
every posting close to her profile sits in **Hong Kong or Sino-foreign campuses in mainland
China**, not in UK/US/EU institutions themselves. **Structural: EMI is only a problem requiring
specialist academic staff in systems CONVERTING their teaching language to English.** British and
American universities do not need EMI specialists; **Hong Kong, Singapore, mainland China, Japan,
Korea and Taiwan do.**

**Two consequences given: (1) the geographic centre of her search moves to East Asia — the only
board with anything was jobs.ac.uk, and what it listed were Asian campuses; (2) it explains why
her expertise is scarce in Taiwan, because what Taiwan is doing is what manufactures these posts.
Framed as bad news and good news together: few posts, but few people who can do it.**

**Section limit, and it is mine:** all of it from search results and **cached pages**; **no live
posting's own page was read and the dates may all have passed.** The section was given as **"where
to look", not "these are open".**

**NEXT ISSUE OWES: query CityU, HKUST(GZ) and Nottingham Ningbo's own 人事室 and school pages
directly rather than sweeping the boards again** — the boards have now been shown to return
cached and stale entries for this profile.

### WHAT NEXT ISSUE OWES

1. **The two domestic NSTC humanities/social-science calls' deadlines and eligibility**, 專書寫作
   first.
2. **Direct institutional queries for the three Asian campuses**, replacing board sweeps.
3. Still open from earlier issues: whether FWF/ANR/NWO's remits actually admit education.

---

## 2026-12-17 — standing findings（第六期）

Gmail id `1a28147faea58a32`. **Section count run separately on each body, as the prompt requires:**
plain text 一、二、三 one each (lines 23 / 79 / 99); HTML `h2` = 期限一覽表 / 一、/ 二、/ 三、, the
three numbered sections one each. **ALL THREE ITEMS ISSUE 5 OWED WERE DELIVERED.**

### SECTION 1 — THE OWED CALL IS OPEN, AND IT IS THE LEAD

**116年度人文學及社會科學學術性專書寫作及經典譯注計畫 — OPEN. 徵求 115/12/2 – 116/1/29，階段=計畫書.**
Issue 5 flagged 專書寫作 as the least-mentioned and most output-aligned route this digest had produced
**and could not give a date.** It has one now, and it closes in about five weeks.

- NSTC system opened **115/12/11**; one university's **校內截止 116/1/22**, school must 備函送件 by 1/29.
- **Three categories, choose ONE, one application per year:** 人文行遠專書 / 學術性專書（不含編注、
  教科書及論文合集）/ 經典譯注.
- 學術性專書 and 經典譯注: **執行期限最長 3 年**, **研究主持費 每月 2 萬元**, 執行自 **116/8/1** 起.
- **Eligibility:** 申請機構須經核定為補助單位; PI and co-PI must meet 〈補助專題研究計畫作業要點〉
  第三點 的人文社會領域人員資格; retired staff may apply if the institution provides 寫作設備 and
  handles admin.
- **THE CLAUSE MOST LIKELY TO BITE, AND IT IS A QUALIFICATION BAR NOT A REPORTING CLAUSE:**
  **曾執行過人文行遠專書／學術性專書／經典譯注者，須敘明出版情形並上傳版權頁；尚未出版者，不得申請。**
  Flagged to her as something to settle in advance **for any prospective co-PI as well as herself**,
  because it is discovered at submission otherwise.
- **A SEPARATE STATE, REPORTED SEPARATELY RATHER THAN BLENDED:** 成大／文藻／弘光 all forwarded
  **116年度「人文學及社會科學經典譯注研究計畫」暫不徵求構想表**. This does NOT contradict the call
  above — **the call is at the 計畫書 stage; the suspended one is the 經典譯注 構想表 stage.**
  Two stages of one programme in opposite states; printed as its own paragraph.

**116年度人文及社會科學研究卓越計畫 — 公告文號 1150010826（人文處）.** 每年上限 **500萬元**,
主持費 每月 3萬元, 執行自 116/8/1 起最長 3 年. **總計畫及子計畫彙整成一案，由總計畫主持人提出.**

> **THE ELIGIBILITY READ THAT MATTERS MORE THAN THE DATES:** this is a **總計畫／子計畫 team
> programme, not an individual grant.** Its barrier is not her status but **whether she already has a
> set of 子計畫主持人 to hang under one case.** Framed to her as **next year's team-formation
> question, not this January's submission question.** Detailed eligibility text not read — said so.

### THE STRONGEST EVIDENCE THIS DIGEST HAS EVER HAD FOR ITS CENTRAL RULE

**ONE CALL (卓越計畫). SEVEN UNIVERSITIES. SEVEN DIFFERENT INTERNAL DEADLINES.**

| 學校 | 校內截止 |
|---|---|
| 文化大學 | 116/1/21 17:00 |
| 世新大學 | 116/1/22 |
| 屏東大學 | 116/1/22 |
| 政治大學 | 116/1/25(一) 17:00 |
| 長庚大學 | 系統 116/1/26(二) 09:00；校內簽核 1/26 中午；各級主管 1/27 09:00 |
| 成功大學 | 116/1/28(四) 09:00 |

**Five-plus working days of spread on one announcement.** The standing sentence
（國科會公告的是「最後收件日」，貴校公告的是「您的截止日」）**is no longer an inference.**

**AND A CONFLICT REPORTED NOT RESOLVED, per the rule:** 長庚 gives the NSTC system close as 1/26 09:00
and 成大 as 1/28 09:00. **Both cannot be the funder's own system close**; one is that school's own
processing time. **Said plainly that I cannot tell which, and to work to the earlier.**

**WHY THE SIXTH INSTANCE IS DIFFERENT FROM THE FIRST FIVE, and this is the reusable point:** the first
five show the school's date is EARLIER than the funder's. **The sixth shows the schools' dates differ
from EACH OTHER, so no school's date can be inferred from another's.** That moves "ask 研發處 and
國際處 for your own internal timetable" from **worth doing to irreplaceable** — and the ask is for
**the dates themselves, not a description of the process.**

### THE COUNTERPART-REMIT QUESTION — ANSWERED TWO OF THREE, AND THE RULE SHARPENED

Issue 5's operational rule (check the counterpart's remit before the deadline) is now tested:

| 對口 | 教育領域 | 證據 |
|---|---|---|
| **FWF（奧地利）** | **PASSES** | FWF's own discipline classification lists **503 Educational Sciences** under the **Social Sciences** group, beside psychology and sociology; humanities are a separate group |
| **NWO（荷蘭）** | **PASSES** | NWO's own research-areas list places educational sciences under social sciences; its SSH panel overview likewise |
| **ANR（法國）** | **STILL UNCONFIRMED** | only 2013/2015 Open Research Area documents found; **no current ANR remit statement read. NOT upgraded.** |

> **AND THE SAME SEARCH SUPPLIED THE COUNTER-EXAMPLE THAT SHARPENS THE RULE:** NWO's own
> **"Humanities PhD programme"** restricts eligibility to applications whose **main discipline is
> within the Humanities.** So **agency-level remit ≠ programme-level eligibility.**
> **CORRECT FORM OF THE RULE: do not ask "does this agency fund education", ask "what does THIS
> CALL's eligibility clause say". The first is a necessary condition; only the second is the answer.**

**PRACTICAL CONSEQUENCE, GIVEN AS THE SECTION'S RECOMMENDATION:** of the three bilateral routes,
**2028 臺奧 FWF is now the only one with BOTH a confirmed in-remit counterpart AND both dates in
writing** — 校內 **116/2/10**, about eight weeks out.

### SECTION 3 — HALF DELIVERED, AND THE OTHER HALF HAS A PERMANENT CAUSE

**CityU（香港城市大學）— SUBSTANTIVE PROGRESS.** Professor／Associate Professor／Assistant Professor
(English Applied Linguistics), and per the search index the university's own recruitment page states
**applications will be considered until the position(s) is/are filled.** **If that is right, issue 5's
worry that the posting's date "may have passed" does not apply to CityU — it has no closing date to
pass.** Department interests include **TESOL, English for Specific Purposes, Language and Literacy
Education.** **Still unconfirmed: whether it is tenure-track or the university's substantiation-track,
and whether it is still live — the other face of "until filled" is that it may be filled already.**

**HKUST（廣州）— LIKELY CLOSED**, an aggregator giving expiry **2026/12/8**. The 14 Dec straddling-rank
finding restated: one advertisement covering professorial and lecturer ranks is **a habit of the
academic hiring market, not of Chinese-language notices**, so the first question about any posting is
**which rank and which appointment type, never an inference from the title.**

**寧波諾丁漢 — NOT UPGRADED.** School of Education and English, Assistant Professor (Applied
Linguistics / Applied Linguistics and ELT), PhD required; an aggregator's salary band
**RMB 450,190–592,815** is **dated January 2026 and treated as stale.** Its own page not reached.

**輔仁 教育領導與發展研究所, 2026/12/31** — carried from 10 Dec, **two weeks out**, and **explicitly
marked as not re-confirmed this issue** because the page could not be reopened.

### THE METHOD LIMIT, AND IT IS NOW STRUCTURAL RATHER THAN CIRCUMSTANTIAL

**Failed to resolve today: `www.cityu.edu.hk`, `jobs.chronicle.com`, `www.jobs.ac.uk`.** jobs.ac.uk is
in this file's verified URL table as "confirmed 14 Dec" — **it does not resolve today. That is evidence
about the container, not about jobs.ac.uk; the row stands, annotated in place.**

**Combined with the children's digest's six unreachable Taiwanese domains the same morning, the general
statement is broader than yesterday's: it is not that Taiwanese domains are blocked, it is that
essentially every institutional primary page either digest relies on can only be read through the
search index.**

**Consequence written into the email:** issue 5's section-3 limit ("where to look", not "these are
open") **is not lifted and now has a reason I cannot work around.** The last mile of all three
postings belongs to her, **exactly like the institutional deadlines in section 1** — the same handover
shape, arrived at from two different directions in one issue.

### WHAT NEXT ISSUE OWES

1. **ANR's current remit statement** — the one unfinished third of the counterpart question.
2. **卓越計畫's detailed eligibility text**, from 研發處 轉知 or NSTC's own call document.
3. **Verify the three postings through a route her campus network can reach** — and say plainly that
   this is a request to her, not a research task I can complete.
4. Carry **輔仁 (12/31)** and **專題研究計畫 校內 (late Dec)** as the two nearest dates until they pass.

---

## 2026-12-21 — standing findings（第七期）

Gmail id `1a295e53ef665342`. **章節計數分別在兩份文件上各跑一次：**純文字本 一、二、三 各一（第 47／101／164 行）；HTML 本 h2 = 期限一覽表／一、／二、／三、，三個編號章節各一。**兩份相符。**另外做了一次本檔未要求但應常設的檢查：**HTML 本的每一個 `href` 都比對過純文字本的網址集合，無多出者**（`comm -23` 回傳空）。此檢查從本期起常設。

### 更正一（LEAD）— 輔仁的日期：我引用了彙整網站而沒有核對組織自家頁面

本檔在 **12/10、12/14** 把輔仁教發所截止日印為 **2026/12/31**，12/17 又當成「兩週後」帶走。今天查到**兩個互斥日期**：

| 來源 | 日期 | 來源性質 |
|---|---|---|
| **國科會求才訊息該筆職缺詳細頁** | **招募至 2026-11-30 截止** | **職缺發布端（組織自家頁面）** |
| 104人力銀行 輔仁徵才頁 | 招募至 2026-12-31 截止，收件截止同日 | 商業人力銀行（彙整網站） |

> **按本檔自己的標準（以組織自家頁面為準，不採信彙整網站），11/30 是較佳來源——而它三週前就過了。**
> **代價寫進信裡：**該職缺是**紙本寄送、郵戳為憑**（新北市新莊區中正路510號文開樓6樓）。若 11/30 為真，她會為一個已關閉的缺整理並寄出一整份紙本；若 12/31 為真，只剩十天且不是線上投遞。**兩種情況的行動相同且緊急：今天打電話給人事室或教發所。**
> **期限一覽表那一列因此寫成「這一列不是一個可以行動的期限，而是一通電話」** —— 符合「期限表是一個句子」的規則：條件寫不出來，就不要假裝它是日期。

**附帶發現，並且是一條新的辨識習慣。** 該公告職稱為「**助理教授級（含）以上專任／專案教學人員**」。「專任」在篩選內，「**專案教學人員**」是約聘教學職、依篩選要排除。
> **12/14 記下「一則廣告橫跨多個職級」。今天是第三種形式：橫跨的不是職級，是聘任型態（專任 vs 專案）。**
> **固定問句升級為：「哪一個職級、哪一種聘任」，兩者都不能從標題推論。**

另記：該公告寫 **「具英語授課經驗者優先考量」**，直接對應她的 EMI 專長。

### 更正二 — 卓越計畫有「個別型」，而上一期把它寫成只有整合型

12/17 本檔寫：此案是「總計畫／子計畫的團隊型計畫，不是個人型補助」，並建議她當成**明年的團隊組成問題，而不是今年1月的送件問題**。

**公告原文（長庚大學轉載）：本公告所徵求之研究計畫可為「個別型」或「單一整合型」**，皆鼓勵組成跨領域研究團隊；**若為單一整合型**，總計畫及子計畫應彙整成一案由總計畫主持人提出。

> **總計畫／子計畫是「單一整合型」才有的要求。個別型本來就存在。上一期把一個選項寫成唯一型態。**
> **代價：她會把一個今年一月就能以個人名義送出的案子，往後推一年等團隊成形。**
> **信裡原話：「不是漏掉一個機會，是把一個開著的門描述成關著的。」**
> **可重用的教訓（與今天另一份通訊的缺陷同形）：當一份公告列出兩種型態而我只讀到其中一種的細節，我寫下的是那一種的細節，不是整個公告的型態。**

**今日新確認條文：**執行期間自 116/8/1 起至多3年；**每年擇優補助新案至多10件為原則**；未獲補助不受理申覆。（500萬元／月3萬元為上期數字，今日未重驗，已標明。）
**仍未讀到：**主持人資格條文原文（含同時主持件數限制）。文號 **1150010826**，建議向研發處索取全文。
**「全國每年至多10件」已寫進信裡作為投入判斷的依據，而非作為鼓勵。**

### 校內截止日：同一則公告現已知八所，分布 1/21–1/28

新增兩所：一校校內公告 **116-01-21 17時**（並標示文號 1150010826）；**世新 116/1/22（五）** 於國科會系統完成申請。合計已知 文化 1/21、世新 1/22、屏大 1/22、政大 1/25、長庚 1/26（校內簽核 1/27）、成大 1/28，加本期兩筆。
**第七個、第八個實例未改變結論，只是再次確認它：各校日期彼此不同，無法互推。** 問法仍是「**要日期本身，不要流程說明**」。

### SECTION 2 — 本期最大的發現，而它已經關了

**臺灣─史丹佛人文社會科學領域人才培育計畫（STSS）**。國科會 × 史丹佛 **CASBS**，**STPI 承辦**。

| 項目 | 內容 |
|---|---|
| 國籍 | **須具中華民國國籍** — 她通過 |
| 學位 | 國內大學或教育部認可之國外大學博士 |
| 資歷 | **取得博士後需有 3–4 年之資歷；不提供博士後研究學者身分** |
| 補助 | **至多 NT$250萬（約 US$8萬）**，含生活津貼、醫療保險、往返機票；學年度課程費用由計畫支付 |
| 排他 | **期間不得同時領取其他政府赴國外補助**（研修公費、獎學金） |
| 駐校 | **九個月**；116年度為 116/9/1–117/5/31，**每週須留校 3–4 天** |
| 名額 | **國科會擇優推薦一名。全國一名。** |
| 期限 | 116年度（2027–28）**已於 115/10/23 中午12時截止** |

> **為什麼它重要：第二節從第一期就在找「付錢讓她到國外機構待一段時間」的方案，而這是六期以來第一個在國籍、現職、領域三個篩選上全部對上的方案。**

**一個歧義，標出來而不是替她決定：**「取得博士學位後需有 **3至4年** 之資歷」**讀起來像下限，也可能是一個區間**。若是下限她早已通過；**若是區間，一位已獲終身職者可能反而太資深**。CASBS 這類 fellowship 在國際上常以中生代為主。**原文只從轉知讀到，未從 CASBS 自家頁面讀到。**信裡寫明這是投入時間前唯一需要先確認的一句話，一封信可解。

> **為什麼六期都沒找到它，而這是本期最可重用的方法發現：它現在掛在「人文社會領域海外人才佈局策略計畫」這個上位計畫底下。**2026-27 與 2027-28 的簡章抬頭都是這個新名稱；**113年簡章**才用「臺灣─史丹佛…人才培育計畫」。
> **規則：方案會換上位名稱，用舊名稱搜尋不一定找得到。找方案要找「上位計畫」，不只找方案名。**
> **下一期必做：列出「人文社會領域海外人才佈局策略計畫」底下還有哪些子方案——若不只 STSS 一個，那就不是找到一個方案，是找到一組。**（這與 12/19 兒童通訊「發現一個機構辦不只一項活動時，當天就把整組列完」是同一條規則，跨兩份通訊第二次出現。）

**下一輪：**依116年度節奏約 2027年9月前後公告、10月下旬截止。**明記為推得而非公告**（Rule 2：去年的開放日是開始查的提示，不是日期的預測）。

### ANR — 欠了兩期的第三個對口，升級一半，並說清楚是哪一半

| 對口 | 狀態 | 證據 |
|---|---|---|
| FWF（奧地利） | PASSES（未變） | 自家學科分類 503 Educational Sciences 列於社會科學群 |
| NWO（荷蘭） | PASSES（未變） | 自家研究領域清單列教育科學於社會科學 |
| **ANR（法國）** | **「未確認」→「機構層級已確認」** | **ANR 自家 AAC PR AAPG 2027 文件把教育、培訓、教育政策與終身學習歸於 SHS 部門**，置於社會轉型段落 |

**界線也寫進信裡：**AAPG 2027 SHS 共七軸 **D.01–D.07**，教育主題**看起來**落在 **D.03「當代社會」**，但 **D.01 與 D.03 的軸名在 2026/7 文件中標示為暫定**，且**附錄二（各軸↔CES 對應）未讀到內容**。**軸名與編號部分來自第三方網站（nextnet.top），不是 ANR 自家頁面——已標明。**

> **上一期的規則在這裡反向用了一次並寫進信裡：機構層級的領域範圍不等於個案層級的資格。ANR 資助教育研究現在有證據，但那只是必要條件；答案在臺法雙邊該案自己的資格條文裡，而那份文件仍未讀。**

**另記（避免混淆）：AAPG 2027 本身第一階段已於 2026/10/13 截止。那是 ANR 國內計畫，不是臺法雙邊案。**

**結論未變且更清楚：三個對口中仍只有 2028 臺奧 NSTC–FWF 同時有「對口領域已確認」與「兩個日期白紙黑字」（校內 116/2/10，約七週）。ANR 現在領域過關了，但它沒有日期；FWF 兩樣都有。**

### SECTION 3 — 七期以來領域吻合度最高的一筆，與一次刻意不犯的錯

**國立臺南大學 教育學系「課程與教學領域」新聘教師甄選。公告 2026/12/15，報名截止 2027/2/15。**
**「課程與教學」是她履歷上的第一個領域。**

**來源限度寫明：只從全國大專教師人才網的職缺索引讀到標題與兩個日期；臺南大學人事室自家頁面今天讀到了，但沒讀到這一則的內容。職級、名額、起聘日、是否專任皆未確認。**

> **一次刻意不犯的錯，並在信裡明講理由。** 該系 **114年（2025）** 確實辦過同領域甄選，且**讀得到**：助理教授（含）以上**專任**教師 2 名、起聘 114/8/1、需課程與教學相關領域博士、**須檢附四門課程教學大綱**、封面註明「應徵教育學系課程與教學領域教師」、受理期限 114/4/2。
> **這些是 2025 那一則的條件，不是 2027 這一則的條件。** 信裡寫：「把去年同一個系所同一個領域的公告條件拿來描述今年的公告，就是用錯誤的文件去講一件可能正確的事。我不這樣做。」
> **——這正是同日兒童通訊的缺陷（用姊妹競賽的簡章描述另一個競賽），在另一份通訊裡被主動避開。兩份通訊同日，一次犯、一次避，而避開的那次是因為犯過的那次。記下這個因果。**
> **但舊公告仍有用途，也寫出來了：它證明該系確實在她的領域以「專任助理教授以上」徵人（不是教學軌），並預告可能要備四門課的教學大綱——若2027要求相近，現在就是開始準備的時候。**

**美國，一筆 open rank：University of Iowa College of Education — Open Rank TT English Education**，起聘 2027/8/18，博士須於 2027/8/1 前取得。
> **為什麼納入：open rank 表示副教授與教授級都在範圍內。本節多數美國缺是助理教授級，對已有終身職者是降級應徵。open rank 少見，故領域相鄰仍值得列。**
> **限度：English Education ≠ 課程與教學 ≠ EMI，是相鄰不是對口；截止日未讀到；jobs.chronicle.com 今天仍無法解析，網址為搜尋索引取得。**

**UNC Charlotte**（English Education，2027/8 起聘）同期存在。**Assumption University**（secondary English education／multilingual learners，2027秋起聘）**截止 2026/11/29，已過**——按規則報一次，不再帶走。

**亞洲三筆（CityU／HKUST廣州／寧波諾丁漢）狀態未變**，原因同上期：機構自家頁面從本容器讀不到。
> **這次把話講得比上期更直白並寫進信裡：這三筆的最後一哩不是我做不完的研究，是一件只有她能做的事（她校內的網路讀得到 cityu.edu.hk，我讀不到）。這與第一節「只有她能問到校內截止日」是同一種交接。**

### WHAT NEXT ISSUE OWES

1. **列出「人文社會領域海外人才佈局策略計畫」底下的全部子方案** — 本期最高價值的待辦，理由見上。
2. **116年度學術攻頂研究計畫** — 讀完資格條文、金額與期限（本期只讀到轉載PDF第一頁，刻意不給判斷）。
3. **卓越計畫主持人資格條文原文**（文號 1150010826），含同時主持件數限制。
4. **全國大專教師人才網以「雙語教育」「英語教學」「課程與教學」三組關鍵字各篩一次**，並把**國立臺北教育大學徵才頁**納入固定巡查。
5. **臺南大學那一則的職級與起聘日** — 若她先問到，就以她的回報為準。
6. **輔仁的日期究竟是哪一個** — 若 12/31 當天未確認，之後就以「已關閉」處理並記下結果，不要再帶著一個無法行動的日期。
7. **CASBS 自家頁面上的「3–4年資歷」原文** — 區間或下限。


---

## 2026-12-24 — standing findings（第八期）

Gmail id `1a2a55599518ed76`. **章節計數分別在兩份文件上各跑一次：**純文字本 一、二、三 各一（第 38／78／124 行）；HTML 本 h2 = 期限一覽表／一、／二、／三、，三個編號章節各一。兩份相符。HTML 的每個 href 都比對過純文字本的網址集合，無多出者。

### 一個本期特有的計數風險，抓到了，記下來

第三節原本把四筆職缺編為 **一、二、三、四**，與章節編號同形，使純文字本的章節計數回報 **6 而非 3**。
> **這正是「兩份文件要兩個計數」會抓到的東西，而且方向與預期相反：不是漏掉章節，是多算了章節。**
> **規則補強：第三節的條列一律用（1）（2）（3），不得用 一、二、三，因為那會污染章節計數。**

### 更正（LEAD）— 輔仁的截止日是 12/31，而 12/21 錯判了哪一個才是發布端

12/21 本檔把國科會「求才訊息」稱為**職缺的發布端**、104 為商業人力銀行，據此判 **11/30 較可靠**，並說該缺可能三週前就關了。

**今天查到 104 那一頁引用的是輔仁自己的徵才系統 `job.fju.edu.tw/#/vacaDtl/751`，載「招募至 2026-12-31 截止」。**

> **錯在哪裡：規則（以組織自家頁面為準）沒錯，錯在沒有先問「哪一個才是自家頁面」。**
> **國科會求才訊息看起來權威，是因為它是政府網站，不是因為它是雇主。雇主是輔仁。**
> **兩個轉載端被拿來互比，其中一個被宣布為原始來源。**
>
> **新規則，寫進常設：遇到職缺日期衝突，第一個動作是找「學校自己的徵才系統」，不是在兩個第三方之間比較權威。**
>
> **代價是具體的：按 12/21 的說法，她會把一個今天起還有七天、且公告明寫「具備英語授課經驗或能力者優先考量」的缺當成已關閉而不投。** 應繳件含自傳、學經歷證件影本、碩博士班成績單。

### 欠項 1 已結清 — 海外人才佈局策略計畫「底下只有一個」

查遍 **114、115、116 三個年度**的轉知（弘光、政大、高餐大、臺中科大、海洋大學、高雄大學），**每一則都是同一件事：徵求一名人文社會領域學者赴史丹佛 CASBS。沒有第二個合作機構、第二個國家或第二個子方案。**

> **否定的答案仍然有價值：它把「每年掃一次上位計畫」換成「每年看一次 STSS 公告」。**
> **依 Rule 14 的精神，查過的範圍一併寫下：查的是上位計畫名稱與三個年度的轉知；沒查的是國科會網站上該計畫的預算書或年度報告——第二個子方案若藏在那裡，我不會看到。**

### 欠項 7 推進兩步 — 「3至4年資歷」的歸屬與窗口

1. **歸屬：2027-28 簡章寫「依 CASBS 規定需有 3 至 4 年資歷」。** 條件**不是國科會訂的**，是 CASBS 訂的、國科會轉述。**問題從「國科會怎麼認定」變成「CASBS 原文怎麼寫」**，而只有 CASBS 自己的頁面能答。
2. **窗口：國家實驗研究院函載 聯絡人 卓乃瑜、電話 (02)27377087、地址 10636台北市大安區和平東路二段106號3樓。**

> **這是昨天在兒童通訊新訂的 RULE 17 在本通訊的第一次應用：一個建議若其行動是「去問」，就必須附上電話或信箱，否則不是完成的建議。本通訊對 STSS 說了兩期「一封信就能問清楚」卻沒給窗口。今天給了。**
> **本通訊從今天起一體適用這條規則。**

### 欠項 2 已結清 — 學術攻頂研究計畫，讀完並給判斷

| 項目 | 內容 |
|---|---|
| 徵求 | **115/8/28 – 115/9/30，已截止三個月** |
| 校內 | 115年9月中下旬（已見 9/17、9/20、9/23、9/24 四種） |
| 金額 | **個別型每年 ≤ 2,000萬元；整合型 ≤ 4,000萬元** |
| 期程 | **一期5年、分年核定**，116/8/1 – 121/7/31 |
| 主持人條件（各校轉述） | 曾獲國內外重要學術獎項／極為傑出研究表現／執行大型專案成效優良並**獲邀研提** |

> **判斷，標為判斷：「獲邀研提」四個字若反映實際運作，這個類別的入口是一份邀請而不是一份申請書。**
> 國科會公告全文的資格原句**未讀到**，上表的主持人條件是各校轉述。
> **寫進信裡的用法：它改變的不是「要不要投」，而是「要不要為它調整未來兩年的佈局」——每年兩千萬、五年一期、可能需要被邀請的類別，影響的是先累積可被邀請的條件。**
> **真正可操作的是節奏：八月下旬徵求、九月底截止、校內九月中下旬。117年度從 2027年8月下旬開始查，不是九月底。**

### 卓越計畫 — 校內截止日已知九校，範圍前推一天

新增 **佛光 116/1/20（目前已知最早）**、屏東 116/1/22。合計 佛光 1/20、文化 1/21、世新 1/22、屏大 1/22、政大 1/25、長庚 1/26、成大 1/28，加先前兩筆。**分布 1/20–1/28，橫跨七個工作天。**
> **寫進信裡的句子：往前推一天的意義是——若用「大概一月下旬」記這件事，已經錯過最早的那一所。**

**新讀到的描述：**計畫目的是鼓勵「**有研究潛力的中堅學者**」結合跨領域能量。**標為「關於這個計畫在找誰的訊號，不是一條資格條文」。** 主持人資格原句（含同時主持件數限制）**仍未讀到**；文號 1150010826。

### 第三節 — 四筆，本通訊最多的一次，含一個寄錯信封的陷阱

**（1）輔仁 教育領導與發展研究所** — 12/31，七天。助理教授級（含）以上**專任／專案教學人員**1名（專案＝排除；同一公告橫跨兩種聘任型態，12/21 的發現仍成立）。

**（2）國立臺南大學 教育學系** — **116/2/15，郵戳為憑。欠項 5 部分結清：助理教授（含）以上專任教師1名**（不是 2025 那輪的 2名）。簡章至人事室網頁下載。**領域與起聘日仍未確認**（12/22 人才網索引寫「課程與教學領域」，但這則公告本身沒寫領域）。

> **陷阱，本期最實用的一條：中國醫藥大學教育學系有一則「本校教育學系誠徵助理教授以上專任教師1名／即日起至116年2月15日止（郵戳為憑）」，文字幾乎逐字相同。**
> **這是兩所學校的兩個不同職缺，不是同一則轉載兩次。**兩校都有教育學系、都是1名、都是助理教授以上專任、同日截止、都要郵寄。
> **最容易犯的錯不是看錯日期，是寄到另一所學校的人事室——郵戳為憑的缺，寄錯沒有第二次。**
> **新的辨識習慣：當兩則公告的文字高度雷同且期限相同，先確認「本校」是哪一校，再看日期。**

**（3）國立東華大學 教育與潛能開發學系** — 專任助理教授（含）以上1名，**第二次公告**，擬聘 **116/8/1**。需教育部認可之國內外**教育專業領域**博士，**「以能用英文授課、具雙語教學或教學科技等專業者為優先」**。應繳：履歷、**三封推薦信**、**三門可開授課程的教學計畫**。
> **八期以來第一次看到台灣教育學門職缺把雙語教學寫進優先條件——正是她的第二領域。**
> **「第二次公告」通常意味第一輪未覓得人選，對條件特殊的申請者是好消息。**
> **限度很重：截止日未讀到。** 因此期限表上它是一列**沒有日期的職缺**，而本檔的規則是——**沒有日期就不是期限，是一通電話。列為本節第一優先致電對象（人事室 personnel.ndhu.edu.tw）。**

**（4）國立臺中教育大學 語文教育學系** — 助理教授以上專任1名。**只讀到標題**，無截止日、起聘日或條件，**故除「它存在」外不給任何描述**。語文教育與 EMI 相鄰而非相符。

**新常設來源：台北駐大阪經濟文化辦事處的「2026年臺灣各大學及教育機構徵才訊息」彙整清單。**
> **納入固定巡查，理由寫明：它是政府單位維護的清單而非商業彙整網站。本檔對人力銀行的態度是當作轉載端，而一個駐外辦事處為招募海外人才維護的清單，性質接近公告集。不能取代各校人事室，但可能比關鍵字搜尋更早見到新缺。**

**欠項 4 僅間接完成：**今天四筆都來自國科會求才訊息與各校轉知，**不是人才網的關鍵字篩選**，並在信裡說明了。**人才網職缺明細的直接網址格式今天確認**（`/Opening/Detail?num=` 與 `/Opening/FrontDetail?num=`），下期用該格式逐頁篩。

### WHAT NEXT ISSUE OWES

1. **東華那一筆的截止日** — 本節第一優先；若她先問到，以她的回報為準。
2. **臺南大學那一筆的領域與起聘日** — 寄件前要確認，因為領域若不是課程與教學，整份資料的重點要改。
3. **用 `/Opening/Detail` 格式逐頁篩人才網**，三組關鍵字（雙語教育／英語教學／課程與教學），加上駐大阪辦事處清單。
4. **卓越計畫主持人資格原句**（文號 1150010826），含同時主持件數限制。
5. **CASBS 自家頁面上的 3–4 年原文** — 窗口已有（卓乃瑜 / (02)27377087），這一項現在是她能問的，不是我能查的。
6. **輔仁 12/31 之後**：若未投，記為已關閉並停止攜帶；若投了，記下結果。
7. **臺中教育大學語文教育學系**的截止日與條件。



---

## 2026-12-28 — standing findings（第九期）

Gmail id `1a2b9f13232a272a`。**章節計數分別在兩份文件上各跑一次：**純文字本以 `awk` 計（不可用 `grep "^[一二三]、"`，多位元組字元類會靜默回 0）= 一、二、三 各一（第 59／102／124 行）＋ 期限一覽表（第 36 行）；HTML 本 h2 = 4（期限一覽表＋三個編號章節）。兩份相符。**網址集合亦逐一比對：HTML 18 個 href、純文字本 18 個裸網址，兩側差集皆為空。**

### 本期特有的計數風險，又抓到一次，而且證明 12/24 那條規則訂得太窄

12/24 訂下「**第三節的條列**一律用（1）（2）（3）」，因為 一、二、三 會污染章節計數。
**今天污染發生在「更正」區塊，不在第三節。**第一次計數回報 **6 而非 3**。

> **規則擴大：文件裡任何位置的編號條列都用（1）（2）（3），不限第三節。**
> **更值得記的是這條規則被訂得太窄的方式——它是從一個實例歸納出來的，而歸納時把「第三節」這個偶然的位置寫進了規則本體。** 一條因為某個位置被發現而綁定該位置的規則，下一次就會在別的位置失效。

### 更正一（LEAD）— 12/24 把兩筆已關閉的職缺當成還開著，其中一筆還被列為「第一優先致電對象」

| 職缺 | 真正的收件截止 | 12/24 當天的狀態 |
|---|---|---|
| 東華 教育與潛能開發學系 | **115/12/14**（郵戳為憑） | 已關 **十天** |
| 臺中教育大學 語文教育學系 | **115/10/13**（最近一輪；更早一輪 115/6/9） | 已關 **逾兩個月** |

**代價寫清楚了：她會把這份通訊叫她最優先打的那一通電話，打給一個十天前就截止的職缺；而真正還開著、且公告明寫「具備英語授課經驗或能力者優先考量」的輔仁只剩三天。被排錯的不是事實，是順序。**

> **（1）國科會「求才訊息」不會把過期職缺下架。今天兩筆都中，所以這是那個板子的性質而非巧合。**
> **新預設：在求才訊息上讀到沒有日期的職缺，預設「已關閉，直到找到日期為止」。**
>
> **（2）這份檔案 12/7 就記下「台灣教師聘任前置期 6–9 個月」，證據是六筆已關閉公告。** 東華 2026/9/30 公告、擬聘 116/8/1；臺中教大擬聘 116/2/1。**用這份檔案自己的規律就能推算收件截止落在 10–12 月。我有這個規律，卻沒把它用在自己排第一順位的那一筆上。**
>
> **（3）最根本的一條，已寫進常設：讀不到截止日不是「期限未知」，是「這筆資料的狀態未知」。前者聽起來像還有時間，後者才是事實。**

**另記一筆措辭風險：**搜尋摘要一度把 **116年8月1日** 當成截止日回報，那是**起聘日**；同一則公告裡兩者相距近八個月。**起聘日與截止日在台灣公告裡經常並列，且起聘日通常更醒目。**

### 更正二 — 臺南大學與中國醫藥大學是同一筆，而 12/24 給的辨識方法本身是錯的

12/24 說那是「兩所學校的兩個不同職缺」，並給了辨識方法：**「先確認『本校』是哪一校」**。

**今天查明：中國醫藥大學 sn=127364 與 sn=127032（均 2026/12/17 發布）都是該校人力資源室「轉知」國立臺南大學教育學系的徵才訊息，原始招募單位是臺南大學。** 另：中國醫藥大學的「各學院、學系、研究所及通識教育中心設置表」中**查不到教育學系**（醫學院、中醫學院、藥學院、公共衛生學院、健康照護學院、醫學工程學院）。**限度：該設置表只讀到節錄。**

> **「本校」恰好是最不該用的線索——轉知公告會逐字照抄原發布單位的第一人稱，所以「本校」指的是發文那一校。拿它當線索，必然把轉知誤判成自家公告。**
>
> **可用的兩個線索，今天兩個都成立：**（a）看**發布單位**（此處為中國醫藥大學人力資源室）；（b）看**簡章要去哪裡下載**（此處寫明到臺南大學人事室）。**一則叫你去別校人事室拿簡章的公告，就是轉知。**
>
> **這也修正了 12/24「兩校都有教育學系」這個事實陳述——它是錯的。**
> **代價：她會以為有兩個機會而其實只有一個；而我提醒她小心的風險（寄錯人事室）在只有一個職缺時根本不存在。**

### 第一節 — 本期最有用的一筆：專題研究計畫校內截止日橫跨三週，不是「12月下旬」

這份檔案一直記成「12月下旬」，以成大 115/12/31 10:00 為代表。**今天查到六校，實際分布 115/12/28 → 116/1/18：**

| 學校 | 校內截止 | 備註 |
|---|---|---|
| 長庚 | **115/12/28（一）17:00** | **目前已知最早**；送達研發處 |
| 成大 | 115/12/31（四）10:00 | 線上系統關閉，不再接受上傳或修改 |
| 屏東大學 | 116/1/4（一）10:00 | **同校自家頁面另見 12/17 一說，衝突已報** |
| 政大 | 116/1/14（四）12:00 | 公告載為延長收件 |
| 臺師大 | **116/1/18（一）09:00** | **目前已知最晚** |

> **這改變了建議的形狀：原本的說法會讓她以為這幾天就結束，實際上有些學校到1月中還開著——但最早的那一所是今天下午五點。** 所以結論不是「還有時間」，而是**依較早者行動：今天就查貴校研發處**。「把較早的當真，最壞是太早送件；把較晚的當真，最壞是沒送成。」

**新危害：三個名稱形似的國科會方案（本期命名陷阱）**

| 全稱 | 是否她要的 | 已見校內截止 |
|---|---|---|
| 一般型／新進人員**專題研究計畫**（大批） | **是** | 見上表 |
| **延攬研究學者暨執行專題研究計畫** | 否 | 成大 115/12/22 10:00（已過） |
| **特約研究計畫** | 否 | 中興 115/12/30 10:00 |

> **與兒童通訊「全美AMC／澳洲AMC」同形：短名稱會撞，必須讀全稱。** 判別法寫進信裡：**標題含「延攬」或「特約」就不是那一則。**

### 第二節 — 無新開放項目，依 Rule 8 直說而不補

四條路：國外短期研究、STSS赴CASBS、Fulbright 資深學者研究獎助金**三條近月內關閉**；HYI **不受理個人申請**。唯一可推進者為 **CASBS「3至4年資歷」原文**，窗口已於 12/24 附上（卓乃瑜 /(02)27377087），**這一項是她能問而我查不到的**。下期owed已寫進信裡以便對帳。

### 第三節 — 本期唯一開著的是輔仁（12/31，三天）

（1）**輔仁 教育領導與發展研究所** — 12/31，三天。專案部分排除。（2）**臺南大學 教育學系** — 116/2/15，**只有一筆**；**領域與起聘日欠第三期未結清**，今天三次搜尋只回到同一批轉知，而轉知本身不載領域與起聘日。**已查明不可套用的對照組：該系 2026年2月那一輪徵的是教學科技領域（截止115/3/9、起聘115/8/1）。**（3）東華、（4）臺中教大 — 均已關閉，見更正一。

**東華師培中心另有一筆（第二次公告），但擬聘 115/2/1，屬 114學年度第2學期，已非現行**——查核後排除，記此以免下期重撿。

### 欠項結清與未結清

**已結清：** 1（東華截止日，答案是已關閉）、7（臺中教大，同）。
**未結清：** 2（臺南大學領域與起聘日，**已欠三期**）、3（人才網 `/Opening/Detail` 逐頁篩選，**今天四次搜尋全投在兩個更正與專題校內截止日，這是取捨並已在信中寫明**）、4（卓越計畫主持人資格原句，文號 1150010826）、5（CASBS 原文，她的事）、6（輔仁 12/31 之後的結果）。

### 容器狀態

**第四天無法開啟任何網頁。控制組照跑：example.com 失敗、www.nstc.gov.tw 失敗。** 本期每一項都來自搜尋索引，**包括兩個更正的證據**，並在信中說明這不改變更正方向（兩筆截止日來自公告本身引文且互相獨立），但影響該把日期當成多硬的事實。

### WHAT NEXT ISSUE OWES

1. **臺南大學的領域與起聘日**——欠第四期；唯一的路是下載簡章本身。
2. **人才網 `/Opening/Detail?num=` 逐頁篩選**，三組關鍵字，加駐大阪辦事處清單。
3. **卓越計畫主持人資格原句**（文號 1150010826），含同時主持件數限制。
4. **輔仁 12/31 之後**：未投則記為已關閉並停止攜帶。
5. **CCKF「國際合作研究計畫類」單獨查一次**，並重讀基金會自家兩頁以更新 1/15 那一輪（本期用的是 12/10 的閱讀）。
6. **國外短期研究 2027 年中那一輪**是否已有雛形（依規律 6 月前後）。

---

## 2026-12-31 — standing findings（第十期）

Gmail id `1a2c961d06c9e6e6`。**章節計數分別在兩份文件上各跑一次：**純文字本以 `awk` 計（不可用 `grep "^[一二三]、"`，多位元組字元類會靜默回 0）＝ 一、二、三 各一（第 44／89／120 行）＋ 期限一覽表（第 27 行）；HTML 本 h2 ＝ 4。兩份相符。**網址集合逐一比對：HTML 18 個 href、純文字 18 個裸網址，兩側差集皆為空。**編號條列全用（1）（2）（3），12 處，無 一、二、三 污染。

### 更正一（LEAD）— 蔣經國基金會「1月15日那一輪」從來不是她的那一輪

12/10 起這份檔案記著 CCKF 有一輪 1/15 截止，並把「重讀基金會兩頁更新 1/15」列為第十期欠項。**今天查明：12/1–1/15 的窗口屬於該基金會的「歐洲地區博士及博士後獎助」——在歐洲大學就讀或任職、且非台灣籍的博士生與博士後。**

**三道篩選同時不符：**（1）博士／博士後身分別，她明確排除；（2）機構須在歐洲；（3）類別本身排除台灣籍。

> **這正是本檔案自己的「三道篩選」規則，而標準範例一直是 Fulbright。同樣的形狀再發生一次，因為 12/10 記下它時沒有逐項過篩。**
> **新寫法，已進常設：規則知道不等於規則有跑。一條規則若只在「想起它」時才執行，它就不是規則而是記憶。凡新增一筆補助，當場把三道篩選逐項寫出來再收進檔案——不是收進來之後再說。**

**代價：**兩週後的一個日期會把她一月的注意力拉走，而一月同時有專題研究計畫校內截止（最晚 1/18）與卓越計畫校內截止（1/21、1/22）。**被排錯的又是順序，和 12/28 同一種錯——這是連續第二期的排序型失誤。**

**CCKF 真正的一般期限：每年 10月15日**，出處為臺大學術補助彙整頁（已入 URL 表）。**限度已印：大學彙整頁而非基金會公告，與 12/10 Fulbright 同一來源層級，而本檔案當時已為那一次標註「須向基金會核對」。10/15 列為待核對線索，不是可排程事實。**第三方把「海外中國研究類」預計截止列為 2027年10月並自標「預測值」——與 Spencer/Atomgrants 同類，不採信。

### 更正二 — 本檔案把容器狀況記成「第N天無法開啟網頁」，是錯的診斷

第九期記「第四天無法開啟任何網頁」，連同前幾期的日數累計，都在描述一個**會恢復的故障**。

**今天代理伺服器回明文：`connect_rejected, HTTP 403 (this session's network settings don't allow this host)`。查設定確認：網路政策只允許一個主機（`reurl.cc`）。不是當機，是設定，不會恢復。**（兒童通訊 12/29 已先行更正，本期把同一認定寫進本檔案。）

> **三點後果，已寫進常設：**
> **（1）「待容器恢復後再查」這個條件不會到來——凡前幾期以此掛起的項目，改記為「需網域放行」或「需她自己問」，二擇一，不得再寫成等待。**
> **（2）不要替一個原因未明的失敗附上日數。日數暗示趨勢，趨勢暗示終點。**
> **（3）控制組失敗只證明「故障不特屬於目標」，不證明原因。要讀代理伺服器自己的錯誤字串才知道原因。**

**未動設定，且刻意如此：**這是無人值守的排程執行，她的指令是自主完成不要停下發問，而核准卡片在空房間裡只會卡住流程；且該環境是她的**個人預設**，放寬會影響她全部工作階段。已在信中附上補救路徑與最小必要清單（www.nstc.gov.tw、tjn.moe.edu.tw）。**她開口才提案，不得先斬。**

### 第一節 — 本期最有價值的新發現：一個從未收錄的國科會方案，且它改寫第二節的策略

**116年度「人文及社會科學領域學者國內訪問研究計畫」（國科會人文處）。116年度已截止**（國科會 115/8/31 17:00、中興校內 115/8/21 17:00、各校多在8月下旬），依 Rule 7 報一次並附下次時點。三個轉知來源已入 URL 表。

條件，逐項：
（1）執行期間自 116年8月1日 起，**6個月至2年**。
（2）申請對象為**「助理教授或副教授等級」——這是上限不是下限，若她已是教授可能被排除。** 本期最需她自行確認的一句；來源全為各校轉知，非國科會原文。
（3）**被推薦人同一年度不得同時申請「補助科學與技術人員國外短期研究」。**
（4）經「學術研發服務網」之「人社學者國內訪問研究」系統送件。
（5）中興大學另列（**單一學校規定，不可當通則**）：編制內按月支給待遇之在職專任教師；戶籍設於國內之中華民國國民；**於本校連續任職2年以上且最近2年內未獲國科會短期研究補助**。

**專題研究計畫：**12/28 的六校分布仍成立（長庚 12/28 17:00 已過、成大 12/31 10:00＝今天上午、屏東 1/4 10:00、政大 1/14 12:00、臺師大 1/18 09:00）。信中給的是**行動句而非日期**：打開妳自己學校研發處那一頁，不要代以本通訊任何一所。命名陷阱（「延攬」「特約」）續存。

**卓越計畫：**116年度 主持人資格原句**仍未取得**（欠兩期）。取得 **114年度** 替代條文並標明年度不同：須符合〈補助專題研究計畫作業要點〉第3點；**同一年度以執行1件為限**；由人文處主動規劃，不受人文處2件限制，曾獲傑出研究獎者才可再補助第3件。**限度：年度之間條文會改。**

**新增一筆 Rule 7 報備：**國科會 2027-2028 各雙邊案（臺蒙、臺日 NIMS、臺拉立三邊、臺加、臺印）申請期落在 2026年2–7月，**已全數關閉**；下一輪 2028-2029。

**措辭風險，換了欄位又出現一次：**某校轉知把臺蒙案「申請須知」的**文件日期 2026/1/15** 擺在顯眼處，真正申請期間為 2026/2/2–3/31。**與 12/28 記下的「起聘日／截止日並列」同一種陷阱，欄位不同。歸納：台灣公告頁上任何一個醒目的日期，先問它是哪一種日期。**

### 第二節 — 一個互斥關係，直接牴觸本通訊兩個月來的主線建議

**國內訪問研究與國外短期研究同一年度不得並行**；中興版更嚴（近2年內未獲短期研究補助）。

> **本通訊自第一期起把國外短期研究當第二節主線，並一再建議「現在就問 UT Austin」。那個建議沒有錯，但它從未說明接受它等於在同一年度放棄另一條路——而另一條路條件更寬：不需語言能力證明、不需國外邀請函、不需出國前的人事審查。**
> **兩者截止幾乎重疊（6月來函/7月底 vs 8月下旬校內），所以選擇必須在 2027年6月前後做完，不是遇到截止日再決定。**
> **限度：互斥條文來自各校轉知非國科會原文；兩年期那條只見於中興，可能是該校自訂推薦條件。兩點都該問自己學校研發處。**

四條既有路線狀態無變化（國外短期研究 117年度、STSS 赴 CASBS、Fulbright、HYI、RCEMI OUTA）。

### 第三節 — 今天到期一筆；116/8/1 視窗第四期空白，且空白的性質講清楚了

（1）**輔仁 教育領導與發展研究所 — 收件截止今天（115/12/31）**，唯一一筆把英語授課寫進優先條件的教育領域專任職缺。
（2）**臺南大學 教育學系 — 116/2/15**，領域與起聘日**已欠五期**；今天未再投搜尋於此，取捨已寫明。只有一筆不是兩筆。
（3）**116/8/1 起聘那一批第四期空白。** 今天兩筆最接近者皆已關閉：清華幼教（收件 115/10/12、起聘 116/8/1、領域為幼教）、臺大師培（起聘 116/2/1、收件 115/8/18）。

> **空白分三種，今天只能排除第三種：**（a）尚未公告；（b）已公告但容器讀不到；（c）6–9個月規律本身錯。**(c) 排除，因為清華那一筆（115/10/12 收件、116/8/1 起聘）正落在區間內，是第七筆佐證。**
> **(a) 與 (b) 分不出來，而分不出來的原因就是更正二：人才網 `/Opening/Detail` 逐頁清單在此容器翻不動。這一項已欠四期，而它欠的不是我的時間，是一個網域。**
> **本節的誠實結論已印給她：不是沒有職缺，是這份通訊看不見台灣最主要的那個職缺板子。**

### 容器狀態

**網路政策：`limited`，`allowed_hosts: ["reurl.cc"]`，與 12/30 兒童通訊所見相同，今日未變。**本期每一項均來自搜尋索引。

### WHAT NEXT ISSUE OWES（116年1月4日，星期一）

1. **把搜尋集中在人才網以外的台灣職缺來源**：臺師大、臺科大、中興、臺大四所人事室頁面逐一過。
2. **臺南大學簡章本身**（領域與起聘日，已欠五期）。
3. **卓越計畫 116年度 主持人資格原句**（文號 1150010826），1/21–1/22 校內截止前。
4. **人社學者國內訪問研究的國科會原文**，確認「助理教授或副教授等級」是否真為上限，以及互斥條文是否為全國規定。
5. **輔仁 12/31 之後**：未投則記為已關閉並停止攜帶。
6. **CASBS「3至4年資歷」原文**（她的事）。
