from pathlib import Path
html = """<!doctype html>
<html lang="kk"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>THE SORTING HAT</title>
<style>
*{box-sizing:border-box}body{margin:0;min-height:100vh;display:grid;place-items:center;background:radial-gradient(ellipse,#293653,#101827 60%,#070b14);color:white;font-family:Georgia,serif;text-align:center}
main{width:min(1100px,94vw);min-height:90vh;padding:30px 15px;display:flex;flex-direction:column;align-items:center;justify-content:center;border:1px solid #b89b5b66;border-radius:24px;background:#0b1220cc;box-shadow:0 0 50px #0009}
h1{font-size:clamp(28px,5vw,48px);color:#e8d4a0;letter-spacing:2px;margin:0 0 8px}.sub{font:16px Arial;color:#c6cbd7;margin:0 0 20px}
#hat{border:0;background:none;color:white;cursor:pointer;padding:8px 25px}.hat{font-size:clamp(120px,22vw,200px);display:block;filter:drop-shadow(0 12px 10px #000b)}.tap{font:bold 14px Arial;letter-spacing:2px;color:#e5d19d}
#result{min-height:75px;display:grid;place-items:center;font:bold clamp(30px,5vw,54px) Arial;text-shadow:0 0 18px currentColor}
.gryff{color:#ff5b5b}.slyth{color:#63d68a}.raven{color:#73aaff}
.counts{display:flex;gap:15px;flex-wrap:wrap;justify-content:center;margin-top:15px}.count{font:14px Arial;padding:10px 14px;border:1px solid #ffffff35;border-radius:25px;background:#ffffff08}.count b{font-size:17px;margin-left:5px}
#again{display:none;margin-top:20px;padding:11px 22px;border:1px solid #d4b66e;border-radius:24px;background:#b18b3d22;color:#f3dfad;font-weight:bold}
</style>
<main><h1>THE SORTING HAT</h1><p class="sub">Қалпақты бас — өз факультетіңді біл!</p>
<button id="hat"><span class="hat">🎩</span><span class="tap">БАСУ ҮШІН ОСЫ ЖЕРДІ БАС</span></button>
<div id="result" aria-live="polite"></div>
<div class="counts"><div class="count">🔴 Gryffindor <b id="g">0/5</b></div><div class="count">🟢 Slytherin <b id="s">0/5</b></div><div class="count">🔵 Ravenclaw <b id="r">0/5</b></div></div>
<button id="again">Қайта бастау</button></main>
<script>
const houses=[{name:"Gryffindor",cls:"gryff",key:"g"},{name:"Slytherin",cls:"slyth",key:"s"},{name:"Ravenclaw",cls:"raven",key:"r"}];
let deck=[],n=0;const result=document.getElementById("result"),hat=document.getElementById("hat"),again=document.getElementById("again");
function shuffle(a){for(let i=a.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a}
function start(){deck=shuffle([...Array(5).fill(houses[0]),...Array(5).fill(houses[1]),...Array(5).fill(houses[2])]);n=0;houses.forEach(h=>document.getElementById(h.key).textContent="0/5");result.textContent="";result.className="";hat.disabled=false;hat.style.opacity="1";again.style.display="none";document.querySelector(".tap").textContent="БАСУ ҮШІН ОСЫ ЖЕРДІ БАС"}
hat.onclick=()=>{if(n>=15)return;let h=deck[n++];result.textContent=h.name;result.className=h.cls;document.getElementById(h.key).textContent=deck.slice(0,n).filter(x=>x.key===h.key).length+"/5";if("speechSynthesis"in window){speechSynthesis.cancel();let u=new SpeechSynthesisUtterance(h.name);u.lang="en-US";speechSynthesis.speak(u)}if(n===15){hat.disabled=true;hat.style.opacity=".5";document.querySelector(".tap").textContent="15 ОҚУШЫ БӨЛІНДІ";again.style.display="inline-block"}};
again.onclick=start;start();
</script></html>"""
p=Path("/mnt/data/sorting_hat_game.html")
p.write_text(html, encoding="utf-8")
print("Жасалды:", p, "|", p.stat().st_size, "bytes")
