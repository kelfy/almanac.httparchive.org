---
#See https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Authors'-Guide#metadata-to-add-at-the-top-of-your-chapters
title: Ecommerce
description: 本章探討電子商務生態系的趨勢，涵蓋平台採用率、Core Web Vitals、Lighthouse 指標、付款方式與地區差異。內容特別點出 WooCommerce 和 Shopify 等平台的領先地位，以及新興業者在特定市場的成長。
hero_alt: Hero image of a Web Almanac character at a supermarket checkout loading items from a shopping basket onto the conveyor belt while another character pays with a credit card.
authors: [AmandeepSingh]
reviewers: [tunetheweb]
analysts: [AmandeepSingh]
editors: [tunetheweb]
translators: [kelfy]
results: https://docs.google.com/spreadsheets/d/1tbbH4q4wzj4bpTj8ctRJ_8-NyS5KPBBcNInkemfxcR8
AmandeepSingh_bio: Amandeep Singh has been developing for the web since 2009 and writes about front end development, UI/UX, Shopify, BigCommerce, WordPress, and programming at <a hreflang="en" href="https://byaman.com/">byaman.com</a>. He is a writer, mentor, and speaker.
featured_quote: 電子商務平台雖然多元，且分散在不同供應商之間，但付款系統等技術仍由少數主要業者主導。
featured_stat_1: 19%
featured_stat_label_1: 屬於電子商務網站的行動版網站
featured_stat_2: 44%
featured_stat_label_2: 以 WooCommerce 建置的行動版電子商務網站
featured_stat_3: 3.5%
featured_stat_label_3: 提供 PayPal 作為付款方式的行動版網站
doi: 10.5281/zenodo.18258559
---

## 簡介

電子商務早已不再是網路上的特例，它本身_就是_網路。到了 2025 年，購物旅程從搜尋結果、社群動態和直播開始，接著延伸到語音助理、通訊軟體，以及智慧電視這類以觀看為主的裝置；而且愈來愈多購物可以由 AI 代理代替消費者完成。電子商務網站依然是販售實體或數位商品的網路商店，但它如今正處於商品頁、付款、效能、無障礙與信任的交會點。

建置網路商店時，常見的平台模式有以下幾種：

1. **軟體即服務（SaaS）** 平台（例如 Shopify）掌控程式碼並代管主機，將經營商店所需的技術門檻降到最低。
2. **平台即服務（PaaS）** 解決方案（例如 Adobe Commerce / Magento）提供最佳化的技術堆疊與主機環境，同時仍允許完整存取程式碼。
3. **自行架設** 平台（例如 WooCommerce、OpenCart）運行在由商家或其代理商管理的基礎設施上。
4. **Headless / API 優先** 平台（例如 Commercetools、Medusa）以服務形式提供商務後端，而前端體驗與主機則由商家自行掌控。
5. **代理式商務（agent-ready commerce）** 層與店面並存（或疊加其上）：透過 API 與標準開放結構化的商品資料、庫存、政策、身分識別與付款流程，讓助理和 AI 代理能在清楚的使用者同意與防護機制下，安全地探索商品並完成購買。

一個平台可能同時屬於多個類別。例如，有些供應商同時提供 SaaS、PaaS 和自行架設的選項，而許多 headless 架構在背後仍依賴 SaaS 後端。真正重要的變數在於：誰掌控主機、誰掌控執行環境與升級路徑，以及你在修改前端和後端時有多少自由度。

## 平台偵測

我們使用名為 Wappalyzer 的工具來偵測網站所用的技術。它能偵測電子商務平台、內容管理系統、JavaScript 框架、分析工具等等。

在這項分析中，只要偵測到以下任一情況，我們就將該網站視為電子商務網站：

- 使用已知的電子商務平台，或
- 使用強烈暗示該網站是網路商店的技術（例如強化型電子商務分析）。

### 辨識電子商務網站的限制

我們的方法有一些會影響準確度的限制。

- 只有在 Wappalyzer 偵測到電子商務平台或明確的電子商務訊號時，我們才能辨識出電子商務網站。
- 僅偵測到付款處理服務（例如 PayPal）並不足以將網站歸類為電子商務網站，因為許多非商店網站也會收款。
- 如果商店架設在子目錄中，可能會被遺漏。我們會針對每個網站、每種用戶端（桌面版和行動版），爬取首頁和另一個頁面（最大的內部連結）。
- Headless 實作會降低平台的可偵測性，因為 HTML/JS 中傳統的特徵往往會消失。
- 表面上看起來的趨勢，可能是受到偵測能力改善或退步的影響，而不只是產業本身的變化。
- 爬取的地理位置也很重要：當網站依所在地進行重新導向時，結果可能會有所不同。
- 底層的網站集合取自 Chrome 的實地資料生態系，因此會偏向 Chrome 使用者造訪的網站。

## 整體採用率

{{ figure_markup(
  caption="屬於電子商務網站的行動版網頁百分比。",
  content="19.2%",
  classes="big-number",
  sheets_gid="1784928999",
  sql_file="counts.sql"
  )
}}

在 2025 年的資料集中，我們偵測到所有受分析的桌面版網站中有 19.9%、行動版網站中有 19.2% 是電子商務網站。

這個總體數字首先提醒我們，電子商務不只是「一個垂直領域」，而是真實使用者在開放網路上所體驗內容中的一大塊。

### 依排名分析採用率

一般來說，愈熱門的網站，愈可能經過專業工程打造、深度最佳化，並有較大的預算支持。

{{ figure_markup(
  image="adoption-by-rank.png",
  caption="依排名分析的電子商務採用率。",
  description="長條圖顯示電子商務平台的採用率會因網站的全球流量排名而有顯著差異。在流量最高的前 1,000 名網站中，採用率最低，僅 1%；但隨著排名範圍擴大、納入流量較低的網站，採用率穩定攀升，在前 1,000 萬名網站中達到桌面版 22%、行動版 21% 的高峰。在所有排名區間中，桌面版採用率始終比行動版高出 1–2 個百分點。",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vRlrzXpWshCjsSpSxJnhK5A732UtlRUtWfbtSt39JlV1rbI1YRoA1fRLWUr05vJBKNsS-i7ReTMudhN/pubchart?oid=1753144638&format=interactive",
  sheets_gid="1784928999",
  sql_file="counts.sql"
  )
}}

這個模式相當一致：

- 隨著納入較不熱門的網站，屬於電子商務的網站比例會增加。
- 在網路的最頂端（前 1,000 名），電子商務雖然存在，但相當少見。
- 這個比例隨著每個排名區間擴大而成長。
- 到了前 1,000 萬名，大約每五個網站就有一個是網路商店。

### 採用率趨勢

{{ figure_markup(
  image="adoption-by-year.png",
  caption="歷年電子商務採用率。",
  description="長條圖顯示歷年整體電子商務採用率。2024 年到 2025 年間，被識別為電子商務的桌面版網站比例持平於 20%，行動版採用率也維持在 19%。在此之前，從 2022 年起有一段逐步擴張的時期，當時兩種平台的採用率都是 17%。",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vRlrzXpWshCjsSpSxJnhK5A732UtlRUtWfbtSt39JlV1rbI1YRoA1fRLWUr05vJBKNsS-i7ReTMudhN/pubchart?oid=1949187093&format=interactive",
  sheets_gid="1784928999",
  sql_file="counts.sql"
  )
}}

從長期趨勢來看，我們看到採用率逐年逐步上升。

## 平台市佔率

無論桌面版或行動版，平台格局依然高度集中：少數幾個系統就佔了偵測到的商店的大部分，其餘則由眾多利基型和地區型平台組成的長尾補足。

以下表格顯示各平台在偵測到的電子商務網站中所佔的比例（平台市佔率），以及各平台在資料集中所有網站裡出現的頻率。

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>佔電子商務網站 %</th>
        <th>佔所有網站 %</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">35.4%</td>
        <td class="numeric">7.1%</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">21.5%</td>
        <td class="numeric">4.3%</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">9.1%</td>
        <td class="numeric">1.8%</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">7.8%</td>
        <td class="numeric">1.6%</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">3.2%</td>
        <td class="numeric">0.6%</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">2.2%</td>
        <td class="numeric">0.5%</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">2.1%</td>
        <td class="numeric">0.4%</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">1.1%</td>
        <td class="numeric">0.2%</td>
      </tr>
      <tr>
        <td>Cafe24</td>
        <td class="numeric">1.0%</td>
        <td class="numeric">0.2%</td>
      </tr>
      <tr>
        <td>BigCommerce</td>
        <td class="numeric">0.8%</td>
        <td class="numeric">0.2%</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="桌面版最熱門的電子商務平台。",
      sheets_gid="1752605080",
      sql_file="top_ecommerce.sql",
    ) }}
  </figcaption>
</figure>

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>佔電子商務網站 %</th>
        <th>佔所有網站 %</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">44.4%</td>
        <td class="numeric">7.0%</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">25.3%</td>
        <td class="numeric">4.0%</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">11.1%</td>
        <td class="numeric">1.8%</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">9.9%</td>
        <td class="numeric">1.6%</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">3.7%</td>
        <td class="numeric">0.6%</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">3.3%</td>
        <td class="numeric">0.5%</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">2.2%</td>
        <td class="numeric">0.3%</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">1.4%</td>
        <td class="numeric">0.2%</td>
      </tr>
      <tr>
        <td>Tiendanube</td>
        <td class="numeric">1.0%</td>
        <td class="numeric">0.2%</td>
      </tr>
      <tr>
        <td>Square Online</td>
        <td class="numeric">0.9%</td>
        <td class="numeric">0.1%</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="行動版最熱門的電子商務平台。",
      sheets_gid="1752605080",
      sql_file="top_ecommerce.sql",
    ) }}
  </figcaption>
</figure>

### 2024 年以來的趨勢

如果把時間拉長到過去幾年，這個故事比較不是顛覆，而是緩慢的整合

- WooCommerce 仍是最大的生態系，大致持平（2024 年到 2025 年約佔電子商務網站的 36% → 36%）。
- Shopify 持續擴大市佔（約 20% → 21%）。
- Wix eCommerce 是前 5 名中成長最快的（約 7% → 8%）。
- PrestaShop 的市佔持續下滑（約 4% → 3%）。

換句話說：預設的選擇變得更加預設，而較小的開源生態系必須在開發者體驗、主機架設的簡便程度，以及開箱即用的效能上更努力競爭。

### 各排名區間的頂尖平台

不同排名區間有不同的頂尖平台。

<figure>
  <table>
    <thead>
      <tr>
        <th>名次</th>
        <th>前 1,000 名</th>
        <th>前 10,000 名</th>
        <th>前 100,000 名</th>
        <th>前 1,000,000 名</th>
        <th>前 10,000,000 名</th>
        <th>全部</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="numeric">1</td>
        <td>Amazon Webstore</td>
        <td>Amazon Webstore</td>
        <td>Shopify</td>
        <td>Shopify</td>
        <td>WooCommerce</td>
        <td>WooCommerce</td>
      </tr>
      <tr>
        <td class="numeric">2</td>
        <td>Magento</td>
        <td>Salesforce Commerce Cloud</td>
        <td>Magento</td>
        <td>WooCommerce</td>
        <td>Shopify</td>
        <td>Shopify</td>
      </tr>
      <tr>
        <td class="numeric">3</td>
        <td>Pattern by Etsy</td>
        <td>SAP Commerce Cloud</td>
        <td>Salesforce Commerce Cloud</td>
        <td>Magento</td>
        <td>Squarespace Commerce</td>
        <td>Squarespace Commerce</td>
      </tr>
      <tr>
        <td class="numeric">4</td>
        <td></td>
        <td>Magento</td>
        <td>Amazon Webstore</td>
        <td>PrestaShop</td>
        <td>PrestaShop</td>
        <td>Wix eCommerce</td>
      </tr>
      <tr>
        <td class="numeric">5</td>
        <td></td>
        <td>Shopify</td>
        <td>WooCommerce</td>
        <td>1C-Bitrix</td>
        <td>Wix eCommerce</td>
        <td>PrestaShop</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="各排名區間的頂尖平台（桌面版）。",
      sheets_gid="301153684",
      sql_file="top_vendors_crux_rank.sql",
    ) }}
  </figcaption>
</figure>

<figure>
  <table>
    <thead>
      <tr>
        <th>名次</th>
        <th>前 1,000 名</th>
        <th>前 10,000 名</th>
        <th>前 100,000 名</th>
        <th>前 1,000,000 名</th>
        <th>前 10,000,000 名</th>
        <th>全部</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="numeric">1</td>
        <td>Magento</td>
        <td>Amazon Webstore</td>
        <td>Shopify</td>
        <td>Shopify</td>
        <td>WooCommerce</td>
        <td>WooCommerce</td>
      </tr>
      <tr>
        <td class="numeric">2</td>
        <td>Amazon Webstore</td>
        <td>Salesforce Commerce Cloud</td>
        <td>Magento</td>
        <td>WooCommerce</td>
        <td>Shopify</td>
        <td>Shopify</td>
      </tr>
      <tr>
        <td class="numeric">3</td>
        <td>Pattern by Etsy</td>
        <td>SAP Commerce Cloud</td>
        <td>Salesforce Commerce Clous</td>
        <td>Magento</td>
        <td>Squarespace Commerce</td>
        <td>Wix eCommerce</td>
      </tr>
      <tr>
        <td class="numeric">4</td>
        <td></td>
        <td>Magento</td>
        <td>Amazon Webstore</td>
        <td>PrestaShop</td>
        <td>PrestaShop</td>
        <td>Squarespace Commerce</td>
      </tr>
      <tr>
        <td class="numeric">5</td>
        <td></td>
        <td>Shopify</td>
        <td>WooCommerce</td>
        <td>1C-Bitrix</td>
        <td>Wix eCommerce</td>
        <td>PrestaShop</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="各排名區間的頂尖平台（行動版）。",
      sheets_gid="301153684",
      sql_file="top_vendors_crux_rank.sql",
    ) }}
  </figcaption>
</figure>

- 在最頂尖的排名區間，企業級和客製化的生態系較常出現。
- 在更廣泛的網路中，長尾市場的贏家（尤其是 WooCommerce）以數量取勝。

### 各地區的頂尖平台

平台的主導地位會因地區而異，原因包括語言、當地支付管道、代理商生態系，以及各供應商過去累積的市場基礎。

{{ figure_markup(
  image="top-ecommerce-platform-by-country.png",
  caption="2025 年各國最熱門的電子商務平台。",
  description="地圖顯示 2025 年各國最熱門的電子商務平台。WooCommerce 在大多數地區領先，Shopify 和 1C-Bitrix 在數個市場領先，地區性的領先者則包括 Tiendanube、Shoptet、Cafe24 和 Salla。",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vRlrzXpWshCjsSpSxJnhK5A732UtlRUtWfbtSt39JlV1rbI1YRoA1fRLWUr05vJBKNsS-i7ReTMudhN/pubchart?oid=571594362&format=interactive",
  sheets_gid="2084734046",
  sql_file="top_shopsystem_by_geo.sql"
  )
}}

三個領先平台在大多數國家居於首位：WooCommerce（紫色）、Shopify（綠色）和 1C-Bitrix（紅色）。

- 在桌面版，我們的國家層級資料中，WooCommerce 在 59 個地區中的 42 個是最常見的平台（不含 ALL 彙總）。
- 在行動版，WooCommerce 領先的次數更多：89 個地區中有 71 個（不含 ALL 彙總）。

也有一些值得注意的地區例外：

- 1C‑Bitrix 在東歐和中亞部分地區領先（例如俄羅斯、白俄羅斯、哈薩克、吉爾吉斯）。
- Tiendanube 在阿根廷特別突出。
- Shoptet 在捷克是領先者。
- Cafe24 在南韓領先。
- Salla 在沙烏地阿拉伯表現強勁。

## 電子商務的 Core Web Vitals

電子商務網站對效能特別敏感，因為每多一秒都會層層累積：分類頁變慢會減少商品瀏覽；商品頁變慢會減少加入購物車的次數；結帳流程變慢會降低轉換率。

我們使用 Core Web Vitals（CWV）實地指標來總結真實使用者的體驗：

- **LCP（Largest Contentful Paint）：** 衡量_載入_效能，記錄主要內容多快變得可見。在電子商務中，它通常對應到主視覺圖片、商品列表，以及阻擋渲染的關鍵 CSS/JS。
- **INP（Interaction to Next Paint）：** 衡量_回應速度_，記錄從使用者操作（點按／點擊）到下一次畫面更新之間的延遲。它容易受到大量 JavaScript、第三方標籤和主執行緒競爭的影響。
- **CLS（Cumulative Layout Shift）：** 衡量_視覺穩定性_，記錄頁面載入時內容位移的程度。它對電子商務尤其重要，因為延遲載入的商品圖片、個人化小工具和促銷橫幅都可能造成誤點。

當網站通過全部三項門檻時，就被視為 CWV 表現「良好」。

{{ figure_markup(
  image="top-ecommerce-passes-cwv-rates.png",
  caption="頂尖電子商務平台的 CWV 通過率。",
  description="長條圖顯示 2025 年各主要平台中，Core Web Vitals 表現良好的桌面版電子商務 origin 比例。",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vRlrzXpWshCjsSpSxJnhK5A732UtlRUtWfbtSt39JlV1rbI1YRoA1fRLWUr05vJBKNsS-i7ReTMudhN/pubchart?oid=1694550596&format=interactive",
  sheets_gid="755277706",
  sql_file="core_web_vitals_by_platform.sql",
  width="600",
  height="525"
  )
}}

### 各平台的 CWV

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>Origins</th>
        <th>LCP 良好</th>
        <th>INP 良好</th>
        <th>CLS 良好</th>
        <th>CWV 良好</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">394,462</td>
        <td class="numeric">45%</td>
        <td class="numeric">99%</td>
        <td class="numeric">68%</td>
        <td class="numeric">33%</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">289,885</td>
        <td class="numeric">92%</td>
        <td class="numeric">99%</td>
        <td class="numeric">82%</td>
        <td class="numeric">76%</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">80,900</td>
        <td class="numeric">90%</td>
        <td class="numeric">100%</td>
        <td class="numeric">78%</td>
        <td class="numeric">69%</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">55,706</td>
        <td class="numeric">77%</td>
        <td class="numeric">99%</td>
        <td class="numeric">91%</td>
        <td class="numeric">70%</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">45,256</td>
        <td class="numeric">74%</td>
        <td class="numeric">99%</td>
        <td class="numeric">72%</td>
        <td class="numeric">54%</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">36,988</td>
        <td class="numeric">59%</td>
        <td class="numeric">99%</td>
        <td class="numeric">55%</td>
        <td class="numeric">36%</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">31,150</td>
        <td class="numeric">86%</td>
        <td class="numeric">99%</td>
        <td class="numeric">80%</td>
        <td class="numeric">68%</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">14,452</td>
        <td class="numeric">87%</td>
        <td class="numeric">99%</td>
        <td class="numeric">80%</td>
        <td class="numeric">70%</td>
      </tr>
      <tr>
        <td>Cafe24</td>
        <td class="numeric">13,661</td>
        <td class="numeric">98%</td>
        <td class="numeric">100%</td>
        <td class="numeric">46%</td>
        <td class="numeric">45%</td>
      </tr>
      <tr>
        <td>BigCommerce</td>
        <td class="numeric">12,376</td>
        <td class="numeric">91%</td>
        <td class="numeric">99%</td>
        <td class="numeric">60%</td>
        <td class="numeric">55%</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="頂尖電子商務平台的 Core Web Vitals 良好比率（桌面版）。",
      sheets_gid="755277706",
      sql_file="core_web_vitals_by_platform.sql",
    ) }}
  </figcaption>
</figure>

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>Origins</th>
        <th>LCP 良好</th>
        <th>INP 良好</th>
        <th>CLS 良好</th>
        <th>CWV 良好</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">995,782</td>
        <td class="numeric">39%</td>
        <td class="numeric">88%</td>
        <td class="numeric">85%</td>
        <td class="numeric">35%</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">567,932</td>
        <td class="numeric">86%</td>
        <td class="numeric">90%</td>
        <td class="numeric">92%</td>
        <td class="numeric">76%</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">234,055</td>
        <td class="numeric">76%</td>
        <td class="numeric">85%</td>
        <td class="numeric">95%</td>
        <td class="numeric">66%</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">209,650</td>
        <td class="numeric">76%</td>
        <td class="numeric">96%</td>
        <td class="numeric">89%</td>
        <td class="numeric">69%</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">87,486</td>
        <td class="numeric">65%</td>
        <td class="numeric">89%</td>
        <td class="numeric">81%</td>
        <td class="numeric">50%</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">76,080</td>
        <td class="numeric">71%</td>
        <td class="numeric">71%</td>
        <td class="numeric">86%</td>
        <td class="numeric">50%</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">50,983</td>
        <td class="numeric">52%</td>
        <td class="numeric">87%</td>
        <td class="numeric">64%</td>
        <td class="numeric">35%</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">32,914</td>
        <td class="numeric">80%</td>
        <td class="numeric">93%</td>
        <td class="numeric">88%</td>
        <td class="numeric">68%</td>
      </tr>
      <tr>
        <td>Tiendanube</td>
        <td class="numeric">21,836</td>
        <td class="numeric">60%</td>
        <td class="numeric">95%</td>
        <td class="numeric">84%</td>
        <td class="numeric">51%</td>
      </tr>
        <tr>
        <td>Square Online</td>
        <td class="numeric">18,812</td>
        <td class="numeric">0%</td>
        <td class="numeric">39%</td>
        <td class="numeric">0%</td>
        <td class="numeric">0%</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="頂尖電子商務平台的 Core Web Vitals 良好比率（行動版）。",
      sheets_gid="755277706",
      sql_file="core_web_vitals_by_platform.sql",
    ) }}
  </figcaption>
</figure>

有幾個模式反覆出現：

- 大多數主要平台在桌面版的 INP 普遍表現良好，顯示現代 JS 技術堆疊和瀏覽器的改進有助於提升回應速度。
- LCP 是最大的差異所在：提供快速佈景主題、並嚴格掌控應用程式生態系的平台，往往得分較高。
- WooCommerce 規模龐大，但速度不會自動跟上：它的 CWV 通過率落後以 SaaS 為主的生態系，這與其可無限客製化的特性相符。

## Lighthouse

Lighthouse 是 HTTP Archive 在實驗室環境中進行的稽核。不同於 Core Web Vitals（實地資料），它在受控環境中執行（模擬裝置、受限的網路／CPU），並針對效能、無障礙、SEO 和最佳實踐產生分數：

- **效能**：Lighthouse 效能是一項實驗室分數（0–100），總結在受控測試條件下的載入與回應表現。它最適合用來比較不同平台之間的相對差異。
- **無障礙**：Lighthouse 無障礙分數以自動化檢查為基礎（無法涵蓋所有問題），但仍可作為常見問題的基準指標，例如缺少標籤、對比度不足和語意錯誤。
- **SEO**：Lighthouse SEO 分數反映技術 SEO 的基本要素（例如標題／meta、基本的可爬取性訊號）。由於這些檢查很容易通過，中位數偏高是常見現象。
- **最佳實踐**：最佳實踐是一組安全性和可靠性檢查的集合（HTTPS、安全的 JS 寫法、現代 API）。它往往反映平台的預設值和佈景主題的品質。

由於 Lighthouse 統一了測試條件，因此適合用來比較大量網站，但它無法完全對應真實使用者的體驗，因為實地資料反映的是裝置、網路、地理位置和使用者行為的真實組合。

### 各平台的 Lighthouse 分數中位數

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>佔所有網站 %</th>
        <th>效能（中位數）</th>
        <th>無障礙（中位數）</th>
        <th>SEO（中位數）</th>
        <th>最佳實踐（中位數）</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">7.10%</td>
        <td class="numeric">61</td>
        <td class="numeric">87</td>
        <td class="numeric">92</td>
        <td class="numeric">78</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">4.32%</td>
        <td class="numeric">71</td>
        <td class="numeric">90</td>
        <td class="numeric">92</td>
        <td class="numeric">74</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">1.84%</td>
        <td class="numeric">65</td>
        <td class="numeric">94</td>
        <td class="numeric">92</td>
        <td class="numeric">96</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">1.57%</td>
        <td class="numeric">88</td>
        <td class="numeric">96</td>
        <td class="numeric">100</td>
        <td class="numeric">78</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">0.64%</td>
        <td class="numeric">59</td>
        <td class="numeric">78</td>
        <td class="numeric">92</td>
        <td class="numeric">81</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">0.47%</td>
        <td class="numeric">58</td>
        <td class="numeric">75</td>
        <td class="numeric">92</td>
        <td class="numeric">59</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">0.41%</td>
        <td class="numeric">60</td>
        <td class="numeric">78</td>
        <td class="numeric">92</td>
        <td class="numeric">74</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">0.23%</td>
        <td class="numeric">63</td>
        <td class="numeric">79</td>
        <td class="numeric">91</td>
        <td class="numeric">78</td>
      </tr>
      <tr>
        <td>Cafe24</td>
        <td class="numeric">0.20%</td>
        <td class="numeric">39</td>
        <td class="numeric">69</td>
        <td class="numeric">85</td>
        <td class="numeric">56</td>
      </tr>
      <tr>
        <td>BigCommerce</td>
        <td class="numeric">0.15%</td>
        <td class="numeric">72</td>
        <td class="numeric">81</td>
        <td class="numeric">92</td>
        <td class="numeric">74</td>
      </tr>
    </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="最熱門電子商務平台的 Lighthouse 分數（桌面版）。",
      sheets_gid="1765174321",
      sql_file="median_lighthouse_score_ecommsites.sql",
    ) }}
  </figcaption>
</figure>

<figure>
  <table>
    <thead>
      <tr>
        <th>平台</th>
        <th>佔所有網站 %</th>
        <th>效能（中位數）</th>
        <th>無障礙（中位數）</th>
        <th>SEO（中位數）</th>
        <th>最佳實踐（中位數）</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>WooCommerce</td>
        <td class="numeric">7.03%</td>
        <td class="numeric">38</td>
        <td class="numeric">87</td>
        <td class="numeric">92</td>
        <td class="numeric">79</td>
      </tr>
      <tr>
        <td>Shopify</td>
        <td class="numeric">4.01%</td>
        <td class="numeric">55</td>
        <td class="numeric">91</td>
        <td class="numeric">92</td>
        <td class="numeric">75</td>
      </tr>
      <tr>
        <td>Wix eCommerce</td>
        <td class="numeric">1.75%</td>
        <td class="numeric">64</td>
        <td class="numeric">95</td>
        <td class="numeric">100</td>
        <td class="numeric">79</td>
      </tr>
      <tr>
        <td>Squarespace Commerce</td>
        <td class="numeric">1.56%</td>
        <td class="numeric">30</td>
        <td class="numeric">94</td>
        <td class="numeric">92</td>
        <td class="numeric">96</td>
      </tr>
      <tr>
        <td>PrestaShop</td>
        <td class="numeric">0.59%</td>
        <td class="numeric">36</td>
        <td class="numeric">79</td>
        <td class="numeric">92</td>
        <td class="numeric">79</td>
      </tr>
      <tr>
        <td>1C-Bitrix</td>
        <td class="numeric">0.53%</td>
        <td class="numeric">35</td>
        <td class="numeric">75</td>
        <td class="numeric">92</td>
        <td class="numeric">61</td>
      </tr>
      <tr>
        <td>Magento</td>
        <td class="numeric">0.34%</td>
        <td class="numeric">34</td>
        <td class="numeric">79</td>
        <td class="numeric">92</td>
        <td class="numeric">75</td>
      </tr>
      <tr>
        <td>OpenCart</td>
        <td class="numeric">0.23%</td>
        <td class="numeric">43</td>
        <td class="numeric">78</td>
        <td class="numeric">91</td>
        <td class="numeric">79</td>
      </tr>
      <tr>
        <td>Tiendanube</td>
        <td class="numeric">0.15%</td>
        <td class="numeric">50</td>
        <td class="numeric">92</td>
        <td class="numeric">92</td>
        <td class="numeric">75</td>
      </tr>
      <tr>
        <td>Square Online</td>
        <td class="numeric">0.14%</td>
        <td class="numeric">13</td>
        <td class="numeric">85</td>
        <td class="numeric">92</td>
        <td class="numeric">57</td>
      </tr>
      </tbody>
  </table>
  <figcaption>
    {{ figure_link(
      caption="最熱門電子商務平台的 Lighthouse 分數（行動版）。",
      sheets_gid="1765174321",
      sql_file="median_lighthouse_score_ecommsites.sql",
    ) }}
  </figcaption>
</figure>

幾個整體的模式：

- SaaS 店面在效能類別的分數往往較高（尤其是桌面版），這與它們對佈景主題和預設值有更嚴格的掌控一致。
- 各大平台的無障礙中位數普遍不錯，但中位數可能掩蓋長尾的差異。
- 大多數平台的 SEO 和最佳實踐分數都很高；團隊通常是在效能和實作紀律上分出勝負，而不是在基本的技術 SEO。

## 付款服務供應商

付款是電子商務真正落實的環節。它也代表一大塊相依範圍：第三方指令碼、重新導向、防詐騙工具和法規遵循的限制。

{{ figure_markup(
  image="payment-provider-distribution.png",
  caption="2025 年電子商務網站的付款服務供應商分布。",
  description="長條圖顯示 PayPal 是主要的付款服務供應商，出現在 2.2% 的桌面版網站和超過 2.0% 的行動版網站上。其他主要的數位錢包，如 Apple Pay（1.5%）和 Shop Pay（1.4%）緊追在後，反映出 2025 年的一個大趨勢：預計數位錢包將帶動 65% 的電子商務成長。有趣的是，Visa 和 Mastercard 等傳統信用卡組織在網站上的直接整合比例較低，僅 1.2%，因為消費者愈來愈偏好透過更安全的「一鍵付款」數位錢包介面使用這些卡片。Venmo（0.3%）和 Klarna Checkout（0.2%）等專業服務則維持較小但重要的利基市場，尤其是「先買後付」（BNPL）選項持續提升特定零售領域的轉換率。",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vRlrzXpWshCjsSpSxJnhK5A732UtlRUtWfbtSt39JlV1rbI1YRoA1fRLWUr05vJBKNsS-i7ReTMudhN/pubchart?oid=2038208870&format=interactive",
  sheets_gid="2028626432",
  sql_file="top_payment_providers.sql"
  )
}}

前 10 大付款技術在兩種裝置上都佔了付款偵測的大部分，再次說明付款領域很快就會走向集中。不過值得注意的是，並沒有任何單一或兩個供應商在整體上特別突出。

### 自 2022 年以來有什麼變化？

最明顯的趨勢是，PayPal 在付款偵測中的佔比下降，而錢包和以支付處理為核心的生態系則持續成長：

- PayPal 在付款偵測中的佔比從 2022 年的約 39% 降至 2025 年的約 30%（桌面版和行動版都呈現這個模式）。
- Stripe 和 Google Pay 在同一時期擴大了佔比。
- Apple Pay 和 Shop Pay 則相對穩定地維持在高水準。

這並不代表 PayPal 正在沒落，而是代表付款層正在變得更多元，尤其是在原生錢包、以連結為基礎的結帳，以及平台原生的加速結帳成為標準之後。

### 各地區的付款服務供應商

{{ figure_markup(
  caption="以 PayPal 為最主要付款服務供應商的國家數。",
  content="83 個中有 70 個",
  classes="big-number",
  sheets_gid="732986771",
  sql_file="top_payment_by_geo.sql"
  )
}}

- 在行動版，PayPal 在 83 個地區中的 70 個是最主要的付款服務供應商。
- 在桌面版，領先情況較為分散：Stripe 在 31 個地區領先，PayPal 則在 22 個地區領先。

值得注意的例子：

- Apple Pay 在紐西蘭領先（桌面版和行動版皆是）。
- Braintree 在台灣特別突出。
- 在這個資料集中，數個非洲和中東市場以 Stripe 為最常見的主要供應商（例如奈及利亞、肯亞、阿拉伯聯合大公國）。

## 結論

2025 年的電子商務依然既集中又多元。少數幾個平台就佔了大多數偵測到的電子商務網站，由 WooCommerce 和 Shopify 領先，而眾多地區型和利基型系統組成的長尾，在特定市場中仍然重要。網站排名又增添了另一層差異：面向企業的平台在高流量區間出現的比例偏高，而長尾網站則傾向採用較容易上手、成本較低的解決方案。

效能仍然是決勝關鍵，而不是附帶一提的細節。實地指標（Core Web Vitals）和實驗室稽核（Lighthouse）都顯示，平台掌控程度較高可能與較佳的中位數結果相關，但這個差距並非注定：只要工程紀律夠強，自行架設和高度客製化的技術堆疊也能有良好表現。付款技術同樣很快走向集中：少數供應商主導了偵測結果，而錢包和以支付處理為核心的生態系則持續擴大佔比。

電子商務的下一章不只關乎選擇哪個平台，也關乎選擇哪些通路：語音、直播商務和代理式商務正推動商店變得更快、更無障礙，也更容易被機器讀取。贏家會是那些把商品目錄品質、效能和信任視為產品特色的人，因為購物者將愈來愈可能不是在頁面上點來點去的真人。
