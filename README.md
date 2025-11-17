<!doctype html><html><head><meta charset="utf-8"/><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/><title>Player Fullscreen</title>
<style>html,body{height:100%;width:100%;margin:0;padding:0;background:#000;overflow:hidden}#playerWrap{position:fixed;left:0;top:0;width:100vw;height:100vh}#playerContainer{position:absolute;left:0;top:0;width:100%;height:100%;}#posterLayer{position:absolute;left:0;top:0;width:100%;height:100%;display:flex;align-items:center;justify-content:center;z-index:20}.playbtn{width:96px;height:96px;border-radius:50%;background:rgba(0,0,0,0.6);display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 8px 30px rgba(0,0,0,0.6)}.playbtn:after{content:'';display:block;width:0;height:0;border-left:32px solid #fff;border-top:20px solid transparent;border-bottom:20px solid transparent;margin-left:6px}iframe,video{position:absolute;left:0;top:0;width:100%;height:100%;border:0;background:#000}.hint{position:fixed;left:8px;bottom:8px;font-size:12px;color:#ddd;z-index:30}</style>
</head><body>
<div id="playerWrap">
  <div id="playerContainer"></div>
  <div id="posterLayer"><div id="playBtn" class="playbtn" title="Assistir"></div></div>
  <div class="hint">Toque para assistir</div>
</div>
<script>
(function(){
  var id = "1g5W8ML7qj3gnweGD0i__rWMu78R5PhUs";
  var previewUrl = 'https://drive.google.com/file/d/' + id + '/preview';
  var directUrl = 'https://drive.google.com/uc?export=download&id=' + id;
  var playBtn = document.getElementById('playBtn');
  var playerContainer = document.getElementById('playerContainer');
  var playerWrap = document.getElementById('playerWrap');
  function tryFS(e){ var r=e.requestFullscreen||e.webkitRequestFullscreen||e.mozRequestFullScreen||e.msRequestFullscreen; if(r){try{r.call(e);return true;}catch(e){}} return false;}
  function createVideo(){var v=document.createElement('video');v.controls=true;v.playsInline=true;v.webkitPlaysInline=true;v.style.width='100%';v.style.height='100%';var s=document.createElement('source');s.src=directUrl;s.type='video/mp4';v.appendChild(s);return v;}
  function createIframe(){var f=document.createElement('iframe');f.src=previewUrl;f.setAttribute('allow','autoplay; fullscreen; encrypted-media');f.setAttribute('allowfullscreen','');f.style.width='100%';f.style.height='100%';return f;}
  function openExt(){try{window.open(previewUrl,'_blank');}catch(e){location.href=previewUrl;}}
  playBtn.addEventListener('click', function(){
    playBtn.style.display='none'; document.getElementById('posterLayer').style.display='none';
    var video=createVideo(); playerContainer.appendChild(video);
    var p=video.play();
    if(p && typeof p.then==='function'){
      p.then(function(){ tryFS(playerWrap)||tryFS(video); }).catch(function(){ playerContainer.innerHTML=''; playerContainer.appendChild(createIframe()); setTimeout(function(){ if(!tryFS(playerWrap)) openExt(); },600); });
    } else { tryFS(playerWrap)||tryFS(video); }
  }, {passive:true});
})();
</script>
</body></html>
