# Regalito-31
Regalo
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#5b1f32">
<title>Un pedacito de mí para ti</title>
<style>
:root{--wine:#64283d;--deep:#351923;--rose:#d7a6a8;--cream:#fff8f0;--ink:#513a3d}
*{box-sizing:border-box}
body{margin:0;background:#f4e9e1;color:var(--ink);font-family:Georgia,'Times New Roman',serif}
button,input,textarea{font:inherit}
.hero{min-height:100vh;display:grid;place-items:center;padding:28px 18px;text-align:center;background:radial-gradient(circle at 20% 20%,#a86b78 0 1px,transparent 2px),radial-gradient(circle at 80% 30%,#d7a6a8 0 1px,transparent 2px),linear-gradient(145deg,#2e1721,#6c3045 58%,#9b6570);background-size:90px 90px,130px 130px,auto;color:#fff8f0}
.hero-inner{max-width:650px}
.eyebrow{letter-spacing:.22em;text-transform:uppercase;font:11px Arial,sans-serif;color:#f0cfd0}
h1{font-size:clamp(2.6rem,9vw,5.2rem);font-weight:normal;line-height:1.04;margin:20px 0}
.hero p{font-style:italic;font-size:1.15rem;line-height:1.7;color:#f5e5df}
.primary,.small-btn{border:1px solid #e9c9c7;background:#f9eee8;color:#64283d;padding:13px 22px;border-radius:30px;cursor:pointer;transition:.2s}
.primary{margin-top:22px}.primary:hover,.small-btn:hover{transform:translateY(-2px);background:white}
main{max-width:850px;margin:auto;padding:30px 18px 70px}
.section{background:var(--cream);border:1px solid #ead9d0;border-radius:18px;padding:clamp(22px,5vw,42px);margin:22px 0;box-shadow:0 12px 35px #59313a0d}
.kicker{font:10px Arial,sans-serif;letter-spacing:.2em;text-transform:uppercase;color:#a56a75}
h2{font-size:2rem;font-weight:normal;color:var(--wine);margin:10px 0 20px}
.note{font-style:italic;line-height:1.7;color:#866b6c}
textarea{width:100%;min-height:230px;resize:vertical;border:1px solid #e4cfc8;border-radius:12px;padding:17px;background:#fffdfa;color:#513a3d;line-height:1.7;outline-color:#a56a75}
.hint{font:12px Arial,sans-serif;color:#927d7b;margin-top:9px}
.photo-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:13px}
.photo-slot{min-height:170px;border:1px dashed #cdaeb0;border-radius:12px;display:grid;place-items:center;text-align:center;padding:12px;background:#fffdfa;overflow:hidden}
.photo-slot img{width:100%;height:170px;object-fit:cover;border-radius:9px}
.photo-slot label{cursor:pointer;color:#98616c;font-size:.95rem}
.photo-slot input{display:none}
.surprises{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:12px}
.surprise{border:1px solid #e8d4cf;border-radius:12px;background:#fffdfa;padding:20px 12px;color:var(--wine);cursor:pointer;min-height:125px}
.surprise span{display:block;font-size:1.8rem;margin-bottom:10px}
.reveal{display:none;margin-top:12px;font-style:italic;line-height:1.5;color:#76515a}
.surprise.open .reveal{display:block}
.midnight{background:linear-gradient(135deg,#4a1e30,#7d4050);color:#fff8f0;text-align:center}
.midnight h2{color:#fff1e9}
.midnight textarea{background:#fffaf5}
footer{text-align:center;padding:15px;color:#9a7778;font-size:.9rem;font-style:italic}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:16px}
.secondary{background:transparent;border:1px solid #b98d91;color:#754453;padding:12px 18px;border-radius:25px;cursor:pointer}
@media(max-width:520px){.section{border-radius:14px}.hero{min-height:92vh}}
</style>
</head>
<body>
<header class="hero">
 <div class="hero-inner">
  <div class="eyebrow">31 de diciembre · Para ti</div>
  <h1>Un pedacito<br>de mí para ti</h1>
  <p>Hay regalos que no se envuelven.<br>Este está hecho de palabras, recuerdos y cariño.</p>
  <button class="primary" onclick="document.getElementById('carta').scrollIntoView({behavior:'smooth'})">Abrir mi regalo ♡</button>
 </div>
</header>
<main>
 <section class="section" id="carta">
  <div class="kicker">01 · Lo que quiero decirte</div>
  <h2>Una carta para ti</h2>
  <p class="note">Este espacio es tuyo. Escribe aquí todo eso que quisieras decirle con tus propias palabras.</p>
  <textarea id="letter" placeholder="Mi amor…&#10;&#10;Antes de que termine este año, quiero decirte…"></textarea>
  <div class="hint">Tu texto se queda en esta página mientras la tengas abierta. Descarga tu regalo al final para conservarlo.</div>
 </section>
 <section class="section">
  <div class="kicker">02 · Nuestra historia</div>
  <h2>Momentos que guardo</h2>
  <p class="note">Agrega algunas fotografías que te recuerden momentos especiales de ustedes.</p>
  <div class="photo-grid">
   <div class="photo-slot"><label>＋<br>Agregar recuerdo 1<input type="file" accept="image/*" onchange="showPhoto(this)"></label></div>
   <div class="photo-slot"><label>＋<br>Agregar recuerdo 2<input type="file" accept="image/*" onchange="showPhoto(this)"></label></div>
   <div class="photo-slot"><label>＋<br>Agregar recuerdo 3<input type="file" accept="image/*" onchange="showPhoto(this)"></label></div>
  </div>
 </section>
 <section class="section">
  <div class="kicker">03 · Para descubrir despacito</div>
  <h2>Pequeñas sorpresas</h2>
  <p class="note">Toca cada sobre para descubrir un espacio que puedes personalizar.</p>
  <div class="surprises">
   <button class="surprise" onclick="toggle(this)"><span>✉</span>Algo que admiro de ti<div class="reveal" contenteditable="true">Escribe aquí qué admiras de él…</div></button>
   <button class="surprise" onclick="toggle(this)"><span>♡</span>Un recuerdo favorito<div class="reveal" contenteditable="true">Escribe aquí ese recuerdo que te hace feliz…</div></button>
   <button class="surprise" onclick="toggle(this)"><span>✧</span>Algo que deseo vivir contigo<div class="reveal" contenteditable="true">Escribe aquí un deseo para ustedes…</div></button>
  </div>
  <p class="hint">Puedes editar el texto de cada sorpresa después de abrirla.</p>
 </section>
 <section class="section midnight">
  <div class="kicker" style="color:#f0cfd0">04 · Cuando el reloj marque las doce</div>
  <h2>Mi deseo para nosotros</h2>
  <p class="note" style="color:#f5e5df">Un último mensaje para comenzar un nuevo año, incluso desde la distancia.</p>
  <textarea id="wish" placeholder="Mi deseo para nosotros este nuevo año es…"></textarea>
 </section>
 <section class="section">
  <div class="kicker">05 · El cierre</div>
  <h2>Con todo mi cariño,</h2>
  <textarea id="signature" style="min-height:85px" placeholder="Escribe tu nombre o la forma en que sueles despedirte…"></textarea>
  <div class="actions">
   <button class="primary" onclick="downloadPage()">Guardar mi regalo</button>
   <button class="secondary" onclick="window.scrollTo({top:0,behavior:'smooth'})">Volver al comienzo ↑</button>
  </div>
  <p class="hint">Al guardar, se descargará una copia HTML de esta página. Ábrela para revisar tu regalo y compartir el archivo.</p>
 </section>
</main>
<footer>Hecho con cariño, para empezar el año con un recuerdo bonito. ♡</footer>
<script>
function showPhoto(input){
 const file=input.files&&input.files[0]; if(!file)return;
 const reader=new FileReader();
 reader.onload=e=>{const slot=input.closest('.photo-slot');slot.innerHTML='';const img=document.createElement('img');img.src=e.target.result;img.alt='Recuerdo';slot.appendChild(img)};
 reader.readAsDataURL(file);
}
function toggle(el){el.classList.toggle('open')}
function downloadPage(){
 const clone=document.documentElement.cloneNode(true);
 const originalFields=[...document.querySelectorAll('textarea')];
 const clonedFields=[...clone.querySelectorAll('textarea')];
 originalFields.forEach((field,i)=>{clonedFields[i].textContent=field.value});
 const originalReveals=[...document.querySelectorAll('.reveal')];
 const clonedReveals=[...clone.querySelectorAll('.reveal')];
 originalReveals.forEach((el,i)=>{clonedReveals[i].textContent=el.innerText});
 const originalPhotos=[...document.querySelectorAll('.photo-slot img')];
 const clonedSlots=[...clone.querySelectorAll('.photo-slot')];
 originalPhotos.forEach((img,i)=>{clonedSlots[i].innerHTML='';const copy=document.createElement('img');copy.src=img.src;copy.alt='Recuerdo';clonedSlots[i].appendChild(copy)});
 const blob=new Blob(['<!DOCTYPE html>\n'+clone.outerHTML],{type:'text/html;charset=utf-8'});
 const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download='Un-pedacito-de-mi-para-ti.html';a.click();setTimeout(()=>URL.revokeObjectURL(url),1500);
}
</script>
</body>
</html>
