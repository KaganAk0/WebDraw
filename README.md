<div align="center">

# Web Draw — Browser Drawing Engine

<p>
  <a href="#english">🇬🇧 English</a> •
  <a href="#türkçe">🇹🇷 Türkçe</a> •
  <a href="#tech-stack">🛠️ Tech Stack / Teknoloji Stack</a> •
  <a href="#star-history">📈 Star History</a>
</p>

<p>
  <img src="https://img.shields.io/github/stars/KaganAk71/WebDraw?style=for-the-badge&color=ff0080" alt="GitHub Stars" />
  <img src="https://img.shields.io/github/forks/KaganAk71/WebDraw?style=for-the-badge&color=00eaff" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/KaganAk71/WebDraw?style=for-the-badge&color=ffe600" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/license/KaganAk71/WebDraw?style=for-the-badge&color=7CFF00" alt="License" />
</p>

<p>
  <em>A professional, zero-install, lightweight and infinite-canvas web sketching tool.</em><br/>
  <em>Profesyonel, kurulum gerektirmeyen, hafif ve parça mimarisiyle çalışan sonsuz tuval.</em>
</p>

</div>

---

<h2 id="tech-stack">🛠️ Tech Stack / Teknoloji Stack</h2>

<div align="center">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas 2D](https://img.shields.io/badge/HTML5_Canvas_2D-FF6F00?style=for-the-badge&logo=html5&logoColor=white)

</div>

| Katman / Layer | Teknoloji / Technology | Açıklama / Description |
| :--- | :--- | :--- |
| **Rendering Engine** | **HTML5 Canvas 2D & Chunked-Raster** | Sanal kamera, sonsuz tuval bellek yönetimi ve dinamik arka plan ızgaraları (`js/canvas.js`, `js/background.js`, `js/overlay.js`) |
| **Drawing & Tools** | **Vanilla JavaScript (ES2022 Modules)** | Kalem, silgi, bulanıklaştırma, metin, şekil, seçim ve dışa aktarım araçları (`js/tools.js`, `js/shapes.js`, `js/text.js`, `js/select.js`, `js/exporter.js`) |
| **State & Localization** | **Modular State & JSON i18n** | Uygulama durumu, ayarlar, açılır pencereler ve TR/EN dil desteği (`js/state.js`, `js/settings.js`, `js/popup.js`, `js/i18n.js`, `lang/tr.json`, `lang/en.json`) |
| **UI & Styling** | **HTML5 & CSS3 (Glassmorphism)** | Koyu/açık tema, özel CSS değişkenleri ve dinamik imleçler (`index.html`, `index.css`, `js/theme.js`) |
| **Runtime** | **Zero-Build Static Web** | `npm`, React veya bundler olmadan doğrudan tarayıcıda çalışma (`js/main.js`) |

---

<h2 id="english">🇬🇧 English Version</h2>

**Web Draw** is a client-side drawing and annotation application built purely with HTML5 Canvas, Vanilla JavaScript, and CSS3. It features an infinite canvas, a sleek Mac-style glassmorphism UI, multiple drawing tools, and dynamic grid backgrounds.

### Features
- **Infinite Canvas:** Uses an optimized chunked-raster memory architecture so you can draw limitlessly without performance drops.
- **Hardware Pan & Zoom:** Use `Middle Mouse` or `Spacebar + Left Drag` to pan, and the `Mouse Wheel` to zoom smoothly.
- **Tools:** Pen (multiple dynamic brushes), Transparent Pen, Eraser, Blur Smudge Tool, Text, Selection, and Geometric Shapes.
- **Mac-Style UI:** Glassmorphism panels, dark/light theme support, and dynamic cursors.
- **Zero Dependencies:** Built completely with Vanilla JS ES2022 — no React, no `npm`, and no bundlers required.

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/KaganAk71/WebDraw.git
   ```
2. Start any static file server (e.g., Python):
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

### Usage & Shortcuts
- **Pan:** Hold `Space + Left Drag` or `Middle Mouse`.
- **Zoom:** `Mouse Wheel`.
- **Right Click:** Erase instantly or pan (configurable in settings).
- **Tool Shortcuts:** `H` (Hand), `P` (Pen), `E` (Eraser), `B` (Blur), `T` (Text), `R` (Shape), `S` (Settings).

### Roadmap
- [x] Infinite Canvas & Chunked memory rendering
- [x] Dynamic Grid Backgrounds
- [x] Blur, Shape, and Text tools
- [ ] Browser Extension packaging (Manifest V3)
- [ ] Collaboration / Multi-player support

### 🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

<h2 id="türkçe">🇹🇷 Türkçe Versiyon</h2>

**Web Draw**, yalnızca HTML5 Canvas, Vanilla JavaScript ve CSS3 ile saf olarak geliştirilmiş, performanslı bir web çizim motorudur. Sonsuz bir tuval altyapısına, şık Mac tarzı bir arayüze ve eksiksiz çizim araçlarına sahiptir.

### Özellikler
- **Sonsuz Tuval (Infinite Canvas):** Belleği yormayan `Chunked-Raster` (Parçalı Raster) mimarisi sayesinde donmadan sınırsızca çizin.
- **Akıcı Kaydırma & Yakınlaştırma:** Kaydırmak (pan) için `Boşluk + Sol Tık` ya da `Orta Tuş`, pürüzsüz yakınlaştırma için `Fare Tekerleği` kullanın.
- **Araçlar:** Kalem (tükenmez, kurşun, fosforlu, suluboya vb.), Silgi, Bulanıklaştırma (Blur), Metin, Seçim ve Geometrik Şekiller.
- **Gelişmiş Arayüz:** Karanlık/aydınlık (Dark/Light) tema, cam efektleri (glassmorphism) ve dinamik imleçler.
- **Sıfır Bağımlılık:** React, `npm` veya paketleyici (Webpack, Vite vb.) gerektirmez. Saf Vanilla JS ES2022.

### Kurulum
1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/KaganAk71/WebDraw.git
   ```
2. Herhangi bir statik sunucu ile başlatın:
   ```bash
   python3 -m http.server 8000
   ```
3. Tarayıcınızda `http://localhost:8000` adresine gidin.

### Kullanım & Kısayollar
- **Pan (El Aracı):** `Boşluk + Sol Tık` veya farenizin orta tuşuna basılı tutun.
- **Yakınlaştırma:** `Fare Tekerleği`.
- **Sağ Tık:** Anında silme veya kaydırma (ayarlardan özelleştirilebilir).
- **Araç Kısayolları:** `H` (El), `P` (Kalem), `E` (Silgi), `B` (Bulanıklaştırma), `T` (Yazı), `R` (Şekiller), `S` (Ayarlar).

### Yol Haritası (Roadmap)
- [x] Parçalı Sonsuz Tuval (Chunked rendering) mimarisinin kurulması
- [x] Dinamik Kılavuz (Grid) çizgileri
- [x] Yeni araçlar (Şekil, Metin, Blur)
- [ ] Google Chrome & Edge Eklentisi (Manifest V3) paketlemesi
- [ ] Gerçek zamanlı çoklu oyuncu (Multiplayer) desteği

### 🤝 Nasıl Katkı Sağlanır?
Açık kaynak dünyasını yaşatan şey sizlerin katkılarıdır. İstediğiniz özelliği eklemekte özgürsünüz:
1. Projeyi Forklayın
2. Yeni bir dal (branch) açın (`git checkout -b ozellik/YeniOzellik`)
3. Yaptığınız değişiklikleri commit edin (`git commit -m 'Yeni bir özellik eklendi'`)
4. Dalınızı (branch) pushlayın (`git push origin ozellik/YeniOzellik`)
5. Bir **Pull Request (PR)** oluşturun.

---

<h2 id="star-history">📈 Star History</h2>

<a href="https://www.star-history.com/?repos=KaganAk71%2FWebDraw&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=KaganAk71/WebDraw&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=KaganAk71/WebDraw&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/image?repos=KaganAk71/WebDraw&type=date&legend=top-left" />
  </picture>
</a>

---

## Destek / Support

Eğer bu projeyi beğendiyseniz sağ üstten `☆ Star` vererek destek olabilirsiniz!  
If you like this project, please consider giving it a `☆ Star` on GitHub to show your support!

<p>
  <a href="https://github.com/KaganAk71/WebDraw/stargazers">
    <img src="https://img.shields.io/github/stars/KaganAk71/WebDraw?style=social" alt="Star on GitHub" />
  </a>
</p>
