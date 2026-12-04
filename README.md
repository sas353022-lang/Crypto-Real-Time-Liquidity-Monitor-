# Crypto-Real-Time-Liquidity-Monitor-
Crypto Real-Time Liquidity Monitor <!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>Crypto Market & Spot Liquidity Monitor</title>
<style>
:root{--bg:#0b1220;--panel:#131f32;--panel2:#1b2a40;--text:#edf4ff;--muted:#9db0c9;--green:#20c997;--red:#ff657a;--blue:#65a9ff;--line:#293a52}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,"Noto Nastaliq Urdu",sans-serif}
header{padding:20px 16px;background:#101b2d;border-bottom:1px solid var(--line)}
.wrap{max-width:1100px;margin:auto;padding:16px}
h1{font-size:22px;margin:0 0 7px}h2{font-size:18px;margin:0 0 14px}.sub,.muted{color:var(--muted);font-size:13px}
.top{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap}
button,select,input{font:inherit;border-radius:10px;border:1px solid var(--line);padding:11px;background:var(--panel2);color:var(--text)}
button{cursor:pointer;background:#1769d2;border:0;font-weight:bold}button.secondary{background:#263850}button.danger{background:#7b2939;padding:7px 10px}
.status{font-size:12px;color:var(--muted);margin-top:9px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:12px;margin-top:16px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:15px;min-width:0}
.coinhead{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}
.coinname{font-size:17px;font-weight:bold}.symbol{color:var(--muted);font-size:12px}
.price{font-size:24px;font-weight:bold;margin:8px 0}
.metric{display:flex;justify-content:space-between;gap:8px;padding:9px 0;border-top:1px solid var(--line);font-size:13px}
.metric b{direction:ltr;text-align:left}.green{color:var(--green)}.red{color:var(--red)}
.note{font-size:11px;color:var(--muted);line-height:1.6;margin-top:10px}
.panel{margin-top:16px}.formrow{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:9px}
input,select{width:100%;min-width:0}label{display:block;color:var(--muted);font-size:12px;margin:0 0 6px}
.alertlist{display:grid;gap:8px;margin-top:12px}.alert{background:var(--panel2);border-radius:10px;padding:10px;display:flex;gap:10px;justify-content:space-between;align-items:center;flex-wrap:wrap;font-size:13px}
.pill{padding:4px 8px;border-radius:20px;background:#263b55;color:#c9ddf5;font-size:11px}
table{width:100%;border-collapse:collapse;font-size:12px}td,th{text-align:right;padding:9px 6px;border-bottom:1px solid var(--line)}th{color:var(--muted)}
.tablewrap{overflow:auto}.smallbtn{padding:7px 9px;font-size:12px}
footer{padding:22px 16px;color:var(--muted);font-size:12px;line-height:1.7}
.toast{position:fixed;bottom:18px;left:16px;right:16px;max-width:500px;margin:auto;background:#24364e;border:1px solid #5a789c;border-radius:13px;padding:15px;display:none;z-index:10;box-shadow:0 8px 30px #0008}
.toast strong{display:block;margin-bottom:5px}.toast button{margin-top:10px}
@media(max-width:480px){h1{font-size:19px}.wrap{padding:11px}.card{padding:12px}}
</style>
</head>
<body>
<header><div class="wrap" style="padding:0 16px">
 <div class="top"><div><h1>Crypto Market & Spot Liquidity</h1><div class="sub">INJ · SOL · ETH · BNB · BTC</div></div><button id="refreshBtn">ابھی Refresh کریں</button></div>
 <div class="status" id="status">ڈیٹا لوڈ ہو رہا ہے…</div>
</div></header>
<main class="wrap">
 <div class="sub">Market Cap عالمی مارکیٹ کا تخمینہ ہے۔ Buy/Sell Liquidity منتخب ایکسچینجز کے Spot Order Books سے موجودہ قیمت کے ±1% کے اندر جمع کی گئی ہے۔</div>
 <section class="grid" id="coinCards"></section>
 <section class="card panel">
  <h2>Price Alert بنائیں</h2>
  <div class="formrow">
   <div><label>Coin</label><select id="alertCoin"><option value="BTC">BTC</option><option value="ETH">ETH</option><option value="SOL">SOL</option><option value="BNB">BNB</option><option value="INJ">INJ</option></select></div>
   <div><label>شرط</label><select id="alertDirection"><option value="above">قیمت اس سے اوپر جائے</option><option value="below">قیمت اس سے نیچے آئے</option></select></div>
   <div><label>قیمت (USD)</label><input id="alertPrice" type="number" min="0" step="any" placeholder="مثلاً 90000"></div>
   <div style="display:flex;align-items:end"><button id="addAlert" style="width:100%">Alert محفوظ کریں</button></div>
  </div>
  <div class="note">Alerts کی تعداد پر ایپ کی طرف سے کوئی 100 کی حد نہیں۔ Alerts اسی موبائل کے براؤزر میں محفوظ ہوں گے۔ آواز کے لیے پہلی بار بٹن دبانے کے بعد براؤزر کی اجازت/آڈیو ایکٹیویشن ضروری ہو سکتی ہے۔</div>
 </section>
 <section class="card panel">
  <div class="top"><h2 style="margin:0">آپ کے Price Alerts</h2><span class="pill" id="alertCount">0 Alerts</span></div>
  <div id="alerts" class="alertlist"><div class="muted">ابھی کوئی Alert نہیں۔</div></div>
 </section>
 <section class="card panel">
  <h2>ڈیٹا کے ذرائع اور حدود</h2>
  <div class="note">
   Market Cap / عمومی قیمت: CoinPaprika۔ Spot Order Book: Binance، OKX اور Bybit کے عوامی Spot endpoints (جہاں دستیاب ہوں)۔ صرف کامیاب ایکسچینج ڈیٹا مجموعے میں شامل ہوگا۔ یہ پوری دنیا کے ہر ایکسچینج کا ڈیٹا نہیں ہے۔<br>
   Order book کی رقم = موجودہ mid-price سے 1% کے اندر موجود bids اور asks کی USD مالیت۔ ایکسچینج کی دستیابی، API limits یا CORS پابندی کی وجہ سے کچھ ڈیٹا غائب ہو سکتا ہے۔<br>
   ویب سائٹ کھلی ہونے پر ہر 5 سیکنڈ میں Order Book اپڈیٹ کی کوشش ہوگی؛ Market Cap تقریباً ہر 60 سیکنڈ بعد اپڈیٹ ہوگا۔ Alerts کے لیے صفحہ کھلا رکھیں۔
  </div>
 </section>
</main>
<footer class="wrap">یہ معلومات تعلیمی/مارکیٹ مانیٹرنگ کے لیے ہیں، سرمایہ کاری کی ہدایت نہیں۔ ڈیٹا میں تاخیر یا API کی خرابی ممکن ہے۔</footer>
<div class="toast" id="toast"><strong id="toastTitle">Price Alert</strong><span id="toastText"></span><br><button id="closeToast" class="secondary">بند کریں</button></div>
<script>
const COINS = {
 BTC:{name:"Bitcoin",id:"btc-bitcoin",pairs:{binance:"BTCUSDT",okx:"BTC-USDT",bybit:"BTCUSDT"}},
 ETH:{name:"Ethereum",id:"eth-ethereum",pairs:{binance:"ETHUSDT",okx:"ETH-USDT",bybit:"ETHUSDT"}},
 SOL:{name:"Solana",id:"sol-solana",pairs:{binance:"SOLUSDT",okx:"SOL-USDT",bybit:"SOLUSDT"}},
 BNB:{name:"BNB",id:"bnb-binance-coin",pairs:{binance:"BNBUSDT",okx:"BNB-USDT",bybit:"BNBUSDT"}},
 INJ:{name:"Injective",id:"inj-injective",pairs:{binance:"INJUSDT",okx:"INJ-USDT",bybit:"INJUSDT"}}
};
const state={market:{},books:{},alerts:loadAlerts(),lastMarket:0,busy:false};
const $=id=>document.getElementById(id);
function loadAlerts(){try{return JSON.parse(localStorage.getItem("cryptoMonitorAlerts")||"[]")}catch(e){return []}}
function saveAlerts(){localStorage.setItem("cryptoMonitorAlerts",JSON.stringify(state.alerts))}
function money(n){if(!Number.isFinite(n))return "—";if(n>=1e12)return "$"+(n/1e12).toFixed(2)+"T";if(n>=1e9)return "$"+(n/1e9).toFixed(2)+"B";if(n>=1e6)return "$"+(n/1e6).toFixed(2)+"M";return "$"+n.toLocaleString("en-US",{maximumFractionDigits:2})}
function priceFmt(n){return Number.isFinite(n)?"$"+n.toLocaleString("en-US",{maximumFractionDigits:n<1?6:2}):"—"}
async function json(url){const r=await fetch(url,{cache:"no-store"});if(!r.ok)throw Error("HTTP "+r.status);return r.json()}
async function fetchMarket(){
 const jobs=Object.entries(COINS).map(async([sym,c])=>{try{
  const d=await json("https://api.coinpaprika.com/v1/tickers/"+c.id+"?quotes=USD");
  state.market[sym]={price:d.quotes.USD.price,cap:d.quotes.USD.market_cap};
 }catch(e){console.warn("Market API",sym,e)}});
 await Promise.all(jobs);state.lastMarket=Date.now();
}
async function binanceBook(pair){
 const d=await json("https://api.binance.com/api/v3/depth?symbol="+pair+"&limit=1000");
 return {bids:d.bids,asks:d.asks};
}
async function okxBook(pair){
 const d=await json("https://www.okx.com/api/v5/market/books?instId="+pair+"&sz=400");
 if(d.code!=="0"||!d.data?.[0])throw Error("OKX unavailable");
 return {bids:d.data[0].bids,asks:d.data[0].asks};
}
async function bybitBook(pair){
 const d=await json("https://api.bybit.com/v5/market/orderbook?category=spot&symbol="+pair+"&limit=200");
 if(d.retCode!==0)throw Error("Bybit unavailable");
 return {bids:d.result.b,asks:d.result.a};
}
function calcDepth(book){
 const bids=book.bids.map(x=>[Number(x[0]),Number(x[1])]);
 const asks=book.asks.map(x=>[Number(x[0]),Number(x[1])]);
 if(!bids.length||!asks.length)throw Error("Empty book");
 const bestBid=Math.max(...bids.map(x=>x[0])),bestAsk=Math.min(...asks.map(x=>x[0]));
 const mid=(bestBid+bestAsk)/2;
 const buy=bids.reduce((s,[p,q])=>s+(p>=mid*.99?p*q:0),0);
 const sell=asks.reduce((s,[p,q])=>s+(p<=mid*1.01?p*q:0),0);
 return {buy,sell,mid};
}
async function fetchOneBook(sym,exchange,pair){
 try{
  let b;
  if(exchange==="Binance")b=await binanceBook(pair);
  if(exchange==="OKX")b=await okxBook(pair);
  if(exchange==="Bybit")b=await bybitBook(pair);
  const d=calcDepth(b);
  return {exchange,...d};
 }catch(e){return {exchange,error:true}}
}
async function refreshBooks(){
 const jobs=[];
 for(const [sym,c] of Object.entries(COINS)){
  for(const [ex,pair] of Object.entries(c.pairs)){
   const name=ex[0].toUpperCase()+ex.slice(1);
   jobs.push(fetchOneBook(sym,name,pair).then(d=>{
    if(!state.books[sym])state.books[sym]=[];
    state.books[sym]=state.books[sym].filter(x=>x.exchange!==name);
    if(!d.error)state.books[sym].push(d);
   }));
  }
 }
 await Promise.all(jobs);
}
function render(){
 const host=$("coinCards");host.innerHTML="";
 for(const [sym,c] of Object.entries(COINS)){
  const m=state.market[sym]||{}, books=state.books[sym]||[];
  const buy=books.reduce((s,x)=>s+x.buy,0),sell=books.reduce((s,x)=>s+x.sell,0);
  const p=m.price|| (books.length?books.reduce((s,x)=>s+x.mid,0)/books.length:NaN);
  const card=document.createElement("article");card.className="card";
  card.innerHTML=`<div class="coinhead"><div><div class="coinname">${c.name}</div><div class="symbol">${sym}</div></div><span class="pill">${books.length}/3 exchanges</span></div>
   <div class="price">${priceFmt(p)}</div>
   <div class="metric"><span>Market Cap</span><b>${money(m.cap)}</b></div>
   <div class="metric"><span>Spot Buy Orders (±1%)</span><b class="green">${money(buy)}</b></div>
   <div class="metric"><span>Spot Sell Orders (±1%)</span><b class="red">${money(sell)}</b></div>
   <div class="metric"><span>Total Spot Order Book</span><b>${money(buy+sell)}</b></div>
   <div class="note">ڈیٹا: ${books.length?books.map(x=>x.exchange).join(", "):"Order Book دستیاب نہیں"}۔ Market Cap: CoinPaprika</div>`;
  host.appendChild(card);
 }
 $("status").textContent="آخری اپڈیٹ: "+new Date().toLocaleTimeString()+" · Order Book ہر 5 سیکنڈ، Market Cap ہر 60 سیکنڈ";
}
function renderAlerts(){
 const host=$("alerts");host.innerHTML="";
 $("alertCount").textContent=state.alerts.length+" Alerts";
 if(!state.alerts.length){host.innerHTML='<div class="muted">ابھی کوئی Alert نہیں۔</div>';return}
 state.alerts.forEach(a=>{
  const div=document.createElement("div");div.className="alert";
  const status=a.triggered?'<span class="pill" style="color:#20c997">Triggered</span>':'<span class="pill">Active</span>';
  const label=`${a.coin} ${a.direction==="above"?"اوپر":"نیچے"} ${priceFmt(a.target)}`;
  div.innerHTML=`<span>${label} ${status}</span><button class="danger smallbtn" data-id="${a.id}">Delete</button>`;
  host.appendChild(div);
 });
 host.querySelectorAll("button").forEach(b=>b.addEventListener("click",()=>{state.alerts=state.alerts.filter(a=>a.id!==b.dataset.id);saveAlerts();renderAlerts()}));
}
function beep(){
 try{const C=window.AudioContext||window.webkitAudioContext;if(!C)return;const ctx=new C();const o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.frequency.value=880;g.gain.value=.12;o.start();setTimeout(()=>{o.stop();ctx.close()},450)}catch(e){}
}
function showAlert(a,current){
 $("toastTitle").textContent="🚨 "+a.coin+" Price Alert";
 $("toastText").textContent=`قیمت ${priceFmt(current)} تک پہنچ گئی۔ آپ کا ہدف ${priceFmt(a.target)} تھا۔`;
 $("toast").style.display="block";beep();
 if("Notification" in window&&Notification.permission==="granted"){
  try{new Notification(a.coin+" Price Alert",{body:"Current: "+priceFmt(current)+" · Target: "+priceFmt(a.target)})}catch(e){}
 }
}
function checkAlerts(){
 for(const a of state.alerts){
  if(a.triggered)continue;
  const p=state.market[a.coin]?.price || (state.books[a.coin]?.[0]?.mid);
  if(!Number.isFinite(p))continue;
  const hit=a.direction==="above"?p>=a.target:p<=a.target;
  if(hit){a.triggered=true;showAlert(a,p)}
 }
 saveAlerts();renderAlerts();
}
async function refreshAll(manual=false){
 if(state.busy)return;state.busy=true;
 if(manual)$("refreshBtn").textContent="لوڈ ہو رہا ہے…";
 try{
  const tasks=[refreshBooks()];
  if(Date.now()-state.lastMarket>55000||manual)tasks.push(fetchMarket());
  await Promise.all(tasks);render();checkAlerts();
 }catch(e){$("status").textContent="کچھ ڈیٹا حاصل نہیں ہو سکا؛ دوبارہ کوشش جاری ہے۔"}
 finally{state.busy=false;$("refreshBtn").textContent="ابھی Refresh کریں"}
}
$("addAlert").addEventListener("click",async()=>{
 const coin=$("alertCoin").value,dir=$("alertDirection").value,target=Number($("alertPrice").value);
 if(!Number.isFinite(target)||target<=0){alert("درست قیمت درج کریں۔");return}
 state.alerts.push({id:crypto.randomUUID?crypto.randomUUID():String(Date.now()+Math.random()),coin,direction:dir,target,triggered:false});
 saveAlerts();renderAlerts();$("alertPrice").value="";
 if("Notification" in window&&Notification.permission==="default"){try{await Notification.requestPermission()}catch(e){}}
 beep();
});
$("refreshBtn").addEventListener("click",()=>refreshAll(true));
$("closeToast").addEventListener("click",()=>$("toast").style.display="none");
renderAlerts();refreshAll(true);setInterval(()=>refreshAll(false),5000);
</script>
</body>
</html>
