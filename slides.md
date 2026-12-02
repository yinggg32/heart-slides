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
  <div class="cv-meta"><span>國立高雄師範大學　軟體工程與管理學系　專題發表</span><span class="cv-taai"><svg viewBox="0 0 32 32"><path d="M16 28s-11-6.6-11-15a6 6 0 0 1 11-3.3A6 6 0 0 1 27 13c0 8.4-11 15-11 15z"/></svg>論文已發表於 TAAI 2026</span></div>
  <h1>全同態加密心臟病風險預測系統</h1>
  <p class="sub">資料不打開，雲端也能算出心臟病風險</p>
  <p class="who">沈奕昕、葉采瑩、戴婕伊　｜　指導教授　李哲瑋 副教授</p>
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
各位老師好，我們的專題是「全同態加密心臟病風險預測系統」：資料不打開，雲端也能算出心臟病風險。
-->

---

# 健檢資料交給雲端計算，會遇到三個問題

<div class="scene" :class="{ play: $slidev.nav.currentPage === 2 && !$slidev.nav.isPrintMode }">
  <div class="record">
    <div class="rec-title">健檢紀錄</div>
    <div class="rec-row"><span>年齡</span><b>63</b></div>
    <div class="rec-row"><span>收縮壓</span><b>145</b></div>
    <div class="rec-row"><span>血糖</span><b>92</b></div>
    <div class="rec-row"><span>每日吸菸</span><b>15 根</b></div>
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
醫院想把健檢資料交給雲端算心臟病風險，會遇到三個問題。
【點】第一，傳輸加密只保護路上，到了雲端要計算，資料還是得打開。
【點】第二，結果檔在保存或交付途中被改了，沒人知道。
【點】第三，出事的時候，查不到是誰操作的。
-->

---

# 我們的系統同時做到三件事

<div class="three">
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg>
    <h3>雲端看不到</h3>
    <p>資料保持加密也能計算</p>
    <span class="tech">CKKS 全同態加密</span>
  </div>
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6l8-3z"/><path d="M8.5 12l2.5 2.5 4.5-5"/></svg>
    <h3>被改得出來</h3>
    <p>差一個字元就拒絕解密</p>
    <span class="tech">HMAC-SHA256 驗證碼</span>
  </div>
  <div v-click class="pillar">
    <svg viewBox="0 0 24 24"><path d="M5 4h10l4 4v12H5z"/><path d="M9 12h6M9 16h4"/></svg>
    <h3>查得到是誰</h3>
    <p>操作紀錄藏進密文，取出後完全還原</p>
    <span class="tech">密文域可逆資訊隱藏</span>
  </div>
</div>

<!--
我們的系統同時做到三件事：【點】雲端看不到、【點】被改得出來、【點】查得到是誰。
-->

---

# 雲端在上鎖的狀態下算出風險

<div class="pipe" :class="{ flowing: $slidev.nav.currentPage === 4 && $clicks >= 2 }">
  <div class="zone hosp"><span class="zone-name">醫院端</span>
    <div class="node plain">8 項健檢數值</div>
    <div v-click="1" class="node lock">標準化後加密</div>
  </div>
  <div v-click="2" class="zone cloudz"><span class="zone-name">雲端</span>
    <div class="node enc">密文計算<br/><small>羅吉斯迴歸 + 三階 sigmoid 近似</small></div>
    <div class="node enc dim">只有公開金鑰<br/><small>打不開資料</small></div>
  </div>
  <div class="zone hosp"><span class="zone-name">醫院端</span>
    <div v-click="3" class="node lock">私鑰解密</div>
    <div v-click="4" class="node plain">分成四級<br/><small>附健康建議與主要影響因子</small></div>
  </div>
</div>

<div v-click="4" class="levels">
  <div><span>低</span><b>6.7%</b></div>
  <div><span>中低</span><b>15.0%</b></div>
  <div><span>中高</span><b>27.8%</b></div>
  <div><span>高</span><b>38.2%</b></div>
  <p>各級在 Framingham 資料中十年內的實際發病率</p>
</div>

<!--
流程是這樣：醫院端把 8 項健檢數值【點】標準化後加密，【點】送到雲端。
雲端只有公開金鑰，在密文上直接算出風險分數，打不開資料。
【點】結果送回醫院，用私鑰解開，【點】再分成四個風險等級。級別越高，真的發病的比例越高，從 6.7% 升到 38.2%。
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
  </div>
  <div class="rcard">
    <div class="r-row">
      <span class="r-lbl">風險機率</span>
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
        <p class="r-txt">5 項風險因子（年齡、男性、吸菸、BMI、血壓）把高風險門檻往下調，所以判為高風險</p>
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
      </div>
    </div>
    <div v-click="4" class="r-row">
      <span class="r-lbl">健康建議</span>
      <p class="r-txt">建議就醫做心臟評估，並列出健檢異常（高血壓、吸菸、HDL 偏低、LDL 偏高等）與對應目標<br/><small>⚠ 本結果僅供風險參考，不能取代醫師診斷</small></p>
    </div>
  </div>
</div>

<!--
實際用起來是這樣。以一位 63 歲、吸菸、血壓偏高的男性為例，系統算出的機率是 41.7%。
【點】他有五項風險因子，高風險門檻從 50% 降到 28%，所以判為高風險。
【點】系統同時告訴他：同等級的人十年內約 38% 真的發病；
【點】推高他風險的主要是年齡、性別和血壓；
【點】再列出健檢異常項目與建議，最後提醒這只是風險參考。
-->

---

# 操作紀錄藏進密文，取出後一字不差

<div class="rdh">
  <div class="rdh-row"><span class="lbl">加密後的資料</span><code class="chars"><i>q</i><i class="a">A</i><i>z</i><i class="b">B</i><i>k</i><i class="a">A</i><i>r</i><i class="a">A</i><i>7</i><i class="a">A</i><i>m</i></code></div>
  <div v-click class="rdh-row"><span class="lbl">寫入紀錄 1 0 1 1</span><code class="chars flip" :class="{ go: $clicks >= 1 }"><i>q</i><i class="w1">B</i><i>z</i><i class="mk">·</i><i>k</i><i class="w0">A</i><i>r</i><i class="w1">B</i><i>7</i><i class="w1">B</i><i>m</i></code></div>
  <div v-click class="rdh-row"><span class="lbl">取出後還原</span><code class="chars flip" :class="{ go: $clicks >= 2 }"><i>q</i><i class="a">A</i><i>z</i><i class="b">B</i><i>k</i><i class="a">A</i><i>r</i><i class="a">A</i><i>7</i><i class="a">A</i><i>m</i></code><span class="ok">與原始密文完全相同</span></div>
</div>

<div class="rdh-key">
  <p>事先約定 <code>A</code> 代表 0、<code>B</code> 代表 1，依序寫在 A 的位置；原本的 B 先做記號，避免混淆。</p>
  <p v-click>藏進去的是：時間、醫院、裝置、操作人員。換到新檔案也取得出來，放在檔頭的紀錄則會遺失。</p>
</div>

<!--
操作紀錄怎麼藏進密文？加密後的資料是一長串字母。【點】我們約定 A 代表 0、B 代表 1，把紀錄依序寫在 A 的位置上，原本的 B 先做記號。
【點】取出時照約定反著做，密文就一字不差地還原。
【點】藏進去的是誰、在哪台設備、什麼時候操作的，而且密文搬到新檔案也取得出來。
-->

---

# 改一個字元，就拒絕解密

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
資料被動過，我們看得出來。【點】只要改一個字元，【點】重新算出的驗證碼就對不上，【點】系統直接拒絕解密，不產生任何報表。
我們實測 2,000 次單字元竄改，全部攔截。
-->

---

# 只能追蹤 76 人時，系統挑出的病人多一倍以上

<div class="pick">
  <div class="pick-row">
    <span class="who">隨機挑 76 人</span>
    <div class="dots"><i v-for="n in 76" :key="n" :class="{ on: n <= 13 }"></i></div>
    <b>13 位</b>
  </div>
  <div v-click class="pick-row">
    <span class="who">系統挑風險最高的 76 人</span>
    <div class="dots lightup"><i v-for="n in 76" :key="n" :class="{ on: n <= 31 && $clicks >= 1 }" :style="{ transitionDelay: (n <= 31 ? n * 28 : 0) + 'ms' }"></i></div>
    <b class="hi"><CountUp :to="31" suffix=" 位" :duration="900" :play="$slidev.nav.currentPage === 8 && $clicks >= 1" /></b>
  </div>
  <p class="pick-note">每個點代表一人，紅點為十年內真的發病者（測試集 761 人）</p>
</div>

<div v-click class="compare">
  <div><span>本系統 AUC</span><b>0.740</b></div>
  <div><span>臨床 Framingham 風險公式</span><b>0.731</b></div>
  <p>同一批 748 人比較，差異不顯著。發病者只佔 17.7%，另看 <span style="white-space:nowrap">PR-AUC：0.378</span>，約為隨機的 2.1 倍</p>
</div>

<!--
大家一定會問：準不準？
如果醫院只能追蹤 76 個人，隨機挑只會挑到 13 位未來會發病的人；【點】用我們的系統挑風險最高的 76 人，可以挑到 31 位，是兩倍以上。
【點】在同一批資料上，我們的模型跟醫生實際在用的 Framingham 風險公式同一個水準；因為發病的人只佔不到兩成，我們也看了專門針對少數陽性的 PR-AUC，是隨機挑選的兩倍多。
-->

---

# 驗證結果

<table class="lab">
  <thead><tr><th>檢驗項目</th><th>結果</th><th>標準</th><th></th></tr></thead>
  <tbody>
    <tr v-click><td>竄改攔截率</td><td><b>100%</b>　2,000 / 2,000</td><td>100%</td><td class="stamp">✓</td></tr>
    <tr v-click><td>稽核紀錄還原</td><td><b>100%</b>　SHA-256 完全一致</td><td>100%</td><td class="stamp">✓</td></tr>
    <tr v-click><td>加密計算與明文的平均誤差</td><td><b>8.07 × 10⁻⁷</b></td><td>&lt; 10⁻⁴</td><td class="stamp">✓</td></tr>
    <tr v-click><td>單筆推論時間</td><td><b>30.42 ms</b>　批次 2,048 筆 104.61 ms</td><td>≤ 2 秒</td><td class="stamp">✓</td></tr>
    <tr v-click><td>加密前後 AUC</td><td><b>0.7371 → 0.7369</b></td><td>≥ 0.70</td><td class="stamp">✓</td></tr>
    <tr v-click><td>系統測試（58 案）</td><td><b>51 通過　0 失敗</b>　7 案為未來工作或需 Windows</td><td>無失敗</td><td class="stamp">✓</td></tr>
  </tbody>
</table>

<p class="lab-foot">依 SRS 與 STP 執行；同儕審查 22 項意見已全部處理，測試發現的 7 個缺陷皆已修正</p>

<!--
驗證結果整理在這張表（【點】六下，一列一列出現）：竄改全部攔截、稽核紀錄百分之百還原；加密計算跟直接計算的誤差平均不到百萬分之一，加密前後 AUC 幾乎不變；不含產生金鑰的話，一筆加密推論只要 30 毫秒。
我們依 SRS 與 STP 執行 58 個測試案例，沒有失敗，同儕審查的意見也全部處理完。
-->

---

# 限制與未來工作

<div class="two">
  <div>
    <h3>目前的限制</h3>
    <ul>
      <li>醫院端與雲端在同一台電腦模擬</li>
      <li>驗證碼不涵蓋檔頭，也沒有防重放機制</li>
      <li>模型以美國資料訓練，台灣族群待驗證</li>
    </ul>
  </div>
  <div v-click>
    <h3>接下來</h3>
    <ul>
      <li>加上時間戳記或 nonce，防止舊封包被重送</li>
      <li>醫院端與雲端分開部署，多台同時連線</li>
      <li>以台灣健檢資料重新訓練與驗證</li>
    </ul>
  </div>
</div>

<!--
限制是目前在同一台電腦模擬、沒有防重放，模型也還沒用台灣資料驗證；【點】這三點就是接下來的工作。
-->

---
class: closing
---

<div :class="{ play: $slidev.nav.currentPage === $slidev.nav.total && !$slidev.nav.isPrintMode }" class="closing-wrap">
<svg class="ecg small" viewBox="0 0 1024 120" preserveAspectRatio="none">
  <polyline class="trace base" points="0,70 300,70 320,70 332,56 344,70 366,70 376,82 390,14 406,100 418,70 448,70 470,56 492,70 1024,70" />
  <polyline class="trace pulse" pathLength="1000" points="0,70 300,70 320,70 332,56 344,70 366,70 376,82 390,14 406,100 418,70 448,70 470,56 492,70 1024,70" />
</svg>

<div class="closing-body">
  <h1>看不到、被改得出來、查得到</h1>
  <p>三層保護放進同一套系統，預測能力與臨床公式同一水準</p>
  <p class="thanks">謝謝聆聽，歡迎提問</p>
</div>
</div>

<!--
總結來說，我們把看不到、被改得出來、查得到三層保護放進同一套系統，而且預測能力跟臨床公式同一個水準。謝謝大家，歡迎提問。
-->
