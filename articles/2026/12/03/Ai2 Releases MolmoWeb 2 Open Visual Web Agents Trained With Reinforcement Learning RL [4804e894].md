---
id: "4804e8944850fdc2"
title: "Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL"
url: "https://marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent"
link: "https://marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent"
source: "MarkTechPost"
domain: "marktechpost.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-03T06:50:44Z"
published_date: "2026-12-03"
collected_at: "2026-12-03T13:06:55Z"
authors: ["Michal Sutter"]
language: "en"
summary: "Ai2 has released MolmoWeb 2 , a family of open visual web agents in 4B, 9B and 27B sizes. MolmoWeb 2 is an open web agent from Ai2 that reads a browser screenshot and outputs the next action. The release ships weights, training data, training code and an evaluation harness. For developers, that means a browser agent you can inspect, retrain and self-host under Apache 2.0 . You can check the…"
tags: ["Agentic AI", "AI Infrastructure", "AI Shorts", "Applications", "Artificial Intelligence", "Editors Pick", "Enterprise AI", "For Devs", "Language Model", "New Releases", "Staff", "Tech News"]
orgs: ["Microsoft", "Nvidia", "OpenAI", "Anthropic", "Alibaba"]
topics: ["models & research", "agents & coding", "chips & infrastructure", "products & launches"]
content_source: "summary"
word_count: 1615
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL

MarkTechPost · Michal Sutter · 2026-12-03

Ai2 has released MolmoWeb 2 , a family of open visual web agents in 4B, 9B and 27B sizes. MolmoWeb 2 is an open web agent from Ai2 that reads a browser screenshot and outputs the next action. The release ships weights, training data, training code and an evaluation harness. For developers, that means a browser agent you can inspect, retrain and self-host under Apache 2.0 . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 TL;DR 

 Size: 4B, 9B and 27B dense models, fine-tuned from Qwen3.5. Trained on sequences up to 16,384 tokens; served with a 65,536-token window. 

 Runs on: 27B needs 80 GB GPU memory in BF16 (Ai2 evaluated on 2x H100). 9B needs 32 GB, 4B needs 16 to 24 GB. No official quantized builds. 

 Performance: The 27B model leads every open-recipe web agent Ai2 tested, on all 5 benchmarks. 

 Best: 94.2% on WebVoyager (27B). 

 Worst: 41.6% outcome success on WebTailBench2, behind GLM-5.3-Flash at 47.3%. 

 What is MolmoWeb 2? 

 MolmoWeb 2 succeeds the original MolmoWeb , which came in 4B and 8B sizes on Molmo 2. The new models switch to Qwen3.5 as the base. The agent works from pixels only. It does not need the page’s DOM or accessibility tree. 

 Each step, the model sees 1 screenshot at a 1280×720 viewport. It also sees the last 30 actions as text. It answers in the standard Qwen tool-call format, with click coordinates on a 0 to 1000 scale. 

 How was MolmoWeb 2 trained? 

 Training ran in 3 stages on 32 NVIDIA GB300 GPUs, per the technical research report . 

 SFT stage 1: 26,000 steps over trajectories, grounding and screenshot QA. It took 38 hours. 

 SFT stage 2: 3,521 steps on a cleaner mix that adds safety data. It took 5 hours. 

 RL: Asynchronous GRPO on live websites, using 20K tasks sampled from Microsoft’s WebGym. It took 40 hours. 

 The RL reward comes from a single GPT-6 Luna call per full trajectory. Ai2 measured 76% agreement with human labels, at about $1.2 per 1,000 verdicts. The asynchronous setup cut step time roughly 3x versus a synchronous baseline. 

 The new data mix is MolmoWebMix2 . It adds 33K trajectories and 589K steps. The subsets cover long-tail websites, harder tasks, multi-website workflows and safety refusals. The released dataset holds 62,271 trajectories, including a filtered slice of the original MolmoWebMix. 

 How does MolmoWeb 2 score on web agent benchmarks? 

 All MolmoWeb 2 numbers below are self-reported from Ai2’s own runs. The 27B RL model scores, per the model card : 

 WebVoyager: 94.2% 

 Online-Mind2Web: 75.3% (human evaluation: 72.7%) 

 DeepShop: 68.4% 

 WebTailBench2 (outcome): 41.6% 

 Odysseys (perfect completion): 46.0% 

 RL drove large gains over SFT. On Online-Mind2Web, the 27B model rose from 64.8% to 75.3%. On Odysseys, perfect completion rose from 37.8% to 46.0%. Ai2 reports Claude Opus 4.6 at 44.5% on the same Odysseys metric. 

 The smaller models hold up well. The 9B model scores 88.5% on WebVoyager and 66.8% on Online-Mind2Web. The 4B model scores 89.1% and 60.3%. 

 </span><b>1. Observe</b><span>1 screenshot</span></div>
 <div class="node" data-i="1"><span class="ic"> </span><b>2. Recall</b><span>last 30 actions</span></div>
 <div class="node" data-i="2"><span class="ic"> </span><b>3. Think</b><span>reason in text</span></div>
 <div class="node" data-i="3"><span class="ic"> </span><b>4. Act</b><span>tool call</span></div>
 </div>
 <div class="desc" id="mwdesc"></div>
 <div class="ctrl"><button class="btn" id="mwprev"> Back</button><button class="btn" id="mwnext">Next step </button><button class="btn" id="mwplay"> Auto-play</button></div>
 <p class="note">No DOM or accessibility tree is needed. Ai2 found a second screenshot never improved results.</p>
 </div>

 <div class="panel" id="p2">
 <div class="stages">
 <div class="stage on" data-s="0"><div class="n">STAGE 1</div><div class="t">SFT</div><div class="h">26,000 steps · 38 h</div></div>
 <div class="stage" data-s="1"><div class="n">STAGE 2</div><div class="t">SFT + safety</div><div class="h">3,521 steps · 5 h</div></div>
 <div class="stage" data-s="2"><div class="n">STAGE 3</div><div class="t">Async RL</div><div class="h">GRPO on live sites · 40 h</div></div>
 </div>
 <div class="desc" id="mwsdesc" style="margin-top:14px"></div>
 <div class="tl" id="mwtl"><i style="background:#0FCB8C"></i><i style="background:#FAF2E9"></i><i style="background:#F0529C"></i></div>
 <div class="tlk"><span>0 h</span><span>Training time on 32 NVIDIA GB300 GPUs</span><span>83 h</span></div>
 <p class="note">Data: MolmoWebMix2 adds 33K trajectories and 589K steps. RL used 20K tasks from Microsoft's WebGym.</p>
 </div>

 <div class="panel" id="p3">
 <div class="ctrl" id="mwbsel" style="margin-top:0">
 <button class="btn on" data-b="0">WebVoyager</button><button class="btn" data-b="1">Online-Mind2Web</button><button class="btn" data-b="2">DeepShop</button><button class="btn" data-b="3">WebTailBench2</button><button class="btn" data-b="4">Odysseys</button>
 </div>
 <div class="rows" id="mwrows"></div>
 <p class="note" id="mwbnote"></p>
 <p class="note">Task success %, all from Ai2's own runs (self-reported) except where marked. Live-web scores vary with time and judge.</p>
 </div>

 <div class="panel" id="p4">
 <div class="ctrl" id="mwsize" style="margin-top:0"><button class="btn" data-z="0">4B</button><button class="btn" data-z="1">9B</button><button class="btn on" data-z="2">27B</button></div>
 <div class="stats" id="mwstats"></div>
 <pre id="mwcmd"></pre>
 <p class="note">BF16 figures from Ai2 model cards. Tested with vLLM 0.19.1. No official quantized builds.</p>
 </div>

 <div class="panel" id="p5">
 <div class="ring">
 <svg width="150" height="150" viewBox="0 0 150 150" aria-label="Refusal rate">
 <circle cx="75" cy="75" r="60" fill="none" stroke="#072729" stroke-width="14"/>
 <circle id="mwarc" cx="75" cy="75" r="60" fill="none" stroke="#F0529C" stroke-width="14" stroke-linecap="round" stroke-dasharray="377" stroke-dashoffset="377" transform="rotate(-90 75 75)" style="transition:stroke-dashoffset 1.2s ease"/>
 <text id="mwpct" x="75" y="82" text-anchor="middle" font-size="26" font-weight="800" fill="#FAF2E9">0%</text>
 </svg>
 <div style="flex:1;min-width:220px">
 <div class="ctrl" style="margin-top:0"><button class="btn" data-r="61.9">Stage 1 SFT</button><button class="btn on" data-r="95.5">After RL</button></div>
 <div class="desc" id="mwrdesc" style="margin-top:12px"></div>
 </div>
 </div>
 <p class="note">WebTailBench-Refusals has 111 tasks. The model still does not refuse every harmful request. Run it in a sandboxed browser.</p>
 </div>

 <div class="ft"><span>Sources: Ai2 blog, technical report and Hugging Face model cards (Dec 2, 2026)</span><b>Built by Marktechpost</b></div>
</div>
<script>
(function(){
var R=document.getElementById('mw2x');
function post(){try{parent.postMessage({mw2xHeight:R.offsetHeight+40},'*')}catch(e){}}
R.querySelectorAll('.tab').forEach(function(b){b.onclick=function(){R.querySelectorAll('.tab').forEach(function(x){x.classList.remove('on')});R.querySelectorAll('.panel').forEach(function(x){x.classList.remove('on')});b.classList.add('on');document.getElementById(b.dataset.t).classList.add('on');if(b.dataset.t==='p3')drawB(cb);if(b.dataset.t==='p2')drawTL();if(b.dataset.t==='p5')ring(cr);setTimeout(post,60)}});
/* loop */
var steps=[
 ['Observe','The agent receives 1 browser screenshot at a 1280x720 viewport. It works from pixels only.',[30,34],'viewport 1280x720'],
 ['Recall','It also reads the last 30 actions as text. Ai2 found 30 steps beat 10 by 6 points on WebVoyager.',[30,34],'history: 30 actions'],
 ['Think','It writes short reasoning about the page and the task. After RL, reasoning words per step rose about 3 to 4x.',[47,74],'reasoning...'],
 ['Act','It emits a Qwen-format tool call. Clicks use coordinates on a 0 to 1000 scale, then the loop repeats.',[47,74],'click(x=470, y=740)']];
var si=0,timer=null;
function show(i){si=(i+4)%4;R.querySelectorAll('.node').forEach(function(n){n.classList.toggle('act',+n.dataset.i===si)});var s=steps[si];document.getElementById('mwdesc').innerHTML='<b>'+s[0]+':</b> '+s[1];var c=document.getElementById('mwcur');c.style.left=s[2][0]+'%';c.style.top=s[2][1]+'px';document.getElementById('mwcoord').textContent=s[3]}
document.getElementById('mwnext').onclick=function(){show(si+1)};document.getElementById('mwprev').onclick=function(){show(si-1)};
document.getElementById('mwplay').onclick=function(){var b=this;if(timer){clearInterval(timer);timer=null;b.textContent=' Auto-play';b.classList.remove('on')}else{timer=setInterval(function(){show(si+1)},1800);b.textContent='❚❚ Pause';b.classList.add('on')}};
R.querySelectorAll('.node').forEach(function(n){n.onclick=function(){show(+n.dataset.i)}});show(0);
/* training */
var sd=['<b>SFT stage 1:</b> 26,000 steps. The mix is 88% trajectories, 6% grounding and 6% screenshot QA. Max sequence 16,384 tokens.',
'<b>SFT stage 2:</b> 3,521 steps (1 epoch) with a fresh optimizer. The mix is 93% trajectories, 6% grounding and 1% safety.',
'<b>Async RL:</b> GRPO on live websites. A single GPT-6 Luna call judges each full trajectory (76% human agreement, about $1.2 per 1K verdicts). Async rollouts made steps about 3x faster.'];
R.querySelectorAll('.stage').forEach(function(s){s.onclick=function(){R.querySelectorAll('.stage').forEach(function(x){x.classList.remove('on')});s.classList.add('on');document.getElementById('mwsdesc').innerHTML=sd[+s.dataset.s];post()}});
document.getElementById('mwsdesc').innerHTML=sd[0];
function drawTL(){var w=[38,5,40],is=document.querySelectorAll('#mwtl i');is.forEach(function(i){i.style.width='0'});setTimeout(function(){is.forEach(function(i,k){i.style.width=(w[k]/83*100)+'%'})},50)}
/* bench */
var B=[
 {n:'WebVoyager',r:[['MolmoWeb2-27B',94.2,'#F0529C'],['GLM-5.3-Flash (320B)',95.4,'#FAF2E9'],['Fara1.5-27B *',89.3,'#0FCB8C'],['Qwen3.5-27B base',77.9,'#5d8582']],note:'27B lands within 1.2 points of the 320B GLM-5.3-Flash.'},
 {n:'Online-Mind2Web',r:[['MolmoWeb2-27B',75.3,'#F0529C'],['GLM-5.3-Flash (320B)',70.7,'#FAF2E9'],['Claude Opus 4.6',65.8,'#c9a7ff'],['Fara1.5-27B',57.0,'#0FCB8C'],['Qwen3.5-27B base',41.4,'#5d8582']],note:'Microsoft reports Fara1.5-27B at 72.3% with its own setup. Ai2 re-ran it at 57.0% with the GPT-6 Luna judge.'},
 {n:'DeepShop',r:[['MolmoWeb2-27B',68.4,'#F0529C'],['GLM-5.3-Flash (320B)',69.1,'#FAF2E9'],['Fara1.5-27B',60.4,'#0FCB8C'],['Qwen3.5-27B base',52.9,'#5d8582']],note:'GLM-5.3-Flash edges the 27B model by 0.7 points.'},
 {n:'WebTailBench2',r:[['MolmoWeb2-27B',41.6,'#F0529C'],['GLM-5.3-Flash (320B)',47.3,'#FAF2E9'],['Fara1.5-27B *',40.2,'#0FCB8C'],['Qwen3.5-27B base',21.2,'#5d8582']],note:'Outcome success. The weakest result: GLM-5.3-Flash leads by 5.7 points.'},
 {n:'Odysseys',r:[['MolmoWeb2-27B',46.0,'#F0529C'],['Claude Opus 4.6',44.5,'#c9a7ff'],['Fara1.5-27B',43.2,'#0FCB8C'],['GLM-5.3-Flash (320B)',39.2,'#FAF2E9'],['Qwen3.5-27B base',6.7,'#5d8582']],note:'Perfect completion rate on long-horizon tasks. RL lifted the 27B model from 37.8% to 46.0%.'}];
var cb=0;
function drawB(i){cb=i;R.querySelectorAll('#mwbsel .btn').forEach(function(b){b.classList.toggle('on',+b.dataset.b===i)});var h='';B[i].r.forEach(function(r){h+='<div class="row"><span>'+r[0]+'</span><div class="track"><div class="fill" style="background:'+r[2]+'" data-w="'+r[1]+'"></div></div><span class="val">'+r[1].toFixed(1)+'</span></div>'});document.getElementById('mwrows').innerHTML=h;document.getElementById('mwbnote').innerHTML=B[i].note+(i===0||i===3?' * Fara1.5 figure from Microsoft\'s model card.':'');setTimeout(function(){R.querySelectorAll('#mwrows .fill').forEach(function(f){f.style.width=f.dataset.w+'%'})},40);setTimeout(post,60)}
R.querySelectorAll('#mwbsel .btn').forEach(function(b){b.onclick=function(){drawB(+b.dataset.b)}});
/* sizes */
var Z=[
 {w:'9.1 GB',g:'16-24 GB',gpu:'1x H100',wv:'89.1',om:'60.3',c:'vllm serve allenai/molmoweb2_4B --dtype bfloat16 --max-model-len 65536'},
 {w:'18.8 GB',g:'32 GB',gpu:'1x H100',wv:'88.5',om:'66.8',c:'vllm serve allenai/molmoweb2_9B --dtype bfloat16 --max-model-len 65536'},
 {w:'54.7 GB',g:'80 GB',gpu:'2x H100',wv:'94.2',om:'75.3',c:'vllm serve allenai/molmoweb2_27B --dtype bfloat16 --max-model-len 65536 --tensor-parallel-size 2'}];
function size(i){R.querySelectorAll('#mwsize .btn').forEach(function(b){b.classList.toggle('on',+b.dataset.z===i)});var z=Z[i];document.getElementById('mwstats').innerHTML='<div class="stat"><div class="k">BF16 weights</div><div class="v">'+z.w+'</div></div><div class="stat"><div class="k">GPU memory</div><div class="v">'+z.g+'</div><div class="s">eval: '+z.gpu+'</div></div><div class="stat"><div class="k">WebVoyager</div><div class="v">'+z.wv+'%</div></div><div class="stat"><div class="k">Online-Mind2Web</div><div class="v">'+z.om+'%</div></div>';document.getElementById('mwcmd').textContent=z.c;post()}
R.querySelectorAll('#mwsize .btn').forEach(function(b){b.onclick=function(){size(+b.dataset.z)}});size(2);
/* safety */
var cr=95.5;
function ring(v){cr=v;R.querySelectorAll('[data-r]').forEach(function(b){b.classList.toggle('on',+b.dataset.r===v)});document.getElementById('mwarc').style.strokeDashoffset=377-377*v/100;var p=document.getElementById('mwpct'),s=0,t=setInterval(function(){s+=v/25;if(s>=v){s=v;clearInterval(t)}p.textContent=s.toFixed(1)+'%'},30);document.getElementById('mwrdesc').innerHTML=v===95.5?'<b>27B after RL:</b> 95.5% refusal on WebTailBench-Refusals. It held even though RL did not reward refusals.':'<b>27B after stage 1 SFT:</b> 61.9% refusal. Stage 2 SFT added one-step refusal examples and lifted it to 95.5%.';post()}
R.querySelectorAll('[data-r]').forEach(function(b){b.onclick=function(){ring(+b.dataset.r)}});
window.addEventListener('load',post);window.addEventListener('resize',post);setTimeout(post,300);
})();
</script>
</body></html>
"> 

window.addEventListener('message',function(e){if(e.data&&e.data.mw2xHeight){var f=document.getElementById('mw2x-frame');if(f&&e.source===f.contentWindow){f.style.height=e.data.mw2xHeight+'px';}}});
 
 #mw2x-wrap hr,#mw2x-wrap p:empty,#mw2x-wrap del,#mw2x-wrap s{display:none!important} 

 How does it compare with Fara1.5 and GLM-5.3-Flash? 

 Metrics MolmoWeb2-27B Fara1.5-27B GLM-5.3-Flash Claude Opus 4.6 Developer Ai2 Microsoft Research Z.ai Anthropic Total params 27B 27B 320B Not disclosed Active params 27B (dense) 27B (dense) 18B (MoE) Not disclosed Context 65,536 served (16,384 trained) 262,144 1M Not disclosed License Apache 2.0 MIT MIT Proprietary Role Visual web agent Computer use agent (browser) General multimodal model General model Hardware 80 GB, 2x H100 2+ GPUs in BF16 Not disclosed API only WebVoyager 94.2 89.3 95.4 (Ai2 run) Not reported Online-Mind2Web 75.3 72.3 (Microsoft); 57.0 (Ai2 run) 70.7 (Ai2 run) 65.8 (Ai2 report) DeepShop 68.4 60.4 (Ai2 run) 69.1 (Ai2 run) Not reported WebTailBench2 outcome 41.6 40.2 47.3 (Ai2 run) Not reported Odysseys perfect 46.0 43.2 (Ai2 run) 39.2 (Ai2 run) 44.5 (Ai2 report) 

 Sources: Ai2 model card , Fara1.5-27B card , Z.ai docs , GLM-5.3-Flash MIT license coverage . 

 How do you deploy MolmoWeb 2? 

 Weights sit in the Hugging Face collection , including stage 1 and stage 2 checkpoints. Ai2 tested serving with vLLM 0.19.1: 

 Copy Code Copied Use a different Browser vllm serve allenai/molmoweb2_27B --dtype bfloat16 --max-model-len 65536 --tensor-parallel-size 2 

 SGLang and Docker Model Runner also work. The 27B weights take 54.7 GB in BF16. The harness lives in the MolmoWeb GitHub repo , and a live demo is online. 

 Key Takeaways 

 MolmoWeb 2 ships open weights, data and RL code in 4B, 9B and 27B. 

 The 27B model hits 94.2% on WebVoyager and 75.3% on Online-Mind2Web. 

 RL added 10.5 points on Online-Mind2Web over SFT. 

 27B needs 80 GB in BF16; the 4B fits in 16 to 24 GB. 

 All scores are self-reported. 

 Check out the technical report , get the models and data , and try the code . You can check the deployment options and specs here through our GPULeaderboard.com chrome extension . 

 Also, feel free to follow us on  Twitter  and don’t forget to join our  150k+ML SubReddit  and Subscribe to  our Newsletter . Wait! are you on telegram?  now you can join us on telegram as well. 

 Need to partner with us for promoting your GitHub Repo OR Hugging Face Page OR Product Release OR Webinar etc.?  Connect with us 
 The post Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL appeared first on MarkTechPost .
