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
  <p class="sub">資料全程維持加密，雲端也能算出心臟病風險</p>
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
各位老師好，我們的專題是「全同態加密心臟病風險預測系統」：資料全程維持加密，雲端也能算出心臟病風險。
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
    <h3>雲端無法讀取</h3>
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
我們的系統同時做到三件事：【點】雲端無法讀取資料、【點】資料遭竄改可以偵測、【點】出事時可以追溯操作者。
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
  <div v-click class="rdh-row"><span class="lbl">寫入紀錄 <span class="bits" :class="{ go: $clicks >= 1, static: $slidev.nav.isPrintMode }"><b style="--d: 1.4s">1</b><b style="--d: 2.4s">0</b><b style="--d: 3.4s">1</b><b style="--d: 4.4s">1</b></span></span><code class="chars embed" :class="{ go: $clicks >= 1, static: $slidev.nav.isPrintMode }"><i>q</i><i class="e w1" data-bit="1" style="--d: 1.4s"><s>A</s><u>B</u></i><i>z</i><i class="e mk" style="--d: 0.6s"><s>B</s><u>·</u></i><i>k</i><i class="e w0" data-bit="0" style="--d: 2.4s"><s>A</s><u>A</u></i><i>r</i><i class="e w1" data-bit="1" style="--d: 3.4s"><s>A</s><u>B</u></i><i>7</i><i class="e w1" data-bit="1" style="--d: 4.4s"><s>A</s><u>B</u></i><i>m</i></code></div>
  <div v-click class="rdh-row"><span class="lbl">取出後還原</span><code class="chars flip" :class="{ go: $clicks >= 2 }"><i>q</i><i class="a">A</i><i>z</i><i class="b">B</i><i>k</i><i class="a">A</i><i>r</i><i class="a">A</i><i>7</i><i class="a">A</i><i>m</i></code><span class="ok">與原始密文完全相同</span></div>
</div>

<div class="rdh-key">
  <p>事先約定 <code>A</code> 代表 0、<code>B</code> 代表 1，依序寫在 A 的位置；原本的 B 先做記號，避免混淆。</p>
  <p v-click>藏進去的是：時間、醫院、裝置、操作人員。換到新檔案也取得出來，放在檔頭的紀錄則會遺失。</p>
</div>

<!--
操作紀錄怎麼藏進密文？加密後的資料是一長串字母。【點】我們約定 A 代表 0、B 代表 1。先把原本就是 B 的位置做記號，取出時才分得清楚；接著把紀錄 1、0、1、1 一位一位寫進 A 的位置：1 就改成 B，0 就維持 A。
【點】取出時照約定反著做，密文一字不差地還原。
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

# 未來展望

<div class="lim" style="margin-top: 2.6rem; gap: 1.1rem">
  <div class="lim-row"><span>醫院端和雲端，現在在同一台電腦上模擬<small>還沒在真正分開的電腦上測過</small></span><i>→</i><b>分開部署到不同電腦<small>測試多家醫院同時連線</small></b></div>
  <div v-click class="lim-row"><span>舊封包原封不動再送一次，系統照收（時間戳記目前只用於稽核）</span><i>→</i><b>收件時檢查時間戳記，過期或重複就拒收</b></div>
  <div v-click class="lim-row"><span>用的是美國資料，缺好壞膽固醇（HDL、LDL）<small>高中低風險是照這群人裡的排名分，不是醫學標準</small></span><i>→</i><b>用台灣資料再驗證一次<small>分級對齊國健署與 ACC/AHA 的醫學標準</small></b></div>
</div>

<!--
研究前提：雲端為半誠實（照規矩算但可能偷看），模型權重公開，加密保護病人資料與結果。
最後談未來展望，有三件事要做。第一，現在醫院端和雲端是在同一台電腦上模擬，下一步要分開部署到不同電腦，測試多家醫院同時連線。【點】第二，時間戳記其實已經藏在密文裡，目前用在事後稽核追蹤；但收件時還不檢查時效，舊封包原封不動再送一次仍會被接受。重放不會洩漏資料、也改不了結果，但可能讓過期資料被當成新的，例如舊的高血壓紀錄蓋掉新的。下一步就是收件時也拿時間戳記來驗證，過期或重複就拒收。【點】第三，我們用的是美國資料，缺好壞膽固醇，高中低風險也只是照排名分；之後要用台灣資料再驗證，分級對齊國健署與 ACC/AHA 的醫學標準。
-->

---

# 系統實際操作

<DemoVideo src="/demo.mp4" poster="/demo-poster.jpg" :active="$slidev.nav.currentPage === 11" :print="$slidev.nav.isPrintMode" />

<p class="demo-cap">單筆預測　→　批次加密　→　下載密文　→　解密與驗證　→　模擬竄改</p>

<!--
最後用一分多鐘的影片，實際操作一次整個系統。（影片自動播放，播完再換下一頁）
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
