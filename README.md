# Momoelectrical<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>मोमो इलेक्ट्रिकल</title>
<style>
body{font-family:sans-serif;margin:0;background:#f4f4f4}
header{background:#f5b800;padding:16px;font-size:22px;font-weight:bold;text-align:center}
section{padding:12px}
.card{background:#fff;border-radius:8px;padding:12px;margin-bottom:10px;display:flex;justify-content:space-between;align-items:center}
.card button,.call{background:#222;color:#fff;border:0;border-radius:6px;padding:8px 12px;text-decoration:none}
input,textarea,select{width:100%;padding:10px;margin:6px 0;box-sizing:border-box}
#send{background:#25d366;color:#fff;border:0;border-radius:8px;padding:14px;width:100%;font-size:16px}
</style>
</head>
<body>
<header>मोमो इलेक्ट्रिकल</header>

<section>
<h3>सामान</h3>
<div id="items"></div>
<h3>आपका ऑर्डर</h3>
<div id="cart">अभी कुछ नहीं चुना</div>
<p id="total"></p>
</section>

<section>
<h3>मिस्त्री</h3>
<div class="card"><span>रशीदुल</span><a class="call" href="tel:8436163385">कॉल करें</a></div>
<div class="card"><span>इरफान</span><a class="call" href="tel:8695061208">कॉल करें</a></div>
</section>

<section>
<h3>घर का पता</h3>
<input id="name" placeholder="आपका नाम">
<input id="phone" placeholder="फोन नंबर" type="tel">
<textarea id="addr" placeholder="पूरा पता"></textarea>
<select id="pay"><option>नकद, सामान आने पर</option><option>ऑनलाइन</option></select>
<button id="send">व्हाट्सऐप पर ऑर्डर भेजें</button>
</section>

<script>
const products=[
{n:"हैवेल्स तार, 90 मीटर बंडल",p:3300},
{n:"हैवेल्स एलईडी ट्यूबलाइट 4 फुट",p:150},
{n:"हैवेल्स एलईडी बल्ब 9 वॉट",p:70}
];
const qty={};
const items=document.getElementById('items');
products.forEach((x,i)=>{
 const d=document.createElement('div');d.className='card';
 d.innerHTML='<span>'+x.n+'<br>₹'+x.p+'</span><button>जोड़ें</button>';
 d.querySelector('button').onclick=()=>{qty[i]=(qty[i]||0)+1;show();};
 items.appendChild(d);
});
function show(){
 let t=0,s='';
 for(const i in qty){t+=qty[i]*products[i].p;s+=products[i].n+' x '+qty[i]+'<br>';}
 document.getElementById('cart').innerHTML=s||'अभी कुछ नहीं चुना';
 document.getElementById('total').innerText=t?'कुल: ₹'+t:'';
}
document.getElementById('send').onclick=()=>{
 let t=0,m='मोमो इलेक्ट्रिकल ऑर्डर%0A';
 for(const i in qty){t+=qty[i]*products[i].p;m+=products[i].n+' x '+qty[i]+'%0A';}
 if(!t){alert('पहले सामान चुनें');return;}
 m+='कुल: ₹'+t+'%0Aनाम: '+name.value+'%0Aफोन: '+phone.value+'%0Aपता: '+addr.value+'%0Aपेमेंट: '+pay.value;
 window.open('https://wa.me/918436163385?text='+m);
};
</script>
</body>
</html>
