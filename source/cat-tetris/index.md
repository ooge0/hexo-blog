---
title: "🐱 Cat tetris"
description: "Play the cat tetris!"
layout: page
date: 2026-11-20
comments: false
permalink: /cat-tetris/
---

{% raw %}
<style>
#ct-wrap{display:flex;flex-direction:column;align-items:center;padding:16px 0 40px;font-family:'Segoe UI',system-ui,sans-serif}
#ct-app{display:flex;gap:10px;align-items:flex-start}
.ct-panel{background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.08);border-radius:10px;padding:10px 8px;display:flex;flex-direction:column;gap:10px;width:96px;min-width:96px}
.ct-stat{text-align:center}
.ct-lbl{font-size:.6rem;letter-spacing:.1em;text-transform:uppercase;color:rgba(255,255,255,.4);margin-bottom:2px}
.ct-val{font-size:1rem;font-weight:700}
#ct-board-wrap{position:relative;border:2px solid rgba(255,255,255,.1);border-radius:6px;overflow:hidden;flex-shrink:0}
#ct-board{display:block}
#ct-next{display:block;margin:0 auto;border-radius:4px}
.ct-keys{font-size:.58rem;color:rgba(255,255,255,.35);line-height:1.9}
.ct-keys span{color:rgba(255,255,255,.75);font-weight:600}
#ct-overlay{position:absolute;inset:0;background:rgba(0,0,0,.78);display:flex;align-items:center;justify-content:center;border-radius:4px}
#ct-overlay-box{text-align:center;display:flex;flex-direction:column;gap:10px;padding:24px 28px}
#ct-overlay-box h2{font-size:1.3rem;color:#cba6f7;margin:0}
#ct-overlay-box p{color:rgba(255,255,255,.45);font-size:.78rem;margin:0}
#ct-score-msg{font-size:.95rem;font-weight:700;min-height:1.4em}
#ct-btn{padding:9px 24px;border:none;border-radius:7px;background:#cba6f7;color:#0d0f1a;font-size:.88rem;font-weight:700;cursor:pointer}
#ct-btn:hover{opacity:.85}
@media(max-width:460px){#ct-app{flex-direction:column;align-items:center}.ct-panel{flex-direction:row;width:100%;min-width:0;justify-content:space-around}}
@keyframes ct-blink{0%,100%{opacity:1}50%{opacity:0}}
#ct-pause-txt{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);color:#cba6f7;font-size:2rem;font-weight:900;letter-spacing:.15em;animation:ct-blink .7s step-end infinite;pointer-events:none;display:none;text-shadow:0 0 20px #cba6f7cc,0 0 40px #cba6f788}
#ct-mbtns{display:none;justify-content:center;align-items:center;gap:8px;margin-top:14px;width:100%}
#ct-mbtns button{background:none;border:none;padding:0;cursor:pointer;-webkit-tap-highlight-color:transparent;user-select:none}
#ct-mbtns button img{width:72px;height:72px;display:block}
@media(max-width:600px){#ct-mbtns{display:flex}}
</style>
<div id="ct-wrap"><div id="ct-app"><div class="ct-panel"><div class="ct-stat"><div class="ct-lbl">Score</div><div class="ct-val" id="ct-sv">0</div></div><div class="ct-stat"><div class="ct-lbl">Level</div><div class="ct-val" id="ct-lv">1</div></div><div class="ct-stat"><div class="ct-lbl">Lines</div><div class="ct-val" id="ct-nv">0</div></div><div class="ct-keys"><span>← →</span> Move<br><span>↑ / X / R</span> Rotate<br><span>↓</span> Drop<br><span>Space</span> Hard drop<br><span>P</span> Pause</div></div><div id="ct-board-wrap"><canvas id="ct-board"></canvas><div id="ct-overlay"><div id="ct-overlay-box"><h2 id="ct-ot">😸 Cat Tetris</h2><p>Stack the kitties, clear the lines!</p><div id="ct-score-msg"></div><button id="ct-btn">Play</button></div></div><div id="ct-pause-txt">PAUSE</div></div><div class="ct-panel"><div class="ct-stat"><div class="ct-lbl">Next</div><canvas id="ct-next"></canvas></div><div class="ct-stat" style="margin-top:4px"><div class="ct-lbl">Best</div><div class="ct-val" id="ct-hv">0</div></div></div></div><div id="ct-mbtns"><button id="mb-left"><img src="btn_arrow_up.png" style="transform:rotate(-90deg)" alt="left"></button><button id="mb-down"><img src="btn_arrow_up.png" style="transform:rotate(180deg)" alt="down"></button><button id="mb-right"><img src="btn_arrow_up.png" style="transform:rotate(90deg)" alt="right"></button><button id="mb-rot"><img src="btn_rotate.png" alt="rotate"></button></div></div>
<script>
(function(){
'use strict';
var COLS=10,ROWS=20,CELL=28,PC=20;
var PIECES=[
  {c:'#4FC3F7',f:'#B3E5FC',e:'happy'},
  {c:'#FFF176',f:'#FFFDE7',e:'surprise'},
  {c:'#CE93D8',f:'#F3E5F5',e:'sleepy'},
  {c:'#A5D6A7',f:'#E8F5E9',e:'wink'},
  {c:'#EF9A9A',f:'#FFEBEE',e:'excited'},
  {c:'#90CAF9',f:'#E3F2FD',e:'shy'},
  {c:'#FFCC80',f:'#FFF8E1',e:'silly'}
];
var SHAPES=[
  [[1,1,1,1]],
  [[1,1],[1,1]],
  [[0,1,0],[1,1,1]],
  [[0,1,1],[1,1,0]],
  [[1,1,0],[0,1,1]],
  [[1,0,0],[1,1,1]],
  [[0,0,1],[1,1,1]]
];
var CAT_IMGS=['cat_blue_I.png','cat_yellow_O.png','cat_purple_T.png','cat_red_S.png','cat_red_Z.png','cat_orange_L.png','cat_pink_J.png'].map(function(src){var img=new Image();img.src=src;return img;});
var BASE_DIMS=SHAPES.map(function(s){return[s[0].length,s.length];});
var DBG=false,DBG_NAMES=['cat_blue_I','cat_yellow_O','cat_purple_T','cat_red_S','cat_red_Z','cat_orange_L','cat_pink_J'],DBG_DEG=[0,90,180,270];
var dbgQueue=[],dbgTrace=[],dbgWait=0,dbgCurT=0;
function buildDbgQueue(){dbgQueue=[];for(var t=0;t<7;t++)for(var r=0;r<4;r++)dbgQueue.push({t:t,r:r});}
var bc=document.getElementById('ct-board'),bx=bc.getContext('2d');
var nc=document.getElementById('ct-next'),nx=nc.getContext('2d');
bc.width=COLS*CELL;bc.height=ROWS*CELL;
nc.width=4*PC;nc.height=4*PC;
var board,cur,nextT,score,level,lines,hi,over,paused,dc,di,lt,raf,lockedPieces;
try{hi=parseInt(localStorage.getItem('ctHi')||'0');}catch(e){hi=0;}
function rotCW(s){var R=s.length,C=s[0].length;return Array.from({length:C},function(_,c){return Array.from({length:R},function(_,r){return s[R-1-r][c];});});}
function mkBoard(){return Array.from({length:ROWS},function(){return Array(COLS).fill(null);});}
function mkPiece(t){var tt=t!=null?t:Math.floor(Math.random()*7);var sh=SHAPES[tt].map(function(r){return r.slice();});var sx=tt===0?3:Math.floor((COLS-sh[0].length)/2);return{type:tt,shape:sh,x:sx,y:0,rot:0};}
function ok(p,dx,dy,sh){var s=sh||p.shape;for(var r=0;r<s.length;r++)for(var c=0;c<s[r].length;c++){if(!s[r][c])continue;var nx2=p.x+c+(dx||0),ny=p.y+r+(dy||0);if(nx2<0||nx2>=COLS||ny>=ROWS)return false;if(ny>=0&&board[ny][nx2]!==null)return false;}return true;}
function lock(){var lt=cur.type,lr=cur.rot;lockedPieces.push({t:cur.type,x:cur.x,y:cur.y,shape:cur.shape.map(function(r){return r.slice();}),rot:cur.rot});cur.shape.forEach(function(row,r){row.forEach(function(cell,c){if(!cell)return;var ny=cur.y+r,nx2=cur.x+c;if(ny<0){over=true;return;}board[ny][nx2]=cur.type;});});if(!over){if(DBG){dbgTrace.push({t:lt,r:lr});dbgWait=Date.now()+5000;}else{clearL();spawn();}}}
function clearL(){var cl=0;for(var r=ROWS-1;r>=0;r--){if(board[r].every(function(v){return v!==null;})){board.splice(r,1);board.unshift(Array(COLS).fill(null));r++;cl++;}}if(!cl)return;lockedPieces=[];var pts=[0,100,300,500,800][Math.min(cl,4)]*level;score+=pts;lines+=cl;level=Math.floor(lines/10)+1;di=Math.max(80,800-(level-1)*65);if(score>hi){hi=score;try{localStorage.setItem('ctHi',hi);}catch(e){}}ui();}
function spawn(){if(DBG&&dbgQueue.length>0){var d=dbgQueue.shift();dbgCurT=d.t;cur=mkPiece(d.t);for(var i=0;i<d.r;i++){var rot2=rotCW(cur.shape);cur.shape=rot2;cur.rot=(i+1)%4;}nextT=dbgQueue.length>0?dbgQueue[0].t:0;}else{cur=mkPiece(nextT);nextT=Math.floor(Math.random()*7);}if(!ok(cur))over=true;}
function rrect(ctx,x,y,w,h,r){ctx.beginPath();ctx.moveTo(x+r,y);ctx.lineTo(x+w-r,y);ctx.arcTo(x+w,y,x+w,y+r,r);ctx.lineTo(x+w,y+h-r);ctx.arcTo(x+w,y+h,x+w-r,y+h,r);ctx.lineTo(x+r,y+h);ctx.arcTo(x,y+h,x,y+h-r,r);ctx.lineTo(x,y+r);ctx.arcTo(x,y,x+r,y,r);ctx.closePath();}
function tri(ctx,x1,y1,x2,y2,x3,y3){ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.lineTo(x3,y3);ctx.closePath();}
function dk(hex,f){var r=parseInt(hex.slice(1,3),16),g=parseInt(hex.slice(3,5),16),b=parseInt(hex.slice(5,7),16);return'rgb('+(Math.max(0,r-f*255)|0)+','+(Math.max(0,g-f*255)|0)+','+(Math.max(0,b-f*255)|0)+')';}
function drawCat(ctx,px,py,cs,ti,alpha){var p=PIECES[ti],C=cs,pad=1;ctx.save();if(alpha!=null)ctx.globalAlpha=alpha;ctx.fillStyle=p.c;rrect(ctx,px+pad,py+pad,C-2*pad,C-2*pad,5);ctx.fill();ctx.strokeStyle=dk(p.c,0.25);ctx.lineWidth=0.8;rrect(ctx,px+pad,py+pad,C-2*pad,C-2*pad,5);ctx.stroke();var cx2=px+C/2,cy2=py+C/2+C*0.03,R=C*0.27;ctx.fillStyle=p.c;tri(ctx,cx2-R*.45,cy2-R*.65,cx2-R*.95,cy2-R*1.25,cx2-R*.05,cy2-R*1.0);ctx.fill();tri(ctx,cx2+R*.45,cy2-R*.65,cx2+R*.95,cy2-R*1.25,cx2+R*.05,cy2-R*1.0);ctx.fill();ctx.fillStyle='rgba(255,160,180,0.9)';tri(ctx,cx2-R*.44,cy2-R*.68,cx2-R*.8,cy2-R*1.12,cx2-R*.12,cy2-R*.92);ctx.fill();tri(ctx,cx2+R*.44,cy2-R*.68,cx2+R*.8,cy2-R*1.12,cx2+R*.12,cy2-R*.92);ctx.fill();ctx.fillStyle=p.f;ctx.beginPath();ctx.arc(cx2,cy2,R,0,Math.PI*2);ctx.fill();drawEyes(ctx,cx2,cy2,R,p.e,p.c);ctx.fillStyle='#ff88aa';tri(ctx,cx2,cy2+R*.12,cx2-R*.17,cy2+R*.38,cx2+R*.17,cy2+R*.38);ctx.fill();ctx.strokeStyle='rgba(60,20,20,.65)';ctx.lineWidth=C<22?0.5:0.75;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(cx2,cy2+R*.38);ctx.quadraticCurveTo(cx2-R*.28,cy2+R*.62,cx2-R*.5,cy2+R*.52);ctx.stroke();ctx.beginPath();ctx.moveTo(cx2,cy2+R*.38);ctx.quadraticCurveTo(cx2+R*.28,cy2+R*.62,cx2+R*.5,cy2+R*.52);ctx.stroke();if(C>=20){ctx.strokeStyle='rgba(60,60,60,.4)';ctx.lineWidth=0.6;for(var i=-1;i<=1;i++){var wy=cy2+R*.2+i*R*.13;ctx.beginPath();ctx.moveTo(cx2-R*.14,wy);ctx.lineTo(cx2-R*.95,wy-i*R*.07);ctx.stroke();ctx.beginPath();ctx.moveTo(cx2+R*.14,wy);ctx.lineTo(cx2+R*.95,wy-i*R*.07);ctx.stroke();}}ctx.restore();}
function drawEyes(ctx,cx2,cy2,R,expr,color){var ey=cy2-R*.08,ex=R*.3;ctx.save();if(expr==='happy'){ctx.fillStyle='#1a1a2e';ctx.beginPath();ctx.ellipse(cx2-ex,ey,R*.11,R*.16,0,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.ellipse(cx2+ex,ey,R*.11,R*.16,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='white';ctx.beginPath();ctx.arc(cx2-ex+R*.04,ey-R*.07,R*.05,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(cx2+ex+R*.04,ey-R*.07,R*.05,0,Math.PI*2);ctx.fill();}else if(expr==='surprise'){ctx.fillStyle='#1a1a2e';ctx.beginPath();ctx.arc(cx2-ex,ey,R*.18,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(cx2+ex,ey,R*.18,0,Math.PI*2);ctx.fill();ctx.fillStyle='#4FC3F7';ctx.beginPath();ctx.arc(cx2-ex,ey,R*.09,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(cx2+ex,ey,R*.09,0,Math.PI*2);ctx.fill();ctx.fillStyle='white';ctx.beginPath();ctx.arc(cx2-ex+R*.07,ey-R*.07,R*.04,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.arc(cx2+ex+R*.07,ey-R*.07,R*.04,0,Math.PI*2);ctx.fill();}else if(expr==='sleepy'){ctx.fillStyle='#1a1a2e';ctx.beginPath();ctx.ellipse(cx2-ex,ey,R*.13,R*.07,0,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.ellipse(cx2+ex,ey,R*.13,R*.07,0,0,Math.PI*2);ctx.fill();ctx.fillStyle=color;ctx.fillRect(cx2-ex-R*.15,ey-R*.16,R*.3,R*.12);ctx.fillRect(cx2+ex-R*.15,ey-R*.16,R*.3,R*.12);}else if(expr==='wink'){ctx.fillStyle='#1a1a2e';ctx.beginPath();ctx.ellipse(cx2-ex,ey,R*.11,R*.16,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='white';ctx.beginPath();ctx.arc(cx2-ex+R*.04,ey-R*.07,R*.05,0,Math.PI*2);ctx.fill();ctx.strokeStyle='#1a1a2e';ctx.lineWidth=R*.11;ctx.lineCap='round';ctx.beginPath();ctx.arc(cx2+ex,ey+R*.04,R*.13,Math.PI,0);ctx.stroke();}else if(expr==='excited'){ctx.strokeStyle='#FDD835';ctx.lineWidth=R*.1;ctx.lineCap='round';[cx2-ex,cx2+ex].forEach(function(x){for(var i=0;i<4;i++){var a=i*Math.PI/4;ctx.beginPath();ctx.moveTo(x,ey);ctx.lineTo(x+Math.cos(a)*R*.2,ey+Math.sin(a)*R*.2);ctx.stroke();}ctx.fillStyle='#FFE082';ctx.beginPath();ctx.arc(x,ey,R*.07,0,Math.PI*2);ctx.fill();});}else if(expr==='shy'){ctx.strokeStyle='#1a1a2e';ctx.lineWidth=R*.11;ctx.lineCap='round';ctx.beginPath();ctx.arc(cx2-ex,ey+R*.05,R*.13,Math.PI*1.08,Math.PI*1.92);ctx.stroke();ctx.beginPath();ctx.arc(cx2+ex,ey+R*.05,R*.13,Math.PI*1.08,Math.PI*1.92);ctx.stroke();ctx.fillStyle='rgba(255,100,100,.28)';ctx.beginPath();ctx.ellipse(cx2-ex*1.5,ey+R*.42,R*.2,R*.1,0,0,Math.PI*2);ctx.fill();ctx.beginPath();ctx.ellipse(cx2+ex*1.5,ey+R*.42,R*.2,R*.1,0,0,Math.PI*2);ctx.fill();}else if(expr==='silly'){ctx.strokeStyle='#1a1a2e';ctx.lineWidth=R*.11;ctx.lineCap='round';[cx2-ex,cx2+ex].forEach(function(x){ctx.beginPath();ctx.moveTo(x-R*.14,ey-R*.14);ctx.lineTo(x+R*.14,ey+R*.14);ctx.stroke();ctx.beginPath();ctx.moveTo(x+R*.14,ey-R*.14);ctx.lineTo(x-R*.14,ey+R*.14);ctx.stroke();});}ctx.restore();}
function drawBlock(ctx,px,py,cs,ti){var p=PIECES[ti],pad=1;ctx.fillStyle=p.c;rrect(ctx,px+pad,py+pad,cs-2*pad,cs-2*pad,4);ctx.fill();ctx.strokeStyle=dk(p.c,0.2);ctx.lineWidth=0.8;rrect(ctx,px+pad,py+pad,cs-2*pad,cs-2*pad,4);ctx.stroke();}
function drawPieceImg(ctx,px,py,shape,ti,cs,alpha,rot){var W=shape[0].length*cs,H=shape.length*cs,bd=BASE_DIMS[ti],bW=bd[0]*cs,bH=bd[1]*cs,r=(rot||0)%4,a=alpha!=null?alpha:1,img=CAT_IMGS[ti];ctx.save();ctx.globalAlpha=a;if(img&&img.complete&&img.naturalWidth>0){if(r===0){ctx.drawImage(img,px,py,bW,bH);}else if(r===1){ctx.translate(px+bH,py);ctx.rotate(Math.PI/2);ctx.drawImage(img,0,0,bW,bH);}else if(r===2){ctx.translate(px+bW,py+bH);ctx.rotate(Math.PI);ctx.drawImage(img,0,0,bW,bH);}else{ctx.translate(px,py+bW);ctx.rotate(3*Math.PI/2);ctx.drawImage(img,0,0,bW,bH);}}else{shape.forEach(function(row,r2){row.forEach(function(cell,c){if(cell)drawCat(ctx,px+c*cs,py+r2*cs,cs,ti,null);});});}ctx.restore();}
function draw(){bx.fillStyle='#080c18';bx.fillRect(0,0,bc.width,bc.height);bx.strokeStyle='rgba(255,255,255,0.03)';bx.lineWidth=0.5;for(var r=0;r<=ROWS;r++){bx.beginPath();bx.moveTo(0,r*CELL);bx.lineTo(COLS*CELL,r*CELL);bx.stroke();}for(var c=0;c<=COLS;c++){bx.beginPath();bx.moveTo(c*CELL,0);bx.lineTo(c*CELL,ROWS*CELL);bx.stroke();}var cov={};lockedPieces.forEach(function(lp){drawPieceImg(bx,lp.x*CELL,lp.y*CELL,lp.shape,lp.t,CELL,1,lp.rot);lp.shape.forEach(function(row,r){row.forEach(function(cell,c){if(cell)cov[(lp.y+r)+','+(lp.x+c)]=true;});});});board.forEach(function(row,ri){row.forEach(function(t,ci){if(t!==null&&!cov[ri+','+ci])drawCat(bx,ci*CELL,ri*CELL,CELL,t,1);});});if(DBG&&dbgTrace.length>0){var trLines=[];var i2=0;while(i2<dbgTrace.length){var lineItems=[];for(var j=0;j<4&&i2<dbgTrace.length;j++,i2++){lineItems.push(DBG_NAMES[dbgTrace[i2].t]+' / '+DBG_DEG[dbgTrace[i2].r%4]+' degr');}trLines.push(lineItems.join(' | ')+' |');}bx.save();bx.fillStyle='rgba(0,0,0,0.75)';bx.fillRect(0,0,bc.width,trLines.length*14+4);bx.fillStyle='#a0e0ff';bx.font='bold 9px monospace';trLines.forEach(function(ln,li){bx.fillText(ln,3,12+li*13);});bx.restore();}if(!cur||over)return;var gy=cur.y;while(ok(cur,0,gy-cur.y+1))gy++;if(gy!==cur.y)drawPieceImg(bx,cur.x*CELL,gy*CELL,cur.shape,cur.type,CELL,0.15,cur.rot);drawPieceImg(bx,cur.x*CELL,cur.y*CELL,cur.shape,cur.type,CELL,null,cur.rot);}
function drawNext(){nx.fillStyle='#080c18';nx.fillRect(0,0,4*PC,4*PC);var sh=SHAPES[nextT];var ox=Math.floor((4-sh[0].length)/2)*PC,oy=Math.floor((4-sh.length)/2)*PC;drawPieceImg(nx,ox,oy,sh,nextT,PC,null);}
function loop(ts){raf=requestAnimationFrame(loop);if(over){document.getElementById('ct-overlay').style.display='flex';showOver();cancelAnimationFrame(raf);return;}if(paused){draw();drawNext();return;}if(DBG&&dbgWait>0){if(Date.now()>=dbgWait){dbgWait=0;board=mkBoard();lockedPieces=[];if(dbgQueue.length>0){spawn();}else{over=true;}}draw();drawNext();return;}var dt=ts-(lt||ts);lt=ts;dc+=dt;if(dc>=di){dc=0;if(ok(cur,0,1))cur.y++;else lock();}draw();drawNext();}
function startLoop(){if(raf)cancelAnimationFrame(raf);lt=0;dc=0;raf=requestAnimationFrame(loop);}
function showOver(){document.getElementById('ct-ot').textContent='😿 Game Over';document.getElementById('ct-score-msg').textContent='Score: '+score.toLocaleString()+'  Best: '+hi.toLocaleString();document.getElementById('ct-btn').textContent='Play Again';}
function init(){board=mkBoard();lockedPieces=[];score=0;level=1;lines=0;over=false;paused=false;di=800;dc=0;document.getElementById('ct-pause-txt').style.display='none';if(DBG){buildDbgQueue();dbgTrace=[];dbgWait=0;dbgCurT=0;spawn();nextT=dbgQueue.length>0?dbgQueue[0].t:0;}else{nextT=Math.floor(Math.random()*7);cur=mkPiece(Math.floor(Math.random()*7));nextT=Math.floor(Math.random()*7);}document.getElementById('ct-overlay').style.display='none';ui();startLoop();}
function ui(){document.getElementById('ct-sv').textContent=score.toLocaleString();document.getElementById('ct-lv').textContent=level;document.getElementById('ct-nv').textContent=lines;document.getElementById('ct-hv').textContent=hi.toLocaleString();}
document.addEventListener('keydown',function(e){if(!cur||over)return;switch(e.code){case'ArrowLeft':e.preventDefault();if(ok(cur,-1))cur.x--;break;case'ArrowRight':e.preventDefault();if(ok(cur,1))cur.x++;break;case'ArrowDown':e.preventDefault();dc=di;break;case'ArrowUp':case'KeyX':case'KeyR':{e.preventDefault();var rot=rotCW(cur.shape);var kicks=[0,1,-1,2,-2];for(var i=0;i<kicks.length;i++){if(ok(cur,kicks[i],0,rot)){cur.shape=rot;cur.x+=kicks[i];cur.rot=(cur.rot+1)%4;break;}}break;}case'Space':e.preventDefault();while(ok(cur,0,1))cur.y++;lock();dc=0;break;case'KeyP':if(!over){paused=!paused;lt=0;document.getElementById('ct-pause-txt').style.display=paused?'block':'none';}break;}});
var tx0,ty0,ttap=0;bc.addEventListener('touchstart',function(e){tx0=e.touches[0].clientX;ty0=e.touches[0].clientY;},{passive:true});bc.addEventListener('touchend',function(e){if(!cur||over)return;var dx=e.changedTouches[0].clientX-tx0,dy=e.changedTouches[0].clientY-ty0;var now=Date.now();if(Math.abs(dx)<12&&Math.abs(dy)<12){if(now-ttap<300){while(ok(cur,0,1))cur.y++;lock();dc=0;}else{var rot=rotCW(cur.shape);var kicks=[0,1,-1,2,-2];for(var i=0;i<kicks.length;i++){if(ok(cur,kicks[i],0,rot)){cur.shape=rot;cur.x+=kicks[i];cur.rot=(cur.rot+1)%4;break;}}}ttap=now;}else if(Math.abs(dx)>Math.abs(dy)){if(dx>15&&ok(cur,1))cur.x++;if(dx<-15&&ok(cur,-1))cur.x--;}else if(dy>15)dc=di;},{passive:true});
document.getElementById('ct-btn').addEventListener('click',init);
(function(){var MBFN={'mb-left':function(){if(cur&&!over&&!paused&&(!DBG||!dbgWait)){if(ok(cur,-1))cur.x--;}},'mb-right':function(){if(cur&&!over&&!paused&&(!DBG||!dbgWait)){if(ok(cur,1))cur.x++;}},'mb-down':function(){if(cur&&!over&&!paused&&(!DBG||!dbgWait)){dc=di;}},'mb-rot':function(){if(cur&&!over&&!paused&&(!DBG||!dbgWait)){var rot=rotCW(cur.shape);var kicks=[0,1,-1,2,-2];for(var i=0;i<kicks.length;i++){if(ok(cur,kicks[i],0,rot)){cur.shape=rot;cur.x+=kicks[i];cur.rot=(cur.rot+1)%4;break;}}}}};var PUSH={'mb-left':'btn_arrow_up_push.png','mb-right':'btn_arrow_up_push.png','mb-down':'btn_arrow_up_push.png','mb-rot':'btn_rotate_push.png'};var NORM={'mb-left':'btn_arrow_up.png','mb-right':'btn_arrow_up.png','mb-down':'btn_arrow_up.png','mb-rot':'btn_rotate.png'};Object.keys(MBFN).forEach(function(id){var el=document.getElementById(id);if(!el)return;var fn=MBFN[id];el.addEventListener('touchstart',function(e){e.preventDefault();var img=el.querySelector('img');if(img)img.src=PUSH[id];fn();},{passive:false});el.addEventListener('touchend',function(e){e.preventDefault();var img=el.querySelector('img');if(img)img.src=NORM[id];},{passive:false});el.addEventListener('click',fn);});})();
ui();
}());
</script>
{% endraw %}
