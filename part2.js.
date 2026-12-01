if(!Array.isArray(st.planDone))st.planDone=[];
var ttB64=null,ttMime=null;
(function initUIExtras(){
  var ab=$('auth-btn');if(ab&&!curProf)ab.textContent='⚙️ الحساب والإعدادات';
  var ft=document.querySelector('footer');
  if(ft)ft.innerHTML='<b>صنعه الإمام أحمد السباعي</b> • مذاكر – Moudhakkir (مجاني 100%) • <a href="./admin.html" style="color:var(--n2)">دخول المطور</a>';
  var hg=document.querySelector('#s-home > .grid');
  if(hg&&!$('home-set-btn')){
    var sc=document.createElement('div');sc.id='home-set-btn';sc.className='item';
    sc.style.cssText='border-color:var(--nv);background:var(--ns)';
    sc.innerHTML='<strong>⚙️ الإعدادات والحساب</strong>';
    sc.onclick=function(){openAuth()};
    hg.appendChild(sc);
  }
  var am=$('auth-md')?$('auth-md').querySelector('.modal-in'):null;
  if(am&&!$('set-box')){
    var sbBox=document.createElement('div');sbBox.id='set-box';
    sbBox.style.cssText='margin-top:14px;padding-top:12px;border-top:1px solid var(--bd)';
    sbBox.innerHTML='<h4 style="color:var(--nv);margin-bottom:8px">⚙️ إعدادات التطبيق</h4>'
      +'<div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:10px">'
      +'<button class="pill" onclick="setLang(\'ar\')">العربية</button>'
      +'<button class="pill" onclick="setLang(\'fr\')">Français</button>'
      +'<button class="pill" onclick="setLang(\'ber\')">ⵜⴰⵎⴰⵣⵉⵖⵜ</button>'
      +'</div>'
      +'<button class="btn" style="border:1px solid var(--bd);width:100%;margin-bottom:8px" onclick="if(confirm(\'هل تريد تصفير التقدم المحلي؟\')){st.read=[];st.solved=[];st.planDone=[];saveSt();syncProfile();updP();renderPlanRows();}">🗑️ تصفير عداد التقدم</button>'
      +'<p style="text-align:center;font-size:.8rem;color:#475569;margin-top:6px">صنعه الإمام أحمد السباعي</p>';
    am.appendChild(sbBox);
  }
})();
function drawP(){var m=Math.floor(ps/60),s=ps%60,t=(m<10?'0':'')+m+':'+(s<10?'0':'')+s;$('pm').textContent=t;$('fpm').textContent=t}
function setFoc(m,btn){pauseP();baseSec=m*60;ps=baseSec;drawP();if(btn&&btn.parentElement){btn.parentElement.querySelectorAll('.pill').forEach(function(b){b.classList.remove('active')});if(btn.classList.contains('pill'))btn.classList.add('active')}}
function startP(){if(pi)return;pi=setInterval(function(){if(ps>0){ps--;drawP()}else{pauseP();$('flbl').textContent='أحسنت! انتهت حصة التركيز 🎉';}},1000)}
function pauseP(){clearInterval(pi);pi=null}
function resetP(){pauseP();ps=baseSec;drawP()}
async function callAI(payload){
var r=await fetch(SB_URL+'/functions/v1/'+AI_FN,{method:'POST',headers:{'Content-Type':'application/json','apikey':SB_KEY},body:JSON.stringify(payload)});
var d=await r.json();if(!r.ok||d.error)throw new Error(d.error||'خطأ في الاتصال');return cleanM(d.reply);
}
function getChat(){var c=st.chats.find(function(x){return x.id===st.curChat});if(!c){c={id:'c'+Date.now(),title:'محادثة جديدة',msgs:[]};st.chats.unshift(c);st.curChat=c.id;saveSt()}return c}
function renderChat(){var c=getChat();$('cb').innerHTML=c.msgs.length?c.msgs.map(function(m){return'<div style="margin-top:6px;color:'+(m.role==='model'?'#16A34A':'#0F172A')+'"><b>'+(m.role==='model'?'أستاذ مذاكر':'أنت')+':</b> '+esc(cleanM(m.text))+'</div>'}).join(''):'مرحباً! أنا <b>أستاذ مذاكر</b>. اكتب سؤالك بالأسفل ومحادثاتك ستُحفظ تلقائياً.';$('cb').scrollTop=$('cb').scrollHeight}
function newChat(){var c={id:'c'+Date.now(),title:'محادثة '+(st.chats.length+1),msgs:[]};st.chats.unshift(c);st.curChat=c.id;saveSt();renderChat();$('chat-hist').style.display='none'}
function toggleChats(){var h=$('chat-hist');h.style.display=h.style.display==='none'?'block':'none';h.innerHTML=st.chats.map(function(c){return'<div style="display:flex;justify-content:space-between;padding:5px;border-bottom:1px solid var(--bd);cursor:pointer" onclick="st.curChat=\''+c.id+'\';saveSt();renderChat();$(\'chat-hist\').style.display=\'none\'"><span>💬 '+esc(c.title)+'</span><small>'+c.msgs.length+' رسائل</small></div>'}).join('')||'<small>لا توجد محادثات محفوظة.</small>'}
async function askAI(){
var q=$('cq').value.trim();if(!q)return;$('cq').value='';var c=getChat();if(!c.msgs.length)c.title=q.slice(0,26);
var hist=c.msgs.slice(-6);c.msgs.push({role:'user',text:q});renderChat();
$('cb').innerHTML+='<div id="aiw" style="color:#475569;margin-top:4px">⏳ جاري التفكير...</div>';$('cb').scrollTop=$('cb').scrollHeight;$('ai-btn').disabled=true;
try{var rep=await callAI({mode:'chat',prompt:q,history:hist,grade:st.grade,track:st.track,lang:st.lang});c.msgs.push({role:'model',text:rep});saveSt();syncProfile();renderChat()}
catch(e){if($('aiw'))$('aiw').outerHTML='<div style="color:#DC2626">خطأ: '+esc(e.message)+'</div>'}
$('ai-btn').disabled=false;
}
function pickOcrFile(e){
var f=e.target.files[0];if(!f)return;if(f.size>4*1024*1024){alert('يرجى اختيار ملف أقل من 4 ميجابايت');return}
ocrMime=f.type||'image/jpeg';var r=new FileReader();
r.onload=function(ev){ocrB64=ev.target.result.split(',')[1];if(ocrMime.startsWith('image/')){$('oi').src=ev.target.result;$('oi').style.display='block'}else{$('oi').style.display='none'}};
r.readAsDataURL(f);
}
function pickTtImg(e){
var f=e.target.files[0];if(!f)return;if(f.size>4*1024*1024){alert('يرجى اختيار صورة أقل من 4 ميجابايت');return}
ttMime=f.type||'image/jpeg';var r=new FileReader();
r.onload=function(ev){ttB64=ev.target.result.split(',')[1];$('tt-prev').src=ev.target.result;$('tt-prev').style.display='block'};
r.readAsDataURL(f);
}
async function runOcrAI(){
if(!ocrB64){alert('اختر صورة أو ملف PDF أولاً');return}
var out=$('ocr-out');out.style.display='block';out.textContent='⏳ جاري قراءة الملف وشرحه بالذكاء الاصطناعي...';$('ocr-btn').disabled=true;
try{out.textContent=await callAI({mode:'ocr',prompt:$('ocr-q').value,grade:st.grade,track:st.track,lang:st.lang,fileBase64:ocrB64,mimeType:ocrMime})}
catch(e){out.textContent='خطأ: '+e.message}
$('ocr-btn').disabled=false;
}
var days=[['mon','الإثنين'],['tue','الثلاثاء'],['wed','الأربعاء'],['thu','الخميس'],['fri','الجمعة'],['sat','السبت'],['sun','الأحد']];
$('tti').innerHTML=days.map(function(d){if(d[0]==='sun')return'<div class="ttr"><b>'+d[1]+'</b><span>عطلة — مراجعة عامة</span></div>';return'<div class="ttr"><b>'+d[1]+'</b><div style="display:flex;gap:8px"><label><input type="checkbox" '+(st.busy[d[0]+'_m']?'checked':'')+' onchange="st.busy[\''+d[0]+'_m\']=this.checked;saveSt();syncProfile()"> صباحاً</label><label><input type="checkbox" '+(st.busy[d[0]+'_a']?'checked':'')+' onchange="st.busy[\''+d[0]+'_a\']=this.checked;saveSt();syncProfile()"> مساءً</label></div></div>'}).join('');
function renderPlanRows(){
if(!st.planRows||!st.planRows.length){$('tto').innerHTML='<p style="font-size:.84rem;color:#475569">اضغط على «جدول سريع» أو «توليد من صورة الاستعمال» لإنشاء جدولك.</p>';$('pmr').innerHTML=$('tto').innerHTML;$('plan-prog').innerHTML='';updP();return}
var h='<table class="st"><thead><tr><th>الحصة</th><th>الحالة</th></tr></thead><tbody>';
st.planRows.forEach(function(r,idx){
var done=st.planDone.indexOf(idx)>=0,txt=r.length===3?('<b>'+esc(r[0])+'</b> ('+esc(r[1])+')<br>'+esc(r[2])):esc(r[0]);
h+='<tr style="'+(done?'background:#DCFCE7':'')+'"><td>'+txt+'</td><td><button class="btn '+(done?'bg':'bn')+'" style="padding:5px 9px;font-size:.78rem" onclick="togglePlanDone('+idx+')">'+(done?'✅ تمت':'⬜ إتمام')+'</button></td></tr>';
});
h+='</tbody></table>';
var pct=Math.round((st.planDone.length/st.planRows.length)*100);
var pb='<b>مدى إنجاز برنامج المراجعة: '+st.planDone.length+' / '+st.planRows.length+' ('+pct+'%)</b><div class="pbar"><div class="pfill" style="width:'+pct+'%"></div></div>';
$('plan-prog').innerHTML=pb;$('tto').innerHTML=h;$('pmr').innerHTML=pb+h;updP();
}
function togglePlanDone(idx){var i=st.planDone.indexOf(idx);if(i>=0)st.planDone.splice(i,1);else st.planDone.push(idx);saveSt();syncProfile();renderPlanRows()}
function mkPlan(){
var list=getCoefs(),pool=[];list.forEach(function(x){var n=x[1]>=6?3:(x[1]>=3?2:1);for(var k=0;k<n;k++)pool.push(x[0]+' (معامل '+x[1]+')')});
st.planRows=[];st.planDone=[];
days.forEach(function(d,i){var sl='19:00 - 20:30 (مساءً)';if(d[0]==='sun')sl='10:00 - 12:30 (صباحاً)';else if(!st.busy[d[0]+'_m']&&st.busy[d[0]+'_a'])sl='09:30 - 11:30 (صباحاً)';else if(st.busy[d[0]+'_m']&&!st.busy[d[0]+'_a'])sl='15:30 - 17:30 (مساءً)';else if(!st.busy[d[0]+'_m']&&!st.busy[d[0]+'_a'])sl='10:00 - 11:30 + 16:00 - 17:30';var sub=pool[i%pool.length]+(d[0]==='sun'?' + '+pool[(i+3)%pool.length]:'');st.planRows.push([d[1],sl,sub])});
saveSt();renderPlanRows();
}
async function mkPlanAI(){
var b64=ttB64||ocrB64,mm=ttMime||ocrMime;
$('tto').textContent='⏳ جاري قراءة صورة جدولك وبناء مخطط ذكي...';$('sched-btn').disabled=true;
try{var rep=await callAI({mode:'schedule',grade:st.grade,track:st.track,lang:st.lang,coefs:getCoefs(),busy:st.busy,fileBase64:b64,mimeType:mm});
st.planRows=rep.split('\n').map(function(l){return l.trim()}).filter(function(l){return l.length>3}).slice(0,10).map(function(l){return[l]});
st.planDone=[];saveSt();renderPlanRows();}
catch(e){$('tto').textContent='خطأ: '+e.message}
$('sched-btn').disabled=false;
}
function dlPlanImg(){
if(!st.planRows||!st.planRows.length)mkPlan();
var cv=document.createElement('canvas');cv.width=1000;cv.height=640;var ctx=cv.getContext('2d');
ctx.fillStyle='#FFFFFF';ctx.fillRect(0,0,1000,640);ctx.fillStyle='#0B1F3A';ctx.fillRect(0,0,1000,90);
ctx.fillStyle='#4ADE80';ctx.font='bold 30px Cairo, sans-serif';ctx.textAlign='center';ctx.fillText('مذاكر – برنامج المراجعة الأسبوعي',500,56);
ctx.textAlign='right';ctx.font='bold 21px Cairo, sans-serif';var y=140;
st.planRows.forEach(function(r,idx){ctx.fillStyle=idx%2===0?'#F4F7FB':'#E8F0FA';ctx.fillRect(30,y-28,940,48);ctx.fillStyle='#0B1F3A';var line=r.length===3?(r[0]+' | '+r[1]+' | '+r[2]):r[0];ctx.fillText(line.slice(0,68),950,y+4);y+=56});
var du=cv.toDataURL('image/png');$('tto').innerHTML+='<img src="'+du+'" class="th"><a href="'+du+'" download="moudhakkir-schedule.png" class="btn bg" style="margin-top:6px">⬇️ حفظ صورة الجدول</a>';var a=document.createElement('a');a.download='moudhakkir-schedule.png';a.href=du;a.click();
}
function updP(){
var lTot=db.lessons.length||1,lPct=Math.min(100,Math.round((st.read.length/lTot)*100));
var pTot=(st.planRows&&st.planRows.length)?st.planRows.length:0,pDone=st.planDone?st.planDone.length:0,pPct=pTot?Math.round((pDone/pTot)*100):0;
$('pgt').textContent='الدروس المقروءة: '+st.read.length+' | التمارين المنجزة: '+st.solved.length+' | حصص المراجعة: '+pDone+'/'+pTot;
$('prog-dash').innerHTML='<div><b>📚 الدروس ('+st.read.length+'/'+db.lessons.length+'):</b><div class="pbar"><div class="pfill" style="width:'+lPct+'%"></div></div></div>'
+'<div style="margin-top:8px"><b>📅 برنامج المراجعة ('+pDone+'/'+pTot+' — '+pPct+'%):</b><div class="pbar"><div class="pfill" style="width:'+pPct+'%"></div></div></div>'
+'<div style="margin-top:8px"><b>✍️ التمارين المحلولة:</b> '+st.solved.length+' تمرين</div>';
}
function renderCalc(){var list=getCoefs();$('calc-rows').innerHTML=list.map(function(x){return'<div class="ttr"><input class="cn" value="'+esc(x[0])+'" style="flex:2;min-width:110px;padding:6px;border:1px solid var(--bd);border-radius:7px"><input class="cg" type="number" step="0.25" min="0" max="20" placeholder="/20" style="width:72px;padding:6px;border:1px solid var(--bd);border-radius:7px"><input class="cc" type="number" step="0.5" min="1" value="'+x[1]+'" style="width:62px;padding:6px;border:1px solid var(--bd);border-radius:7px"></div>'}).join('')}
function addCalcRow(){var d=document.createElement('div');d.className='ttr';d.innerHTML='<input class="cn" placeholder="مادة إضافية" style="flex:2;min-width:110px;padding:6px;border:1px solid var(--bd);border-radius:7px"><input class="cg" type="number" step="0.25" min="0" max="20" placeholder="/20" style="width:72px;padding:6px;border:1px solid var(--bd);border-radius:7px"><input class="cc" type="number" step="0.5" min="1" value="1" style="width:62px;padding:6px;border:1px solid var(--bd);border-radius:7px">';$('calc-rows').appendChild(d)}
function toggleCalcMode(){var v=$('calc-term').value;$('calc-subj-box').style.display=v==='yr'?'none':'block';$('calc-yr-box').style.display=v==='yr'?'block':'none';$('calc-res').style.display='none'}
function computeAvg(){
var v=$('calc-term').value,res=$('calc-res'),avg=0,msg='';
if(v==='yr'){var s1=Number($('yr-s1').value),s2=Number($('yr-s2').value);avg=(s1+s2)/2;msg='المعدل السنوي العام: '+avg.toFixed(2)+' / 20'}
else{var ns=document.querySelectorAll('.cg'),cs=document.querySelectorAll('.cc'),tot=0,sumC=0;for(var i=0;i<ns.length;i++){if(ns[i].value!==''){var g=Number(ns[i].value),c=Number(cs[i].value)||1;tot+=g*c;sumC+=c}}if(!sumC){alert('أدخل نقطة واحدة على الأقل');return}avg=tot/sumC;msg='مجموع النقط: '+tot.toFixed(2)+' | مجموع المعاملات: '+sumC+'<br><b>المعدل العام: '+avg.toFixed(2)+' / 20</b>'}
var men=avg>=16?'حسن جداً 🌟':(avg>=14?'حسن 👏':(avg>=12?'مستحسن 👍':(avg>=10?'مقبول (ناجح) ✓':'يحتاج لمراجعة إضافية 💪')));
res.style.display='block';res.innerHTML=msg+'<br>الملاحظة: <b>'+men+'</b>';
}
function openAuth(){$('auth-md').className='modal open';$('auth-msg').style.display='none'}
function swAuth(m){authMode=m;$('at-in').classList.toggle('active',m===1);$('at-up').classList.toggle('active',m===2);$('au-name-box').style.display=m===2?'block':'none';$('au-sub').textContent=m===1?'دخول للحساب':'إنشاء الحساب الآن ✓'}
function showAuthMsg(t,ok){var m=$('auth-msg');m.style.display='block';m.style.background=ok?'#DCFCE7':'#FEE2E2';m.style.color=ok?'#14532D':'#7F1D1D';m.textContent=t}
function trErr(m){if(/already registered/i.test(m))return'هذا البريد مسجل مسبقاً — اضغط «دخول» أو جرّب بريداً جديداً.';if(/Invalid login/i.test(m))return'البريد أو كلمة المرور غير صحيحة.';if(/not confirmed/i.test(m))return'الحساب غير مؤكد — أطفئ Confirm email في Supabase وجرّب بريداً جديداً.';return m}
async function submitAuth(e){
e.preventDefault();if(!sb)return;
var email=$('au-email').value.trim(),pass=$('au-pass').value;
try{
if(authMode===2){
var name=$('au-name').value.trim();if(!name){showAuthMsg('أدخل اسمك الكامل',false);return}
var res=await sb.auth.signUp({email:email,password:pass,options:{data:{full_name:name}}});
if(res.error)throw res.error;
if(!res.data.session)throw new Error('تأكد من إطفاء Confirm email في Supabase أولاً');
curUser=res.data.user;var code='BK-'+Math.floor(10000+Math.random()*90000);
var ins=await sb.from('student_profiles').insert({id:curUser.id,full_name:name,email:email,student_code:code,grade_id:st.grade,track_id:st.track,read_ids:st.read,solved_ids:st.solved,busy_slots:st.busy,ai_chats:st.chats}).select().single();
if(ins.error)throw ins.error;curProf=ins.data;applyProf();showAuthMsg('تم إنشاء حسابك! رمزك الخاص: '+code,true);
}else{
var res2=await sb.auth.signInWithPassword({email:email,password:pass});
if(res2.error)throw res2.error;curUser=res2.data.user;await loadProfile();showAuthMsg('تم تسجيل الدخول بنجاح!',true);
}
}catch(err){showAuthMsg(trErr(err.message),false)}
}
async function loadProfile(){
if(!sb||!curUser)return;
var r=await sb.from('student_profiles').select('*').eq('id',curUser.id).maybeSingle();
if(r.data){curProf=r.data;applyProf()}
else{
var code='BK-'+Math.floor(10000+Math.random()*90000),nmU=(curUser.user_metadata&&curUser.user_metadata.full_name)||curUser.email.split('@')[0];
var ins=await sb.from('student_profiles').insert({id:curUser.id,full_name:nmU,email:curUser.email,student_code:code,grade_id:st.grade,track_id:st.track,read_ids:st.read,solved_ids:st.solved,busy_slots:st.busy,ai_chats:st.chats}).select().single();
if(ins.data){curProf=ins.data;applyProf()}
}
}
function applyProf(){
if(!curProf)return;$('auth-guest').style.display='none';$('auth-user').style.display='block';
$('u-name').textContent=curProf.full_name;$('u-email').textContent=curProf.email||'';$('u-code').textContent=curProf.student_code||'BK-0000';
$('auth-btn').textContent='⚙️ '+curProf.full_name.split(' ')[0]+' ('+(curProf.student_code||'')+')';
if(curProf.grade_id)st.grade=curProf.grade_id;if(curProf.track_id!==undefined)st.track=curProf.track_id||'';
if(Array.isArray(curProf.read_ids)&&curProf.read_ids.length)st.read=curProf.read_ids;
if(Array.isArray(curProf.solved_ids)&&curProf.solved_ids.length)st.solved=curProf.solved_ids;
if(Array.isArray(curProf.ai_chats)&&curProf.ai_chats.length){st.chats=curProf.ai_chats;st.curChat=st.chats[0].id;renderChat()}
saveSt();renderUI();loadC();
}
async function syncProfile(){if(!sb||!curUser)return;await sb.from('student_profiles').update({grade_id:st.grade,track_id:st.track,read_ids:st.read,solved_ids:st.solved,busy_slots:st.busy,ai_chats:st.chats,updated_at:new Date().toISOString()}).eq('id',curUser.id)}
async function stuLogout(){if(sb)await sb.auth.signOut();curUser=null;curProf=null;$('auth-guest').style.display='block';$('auth-user').style.display='none';$('auth-btn').textContent='⚙️ الحساب والإعدادات';$('auth-md').className='modal'}
renderPlanRows();renderChat();setLang(st.lang);
if(sb){
sb.auth.getSession().then(function(s){if(s.data&&s.data.session){curUser=s.data.session.user;loadProfile()}});
Promise.all([sb.from('cycles').select('*').order('order_index'),sb.from('grades').select('*').order('order_index'),sb.from('tracks').select('*'),sb.from('subjects').select('*')]).then(function(r){
if(r[0].error){$('err').style.display='block';$('err').textContent=r[0].error.message;return}
db.cycles=r[0].data||[];db.grades=r[1].data||[];db.tracks=r[2].data||[];db.subjects=r[3].data||[];renderUI();loadC();
})}
