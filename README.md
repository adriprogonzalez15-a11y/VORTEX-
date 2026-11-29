<!DOCTYPE html>
<html lang="es"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Oswald:wght@500;700&display=swap" rel="stylesheet"><title>Vortex</title>
<style>
:root{color-scheme:dark;--bg:#0e1620;--fg:#fff;--ac:#ffc83d;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{height:100%;margin:0;background:var(--bg);color:var(--fg);overflow:hidden;touch-action:none;font-family:system-ui,sans-serif;user-select:none;-webkit-user-select:none}
canvas{position:fixed;left:0;top:0;width:100%;height:100%;display:block}
#h,#vg{pointer-events:none}
#vg{position:fixed;inset:0;background:radial-gradient(ellipse at center,transparent 55%,rgba(0,0,0,.45))}
#ov{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:12px;background:rgba(8,12,20,.88);text-align:center;padding:20px}
#ov h1{margin:0;font-size:32px}#ov p{margin:0;opacity:.85;max-width:330px;line-height:1.4}
#ov{background:radial-gradient(circle at 50% 35%,rgba(20,40,70,.3),rgba(5,8,14,.8))}
.lg{font:900 46px/1 system-ui;letter-spacing:3px;background:linear-gradient(#fff,#8fd1ff);-webkit-background-clip:text;background-clip:text;color:transparent}.lg b{display:block;font-size:20px;letter-spacing:12px;color:#ffc83d;-webkit-text-fill-color:#ffc83d}
.st{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}.st span{background:#ffffff18;border:1px solid #ffffff2a;border-radius:12px;padding:6px 12px;font-weight:700}
.bt{display:flex;flex-direction:column;gap:10px;width:min(300px,80vw)}.bt button{width:100%}.big{font-size:24px;padding:18px;background:linear-gradient(135deg,#ffc83d,#ff8a2a);box-shadow:0 8px 30px #ff8a2a66}
.res{background:#ffffff18;border-radius:14px;padding:10px 18px}.res h2{margin:0}
.gd{display:grid;grid-template-columns:repeat(auto-fill,minmax(125px,1fr));gap:10px;width:min(560px,92vw);max-height:50vh;overflow:auto;touch-action:pan-y}
.cd{background:#ffffff14;border:2px solid #ffffff22;border-radius:14px;padding:10px;font-size:13px}.cd[data-s='1']{border-color:#ffc83d}.cd b{display:block;font-size:15px}.cd i{display:block;height:10px;border-radius:6px;margin:6px 0}.cd button{font-size:14px;padding:8px 10px;width:100%}
#ov.m{align-items:stretch;justify-content:flex-start;gap:0;padding:0;text-align:left;font-family:Oswald,'Arial Narrow',system-ui;background:linear-gradient(90deg,rgba(0,0,0,.85),rgba(0,0,0,.3) 62%,rgba(0,0,0,.7));overflow:auto}
.mt{display:flex;align-items:center;gap:4px;padding:10px 18px;background:linear-gradient(#000d,#0000);flex-wrap:wrap}.lg2{font:700 20px Oswald,system-ui;letter-spacing:3px;margin-right:16px}
.tb{background:none;color:#c5ccd3;padding:8px 14px;font:500 15px Oswald,system-ui;letter-spacing:2px;border-radius:0;border-bottom:3px solid transparent}.tb[data-on='1']{color:#fff;border-bottom-color:#ff8a00}
.sp{flex:1}.pc{display:flex;gap:8px;font:500 14px Oswald,system-ui}.pc span{background:#000a;border:1px solid #fff3;padding:5px 12px;clip-path:polygon(0 0,100% 0,100% 70%,92% 100%,0 100%)}
.mb{display:flex;gap:16px;padding:10px 18px 18px;flex:1;align-items:stretch;flex-wrap:wrap}.ml{display:flex;flex-direction:column;gap:8px;flex:1.3;min-width:250px}.ml .gd{width:100%;max-height:62vh}
.mc{background:linear-gradient(135deg,#1b232bd0,#0b0f14d0);border:1px solid #ffffff26;border-left:5px solid #ffffff40;padding:11px 16px;cursor:pointer;clip-path:polygon(0 0,100% 0,100% calc(100% - 12px),calc(100% - 12px) 100%,0 100%)}.mc[data-on='1']{border-left-color:#ff8a00;background:linear-gradient(135deg,#343b44,#12171d)}
.mc b{display:block;font:700 19px Oswald,system-ui;letter-spacing:2px;text-transform:uppercase}.mc small{opacity:.7;letter-spacing:1px}
.mr{flex:1;min-width:230px;display:flex;flex-direction:column;gap:8px;justify-content:flex-end}.go{font:700 22px Oswald,system-ui;letter-spacing:4px;padding:16px;background:#ff8a00;color:#000;border-radius:0;text-transform:uppercase;clip-path:polygon(0 0,100% 0,100% calc(100% - 14px),calc(100% - 14px) 100%,0 100%)}
.bar{width:min(320px,80vw);height:6px;background:#fff3}.bar i{display:block;height:100%;width:0;background:#ff8a00}
#rot{position:fixed;top:8px;left:50%;transform:translateX(-50%);z-index:5;background:#000b;padding:6px 14px;border-radius:20px;font-size:13px;display:none;pointer-events:none}
@media (orientation:portrait){#rot{display:block}}
#fire,#sw,#ad{translate:calc(-1*env(safe-area-inset-right,0px)) 0}
@media (orientation:landscape) and (max-height:560px){#ov{gap:6px;padding:8px;overflow:auto}.lg{font-size:30px}.lg b{font-size:13px;letter-spacing:8px}.bt{flex-direction:row;flex-wrap:wrap;justify-content:center;width:auto;max-width:92vw}.bt button{width:auto;padding:9px 16px;font-size:14px}.big{font-size:17px;padding:10px 22px}#ov p{font-size:12px}.gd{max-height:52vh}}
button{font:700 18px system-ui;padding:14px 30px;border:0;border-radius:14px;background:var(--ac);color:#111}
#land{position:fixed;left:50%;bottom:calc(30px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);display:none}
#ad{position:fixed;right:116px;bottom:calc(52px + env(safe-area-inset-bottom,0px));width:60px;height:60px;border-radius:50%;padding:0;font-size:22px;background:#3a4a66cc}
#scp{position:fixed;inset:0;pointer-events:none;display:none;background:linear-gradient(#000,#000) center/1px 64vmin no-repeat,linear-gradient(#000,#000) center/64vmin 1px no-repeat,radial-gradient(circle at center,transparent 0,transparent 33vmin,#000 33.4vmin)}
#sw{position:fixed;right:34px;bottom:calc(140px + env(safe-area-inset-bottom,0px));width:60px;height:60px;border-radius:50%;padding:0;font-size:22px;background:#3a4a66cc}
#fire{position:fixed;right:22px;bottom:calc(40px + env(safe-area-inset-bottom,0px));width:84px;height:84px;border-radius:50%;padding:0;background:#ff5c3acc;display:none;touch-action:none}
</style></head><body>
<canvas id="c"></canvas><div id="vg"></div><canvas id="h"></canvas>
<div id="scp"></div><div id="rot">↻ Gira el móvil en horizontal</div><button id="land">Aterrizar</button><button id="fire">🔫</button><button id="ad">🎯</button><button id="sw">🔄</button>
<div id="ov"><p>Generando el mapa…</p></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const W=1200,cv=document.getElementById('c'),hc=document.getElementById('h'),g=hc.getContext('2d'),ov=document.getElementById('ov'),lb=document.getElementById('land'),fb=document.getElementById('fire');
let VW,VH,DT=.016,TT=0;
const ren=new THREE.WebGLRenderer({canvas:cv,antialias:true});ren.setPixelRatio(Math.min(devicePixelRatio,1.25));
ren.outputEncoding=THREE.sRGBEncoding;ren.toneMapping=THREE.ACESFilmicToneMapping;ren.shadowMap.enabled=true;ren.toneMappingExposure=1.15;ren.shadowMap.type=THREE.PCFSoftShadowMap;
const sc=new THREE.Scene(),cam=new THREE.PerspectiveCamera(70,1,.1,900),SUN=new THREE.Vector3(.5,.75,.35).normalize();
sc.background=new THREE.Color(0xbcd6f0);sc.fog=new THREE.Fog(0xbcd6f0,120,520);
sc.add(new THREE.HemisphereLight(0xcfe3ff,0x3a4a2a,.85));
const dl=new THREE.DirectionalLight(0xfff0d8,1.25);dl.castShadow=true;dl.shadow.mapSize.set(1024,1024);
Object.assign(dl.shadow.camera,{left:-70,right:70,top:70,bottom:-70,near:1,far:320});dl.shadow.bias=-.0006;dl.shadow.camera.updateProjectionMatrix();sc.add(dl,dl.target);
function rs(){VW=innerWidth;VH=innerHeight;ren.setSize(VW,VH,false);hc.width=VW;hc.height=VH;cam.aspect=VW/VH;cam.updateProjectionMatrix()}rs();onresize=()=>{rs();mkRT()};
let copas=0;try{copas=+localStorage.getItem('copas')||0}catch(e){}
let DATA={cr:300,k:0,w:0,q:1,own:{a0:1,t0:1,z0:1},eq:{a:'a0',t:'t0',z:'z0'}};try{Object.assign(DATA,JSON.parse(localStorage.getItem('br_data')||'{}'))}catch(e){}
const save=()=>{try{localStorage.setItem('br_data',JSON.stringify(DATA))}catch(e){}};if(!DATA.u5){DATA.u5=1;DATA.q=3}if(!DATA.u6){DATA.u6=1;DATA.r=2}const RN=['Auto','1080p','1440p'],FN=['Máx','30','60','120'];
const R=(a,b)=>a+Math.random()*(b-a),D=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y);
const DM=[0,14,9,18,9,90],CD=[0,.35,.09,.14,.9,1.4],WN=['','Pistola','Subfusil','Rifle de asalto','Escopeta','Francotirador'],RAD=[850,560,360,200,90,18];
// ruido y terreno
const hs=(x,y)=>{const n=Math.sin(x*127.1+y*311.7)*43758.5453;return n-Math.floor(n)};
const vn=(x,y)=>{const i=Math.floor(x),j=Math.floor(y),fx=x-i,fy=y-j,u=fx*fx*(3-2*fx),v=fy*fy*(3-2*fy);return hs(i,j)*(1-u)*(1-v)+hs(i+1,j)*u*(1-v)+hs(i,j+1)*(1-u)*v+hs(i+1,j+1)*u*v};
const fbm=(x,y,o)=>{let s=0,a=.5;for(let i=0;i<o;i++){s+=a*vn(x,y);x=x*2+17;y=y*2+9;a/=2}return s};
const sm=(a,b,x)=>{x=Math.max(0,Math.min(1,(x-a)/(b-a)));return x*x*(3-2*x)};
function H(x,z){const n=fbm(x*.004,z*.004,5),r=1-Math.abs(2*fbm(x*.003+50,z*.003+50,4)-1),m=sm(.42,.68,fbm(x*.002+9,z*.002+9,3)),e=Math.min(x,z,W-x,W-z);
 return(n-.5)*36+r*r*r*58*m+sm(170,0,e)*80-2}
const M=(c,o)=>new THREE.MeshStandardMaterial(Object.assign({color:c,roughness:.85,metalness:0},o||{}));
// terreno
const N=320,tg=new THREE.PlaneGeometry(W,W,N,N);tg.rotateX(-Math.PI/2);tg.translate(W/2,0,W/2);
{const p=tg.attributes.position,cl=new Float32Array(p.count*3),c=new THREE.Color(),gr=new THREE.Color(),rk=new THREE.Color(),sn=new THREE.Color(0xe8eef5),sd=new THREE.Color(0x8a7a50),wt=new THREE.Color(0x2a2c1e);
 for(let i=0;i<p.count;i++){const x=p.getX(i),z=p.getZ(i),h=H(x,z);p.setY(i,h);
  const s=(Math.abs(H(x+3,z)-h)+Math.abs(H(x,z+3)-h))/3,nv=vn(x*.05,z*.05);
  gr.setHSL(.26+.04*nv,.42,.08+.07*vn(x*.02,z*.02));rk.setHSL(.08,.08,.16+.1*nv);
  c.copy(gr).lerp(rk,Math.max(sm(.55,1.1,s),sm(32,42,h))).lerp(sn,sm(46,58,h)*(1-sm(1.1,1.8,s)*.6));
  c.lerp(sd,sm(1.8,.3,h)).lerp(wt,sm(.2,-3,h));cl[i*3]=c.r;cl[i*3+1]=c.g;cl[i*3+2]=c.b}
 tg.setAttribute('color',new THREE.BufferAttribute(cl,3));tg.computeVertexNormals()}
const nc=document.createElement('canvas');nc.width=nc.height=512;{const x=nc.getContext('2d'),d=x.createImageData(512,512);for(let j=0;j<512;j++)for(let i=0;i<512;i++){const a=i/512*6.2832,b=j/512*6.2832,v=165+22*Math.sin(a*7+Math.sin(b*5)*2)+18*Math.sin(b*9+Math.sin(a*11)*2)+10*Math.sin((a+b)*23)+Math.random()*24;d.data.set([v,v,v*.96,255],(j*512+i)*4)}x.putImageData(d,0,0)}
const nt=new THREE.CanvasTexture(nc);nt.wrapS=nt.wrapT=THREE.RepeatWrapping;nt.repeat.set(220,220);nt.anisotropy=ren.capabilities.getMaxAnisotropy();nt.encoding=THREE.sRGBEncoding;
const ter=new THREE.Mesh(tg,M(0xffffff,{vertexColors:true,map:nt,bumpMap:nt,bumpScale:1.6,roughness:1}));ter.receiveShadow=true;sc.add(ter);
// cielo
const sky=new THREE.Mesh(new THREE.SphereGeometry(700,24,12),new THREE.ShaderMaterial({side:THREE.BackSide,depthWrite:false,fog:false,uniforms:{uT:{value:0},uS:{value:SUN}},
 vertexShader:'varying vec3 vP;void main(){vP=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
 fragmentShader:'varying vec3 vP;uniform float uT;uniform vec3 uS;float h(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5);}float n(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(h(i),h(i+vec2(1.,0.)),f.x),mix(h(i+vec2(0.,1.)),h(i+vec2(1.,1.)),f.x),f.y);}void main(){vec3 d=normalize(vP);float t=clamp(d.y,0.,1.);vec3 c=mix(vec3(.74,.84,.94),vec3(.16,.36,.72),pow(t,.45));float s=max(dot(d,uS),0.);c+=vec3(1.,.85,.6)*(pow(s,800.)*3.+pow(s,8.)*.25);vec2 p=d.xz/(d.y+.2)*2.;float cl=n(p+uT*.03)*.6+n(p*2.1+uT*.05)*.3+n(p*4.)*.1;c=mix(c,vec3(1.),smoothstep(.55,.85,cl)*smoothstep(0.,.2,d.y)*.85);gl_FragColor=vec4(pow(c,vec3(2.2)),1.);}'}));
sky.renderOrder=-1;sc.add(sky);
// agua
const wU={uT:{value:0},uC:{value:cam.position},uS:{value:SUN}};
const wat=new THREE.Mesh(new THREE.PlaneGeometry(W+1600,W+1600),new THREE.ShaderMaterial({transparent:true,uniforms:wU,
 vertexShader:'varying vec3 wp;void main(){wp=(modelMatrix*vec4(position,1.)).xyz;gl_Position=projectionMatrix*viewMatrix*vec4(wp,1.);}',
 fragmentShader:'varying vec3 wp;uniform float uT;uniform vec3 uC,uS;void main(){vec2 p=wp.xz;vec3 nm=normalize(vec3(sin(p.x*.8+uT*1.3)*.08+sin(p.y*1.7+uT*.9)*.05+sin((p.x+p.y)*.4+uT)*.06,1.,cos(p.y*.9+uT*1.1)*.08+cos(p.x*1.9-uT)*.05));vec3 v=normalize(uC-wp);float f=pow(1.-max(dot(nm,v),0.),3.);vec3 c=mix(vec3(.03,.16,.22),vec3(.55,.75,.9),f);vec3 r=reflect(-uS,nm);c+=vec3(1.,.9,.7)*pow(max(dot(r,v),0.),90.);c=mix(c,vec3(.74,.84,.94),smoothstep(150.,520.,length(uC-wp)));gl_FragColor=vec4(pow(c,vec3(2.2)),.8);}'}));
wat.rotation.x=-Math.PI/2;wat.position.set(W/2,0,W/2);sc.add(wat);
// árboles y rocas
function jit(geo,k){const p=geo.attributes.position;for(let i=0;i<p.count;i++){const x=p.getX(i),y=p.getY(i),z=p.getZ(i);p.setXYZ(i,x+(hs(x*7,z*5+y)-.5)*k,y+(hs(y*3,x+z)-.5)*k,z+(hs(z*9,y*2+x)-.5)*k)}geo.computeVertexNormals();return geo}
const D4=new THREE.Object3D(),col=new THREE.Color();let leafSh=null;
const mL=M(0xffffff,{flatShading:true,roughness:.9});mL.onBeforeCompile=s=>{s.uniforms.uT={value:0};s.vertexShader='uniform float uT;\n'+s.vertexShader.replace('#include <begin_vertex>','#include <begin_vertex>\ntransformed.x+=sin(uT*1.6+instanceMatrix[3].x*.1+transformed.y)*.1;transformed.z+=cos(uT*1.3+instanceMatrix[3].z*.1+transformed.y)*.07;');leafSh=s};
function inst(geo,mat,n){const m=new THREE.InstancedMesh(geo,mat,n);m.castShadow=true;m.frustumCulled=false;m.n=0;sc.add(m);return m}
function put(m,x,y,z,s,ry,c,sy){D4.position.set(x,y,z);D4.rotation.set(0,ry,0);D4.scale.set(s,s*(sy||1),s);D4.updateMatrix();m.setMatrixAt(m.n,D4.matrix);if(c)m.setColorAt(m.n,c);m.n++}
const mT=M(0x4a3420,{roughness:1});
const PI_=[inst(new THREE.CylinderGeometry(.25,.42,4,6),mT,1100),inst(jit(new THREE.ConeGeometry(2.5,4.5,8),.5),mL,1100),inst(jit(new THREE.ConeGeometry(1.9,4,8),.4),mL,1100),inst(jit(new THREE.ConeGeometry(1.3,3.5,8),.3),mL,1100)],PO=[2,5,7.2,9];
const OK=[inst(new THREE.CylinderGeometry(.3,.5,3.2,6),mT,350),inst(jit(new THREE.IcosahedronGeometry(2.6,1),.7),mL,350),inst(jit(new THREE.IcosahedronGeometry(1.9,1),.6),mL,350)],OO=[1.6,4.4,6.2];
const RK=inst(jit(new THREE.IcosahedronGeometry(1.5,0),.5),M(0x77746e,{flatShading:true,roughness:1}),200);RK.castShadow=true;
for(let t=0;t<9000;t++){const x=R(8,W-8),z=R(8,W-8),h=H(x,z);if(h<1.8||h>34)continue;
 const sl=(Math.abs(H(x+3,z)-h)+Math.abs(H(x,z+3)-h))/3;if(sl>.8)continue;
 const d=sm(.38,.58,fbm(x*.012,z*.012,3)),r=Math.random();
 if(r<d*.55&&PI_[0].n<1100){const s=R(.8,1.7),ry=R(0,6.28);col.setHSL(R(.27,.33),.45,R(.07,.13));PI_.forEach((m,i)=>put(m,x,h+PO[i]*s,z,s,ry,i?col:null))}
 else if(r<d*.8&&OK[0].n<350){const s=R(.8,1.5),ry=R(0,6.28);col.setHSL(R(.18,.27),.5,R(.08,.15));OK.forEach((m,i)=>put(m,x,h+OO[i]*s,z,s,ry,i?col:null))}
 else if(r>.985&&RK.n<200)put(RK,x,h+.4,z,R(.6,2.2),R(0,6),null,R(.5,1))}
[...PI_,...OK,RK].forEach(m=>m.count=m.n);
{const cw=inst(new THREE.BoxGeometry(6,3.4,5),M(0x8a6a44,{roughness:.9}),60),rf=inst(new THREE.ConeGeometry(4.8,2.4,4).rotateY(Math.PI/4),M(0x6a2a22,{roughness:.8}),60);
 for(let t=0;t<900&&cw.n<45;t++){const x=R(40,W-40),z=R(40,W-40),h=H(x,z);if(h<2.5||h>25||Math.abs(H(x+6,z)-h)>.8||Math.abs(H(x,z+6)-h)>.8)continue;const ry=R(0,6.28);put(cw,x,h+1.2,z,1,ry);put(rf,x,h+4.1,z,1,ry)}
 cw.count=cw.n;rf.count=rf.n}
{const gs=inst(new THREE.ConeGeometry(.09,1,3).translate(0,.5,0),mL,60000);gs.castShadow=false;
 for(let t=0;t<110000&&gs.n<60000;t++){const x=R(8,W-8),z=R(8,W-8),h=H(x,z);if(h<1.9||h>30||Math.abs(H(x+2,z)-h)>.9)continue;col.setHSL(R(.2,.3),.5,R(.1,.2));put(gs,x,h,z,R(.7,1.5),R(0,6.28),col,R(.7,1.6))}
 gs.count=gs.n}
// personajes
const SK=[0xf1c9a0,0xd9a577,0xa0714f,0x6b4430].map(c=>M(c)),HR=[0x1a1208,0x4a2c12,0xc9a24a,0x7a7a7a].map(c=>M(c)),SH=[0xb33a3a,0x3a8f4a,0xd0a030,0x7a3ab3,0xd8d8d8,0x2a8f9f,0xd06a1a,0x555a66].map(c=>M(c)),PN=[0x2a2f3a,0x4a4030,0x1f2a1f,0x3a3a3a].map(c=>M(c));
const M0=M(0x2e7dff),mGn=M(0x1a1a1a,{metalness:.5,roughness:.4}),mPa=M(0xffffff,{side:THREE.DoubleSide}),mBl=new THREE.MeshBasicMaterial({color:0xffe96b}),mWd=M(0x6b4a2a),mLd=M(0x59391b),mBm=new THREE.MeshBasicMaterial({color:0xffc83d,transparent:true,opacity:.28,depthWrite:false}),mCo=M(0x3a2c14);
const pick=a=>a[Math.random()*a.length|0],gAr=new THREE.CylinderGeometry(.075,.06,.62,7).translate(0,-.31,0),gLg=new THREE.CylinderGeometry(.11,.08,.92,8).translate(0,-.46,0);
const gHip=new THREE.BoxGeometry(.5,.22,.3),gTor=new THREE.CylinderGeometry(.27,.23,.62,10),gHd=new THREE.SphereGeometry(.17,12,10),gHr=new THREE.SphereGeometry(.18,10,8,0,6.28,0,1.5),gBt=new THREE.BoxGeometry(.15,.1,.28),gBp=new THREE.BoxGeometry(.4,.5,.2),gGn=new THREE.BoxGeometry(.07,.1,.8),gP=new THREE.SphereGeometry(4,10,6,0,6.28,0,1.57),gBu=new THREE.SphereGeometry(.18,4,4);
const gCb=new THREE.BoxGeometry(1.5,.8,1),gCl=new THREE.BoxGeometry(1.5,.35,1),gBm=new THREE.CylinderGeometry(.25,.25,14,6);
let S=null,P=null,dyn=null,yaw=0,pitch=.25,fT=0,rc=0,swT=0;
sc.add(cam);cam.rotation.order='YXZ';const sw=document.getElementById('sw');let AD=0,adv=0,SN=1;const scp=document.getElementById('scp');const adb=document.getElementById('ad');adb.addEventListener('pointerdown',e=>{e.preventDefault();AD=AD?0:1});document.addEventListener('contextmenu',e=>e.preventDefault());
const SP=[0,140,150,190,120,320],SPR=[0,.02,.05,.025,.12,0],PL=[0,1,1,1,8,1],LF=[0,.7,.6,.8,.35,1.2],RC=[0,.4,.2,.25,1,1];
const mK=M(0x15171a,{metalness:.6,roughness:.45}),mS=M(0x9aa0a8,{metalness:.95,roughness:.25}),mW2=M(0x6b4423,{roughness:.55}),mGl=new THREE.MeshStandardMaterial({color:0x66aaff,metalness:1,roughness:.05,transparent:true,opacity:.6}),mTr=new THREE.MeshBasicMaterial({color:0xffeeb0}),mFl=new THREE.MeshBasicMaterial({color:0xffc060,transparent:true,opacity:.9,blending:THREE.AdditiveBlending,depthWrite:false}),mBr=M(0xc9a04a,{metalness:1,roughness:.3}),mSp=new THREE.MeshBasicMaterial({color:0xffb347}),mDu=new THREE.MeshBasicMaterial({color:0x8a7a5a});
const gTr=new THREE.CylinderGeometry(.02,.02,1.8,5).rotateX(Math.PI/2),gPt=new THREE.BoxGeometry(.06,.06,.06),gCs=new THREE.CylinderGeometry(.012,.012,.05,6),PT=[];
const vm=new THREE.Group();cam.add(vm);
const bx=(p,w,h,d,x,y,z,m)=>{const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);p.add(o);return o},cyl=(p,r,l,x,y,z,m)=>{const o=new THREE.Mesh(new THREE.CylinderGeometry(r,r,l,12),m);o.rotation.x=Math.PI/2;o.position.set(x,y,z);p.add(o);return o};
function hand(p,x,y,z){bx(p,.05,.05,.09,x,y,z,SK[0]);bx(p,.07,.07,.5,x,y-.07,z+.3,M0).rotation.x=-.25}
const WB=[0,
q=>{bx(q,.05,.05,.22,0,.02,-.1,mS);bx(q,.045,.035,.2,0,-.02,-.09,mK);bx(q,.04,.11,.06,0,-.08,.03,mK).rotation.x=.2;bx(q,.012,.012,.012,0,.05,-.2,mK);bx(q,.012,.012,.012,0,.05,0,mK);cyl(q,.008,.03,0,.02,-.22,mK);hand(q,0,-.1,.02);hand(q,-.02,-.02,-.12);return -.23},
q=>{bx(q,.055,.075,.32,0,0,-.05,mK);bx(q,.05,.04,.2,0,.045,-.08,mS);cyl(q,.011,.2,0,.01,-.3,mK);cyl(q,.016,.07,0,.01,-.38,mK);bx(q,.03,.15,.05,0,-.11,-.04,mK);bx(q,.04,.09,.05,0,-.08,.08,mK).rotation.x=.25;bx(q,.045,.06,.16,0,0,.2,mK);bx(q,.02,.025,.03,0,.065,-.12,mK);hand(q,0,-.1,.08);hand(q,0,-.1,-.12);return -.42},
q=>{bx(q,.055,.085,.4,0,0,0,mK);bx(q,.06,.07,.24,0,0,-.3,mK);bx(q,.05,.03,.24,0,.055,-.3,mS);cyl(q,.01,.25,0,.015,-.55,mS);cyl(q,.015,.05,0,.015,-.68,mK);bx(q,.035,.15,.07,0,-.11,-.03,mK).rotation.x=.2;bx(q,.05,.1,.24,0,-.02,.3,mK);bx(q,.04,.09,.05,0,-.08,.1,mK).rotation.x=.25;bx(q,.05,.05,.09,0,.07,-.02,mK);bx(q,.035,.035,.01,0,.07,-.07,mGl);hand(q,0,-.1,.1);hand(q,0,-.07,-.25);return -.72},
q=>{bx(q,.055,.075,.22,0,0,0,mK);cyl(q,.019,.6,0,.015,-.38,mS);cyl(q,.016,.4,0,-.03,-.3,mS);bx(q,.06,.045,.14,0,-.03,-.28,mW2);bx(q,.05,.1,.3,0,-.03,.25,mW2);bx(q,.04,.09,.05,0,-.07,.1,mW2).rotation.x=.25;bx(q,.012,.015,.012,0,.04,-.68,mS);hand(q,0,-.1,.1);hand(q,0,-.07,-.28);return -.7},
q=>{bx(q,.05,.075,.4,0,0,0,mK);cyl(q,.012,.75,0,.015,-.5,mS);cyl(q,.02,.06,0,.015,-.9,mK);cyl(q,.026,.3,0,.085,-.05,mK);cyl(q,.03,.05,0,.085,-.2,mK);bx(q,.03,.012,.03,0,.085,-.22,mGl);bx(q,.05,.12,.32,0,-.03,.32,mK);bx(q,.03,.12,.05,0,-.1,-.02,mK);bx(q,.04,.09,.05,0,-.08,.1,mK).rotation.x=.25;hand(q,0,-.1,.1);<img width="512" height="512" alt="7895" src="https://github.com/user-attachments/assets/85991014-b44e-4afb-8cab-0e07e5eeb1d0" />

