# Results view template

The interactive comparison page for the live results view. Copy everything inside the code block below as the page, then replace only the `const DATA={...};` line, as SKILL.md describes. Do not change anything else in it.

```html
<div id="af"></div>
<style>
@import url("https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap");
/* Light only, pastel. */
#af{--bg:#F4F6FA;--surface:#fff;--soft:#EEF1F8;--line:#D8DFF0;--ink:#1A1F2E;--ink2:#445068;--ink3:#6F7B8F;
 --mint:#DDF3E8;--mint2:#9AD9BC;--green:#0D7A55;--sky:#E3ECFD;--sky2:#AFC6F6;--blue:#2D5FD4;--peach:#FFEEDB;--peach2:#F6CB95;--amber:#8A5209;--lilac:#EFE8FC;
 color-scheme:light;font:15px/1.5 "Plus Jakarta Sans",system-ui,sans-serif;color:var(--ink);background:var(--bg);padding:20px 16px;max-width:680px;margin:0 auto;border-radius:16px;display:grid;gap:14px}
#af *{box-sizing:border-box;min-width:0}
#af h1{margin:0;font-size:26px;font-weight:800;letter-spacing:-.03em;line-height:1.15}
#af .sub{color:var(--ink3);font-size:13px}
#af .card{background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:14px 16px;display:grid;gap:10px}
#af .bar{height:10px;border-radius:99px;background:var(--soft);overflow:hidden}
#af .bar i{display:block;height:100%;background:var(--mint2);transition:width .6s}
#af .chips{display:flex;flex-wrap:wrap;gap:6px}
#af .chip{border-radius:20px;padding:3px 11px;font-size:12px;font-weight:700;background:var(--soft);color:var(--ink2)}
#af .chip.searching{background:var(--sky);color:var(--blue)}#af .chip.coupons{background:var(--lilac);color:#5B3FA8}
#af .chip.checking{background:var(--peach);color:var(--amber)}#af .chip.done{background:var(--mint);color:var(--green)}
#af .chip.skipped{text-decoration:line-through}
#af .chip.searching,#af .chip.coupons,#af .chip.checking{animation:afp 1.1s infinite alternate}
@keyframes afp{to{opacity:.55}}
@media (prefers-reduced-motion:reduce){#af *{animation:none!important;transition:none!important}}
#af .kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px}
#af .kpi{border:1px solid var(--line);border-radius:12px;padding:12px 14px;background:var(--surface);display:grid;gap:2px;align-content:start}
#af .kpi:nth-child(1){background:var(--mint);border-color:var(--mint2)}#af .kpi:nth-child(2){background:var(--sky);border-color:var(--sky2)}#af .kpi:nth-child(3){background:var(--lilac)}
#af .l{font-size:13px;color:var(--ink2);font-weight:600}#af .v{font-size:28px;font-weight:800;letter-spacing:-.03em;line-height:1.15;font-variant-numeric:tabular-nums}
#af .flag{background:var(--peach);border:1px solid var(--peach2);border-radius:12px;padding:10px 14px;font-size:14px;color:var(--amber)}
#af button{font:inherit;font-size:14px;color:var(--ink);background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:6px 14px;min-height:36px;cursor:pointer}
#af button[aria-pressed=true]{background:var(--sky);border-color:var(--sky2);color:var(--blue);font-weight:700}
#af button.go{background:var(--mint);border-color:var(--mint2);color:var(--green);font-weight:700;width:100%;min-height:44px}
#af :focus-visible{outline:2px solid var(--blue);outline-offset:2px}
#af .tabs{display:flex;flex-wrap:wrap;gap:4px}
#af .list{background:var(--surface);border:1px solid var(--line);border-radius:12px;overflow:hidden}
#af .head{display:flex;justify-content:space-between;padding:8px 14px;background:var(--soft);font-size:12.5px;font-weight:700;color:var(--ink2)}
#af details{padding:10px 14px;border-top:1px solid var(--line)}
#af details.win{background:#F3FBF7}
#af summary{list-style:none;cursor:pointer}
#af .row{display:flex;justify-content:space-between;gap:10px}
#af .price{font-size:17px;font-weight:800;white-space:nowrap;font-variant-numeric:tabular-nums}
#af .cmp{height:6px;border-radius:3px;background:var(--soft);margin-top:8px}
#af .cmp i{display:block;height:100%;border-radius:3px;background:var(--sky2)}
#af .win .cmp i{background:var(--mint2)}
#af dl{display:grid;grid-template-columns:auto 1fr;gap:3px 14px;margin:10px 0 0;font-size:13px}
#af dt{color:var(--ink3)}#af dd{margin:0}
@media(max-width:480px){#af .kpi:nth-child(3){grid-column:1/-1}}
#af .sk{border-radius:8px;background:linear-gradient(90deg,var(--soft) 25%,#F8F9FC 50%,var(--soft) 75%);background-size:200% 100%;animation:afs 1.3s infinite linear}
@keyframes afs{to{background-position:-200% 0}}
#af .skrow{padding:12px 14px;border-top:1px solid var(--line);display:grid;gap:7px}
#af .kpi .sk{height:14px}#af .kpi .sk.big{height:30px;width:70%}
#af .note{font-size:13px;color:var(--ink3);text-align:center}
</style>
<script>
// Replace ONLY the DATA object below, in the same write that first creates the page: never publish it empty and fill it later.
// Shape (values are examples, not prices):
//  trip:"Delhi → Mumbai", when:"Fri 19 Dec · 1 adult", updated:"2026-12-19T02:30:00+05:30", searchPrice:5400 or null,
//  sites:[{site:"Google Flights",step:"searching"}]  step: queued|searching|coupons|checking|done|skipped (skipped needs note)
//  options:[{site,flight:"IndiGo 6E 123, 06:00–08:45",stops:"Non-stop",bag:"15 kg",flags:[],
//    methods:{"UPI":{total,code,discount,fees,fare,offer:"applied at checkout",how:"checked at checkout, 2:35 am"}}}]
//    methods: only those whose total was actually seen.  next: sites in the next batch, [] if none.
const DATA={trip:"",when:"",updated:null,searchPrice:null,sites:[],options:[],next:[]};
(()=>{
const root=document.getElementById("af");
const el=(tag,text,cls)=>{const e=document.createElement(tag);if(text!=null)e.textContent=text;if(cls)e.className=cls;return e};
const rs=n=>n==null?"not seen":"₹"+Number(n).toLocaleString("en-IN");
const WORD={queued:"queued",searching:"searching",coupons:"trying offers",checking:"reading final total",done:"done",skipped:"skipped"};
const PART={queued:0,searching:.25,coupons:.55,checking:.8,done:1,skipped:1};
let pick="Best",open=new Set();
const best=o=>pick==="Best"?Object.entries(o.methods).sort((a,b)=>a[1].total-b[1].total)[0]:(o.methods[pick]?[pick,o.methods[pick]]:null);
const ago=()=>{if(!DATA.updated)return"";const m=Math.max(0,Math.round((Date.now()-new Date(DATA.updated))/60000));return m?"updated "+m+" min ago":"updated just now"};
const sk=(w,h,cls)=>{const d=el("div",null,"sk"+(cls?" "+cls:""));d.style.width=w;if(h)d.style.height=h;return d};
function skKpis(){const k=el("div",null,"kpis");for(let i=0;i<3;i++){const d=el("div",null,"kpi");d.append(sk("55%"),sk("70%",null,"big"),sk("85%"));k.append(d)}return k}
function skList(n,label){const box=el("div",null,"list"),hd=el("div",null,"head");hd.append(el("span",label),el("span","Final total"));box.append(hd);
 for(let i=0;i<n;i++){const r=el("div",null,"skrow"),top=el("div",null,"row");top.append(sk("45%","16px"),sk("70px","16px"));r.append(top,sk("65%","12px"),sk((90-i*20)+"%","6px"));box.append(r)}return box}
function draw(){
 if(!DATA.trip||!DATA.sites.length){const h=el("div");h.append(sk("60%","28px"),el("div","Setting up the search…","sub"));
  root.replaceChildren(h,skKpis(),skList(3,"Finding prices"));return}
 const sample=DATA.sites.some(s=>/^Site [A-Z]$/.test(s.site))||/Origin|Destination/.test(DATA.trip);
 const S=DATA.sites,fin=S.filter(s=>s.step==="done"||s.step==="skipped").length;
 const pct=S.length?Math.round(100*S.reduce((a,s)=>a+PART[s.step],0)/S.length):0;
 const bar=el("div",null,"bar"),fill=el("i");fill.style.width=pct+"%";bar.append(fill);
 const status=el("div",fin===S.length?"Batch finished · "+fin+" sites":fin+" of "+S.length+" sites finished","sub");
 const when=el("span",ago()?" · "+ago():"");when.id="af-ago";status.append(when);
 const chips=el("div",null,"chips");
 for(const s of S){const c=el("div",null,"chip "+s.step);c.append(el("span",null,"dot"),el("span",s.site+" · "+(s.note||WORD[s.step])));chips.append(c)}
 const head=el("div"),prog=el("div",null,"card");head.append(el("h1",DATA.trip),el("div",DATA.when,"sub"));prog.append(status,bar,chips);
 root.replaceChildren(head,prog);
 if(sample)root.append(el("div","⚠ This page still holds the template's sample data, not your search. Ask me to rebuild it.","flag"));
 const list=DATA.options.map(o=>[o,best(o)]).filter(x=>x[1]).sort((a,b)=>a[1][1].total-b[1][1].total);
 const top=list.find(x=>!x[1][1].how.startsWith("estimated"));
 if(top){const[o,[m,v]]=top,k=el("div",null,"kpis");
  const tile=(l,val,sub)=>{const d=el("div",null,"kpi");d.append(el("span",l,"l"),el("span",val,"v"),el("span",sub,"sub"));k.append(d)};
  tile(fin===S.length?"Cheapest checked":"Cheapest so far",rs(v.total),o.site+" · "+m+" · "+v.how);
  if(DATA.searchPrice>v.total)tile("Below search price",rs(DATA.searchPrice-v.total),"search page showed "+rs(DATA.searchPrice));
  tile("Flight",o.flight.split(",")[0],[o.flight.split(",").slice(1).join(",").trim(),o.stops,o.bag].filter(Boolean).join(" · "));
  root.append(k);
  for(const f of o.flags||[])root.append(el("div","⚠ "+f,"flag"))}
 const names=[...new Set(DATA.options.flatMap(o=>Object.keys(o.methods)))];
 if(names.length>1){const tabs=el("div",null,"tabs");
  for(const n of ["Best",...names]){const b=el("button",n);b.setAttribute("aria-pressed",n===pick);b.onclick=()=>{pick=n;draw()};tabs.append(b)}
  root.append(tabs)}
 const max=Math.max(1,...list.map(x=>x[1][1].total));
 const box=el("div",null,"list"),hd=el("div",null,"head");hd.append(el("span","Option"),el("span","Final total"));box.append(hd);
 for(const[o,[m,v]]of list){
  const key=o.site+o.flight,d=el("details"),s=el("summary"),r=el("div",null,"row"),l=el("div");
  d.open=open.has(key);if(top&&o===top[0])d.className="win";d.ontoggle=()=>d.open?open.add(key):open.delete(key);
  l.append(el("strong",o.site+" · "+m),el("div",o.flight+" · "+o.stops,"sub"),el("div",v.how,"sub"));
  r.append(l,el("div",rs(v.total),"price"));
  const c=el("div",null,"cmp"),ci=el("i");ci.style.width=Math.round(100*v.total/max)+"%";c.append(ci);
  s.append(r,c);const dl=el("dl");
  for(const[k,val]of[["Fare",rs(v.fare)],["Discount",rs(v.discount)],["Fees",rs(v.fees)],["Code",v.code||"none"],["Offer",v.offer],["Bag",o.bag]])dl.append(el("dt",k),el("dd",val));
  d.append(s,dl);
  for(const f of o.flags||[])d.append(el("div","⚠ "+f,"flag"));
  box.append(d)}
 if(list.length)root.append(box);
 if(fin<S.length){const busy=S.filter(x=>x.step!=="done"&&x.step!=="skipped").length;
  if(!top)root.append(skKpis());
  root.append(skList(Math.min(busy,list.length?2:3),list.length?"Still checking "+busy+(busy>1?" sites":" site"):"Finding prices"))}
 if(fin===S.length&&(DATA.next||[]).length){
  const msg="Check "+DATA.next.length+" more: "+DATA.next.join(", ");
  const b=el("button","Check "+DATA.next.length+" more ("+DATA.next.join(", ")+")","go"),n=el("div","","note");
  b.onclick=async()=>{
   if(typeof sendPrompt==="function"){sendPrompt(msg);return}
   try{await navigator.clipboard.writeText(msg);n.textContent="Copied. Paste it in the chat to start."}
   catch(e){n.textContent="Type this in the chat: "+msg}};
  root.append(b,n)}
}
window.afDraw=draw;draw();
setInterval(()=>{const w=document.getElementById("af-ago");if(w&&ago())w.textContent=" · "+ago()},30000);
})();
</script>

```
