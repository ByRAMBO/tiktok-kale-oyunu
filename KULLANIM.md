# Kale Savasi

React/Vite uygulamasi `npm run dev` veya `npm run build` ile calisir. Uygulama arayuzu `src/App.tsx` icinde baslatilir; Three.js ve oyun motoru ayri, build edilmemis ES Module dosyalari olarak `public/game.js` ve `public/bridge.js` icindedir. Three.js, jsDelivr CDN'den yuklenir.

## Build olmadan calistirma

`public/` klasorunu statik web sunucusunun kok dizini olarak yayinlayin ve `/standalone/index.html` sayfasini acin. Ornegin proje kokunden:

```sh
python3 -m http.server 4173 --directory public
```

Ardindan `http://localhost:4173/standalone/index.html` adresine gidin. ES Module ve Three.js CDN importu nedeniyle `file://` yerine HTTP/HTTPS sunucusu gerekir; ek bir bundler ya da Three.js kurulumu gerekmez.

## Yayin koprusu

`public/bridge.js`, `game.js` yuklenirken global API'yi ekler. Takim `0` yesil, `1` kirmizidir. Chat mesajinda yalnizca `1` veya `2` kullanilir.

```js
window.handleChat("Ada", "1", "https://site.example/avatar.jpg");
window.handleLike("Ada", 25, "https://site.example/avatar.jpg");
window.handleGift("Ada", "rose", 3, "https://site.example/avatar.jpg");

window.castleWar.selectTeam("red");
window.castleWar.addTroops("green", 100, { username: "Test", avatarUrl: "" });
window.castleWar.getState();
```

Hediye kimlikleri ve asker karsiliklari Ayarlar > Hediye eslestirme bolumunde saklanir. Varsayilan eslestirmeler `rose: 20`, `heart: 100`, `crown: 500` seklindedir. Avatar canvas atlasina CORS izni olmayan bir resim yuklenemezse o asker icin otomatik profil portresi kullanilir.

## Performans notlari

Asker govdesi, kalkan ve pelerin instanced mesh olarak cizilir. Birim durumu typed array'lerde tutulur; yakindaki carpismalar spatial grid ile aranir. Olen birim yuvalari ve ok parcaciklari tekrar kullanilir. Ayarlardaki `Sinirsiz` secenegi guvenli tarayici siniri olarak takim basina 50.000 birime kadar acar; goruntu kalitesi dusuk cihazlarda azaltilebilir.