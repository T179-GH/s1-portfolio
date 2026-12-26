# Supaxay DuCharme - Portfolio

<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sports Photography &amp; Video Portfolio</title>
  <style>
    /* --- Basic Reset & Variables --- */
    :root {
      --bg-color: #0f0f0f;
      --surface-color: #1a1a1a;
      --text-main: #f5f5f5;
      --text-muted: #a0a0a0;
      --accent: #ffffff;
      --border-color: #262626;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-main);
      line-height: 1.6;
    }

    /* --- Header & Navigation --- */
    header {
      padding: 3rem 2rem 2rem;
      text-align: center;
      max-width: 1200px;
      margin: 0 auto;
    }

    header h1 {
      font-size: 2.5rem;
      font-weight: 300;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 0.5rem;
    }

    header p {
      color: var(--text-muted);
      font-size: 1rem;
      margin-bottom: 2rem;
    }

    /* --- Filter Buttons --- */
    .filter-nav {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .filter-btn {
      background: transparent;
      border: 1px solid #333;
      color: var(--text-muted);
      padding: 0.5rem 1.25rem;
      font-size: 0.9rem;
      cursor: pointer;
      transition: all 0.2s ease;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .filter-btn:hover,
    .filter-btn.active {
      border-color: var(--accent);
      color: var(--bg-color);
      background-color: var(--accent);
    }

    /* --- Section Headings --- */
    .section-wrapper {
      max-width: 1300px;
      margin: 0 auto;
      padding: 0 1.5rem 4rem;
    }

    .section-title {
      font-size: 1.4rem;
      font-weight: 300;
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 1.5rem;
      padding-bottom: 0.75rem;
      border-bottom: 1px solid var(--border-color);
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .section-title span {
      font-size: 0.85rem;
      color: var(--text-muted);
      text-transform: none;
      letter-spacing: 0.5px;
    }

    /* --- Photo Gallery Grid --- */
    .gallery-container {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .gallery-item {
      position: relative;
      overflow: hidden;
      background-color: var(--surface-color);
      aspect-ratio: 4 / 3;
      cursor: pointer;
    }

    .gallery-item img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.4s ease, opacity 0.4s ease;
    }

    .gallery-item:hover img {
      transform: scale(1.05);
      opacity: 0.85;
    }

    .gallery-badge {
      position: absolute;
      top: 0.75rem;
      right: 0.75rem;
      background: rgba(0, 0, 0, 0.7);
      color: var(--accent);
      font-size: 0.75rem;
      padding: 0.25rem 0.6rem;
      border-radius: 3px;
      letter-spacing: 0.5px;
    }

    .gallery-overlay {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      padding: 1.5rem 1rem 1rem;
      background: linear-gradient(transparent, rgba(0, 0, 0, 0.85));
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .gallery-item:hover .gallery-overlay {
      opacity: 1;
    }

    .gallery-overlay h3 {
      font-size: 1rem;
      font-weight: 500;
    }

    .gallery-overlay span {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    /* --- Instagram Videos Carousel (Vertical 9:16 Reels) --- */
    .video-carousel {
      position: relative;
      display: flex;
      align-items: center;
    }

    .video-track {
      display: flex;
      gap: 1.5rem;
      overflow-x: auto;
      scroll-behavior: smooth;
      scroll-snap-type: x mandatory;
      padding: 0.25rem 0 1rem;
      scrollbar-width: none;
      width: 100%;
    }

    .video-track::-webkit-scrollbar {
      display: none;
    }

    .video-card {
      flex: 0 0 260px;
      scroll-snap-align: start;
      background-color: var(--surface-color);
      border: 1px solid var(--border-color);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.3s ease, border-color 0.3s ease;
    }

    .video-card:hover {
      transform: translateY(-4px);
      border-color: #444;
    }

    .video-media {
      position: relative;
      aspect-ratio: 9 / 16;
      background-color: #000;
      overflow: hidden;
      cursor: pointer;
    }

    .video-media video,
    .video-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .video-play-icon {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 56px;
      height: 56px;
      background: rgba(0, 0, 0, 0.65);
      border: 2px solid var(--accent);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--accent);
      font-size: 1.25rem;
      pointer-events: none;
      transition: opacity 0.2s ease;
    }

    .video-card.playing .video-play-icon,
    .video-card:hover .video-play-icon {
      opacity: 0;
    }

    /* Pop-out indicator badge */
    .popout-hint {
      position: absolute;
      top: 0.75rem;
      right: 0.75rem;
      z-index: 2;
      background: rgba(15, 15, 15, 0.8);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: var(--accent);
      font-size: 0.7rem;
      padding: 0.25rem 0.55rem;
      border-radius: 3px;
      letter-spacing: 0.5px;
      text-transform: uppercase;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s ease;
    }

    .video-media:hover .popout-hint {
      opacity: 1;
    }

    /* Mute/Unmute Toggle Switch */
    .mute-toggle {
      position: absolute;
      bottom: 0.75rem;
      right: 0.75rem;
      z-index: 2;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
      padding: 0.35rem 0.65rem;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.3);
      background: rgba(15, 15, 15, 0.82);
      color: var(--text-main);
      font-size: 0.75rem;
      letter-spacing: 0.5px;
      cursor: pointer;
      user-select: none;
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .mute-toggle:hover {
      background: rgba(255, 255, 255, 0.2);
      border-color: var(--accent);
    }

    .mute-switch-track {
      position: relative;
      width: 28px;
      height: 16px;
      border-radius: 999px;
      background: #444;
      transition: background 0.2s ease;
    }

    .mute-switch-thumb {
      position: absolute;
      top: 2px;
      left: 2px;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--accent);
      transition: transform 0.2s ease;
    }

    .mute-toggle[aria-pressed="true"] .mute-switch-track {
      background: #2e7d32;
    }

    .mute-toggle[aria-pressed="true"] .mute-switch-thumb {
      transform: translateX(12px);
    }

    .video-nav-btn {
      position: absolute;
      top: 42%;
      transform: translateY(-50%);
      z-index: 3;
      width: 46px;
      height: 46px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.3);
      background: rgba(15, 15, 15, 0.85);
      color: var(--accent);
      font-size: 1.75rem;
      line-height: 1;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.2s ease, border-color 0.2s ease;
      user-select: none;
    }

    .video-nav-btn:hover {
      background: var(--accent);
      color: var(--bg-color);
      border-color: var(--accent);
    }

    .video-nav-prev {
      left: -1.15rem;
    }

    .video-nav-next {
      right: -1.15rem;
    }

    .video-info {
      padding: 1rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
    }

    .video-info h3 {
      font-size: 0.95rem;
      font-weight: 500;
    }

    .video-info a {
      color: var(--text-muted);
      font-size: 0.8rem;
      text-decoration: none;
      text-transform: uppercase;
      letter-spacing: 0.8px;
      width: fit-content;
    }

    .video-info a:hover {
      color: var(--accent);
      text-decoration: underline;
    }

    /* --- Lightbox Gallery Modal --- */
    .lightbox {
      display: none;
      position: fixed;
      z-index: 1000;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.96);
      justify-content: center;
      align-items: center;
      flex-direction: column;
      padding: 2rem;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox-stage {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 100%;
      max-width: 1100px;
      height: 75vh;
    }

    .lightbox img {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
    }

    .lightbox-nav {
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.25);
      color: var(--accent);
      font-size: 2rem;
      width: 50px;
      height: 50px;
      border-radius: 50%;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: background 0.2s ease;
      user-select: none;
    }

    .lightbox-nav:hover {
      background: rgba(255, 255, 255, 0.25);
    }

    .lightbox-prev {
      left: 0.5rem;
    }

    .lightbox-next {
      right: 0.5rem;
    }

    .lightbox-caption-bar {
      margin-top: 1.25rem;
      text-align: center;
    }

    .lightbox-caption {
      color: var(--text-main);
      font-size: 1.15rem;
      font-weight: 400;
    }

    .lightbox-counter {
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-top: 0.25rem;
      letter-spacing: 1px;
    }

    .lightbox-close {
      position: absolute;
      top: 1.25rem;
      right: 1.75rem;
      font-size: 2.5rem;
      color: var(--text-muted);
      cursor: pointer;
      transition: color 0.2s;
      line-height: 1;
    }

    .lightbox-close:hover {
      color: var(--accent);
    }

    /* --- Video Pop-Out Modal --- */
    .video-modal {
      display: none;
      position: fixed;
      z-index: 1100;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.94);
      justify-content: center;
      align-items: center;
      padding: 2rem;
    }

    .video-modal.open {
      display: flex;
    }

    .video-modal-content {
      position: relative;
      background-color: var(--surface-color);
      border: 1px solid #333;
      border-radius: 6px;
      padding: 1rem;
      max-width: 440px;
      width: 100%;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.75rem;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
    }

    .video-modal-player {
      width: 100%;
      max-height: 75vh;
      aspect-ratio: 9 / 16;
      background: #000;
      border-radius: 4px;
      object-fit: contain;
    }

    .video-modal-title {
      font-size: 1rem;
      font-weight: 500;
      color: var(--text-main);
      text-align: center;
    }

    .video-modal-close {
      position: absolute;
      top: 1.25rem;
      right: 1.75rem;
      font-size: 2.5rem;
      color: var(--text-muted);
      cursor: pointer;
      transition: color 0.2s;
      line-height: 1;
      background: none;
      border: none;
    }

    .video-modal-close:hover {
      color: var(--accent);
    }

    /* --- Footer --- */
    footer {
      text-align: center;
      padding: 2rem;
      border-top: 1px solid var(--border-color);
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    footer a {
      color: var(--text-main);
      text-decoration: none;
      margin: 0 0.5rem;
    }

    footer a:hover {
      text-decoration: underline;
    }

    @media (max-width: 700px) {
      .video-nav-prev {
        left: 0.25rem;
      }

      .video-nav-next {
        right: 0.25rem;
      }
    }
  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <h1>Your Name</h1>
    <p>Hockey, Lacrosse &amp; Football Photography</p>

    <!-- Category Filters -->
    <div class="filter-nav">
      <button class="filter-btn active" data-filter="all">All</button>
      <button class="filter-btn" data-filter="hockey">HOCKEY</button>
      <button class="filter-btn" data-filter="lacrosse">LACROSSE</button>
      <button class="filter-btn" data-filter="football">FOOTBALL</button>
    </div>
  </header>

  <!-- Photo Grid Section -->
  <main class="section-wrapper">
    <h2 class="section-title">
      Photo Collections
      <span>Click any photo to open its full gallery</span>
    </h2>
    <div class="gallery-container" id="gallery-grid">
      <!-- Items are dynamically rendered from the photoCollections array in the <script> below -->
    </div>
  </main>

  <!-- Instagram Videos Grid / Carousel Section -->
  <section class="section-wrapper">
    <h2 class="section-title">
      Instagram Videos &amp; Reels
      <span>Click any video to pop out &bull; <a href="https://instagram.com/yourusername" target="_blank" style="color: #fff; text-decoration: none;">@yourusername &rarr;</a></span>
    </h2>

    <div class="video-carousel">
      <button class="video-nav-btn video-nav-prev" id="video-prev" aria-label="Scroll videos left">&#8249;</button>

      <div class="video-track" id="video-track">
        <!-- Video Card 1 -->
        <div class="video-card">
          <div class="video-media" title="Click to open pop-out video">
            <video muted loop playsinline poster="https://picsum.photos/id/1018/450/800">
              <!-- <source src="videos/reel1.mp4" type="video/mp4"> -->
            </video>
            <span class="popout-hint">Pop out &#8599;</span>
            <div class="video-play-icon">&#9658;</div>
            <button type="button" class="mute-toggle" aria-pressed="false" aria-label="Toggle audio mute">
              <span class="mute-label">Muted</span>
              <span class="mute-switch-track"><span class="mute-switch-thumb"></span></span>
            </button>
          </div>
          <div class="video-info">
            <h3>Overtime Winner Highlights</h3>
            <a href="https://instagram.com/" target="_blank">View on Instagram &nearr;</a>
          </div>
        </div>

        <!-- Video Card 2 -->
        <div class="video-card">
          <div class="video-media" title="Click to open pop-out video">
            <video muted loop playsinline poster="https://picsum.photos/id/1016/450/800">
              <!-- <source src="videos/reel2.mp4" type="video/mp4"> -->
            </video>
            <span class="popout-hint">Pop out &#8599;</span>
            <div class="video-play-icon">&#9658;</div>
            <button type="button" class="mute-toggle" aria-pressed="false" aria-label="Toggle audio mute">
              <span class="mute-label">Muted</span>
              <span class="mute-switch-track"><span class="mute-switch-thumb"></span></span>
            </button>
          </div>
          <div class="video-info">
            <h3>Sideline Slow-Mo: Friday Nights</h3>
            <a href="https://instagram.com/" target="_blank">View on Instagram &nearr;</a>
          </div>
        </div>

        <!-- Video Card 3 -->
        <div class="video-card">
          <div class="video-media" title="Click to open pop-out video">
            <video muted loop playsinline poster="https://picsum.photos/id/1041/450/800">
              <!-- <source src="videos/reel3.mp4" type="video/mp4"> -->
            </video>
            <span class="popout-hint">Pop out &#8599;</span>
            <div class="video-play-icon">&#9658;</div>
            <button type="button" class="mute-toggle" aria-pressed="false" aria-label="Toggle audio mute">
              <span class="mute-label">Muted</span>
              <span class="mute-switch-track"><span class="mute-switch-thumb"></span></span>
            </button>
          </div>
          <div class="video-info">
            <h3>Fast Break &amp; Top Corner</h3>
            <a href="https://instagram.com/" target="_blank">View on Instagram &nearr;</a>
          </div>
        </div>

        <!-- Video Card 4 -->
        <div class="video-card">
          <div class="video-media" title="Click to open pop-out video">
            <video muted loop playsinline poster="https://picsum.photos/id/1040/450/800">
              <!-- <source src="videos/reel4.mp4" type="video/mp4"> -->
            </video>
            <span class="popout-hint">Pop out &#8599;</span>
            <div class="video-play-icon">&#9658;</div>
            <button type="button" class="mute-toggle" aria-pressed="false" aria-label="Toggle audio mute">
              <span class="mute-label">Muted</span>
              <span class="mute-switch-track"><span class="mute-switch-thumb"></span></span>
            </button>
          </div>
          <div class="video-info">
            <h3>Lens Swap Between Periods</h3>
            <a href="https://instagram.com/" target="_blank">View on Instagram &nearr;</a>
          </div>
        </div>

        <!-- Video Card 5 -->
        <div class="video-card">
          <div class="video-media" title="Click to open pop-out video">
            <video muted loop playsinline poster="https://picsum.photos/id/1035/450/800">
              <!-- <source src="videos/reel5.mp4" type="video/mp4"> -->
            </video>
            <span class="popout-hint">Pop out &#8599;</span>
            <div class="video-play-icon">&#9658;</div>
            <button type="button" class="mute-toggle" aria-pressed="false" aria-label="Toggle audio mute">
              <span class="mute-label">Muted</span>
              <span class="mute-switch-track"><span class="mute-switch-thumb"></span></span>
            </button>
          </div>
          <div class="video-info">
            <h3>Championship Tunnel Walk</h3>
            <a href="https://instagram.com/" target="_blank">View on Instagram &nearr;</a>
          </div>
        </div>
      </div>

      <button class="video-nav-btn video-nav-next" id="video-next" aria-label="Scroll videos right">&#8250;</button>
    </div>
  </section>

  <!-- Lightbox Gallery Modal -->
  <div class="lightbox" id="lightbox">
    <span class="lightbox-close" id="lightbox-close">&times;</span>

    <div class="lightbox-stage">
      <button class="lightbox-nav lightbox-prev" id="lightbox-prev" aria-label="Previous photo">&#8249;</button>
      <img src="" alt="" id="lightbox-img" />
      <button class="lightbox-nav lightbox-next" id="lightbox-next" aria-label="Next photo">&#8250;</button>
    </div>

    <div class="lightbox-caption-bar">
      <div class="lightbox-caption" id="lightbox-caption"></div>
      <div class="lightbox-counter" id="lightbox-counter"></div>
    </div>
  </div>

  <!-- Video Pop-Out Modal -->
  <div class="video-modal" id="video-modal" role="dialog" aria-modal="true" aria-labelledby="video-modal-title">
    <button type="button" class="video-modal-close" id="video-modal-close" aria-label="Close video pop-out">&times;</button>
    <div class="video-modal-content">
      <video class="video-modal-player" id="video-modal-player" controls playsinline></video>
      <div class="video-modal-title" id="video-modal-title"></div>
    </div>
  </div>

  <!-- Footer -->
  <footer>
    <p>&copy; 2026 Your Name Photography. All rights reserved.</p>
    <p>
      <a href="mailto:you@example.com">Email</a> |
      <a href="https://instagram.com/" target="_blank">Instagram</a> |
      <a href="https://github.com/" target="_blank">GitHub</a>
    </p>
  </footer>

  <!-- JavaScript for Multi-Photo Galleries, Filtering, Video Carousel, Mute Toggle & Pop-Out -->
  <script>
    /* -----------------------------------------------------------
       1. PHOTO COLLECTIONS DATA
       Categories: "hockey", "lacrosse", "football"
    ----------------------------------------------------------- */
    const photoCollections = [
      {
        title: "Rinkside Action",
        category: "hockey",
        cover: "https://1drv.ms/i/c/f2f7559d0764bc0e/IQR3L1Zcp4c3SL0dpRYRa4lXAaSKwnkLNxxVvfHK_niXFsI?width=1368&height=2048",
        photos: [
          { src: "https://1drv.ms/i/c/f2f7559d0764bc0e/IQR3L1Zcp4c3SL0dpRYRa4lXAaSKwnkLNxxVvfHK_niXFsI?width=1368&height=2048", caption: "Rinkside Action — Netminder" },
          { src: "https://1drv.ms/i/c/f2f7559d0764bc0e/IQTv3laumKAbT4JR7ytVY-RKASI_Pyh75G-GWre-8RPHK-8?width=2048&height=1368", caption: "Rinkside Action — Prayer Huddle" },
          { src: "https://1drv.ms/i/c/f2f7559d0764bc0e/IQQ93IldSkSARp6SQ5BEnAUtAWQwJyYPdPM75sV9PLxsIrk?width=2048&height=1368", caption: "Rinkside Action — Puck Battle" },
          { src: "https://1drv.ms/i/c/f2f7559d0764bc0e/IQRPzW27S6VfSK2IEkGAhzoDAXZTf789SsW8-MC1d7w048M?width=2048&height=1368", caption: "Rinkside Action — Puck Pursuit" }
        ]
      },
      {
        title: "Clear & Transition",
        category: "lacrosse",
        cover: "https://picsum.photos/id/1024/800/600",
        photos: [
          { src: "https://picsum.photos/id/1024/1200/900", caption: "Clear & Transition — Midfield" },
          { src: "https://picsum.photos/id/1025/1200/900", caption: "Clear & Transition — Crease Save" }
        ]
      },
      {
        title: "Friday Night Lights",
        category: "football",
        cover: "https://picsum.photos/id/1033/800/600",
        photos: [
          { src: "https://picsum.photos/id/1033/1200/900", caption: "Friday Night Lights — Kickoff" },
          { src: "https://picsum.photos/id/1031/1200/900", caption: "Friday Night Lights — Goal Line" },
          { src: "https://picsum.photos/id/1029/1200/900", caption: "Friday Night Lights — Stadium Glow" }
        ]
      },
      {
        title: "Power Play Pressure",
        category: "hockey",
        cover: "https://picsum.photos/id/1036/800/600",
        photos: [
          { src: "https://picsum.photos/id/1036/1200/900", caption: "Power Play Pressure — Net Front" },
          { src: "https://picsum.photos/id/1037/1200/900", caption: "Power Play Pressure — Final Horn" }
        ]
      },
      {
        title: "Ride & Check",
        category: "lacrosse",
        cover: "https://picsum.photos/id/1043/800/600",
        photos: [
          { src: "https://picsum.photos/id/1043/1200/900", caption: "Ride & Check — Wing Battle" },
          { src: "https://picsum.photos/id/1044/1200/900", caption: "Ride & Check — Postgame Huddle" }
        ]
      },
      {
        title: "Fourth Quarter Drive",
        category: "football",
        cover: "https://picsum.photos/id/1067/800/600",
        photos: [
          { src: "https://picsum.photos/id/1067/1200/900", caption: "Fourth Quarter Drive — Deep Ball" },
          { src: "https://picsum.photos/id/1076/1200/900", caption: "Fourth Quarter Drive — Sideline" }
        ]
      }
    ];

    /* -----------------------------------------------------------
       2. RENDER THE PHOTO GRID
    ----------------------------------------------------------- */
    const galleryGrid = document.getElementById("gallery-grid");

    photoCollections.forEach((collection, index) => {
      const card = document.createElement("div");
      card.className = "gallery-item";
      card.setAttribute("data-category", collection.category);
      card.innerHTML = `
        <img src="${collection.cover}" alt="${collection.title}" />
        <div class="gallery-badge">${collection.photos.length} photos</div>
        <div class="gallery-overlay">
          <h3>${collection.title}</h3>
          <span>${collection.category}</span>
        </div>
      `;
      card.addEventListener("click", () => openGallery(index));
      galleryGrid.appendChild(card);
    });

    /* -----------------------------------------------------------
       3. CATEGORY FILTERING
    ----------------------------------------------------------- */
    const filterButtons = document.querySelectorAll(".filter-btn");
    const galleryItems = document.querySelectorAll(".gallery-item");

    filterButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        filterButtons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");

        const filterValue = btn.getAttribute("data-filter");
        galleryItems.forEach((item) => {
          if (filterValue === "all" || item.getAttribute("data-category") === filterValue) {
            item.style.display = "block";
          } else {
            item.style.display = "none";
          }
        });
      });
    });

    /* -----------------------------------------------------------
       4. LIGHTBOX GALLERY NAVIGATION
    ----------------------------------------------------------- */
    const lightbox = document.getElementById("lightbox");
    const lightboxImg = document.getElementById("lightbox-img");
    const lightboxCaption = document.getElementById("lightbox-caption");
    const lightboxCounter = document.getElementById("lightbox-counter");
    const lightboxClose = document.getElementById("lightbox-close");
    const prevBtn = document.getElementById("lightbox-prev");
    const nextBtn = document.getElementById("lightbox-next");

    let activePhotos = [];
    let currentIndex = 0;

    function openGallery(collectionIndex) {
      activePhotos = photoCollections[collectionIndex].photos;
      currentIndex = 0;
      updateLightbox();
      lightbox.classList.add("open");
    }

    function updateLightbox() {
      const current = activePhotos[currentIndex];
      lightboxImg.src = current.src;
      lightboxImg.alt = current.caption;
      lightboxCaption.textContent = current.caption;
      lightboxCounter.textContent = `${currentIndex + 1} / ${activePhotos.length}`;

      const showNav = activePhotos.length > 1 ? "flex" : "none";
      prevBtn.style.display = showNav;
      nextBtn.style.display = showNav;
    }

    function showPrev() {
      currentIndex = (currentIndex - 1 + activePhotos.length) % activePhotos.length;
      updateLightbox();
    }

    function showNext() {
      currentIndex = (currentIndex + 1) % activePhotos.length;
      updateLightbox();
    }

    function closeLightbox() {
      lightbox.classList.remove("open");
    }

    prevBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      showPrev();
    });
    nextBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      showNext();
    });
    lightboxClose.addEventListener("click", closeLightbox);
    lightbox.addEventListener("click", (e) => {
      if (e.target === lightbox) closeLightbox();
    });

    /* -----------------------------------------------------------
       5. VIDEO CAROUSEL ARROWS, HOVER PLAY, MUTE TOGGLE & POP-OUT
    ----------------------------------------------------------- */
    const videoTrack = document.getElementById("video-track");
    const videoPrev = document.getElementById("video-prev");
    const videoNext = document.getElementById("video-next");

    const videoModal = document.getElementById("video-modal");
    const videoModalPlayer = document.getElementById("video-modal-player");
    const videoModalTitle = document.getElementById("video-modal-title");
    const videoModalClose = document.getElementById("video-modal-close");

    function getScrollStep() {
      const firstCard = videoTrack.querySelector(".video-card");
      return firstCard ? firstCard.offsetWidth + 24 : 300;
    }

    videoPrev.addEventListener("click", () => {
      videoTrack.scrollBy({ left: -getScrollStep(), behavior: "smooth" });
    });

    videoNext.addEventListener("click", () => {
      videoTrack.scrollBy({ left: getScrollStep(), behavior: "smooth" });
    });

    function openVideoPopout(card) {
      const video = card.querySelector("video");
      const source = video.querySelector("source");
      const title = card.querySelector(".video-info h3").textContent;

      // Pause inline preview if playing
      video.pause();
      card.classList.remove("playing");

      // Load poster and source into pop-out player
      videoModalPlayer.poster = video.poster || "";
      videoModalPlayer.muted = video.muted;
      videoModalTitle.textContent = title;

      if (source && source.src) {
        videoModalPlayer.src = source.src;
        videoModalPlayer.load();
        videoModalPlayer.play().catch(() => {});
      } else {
        videoModalPlayer.removeAttribute("src");
        videoModalPlayer.load();
      }

      videoModal.classList.add("open");
    }

    function closeVideoPopout() {
      videoModal.classList.remove("open");
      videoModalPlayer.pause();
      videoModalPlayer.removeAttribute("src");
      videoModalPlayer.load();
    }

    videoModalClose.addEventListener("click", closeVideoPopout);
    videoModal.addEventListener("click", (e) => {
      if (e.target === videoModal) closeVideoPopout();
    });

    document.querySelectorAll(".video-card").forEach((card) => {
      const media = card.querySelector(".video-media");
      const video = card.querySelector("video");
      const muteBtn = card.querySelector(".mute-toggle");
      const muteLabel = card.querySelector(".mute-label");

      // Mute / Unmute toggle switch (stops click from opening pop-out)
      muteBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        const isUnmuted = !video.muted;
        video.muted = isUnmuted;
        const nowUnmuted = !video.muted;

        muteBtn.setAttribute("aria-pressed", String(nowUnmuted));
        muteLabel.textContent = nowUnmuted ? "Audio On" : "Muted";

        if (nowUnmuted && video.querySelector("source")) {
          video.play().catch(() => {});
          card.classList.add("playing");
        }
      });

      // Click video media to open pop-out window
      media.addEventListener("click", () => openVideoPopout(card));

      // Hover preview
      media.addEventListener("mouseenter", () => {
        if (video.querySelector("source")) {
          video.play().catch(() => {});
          card.classList.add("playing");
        }
      });

      media.addEventListener("mouseleave", () => {
        if (video.querySelector("source")) {
          video.pause();
          video.currentTime = 0;
          card.classList.remove("playing");
        }
      });
    });

    /* -----------------------------------------------------------
       6. GLOBAL KEYBOARD SHORTCUTS
    ----------------------------------------------------------- */
    document.addEventListener("keydown", (e) => {
      if (videoModal.classList.contains("open") && e.key === "Escape") {
        closeVideoPopout();
        return;
      }
      if (!lightbox.classList.contains("open")) return;
      if (e.key === "Escape") closeLightbox();
      if (e.key === "ArrowLeft") showPrev();
      if (e.key === "ArrowRight") showNext();
    });
  </script>

</body>
</html>

```
