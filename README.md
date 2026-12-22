
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TARAB+</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 padding:20px;
 min-height:100vh;
 background:#15151c;
 color:white;
 font-family:Arial,sans-serif;
}
.container{
 max-width:500px;
 margin:auto;
 text-align:center;
}
.credit{
 font-size:18px;
 font-weight:bold;
 background:linear-gradient(90deg,red,orange,yellow,lime,cyan,blue,violet);
 background-size:300%;
 animation:move 6s linear infinite;
 color:transparent;
 background-clip:text;
 -webkit-background-clip:text;
}
h1{
 font-size:45px;
 background:linear-gradient(90deg,red,orange,yellow,lime,cyan,blue,violet);
 background-size:300%;
 animation:move 6s linear infinite;
 color:transparent;
 background-clip:text;
 -webkit-background-clip:text;
}
@keyframes move{
 to{background-position:300%}
}
input,button{
 width:100%;
 padding:15px;
 border:0;
 border-radius:12px;
 margin:7px 0;
 font-size:16px;
}
input{background:#292936;color:white}
button{
 background:linear-gradient(90deg,#ff2670,#773cff,#00c9ff);
 color:white;
 font-weight:bold;
}
.song{
 background:#292936;
 border-radius:12px;
 padding:12px;
 margin:10px 0;
}
.song button{width:47%}
#player{margin-top:20px}
#player iframe{
 width:100%;
 aspect-ratio:16/9;
 border:0;
 border-radius:12px;
}
</style>
</head>
<body>
<main class="container">
 <div class="credit">من صنع نايف العتيبي</div>
 <h1>TARAB+</h1>
 <p>مكتبتك الموسيقية</p>

 <input id="url" type="url" placeholder="رابط أغنية YouTube">
 <button onclick="addSong()">إضافة أغنية</button>

 <div id="player">
  <p>اختر أغنية لتشغيلها</p>
 </div>

 <h3>مكتبتي</h3>
 <div id="library"></div>
</main>

<script>
const key="tarabSongs";
let songs=[];
try{
 songs=JSON.parse(localStorage.getItem(key)||"[]");
 if(!Array.isArray(songs)) songs=[];
}catch(e){songs=[]}

function getId(value){
 try{
  const u=new URL(value);
  if(u.hostname==="youtu.be")return u.pathname.slice(1);
  if(u.searchParams.get("v"))return u.searchParams.get("v");
  const m=u.pathname.match(/\/(?:embed|shorts)\/([^/]+)/);
  return m?m[1]:null;
 }catch(e){return null}
}

function addSong(){
 const id=getId(document.getElementById("url").value.trim());
 if(!id){alert("الرابط غير صحيح");return}
 if(songs.includes(id)){alert("الأغنية موجودة");return}
 songs.push(id);
 save();
 play(id);
 document.getElementById("url").value="";
}

function save(){
 try{localStorage.setItem(key,JSON.stringify(songs))}
 catch(e){alert("تعذر الحفظ في المتصفح")}
 render();
}

function play(id){
 const frame=document.createElement("iframe");
 frame.src="https://www.youtube.com/embed/"+encodeURIComponent(id);
 frame.title="YouTube music player";
 frame.allow="autoplay; encrypted-media; picture-in-picture";
 frame.allowFullscreen=true;
 const box=document.getElementById("player");
 box.replaceChildren(frame);
}

function removeSong(id){
 songs=songs.filter(x=>x!==id);
 save();
}

function render(){
 const box=document.getElementById("library");
 box.replaceChildren();
 songs.forEach((id,i)=>{
  const item=document.createElement("div");
  item.className="song";
  const title=document.createElement("p");
  title.textContent="أغنية رقم "+(i+1);
  const playBtn=document.createElement("button");
  playBtn.textContent="تشغيل";
  playBtn.onclick=()=>play(id);
  const delBtn=document.createElement("button");
  delBtn.textContent="حذف";
  delBtn.onclick=()=>removeSong(id);
  item.append(title,playBtn,delBtn);
  box.append(item);
 });
}
render();
</script>
</body>
</html>
