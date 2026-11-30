const $=s=>document.querySelector(s);
const cart=()=>JSON.parse(localStorage.getItem('cart')||'{}');
const save=c=>{localStorage.setItem('cart',JSON.stringify(c));count()};
const count=()=>{const n=Object.values(cart()).reduce((a,b)=>a+b,0);const e=$('#cc');if(e)e.textContent=n};
function layout(page){
 document.title=STORE.name+" | "+STORE.slogan;
 const L=[["index.html","الرئيسية"],["shop.html","المتجر"],["about.html","عن المتجر"],["contact.html","تواصلي معانا"],["cart.html","🛒 السلة <span class='badge' id='cc'>0</span>"]];
 $('header').innerHTML=`<div class="nav"><a class="logo" href="index.html">🌷 ${STORE.name}</a><nav>${L.map(l=>`<a href="${l[0]}" class="${l[0]==page?'on':''}">${l[1]}</a>`).join('')}</nav></div>`;
 $('footer').innerHTML=`<p>🌷 ${STORE.name} - ${STORE.slogan}</p><p><a href="${STORE.instagram}">انستجرام</a><a href="${STORE.tiktok}">تيك توك</a><a href="${STORE.facebook}">فيسبوك</a></p><p style="font-size:.8rem;opacity:.7">مشروع جامعي لمادة مبادئ الأعمال الإلكترونية - المنتجات للعرض فقط</p>`;
 count();
}
function card(p){return `<div class="card"><div class="pic" style="background:${p.color}">${p.emoji}</div><div class="body"><span class="cat">${p.cat}</span><h3>${p.name}</h3><p>${p.desc}</p><div class="row"><span class="price">${p.price} جنيه</span><button class="btn" onclick="add(${p.id})">أضيفي للسلة</button></div></div></div>`}
function add(id){const c=cart();c[id]=(c[id]||0)+1;save(c);alert('اتضافت للسلة 💖')}
function shop(){
 const cats=['الكل',...new Set(PRODUCTS.map(p=>p.cat))];
 $('#filters').innerHTML=cats.map((c,i)=>`<button class="${i?'':'on'}" onclick="flt('${c}',this)">${c}</button>`).join('');
 flt('الكل');
}
function flt(c,b){if(b){document.querySelectorAll('#filters button').forEach(x=>x.classList.remove('on'));b.classList.add('on')}
 $('#list').innerHTML=PRODUCTS.filter(p=>c=='الكل'||p.cat==c).map(card).join('')}
function home(){$('#best').innerHTML=PRODUCTS.slice(0,4).map(card).join('');$('.sn').textContent=STORE.name;$('.sl').textContent=STORE.slogan}
function renderCart(){
 const c=cart(),ids=Object.keys(c);let total=0;
 if(!ids.length){$('#cartbox').innerHTML='<p>السلة فاضية، يلا نتسوق! <a class="btn" href="shop.html">روحي للمتجر</a></p>';return}
 let rows=ids.map(i=>{const p=PRODUCTS.find(x=>x.id==i);total+=p.price*c[i];return `<tr><td>${p.emoji} ${p.name}</td><td>${p.price}</td><td><button onclick="chg(${i},-1)">-</button> ${c[i]} <button onclick="chg(${i},1)">+</button></td><td>${p.price*c[i]}</td></tr>`}).join('');
 $('#cartbox').innerHTML=`<table><tr><th>المنتج</th><th>السعر</th><th>الكمية</th><th>الإجمالي</th></tr>${rows}</table><h3>الإجمالي: ${total} جنيه (+ الشحن)</h3><br>
 <form onsubmit="order(event)"><input id="n" required placeholder="الاسم"><input id="a" required placeholder="العنوان"><input id="ph" required placeholder="رقم التليفون"><button class="btn alt">اطلبي على واتساب 💬</button></form>`;
}
function chg(i,d){const c=cart();c[i]=(c[i]||0)+d;if(c[i]<=0)delete c[i];save(c);renderCart()}
function order(e){e.preventDefault();const c=cart();let t=0;
 const items=Object.keys(c).map(i=>{const p=PRODUCTS.find(x=>x.id==i);t+=p.price*c[i];return `- ${p.name} × ${c[i]}`}).join('\n');
 const msg=`طلب جديد من ${STORE.name}\n${items}\nالإجمالي: ${t} جنيه\nالاسم: ${$('#n').value}\nالعنوان: ${$('#a').value}\nالتليفون: ${$('#ph').value}`;
 window.open(`https://wa.me/${STORE.whatsapp}?text=${encodeURIComponent(msg)}`);localStorage.removeItem('cart');renderCart()}
function contact(e){e.preventDefault();window.open(`https://wa.me/${STORE.whatsapp}?text=${encodeURIComponent($('#m').value)}`)}
