const $=(s,r=document)=>r.querySelector(s), $$=(s,r=document)=>[...r.querySelectorAll(s)];
const store={get:(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch(e){return d}},set:(k,v)=>localStorage.setItem(k,JSON.stringify(v))};
const cart=()=>store.get('cart',{}), wish=()=>store.get('wish',[]);
const P=id=>PRODUCTS.find(p=>p.id==id);
let uid=0;
const ICON={
 cart:'<svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 6h15l-2 9H8L6 3H3"/><circle cx="9" cy="20" r="1.5"/><circle cx="18" cy="20" r="1.5"/></svg>',
 heart:'<svg viewBox="0 0 24 24" width="20" height="20" stroke="currentColor" stroke-width="2" stroke-linejoin="round"><path d="M12 21C5 15 3 11 3 8a5 5 0 0 1 9-3 5 5 0 0 1 9 3c0 3-2 7-9 13z"/></svg>',
 search:'<svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="M20 20l-4-4"/></svg>',
 wa:'<svg viewBox="0 0 24 24" width="18" height="18" fill="currentColor"><path d="M12 2a10 10 0 0 0-8.6 15L2 22l5.2-1.4A10 10 0 1 0 12 2zm5.2 14c-.2.6-1.3 1.2-1.8 1.2-.5.1-1 .2-3.3-.7-2.8-1.2-4.5-4-4.7-4.2-.1-.2-1.1-1.5-1.1-2.8s.7-2 .9-2.3c.2-.2.5-.3.7-.3h.5c.2 0 .4 0 .6.5l.8 2c.1.2.1.4 0 .5l-.4.6c-.1.2-.3.3-.1.6.2.3.8 1.3 1.7 2.1 1.2 1 2.1 1.400 2.4 1.5.3.2.5.1.6-.1l.8-1c.2-.2.4-.2.6-.1l1.900.9c.2.1.4.2.4.3.1.1.1.6-.1 1.200z"/></svg>',
 star:'<svg viewBox="0 0 24 24" width="16" height="16" fill="#c9973f"><path d="M12 2l3 6.6 7 .8-5.2 4.8 1.5 7L12 17.600 5.700 21.200l1.500-7L2 9.400l7-.8z"/></svg>'
};
function flame(cx,top){return `<g class="flame-g" transform="translate(${cx-100},${top-38})"><path class="flame" d="M100 38C113 56 113 70 100 80C87 70 87 56 100 38Z" fill="#ffae3b"/><path class="flame in" d="M100 54C106 63 106 71 100 76C94 71 94 63 100 54Z" fill="#fff5cf"/></g>`}
function candleSVG(p){
 const i=++uid, w=`w${i}`, g=`g${i}`;
 const defs=`<defs><linearGradient id="${w}" x1="0" x2="1"><stop offset="0" stop-color="${p.c1}"/><stop offset="1" stop-color="${p.c2}"/></linearGradient><radialGradient id="${g}"><stop offset="0" stop-color="#ffd27a" stop-opacity=".95"/><stop offset="1" stop-color="#ffd27a" stop-opacity="0"/></radialGradient></defs>`;
 let body='';
 if(p.shape=='jar'){
  body=`<circle class="glow" cx="100" cy="82" r="64" fill="url(#${g})"/>${flame(100,48)}<rect x="98" y="86" width="4" height="18" rx="2" fill="#3b2a2a"/>
  <rect x="44" y="100" width="112" height="118" rx="16" fill="url(#${w})"/><rect x="44" y="100" width="112" height="14" rx="7" fill="#fff" opacity=".35"/>
  <rect x="52" y="108" width="14" height="100" rx="7" fill="#fff" opacity=".28"/>
  <rect x="66" y="146" width="68" height="44" rx="8" fill="#fffaf3" opacity=".92"/><text x="100" y="175" text-anchor="middle" font-size="19" fill="#4a1f2e" font-family="Reem Kufi,Cairo,sans-serif" font-weight="700">لمسة</text>
  <rect x="44" y="204" width="112" height="14" rx="7" fill="#000" opacity=".08"/>`;
 }else if(p.shape=='heart'){
  body=`<circle class="glow" cx="100" cy="92" r="66" fill="url(#${g})"/>${flame(100,56)}<rect x="98" y="94" width="4" height="22" rx="2" fill="#3b2a2a"/>
  <path d="M100 218C34 166 24 112 60 100c22-7 38 6 40 20 2-14 18-27 40-20 36 12 26 66-40 118z" fill="url(#${w})"/><path d="M52 118c4-12 14-16 26-12" stroke="#fff" stroke-width="6" stroke-linecap="round" fill="none" opacity=".5"/>`;
 }else if(p.shape=='rose'){
  let petals='';for(let k=0;k<7;k++)petals+=`<ellipse cx="100" cy="170" rx="24" ry="46" fill="${k%2?p.c1:p.c2}" opacity=".95" transform="rotate(${k*51.4} 100 150) translate(0 -16)"/>`;
  let inner='';for(let k=0;k<5;k++)inner+=`<ellipse cx="100" cy="150" rx="16" ry="30" fill="${k%2?p.c2:p.c1}" transform="rotate(${k*72} 100 150) translate(0 -14)" opacity=".95"/>`;
  body=`<circle class="glow" cx="100" cy="92" r="66" fill="url(#${g})"/>${flame(100,60)}<rect x="98" y="98" width="4" height="34" rx="2" fill="#3b2a2a"/>${petals}${inner}<circle cx="100" cy="150" r="10" fill="${p.c2}"/>`;
  body=body.replace(/<rect x="98" y="98"[^>]*>/,'')+`<rect x="98" y="104" width="4" height="30" rx="2" fill="#3b2a2a"/>`;
 }else{
  const jar=(x,y,s,c)=>`<g transform="translate(${x},${y}) scale(${s})"><rect x="0" y="40" width="60" height="62" rx="10" fill="${c}"/><rect x="0" y="40" width="60" height="8" rx="4" fill="#fff" opacity=".35"/><rect x="28" y="22" width="3" height="20" rx="1.500" fill="#3b2a2a"/><path class="flame" d="M29.500 0C37 10 37 18 29.500 24C22 18 22 10 29.500 0Z" fill="#ffae3b"/></g>`;
  body=`<circle class="glow" cx="100" cy="90" r="80" fill="url(#${g})"/><rect x="24" y="150" width="152" height="72" rx="12" fill="url(#${w})"/><rect x="24" y="150" width="152" height="14" rx="7" fill="#fff" opacity=".3"/>
  <rect x="92" y="150" width="16" height="72" fill="#fff" opacity=".7"/>${jar(32,78,1,p.c2)}${jar(70,60,1.050,p.c1)}${jar(110,80,1,p.c2)}
  <path d="M100 150c-14-18-30-16-28-6 2 8 18 8 28 6zm0 0c14-18 30-16 28-6-2 8-18 8-28 6z" fill="#fff" opacity=".85"/>`;
 }
 return `<svg viewBox="0 0 200 240" class="candle" aria-hidden="true">${defs}${body}</svg>`;
}
function toast(msg){let t=$('#toast');if(!t){t=document.createElement('div');t.id='toast';document.body.appendChild(t)}t.textContent=msg;t.classList.add('show');clearTimeout(toast.t);toast.t=setTimeout(()=>t.classList.remove('show'),2200)}
function count(){const n=Object.values(cart()).reduce((a,b)=>a+b,0);$$('.cc').forEach(e=>{e.textContent=n;e.style.display=n?'':'none'});const w=wish().length;$$('.wc').forEach(e=>e.textContent=w)}
function layout(page){
 document.title=STORE.name+" | "+STORE.slogan;
 const L=[["index.html","الرئيسية"],["shop.html","المتجر"],["about.html","حكايتنا"],["contact.html","تواصلي معانا"]];
 $('header').innerHTML=`<div class="topbar">توصيل لكل المحافظات · الدفع عند الاستلام · شحن مجاني فوق ${STORE.freeShippingFrom} جنيه</div>
 <div class="nav"><a class="logo" href="index.html"><span class="logo-flame"></span>${STORE.name}</a>
 <nav id="menu">${L.map(l=>`<a href="${l[0]}" class="${l[0]==page?'on':''}">${l[1]}</a>`).join('')}</nav>
 <div class="nav-actions"><a class="ic" href="shop.html?fav=1" aria-label="المفضلة">${ICON.heart}<b class="wc">0</b></a><a class="ic ${page=='cart.html'?'on':''}" href="cart.html" aria-label="السلة">${ICON.cart}<b class="cc">0</b></a><button class="burger" onclick="$('#menu').classList.toggle('open')" aria-label="القائمة"><i></i><i></i><i></i></button></div></div>`;
 $('footer').innerHTML=`<div class="foot"><div><div class="logo light"><span class="logo-flame"></span>${STORE.name}</div><p>${STORE.slogan}. كل شمعة بتتصب باليد من شمع صويا طبيعي.</p></div>
 <div><h4>روابط</h4>${L.map(l=>`<a href="${l[0]}">${l[1]}</a>`).join('')}<a href="cart.html">السلة</a></div>
 <div><h4>تابعينا</h4><a href="${STORE.instagram}">انستجرام</a><a href="${STORE.tiktok}">تيك توك</a><a href="${STORE.facebook}">فيسبوك</a></div></div>
 <p class="copy">© ${STORE.name} · مشروع جامعي لمادة مبادئ الأعمال الإلكترونية · المراجعات والمنتجات للعرض</p>`;
 count();reveal();
 document.addEventListener('keydown',e=>{if(e.key=='Escape')closeQV()});
}
function reveal(){const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.12});$$('.rv:not(.in)').forEach(e=>io.observe(e))}
function badge(p){return p.badge?`<span class="bdg ${p.badge=='جديد'?'new':''}">${p.badge}</span>`:''}
function card(p){const f=wish().includes(p.id);
 return `<article class="card rv"><div class="pic" onclick="qv(${p.id})">${badge(p)}<button class="fav ${f?'on':''}" onclick="event.stopPropagation();fav(${p.id},this)" aria-label="مفضلة">${ICON.heart}</button>${candleSVG(p)}<span class="quick">نظرة سريعة</span></div>
 <div class="body"><span class="fam">${p.fam}</span><h3 onclick="qv(${p.id})">${p.name}</h3><p class="notes">${p.notes.join(' · ')}</p>
 <div class="row"><span class="price">${p.price} <small>جنيه</small></span><button class="btn sm" onclick="add(${p.id})">أضيفي للسلة</button></div></div></article>`}
function fav(id,b){let w=wish();if(w.includes(id)){w=w.filter(x=>x!=id);toast('اتشالت من المفضلة')}else{w.push(id);toast('اتضافت للمفضلة')}store.set('wish',w);if(b)b.classList.toggle('on');count();if(window.SHOP&&SHOP.fav)drawShop()}
function add(id,q=1){const c=cart();c[id]=(c[id]||0)+q;store.set('cart',c);count();toast('اتضافت للسلة: '+P(id).name)}
/* ---- Quick view ---- */
function qv(id){const p=P(id);let m=$('#qv');if(!m){m=document.createElement('div');m.id='qv';m.onclick=e=>{if(e.target==m)closeQV()};document.body.appendChild(m)}
 m.innerHTML=`<div class="qv-box" role="dialog" aria-modal="true"><button class="x" onclick="closeQV()" aria-label="إغلاق">×</button>
 <div class="qv-pic">${badge(p)}${candleSVG(p)}</div>
 <div class="qv-info"><span class="fam">${p.fam}</span><h2>${p.name}</h2><div class="stars">${ICON.star.repeat(5)}</div><p>${p.desc}</p>
 <div class="pyramid">${['قمة','قلب','قاعدة'].map((t,i)=>`<div><small>${t}</small><b>${p.notes[i]}</b></div>`).join('')}</div>
 <ul class="specs"><li>مدة الاشتعال: <b>${p.hours} ساعة</b></li><li>الحجم: <b>${p.size}</b></li><li>شمع صويا طبيعي وفتيلة قطن</li></ul>
 <div class="qv-buy"><span class="price big">${p.price} <small>جنيه</small></span><div class="qty"><button onclick="qvq(-1)">−</button><b id="qvn">1</b><button onclick="qvq(1)">+</button></div></div>
 <div class="qv-btns"><button class="btn" onclick="add(${p.id},+$('#qvn').textContent);closeQV()">أضيفي للسلة</button><a class="btn ghost" target="_blank" rel="noopener" href="https://wa.me/${STORE.whatsapp}?text=${encodeURIComponent('عايزة أطلب '+p.name+' - '+p.price+' جنيه')}">${ICON.wa} اطلبي واتساب</a></div></div></div>`;
 requestAnimationFrame(()=>m.classList.add('open'));document.body.style.overflow='hidden'}
function qvq(d){const e=$('#qvn');e.textContent=Math.max(1,+e.textContent+d)}
function closeQV(){const m=$('#qv');if(m){m.classList.remove('open');document.body.style.overflow=''}}
/* ---- Home ---- */
function home(){$('#best').innerHTML=PRODUCTS.filter(p=>p.badge=='الأكثر مبيعاً').slice(0,4).map(card).join('');
 $('#fams').innerHTML=FAMILIES.map((f,i)=>{const p=PRODUCTS.find(x=>x.fam==f);return `<a class="fam-card rv" href="shop.html?fam=${encodeURIComponent(f)}"><div class="fam-pic">${candleSVG(p)}</div><h3>${f}</h3><span>${PRODUCTS.filter(x=>x.fam==f).length} منتجات ←</span></a>`}).join('');
 $('#reviews').innerHTML=REVIEWS.map(r=>`<div class="rev rv"><div class="stars">${ICON.star.repeat(5)}</div><p>"${r.text}"</p><b>${r.name}</b><small>${r.city}</small></div>`).join('');
 $('#care').innerHTML=CARE.map((c,i)=>`<div class="care rv"><span>${i+1}</span><h4>${c.t}</h4><p>${c.d}</p></div>`).join('');
 $('#hero-candle').innerHTML=candleSVG(PRODUCTS[3]);
 reveal()}
/* ---- Shop ---- */
window.SHOP={fam:'الكل',q:'',sort:'new',fav:false};
function shop(){const u=new URLSearchParams(location.search);if(u.get('fam'))SHOP.fam=u.get('fam');if(u.get('fav'))SHOP.fav=true;
 $('#chips').innerHTML=['الكل',...FAMILIES].map(f=>`<button data-f="${f}" onclick="SHOP.fam='${f}';SHOP.fav=false;drawShop()">${f}</button>`).join('')+`<button data-f="fav" onclick="SHOP.fav=!SHOP.fav;drawShop()">المفضلة (<span class="wc">0</span>)</button>`;
 $('#q').oninput=e=>{SHOP.q=e.target.value.trim();drawShop()};$('#sort').onchange=e=>{SHOP.sort=e.target.value;drawShop()};drawShop()}
function drawShop(){let l=PRODUCTS.filter(p=>(SHOP.fam=='الكل'||p.fam==SHOP.fam)&&(!SHOP.fav||wish().includes(p.id))&&(!SHOP.q||(p.name+p.fam+p.notes.join(' ')).includes(SHOP.q)));
 if(SHOP.sort=='low')l.sort((a,b)=>a.price-b.price);else if(SHOP.sort=='high')l.sort((a,b)=>b.price-a.price);else if(SHOP.sort=='best')l.sort((a,b)=>(b.badge=='الأكثر مبيعاً')-(a.badge=='الأكثر مبيعاً'));else l.sort((a,b)=>(b.badge=='جديد')-(a.badge=='جديد')||b.id-a.id);
 $$('#chips button').forEach(b=>b.classList.toggle('on',SHOP.fav?b.dataset.f=='fav':b.dataset.f==SHOP.fam));
 $('#count').textContent=l.length+' منتج';
 $('#list').innerHTML=l.length?l.map(card).join(''):`<p class="empty">مفيش منتجات بالشكل ده. جربي بحث تاني.</p>`;count();reveal()}
/* ---- Cart ---- */
function totals(){const c=cart();let sub=0;Object.keys(c).forEach(i=>sub+=P(i).price*c[i]);
 const gift=store.get('gift',false)?STORE.giftWrap:0, promo=store.get('promo','')==STORE.promoCode?Math.round(sub*STORE.promoPercent/100):0;
 const ship=sub===0?0:(sub-promo>=STORE.freeShippingFrom?0:STORE.shipping);return{sub,gift,promo,ship,total:sub-promo+gift+ship}}
function renderCart(){const c=cart(),ids=Object.keys(c);
 if(!ids.length){$('#cartbox').innerHTML=`<div class="empty-cart"><div class="big-c">${candleSVG(PRODUCTS[0])}</div><h3>السلة فاضية</h3><p>يلا نختارلك ريحة تدفّي بيتك</p><a class="btn" href="shop.html">روحي للمتجر</a></div>`;return}
 const t=totals(),gift=store.get('gift',false);
 $('#cartbox').innerHTML=`<div class="cart-grid"><div>
 ${ids.map(i=>{const p=P(i);return `<div class="line"><div class="lp">${candleSVG(p)}</div><div class="li"><h4>${p.name}</h4><small>${p.fam}</small><b class="price">${p.price} جنيه</b></div>
 <div class="qty"><button onclick="chg(${i},-1)">−</button><b>${c[i]}</b><button onclick="chg(${i},1)">+</button></div><b class="lt">${p.price*c[i]}</b><button class="rm" onclick="chg(${i},-99)" aria-label="حذف">×</button></div>`}).join('')}
 <label class="giftbox"><input type="checkbox" ${gift?'checked':''} onchange="store.set('gift',this.checked);renderCart()"><span><b>تغليف هدية (+${STORE.giftWrap} جنيه)</b><small>ورق شيك وشريطة وكارت صغير</small></span></label>
 ${gift?`<textarea id="gm" rows="2" placeholder="اكتبي رسالة الكارت (اختياري)" oninput="store.set('gmsg',this.value)">${store.get('gmsg','')}</textarea>`:''}</div>
 <aside class="sum"><h3>ملخص الطلب</h3>
 <div class="promo"><input id="pc" placeholder="كود الخصم" value="${store.get('promo','')}"><button class="btn sm" onclick="promo()">تطبيق</button></div>
 <p class="sl"><span>المنتجات</span><b>${t.sub} جنيه</b></p>${t.promo?`<p class="sl ok"><span>خصم ${STORE.promoPercent}%</span><b>-${t.promo} جنيه</b></p>`:''}${t.gift?`<p class="sl"><span>تغليف الهدية</span><b>${t.gift} جنيه</b></p>`:''}
 <p class="sl"><span>الشحن</span><b>${t.ship?t.ship+' جنيه':'مجاني'}</b></p>${t.ship?`<small class="hint">باقي ${STORE.freeShippingFrom-(t.sub-t.promo)} جنيه للشحن المجاني</small>`:''}
 <p class="sl tot"><span>الإجمالي</span><b>${t.total} جنيه</b></p>
 <form onsubmit="order(event)"><input id="n" required placeholder="الاسم"><input id="ph" required placeholder="رقم التليفون"><input id="gov" required placeholder="المحافظة"><input id="a" required placeholder="العنوان بالتفصيل"><button class="btn wa">${ICON.wa} اطلبي على واتساب</button></form>
 <small class="hint">الدفع عند الاستلام. هنأكد طلبك على واتساب.</small></aside></div>`}
function chg(i,d){const c=cart();c[i]=(c[i]||0)+d;if(c[i]<=0)delete c[i];store.set('cart',c);count();renderCart()}
function promo(){const v=$('#pc').value.trim().toUpperCase();if(v==STORE.promoCode){store.set('promo',v);toast('اتطبق الخصم')}else{store.set('promo','');toast('الكود غير صحيح')}renderCart()}
function order(e){e.preventDefault();const c=cart(),t=totals();
 const items=Object.keys(c).map(i=>`- ${P(i).name} × ${c[i]} = ${P(i).price*c[i]} جنيه`).join('\n');
 const msg=`طلب جديد من ${STORE.name}\n${items}\nالمنتجات: ${t.sub} جنيه`+(t.promo?`\nخصم: -${t.promo}`:'')+(t.gift?`\nتغليف هدية: ${t.gift} جنيه\nرسالة الكارت: ${store.get('gmsg','-')||'-'}`:'')+`\nالشحن: ${t.ship||'مجاني'}\nالإجمالي: ${t.total} جنيه\nالاسم: ${$('#n').value}\nالتليفون: ${$('#ph').value}\nالمحافظة: ${$('#gov').value}\nالعنوان: ${$('#a').value}`;
 window.open(`https://wa.me/${STORE.whatsapp}?text=${encodeURIComponent(msg)}`);localStorage.removeItem('cart');store.set('gift',false);store.set('gmsg','');store.set('promo','');count();$('#cartbox').innerHTML='<div class="empty-cart"><h3>شكراً ليكي 💛</h3><p>طلبك اتبعت على واتساب وهنكلمك للتأكيد.</p><a class="btn" href="shop.html">كملي تسوق</a></div>'}
/* ---- Contact / FAQ ---- */
function faq(){$('#faq').innerHTML=FAQ.map(f=>`<details class="rv"><summary>${f.q}</summary><p>${f.a}</p></details>`).join('');reveal()}
function contact(e){e.preventDefault();const m=`${$('#cn').value ? 'الاسم: '+$('#cn').value+'\n':''}${$('#m').value}`;window.open(`https://wa.me/${STORE.whatsapp}?text=${encodeURIComponent(m)}`)}
