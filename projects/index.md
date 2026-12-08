---
layout: page
title: "Projects & Engineering"
description: "Interactive web applications, aviation simulation, 3D elevation explorers, and open-source tools."
permalink: /projects/
hero_image: /assets/images/paragliding_dolomites_gaggle.jpg
---

<div class="projects-list">

  <!-- ================= POD RACER (GAGGLE LAB) ================= -->
  <section id="pod-racer" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Pod Racer — Interactive Paragliding Race Sim</h2>
      <div class="button-group">
        <a href="https://gaggle-lab.jbcohn.workers.dev/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🪂 Launch Pod Racer &rarr;
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        A real-time 2D/3D paragliding cross-country race simulator and tactical gaggle trainer. Fly against AI competitors or join multiplayer races over satellite terrain with live vario telemetry, dynamic thermals, speed-bar control, and XCTrack-style cockpit instruments.
      </p>
    </div>

    <div style="margin: 1.5rem 0; text-align: center;">
      <img src="{{ '/assets/images/pod_racer.png' | relative_url }}" alt="Pod Racer 3D and 2D Split-Screen Paragliding Race Simulator" style="width: 100%; max-height: 520px; object-fit: contain; background: #0b0f17; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>Split 3D &amp; 2D Tactical Views</strong>: Toggle between 3D satellite/topo terrain (with Orbit &amp; Chase cameras and 1.5&times; relief scaling), 2D turnpoint cylinder map, or side-by-side split view.</li>
        <li><strong>Real-Time Flight Deck &amp; Cockpit</strong>: Live TE vario, AGL/MSL altitude, ground/airspeed, speed-to-start, wind vector, speed-bar percentage slider, and 10:1 glide-to-goal sideview profile.</li>
        <li><strong>Thermaling &amp; Gaggle Strategy</strong>: Engage thermal mode, follow surrounding pilots in the gaggle, and race real competition tasks (including El Pe&ntilde;&oacute;n) at 1&times;–20&times; simulation speeds.</li>
        <li><strong>Multiplayer &amp; Live Scoreboard</strong>: Hosted on Cloudflare Workers with live race results, account tracking, and multiplayer sessions.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= SPELLBEE ================= -->
  <section id="spellbee" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">SpellBee — Adaptive Audio Spelling Bee</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/spelling-bee/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🐝 Launch SpellBee &rarr;
        </a>
        <a href="https://github.com/jbcohn/spelling-bee" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        An audio-first Progressive Web App (PWA) for spelling bee practice. Speaks each word aloud, checks spelling with character-by-character visual feedback, and uses an adaptive spaced-repetition algorithm to re-quiz missed words until mastered.
      </p>
    </div>

    <div style="margin: 1.5rem 0; text-align: center;">
      <img src="{{ '/assets/images/spellbee.png' | relative_url }}" alt="SpellBee Adaptive Audio Spelling Bee Practice Interface" style="width: 100%; max-height: 520px; object-fit: contain; background: #141829; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>Audio-First Practice</strong>: Web Speech Synthesis with normal and slower enunciation, example sentences, definitions, and first-letter hints.</li>
        <li><strong>Adaptive Spaced Repetition</strong>: Tracks Mastered, Learning, To Fix, and Streak metrics, immediately re-queuing missed words and requiring muscle-memory retyping.</li>
        <li><strong>Custom Word Lists &amp; Offline PWA</strong>: Includes built-in practice lists plus custom list creation, JSON import/export, and offline Service Worker support for phones and tablets.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= LITESTEP VJ ================= -->
  <section id="litestep-vj" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">LiteStep VJ — Live DJ Visualizer</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/litestep-vj/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🎛️ Launch LiteStep VJ &rarr;
        </a>
        <a href="https://github.com/jbcohn/litestep-vj" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        An audio-reactive, high-performance web-based VJ visualizer designed as an immersive live backdrop for DJ performances, concerts, and stage screens. Built with pure client-side HTML5 Canvas, Web Audio API, and Three.js WebGL with zero dependencies.
      </p>
    </div>

    <div style="margin: 1.5rem 0; text-align: center;">
      <img src="{{ '/assets/images/litestep_vj_mt_vaca.png' | relative_url }}" alt="LiteStep VJ 3D Topographic Mountain Visualizer — Mt. Vaca" style="width: 100%; max-height: 480px; object-fit: contain; background: #060812; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>5 Modular Audio-Reactive Scenes</strong>: Sacred geometry mandalas, 3D topographic ridgelines (DEMs), Michel-Lévy thin-film foam, 3D cloud-swept mountains (including Mt. Vaca, Mt. Nebo & Mt. Diablo), and authentic AIST++ liquid mocap bubble dancers.</li>
        <li><strong>Real-Time 4-Band Web Audio Engine</strong>: 1024-bin FFT spectrum analysis separating Sub, Bass, Mids, and Highs with kick drum transient detection and tap tempo sync.</li>
        <li><strong>Rear Projection Mirror Mode</strong>: Instant GPU horizontal flip (<code>X</code> key) for behind-screen projection setups while preserving cockpit HUD legibility.</li>
        <li><strong>WYSIWYG Anatomy & Choreography Studio</strong>: In-browser 3D character proportion tuner (<code>P</code> key) with 17 choreography styles and musical power-of-2 speed scaling.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= PG RACE ANALYZER ================= -->
  <section id="race-analyzer" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Paragliding Race Analyzer</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/pg-race-analyzer/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🚀 Launch Live Web App &rarr;
        </a>
        <a href="https://github.com/jbcohn/pg-race-analyzer" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        An interactive race analyzer for competition paragliding tracklogs. Visualizes GPS trajectories, task turnpoint cylinders, start gates, thermal climbs, and speed-to-fly performance breakdowns in the browser.
      </p>
    </div>

    <img src="{{ '/assets/images/pg_race_analyzer.png' | relative_url }}" alt="PG Race Analyzer Interface" style="width: 100%; border-radius: var(--radius-md); margin: 1rem 0; border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">

    <div class="readability-box">
      <ul>
        <li><strong>Turnpoint & Task Breakdown</strong>: Automatic detection of turnpoint cylinder entry/exit, start gate timing, and glide speeds.</li>
        <li><strong>Interactive Track Analysis</strong>: Color-coded climb rates, altitude profiles, and synchronized multi-pilot playback.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= PARAGLIDING TASK PLANNER ================= -->
  <section id="task-planner" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Paragliding Task Planner</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/task-planner/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🪂 Launch Task Planner &rarr;
        </a>
        <a href="https://github.com/jbcohn/task-planner" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        A fast, offline-capable Progressive Web Application (PWA) for designing, optimizing, randomizing, and sharing competition and cross-country paragliding tasks. Features CIVL-compliant WGS-84 geodesic route optimization, interactive turnpoint cylinders, constraint-based task randomization, and instant QR code export to flight instruments.
      </p>
    </div>

    <img src="{{ '/assets/images/task_planner.png' | relative_url }}" alt="Paragliding Task Planner Interface" style="width: 100%; border-radius: var(--radius-md); margin: 1rem 0; border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">

    <div class="readability-box">
      <ul>
        <li><strong>CIVL WGS-84 Geodesic Optimization</strong>: Computes exact shortest-path routes touching all cylinder perimeters on the WGS-84 ellipsoid using high-precision Vincenty geodesic mathematics.</li>
        <li><strong>Constraint-Based Task Randomizer</strong>: Multi-tier solver generates diverse competition tasks to target distance specifications while enforcing flight angles (20&deg;–160&deg;), minimum leg lengths, and route dissimilarity (&ge; 80% unique).</li>
        <li><strong>Touchpoint Route Alternatives</strong>: Click any cylinder contact point on the optimized course line to cycle through alternative catalog waypoints that maintain the identical route heading and touchpoint.</li>
        <li><strong>Flight Instrument QR & Direct Export</strong>: Instant generation of compact XCTrack Format 2 (<code>XCTSK:...</code>) QR codes for scanning directly from paper or screens, built-in camera QR scanner, and direct file download for <code>.xctsk</code> (JSON) and <code>.cup</code> (SeeYou) formats.</li>
        <li><strong>Full Offline PWA & Tile Caching</strong>: Service worker and IndexedDB area tile caching ensure complete functionality without internet on remote mountain launches.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= FLIGHT MAP STUDIO ================= -->
  <section id="flight-map-studio" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Flight Map Studio</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/flight-map-studio/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🗺️ Launch Flight Map Studio &rarr;
        </a>
        <a href="https://github.com/jbcohn/flight-map-studio" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        An interactive paragliding and hang gliding flight track visualizer and cartographic poster studio. Renders IGC GPS tracklogs over continuous 30m Digital Elevation Models (DEM) with dynamic 3D directional hillshading, customizable hypsometric color ramps, place name overlays, and high-resolution print export.
      </p>
    </div>

    <img src="{{ '/assets/images/western_us_flight_tracks_24x36_landscape_300dpi.png' | relative_url }}" alt="Western US Flight Tracks Topographic Map" style="width: 100%; border-radius: var(--radius-md); margin: 1rem 0; border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">

    <div class="readability-box">
      <ul>
        <li><strong>Continuous 30m Western US DEM</strong>: Real-time client-side tile shader computing 3D NW directional hillshading and altitude palettes directly in the browser across WA, OR, CA, NV, UT, AZ, CO, and ID.</li>
        <li><strong>Custom Track Styling & Analytics</strong>: Vibrant outer glow, continuous Turbo altitude gradients, climb/sink vario coloring, and individual flight color assignments.</li>
        <li><strong>Place Names & Reference Overlay</strong>: Interactive opacity slider for peaks, towns, and boundaries positioned beneath flight paths.</li>
        <li><strong>High-DPI Poster Studio</strong>: Multi-resolution canvas export (1&times;, 2&times;, 3&times;) generating framed, print-ready topographic flight posters.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= SOAP BUBBLE STUDIO ================= -->
  <section id="soap-bubble-studio" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Soap Bubble Surface Studio</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/Soap-Bubble-Studio/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🫧 Launch Studio &rarr;
        </a>
        <a href="https://github.com/jbcohn/Soap-Bubble-Studio" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        Real-time interactive physics engine and generative surface design studio simulating 2D foam clusters, Plateau borders, and thin-film optical iridescence directly in the browser.
      </p>
    </div>

    <div style="margin: 1.5rem 0; text-align: center;">
      <img src="{{ '/assets/images/bubble_surface_studio.png' | relative_url }}" alt="Soap Bubble Surface Studio Output" style="width: 100%; max-height: 480px; object-fit: contain; background: #060812; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>Foam Mechanics & Plateau Laws</strong>: Dual-tier spatial hash grid calculating non-linear capillary attraction, repulsion, and 120&deg; contact junction equilibrium at 60–120 FPS.</li>
        <li><strong>Michel-L&eacute;vy Optical Iridescence</strong>: Physical thin-film interference simulation with Fresnel edge reflectance and spectral wavelength mapping.</li>
        <li><strong>Interactive Fluid Tools & Audio</strong>: Swirl fluid currents, blow continuous bubble streams with a wand, pop bubbles with a needle tool, and synthesized cavity resonance audio.</li>
        <li><strong>High-DPI Master Export</strong>: Vector SVG and transparent 4500&times;5400 PNG export ready for direct-to-garment apparel printing.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= RIDGELINE 3D EXPLORER ================= -->
  <section id="ridgeline-explorer" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Ridgeline 3D Explorer</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/Ridgeline-3D-Explorer/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🏔️ Launch 3D Explorer &rarr;
        </a>
        <a href="https://github.com/jbcohn/Ridgeline-3D-Explorer" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        WebGL and 3D elevation model visualizer converting USGS Digital Elevation Model (DEM) data into customizable stacked contour lines and topographic ridgeline art for California peaks.
      </p>
    </div>

    <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
      <div>
        <img src="{{ '/assets/images/ridgeline_3d_mesh.png' | relative_url }}" alt="3D Triangulated Mesh Peak" style="width: 100%; height: 240px; object-fit: cover; background: #000; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
        <p style="font-size: 0.85rem; color: var(--text-muted); margin-top: 0.35rem; text-align: center;">Triangulated 3D terrain mesh & heatmap elevation model</p>
      </div>
      <div>
        <img src="{{ '/assets/images/dem_wireframe_black.png' | relative_url }}" alt="3D DEM Wireframe Mesh" style="width: 100%; height: 240px; object-fit: cover; background: #000; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
        <p style="font-size: 0.85rem; color: var(--text-muted); margin-top: 0.35rem; text-align: center;">3D Ridgeline views</p>
      </div>
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>3D Mesh Controls</strong>: Dynamic vertical exaggeration, line density, perspective azimuth, and lighting angles.</li>
        <li><strong>Vector Export</strong>: High-DPI export pipeline formatted for print and apparel production.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= FORM CONSTANT VISUALIZER ================= -->
  <section id="form-constants" style="margin-bottom: 3.5rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Form Constant Visualizer</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/Form-Constant-Visualizer/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🎨 Launch Visualizer &rarr;
        </a>
        <a href="https://github.com/jbcohn/Form-Constant-Visualizer" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        Real-time procedural visualizer exploring Klüver form constants, geometric mandalas, fractal patterns, and audio-reactive harmonic symmetries directly in the browser.
      </p>
    </div>

    <div style="margin: 1.5rem 0; text-align: center;">
      <img src="{{ '/assets/images/form_constant_black.png' | relative_url }}" alt="Form Constant Geometry" style="width: 100%; max-height: 480px; object-fit: contain; background: #000; border-radius: var(--radius-md); border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">
    </div>

    <div class="readability-box">
      <ul>
        <li><strong>Procedural Geometry</strong>: Interactive parameter sliders for ray counts, spiral angles, and wave frequencies.</li>
        <li><strong>Audio & Kinetic Modulation</strong>: Sound-reactive animations and real-time SVG/PNG export for artwork and apparel.</li>
      </ul>
    </div>
  </section>

  <hr>

  <!-- ================= XC SIMULATOR ================= -->
  <section id="xc-simulator" style="margin-bottom: 2rem;">
    <div style="display: flex; justify-content: space-between; align-items: baseline; flex-wrap: wrap; gap: 0.75rem; margin-bottom: 0.5rem;">
      <h2 style="margin-top: 0; border: none; padding: 0;">Paragliding XC Simulator</h2>
      <div class="button-group">
        <a href="https://jbcohn.github.io/xc-simulator/" target="_blank" rel="noopener" class="btn btn-primary" style="font-size: 0.9rem; padding: 0.45rem 0.9rem;">
          🚀 Launch Simulator &rarr;
        </a>
        <a href="https://github.com/jbcohn/xc-simulator" target="_blank" rel="noopener" class="btn btn-secondary" style="font-size: 0.85rem; padding: 0.45rem 0.75rem;">
          GitHub Source
        </a>
      </div>
    </div>

    <div class="readability-box">
      <p>
        An interactive cross-country flight planning and task scoring web application. Import GPS tracklogs (.IGC, .GPX, .KML) or interactively draw routes to calculate real-time XContest scoring, FAI triangle validation, and closing gap optimizations over high-resolution satellite maps.
      </p>
    </div>

    <img src="{{ '/assets/images/xc_simulator.png' | relative_url }}" alt="XC Simulator Interface" style="width: 100%; border-radius: var(--radius-md); margin: 1rem 0; border: 1px solid var(--border-color); box-shadow: var(--shadow-sm);">

    <div class="readability-box">
      <ul>
        <li><strong>Automatic FAI Triangle Validation</strong>: Real-time rendering of FAI turnpoint sectors ensuring shortest leg &ge; 28% perimeter constraints.</li>
        <li><strong>XContest Rules & Multipliers</strong>: Live point calculation for Free Flights (1.0 pt/km), Free Triangles (1.2–1.4 pts/km), and Closed FAI Triangles (1.6 pts/km).</li>
        <li><strong>Tracklog Import & Route Export</strong>: Load flight logs or design upcoming XC flights with interactive waypoints.</li>
      </ul>
    </div>
  </section>

</div>
