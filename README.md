[index.html](https://github.com/user-attachments/files/36611469/index.html)
<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/df97e406-8372-4ed2-95af-6c135b8ff6f2" />
<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/2eb207d5-ecca-4000-b0a3-5f0dd1cee51f" />
<img width="180" height="180" alt="icon-180" src="https://github.com/user-attachments/assets/59a8c3ef-9556-467a-9455-5e879b6a50db" />


# Punch-Clock
Personal time clock app for iPhone. Tracks working hours, vacation days and pay. All data stays on the device.
[sw.js](https://github.com/user-attachments/files/36611475/sw.js)const C='stempeluhr-v1';
const CORE=['./','index.html','manifest.webmanifest','icon-180.png','icon-192.png','icon-512.png'];
self.addEventListener('install',e=>{e.waitUntil(caches.open(C).then(c=>c.addAll(CORE)).then(()=>self.skipWaiting()));});
self.addEventListener('activate',e=>{e.waitUntil(caches.keys().then(k=>Promise.all(k.filter(x=>x!==C).map(x=>caches.delete(x)))).then(()=>self.clients.claim()));});
self.addEventListener('fetch',e=>{
  if(e.request.method!=='GET')return;
  const u=new URL(e.request.url);
  if(u.origin===location.origin){
    // Netz zuerst (für Updates), sonst Cache (offline)
    e.respondWith(fetch(e.request).then(r=>{const c=r.clone();caches.open(C).then(x=>x.put(e.request,c));return r;}).catch(()=>caches.match(e.request).then(r=>r||caches.match('index.html'))));
  }else if(/fonts\.(googleapis|gstatic)\.com/.test(u.host)){
    e.respondWith(caches.match(e.request).then(r=>r||fetch(e.request).then(n=>{const c=n.clone();caches.open(C).then(x=>x.put(e.request,c));return n;})));
  }
});
