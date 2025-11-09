<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Daily Job</title>
<style>
:root{--blue:#0ea5e9;--deep-blue:#0369a1;--accent:#ff7a00;--card:#fff;--muted:#667085;--radius:14px;font-family:Inter,ui-sans-serif,sans-serif;}
*{box-sizing:border-box} html,body{height:100%;margin:0;background:#f3f7fb;}
.app-wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:28px}
.container{width:100%;max-width:1000px;background:rgba(255,255,255,0.95);backdrop-filter: blur(6px);border-radius:var(--radius);box-shadow:0 8px 30px rgba(2,6,23,0.15);overflow:hidden}
header.top{display:flex;align-items:center;justify-content:space-between;padding:22px 24px;background:linear-gradient(90deg, rgba(255,255,255,0.15), rgba(255,255,255,0.05));}
.brand{display:flex;gap:14px;align-items:center}
.logo{width:56px;height:56px;border-radius:12px;background:linear-gradient(135deg,var(--deep-blue),var(--accent));display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:20px} 
h1{margin:0;font-size:20px} .sub{margin:0;color:var(--muted);font-size:13px}
nav{display:flex;gap:10px} nav button{background:transparent;border:0;padding:8px 12px;border-radius:10px;font-weight:600;cursor:pointer} nav button.active{background:rgba(3,105,161,0.08);color:var(--deep-blue)}
.body{display:flex;gap:24px;padding:22px} .main{flex:1;min-height:420px} .sidebar{width:280px}
.card{background:var(--card);border-radius:12px;padding:16px;box-shadow:0 6px 18px rgba(12,18,40,0.04);margin-bottom:16px}
.hero{display:flex;gap:18px;align-items:center}
.hero-left{flex:1} .hero-right{width:180px;height:120px;border-radius:12px;background:linear-gradient(180deg,rgba(2,6,23,0.06),transparent);display:flex;flex-direction:column;align-items:center;justify-content:center}
.todo-controls{display:flex;gap:8px;margin-bottom:12px}
.input{padding:10px;border-radius:10px;border:1px solid #e6eef5;width:100%}
.btn{padding:10px 12px;border-radius:10px;border:0;background:var(--deep-blue);color:#fff;cursor:pointer} .btn.ghost{background:transparent;color:var(--deep-blue);border:1px solid rgba(3,105,161,0.08)}
ul.todo-list{list-style:none;margin:0;padding:0} ul.todo-list li{display:flex;align-items:center;gap:12px;padding:10px;border-radius:10px;border:1px solid #f3f7fb;margin-bottom:8px}
.todo-text{flex:1} .todo-text.done{text-decoration:line-through;color:#94a3b8}
.items{display:flex;flex-direction:column;gap:10px}
.item-row{display:flex;justify-content:space-between;gap:12px;align-items:center;padding:10px;border-radius:10px;border:1px solid #f3f7fb}
.meta{font-size:12px;color:var(--muted)}
.footer{padding:16px;text-align:center;font-size:13px;color:var(--muted)}
@media(max-width:880px){.body{flex-direction:column} .sidebar{width:100%} .hero-right{display:none}}
</style>
</head>
<body>
<div class="app-wrap">
<div class="container">
<header class="top">
<div class="brand">
<div class="logo">📚</div>
<div><h1>Daily Job</h1><p class="sub">Quản lý việc, tiến độ, tài liệu</p></div>
</div>
<nav>
<button class="nav-btn active" data-tab="home">Trang chủ</button>
<button class="nav-btn" data-tab="todo">Việc cần làm</button>
<button class="nav-btn" data-tab="progress">Tiến độ</button>
<button class="nav-btn" data-tab="docs">Tài liệu</button>
</nav>
</header>
<div class="body">
<main class="main">
<section id="home" class="card tab">
<div class="hero">
<div class="hero-left">
<h2>Chào mừng đến với Daily Job</h2>
<p class="sub">Đếm ngược đến 01/06/2026: <span id="countdown"></span></p>
<p id="dailyQuote" style="margin-top:12px;font-style:italic;color:var(--deep-blue)"></p>
</div>
<div class="hero-right"><div>Học tập hăng say!</div></div>
</div>
</section>
<section id="todo" class="card tab" style="display:none">
<h3>Việc cần làm (reset mỗi ngày)</h3>
<div class="todo-controls"><input id="todoInput" class="input" placeholder="Thêm việc mới..."/><button id="addTodoBtn" class="btn">Thêm</button></div>
<ul id="todoList" class="todo-list"></ul>
</section>
<section id="progress" class="card tab" style="display:none">
<h3>Tiến độ chương trình</h3>
<div id="subjects"></div>
</section>
<section id="docs" class="card tab" style="display:none">
<h3>Tài liệu</h3>
<div class="todo-controls"><input id="docInput" class="input" placeholder="Tiêu đề tài liệu"/><button id="addDocBtn" class="btn">Thêm</button></div>
<ul id="docsList" class="todo-list"></ul>
</section>
</main>
<aside class="sidebar">
<section class="card"><h4>Hướng dẫn</h4><ol style="color:var(--muted)"><li>Tick công việc trong "Việc cần làm".</li><li>Tiến độ & Tài liệu lưu lâu dài.</li></ol></section>
</aside>
</div>
<div class="footer">Built with ♥ — Daily Job</div>
</div>
</div>
<script>
const tabs=document.querySelectorAll('.nav-btn');
tabs.forEach(btn=>btn.addEventListener('click',()=>{tabs.forEach(b=>b.classList.remove('active'));btn.classList.add('active');document.querySelectorAll('.tab').forEach(t=>t.style.display=t.id===btn.dataset.tab?'':'none');}));

/* Countdown */
function updateCountdown(){
let end=new Date('2026-06-01T00:00:00');
let now=new Date();
let diff=end-now;
if(diff<0){document.getElementById('countdown').textContent='Đã đến ngày!';return;}
let d=Math.floor(diff/86400000),h=Math.floor(diff%86400000/3600000),m=Math.floor(diff%3600000/60000),s=Math.floor(diff%60000/1000);
document.getElementById('countdown').textContent=`${d} ngày ${h} giờ ${m} phút ${s} giây`;
}
setInterval(updateCountdown,1000); updateCountdown();

/* Daily quote */
const quotes=["Many a little makes a mickle","Money makes the mare go","Diamond cuts diamond","Time and tide wait for none","A stitch in time saves nine"];
let today=new Date();
document.getElementById('dailyQuote').textContent=quotes[today.getDate()%quotes.length];

/* TODO */
let todoList=[];const todoUl=document.getElementById('todoList');
function renderTodo(){todoUl.innerHTML='';todoList.forEach((t,i)=>{let li=document.createElement('li');let cb=document.createElement('input');cb.type='checkbox';cb.checked=t.done;cb.addEventListener('change',()=>{t.done=cb.checked;renderTodo();});
let txt=document.createElement('div');txt.className='todo-text'+(t.done?' done':'');txt.textContent=t.text;
let del=document.createElement('button');del.className='btn ghost';del.textContent='X';del.addEventListener('click',()=>{todoList.splice(i,1);renderTodo();});li.append(cb,txt,del);todoUl.appendChild(li);});}
document.getElementById('addTodoBtn').addEventListener('click',()=>{let v=document.getElementById('todoInput').value.trim();if(!v)return;todoList.unshift({text:v,done:false});document.getElementById('todoInput').value='';renderTodo();});

/* Docs */
let docs=[];const docsUl=document.getElementById('docsList');
function renderDocs(){docsUl.innerHTML='';docs.forEach((d,i)=>{let li=document.createElement('li');li.textContent=d.title;let del=document.createElement('button');del.className='btn ghost';del.textContent='X';del.addEventListener('click',()=>{docs.splice(i,1);renderDocs();});li.appendChild(del);docsUl.appendChild(li);});}
document.getElementById('addDocBtn').addEventListener('click',()=>{let v=document.getElementById('docInput').value.trim();if(!v)return;docs.unshift({title:v});document.getElementById('docInput').value='';renderDocs();});

/* Subjects */
const subjects=['Toán','Lý','Hóa','Anh'];
const subjDiv=document.getElementById('subjects');
subjects.forEach(s=>{let sec=document.createElement('div');sec.className='card';let h=document.createElement('h4');h.textContent=s;sec.appendChild(h);
let input=document.createElement('input');input.className='input';input.placeholder='Thêm ghi chú...';
let ul=document.createElement('ul');ul.className='todo-list';
input.addEventListener('keydown',e=>{if(e.key==='Enter'){let val=input.value.trim();if(!val)return;let li=document.createElement('li');li.textContent=val;ul.appendChild(li);input.value='';}});
sec.appendChild(input);sec.appendChild(ul);subjDiv.appendChild(sec);});
</script>
</body>
</html>
