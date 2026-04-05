<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no">
<title>TechServis Pro</title>
<!-- PWA -->
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#1a1a18">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="TechServis">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg1:#fff;--bg2:#f5f5f4;--bg3:#ececea;--tx1:#1a1a18;--tx2:#6b6b68;--tx3:#9a9a97;
  --bd3:rgba(0,0,0,.10);--bd2:rgba(0,0,0,.18);
  --fs:system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
  --fm:'Consolas','Courier New',monospace;--r1:8px;--r2:12px}
body{font-family:var(--fs);font-size:14px;color:var(--tx1);background:#eeecea;min-height:100vh}
.wrap{max-width:1700px;margin:0 auto;background:var(--bg1);min-height:100vh;display:flex;flex-direction:column}
.hdr{background:#1a1a18;color:#fff;padding:.6rem 1.5rem;display:flex;align-items:center;justify-content:space-between;flex-shrink:0}
.hdr-t{font-size:14px;font-weight:600}.hdr-s{font-size:11px;color:#9a9a97}
.body{display:flex;flex:1;min-height:0}
.side{width:210px;background:var(--bg2);border-right:.5px solid var(--bd3);flex-shrink:0;overflow-y:auto;padding:.5rem 0}
.nlb{font-size:10px;font-weight:600;color:var(--tx3);padding:.4rem 1rem .15rem;text-transform:uppercase;letter-spacing:.09em}
.ni{display:flex;align-items:center;gap:7px;padding:6px 1rem;cursor:pointer;font-size:12px;color:var(--tx2);border-left:2px solid transparent;white-space:nowrap;user-select:none}
.ni:hover{background:var(--bg1);color:var(--tx1)}.ni.on{background:var(--bg1);color:var(--tx1);border-left-color:#378ADD;font-weight:500}
.nic{width:13px;height:13px;flex-shrink:0;opacity:.7}
.main{flex:1;overflow:auto;min-width:0;background:var(--bg1)}
.tb{padding:.75rem 1.25rem;border-bottom:.5px solid var(--bd3);display:flex;align-items:center;justify-content:space-between;background:var(--bg1);position:sticky;top:0;z-index:10}
.tb-t{font-size:15px;font-weight:500}
.btn{padding:6px 14px;border-radius:var(--r1);border:.5px solid var(--bd2);background:var(--bg2);color:var(--tx1);cursor:pointer;font-size:13px;font-weight:500;font-family:var(--fs);line-height:1.4;display:inline-block}
.btn:hover{background:var(--bg3)}
.btn-primary{background:#378ADD;color:#fff;border-color:#185FA5}.btn-primary:hover{background:#185FA5}
.btn-success{background:#639922;color:#fff;border-color:#3B6D11}
.btn-sm{padding:4px 10px;font-size:12px}
.content{padding:1.25rem}
.sg{display:grid;gap:10px;margin-bottom:1.25rem}
.sc{background:var(--bg2);border-radius:var(--r1);padding:1rem;border:.5px solid var(--bd3)}
.sc-l{font-size:11px;color:var(--tx2);margin-bottom:4px}.sc-v{font-size:22px;font-weight:500}
.card{background:var(--bg1);border:.5px solid var(--bd3);border-radius:var(--r2);margin-bottom:1rem}
.ch{padding:.75rem 1rem;border-bottom:.5px solid var(--bd3);display:flex;align-items:center;justify-content:space-between}
.ct{font-size:13px;font-weight:500}
table{width:100%;border-collapse:collapse;font-size:13px}
th{padding:7px 10px;text-align:left;font-size:11px;font-weight:500;color:var(--tx2);border-bottom:.5px solid var(--bd3);white-space:nowrap;background:#fafaf9}
td{padding:7px 10px;border-bottom:.5px solid var(--bd3);vertical-align:middle}
tr:last-child td{border-bottom:none}tr:hover td{background:var(--bg2)}
.badge{display:inline-flex;padding:2px 8px;border-radius:20px;font-size:11px;font-weight:500}
.b-blue{background:#E6F1FB;color:#185FA5}.b-green{background:#EAF3DE;color:#3B6D11}
.b-amber{background:#FAEEDA;color:#854F0B}.b-red{background:#FCEBEB;color:#A32D2D}
.b-gray{background:#F1EFE8;color:#5F5E5A}.b-purple{background:#EEEDFE;color:#3C3489}
.b-teal{background:#E1F5EE;color:#0F6E56}.b-coral{background:#FAECE7;color:#993C1D}
.tag{font-family:var(--fm);font-size:11px;padding:2px 6px;background:var(--bg2);border-radius:4px;border:.5px solid var(--bd3)}
.al{border-radius:var(--r1);padding:10px 14px;margin-bottom:.75rem;font-size:12px;display:flex;align-items:center;gap:8px}
.al-am{background:#FAEEDA;border:.5px solid #EF9F27;color:#854F0B}
.al-gn{background:#EAF3DE;border:.5px solid #97C459;color:#3B6D11}
.al-rd{background:#FCEBEB;border:.5px solid #E24B4A;color:#A32D2D}
.al-bl{background:#E6F1FB;border:.5px solid #85B7EB;color:#185FA5}
.gb{height:6px;border-radius:3px;background:var(--bd3);overflow:hidden}.gf{height:100%;border-radius:3px}
.tabs{display:flex;border-bottom:.5px solid var(--bd3);margin-bottom:1rem;flex-wrap:wrap}
.tab{padding:7px 12px;cursor:pointer;font-size:12px;color:var(--tx2);border-bottom:2px solid transparent;margin-bottom:-.5px;user-select:none}
.tab.on{color:#378ADD;border-bottom-color:#378ADD;font-weight:500}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;display:flex;align-items:flex-start;justify-content:center;padding-top:20px;overflow-y:auto}
.mo{background:var(--bg1);border-radius:var(--r2);border:.5px solid var(--bd2);padding:1.25rem;width:580px;max-width:96vw;margin-bottom:32px;box-shadow:0 8px 32px rgba(0,0,0,.15)}
.mo-lg{width:780px}.mo-xl{width:940px}
.mh{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:1rem}
.mt{font-size:14px;font-weight:500}.ms{font-size:11px;color:var(--tx2);margin-top:2px}
.mf{display:flex;justify-content:flex-end;gap:8px;margin-top:1rem;padding-top:1rem;border-top:.5px solid var(--bd3)}
.fg{margin-bottom:.65rem}
.fg label{font-size:12px;color:var(--tx2);margin-bottom:3px;display:block}
/* ── Tek global input/select/textarea stili ── */
input,select,textarea{
  display:block;width:100%;padding:7px 10px;
  border:.5px solid var(--bd2);border-radius:var(--r1);
  background:var(--bg2);color:var(--tx1);font-size:13px;
  font-family:var(--fs);line-height:1.4;
  -webkit-appearance:none;appearance:none;box-sizing:border-box;
}
input:focus,select:focus,textarea:focus{
  outline:2px solid #378ADD;outline-offset:-1px;
  border-color:#378ADD;background:var(--bg1);
}
input[type=number]{-moz-appearance:textfield}
input[type=number]::-webkit-inner-spin-button,
input[type=number]::-webkit-outer-spin-button{-webkit-appearance:none;margin:0}
select{
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6'%3E%3Cpath d='M0 0l5 6 5-6z' fill='%236b6b68'/%3E%3C/svg%3E");
  background-repeat:no-repeat;background-position:right 10px center;padding-right:28px;
}
textarea{resize:vertical;min-height:60px}
.fr2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.fr3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px}
.sdiv{font-size:11px;font-weight:600;color:var(--tx2);text-transform:uppercase;letter-spacing:.07em;padding:.5rem 0;border-bottom:.5px solid var(--bd3);margin-bottom:.65rem;margin-top:.25rem}
/* Kalem kartı */
.kk{background:var(--bg2);border:.5px solid var(--bd2);border-radius:var(--r2);padding:12px;margin-bottom:10px;position:relative}
.kk-head{display:grid;grid-template-columns:2fr 80px 130px 80px;gap:8px;align-items:end;margin-bottom:10px}
.kk-extra{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;background:var(--bg1);border:.5px solid var(--bd3);border-radius:var(--r1);padding:10px}
.kk-sil{position:absolute;top:10px;right:10px;background:none;border:none;color:#E24B4A;cursor:pointer;font-size:18px;line-height:1;padding:2px}
.tbox{background:var(--bg2);border-radius:var(--r1);padding:12px 14px;display:flex;justify-content:space-between;align-items:center;margin-top:8px;border:.5px solid var(--bd3)}
.sn-inline{display:inline-flex;align-items:center;cursor:pointer;color:#378ADD;font-family:var(--fm);font-size:11px;padding:2px 6px;border:.5px solid #85B7EB;border-radius:4px;background:#E6F1FB}
.sn-wrap{position:relative}
.sn-dd{position:absolute;top:calc(100% + 3px);left:0;right:0;z-index:500;background:var(--bg1);border:.5px solid var(--bd2);border-radius:var(--r1);max-height:180px;overflow-y:auto;box-shadow:0 4px 16px rgba(0,0,0,.15);display:none}
.sn-ddi{padding:8px 12px;cursor:pointer;border-bottom:.5px solid var(--bd3);font-size:12px;display:flex;justify-content:space-between;align-items:center}
.sn-ddi:last-child{border-bottom:none}.sn-ddi:hover{background:var(--bg2)}
.ptags{display:flex;flex-wrap:wrap;gap:4px;margin-top:6px;min-height:28px;align-items:center}
.ptag{display:inline-flex;align-items:center;gap:4px;padding:3px 8px;background:#E6F1FB;border:.5px solid #85B7EB;border-radius:20px;font-size:11px;color:#185FA5}
.ptag button{background:none;border:none;color:#185FA5;cursor:pointer;font-size:13px;padding:0;line-height:1}
.ig{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-bottom:1rem}
.ic{background:var(--bg2);border-radius:var(--r1);padding:9px 12px}
.ic-l{font-size:11px;color:var(--tx2);margin-bottom:2px}.ic-v{font-size:13px;font-weight:500;word-break:break-all}
.tli{display:flex;gap:10px;padding:8px 0;border-bottom:.5px solid var(--bd3)}.tli:last-child{border-bottom:none}
.tld{width:8px;height:8px;border-radius:50%;flex-shrink:0;margin-top:5px}
.empty{padding:2rem;text-align:center;color:var(--tx2);font-size:13px}
.dtog{display:flex;border:.5px solid var(--bd2);border-radius:var(--r1);overflow:hidden}
.dopt{flex:1;padding:6px 8px;font-size:12px;text-align:center;cursor:pointer;background:var(--bg1);color:var(--tx2);border:none;font-family:var(--fs);width:auto}
.dopt:not(:last-child){border-right:.5px solid var(--bd2)}
.dopt.ds{background:#E6F1FB;color:#185FA5;font-weight:500}.dopt.di{background:#FAEEDA;color:#854F0B;font-weight:500}
.ftog{display:flex;border:.5px solid var(--bd2);border-radius:var(--r1);overflow:hidden;margin-top:3px}
.fopt{flex:1;padding:8px;font-size:13px;text-align:center;cursor:pointer;background:var(--bg2);color:var(--tx2);border:none;font-family:var(--fs)}
.fopt:not(:last-child){border-right:.5px solid var(--bd2)}
.fopt.fa{background:#378ADD;color:#fff;font-weight:500}
.stbar{background:#1a1a18;color:#9a9a97;font-size:11px;padding:4px 1.5rem;display:flex;gap:1.5rem;flex-wrap:wrap;flex-shrink:0}
</style>
</head>
<body>
<div class="wrap">
<div class="hdr">
  <div><div class="hdr-t">TechServis Pro</div><div class="hdr-s">Ürün · Stok · Satış · Teknik Servis Yönetim Sistemi</div></div>
  <div style="display:flex;align-items:center;gap:12px">
    <span id="save-ind" style="font-size:11px;color:#639922">✅ Kaydedildi</span>
    <button onclick="openSetupModal()" style="padding:4px 10px;border-radius:6px;border:.5px solid rgba(255,255,255,.25);background:rgba(255,255,255,.1);color:#fff;font-size:11px;cursor:pointer;font-family:var(--fs)">⚙️ Bulut Ayarları</button>
    <button onclick="yebekAl()" style="padding:4px 10px;border-radius:6px;border:.5px solid rgba(255,255,255,.25);background:rgba(255,255,255,.1);color:#fff;font-size:11px;cursor:pointer;font-family:var(--fs)">📥 Yedek Al</button>
    <label style="padding:4px 10px;border-radius:6px;border:.5px solid rgba(255,255,255,.25);background:rgba(255,255,255,.1);color:#fff;font-size:11px;cursor:pointer;font-family:var(--fs)">📤 Yedek Yükle<input type="file" accept=".json" style="display:none" onchange="yebekYukle(this.files[0])"></label>
    <span style="font-size:11px;color:#9a9a97" id="clk"></span>
  </div>
</div>
<div class="body">
<div class="side">
  <div style="padding:.2rem 0"><div class="nlb">Genel</div>
    <div class="ni on" onclick="go('dashboard')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><rect x="1" y="1" width="6" height="6" rx="1"/><rect x="9" y="1" width="6" height="6" rx="1"/><rect x="1" y="9" width="6" height="6" rx="1"/><rect x="9" y="9" width="6" height="6" rx="1"/></svg>Gösterge Paneli</div>
  </div>
  <div style="padding:.2rem 0"><div class="nlb">Ürün &amp; Stok</div>
    <div class="ni" onclick="go('urunler')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><path d="M2 3h12v2H2V3zm0 4h12v2H2V7zm0 4h8v2H2v-2z"/></svg>Ürünler</div>
    <div class="ni" onclick="go('kategoriler')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><rect x="1" y="1" width="6" height="6" rx="1"/><rect x="9" y="1" width="6" height="6" rx="1"/><rect x="1" y="9" width="6" height="6" rx="1"/><rect x="9" y="9" width="6" height="6" rx="1"/></svg>Kategoriler</div>
    <div class="ni" onclick="go('stok')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><path d="M8 1L2 4v4c0 3.5 2.5 6 6 7 3.5-1 6-3.5 6-7V4L8 1z"/></svg>Stok Yönetimi</div>
  </div>
  <div style="padding:.2rem 0"><div class="nlb">Satış</div>
    <div class="ni" onclick="go('satislar')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><path d="M1 2h2l2.5 8h7L15 5H4.5M6 13a1 1 0 100 2 1 1 0 000-2zm7 0a1 1 0 100 2 1 1 0 000-2z"/></svg>Satışlar</div>
  </div>
  <div style="padding:.2rem 0"><div class="nlb">Garanti &amp; Seri No</div>
    <div class="ni" onclick="go('serino')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><rect x="1" y="2" width="14" height="12" rx="1" fill="none" stroke="currentColor" stroke-width="1.2"/><path d="M4 6h8M4 9h5" stroke="currentColor" stroke-width="1" fill="none"/><circle cx="12" cy="9" r="1.5" fill="currentColor"/></svg>Seri No Takibi</div>
    <div class="ni" onclick="go('garanti')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><path d="M8 1l-6 3v4c0 3.5 2.5 5.5 6 7 3.5-1.5 6-3.5 6-7V4L8 1zm-1 9l-2-2 1-1 1 1 3-3 1 1-4 4z"/></svg>Garanti Sorgulama</div>
  </div>
  <div style="padding:.2rem 0"><div class="nlb">Teknik Servis</div>
    <div class="ni" onclick="go('servis')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><path d="M13.5 2.5l-1-1-2 2-1-1-1 1 1 1-5 5-1 3 3-1 5-5 1 1 1-1-1-1 2-2zM3 12l-.5 1.5L4 13l-1-1z"/></svg>Teknik Servis</div>
    <div class="ni" onclick="go('teknisyenler')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><circle cx="6" cy="5" r="3"/><path d="M1 13c0-2.8 2.2-5 5-5"/><rect x="10" y="8" width="5" height="7" rx="1"/><path d="M12 8V6a1 1 0 012 0v2"/></svg>Teknisyenler</div>
    <div class="ni" onclick="go('musteriler')"><svg class="nic" viewBox="0 0 16 16" fill="currentColor"><circle cx="8" cy="5" r="3"/><path d="M2 14c0-3.3 2.7-6 6-6s6 2.7 6 6"/></svg>Müşteriler</div>
  </div>
</div>
<div class="main" id="main"></div>
</div>
<div class="stbar"><span id="sb1">👤 —</span><span id="sb2">📦 —</span><span id="sb3">🔧 —</span><span id="sb4">🛡 —</span><span style="margin-left:auto" id="sb5"></span></div>
</div>

<script>
// ─── State ────────────────────────────────────────────────────────────
const P={page:'dashboard',filter:'',mTab:'liste',sTab:'tumu',garTab:'hepsi',srTab:'tumu',uTab:'tumu'};
let KLEMLER=[];
let PARCA=[];
let FT='Faturalı';
let IE_SN=null;
let _ieEditId=null;

// ─── Clock ────────────────────────────────────────────────────────────
(function tick(){
  const s=new Date().toLocaleString('tr-TR',{weekday:'long',year:'numeric',month:'long',day:'numeric',hour:'2-digit',minute:'2-digit'});
  const c=document.getElementById('clk');if(c)c.textContent=s;
  const b=document.getElementById('sb5');if(b)b.textContent=s;
  setTimeout(tick,30000);
})();

// ─── DB ───────────────────────────────────────────────────────────────
const DB={
  urunler:[
    {id:1,kod:'URN-001',ad:'Asus Laptop i7 16GB',kat:'Bilgisayar',alis:18500,satis:22000,kdv:18,aciklama:'Intel Core i7, 16GB RAM, 512GB SSD'},
    {id:2,kod:'URN-002',ad:'Samsung Galaxy S24',kat:'Telefon',alis:29000,satis:34500,kdv:18,aciklama:'6.2" AMOLED, 128GB, 5G'},
    {id:3,kod:'URN-003',ad:'HP LaserJet Pro 400',kat:'Yazıcı',alis:7800,satis:9500,kdv:18,aciklama:'Siyah-beyaz lazer yazıcı'},
    {id:4,kod:'URN-004',ad:'Dell Monitor 27"',kat:'Monitör',alis:4500,satis:5800,kdv:18,aciklama:'IPS 4K, HDMI/DP'},
    {id:5,kod:'URN-005',ad:'SSD Samsung 1TB NVMe',kat:'Depolama',alis:1200,satis:1650,kdv:18,aciklama:'PCIe 4.0, 7000MB/s'},
    {id:6,kod:'URN-006',ad:'iPhone 15 Pro',kat:'Telefon',alis:44000,satis:52000,kdv:18,aciklama:'A17 Pro, 128GB, Titanyum'},
  ],
  stok:[{urunId:1,miktar:12,min:5,max:30},{urunId:2,miktar:5,min:5,max:20},{urunId:3,miktar:8,min:3,max:15},{urunId:4,miktar:6,min:3,max:20},{urunId:5,miktar:10,min:5,max:30},{urunId:6,miktar:4,min:3,max:15}],
  kategoriler:[{id:1,ad:'Bilgisayar',renk:'b-blue'},{id:2,ad:'Telefon',renk:'b-purple'},{id:3,ad:'Yazıcı',renk:'b-teal'},{id:4,ad:'Monitör',renk:'b-gray'},{id:5,ad:'Depolama',renk:'b-amber'},{id:6,ad:'Aksesuar',renk:'b-green'},{id:7,ad:'Diğer',renk:'b-coral'}],
  musteriler:[
    {id:1,tip:'Kurumsal',unvan:'Yılmaz Bilişim Ltd.',ad:'Ahmet Yılmaz',gsm:'0532 111 2233',email:'ahmet@yilmazbilisim.com',vergiDairesi:'Bornova VD',vergiNo:'1234567890',tcNo:'',adres:'Cumhuriyet Cad. No:45',ilce:'Bornova',sehir:'İzmir',postaKodu:'35040',tel:'0232 111 2233',notlar:''},
    {id:2,tip:'Bireysel',unvan:'',ad:'Fatma Demir',gsm:'0541 222 3344',email:'fatma@gmail.com',vergiDairesi:'',vergiNo:'',tcNo:'12345678901',adres:'Atatürk Mah. No:7',ilce:'Karşıyaka',sehir:'İzmir',postaKodu:'35600',tel:'',notlar:''},
    {id:3,tip:'Bireysel',unvan:'',ad:'Hüseyin Çelik',gsm:'0555 333 4455',email:'huseyin@email.com',vergiDairesi:'',vergiNo:'',tcNo:'98765432109',adres:'Mimar Sinan Cad. No:12',ilce:'Buca',sehir:'İzmir',postaKodu:'35380',tel:'',notlar:''},
    {id:4,tip:'Kurumsal',unvan:'Arslan Mühendislik A.Ş.',ad:'Zeynep Arslan',gsm:'0546 444 5566',email:'zeynep@arslanmuh.com.tr',vergiDairesi:'Konak VD',vergiNo:'9876543210',tcNo:'',adres:'Kıbrıs Şehitleri Cad. No:88',ilce:'Konak',sehir:'İzmir',postaKodu:'35220',tel:'0232 444 5566',notlar:''},
    {id:5,tip:'Bireysel',unvan:'',ad:'Burak Şahin',gsm:'0537 555 6677',email:'burak@hotmail.com',vergiDairesi:'',vergiNo:'',tcNo:'45678901234',adres:'Yeni Mah. No:3',ilce:'Alsancak',sehir:'İzmir',postaKodu:'35210',tel:'',notlar:''},
  ],
  teknisyenler:[
    {id:1,ad:'Mehmet K.',uzmanlik:'Laptop & Masaüstü',tel:'0535 100 2001',aktif:true},
    {id:2,ad:'Ali T.',uzmanlik:'Telefon & Tablet',tel:'0536 200 3002',aktif:true},
    {id:3,ad:'Ayşe M.',uzmanlik:'Yazıcı & Çevre Birimleri',tel:'0537 300 4003',aktif:true},
  ],
  seriNo:[
    {id:1,sn:'SN-ASU-2024-0011',urunId:1,musteriId:1,satTarih:'2024-03-15',fatura:'STX-2024-001',satisId:1,garantiAy:24,urunDurum:'Sıfır'},
    {id:2,sn:'SN-SAM-2025-0047',urunId:2,musteriId:2,satTarih:'2025-01-20',fatura:'STX-2025-001',satisId:2,garantiAy:12,urunDurum:'Sıfır'},
    {id:3,sn:'SN-HP-2025-0008',urunId:3,musteriId:4,satTarih:'2025-06-10',fatura:'STX-2025-002',satisId:null,garantiAy:6,urunDurum:'İkinci El'},
    {id:4,sn:'SN-IPH-2025-0003',urunId:6,musteriId:2,satTarih:'2025-11-15',fatura:'STX-2025-003',satisId:null,garantiAy:24,urunDurum:'Sıfır'},
  ],
  satislar:[
    {id:1,no:'STX-2024-001',musteriId:1,tarih:'2024-03-15',faturaTip:'Faturalı',kalemler:[{urunId:1,miktar:1,birimFiyat:22000,kdv:18,seriNo:'SN-ASU-2024-0011',garantiAy:24,urunDurum:'Sıfır'}],durum:'Tamamlandı',odeme:'Havale',notlar:''},
    {id:2,no:'STX-2025-001',musteriId:2,tarih:'2025-01-20',faturaTip:'Faturalı',kalemler:[{urunId:2,miktar:1,birimFiyat:34500,kdv:18,seriNo:'SN-SAM-2025-0047',garantiAy:12,urunDurum:'Sıfır'}],durum:'Tamamlandı',odeme:'Kredi Kartı',notlar:''},
    {id:3,no:'STX-2026-001',musteriId:4,tarih:'2026-03-25',faturaTip:'Faturalı',kalemler:[{urunId:3,miktar:2,birimFiyat:9500,kdv:18,seriNo:'',garantiAy:-1,urunDurum:'Sıfır'},{urunId:5,miktar:3,birimFiyat:1650,kdv:18,seriNo:'',garantiAy:-1,urunDurum:'Sıfır'}],durum:'Tamamlandı',odeme:'Havale',notlar:'Toplu sipariş'},
  ],
  servis:[
    {id:1,no:'TS-2026-001',musteriId:1,seriId:1,snManuel:null,cihaz:'Asus Laptop i7 16GB',ariza:'Ekran değişimi',durum:'Tamamlandı',teknisyenId:1,tarih:'2025-08-10',bitisTarih:'2025-08-12',ucret:1850,oncelik:'Normal',notlar:'FHD IPS panel takıldı.',parcalar:['LP156WF6 FHD Panel','Termal Macun']},
    {id:2,no:'TS-2026-002',musteriId:2,seriId:2,snManuel:null,cihaz:'Samsung Galaxy S24',ariza:'Batarya şişmesi',durum:'Devam Ediyor',teknisyenId:2,tarih:'2026-03-28',bitisTarih:null,ucret:950,oncelik:'Acil',notlar:'Batarya siparişi verildi.',parcalar:['EB-BS928ABY Batarya']},
    {id:3,no:'TS-2026-003',musteriId:4,seriId:3,snManuel:null,cihaz:'HP LaserJet Pro 400',ariza:'Kağıt sıkışma',durum:'Beklemede',teknisyenId:3,tarih:'2026-04-01',bitisTarih:null,ucret:650,oncelik:'Normal',notlar:'',parcalar:[]},
    {id:4,no:'TS-2026-004',musteriId:3,seriId:null,snManuel:'SN-DEL-2023-0044',cihaz:'Dell Laptop',ariza:'Klavye değişimi',durum:'Tamamlandı',teknisyenId:1,tarih:'2026-03-15',bitisTarih:'2026-03-16',ucret:450,oncelik:'Düşük',notlar:'Türkçe Q klavye.',parcalar:['Dell TR Klavye']},
    {id:5,no:'TS-2026-005',musteriId:5,seriId:4,snManuel:null,cihaz:'iPhone 15 Pro',ariza:'Cam kırılması',durum:'Beklemede',teknisyenId:2,tarih:'2026-04-02',bitisTarih:null,ucret:2200,oncelik:'Acil',notlar:'',parcalar:[]},
  ]
};

// ─── Helpers ──────────────────────────────────────────────────────────
const TL=n=>'₺'+(+n||0).toLocaleString('tr-TR');
const gU=id=>DB.urunler.find(x=>x.id===+id)||{};
const gM=id=>DB.musteriler.find(x=>x.id===+id)||{};
const gSN=id=>DB.seriNo.find(x=>x.id===+id)||null;
const gTek=id=>DB.teknisyenler.find(x=>x.id===+id)||{ad:'—'};
const stokOf=uid=>(DB.stok.find(x=>x.urunId===+uid)||{miktar:0}).miktar;
const TODAY=new Date().toISOString().slice(0,10);
const maxId=arr=>Math.max(0,...arr.map(x=>x.id))+1;
const gv=id=>document.getElementById(id)?.value||'';

// ─── JSONBin.io + localStorage Senkronizasyon Katmanı ───────────────
// localStorage: anlık yedek (çevrimdışı fallback)
// JSONBin.io:   bulut senkronizasyonu (tüm cihazlar)

const _LS = 'tsp_v1';
const _CFG = 'tsp_cfg'; // JSONBin ayarları: {apiKey, binId}

let _syncTimer = null;
let _syncing = false;

// ── Ayarları oku/yaz ─────────────────────────────────────────────────
function getCfg() {
  try { return JSON.parse(localStorage.getItem(_CFG) || 'null'); } catch { return null; }
}
function saveCfg(cfg) {
  localStorage.setItem(_CFG, JSON.stringify(cfg));
}

// ── Kayıt göstergesi ─────────────────────────────────────────────────
function setSaveStatus(s, msg) {
  const el = document.getElementById('save-ind');
  if (!el) return;
  const map = {
    ok:      '✅ Kaydedildi',
    saving:  '☁️ Senkronize ediliyor…',
    offline: '💾 Yerel kaydedildi',
    error:   '❌ ' + (msg || 'Hata'),
    nokey:   '⚙️ JSONBin ayarlanmadı'
  };
  const colors = { ok:'#639922', saving:'#378ADD', offline:'#BA7517', error:'#E24B4A', nokey:'#BA7517' };
  el.textContent = map[s] || s;
  el.style.color = colors[s] || '#9a9a97';
}

// ── localStorage kaydet ───────────────────────────────────────────────
function lsSave() {
  try { localStorage.setItem(_LS, JSON.stringify(DB)); } catch(e) {}
}

// ── localStorage'dan yükle ────────────────────────────────────────────
function lsLoad() {
  try {
    const raw = localStorage.getItem(_LS);
    if (raw) Object.assign(DB, JSON.parse(raw));
  } catch(e) {}
}

// ── JSONBin'e kaydet (debounce: 1sn) ─────────────────────────────────
function cloudSave() {
  lsSave(); // her zaman yerel yedek al
  const cfg = getCfg();
  if (!cfg || !cfg.apiKey) { setSaveStatus('nokey'); return; }
  setSaveStatus('saving');
  clearTimeout(_syncTimer);
  _syncTimer = setTimeout(async () => {
    try {
      const url = cfg.binId
        ? `https://api.jsonbin.io/v3/b/${cfg.binId}`
        : 'https://api.jsonbin.io/v3/b';
      const method = cfg.binId ? 'PUT' : 'POST';
      const headers = {
        'Content-Type': 'application/json',
        'X-Master-Key': cfg.apiKey
      };
      if (!cfg.binId) headers['X-Bin-Name'] = 'TechServisPro';
      if (!cfg.binId) headers['X-Bin-Private'] = 'true';
      const res = await fetch(url, { method, headers, body: JSON.stringify(DB) });
      if (!res.ok) throw new Error('HTTP ' + res.status);
      const json = await res.json();
      // İlk kayıtta bin ID'si gelir — sakla
      if (!cfg.binId && json.metadata?.id) {
        cfg.binId = json.metadata.id;
        saveCfg(cfg);
      }
      setSaveStatus('ok');
    } catch(e) {
      setSaveStatus('offline');
      console.error('cloudSave:', e);
    }
  }, 1000);
}

// ── JSONBin'den yükle ─────────────────────────────────────────────────
async function cloudLoad() {
  const cfg = getCfg();
  if (!cfg || !cfg.apiKey || !cfg.binId) {
    // Ayar yoksa setupModal aç
    lsLoad();
    render();
    setTimeout(openSetupModal, 400);
    return;
  }
  setSaveStatus('saving');
  try {
    const res = await fetch(`https://api.jsonbin.io/v3/b/${cfg.binId}/latest`, {
      headers: { 'X-Master-Key': cfg.apiKey }
    });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const json = await res.json();
    const data = json.record;
    if (data && typeof data === 'object') {
      Object.assign(DB, data);
      lsSave(); // yerel yedeği güncelle
    }
    setSaveStatus('ok');
    render();
  } catch(e) {
    console.error('cloudLoad:', e);
    setSaveStatus('offline');
    lsLoad(); // bulut çalışmazsa yerel yedekten aç
    render();
  }
}

// ── Setup Modal ───────────────────────────────────────────────────────
function openSetupModal() {
  const cfg = getCfg() || {};
  showM(`<div class="mo">
<div class="mh">
  <div><div class="mt">☁️ JSONBin.io Bağlantı Ayarları</div>
  <div class="ms">Tüm cihazlardan senkronize erişim için gerekli</div></div>
</div>
<div class="al al-bl" style="flex-direction:column;align-items:flex-start;gap:6px">
  <strong>Nasıl kurulur? (2 dakika)</strong>
  <span>1. <a href="https://jsonbin.io" target="_blank" style="color:#185FA5">jsonbin.io</a> adresine gidin ve <strong>ücretsiz hesap</strong> açın</span>
  <span>2. Sağ üstte profil → <strong>API Keys</strong> menüsüne girin</span>
  <span>3. <strong>"Secret Key"</strong> kısmındaki anahtarı kopyalayın</span>
  <span>4. Aşağıya yapıştırın ve Kaydet'e basın</span>
</div>
<div class="fg" style="margin-top:.5rem">
  <label>API Key (Secret Key) *</label>
  <input type="password" id="cfg-key" value="${cfg.apiKey||''}" placeholder="\$2a\$10\$...">
</div>
<div class="fg">
  <label>Bin ID <span style="font-weight:400;color:var(--tx3)">(ilk kayıtta otomatik oluşur, boş bırakın)</span></label>
  <input type="text" id="cfg-bin" value="${cfg.binId||''}" placeholder="Otomatik oluşturulacak" style="font-family:var(--fm)">
</div>
<div style="background:var(--bg2);border-radius:var(--r1);padding:10px 12px;font-size:12px;color:var(--tx2)">
  💡 Mevcut verileriniz kaybolmaz. İlk kaydedişte tüm veriler buluta yüklenir.
  Başka cihazda aynı API Key + Bin ID'yi girin, veriler oraya aktarılır.
</div>
<div class="mf">
  <button class="btn" onclick="closeM()">Şimdilik Atla</button>
  <button class="btn btn-primary" onclick="cfgKaydet()">Kaydet ve Bağlan</button>
</div>
</div>`);
}

async function cfgKaydet() {
  const apiKey = gv('cfg-key').trim();
  const binId  = gv('cfg-bin').trim();
  if (!apiKey) { alert('API Key zorunludur!'); return; }
  saveCfg({ apiKey, binId: binId || null });
  closeM();
  if (binId) {
    // Var olan bir bin'e bağlan — veriyi oradan çek
    await cloudLoad();
  } else {
    // Yeni bin — mevcut veriyi yükle
    cloudSave();
  }
}

// ── Yedek al / yükle (değişmedi) ─────────────────────────────────────
function yebekAl() {
  const blob = new Blob([JSON.stringify(DB, null, 2)], {type:'application/json'});
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  const ts = new Date().toISOString().slice(0,19).replace(/:/g,'-');
  a.download = 'techservis-yedek-' + ts + '.json';
  a.click();
}

async function yebekYukle(file) {
  if (!file) return;
  try {
    const text = await file.text();
    const data = JSON.parse(text);
    const req = ['kategoriler','urunler','stok','musteriler','teknisyenler','seriNo','satislar','servis'];
    for (const k of req) {
      if (!Array.isArray(data[k])) throw new Error('"' + k + '" alanı eksik');
    }
    Object.assign(DB, data);
    cloudSave();
    render();
    alert('✅ Yedek başarıyla yüklendi ve buluta kaydedildi!');
  } catch(e) {
    alert('❌ Yükleme hatası: ' + e.message);
  }
}
// ─────────────────────────────────────────────────────────────────────
const gvn2=id=>+(document.getElementById(id)?.value||0);
function katRenk(ad){const k=DB.kategoriler.find(x=>x.ad===ad);return k?k.renk:'b-gray';}
function katSelect(sel=''){return DB.kategoriler.map(k=>`<option value="${k.ad}"${k.ad===sel?' selected':''}>${k.ad}</option>`).join('');}
const gvn=id=>+(document.getElementById(id)?.value)||0;

function sToplam(s){
  const ara=s.kalemler.reduce((a,k)=>a+(+k.miktar||0)*(+k.birimFiyat||0),0);
  const kdv=s.kalemler.reduce((a,k)=>a+((+k.miktar||0)*(+k.birimFiyat||0)*(+k.kdv||0)/100),0);
  return{ara,kdv,toplam:ara+kdv};
}
function gHes(sn){
  if(+sn.garantiAy===-1)return{aktif:false,kritik:false,kalanGun:0,pct:100,bit:null,ay:-1};
  const sat=new Date(sn.satTarih),bit=new Date(sat);
  bit.setMonth(bit.getMonth()+(+sn.garantiAy));
  const now=new Date(),kMs=bit-now,kGun=Math.ceil(kMs/86400000);
  const aktif=kMs>0,kritik=aktif&&kGun<=30;
  const pct=Math.min(100,Math.max(0,Math.round(((now-sat)/(bit-sat))*100)));
  return{bit,kalanGun:kGun,aktif,kritik,pct,ay:+sn.garantiAy};
}
function gBadge(g){
  if(g.ay===-1)return'<span class="badge b-gray">Garantisiz</span>';
  if(!g.aktif)return'<span class="badge b-red">Sona Erdi</span>';
  if(g.kritik)return'<span class="badge b-amber">Son '+g.kalanGun+' Gün</span>';
  return'<span class="badge b-green">Garantide — '+g.kalanGun+' gün</span>';
}
function dBadge(d){return d==='İkinci El'?'<span class="badge b-coral">İkinci El</span>':'<span class="badge b-blue">Sıfır</span>';}
function sBadge(d){return{Tamamlandı:'b-green','Devam Ediyor':'b-blue',Beklemede:'b-amber','Teslim Edildi':'b-gray',İptal:'b-red'}[d]||'b-gray';}
function satB(d){return{Tamamlandı:'b-green',Beklemede:'b-amber',İptal:'b-red'}[d]||'b-gray';}
function oncB(d){return{Acil:'b-red',Normal:'b-blue',Düşük:'b-gray'}[d]||'b-gray';}
const gLbl=ay=>ay===-1?'—':ay===6?'6 Ay':ay===12?'1 Yıl':'2 Yıl';
const gKalan=g=>g.ay===-1?'—':!g.aktif?'Doldu':g.kalanGun>60?Math.ceil(g.kalanGun/30)+' ay':g.kalanGun+' gün';

function go(p){P.page=p;P.filter='';render();}

function updateSB(){
  const s1=document.getElementById('sb1');if(s1)s1.textContent='👤 Müşteriler: '+DB.musteriler.length;
  const s2=document.getElementById('sb2');if(s2)s2.textContent='📦 Ürünler: '+DB.urunler.length;
  const s3=document.getElementById('sb3');if(s3)s3.textContent='🔧 Açık: '+DB.servis.filter(x=>x.durum==='Beklemede'||x.durum==='Devam Ediyor').length;
  const s4=document.getElementById('sb4');if(s4)s4.textContent='🛡 Garantide: '+DB.seriNo.filter(s=>gHes(s).aktif).length;
}

// ─── Modal ────────────────────────────────────────────────────────────
function showM(html){
  const old=document.getElementById('_mo');if(old)old.remove();
  const ov=document.createElement('div');ov.id='_mo';ov.className='ov';
  ov.innerHTML=html;
  ov.addEventListener('mousedown',e=>{if(e.target===ov)closeM();});
  document.body.appendChild(ov);
}
function closeM(){const e=document.getElementById('_mo');if(e)e.remove();}

// ─── KRITIK DÜZELTME: render() focus koruma ─────────────────────────
// Sayfa yeniden inşa edilince input focus'u korunur.
function render(){
  // Focus ve cursor pozisyonunu kaydet
  const focId=document.activeElement&&document.activeElement!==document.body?document.activeElement.id:'';
  let selS,selE;
  try{selS=document.activeElement?.selectionStart;selE=document.activeElement?.selectionEnd;}catch(e){}
  const mainScroll=document.getElementById('main')?.scrollTop||0;

  const pages={dashboard:pgDash,urunler:pgUrunler,kategoriler:pgKategoriler,stok:pgStok,satislar:pgSatislar,
    serino:pgSerino,garanti:pgGaranti,servis:pgServis,
    teknisyenler:pgTeknisyenler,musteriler:pgMusteriler};
  document.getElementById('main').innerHTML=(pages[P.page]||pgDash)();
  document.querySelectorAll('.ni').forEach(el=>{
    el.classList.toggle('on',(el.getAttribute('onclick')||'').includes("'"+P.page+"'"));
  });
  updateSB();

  // Scroll'u geri yükle
  const mainEl=document.getElementById('main');if(mainEl)mainEl.scrollTop=mainScroll;

  // Focus'u geri yükle — aynı id'li element yeniden oluşturulduysa
  if(focId){
    const el=document.getElementById(focId);
    if(el){
      el.focus();
      try{
        if(selS!==undefined&&selE!==undefined&&el.type!=='number'&&el.setSelectionRange){
          el.setSelectionRange(selS,selE);
        }else if(el.type==='number'&&el.value){
          // number input için sonuna git
          el.setSelectionRange&&el.setSelectionRange(el.value.length,el.value.length);
        }
      }catch(e){}
    }
  }
}

// ═══════════════════════════════════════════════════════════
//  DASHBOARD
// ═══════════════════════════════════════════════════════════
function pgDash(){
  const ciro=DB.satislar.filter(x=>x.durum==='Tamamlandı').reduce((a,s)=>a+sToplam(s).toplam,0);
  const sg=DB.servis.filter(x=>x.durum==='Tamamlandı').reduce((a,b)=>a+b.ucret,0);
  const acik=DB.servis.filter(x=>x.durum==='Beklemede'||x.durum==='Devam Ediyor').length;
  const kg=DB.seriNo.filter(s=>{const g=gHes(s);return g.aktif&&g.kritik;}).length;
  const ks=DB.stok.filter(s=>s.miktar<=s.min).length;
  return`<div class="tb"><span class="tb-t">Gösterge Paneli</span><span style="font-size:12px;color:var(--tx2)">${new Date().toLocaleDateString('tr-TR',{weekday:'long',year:'numeric',month:'long',day:'numeric'})}</span></div>
<div class="content">
${ks>0?`<div class="al al-am">⚠ ${ks} ürünün stoğu kritik. <span style="cursor:pointer;text-decoration:underline;font-weight:500" onclick="go('stok')">Stok Yönetimi →</span></div>`:''}
${kg>0?`<div class="al al-rd">🛡 ${kg} ürünün garantisi 30 gün içinde sona eriyor. <span style="cursor:pointer;text-decoration:underline;font-weight:500" onclick="go('garanti')">Garanti Sorgulama →</span></div>`:''}
<div class="sg" style="grid-template-columns:repeat(4,1fr)">
<div class="sc"><div class="sc-l">Satış Cirosu</div><div class="sc-v" style="color:#639922">${TL(ciro)}</div><div style="font-size:11px;color:var(--tx2);margin-top:2px">${DB.satislar.filter(x=>x.durum==='Tamamlandı').length} fatura</div></div>
<div class="sc"><div class="sc-l">Servis Geliri</div><div class="sc-v" style="color:#378ADD">${TL(sg)}</div></div>
<div class="sc"><div class="sc-l">Açık Teknik Servis</div><div class="sc-v" style="color:#BA7517">${acik}</div></div>
<div class="sc"><div class="sc-l">Kritik Garanti</div><div class="sc-v" style="color:#E24B4A">${kg}</div></div>
</div>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem">
<div class="card"><div class="ch"><span class="ct">Son Teknik Servis</span><button class="btn btn-sm" onclick="go('servis')">Tümü →</button></div>
<table><thead><tr><th>No</th><th>Müşteri</th><th>Cihaz</th><th>Öncelik</th><th>Durum</th></tr></thead><tbody>
${DB.servis.slice(0,6).map(ie=>{const m=gM(ie.musteriId);return`<tr><td><span class="tag" style="cursor:pointer;color:#378ADD" onclick="openIeDetay(${ie.id})">${ie.no}</span></td><td style="font-size:12px">${m.unvan||m.ad}</td><td style="font-size:12px;color:var(--tx2)">${ie.cihaz}</td><td><span class="badge ${oncB(ie.oncelik)}">${ie.oncelik}</span></td><td><span class="badge ${sBadge(ie.durum)}">${ie.durum}</span></td></tr>`;}).join('')}
</tbody></table></div>
<div class="card"><div class="ch"><span class="ct">Son Satışlar</span><button class="btn btn-sm" onclick="go('satislar')">Tümü →</button></div>
<table><thead><tr><th>Fatura</th><th>Müşteri</th><th>Tip</th><th>Toplam</th><th>Durum</th></tr></thead><tbody>
${DB.satislar.slice(0,6).map(s=>{const m=gM(s.musteriId);const t=sToplam(s);return`<tr><td><span class="tag">${s.no}</span></td><td style="font-size:12px">${m.unvan||m.ad}</td><td><span class="badge ${s.faturaTip==='Faturasız'?'b-gray':'b-blue'}">${s.faturaTip||'Faturalı'}</span></td><td style="font-weight:500">${TL(t.toplam)}</td><td><span class="badge ${satB(s.durum)}">${s.durum}</span></td></tr>`;}).join('')}
</tbody></table></div>
</div></div>`;
}

// ═══════════════════════════════════════════════════════════
//  ÜRÜNLER
// ═══════════════════════════════════════════════════════════
function pgUrunler(){
  const q=P.filter.toLowerCase();
  const katlar=['tumu',...DB.kategoriler.map(k=>k.ad)];
  const filtered=DB.urunler.filter(u=>(!P.filter||(u.ad.toLowerCase().includes(q)||u.kod.toLowerCase().includes(q)))&&(P.uTab==='tumu'||u.kat===P.uTab));
  return`<div class="tb"><span class="tb-t">Ürünler</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openUrunForm(0)">+ Yeni Ürün</button></div></div>
<div class="content">
<div class="tabs">${katlar.map(k=>`<div class="tab ${P.uTab===k?'on':''}" onclick="P.uTab='${k}';render()">${k==='tumu'?'Tümü':k} <span style="font-size:11px;color:var(--tx2)">(${k==='tumu'?DB.urunler.length:DB.urunler.filter(u=>u.kat===k).length})</span></div>`).join('')}</div>
<div style="margin-bottom:1rem"><input id="urun-ara" type="text" placeholder="Ürün adı veya kodu ile ara..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%"></div>
<div class="card"><table>
<thead><tr><th>Ürün Kodu</th><th>Ürün Adı</th><th>Kategori</th><th>Alış Fiyatı</th><th>Satış Fiyatı</th><th>KDV</th><th>Kâr %</th><th>Stok</th><th>Açıklama</th><th>İşlem</th></tr></thead>
<tbody>${filtered.length===0?`<tr><td colspan="10" class="empty">Ürün bulunamadı.</td></tr>`:''}
${filtered.map(u=>{const s=stokOf(u.id);const kar=Math.round(((u.satis-u.alis)/u.alis)*100);return`<tr>
<td><span class="tag">${u.kod}</span></td><td style="font-weight:500">${u.ad}</td>
<td><span class="badge ${katRenk(u.kat)}">${u.kat}</span></td>
<td>${TL(u.alis)}</td><td style="font-weight:500">${TL(u.satis)}</td><td>%${u.kdv}</td>
<td style="color:#639922;font-weight:500">%${kar}</td>
<td style="font-weight:500;${s<=3?'color:#E24B4A':s<=6?'color:#BA7517':''}">${s}</td>
<td style="font-size:12px;color:var(--tx2);max-width:160px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap">${u.aciklama||'—'}</td>
<td style="white-space:nowrap">
<button class="btn btn-sm" onclick="openUrunForm(${u.id})">Düzenle</button>
<button class="btn btn-sm" style="color:#E24B4A;margin-left:4px" onclick="urunSil(${u.id})">Sil</button>
</td>
</tr>`;}).join('')}
</tbody></table></div></div>`;
}

function openUrunForm(id){
  const u=id?gU(id):{id:0,kod:'',ad:'',kat:'Bilgisayar',alis:0,satis:0,kdv:18,aciklama:''};
  showM(`<div class="mo">
<div class="mh"><div><div class="mt">${id?'Ürün Düzenle':'Yeni Ürün Ekle'}</div><div class="ms">${id?u.kod:'Yeni ürün sisteme eklenir'}</div></div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="sdiv">Temel Bilgiler</div>
<div class="fr2">
<div class="fg"><label>Ürün Kodu *</label><input type="text" id="uf-kod" value="${u.kod}" placeholder="URN-XXX"></div>
<div class="fg"><label>Kategori *</label><select id="uf-kat">${katSelect(u.kat)}</select></div>
</div>
<div class="fg"><label>Ürün Adı *</label><input type="text" id="uf-ad" value="${u.ad}" placeholder="Ürün adını girin"></div>
<div class="fg"><label>Açıklama</label><input type="text" id="uf-ac" value="${u.aciklama||''}" placeholder="Kısa teknik açıklama..."></div>
<div class="sdiv">Fiyat &amp; Vergi</div>
<div class="fr3">
<div class="fg"><label>Alış Fiyatı (₺) *</label><input type="number" id="uf-alis" value="${u.alis}" min="0" step="1"></div>
<div class="fg"><label>Satış Fiyatı (₺) *</label><input type="number" id="uf-satis" value="${u.satis}" min="0" step="1"></div>
<div class="fg"><label>KDV Oranı</label><select id="uf-kdv"><option${u.kdv===20?' selected':''} value="20">%20</option><option${u.kdv===18?' selected':''} value="18">%18</option><option${u.kdv===10?' selected':''} value="10">%10</option><option${u.kdv===1?' selected':''} value="1">%1</option><option${u.kdv===0?' selected':''} value="0">%0</option></select></div>
</div>
${id?`<div class="sdiv">Stok</div>
<div class="fr2"><div class="fg"><label>Mevcut Stok Miktarı</label><input type="number" id="uf-stok" value="${stokOf(id)}" min="0"></div>
<div style="display:flex;align-items:flex-end;padding-bottom:.65rem"><div class="al al-bl" style="margin:0;font-size:11px">Stok değişikliği anında uygulanır.</div></div></div>`:''}
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="kaydetUrun(${id})">Kaydet</button></div>
</div>`);
}
function kaydetUrun(id){
  const kod=gv('uf-kod').trim();const ad=gv('uf-ad').trim();
  if(!kod){alert('Ürün kodu zorunludur!');return;}
  if(!ad){alert('Ürün adı zorunludur!');return;}
  const obj={kod,ad,kat:gv('uf-kat'),aciklama:gv('uf-ac'),alis:gvn('uf-alis'),satis:gvn('uf-satis'),kdv:gvn('uf-kdv')};
  if(id){Object.assign(DB.urunler.find(x=>x.id===id),obj);const s=DB.stok.find(x=>x.urunId===id);if(s)s.miktar=gvn('uf-stok');}
  else{obj.id=maxId(DB.urunler);DB.urunler.push(obj);DB.stok.push({urunId:obj.id,miktar:0,min:5,max:50});}
  closeM();render();
}

// ═══════════════════════════════════════════════════════════
//  STOK
// ═══════════════════════════════════════════════════════════
function pgStok(){
  return`<div class="tb"><span class="tb-t">Stok Yönetimi</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openStokForm()">+ Stok Girişi</button></div></div>
<div class="content"><div class="card"><table>
<thead><tr><th>Ürün</th><th>Mevcut</th><th>Min</th><th>Max</th><th>Doluluk</th><th>Durum</th></tr></thead>
<tbody>${DB.stok.map(s=>{const u=DB.urunler.find(x=>x.id===s.urunId);const pct=Math.min(100,Math.round((s.miktar/s.max)*100));
const fc=s.miktar<=s.min?'#E24B4A':s.miktar<=s.min*1.5?'#BA7517':'#378ADD';
const bc=s.miktar<=s.min?'b-red':s.miktar<=s.min*1.5?'b-amber':'b-green';
const lbl=s.miktar<=0?'Tükendi':s.miktar<=s.min?'Kritik':s.miktar<=s.min*1.5?'Az':'Normal';
return`<tr><td style="font-weight:500">${u?.ad||'?'}</td><td style="font-size:16px;font-weight:500">${s.miktar}</td>
<td style="color:var(--tx2)">${s.min}</td><td style="color:var(--tx2)">${s.max}</td>
<td><div style="display:flex;align-items:center;gap:8px"><div class="gb" style="width:90px"><div class="gf" style="width:${pct}%;background:${fc}"></div></div><span style="font-size:12px">%${pct}</span></div></td>
<td><span class="badge ${bc}">${lbl}</span></td></tr>`;}).join('')}</tbody></table></div></div>`;
}
function openStokForm(){
  showM(`<div class="mo mo-lg">
<div class="mh"><div><div class="mt">Stok ve Ürün İşlemleri</div><div class="ms">Mevcut ürüne stok girin veya yeni ürün ekleyin</div></div><button class="btn btn-sm" onclick="closeM()">x</button></div>
<div class="fg">
  <label>İşlem Türü</label>
  <div class="ftog" style="margin-top:4px">
    <button class="fopt fa" id="sg-bt-giris" onclick="sgTip('giris')">Mevcut Ürüne Stok Girişi</button>
    <button class="fopt" id="sg-bt-yeni" onclick="sgTip('yeni')">Yeni Ürün Ekle ve Stok Gir</button>
  </div>
</div>
<div id="sg-giris">
  <div class="fg"><label>Ürün</label><select id="sg-u">${DB.urunler.map(u=>`<option value="${u.id}">${u.ad} — Stok: ${stokOf(u.id)}</option>`).join('')}</select></div>
  <div class="fr2"><div class="fg"><label>Giriş Miktarı</label><input type="number" id="sg-m" min="1" value="1"></div><div class="fg"><label>Açıklama</label><input type="text" id="sg-a" placeholder="Tedarikçi, sipariş no..."></div></div>
</div>
<div id="sg-yeni" style="display:none">
  <div class="sdiv">Yeni Ürün Bilgileri</div>
  <div class="fr2"><div class="fg"><label>Ürün Kodu *</label><input type="text" id="nuf-kod" placeholder="URN-XXX"></div><div class="fg"><label>Kategori *</label><select id="nuf-kat">${katSelect()}</select></div></div>
  <div class="fg"><label>Ürün Adı *</label><input type="text" id="nuf-ad" placeholder="Ürün adını girin"></div>
  <div class="fg"><label>Açıklama</label><input type="text" id="nuf-ac" placeholder="Kısa teknik açıklama..."></div>
  <div class="fr3"><div class="fg"><label>Alış Fiyatı (TL)</label><input type="number" id="nuf-alis" value="0" min="0" step="1"></div><div class="fg"><label>Satış Fiyatı (TL)</label><input type="number" id="nuf-satis" value="0" min="0" step="1"></div><div class="fg"><label>KDV</label><select id="nuf-kdv"><option value="20">%20</option><option value="18">%18</option><option value="10">%10</option><option value="1">%1</option><option value="0">%0</option></select></div></div>
  <div class="sdiv">Stok Bilgileri</div>
  <div class="fr3"><div class="fg"><label>Başlangıç Stok</label><input type="number" id="nuf-stok" value="0" min="0" step="1"></div><div class="fg"><label>Min Stok Uyarısı</label><input type="number" id="nuf-min" value="5" min="0"></div><div class="fg"><label>Maks Stok</label><input type="number" id="nuf-max" value="50" min="1"></div></div>
</div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" id="sg-ok" onclick="stokIslem()">Stok Girişi Yap</button></div>
</div>`);
}
let _sgTip='giris';
function sgTip(t){
  _sgTip=t;
  document.getElementById('sg-giris').style.display=t==='giris'?'':'none';
  document.getElementById('sg-yeni').style.display=t==='yeni'?'':'none';
  document.getElementById('sg-bt-giris').classList.toggle('fa',t==='giris');
  document.getElementById('sg-bt-yeni').classList.toggle('fa',t==='yeni');
  const b=document.getElementById('sg-ok');if(b)b.textContent=t==='giris'?'Stok Girişi Yap':'Ürün Ekle ve Stok Gir';
}
function stokGiris(){stokIslem();}
function stokIslem(){
  if(_sgTip==='giris'){
    const m=gvn('sg-m');if(m<=0){alert('Miktar girin!');return;}
    const s=DB.stok.find(x=>x.urunId===+gv('sg-u'));if(s)s.miktar+=m;
  } else {
    const kod=gv('nuf-kod').trim();const ad=gv('nuf-ad').trim();
    if(!kod){alert('Ürün kodu zorunludur!');return;}
    if(!ad){alert('Ürün adı zorunludur!');return;}
    if(DB.urunler.find(x=>x.kod===kod)){alert('Bu ürün kodu zaten mevcut!');return;}
    const nid=maxId(DB.urunler);
    DB.urunler.push({id:nid,kod,ad,kat:gv('nuf-kat'),aciklama:gv('nuf-ac'),alis:gvn('nuf-alis'),satis:gvn('nuf-satis'),kdv:gvn('nuf-kdv')});
    DB.stok.push({urunId:nid,miktar:gvn('nuf-stok'),min:gvn('nuf-min')||5,max:gvn('nuf-max')||50});
  }
  closeM();render();
}
function pgSatislar(){
  const sm={tumu:null,beklemede:'Beklemede',tamamlandi:'Tamamlandı',iptal:'İptal'};const sv=sm[P.sTab];
  const q=P.filter.toLowerCase();
  const list=DB.satislar.filter(s=>{const m=gM(s.musteriId);return(s.no+(m.unvan||m.ad)).toLowerCase().includes(q)&&(!sv||s.durum===sv);});
  const cnt={tumu:DB.satislar.length,beklemede:DB.satislar.filter(x=>x.durum==='Beklemede').length,tamamlandi:DB.satislar.filter(x=>x.durum==='Tamamlandı').length,iptal:DB.satislar.filter(x=>x.durum==='İptal').length};
  const ciro=DB.satislar.filter(x=>x.durum==='Tamamlandı').reduce((a,s)=>a+sToplam(s).toplam,0);
  return`<div class="tb"><span class="tb-t">Satışlar</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openSatisForm()">+ Yeni Satış</button></div></div>
<div class="content">
<div class="sg" style="grid-template-columns:repeat(3,1fr)">
<div class="sc"><div class="sc-l">Toplam Ciro</div><div class="sc-v" style="color:#639922;font-size:18px">${TL(ciro)}</div></div>
<div class="sc"><div class="sc-l">Tamamlanan</div><div class="sc-v" style="font-size:18px">${cnt.tamamlandi}</div></div>
<div class="sc"><div class="sc-l">Bekleyen</div><div class="sc-v" style="color:#BA7517;font-size:18px">${cnt.beklemede}</div></div>
</div>
<div class="tabs">${[{k:'tumu',l:'Tümü'},{k:'beklemede',l:'Beklemede'},{k:'tamamlandi',l:'Tamamlandı'},{k:'iptal',l:'İptal'}].map(t=>`<div class="tab ${P.sTab===t.k?'on':''}" onclick="P.sTab='${t.k}';render()">${t.l} <span style="font-size:11px;color:var(--tx2)">(${cnt[t.k]})</span></div>`).join('')}</div>
<div style="margin-bottom:1rem"><input id="satis-ara" type="text" placeholder="Fatura no veya müşteri ara..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%"></div>
<div class="card"><table>
<thead><tr><th>Fatura No</th><th>Tarih</th><th>Müşteri</th><th>Fatura Tipi</th><th>Ürünler</th><th>Ara Toplam</th><th>KDV</th><th>Toplam</th><th>Ödeme</th><th>Durum</th><th>İşlem</th></tr></thead>
<tbody>${list.map(s=>{const m=gM(s.musteriId);const t=sToplam(s);
return`<tr>
<td><span class="tag">${s.no}</span></td><td style="font-size:12px">${s.tarih}</td>
<td style="font-size:12px;font-weight:500">${m.unvan||m.ad}</td>
<td><span class="badge ${s.faturaTip==='Faturasız'?'b-gray':'b-blue'}">${s.faturaTip||'Faturalı'}</span></td>
<td style="font-size:12px">${s.kalemler.map(k=>{const u=gU(k.urunId);const snK=k.seriNo?DB.seriNo.find(x=>x.sn.toUpperCase()===k.seriNo.toUpperCase()):null;
return`<div style="white-space:nowrap">${u.ad?.slice(0,14)||'?'} ×${k.miktar}${k.seriNo?` <span class="${snK?'sn-inline':'tag'}" style="font-size:10px" ${snK?`onclick="openSnDetay(${snK.id})"`:''} >${k.seriNo.slice(-8)}</span>`:''}${dBadge(k.urunDurum||'Sıfır')}</div>`;}).join('')}</td>
<td>${TL(t.ara)}</td><td style="color:var(--tx2)">${TL(t.kdv)}</td><td style="font-weight:500">${TL(t.toplam)}</td>
<td><span class="badge b-teal">${s.odeme}</span></td><td><span class="badge ${satB(s.durum)}">${s.durum}</span></td>
<td style="white-space:nowrap">
<button class="btn btn-sm" onclick="openSatisDetay(${s.id})">Detay</button>
<button class="btn btn-sm" style="color:#E24B4A;margin-left:4px" onclick="satisSil(${s.id})">Sil</button>
</td>
</tr>`;}).join('')}
</tbody></table></div></div>`;
}

// ─── SATIŞ FORMU kalem yönetimi ─────────────────────────────────────
// ÇÖZÜM: Fiyat/adet inputları hiçbir state güncellemesi yapmaz,
// sadece DOM'daki toplamı günceller. State yalnızca kaydetme anında okunur.

function yK(){return{urunId:'',miktar:1,birimFiyat:0,kdv:18,seriNo:'',garantiAy:-1,urunDurum:'Sıfır'};}

// DOM'dan state'e okur (yalnızca rebuild öncesi çağrılır)
function syncDOM(){
  KLEMLER.forEach((k,i)=>{
    const a=document.getElementById('ka'+i);if(a)k.miktar=Math.max(1,+a.value||1);
    const f=document.getElementById('kf'+i);if(f)k.birimFiyat=+f.value||0;
    const sn=document.getElementById('ksn'+i);if(sn)k.seriNo=sn.value;
    const g=document.getElementById('kg'+i);if(g)k.garantiAy=+g.value;
  });
}

// Toplam + satır ara toplam güncellemesi — input'a DOKUNMAZ
function liveTotal(){
  let ara=0,kdvSum=0;
  KLEMLER.forEach((k,i)=>{
    const aEl=document.getElementById('ka'+i);
    const fEl=document.getElementById('kf'+i);
    const adet=aEl?Math.max(1,+aEl.value||1):+k.miktar||1;
    const fiyat=fEl?(+fEl.value||0):(+k.birimFiyat||0);
    const kdvR=FT==='Faturasız'?0:(+k.kdv||18);  // Faturasız → KDV yok
    // Satır ara toplamı güncelle
    const sub=document.getElementById('ks'+i);
    if(sub)sub.textContent=TL(adet*fiyat);
    ara+=adet*fiyat;
    kdvSum+=adet*fiyat*kdvR/100;
  });
  const el=document.getElementById('s-tot');
  if(el)el.innerHTML=FT==='Faturasız'
    ?`<div class="tbox"><div style="font-size:13px;color:var(--tx2)"><span class="badge b-gray" style="margin-right:6px">Faturasız — KDV Yok</span>Ara toplam: <strong>${TL(ara)}</strong></div><div style="font-size:16px;font-weight:500">Toplam: ${TL(ara)}</div></div>`
    :`<div class="tbox"><div style="font-size:13px;color:var(--tx2)">Ara: <strong>${TL(ara)}</strong>&nbsp;+&nbsp;KDV: <strong>${TL(kdvSum)}</strong></div><div style="font-size:16px;font-weight:500">Toplam: ${TL(ara+kdvSum)}</div></div>`;
}

// Ürün değişince: önce DOM'u state'e yaz, sonra rebuild et
function klUrunSec(i){
  syncDOM();
  const sel=document.getElementById('ku'+i);if(!sel)return;
  KLEMLER[i].urunId=sel.value;
  const u=gU(sel.value);
  if(u.id){KLEMLER[i].birimFiyat=u.satis||0;KLEMLER[i].kdv=u.kdv||18;}
  else KLEMLER[i].birimFiyat=0;
  buildKL();
}
// Durum değişince: sync + rebuild
function klDurum(i,d){syncDOM();KLEMLER[i].urunDurum=d;buildKL();}
// Garanti: sadece state güncelle (select zaten doğru değeri tutar)
function klGar(i){const g=document.getElementById('kg'+i);if(g)KLEMLER[i].garantiAy=+g.value;}
// Kalem ekle/sil
function klEkle(){syncDOM();KLEMLER.push(yK());buildKL();}
function klSil(i){syncDOM();if(KLEMLER.length===1)return;KLEMLER.splice(i,1);buildKL();}

// Seri no arama (kalem içi) — input'a dokunmaz
function klSnSearch(i,val){
  const q=val.trim().toUpperCase();
  KLEMLER[i].seriNo=val;
  const dd=document.getElementById('ksdd'+i);if(!dd)return;
  if(q.length<2){dd.style.display='none';return;}
  const hits=DB.seriNo.filter(s=>s.sn.toUpperCase().includes(q));
  if(!hits.length){dd.style.display='none';return;}
  dd.innerHTML=hits.map(s=>{const u=gU(s.urunId);const m=gM(s.musteriId);
    return`<div class="sn-ddi" onmousedown="klSnPick(${i},'${s.sn}')"><span style="font-family:var(--fm);color:#378ADD">${s.sn}</span><span style="color:var(--tx2)">${u.ad||''} — ${m.unvan||m.ad}</span></div>`;}).join('');
  dd.style.display='block';
}
function klSnPick(i,sn){
  KLEMLER[i].seriNo=sn;
  const e=document.getElementById('ksn'+i);if(e)e.value=sn;
  const d=document.getElementById('ksdd'+i);if(d)d.style.display='none';
}

// Kalem listesi HTML inşa et (sadece ürün değişimi/ekleme/silmede çağrılır)
function buildKL(){
  const el=document.getElementById('kl');if(!el)return;
  const gO=[{v:-1,l:'Garanti Yok'},{v:6,l:'6 Ay'},{v:12,l:'1 Yıl'},{v:24,l:'2 Yıl'}];
  el.innerHTML=KLEMLER.map((k,i)=>{
    const stk=k.urunId?stokOf(k.urunId):null;
    const sat=(+k.miktar||1)*(+k.birimFiyat||0);
    return`<div class="kk">
<button class="kk-sil" onclick="klSil(${i})" title="Kalemi sil">✕</button>
<div class="kk-head">
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px">Ürün${stk!==null?` <span style="color:${stk<=3?'#E24B4A':'var(--tx2)'}">(Stok: ${stk})</span>`:''}</label>
    <select id="ku${i}" onchange="klUrunSec(${i})">
      <option value="">— Ürün Seçin —</option>
      ${DB.urunler.map(u=>`<option value="${u.id}"${+u.id===+k.urunId?' selected':''}>${u.ad}</option>`).join('')}
    </select>
  </div>
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px">Adet</label>
    <input type="number" id="ka${i}" min="1" step="1" value="${k.miktar}" oninput="liveTotal()">
  </div>
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px">Birim Fiyat (₺)</label>
    <input type="number" id="kf${i}" min="0" step="1" value="${k.birimFiyat}" oninput="liveTotal()">
  </div>
  <div style="padding-top:20px;font-size:13px;font-weight:500;color:#378ADD;white-space:nowrap" id="ks${i}">${TL(sat)}</div>
</div>
<div class="kk-extra">
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px;font-weight:500">Seri No <span style="font-weight:400;color:var(--tx3)">(opsiyonel)</span></label>
    <div class="sn-wrap">
      <input type="text" id="ksn${i}" value="${k.seriNo||''}" placeholder="SN-XXX-YYYY" autocomplete="off" spellcheck="false" style="font-family:var(--fm)"
        oninput="klSnSearch(${i},this.value)"
        onblur="setTimeout(()=>{const d=document.getElementById('ksdd${i}');if(d)d.style.display='none';},200)">
      <div id="ksdd${i}" class="sn-dd"></div>
    </div>
    ${k.seriNo?.trim()?`<div style="font-size:10px;color:#639922;margin-top:2px">✓ Kaydedilecek</div>`:''}
  </div>
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px;font-weight:500">Garanti Süresi</label>
    <select id="kg${i}" onchange="klGar(${i})">
      ${gO.map(o=>`<option value="${o.v}"${+o.v===+k.garantiAy?' selected':''}>${o.l}</option>`).join('')}
    </select>
  </div>
  <div>
    <label style="font-size:11px;color:var(--tx2);display:block;margin-bottom:3px;font-weight:500">Ürün Durumu</label>
    <div class="dtog">
      <button class="dopt ${k.urunDurum==='Sıfır'?'ds':''}" onclick="klDurum(${i},'Sıfır')">Sıfır</button>
      <button class="dopt ${k.urunDurum==='İkinci El'?'di':''}" onclick="klDurum(${i},'İkinci El')">İkinci El</button>
    </div>
  </div>
</div></div>`;
  }).join('');
  liveTotal();
}

function setFT(val){
  FT=val;
  document.querySelectorAll('.fopt').forEach(b=>b.classList.toggle('fa',b.dataset.v===val));
  // Faturasız seçilince KDV satırlarını gizle, Faturalı'da göster
  const kdvRows=document.querySelectorAll('.kdv-row');
  kdvRows.forEach(el=>el.style.display=val==='Faturasız'?'none':'');
  liveTotal();
}

function openSatisForm(){
  KLEMLER=[yK()];FT='Faturalı';
  showM(`<div class="mo mo-lg">
<div class="mh"><div><div class="mt">Yeni Satış</div><div class="ms">Her kalem için seri no, garanti ve ürün durumu ayrı girilebilir</div></div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="fr2">
<div class="fg"><label>Müşteri *</label><select id="sm-m" onchange="smMInfo()">${DB.musteriler.map(m=>`<option value="${m.id}">${m.unvan||m.ad}</option>`).join('')}</select></div>
<div class="fg"><label>Satış Tarihi *</label><input type="date" id="sm-t" value="${TODAY}"></div>
</div>
<div id="sm-mi"></div>
<div class="fg">
<label>Fatura Tipi *</label>
<div class="ftog">
<button class="fopt fa" data-v="Faturalı" onclick="setFT('Faturalı')">🧾 Faturalı</button>
<button class="fopt" data-v="Faturasız" onclick="setFT('Faturasız')">📋 Faturasız</button>
</div>
</div>
<div class="sdiv">Ürün Kalemleri</div>
<div id="kl"></div>
<button class="btn btn-sm" onclick="klEkle()" style="margin-top:4px">+ Kalem Ekle</button>
<div id="s-tot" style="margin-top:10px"></div>
<div class="fr2" style="margin-top:.75rem">
<div class="fg"><label>Ödeme Yöntemi</label><select id="sm-o"><option>Nakit</option><option>Kredi Kartı</option><option>Havale</option><option>Çek</option><option>Senet</option></select></div>
<div class="fg"><label>Durum</label><select id="sm-d"><option>Tamamlandı</option><option>Beklemede</option></select></div>
</div>
<div class="fg"><label>Notlar</label><input type="text" id="sm-n" placeholder="Opsiyonel..."></div>
<div class="al al-bl" style="margin-top:.5rem">Seri numarası girilen kalemler tamamlandığında Seri No Takibine otomatik eklenir.</div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="satisKaydet()">Kaydet</button></div>
</div>`);
  buildKL();smMInfo();
}

function smMInfo(){
  const m=gM(+gv('sm-m'));const el=document.getElementById('sm-mi');if(!el)return;
  if(m.vergiNo||m.adres)el.innerHTML=`<div class="al al-bl" style="margin-bottom:.65rem;font-size:12px">${m.unvan?`<strong>${m.unvan}</strong> · `:''}${m.adres||''}${m.vergiNo?' · VN: '+m.vergiNo:''}</div>`;
  else el.innerHTML='';
}

function satisKaydet(){
  syncDOM();// DOM'daki son değerleri state'e yaz
  const valid=KLEMLER.filter(k=>k.urunId&&(+k.miktar||0)>0);
  if(!valid.length){alert('En az bir ürün seçin!');return;}
  const mId=+gv('sm-m');const tarih=gv('sm-t');const durum=gv('sm-d');
  for(const k of valid){const s=DB.stok.find(x=>x.urunId===+k.urunId);if(s&&s.miktar<(+k.miktar)){alert(gU(k.urunId).ad+' — stok yetersiz! (Mevcut: '+s.miktar+')');return;}}
  for(const k of valid){if(k.seriNo?.trim()){const e=DB.seriNo.find(s=>s.sn.toUpperCase()===k.seriNo.trim().toUpperCase());if(e){alert('Seri no zaten kayıtlı: '+k.seriNo);return;}}}
  const nid=maxId(DB.satislar);
  const ym=tarih.slice(0,7).replace('-','');
  const no='STX-'+ym+'-'+String(nid).padStart(3,'0');
  const kopya=valid.map(k=>({...k,miktar:+k.miktar,birimFiyat:+k.birimFiyat,kdv:FT==='Faturasız'?0:+k.kdv,garantiAy:+k.garantiAy}));
  DB.satislar.unshift({id:nid,no,musteriId:mId,tarih,faturaTip:FT,kalemler:kopya,durum,odeme:gv('sm-o'),notlar:gv('sm-n')});
  if(durum==='Tamamlandı'){
    kopya.forEach(k=>{
      const s=DB.stok.find(x=>x.urunId===+k.urunId);if(s)s.miktar-=(+k.miktar||0);
      if(k.seriNo?.trim()){DB.seriNo.push({id:maxId(DB.seriNo),sn:k.seriNo.trim().toUpperCase(),urunId:+k.urunId,musteriId:mId,satTarih:tarih,fatura:no,satisId:nid,garantiAy:+k.garantiAy,urunDurum:k.urunDurum||'Sıfır'});}
    });
  }
  closeM();render();
}

function openSatisDetay(id){
  const s=DB.satislar.find(x=>x.id===+id);if(!s)return;
  const m=gM(s.musteriId);const t=sToplam(s);
  showM(`<div class="mo mo-lg"><div class="mh"><div><div class="mt">${s.no}</div><div class="ms">${s.tarih} · ${m.unvan||m.ad} · <span class="badge ${s.faturaTip==='Faturasız'?'b-gray':'b-blue'}">${s.faturaTip||'Faturalı'}</span></div></div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
${m.vergiNo?`<div class="al al-bl" style="font-size:12px">${m.unvan?`<strong>${m.unvan}</strong> · `:''}${m.ad} · ${m.gsm}${m.vergiNo?' · VN: '+m.vergiNo+' ('+m.vergiDairesi+')':''}</div>`:''}
<table style="margin-bottom:1rem"><thead><tr><th>Ürün</th><th>Seri No</th><th>Durum</th><th>Garanti</th><th style="text-align:right">Adet</th><th style="text-align:right">Birim</th><th style="text-align:right">Toplam</th></tr></thead><tbody>
${s.kalemler.map(k=>{const u=gU(k.urunId);const sat=(+k.miktar||0)*(+k.birimFiyat||0);const kdvTL=sat*(+k.kdv||0)/100;const snK=k.seriNo?DB.seriNo.find(x=>x.sn.toUpperCase()===k.seriNo.toUpperCase()):null;
return`<tr><td style="font-weight:500">${u.ad||'?'}</td><td>${k.seriNo?`<span class="${snK?'sn-inline':'tag'}" ${snK?`onclick="closeM();setTimeout(()=>openSnDetay(${snK.id}),80)" style="cursor:pointer"`:''} >${k.seriNo}</span>`:'—'}</td><td>${dBadge(k.urunDurum||'Sıfır')}</td><td style="font-size:12px">${gLbl(+k.garantiAy)}</td><td style="text-align:right">${k.miktar}</td><td style="text-align:right">${TL(k.birimFiyat)}</td><td style="text-align:right;font-weight:500">${TL(sat+kdvTL)}</td></tr>`;}).join('')}
</tbody></table>
<div style="background:var(--bg2);border-radius:var(--r1);padding:12px 14px;margin-bottom:1rem">
<div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px"><span style="color:var(--tx2)">Ara Toplam</span><span>${TL(t.ara)}</span></div>
<div style="display:flex;justify-content:space-between;font-size:13px;margin-bottom:4px"><span style="color:var(--tx2)">KDV</span><span>${TL(t.kdv)}</span></div>
<div style="display:flex;justify-content:space-between;font-size:16px;font-weight:500;padding-top:8px;border-top:.5px solid var(--bd3)"><span>Genel Toplam</span><span style="color:#639922">${TL(t.toplam)}</span></div>
</div>
<div style="display:flex;justify-content:space-between;align-items:center"><span class="badge b-teal">${s.odeme}</span><span class="badge ${satB(s.durum)}">${s.durum}</span></div>
<div class="mf"><button class="btn" onclick="closeM()">Kapat</button></div></div>`);
}

// ═══════════════════════════════════════════════════════════
//  SERİ NO TAKİBİ
// ═══════════════════════════════════════════════════════════
// ÇÖZÜM: input id="sn-ara" — render() focus koruma ile çalışır
function pgSerino(){
  const q=P.filter.toLowerCase();
  const list=DB.seriNo.filter(s=>(s.sn+(gU(s.urunId).ad||'')+(gM(s.musteriId).ad||'')+(gM(s.musteriId).unvan||'')).toLowerCase().includes(q));
  return`<div class="tb"><span class="tb-t">Seri No Takibi</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openSnForm()">+ Manuel Kaydet</button></div></div>
<div class="content">
<div class="sg" style="grid-template-columns:repeat(4,1fr)">
<div class="sc"><div class="sc-l">Toplam Kayıt</div><div class="sc-v" style="color:#378ADD">${DB.seriNo.length}</div></div>
<div class="sc"><div class="sc-l">Sıfır Ürün</div><div class="sc-v">${DB.seriNo.filter(s=>s.urunDurum==='Sıfır').length}</div></div>
<div class="sc"><div class="sc-l">İkinci El</div><div class="sc-v" style="color:#993C1D">${DB.seriNo.filter(s=>s.urunDurum==='İkinci El').length}</div></div>
<div class="sc"><div class="sc-l">Garantide</div><div class="sc-v" style="color:#639922">${DB.seriNo.filter(s=>gHes(s).aktif).length}</div></div>
</div>
<div style="margin-bottom:1rem">
  <input id="sn-ara" type="text" placeholder="Seri numarası, ürün adı veya müşteri adı ile arayın..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%">
</div>
<div class="card"><table>
<thead><tr><th>Seri Numarası</th><th>Durum</th><th>Ürün</th><th>Müşteri</th><th>Satış Tarihi</th><th>Fatura</th><th>Garanti</th><th>Bitiş</th><th>Garanti Durumu</th><th>Teknik Servis</th><th>İşlem</th></tr></thead>
<tbody>${list.length===0?`<tr><td colspan="11" class="empty">Kayıt bulunamadı.</td></tr>`:''}
${list.map(s=>{const u=gU(s.urunId);const m=gM(s.musteriId);const g=gHes(s);
const isler=DB.servis.filter(ie=>ie.seriId===s.id);
const fc=g.ay===-1?'var(--tx2)':!g.aktif?'#E24B4A':g.kritik?'#BA7517':'#639922';
return`<tr>
<td><span class="sn-inline" onclick="openSnDetay(${s.id})">${s.sn}</span></td>
<td>${dBadge(s.urunDurum||'Sıfır')}</td>
<td style="font-size:12px">${u.ad||'—'}</td>
<td style="font-size:12px;font-weight:500">${m.unvan||m.ad||'—'}</td>
<td style="font-size:12px">${s.satTarih}</td>
<td><span class="tag">${s.fatura}</span></td>
<td style="text-align:center;font-size:12px">${gLbl(s.garantiAy)}</td>
<td style="font-size:12px;color:${fc};font-weight:500">${g.bit?g.bit.toISOString().slice(0,10):'—'}</td>
<td>${gBadge(g)}${g.ay>0?`<div class="gb" style="width:70px;margin-top:4px"><div class="gf" style="width:${100-g.pct}%;background:${fc}"></div></div>`:''}</td>
<td>${isler.length?`<span style="cursor:pointer;color:#378ADD;font-weight:500" onclick="openSnDetay(${s.id})">${isler.length} kayıt</span>`:'<span style="color:var(--tx2)">—</span>'}</td>
<td><button class="btn btn-sm" onclick="openSnDetay(${s.id})">Detay</button></td>
</tr>`;}).join('')}
</tbody></table></div></div>`;
}

function openSnForm(){
  showM(`<div class="mo"><div class="mh"><span class="mt">Manuel Seri No Kaydet</span><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="fr2">
<div class="fg"><label>Ürün</label><select id="snf-u">${DB.urunler.map(u=>`<option value="${u.id}">${u.ad}</option>`).join('')}</select></div>
<div class="fg"><label>Müşteri</label><select id="snf-m">${DB.musteriler.map(m=>`<option value="${m.id}">${m.unvan||m.ad}</option>`).join('')}</select></div>
</div>
<div class="fg"><label>Seri Numarası *</label><input type="text" id="snf-sn" placeholder="SN-XXX-YYYY-NNNN" autocomplete="off" spellcheck="false" style="font-family:var(--fm)"></div>
<div class="fr3">
<div class="fg"><label>Satış Tarihi</label><input type="date" id="snf-tarih" value="${TODAY}"></div>
<div class="fg"><label>Fatura No</label><input type="text" id="snf-f" placeholder="STX-XXXX"></div>
<div class="fg"><label>Ürün Durumu</label><select id="snf-d"><option>Sıfır</option><option>İkinci El</option></select></div>
</div>
<div class="fg"><label>Garanti Süresi</label><select id="snf-g"><option value="-1">Garanti Yok</option><option value="6">6 Ay</option><option value="12">1 Yıl</option><option value="24">2 Yıl</option></select></div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="snKaydet()">Kaydet</button></div>
</div>`);
}
function snKaydet(){
  const sn=gv('snf-sn').trim().toUpperCase();
  if(!sn){alert('Seri numarası zorunludur!');return;}
  if(DB.seriNo.find(x=>x.sn===sn)){alert('Bu seri numarası zaten kayıtlı!');return;}
  DB.seriNo.push({id:maxId(DB.seriNo),sn,urunId:+gv('snf-u'),musteriId:+gv('snf-m'),satTarih:gv('snf-tarih'),fatura:gv('snf-f')||'—',satisId:null,garantiAy:+gv('snf-g'),urunDurum:gv('snf-d')});
  closeM();render();
}

function openSnDetay(id){
  const sn=DB.seriNo.find(x=>x.id===+id);if(!sn)return;
  const u=gU(sn.urunId);const m=gM(sn.musteriId);const g=gHes(sn);
  const isler=DB.servis.filter(ie=>ie.seriId===+id).sort((a,b)=>new Date(b.tarih)-new Date(a.tarih));
  const fc=g.ay===-1?'var(--tx2)':!g.aktif?'#E24B4A':g.kritik?'#BA7517':'#639922';
  showM(`<div class="mo mo-lg"><div class="mh"><span class="mt">Seri No Detayı</span><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div style="font-family:var(--fm);font-size:15px;font-weight:500;color:#378ADD;padding:8px 12px;background:#E6F1FB;border-radius:var(--r1);display:inline-block;margin-bottom:.75rem">${sn.sn}</div>
<div style="display:flex;gap:6px;flex-wrap:wrap;margin-bottom:.75rem">${dBadge(sn.urunDurum||'Sıfır')} ${gBadge(g)}<span class="tag">Fatura: ${sn.fatura}</span></div>
<div class="ig">
<div class="ic"><div class="ic-l">Ürün</div><div class="ic-v">${u.ad||'—'}</div></div>
<div class="ic"><div class="ic-l">Kategori</div><div class="ic-v"><span class="badge b-blue">${u.kat||'—'}</span></div></div>
<div class="ic"><div class="ic-l">Müşteri</div><div class="ic-v">${m.unvan||m.ad||'—'}</div></div>
<div class="ic"><div class="ic-l">İletişim</div><div class="ic-v" style="font-weight:400">${m.gsm||''}</div></div>
<div class="ic"><div class="ic-l">Satış Tarihi</div><div class="ic-v">${sn.satTarih}</div></div>
<div class="ic"><div class="ic-l">Garanti / Bitiş</div><div class="ic-v" style="color:${fc}">${gLbl(sn.garantiAy)}${g.bit?' — '+g.bit.toISOString().slice(0,10):''}</div></div>
</div>
${g.ay>0?`<div style="background:var(--bg2);border-radius:var(--r1);padding:12px;margin-bottom:1rem">
<div style="display:flex;justify-content:space-between;margin-bottom:6px">${gBadge(g)}<span style="font-weight:500;color:${fc}">${gKalan(g)}</span></div>
<div class="gb" style="height:10px"><div class="gf" style="width:${100-g.pct}%;background:${fc}"></div></div>
<div style="display:flex;justify-content:space-between;font-size:10px;color:var(--tx2);margin-top:4px"><span>${sn.satTarih}</span><span>Bugün</span><span>${g.bit?g.bit.toISOString().slice(0,10):''}</span></div>
</div>`:''}
<div style="font-size:13px;font-weight:500;margin-bottom:.5rem">Teknik Servis Geçmişi <span style="font-weight:400;color:var(--tx2)">(${isler.length} kayıt)</span></div>
${isler.length===0?'<div class="empty" style="padding:1rem">Servis kaydı bulunmuyor.</div>':''}
<div>${isler.map(ie=>{const tek=gTek(ie.teknisyenId);const dc={Tamamlandı:'#639922','Devam Ediyor':'#378ADD',Beklemede:'#BA7517'}[ie.durum]||'#888';return`<div class="tli">
<div class="tld" style="background:${dc}"></div>
<div style="flex:1">
<div style="display:flex;justify-content:space-between;align-items:flex-start">
<div><span style="font-weight:500">${ie.ariza}</span> <span class="badge ${sBadge(ie.durum)}" style="margin-left:4px">${ie.durum}</span> <span class="tag" style="margin-left:4px">${ie.no}</span></div>
<span style="font-size:11px;color:var(--tx2);white-space:nowrap">${ie.tarih}${ie.bitisTarih?' → '+ie.bitisTarih:''}</span>
</div>
<div style="font-size:12px;color:var(--tx2);margin-top:3px">Teknisyen: <strong>${tek.ad}</strong> · Ücret: <strong style="color:#378ADD">${TL(ie.ucret)}</strong></div>
${ie.parcalar?.length?`<div style="margin-top:4px;display:flex;flex-wrap:wrap;gap:4px">${ie.parcalar.map(p=>`<div class="ptag" style="cursor:default">${p}</div>`).join('')}</div>`:''}
${ie.notlar?`<div style="margin-top:4px;font-size:12px;background:var(--bg2);padding:6px 8px;border-radius:4px;border-left:2px solid #378ADD">${ie.notlar}</div>`:''}
</div></div>`;}).join('')}</div>
<div class="mf"><button class="btn" onclick="closeM()">Kapat</button><button class="btn btn-primary" onclick="closeM();setTimeout(openIeForm,80)">+ Servis Kaydı Ekle</button></div>
</div>`);
}

// ═══════════════════════════════════════════════════════════
//  GARANTİ
// ═══════════════════════════════════════════════════════════
function pgGaranti(){
  const tabs=[{k:'hepsi',l:'Tümü'},{k:'garantide',l:'Garantide'},{k:'kritik',l:'Kritik (≤30g)'},{k:'bitmis',l:'Sona Erdi'},{k:'garantisiz',l:'Garantisiz'}];
  const list=DB.seriNo.filter(s=>{const g=gHes(s);
    if(P.garTab==='garantide')return g.aktif&&!g.kritik;
    if(P.garTab==='kritik')return g.aktif&&g.kritik;
    if(P.garTab==='bitmis')return !g.aktif&&g.ay!==-1;
    if(P.garTab==='garantisiz')return g.ay===-1;
    return true;
  });
  const cnt={hepsi:DB.seriNo.length,garantide:DB.seriNo.filter(s=>{const g=gHes(s);return g.aktif&&!g.kritik;}).length,kritik:DB.seriNo.filter(s=>{const g=gHes(s);return g.aktif&&g.kritik;}).length,bitmis:DB.seriNo.filter(s=>{const g=gHes(s);return !g.aktif&&g.ay!==-1;}).length,garantisiz:DB.seriNo.filter(s=>gHes(s).ay===-1).length};
  return`<div class="tb"><span class="tb-t">Garanti Sorgulama</span></div>
<div class="content">
<div class="tabs">${tabs.map(t=>`<div class="tab ${P.garTab===t.k?'on':''}" onclick="P.garTab='${t.k}';render()">${t.l} <span style="font-size:11px;color:var(--tx2)">(${cnt[t.k]})</span></div>`).join('')}</div>
<div class="card"><table>
<thead><tr><th>Seri No</th><th>Ür. Durumu</th><th>Ürün</th><th>Müşteri</th><th>Satış</th><th>Garanti</th><th>Bitiş</th><th>Kalan</th><th>Garanti Durumu</th><th>İşlem</th></tr></thead>
<tbody>${list.map(s=>{const u=gU(s.urunId);const m=gM(s.musteriId);const g=gHes(s);
const fc=g.ay===-1?'var(--tx2)':!g.aktif?'#E24B4A':g.kritik?'#BA7517':'#639922';
return`<tr>
<td><span class="sn-inline" onclick="openSnDetay(${s.id})">${s.sn}</span></td>
<td>${dBadge(s.urunDurum||'Sıfır')}</td>
<td style="font-size:12px">${u.ad}</td>
<td style="font-size:12px;font-weight:500">${m.unvan||m.ad}</td>
<td style="font-size:12px">${s.satTarih}</td>
<td style="text-align:center">${gLbl(s.garantiAy)}</td>
<td style="font-size:12px;color:${fc}">${g.bit?g.bit.toISOString().slice(0,10):'—'}</td>
<td style="font-weight:500;color:${fc}">${gKalan(g)}</td>
<td>${gBadge(g)}${g.ay>0?`<div class="gb" style="margin-top:4px"><div class="gf" style="width:${100-g.pct}%;background:${fc}"></div></div>`:''}</td>
<td><button class="btn btn-sm" onclick="openSnDetay(${s.id})">Detay</button></td>
</tr>`;}).join('')}
</tbody></table></div></div>`;
}

// ═══════════════════════════════════════════════════════════
//  TEKNİK SERVİS
// ═══════════════════════════════════════════════════════════
// ÇÖZÜM: Sayfa filtresi render() ile çalışır, focus korunur.
// Modal seri no araması re-render yok — zaten çalışıyor.
function pgServis(){
  const sm={tumu:null,beklemede:'Beklemede',devam:'Devam Ediyor',tamamlandi:'Tamamlandı'};
  const sv=sm[P.srTab];const q=P.filter.toLowerCase();
  const list=DB.servis.filter(ie=>{const m=gM(ie.musteriId);return(!sv||ie.durum===sv)&&(ie.no+ie.cihaz+ie.ariza+(m.unvan||m.ad)).toLowerCase().includes(q);});
  const cnt={tumu:DB.servis.length,beklemede:DB.servis.filter(x=>x.durum==='Beklemede').length,devam:DB.servis.filter(x=>x.durum==='Devam Ediyor').length,tamamlandi:DB.servis.filter(x=>x.durum==='Tamamlandı').length};
  const acil=DB.servis.filter(x=>x.oncelik==='Acil'&&x.durum!=='Tamamlandı'&&x.durum!=='Teslim Edildi').length;
  return`<div class="tb"><span class="tb-t">Teknik Servis</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openIeForm()">+ Yeni Servis Kaydı</button></div></div>
<div class="content">
${acil>0?`<div class="al al-rd">🚨 ${acil} acil servis kaydı bekliyor!</div>`:''}
<div class="sg" style="grid-template-columns:repeat(4,1fr)">
<div class="sc"><div class="sc-l">Toplam</div><div class="sc-v">${cnt.tumu}</div></div>
<div class="sc"><div class="sc-l">Beklemede</div><div class="sc-v" style="color:#BA7517">${cnt.beklemede}</div></div>
<div class="sc"><div class="sc-l">Devam Ediyor</div><div class="sc-v" style="color:#378ADD">${cnt.devam}</div></div>
<div class="sc"><div class="sc-l">Tamamlandı</div><div class="sc-v" style="color:#639922">${cnt.tamamlandi}</div></div>
</div>
<div class="tabs">${[{k:'tumu',l:'Tümü'},{k:'beklemede',l:'Beklemede'},{k:'devam',l:'Devam Ediyor'},{k:'tamamlandi',l:'Tamamlandı'}].map(t=>`<div class="tab ${P.srTab===t.k?'on':''}" onclick="P.srTab='${t.k}';render()">${t.l} <span style="font-size:11px;color:var(--tx2)">(${cnt[t.k]})</span></div>`).join('')}</div>
<div style="margin-bottom:1rem">
  <input id="ts-ara" type="text" placeholder="Servis no, müşteri, cihaz veya arıza ara..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%">
</div>
<div class="card"><table>
<thead><tr><th>Servis No</th><th>Seri No</th><th>Müşteri</th><th>Cihaz</th><th>Arıza</th><th>Garanti</th><th>Ür. Durumu</th><th>Teknisyen</th><th>Öncelik</th><th>Tarih</th><th>Ücret</th><th>Durum</th><th>İşlem</th></tr></thead>
<tbody>${list.length===0?`<tr><td colspan="13" class="empty">Kayıt bulunamadı.</td></tr>`:''}
${list.map(ie=>{
const sn=gSN(ie.seriId);const g=sn?gHes(sn):null;const m=gM(ie.musteriId);const tek=gTek(ie.teknisyenId);
const snGoster=sn?`<span class="sn-inline" onclick="openSnDetay(${sn.id})">${sn.sn.slice(-9)}</span>`:(ie.snManuel?`<span class="tag">${ie.snManuel}</span>`:'<span style="color:var(--tx2)">—</span>');
return`<tr>
<td><span class="tag" style="cursor:pointer;color:#378ADD" onclick="openIeDetay(${ie.id})">${ie.no}</span></td>
<td>${snGoster}</td>
<td style="font-size:12px;font-weight:500">${m.unvan||m.ad}</td>
<td style="font-size:12px">${ie.cihaz}</td>
<td style="font-size:12px;color:var(--tx2);max-width:110px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap" title="${ie.ariza}">${ie.ariza}</td>
<td>${g?gBadge(g):'<span class="badge b-gray">—</span>'}</td>
<td>${sn?dBadge(sn.urunDurum||'Sıfır'):'<span class="badge b-gray">—</span>'}</td>
<td style="font-size:12px">${tek.ad}</td>
<td><span class="badge ${oncB(ie.oncelik)}">${ie.oncelik}</span></td>
<td style="font-size:11px;color:var(--tx2)">${ie.tarih}</td>
<td style="font-weight:500">${TL(ie.ucret)}</td>
<td><span class="badge ${sBadge(ie.durum)}">${ie.durum}</span></td>
<td style="white-space:nowrap">
<button class="btn btn-sm" onclick="openIeDetay(${ie.id})">Detay</button>
<button class="btn btn-sm" style="color:#E24B4A;margin-left:4px" onclick="servisSil(${ie.id})">Sil</button>
</td>
</tr>`;}).join('')}
</tbody></table></div></div>`;
}

// ─── IE Modal seri no arama ─────────────────────────────────────────
// Modal içi input re-render edilmez → focus korunur
function ieSnInput(val){
  IE_SN=null;
  const q=val.trim().toUpperCase();
  const dd=document.getElementById('ie-sn-dd');
  const card=document.getElementById('ie-sn-card');
  if(!q){if(dd)dd.style.display='none';if(card)card.innerHTML='';return;}
  const exact=DB.seriNo.find(s=>s.sn.toUpperCase()===q);
  if(exact){if(dd)dd.style.display='none';ieSnLoad(exact.id);return;}
  const hits=DB.seriNo.filter(s=>s.sn.toUpperCase().includes(q));
  if(hits.length&&q.length>=2){
    if(dd){
      dd.innerHTML=hits.map(s=>{const u=gU(s.urunId);const m=gM(s.musteriId);const g=gHes(s);
      return`<div class="sn-ddi" onmousedown="ieSnLoad(${s.id})">
        <div><span style="font-family:var(--fm);color:#378ADD;font-weight:500">${s.sn}</span><br><span style="color:var(--tx2)">${u.ad} — ${m.unvan||m.ad}</span></div>
        ${gBadge(g)}
      </div>`;}).join('');
      dd.style.display='block';
    }
    if(card)card.innerHTML='';
  } else {
    if(dd)dd.style.display='none';
    if(q.length>=3&&card)card.innerHTML=`<div style="background:var(--bg2);border:.5px dashed var(--bd2);border-radius:var(--r1);padding:10px 14px;margin-top:6px;font-size:12px;color:var(--tx2)"><strong style="color:var(--tx1)">Sistemde kayıtlı değil</strong> — Yine de servis kaydı açılabilir.</div>`;
    else if(card)card.innerHTML='';
  }
}

function ieSnLoad(id){
  const sn=gSN(id);if(!sn)return;
  const u=gU(sn.urunId);const m=gM(sn.musteriId);const g=gHes(sn);
  IE_SN=sn;
  const inp=document.getElementById('ie-sn-inp');if(inp)inp.value=sn.sn;
  const dd=document.getElementById('ie-sn-dd');if(dd)dd.style.display='none';
  const ms=document.getElementById('ie-musteri');if(ms)ms.value=sn.musteriId;
  const ci=document.getElementById('ie-cihaz');if(ci&&!ci.value)ci.value=u.ad||'';
  const fc=g.ay===-1?'var(--tx2)':!g.aktif?'#E24B4A':g.kritik?'#BA7517':'#639922';
  const bg=g.ay===-1?'var(--bg2)':!g.aktif?'#FCEBEB':g.kritik?'#FAEEDA':'#EAF3DE';
  const bd=g.ay===-1?'var(--bd2)':!g.aktif?'#E24B4A':g.kritik?'#EF9F27':'#97C459';
  const prev=DB.servis.filter(ie=>ie.seriId===sn.id);
  const card=document.getElementById('ie-sn-card');
  if(card)card.innerHTML=`<div style="background:${bg};border:.5px solid ${bd};border-radius:var(--r1);padding:10px 14px;margin-top:6px">
<div style="display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:6px">
<div><div style="font-size:13px;font-weight:500">${u.ad||'—'}</div>
<div style="font-size:12px;color:var(--tx2)">${m.unvan||m.ad} · ${m.gsm}</div>
<div style="display:flex;gap:6px;flex-wrap:wrap;margin-top:4px">${dBadge(sn.urunDurum||'Sıfır')}<span style="font-size:12px;color:var(--tx2)">Satış: ${sn.satTarih} · ${sn.fatura}</span></div>
</div>
<div style="text-align:right">${gBadge(g)}<div style="font-size:12px;color:${fc};margin-top:4px">${g.ay>0?gLbl(sn.garantiAy)+(g.aktif?' — '+g.kalanGun+' gün kalan':''):''}</div></div>
</div>
${g.ay>0?`<div class="gb" style="height:5px"><div class="gf" style="width:${100-g.pct}%;background:${fc}"></div></div>`:''}
${prev.length?`<div style="margin-top:8px;padding-top:8px;border-top:.5px solid rgba(0,0,0,.08);font-size:11px;color:var(--tx2)">Önceki teknik servis: <strong>${prev.length}</strong> kayıt — ${prev.map(ie=>`<span style="color:#378ADD">${ie.no}</span>`).join(', ')}</div>`:''}
</div>`;
}

function openIeForm(){
  IE_SN=null;PARCA=[];
  showM(`<div class="mo mo-lg">
<div class="mh"><div><div class="mt">Yeni Teknik Servis Kaydı</div><div class="ms">Seri numarasını yazınca sistem otomatik bilgileri getirir</div></div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="sdiv">Seri No &amp; Cihaz</div>
<div class="fg">
  <label>Seri Numarası <span style="color:var(--tx3);font-weight:400">(opsiyonel)</span></label>
  <div class="sn-wrap">
    <input type="text" id="ie-sn-inp" placeholder="SN-XXX-YYYY-NNNN girin veya aramak için yazmaya başlayın..." autocomplete="off" spellcheck="false" style="font-family:var(--fm)"
      oninput="ieSnInput(this.value)"
      onblur="setTimeout(()=>{const d=document.getElementById('ie-sn-dd');if(d)d.style.display='none';},200)">
    <div id="ie-sn-dd" class="sn-dd"></div>
  </div>
  <div id="ie-sn-card"></div>
</div>
<div class="fr2">
<div class="fg"><label>Müşteri *</label><select id="ie-musteri">${DB.musteriler.map(m=>`<option value="${m.id}">${m.unvan||m.ad}</option>`).join('')}</select></div>
<div class="fg"><label>Cihaz *</label><input type="text" id="ie-cihaz" placeholder="Marka Model"></div>
</div>
<div class="fg"><label>Arıza Tanımı *</label><textarea id="ie-ariza" rows="2" placeholder="Müşterinin belirttiği arıza açıklaması..."></textarea></div>
<div class="sdiv">Servis Detayları</div>
<div class="fr3">
<div class="fg"><label>Teknisyen</label><select id="ie-tekn">${DB.teknisyenler.filter(t=>t.aktif).map(t=>`<option value="${t.id}">${t.ad} — ${t.uzmanlik}</option>`).join('')}</select></div>
<div class="fg"><label>Öncelik</label><select id="ie-onc"><option>Normal</option><option>Acil</option><option>Düşük</option></select></div>
<div class="fg"><label>Ücret (₺)</label><input type="number" id="ie-ucret" min="0" step="1" value="0"></div>
</div>
<div class="fr2">
<div class="fg"><label>Teslim Tarihi</label><input type="date" id="ie-teslim"></div>
<div class="fg"><label>Ödeme Durumu</label><select id="ie-odeme"><option>Ödenmedi</option><option>Ödendi</option><option>Yarısı Ödendi</option></select></div>
</div>
<div class="sdiv">Parçalar</div>
<div style="display:flex;gap:8px;margin-bottom:8px">
<input type="text" id="ie-parca-inp" placeholder="Parça adı girin..." style="flex:1" onkeydown="if(event.key==='Enter'){event.preventDefault();iePEkle();}">
<button class="btn btn-sm btn-primary" onclick="iePEkle()">+ Ekle</button>
</div>
<div id="ie-ptags" class="ptags"><span style="font-size:12px;color:var(--tx2)">Henüz parça eklenmedi</span></div>
<div class="fg" style="margin-top:.75rem"><label>Notlar</label><textarea id="ie-notlar" rows="2" placeholder="Teknik notlar..."></textarea></div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="ieKaydet()">Kaydı Oluştur</button></div>
</div>`);
}

function iePEkle(){
  const inp=document.getElementById('ie-parca-inp');if(!inp)return;
  const v=inp.value.trim();if(!v)return;
  PARCA.push(v);inp.value='';
  renderPT('ie-ptags',PARCA);
  inp.focus();
}
function renderPT(elId,arr){
  const el=document.getElementById(elId);if(!el)return;
  el.innerHTML=arr.length
    ?arr.map((p,i)=>`<div class="ptag">${p}<button onclick="ptSil('${elId}',${i})">✕</button></div>`).join('')
    :'<span style="font-size:12px;color:var(--tx2)">Parça yok</span>';
}
function ptSil(elId,i){
  if(elId==='ie-ptags'){PARCA.splice(i,1);renderPT(elId,PARCA);}
  else{
    const ie=DB.servis.find(x=>x.id===_ieEditId);
    if(ie&&ie.parcalar){ie.parcalar.splice(i,1);renderPT(elId,ie.parcalar);}
  }
}

function ieKaydet(){
  const cihaz=document.getElementById('ie-cihaz')?.value?.trim();
  const ariza=document.getElementById('ie-ariza')?.value?.trim();
  const snVal=document.getElementById('ie-sn-inp')?.value?.trim();
  if(!cihaz){alert('Cihaz bilgisi zorunludur!');return;}
  if(!ariza){alert('Arıza tanımı zorunludur!');return;}
  const nid=maxId(DB.servis);
  const ym=TODAY.slice(0,7).replace('-','');
  DB.servis.unshift({
    id:nid,no:'TS-'+ym+'-'+String(nid).padStart(3,'0'),
    musteriId:+gv('ie-musteri'),
    seriId:IE_SN?IE_SN.id:null,
    snManuel:(!IE_SN&&snVal)?snVal.toUpperCase():null,
    cihaz,ariza,durum:'Beklemede',
    teknisyenId:+gv('ie-tekn')||1,
    tarih:TODAY,
    teslimTarih:gv('ie-teslim')||null,
    bitisTarih:null,
    ucret:+gv('ie-ucret')||0,
    oncelik:gv('ie-onc'),
    notlar:gv('ie-notlar')||'',
    parcalar:[...PARCA]
  });
  closeM();render();
}

function openIeDetay(id){
  const ie=DB.servis.find(x=>x.id===+id);if(!ie)return;
  _ieEditId=ie.id;
  const sn=gSN(ie.seriId);const m=gM(ie.musteriId);const g=sn?gHes(sn):null;const tek=gTek(ie.teknisyenId);
  const statusOpts=['Beklemede','Devam Ediyor','Tamamlandı','Teslim Edildi','İptal'];
  const snGoster=sn?`<span class="sn-inline" style="cursor:pointer" onclick="closeM();setTimeout(()=>openSnDetay(${sn.id}),80)">${sn.sn}</span>`:(ie.snManuel?`<span class="tag">${ie.snManuel}</span> <span style="font-size:11px;color:var(--tx2)">(kayıtsız)</span>`:'—');
  showM(`<div class="mo mo-lg">
<div class="mh"><div><div class="mt">${ie.no}</div><div class="ms">Açılış: ${ie.tarih}${ie.teslimTarih?' · Teslim: '+ie.teslimTarih:''}</div></div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
${g?`<div class="al ${g.ay===-1?'al-bl':g.aktif?'al-gn':'al-rd'}">${g.ay===-1?'Bu ürün garantisiz satılmış':g.aktif?'Garanti kapsamında — '+g.kalanGun+' gün kaldı':'Garanti süresi dolmuş — ücretli servis'}</div>`:''}
<div class="ig">
<div class="ic"><div class="ic-l">Müşteri</div><div class="ic-v">${m.unvan||m.ad}<br><span style="font-size:12px;font-weight:400;color:var(--tx2)">${m.gsm}</span></div></div>
<div class="ic"><div class="ic-l">Cihaz</div><div class="ic-v">${ie.cihaz}</div></div>
<div class="ic"><div class="ic-l">Arıza Tanımı</div><div class="ic-v" style="font-weight:400">${ie.ariza}</div></div>
<div class="ic"><div class="ic-l">Seri No${sn?' ('+( sn.urunDurum||'Sıfır')+')':''}</div><div class="ic-v">${snGoster}</div></div>
<div class="ic"><div class="ic-l">Teknisyen</div><div class="ic-v">${tek.ad}<br><span style="font-size:11px;font-weight:400;color:var(--tx2)">${tek.uzmanlik||''}</span></div></div>
<div class="ic"><div class="ic-l">Servis Ücreti</div><div class="ic-v" style="color:#378ADD;font-size:15px">${TL(ie.ucret)}</div></div>
</div>
${ie.parcalar?.length?`<div style="margin-bottom:.75rem"><div style="font-size:12px;color:var(--tx2);margin-bottom:6px">Kullanılan Parçalar</div><div class="ptags">${ie.parcalar.map(p=>`<div class="ptag" style="cursor:default">${p}</div>`).join('')}</div></div>`:''}
${ie.notlar?`<div style="padding:8px 12px;background:var(--bg2);border-radius:var(--r1);border-left:2px solid #378ADD;font-size:12px;margin-bottom:.75rem">${ie.notlar}</div>`:''}
<div class="sdiv">Güncelleme</div>
<div class="fr2">
<div class="fg"><label>Durum</label><select id="ied-durum">${statusOpts.map(o=>`<option${o===ie.durum?' selected':''}>${o}</option>`).join('')}</select></div>
<div class="fg"><label>Gerçekleşen Ücret (₺)</label><input type="number" id="ied-ucret" min="0" step="1" value="${ie.ucret}"></div>
</div>
<div class="fg"><label>Parça Ekle</label>
<div style="display:flex;gap:8px"><input type="text" id="ied-parca-inp" placeholder="Parça adı..." style="flex:1" onkeydown="if(event.key==='Enter'){event.preventDefault();iedPEkle();}"><button class="btn btn-sm btn-primary" onclick="iedPEkle()">+ Ekle</button></div>
<div id="ied-ptags" class="ptags" style="margin-top:6px">${(ie.parcalar||[]).length?(ie.parcalar||[]).map((p,i)=>`<div class="ptag">${p}<button onclick="ptSil('ied-ptags',${i})">✕</button></div>`).join(''):'<span style="font-size:12px;color:var(--tx2)">Parça yok</span>'}</div>
</div>
<div class="fg"><label>Not Ekle</label><textarea id="ied-not" rows="2" placeholder="Teknik not..."></textarea></div>
<div class="mf">
<button class="btn" onclick="closeM()">Kapat</button>
${sn?`<button class="btn" onclick="closeM();setTimeout(()=>openSnDetay(${sn.id}),80)">Seri No Geçmişi</button>`:''}
<button class="btn btn-primary" onclick="ieGuncelle(${ie.id})">Kaydet</button>
</div></div>`);
}

function iedPEkle(){
  const inp=document.getElementById('ied-parca-inp');if(!inp)return;
  const v=inp.value.trim();if(!v)return;
  const ie=DB.servis.find(x=>x.id===_ieEditId);if(!ie)return;
  ie.parcalar=ie.parcalar||[];ie.parcalar.push(v);inp.value='';
  renderPT('ied-ptags',ie.parcalar);
  inp.focus();
}

function ieGuncelle(id){
  const ie=DB.servis.find(x=>x.id===+id);if(!ie)return;
  ie.durum=gv('ied-durum');
  ie.ucret=+gv('ied-ucret')||ie.ucret;
  const n=document.getElementById('ied-not')?.value?.trim();
  if(n)ie.notlar=(ie.notlar?ie.notlar+'\n':'')+n;
  if(ie.durum==='Tamamlandı'&&!ie.bitisTarih)ie.bitisTarih=TODAY;
  closeM();render();
}

// ═══════════════════════════════════════════════════════════
//  TEKNİSYENLER
// ═══════════════════════════════════════════════════════════
function pgTeknisyenler(){
  return`<div class="tb"><span class="tb-t">Teknisyenler</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openTekForm(0)">+ Yeni Teknisyen</button></div></div>
<div class="content"><div class="card"><table>
<thead><tr><th>Teknisyen</th><th>Uzmanlık</th><th>Telefon</th><th>Açık Servis</th><th>Tamamlanan</th><th>Toplam Gelir</th><th>Durum</th><th>İşlem</th></tr></thead>
<tbody>${DB.teknisyenler.map(t=>{
const acik=DB.servis.filter(ie=>ie.teknisyenId===t.id&&(ie.durum==='Beklemede'||ie.durum==='Devam Ediyor')).length;
const tam=DB.servis.filter(ie=>ie.teknisyenId===t.id&&ie.durum==='Tamamlandı').length;
const gelir=DB.servis.filter(ie=>ie.teknisyenId===t.id&&ie.durum==='Tamamlandı').reduce((a,b)=>a+b.ucret,0);
return`<tr>
<td><div style="display:flex;align-items:center;gap:8px"><div style="width:30px;height:30px;border-radius:50%;background:#E6F1FB;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:500;color:#185FA5">${t.ad.split(' ').map(x=>x[0]).join('')}</div><span style="font-weight:500">${t.ad}</span></div></td>
<td style="font-size:12px;color:var(--tx2)">${t.uzmanlik}</td><td style="font-size:12px">${t.tel}</td>
<td style="font-weight:500;color:#BA7517">${acik}</td><td style="font-weight:500;color:#639922">${tam}</td>
<td style="font-weight:500;color:#378ADD">${TL(gelir)}</td>
<td><span class="badge ${t.aktif?'b-green':'b-gray'}">${t.aktif?'Aktif':'Pasif'}</span></td>
<td><button class="btn btn-sm" onclick="openTekForm(${t.id})">Düzenle</button></td>
</tr>`;}).join('')}</tbody></table></div></div>`;
}
function openTekForm(id){
  const t=id?gTek(id):{ad:'',uzmanlik:'',tel:'',aktif:true};
  showM(`<div class="mo"><div class="mh"><span class="mt">${id?'Teknisyen Düzenle':'Yeni Teknisyen'}</span><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="fg"><label>Ad Soyad *</label><input type="text" id="tf-ad" value="${t.ad}"></div>
<div class="fg"><label>Uzmanlık Alanı</label><input type="text" id="tf-uzm" value="${t.uzmanlik||''}" placeholder="Örn: Laptop & Telefon"></div>
<div class="fg"><label>Telefon</label><input type="text" id="tf-tel" value="${t.tel||''}"></div>
<div class="fg"><label>Durum</label><select id="tf-akt"><option value="true"${t.aktif?' selected':''}>Aktif</option><option value="false"${!t.aktif?' selected':''}>Pasif</option></select></div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="tekKaydet(${id||0})">Kaydet</button></div>
</div>`);
}
function tekKaydet(id){
  const ad=gv('tf-ad').trim();if(!ad){alert('Ad zorunludur!');return;}
  const obj={ad,uzmanlik:gv('tf-uzm'),tel:gv('tf-tel'),aktif:gv('tf-akt')==='true'};
  if(id){Object.assign(DB.teknisyenler.find(x=>x.id===id),obj);}
  else{DB.teknisyenler.push({id:maxId(DB.teknisyenler),...obj});}
  closeM();render();
}

// ═══════════════════════════════════════════════════════════
//  MÜŞTERİLER
// ═══════════════════════════════════════════════════════════
function pgMusteriler(){
  const sm={liste:null,kurumsal:'Kurumsal',bireysel:'Bireysel'};const tv=sm[P.mTab];
  const q=P.filter.toLowerCase();
  const list=DB.musteriler.filter(m=>(m.ad+(m.unvan||'')+m.gsm+(m.vergiNo||'')).toLowerCase().includes(q)&&(!tv||m.tip===tv));
  const cnt={liste:DB.musteriler.length,kurumsal:DB.musteriler.filter(x=>x.tip==='Kurumsal').length,bireysel:DB.musteriler.filter(x=>x.tip==='Bireysel').length};
  return`<div class="tb"><span class="tb-t">Müşteriler</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openMForm(0)">+ Yeni Müşteri</button></div></div>
<div class="content">
<div class="tabs">${[{k:'liste',l:'Tümü'},{k:'kurumsal',l:'Kurumsal'},{k:'bireysel',l:'Bireysel'}].map(t=>`<div class="tab ${P.mTab===t.k?'on':''}" onclick="P.mTab='${t.k}';render()">${t.l} <span style="font-size:11px;color:var(--tx2)">(${cnt[t.k]})</span></div>`).join('')}</div>
<div style="margin-bottom:1rem"><input id="m-ara" type="text" placeholder="Ad, ünvan, telefon, vergi no ara..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%"></div>
<div class="card"><table>
<thead><tr><th>Müşteri</th><th>Tür</th><th>İletişim</th><th>Vergi / TC</th><th>Satış Cirosu</th><th>Teknik Servis</th><th>İşlem</th></tr></thead>
<tbody>${list.map(m=>{
const satis=DB.satislar.filter(s=>s.musteriId===m.id);
const servis=DB.servis.filter(ie=>ie.musteriId===m.id);
const ciro=satis.reduce((a,s)=>a+sToplam(s).toplam,0);
return`<tr>
<td><div style="display:flex;align-items:center;gap:8px"><div style="width:30px;height:30px;border-radius:50%;background:${m.tip==='Kurumsal'?'#E6F1FB':'#EEEDFE'};display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:500;color:${m.tip==='Kurumsal'?'#185FA5':'#3C3489'};flex-shrink:0">${m.ad.split(' ').map(x=>x[0]).join('').slice(0,2)}</div>
<div><div style="font-weight:500;font-size:13px">${m.unvan||m.ad}</div>${m.unvan?`<div style="font-size:11px;color:var(--tx2)">${m.ad}</div>`:''}</div></div></td>
<td><span class="badge ${m.tip==='Kurumsal'?'b-blue':'b-purple'}">${m.tip}</span></td>
<td style="font-size:12px">${m.gsm}<br><span style="color:var(--tx2)">${m.email}</span></td>
<td style="font-size:12px">${m.vergiNo||m.tcNo||'—'}<br><span style="font-size:11px;color:var(--tx2)">${m.vergiDairesi||''}</span></td>
<td style="font-weight:500">${TL(ciro)}<br><span style="font-weight:400;font-size:11px;color:var(--tx2)">${satis.length} fatura</span></td>
<td style="font-size:12px">${servis.length} kayıt</td>
<td style="white-space:nowrap">
<button class="btn btn-sm" onclick="openMDetay(${m.id})">Detay</button>
<button class="btn btn-sm" onclick="openMForm(${m.id})">Düzenle</button>
<button class="btn btn-sm" style="color:#E24B4A;margin-left:4px" onclick="musteriSil(${m.id})">Sil</button>
</td>
</tr>`;}).join('')}</tbody></table></div></div>`;
}

function openMForm(id){
  const m=id?gM(id):{tip:'Bireysel',unvan:'',ad:'',tel:'',gsm:'',email:'',vergiDairesi:'',vergiNo:'',tcNo:'',adres:'',ilce:'',sehir:'İzmir',postaKodu:'',notlar:''};
  showM(`<div class="mo mo-lg"><div class="mh"><div class="mt">${id?'Müşteri Düzenle':'Yeni Müşteri'}</div><button class="btn btn-sm" onclick="closeM()">✕</button></div>
<div class="sdiv">Temel Bilgiler</div>
<div class="fr2">
<div class="fg"><label>Tür</label><select id="mf-tip" onchange="document.getElementById('mf-ug').style.display=this.value==='Kurumsal'?'':'none'"><option${m.tip==='Bireysel'?' selected':''}>Bireysel</option><option${m.tip==='Kurumsal'?' selected':''}>Kurumsal</option></select></div>
<div class="fg" id="mf-ug" style="${m.tip==='Bireysel'?'display:none':''}"><label>Firma Adı</label><input type="text" id="mf-unvan" value="${m.unvan||''}"></div>
</div>
<div class="fr2"><div class="fg"><label>Ad Soyad *</label><input type="text" id="mf-ad" value="${m.ad}"></div><div class="fg"><label>E-posta</label><input type="email" id="mf-email" value="${m.email||''}"></div></div>
<div class="fr2"><div class="fg"><label>GSM</label><input type="text" id="mf-gsm" value="${m.gsm||''}" placeholder="05XX XXX XXXX"></div><div class="fg"><label>Sabit Tel</label><input type="text" id="mf-tel" value="${m.tel||''}"></div></div>
<div class="sdiv">Vergi / Kimlik</div>
<div class="fr3"><div class="fg"><label>Vergi Dairesi</label><input type="text" id="mf-vd" value="${m.vergiDairesi||''}"></div><div class="fg"><label>Vergi No</label><input type="text" id="mf-vn" value="${m.vergiNo||''}" maxlength="10"></div><div class="fg"><label>TC Kimlik</label><input type="text" id="mf-tc" value="${m.tcNo||''}" maxlength="11"></div></div>
<div class="sdiv">Adres</div>
<div class="fg"><label>Açık Adres</label><input type="text" id="mf-adres" value="${m.adres||''}"></div>
<div class="fr3"><div class="fg"><label>İlçe</label><input type="text" id="mf-ilce" value="${m.ilce||''}"></div><div class="fg"><label>Şehir</label><input type="text" id="mf-sehir" value="${m.sehir||'İzmir'}"></div><div class="fg"><label>Posta Kodu</label><input type="text" id="mf-pk" value="${m.postaKodu||''}" maxlength="5"></div></div>
<div class="fg"><label>Notlar</label><textarea id="mf-notlar" rows="2">${m.notlar||''}</textarea></div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="mKaydet(${id||0})">Kaydet</button></div>
</div>`);
}
function mKaydet(id){
  const ad=gv('mf-ad').trim();if(!ad){alert('Ad zorunludur!');return;}
  const obj={tip:gv('mf-tip'),unvan:gv('mf-unvan'),ad,email:gv('mf-email'),gsm:gv('mf-gsm'),tel:gv('mf-tel'),vergiDairesi:gv('mf-vd'),vergiNo:gv('mf-vn'),tcNo:gv('mf-tc'),adres:gv('mf-adres'),ilce:gv('mf-ilce'),sehir:gv('mf-sehir'),postaKodu:gv('mf-pk'),notlar:gv('mf-notlar')};
  if(id){Object.assign(DB.musteriler.find(x=>x.id===id),obj);}
  else{DB.musteriler.push({id:maxId(DB.musteriler),...obj});}
  closeM();render();
}

function openMDetay(id){
  const m=gM(id);const satislar=DB.satislar.filter(s=>s.musteriId===id);const servisler=DB.servis.filter(ie=>ie.musteriId===id);const snler=DB.seriNo.filter(s=>s.musteriId===id);
  showM(`<div class="mo mo-xl"><div class="mh"><div><div class="mt">${m.unvan||m.ad}</div><div class="ms"><span class="badge ${m.tip==='Kurumsal'?'b-blue':'b-purple'}">${m.tip}</span> · ${m.gsm}</div></div>
<div style="display:flex;gap:6px"><button class="btn btn-sm" onclick="closeM();setTimeout(()=>openMForm(${id}),80)">Düzenle</button><button class="btn btn-sm" onclick="closeM()">✕</button></div></div>
<div class="sg" style="grid-template-columns:repeat(3,1fr)">
<div class="sc" style="padding:.75rem"><div class="sc-l">Satış Cirosu</div><div style="font-size:18px;font-weight:500;color:#639922">${TL(satislar.reduce((a,s)=>a+sToplam(s).toplam,0))}</div></div>
<div class="sc" style="padding:.75rem"><div class="sc-l">Teknik Servis</div><div style="font-size:18px;font-weight:500;color:#378ADD">${TL(servisler.reduce((a,ie)=>a+ie.ucret,0))}</div></div>
<div class="sc" style="padding:.75rem"><div class="sc-l">Kayıtlı Ürün</div><div style="font-size:18px;font-weight:500">${snler.length}</div></div>
</div>
${m.vergiNo?`<div class="ig"><div class="ic"><div class="ic-l">Vergi No / Dairesi</div><div class="ic-v">${m.vergiNo} — ${m.vergiDairesi}</div></div><div class="ic"><div class="ic-l">Adres</div><div class="ic-v" style="font-weight:400">${m.adres}, ${m.ilce} / ${m.sehir}</div></div></div>`:''}
${snler.length?`<div style="font-size:13px;font-weight:500;margin-bottom:.5rem">Kayıtlı Ürünler</div><div style="margin-bottom:1rem">${snler.map(sn=>{const g=gHes(sn);return`<div style="display:flex;justify-content:space-between;align-items:center;padding:7px 10px;background:var(--bg2);border-radius:var(--r1);margin-bottom:4px;cursor:pointer" onclick="closeM();setTimeout(()=>openSnDetay(${sn.id}),80)"><div style="display:flex;align-items:center;gap:6px"><span class="sn-inline">${sn.sn}</span>${dBadge(sn.urunDurum||'Sıfır')}</div>${gBadge(g)}</div>`;}).join('')}</div>`:''}
<div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem">
<div><div style="font-size:13px;font-weight:500;margin-bottom:.5rem">Satışlar</div>${satislar.map(s=>{const t=sToplam(s);return`<div style="background:var(--bg2);border-radius:var(--r1);padding:8px 12px;margin-bottom:4px;cursor:pointer" onclick="closeM();setTimeout(()=>openSatisDetay(${s.id}),80)"><div style="display:flex;justify-content:space-between"><span class="tag">${s.no}</span><span class="badge ${satB(s.durum)}">${s.durum}</span></div><div style="display:flex;justify-content:space-between;margin-top:4px"><span style="font-size:12px;color:var(--tx2)">${s.tarih}</span><span style="font-weight:500">${TL(t.toplam)}</span></div></div>`;}).join('')||'<div style="color:var(--tx2);font-size:12px">Satış yok.</div>'}</div>
<div><div style="font-size:13px;font-weight:500;margin-bottom:.5rem">Teknik Servis</div>${servisler.map(ie=>`<div style="background:var(--bg2);border-radius:var(--r1);padding:8px 12px;margin-bottom:4px;cursor:pointer" onclick="closeM();setTimeout(()=>openIeDetay(${ie.id}),80)"><div style="display:flex;justify-content:space-between"><span class="tag">${ie.no}</span><span class="badge ${sBadge(ie.durum)}">${ie.durum}</span></div><div style="font-size:12px;margin-top:3px">${ie.cihaz} — ${ie.ariza}</div><div style="display:flex;justify-content:space-between;margin-top:2px"><span style="font-size:11px;color:var(--tx2)">${ie.tarih} · ${gTek(ie.teknisyenId).ad}</span><span style="font-weight:500;font-size:12px">${TL(ie.ucret)}</span></div></div>`).join('')||'<div style="color:var(--tx2);font-size:12px">Servis yok.</div>'}</div>
</div>
<div class="mf"><button class="btn" onclick="closeM()">Kapat</button><button class="btn btn-primary" onclick="closeM();setTimeout(openSatisForm,80)">+ Satış Oluştur</button><button class="btn" onclick="closeM();setTimeout(openIeForm,80)">+ Teknik Servis</button></div>
</div>`);
}

// ═══════════════════════════════════════════════════════════
//  KATEGORİLER
// ═══════════════════════════════════════════════════════════
const RENKLER=['b-blue','b-purple','b-teal','b-gray','b-amber','b-green','b-coral','b-red'];
const RLAB={'b-blue':'Mavi','b-purple':'Mor','b-teal':'Turkuaz','b-gray':'Gri','b-amber':'Amber','b-green':'Yeşil','b-coral':'Mercan','b-red':'Kırmızı'};
function pgKategoriler(){
  const q=P.filter.toLowerCase();
  const list=DB.kategoriler.filter(k=>!P.filter||k.ad.toLowerCase().includes(q));
  return`<div class="tb"><span class="tb-t">Kategori Yönetimi</span><div style="display:flex;gap:8px"><button class="btn btn-primary" onclick="openKatForm(0)">+ Yeni Kategori</button></div></div>
<div class="content">
<div class="al al-bl">Kategoriler tüm modüllere otomatik yansır. Kategori adını değiştirirseniz ürünler otomatik güncellenir.</div>
<div style="margin-bottom:1rem"><input id="kat-ara" type="text" placeholder="Kategori adı ile ara..." value="${P.filter}" oninput="P.filter=this.value;render()" style="width:100%"></div>
<div class="card"><table>
<thead><tr><th>Kategori Adı</th><th>Renk</th><th>Bağlı Ürün Sayısı</th><th>İşlem</th></tr></thead>
<tbody>${list.length===0?`<tr><td colspan="4" class="empty">Kategori bulunamadı.</td></tr>`:''}
${list.map(k=>{const uc=DB.urunler.filter(u=>u.kat===k.ad).length;return`<tr>
<td style="font-weight:500;font-size:14px">${k.ad}</td>
<td><span class="badge ${k.renk}">${RLAB[k.renk]||k.renk}</span></td>
<td>${uc>0?`<span style="font-weight:500">${uc} ürün</span>`:'<span style="color:var(--tx2)">Ürün yok</span>'}</td>
<td style="white-space:nowrap">
  <button class="btn btn-sm" onclick="openKatForm(${k.id})">Düzenle</button>
  ${uc===0?`<button class="btn btn-sm" style="color:#E24B4A;margin-left:4px" onclick="katSil(${k.id})">Sil</button>`:'<button class="btn btn-sm" disabled style="opacity:.4;margin-left:4px" title="Bağlı ürün var">Sil</button>'}
</td></tr>`;}).join('')}
</tbody></table></div></div>`;
}
function openKatForm(id){
  const k=id?DB.kategoriler.find(x=>x.id===id):{id:0,ad:'',renk:'b-blue'};
  showM(`<div class="mo">
<div class="mh"><div><div class="mt">${id?'Kategori Düzenle':'Yeni Kategori Ekle'}</div></div><button class="btn btn-sm" onclick="closeM()">x</button></div>
<div class="fg"><label>Kategori Adı *</label><input type="text" id="kf-ad" value="${k.ad}" placeholder="Örn: Notebook, Tablet..."></div>
<div class="fg">
<label>Renk / Etiket</label>
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:6px">
${RENKLER.map(r=>`<label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:7px 10px;border:.5px solid var(--bd2);border-radius:var(--r1);background:var(--bg2)"><input type="radio" name="kf-r" value="${r}" ${k.renk===r?'checked':''} style="width:auto;display:inline;margin:0"><span class="badge ${r}">${RLAB[r]||r}</span></label>`).join('')}
</div>
</div>
<div class="mf"><button class="btn" onclick="closeM()">İptal</button><button class="btn btn-primary" onclick="katKaydet(${id})">Kaydet</button></div>
</div>`);
}
function katKaydet(id){
  const ad=gv('kf-ad').trim();if(!ad){alert('Kategori adı zorunludur!');return;}
  const renk=document.querySelector('input[name="kf-r"]:checked')?.value||'b-blue';
  if(id){
    const k=DB.kategoriler.find(x=>x.id===id);
    if(k){const old=k.ad;k.ad=ad;k.renk=renk;if(old!==ad)DB.urunler.forEach(u=>{if(u.kat===old)u.kat=ad;});}
  } else {
    if(DB.kategoriler.find(x=>x.ad===ad)){alert('Bu kategori adı zaten mevcut!');return;}
    DB.kategoriler.push({id:maxId(DB.kategoriler),ad,renk});
  }
  closeM();render();
}
// ─── Silme Fonksiyonları ─────────────────────────────────────────────

function urunSil(id) {
  const u = gU(id);
  if (!u.id) return;
  // Stokta var mı?
  const stokMiktar = stokOf(id);
  // Seri no var mı?
  const snSayisi = DB.seriNo.filter(s => s.urunId === id).length;
  let uyari = `"${u.ad}" ürününü silmek istiyor musunuz?`;
  if (stokMiktar > 0) uyari += `\n⚠ Stokta ${stokMiktar} adet mevcut.`;
  if (snSayisi > 0) uyari += `\n⚠ Bu ürüne ait ${snSayisi} seri numarası kayıtlı.`;
  if (!confirm(uyari)) return;
  DB.urunler = DB.urunler.filter(x => x.id !== id);
  DB.stok = DB.stok.filter(x => x.urunId !== id);
  render();
}

function musteriSil(id) {
  const m = gM(id);
  if (!m.id) return;
  const satisSayisi = DB.satislar.filter(s => s.musteriId === id).length;
  const servisSayisi = DB.servis.filter(s => s.musteriId === id).length;
  let uyari = `"${m.unvan || m.ad}" müşterisini silmek istiyor musunuz?`;
  if (satisSayisi > 0) uyari += `\n⚠ Bu müşteriye ait ${satisSayisi} satış kaydı var.`;
  if (servisSayisi > 0) uyari += `\n⚠ Bu müşteriye ait ${servisSayisi} teknik servis kaydı var.`;
  if (!confirm(uyari)) return;
  DB.musteriler = DB.musteriler.filter(x => x.id !== id);
  render();
}

function servisSil(id) {
  const ie = DB.servis.find(x => x.id === id);
  if (!ie) return;
  if (!confirm(`"${ie.no}" numaralı teknik servis kaydını silmek istiyor musunuz?\nBu işlem geri alınamaz.`)) return;
  DB.servis = DB.servis.filter(x => x.id !== id);
  render();
}

function satisSil(id) {
  const s = DB.satislar.find(x => x.id === id);
  if (!s) return;
  if (!confirm(`"${s.no}" numaralı satış kaydını silmek istiyor musunuz?\nBu işlem geri alınamaz.`)) return;
  DB.satislar = DB.satislar.filter(x => x.id !== id);
  render();
}

// ─────────────────────────────────────────────────────────────────────
function katSil(id){
  const k=DB.kategoriler.find(x=>x.id===id);if(!k)return;
  if(DB.urunler.find(u=>u.kat===k.ad)){alert('Bu kategoride ürün var, silinemez!');return;}
  if(!confirm('"'+k.ad+'" kategorisini silmek istiyor musunuz?'))return;
  DB.kategoriler=DB.kategoriler.filter(x=>x.id!==id);render();
}
// ═══════════════════════════════════════════════════════════
//  RENDER
// ═══════════════════════════════════════════════════════════

// ── Her kayıt işleminden sonra otomatik lsSave() çalıştır ────────────
const _kaydetFnler = [
  'kaydetUrun','stokIslem','satisKaydet','snKaydet','ieKaydet','ieGuncelle',
  'tekKaydet','mKaydet','katKaydet','katSil',
  'urunSil','musteriSil','servisSil','satisSil'
];
_kaydetFnler.forEach(name => {
  const orig = window[name];
  if (typeof orig !== 'function') return;
  window[name] = function(...args) {
    const r = orig.apply(this, args);
    // Modal kapandıysa kaydet
    setTimeout(() => { if (!document.getElementById('_mo')) cloudSave(); }, 150);
    return r;
  };
});

// ── Uygulama başlat ───────────────────────────────────────────────────
cloudLoad(); // JSONBin'den yükle (yoksa localStorage'dan, yoksa setup modal)
</script>
<script>
// ── Service Worker kaydı (PWA offline desteği) ──────────────────────
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('sw.js')
      .then(r => console.log('SW:', r.scope))
      .catch(e => console.log('SW hatası:', e));
  });
}
</script>
</body>
</html>