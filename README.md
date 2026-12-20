# L-cteos-las-maria
Punto de venta e inventario
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Lácteos Rancho las María – POS</title>
<meta name="claude:search" content="Prototipo de punto de venta (POS) para una lácteos en córdobas. Cuadrícula compacta de 3 columnas con búsqueda, categorías, selector de libras y barra de carrito fija abajo. Parecido a una app de caja para tiendas pequeñas.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="manifest" href="manifest.webmanifest"><meta name="theme-color" content="#084d75"><link rel="apple-touch-icon" href="icon-192.png"><meta name="mobile-web-app-capable" content="yes">
<style>
:root{--bg:#f4f7fa;--card:#fff;--tx:#14213d;--mut:#6b7788;--pri:#0a6aa1;--pri2:#084d75;--chip:#e3edf5;--warn:#d9480f;--tag:#fff1cf;--bd:#e2e8ef;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1620;--card:#18222f;--tx:#e8eef5;--mut:#92a0b3;--pri:#4db3ea;--pri2:#0a6aa1;--chip:#223244;--warn:#ff8a5c;--tag:#3a3118;--bd:#263446}}
:root[data-theme="dark"]{--bg:#0f1620;--card:#18222f;--tx:#e8eef5;--mut:#92a0b3;--pri:#4db3ea;--pri2:#0a6aa1;--chip:#223244;--warn:#ff8a5c;--tag:#3a3118;--bd:#263446}
:root{--red:#d62828;--gr:#2b9348}@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--red:#ff6b6b;--gr:#4cc779}}:root[data-theme="dark"]{--red:#ff6b6b;--gr:#4cc779}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--tx);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;padding-bottom:84px}
header{background:var(--pri2);color:#fff;padding:6px 12px;display:flex;flex-direction:column;gap:4px;height:64px;position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
header b{font-size:15px;line-height:20px;text-align:center}
header span{font-size:11px;opacity:.85}
.tabs{display:flex;gap:4px}.tabs button{flex:1}
.tabs button{border:0;background:transparent;color:#fff;font-size:12px;padding:5px 9px;border-radius:14px;opacity:.8}
.tabs .on{background:#fff;color:var(--pri2);opacity:1;font-weight:600}
.tools{padding:8px 10px 4px;position:sticky;top:calc(64px + env(safe-area-inset-top,0px));background:var(--bg);z-index:4}
.tools input{width:100%;padding:9px 12px;border-radius:10px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font-size:14px}
.chips{display:flex;gap:6px;margin-top:7px;overflow-x:auto}
.chips button{border:0;background:var(--chip);color:var(--tx);padding:6px 12px;border-radius:16px;font-size:12px;white-space:nowrap}
.chips .on{background:var(--pri);color:#fff}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;padding:6px 10px}
.p{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:7px 8px;text-align:left;color:var(--tx);position:relative;min-height:84px;display:flex;flex-direction:column;gap:2px}
.p:active{transform:scale(.97)}
.p .e{font-size:18px;line-height:1}
.p .n{font-size:12px;font-weight:600;line-height:1.15}
.p .pr{font-size:13px;font-weight:700;color:var(--red);margin-top:auto}
.p .pr small{font-size:10px;color:var(--mut);font-weight:500}
.p .st{font-size:10px;color:var(--mut)}
.p .st.low{color:var(--warn);font-weight:700}
.p .q{position:absolute;top:5px;right:6px;background:var(--pri);color:#fff;font-size:10px;font-weight:700;border-radius:9px;padding:1px 6px}
.bar{position:fixed;left:0;right:0;bottom:0;background:var(--card);border-top:1px solid var(--bd);padding:8px 12px calc(8px + env(safe-area-inset-bottom,0px));display:flex;align-items:center;gap:10px;z-index:8}
.bar .info{flex:1;font-size:12px;color:var(--mut)}
.bar .info b{display:block;font-size:17px;color:var(--tx)}
.btn{border:0;border-radius:10px;padding:11px 16px;font-size:14px;font-weight:700}
.btn.pri{background:var(--pri);color:#fff}
.btn.sec{background:var(--chip);color:var(--tx)}
.btn:disabled{opacity:.4}
.shade{position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:9;display:none;align-items:flex-end}
.shade.open{display:flex}
.sheet{background:var(--card);width:100%;border-radius:16px 16px 0 0;padding:16px 16px calc(16px + env(safe-area-inset-bottom,0px));max-height:75vh;overflow:auto}
.sheet h3{margin:0 0 4px;font-size:16px}
.sheet .sub{color:var(--mut);font-size:12px;margin-bottom:12px}
.qr{display:flex;gap:6px;margin-bottom:10px}
.qr button{flex:1}
.num{width:100%;font-size:26px;text-align:center;padding:10px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
.tot{text-align:center;margin:8px 0 12px;font-size:14px;color:var(--mut)}
.row2{display:flex;gap:8px}.row2 .btn{flex:1}
.it{display:flex;align-items:center;gap:8px;padding:8px 0;border-bottom:1px solid var(--bd);font-size:13px}
.it .t{flex:1}.it .t small{display:block;color:var(--mut)}
.it button{border:0;background:var(--chip);color:var(--tx);width:28px;height:28px;border-radius:8px;font-size:15px}
.big{font-size:18px;font-weight:800;display:flex;justify-content:space-between;margin:12px 0}
.ok{text-align:center;padding:20px 0;font-size:15px}
.kpis{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;padding:10px 10px 0}.k{background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:8px}.k small{font-size:10px;color:var(--mut)}.k b{display:block;font-size:15px;margin-top:2px}.k.w b{color:var(--warn)}
.ir{display:flex;align-items:center;gap:10px;background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:9px 10px;margin:0 10px 6px;width:calc(100% - 20px);color:var(--tx);text-align:left;font:inherit}.ir .t{flex:1;font-size:13px;font-weight:600}.ir .t small{display:block;font-weight:400;color:var(--mut);font-size:11px}.ir .em{font-size:22px}.bar2{height:5px;background:var(--chip);border-radius:3px;margin-top:6px;overflow:hidden}.bar2 i{display:block;height:100%;background:var(--pri)}.bar2.low i{background:var(--warn)}.ir .s{text-align:right;font-size:14px;font-weight:700}.ir .s.low{color:var(--warn)}.ir .s small{display:block;font-size:10px;color:var(--mut);font-weight:400}
.add{margin:8px 10px;width:calc(100% - 20px)}.f{display:block;font-size:12px;color:var(--mut);margin:10px 0 3px}.inp{width:100%;padding:10px;font-size:16px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
.det{margin:-4px 10px 8px;padding:8px 12px;background:var(--chip);border-radius:0 0 10px 10px;font-size:12px}.det div{display:flex;justify-content:space-between;padding:2px 0}.det .tl{border-top:1px solid var(--bd);margin-top:4px;padding-top:5px;font-weight:700}.ir .hr{font-size:12px;color:var(--mut);min-width:48px}
.rd{color:var(--red);font-weight:700}.gr{color:var(--gr)}
.seg{display:flex;background:var(--chip);border-radius:10px;padding:3px;margin-bottom:10px}.seg button{flex:1;border:0;background:transparent;color:var(--tx);padding:8px;border-radius:8px;font-size:13px}.seg .on{background:var(--card);font-weight:700;box-shadow:0 1px 3px rgba(0,0,0,.2)}
.tk{background:#fff;color:#111;font:12px/1.35 monospace;padding:10px;border-radius:6px;overflow:auto;white-space:pre;border:1px dashed #999;margin:8px 0}#ticket{display:none}
@media print{body>*:not(#ticket){display:none!important}body{padding:0;background:#fff}#ticket{display:block!important;white-space:pre;font:12px/1.3 monospace;color:#000}@page{margin:2mm}}
.lg{width:24px;height:24px;vertical-align:-6px;margin-right:6px}#toast{position:fixed;left:50%;transform:translateX(-50%);bottom:96px;background:#222;color:#fff;padding:9px 14px;border-radius:10px;font-size:13px;z-index:20;display:none;max-width:90%;text-align:center}
.empty{padding:30px;text-align:center;color:var(--mut);font-size:13px}
</style>
</head>
<body>
<header><b><svg class="lg" viewBox="0 0 48 48"><circle cx="24" cy="24" r="24" fill="#e8f1f8"/><path d="M24 8C14 8 11 20 10 30L8 44H40L38 30C37 20 34 8 24 8Z" fill="#1e5aa8"/><path d="M17 32H31L34 44H14Z" fill="#fff"/><path d="M24 11C17 11 16 18 16 22C16 26 18 29 20 31H28C30 29 32 26 32 22C32 18 31 11 24 11Z" fill="#fff"/><ellipse cx="24" cy="20" rx="5.5" ry="7" fill="#f3d3b5"/><ellipse cx="24" cy="37" rx="2.5" ry="4" fill="#f3d3b5"/><circle cx="24" cy="17" r="13" fill="none" stroke="#f4b400" stroke-width="1.6"/></svg>Lácteos Rancho las María<svg class="lg" style="margin:0 0 0 6px" viewBox="0 0 48 48"><circle cx="24" cy="24" r="24" fill="#e8f1f8"/><path d="M24 8C14 8 11 20 10 30L8 44H40L38 30C37 20 34 8 24 8Z" fill="#1e5aa8"/><path d="M17 32H31L34 44H14Z" fill="#fff"/><path d="M24 11C17 11 16 18 16 22C16 26 18 29 20 31H28C30 29 32 26 32 22C32 18 31 11 24 11Z" fill="#fff"/><ellipse cx="24" cy="20" rx="5.5" ry="7" fill="#f3d3b5"/><ellipse cx="24" cy="37" rx="2.5" ry="4" fill="#f3d3b5"/><circle cx="24" cy="17" r="13" fill="none" stroke="#f4b400" stroke-width="1.6"/></svg></b>
<div class="tabs" id="tabs"><button class="on" data-t="pos">Caja</button><button data-t="inv">Inventario</button><button data-t="hist">Historial</button></div></header>
<div id="pos"><div class="tools"><input id="q" type="search" placeholder="Buscar producto…">
<div class="chips" id="chips"></div></div>
<div class="grid" id="grid"></div>

<div class="bar"><div class="info">Carrito · <span id="cnt">0</span> items<b id="tot">C$ 0.00</b></div>
<button class="btn sec" id="ver">Ver</button><button class="btn pri" id="cobrar">Cobrar</button></div></div>
<div id="inv" style="display:none"><div class="kpis" id="kpis"></div><div class="tools"><input id="iq" type="search" placeholder="Buscar en inventario…"></div><div id="ilist"></div><button class="btn pri add" id="nuevo">+ Nuevo producto</button><div class="row2" style="margin:0 10px 12px"><button class="btn sec" id="ixl">📤 Exportar Excel</button><button class="btn sec" id="iim">📥 Importar Excel</button></div><input type="file" id="ifile" accept=".xlsx,.xls,.csv" style="display:none"></div>
<div id="hist" style="display:none"><div class="kpis" id="hk"></div><div class="chips" id="hf" style="padding:10px 10px 0"></div><div class="row2" style="padding:8px 10px"><button class="btn sec" id="hcierre">🧾 Cierre de caja</button><button class="btn sec" id="hxl">📤 Ventas a Excel</button></div><div id="hl"></div></div>

<div class="shade" id="sh1"><div class="sheet" id="wsheet"></div></div>
<div class="shade" id="sh2"><div class="sheet" id="csheet"></div></div>
<div class="shade" id="sh3"><div class="sheet" id="isheet"></div></div>
<div id="ticket"></div><div id="toast"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script>
var P=[
{id:1,n:'Queso Fresco',e:'🧀',p:110,s:25,u:'lb',c:'Quesos'},
{id:2,n:'Queso Ahumado',e:'🧀',p:130,s:18,u:'lb',c:'Quesos'},
{id:3,n:'Queso Seco',e:'🧀',p:145,s:20,u:'lb',c:'Quesos'},
{id:4,n:'Quesillo Mozarela',e:'🧀',p:125,s:14,u:'lb',c:'Quesos'},
{id:5,n:'Queso para Freír',e:'🍳',p:120,s:20.5,u:'lb',c:'Quesos'},
{id:6,n:'Queso con Chile',e:'🌶️',p:135,s:12.89,u:'lb',c:'Quesos'},
{id:7,n:'Quesillo',e:'🥟',p:100,s:15,u:'lb',c:'Quesos'},
{id:8,n:'Leche Agria',e:'🥛',p:25,s:30,u:'vaso',c:'Bebidas'},
{id:9,n:'Crema',e:'🍶',p:45,s:3.5,u:'lb',c:'Cremas'}
];
var K={1:85,2:100,3:115,4:95,5:92,6:105,7:78,8:16,9:32};P.forEach(function(x){x.k=K[x.id]});
var cats=['Todos','Quesos','Cremas','Bebidas'],cat='Todos',cart={},cur=null;
var $=function(i){return document.getElementById(i)};
var m=function(n){return 'C$ '+n.toFixed(2)};
function find(id){return P.filter(function(x){return x.id==id})[0]}
function chips(){$('chips').innerHTML=cats.map(function(c){return '<button class="'+(c==cat?'on':'')+'" data-c="'+c+'">'+c+'</button>'}).join('')}
function grid(){
 var t=$('q').value.toLowerCase();
 var l=P.filter(function(x){return (cat=='Todos'||x.c==cat)&&x.n.toLowerCase().indexOf(t)>-1});
 $('grid').innerHTML=l.length?l.map(function(x){
  var low=x.s<=15,q=cart[x.id];
  return '<button class="p" data-id="'+x.id+'">'+(q?'<span class="q">'+fq(q)+'</span>':'')+
  '<span class="e">'+x.e+'</span><span class="n">'+x.n+'</span>'+
  '<span class="pr">'+m(x.p).replace('C$ ','C$')+'<small>/'+x.u+'</small></span>'+
  '<span class="st'+(low?' low':'')+'">'+x.s+' '+x.u+'</span></button>'}).join(''):'<div class="empty" style="grid-column:1/-1">Sin resultados</div>';
}
function totals(){var t=0,c=0;for(var k in cart){t+=cart[k]*find(k).p;c++}$('tot').textContent=m(t);$('cnt').textContent=c;return t}
function open(s){$(s).classList.add('open')}function close(s){$(s).classList.remove('open')}
function weigh(x){
 cur=x;
 $('wsheet').innerHTML='<h3>'+x.e+' '+x.n+'</h3><div class="sub">'+m(x.p)+' / '+x.u+' · disponible '+x.s+' '+x.u+'</div>'+
 '<div class="seg"><button class="on" data-mode="q">Por '+x.u+'</button><button data-mode="m">Por monto C$</button></div><div class="qr" id="wq"></div>'+
 '<input class="num" id="w" type="number" inputmode="decimal" step="0.01" placeholder="0.00">'+
 '<div class="tot" id="wt">Subtotal: C$ 0.00</div>'+
 '<div class="row2"><button class="btn sec" id="wc">Cancelar</button><button class="btn pri" id="wa">Agregar</button></div>';
 wm='q';wmode();open('sh1');
}
$('chips').onclick=function(e){var c=e.target.getAttribute('data-c');if(c){cat=c;chips();grid()}};
$('q').oninput=grid;
$('grid').onclick=function(e){var b=e.target.closest('.p');if(!b)return;var x=find(b.getAttribute('data-id'));
 if(x.u=='lb')weigh(x);else{cart[x.id]=(cart[x.id]||0)+1;grid();totals()}};
$('wsheet').onclick=function(e){
 var v=e.target.getAttribute('data-v');
 if(v){$('w').value=v;$('w').dispatchEvent(new Event('input',{bubbles:true}))}
 if(e.target.getAttribute('data-mode')){wm=e.target.getAttribute('data-mode');wmode()}
 if(e.target.id=='wc')close('sh1');
 if(e.target.id=='wa'){var n=wq();if(n>0){cart[cur.id]=Math.round(((cart[cur.id]||0)+n)*10000)/10000;close('sh1');grid();totals()}}
};
$('wsheet').oninput=function(e){if(e.target.id=='w'){var n=parseFloat(e.target.value)||0;$('wt').textContent=wm=='m'?'= '+fq(wq())+' '+cur.u+' de '+cur.n:'Subtotal: '+m(n*cur.p)}};
function cartView(done){
 var h;
 if(done){h='<div class="ok">✅ Venta registrada<br><b>'+done+'</b></div>'+(tk?'<pre class="tk">'+tk+'</pre><button class="btn sec" style="width:100%;margin-bottom:8px" id="prt">🖨️ Imprimir ticket</button>':'')+'<button class="btn pri" style="width:100%" id="cx">Nueva venta</button>'}
 else{var ks=Object.keys(cart);
  h='<h3>Carrito</h3><div class="sub">Toca − o + para ajustar</div>'+(ks.length?ks.map(function(k){var x=find(k),q=cart[k],st=x.u=='lb'?0.5:1;
   return '<div class="it"><div class="t">'+x.n+'<small>'+fq(q)+' '+x.u+' × '+m(x.p)+'</small></div><button data-a="-" data-k="'+k+'">−</button><button data-a="+" data-k="'+k+'">+</button><b>'+m(q*x.p)+'</b></div>'}).join(''):'<div class="empty">Carrito vacío</div>')+
  '<div class="big"><span>Total</span><span>'+m(totals())+'</span></div>'+(ks.length?'<div class="f" style="margin-top:0">Cliente paga con (C$)</div><input class="num" style="font-size:20px" id="pg" type="number" inputmode="decimal" placeholder="Digita el monto recibido"><div class="qr" style="margin-top:8px;flex-wrap:wrap">'+[20,50,100,200,500,1000].map(function(v){return '<button class="btn sec" style="padding:8px 4px" data-bill="'+v+'">'+v+'</button>'}).join('')+'<button class="btn sec" style="padding:8px 4px" data-bill="x">Exacto</button></div><div class="tot" id="vu"></div>':'')+'<button class="btn pri" style="width:100%;margin-bottom:8px" id="pay"'+(ks.length?'':' disabled')+'>🖨️ Cobrar e imprimir ticket</button><div class="row2"><button class="btn sec" id="cx">Cerrar</button><button class="btn pri" id="pay0"'+(ks.length?'':' disabled')+'>Cobrar sin ticket</button></div>'}
 $('csheet').innerHTML=h;open('sh2');
}
$('ver').onclick=function(){cartView()};
$('cobrar').onclick=function(){if(Object.keys(cart).length)cartView()};
$('csheet').onclick=function(e){
 var a=e.target.getAttribute('data-a'),k=e.target.getAttribute('data-k');
 if(a){var x=find(k),st=x.u=='lb'?0.5:1;cart[k]=Math.round((cart[k]+(a=='+'?st:-st))*100)/100;if(cart[k]<=0)delete cart[k];grid();totals();cartView()}
 if(e.target.id=='cx'){tk='';close('sh2')}
 if(e.target.id=='prt')prn();
 var bl=e.target.getAttribute('data-bill');if(bl){$('pg').value=bl=='x'?totals():bl;chg()}
 if(e.target.id=='pay'||e.target.id=='pay0'){var pr=e.target.id=='pay',t=m(totals()),pgv=$('pg')?parseFloat($('pg').value)||0:0;var its=[],stt=0;for(var k in cart){var z=find(k);its.push({n:z.n,e:z.e,u:z.u,q:cart[k],p:z.p,k:z.k});stt+=cart[k]*z.p}S.unshift({t:new Date(),items:its,total:stt,paid:pgv});
for(var k in cart){var y=find(k);y.s=Math.max(0,Math.round((y.s-cart[k])*100)/100)}cart={};sv();tk=pr?ticket(S[0]):'';grid();totals();cartView('Total cobrado: '+t+(pgv>0?'<br>Recibido: '+m(pgv)+'<br><span class="gr" style="font-size:22px">Vuelto: '+m(Math.max(0,pgv-stt))+'</span>':''));if(pr)prn()}
};
var LOW=15,ed=null;
function tab(t){$('pos').style.display=t=='pos'?'':'none';$('inv').style.display=t=='inv'?'':'none';$('hist').style.display=t=='hist'?'':'none';
 [].forEach.call($('tabs').children,function(b){b.className=b.getAttribute('data-t')==t?'on':''});if(t=='inv')invr();else if(t=='hist')histr();else{grid();totals()}}
$('tabs').onclick=function(e){var t=e.target.getAttribute('data-t');if(t)tab(t)};
function invr(){
 var t=$('iq').value.toLowerCase(),val=0,low=0;
 var cv=0;P.forEach(function(x){val+=x.s*x.p;cv+=x.s*x.k;if(x.s<=LOW)low++});
 $('kpis').innerHTML='<div class="k"><small>Valor a costo</small><b>C$'+Math.round(cv).toLocaleString('en-US')+'</b></div><div class="k'+(low?' w':'')+'"><small>Stock bajo</small><b>'+low+'</b></div><div class="k"><small>Ganancia pot.</small><b class="gr">C$'+Math.round(val-cv).toLocaleString('en-US')+'</b></div>';
 var l=P.filter(function(x){return x.n.toLowerCase().indexOf(t)>-1}).sort(function(a,b){return a.s-b.s});
 $('ilist').innerHTML=l.map(function(x){var lw=x.s<=LOW,pc=Math.min(100,x.s/40*100);
 return '<button class="ir" data-id="'+x.id+'"><span class="em">'+x.e+'</span><span class="t">'+x.n+'<small>Venta <span class="rd">'+m(x.p)+'</span> · Costo '+m(x.k)+' / '+x.u+'</small><div class="bar2'+(lw?' low':'')+'"><i style="width:'+pc+'%"></i></div></span><span class="s'+(lw?' low':'')+'">'+x.s+'<small>'+x.u+(lw?' · bajo':'')+'</small></span></button>'}).join('');
}
$('iq').oninput=invr;
$('ilist').onclick=function(e){var b=e.target.closest('.ir');if(b)editor(find(b.getAttribute('data-id')))};
$('nuevo').onclick=function(){editor(null)};
function editor(x){ed=x;var n=!x;
 $('isheet').innerHTML='<h3>'+(n?'Nuevo producto':x.e+' '+x.n)+'</h3><div class="sub">'+(n?'Completa los datos':'Ajusta existencias o precio')+'</div>'+
 (n?'<label class="f">Nombre</label><input class="inp" id="fn"><div class="row2"><div><label class="f">Emoji</label><input class="inp" id="fe" value="🧀"></div><div><label class="f">Se vende por</label><select class="inp" id="fu"><option>lb</option><option>vaso</option><option>unidad</option></select></div></div>':'')+'<label class="f">Categoría</label><select class="inp" id="fc">'+catopts(n?'':x.c)+'</select><input class="inp" id="fcn" placeholder="Nombre de la nueva categoría" style="display:none;margin-top:6px">'+
 '<label class="f">'+(n?'Stock inicial':'Stock actual ('+x.u+')')+'</label><input class="inp" id="fs" type="number" inputmode="decimal" step="0.01" value="'+(n?0:x.s)+'">'+
 (n?'':'<label class="f">Compra / entrada (+ '+x.u+')</label><input class="inp" id="fa" type="number" inputmode="decimal" step="0.01" placeholder="Digita la cantidad comprada">')+
 '<div class="row2"><div><label class="f">Costo (C$)</label><input class="inp" id="fk" type="number" inputmode="decimal" value="'+(n?'':x.k)+'"></div><div><label class="f">Precio venta (C$)</label><input class="inp" id="fp" type="number" inputmode="decimal" value="'+(n?'':x.p)+'"></div></div><div class="tot" id="fm"></div>'+
 '<div class="row2" style="margin-top:14px"><button class="btn sec" id="ic">Cancelar</button><button class="btn pri" id="is">Guardar</button></div>';open('sh3');mg()}
$('isheet').onclick=function(e){var a=e.target.getAttribute('data-add');
 if(a){$('fs').value=Math.round(((parseFloat($('fs').value)||0)+parseFloat(a))*100)/100}
 if(e.target.id=='ic')close('sh3');
 if(e.target.id=='is'){var s=Math.round((parseFloat($('fs').value)+($('fa')?parseFloat($('fa').value)||0:0))*100)/100,p=parseFloat($('fp').value),k=parseFloat($('fk').value);if(isNaN(s)||!(p>0)||isNaN(k)||k<0)return;
  var c=$('fc').value;if(c=='__new'){c=$('fcn').value.trim();if(!c)return;if(cats.indexOf(c)<0)cats.push(c)}
  if(ed){ed.s=s;ed.p=p;ed.k=k;ed.c=c}else{var nm=$('fn').value.trim();if(!nm)return;P.push({id:Date.now(),n:nm,e:$('fe').value||'🧀',p:p,k:k,s:s,u:$('fu').value,c:c})}
  close('sh3');chips();sv();invr()}};
function it(id,q){var x=find(id);return {n:x.n,e:x.e,u:x.u,q:q,p:x.p,k:x.k}}
function mk(h,mi,its,off){var d=new Date();d.setDate(d.getDate()-(off||0));d.setHours(h,mi,0,0);var t=0;its.forEach(function(i){t+=i.q*i.p});return {t:d,items:its,total:t}}
var S=[mk(10,5,[it(3,1.5),it(8,2)]),mk(9,40,[it(1,3),it(6,1),it(9,1)]),mk(8,15,[it(5,2)]),mk(16,30,[it(2,2),it(7,1.5)],1),mk(11,10,[it(1,4),it(8,3)],1),mk(15,0,[it(3,2)],3)],op=-1;
function hm(d){return d.toLocaleTimeString('es-NI',{hour:'2-digit',minute:'2-digit'})}
function histr(){
 $('hf').innerHTML=[['hoy','Hoy'],['ayer','Ayer'],['7','7 días'],['mes','Mes'],['todo','Todo']].map(function(a){return '<button class="'+(a[0]==hf?'on':'')+'" data-f="'+a[0]+'">'+a[1]+'</button>'}).join('');
 var tot=0,ut=0,SL=S.filter(inr);SL.forEach(function(s){tot+=s.total;s.items.forEach(function(x){ut+=x.q*(x.p-x.k)})});
 $('hk').innerHTML='<div class="k"><small>Vendido</small><b>C$'+Math.round(tot).toLocaleString('en-US')+'</b></div><div class="k"><small>Utilidad</small><b class="gr">C$'+Math.round(ut).toLocaleString('en-US')+'</b></div><div class="k"><small>Margen</small><b>'+(tot?Math.round(ut/tot*100):0)+'%</b></div>';
 $('hl').innerHTML=SL.length?S.map(function(s,i){if(!inr(s))return '';
  var sm=s.items.map(function(x){return fq(x.q)+' '+x.u+' '+x.n}).join(', ');
  return '<div data-i="'+i+'"><div class="ir"><span class="hr">'+(sd(s.t,new Date())?'':s.t.getDate()+'/'+(s.t.getMonth()+1)+'<br>')+hm(s.t)+'</span><span class="t" style="font-weight:500;font-size:12px">'+sm+'</span><span class="s">'+m(s.total)+'</span></div>'+
  (op==i?'<div class="det">'+s.items.map(function(x){return '<div><span>'+x.e+' '+fq(x.q)+' '+x.u+' × '+x.n+'</span><span>'+m(x.q*x.p)+'</span></div>'}).join('')+'<div class="tl"><span>Total</span><span>'+m(s.total)+'</span></div><div><span>Utilidad</span><b class="gr">'+m(s.items.reduce(function(a,x){return a+x.q*(x.p-x.k)},0))+'</b></div></div>':'')+'</div>'}).join(''):'<div class="empty">Aún no hay ventas hoy</div>';
}
$('hl').onclick=function(e){var r=e.target.closest('[data-i]');if(r){var i=+r.getAttribute('data-i');op=op==i?-1:i;histr()}};
var wm='q';
function fq(q){return Math.round(q*100)/100}
function wq(){var n=parseFloat($('w').value)||0;return wm=='m'?n/cur.p:n}
function wmode(){
 [].forEach.call($('wsheet').querySelectorAll('[data-mode]'),function(b){b.className=b.getAttribute('data-mode')==wm?'on':''});
 $('wq').innerHTML=(wm=='m'?[]:(cur.u=='lb'?[0.5,1,2,3]:[1,2,5,10])).map(function(v){return '<button class="btn sec" data-v="'+v+'">'+(wm=='m'?'C$'+v:v)+'</button>'}).join('');
 $('w').value='';try{$('w').focus()}catch(x){}$('w').placeholder=wm=='m'?'Monto en C$':'Cantidad en '+cur.u;$('wt').textContent='Subtotal: C$ 0.00'}
function mg(){if(!$('fp'))return;var p=parseFloat($('fp').value),k=parseFloat($('fk').value);
 $('fm').innerHTML=(p>0&&k>=0)?'Ganancia: <b class="gr">'+m(p-k)+'</b> por unidad ('+Math.round((p-k)/p*100)+'% de margen)':'Ingresa costo y precio'}
$('isheet').oninput=mg;
$('csheet').oninput=function(e){if(e.target.id=='pg')chg()};
function chg(){var t=totals(),v=parseFloat($('pg').value),el=$('vu'),ok=true;
 if(!(v>0)){el.innerHTML=''}
 else if(v+0.005<t){el.innerHTML='Falta <b class="rd">'+m(t-v)+'</b>';ok=false}
 else{el.innerHTML='Vuelto: <b class="gr" style="font-size:24px">'+m(Math.max(0,v-t))+'</b>'}
 $('pay').disabled=$('pay0').disabled=!ok}
$('isheet').onchange=function(e){if(e.target.id=='fc')$('fcn').style.display=e.target.value=='__new'?'':'none'};
function catopts(sel){return cats.slice(1).map(function(c){return '<option value="'+c+'"'+(c==sel?' selected':'')+'>'+c+'</option>'}).join('')+'<option value="__new">➕ Nueva categoría…</option>'}
var tk='',W=32,DL=new Array(33).join('-');
function lr(a,b){var s=W-a.length-b.length;return a+new Array(s>0?s+1:2).join(' ')+b}
function ce(a){return new Array(Math.max(0,Math.floor((W-a.length)/2))+1).join(' ')+a}
function ticket(s){var L=[ce('Lácteos Rancho las María'),ce(s.t.toLocaleDateString('es-NI')+' '+hm(s.t)),DL];
 s.items.forEach(function(x){L.push(x.n);L.push(lr('  '+fq(x.q)+' '+x.u+' x '+x.p.toFixed(2),(x.q*x.p).toFixed(2)))});
 L.push(DL);L.push(lr('TOTAL C$',s.total.toFixed(2)));if(s.paid>0){L.push(lr('RECIBIDO C$',s.paid.toFixed(2)));L.push(lr('VUELTO C$',Math.max(0,s.paid-s.total).toFixed(2)))}L.push('');L.push(ce('¡Gracias por su compra!'));return L.join('\n')}
function prn(){if(!tk)return;$('ticket').textContent=tk;try{window.print()}catch(x){}}
var hf='hoy';
function sd(a,b){return a.toDateString()==b.toDateString()}
function inr(s){var n=new Date(),d=s.t;if(hf=='todo')return true;if(hf=='hoy')return sd(d,n);if(hf=='ayer'){var y=new Date();y.setDate(n.getDate()-1);return sd(d,y)}if(hf=='7')return n-d<7*864e5;return d.getMonth()==n.getMonth()&&d.getFullYear()==n.getFullYear()}
$('hf').onclick=function(e){var f=e.target.getAttribute('data-f');if(f){hf=f;op=-1;histr()}};
$('hcierre').onclick=cierre;$('hxl').onclick=expV;$('ixl').onclick=expI;
$('iim').onclick=function(){$('ifile').click()};
$('ifile').onchange=function(e){if(e.target.files[0])impI(e.target.files[0]);e.target.value=''};
function toast(t){var e=$('toast');e.textContent=t;e.style.display='block';setTimeout(function(){e.style.display='none'},3000)}
function sv(){try{localStorage.setItem('rm1',JSON.stringify({P:P,S:S,cats:cats}))}catch(x){}}
(function(){try{var d=JSON.parse(localStorage.getItem('rm1')||'null');if(d&&d.P){P=d.P;S=d.S.map(function(s){s.t=new Date(s.t);return s});cats=d.cats}}catch(x){}})();
function hasX(){if(typeof XLSX=='undefined'){toast('Excel necesita internet la primera vez');return false}return true}
function expV(){if(!hasX())return;var R=[];S.filter(inr).forEach(function(s){s.items.forEach(function(x){R.push({Fecha:s.t.toLocaleDateString('es-NI'),Hora:hm(s.t),Producto:x.n,Cantidad:fq(x.q),Unidad:x.u,'Precio venta':x.p,Costo:x.k,Total:+(x.q*x.p).toFixed(2),Utilidad:+(x.q*(x.p-x.k)).toFixed(2)})})});
 if(!R.length)return toast('No hay ventas en este rango');var wb=XLSX.utils.book_new();XLSX.utils.book_append_sheet(wb,XLSX.utils.json_to_sheet(R),'Ventas');XLSX.writeFile(wb,'ventas_'+hf+'.xlsx')}
function expI(){if(!hasX())return;var R=P.map(function(x){return {Producto:x.n,Emoji:x.e,'Categoría':x.c,Unidad:x.u,Costo:x.k,Precio:x.p,Stock:x.s}});var wb=XLSX.utils.book_new();XLSX.utils.book_append_sheet(wb,XLSX.utils.json_to_sheet(R),'Inventario');XLSX.writeFile(wb,'inventario.xlsx')}
function impI(f){if(!hasX())return;var r=new FileReader();r.onload=function(){try{var wb=XLSX.read(r.result,{type:'array'}),rows=XLSX.utils.sheet_to_json(wb.Sheets[wb.SheetNames[0]]),a=0,u=0;
 rows.forEach(function(o){var n=String(o['Producto']||'').trim(),p=+o['Precio'],k=+o['Costo'],s=+o['Stock'],c=String(o['Categoría']||'').trim();if(!n||isNaN(p))return;
  var x=P.filter(function(y){return y.n.toLowerCase()==n.toLowerCase()})[0];if(c&&cats.indexOf(c)<0)cats.push(c);
  if(x){x.p=p;if(!isNaN(k))x.k=k;if(!isNaN(s))x.s=s;if(c)x.c=c;u++}else{P.push({id:Date.now()+a,n:n,e:o['Emoji']||'🧀',p:p,k:isNaN(k)?0:k,s:isNaN(s)?0:s,u:o['Unidad']||'lb',c:c||cats[1]});a++}});
 sv();chips();invr();toast(a+' nuevos, '+u+' actualizados')}catch(x){toast('Archivo no válido')}};r.readAsArrayBuffer(f)}
var cz={};
function cierre(){var d=S.filter(function(s){return sd(s.t,new Date())}),tot=0,ut=0;d.forEach(function(s){tot+=s.total;s.items.forEach(function(x){ut+=x.q*(x.p-x.k)})});cz={n:d.length,tot:tot,ut:ut,f:0,c:null};
 $('isheet').innerHTML='<h3>🧾 Cierre de caja</h3><div class="sub">'+new Date().toLocaleDateString('es-NI')+'</div><div class="it"><div class="t">Ventas del día</div><b>'+d.length+'</b></div><div class="it"><div class="t">Total vendido</div><b>'+m(tot)+'</b></div><div class="it"><div class="t">Utilidad</div><b class="gr">'+m(ut)+'</b></div>'+
 '<label class="f">Fondo inicial de caja (C$)</label><input class="inp" id="cf" type="number" inputmode="decimal" placeholder="0.00"><div class="it"><div class="t">Efectivo esperado en caja</div><b id="ce2">'+m(tot)+'</b></div>'+
 '<label class="f">Efectivo contado (C$)</label><input class="inp" id="cc" type="number" inputmode="decimal" placeholder="Digita lo que contaste"><div class="tot" id="cd"></div>'+
 '<div class="row2" style="margin-top:10px"><button class="btn sec" id="cx2">Cerrar</button><button class="btn pri" id="cpr">🖨️ Imprimir cierre</button></div>';open('sh3')}
function cd(){var f=parseFloat($('cf').value)||0,c=parseFloat($('cc').value),e=cz.tot+f;cz.f=f;cz.c=isNaN(c)?null:c;$('ce2').textContent=m(e);
 $('cd').innerHTML=isNaN(c)?'':(Math.abs(c-e)<0.005?'<b class="gr">✓ La caja cuadra</b>':(c>e?'Sobrante: <b class="gr">'+m(c-e)+'</b>':'Faltante: <b class="rd">'+m(e-c)+'</b>'))}
function cierreTxt(){var e=cz.tot+cz.f,L=[ce('Cierre de caja'),ce('Lácteos Rancho las María'),ce(new Date().toLocaleDateString('es-NI')+' '+hm(new Date())),DL,lr('Ventas',String(cz.n)),lr('Total vendido',cz.tot.toFixed(2)),lr('Utilidad',cz.ut.toFixed(2)),lr('Fondo inicial',cz.f.toFixed(2)),lr('Esperado en caja',e.toFixed(2))];
 if(cz.c!==null){L.push(lr('Contado',cz.c.toFixed(2)));L.push(lr('Diferencia',(cz.c-e).toFixed(2)))}L.push(DL);return L.join('\n')}
$('isheet').addEventListener('input',function(e){if(e.target.id=='cf'||e.target.id=='cc')cd()});
$('isheet').addEventListener('click',function(e){if(e.target.id=='cx2')close('sh3');if(e.target.id=='cpr'){tk=cierreTxt();prn()}});
if('serviceWorker' in navigator&&location.protocol.indexOf('http')==0){navigator.serviceWorker.register('sw.js').catch(function(){})}
chips();grid();totals();
</script>
</body>
</html>
