<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Segundo teorema de traslación paso a paso</title>
<meta name="claude:search" content="Solucionador de ecuaciones diferenciales con la transformada de Laplace y el segundo teorema de traslación. Se ingresa una EDO de primer o segundo orden con escalón unitario y se avanza paso a paso, con una gráfica animada en cada paso.">
<link href="https://fonts.googleapis.com/css2?family=Literata:opsz,wght@7..72,400;7..72,700&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef2f8;--card:#fff;--ink:#172447;--mut:#5d6a89;--line:#cdd6e8;--a:#c2186a;--b:#0a7f8c;--c:#b26a00;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#0f1730;--card:#18223f;--ink:#e8edfa;--mut:#9fabc9;--line:#33406a;--a:#ff6fb0;--b:#4fd1d9;--c:#f4b453;color-scheme:dark}}
:root[data-theme=dark]{--bg:#0f1730;--card:#18223f;--ink:#e8edfa;--mut:#9fabc9;--line:#33406a;--a:#ff6fb0;--b:#4fd1d9;--c:#f4b453;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Literata,Georgia,serif}
main{max-width:1100px;margin:auto;padding:20px}
h1{font-size:1.7rem;line-height:1.2;margin:0 0 4px}h2{font-size:1.15rem;margin:0 0 8px}p{margin:6px 0}
section{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px;margin-top:16px;min-width:0}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:end;margin-top:10px}
label{display:grid;font-size:.85rem;color:var(--mut)}
input,select,button{font:inherit;color:var(--ink);background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:6px 10px}
input{width:88px}button{cursor:pointer}button.p{background:var(--ink);color:var(--card)}button[aria-current=step]{border-color:var(--a);box-shadow:inset 0 -3px var(--a)}button:disabled{opacity:.4}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,420px),1fr));gap:16px;align-items:start}
.m{overflow-x:auto;overflow-y:hidden;padding:6px 0;font-size:1.1rem}
canvas{width:100%;height:340px;display:block}
#leg span{margin-right:14px;font-size:.85rem;white-space:nowrap}
#err{color:var(--a)}
</style>
</head>
<body>
<main>
<h1>Segundo teorema de traslación</h1>
<p>Resuelve EDO con escalón unitario y observa cómo cambia la gráfica en cada paso.</p>
<div class="m" id="thm"></div>
<section>
<div class="row">
<label>Orden<select id="ord"><option value="2">y″ + b·y′ + c·y = f(t)</option><option value="1">y′ + b·y = f(t)</option></select></label>
<label>b<input id="b" type="number" step="any" value="0"></label>
<label class="o2">c<input id="c" type="number" step="any" value="4"></label>
<label>y(0)<input id="y0" type="number" step="any" value="0"></label>
<label class="o2">y′(0)<input id="y1" type="number" step="any" value="0"></label>
</div>
<p>f(t) = suma de términos K·g(t − a)·u(t − a). Deja K = 0 en el segundo si no lo usas.</p>
<div id="terms"></div>
<div class="row"><button class="p" id="go">Resolver</button><span>Ejemplos:</span><button data-ex="0">Escalón</button><button data-ex="1">Pulso</button><button data-ex="2">Seno retrasado</button></div>
<p id="err" role="alert"></p>
</section>
<div class="grid">
<section>
<div class="row" id="nav" style="margin:0 0 12px"></div>
<div id="step" aria-live="polite"></div>
<div class="row"><button id="prev">Anterior</button><button class="p" id="next">Siguiente paso</button></div>
</section>
<section>
<h2 id="gt"></h2>
<canvas id="cv" role="img" aria-label="Gráfica del paso actual"></canvas>
<div id="leg"></div>
<div class="row"><button id="rep">Repetir animación</button></div>
</section>
</div>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const TYPES={one:'1',t:'t',t2:'t²',exp:'e^(kt)',sin:'sin(ωt)',cos:'cos(ωt)'};
$('terms').innerHTML=[0,1].map(i=>`<div class="row"><label>K${i+1}<input id="K${i}" type="number" step="any" value="${i?0:1}"></label><label>g(t)<select id="g${i}">${Object.entries(TYPES).map(([k,v])=>`<option value="${k}">${v}</option>`).join('')}</select></label><label>k u ω<input id="w${i}" type="number" step="any" value="1"></label><label>a (retraso)<input id="a${i}" type="number" step="any" min="0" value="${i?4:2}"></label></div>`).join('');
const tex=(s)=>window.katex?katex.renderToString(s,{displayMode:true,output:'mathml',throwOnError:false}):s;

/* números complejos y fracciones parciales */
const add=(x,y)=>[x[0]+y[0],x[1]+y[1]],mul=(x,y)=>[x[0]*y[0]-x[1]*y[1],x[0]*y[1]+x[1]*y[0]],inv=x=>{const d=x[0]**2+x[1]**2;return[x[0]/d,-x[1]/d]};
const smul=(p,q,m)=>Array.from({length:m},(_,n)=>{let s=[0,0];for(let i=0;i<=n;i++)s=add(s,mul(p[i]||[0,0],q[n-i]||[0,0]));return s});
function merge(list){const o=[];for(const[r,m]of list){const f=o.find(q=>Math.hypot(q.r[0]-r[0],q.r[1]-r[1])<1e-6);f?f.m+=m:o.push({r,m})}return o}
function partial(num,roots){const out=[];roots.forEach((R,i)=>{const m=R.m;let s=[[0,0]];for(let k=num.length-1;k>=0;k--){s=smul(s,[R.r,[1,0]],m);s[0]=add(s[0],[num[k],0])}
roots.forEach((Q,j)=>{if(i==j)return;const d=inv(add(R.r,[-Q.r[0],-Q.r[1]]));let c=d;const g=[];for(let n=0;n<m;n++){g.push(c);c=mul(c,[-d[0],-d[1]])}for(let e=0;e<Q.m;e++)s=smul(s,g,m)});
for(let k=1;k<=m;k++)if(Math.hypot(...s[m-k])>1e-9)out.push({r:R.r,k,A:s[m-k]})});return out}
function timeTerms(pf){const o=[];for(const{r,k,A}of pf){let f=1;for(let i=2;i<k;i++)f*=i;const[al,be]=r;if(be<-1e-9)continue;const push=(c,trig)=>Math.abs(c)>1e-9&&o.push({c:c/f,p:k-1,al,be,trig});if(be>1e-9){push(2*A[0],'cos');push(-2*A[1],'sin')}else push(A[0],'')}return o}
const ev=(T,t)=>T.reduce((s,x)=>s+x.c*t**x.p*Math.exp(x.al*t)*(x.trig?Math[x.trig](x.be*t):1),0);
const evS=(pf,s)=>pf.reduce((v,{r,k,A})=>{let q=A;const d=inv([s-r[0],-r[1]]);for(let i=0;i<k;i++)q=mul(q,d);return v+q[0]},0);

/* escritura TeX */
function num(x){if(Math.abs(x)<1e-9)return'0';for(let d=1;d<=400;d++){const n=Math.round(x*d);if(Math.abs(x-n/d)<1e-9)return d==1?''+n:(n<0?'-':'')+`\\tfrac{${Math.abs(n)}}{${d}}`}return''+ +x.toFixed(4)}
const term=(c,body)=>!body?num(c):Math.abs(c-1)<1e-9?body:Math.abs(c+1)<1e-9?'-'+body:num(c)+body;
const join=a=>a.length?a.reduce((s,x)=>s+(x[0]=='-'?x:'+'+x)):'0';
const poly=p=>join(p.map((c,i)=>Math.abs(c)<1e-9?'':term(c,i==0?'':i==1?'s':`s^{${i}}`)).filter(Boolean).reverse());
const lin=r=>Math.abs(r)<1e-9?'s':`(s${r<0?'+':'-'}${num(Math.abs(r))})`;
const pw=(x,k)=>k>1?`${x}^{${k}}`:x;
function pfTex(pf){return join(pf.filter(x=>x.r[1]>-1e-9).map(({r,k,A})=>{if(Math.abs(r[1])<1e-9){const d=pw(lin(r[0]),k);return(A[0]<0?'-':'')+`\\dfrac{${num(Math.abs(A[0]))}}{${d}}`}
let P=[[1,0]];const z=[-r[0],r[1]];for(let e=0;e<k;e++){const N=Array.from({length:P.length+1},()=>[0,0]);P.forEach((v,i)=>{N[i]=add(N[i],mul(v,z));N[i+1]=add(N[i+1],v)});P=N}
const q=Math.abs(r[0])<1e-9?'s^2':lin(r[0])+'^2';return`\\dfrac{${poly(P.map(v=>2*mul(A,v)[0]))}}{${pw(`(${q}+${num(r[1]**2)})`,k)}}`}))}
const inner=a=>a?`(t-${num(a)})`:'t';
const timeTex=(T,a=0)=>{const v=inner(a);return join(T.map(x=>{let b=x.p?pw(v,x.p):'';if(Math.abs(x.al)>1e-9)b+=`e^{${term(x.al,v)}}`;if(x.trig)b+=`\\${x.trig}\\left(${term(x.be,v)}\\right)`;return term(x.c,b)}))};

/* modelo */
function forcing({K,g,w}){
 const d={one:[[K],[[[0,0],1]],()=>1,v=>'',],t:[[K],[[[0,0],2]],t=>t,v=>v],t2:[[2*K],[[[0,0],3]],t=>t*t,v=>v+'^2'],exp:[[K],[[[w,0],1]],t=>Math.exp(w*t),v=>`e^{${term(w,v)}}`],sin:[[K*w],[[[0,Math.abs(w)],1],[[0,-Math.abs(w)],1]],t=>Math.sin(w*t),v=>`\\sin(${term(w,v)})`],cos:[[0,K],[[[0,Math.abs(w)],1],[[0,-Math.abs(w)],1]],t=>Math.cos(w*t),v=>`\\cos(${term(w,v)})`]}[g];
 return{num:d[0],poles:d[1],g:d[2],tex:d[3]}}
let steps=[],cur=0,prev=null,raf;
function solve(){
 $('err').textContent='';
 const o=+$('ord').value,v=id=>$(id).value.trim()===''?NaN:+$(id).value;
 const b=v('b'),c=o==2?v('c'):0,y0=v('y0'),y1=o==2?v('y1'):0;
 const T=[0,1].map(i=>({K:v('K'+i),g:$('g'+i).value,w:v('w'+i),a:v('a'+i)})).filter(x=>x.K!==0);
 if([b,c,y0,y1].some(isNaN)||T.some(x=>[x.K,x.w,x.a].some(isNaN)))return $('err').textContent='Completa todos los campos con números.';
 if(!T.length||T.some(x=>x.a<0||(x.w==0&&'exp sin cos'.includes(x.g))))return $('err').textContent='Usa al menos un K distinto de 0, con a ≥ 0 y k u ω distinto de 0.';
 let sys;if(o==1)sys=[[[-b,0],1]];else{let D=b*b-4*c;if(Math.abs(D)<1e-9)D=0;const q=Math.sqrt(Math.abs(D))/2;sys=D>=0?[[[-b/2+q,0],1],[[-b/2-q,0],1]]:[[[-b/2,q],1],[[-b/2,-q],1]]}
 const P=o==1?[b,1]:[c,b,1],Pt=poly(P),ic=o==1?[y0]:[y1+b*y0,y0];
 T.forEach(x=>{Object.assign(x,forcing(x));x.G=partial(x.num,merge(x.poles));x.H=partial(x.num,merge([...sys,...x.poles]));x.h=timeTerms(x.H);
  const den=x.poles.length==2?`s^2+${num(x.w**2)}`:pw(lin(x.poles[0][0][0]),x.poles[0][1]);x.Gt=`\\dfrac{${poly(x.num)}}{${den}}`;x.e=x.a?`e^{-${term(x.a,'s')}}`:''});
 const Yh=partial(ic,merge(sys)),yh=timeTerms(Yh);
 const u=(t,a)=>t>=a?1:0,sum=fn=>x=>T.reduce((s,q)=>s+fn(q,x),0);
 const f=sum((q,t)=>q.K*q.g(t-q.a)*u(t,q.a)),g0=sum((q,t)=>q.K*q.g(t));
 const F=sum((q,s)=>Math.exp(-q.a*s)*evS(q.G,s)),F0=sum((q,s)=>evS(q.G,s));
 const Fo=sum((q,s)=>Math.exp(-q.a*s)*evS(q.H,s)),Y=s=>evS(Yh,s)+Fo(s);
 const h=sum((q,t)=>ev(q.h,t)),hs=(t,p=1)=>sum((q,t)=>ev(q.h,t-q.a*p)*u(t,q.a*p))(t);
 const tmax=Math.max(...T.map(q=>q.a))+10,smin=Math.max(0,...[...sys,...T.flatMap(q=>q.poles)].map(p=>p[0][0]));
 const dt=[0,tmax],ds=[smin+.25,smin+4],marks=T.map(q=>q.a);
 const C=(fn,name,col,dash)=>({fn,name,col,dash});
 const lhs=join([o==2?"y''":"y'",b?term(b,o==2?"y'":'y'):'',o==2&&c?term(c,'y'):''].filter(Boolean));
 const fT=join(T.map(q=>{const g=q.tex(inner(q.a));return term(q.K,g+`u(t-${num(q.a)})`)}));
 const all=a=>join(a.filter(x=>x!=='0'));
 const sol=all([yh.length?timeTex(yh):'0',...T.map(q=>`\\left[${timeTex(q.h,q.a)}\\right]u(t-${num(q.a)})`)]);
 steps=[
 {n:'Función forzante',p:'Cada término ya está escrito como g(t − a)·u(t − a): vale cero antes de t = a y luego empieza g desplazada.',m:[lhs+'='+fT,`y(0)=${num(y0)}`+(o==2?`,\\quad y'(0)=${num(y1)}`:'')],d:dt,c:[C(f,'f(t) desplazada','a'),C(g0,'g(t) sin desplazar','mut',1)],marks},
 {n:'Transformar f(t)',p:'Se aplica el teorema a cada término: se transforma g(t) y se multiplica por e^(−as). La gráfica ahora está en el dominio s.',m:T.map((q,i)=>`g_{${i+1}}(t)\\;\\Rightarrow\\; G_{${i+1}}(s)=${q.Gt},\\quad \\mathcal L\\{g_{${i+1}}(t-${num(q.a)})u(t-${num(q.a)})\\}=${q.e}${q.Gt}`),d:ds,c:[C(F,'F(s) con e^(−as)','a'),C(F0,'G(s) sin el factor','mut',1)]},
 {n:'Despejar Y(s)',p:'Se transforma el lado izquierdo con las condiciones iniciales y se despeja Y(s). Al dividir entre el polinomio característico, la curva cambia.',m:[`(${Pt})\\,Y(s)-(${poly(ic)})=${join(T.map(q=>q.e+q.Gt))}`,`Y(s)=\\dfrac{${poly(ic)}}{${Pt}}+${T.map(q=>q.e+`\\dfrac{1}{${Pt}}\\cdot ${q.Gt}`).join('+')}`],d:ds,c:[C(Y,'Y(s)','a'),C(F,'F(s)','mut',1)]},
 {n:'Fracciones parciales',p:'Se descompone cada parte sin tocar la exponencial: H(s) es lo que acompaña a e^(−as).',m:[`Y_0(s)=${pfTex(Yh)}`,...T.map((q,i)=>`H_{${i+1}}(s)=${pfTex(q.H)}`)],d:ds,c:[C(Y,'Y(s) total','a'),C(s=>evS(Yh,s),'condiciones iniciales','b',1),C(Fo,'parte forzada','c',1)]},
 {n:'Inversa sin desplazar',p:'Primero se ignora la exponencial y se calcula la inversa de cada H(s). Volvemos al dominio t.',m:[`y_0(t)=${timeTex(yh)}`,...T.map((q,i)=>`h_{${i+1}}(t)=${timeTex(q.h)}`)],d:dt,c:[C(h,'h(t), suma sin desplazar','a'),C(t=>ev(yh,t),'y₀(t)','b',1)]},
 {n:'Desplazar',p:'Ahora actúa la exponencial: se cambia t por t − a y se multiplica por u(t − a). Mira cómo la curva se mueve hacia la derecha.',m:T.map((q,i)=>`\\mathcal L^{-1}\\{${q.e}H_{${i+1}}(s)\\}=\\left[${timeTex(q.h,q.a)}\\right]u(t-${num(q.a)})`),d:dt,c:[C(hs,'h(t − a)·u(t − a)','a'),C(h,'h(t) original','mut',1)],marks,shift:1},
 {n:'Solución',p:'Se suman la respuesta a las condiciones iniciales y las respuestas desplazadas.',m:[`y(t)=${sol}`],d:dt,c:[C(t=>ev(yh,t)+hs(t),'y(t)','a'),C(t=>ev(yh,t),'condiciones iniciales','b',1),C(hs,'parte forzada','c',1)],marks}];
 prev=null;show(0)}

function show(i){cur=i;const s=steps[i];
 $('nav').innerHTML=steps.map((x,j)=>`<button data-i="${j}" aria-label="Paso ${j+1}: ${x.n}" ${j==i?'aria-current="step"':''}>${j+1}</button>`).join('');
 $('step').innerHTML=`<h2>${i+1}. ${s.n}</h2><p>${s.p}</p>`+s.m.map(m=>`<div class="m">${tex(m)}</div>`).join('');
 $('gt').textContent=s.d[0]?'Dominio s':'Dominio t';
 $('leg').innerHTML=s.c.map(c=>`<span style="color:var(--${c.col})">${c.dash?'┅':'━'} ${c.name}</span>`).join('');
 $('prev').disabled=!i;$('next').disabled=i==steps.length-1;animate()}

function animate(){cancelAnimationFrame(raf);const s=steps[cur],N=500,[x0,x1]=s.d,xs=Array.from({length:N},(_,i)=>x0+(x1-x0)*i/(N-1));
 const data=s.c.map(c=>xs.map(x=>c.fn(x)));
 let all=data.flat().filter(isFinite).sort((a,b)=>a-b);if(x0)all=all.slice(all.length*.02|0,all.length*.97|0);
 let lo=Math.min(0,all[0]),hi=Math.max(0,all[all.length-1]);const pad=(hi-lo)*.1||1;lo-=pad;hi+=pad;
 const from=prev&&prev.dom==x0?prev:null,t0=performance.now(),dur=matchMedia('(prefers-reduced-motion:reduce)').matches?1:s.shift?2400:1200;
 const frame=now=>{const k=Math.min(1,(now-t0)/dur),p=k*k*(3-2*k);
  let main=data[0],l=lo,h=hi,reveal=1;
  if(s.shift)main=xs.map(x=>s.c[0].fn(x,p));
  else if(from){main=main.map((y,i)=>from.y[i]+(y-from.y[i])*p);l=from.lo+(lo-from.lo)*p;h=from.hi+(hi-from.hi)*p}
  else reveal=p;
  draw(s,xs,[main,...data.slice(1)],l,h,reveal);
  prev={dom:x0,y:main,lo:l,hi:h};if(k<1)raf=requestAnimationFrame(frame)};
 frame(t0)}

function draw(s,xs,data,lo,hi,reveal){const cv=$('cv'),r=devicePixelRatio||1,W=cv.clientWidth,H=cv.clientHeight,g=cv.getContext('2d'),css=getComputedStyle(document.documentElement),col=n=>css.getPropertyValue('--'+n);
 cv.width=W*r;cv.height=H*r;g.scale(r,r);
 const[x0,x1]=s.d,X=x=>46+(x-x0)/(x1-x0)*(W-56),Y=y=>H-24-(y-lo)/(hi-lo)*(H-34);
 g.font='12px Literata,serif';g.fillStyle=col('mut');g.strokeStyle=col('line');
 const line=(a,b,c,d)=>{g.beginPath();g.moveTo(a,b);g.lineTo(c,d);g.stroke()};
 for(let i=0;i<=5;i++){const x=x0+(x1-x0)*i/5,y=lo+(hi-lo)*i/5;line(X(x),10,X(x),H-24);line(46,Y(y),W-10,Y(y));g.fillText(+x.toFixed(1),X(x)-8,H-8);g.fillText(+y.toPrecision(2),2,Y(y)+4)}
 g.strokeStyle=col('mut');line(46,Y(0),W-10,Y(0));
 (s.marks||[]).forEach(a=>{g.setLineDash([2,4]);line(X(a),10,X(a),H-24);g.fillText('a='+a,X(a)+4,20)});
 g.save();g.beginPath();g.rect(46,10,W-56,H-34);g.clip();
 for(let j=data.length-1;j>=0;j--){g.strokeStyle=col(s.c[j].col);g.lineWidth=j?1.8:3;g.setLineDash(s.c[j].dash?[7,5]:[]);g.beginPath();
  const n=j?xs.length:Math.max(1,xs.length*reveal|0);for(let i=0;i<n;i++)g[i?'lineTo':'moveTo'](X(xs[i]),Y(data[j][i]));g.stroke()}
 g.restore()}

const EX=[[2,0,4,0,0,[4,'one',1,2],[0,'one',1,4]],[1,1,0,0,0,[5,'one',1,1],[-5,'one',1,4]],[2,0,1,1,0,[1,'sin',1,3.1416],[0,'one',1,4]]];
document.addEventListener('click',e=>{const d=e.target.dataset;if(d.i)show(+d.i);if(d.ex){const[o,b,c,y0,y1,...t]=EX[d.ex];Object.entries({ord:o,b,c,y0,y1}).forEach(([k,v])=>$(k).value=v);t.forEach((q,i)=>['K','g','w','a'].forEach((k,j)=>$(k+i).value=q[j]));order();solve()}});
const order=()=>document.querySelectorAll('.o2').forEach(x=>x.style.display=$('ord').value=='2'?'':'none');
$('ord').onchange=order;$('go').onclick=solve;$('prev').onclick=()=>show(cur-1);$('next').onclick=()=>show(cur+1);
$('rep').onclick=()=>{prev=null;animate()};
const redraw=()=>{prev=null;animate()};
let lw=innerWidth;addEventListener('resize',()=>{if(innerWidth!==lw){lw=innerWidth;redraw()}});matchMedia('(prefers-color-scheme:dark)').addEventListener('change',redraw);
new MutationObserver(redraw).observe(document.documentElement,{attributeFilter:['data-theme']});
$('thm').innerHTML=tex('\\mathcal L\\{f(t-a)\\,u(t-a)\\}=e^{-as}F(s),\\qquad \\mathcal L^{-1}\\{e^{-as}F(s)\\}=f(t-a)\\,u(t-a)');
solve();
</script>
</body>
</html>
