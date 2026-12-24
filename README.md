
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>AURA - Adaptive User Response Assistant</title>

<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0 auto;
    max-width: 900px;
    padding: 25px;
    font-family: 'Poppins', sans-serif;
    background-color: #eaf2ff;
    color: #17154a;
}

header {
    text-align: center;
    padding: 25px 10px;
}

h1 {
    font-family: 'Dancing Script', cursive;
    font-size: 76px;
    font-weight: 700;
    color: #283c80;
    margin: 0;
    letter-spacing: 2px;
}

.subtitle {
    font-size: 16px;
    color: #53658e;
    margin-top: 5px;
}

nav {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    margin: 20px 0;
}

button {
    font-family: inherit;
    font-size: 14px;
    font-weight: 600;
    padding: 11px 18px;
    border: none;
    border-radius: 25px;
    background: #ffffff;
    color: #283c80;
    cursor: pointer;
    box-shadow: 0 3px 10px #a9badb55;
    transition: 0.2s;
}

button:hover {
    background: #d0e3ff;
    transform: translateY(-2px);
}

button[aria-pressed="true"] {
    background: #405caa;
    color: white;
}

input, textarea {
    font: inherit;
    padding: 12px;
    margin: 7px 0;
    border: 1px solid #b4c8ed;
    border-radius: 10px;
    background: white;
    color: #17154a;
}

input[type="text"],
input[type="password"],
textarea {
    width: 100%;
}

label {
    display: block;
    margin: 12px 0;
}

video {
    width: 100%;
    background: #c7d9f5;
    border-radius: 14px;
    margin: 10px 0;
}

.box {
    white-space: pre-wrap;
    border: 1px solid #bdcdec;
    background: #ffffff;
    border-radius: 12px;
    padding: 15px;
    min-height: 60px;
    max-height: 320px;
    overflow: auto;
    margin: 12px 0;
}

section {
    display: none;
    background: #f7faff;
    border-radius: 18px;
    padding: 22px;
    margin-top: 20px;
    box-shadow: 0 5px 20px #8ba8d533;
}

section.on {
    display: block;
}

h2 {
    color: #283c80;
    margin-top: 0;
}

#remote {
    width: 100%;
}

#local {
    width: 30%;
}

body.big {
    zoom: 1.2;
}

footer {
    text-align: center;
    margin-top: 35px;
    color: #65769a;
    font-size: 13px;
}

@media(max-width:600px) {
    body {
        padding: 12px;
    }

    h1 {
        font-size: 58px;
    }

    section {
        padding: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h1>AURA</h1>
    <p class="subtitle">Adaptive User Response Assistant</p>
</header>

<nav>
    <button data-t="vision" aria-pressed="true">AI Vision</button>
    <button data-t="sign">Sign</button>
    <button data-t="talk">Chat &amp; Call</button>
    <button data-t="bot">Chatbot</button>
    <button id="big">Larger text</button>
</nav>

<p id="status" role="status"></p>

<section id="vision" class="on">
    <h2>AI Vision</h2>
    <video id="v1" autoplay playsinline muted></video>
    <button id="cam1">Start camera</button>
    <button id="detect">Detect objects</button>
    <button id="ocr">Read text in view</button>
    <label>Or read text from an image
        <input type="file" id="img" accept="image/*">
    </label>
    <div class="box" id="vout"></div>
    <button class="speak" data-from="vout">Read aloud</button>
</section>

<section id="sign">
    <h2>Sign Recognition</h2>
    <video id="v2" autoplay playsinline muted></video>
    <button id="cam2">Start recognising</button>
    <p>Supported gestures: Open palm (Hello), Thumb up (Yes), Thumb down (No), Closed fist (Stop), Victory (Peace), Pointing up (Wait), ILoveYou (I love you).</p>
    <div class="box" id="sout"></div>
    <button class="speak" data-from="sout">Read aloud</button>
    <button id="clear">Clear</button>
</section>

<section id="talk">
    <h2>Chat &amp; Call</h2>
    <input type="text" id="me" placeholder="Choose your ID, e.g. lokesh123">
    <button id="go">Go online</button>
    <input type="text" id="friend" placeholder="Friend's ID">
    <button id="connect">Connect chat</button>
    <button id="acall">Audio call</button>
    <button id="vcall">Video call</button>
    <button id="mic">Mute / unmute</button>
    <button id="camt">Camera on / off</button>
    <button id="end">End call</button>
    <video id="remote" autoplay playsinline></video>
    <video id="local" autoplay playsinline muted></video>
    <div class="box" id="log"></div>
    <input type="text" id="msg" placeholder="Message">
    <button id="send">Send</button>
    <label>Share a file <input type="file" id="file"></label>
</section>

<section id="bot">
    <h2>AURA Chatbot</h2>
    <input type="password" id="key" placeholder="Paste your Gemini API key">
    <input type="text" id="model" value="gemini-3.8-flash">
    <div class="box" id="chat"></div>
    <textarea id="q" rows="3" placeholder="Ask AURA anything..."></textarea>
    <button id="ask">Ask AURA</button>
</section>

<footer>
    © 2026 AURA – Adaptive User Response Assistant
</footer>

<script>
const $=id=>document.getElementById(id), note=t=>$('status').textContent=t;
const libs={};
const load=u=>libs[u]||=new Promise((ok,no)=>{const s=document.createElement('script');s.src=u;s.onload=ok;s.onerror=()=>{delete libs[u];no(Error('Could not load a library. Check your internet.'))};document.head.append(s)});
const CDN='https://cdn.jsdelivr.net/npm/';
const on=(id,fn)=>$(id).onclick=async()=>{try{await fn()}catch(e){note('Error: '+e.message)}};
const stop=v=>{v.srcObject?.getTracks().forEach(t=>t.stop());v.srcObject=null};
async function camera(v){if(!v.srcObject)v.srcObject=await navigator.mediaDevices.getUserMedia({video:{facingMode:'environment'}});await v.play()}
const say=t=>{speechSynthesis.cancel();speechSynthesis.speak(new SpeechSynthesisUtterance(t))};

document.querySelectorAll('.speak').forEach(b=>b.onclick=()=>say($(b.dataset.from).textContent));
document.querySelectorAll('[data-t]').forEach(b=>b.onclick=()=>{
 document.querySelectorAll('[data-t]').forEach(x=>x.setAttribute('aria-pressed',x===b));
 document.querySelectorAll('section').forEach(s=>s.classList.toggle('on',s.id===b.dataset.t));
 signing=false;stop($('v1'));stop($('v2'));note('')
});
$('big').onclick=()=>document.body.classList.toggle('big');

// Vision
let detector;
on('cam1',()=>camera($('v1')));
on('detect',async()=>{
 await camera($('v1'));note('Detecting…');
 await load(CDN+'@tensorflow/tfjs@4.22.0/dist/tf.min.js');
 await load(CDN+'@tensorflow-models/coco-ssd@2.2.3/dist/coco-ssd.min.js');
 detector||=await cocoSsd.load();
 const found=(await detector.detect($('v1'))).filter(p=>p.score>.55);
 $('vout').textContent=found.length?'I can see: '+found.map(p=>`${p.class} (${Math.round(p.score*100)}%)`).join(', '):'No object recognised reliably.';
 note('')
});
async function read(src){
 note('Reading text…');
 await load(CDN+'tesseract.js@5.1.1/dist/tesseract.min.js');
 const r=await Tesseract.recognize(src,'eng');
 $('vout').textContent=r.data.text.trim()||'No readable text found.';
 note('')
}
on('ocr',async()=>{
 await camera($('v1'));
 const c=document.createElement('canvas'),v=$('v1');
 c.width=v.videoWidth;c.height=v.videoHeight;
 c.getContext('2d').drawImage(v,0,0);
 await read(c)
});
$('img').onchange=e=>e.target.files[0]&&read(e.target.files[0]).catch(x=>note('Error: '+x.message));

// Sign
let rec,signing=false,last='',count=0;
const words={Open_Palm:'Hello',Thumb_Up:'Yes',Thumb_Down:'No',Closed_Fist:'Stop',Victory:'Peace',Pointing_Up:'Wait',ILoveYou:'I love you'};
on('cam2',async()=>{
 if(signing)return;
 note('Loading gesture model…');
 const m=await import(CDN+'@mediapipe/tasks-vision@0.10.14/vision_bundle.mjs');
 rec||=await m.GestureRecognizer.createFromOptions(await m.FilesetResolver.forVisionTasks(CDN+'@mediapipe/tasks-vision@0.10.14/wasm'),
 {baseOptions:{modelAssetPath:'https://storage.googleapis.com/mediapipe-models/gesture_recognizer/gesture_recognizer/float16/1/gesture_recognizer.task'},runningMode:'VIDEO'});
 await camera($('v2'));signing=true;note('Hold a gesture steady.');
 (function loop(){
 if(!signing)return;
 const g=rec.recognizeForVideo($('v2'),performance.now()).gestures[0]?.[0];
 const w=g&&g.score>.6?words[g.categoryName]||'':'';
 count=w===last?count+1:0;last=w;
 if(w&&count===15)$('sout').textContent+=w+'. ';
 requestAnimationFrame(loop)
 })()
});
on('clear',()=>$('sout').textContent='');

// Chat and calls
let peer,conn,call;
const log=(t,el=$('log'))=>{const d=document.createElement('div');d.textContent=t;el.append(d);el.scrollTop=el.scrollHeight;return d};
const need=()=>{
 if(!peer?.open)throw Error('Go online first.');
 const f=$('friend').value.trim();
 if(!f)throw Error("Enter your friend's ID.");
 return 'aura-'+f
};
function wire(c){
 conn=c;c.on('open',()=>note('Chat connected.'));
 c.on('close',()=>note('Chat disconnected.'));
 c.on('data',d=>{
 if(d.text)return log('Friend: '+d.text);
 const a=document.createElement('a');
 a.href=URL.createObjectURL(new Blob([d.file]));
 a.download=d.name;a.textContent='Download '+d.name;$('log').append(a)
 })
}
const hang=()=>{call?.close();call=null;stop($('local'));$('remote').srcObject=null};
function live(c){call=c;c.on('stream',s=>$('remote').srcObject=s);c.on('close',hang)}
const media=async video=>$('local').srcObject=await navigator.mediaDevices.getUserMedia({audio:true,video});
on('go',async()=>{
 const id=$('me').value.trim();
 if(!/^[a-z0-9-]+$/i.test(id))throw Error('Use letters, numbers or hyphens.');
 await load(CDN+'peerjs@1.5.4/dist/peerjs.min.js');
 peer?.destroy();peer=new Peer('aura-'+id);
 peer.on('open',()=>note('You are online as '+id));
 peer.on('error',e=>note('Connection error: '+e.type));
 peer.on('connection',c=>{$('friend').value=c.peer.slice(5);wire(c)});
 peer.on('call',async c=>{
 if(!confirm('Incoming call from '+c.peer.slice(5)+'. Answer?'))return c.close();
 try{hang();c.answer(await media(!!c.metadata?.video));live(c)}catch(e){note('Error: '+e.message)}
 })
});
on('connect',()=>wire(peer&&peer.connect(need())));
const dial=async video=>{const id=need();hang();live(peer.call(id,await media(video),{metadata:{video}}))};
on('acall',()=>dial(false));on('vcall',()=>dial(true));on('end',hang);
const toggle=k=>$('local').srcObject?.getTracks().filter(t=>t.kind===k).forEach(t=>{t.enabled=!t.enabled;note(k+(t.enabled?' on':' off'))});
on('mic',()=>toggle('audio'));on('camt',()=>toggle('video'));
const open=()=>{if(!conn?.open)throw Error('Connect chat first.')};
on('send',()=>{
 open();const t=$('msg').value.trim();if(!t)return;
 conn.send({text:t});log('You: '+t);$('msg').value=''
});
$('file').onchange=async e=>{
 try{open();const f=e.target.files[0];if(!f)return;
 conn.send({name:f.name,file:await f.arrayBuffer()});log('You sent '+f.name)
 }catch(x){note('Error: '+x.message)}
};

// Chatbot
const history=[];
on('ask',async()=>{
 const key=$('key').value.trim(),q=$('q').value.trim();
 if(!key)throw Error('Paste your API key first.');
 if(!q)return;
 log('You: '+q,$('chat'));
 const wait=log('AURA is thinking…',$('chat'));
 $('ask').disabled=true;
 try{
 const turn={role:'user',parts:[{text:q}]};
 const r=await fetch(`https://generativelanguage.googleapis.com/v1beta/models/${$('model').value.trim()}:generateContent`,
 {method:'POST',headers:{'Content-Type':'application/json','x-goog-api-key':key},body:JSON.stringify({contents:[...history,turn]})});
 const d=await r.json();
 if(!r.ok)throw Error(d.error?.message||r.status);
 const a=d.candidates?.[0]?.content?.parts?.map(p=>p.text||'').join('')||'No answer returned.';
 history.push(turn,{role:'model',parts:[{text:a}]});
 wait.textContent='AURA: '+a;$('q').value=''
 }catch(e){wait.remove();throw e}
 finally{$('ask').disabled=false}
});
</script>
</body>
</html>
