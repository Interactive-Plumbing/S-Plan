<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>UK S-Plan 3D Interactive Training Rig</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #1a1d24;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: #f1f5f9;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    #canvas-container {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      touch-action: none;
    }

    .glass-panel {
      background: rgba(18, 22, 30, 0.72);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid rgba(148, 163, 184, 0.16);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
    }

    .mono {
      font-family: 'JetBrains Mono', monospace;
    }

    ::-webkit-scrollbar {
      width: 5px;
      height: 5px;
    }

    ::-webkit-scrollbar-track {
      background: rgba(15, 23, 42, 0.4);
    }

    ::-webkit-scrollbar-thumb {
      background: rgba(100, 116, 139, 0.5);
      border-radius: 9999px;
    }

    .state-btn.active {
      background: linear-gradient(135deg, #0284c7, #0369a1);
      border-color: #38bdf8;
      color: #ffffff;
      box-shadow: 0 0 14px rgba(56, 189, 248, 0.35);
    }

    .mode-tab.active {
      background: #0284c7;
      color: #ffffff;
      border-color: #38bdf8;
      box-shadow: 0 2px 10px rgba(2, 132, 199, 0.35);
    }

    .submode-btn.active {
      background: rgba(16, 185, 129, 0.2);
      border-color: #34d399;
      color: #6ee7b7;
    }
  </style>
</head>
<body>

  <!-- 3D Viewport Container -->
  <div id="canvas-container"></div>

  <!-- Safe Fallback Notice if Three.js / WebGL is Unavailable -->
  <div id="fallback-notice" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-[#1a1d24]/95">
    <div class="max-w-md w-full glass-panel rounded-2xl p-6 border border-rose-500/40 text-center space-y-3">
      <div class="w-11 h-11 mx-auto rounded-xl bg-rose-500/20 border border-rose-400/40 flex items-center justify-center text-rose-300 font-bold text-lg">
        !
      </div>
      <h2 class="text-base font-bold text-white">3D WebGL Renderer Unavailable</h2>
      <p id="fallback-reason" class="text-xs text-slate-300 leading-relaxed">
        Three.js or hardware WebGL could not be initialised in this browser context. Please check internet access for the CDN or enable WebGL acceleration.
      </p>
      <button onclick="window.location.reload()" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-xs font-semibold text-white transition">
        Retry Loading Rig
      </button>
    </div>
  </div>

  <!-- Top Header Bar -->
  <header class="fixed top-2.5 left-2.5 right-2.5 z-20 flex flex-wrap items-center justify-between gap-2 pointer-events-none">
    <div class="glass-panel rounded-xl px-2.5 py-1.5 flex items-center gap-2 pointer-events-auto">
      <div class="w-6 h-6 rounded-md bg-sky-500/20 border border-sky-400/40 flex items-center justify-center text-sky-400 font-bold text-xs">
        3D
      </div>
      <div>
        <h1 class="text-xs sm:text-sm font-bold tracking-tight text-white leading-tight">
          UK S-Plan Heating &amp; Hot Water Rig
        </h1>
        <p id="header-subtitle" class="text-[10px] text-slate-300/80 hidden lg:block">
          Click any part to inspect • Drag to orbit • Scroll/Pinch to zoom
        </p>
      </div>
    </div>

    <!-- Top Right Quick View Toggles -->
    <div class="flex items-center gap-1.5 pointer-events-auto">
      <button id="btn-open-fullscreen" onclick="openFullScreenTab()" class="glass-panel hover:bg-sky-700/80 text-[11px] sm:text-xs font-semibold px-2.5 py-1.5 rounded-xl border border-sky-400/50 text-sky-200 transition flex items-center gap-1" title="Open full screen in a new browser tab">
        <span>Full Screen</span>
        <span aria-hidden="true">↗</span>
      </button>
      <button id="btn-reset-cam" onclick="focusCamera('FULL')" class="glass-panel hover:bg-slate-800/85 text-[11px] sm:text-xs font-medium px-2.5 py-1.5 rounded-xl border border-slate-600/40 transition">
        Reset View
      </button>
      <button id="btn-xray" onclick="toggleXray()" class="glass-panel hover:bg-slate-800/85 text-[11px] sm:text-xs font-medium px-2.5 py-1.5 rounded-xl border border-slate-600/40 transition flex items-center gap-1.5">
        <span id="xray-dot" class="w-2 h-2 rounded-full bg-slate-500"></span>
        <span>X-Ray</span>
      </button>
      <button id="btn-toggle-ui" onclick="togglePanels()" class="glass-panel hover:bg-slate-800/85 text-[11px] sm:text-xs font-medium px-2.5 py-1.5 rounded-xl border border-slate-600/40 transition">
        Hide UI
      </button>
    </div>
  </header>

  <!-- Left Control Panel with 3-Mode Tab Bar -->
  <aside id="left-panel" class="fixed bottom-2.5 left-2.5 sm:top-14 sm:bottom-auto z-20 w-[calc(100%-1.25rem)] sm:w-64 max-h-[38vh] sm:max-h-[calc(100vh-4.25rem)] overflow-y-auto glass-panel rounded-2xl p-2.5 transition-all">

    <!-- Compact Panel Collapse Bar -->
    <div class="flex items-center justify-between pb-1.5 mb-2 border-b border-slate-700/50">
      <span class="text-[10px] font-bold uppercase tracking-wider text-slate-300">Rig Controls</span>
      <button id="btn-collapse-left" onclick="toggleLeftCollapse()" class="px-2 py-0.5 rounded-md bg-slate-800/80 hover:bg-slate-700 text-[10px] font-medium text-slate-200 border border-slate-600/50 transition">
        ▾ Minimize
      </button>
    </div>

    <div id="left-panel-body">
    <!-- 4-Tab Mode Switcher -->
    <div class="grid grid-cols-4 gap-1 p-0.5 rounded-xl bg-slate-900/75 border border-slate-700/60 mb-2.5">
      <button onclick="switchAppMode('SIMULATE')" id="tab-SIMULATE" class="mode-tab active py-1 px-0.5 rounded-lg text-[9.5px] font-semibold border border-transparent transition text-slate-300 hover:text-white leading-tight">
        Simulate
      </button>
      <button onclick="switchAppMode('NAMING')" id="tab-NAMING" class="mode-tab py-1 px-0.5 rounded-lg text-[9.5px] font-semibold border border-transparent transition text-slate-300 hover:text-white leading-tight">
        Name Parts
      </button>
      <button onclick="switchAppMode('BUILD')" id="tab-BUILD" class="mode-tab py-1 px-0.5 rounded-lg text-[9.5px] font-semibold border border-transparent transition text-slate-300 hover:text-white leading-tight">
        Build Rig
      </button>
      <button onclick="switchAppMode('FAULT')" id="tab-FAULT" class="mode-tab py-1 px-0.5 rounded-lg text-[9.5px] font-semibold border border-transparent transition text-slate-300 hover:text-white leading-tight">
        Faults
      </button>
    </div>

    <!-- ===================================================================== -->
    <!-- MODE 1: SIMULATE & INSPECT                                            -->
    <!-- ===================================================================== -->
    <div id="mode-view-SIMULATE">
      <div class="mb-2.5">
        <div class="flex items-center justify-between mb-1.5">
          <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400">1. Stat Demand</span>
          <span id="boiler-status-badge" class="text-[9px] mono px-1.5 py-0.5 rounded bg-slate-800/80 text-slate-400 border border-slate-700">STANDBY</span>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-1 gap-1">
          <button onclick="setSystemState('OFF')" id="state-OFF" class="state-btn text-left px-2.5 py-1.5 rounded-lg bg-slate-800/60 hover:bg-slate-800 border border-slate-700/60 text-[11px] font-medium transition">
            All Off (Standby)
          </button>
          <button onclick="setSystemState('CH')" id="state-CH" class="state-btn active text-left px-2.5 py-1.5 rounded-lg bg-slate-800/60 hover:bg-slate-800 border border-slate-700/60 text-[11px] font-medium transition">
            Heating Only (CH)
          </button>
          <button onclick="setSystemState('HW')" id="state-HW" class="state-btn text-left px-2.5 py-1.5 rounded-lg bg-slate-800/60 hover:bg-slate-800 border border-slate-700/60 text-[11px] font-medium transition">
            Hot Water Only (HW)
          </button>
          <button onclick="setSystemState('BOTH')" id="state-BOTH" class="state-btn text-left px-2.5 py-1.5 rounded-lg bg-slate-800/60 hover:bg-slate-800 border border-slate-700/60 text-[11px] font-medium transition">
            Both Calling (CH + HW)
          </button>
          <button onclick="setSystemState('OVERRUN')" id="state-OVERRUN" class="state-btn col-span-2 sm:col-span-1 text-left px-2.5 py-1.5 rounded-lg bg-slate-800/60 hover:bg-slate-800 border border-slate-700/60 text-[11px] font-medium transition">
            Pump Overrun (ABV)
          </button>
        </div>
      </div>

      <!-- Camera Presets -->
      <div class="mb-2.5 pt-2 border-t border-slate-700/50">
        <span class="block text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-1.5">2. Camera Views</span>
        <div class="grid grid-cols-2 gap-1">
          <button onclick="focusCamera('FULL')" class="px-2 py-1 rounded-lg bg-slate-800/70 hover:bg-slate-700 border border-slate-700/70 text-[10px] font-medium transition">
            Full Rig
          </button>
          <button onclick="focusCamera('PUMP_CC')" class="px-2 py-1 rounded-lg bg-slate-800/70 hover:bg-slate-700 border border-slate-700/70 text-[10px] font-medium transition">
            Pump &amp; Tees
          </button>
          <button onclick="focusCamera('VALVES')" class="px-2 py-1 rounded-lg bg-slate-800/70 hover:bg-slate-700 border border-slate-700/70 text-[10px] font-medium transition">
            Valves &amp; ABV
          </button>
          <button onclick="focusCamera('CYLINDER')" class="px-2 py-1 rounded-lg bg-slate-800/70 hover:bg-slate-700 border border-slate-700/70 text-[10px] font-medium transition">
            Cylinder &amp; F&amp;E
          </button>
        </div>
      </div>

      <!-- UK Pipe Colour Key -->
      <div class="pt-2 border-t border-slate-700/50">
        <span class="block text-[10px] font-bold uppercase tracking-wider text-slate-400 mb-1">UK Pipe Key</span>
        <div class="grid grid-cols-2 sm:grid-cols-1 gap-1 text-[10px]">
          <div class="flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background:#e65100;"></span>
            <span class="text-slate-300">Primary Flow</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background:#2e7d32;"></span>
            <span class="text-slate-300">Primary Return</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background:#0277bd;"></span>
            <span class="text-slate-300">Cold Feed / Mains</span>
          </div>
          <div class="flex items-center gap-1.5">
            <span class="w-2.5 h-2.5 rounded-sm shrink-0" style="background:#c62828;"></span>
            <span class="text-slate-300">DHW &amp; Open Vent</span>
          </div>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODE 2: NAME THE COMPONENT PRACTICE                                   -->
    <!-- ===================================================================== -->
    <div id="mode-view-NAMING" class="hidden space-y-2">
      <div>
        <span class="block text-[9px] font-bold uppercase tracking-wider text-slate-400 mb-1">Practice Style</span>
        <div class="grid grid-cols-2 gap-1">
          <button onclick="setNamingSubMode('CLICK')" id="submode-CLICK" class="submode-btn active px-2 py-1.5 rounded-lg bg-slate-800/70 border border-slate-700 text-[10px] font-semibold transition">
            Click to Identify
          </button>
          <button onclick="setNamingSubMode('MCQ')" id="submode-MCQ" class="submode-btn px-2 py-1.5 rounded-lg bg-slate-800/70 border border-slate-700 text-[10px] font-semibold transition">
            Multiple Choice
          </button>
        </div>
      </div>

      <!-- Score & Streak Bar -->
      <div class="flex items-center justify-between px-2.5 py-1.5 rounded-lg bg-slate-900/80 border border-slate-700/60 text-[11px]">
        <div>
          <span class="text-slate-400">Score:</span>
          <span id="naming-score" class="mono font-bold text-emerald-400 ml-1">0 / 0</span>
        </div>
        <div>
          <span class="text-slate-400">Streak:</span>
          <span id="naming-streak" class="mono font-bold text-amber-400 ml-1">0</span>
        </div>
        <button onclick="resetNamingProgress()" class="text-[10px] text-slate-400 hover:text-white underline">
          Reset
        </button>
      </div>

      <!-- Prompt Card -->
      <div class="p-2.5 rounded-xl bg-slate-800/65 border border-sky-500/30">
        <div class="flex items-center justify-between mb-1">
          <span id="naming-step-label" class="text-[9px] font-bold uppercase tracking-wider text-sky-400">Item 1 of 12</span>
          <button onclick="focusCamera('FULL')" class="text-[9px] text-slate-400 hover:text-white">Reset View</button>
        </div>
        <h3 id="naming-prompt-title" class="text-xs font-bold text-white leading-snug">
          Find &amp; Click: Circulating Pump
        </h3>
        <p id="naming-prompt-clue" class="text-[11px] text-slate-300 mt-1 leading-snug">
          Clue: Installed on the primary flow downstream of the close-coupled tees to drive water around the heating circuits.
        </p>

        <!-- Multiple Choice Options Container -->
        <div id="naming-mcq-options" class="hidden mt-2 space-y-1"></div>

        <!-- Feedback Message -->
        <div id="naming-feedback" class="mt-2 p-1.5 rounded-lg bg-slate-900/75 border border-slate-700/60 text-[11px] text-slate-300">
          Tap the matching 3D component on the rig to check your answer.
        </div>

        <!-- Next / Skip Controls -->
        <div class="mt-2 flex items-center justify-between gap-1.5">
          <button onclick="nextNamingQuestion(true)" class="px-2.5 py-1 rounded-lg bg-slate-700/75 hover:bg-slate-700 text-[11px] font-medium text-slate-200 border border-slate-600 transition">
            Skip
          </button>
          <button id="btn-naming-next" onclick="nextNamingQuestion(false)" class="flex-1 py-1 px-2.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-[11px] font-semibold text-white shadow transition">
            Next Component →
          </button>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODE 3: FAULT DIAGNOSIS CHALLENGE                                     -->
    <!-- ===================================================================== -->
    <div id="mode-view-FAULT" class="hidden space-y-2">
      <div class="p-2.5 rounded-xl bg-red-950/35 border border-red-500/40">
        <div class="flex items-center justify-between mb-1">
          <span class="px-1.5 py-0.5 text-[9px] font-bold uppercase tracking-wider bg-red-500/20 text-red-300 border border-red-500/40 rounded">
            Diagnostic
          </span>
          <span id="fault-score" class="text-[11px] mono text-emerald-400 font-semibold">Solved: 0</span>
        </div>
        <p id="fault-symptom" class="text-[11px] font-medium text-white leading-snug mt-1">
          Symptom loading...
        </p>
        <p id="fault-feedback" class="text-[11px] mt-1.5 p-1.5 rounded-lg bg-slate-900/75 border border-slate-700/60 text-amber-300 font-medium leading-snug">
          Inspect the 3D rig (try X-Ray mode too) and click the faulty component.
        </p>
        <div class="mt-2 flex gap-1.5">
          <button onclick="startNewFault()" class="flex-1 py-1.5 px-2.5 rounded-lg bg-red-600 hover:bg-red-500 text-[11px] font-semibold text-white transition">
            Next Fault →
          </button>
          <button onclick="focusCamera('FULL')" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-medium border border-slate-600">
            Reset
          </button>
        </div>
      </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODE 4: BUILD SYSTEM (POSITION PARTS PRACTICE)                        -->
    <!-- ===================================================================== -->
    <div id="mode-view-BUILD" class="hidden space-y-2">
      <div class="flex items-center justify-between px-2 py-1 rounded-lg bg-slate-900/80 border border-slate-700/60 text-[10px]">
        <span class="text-slate-300 font-medium">Placed: <strong id="build-placed-count" class="text-sky-400 mono">0 / 9</strong></span>
        <span class="text-slate-300 font-medium">Score: <strong id="build-score-label" class="text-emerald-400 mono">—</strong></span>
      </div>
      <!-- Prompt Card -->
      <div class="p-2.5 rounded-xl bg-slate-800/65 border border-sky-500/30">
        <div class="flex items-center justify-between mb-1">
          <span id="naming-step-label" class="text-[9px] font-bold uppercase tracking-wider text-sky-400">Item 1 of 13</span>
          <button onclick="focusCamera('FULL')" class="text-[9px] text-slate-400 hover:text-white">Reset View</button>
        </div>
        <div id="build-palette" class="grid grid-cols-2 gap-1 max-h-36 overflow-y-auto pr-0.5"></div>
      </div>

      <div id="build-feedback" class="p-2 rounded-xl bg-slate-900/80 border border-slate-700/70 text-[10.5px] text-slate-300 leading-snug max-h-32 overflow-y-auto">
        Select a component above (or drag from the palette), then click or drop onto its mounting position along the pipework.
      </div>

      <div class="flex items-center gap-1.5">
        <button onclick="checkBuildLayout()" class="flex-1 py-1.5 px-2.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-[11px] font-semibold text-white shadow transition">
          Check System Layout
        </button>
        <button onclick="resetBuildLayout()" class="px-2.5 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-[11px] font-medium text-slate-200 border border-slate-600 transition">
          Reset
        </button>
      </div>
    </div>
    </div>

  </aside>

  <!-- Right Component Inspector Card -->
  <aside id="inspector-panel" class="hidden fixed bottom-2.5 sm:bottom-auto sm:top-14 right-2.5 left-2.5 sm:left-auto z-20 sm:w-64 max-h-[38vh] sm:max-h-[calc(100vh-4.25rem)] overflow-y-auto glass-panel rounded-2xl p-2.5 border-sky-500/40 transition-all">
    <div class="flex items-start justify-between gap-1.5 pb-1.5 border-b border-slate-700/60">
      <div>
        <span id="insp-category" class="text-[9px] font-bold uppercase tracking-wider text-sky-400">Component Inspector</span>
        <h2 id="insp-title" class="text-xs sm:text-sm font-bold text-white mt-0.5 leading-snug">Select a Component</h2>
      </div>
      <div class="flex items-center gap-1 shrink-0">
        <button id="btn-collapse-insp" onclick="toggleInspectorCollapse()" class="px-1.5 py-1 rounded-md bg-slate-800/80 hover:bg-slate-700 text-slate-300 hover:text-white text-[10px] border border-slate-600/50" title="Minimize/Expand">
          ▾
        </button>
        <button onclick="closeInspector()" class="px-1.5 py-1 rounded-md bg-slate-800/80 hover:bg-slate-700 text-slate-400 hover:text-white text-[10px]">
          ✕
        </button>
      </div>
    </div>

    <div id="inspector-panel-body" class="mt-2 space-y-2 text-[11px] leading-snug">
      <div>
        <h3 class="font-semibold text-slate-300 uppercase text-[9px] tracking-wider mb-0.5">Function in S-Plan System</h3>
        <p id="insp-role" class="text-slate-300"></p>
      </div>

      <div class="p-2 rounded-lg bg-slate-900/75 border border-slate-700/60">
        <h3 class="font-semibold text-amber-400 uppercase text-[9px] tracking-wider mb-0.5">S-Plan Wiring &amp; Controls</h3>
        <p id="insp-wiring" class="text-slate-200 mono text-[10px]"></p>
      </div>

      <div class="p-2 rounded-lg bg-sky-950/35 border border-sky-500/30">
        <h3 class="font-semibold text-sky-300 uppercase text-[9px] tracking-wider mb-0.5">UK Building Regs Check</h3>
        <p id="insp-regs" class="text-slate-200"></p>
      </div>
    </div>
  </aside>

  <!-- Three.js & OrbitControls via Reliable CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

  <script>
    /**
     * Opens a clean, standalone copy of the 3D training rig in a new browser tab
     * without Google Sites' sandboxed iframe restrictions or duplicated canvas nodes.
     */
    window.openFullScreenTab = function () {
      const docClone = document.documentElement.cloneNode(true);
      const clonedCanvasContainer = docClone.querySelector('#canvas-container');
      if (clonedCanvasContainer) clonedCanvasContainer.innerHTML = '';
      const clonedFsBtn = docClone.querySelector('#btn-open-fullscreen');
      if (clonedFsBtn) clonedFsBtn.remove();

      const standaloneHtml = '<!DOCTYPE html>\n' + docClone.outerHTML;
      const blob = new Blob([standaloneHtml], { type: 'text/html;charset=utf-8' });
      const blobUrl = URL.createObjectURL(blob);
      const newTab = window.open(blobUrl, '_blank');

      if (!newTab) {
        // Fallback if pop-up blocker prevents opening a new tab
        const dataUrl = 'data:text/html;charset=utf-8,' + encodeURIComponent(standaloneHtml);
        const link = document.createElement('a');
        link.href = dataUrl;
        link.target = '_blank';
        link.rel = 'noopener noreferrer';
        document.body.appendChild(link);
        link.click();
        link.remove();
      }
    };

    /**
     * Displays a clean fallback overlay if Three.js or WebGL cannot initialise.
     * @param {string} message
     */
    function showFallback(message) {
      const el = document.getElementById('fallback-notice');
      const reason = document.getElementById('fallback-reason');
      if (reason && message) reason.textContent = message;
      if (el) el.classList.remove('hidden');
    }

    if (typeof THREE === 'undefined' || typeof THREE.OrbitControls === 'undefined') {
      showFallback('Three.js or OrbitControls failed to load from the CDN. Check your network connection and reload.');
    } else {
      try {
        initTrainingRig();
      } catch (err) {
        console.error('Failed to initialise 3D training rig:', err);
        showFallback('WebGL could not be initialised on this device or browser: ' + (err && err.message ? err.message : 'Unknown error'));
      }
    }

    function initTrainingRig() {
      // =======================================================================
      // 1. COMPONENT METADATA & SITE FAULT SCENARIOS
      // =======================================================================
      const COMPONENT_DATA = {
        boiler: {
          category: "Heat Source",
          title: "Gas System / Heat-Only Boiler",
          clue: "Primary gas-fired appliance that heats system water when triggered by a 2-port zone valve's orange switched-live wire.",
          cameraPreset: "FULL",
          role: "Heats primary system water through an internal heat exchanger when a 2-port motorised zone valve reaches full travel and closes its internal auxiliary microswitch.",
          wiring: "Switched Live (SL) fed from Orange wires of CH & HW 2-port zone valves. Permanent Live (L), Neutral (N), and Earth (E) required if boiler provides pump overrun.",
          regs: "Building Regs Part L & Gas Safe: Requires magnetic filter on return, condensate trap/termination protection, and boiler interlock so the appliance does not fire when demand is met."
        },
        magnetic_filter: {
          category: "System Protection & Water Treatment",
          title: "Magnetic System Filter",
          clue: "Fitted on the primary return just before the boiler to trap black iron oxide sludge (magnetite) and protect the heat exchanger.",
          cameraPreset: "FULL",
          role: "Captures black iron oxide sludge (magnetite) and non-magnetic debris circulating in the primary heating water before it enters and damages the boiler heat exchanger and pump.",
          wiring: "Mechanical inline hydraulic filter with full-bore brass isolation valves and manual air bleed / drain plug — no electrical wiring.",
          regs: "BS 7593:2019 & Building Regs Part L: Mandatory on new and replacement boiler installations. Must be installed on the primary return pipe upstream of the boiler with isolation valves for annual servicing."
        },
        fe_cistern: {
          category: "Open-Vented Expansion",
          title: "Feed & Expansion (F&E) Cistern",
          clue: "Elevated storage cistern with a float valve and ball that maintains static head and absorbs thermal water expansion.",
          cameraPreset: "CYLINDER",
          role: "Maintains static head pressure on the open-vented primary circuit, accommodates thermal expansion as water heats, and replenishes water via a float-operated valve and ball.",
          wiring: "Mechanical float valve & ball assembly — no electrical wiring. Must have a tight-fitting lid, breather, screened warning pipe, and thermal insulation.",
          regs: "Water Supply (Water Fittings) Regs 1999: Minimum 25mm air gap between float valve outlet and spill-over level. Open vent must rise at least 450mm above water line to prevent pumping over."
        },
        open_vent: {
          category: "Safety Relief Pipework",
          title: "Open Vent Pipe (22mm)",
          clue: "Unvalved safety pipe rising continuously from the primary flow to discharge safely over the top of the F&E cistern.",
          cameraPreset: "PUMP_CC",
          role: "Provides an unrestricted atmospheric relief path for expanding water or steam if boiler controls fail. Connects first on the rising primary flow ahead of the cold feed.",
          wiring: "Hydraulic safety pipework only. Must rise continuously without dips or air traps.",
          regs: "BS EN 12828: Minimum 22mm diameter. Must NEVER have an isolating valve fitted and must terminate at least 450mm above the F&E cistern water surface."
        },
        cold_feed: {
          category: "System Makeup Pipework",
          title: "Cold Feed Pipe (15mm)",
          clue: "Supplies makeup water from the F&E cistern into the primary flow within 150mm of the open vent tee.",
          cameraPreset: "PUMP_CC",
          role: "Replenishes water in the primary heating circuit from the F&E cistern and establishes the neutral pressure point immediately upstream of the circulating pump.",
          wiring: "Hydraulic feed pipework only (15mm copper). Connects into the primary flow close-coupled to the open vent connection on the suction side of the pump.",
          regs: "BS EN 12828 / Best Practice: Must connect within 150mm of the open vent tee so the pump does not pump over into the cistern or draw air into the circuit."
        },
        pump: {
          category: "Circulation",
          title: "Circulating Pump",
          clue: "Motorised impeller unit on the primary flow downstream of the close-coupled tees with an internal impeller visible in X-Ray mode.",
          cameraPreset: "PUMP_CC",
          role: "Circulates primary water around the heating and hot water loops. Positioned on the primary flow after the close-coupled vent and feed tees so the circuit operates under positive pressure.",
          wiring: "Energised via Switched Live from the zone valve Orange wires (or controlled via the boiler's pump overrun output).",
          regs: "ErP Directive & Manufacturer Instructions: Pump spindle must be mounted horizontally for bearing lubrication, with the flow arrow pointing away from the cold feed."
        },
        abv: {
          category: "System Protection",
          title: "Automatic Bypass Valve (ABV)",
          clue: "Spring-loaded differential pressure valve bridging flow and return to protect the pump and boiler when zone valves close.",
          cameraPreset: "VALVES",
          role: "Bridges primary flow and return. Opens automatically when differential pressure rises—such as during pump overrun or when radiator TRVs throttle back—keeping water circulating.",
          wiring: "Mechanical differential pressure valve (no wiring). Commissioned by setting the spring adjustment to match the pump head curve.",
          regs: "Building Regs Part L: Required where zone valves or TRVs can shut off flow paths, ensuring minimum boiler flow rate, preventing overheating, and reducing noise."
        },
        ch_valve: {
          category: "Motorised Control (Heating)",
          title: "CH 2-Port Motorised Zone Valve (22mm)",
          clue: "Upper spring-return motorised valve controlled by the Room Thermostat to supply the radiator circuit.",
          cameraPreset: "VALVES",
          role: "Spring-return motorised valve controlling primary flow to the central heating circuit. Opens on a heating call and springs closed when satisfied.",
          wiring: "Brown = Switched Live from Room Stat | Blue = Neutral | Green/Yellow = Earth | Grey = Permanent Live | Orange = Switched Live out to Boiler & Pump.",
          regs: "BS 7671 / Part L: Do not mount the actuator head upside down below the pipe where a gland leak could enter the motor housing. Manual lever is for filling/draining only."
        },
        hw_valve: {
          category: "Motorised Control (Hot Water)",
          title: "HW 2-Port Motorised Zone Valve (22mm)",
          clue: "Lower spring-return motorised valve controlled by the Cylinder Thermostat to heat stored domestic hot water.",
          cameraPreset: "VALVES",
          role: "Spring-return motorised valve controlling primary flow through the cylinder's indirect coil independently of central heating.",
          wiring: "Brown = Switched Live from Cylinder Stat | Blue = Neutral | Green/Yellow = Earth | Grey = Permanent Live | Orange = Switched Live out to Boiler & Pump.",
          regs: "Building Regs Part L: Cylinder thermostat should be positioned roughly one-third up the cylinder and set to 60°C–65°C for safe hot water storage and Legionella control."
        },
        radiator: {
          category: "Space Heating Load",
          title: "Central Heating Radiator",
          clue: "Wall-mounted heat emitter fitted with a TRV on the flow and a lockshield valve on the return.",
          cameraPreset: "FULL",
          role: "Emits heat into the room via convection and radiation. Fitted with a Thermostatic Radiator Valve (TRV) on the flow and a lockshield valve on the return for system balancing.",
          wiring: "Controlled indirectly via the Room Thermostat and CH 2-port motorised zone valve.",
          regs: "Building Regs Part L: Fit TRVs on radiators except in the reference room containing the Room Thermostat, and balance across flow and return for efficient condensing operation."
        },
        cylinder: {
          category: "Domestic Hot Water Storage",
          title: "Vented Copper Hot Water Cylinder",
          clue: "Copper storage vessel with a domed top and strapped cylinder stat storing domestic hot water.",
          cameraPreset: "CYLINDER",
          role: "Stores domestic hot water heated indirectly via an internal heat exchanger coil without mixing primary heating water with domestic water.",
          wiring: "Cylinder thermostat strapped to the outer vessel switches the HW 2-port zone valve in response to stored water temperature.",
          regs: "Building Regs Part G & Part L: Maintain thick thermal insulation, supply cold feed to the bottom boss, and rise hot draw-off/vent pipework cleanly from the top."
        },
        indirect_coil: {
          category: "Internal Heat Exchanger",
          title: "Indirect Heating Coil",
          clue: "Internal copper coil inside the cylinder that transfers heat from primary boiler water without mixing water supplies.",
          cameraPreset: "CYLINDER",
          role: "Internal copper coil inside the cylinder through which primary boiler water circulates, transferring heat to the surrounding domestic water while keeping both supplies separate.",
          wiring: "No electrical wiring. Fed via the HW 2-port motorised zone valve.",
          regs: "Part G / Water Fittings Regs: Keeps treated primary heating water separated from domestic hot water to prevent contamination."
        },
        auto_air_vent: {
          category: "Air Separation & Venting",
          title: "Automatic Air Vent (AAV)",
          clue: "Float-operated brass air release valve fitted on a tee on the primary flow just before it enters the cylinder coil.",
          cameraPreset: "CYLINDER",
          role: "Automatically purges trapped air pockets from the high point of the primary flow pipework just before it enters the cylinder's indirect coil, preventing airlocks and noisy circulation.",
          wiring: "Mechanical float-operated brass valve with dust cap — no electrical wiring. Leave the top bleed cap loosened by 1–2 turns during normal operation.",
          regs: "BS EN 12828 / Best Practice: Fit at high points where air accumulates, such as the primary flow entry into an indirect cylinder coil, with an isolation check valve for maintenance."
        }
      };

      const NAMING_COMPONENTS_ORDER = [
        'boiler',
        'magnetic_filter',
        'fe_cistern',
        'open_vent',
        'cold_feed',
        'pump',
        'abv',
        'ch_valve',
        'hw_valve',
        'auto_air_vent',
        'cylinder',
        'indirect_coil',
        'radiator'
      ];

      const FAULT_SCENARIOS = [
        {
          id: "FAULT_CLOSE_COUPLED",
          targetComponent: "cold_feed",
          symptom: "Symptom: Water is continuously overflowing ('pumping over') into the F&E cistern, causing aeration and sludge buildup in the heating system.",
          explanation: "Correct! The Cold Feed tee was moved away from the Open Vent tee so the pump creates a pressure differential that pushes water up the open vent.",
          applyVisual: () => {
            if (rigParts.coldFeedOffsetGroup) rigParts.coldFeedOffsetGroup.position.x = 1.35;
          },
          resetVisual: () => {
            if (rigParts.coldFeedOffsetGroup) rigParts.coldFeedOffsetGroup.position.x = 0;
          }
        },
        {
          id: "FAULT_CH_VALVE_REVERSED",
          targetComponent: "ch_valve",
          symptom: "Symptom: Water hammer and chattering occur when the heating shuts down, and the CH zone valve does not close cleanly against flow.",
          explanation: "Spot on! The CH 2-Port Motorised Zone Valve is fitted backwards against the flow direction arrow on the valve body.",
          applyVisual: () => {
            if (rigParts.chValveBody) rigParts.chValveBody.rotation.y = Math.PI;
          },
          resetVisual: () => {
            if (rigParts.chValveBody) rigParts.chValveBody.rotation.y = 0;
          }
        },
        {
          id: "FAULT_ABV_JAMMED",
          targetComponent: "abv",
          symptom: "Symptom: The boiler locks out on high limit / low flow during pump overrun right after both 2-port zone valves close.",
          explanation: "Well diagnosed! The Automatic Bypass Valve (ABV) is jammed/locked shut, leaving no bypass route when both zone valves close during pump overrun.",
          applyVisual: () => {
            if (rigParts.abvCap) rigParts.abvCap.material.color.setHex(0xff1744);
          },
          resetVisual: () => {
            if (rigParts.abvCap) rigParts.abvCap.material.color.setHex(0x0284c7);
          }
        },
        {
          id: "FAULT_CYLINDER_COIL",
          targetComponent: "cylinder",
          symptom: "Symptom: Hot water takes too long to recover, gravity heat transfer occurs when heating runs, and air pockets form at the cylinder coil.",
          explanation: "Correct! The primary flow and return connections to the cylinder's indirect coil are reversed.",
          applyVisual: () => {
            if (rigParts.cylFlowStub) rigParts.cylFlowStub.material.color.setHex(0x2e7d32);
            if (rigParts.cylRetStub) rigParts.cylRetStub.material.color.setHex(0xe65100);
          },
          resetVisual: () => {
            if (rigParts.cylFlowStub) rigParts.cylFlowStub.material.color.setHex(0xe65100);
            if (rigParts.cylRetStub) rigParts.cylRetStub.material.color.setHex(0x2e7d32);
          }
        }
      ];

      // =======================================================================
      // 2. THREE.JS SCENE, LIGHTING & ORBIT CONTROLS
      // =======================================================================
      const container = document.getElementById('canvas-container');
      const scene = new THREE.Scene();
      scene.background = new THREE.Color(0x1a1d24);
      scene.fog = new THREE.FogExp2(0x1a1d24, 0.018);

      const camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 100);
      camera.position.set(0.3, 4.1, 15.2);

      const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: "high-performance" });
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      container.appendChild(renderer.domElement);

      const controls = new THREE.OrbitControls(camera, renderer.domElement);
      controls.enableDamping = true;
      controls.dampingFactor = 0.06;
      controls.target.set(0.2, 3.1, 0);
      controls.minDistance = 3;
      controls.maxDistance = 24;
      controls.maxPolarAngle = Math.PI * 0.85;

      const hemiLight = new THREE.HemisphereLight(0xdbeafe, 0x1e293b, 0.85);
      scene.add(hemiLight);

      const dirLight = new THREE.DirectionalLight(0xffffff, 1.15);
      dirLight.position.set(6, 12, 9);
      dirLight.castShadow = true;
      dirLight.shadow.mapSize.width = 1024;
      dirLight.shadow.mapSize.height = 1024;
      scene.add(dirLight);

      const rimLight = new THREE.DirectionalLight(0x38bdf8, 0.45);
      rimLight.position.set(-8, 5, -6);
      scene.add(rimLight);

      const gridHelper = new THREE.GridHelper(22, 22, 0x334155, 0x1e293b);
      gridHelper.position.y = 0;
      scene.add(gridHelper);

      const backboardMat = new THREE.MeshStandardMaterial({ color: 0x1a222d, roughness: 0.85, metalness: 0.1 });
      const backboard = new THREE.Mesh(new THREE.BoxGeometry(12.4, 7.6, 0.18), backboardMat);
      backboard.position.set(0.2, 3.8, -0.55);
      backboard.receiveShadow = true;
      scene.add(backboard);

      // =======================================================================
      // 3. UK COLOUR-CODED MATERIALS & PIPEWORK HELPERS
      // =======================================================================
      function makeMat(colorHex, roughness = 0.42, metalness = 0.25) {
        return new THREE.MeshStandardMaterial({
          color: colorHex,
          roughness: roughness,
          metalness: metalness,
          transparent: true,
          opacity: 1.0,
          depthWrite: true
        });
      }

      const MATS = {
        boilerCase: makeMat(0xe2e8f0, 0.38, 0.25),
        copper: makeMat(0xd97706, 0.30, 0.72),
        brass: makeMat(0xeab308, 0.32, 0.78),
        silver: makeMat(0x94a3b8, 0.28, 0.82),
        darkMetal: makeMat(0x1e293b, 0.55, 0.45),
        pumpBody: makeMat(0x0f766e, 0.35, 0.55),
        radiator: makeMat(0xf8fafc, 0.35, 0.2),
        cistern: makeMat(0x1d4ed8, 0.40, 0.15),
        floatBall: makeMat(0xf59e0b, 0.35, 0.1),
        flow: makeMat(0xe65100, 0.35, 0.35),   // UK Primary Flow (Orange)
        ret: makeMat(0x2e7d32, 0.35, 0.35),    // UK Primary Return (Green)
        cold: makeMat(0x0277bd, 0.35, 0.35),   // UK Cold Feed / Mains (Blue)
        hot: makeMat(0xc62828, 0.35, 0.35),    // UK DHW Draw-off & Open Vent (Red)
        flame: new THREE.MeshBasicMaterial({ color: 0x38bdf8 })
      };

      const interactiveGroups = [];
      const rigParts = {};
      const componentGroupMap = {};

      /**
       * Registers a group and all its child meshes for click/raycast inspection.
       * @param {THREE.Group} group
       * @param {string} key
       */
      function registerComponent(group, key) {
        group.userData.componentKey = key;
        componentGroupMap[key] = group;
        group.traverse(child => {
          if (child.isMesh) {
            child.userData.componentKey = key;
            child.castShadow = true;
            child.receiveShadow = true;
          }
        });
        interactiveGroups.push(group);
        scene.add(group);
      }

      /**
       * Creates a smooth pipe run through an array of [x, y, z] coordinates.
       * @param {number[][]} points
       * @param {number} radius
       * @param {THREE.Material} material
       * @returns {THREE.Mesh}
       */
      function makePipe(points, radius, material) {
        const vectors = points.map(p => new THREE.Vector3(p[0], p[1], p[2]));
        const path = new THREE.CurvePath();
        for (let i = 0; i < vectors.length - 1; i++) {
          path.add(new THREE.LineCurve3(vectors[i], vectors[i + 1]));
        }
        const geom = new THREE.TubeGeometry(path, Math.max(12, vectors.length * 8), radius, 14, false);
        return new THREE.Mesh(geom, material);
      }

      /**
       * Creates a brass/copper pipe fitting sleeve at a coordinate.
       */
      function makeFitting(x, y, z, radius, length, axis = 'y', mat = MATS.brass) {
        const mesh = new THREE.Mesh(new THREE.CylinderGeometry(radius, radius, length, 16), mat);
        mesh.position.set(x, y, z);
        if (axis === 'x') mesh.rotation.z = Math.PI / 2;
        if (axis === 'z') mesh.rotation.x = Math.PI / 2;
        return mesh;
      }

      // =======================================================================
      // 4. BUILD 3D S-PLAN HARDWARE COMPONENTS
      // =======================================================================
      const xrayOuterMeshes = [];

      // 4A. GAS SYSTEM / HEAT-ONLY BOILER (Bottom-Left)
      const boilerGroup = new THREE.Group();
      const boilerCasing = new THREE.Mesh(new THREE.BoxGeometry(1.5, 2.2, 0.85), MATS.boilerCase);
      boilerCasing.position.set(-4.3, 1.9, 0);
      xrayOuterMeshes.push(boilerCasing);

      const boilerControlPanel = new THREE.Mesh(new THREE.BoxGeometry(1.25, 0.35, 0.06), MATS.darkMetal);
      boilerControlPanel.position.set(-4.3, 1.1, 0.43);

      const boilerDisplay = new THREE.Mesh(new THREE.PlaneGeometry(0.45, 0.16), new THREE.MeshBasicMaterial({ color: 0x0ea5e9 }));
      boilerDisplay.position.set(-4.3, 1.1, 0.465);

      // Internal Heat Exchanger & Burner (Visible in X-Ray)
      const heatExchanger = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.42, 0.9, 20), MATS.silver);
      heatExchanger.position.set(-4.3, 2.25, 0);
      const burnerFlame = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.36, 0.24, 18), MATS.flame);
      burnerFlame.position.set(-4.3, 1.68, 0);
      rigParts.burnerFlame = burnerFlame;

      // Boiler Flow & Return Stubs
      const boilerFlowStub = makePipe([[-4.0, 3.0, 0], [-4.0, 3.6, 0]], 0.075, MATS.flow);
      const boilerRetStub = makePipe([[-4.55, 1.15, 0], [-4.55, 0.8, 0], [-3.7, 0.8, 0], [-3.7, 1.15, 0], [-3.15, 1.15, 0]], 0.075, MATS.ret);

      boilerGroup.add(boilerCasing, boilerControlPanel, boilerDisplay, heatExchanger, burnerFlame, boilerFlowStub, boilerRetStub);
      registerComponent(boilerGroup, 'boiler');

      // 4B. MAGNETIC SYSTEM FILTER (On Primary Return Beside Boiler)
      const magFilterGroup = new THREE.Group();
      const filterBody = new THREE.Mesh(new THREE.CylinderGeometry(0.21, 0.21, 0.72, 20), MATS.darkMetal);
      filterBody.position.set(-2.75, 1.22, 0);
      xrayOuterMeshes.push(filterBody);

      const filterCap = new THREE.Mesh(new THREE.CylinderGeometry(0.225, 0.225, 0.12, 20), MATS.darkMetal);
      filterCap.position.set(-2.75, 1.62, 0);
      const bleedScrew = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.04, 0.08, 12), MATS.brass);
      bleedScrew.position.set(-2.75, 1.71, 0);
      const drainPlug = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 0.08, 12), MATS.brass);
      drainPlug.position.set(-2.75, 0.82, 0);

      // Internal Magnetic Sheath (Visible in X-Ray)
      const magnetCore = new THREE.Mesh(new THREE.CylinderGeometry(0.065, 0.065, 0.56, 16), MATS.silver);
      magnetCore.position.set(-2.75, 1.22, 0);

      // Isolation Valves Left & Right
      const isoLeft = makeFitting(-3.06, 1.15, 0, 0.11, 0.22, 'x', MATS.brass);
      const isoRight = makeFitting(-2.44, 1.15, 0, 0.11, 0.22, 'x', MATS.brass);
      const isoHandleL = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.16, 0.04), MATS.hot);
      isoHandleL.position.set(-3.06, 1.28, 0);
      const isoHandleR = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.16, 0.04), MATS.hot);
      isoHandleR.position.set(-2.44, 1.28, 0);

      magFilterGroup.add(filterBody, filterCap, bleedScrew, drainPlug, magnetCore, isoLeft, isoRight, isoHandleL, isoHandleR);
      registerComponent(magFilterGroup, 'magnetic_filter');

      // 4C. FEED & EXPANSION (F&E) CISTERN (Top-Right)
      const cisternGroup = new THREE.Group();
      const cisternTank = new THREE.Mesh(new THREE.BoxGeometry(1.9, 0.85, 0.95), MATS.cistern);
      cisternTank.position.set(3.8, 6.15, -0.05);
      xrayOuterMeshes.push(cisternTank);

      const cisternLid = new THREE.Mesh(new THREE.BoxGeometry(1.98, 0.07, 1.02), MATS.darkMetal);
      cisternLid.position.set(3.8, 6.6, -0.05);

      const cisternWater = new THREE.Mesh(
        new THREE.BoxGeometry(1.8, 0.45, 0.86),
        new THREE.MeshStandardMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.45, roughness: 0.1 })
      );
      cisternWater.position.set(3.8, 5.96, -0.05);

      const floatBall = new THREE.Mesh(new THREE.SphereGeometry(0.14, 16, 16), MATS.floatBall);
      floatBall.position.set(4.15, 6.22, -0.05);
      const floatArm = makePipe([[4.15, 6.22, -0.05], [4.58, 6.38, -0.05]], 0.025, MATS.brass);
      const mainsInlet = makePipe([[5.1, 6.38, -0.05], [4.58, 6.38, -0.05]], 0.05, MATS.cold);

      cisternGroup.add(cisternTank, cisternLid, cisternWater, floatBall, floatArm, mainsInlet);
      registerComponent(cisternGroup, 'fe_cistern');

      // 4D. OPEN VENT PIPE (22mm Safety Relief)
      const openVentGroup = new THREE.Group();
      const ventTee = makeFitting(-2.95, 3.6, 0, 0.105, 0.24, 'x', MATS.copper);
      const ventPipe = makePipe(
        [[-2.95, 3.6, 0], [-2.95, 6.95, 0], [3.35, 6.95, 0], [3.35, 6.45, 0]],
        0.068,
        MATS.hot
      );
      openVentGroup.add(ventTee, ventPipe);
      registerComponent(openVentGroup, 'open_vent');

      // 4E. COLD FEED PIPE (15mm Close-Coupled Makeup)
      const coldFeedGroup = new THREE.Group();
      const coldFeedOffsetGroup = new THREE.Group();
      const feedTee = makeFitting(-2.45, 3.6, 0, 0.1, 0.22, 'x', MATS.copper);
      const feedPipe = makePipe(
        [[-2.45, 3.6, 0], [-2.45, 4.9, -0.14], [3.05, 4.9, -0.14], [3.05, 5.75, -0.05]],
        0.052,
        MATS.cold
      );
      coldFeedOffsetGroup.add(feedTee, feedPipe);
      coldFeedGroup.add(coldFeedOffsetGroup);
      rigParts.coldFeedOffsetGroup = coldFeedOffsetGroup;
      registerComponent(coldFeedGroup, 'cold_feed');

      // 4F. CIRCULATING PUMP
      const pumpGroup = new THREE.Group();
      const pumpVolute = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 0.26, 22), MATS.pumpBody);
      pumpVolute.rotation.x = Math.PI / 2;
      pumpVolute.position.set(-1.9, 3.6, 0);
      xrayOuterMeshes.push(pumpVolute);

      const pumpMotor = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.22, 0.34, 20), MATS.darkMetal);
      pumpMotor.rotation.x = Math.PI / 2;
      pumpMotor.position.set(-1.9, 3.6, 0.26);

      const pumpUnionL = makeFitting(-2.22, 3.6, 0, 0.11, 0.14, 'x', MATS.brass);
      const pumpUnionR = makeFitting(-1.58, 3.6, 0, 0.11, 0.14, 'x', MATS.brass);

      // Spinning Impeller (Visible in X-Ray)
      const impellerGroup = new THREE.Group();
      impellerGroup.position.set(-1.9, 3.6, 0);
      for (let b = 0; b < 6; b++) {
        const blade = new THREE.Mesh(new THREE.BoxGeometry(0.32, 0.04, 0.08), MATS.brass);
        blade.rotation.z = (b * Math.PI) / 3;
        impellerGroup.add(blade);
      }
      rigParts.impeller = impellerGroup;

      pumpGroup.add(pumpVolute, pumpMotor, pumpUnionL, pumpUnionR, impellerGroup);
      registerComponent(pumpGroup, 'pump');

      // 4G. AUTOMATIC BYPASS VALVE (ABV)
      const abvGroup = new THREE.Group();
      const abvFlowStub = makePipe([[-1.05, 3.6, 0], [-1.05, 2.75, 0]], 0.06, MATS.flow);
      const abvRetStub = makePipe([[-1.05, 2.15, 0], [-1.05, 1.15, 0]], 0.06, MATS.ret);
      const abvBody = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.14, 0.42, 18), MATS.brass);
      abvBody.position.set(-1.05, 2.45, 0);
      const abvCap = new THREE.Mesh(new THREE.CylinderGeometry(0.16, 0.15, 0.22, 18), makeMat(0x0284c7, 0.35, 0.25));
      abvCap.position.set(-0.84, 2.45, 0);
      abvCap.rotation.z = -Math.PI / 2;
      rigParts.abvCap = abvCap;

      abvGroup.add(abvFlowStub, abvRetStub, abvBody, abvCap);
      registerComponent(abvGroup, 'abv');

      // 4H. CH 2-PORT MOTORISED ZONE VALVE (Upper Branch)
      const chValveGroup = new THREE.Group();
      const chValveBody = new THREE.Group();
      chValveBody.position.set(0.2, 4.35, 0);

      const chBrassBody = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.44, 16), MATS.brass);
      chBrassBody.rotation.z = Math.PI / 2;
      const chActuator = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.34, 0.28), MATS.silver);
      chActuator.position.set(0, 0.26, 0);
      const chLever = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.04, 0.05), MATS.flow);
      chLever.position.set(0.12, 0.14, 0.16);
      rigParts.chLever = chLever;

      chValveBody.add(chBrassBody, chActuator, chLever);
      rigParts.chValveBody = chValveBody;
      chValveGroup.add(chValveBody);
      registerComponent(chValveGroup, 'ch_valve');

      // 4I. HW 2-PORT MOTORISED ZONE VALVE (Lower Branch)
      const hwValveGroup = new THREE.Group();
      const hwValveBody = new THREE.Group();
      hwValveBody.position.set(0.2, 2.85, 0);

      const hwBrassBody = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.11, 0.44, 16), MATS.brass);
      hwBrassBody.rotation.z = Math.PI / 2;
      const hwActuator = new THREE.Mesh(new THREE.BoxGeometry(0.38, 0.34, 0.28), MATS.silver);
      hwActuator.position.set(0, 0.26, 0);
      const hwLever = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.04, 0.05), MATS.flow);
      hwLever.position.set(0.12, 0.14, 0.16);
      rigParts.hwLever = hwLever;

      hwValveBody.add(hwBrassBody, hwActuator, hwLever);
      rigParts.hwValveBody = hwValveBody;
      hwValveGroup.add(hwValveBody);
      registerComponent(hwValveGroup, 'hw_valve');

      // 4J. CENTRAL HEATING RADIATOR (Top-Middle)
      const radGroup = new THREE.Group();
      const radPanel = new THREE.Mesh(new THREE.BoxGeometry(1.9, 1.05, 0.14), MATS.radiator);
      radPanel.position.set(2.05, 4.35, 0);
      for (let f = -0.8; f <= 0.8; f += 0.16) {
        const flute = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.96, 0.16), MATS.silver);
        flute.position.set(2.05 + f, 4.35, 0);
        radGroup.add(flute);
      }
      const trvHead = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.06, 0.18, 14), MATS.radiator);
      trvHead.position.set(0.98, 4.03, 0);
      const lockshield = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 0.14, 14), MATS.brass);
      lockshield.position.set(3.12, 3.92, 0);

      radGroup.add(radPanel, trvHead, lockshield);
      registerComponent(radGroup, 'radiator');

      // 4K. VENTED COPPER HOT WATER CYLINDER (Bottom-Right)
      const cylGroup = new THREE.Group();
      const cylShell = new THREE.Mesh(new THREE.CylinderGeometry(0.68, 0.68, 2.25, 28), MATS.copper);
      cylShell.position.set(4.35, 2.35, 0);
      xrayOuterMeshes.push(cylShell);

      const cylDome = new THREE.Mesh(
        new THREE.SphereGeometry(0.68, 28, 16, 0, Math.PI * 2, 0, Math.PI / 2),
        MATS.copper
      );
      cylDome.position.set(4.35, 3.475, 0);
      xrayOuterMeshes.push(cylDome);

      const cylStat = new THREE.Mesh(new THREE.BoxGeometry(0.16, 0.26, 0.18), MATS.darkMetal);
      cylStat.position.set(3.66, 2.05, 0.15);

      const cylFlowStub = makePipe([[3.35, 2.85, 0], [3.75, 2.85, 0]], 0.068, makeMat(0xe65100, 0.35, 0.35));
      const cylRetStub = makePipe([[3.75, 1.75, 0], [3.35, 1.75, 0]], 0.068, makeMat(0x2e7d32, 0.35, 0.35));
      rigParts.cylFlowStub = cylFlowStub;
      rigParts.cylRetStub = cylRetStub;

      // Domestic Hot Water Draw-off from Cylinder Top
      const dhwDrawOff = makePipe([[4.35, 4.15, 0], [4.35, 4.75, 0], [5.45, 4.75, 0]], 0.065, MATS.hot);

      cylGroup.add(cylShell, cylDome, cylStat, cylFlowStub, cylRetStub, dhwDrawOff);
      registerComponent(cylGroup, 'cylinder');

      // 4L. INTERNAL INDIRECT HEATING COIL (Inside Cylinder)
      const coilGroup = new THREE.Group();
      const coilPoints = [];
      const turns = 5;
      for (let i = 0; i <= 60; i++) {
        const t = i / 60;
        const angle = t * turns * Math.PI * 2;
        const y = 2.85 - t * 1.1;
        coilPoints.push(new THREE.Vector3(4.35 + Math.cos(angle) * 0.42, y, Math.sin(angle) * 0.42));
      }
      const coilCurve = new THREE.CatmullRomCurve3(coilPoints);
      const coilMesh = new THREE.Mesh(new THREE.TubeGeometry(coilCurve, 72, 0.048, 12, false), MATS.copper);
      coilGroup.add(coilMesh);
      registerComponent(coilGroup, 'indirect_coil');

      // 4M. AUTOMATIC AIR VENT (AAV) ON PRIMARY FLOW BEFORE CYLINDER COIL
      const aavGroup = new THREE.Group();
      const aavTee = makeFitting(3.35, 2.85, 0, 0.095, 0.22, 'x', MATS.brass);
      const aavRiser = makePipe([[3.35, 2.85, 0], [3.35, 3.06, 0]], 0.045, MATS.brass);
      const aavBody = new THREE.Mesh(new THREE.CylinderGeometry(0.105, 0.095, 0.24, 18), MATS.brass);
      aavBody.position.set(3.35, 3.21, 0);
      const aavCap = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.035, 0.07, 14), MATS.darkMetal);
      aavCap.position.set(3.35, 3.36, 0);
      aavGroup.add(aavTee, aavRiser, aavBody, aavCap);
      registerComponent(aavGroup, 'auto_air_vent');

      // =======================================================================
      // 5. MAIN PRIMARY FLOW & RETURN PIPEWORK MANIFOLD
      // =======================================================================
      const pipeNetwork = new THREE.Group();
      // Boiler Flow to Pump & Zone Manifold Split
      pipeNetwork.add(makePipe([[-4.0, 3.6, 0], [-0.45, 3.6, 0]], 0.072, MATS.flow));
      // Zone Manifold Split to CH & HW 2-Port Valves
      pipeNetwork.add(makePipe([[-0.45, 3.6, 0], [-0.45, 4.35, 0], [-0.02, 4.35, 0]], 0.068, MATS.flow));
      pipeNetwork.add(makePipe([[-0.45, 3.6, 0], [-0.45, 2.85, 0], [-0.02, 2.85, 0]], 0.068, MATS.flow));
      // CH Valve to Radiator (Bottom-Left) & Radiator Return to Common Return
      pipeNetwork.add(makePipe([[0.42, 4.35, 0], [0.82, 4.35, 0], [0.82, 3.92, 0], [1.1, 3.92, 0]], 0.065, MATS.flow));
      pipeNetwork.add(makePipe([[3.0, 3.85, 0], [3.0, 1.15, 0]], 0.065, MATS.ret));
      // HW Valve to Cylinder Flow & Cylinder Return to Common Return
      pipeNetwork.add(makePipe([[0.42, 2.85, 0], [3.35, 2.85, 0]], 0.068, MATS.flow));
      pipeNetwork.add(makePipe([[3.35, 1.75, 0], [3.35, 1.15, 0]], 0.068, MATS.ret));
      // Common Primary Return Header to Magnetic Filter
      pipeNetwork.add(makePipe([[3.35, 1.15, 0], [-2.35, 1.15, 0]], 0.072, MATS.ret));
      scene.add(pipeNetwork);

      // Continuous bridge pipes shown only during Build Mode where removable components sit
      const buildContinuousPipes = new THREE.Group();
      buildContinuousPipes.add(makePipe([[-0.02, 4.35, 0], [0.42, 4.35, 0]], 0.068, MATS.flow));
      buildContinuousPipes.add(makePipe([[-0.02, 2.85, 0], [0.42, 2.85, 0]], 0.068, MATS.flow));
      buildContinuousPipes.add(makePipe([[-3.15, 1.15, 0], [-2.35, 1.15, 0]], 0.072, MATS.ret));
      buildContinuousPipes.visible = false;
      scene.add(buildContinuousPipes);

      // =======================================================================
      // 6. ANIMATED WATER FLOW PARTICLES & SYSTEM DEMAND STATES
      // =======================================================================
      const particleGroups = {};

      function createFlowParticles(key, points, colorHex, count = 10) {
        const vectors = points.map(p => new THREE.Vector3(p[0], p[1], p[2] + 0.14));
        const curve = new THREE.CatmullRomCurve3(vectors, false, 'catmullrom', 0.05);
        const group = new THREE.Group();
        const items = [];
        const geom = new THREE.SphereGeometry(0.088, 14, 14);
        const mat = new THREE.MeshBasicMaterial({ color: colorHex, transparent: true, opacity: 0.96, depthTest: false });

        for (let i = 0; i < count; i++) {
          const mesh = new THREE.Mesh(geom, mat);
          mesh.renderOrder = 25;
          group.add(mesh);
          items.push({ mesh, t: i / count });
        }
        group.visible = false;
        scene.add(group);
        particleGroups[key] = { group, curve, items };
      }

      createFlowParticles('MAIN_FLOW', [[-4.0, 3.0, 0], [-4.0, 3.6, 0], [-1.9, 3.6, 0], [-0.45, 3.6, 0]], 0xffb703, 12);
      createFlowParticles('CH_LOOP', [[-0.45, 3.6, 0], [-0.45, 4.35, 0], [0.82, 4.35, 0], [0.82, 3.92, 0], [1.1, 3.92, 0], [3.0, 3.85, 0], [3.0, 1.15, 0], [-2.75, 1.15, 0], [-3.7, 1.15, 0], [-3.7, 0.8, 0], [-4.55, 0.8, 0], [-4.55, 1.15, 0]], 0x38bdf8, 22);
      createFlowParticles('HW_LOOP', [[-0.45, 3.6, 0], [-0.45, 2.85, 0], [3.75, 2.85, 0], [3.75, 1.75, 0], [3.35, 1.75, 0], [3.35, 1.15, 0], [-2.75, 1.15, 0], [-3.7, 1.15, 0], [-3.7, 0.8, 0], [-4.55, 0.8, 0], [-4.55, 1.15, 0]], 0x4ade80, 22);
      createFlowParticles('ABV_LOOP', [[-1.05, 3.6, 0], [-1.05, 2.45, 0], [-1.05, 1.15, 0], [-2.75, 1.15, 0], [-3.7, 1.15, 0], [-3.7, 0.8, 0], [-4.55, 0.8, 0], [-4.55, 1.15, 0]], 0xfde047, 14);

      const coilFlowPoints = [];
      const coilFlowTurns = 5;
      for (let i = 0; i <= 60; i++) {
        const t = i / 60;
        const angle = t * coilFlowTurns * Math.PI * 2;
        const y = 2.85 - t * 1.1;
        coilFlowPoints.push([4.35 + Math.cos(angle) * 0.42, y, Math.sin(angle) * 0.42 - 0.14]);
      }
      createFlowParticles('COIL_FLOW', coilFlowPoints, 0x86efac, 14);

      let currentState = 'CH';

      /**
       * Applies visual flow particles, valve levers, and boiler/pump indicators
       * based on the active mode and selected demand state.
       * @param {string} state
       * @param {boolean} allowFlow
       */
      function applyFlowIndicators(state, allowFlow = true) {
        const effectiveState = allowFlow ? state : 'OFF';
        const chOpen = effectiveState === 'CH' || effectiveState === 'BOTH';
        const hwOpen = effectiveState === 'HW' || effectiveState === 'BOTH';
        const boilerFiring = chOpen || hwOpen;
        const pumpRunning = effectiveState !== 'OFF';

        if (rigParts.chLever) rigParts.chLever.position.x = chOpen ? -0.1 : 0.12;
        if (rigParts.hwLever) rigParts.hwLever.position.x = hwOpen ? -0.1 : 0.12;
        if (rigParts.burnerFlame) rigParts.burnerFlame.visible = boilerFiring;

        if (particleGroups.MAIN_FLOW) particleGroups.MAIN_FLOW.group.visible = pumpRunning;
        if (particleGroups.CH_LOOP) particleGroups.CH_LOOP.group.visible = chOpen;
        if (particleGroups.HW_LOOP) particleGroups.HW_LOOP.group.visible = hwOpen;
        if (particleGroups.ABV_LOOP) particleGroups.ABV_LOOP.group.visible = effectiveState === 'OVERRUN';
        if (particleGroups.COIL_FLOW) particleGroups.COIL_FLOW.group.visible = hwOpen && isXray;

        const badge = document.getElementById('boiler-status-badge');
        if (badge) {
          if (boilerFiring) {
            badge.textContent = 'FIRING';
            badge.className = 'text-[9px] mono px-1.5 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-400/40';
          } else if (effectiveState === 'OVERRUN') {
            badge.textContent = 'OVERRUN';
            badge.className = 'text-[9px] mono px-1.5 py-0.5 rounded bg-sky-500/20 text-sky-300 border border-sky-400/40';
          } else {
            badge.textContent = 'STANDBY';
            badge.className = 'text-[9px] mono px-1.5 py-0.5 rounded bg-slate-800/80 text-slate-400 border border-slate-700';
          }
        }
      }

      window.setSystemState = function (state) {
        currentState = state;
        ['OFF', 'CH', 'HW', 'BOTH', 'OVERRUN'].forEach(s => {
          const btn = document.getElementById('state-' + s);
          if (btn) btn.classList.toggle('active', s === state);
        });

        const flowAllowed = activeAppMode === 'SIMULATE' || activeAppMode === 'FAULT';
        applyFlowIndicators(currentState, flowAllowed);
      };

      // =======================================================================
      // 7. X-RAY CUTAWAY, COMPONENT HIGHLIGHT & INSPECTOR PANEL
      // =======================================================================
      let isXray = false;

      window.toggleXray = function () {
        isXray = !isXray;
        const dot = document.getElementById('xray-dot');
        if (dot) {
          dot.className = isXray
            ? 'w-2 h-2 rounded-full bg-sky-400 shadow-[0_0_8px_#38bdf8]'
            : 'w-2 h-2 rounded-full bg-slate-500';
        }
        xrayOuterMeshes.forEach(mesh => {
          if (mesh.material) {
            mesh.material.opacity = isXray ? 0.22 : 1.0;
            mesh.material.depthWrite = !isXray;
            mesh.material.needsUpdate = true;
          }
        });
        applyFlowIndicators(currentState, activeAppMode === 'SIMULATE' || activeAppMode === 'FAULT');
      };

      let highlightTargetKey = null;
      let highlightColorHex = 0x0284c7;
      let highlightPulse = false;

      function setComponentHighlight(key, colorHex = 0x0284c7, pulse = false) {
        highlightTargetKey = key;
        highlightColorHex = colorHex;
        highlightPulse = pulse;

        interactiveGroups.forEach(grp => {
          const isMatch = grp.userData.componentKey === key;
          grp.traverse(child => {
            if (child.isMesh && child.material && child.material.emissive) {
              child.material.emissive.setHex(isMatch && !pulse ? colorHex : 0x000000);
            }
          });
        });
      }

      function openInspector(key) {
        const data = COMPONENT_DATA[key];
        const panel = document.getElementById('inspector-panel');
        if (!data || !panel) return;

        document.getElementById('insp-category').textContent = data.category;
        document.getElementById('insp-title').textContent = data.title;
        document.getElementById('insp-role').textContent = data.role;
        document.getElementById('insp-wiring').textContent = data.wiring;
        document.getElementById('insp-regs').textContent = data.regs;

        panel.classList.remove('hidden');
        const body = document.getElementById('inspector-panel-body');
        if (body) body.classList.remove('hidden');

        if (window.innerWidth < 640) {
          const leftBody = document.getElementById('left-panel-body');
          const leftBtn = document.getElementById('btn-collapse-left');
          if (leftBody && !leftBody.classList.contains('hidden')) {
            leftBody.classList.add('hidden');
            if (leftBtn) leftBtn.textContent = '▸ Expand';
          }
        }

        if (activeAppMode === 'SIMULATE') {
          setComponentHighlight(key, 0x0369a1, false);
        }
      }

      window.closeInspector = function () {
        const panel = document.getElementById('inspector-panel');
        if (panel) panel.classList.add('hidden');
        if (activeAppMode === 'SIMULATE') {
          setComponentHighlight(null);
        }
      };

      // =======================================================================
      // 8. APP MODES, RAYCASTING & NAMING / FAULT PRACTICE LOGIC
      // =======================================================================
      let activeAppMode = 'SIMULATE';
      const raycaster = new THREE.Raycaster();
      const pointer = new THREE.Vector2();
      let pointerDownPos = { x: 0, y: 0 };

      // Naming Practice State
      let namingSubMode = 'CLICK';
      let namingIndex = 0;
      let namingScore = 0;
      let namingAttempts = 0;
      let namingStreak = 0;
      let namingAnsweredCurrent = false;

      function initNamingMode() {
        namingIndex = 0;
        namingAnsweredCurrent = false;
        renderNamingQuestion();
      }

      window.setNamingSubMode = function (sub) {
        namingSubMode = sub;
        document.getElementById('submode-CLICK').classList.toggle('active', sub === 'CLICK');
        document.getElementById('submode-MCQ').classList.toggle('active', sub === 'MCQ');
        namingAnsweredCurrent = false;
        renderNamingQuestion();
      };

      window.resetNamingProgress = function () {
        namingScore = 0;
        namingAttempts = 0;
        namingStreak = 0;
        namingIndex = 0;
        namingAnsweredCurrent = false;
        updateNamingScoreUI();
        renderNamingQuestion();
      };

      function updateNamingScoreUI() {
        document.getElementById('naming-score').textContent = `${namingScore} / ${namingAttempts}`;
        document.getElementById('naming-streak').textContent = `${namingStreak}`;
      }

      function renderNamingQuestion() {
        const targetKey = NAMING_COMPONENTS_ORDER[namingIndex % NAMING_COMPONENTS_ORDER.length];
        const data = COMPONENT_DATA[targetKey];
        const stepLabel = document.getElementById('naming-step-label');
        const titleEl = document.getElementById('naming-prompt-title');
        const clueEl = document.getElementById('naming-prompt-clue');
        const mcqBox = document.getElementById('naming-mcq-options');
        const fbEl = document.getElementById('naming-feedback');

        stepLabel.textContent = `Item ${(namingIndex % NAMING_COMPONENTS_ORDER.length) + 1} of ${NAMING_COMPONENTS_ORDER.length}`;
        window.closeInspector();

        if (targetKey === 'indirect_coil' && !isXray) {
          window.toggleXray();
        }

        if (namingSubMode === 'CLICK') {
          setComponentHighlight(null);
          mcqBox.classList.add('hidden');
          titleEl.textContent = `Find & Click: ${data.title}`;
          clueEl.textContent = `Clue: ${data.clue}`;
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-slate-900/75 border border-slate-700/60 text-[11px] text-slate-300";
          fbEl.textContent = "Tap the matching 3D component on the rig to check your answer.";
        } else {
          setComponentHighlight(targetKey, 0x0284c7, true);
          window.focusCamera(data.cameraPreset || 'FULL');
          titleEl.textContent = "Identify the Highlighted Part";
          clueEl.textContent = `Function Clue: ${data.clue}`;
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-slate-900/75 border border-slate-700/60 text-[11px] text-slate-300";
          fbEl.textContent = "Choose the correct component name below:";

          const distractors = NAMING_COMPONENTS_ORDER
            .filter(k => k !== targetKey)
            .sort(() => Math.random() - 0.5)
            .slice(0, 3);
          const choices = [targetKey, ...distractors].sort(() => Math.random() - 0.5);

          mcqBox.innerHTML = '';
          mcqBox.classList.remove('hidden');
          choices.forEach(choiceKey => {
            const btn = document.createElement('button');
            btn.className = "w-full text-left px-2.5 py-1.5 rounded-lg bg-slate-900/85 hover:bg-slate-800 border border-slate-700 text-[11px] font-medium text-slate-200 transition";
            btn.textContent = COMPONENT_DATA[choiceKey].title;
            btn.onclick = () => handleNamingMcqChoice(choiceKey, btn);
            mcqBox.appendChild(btn);
          });
        }
      }

      function handleNamingRigClick(clickedKey) {
        if (namingSubMode !== 'CLICK') return;
        const targetKey = NAMING_COMPONENTS_ORDER[namingIndex % NAMING_COMPONENTS_ORDER.length];
        const fbEl = document.getElementById('naming-feedback');

        if (!namingAnsweredCurrent) {
          namingAttempts++;
        }

        if (clickedKey === targetKey) {
          if (!namingAnsweredCurrent) {
            namingScore++;
            namingStreak++;
            namingAnsweredCurrent = true;
          }
          updateNamingScoreUI();
          setComponentHighlight(targetKey, 0x059669, false);
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-emerald-950/65 border border-emerald-500/50 text-[11px] text-emerald-300 font-semibold";
          fbEl.textContent = `Correct! That is the ${COMPONENT_DATA[targetKey].title}.`;
          openInspector(targetKey);
        } else {
          namingStreak = 0;
          updateNamingScoreUI();
          setComponentHighlight(clickedKey, 0xb91c1c, false);
          const wrongTitle = COMPONENT_DATA[clickedKey]?.title || clickedKey;
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-rose-950/65 border border-rose-500/50 text-[11px] text-rose-300 font-medium";
          fbEl.textContent = `Not quite — you clicked "${wrongTitle}". Try again!`;
        }
      }

      function handleNamingMcqChoice(choiceKey, btnEl) {
        const targetKey = NAMING_COMPONENTS_ORDER[namingIndex % NAMING_COMPONENTS_ORDER.length];
        const fbEl = document.getElementById('naming-feedback');

        if (!namingAnsweredCurrent) {
          namingAttempts++;
        }

        if (choiceKey === targetKey) {
          if (!namingAnsweredCurrent) {
            namingScore++;
            namingStreak++;
            namingAnsweredCurrent = true;
          }
          updateNamingScoreUI();
          btnEl.className = "w-full text-left px-2.5 py-1.5 rounded-lg bg-emerald-900/75 border border-emerald-400 text-[11px] font-semibold text-emerald-200";
          setComponentHighlight(targetKey, 0x059669, false);
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-emerald-950/65 border border-emerald-500/50 text-[11px] text-emerald-300 font-semibold";
          fbEl.textContent = `Spot on! ${COMPONENT_DATA[targetKey].title} unlocked.`;
          openInspector(targetKey);
        } else {
          namingStreak = 0;
          updateNamingScoreUI();
          btnEl.className = "w-full text-left px-2.5 py-1.5 rounded-lg bg-rose-950/75 border border-rose-500 text-[11px] text-rose-300";
          fbEl.className = "mt-2 p-1.5 rounded-lg bg-rose-950/65 border border-rose-500/50 text-[11px] text-rose-300 font-medium";
          fbEl.textContent = "Incorrect label — check the pipe connections and try another option.";
        }
      }

      window.nextNamingQuestion = function (skipped) {
        if (skipped) {
          namingStreak = 0;
          updateNamingScoreUI();
        }
        namingIndex = (namingIndex + 1) % NAMING_COMPONENTS_ORDER.length;
        namingAnsweredCurrent = false;
        renderNamingQuestion();
      };

      // Fault Diagnosis State
      let currentFault = null;
      let faultIndex = 0;
      let faultScore = 0;

      window.startNewFault = function () {
        if (currentFault) currentFault.resetVisual();
        setComponentHighlight(null);
        window.closeInspector();

        currentFault = FAULT_SCENARIOS[faultIndex % FAULT_SCENARIOS.length];
        faultIndex++;
        currentFault.applyVisual();

        document.getElementById('fault-symptom').textContent = currentFault.symptom;
        const fb = document.getElementById('fault-feedback');
        fb.textContent = "Inspect the 3D rig (try X-Ray mode too) and click the faulty component.";
        fb.className = "text-[11px] mt-1.5 p-1.5 rounded-lg bg-slate-900/75 border border-slate-700/60 text-amber-300 font-medium leading-snug";
      };

      window.switchAppMode = function (mode) {
        activeAppMode = mode;
        ['SIMULATE', 'NAMING', 'BUILD', 'FAULT'].forEach(m => {
          const tab = document.getElementById('tab-' + m);
          const view = document.getElementById('mode-view-' + m);
          if (tab) tab.classList.toggle('active', m === mode);
          if (view) view.classList.toggle('hidden', m !== mode);
        });

        setComponentHighlight(null);
        window.closeInspector();

        if (currentFault) {
          currentFault.resetVisual();
          currentFault = null;
        }

        if (mode !== 'BUILD' && typeof exitBuildMode === 'function') {
          exitBuildMode();
        }

        if (mode === 'SIMULATE') {
          window.setSystemState(currentState || 'CH');
        } else if (mode === 'NAMING') {
          applyFlowIndicators('OFF', false);
          initNamingMode();
        } else if (mode === 'BUILD') {
          applyFlowIndicators('OFF', false);
          enterBuildMode();
        } else if (mode === 'FAULT') {
          window.setSystemState(currentState === 'OFF' ? 'CH' : currentState);
          window.startNewFault();
        }
      };

      // =======================================================================
      // 9. BUILD RIG MODE (INTERACTIVE COMPONENT POSITIONING)
      // =======================================================================
      const BUILD_SLOTS = [
        {
          id: 'SLOT_OPEN_VENT',
          expectedKey: 'open_vent',
          label: 'Primary Flow Rising Tee #1',
          pos: [-2.95, 3.6, 0],
          size: [0.55, 0.65, 0.55],
          ruleHint: 'Open Vent (22mm) must connect first on the rising primary flow upstream of the cold feed and pump.'
        },
        {
          id: 'SLOT_COLD_FEED',
          expectedKey: 'cold_feed',
          label: 'Primary Flow Tee #2 (≤150mm)',
          pos: [-2.45, 3.6, 0],
          size: [0.55, 0.65, 0.55],
          ruleHint: 'Cold Feed (15mm) must be close-coupled within 150mm of the open vent tee on the suction side of the pump.'
        },
        {
          id: 'SLOT_PUMP',
          expectedKey: 'pump',
          label: 'Primary Flow Downstream of Tees',
          pos: [-1.9, 3.6, 0],
          size: [0.68, 0.68, 0.68],
          ruleHint: 'Circulating Pump sits on the primary flow immediately after the close-coupled vent and feed tees.'
        },
        {
          id: 'SLOT_ABV',
          expectedKey: 'abv',
          label: 'Flow-to-Return Bypass Bridge',
          pos: [-1.05, 2.45, 0],
          size: [0.6, 1.3, 0.55],
          ruleHint: 'Automatic Bypass Valve (ABV) bridges primary flow and return upstream of the 2-port zone valves.'
        },
        {
          id: 'SLOT_CH_VALVE',
          expectedKey: 'ch_valve',
          label: 'Upper Heating Zone Branch',
          pos: [0.2, 4.35, 0],
          size: [0.65, 0.72, 0.55],
          ruleHint: 'CH 2-Port Motorised Valve controls the upper primary flow branch feeding the radiator circuit.'
        },
        {
          id: 'SLOT_HW_VALVE',
          expectedKey: 'hw_valve',
          label: 'Lower Cylinder Zone Branch',
          pos: [0.2, 2.85, 0],
          size: [0.65, 0.72, 0.55],
          ruleHint: 'HW 2-Port Motorised Valve controls the lower primary flow branch feeding the cylinder coil.'
        },
        {
          id: 'SLOT_MAG_FILTER',
          expectedKey: 'magnetic_filter',
          label: 'Primary Return Before Boiler',
          pos: [-2.75, 1.22, 0],
          size: [0.68, 0.95, 0.55],
          ruleHint: 'Magnetic System Filter must be installed on the primary return pipe just before the boiler inlet (BS 7593).'
        },
        {
          id: 'SLOT_FE_CISTERN',
          expectedKey: 'fe_cistern',
          label: 'High-Level Expansion Platform',
          pos: [3.8, 6.15, -0.05],
          size: [2.05, 1.0, 1.1],
          ruleHint: 'Feed & Expansion (F&E) Cistern must be mounted above the highest point of the primary circuit.'
        },
        {
          id: 'SLOT_AUTO_AIR_VENT',
          expectedKey: 'auto_air_vent',
          label: 'Primary Flow Before Cylinder Coil',
          pos: [3.35, 3.05, 0],
          size: [0.45, 0.65, 0.45],
          ruleHint: 'Automatic Air Vent (AAV) sits on a tee on the primary flow just before it enters the cylinder indirect coil.'
        }
      ];

      const BUILD_PART_LABELS = {
        open_vent: 'Open Vent (22mm)',
        cold_feed: 'Cold Feed (15mm)',
        pump: 'Circulating Pump',
        abv: 'Auto Bypass (ABV)',
        ch_valve: 'CH 2-Port Valve',
        hw_valve: 'HW 2-Port Valve',
        auto_air_vent: 'Auto Air Vent (AAV)',
        magnetic_filter: 'Magnetic Filter',
        fe_cistern: 'F&E Cistern'
      };

      const buildSlotMeshes = [];
      const buildSlotGroup = new THREE.Group();
      buildSlotGroup.visible = false;
      scene.add(buildSlotGroup);

      BUILD_SLOTS.forEach(slot => {
        const boxGeom = new THREE.BoxGeometry(slot.size[0], slot.size[1], slot.size[2]);
        const boxMat = new THREE.MeshBasicMaterial({
          color: 0x38bdf8,
          transparent: true,
          opacity: 0.0,
          depthWrite: false
        });
        const mesh = new THREE.Mesh(boxGeom, boxMat);
        mesh.position.set(slot.pos[0], slot.pos[1], slot.pos[2]);

        const edges = new THREE.EdgesGeometry(boxGeom);
        const lineMat = new THREE.LineBasicMaterial({
          color: 0x38bdf8,
          transparent: true,
          opacity: 0.0
        });
        const wire = new THREE.LineSegments(edges, lineMat);
        mesh.add(wire);

        mesh.userData.buildSlotId = slot.id;
        slot.mesh = mesh;
        slot.wireMat = lineMat;
        buildSlotGroup.add(mesh);
        buildSlotMeshes.push(mesh);
      });

      let selectedBuildPartKey = null;
      let draggedBuildPartKey = null;
      const buildAssignments = {}; // slotId -> componentKey

      function renderBuildPalette() {
        const palette = document.getElementById('build-palette');
        if (!palette) return;
        palette.innerHTML = '';

        const placedParts = new Set(Object.values(buildAssignments));
        Object.keys(BUILD_PART_LABELS).forEach(partKey => {
          const isPlaced = placedParts.has(partKey);
          const isSelected = selectedBuildPartKey === partKey;

          const btn = document.createElement('button');
          btn.draggable = !isPlaced;
          btn.textContent = BUILD_PART_LABELS[partKey];
          btn.className = isPlaced
            ? 'px-2 py-1.5 rounded-lg bg-slate-900/40 border border-slate-800 text-[10px] text-slate-500 line-through text-left cursor-not-allowed'
            : isSelected
              ? 'px-2 py-1.5 rounded-lg bg-sky-600 border border-sky-300 text-[10px] font-semibold text-white text-left shadow'
              : 'px-2 py-1.5 rounded-lg bg-slate-900/85 hover:bg-slate-800 border border-slate-700 text-[10px] font-medium text-slate-200 text-left transition cursor-grab';

          if (!isPlaced) {
            btn.onclick = () => {
              selectedBuildPartKey = (selectedBuildPartKey === partKey) ? null : partKey;
              updateBuildUI();
            };
            btn.ondragstart = (e) => {
              draggedBuildPartKey = partKey;
              selectedBuildPartKey = partKey;
              if (e.dataTransfer) e.dataTransfer.setData('text/plain', partKey);
              updateBuildUI();
            };
          }
          palette.appendChild(btn);
        });
      }

      function updateBuildUI() {
        const countEl = document.getElementById('build-placed-count');
        const badgeEl = document.getElementById('build-selected-badge');
        const placedCount = Object.keys(buildAssignments).length;
        if (countEl) countEl.textContent = `${placedCount} / ${BUILD_SLOTS.length}`;
        if (badgeEl) {
          badgeEl.textContent = selectedBuildPartKey ? BUILD_PART_LABELS[selectedBuildPartKey] : 'None selected';
        }
        renderBuildPalette();
      }

      function placePartInSlot(slotId, partKey) {
        const slot = BUILD_SLOTS.find(s => s.id === slotId);
        if (!slot || !partKey) return;

        // If slot already has a different component, return that old component to the palette
        const existingInSlot = buildAssignments[slotId];
        if (existingInSlot && existingInSlot !== partKey) {
          delete buildAssignments[slotId];
          if (componentGroupMap[existingInSlot]) {
            componentGroupMap[existingInSlot].position.set(0, 0, 0);
            componentGroupMap[existingInSlot].visible = false;
          }
        }

        // Remove partKey from any previous slot it occupied
        Object.keys(buildAssignments).forEach(existingSlotId => {
          if (buildAssignments[existingSlotId] === partKey) {
            delete buildAssignments[existingSlotId];
          }
        });

        buildAssignments[slotId] = partKey;

        // Position and show the 3D component at the target slot

        Object.keys(buildAssignments).forEach(existingSlotId => {
          if (buildAssignments[existingSlotId] === partKey) {
            delete buildAssignments[existingSlotId];
          }
        });

        // Hide previous component if slot was occupied
        if (buildAssignments[slotId]) {
          const prevKey = buildAssignments[slotId];
          if (componentGroupMap[prevKey]) componentGroupMap[prevKey].visible = false;
        }

        buildAssignments[slotId] = partKey;

        // Position and show the 3D component at the target slot
        const targetGroup = componentGroupMap[partKey];
        const homeSlot = BUILD_SLOTS.find(s => s.expectedKey === partKey);
        if (targetGroup && homeSlot) {
          targetGroup.position.set(
            slot.pos[0] - homeSlot.pos[0],
            slot.pos[1] - homeSlot.pos[1],
            slot.pos[2] - homeSlot.pos[2]
          );
          targetGroup.visible = true;
        }

        slot.mesh.material.color.setHex(0x38bdf8);
        slot.mesh.material.opacity = 0.0;
        slot.wireMat.color.setHex(0x38bdf8);
        slot.wireMat.opacity = 0.0;

        selectedBuildPartKey = null;
        draggedBuildPartKey = null;
        updateBuildUI();

        const fb = document.getElementById('build-feedback');
        if (fb) {
          fb.className = 'p-2 rounded-xl bg-slate-900/80 border border-slate-700/70 text-[10.5px] text-slate-200 leading-snug max-h-32 overflow-y-auto';
          fb.textContent = `Placed ${BUILD_PART_LABELS[partKey]} onto the pipework. Click a placed part to remove it or click Check System Layout.`;
        }
      }

      function removePartFromSlot(slotId) {
        const partKey = buildAssignments[slotId];
        if (!partKey) return;
        delete buildAssignments[slotId];

        const grp = componentGroupMap[partKey];
        if (grp) {
          grp.position.set(0, 0, 0);
          grp.visible = false;
        }

        const slot = BUILD_SLOTS.find(s => s.id === slotId);
        if (slot) {
          slot.mesh.material.color.setHex(0x38bdf8);
          slot.mesh.material.opacity = 0.0;
          slot.wireMat.color.setHex(0x38bdf8);
          slot.wireMat.opacity = 0.0;
        }
        updateBuildUI();
      }

      function enterBuildMode() {
        Object.keys(buildAssignments).forEach(k => delete buildAssignments[k]);
        selectedBuildPartKey = null;
        draggedBuildPartKey = null;

        BUILD_SLOTS.forEach(slot => {
          const grp = componentGroupMap[slot.expectedKey];
          if (grp) {
            grp.position.set(0, 0, 0);
            grp.visible = false;
          }
          slot.mesh.material.color.setHex(0x38bdf8);
          slot.mesh.material.opacity = 0.0;
          slot.wireMat.color.setHex(0x38bdf8);
          slot.wireMat.opacity = 0.0;
        });

        buildSlotGroup.visible = true;
        buildContinuousPipes.visible = true;
        const scoreEl = document.getElementById('build-score-label');
        if (scoreEl) scoreEl.textContent = '—';
        const fb = document.getElementById('build-feedback');
        if (fb) {
          fb.className = 'p-2 rounded-xl bg-slate-900/80 border border-slate-700/70 text-[10.5px] text-slate-300 leading-snug max-h-32 overflow-y-auto';
          fb.textContent = 'Select a component above (or drag from the palette), then click or drop onto its mounting position along the pipework.';
        }
        updateBuildUI();
        window.focusCamera('FULL');
      }

      function exitBuildMode() {
        buildSlotGroup.visible = false;
        buildContinuousPipes.visible = false;
        BUILD_SLOTS.forEach(slot => {
          const grp = componentGroupMap[slot.expectedKey];
          if (grp) {
            grp.position.set(0, 0, 0);
            grp.visible = true;
          }
        });
      }

      window.resetBuildLayout = function () {
        enterBuildMode();
      };

      window.checkBuildLayout = function () {
        let correctCount = 0;
        const errors = [];

        BUILD_SLOTS.forEach(slot => {
          const placedKey = buildAssignments[slot.id] || null;
          const isExactMatch = Boolean(placedKey && placedKey === slot.expectedKey);

          if (isExactMatch) {
            correctCount++;
            slot.mesh.material.color.setHex(0x10b981);
            slot.mesh.material.opacity = 0.22;
            slot.wireMat.color.setHex(0x34d399);
            slot.wireMat.opacity = 1.0;
          } else {
            slot.mesh.material.color.setHex(0xef4444);
            slot.mesh.material.opacity = 0.32;
            slot.wireMat.color.setHex(0xf87171);
            slot.wireMat.opacity = 1.0;

            if (placedKey) {
              const wrongPartName = BUILD_PART_LABELS[placedKey] || placedKey;
              errors.push(`• ${wrongPartName} is in the WRONG position (${slot.label}): ${slot.ruleHint}`);
            } else {
              errors.push(`• Missing component at ${slot.label}: ${slot.ruleHint}`);
            }
          }
        });

        const scoreEl = document.getElementById('build-score-label');
        if (scoreEl) scoreEl.textContent = `${correctCount} / ${BUILD_SLOTS.length}`;

        const fb = document.getElementById('build-feedback');
        if (!fb) return;

        if (correctCount === BUILD_SLOTS.length) {
          fb.className = 'p-2 rounded-xl bg-emerald-950/70 border border-emerald-500/50 text-[10.5px] text-emerald-200 leading-snug max-h-32 overflow-y-auto font-medium';
          fb.textContent = `Excellent work! All ${BUILD_SLOTS.length} S-Plan components are correctly positioned to UK Building Regulations & BS 7593 standards.`;
        } else {
          fb.className = 'p-2 rounded-xl bg-rose-950/65 border border-rose-500/50 text-[10px] text-rose-200 leading-snug max-h-32 overflow-y-auto space-y-1';
          fb.innerHTML = `<div class="font-bold text-rose-300">${correctCount}/${BUILD_SLOTS.length} Correct — Incorrect positions highlighted in red:</div>` +
            errors.map(e => `<div>${e}</div>`).join('');
        }
      };

      // Support Drag-and-Drop onto 3D Canvas in Build Mode
      renderer.domElement.addEventListener('dragover', (e) => {
        if (activeAppMode === 'BUILD') e.preventDefault();
      });

      renderer.domElement.addEventListener('drop', (e) => {
        if (activeAppMode !== 'BUILD') return;
        e.preventDefault();
        const partKey = draggedBuildPartKey || (e.dataTransfer && e.dataTransfer.getData('text/plain'));
        if (!partKey) return;

        const rect = renderer.domElement.getBoundingClientRect();
        pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
        pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;
        raycaster.setFromCamera(pointer, camera);

        const hits = raycaster.intersectObjects(buildSlotMeshes, false);
        if (hits.length > 0 && hits[0].object.userData.buildSlotId) {
          placePartInSlot(hits[0].object.userData.buildSlotId, partKey);
        }
      });

      // =======================================================================
      // 10. CAMERA PRESETS & UI PANEL COLLAPSE CONTROLS
      // =======================================================================
      const CAMERA_PRESETS = {
        FULL: { pos: [0.3, 4.1, 15.2], target: [0.2, 3.1, 0] },
        PUMP_CC: { pos: [-2.3, 4.0, 5.4], target: [-2.35, 3.65, 0] },
        VALVES: { pos: [0.0, 3.5, 5.6], target: [-0.15, 3.35, 0] },
        CYLINDER: { pos: [3.9, 4.2, 6.8], target: [3.95, 3.85, 0] }
      };

      let camAnimTarget = null;

      window.focusCamera = function (presetKey) {
        const preset = CAMERA_PRESETS[presetKey] || CAMERA_PRESETS.FULL;
        camAnimTarget = {
          pos: new THREE.Vector3(preset.pos[0], preset.pos[1], preset.pos[2]),
          target: new THREE.Vector3(preset.target[0], preset.target[1], preset.target[2])
        };
      };

      let uiHidden = false;
      window.togglePanels = function () {
        uiHidden = !uiHidden;
        const leftPanel = document.getElementById('left-panel');
        const inspPanel = document.getElementById('inspector-panel');
        const btn = document.getElementById('btn-toggle-ui');

        if (leftPanel) leftPanel.classList.toggle('hidden', uiHidden);
        if (inspPanel && uiHidden) inspPanel.classList.add('hidden');
        if (btn) btn.textContent = uiHidden ? 'Show UI' : 'Hide UI';
      };

      window.toggleLeftCollapse = function () {
        const body = document.getElementById('left-panel-body');
        const btn = document.getElementById('btn-collapse-left');
        if (!body || !btn) return;
        const willCollapse = !body.classList.contains('hidden');
        body.classList.toggle('hidden', willCollapse);
        btn.textContent = willCollapse ? '▸ Expand' : '▾ Minimize';
      };

      window.toggleInspectorCollapse = function () {
        const body = document.getElementById('inspector-panel-body');
        const btn = document.getElementById('btn-collapse-insp');
        if (!body || !btn) return;
        const willCollapse = !body.classList.contains('hidden');
        body.classList.toggle('hidden', willCollapse);
        btn.textContent = willCollapse ? '▸' : '▾';
      };

      // =======================================================================
      // 11. POINTER CLICK / TAP RAYCAST INTERACTION
      // =======================================================================
      renderer.domElement.addEventListener('pointerdown', (e) => {
        pointerDownPos = { x: e.clientX, y: e.clientY };
        camAnimTarget = null; // Cancel preset glide when user manually orbits
      });

      renderer.domElement.addEventListener('pointerup', (e) => {
        const dist = Math.hypot(e.clientX - pointerDownPos.x, e.clientY - pointerDownPos.y);
        if (dist > 6) return; // Ignore drag-orbit releases

        const rect = renderer.domElement.getBoundingClientRect();
        pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
        pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;
        raycaster.setFromCamera(pointer, camera);

        // Handle Build Rig slot clicks
        if (activeAppMode === 'BUILD') {
          const slotHits = raycaster.intersectObjects(buildSlotMeshes, false);
          if (slotHits.length > 0) {
            const slotId = slotHits[0].object.userData.buildSlotId;
            if (selectedBuildPartKey) {
              placePartInSlot(slotId, selectedBuildPartKey);
            } else if (buildAssignments[slotId]) {
              removePartFromSlot(slotId);
            }
          }
          return;
        }

        const hits = raycaster.intersectObjects(interactiveGroups, true);
        if (hits.length === 0) return;

        let clickedKey = null;
        for (let i = 0; i < hits.length; i++) {
          const candidate = hits[i].object.userData.componentKey;
          // In X-Ray mode, allow clicking through semi-transparent cylinder shell to hit indirect_coil
          if (isXray && candidate === 'cylinder' && i + 1 < hits.length && hits[i + 1].object.userData.componentKey === 'indirect_coil') {
            clickedKey = 'indirect_coil';
            break;
          }
          if (candidate) {
            clickedKey = candidate;
            break;
          }
        }

        if (!clickedKey) return;

        if (activeAppMode === 'SIMULATE') {
          openInspector(clickedKey);
        } else if (activeAppMode === 'NAMING') {
          handleNamingRigClick(clickedKey);
        } else if (activeAppMode === 'FAULT' && currentFault) {
          const fb = document.getElementById('fault-feedback');
          if (clickedKey === currentFault.targetComponent) {
            faultScore++;
            const scoreEl = document.getElementById('fault-score');
            if (scoreEl) scoreEl.textContent = `Solved: ${faultScore}`;
            setComponentHighlight(clickedKey, 0x059669, false);
            if (fb) {
              fb.className = 'text-[11px] mt-1.5 p-1.5 rounded-lg bg-emerald-950/75 border border-emerald-500/50 text-emerald-300 font-semibold leading-snug';
              fb.textContent = currentFault.explanation;
            }
            openInspector(clickedKey);
          } else {
            setComponentHighlight(clickedKey, 0xb91c1c, false);
            const clickedName = COMPONENT_DATA[clickedKey]?.title || clickedKey;
            if (fb) {
              fb.className = 'text-[11px] mt-1.5 p-1.5 rounded-lg bg-rose-950/75 border border-rose-500/50 text-rose-300 font-medium leading-snug';
              fb.textContent = `Not "${clickedName}". Re-read the symptom and check the pipework carefully.`;
            }
          }
        }
      });

      // =======================================================================
      // 12. RESIZE HANDLER & MAIN ANIMATION LOOP
      // =======================================================================
      window.addEventListener('resize', () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      const clock = new THREE.Clock();

      function animate() {
        requestAnimationFrame(animate);
        const dt = Math.min(clock.getDelta(), 0.05);
        const elapsed = clock.getElapsedTime();

        // Smooth camera preset transitions
        if (camAnimTarget) {
          camera.position.lerp(camAnimTarget.pos, 0.09);
          controls.target.lerp(camAnimTarget.target, 0.09);
          if (camera.position.distanceTo(camAnimTarget.pos) < 0.05) {
            camAnimTarget = null;
          }
        }

        // Spin pump impeller when circulating
        if (rigParts.impeller && currentState !== 'OFF' && (activeAppMode === 'SIMULATE' || activeAppMode === 'FAULT')) {
          rigParts.impeller.rotation.z -= dt * 9.5;
        }

        // Advance water flow particles along active curves
        Object.values(particleGroups).forEach(pg => {
          if (!pg.group.visible) return;
          pg.items.forEach(item => {
            item.t = (item.t + dt * 0.24) % 1;
            const pt = pg.curve.getPointAt(item.t);
            item.mesh.position.copy(pt);
          });
        });

        // Pulse highlight for Multiple Choice Naming mode
        if (highlightPulse && highlightTargetKey && componentGroupMap[highlightTargetKey]) {
          const pulseFactor = 0.45 + 0.55 * Math.sin(elapsed * 5.0);
          const col = new THREE.Color(highlightColorHex).multiplyScalar(pulseFactor);
          componentGroupMap[highlightTargetKey].traverse(child => {
            if (child.isMesh && child.material && child.material.emissive) {
              child.material.emissive.copy(col);
            }
          });
        }

        controls.update();
        renderer.render(scene, camera);
      }

      // Initialise default state and start loop
      window.setSystemState('CH');
      animate();
    }
  </script>
</body>
</html>
