---
title: 全同態加密心臟病風險預測系統｜期末報告：軟體測試技術與測試報告
author: 葉采瑩、沈奕昕、戴婕伊
colorSchema: light
aspectRatio: 16/9
canvasWidth: 880
transition: fade
highlighter: shiki
fonts:
  sans: Noto Sans TC
  serif: Noto Serif TC
  mono: JetBrains Mono
  weights: '400,500,700'
routerMode: hash
layout: none
---

<div class="w-full flex flex-col" style="background:var(--paper);height:495px">
  <div class="flex-1" style="background:var(--mist);padding:40px 52px 0">
    <div class="small muted" style="letter-spacing:.05em">國立高雄師範大學　軟體工程與管理學系　期末報告</div>
    <div class="serif navy" style="font-size:40px;font-weight:700;margin-top:34px;line-height:1.25">全同態加密心臟病風險預測系統</div>
    <div class="serif" style="font-size:23px;margin-top:14px;color:#3a4458">軟體測試技術與測試報告</div>
    <div class="small" style="margin-top:22px;color:#3a4458">葉采瑩、沈奕昕、戴婕伊　<span class="muted">｜</span>　指導教授　李哲瑋</div>
  </div>
  <div class="grid grid-cols-4" style="border-top:4px solid var(--navy);background:#fff;height:172px">
    <div style="padding:22px 26px 0 52px;border-right:1px solid var(--line)">
      <div class="label">測試案例</div>
      <div class="mono navy" style="font-size:40px;font-weight:700;margin-top:6px">149</div>
      <div class="tiny muted">單元 70．整合 14．系統 58．功能 7</div>
    </div>
    <div style="padding:22px 26px 0;border-right:1px solid var(--line)">
      <div class="label">失敗案例（最終輪）</div>
      <div class="mono teal" style="font-size:40px;font-weight:700;margin-top:6px">0</div>
      <div class="tiny muted">規劃中功能列為未執行</div>
    </div>
    <div style="padding:22px 26px 0;border-right:1px solid var(--line)">
      <div class="label">缺陷追蹤</div>
      <div class="mono navy" style="font-size:40px;font-weight:700;margin-top:6px">7 / 7</div>
      <div class="tiny muted">GitHub Issues 全數關閉</div>
    </div>
    <div style="padding:22px 26px 0;background:var(--red-soft)">
      <div class="label red">待改善</div>
      <div class="mono red" style="font-size:40px;font-weight:700;margin-top:6px">4.4 s</div>
      <div class="tiny" style="color:#7a2a24">網頁版單筆回應（門檻 3 秒）</div>
    </div>
  </div>
</div>

<!--
各位老師好，我們是全同態加密心臟病風險預測系統這組。上次專題發表講的是系統做了什麼，今天期末要講的是：我們怎麼證明它是對的。
先講結論：我們一共寫了 149 個測試案例，最終一輪已經執行的沒有一個失敗，找到的 7 個缺陷全部修好關閉。唯一沒達標的是網頁版的回應時間，原因我們等一下會老實講。
-->

---

# 測試策略：六個層級，由下往上一層一層驗

<div class="grid gap-10" style="grid-template-columns: 1.35fr 1fr">
<div class="flex flex-col items-center gap-2" style="margin-top:4px">
  <div v-click="5" class="card text-center" style="width:46%;border-color:var(--navy)"><b>驗收測試</b>　<span class="mono">8</span> 項準則 <div class="tiny muted">使用者角度：醫院人員、研究單位</div></div>
  <div v-click="4" class="card text-center" style="width:60%"><b>功能測試</b>　<span class="mono">7</span> 案 <div class="tiny muted">Selenium 模擬使用者操作網頁</div></div>
  <div v-click="3" class="card text-center" style="width:74%"><b>系統測試</b>　<span class="mono">58</span> 案 <div class="tiny muted">對照 SRS 全部需求，自動＋手動</div></div>
  <div v-click="2" class="card text-center" style="width:87%"><b>整合測試</b>　<span class="mono">14</span> 案 <div class="tiny muted">加密 → 推論 → 封包 → 解密，網頁 API</div></div>
  <div v-click="1" class="card text-center" style="width:100%;background:var(--teal-soft);border-color:var(--teal)"><b>單元測試</b>　<span class="mono">70</span> 案 <div class="tiny muted">一次只測一個函式：正常、邊界、例外</div></div>
</div>
<div v-click="6" class="flex flex-col gap-3">
  <div class="label">貫穿每一層</div>
  <div class="card"><b>效能測試</b>　<span class="small muted">k6，4 種負載情境</span></div>
  <div class="card"><b>靜態分析</b>　<span class="small muted">bandit 資安、pylint 品質</span></div>
  <div class="card"><b>缺陷追蹤</b>　<span class="small muted">GitHub Issues，7 筆</span></div>
  <div class="card" style="border-left:4px solid var(--teal)"><b>持續整合</b>　<span class="small muted">GitHub Actions，每次 push 自動跑</span></div>
  <div class="small muted" style="margin-top:4px">測試程式、原始輸出、截圖都在 repo 裡，任何人都能重跑。</div>
</div>
</div>

<!--
我們依照 STP 把測試分成六個層級。
【點】最底層是單元測試，一次只測一個函式，70 個案例。
【點】往上是整合測試，把加密、推論、封包、解密串起來測，14 個。
【點】再上來是系統測試，對照需求規格書的每一條需求，58 個。
【點】功能測試用 Selenium 假裝成使用者去點網頁，7 個。
【點】最上面是驗收測試，從醫院的角度看，8 項準則有沒有達到。
【點】另外還有四件事貫穿每一層：效能測試、靜態分析、缺陷追蹤，以及持續整合，每次 push 程式碼，GitHub 就自動幫我們跑一次。所有測試程式和結果都放在 repo 裡，可以重跑。
-->

---

# 單元測試：70 案全過，敘述覆蓋率 82%

<div class="grid gap-10" style="grid-template-columns: 1fr 1.1fr">
<div>
  <div class="small muted">工具：<b class="navy">pytest</b> ＋ <b class="navy">pytest-cov</b>　｜　沒有螢幕也能跑（conftest 替代 Tkinter）</div>
  <div class="label" style="margin-top:18px">每個函式都設計三種值　以年齡範圍檢查為例</div>
  <div class="grid grid-cols-3 gap-2" style="margin-top:8px">
    <div class="card text-center"><div class="tiny muted">正常</div><div class="mono navy" style="font-size:26px;font-weight:700">63</div><span class="tag ok">接受</span></div>
    <div class="card text-center"><div class="tiny muted">邊界</div><div class="mono navy" style="font-size:26px;font-weight:700">120</div><span class="tag ok">接受</span></div>
    <div class="card text-center" style="border-color:var(--red)"><div class="tiny muted">例外</div><div class="mono red" style="font-size:26px;font-weight:700">121</div><span class="tag bad">拒絕</span></div>
  </div>
  <div v-click="1" class="small" style="margin-top:18px;line-height:1.9">
    <div><span class="mono muted">UT-13～15</span>　機率<b>剛好等於</b>門檻時分到哪一級</div>
    <div><span class="mono muted">UT-16～17</span>　HMAC 改一個位元組就驗證失敗</div>
    <div><span class="mono muted">UT-26～28</span>　稽核軌跡嵌入、取出、還原一字不差</div>
  </div>
</div>
<div v-click="2">
  <div class="label">各檔案敘述覆蓋率</div>
  <div style="margin-top:14px" class="flex flex-col gap-4">
    <div><div class="flex justify-between small"><span class="mono">histogram_shift.py</span><b class="mono">99%</b></div><div class="bar-bg"><div class="bar" style="width:99%"></div></div></div>
    <div><div class="flex justify-between small"><span class="mono">fhe_heartsystem.py</span><b class="mono">89%</b></div><div class="bar-bg"><div class="bar" style="width:89%"></div></div><div class="tiny muted">核心邏輯，不含 GUI</div></div>
    <div><div class="flex justify-between small"><span class="mono">app.py</span><b class="mono" style="color:var(--amber)">53%</b></div><div class="bar-bg"><div class="bar" style="width:53%;background:#d9a54a"></div></div><div class="tiny muted">缺的是上傳、下載路徑，改由 Selenium 功能測試覆蓋</div></div>
    <div style="border-top:1.5px solid var(--navy);padding-top:10px"><div class="flex justify-between"><b>合計　1,055 行</b><b class="mono teal" style="font-size:20px">82%</b></div><div class="bar-bg"><div class="bar" style="width:82%;background:var(--navy)"></div><div style="position:absolute;left:75%;top:-4px;bottom:-4px;border-left:2px dashed var(--red)"></div></div><div class="tiny red" style="margin-left:69%;margin-top:4px">↑ CI 門檻 75%</div></div>
  </div>
</div>
</div>

<!--
先看單元測試。我們用 pytest 加 pytest-cov。每個函式都設計三種值：以年齡為例，63 是正常值，120 是邊界、要接受，121 是例外、要拒絕。
【點】我們特別測了幾個容易出錯的地方：機率剛好等於門檻時要分到哪一級、HMAC 只要改一個位元組就要驗證失敗、稽核軌跡藏進去再取出來要一字不差。
【點】70 個案例全部通過，整體敘述覆蓋率 82%。資訊隱藏模組 99%、核心邏輯 89%。網頁版 app.py 只有 53%，因為上傳、下載這些路徑用單元測試不好測，我們改在後面的 Selenium 功能測試補上。CI 也設了門檻，覆蓋率掉到 75% 以下就會失敗。
-->

---

# 整合測試：把模組串起來，資料一路傳對

<div class="label">桌面版完整流程　IT-01～08</div>
<div class="flex items-stretch gap-2" style="margin-top:10px">
  <div class="card flex-1 text-center"><b>加密</b><div class="tiny muted">8 項健檢值</div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1 text-center" style="background:var(--teal-soft);border-color:var(--teal)"><b>密文推論</b><div class="tiny muted">伺服器只有公開金鑰</div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1 text-center"><b>結果封包</b><div class="tiny muted">META＋CONTEXT＋PAYLOAD</div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1 text-center"><b>HMAC 驗證</b><div class="tiny muted">確認沒被改過</div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1 text-center"><b>解密</b><div class="tiny muted">醫院私鑰</div></div>
</div>
<div class="grid grid-cols-3 gap-3 small" style="margin-top:12px">
  <div v-click="1" class="card" style="border-left:4px solid var(--teal)"><span class="mono muted">IT-01</span>　30 筆示範資料走完全程<br>第 1 筆仍是 <b class="mono">41.73%</b></div>
  <div v-click="2" class="card" style="border-left:4px solid var(--teal)"><span class="mono muted">IT-07</span>　密文與明文結果誤差<br><b class="mono">&lt; 1×10⁻⁴</b></div>
  <div v-click="3" class="card" style="border-left:4px solid var(--red)"><span class="mono muted">IT-03．04．05</span>　沒私鑰、被改一個字元<br>→ <b class="red">一律拒絕解密</b></div>
</div>

<div v-click="4">
<div class="label" style="margin-top:22px">網頁版 API　IT-09～14（Flask test client）</div>
<div class="grid grid-cols-3 gap-x-6 gap-y-1 small" style="margin-top:8px">
  <div><span class="tag ok">正常</span>　/api/predict 王大明 → 41.73%</div>
  <div><span class="tag bad">例外</span>　非數字、超出範圍 → 400</div>
  <div><span class="tag bad">例外</span>　前端偷塞模型權重 → 被忽略</div>
  <div><span class="tag ok">正常</span>　/api/status 不洩漏準確率</div>
  <div><span class="tag na">邊界</span>　21 歲女性 → 顯示「低於 5%」</div>
  <div class="teal"><b>14 案全數通過</b></div>
</div>
</div>

<!--
單元測試只確定零件沒問題，整合測試則是把零件組起來。桌面版的流程是：加密、在密文上推論、打包成結果封包、驗證 HMAC、最後解密。
【點】我們讓 30 筆示範資料完整走一遍，第一筆的結果仍然是 41.73%，跟上學期一樣。
【點】密文算出來的跟明文算出來的，誤差小於萬分之一。
【點】反過來，沒有私鑰、或是封包被改了一個字元，都一定要拒絕解密，這幾個也都通過。
【點】網頁版我們用 Flask 的 test client 直接打 API：除了正常預測，也測了亂輸入、超出範圍要回 400，還有前端偷偷塞自己的模型權重，伺服器要忽略。14 案全部通過。
-->

---

# 系統測試：58 案跑了六輪，最後 52／52 通過

<div class="grid gap-10" style="grid-template-columns: 1.2fr 1fr">
<div>
  <div class="label">各輪通過率（不含未執行）</div>
  <div class="flex items-end gap-6" style="height:220px;margin-top:14px;border-bottom:1.5px solid var(--navy);padding:0 10px">
    <div class="flex-1 flex flex-col items-center justify-end h-full"><div class="mono red" style="font-weight:700">87.0%</div><div style="width:100%;height:87%;background:var(--red);opacity:.85"></div></div>
    <div v-click="2" class="flex-1 flex flex-col items-center justify-end h-full"><div class="mono" style="font-weight:700">95.7～100%</div><div style="width:100%;height:95.7%;background:#9fb4c4"></div></div>
    <div v-click="3" class="flex-1 flex flex-col items-center justify-end h-full"><div class="mono teal" style="font-weight:700">100%</div><div style="width:100%;height:100%;background:var(--teal)"></div></div>
  </div>
  <div class="flex gap-6 tiny muted text-center" style="padding:6px 10px 0">
    <div class="flex-1">第 1 輪 11/29<br>53 案，失敗 4</div>
    <div class="flex-1">第 2～5 輪<br>修缺失，新增 TC-F33～F37</div>
    <div class="flex-1">第 6 輪 12/03<br>58 案，52 通過、0 失敗</div>
  </div>
</div>
<div class="flex flex-col gap-3">
  <div v-click="1" class="card" style="border-left:4px solid var(--red)"><b>第一輪就抓到 4 個缺失</b><div class="small muted">同儕審查又發現 3 個 → 共 7 個。新增 TC-F33～F35 驗證這 3 個，另補 TC-F36、F37</div></div>
  <div v-click="3" class="card"><b>6 案未執行</b><div class="small muted">數位簽章、主從分離是規劃中功能，誠實列出，不算進通過率</div></div>
  <div v-click="4" class="card" style="background:#fff8ec;border-color:#e3c58f"><b>12/18 回歸重跑</b><div class="small">50 通過、7 未執行、<b style="color:var(--amber)">1 未達標</b></div><div class="small muted">TC-P01 雲端 5.13 秒 &gt; 3 秒；同一案例在 MacBook 上 1.34 秒通過</div></div>
</div>
</div>

<!--
系統測試是照 STP 的 58 個案例，用 run_stp.py 自動跑，加上手動檢查清單。
第一輪 53 案，通過率只有 87%。
【點】我們第一輪就抓到 4 個缺失，後來同儕審查又發現 3 個，一共 7 個。我們新增 TC-F33 到 F35 三個案例來驗證這 3 個缺失，另外又補了 F36、F37 兩案。
【點】修完之後跑第二到第五輪，通過率一路往上。
【點】第六輪是最終版：58 案，52 案通過、0 案失敗。剩下 6 案是數位簽章和主從分離，這是規劃中的功能，我們列為未執行，沒有算進通過率。
【點】今天交報告前，我們又在雲端重跑一次全部 58 案當回歸測試，有一案沒達標：單筆含金鑰產生要 5 秒多，超過 3 秒。但同一個案例在組員的 MacBook 上是 1.34 秒。原因跟效能測試一樣，等一下一起講。
-->

---

# 功能測試：讓 Selenium 當使用者，7 個情境全過

<div class="grid gap-8" style="grid-template-columns: 1fr 1.25fr">
<div class="small" style="line-height:1.5">
  <div class="muted tiny" style="margin-bottom:8px">Selenium WebDriver 驅動 Chrome：開頁面、填表、上傳、按按鈕、讀畫面文字，每案自動截圖</div>
  <table class="t"><tbody>
    <tr><th>編號</th><th>情境</th><th></th></tr>
    <tr><td class="mono">FT-01</td><td>王大明 → 41.73% 高風險</td><td><span class="tag ok">通過</span></td></tr>
    <tr><td class="mono">FT-02</td><td>年齡填文字，前端擋下</td><td><span class="tag ok">通過</span></td></tr>
    <tr><td class="mono">FT-03</td><td>年齡 121，伺服器拒絕</td><td><span class="tag ok">通過</span></td></tr>
    <tr><td class="mono">FT-04</td><td>21 歲女性 →「低於 5%」</td><td><span class="tag ok">通過</span></td></tr>
    <tr><td class="mono">FT-05</td><td>批次上傳 30 筆，密文預測</td><td><span class="tag ok">通過</span></td></tr>
    <tr><td class="mono">FT-06</td><td>HMAC 通過 → 解密 → 稽核軌跡</td><td><span class="tag ok">通過</span></td></tr>
    <tr v-click="1" style="background:var(--red-soft)"><td class="mono red">FT-07</td><td><b>改一個字元 → 拒絕解密</b></td><td><span class="tag ok">通過</span></td></tr>
  </tbody></table>
  <div class="tiny muted" style="margin-top:8px">約 45 秒跑完；CI 以無視窗模式（headless）執行</div>
</div>
<div v-click="1">
  <img src="/ft07_crop.png" style="width:88%;border:1px solid var(--line);border-radius:6px;box-shadow:0 6px 18px rgba(20,33,61,.12)" />
  <div class="tiny muted" style="margin-top:6px">FT-07 自動截圖：HMAC 完整性驗證失敗，第 3、4 步沒有執行</div>
</div>
</div>

<!--
功能測試是從使用者的角度。我們用 Selenium 開一個真的 Chrome，自己填表、上傳檔案、按按鈕，再讀畫面上的字來判斷對不對，每個案例結束還會自動截圖。
7 個情境包括單筆預測、亂填被擋下、極端值顯示「低於 5%」、批次上傳 30 筆、解密取出稽核軌跡。
【點】最後一個最有代表性：按「模擬竄改後解密」，系統要在 HMAC 這一步就停下來，右邊是自動截圖，可以看到第三步、第四步根本沒有執行。7 個全部通過，大約 45 秒跑完。
-->

---

# 驗收測試：8 項準則，6 項通過、2 項是未來功能

<div class="grid grid-cols-4 gap-3" style="margin-top:4px">
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-01</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">30 筆加密，成功 30、略過 0，稽核軌跡已嵌入</div></div>
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-02</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">血糖空白的列標「資料不完整」，其餘照常</div></div>
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-03</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">解密報表的操作人員代碼與加密時相同</div></div>
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-04</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">刪掉私鑰檔，顯示找不到私鑰、不產生報表</div></div>
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-05</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">單筆細節依序顯示加密、運算、解密，誤差 &lt; 1e-4</div></div>
  <div class="card" style="border-top:4px solid var(--teal)"><div class="flex justify-between"><b class="mono">AC-06</b><span class="tag ok">通過</span></div><div class="small" style="margin-top:6px">模擬竄改後解密，顯示驗證失敗並拒絕</div></div>
  <div v-click="1" class="card" style="border-top:4px solid #b8c2cf;background:var(--mist)"><div class="flex justify-between"><b class="mono muted">AC-07</b><span class="tag na">未來工作</span></div><div class="small muted" style="margin-top:6px">醫院私鑰數位簽章，公鑰不符就拒絕</div></div>
  <div v-click="1" class="card" style="border-top:4px solid #b8c2cf;background:var(--mist)"><div class="flex justify-between"><b class="mono muted">AC-08</b><span class="tag na">未來工作</span></div><div class="small muted" style="margin-top:6px">伺服器獨立行程，找不到私鑰</div></div>
</div>

<div class="card small" style="margin-top:20px;border-left:4px solid var(--navy)">
  <b>通過的條件：</b>對應的系統測試案例全部通過 <b>且</b> 組員照手動清單實際操作一次確認。準則沿用 SRS 3.3 的 AC-01～08，使用者是醫院人員與研究單位。
</div>

<!--
驗收測試是站在醫院的角度問：這套系統能不能用？我們沿用需求規格書裡的 8 項驗收準則。一項要算通過，要對應的系統測試全部通過，而且組員還要照手動清單實際操作一次。
前 6 項都通過了，像是 30 筆資料加密一筆都沒漏、資料不完整會標出來、刪掉私鑰就不能解密、被竄改就拒絕。
【點】AC-07 數位簽章和 AC-08 主從分離是規劃中的功能，還沒做，所以列為未來工作。
-->

---

# 效能測試：用 k6 模擬多人同時使用網頁版

<div class="grid gap-8" style="grid-template-columns: 1fr 1.3fr">
<div>
  <div class="flex items-center gap-2" style="margin-top:4px">
    <div class="card text-center" style="flex:1"><b>k6</b><div class="tiny muted">虛擬使用者</div></div>
    <div class="arrow">→</div>
    <div class="card text-center" style="flex:1.4;border-color:var(--teal)"><b>Flask</b><div class="tiny muted">/api/predict</div></div>
  </div>
  <div class="card small" style="margin-top:12px;background:var(--teal-soft);border-color:transparent">
    伺服器在回應裡附上每個階段花多久：<br><b>金鑰產生 → 加密 → 密文推論 → 解密</b><br>k6 記下來，就能找出瓶頸在哪一段。
  </div>
  <div class="small muted" style="margin-top:12px">對照組 <span class="mono">/api/status</span> 不做加密，用來量 Flask 本身的速度。</div>
</div>
<div>
  <table class="t"><tbody>
    <tr><th>情境</th><th>虛擬使用者</th><th>模擬什麼</th><th>門檻（p95）</th></tr>
    <tr><td><b>冒煙</b> <span class="tiny muted mono">T2</span></td><td>1 人，連續 10 次</td><td>一個人的基準延遲</td><td class="mono">≤ 3 秒</td></tr>
    <tr><td><b>負載</b> <span class="tiny muted mono">T4</span></td><td>3 人，1 分鐘</td><td>一家醫院 3 人同時用</td><td class="mono">&lt; 6 秒</td></tr>
    <tr><td><b>壓力</b> <span class="tiny muted mono">T5</span></td><td>1 → 5 → 10 人</td><td>逐步加壓，找惡化點</td><td class="mono">錯誤率 &lt; 5%</td></tr>
    <tr><td><b>對照</b> <span class="tiny muted mono">C0</span></td><td>20 人，30 秒</td><td>不含加密的狀態查詢</td><td class="mono">&lt; 200 ms</td></tr>
  </tbody></table>
  <div class="tiny muted" style="margin-top:8px">情境與門檻摘自《效能測試計畫》PTP-FHE-001 v1.1 的 T2、T4、T5、C0；3 秒門檻與 SRS NFR-P1 一致。請求資料為 5 位示範病患輪流送出</div>
</div>
</div>

<!--
接下來是效能。我們用 k6 產生虛擬使用者，對網頁版的預測 API 送請求。重點是，伺服器會在回應裡附上每個階段花了多久：產生金鑰、加密、推論、解密，這樣就能知道慢在哪裡。另外再拿不做加密的狀態查詢當對照組。
情境有四個：一個人連續 10 次、一家醫院 3 個人同時用一分鐘、從 1 個人一路加到 10 個人的壓力測試，以及對照組。單筆的門檻是需求規格書寫的 3 秒以內。這四個情境是從我們的效能測試計畫裡挑出這次實際執行的部分。
-->

---

# 結果：沒有任何錯誤，但單筆要等 4 秒多

<table class="t" style="font-size:14px"><tbody>
  <tr><th>情境</th><th>請求數</th><th>平均回應</th><th>p95</th><th>吞吐量</th><th>錯誤率</th><th>門檻</th></tr>
  <tr><td><b>冒煙</b></td><td class="mono">10</td><td class="mono">4.23 s</td><td class="mono red"><b>4.40 s</b></td><td class="mono">0.19／秒</td><td class="mono teal">0%</td><td><span class="tag bad">未達 ≤ 3 s</span></td></tr>
  <tr><td><b>負載</b></td><td class="mono">15</td><td class="mono">12.72 s</td><td class="mono red"><b>13.20 s</b></td><td class="mono">0.22／秒</td><td class="mono teal">0%</td><td><span class="tag bad">未達 &lt; 6 s</span></td></tr>
  <tr><td><b>壓力</b></td><td class="mono">25</td><td class="mono">30.90 s</td><td class="mono">54.73 s</td><td class="mono">0.19／秒</td><td class="mono teal">0%</td><td><span class="tag ok">通過（錯誤率）</span></td></tr>
  <tr><td><b>對照</b></td><td class="mono">27,302</td><td class="mono">21.7 ms</td><td class="mono">25.0 ms</td><td class="mono"><b>909／秒</b></td><td class="mono teal">0%</td><td><span class="tag ok">通過</span></td></tr>
</tbody></table>

<div class="grid grid-cols-3 gap-4" style="margin-top:22px">
  <div v-click="1" class="card" style="border-left:4px solid var(--teal)"><b class="teal">穩</b><div class="small">10 人同時用也沒有任何錯誤或當機</div></div>
  <div v-click="2" class="card" style="border-left:4px solid var(--red)"><b class="red">慢</b><div class="small">人越多越慢，幾乎線性增加；吞吐量卡在每秒約 0.2 筆</div></div>
  <div v-click="3" class="card" style="border-left:4px solid var(--navy)"><b>不是 Flask 的錯</b><div class="small">不加密的查詢每秒 909 筆，框架本身不是瓶頸</div></div>
</div>

<!--
結果是這樣。
【點】好消息是穩：所有情境錯誤率都是 0，10 個人同時用也不會當掉。
【點】壞消息是慢：一個人用要等 4.4 秒，超過 3 秒門檻；3 個人同時用要等 13 秒，人越多越慢，每秒只能處理大約 0.2 筆。
【點】但對照組每秒可以處理 909 個請求，所以不是 Flask 慢。那到底慢在哪？
-->

---

# 慢在每次都重新產生金鑰，不是加密運算

<div class="label">冒煙情境，單筆請求各階段平均耗時</div>
<div class="flex" style="margin-top:12px;height:56px;border-radius:4px;overflow:hidden">
  <div class="flex items-center" style="width:97%;background:var(--red);color:#fff;padding-left:16px"><b>CKKS 金鑰產生　<span class="mono">4,135 ms</span>　約 97%</b></div>
  <div style="width:0.6%;background:#d9a54a"></div>
  <div style="width:1.5%;background:var(--teal)"></div>
  <div style="width:0.9%;background:var(--navy)"></div>
</div>
<div class="flex justify-end gap-6 small" style="margin-top:8px">
  <span><span style="display:inline-block;width:10px;height:10px;background:#d9a54a"></span> 加密 <span class="mono">24 ms</span></span>
  <span><span style="display:inline-block;width:10px;height:10px;background:var(--teal)"></span> 密文推論 <span class="mono">62 ms</span></span>
  <span><span style="display:inline-block;width:10px;height:10px;background:var(--navy)"></span> 解密 <span class="mono">1.6 ms</span></span>
</div>

<div v-click="1" class="small" style="margin-top:16px">真正在密文上算風險只要 <b class="mono teal">62 ms</b>；而且雲端 4 核虛擬機比組員電腦慢，同一流程在 MacBook 上是 <b class="mono">1.34 秒</b>，符合門檻。</div>

<div v-click="2">
<div class="label" style="margin-top:20px">改善方向</div>
<div class="grid grid-cols-3 gap-3" style="margin-top:8px">
  <div class="card"><span class="mono teal" style="font-weight:700">1</span>　<b>每個工作階段只產生一次金鑰</b><div class="small muted">預期單筆降到 0.1 秒內</div></div>
  <div class="card"><span class="mono teal" style="font-weight:700">2</span>　<b>多個工作行程分散負擔</b><div class="small muted">如 gunicorn，金鑰產生不再互搶 CPU</div></div>
  <div class="card"><span class="mono teal" style="font-weight:700">3</span>　<b>完成主從分離後再測</b><div class="small muted">執行 TC-P02 穩態負載測試</div></div>
</div>
</div>

<!--
因為我們讓伺服器回報每個階段的時間，答案很清楚：97% 的時間都花在產生 CKKS 金鑰。網頁版每收到一個請求，就重新產生一組金鑰，這一步就要 4 秒多。真正在密文上算風險只要 62 毫秒，加密跟解密更快。
【點】另外這次是在雲端 4 核的虛擬機上跑，比較慢；同一個流程在組員的 MacBook 上是 1.34 秒，是有過門檻的。
【點】所以改善方向很明確：第一，同一個使用者只產生一次金鑰、重複使用，預期可以降到 0.1 秒內；第二，用多個工作行程分散；第三，等主從分離做完，再做穩態負載測試。
-->

---

# 靜態分析：沒有中高風險，順手修掉 4 處

<div class="grid gap-8" style="grid-template-columns: 1fr 1.35fr">
<div>
  <div class="small muted">掃描 <span class="mono">fhe_heartsystem.py</span>、<span class="mono">histogram_shift.py</span>、<span class="mono">app.py</span></div>
  <table class="t" style="margin-top:12px"><tbody>
    <tr><th>項目</th><th>修正前</th><th>修正後</th></tr>
    <tr><td>bandit 高風險</td><td class="mono">0</td><td class="mono teal"><b>0</b></td></tr>
    <tr><td>bandit 中風險</td><td class="mono">0</td><td class="mono teal"><b>0</b></td></tr>
    <tr><td>bandit 低風險</td><td class="mono">2</td><td class="mono teal"><b>1</b></td></tr>
    <tr><td>pylint 評分</td><td class="mono">8.75</td><td class="mono teal"><b>8.79</b> / 10</td></tr>
  </tbody></table>
  <div class="tiny muted" style="margin-top:10px">CI 規則：bandit 有中高風險、或 pylint &lt; 8.0 就失敗。<br>bandit 檢查醫療資料與金鑰最怕的資安弱點；pylint 檢查程式品質。</div>
</div>
<div v-click="1">
  <div class="label">依掃描結果做的修正</div>
  <table class="t" style="margin-top:8px"><tbody>
    <tr><th>問題</th><th>修正</th></tr>
    <tr><td>健康建議函式用裸 <span class="mono">except</span> 吞掉所有例外（B110）</td><td>只捕捉 <span class="mono">ValueError</span></td></tr>
    <tr><td>進度條更新用裸 <span class="mono">except</span></td><td>只捕捉 <span class="mono">tk.TclError</span></td></tr>
    <tr><td>未使用的匯入 <span class="mono">field</span>、變數 <span class="mono">meta</span></td><td>移除／改名 <span class="mono">_meta</span></td></tr>
    <tr><td><span class="mono">app.py</span> 未使用的匯入 <span class="mono">List</span></td><td>移除</td></tr>
  </tbody></table>
  <div class="tiny muted" style="margin-top:8px">剩下 1 個低風險是數值格式化失敗時退回字串顯示，刻意設計、不影響安全。</div>
</div>
</div>

<!--
靜態分析是不執行程式，直接讀程式碼找問題。我們用兩個工具：bandit 專門找資安弱點，因為我們處理的是醫療資料和金鑰；pylint 檢查程式品質，給 0 到 10 分。
掃描結果沒有任何中、高風險。
【點】我們還是照著結果修了 4 處，主要是兩個裸 except，會把所有錯誤吞掉，改成只抓特定的例外。剩下一個低風險是刻意的設計。pylint 是 8.79 分。CI 裡也設了規則，有中高風險或低於 8 分就擋下來。
-->

---

# 缺陷追蹤：7 個缺陷，從發現到關閉都留下紀錄

<table class="t" style="font-size:13.5px"><tbody>
  <tr><th>Issue</th><th>嚴重性</th><th>缺失</th><th>對應案例</th><th>修正 commit</th><th>狀態</th></tr>
  <tr><td class="mono">#2</td><td><span class="tag hi">高</span></td><td>機率剛好等於門檻時，浮點誤差判錯等級</td><td class="mono">TC-F16</td><td class="mono muted">224d832</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr><td class="mono">#3</td><td><span class="tag mid">中</span></td><td>模擬竄改改到標籤，沒被 HMAC 攔下</td><td class="mono">TC-F20</td><td class="mono muted">224d832</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr><td class="mono">#4</td><td><span class="tag hi">高</span></td><td>欄位代號錯誤時仍保存私鑰、輸出空封包</td><td class="mono">TC-F26</td><td class="mono muted">224d832</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr><td class="mono">#5</td><td><span class="tag lo">低</span></td><td>解密錯誤訊息沒說明系統做了什麼</td><td class="mono">TC-U01</td><td class="mono muted">224d832</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr v-click="1" style="background:var(--red-soft)"><td class="mono">#6</td><td><span class="tag hi">高</span></td><td><b>|z| &gt; 4 時多項式 sigmoid 反轉</b></td><td class="mono">TC-F33</td><td class="mono muted">14bbb3b</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr><td class="mono">#7</td><td><span class="tag mid">中</span></td><td>稽核軌跡取出失敗時仍繼續解密</td><td class="mono">TC-F34</td><td class="mono muted">14bbb3b</td><td><span class="tag ok">已關閉</span></td></tr>
  <tr><td class="mono">#8</td><td><span class="tag mid">中</span></td><td>單筆分頁 HDL、LDL 留空被當成錯誤</td><td class="mono">TC-F35</td><td class="mono muted">14bbb3b</td><td><span class="tag ok">已關閉</span></td></tr>
</tbody></table>

<div class="grid gap-4" style="grid-template-columns:1fr 1fr;margin-top:14px">
  <div class="small muted">#2～#5：系統測試第一輪　｜　#6～#8：同儕審查發現<br>每個 Issue 註明嚴重性、對應需求與案例，留言連結修正 commit 後關閉。</div>
  <div v-click="1" class="card small" style="border-left:4px solid var(--red)">#6 例：sigmoid 是用多項式近似的，z 太極端時曲線會翻轉，<b>機率反而變小</b>。現在 |z| &gt; 4 直接顯示「低於 5%」或「高於 95%」。</div>
</div>

<!--
所有找到的缺陷都開在 GitHub Issues，寫清楚嚴重性、對應哪條需求和哪個測試案例，修好之後留言連結修正的 commit 再關閉。前 4 個是系統測試第一輪抓到的，後 3 個是同儕審查發現的，我們再補上 TC-F33 到 F35 來驗證。
【點】舉一個最有意思的：第 6 號。因為密文上不能直接算 sigmoid，我們用多項式去近似它，但多項式在 z 很極端的時候會翻轉，風險很高的人機率反而變小。現在 z 的絕對值超過 4，就直接顯示「低於 5%」或「高於 95%」。這種錯在一般的數值範圍裡看不出來，要特別去想極端值才會發現。
-->

---

# 持續整合：每次 push，GitHub Actions 自動把關

<div class="label">.github/workflows/ci.yml　每次 push 或 pull request</div>
<div class="flex items-stretch gap-2" style="margin-top:12px">
  <div class="card text-center" style="flex:.8;background:var(--mist)"><b>git push</b></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1" style="border-top:4px solid var(--teal)"><b>靜態分析</b><div class="tiny muted">bandit、pylint</div><div class="flex justify-between small" style="margin-top:6px"><span class="tag ok">成功</span><span class="mono muted">32 s</span></div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1" style="border-top:4px solid var(--teal)"><b>單元＋整合</b><div class="tiny muted">pytest 84 案＋覆蓋率</div><div class="flex justify-between small" style="margin-top:6px"><span class="tag ok">成功</span><span class="mono muted">1 m 20 s</span></div></div>
  <div class="arrow self-center">→</div>
  <div class="card flex-1" style="border-top:4px solid var(--teal)"><b>網頁功能</b><div class="tiny muted">Selenium 7 案，無視窗</div><div class="flex justify-between small" style="margin-top:6px"><span class="tag ok">成功</span><span class="mono muted">1 m 18 s</span></div></div>
</div>

<div v-click="1">
<div class="label" style="margin-top:24px">合併到 main 或手動觸發時才跑（比較久）</div>
<div class="grid grid-cols-2 gap-3" style="margin-top:10px;width:70%;margin-left:auto">
  <div class="card" style="border-top:4px solid #b8c2cf"><b>系統測試</b>　<span class="small muted">58 案，虛擬螢幕，約 20 分鐘</span></div>
  <div class="card" style="border-top:4px solid #b8c2cf"><b>效能冒煙測試</b>　<span class="small muted">k6，需啟動伺服器</span></div>
</div>
</div>

<div v-click="2" class="card small" style="margin-top:24px;border-left:4px solid var(--red)">
  任何一個工作失敗，那次提交就會變<b class="red">紅色</b>，組員在合併前就會知道，不用等到期末才發現。
</div>

<!--
最後是持續整合。我們在 repo 裡加了 GitHub Actions 的設定檔，每次有人 push，GitHub 就自動依序跑靜態分析、單元加整合測試、網頁功能測試，三個加起來大約三分鐘。
【點】系統測試要 20 分鐘、效能測試要開伺服器，比較花時間，所以只在合併到 main 或手動觸發的時候跑。
【點】只要有任何一個失敗，那次提交就會變紅色，組員在合併之前就會知道。
-->

---
layout: none
---

<div class="dark slidev-layout w-full" style="padding:40px 52px;height:495px">
  <h1 style="font-size:30px;margin-bottom:6px">結論</h1>
  <div style="color:#9fb0c6;font-size:15px">最終輪已執行的案例全數通過；唯一沒達標的是速度，原因已經找到</div>
  <div class="grid grid-cols-3 gap-6" style="margin-top:34px">
    <div style="border-top:1px solid #3b4c6b;padding-top:14px">
      <div class="mono" style="font-size:38px;font-weight:700;color:#7fd1c7">149</div>
      <div style="font-size:14px">個測試案例，最終輪 0 失敗</div>
      <div class="small" style="color:#9fb0c6">另有 4 個效能情境、8 項驗收準則</div>
    </div>
    <div style="border-top:1px solid #3b4c6b;padding-top:14px">
      <div class="mono" style="font-size:38px;font-weight:700;color:#7fd1c7">7 / 7</div>
      <div style="font-size:14px">缺陷追蹤到關閉</div>
      <div class="small" style="color:#9fb0c6">靜態分析無中高風險，CI 每次提交自動把關</div>
    </div>
    <div style="border-top:1px solid #3b4c6b;padding-top:14px">
      <div class="mono" style="font-size:38px;font-weight:700;color:#f0a39b">97%</div>
      <div style="font-size:14px">的等待時間花在產生金鑰</div>
      <div class="small" style="color:#9fb0c6">網頁版單筆約 4 秒，未達 3 秒門檻</div>
    </div>
  </div>
  <div v-click style="margin-top:34px;border-left:3px solid #7fd1c7;padding-left:14px">
    <div class="label" style="color:#9fb0c6">下一步</div>
    <div style="margin-top:4px">工作階段共用金鑰　→　多工作行程　→　完成主從分離　→　穩態負載測試</div>
  </div>
</div>

<!--
總結一下。這學期我們補齊了五個層級的自動化測試，加上原本的系統測試，一共 149 個案例，最終一輪已經執行的沒有一個失敗；7 個缺陷全部追蹤到關閉；靜態分析沒有中高風險；CI 每次提交都會自動檢查。
唯一沒達標的是網頁版回應時間，我們也透過效能測試找到原因：97% 的時間花在重新產生金鑰。
【點】所以下一步就是讓工作階段共用金鑰，再完成主從分離架構，做穩態負載測試。
-->

---
layout: none
---

<div class="dark slidev-layout w-full flex flex-col justify-end" style="padding:0 52px 64px;height:495px;position:relative">
  <svg viewBox="0 0 880 60" style="position:absolute;left:0;top:150px;width:100%;height:60px" preserveAspectRatio="none"><polyline points="0,35 400,35 430,35 440,10 452,55 462,22 470,35 880,35" fill="none" stroke="#3b4c6b" stroke-width="1.5"/></svg>
  <div class="serif" style="font-size:64px;font-weight:700;color:#fff;line-height:1">Q &amp; A</div>
  <div style="margin-top:14px;color:#c9d3e0">全同態加密心臟病風險預測系統｜軟體測試技術與測試報告</div>
  <div class="small" style="margin-top:22px;color:#9fb0c6">葉采瑩、沈奕昕、戴婕伊　｜　指導教授　李哲瑋</div>
</div>

<!--
以上是我們的報告，謝謝各位老師，請指教。
-->
