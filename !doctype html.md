<!doctype html>  
<html lang="fr">  
<head>  
<meta charset="utf-8">  
<meta name="viewport" content="width=device-width, initial-scale=1">  
  
<title>Media PWA</title>  
  
<link rel="manifest" href="manifest.json">  
  
<style>  
body{  
  margin:0;  
  background:#111;  
  overflow:hidden;  
  font-family:sans-serif;  
}  
</style>  
</head>  
  
<body>  
  
<script>  
const medias = [  
  "https://www.image2url.com/r2/default/videos/1783256111969-0fd58768-7ebd-482a-8776-696d42eadb14.mp4",  
  "https://www.image2url.com/r2/default/videos/1783256269328-7e6b755c-c09e-4d85-8bbf-f2e20a31e26c.mp4",  
  "https://www.image2url.com/r2/default/videos/1783256976464-dbacb02f-5304-40ab-a888-07d58249da08.mp4",  
  "https://www.image2url.com/r2/default/videos/1783257027301-49cec186-631f-489e-bb66-3510d107c27b.mp4"  
];  
  
let delay = 15000;  
  
function createMedia(){  
  const url = medias[Math.floor(Math.random()*medias.length)];  
  
  const div = document.createElement("div");  
  div.style.position="fixed";  
  div.style.left=Math.random()*80+"vw";  
  div.style.top=Math.random()*80+"vh";  
  
  const video = document.createElement("video");  
  video.src = url;  
  video.autoplay = true;  
  video.muted = true;  
  video.loop = true;  
  video.playsInline = true;  
  
  video.style.maxWidth="160px";  
  video.style.maxHeight="160px";  
  video.style.borderRadius="10px";  
  
  div.appendChild(video);  
  
  let size = 160;  
  
  const grow = setInterval(()=>{  
    size += 20;  
    video.style.maxWidth = size+"px";  
    video.style.maxHeight = size+"px";  
  
    if(size > 350){  
      openOverlay(url);  
      div.remove();  
      clearInterval(grow);  
    }  
  },400);  
  
  div.onclick = ()=>div.remove();  
  
  document.body.appendChild(div);  
}  
  
function openOverlay(url){  
  
  if(document.getElementById("overlay")) return;  
  
  const overlay = document.createElement("div");  
  overlay.id="overlay";  
  
  overlay.style.cssText = `  
    position:fixed;  
    inset:0;  
    background:#111;  
    display:flex;  
    flex-direction:column;  
    align-items:center;  
    justify-content:center;  
    gap:20px;  
    z-index:999999;  
    color:white;  
  `;  
  
  const video = document.createElement("video");  
  video.src = url;  
  video.autoplay = true;  
  video.muted = true;  
  video.loop = true;  
  video.playsInline = true;  
  
  video.style.maxWidth="90vw";  
  video.style.maxHeight="60vh";  
  video.style.borderRadius="10px";  
  
  overlay.appendChild(video);  
  
  setTimeout(()=>video.play().catch(()=>{}),200);  
  
  const title = document.createElement("h1");  
  title.textContent="Media Viewer";  
  overlay.appendChild(title);  
  
  const btn = document.createElement("button");  
  btn.textContent="Fermer";  
  btn.style.cssText="padding:12px 20px;border:0;border-radius:8px;background:red;color:white";  
  
  btn.onclick = ()=>overlay.remove();  
  
  overlay.appendChild(btn);  
  
  document.body.appendChild(overlay);  
}  
  
function loop(){  
  createMedia();  
  setTimeout(loop, delay);  
}  
  
loop();  
</script>  
  
</body>  
</html>  
