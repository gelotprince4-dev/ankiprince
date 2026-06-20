
const DAY=86400000;
let cards=JSON.parse(localStorage.getItem('cards')||'[]');
let stats=JSON.parse(localStorage.getItem('stats')||'{"reviews":0}');
function persist(){
 localStorage.setItem('cards',JSON.stringify(cards));
 localStorage.setItem('stats',JSON.stringify(stats));
 renderStats();
}
function renderStats(){
 let due=cards.filter(x=>x.due<=Date.now()).length;
 document.getElementById('stats').innerHTML=
 `Total Cards: ${cards.length}<br>
 Reviews: ${stats.reviews}<br>
 Due Today: ${due}`;
}
renderStats();

let canvas=document.getElementById('canvas');
let ctx=canvas.getContext('2d');
let imgData=null,start=null,rect=null;

imgFile.onchange=e=>{
 let f=e.target.files[0];
 let r=new FileReader();
 r.onload=()=>{
  imgData=r.result;
  let img=new Image();
  img.onload=()=>{
   canvas.width=img.width;
   canvas.height=img.height;
   ctx.drawImage(img,0,0);
  };
  img.src=imgData;
 };
 r.readAsDataURL(f);
};

canvas.onmousedown=e=> start={x:e.offsetX,y:e.offsetY};
canvas.onmouseup=e=>{
 rect={x:start.x,y:start.y,w:e.offsetX-start.x,h:e.offsetY-start.y};
 ctx.strokeRect(rect.x,rect.y,rect.w,rect.h);
};

saveBtn.onclick=()=>{
 let ans=prompt("Answer for hidden label:");
 cards.push({
  type:"occlusion",
  img:imgData,
  rect:rect,
  answer:ans,
  interval:0,
  due:Date.now()
 });
 persist();
 alert("Saved");
};

let queue=[],current=null;

loadBtn.onclick=()=>{
 queue=cards.filter(c=>c.due<=Date.now());
 nextCard();
};

function nextCard(){
 if(!queue.length){review.innerHTML="No due cards";return;}
 current=queue.shift();
 let r=current.rect;
 review.innerHTML=`
 <div style="position:relative;display:inline-block">
 <img src="${current.img}" style="max-width:100%">
 <div style="position:absolute;left:${r.x}px;top:${r.y}px;width:${r.w}px;height:${r.h}px;background:black"></div>
 </div>
 <br><button onclick="showAnswer()">Show</button>`;
}

window.showAnswer=function(){
 review.innerHTML+=`<hr>${current.answer}<hr>
 <button onclick="grade('again')">Again</button>
 <button onclick="grade('hard')">Hard</button>
 <button onclick="grade('good')">Good</button>
 <button onclick="grade('easy')">Easy</button>`;
}

window.grade=function(type){
 let d=0;
 if(type==='again') d=10/1440;
 if(type==='hard') d=1;
 if(type==='good') d=current.interval?Math.max(3,current.interval*2):3;
 if(type==='easy') d=current.interval?Math.max(7,current.interval*3):7;

 current.interval=d;
 current.due=Date.now()+d*DAY;
 stats.reviews++;
 persist();
 nextCard();
}

exportBtn.onclick=()=>{
 let blob=new Blob([JSON.stringify({cards,stats})],{type:'application/json'});
 let a=document.createElement('a');
 a.href=URL.createObjectURL(blob);
 a.download='medcards_sync.json';
 a.click();
};

importFile.onchange=e=>{
 let f=e.target.files[0];
 let r=new FileReader();
 r.onload=()=>{
  let data=JSON.parse(r.result);
  cards=data.cards||[];
  stats=data.stats||{reviews:0};
  persist();
  alert("Imported");
 };
 r.readAsText(f);
};
