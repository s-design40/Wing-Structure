# _headers
learning about airplane wings 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Wing Deep Dive</title>
<meta name="claude:search" content="A mobile-first interactive wing deep dive for aerospace students and engineers. Tap parts of a wing in top view or cross-section (spars, ribs, skins, stringers, fuel tank, slats, flaps, spoilers, ailerons, winglet, engine pylon) to read how each works and its mechanical design. Includes a flight-phase animation, an engineer’s toolbox and a wing-loading calculator, styled as a dark blueprint app screen.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#0a355c;--card:rgba(2,26,52,.9);--bd:#1fb6e8;--fg:#fff;--mut:#a9c8e0;--ac:#3ec6f0;--hi:#ffd23f;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--bg:#0a355c}}
:root[data-theme="dark"]{--bg:#0a355c}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;color:var(--fg);font-family:system-ui,-apple-system,Segoe UI,Arial,sans-serif;background-color:var(--bg);background-image:linear-gradient(rgba(120,190,255,.14) 1px,transparent 1px),linear-gradient(90deg,rgba(120,190,255,.14) 1px,transparent 1px);background-size:26px 26px}
.w{max-width:480px;margin:0 auto;padding:12px 12px 24px}
h1{font-size:21px;margin:4px 0 2px}h2{font-size:17px;margin:18px 0 8px}
.sub{margin:0 0 10px;color:var(--mut);font-size:13px}
.card{background:var(--card);border:2px solid var(--bd);border-radius:20px;padding:12px;margin-bottom:12px}
svg{width:100%;height:auto;display:block;background:rgba(0,10,30,.4);border-radius:12px}
.t{fill:#9fc3df;font-size:9px}
.p{cursor:pointer}.p.on>*{stroke:var(--hi);filter:drop-shadow(0 0 4px var(--hi))}.p.on>polygon,.p.on>rect{stroke-width:2.5}
.seg{display:flex;gap:6px;margin:0 0 10px}.seg button{flex:1}
button{font:inherit;font-size:13px;color:var(--fg);background:transparent;border:1.5px solid var(--bd);border-radius:999px;padding:7px 10px;cursor:pointer}
button.on{background:var(--bd);color:#032;font-weight:700}
.chips{display:flex;gap:6px;overflow-x:auto;padding:10px 0 2px;scrollbar-width:thin}.chips button{white-space:nowrap;font-size:12px;padding:6px 10px}
.note{font-size:12px;color:var(--mut);margin:8px 0 0;line-height:1.4}
.dh{display:flex;align-items:baseline;gap:8px;flex-wrap:wrap;margin-bottom:8px}.dh b{font-size:18px}.dh span{color:var(--ac);font-size:12px}
#dx{font-size:14px;line-height:1.5;margin:0 0 10px}
.tip{background:rgba(255,210,63,.12);border-left:3px solid var(--hi);border-radius:8px;padding:8px 10px;font-size:13px;line-height:1.4}
.tip b{color:var(--hi)}
details{background:var(--card);border:1.5px solid var(--bd);border-radius:14px;padding:10px 12px;margin-bottom:8px}
summary{cursor:pointer;font-weight:600;font-size:14px}details p{margin:8px 0 0;font-size:13px;line-height:1.5;color:#dbe9f5}
.g{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
label{font-size:11px;color:var(--mut);display:block}
input{width:100%;box-sizing:border-box;font:inherit;font-size:14px;color:var(--fg);background:rgba(255,255,255,.08);border:1px solid var(--bd);border-radius:8px;padding:6px}
.o{background:rgba(62,198,240,.12);border-radius:10px;padding:8px}.o small{display:block;color:var(--mut);font-size:11px}.o b{font-size:17px}
</style>
</head>
<body>
<div class="w">
<h1>Wing deep dive</h1>
<p class="sub">Tap any part of the wing, or pick it from the list, to see how it works and how it is built.</p>
<div class="card">
 <div class="seg" id="vs"><button class="on" data-v="plan">Top view</button><button data-v="sec">Cross-section</button></div>
 <svg id="sv" viewBox="0 0 360 230"></svg>
 <div id="ph" hidden><div class="seg" style="margin:10px 0 0"><button data-p="cruise" class="on">Cruise</button><button data-p="takeoff">Takeoff</button><button data-p="landing">Landing</button><button data-p="rollout">Rollout</button></div><p class="note" id="phn"></p></div>
 <div class="chips" id="ch"></div>
</div>
<div class="card">
 <div class="dh"><b id="dn"></b><span id="dt"></span></div>
 <div class="seg"><button data-t="op" class="on">How it works</button><button data-t="mech">Mechanical deep dive</button></div>
 <p id="dx"></p>
 <div class="tip"><b>Engineer’s tip:</b> <span id="tp"></span></div>
</div>
<h2>Engineer’s toolbox</h2>
<details><summary>Load path: from lift to fuselage</summary><p>Air pressure on the skin goes into the stringers, then the ribs, then the spars. The spars carry it to the wing root and the centre wing box, which passes it into the fuselage. Bending moment peaks at the root; shear falls to zero at the tip.</p></details>
<details><summary>Design loads and certification</summary><p>Transport aircraft must handle manoeuvre loads of at least 2.5 g (limit load) and survive 1.5 × limit load (ultimate) without failing. Fatigue and damage-tolerance rules set inspection intervals so cracks are found before they become critical.</p></details>
<details><summary>Aeroelasticity</summary><p>Flutter, divergence and control reversal come from aerodynamic loads interacting with structural flexibility. Sweep, engine position, and torsional stiffness are tuned so these speeds stay well above the flight envelope.</p></details>
<details><summary>Key relations</summary><p>Lift: L = ½ρV²·S·C<sub>L</sub><br>Induced drag: C<sub>Di</sub> = C<sub>L</sub>² / (π·e·AR)<br>Aspect ratio: AR = b² / S<br>Wing loading = W / S<br>Sweep Λ delays drag rise: effective Mach ≈ M·cosΛ</p></details>
<details><summary>Materials</summary><p>Upper skins: 7xxx aluminium (compression). Lower skins: 2xxx aluminium (fatigue). Titanium at pylons and high-load fittings. Newer wings, such as the A350 and 787, use carbon-fibre composite skins and spars.</p></details>
<details><summary>Ice protection</summary><p>Slat leading edges are heated by bleed air or electrical elements, so ice cannot reshape the aerofoil and trigger an early stall.</p></details>
<details><summary>Inspection and maintenance</summary><p>Typical checks: fuel leaks and sealant breakdown, fatigue cracks at fastener holes and stringer run-outs, corrosion near flap tracks, and impact damage or delamination on composite skins. Common methods are eddy current, ultrasonic and borescope inspection.</p></details>
<h2>Quick wing calculator</h2>
<div class="card">
 <p class="note" style="margin:0 0 4px">Starting values are approximate, for a large twin-aisle jet at cruise.</p>
 <div class="g">
  <div><label>Mass (kg)</label><input id="cm" type="number" value="250000"></div>
  <div><label>Wing area (m²)</label><input id="cs" type="number" value="442"></div>
  <div><label>Span (m)</label><input id="cb" type="number" value="64.75"></div>
  <div><label>Airspeed (m/s)</label><input id="cv" type="number" value="250"></div>
  <div><label>Air density (kg/m³)</label><input id="cr" type="number" step="0.01" value="0.38"></div>
 </div>
 <div class="g">
  <div class="o"><small>Wing loading</small><b id="o1"></b></div>
  <div class="o"><small>Aspect ratio</small><b id="o2"></b></div>
  <div class="o"><small>Lift coefficient needed</small><b id="o3"></b></div>
  <div class="o"><small>Induced drag coeff. (e = 0.85)</small><b id="o4"></b></div>
 </div>
</div>
</div>
<script>
(function(){
var $=function(i){return document.getElementById(i)};
var D={
box:{n:'Wing box',t:'Primary structure',op:'The closed box formed by the front spar, rear spar and the upper and lower skins carries almost all wing loads. Lift bends it upward, and because lift acts behind the shear centre it also twists it.',mech:'Skins carry bending as tension and compression, spar webs carry shear, and ribs hold the shape. The box also serves as the fuel tank and joins the fuselage through the centre wing box at the root.',tip:'Torsional stiffness matters as much as bending stiffness: it sets flutter and aileron-reversal speeds.'},
skin:{n:'Wing skin',t:'Aerodynamic surface and box flange',op:'Skins give the wing its aerodynamic shape and act as the flanges of the wing box. In 1 g flight the upper skin is in compression and the lower skin is in tension.',mech:'Upper panels are chosen for compression strength and buckling resistance, lower panels for fatigue and damage tolerance. Panels are machined or co-cured with integral stringers.',tip:'Skin thickness tapers from root to tip, following the falling bending moment, to save weight.'},
spar:{n:'Spars',t:'Main spanwise beams',op:'Spars run from root to tip. Their caps carry bending, and the thin web between them carries the shear from lift. Front and rear spars together form the torsion box.',mech:'The front spar sits roughly at 15–25% chord and the rear spar at 55–70%, often placed to suit flap and aileron hinges. Webs are stiffened and have access holes.',tip:'Fail-safe design: if one load path cracks, the others must carry limit load until the crack is found.'},
rib:{n:'Ribs',t:'Chordwise frames',op:'Ribs hold the aerofoil shape, support the skins against buckling, and carry concentrated loads (landing gear, pylon, flap tracks) into the spars.',mech:'Spaced roughly 0.5–1 m apart, in machined aluminium or composite. Baffle ribs have holes to slow fuel slosh; others are sealed.',tip:'Rib pitch is a trade-off: closer ribs reduce skin buckling but add weight and joints.'},
stringer:{n:'Stringers',t:'Skin stiffeners',op:'Stringers are spanwise stiffeners fixed inside the skin. They stop the thin skin from buckling and share the bending load.',mech:'Common shapes are T, Z, hat and blade. On modern wings they are co-cured or machined integrally into the skin panel.',tip:'Stringer run-outs at ribs and joints are classic fatigue-critical locations.'},
tank:{n:'Fuel tank',t:'Integral tank in the wing box',op:'Sealed bays of the wing box store the fuel. Fuel weight in the wing opposes lift and reduces root bending, which is called inertial relief.',mech:'Every fastener and joint is sealed. Vent surge tanks, boost pumps and quantity probes complete the system, and fuel is used in a set order to keep the centre of gravity and loads in limits.',tip:'Wing bending loads are highest with empty tanks, so zero-fuel weight is a key design case.'},
slat:{n:'Slats',t:'Leading-edge high-lift device',op:'Slats move forward and down, adding camber and opening a slot. The slot feeds high-energy air over the upper surface and delays stall to a higher angle of attack.',mech:'Curved tracks guide each panel while a rotary actuator and pinion, driven by a shaft from a central power drive unit, move it. Skew and asymmetry sensors stop the system if panels disagree.',tip:'Slats are retracted in cruise to keep the leading edge clean and the drag low.'},
flap:{n:'Flaps',t:'Trailing-edge high-lift device',op:'Flaps move aft and down, increasing wing area and camber. More lift at a given speed means lower take-off and landing speeds, at the price of more drag.',mech:'Fowler or slotted flaps ride on tracks or hinge links under fairings, driven through a torque tube, gearbox and ball screw or rotary actuators. Wing-tip brakes lock the system if a failure occurs.',tip:'Small take-off settings favour climb performance; large landing settings favour low approach speed.'},
spoiler:{n:'Spoilers',t:'Lift dumpers and speed brakes',op:'Hinged panels on the upper surface. When raised they break up the airflow, destroy lift and add drag. They work as speed brakes, assist roll, and dump lift on landing.',mech:'Each panel has its own hydraulic or electric actuator and control channel. Ground spoilers deploy automatically when weight-on-wheels and wheel-speed signals agree.',tip:'Dumping lift puts weight on the wheels so the brakes can work effectively.'},
aileron:{n:'Ailerons',t:'Roll control',op:'Ailerons move in opposite directions: one wing gains lift and the other loses it, producing a roll. They sit on the outer trailing edge, where the lever arm is longest.',mech:'Driven by hydraulic or electro-hydrostatic actuators under fly-by-wire control. At high speed the outer ailerons are often locked out and the inboard ones used, because a flexible outer wing can twist and reverse the control.',tip:'Aileron reversal speed is a classic aeroelastic design limit.'},
winglet:{n:'Winglet',t:'Induced-drag reducer',op:'Wingtip vortices cause induced drag. A winglet weakens the vortex and behaves like extra span, without the gate-size penalty of a longer wing.',mech:'It adds tip load and bending moment, so the outer wing box is reinforced and fatigue-tested. It can be a bolt-on device or an integrated raked tip.',tip:'Typical fuel saving is about 3–5% on long sectors, depending on the mission.'},
pylon:{n:'Engine pylon',t:'Engine attachment',op:'The pylon carries engine thrust and weight into the wing box and routes fuel, electrical power and bleed air to the engine.',mech:'A box structure with a fire-proof firewall, forward and aft mounts and a thrust link. Mounting the engine ahead of the wing keeps its mass forward, which helps flutter margins.',tip:'Engine mass on the wing relieves bending moment but adds a pylon-engine flutter mode to check.'}
};
var V={plan:['box','spar','rib','tank','slat','flap','spoiler','aileron','winglet','pylon'],sec:['skin','spar','stringer','tank','slat','flap','spoiler']};
var PH={cruise:[0,0,0,'Clean wing: lowest drag, with a typical maximum lift coefficient of about 1.4–1.6.'],takeoff:[.6,.3,0,'Slats partly out and a small flap setting add lift for lift-off while keeping drag acceptable for the climb.'],landing:[1,1,0,'Full slats and flaps: maximum lift coefficient can reach about 2.5–3.0, so the wing flies slowly, but drag is high.'],rollout:[1,1,1,'Spoilers up: lift collapses, weight transfers to the wheels so the brakes bite, and drag helps slow the aircraft.']};
var view='plan',sel='box',tab='op',ph='cruise';
var LE=function(x){return 50+0.39*(x-40)},TE=function(x){return 110+0.271*(x-40)};
function pt(x,f){return x.toFixed(1)+','+(LE(x)+(TE(x)-LE(x))*f).toFixed(1)}
function pl(a,b,f1,f2){return pt(a,f1)+' '+pt(b,f1)+' '+pt(b,f2)+' '+pt(a,f2)}
function g(c,s){return '<g class="p" data-c="'+c+'">'+s+'</g>'}
function pg(rs,f1,f2,col){return rs.map(function(r){return '<polygon points="'+pl(r[0],r[1],f1,f2)+'" fill="'+col+'" stroke="#06223f" stroke-width="1"/>'}).join('')}
function ln(a,b,w,hit){var p=a.split(','),q=b.split(',');return '<line x1="'+p[0]+'" y1="'+p[1]+'" x2="'+q[0]+'" y2="'+q[1]+'" '+(hit?'stroke="#000" stroke-opacity="0" stroke-width="10" pointer-events="stroke"':'stroke="#cfe8ff" stroke-width="'+w+'"')+'/>'}
function plan(){
 var s='<rect x="4" y="6" width="36" height="218" rx="16" fill="#4d6a88"/>';
 s+=g('box','<polygon points="40,50 335,165 335,190 40,110" fill="rgba(255,255,255,.16)" stroke="#bcd" stroke-width="1"/>');
 s+=g('tank','<polygon points="'+pl(46,292,.2,.56)+'" fill="rgba(60,170,255,.45)"/>');
 var r='';for(var x=62;x<=320;x+=20){r+=ln(pt(x,.17),pt(x,.74),1,0)+ln(pt(x,.17),pt(x,.74),0,1)}
 s+=g('rib',r);
 s+=g('spar',ln(pt(42,.2),pt(332,.2),2.5,0)+ln(pt(42,.2),pt(332,.2),0,1)+ln(pt(42,.7),pt(332,.7),2.5,0)+ln(pt(42,.7),pt(332,.7),0,1));
 s+=g('slat',pg([[60,95],[126,200],[205,262],[267,322]],0,.17,'#6fb8e8'));
 s+=g('spoiler',pg([[52,96],[126,166],[170,210],[214,254],[258,298]],.57,.73,'#9fb4c8'));
 s+=g('flap',pg([[52,98],[124,222]],.75,1,'#ffa24a'));
 s+=g('aileron',pg([[232,318]],.75,1,'#ff6a1a'));
 s+=g('winglet','<polygon points="322,164 345,136 346,186 334,190" fill="#3ddc84" stroke="#06223f"/>');
 var y=LE(110);
 s+=g('pylon','<rect x="98" y="'+(y-52).toFixed(0)+'" width="24" height="60" rx="11" fill="#8fa4b8" stroke="#06223f"/><rect x="106" y="'+(y+6).toFixed(0)+'" width="8" height="20" fill="#8fa4b8" stroke="#06223f"/>');
 return s+'<text x="48" y="205" class="t">Wing root (fuselage side)</text><text x="352" y="214" class="t" text-anchor="end">Wingtip</text><text x="48" y="18" class="t">Nose ↑  Right wing, seen from above</text>'
}
function sec(){
 var U='M30,100 C30,70 90,52 150,54 C220,56 290,84 330,98',L='M330,102 C280,108 220,116 150,118 C80,120 30,128 30,100';
 var s='<path d="'+U+' L330,102 '+L.substring(L.indexOf('C'))+' Z" fill="rgba(255,255,255,.1)"/>';
 s+=g('tank','<polygon points="105,57 235,67 235,113 105,119" fill="rgba(60,170,255,.45)"/>');
 s+=g('stringer',[[125,58],[150,56.5],[175,57.5],[200,61]].map(function(a){return '<rect x="'+a[0]+'" y="'+a[1]+'" width="9" height="6" fill="#cfe8ff"/>'}).join('')+[[125,110],[150,108.5],[175,107.5],[200,107]].map(function(a){return '<rect x="'+a[0]+'" y="'+a[1]+'" width="9" height="6" fill="#cfe8ff"/>'}).join(''));
 s+=g('spar','<line x1="105" y1="56" x2="105" y2="119" stroke="#9fd8ff" stroke-width="5"/><line x1="235" y1="67" x2="235" y2="113" stroke="#9fd8ff" stroke-width="5"/>');
 s+=g('skin','<path d="'+U+'" fill="none" stroke="#c9d6e3" stroke-width="4"/><path d="'+L+'" fill="none" stroke="#c9d6e3" stroke-width="4"/>');
 s+=g('slat','<path id="sl" style="transform-origin:45px 90px;transition:transform .7s" d="M30,100 C30,78 52,64 82,60.5 L92,60 C62,66 44,82 44,100 Z" fill="#6fb8e8"/>');
 s+=g('flap','<path id="fl" style="transform-origin:262px 100px;transition:transform .7s" d="M260,74.5 C285,80 310,90 330,98 L330,102 C305,106 282,109 260,110.5 Z" fill="#ffa24a"/>');
 s+=g('spoiler','<path id="sp" style="transform-origin:212px 64px;transition:transform .7s" d="M212,62 L252,70 L252,73.5 L212,66 Z" fill="#c8d6e4"/>');
 return s+'<text x="6" y="22" class="t">Airflow →</text><text x="28" y="150" class="t">Leading edge</text><text x="332" y="150" class="t" text-anchor="end">Trailing edge</text><text x="105" y="136" class="t" text-anchor="middle">Front spar</text><text x="235" y="130" class="t" text-anchor="middle">Rear spar</text>'
}
function applyPh(){var p=PH[ph],a=$('sl'),b=$('fl'),c=$('sp');
 if(a)a.style.transform='translate('+(-14*p[0])+'px,'+(8*p[0])+'px) rotate('+(16*p[0])+'deg)';
 if(b)b.style.transform='translate('+(16*p[1])+'px,'+(6*p[1])+'px) rotate('+(30*p[1])+'deg)';
 if(c)c.style.transform='rotate('+(-38*p[2])+'deg)';
 $('phn').textContent=p[3]+' (Typical values; they vary by aircraft.)'}
function hi(){document.querySelectorAll('#sv .p').forEach(function(e){e.classList.toggle('on',e.dataset.c===sel)});
 document.querySelectorAll('#ch button').forEach(function(b){b.classList.toggle('on',b.dataset.c===sel)})}
function det(){var d=D[sel];$('dn').textContent=d.n;$('dt').textContent=d.t;$('dx').textContent=d[tab];$('tp').textContent=d.tip;hi()}
function setView(v){view=v;var sv=$('sv');sv.setAttribute('viewBox',v==='plan'?'0 0 360 230':'0 0 360 190');sv.innerHTML=v==='plan'?plan():sec();
 $('ph').hidden=v!=='sec';if(V[v].indexOf(sel)<0)sel=V[v][0];
 $('ch').innerHTML=V[v].map(function(c){return '<button data-c="'+c+'">'+D[c].n+'</button>'}).join('');
 document.querySelectorAll('#vs button').forEach(function(b){b.classList.toggle('on',b.dataset.v===v)});
 applyPh();det()}
$('sv').addEventListener('click',function(e){var p=e.target.closest('.p');if(p){sel=p.dataset.c;det()}});
$('ch').addEventListener('click',function(e){var b=e.target.closest('button');if(b){sel=b.dataset.c;det()}});
$('vs').addEventListener('click',function(e){var b=e.target.closest('button');if(b)setView(b.dataset.v)});
$('ph').addEventListener('click',function(e){var b=e.target.closest('button');if(!b)return;ph=b.dataset.p;document.querySelectorAll('#ph button').forEach(function(x){x.classList.toggle('on',x===b)});applyPh()});
document.querySelectorAll('[data-t]').forEach(function(b){b.onclick=function(){tab=b.dataset.t;document.querySelectorAll('[data-t]').forEach(function(x){x.classList.toggle('on',x===b)});det()}});
function calc(){var m=+$('cm').value,S=+$('cs').value,b=+$('cb').value,v=+$('cv').value,r=+$('cr').value;
 var cl=2*m*9.81/(r*v*v*S),ar=b*b/S,cdi=cl*cl/(Math.PI*0.85*ar),f=function(x,n){return isFinite(x)?x.toFixed(n):'–'};
 $('o1').textContent=f(m/S,0)+' kg/m²';$('o2').textContent=f(ar,1);$('o3').textContent=f(cl,2);$('o4').textContent=f(cdi,4)}
['cm','cs','cb','cv','cr'].forEach(function(i){$(i).addEventListener('input',calc)});
calc();setView('plan');
})();
</script>
</body>
</html>
