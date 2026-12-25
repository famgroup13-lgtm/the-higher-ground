<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Higher Ground</title>
<style>
body{font-family:Arial,sans-serif;background:#fff8e7;margin:0;color:#3b2a00}
header{background:#fff;border-bottom:2px solid #d4af37;padding:16px;text-align:center;position:sticky;top:0}
h1{margin:0;color:#b8860b} .sub{font-size:14px}
nav{display:flex;gap:8px;overflow:auto;padding:12px}
button{background:#d4af37;border:0;padding:10px 14px;border-radius:20px;font-weight:bold;cursor:pointer}
.card{background:#fff;margin:12px;padding:14px;border-radius:16px;box-shadow:0 2px 8px #0002}
.card img,.card video{width:100%;border-radius:12px}
input,select,textarea{width:100%;padding:12px;margin:6px 0;border:1px solid #ccc;border-radius:10px;box-sizing:border-box}
.verse{color:#b8860b;font-weight:bold}
</style>
</head>
<body>
<header>
<h1>👑 THG</h1>
<div><b>The Higher Ground</b></div>
<div class="sub">Faith-based Bible teaching</div>
</header>

<nav>
<button onclick="filterPosts('All')">All</button>
<button onclick="filterPosts('Bible Study')">Bible Study</button>
<button onclick="filterPosts('Prayer')">Prayer</button>
<button onclick="filterPosts('Testimony')">Testimony</button>
<button onclick="filterPosts('Daily Verse')">Daily Verse</button>
</nav>

<div class="card">
<h3>Create Teaching</h3>
<input id="title" placeholder="Title">
<input id="verse" placeholder="Bible reference, e.g. Psalm 23:1">
<select id="category">
<option>Bible Study</option><option>Prayer</option>
<option>Testimony</option><option>Daily Verse</option><option>Worship</option>
</select>
<textarea id="caption" placeholder="Share your teaching..."></textarea>
<input id="media" type="file" accept="image/*,video/*">
<button onclick="createPost()" style="width:100%">Post Teaching</button>
</div>

<div id="feed"></div>

<script>
let posts = JSON.parse(localStorage.getItem('thgPosts') || '[]');
if(!posts.length){
  posts=[{title:'The Lord Is My Shepherd',verse:'Psalm 23:1',category:'Daily Verse',
  caption:'God provides, guides, and protects His people.',media:'',type:'',likes:0}];
}
let current='All';

function save(){localStorage.setItem('thgPosts',JSON.stringify(posts));}
function filterPosts(c){current=c;render();}

function createPost(){
  const file=document.getElementById('media').files[0];
  const post={
    title:document.getElementById('title').value||'Untitled Teaching',
    verse:document.getElementById('verse').value,
    category:document.getElementById('category').value,
    caption:document.getElementById('caption').value,
    media:'',type:'',likes:0
  };
  if(!post.verse){alert('Please add a Bible reference');return;}
  if(file){
    const reader=new FileReader();
    reader.onload=e=>{
      post.media=e.target.result;
      post.type=file.type.startsWith('video')?'video':'image';
      posts.unshift(post);save();render();
    };
    reader.readAsDataURL(file);
  }else{
    posts.unshift(post);save();render();
  }
}

function likePost(i){posts[i].likes++;save();render();}

function render(){
  const feed=document.getElementById('feed');
  feed.innerHTML='';
  posts.forEach((p,i)=>{
    if(current!=='All' && p.category!==current)return;
    let media='';
    if(p.type==='image')media=`<img src="${p.media}">`;
    if(p.type==='video')media=`<video controls src="${p.media}"></video>`;
    feed.innerHTML+=`
    <div class="card">
      <div class="verse">${p.category} • ${p.verse}</div>
      <h3>${p.title}</h3>
      ${media}
      <p>${p.caption}</p>
      <button onclick="likePost(${i})">❤️ ${p.likes}</button>
    </div>`;
  });
}
render();
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Higher Ground</title>
<style>
body{font-family:Arial,sans-serif;background:#fff8e7;text-align:center;padding:40px;color:#3b2a00}
h1{color:#b8860b;font-size:48px;margin:0}
.card{background:white;max-width:600px;margin:24px auto;padding:24px;border-radius:16px;box-shadow:0 2px 8px #0002}
</style>
</head>
<body>
<h1>👑 THG</h1>
<h2>The Higher Ground</h2>
<p>Faith-based Bible teaching through photos and video</p>
<div class="card">
<h3>Psalm 23:1</h3>
<p>The Lord is my shepherd; I shall not want.</p>
<p>Ministry first. Free for everyone.</p>
</div>
</body>
</html>
