---
title: 全同態加密心臟病風險預測系統
aspectRatio: 16/9
canvasWidth: 1024
colorSchema: light
transition: fade-out
routerMode: hash
fonts:
  sans: Noto Sans TC
  serif: Noto Serif TC
  mono: JetBrains Mono
  weights: '400,500,700'
class: cover
---

<div :class="{ play: $slidev.nav.currentPage === 1 && !$slidev.nav.isPrintMode }" class="cover-wrap">
<div class="cv-top">
  <div class="cv-meta"><span>國立高雄師範大學　軟體工程與管理學系　專題發表</span></div>
  <h1>全同態加密心臟病風險預測系統</h1>
  <p class="sub">資料全程維持加密態，雲端也能算出心臟病風險</p>
  <p class="who">沈奕昕、葉采瑩、戴婕伊　｜　指導教授　李哲瑋</p>
</div>
<div class="cv-band">
  <div class="cv-plain">
    <span class="cv-lbl">醫院端看得到</span>
    <svg class="ecg" viewBox="0 0 500 90" preserveAspectRatio="none"><polyline class="trace" points="0,60 70,60 82,60 90,50 98,60 112,60 118,68 128,8 138,78 146,60 166,60 180,48 194,60 236,60 244,52 252,60 266,60 272,68 282,14 292,74 300,60 322,60 336,50 350,60 500,60" /></svg>
    <div class="cv-vals"><div><small>年齡</small><b>63</b></div><div><small>收縮壓</small><b>145</b></div><div><small>血糖</small><b>92</b></div><div><small>總膽固醇</small><b>233</b></div></div>
  </div>
  <div class="cv-cipher">
    <span class="cv-lbl">雲端只收到</span>
    <div class="cline"><span>qAzBkArA7Am3VqLm9pQWJz7Hc0aT1mN0e3dA6F</span></div>
    <div class="cline"><span>ZmhlLmNra3MuY3QAgK8xR4q+B/A2zLm9pQWJz7</span></div>
    <div class="cline"><span>Hc0aT1mN0e3dA6Fq8Lw2sXp4K9vRtYb0QmZB/A</span></div>
    <div class="cline"><span>R4q+B/A2zLm9pQWkArA7Am3VqLm9pQWJz7HcmN</span></div>
  </div>
  <div class="cv-seam"></div>
  <div class="cv-lock"><svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg></div>
</div>
</div>

<!--
各位老師好，我們的專題是「全同態加密心臟病風險預測系統」：資料全程維持加密態，雲端也能算出心臟病風險。
-->

---

# 健檢資料交給雲端計算，會遇到三個問題

<div class="scene" :class="{ play: $slidev.nav.currentPage === 2 && !$slidev.nav.isPrintMode }">
  <div class="record">
    <div class="rec-title">健檢紀錄</div>
    <div class="rec-row"><span>年齡</span><b>63</b></div>
    <div class="rec-row"><span>收縮壓</span><b>145</b></div>
    <div class="rec-row"><span>血糖</span><b>92</b></div>
    <div class="rec-row"><span>總膽固醇</span><b>233</b></div>
  </div>
  <div class="wire"><span>上傳</span><i class="packet"></i></div>
  <div class="cloud">雲端伺服器</div>
</div>

<div class="problems">
  <div v-click class="prob"><svg viewBox="0 0 24 24"><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12z"/><circle cx="12" cy="12" r="3"/></svg><div><b>雲端看得到內容</b><p>傳輸加密只保護路上，到了雲端要計算還是得打開</p></div></div>
  <div v-click class="prob"><svg viewBox="0 0 24 24"><path d="M4 20h4L19 9l-4-4L4 16v4z"/><path d="M13 7l4 4"/></svg><div><b>檔案被改了沒人知道</b><p>結果檔在保存或交付途中被竄改，看不出來</p></div></div>
  <div v-click class="prob"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M9.5 9.5a2.5 2.5 0 1 1 3.5 2.3c-.6.3-1 .9-1 1.6V14"/><circle cx="12" cy="17" r=".6"/></svg><div><b>出事查不到是誰</b><p>誰、在哪台電腦、什麼時候操作的，沒有紀錄</p></div></div>
</div>

<!--
醫院想把健檢資料交給雲端計算，會遇到三個問題。
【點】第一，傳輸加密只保護路上，到了雲端要計算，資料還是得打開。
【點】第二，結果檔在保存或交付途中被改了，沒人知道。
【點】第三，出事的時候，查不到是誰操作的。
-->

---

# 我們的系統同時做到三件事

<div class="three">
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg>
    <h3>雲端無法得知檢查報告</h3>
    <p>資料保持加密也能計算</p>
    <span class="tech">CKKS 全同態加密</span>
  </div>
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6l8-3z"/><path d="M8.5 12l2.5 2.5 4.5-5"/></svg>
    <h3>可偵測竄改</h3>
    <p>差一個字元就拒絕解密</p>
    <span class="tech">HMAC-SHA256 驗證碼</span>
  </div>
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><path d="M5 4h10l4 4v12H5z"/><path d="M9 12h6M9 16h4"/></svg>
    <h3>可追溯操作者</h3>
    <p>操作紀錄藏進密文，取出後完全還原</p>
    <span class="tech">密文域可逆資訊隱藏</span>
  </div>
</div>

<div v-click class="seal">
  <p>在密文上算邏輯斯迴歸，2018 年已有研究做到。我們補上加密之後的兩個缺口，三層綁在同一個結果封包：</p>
  <div class="seal-flow"><span>藏入操作紀錄</span><i>→</i><span>加上驗證碼</span><i>→</i><span class="mid">保存／交付</span><i>→</i><span>先驗證碼</span><i>→</i><span>取出紀錄、還原</span><i>→</i><span>才解密</span></div>
</div>

<!--
我們的系統同時做到三件事：【點】雲端無法得知檢查報告、【點】資料遭竄改可以偵測、【點】出事時可以追溯操作者。
【點】在密文上算邏輯斯迴歸，2018 年就有研究做到；但加密只解決資料機密性。我們補上另外兩個缺口，三層綁在同一個結果封包裡：驗證碼對了，才取出紀錄、才解密。
-->

---

# 雲端在上鎖的狀態下算出風險

<div class="pipe" :class="{ flowing: $slidev.nav.currentPage === 4 && $clicks >= 2 }">
  <div class="zone hosp"><span class="zone-name">醫院端</span>
    <div class="node plain">8 項健檢數值</div>
    <div v-click="1" class="node lock">標準化後加密</div>
  </div>
  <div v-click="2" class="zone cloudz"><span class="zone-name">雲端</span>
    <div class="node enc">密文計算<br/><small class="algo">羅吉斯迴歸<br/>+ 三階 sigmoid 近似</small></div>
    <div class="node enc dim">只有公開金鑰<br/><small>打不開資料</small></div>
  </div>
  <div class="zone hosp" :class="{ wait: $clicks < 3 && !$slidev.nav.isPrintMode }"><span class="zone-name">醫院端</span>
    <div v-click="3" class="node lock">私鑰解密</div>
    <div v-click="4" class="node plain">分成四級<br/><small>附健康建議與主要影響因子</small></div>
  </div>
</div>

<div v-click="4" class="levels">
  <div><span>低</span><b>6.7%</b></div>
  <div><span>中低</span><b>15.0%</b></div>
  <div><span>中高</span><b>27.8%</b></div>
  <div><span>高</span><b>38.2%</b></div>
  <p>各級在 Framingham 資料中十年內的冠心病（CHD）實際發病率；為相對分級，不等於臨床指引的風險分類</p>
</div>

<!--
流程是這樣：醫院端把 8 項健檢數值【點】標準化後加密，【點】送到雲端。雲端只有公開金鑰，在密文上直接算出風險分數，打不開資料。
【點】結果送回醫院，用私鑰解開，【點】再分成四個風險等級。級別越高，十年內真的發生冠心病的比例越高，從 6.7% 升到 38.2%。這是相對分級，不是臨床指引的分類。
-->

---

# 系統不只給機率，還說明原因與建議

<div class="result">
  <div class="patient">
    <div class="p-title">輸入（醫院端）</div>
    <div class="p-name">王大明 <small>虛構範例</small></div>
    <div class="rec-row"><span>年齡／性別</span><b>63／男</b></div>
    <div class="rec-row"><span>每日吸菸</span><b>15 根</b></div>
    <div class="rec-row"><span>BMI</span><b>26.5</b></div>
    <div class="rec-row"><span>血糖</span><b>92</b></div>
    <div class="rec-row"><span>收縮壓／舒張壓</span><b>145／90</b></div>
    <div class="rec-row"><span>總膽固醇</span><b>233</b></div>
    <div class="rec-row extra"><span>HDL／LDL</span><b>42／155</b></div>
    <p class="p-note">HDL、LDL 只用於健康建議，不進模型</p>
  </div>
  <div class="rcard">
    <div class="r-row">
      <span class="r-lbl">十年冠心病風險</span>
      <div class="r-main"><b class="big"><CountUp :to="41.73" :decimals="2" suffix="%" :play="$slidev.nav.currentPage === 5" /></b><span class="tag-high" :class="{ on: $clicks >= 1 }">高風險</span></div>
    </div>
    <div v-click="1" class="r-row">
      <span class="r-lbl">動態門檻</span>
      <div>
        <div class="thr">
          <div class="thr-zone" :style="{ left: ($clicks >= 1 ? 28 : 50) / 60 * 100 + '%' }"></div>
          <div class="thr-old"><span>原門檻 50%</span></div>
          <div class="thr-cut" :style="{ left: ($clicks >= 1 ? 28 : 50) / 60 * 100 + '%' }"><span>調降後 28%</span></div>
          <div class="thr-me" style="left: 69.55%"><span>41.73%</span></div>
        </div>
        <p class="r-txt">5 項風險因子，每多一項門檻就往下調，判為高風險</p>
      </div>
    </div>
    <div v-click="2" class="r-row">
      <span class="r-lbl">同等級對照</span>
      <p class="r-txt">同等級者十年內實際發病率約 <b class="hl">38%</b></p>
    </div>
    <div v-click="3" class="r-row">
      <span class="r-lbl">影響因子</span>
      <div class="bars">
        <div><span>年齡</span><i :style="{ width: $clicks >= 3 ? '100%' : '0%' }"></i><b>+0.88</b></div>
        <div><span>性別</span><i :style="{ width: $clicks >= 3 ? '38.6%' : '0%' }"></i><b>+0.34</b></div>
        <div><span>收縮壓</span><i :style="{ width: $clicks >= 3 ? '25%' : '0%' }"></i><b>+0.22</b></div>
        <p class="bars-note">數字為各因子對風險分數的貢獻</p>
      </div>
    </div>
    <div v-click="4" class="r-row">
      <span class="r-lbl">健康建議</span>
      <p class="r-txt">建議盡快安排門診心血管評估；注意血壓、LDL、體重、吸菸<br/><small>⚠ 本結果僅供風險參考，不能取代醫師診斷</small></p>
    </div>
  </div>
</div>

<!--
實際用起來是這樣。以一位 63 歲、吸菸、血壓高的男性為例，系統算出的風險大約四成。
【點】系統會依風險因子調整分級門檻，每多一項就往下調一點；他有年齡、男性、吸菸、BMI、血壓五項，高風險門檻從 50% 降到 28%，所以判為高風險。
【點】同等級的人，十年內約 38% 真的發病；
【點】推高他風險的主要是年齡、性別和血壓；
【點】最後列出要注意的健檢項目，建議安排門診評估，並提醒這只是風險參考，不能取代醫師診斷。
-->

---

# 操作紀錄藏進密文，取出後一字不差

<div class="rdh">
  <div class="rdh-row"><span class="lbl">加密後的資料</span><code class="chars"><i>q</i><i class="a">A</i><i>z</i><i class="b">B</i><i>k</i><i class="a">A</i><i>r</i><i class="a">A</i><i>7</i><i class="a">A</i><i>m</i></code></div>
  <div v-click><RdhEmbed :play="$slidev.nav.currentPage === 6 && $clicks >= 1" :finish="$clicks >= 2" :static="$slidev.nav.isPrintMode" /></div>
  <div v-click><RdhRestore :play="$slidev.nav.currentPage === 6 && $clicks >= 2" :static="$slidev.nav.isPrintMode" /></div>
</div>

<div class="rdh-key">
  <p>事先約定 <code>A</code> 代表 0、<code>B</code> 代表 1，依序寫在 A 的位置；原本的 B 先做記號，避免混淆。</p>
  <p v-click>藏進去的是：時間、醫院、裝置、操作人員。換到新檔案也取得出來，放在檔頭的紀錄則會遺失。</p>
</div>

<!--
操作紀錄怎麼藏進密文？加密後的資料是一長串字母。【點】我們約定 A 代表 0、B 代表 1。系統先找出原本就是 B 的位置，用紅色標記起來，取出時才分得清楚；接著把紀錄 1、0、1、1 一位一位放進 A 的位置：放進 1，A 就變成 B；放進 0，就維持 A。
【點】取出時照約定反著做：一格一格讀 A 的位置，是 B 就讀出 1，是 A 就讀出 0，讀完把它改回 A，依序取出 1、0、1、1；最後把原本 B 的記號拿掉，密文就一字不差地還原。
【點】藏進去的是時間、醫院、裝置和操作人員。藏在密文裡，紀錄會跟著密文走，搬到新檔案也取得出來；放在檔頭就會遺失。
-->

---

# 加密防偷看，驗證碼防掉包

<div class="tamper">
  <div class="pkt" :class="{ hit: $clicks >= 1 }">
    <div class="pkt-line"><span>PAYLOAD</span><code>…k3Vq<b class="swap" :class="{ on: $clicks >= 1 }"><s>a</s><b>X</b></b>Lm9pQWJz7Hc0aT1…</code></div>
    <div class="pkt-line"><span>驗證碼</span><code>9f2c 81ab 47e0 …</code></div>
  </div>
  <div v-click="2" class="check">
    <div><span>重新計算</span><code>3b7d e204 c91f …</code></div>
    <div class="mismatch">兩者不同</div>
  </div>
  <div v-click="3" class="verdict" :class="{ shake: $clicks >= 3 }">已中止解密，未產生任何報表</div>
</div>

<p v-click="3" class="tamper-stat">實測 <CountUp :to="2000" sep :play="$slidev.nav.currentPage === 7 && $clicks >= 3" /> 次單字元竄改，全部攔截</p>

<!--
加密只讓人看不懂，不代表不能換。結果封包裡附有公開金鑰，拿到檔案的人都能自己加密一份假報表換進去，解密照樣成功。所以我們加上只有醫院有金鑰的驗證碼：【點】只要改一個字元，【點】重新算出的驗證碼就對不上，【點】系統直接拒絕解密，不產生任何報表。實測 2,000 次單字元竄改，全部攔截。
-->

---

# <span class="t-hl">預測能力與臨床公式相當</span>

<div class="pick" style="gap: 1rem">
  <div class="pick-row">
    <span class="who">隨機挑 74 人</span>
    <div class="dots"><i v-for="n in 74" :key="n" :class="{ on: n <= 13 }"></i></div>
    <b>13 位</b>
  </div>
  <div v-click class="pick-row">
    <span class="who">Framingham 公式<br/>挑罹病風險最高的 74 人</span>
    <div class="dots lightup"><i v-for="n in 74" :key="n" :class="{ on: n <= 28 && $clicks >= 1 }" :style="{ transitionDelay: (n <= 28 ? n * 28 : 0) + 'ms' }"></i></div>
    <b><CountUp :to="28" suffix=" 位" :duration="900" :play="$slidev.nav.currentPage === 8 && $clicks >= 1" /></b>
  </div>
  <div v-click class="pick-row">
    <span class="who">本系統（全程加密）<br/>挑罹病風險最高的 74 人</span>
    <div class="dots lightup"><i v-for="n in 74" :key="n" :class="{ on: n <= 30 && $clicks >= 2 }" :style="{ transitionDelay: (n <= 30 ? n * 28 : 0) + 'ms' }"></i></div>
    <b class="hi"><CountUp :to="30" suffix=" 位" :duration="900" :play="$slidev.nav.currentPage === 8 && $clicks >= 2" /></b>
  </div>
  <p class="pick-note">每點代表一人，紅點為十年內真的發病者（兩者皆可計算的 748 人）<span style="margin-left: 2rem">AUC：本系統 0.740、Framingham 公式 0.731</span></p>
</div>

<!--
那我們的系統準不準呢？我們拿美國 Framingham 心臟研究的資料來測。假設人力只夠追蹤一成，也就是 74 人：隨機挑，平均只會挑到 13 個日後發病的人；【點】用研究團隊發表的風險公式挑，挑到 28 個；【點】用我們的系統挑，挑到 30 個，是隨機的兩倍以上，和公式差不多。所以準確度和現有公式相當，適合排出優先追蹤的順序，不能單獨拿來診斷。
AUC 本系統 0.740、Framingham 公式 0.731（748 人）。
-->

---

# 驗證結果

<table class="lab">
  <thead><tr><th>檢驗項目</th><th>結果</th><th>標準</th><th></th></tr></thead>
  <tbody>
    <tr v-click><td>竄改攔截率</td><td><b>100%</b>　2,000 / 2,000</td><td>100%</td><td class="stamp">✓</td></tr>
    <tr v-click><td>稽核紀錄還原</td><td><b>100%</b>　SHA-256 完全一致</td><td>100%</td><td class="stamp">✓</td></tr>
    <tr v-click><td>加密與明文計算同一式子的平均誤差</td><td><b>8.07 × 10⁻⁷</b></td><td>&lt; 10⁻⁴</td><td class="stamp">✓</td></tr>
    <tr v-click><td>單筆推論時間</td><td><b>30.42 ms</b>　批次 2,048 筆 104.61 ms</td><td>≤ 2 秒</td><td class="stamp">✓</td></tr>
    <tr v-click><td>加密前後 AUC</td><td><b>0.7371 → 0.7369</b>　761 人測試集</td><td>≥ 0.70</td><td class="stamp">✓</td></tr>
    <tr v-click><td>系統測試（58 案）</td><td><b>52 通過　0 失敗</b></td><td>無失敗</td><td class="stamp">✓</td></tr>
  </tbody>
</table>


<!--
驗證結果在這張表（【點】六下，一列一列出現）：竄改全部攔截、稽核紀錄百分之百還原；加密計算的誤差平均不到百萬分之一，加密前後 AUC 幾乎不變；一筆加密推論只要 30 毫秒。
我們依 SRS 與 STP 執行 58 個測試案例：執行的 52 個全部通過，包含在 Windows 11 補測的可攜性案例；另外 6 個是規劃中的功能，列為未來工作。
-->



---

# 系統實際操作

<DemoVideo src="/demo.mp4" poster="/demo-poster.jpg" :active="$slidev.nav.currentPage === 10" :print="$slidev.nav.isPrintMode" />

<p class="demo-cap">單筆預測　→　批次加密　→　下載密文　→　解密與驗證　→　模擬竄改</p>

<!--
最後用一分多鐘的影片，實際操作一次整個系統。（影片自動播放，播完再換下一頁）
-->

---

# 結論與亮點

<div class="hl3">
  <div class="hl3-row"><i>1</i><div><b>不需暴露明文，也能正確運算</b><span>CKKS 全同態加密：雲端只看得到密文，加密前後 AUC 0.7371 → 0.7369</span></div></div>
  <div v-click class="hl3-row"><i>2</i><div><b>邏輯斯迴歸結合 sigmoid 函數近似，預測罹病風險與臨床標準相當</b><span>同一批 748 人：AUC 0.740，Framingham 臨床公式 0.731</span></div></div>
  <div v-click class="hl3-row"><i>3</i><div><b>導入 HMAC-SHA256 與稽核軌跡，確保資料完整性與可追溯性</b><span>2,000 次單字元竄改全部攔截；稽核紀錄取出後 100% 還原</span></div></div>
</div>

<div v-click class="outlook"><span>展望</span><p>用台灣健檢資料再驗證（含 HDL、LDL），分級對齊國健署與 ACC/AHA 的醫學標準</p></div>

<!--
研究前提：雲端為半誠實（照規矩算但可能偷看），模型權重公開，加密保護病人資料與結果。
最後是我們的結論與亮點。第一，透過全同態加密，資料不需要解開成明文，雲端也能正確算出風險，加密前後 AUC 幾乎不變。【點】第二，我們用邏輯斯迴歸，搭配能在密文上計算的 sigmoid 近似，預測罹病風險的能力和臨床常用的 Framingham 公式相當。【點】第三，導入 HMAC-SHA256 驗證碼和藏在密文裡的稽核軌跡，資料被改過會被攔下，誰操作過也查得到。
【點】展望部分，我們目前用的是美國資料，之後要用台灣的健檢資料再驗證，並把風險分級對齊國健署與 ACC/AHA 的醫學標準。
-->

---
class: closing
---

<div :class="{ play: $slidev.nav.currentPage === 12 && !$slidev.nav.isPrintMode }" class="closing-wrap">
<svg class="ecg small" viewBox="0 0 1024 120" preserveAspectRatio="none">
  <polyline class="trace base" points="0,70 300,70 320,70 332,56 344,70 366,70 376,82 390,14 406,100 418,70 448,70 470,56 492,70 1024,70" />
  <polyline class="trace pulse" pathLength="1000" points="0,70 300,70 320,70 332,56 344,70 366,70 376,82 390,14 406,100 418,70 448,70 470,56 492,70 1024,70" />
</svg>

<div class="closing-body">
  <h1>看不到、偵測得到、查得到</h1>
  <div class="contrib">
    <div><b>雲端無法讀取</b><em>0.7371 → 0.7369</em><span>密文推論 AUC 幾乎不變，平均誤差 8×10⁻⁷</span></div>
    <div><b>可偵測竄改</b><em>2,000 / 2,000</em><span>單字元竄改全部攔下</span></div>
    <div><b>可追溯操作者</b><em>100%</em><span>稽核紀錄藏在密文裡，取出完全還原，換檔案也帶得走</span></div>
  </div>
  <p>預測能力與臨床公式相當</p>
  <p class="thanks">謝謝聆聽</p>
</div>
</div>

<!--
總結我們的三個貢獻：第一，雲端無法讀取資料，加密前後 AUC 幾乎不變；第二，可偵測竄改，2,000 次竄改全部攔下；第三，可追溯操作者，稽核紀錄藏在密文裡，取出完全還原。預測能力也和臨床公式相當。謝謝大家。
-->

---
class: qa
---

<div class="qa-wrap">
  <svg class="qa-ecg" viewBox="0 0 1024 120" preserveAspectRatio="none"><polyline points="0,70 300,70 320,70 332,56 344,70 366,70 376,82 390,14 406,100 418,70 448,70 470,56 492,70 1024,70" /></svg>
  <h1>Q &amp; A</h1>
  <p class="qa-title">全同態加密心臟病風險預測系統</p>
  <p class="qa-who">沈奕昕、葉采瑩、戴婕伊　｜　指導教授　李哲瑋</p>
</div>

<!--
歡迎老師提問。
-->

---

# Q1　為什麼全同態加密在密文狀態下還能計算？

<div class="bq">
  <div class="bq-cmp">
    <div><span>一般加密</span><p>目標是把資料完全打亂，密文之間<b>沒有數學關係</b></p></div>
    <div class="fhe"><span>全同態加密</span><p>刻意<b>保留加法和乘法的結構</b>：對密文做加或乘，解密後就等於對明文做加或乘</p></div>
  </div>
  <div class="bq-row"><span class="tag">代價</span><p>每次運算都會累積雜訊，乘法尤其多，所以<b>能做的乘法次數有限</b></p></div>
  <div class="bq-row"><span class="tag ok">所以</span><p>我們選邏輯斯迴歸、用三次多項式近似 sigmoid：計算步驟少，<b>剛好在額度內</b></p></div>
</div>

<!--
一般加密的目標是把資料完全打亂，密文之間沒有數學關係；全同態加密刻意設計成保留加法和乘法的結構，對密文做加或乘，解密後就等於對明文做加或乘。代價是每次運算都會累積雜訊，乘法尤其多，所以能做的乘法次數有限。這也是我們選邏輯斯迴歸、用三次多項式近似 sigmoid 的原因：計算步驟少，剛好在額度內。
-->

---

# Q2　邏輯斯迴歸和 sigmoid 近似代表什麼意義？

<div class="bq2">
  <div class="bq2-txt">
    <div class="bq-row"><span class="tag">邏輯斯迴歸</span><p>8 項健檢數值各乘上權重再相加，得到<b>風險分數 z</b>。權重代表這項因子讓罹病勝算升高或降低多少，例如年齡、收縮壓越高，分數越高</p></div>
    <div class="bq-row"><span class="tag">sigmoid</span><p>把任意大小的分數<b>壓成 0～1 的機率</b>：分數越高，機率越接近 1</p></div>
    <div class="bq-row"><span class="tag ok">三次多項式</span><p>密文算不了 sigmoid 裡的指數，改用：<code>0.5 + 0.197z − 0.004z³</code>在實際分數範圍內兩條線幾乎重疊，<b>AUC 0.7371 → 0.7369</b></p></div>
  </div>
  <div class="bq2-fig">
  <svg class="sigfig" viewBox="0 0 360 200">
    <rect x="83.3" y="6" width="213.3" height="160" class="band"/>
    <line x1="30" y1="156.7" x2="350" y2="156.7" class="ax"/><line x1="30" y1="23.3" x2="350" y2="23.3" class="ax dash"/>
    <text x="190.0" y="188" class="lb" text-anchor="middle">風險分數 z（0 為中間）</text>
    <text x="87.3" y="20" class="lb band-t">99% 的人分數落在這裡</text>
    <text x="24" y="160.7" class="lb" text-anchor="end">0</text><text x="24" y="27.3" class="lb" text-anchor="end">1</text>
    <polyline points="30.0,156.3 32.7,156.3 35.3,156.3 38.0,156.2 40.7,156.2 43.3,156.1 46.0,156.1 48.7,156.0 51.3,155.9 54.0,155.9 56.7,155.8 59.3,155.7 62.0,155.6 64.7,155.5 67.3,155.3 70.0,155.2 72.7,155.0 75.3,154.9 78.0,154.7 80.7,154.5 83.3,154.3 86.0,154.0 88.7,153.7 91.3,153.4 94.0,153.1 96.7,152.8 99.3,152.4 102.0,151.9 104.7,151.4 107.3,150.9 110.0,150.3 112.7,149.7 115.3,149.0 118.0,148.3 120.7,147.4 123.3,146.6 126.0,145.6 128.7,144.5 131.3,143.4 134.0,142.1 136.7,140.8 139.3,139.3 142.0,137.8 144.7,136.1 147.3,134.3 150.0,132.3 152.7,130.3 155.3,128.1 158.0,125.8 160.7,123.4 163.3,120.8 166.0,118.1 168.7,115.3 171.3,112.4 174.0,109.4 176.7,106.3 179.3,103.2 182.0,99.9 184.7,96.6 187.3,93.3 190.0,90.0 192.7,86.7 195.3,83.4 198.0,80.1 200.7,76.8 203.3,73.7 206.0,70.6 208.7,67.6 211.3,64.7 214.0,61.9 216.7,59.2 219.3,56.6 222.0,54.2 224.7,51.9 227.3,49.7 230.0,47.7 232.7,45.7 235.3,43.9 238.0,42.2 240.7,40.7 243.3,39.2 246.0,37.9 248.7,36.6 251.3,35.5 254.0,34.4 256.7,33.4 259.3,32.6 262.0,31.7 264.7,31.0 267.3,30.3 270.0,29.7 272.7,29.1 275.3,28.6 278.0,28.1 280.7,27.6 283.3,27.2 286.0,26.9 288.7,26.6 291.3,26.3 294.0,26.0 296.7,25.7 299.3,25.5 302.0,25.3 304.7,25.1 307.3,25.0 310.0,24.8 312.7,24.7 315.3,24.5 318.0,24.4 320.7,24.3 323.3,24.2 326.0,24.1 328.7,24.1 331.3,24.0 334.0,23.9 336.7,23.9 339.3,23.8 342.0,23.8 344.7,23.7 347.3,23.7 350.0,23.7" class="sig"/>
    <polyline points="30.0,132.4 32.7,135.4 35.3,138.3 38.0,141.0 40.7,143.4 43.3,145.7 46.0,147.9 48.7,149.8 51.3,151.6 54.0,153.2 56.7,154.7 59.3,156.0 62.0,157.1 64.7,158.1 67.3,158.9 70.0,159.6 72.7,160.1 75.3,160.5 78.0,160.8 80.7,160.9 83.3,160.9 86.0,160.8 88.7,160.5 91.3,160.2 94.0,159.7 96.7,159.1 99.3,158.3 102.0,157.5 104.7,156.6 107.3,155.5 110.0,154.4 112.7,153.2 115.3,151.8 118.0,150.4 120.7,148.9 123.3,147.3 126.0,145.7 128.7,143.9 131.3,142.1 134.0,140.2 136.7,138.3 139.3,136.2 142.0,134.2 144.7,132.0 147.3,129.8 150.0,127.6 152.7,125.3 155.3,123.0 158.0,120.6 160.7,118.2 163.3,115.7 166.0,113.3 168.7,110.7 171.3,108.2 174.0,105.6 176.7,103.1 179.3,100.5 182.0,97.9 184.7,95.2 187.3,92.6 190.0,90.0 192.7,87.4 195.3,84.8 198.0,82.1 200.7,79.5 203.3,76.9 206.0,74.4 208.7,71.8 211.3,69.3 214.0,66.7 216.7,64.3 219.3,61.8 222.0,59.4 224.7,57.0 227.3,54.7 230.0,52.4 232.7,50.2 235.3,48.0 238.0,45.8 240.7,43.8 243.3,41.7 246.0,39.8 248.7,37.9 251.3,36.1 254.0,34.3 256.7,32.7 259.3,31.1 262.0,29.6 264.7,28.2 267.3,26.8 270.0,25.6 272.7,24.5 275.3,23.4 278.0,22.5 280.7,21.7 283.3,20.9 286.0,20.3 288.7,19.8 291.3,19.5 294.0,19.2 296.7,19.1 299.3,19.1 302.0,19.2 304.7,19.5 307.3,19.9 310.0,20.4 312.7,21.1 315.3,21.9 318.0,22.9 320.7,24.0 323.3,25.3 326.0,26.8 328.7,28.4 331.3,30.2 334.0,32.1 336.7,34.3 339.3,36.6 342.0,39.0 344.7,41.7 347.3,44.6 350.0,47.6" class="pol"/>
  </svg>
    <p class="leg"><i class="s"></i>sigmoid（原本）　<i class="p"></i>三次多項式（密文用）</p>
  </div>
</div>

<!--
邏輯斯迴歸就是把 8 項健檢數值各乘上一個權重再加起來，得到一個風險分數。權重的意義是：這項因子每增加一單位，罹病的勝算會升高或降低多少；在我們的模型裡，年齡、收縮壓、吸菸量的權重都是正的。sigmoid 函數再把這個分數壓到 0 到 1 之間，變成機率。
問題是 sigmoid 裡有指數運算，密文只能做加法和乘法，所以我們用三次多項式 0.5 + 0.197z − 0.004z³ 來代替。測試集 761 人的分數有 99% 落在 −4 到 4 之間，在這個範圍內兩條曲線幾乎重疊，平均只差約 2 個百分點；超出範圍的少數人，結果截斷在 0 到 1 之間。所以風險的排序幾乎不變，加密前後 AUC 從 0.7371 變成 0.7369。
-->

---

# Q3　雲端到底怎麼在密文上算邏輯斯迴歸？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>先算加權總和，再套近似的 sigmoid，<b>全程只用加法和乘法</b>，所以密文上算得出來</p></div>
  <div class="bq-row"><span class="tag">醫院端</span><p>8 項數值標準化後用 CKKS 加密；批次時一個密文向量裝 <b>2,048 位病人</b>，同一個運算一次算完</p></div>
  <div class="bq-row"><span class="tag">雲端</span><p>① <code>z = Σ wᵢ·xᵢ + b</code>（明文權重 × 密文資料再相加）② <code>y ≈ 0.5 + 0.197z − 0.004z³</code>（z³ 用密文乘密文算兩次）</p></div>
  <div class="bq-row"><span class="tag">金鑰</span><p>雲端只有公開的 context（公鑰、relin key、galois key），<b>沒有私鑰、從不呼叫 decrypt</b>；結果送回醫院用私鑰解開</p></div>
</div>

<!--
一句話：先算加權總和，再套近似的 sigmoid，全程只用加法和乘法，所以密文上算得出來。醫院端先把 8 項數值標準化，再用 CKKS 加密。批次時每個特徵是一個密文向量，一個向量一次裝 2,048 位病人，同一個運算同時算完 2,048 人。雲端拿到密文後做兩步：第一，z 等於權重乘資料再加總，權重是明文、資料是密文，明文乘密文再相加；第二，y 約等於 0.5 加 0.197z 減 0.004z 的三次方，z 的三次方用密文乘密文算兩次。結果還是密文，送回醫院用私鑰解開。雲端只有公開的 context（公鑰、relin key、galois key），沒有私鑰，從頭到尾不呼叫 decrypt。
-->

---
class: bq-long
---

# Q4　sigmoid 有 e 的次方，加密後怎麼算？為什麼用三階？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>同態加密只能加和乘，算不了 e 的次方，所以用<b>三階多項式</b>近似 sigmoid</p></div>
  <div class="bq-row"><span class="tag">出處</span><p>係數來自 Chen et al. 2018，在 z 介於 −5 到 5 之間用 minimax 方法求得</p></div>
  <div class="bq-row"><span class="tag">為什麼三階</span><p>階數越高越準，但每多乘一次就用掉一層乘法深度，參數要更大、算得更慢</p></div>
  <div class="bq-row"><span class="tag">深度剛好</span><p>加權總和、z²、z³、乘係數各 1 層，共 <b>4 層</b>，對應參數 (60, 40, 40, 40, 40, 60) 中間的 <b>4 個 40 位元模數</b></p></div>
</div>

<!--
一句話：同態加密只能加和乘，算不了 e 的次方，所以用三階多項式近似 sigmoid。係數來自 Chen et al. 2018，在 z 介於負 5 到 5 用 minimax 方法求得。階數越高越準，但每多乘一次就消耗一層乘法深度，參數要更大、更慢。三階剛好：加權總和 1 層、z 平方和 z 三次方各 1 層、乘係數 1 層，共 4 層，對應參數裡中間 4 個 40 位元的模數。
-->

---

# Q5　近似會不會不準？輸入很極端時怎麼辦？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>加密前後 AUC <b>0.7371 → 0.7369</b>，平均誤差 <b>8.07×10⁻⁷</b></p></div>
  <div class="bq-row"><span class="tag">CKKS 雜訊</span><p>很小：761 筆中最大只有 1.91×10⁻⁶</p></div>
  <div class="bq-row"><span class="tag">多項式誤差</span><p>比較大的來源：四級分級有 93 筆差一級（88 升、5 降），<b>沒有跨兩級</b></p></div>
  <div class="bq-row"><span class="tag">極端值</span><p>|z| 很大時多項式會往反方向跑（z = 7.85 時只剩 0.11），所以 <b>|z| > 4 只顯示「低於 5%」或「高於 95%」</b>，並註明超出精確範圍（TC-F33、TC-F37 有測）</p></div>
</div>

<!--
一句話：加密前後 AUC 0.7371 變 0.7369，平均誤差 8.07 乘 10 的負 7 次方；z 的絕對值大於 4 時系統不顯示數字，只顯示低於 5% 或高於 95%。誤差分兩種：CKKS 本身的雜訊很小，761 筆最大 1.91 乘 10 的負 6 次方；比較大的是多項式和真 sigmoid 的差，四級分級有 93 筆差一級（88 升、5 降），沒有跨兩級的。三階多項式在 z 很大時會往反方向跑，例如 z 等於 7.85 時近似值掉到 0.11，所以 z 絕對值大於 4 一律依正負判高或低風險，並加註超出加密近似的精確範圍，TC-F33、TC-F37 有測。
-->

---
class: bq-long
---

# Q6　為什麼用邏輯斯迴歸，不用深度學習或 XGBoost？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>一次加權總和加一個多項式，<b>乘法深度最淺</b>，加密後算得快；權重看得懂，說得出是哪些因子讓風險變高</p></div>
  <div class="bq-row"><span class="tag">神經網路</span><p>很多層非線性運算，每層都要近似、深度疊上去，參數和時間都會暴增</p></div>
  <div class="bq-row"><span class="tag">XGBoost</span><p>決策樹要做大小比較，在 CKKS 上很難做</p></div>
  <div class="bq-row"><span class="tag">實證</span><p>臨床風險模型（如 Framingham）也常用這種形式；加入糖尿病等 4 項病史，CV AUC 0.7331 → 0.7330，<b>沒有變好</b></p></div>
</div>

<!--
一句話：邏輯斯迴歸只要一次加權總和加一個多項式，乘法深度最淺，加密後還算得快；而且權重看得懂，能告訴醫生是哪些因子讓風險變高。神經網路要很多層非線性運算，每層都要近似、深度疊上去，參數和時間都會暴增；決策樹要做大小比較，在 CKKS 上很難做。邏輯斯迴歸也是 Framingham 這類臨床風險模型常用的形式。我們加了糖尿病等 4 項病史也沒有變好，CV AUC 0.7331 變 0.7330，特徵再多只是增加加密運算量。
-->

---

# Q7　雲端看得到什麼？模型權重保密嗎？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>雲端只看得到<b>密文和資料量</b>，看不到任何人的數值和結果</p></div>
  <div class="bq-row"><span class="tag">資料量</span><p>看得出送來幾個密文向量，大概知道這批有多少人，但不知道是誰、數值多少</p></div>
  <div class="bq-row"><span class="tag">權重</span><p>不是秘密：用公開資料訓練，雲端和醫院端都有，醫院端也因此能算出影響因子。我們保護的是<b>病人資料，不是模型</b></p></div>
  <div class="bq-row"><span class="tag">若要保密</span><p>換成業者不公開的模型時，影響因子要改由雲端提供，還要防大量查詢反推權重（模型萃取攻擊），在本研究範圍外</p></div>
</div>

<!--
一句話：雲端只看得到密文和資料量，看不到任何人的數值和結果。模型權重不是秘密：用公開資料訓練，雲端和醫院端都有，醫院端也因此能算出影響因子。我們保護的是病人資料，不是模型，模型保密在研究範圍外。如果未來換成雲端業者不願公開的模型，醫院端就拿不到權重，影響因子得改由雲端提供，還要防有人用大量查詢反推權重，也就是模型萃取攻擊。雲端看得出送來幾個密文向量，所以大概知道這批有多少人，但看不到是誰、數值多少。
-->

---

# Q8　分成四級是在哪裡做的？為什麼不在雲端做？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>在<b>醫院端解密之後</b>做</p></div>
  <div class="bq-row"><span class="tag">原因</span><p>CKKS 不擅長「大於、小於」的比較，而且分級本來就不需要交給雲端</p></div>
  <div class="bq-row"><span class="tag">雲端</span><p>只算出<b>加密的機率</b></p></div>
  <div class="bq-row"><span class="tag">醫院端</span><p>比較門檻、分四級、算影響因子、產生健康建議，都用明文在醫院端做，<b>這些都不會離開醫院</b></p></div>
</div>

<!--
一句話：在醫院端解密之後做。CKKS 不擅長做大於、小於的比較，而且分級不需要交給雲端。雲端只算出加密的機率。比較門檻、分四級、算影響因子、產生健康建議都在醫院端用明文做，這些也都不會離開醫院。
-->

---

# Q9　CKKS 真的安全嗎？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>參數 N = 16384、模數總長 280 位元，在同態加密標準的 <b>128 位元安全等級</b>內</p></div>
  <div class="bq-row"><span class="tag">已知風險</span><p>CKKS 是近似加密，文獻指出把解密結果交給攻擊者，可能洩漏金鑰資訊（IND-CPA-D）</p></div>
  <div class="bq-row"><span class="tag">我們的設計</span><p>醫院解密後，<b>結果留在醫院，不回傳雲端</b></p></div>
</div>

<!--
一句話：參數 N 等於 16384、模數總長 280 位元，在同態加密標準的 128 位元安全等級內。CKKS 是近似加密，文獻指出把解密結果交給攻擊者可能洩漏金鑰資訊，也就是 IND-CPA-D。我們的設計是醫院解密後結果留在醫院，不回傳雲端。
-->

---

# Q10　AUC 是什麼？0.74 不是很高吧？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>對，0.74 屬於中等，我們<b>不用它說模型多準</b></p></div>
  <div class="bq-row"><span class="tag">AUC 是</span><p>隨機抽一位發病者和一位沒發病的人，模型把發病者排得比較高的機率；0.5 等於亂猜，1 是完全分得開</p></div>
  <div class="bq-row"><span class="tag">用途一</span><p>證明<b>加密前後不變</b>：0.7371 → 0.7369</p></div>
  <div class="bq-row"><span class="tag">用途二</span><p>證明為了能加密而選的簡單模型，和 Framingham 臨床公式在同一批人上<b>同一水準</b>：0.740 對 0.731</p></div>
</div>

<!--
一句話：對，0.74 屬於中等，我們不用它說模型多準。它用來證明兩件事：加密前後不變，0.7371 變 0.7369；以及為了能加密而選的簡單模型，和 Framingham 臨床公式在同一批人上同一水準，0.740 對 0.731。AUC 是隨機抽一個發病者和一個沒發病的人，模型把發病者排在比較高風險的機率；0.5 等於亂猜，1 是完全分得開。為什麼只能用簡單模型：全同態加密只能做加法和乘法，所以選邏輯斯迴歸。這就是要跟臨床公式比的原因：確認這個妥協沒有讓準確度吃虧。
-->

---
class: bq-long
---

# Q11　你們比較的 Framingham 臨床公式是什麼？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>D'Agostino 2008 年發表在 <i>Circulation</i> 的一般心血管風險公式：年齡、BMI、收縮壓、是否服降壓藥、吸菸、糖尿病，算 10 年心血管疾病風險，男女各一套係數</p></div>
  <div class="bq-row"><span class="tag">算法</span><p><code>風險 = 1 − S₀^exp(Σβx − 平均)</code>年齡、BMI、血壓取對數；S₀ 男 0.884、女 0.948</p></div>
  <div class="bq-row"><span class="tag">版本</span><p>用不需抽血的 BMI 版。王大明：公式 42.3%、本系統 41.73%，但預測的病不同，<b>不能直接比數字</b></p></div>
  <div class="bq-row"><span class="tag">比較方式</span><p>同一批 748 人比 AUC：<b>0.740 對 0.731</b>；挑風險最高的 74 人，本系統 30 位、公式 28 位</p></div>
</div>

<!--
一句話：D'Agostino 2008 年發表在 Circulation 的一般心血管風險公式，用年齡、BMI、收縮壓、是否服降壓藥、吸菸、糖尿病算 10 年心血管疾病風險，男女各一套係數。算法：把各項（年齡、BMI、血壓取對數）乘權重加總，減掉族群平均，再代入基線存活率 S0（男 0.884、女 0.948）：風險等於 1 減 S0 的 exp(Σβx 減平均) 次方。有服降壓藥的人血壓用另一個係數。我們用不需抽血的 BMI 版本。王大明代進去是 42.3%，我們系統 41.73%，但兩者預測的病不同，不能直接比數字。比較方式：在兩者都能算的同一批 748 人上比 AUC，0.740 對 0.731，公式需要的欄位有缺值的先去掉；同樣挑風險最高的 74 人，我們挑到 30 位、公式 28 位。用處：證明為了能加密而選的簡單模型，準確度沒有輸給臨床公式。
-->

---

# Q12　你們預測的是哪一種心臟病？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p><b>十年內冠心病（CHD）</b>，不是包含中風、心衰竭的整體心血管疾病</p></div>
  <div class="bq-row"><span class="tag">四個級別</span><p>是<b>相對分級</b>，各級實際發病率 6.7%、15.0%、27.8%、38.2%</p></div>
  <div class="bq-row"><span class="tag">注意</span><p>不等於 ACC/AHA 或國健署的臨床分類</p></div>
</div>

<!--
一句話：十年內冠心病，CHD，不是包含中風、心衰竭的整體心血管疾病。四個級別是相對分級，各級實際發病率 6.7%、15.0%、27.8%、38.2%，不等於 ACC/AHA 或國健署的臨床分類。
-->

---
class: bq-long
---

# Q13　資料都加密了，為什麼還需要 HMAC？它保護的是哪一段？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>加密只讓人看不懂，<b>不代表不能換</b></p></div>
  <div class="bq-row"><span class="tag">為什麼</span><p>結果封包附有公開金鑰，拿到檔案的人能自己加密一份假報表換進去，解密照樣成功；<b>HMAC 金鑰只在醫院端</b>，沒有它做不出正確的驗證碼</p></div>
  <div class="bq-row"><span class="tag">保護範圍</span><p>加密後的結果封包，從產生到解密之間這一段，也就是保存或交付途中</p></div>
  <div class="bq-row"><span class="tag">實測</span><p>2,000 次單字元竄改，<b>全部攔截</b></p></div>
</div>

<!--
一句話：加密只讓人看不懂，不代表不能換。結果封包裡附有公開金鑰，拿到檔案的人都能自己加密一份假報表換進去，解密照樣成功；HMAC 金鑰只在醫院端，沒有它做不出正確的驗證碼。保護的是加密後的結果封包從產生到解密之間這一段，也就是保存或交付途中。實測 2,000 次單字元竄改，全部攔截。
-->

---
class: bq-long
---

# Q14　準確度跟公開公式差不多，為什麼要傳到雲端？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>對，用這個公開的簡單模型，醫院自己就算得出來。這次是<b>概念驗證</b></p></div>
  <div class="bq-row"><span class="tag">證明了</span><p>「加密、防掉包、可追溯」這套流程可行，而且<b>準確度沒有退步</b></p></div>
  <div class="bq-row"><span class="tag">真正情境</span><p>模型在雲端業者手上（不願公開，或醫院沒有運算資源），醫院又不能把病人資料交出去；換成業者的模型，<b>保護流程不用改</b></p></div>
  <div class="bq-row"><span class="tag">範圍</span><p>模型用公開資料在明文上訓練；加密的是推論，不在密文上訓練</p></div>
</div>

<!--
一句話：對，用這個公開的簡單模型，醫院自己就算得出來。這次是概念驗證：證明加密、防掉包、可追溯這套流程可行，而且不會讓準確度退步；換成雲端業者自己的模型，保護流程不用改。真正需要這套流程的情境，是模型在雲端業者手上（不願公開或醫院沒有運算資源），醫院又不能把病人資料交出去。模型是我們用公開資料在明文上訓練的；加密的是推論，不做密文上的訓練，也不要說成跨院訓練。
-->

---
class: bq-long
---

# Q15　高風險門檻為什麼是 50%？臨床上 20% 就算高了

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>50%、30%、15% 是我們設定的<b>相對分級基準</b>，不是臨床治療門檻</p></div>
  <div class="bq-row"><span class="tag">原因</span><p>我們預測的是冠心病，臨床指引用的是另一套結果定義，數字不能直接對照</p></div>
  <div class="bq-row"><span class="tag">驗證</span><p>每一級都用實際發病率驗證，結果旁邊直接顯示同等級的實際發病率，並註明不等於臨床指引的分類</p></div>
  <div class="bq-row"><span class="tag">用途</span><p>用來排序和提醒，<b>不用來決定要不要用藥</b>；對齊國健署／ACC/AHA 分類是下一步</p></div>
</div>

<!--
一句話：50%、30%、15% 是我們設定的相對分級基準，不是臨床治療門檻；我們預測的是冠心病，臨床指引用的是另一套結果定義，數字不能直接對照。我們做的是：每一級都用實際發病率驗證，結果旁邊也直接顯示同等級的實際發病率；投影片寫明為相對分級，不等於臨床指引的風險分類。系統的用途是排序和提醒，不用來決定要不要用藥。對齊國健署、ACC/AHA 分類是下一步。
-->

---
class: bq-long
---

# Q16　HDL、LDL 是最重要的血脂指標，為什麼不放進模型？

<div class="bq bq-n">
  <div class="bq-row"><span class="tag ok">一句話</span><p>訓練用的 Framingham 公開資料集<b>沒有 HDL、LDL 欄位</b>，只有總膽固醇，沒有資料就訓練不了</p></div>
  <div class="bq-row"><span class="tag">現況</span><p>HDL、LDL 只用在健康建議，投影片也註明「不進模型」</p></div>
  <div class="bq-row"><span class="tag">下一步</span><p>用有血脂細項的台灣資料重新訓練；多兩個特徵只是加權總和多兩項，<b>加密運算幾乎不受影響</b></p></div>
</div>

<!--
一句話：因為訓練用的 Framingham 公開資料集沒有 HDL、LDL 欄位，只有總膽固醇，沒有資料就訓練不了。所以 HDL、LDL 只用在健康建議，投影片也註明不進模型。用有血脂細項的台灣資料重新訓練，是下一步的一部分；加兩個特徵只是加權總和多兩項，加密運算幾乎不受影響。
-->
