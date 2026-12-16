<!DOCTYPE html><html lang="fr"><head><meta charset="utf-8"><title>MeloLink</title>
<meta name="claude:search" content="MeloLink est un réseau social musical qui met en relation artistes débutants et créateurs de contenu. On y crée un profil, découvre des membres, propose des collaborations et échange par messages. Design sombre violet et rose. Proche d’un mélange entre SoundCloud et LinkedIn.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#0b0b10;--card:#16161f;--bd:#262634;--tx:#f4f3fa;--mu:#9a98b0;--v:#8b5cf6;--p:#ec4899;--g:linear-gradient(135deg,#8b5cf6,#ec4899);color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(800px 400px at 80% -10%,#8b5cf633,transparent),var(--bg);color:var(--tx);font:16px/1.5 system-ui,-apple-system,Segoe UI,sans-serif}
nav{display:flex;gap:6px;align-items:center;padding:12px 16px;position:sticky;top:0;background:#0b0b10dd;backdrop-filter:blur(10px);z-index:5;overflow-x:auto;border-bottom:1px solid var(--bd)}
nav a{color:var(--mu);text-decoration:none;padding:6px 12px;border-radius:99px;white-space:nowrap;font-size:14px}nav a.on{color:#fff;background:var(--card)}
.logo{font-weight:800;font-size:20px;background:var(--g);-webkit-background-clip:text;background-clip:text;color:transparent;margin-right:auto;text-decoration:none}
main{max-width:900px;margin:0 auto;padding:20px 16px 60px;animation:f .35s}@keyframes f{from{opacity:0;transform:translateY(8px)}}
h1{font-size:clamp(30px,7vw,48px);line-height:1.1;margin:.3em 0}h2{margin:1.2em 0 .5em}
.card{background:var(--card);border:1px solid var(--bd);border-radius:20px;padding:16px;margin:10px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:12px}
button,.btn{font:inherit;border:0;border-radius:99px;padding:10px 18px;background:var(--g);color:#fff;cursor:pointer;text-decoration:none;display:inline-block;transition:transform .15s}button:hover{transform:scale(1.04)}
.ghost{background:transparent;border:1px solid var(--bd);color:var(--tx)}.sm{padding:6px 12px;font-size:14px}
input,select,textarea{font:inherit;width:100%;background:#0f0f16;color:var(--tx);border:1px solid var(--bd);border-radius:12px;padding:10px;margin:4px 0 10px}
label{font-size:13px;color:var(--mu)}.tag{display:inline-block;font-size:12px;padding:2px 10px;border-radius:99px;background:#8b5cf622;color:#c4b5fd;margin:2px 4px 2px 0}
.av{width:44px;height:44px;border-radius:50%;background:var(--g);display:grid;place-items:center;font-weight:700;flex:none;overflow:hidden}.av img{width:100%;height:100%;object-fit:cover}
.row{display:flex;gap:12px;align-items:center}.mu{color:var(--mu);font-size:14px}.err{color:#fb7185;font-size:14px}
.msg{max-width:80%;padding:8px 12px;border-radius:16px;margin:4px 0;background:var(--card)}.me{margin-left:auto;background:#8b5cf644}
.stat{text-align:center}.stat b{font-size:28px;display:block}.warn{font-size:12px;color:var(--mu);border:1px dashed var(--bd);border-radius:12px;padding:8px;margin-top:20px}
</style></head><body>
<nav id="nav"></nav><main id="app"></main>
<script>
const $=s=>document.querySelector(s),esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const GENRES=["Pop","Hip-hop","Électro","Rock","Lo-fi","R&B","Jazz","Afro"],VTYPES=["Vlog","Gaming","Cuisine","Voyage","Sport","Tutoriel","Court métrage"];
let db;const KEY="melolink_v1";
function load(){try{db=JSON.parse(localStorage.getItem(KEY))}catch(e){db=null}
if(!db){db={users:[],collabs:[],msgs:[],notifs:[],reports:[],blocks:[],me:null};
[["Luna Wave","artist","Pop,Électro","Chanteuse pop électro, premiers EP en préparation."],["Kito Beats","artist","Hip-hop,Lo-fi","Producteur lo-fi, instrumentaux libres de droits."],["Nova Keys","artist","Jazz,R&B","Pianiste et compositrice."],["Vlog by Ana","creator","Vlog,Voyage","Vlogs de voyage, cherche des musiques chill."],["PixelRun","creator","Gaming","Chaîne gaming, besoin de musiques énergiques."]]
.forEach((u,i)=>db.users.push({id:"d"+i,name:u[0],type:u[1],tags:u[2].split(","),bio:u[3],plan:"free",demo:1,links:"",pic:""}))}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(db))}catch(e){}}
const me=()=>db.users.find(u=>u.id===db.me),uid=()=>Math.random().toString(36).slice(2,10);
async function hash(p){const b=await crypto.subtle.digest("SHA-256",new TextEncoder().encode(p+"melolink"));return[...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")}
function notify(to,text){db.notifs.push({id:uid(),to,text,t:Date.now(),read:0})}
const av=u=>`<div class="av">${u.pic?`<img src="${esc(u.pic)}" alt="">`:esc(u.name[0].toUpperCase())}</div>`;
function go(h){location.hash=h}
function nav(){const r=location.hash.slice(1)||"home",m=me(),n=m?db.notifs.filter(x=>x.to===m.id&&!x.read).length:0;
const L=[["home","Accueil"],["discover","Découvrir"],["plans","Offres"]].concat(m?[["dash","Tableau de bord"],["msgs","Messages"],["notifs","🔔"+(n||"")]]:[["auth","Connexion"]]);
$("#nav").innerHTML=`<a class="logo" href="#home">MeloLink</a>`+L.map(l=>`<a href="#${l[0]}" class="${r===l[0]?"on":""}">${l[1]}</a>`).join("")+(m?`<a href="#" id="out">Quitter</a>`:"");
if(m)$("#out").onclick=e=>{e.preventDefault();db.me=null;save();go("home");render()}}
function home(){return`<h1>La musique rencontre <span style="background:var(--g);-webkit-background-clip:text;background-clip:text;color:transparent">les créateurs.</span></h1>
<p class="mu">Artistes débutants : faites écouter vos morceaux. Créateurs : trouvez la musique de vos vidéos.</p>
<a class="btn" href="#auth">Rejoindre MeloLink</a> <a class="btn ghost" href="#discover">Découvrir les artistes</a>
<h2>Fonctionnalités</h2><div class="grid">${[["🎤","Profils artistes","Bio, genres, morceaux et réseaux."],["🎬","Profils créateurs","Vos vidéos et les musiques recherchées."],["🤝","Collaborations","Proposez, acceptez ou refusez."],["💬","Messagerie","Échangez, bloquez, signalez."]].map(f=>`<div class="card"><div style="font-size:26px">${f[0]}</div><b>${f[1]}</b><div class="mu">${f[2]}</div></div>`).join("")}</div>
<h2>Témoignages <span class="tag">fictifs · démonstration</span></h2><div class="grid"><div class="card">« J’ai trouvé ma musique en 10 minutes. »<div class="mu">— Utilisateur fictif</div></div><div class="card">« Mes premières collaborations ! »<div class="mu">— Artiste fictive</div></div></div>`}
function auth(){return`<h1>Rejoindre MeloLink</h1><div class="grid"><form class="card" id="reg"><b>Créer un compte</b><br><label>E-mail</label><input name="email" type="email" required><label>Mot de passe (8 caractères min.)</label><input name="pw" type="password" minlength="8" required><label>Pseudonyme</label><input name="name" required maxlength="30"><label>Type de compte</label><select name="type"><option value="artist">Artiste</option><option value="creator">Créateur</option></select><label>Photo de profil (facultatif)</label><input name="pic" type="file" accept="image/*"><label><input type="checkbox" name="age" required style="width:auto"> J’ai 15 ans ou plus, ou l’accord d’un parent</label><div class="err" id="e1"></div><button>Créer mon compte</button></form>
<form class="card" id="log"><b>Connexion</b><br><label>E-mail</label><input name="email" type="email" required><label>Mot de passe</label><input name="pw" type="password" required><div class="err" id="e2"></div><button>Se connecter</button></form></div>`}
function bindAuth(){
$("#reg").onsubmit=async e=>{e.preventDefault();const f=new FormData(e.target),em=f.get("email").trim().toLowerCase(),nm=f.get("name").trim();
if(db.users.some(u=>u.email===em||u.name.toLowerCase()===nm.toLowerCase()))return $("#e1").textContent="E-mail ou pseudonyme déjà utilisé.";
let pic="";const file=f.get("pic");if(file&&file.size){if(file.size>150000)return $("#e1").textContent="Photo trop lourde (150 Ko max).";pic=await new Promise(r=>{const x=new FileReader;x.onload=()=>r(x.result);x.readAsDataURL(file)})}
const u={id:uid(),email:em,pw:await hash(f.get("pw")),name:nm,type:f.get("type"),tags:[],bio:"",links:"",pic,plan:"free",tracks:[],need:"",priv:0};db.users.push(u);db.me=u.id;save();go("dash");render()};
$("#log").onsubmit=async e=>{e.preventDefault();const f=new FormData(e.target),h=await hash(f.get("pw")),u=db.users.find(x=>x.email===f.get("email").trim().toLowerCase()&&x.pw===h);
if(!u)return $("#e2").textContent="Identifiants incorrects.";db.me=u.id;save();go("dash");render()}}
function dash(){const m=me();if(!m)return go("auth");const art=m.type==="artist",lim=m.plan==="free"?3:30,used=db.collabs.filter(c=>c.from===m.id).length,nc=db.collabs.filter(c=>c.to===m.id&&c.status==="pending").length;
const sug=db.users.filter(u=>u.id!==m.id&&u.type!==m.type).slice(0,3);
return`<div class="row">${av(m)}<div><h1 style="font-size:26px;margin:0">${esc(m.name)}</h1><span class="mu">${art?"Artiste":"Créateur"} · offre ${m.plan}</span></div></div>
<div class="grid" style="margin-top:12px"><div class="card stat"><b>${used}/${lim}</b>demandes envoyées</div><div class="card stat"><b>${nc}</b>demandes reçues</div><div class="card stat"><b>${db.collabs.filter(c=>c.status==="accepted"&&(c.from===m.id||c.to===m.id)).length}</b>collaborations</div></div>
<h2>Mon profil</h2><form class="card" id="prof"><label>Biographie / activité</label><textarea name="bio" rows="3" maxlength="400">${esc(m.bio)}</textarea>
<label>${art?"Genres":"Types de vidéos"}</label><div>${(art?GENRES:VTYPES).map(g=>`<label style="margin-right:10px"><input type="checkbox" name="tags" value="${g}" style="width:auto" ${m.tags.includes(g)?"checked":""}> ${g}</label>`).join("")}</div>
${art?`<label>Liens audio autorisés (SoundCloud, Bandcamp, YouTube… un par ligne ; uniquement vos œuvres ou celles dont vous détenez les droits)</label><textarea name="tracks" rows="3">${esc((m.tracks||[]).join("\n"))}</textarea>`:`<label>Musiques recherchées</label><textarea name="need" rows="2">${esc(m.need||"")}</textarea>`}
<label>Réseaux sociaux (liens publics)</label><input name="links" value="${esc(m.links)}"><label><input type="checkbox" name="priv" style="width:auto" ${m.priv?"checked":""}> Profil masqué de la découverte</label><button>Enregistrer</button> <span id="ok" class="mu"></span></form>
<h2>Suggestions</h2><div class="grid">${sug.map(card).join("")||`<div class="mu">Aucune suggestion.</div>`}</div>`}
function bindDash(){$("#prof").onsubmit=e=>{e.preventDefault();const f=new FormData(e.target),m=me();m.bio=f.get("bio");m.tags=f.getAll("tags");m.links=f.get("links");m.priv=f.get("priv")?1:0;
if(m.type==="artist")m.tracks=f.get("tracks").split("\n").map(s=>s.trim()).filter(s=>/^https:\/\//.test(s));else m.need=f.get("need");save();$("#ok").textContent="Enregistré ✓"};bindCollab()}
function card(u){const m=me();return`<div class="card"><div class="row">${av(u)}<div><b>${esc(u.name)}</b>${u.demo?` <span class="tag">démo</span>`:""}<div class="mu">${u.type==="artist"?"Artiste":"Créateur"}</div></div></div><p>${esc(u.bio)||"<span class='mu'>Pas de bio.</span>"}</p>${(u.tags||[]).map(t=>`<span class="tag">${esc(t)}</span>`).join("")}
${(u.tracks||[]).map(t=>`<div><a href="${esc(t)}" target="_blank" rel="noopener noreferrer" style="color:#c4b5fd">♪ Écouter</a></div>`).join("")}
<div style="margin-top:10px"><button class="sm" data-collab="${u.id}">Proposer une collaboration</button></div></div>`}
function bindCollab(){document.querySelectorAll("[data-collab]").forEach(b=>b.onclick=()=>{const m=me();if(!m)return go("auth");const to=db.users.find(u=>u.id===b.dataset.collab);
if(db.blocks.some(x=>x.by===to.id&&x.who===m.id))return alert("Impossible de contacter cet utilisateur.");
if(db.collabs.some(c=>c.from===m.id&&c.to===to.id))return alert("Demande déjà envoyée.");
const lim=m.plan==="free"?3:30;if(db.collabs.filter(c=>c.from===m.id).length>=lim)return alert("Limite atteinte : passez à l’offre Premium.");
const t=prompt("Message d’introduction pour "+to.name+" :");if(!t||!t.trim())return;
db.collabs.push({id:uid(),from:m.id,to:to.id,status:"pending",t:Date.now()});db.msgs.push({id:uid(),from:m.id,to:to.id,text:t.trim().slice(0,500),t:Date.now()});notify(to.id,`${m.name} vous propose une collaboration.`);save();alert("Demande envoyée ✓")})}
let q="",fg="",ft="";
function discover(){const m=me(),list=db.users.filter(u=>u.id!==db.me&&!u.priv&&u.name.toLowerCase().includes(q.toLowerCase())&&(!fg||u.tags.includes(fg))&&(!ft||u.type===ft));
return`<h1 style="font-size:30px">Découvrir</h1><div class="grid"><input id="q" placeholder="Rechercher un pseudonyme" value="${esc(q)}"><select id="fg"><option value="">Tous les genres / vidéos</option>${GENRES.concat(VTYPES).map(g=>`<option ${fg===g?"selected":""}>${g}</option>`).join("")}</select><select id="ft"><option value="">Tous les profils</option><option value="artist" ${ft==="artist"?"selected":""}>Artistes</option><option value="creator" ${ft==="creator"?"selected":""}>Créateurs</option></select></div><div class="grid">${list.map(card).join("")||`<p class="mu">Aucun résultat.</p>`}</div>`}
function bindDisc(){const r=()=>{q=$("#q").value;fg=$("#fg").value;ft=$("#ft").value;const p=$("#q").selectionStart;render();$("#q").focus();$("#q").setSelectionRange(p,p)};$("#q").oninput=r;$("#fg").onchange=r;$("#ft").onchange=r;bindCollab()}
let peer=null;
function msgs(){const m=me();if(!m)return go("auth");const ids=[...new Set(db.msgs.filter(x=>x.from===m.id||x.to===m.id).map(x=>x.from===m.id?x.to:x.from))],reqs=db.collabs.filter(c=>c.to===m.id&&c.status==="pending");
const U=id=>db.users.find(u=>u.id===id);
let h=`<h1 style="font-size:30px">Messages</h1>`+reqs.map(c=>`<div class="card"><b>${esc(U(c.from).name)}</b> propose une collaboration <div style="margin-top:8px"><button class="sm" data-acc="${c.id}">Accepter</button> <button class="sm ghost" data-ref="${c.id}">Refuser</button></div></div>`).join("")+
`<div>${ids.map(i=>`<a href="#msgs" data-peer="${i}" class="tag" style="padding:6px 14px;font-size:14px">${esc(U(i).name)}</a>`).join("")||`<p class="mu">Aucune conversation. Proposez une collaboration depuis « Découvrir ».</p>`}</div>`;
if(peer&&U(peer)){const th=db.msgs.filter(x=>(x.from===m.id&&x.to===peer)||(x.from===peer&&x.to===m.id)).sort((a,b)=>a.t-b.t);
h+=`<div class="card"><div class="row"><b style="margin-right:auto">${esc(U(peer).name)}</b><button class="sm ghost" id="blk">Bloquer</button><button class="sm ghost" id="rep">Signaler</button></div>${th.map(x=>`<div class="msg ${x.from===m.id?"me":""}">${esc(x.text)}</div>`).join("")}
<form id="snd" class="row"><input name="t" placeholder="Votre message" maxlength="500" required style="margin:8px 0"><button>Envoyer</button></form></div>`}return h}
function bindMsgs(){const m=me();document.querySelectorAll("[data-peer]").forEach(a=>a.onclick=e=>{e.preventDefault();peer=a.dataset.peer;render()});
const set=(id,s)=>{const c=db.collabs.find(x=>x.id===id);c.status=s;notify(c.from,`${m.name} a ${s==="accepted"?"accepté":"refusé"} votre demande.`);save();render()};
document.querySelectorAll("[data-acc]").forEach(b=>b.onclick=()=>set(b.dataset.acc,"accepted"));document.querySelectorAll("[data-ref]").forEach(b=>b.onclick=()=>set(b.dataset.ref,"refused"));
if($("#snd"))$("#snd").onsubmit=e=>{e.preventDefault();if(db.blocks.some(x=>x.by===peer&&x.who===m.id))return alert("Message non remis.");db.msgs.push({id:uid(),from:m.id,to:peer,text:new FormData(e.target).get("t").trim(),t:Date.now()});notify(peer,`Nouveau message de ${m.name}.`);save();render()};
if($("#blk"))$("#blk").onclick=()=>{if(confirm("Bloquer cet utilisateur ?")){db.blocks.push({by:m.id,who:peer});save();peer=null;render()}};
if($("#rep"))$("#rep").onclick=()=>{const r=prompt("Motif du signalement :");if(r){db.reports.push({id:uid(),by:m.id,who:peer,reason:r.slice(0,300),t:Date.now()});save();alert("Signalement enregistré.")}}}
function notifs(){const m=me();if(!m)return go("auth");const l=db.notifs.filter(n=>n.to===m.id).sort((a,b)=>b.t-a.t);l.forEach(n=>n.read=1);save();return`<h1 style="font-size:30px">Notifications</h1>`+(l.map(n=>`<div class="card">${esc(n.text)}<div class="mu">${new Date(n.t).toLocaleString("fr-FR")}</div></div>`).join("")||`<p class="mu">Rien pour l’instant.</p>`)}
function plans(){const m=me(),P=[["Gratuit","0 €",["Création de profil","Découverte des membres","3 demandes de collaboration"],"free"],["Premium","4,99 €/mois",["Profil mis en avant","Jusqu’à 30 demandes","Statistiques supplémentaires"],"premium"],["Visibilité","9,99 €",["Mise en avant temporaire du profil"],"boost"]];
return`<h1 style="font-size:30px">Offres</h1><div class="grid">${P.map(p=>`<div class="card"><b>${p[0]}</b><div style="font-size:24px">${p[1]}</div><ul class="mu">${p[2].map(x=>`<li>${x}</li>`).join("")}</ul><button class="sm" data-plan="${p[3]}">${p[3]==="free"?"Choisir":"Bientôt disponible"}</button></div>`).join("")}</div><div class="warn">Aucun paiement réel n’est possible dans cette version : les offres payantes seront activées lorsqu’un prestataire de paiement sera branché.</div>`}
function render(){nav();const r=location.hash.slice(1)||"home",A=$("#app");
const V={home,auth,dash,discover,msgs,notifs,plans};A.innerHTML=(V[r]||home)()+(r==="home"?`<div class="warn">Version MVP : les données sont stockées dans ce navigateur uniquement (démo), pas sur un serveur.</div>`:"");
({auth:bindAuth,dash:bindDash,discover:bindDisc,msgs:bindMsgs})[r]?.();
document.querySelectorAll("[data-plan]").forEach(b=>b.onclick=()=>alert(b.dataset.plan==="free"?"Vous êtes sur l’offre gratuite.":"Les paiements ne sont pas encore activés."))}
load();addEventListener("hashchange",render);render();
</script></body></html>
