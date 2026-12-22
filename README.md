<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10101a">
<title>ShortScript Studio | YouTube Shorts Writer</title>
<style>
:root{--bg:#0b0b12;--panel:#151522;--panel2:#1d1d2c;--text:#f4f3fa;--muted:#a5a3b5;--accent:#ff3158;--accent2:#ff7548;--line:#303044;--good:#70dfad}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#321525 0,transparent 32%),var(--bg);color:var(--text);font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
.wrap{max-width:1100px;margin:auto;padding:24px 18px 50px}.top{display:flex;justify-content:space-between;align-items:center;gap:14px;margin-bottom:28px}.brand{font-weight:850;font-size:19px;letter-spacing:-.5px}.brand span{color:var(--accent)}.pill{font-size:12px;color:#ffc1ce;border:1px solid #713044;padding:5px 10px;border-radius:99px}
.hero{margin:26px 0 22px}.eyebrow{color:#ff8298;text-transform:uppercase;letter-spacing:2px;font-size:11px;font-weight:800}.hero h1{font-size:clamp(30px,6vw,48px);line-height:1.05;letter-spacing:-1.7px;margin:9px 0}.hero p{color:var(--muted);max-width:650px;margin:0}
.layout{display:grid;grid-template-columns:minmax(0, .92fr) minmax(0,1.08fr);gap:18px;align-items:start}.panel{background:rgba(21,21,34,.96);border:1px solid var(--line);border-radius:18px;padding:20px;box-shadow:0 14px 45px #0003}.panel h2{font-size:17px;margin:0 0 16px}.field{margin-bottom:14px}.field label{display:block;font-size:12px;color:#c5c2d2;font-weight:700;margin-bottom:7px}.field input,.field textarea,.field select{width:100%;border:1px solid var(--line);border-radius:10px;background:#10101a;color:var(--text);padding:12px;font:inherit;outline:none}.field input:focus,.field textarea:focus,.field select:focus{border-color:var(--accent)}.field textarea{min-height:82px;resize:vertical}.two{display:grid;grid-template-columns:1fr 1fr;gap:12px}.hint{color:var(--muted);font-size:11px;margin-top:5px}
button{border:0;border-radius:10px;padding:12px 15px;font-weight:800;font-size:13px;cursor:pointer;transition:.15s}button:active{transform:scale(.98)}.primary{background:linear-gradient(110deg,var(--accent),var(--accent2));color:white;width:100%;padding:14px}.secondary{background:var(--panel2);color:var(--text);border:1px solid var(--line)}.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:14px}.actions button{flex:1;min-width:110px}.output{min-height:450px}.output-head{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:12px}.output-head h2{margin:0}.status{color:var(--good);font-size:11px}.empty{display:grid;place-items:center;text-align:center;min-height:360px;color:var(--muted);padding:25px}.empty .symbol{font-size:38px;margin-bottom:10px}.script{white-space:pre-wrap;background:#10101a;border:1px solid var(--line);border-radius:12px;padding:16px;min-height:350px;font-size:14px;line-height:1.7;overflow-wrap:anywhere}.tips{margin-top:15px;padding:13px;border-radius:10px;background:#211a29;border:1px solid #493047;color:#d8c8d8;font-size:12px}.footer{text-align:center;color:#777487;font-size:11px;margin-top:25px}
@media(max-width:760px){.layout{grid-template-columns:1fr}.wrap{padding:18px 13px 35px}.panel{padding:16px}.output{min-height:300px}.empty{min-height:220px}.script{min-height:300px}.top{margin-bottom:20px}}
@media(max-width:390px){.two{grid-template-columns:1fr}.hero h1{font-size:32px}}
</style>
</head>
<body>
<div class="wrap">
  <header class="top"><div class="brand">SHORT<span>SCRIPT</span> STUDIO</div><div class="pill">OFFLINE WRITER · FREE</div></header>
  <section class="hero"><div class="eyebrow">Your idea, made watchable</div><h1>Write Shorts that<br>keep people watching.</h1><p>Build a punchy vertical-video script with a hook, clear story beats, visual directions and a call to action. No account or internet connection required.</p></section>
  <main class="layout">
    <section class="panel">
      <h2>1. Set up your Short</h2>
      <div class="field"><label for="topic">Video topic or idea *</label><textarea id="topic" placeholder="Example: The funniest Kenyan TikTok moments this week"></textarea></div>
      <div class="field"><label for="angle">Your angle / key point</label><input id="angle" placeholder="What should viewers learn, feel or discover?"></div>
      <div class="two">
        <div class="field"><label for="duration">Video length</label><select id="duration"><option value="15">15 seconds</option><option value="30" selected>30 seconds</option><option value="45">45 seconds</option><option value="60">60 seconds</option><option value="90">90 seconds</option></select></div>
        <div class="field"><label for="style">Style</label><select id="style"><option value="energetic">Energetic</option><option value="funny">Funny / comedic</option><option value="story">Storytelling</option><option value="educational">Educational</option><option value="dramatic">Dramatic</option><option value="reaction">Reaction / commentary</option><option value="calm">Calm and direct</option></select></div>
      </div>
      <div class="two">
        <div class="field"><label for="audience">Target audience</label><select id="audience"><option>General audience</option><option>Kenya / East Africa</option><option>Teens and young adults</option><option>Creators</option><option>Comedy fans</option><option>Beginners</option></select></div>
        <div class="field"><label for="language">Language</label><select id="language"><option value="English">English</option><option value="Simple English">Simple English</option><option value="Sheng / English mix">Sheng / English mix</option><option value="Swahili">Swahili</option></select></div>
      </div>
      <div class="field"><label for="cta">Call to action</label><select id="cta"><option value="Ask viewers a question">Ask viewers a question</option><option value="Ask viewers to subscribe">Subscribe</option><option value="Ask viewers to comment">Comment</option><option value="Ask viewers to share">Share</option><option value="No call to action">No CTA</option></select></div>
      <button class="primary" id="generate">✦ Generate my script</button>
      <div class="hint">Tip: A specific idea produces a stronger script than a broad topic.</div>
    </section>
    <section class="panel output">
      <div class="output-head"><h2>2. Your script</h2><span class="status" id="status">Ready</span></div>
      <div id="empty" class="empty"><div><div class="symbol">✍️</div><strong>Your script will appear here</strong><div class="hint">Fill in your idea and tap Generate.</div></div></div>
      <pre id="result" class="script" hidden></pre>
      <div class="actions" id="actions" hidden>
        <button class="secondary" id="copy">Copy script</button>
        <button class="secondary" id="download">Download .txt</button>
        <button class="secondary" id="regenerate">Regenerate</button>
      </div>
      <div class="tips"><strong>Creator tip:</strong> Show the most interesting moment immediately. Avoid long greetings, explain only what viewers need, and change the visual or camera framing regularly.</div>
    </section>
  </main>
  <div class="footer">ShortScript Studio · A local script-writing tool. Generated scripts are starting points: add your own voice, facts and original commentary.</div>
</div>
<script>
const $=id=>document.getElementById(id);
let latest='';
function makeScript(){
 const topic=$('topic').value.trim();
 if(!topic){$('topic').focus();$('status').textContent='Add a topic first';return;}
 const angle=$('angle').value.trim()||'Make the main idea clear and memorable';
 const seconds=Number($('duration').value), style=$('style').value, audience=$('audience').value, lang=$('language').value, cta=$('cta').value;
 const hooks={
 energetic:['Stop scrolling. You need to see this.','Here is something you probably did not expect.','Wait until you see how this turns out.'],
 funny:['I was not ready for this.','Tell me this is not the funniest thing you have seen today.','I have one question: who thought this was a good idea?'],
 story:['It started like an ordinary day, but then everything changed.','This is the part nobody saw coming.','At first, it looked simple. It was not.'],
 educational:['Here is one thing you should know about this.','Most people miss this important detail.','Let me explain this in under a minute.'],
 dramatic:['Nobody expected what happened next.','One small detail changed the whole story.','The ending is what makes this unbelievable.'],
 reaction:['Pause. Did you catch that?','I need to talk about what just happened.','Be honest, what would you do in this situation?'],
 calm:['Let us break this down quickly.','Here is the simple explanation.','There is one important thing to understand.']
 };
 const hook=hooks[style][Math.floor(Math.random()*hooks[style].length)];
 let intro=lang==='Swahili'?'Hebu sikia hii.':lang==='Sheng / English mix'?'Sasa, wacha tuangalie hii.':lang==='Simple English'?'Listen to this.':'';
 if(intro) intro+=' ';
 const beats=[];
 beats.push(`[0–${Math.max(3,Math.round(seconds*.15))} sec] HOOK\n${intro}${hook}\n[Visual: Start with the strongest clip, image or close-up. Put the key words on screen.]`);
 beats.push(`[${Math.max(3,Math.round(seconds*.15))}–${Math.round(seconds*.42)} sec] SETUP\nToday we are looking at: ${topic}.\n[Visual: Show the context quickly. Use a relevant clip, example or on-screen text.]`);
 beats.push(`[${Math.round(seconds*.42)}–${Math.round(seconds*.75)} sec] MAIN VALUE / PAYOFF\nHere is the important part: ${angle}.\nExplain it in your own words. Give one specific example, reaction or surprising detail. Keep each sentence short.\n[Visual: Cut to the example. Add captions and change the shot when the point changes.]`);
 beats.push(`[${Math.round(seconds*.75)}–${seconds} sec] CLOSE\n${cta==='No call to action'?'That is the point.':cta==='Ask viewers to subscribe'?'Follow for more videos like this.':cta==='Ask viewers to comment'?'Drop your take in the comments.':cta==='Ask viewers to share'?'Share this with someone who needs to see it.':'What is your take? Tell me in the comments.'}\n[Visual: End on a clear reaction, result or memorable final frame.]`);
 const pacing=seconds<=15?'Use only one idea and remove every unnecessary word.':seconds<=30?'Keep the setup short and get to the payoff quickly.':seconds<=60?'Add one useful example or a second story beat.':'Build tension with two or three clear developments, then deliver a satisfying payoff.';
 latest=`YOUTUBE SHORTS SCRIPT\n\nTOPIC: ${topic}\nLENGTH: ${seconds} seconds\nSTYLE: ${style}\nAUDIENCE: ${audience}\nLANGUAGE: ${lang}\n\n${beats.join('\n\n')}\n\nEDITING NOTES\n• Captions: Use readable captions and highlight only important words.\n• Pacing: ${pacing}\n• Audio: Keep voice clear; lower background music under speech.\n• Ending: Make the final line feel complete. Avoid a long outro.\n\nTITLE IDEAS\n1. ${topic.slice(0,65)}\n2. The detail you might have missed\n3. Wait until you see this\n\nHASHTAGS\n#Shorts #${audience.includes('Kenya')?'Kenya':'YouTubeShorts'} #${style.replace(/[^a-z]/gi,'')}`;
 $('empty').hidden=true;$('result').hidden=false;$('actions').hidden=false;$('result').textContent=latest;$('status').textContent='Script generated';
}
$('generate').addEventListener('click',makeScript);
$('regenerate').addEventListener('click',makeScript);
$('copy').addEventListener('click',async()=>{try{await navigator.clipboard.writeText(latest);$('status').textContent='Copied to clipboard';}catch(e){const t=document.createElement('textarea');t.value=latest;document.body.appendChild(t);t.select();document.execCommand('copy');t.remove();$('status').textContent='Copied';}});
$('download').addEventListener('click',()=>{const blob=new Blob([latest],{type:'text/plain;charset=utf-8'});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download='youtube-shorts-script.txt';a.click();URL.revokeObjectURL(url);$('status').textContent='Downloaded';});
</script>
</body>
</html>
