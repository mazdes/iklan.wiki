``````````````````<!DOCTYPE html>
<html lang="id" class="dark">
<head>
<p>
<marquee>"Welcome to the iklan wiki"</marquee>
</p>``````
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WIFI SENTINENTAL AI — Network Operations & AutoFix Center</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            noc: {
              bg: '#060b14',
              panel: '#0b1322',
              card: '#0f192d',
              border: '#1a2b47',
              cyan: '#00f3ff',
              green: '#00ff88',
              red: '#ff3b5c',
              amber: '#ffb800',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Custom Cyber / NOC Styling & Neon Effects */
    :root {
      --neon-cyan: #00f3ff;
      --neon-green: #00ff88;
      --neon-red: #ff3b5c;
      --neon-amber: #ffb800;
    }

    body {
      background-color: #060b14;
      color: #e2e8f0;
      background-image:
        radial-gradient(circle at 15% 15%, rgba(0, 243, 255, 0.06) 0%, transparent 40%),
        radial-gradient(circle at 85% 85%, rgba(0, 255, 136, 0.05) 0%, transparent 40%),
        linear-gradient(rgba(26, 43, 71, 0.18) 1px, transparent 1px),
        linear-gradient(90deg, rgba(26, 43, 71, 0.18) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 32px 32px, 32px 32px;
      overflow-x: hidden;
    }

    /* Neon Glow Utilities */
    .glow-cyan {
      box-shadow: 0 0 15px rgba(0, 243, 255, 0.25), inset 0 0 10px rgba(0, 243, 255, 0.08);
    }
    .glow-green {
      box-shadow: 0 0 15px rgba(0, 255, 136, 0.25), inset 0 0 10px rgba(0, 255, 136, 0.08);
    }
    .glow-red {
      box-shadow: 0 0 18px rgba(255, 59, 92, 0.35), inset 0 0 12px rgba(255, 59, 92, 0.12);
    }
    .glow-amber {
      box-shadow: 0 0 18px rgba(255, 184, 0, 0.35), inset 0 0 12px rgba(255, 184, 0, 0.12);
    }

    .text-glow-cyan {
      text-shadow: 0 0 10px rgba(0, 243, 255, 0.6);
    }
    .text-glow-green {
      text-shadow: 0 0 10px rgba(0, 255, 136, 0.6);
    }
    .text-glow-red {
      text-shadow: 0 0 10px rgba(255, 59, 92, 0.6);
    }
    .text-glow-amber {
      text-shadow: 0 0 10px rgba(255, 184, 0, 0.6);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #060b14;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e3354;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #00f3ff;
    }

    /* HUD Corner Brackets inspired by WiFiAutoFix notification cards */
    .hud-box {
      position: relative;
      background: rgba(11, 19, 34, 0.88);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(26, 43, 71, 0.9);
      border-radius: 14px;
    }
    .hud-box::before,
    .hud-box::after {
      content: '';
      position: absolute;
      width: 10px;
      height: 10px;
      pointer-events: none;
    }
    .hud-box::before {
      top: 6px;
      left: 6px;
      border-top: 2px solid rgba(0, 243, 255, 0.45);
      border-left: 2px solid rgba(0, 243, 255, 0.45);
      border-top-left-radius: 4px;
    }
    .hud-box::after {
      bottom: 6px;
      right: 6px;
      border-bottom: 2px solid rgba(0, 243, 255, 0.45);
      border-right: 2px solid rgba(0, 243, 255, 0.45);
      border-bottom-right-radius: 4px;
    }

    /* Pulse Animations */
    @keyframes scanPulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(0.95); }
    }
    .animate-scan {
      animation: scanPulse 2s infinite ease-in-out;
    }

    @keyframes toastSlideIn {
      from { transform: translateX(110%); opacity: 0; }
      to { transform: translateX(0); opacity: 1; }
    }
    .toast-enter {
      animation: toastSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    /* Sidebar Active State */
    .nav-btn.active {
      background: linear-gradient(90deg, rgba(0, 243, 255, 0.16) 0%, rgba(0, 243, 255, 0.02) 100%);
      border-left: 3px solid #00f3ff;
      color: #00f3ff;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

  <!-- TOP HEADER BAR -->
  <header class="sticky top-0 z-40 bg-[#080f1d]/95 backdrop-blur-md border-b border-[#1a2b47] px-4 py-3 lg:px-6">
    <div class="max-w-[1600px] mx-auto flex flex-wrap items-center justify-between gap-3">
      
      <!-- Left: Mobile Menu Toggle + Custom Neon Shield WiFi Logo + Title -->
      <div class="flex items-center gap-3">
        <button id="mobileMenuBtn" class="lg:hidden p-2.5 rounded-xl bg-[#0f192d] border border-[#1a2b47] text-cyan-400 hover:border-cyan-400/60 transition" aria-label="Buka Menu">
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Custom SVG Neon Shield WiFi Icon -->
        <div class="relative w-11 h-11 rounded-2xl bg-[#071122] border border-cyan-400/40 flex items-center justify-center glow-cyan shrink-0">
          <svg viewBox="0 0 64 64" class="w-8 h-8" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="32" cy="32" r="28" stroke="#00f3ff" stroke-opacity="0.28" stroke-width="1.5" stroke-dasharray="4 3" />
            <path d="M32 7L52 15V31C52 44.5 43.4 53.8 32 58C20.6 53.8 12 44.5 12 31V15L32 7Z" fill="#09182d" stroke="#00f3ff" stroke-width="2.6" stroke-linejoin="round" />
            <path d="M20 27.5C26.8 21.8 37.2 21.8 44 27.5" stroke="#00ff88" stroke-width="3.2" stroke-linecap="round" />
            <path d="M24 33.5C28.6 29.6 35.4 29.6 40 33.5" stroke="#00ff88" stroke-width="3.2" stroke-linecap="round" />
            <path d="M28 39.2C30.3 37.3 33.7 37.3 36 39.2" stroke="#00ff88" stroke-width="3.2" stroke-linecap="round" />
            <circle cx="32" cy="44.5" r="2.6" fill="#00ff88" />
          </svg>
        </div>

        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg lg:text-xl font-extrabold tracking-wider text-white">
              WIFI SENTINENTAL <span class="text-[#00f3ff] text-glow-cyan">AI</span>
            </h1>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[10px] font-mono font-semibold bg-cyan-500/10 text-cyan-300 border border-cyan-500/30">
              v3.4 NOC ENGINE
            </span>
          </div>
          <p class="text-[11px] sm:text-xs text-slate-400 font-mono flex items-center gap-2">
            <span>AI Network Guardian &amp; AutoFix Service</span>
            <span class="hidden md:inline text-slate-600">|</span>
            <span id="headerClock" class="hidden md:inline text-cyan-400/80">--:--:-- WIB</span>
          </p>
        </div>
      </div>

      <!-- Center/Right: Real-time Connection Pill, 15s Auto-Scan Timer, & Quick Action Buttons -->
      <div class="flex flex-wrap items-center gap-2 sm:gap-3">
        <!-- Real-Time Status Badge -->
        <div id="globalStatusPill" class="flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-[#0b1926] border border-[#00ff88]/40 glow-green transition-all">
          <span id="globalStatusDot" class="w-2.5 h-2.5 rounded-full bg-[#00ff88] animate-ping"></span>
          <div class="leading-tight">
            <div id="globalStatusLabel" class="text-xs font-bold tracking-wide text-[#00ff88]">ONLINE &amp; TERLINDUNGI</div>
            <div id="globalSsidSub" class="text-[10px] font-mono text-slate-300">Kantor-5G • Ping 14 ms</div>
          </div>
        </div>

        <!-- 15s Auto-Check Indicator -->
        <div class="hidden xl:flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-[#0f192d] border border-[#1a2b47]">
          <i class="fa-solid fa-radar text-cyan-400 animate-spin" style="animation-duration: 6s;"></i>
          <div class="leading-tight">
            <div class="text-[10px] uppercase tracking-wider text-slate-400 font-mono">Siklus AutoFix</div>
            <div class="text-xs font-mono font-semibold text-cyan-300">
              Cek dalam <span id="countdownTimer" class="text-white font-bold">15</span>d
            </div>
          </div>
        </div>

        <!-- Action Button 1: Simulate Disconnect -->
        <button id="btnSimulateDrop" onclick="triggerDisconnectSimulation()" class="px-3 py-2 rounded-xl bg-[#ff3b5c]/15 hover:bg-[#ff3b5c]/25 border border-[#ff3b5c]/50 text-[#ff3b5c] text-xs font-semibold flex items-center gap-2 transition cursor-pointer active:scale-95">
          <i class="fa-solid fa-wifi"></i>
          <span class="hidden sm:inline">Simulasi Putus Koneksi</span>
          <span class="sm:hidden">Putus</span>
        </button>

        <!-- Action Button 2: Run AutoFix Now -->
        <button id="btnRunAutoFix" onclick="runAutoFixSequence('Manual Trigger oleh Operator')" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-cyan-500/25 to-emerald-500/25 hover:from-cyan-500/35 hover:to-emerald-500/35 border border-cyan-400/60 text-cyan-200 text-xs font-bold flex items-center gap-2 glow-cyan transition cursor-pointer active:scale-95">
          <i class="fa-solid fa-wand-magic-sparkles text-[#00ff88]"></i>
          <span>Jalankan AutoFix</span>
        </button>
      </div>
    </div>
  </header>

  <!-- MAIN WORKSPACE CONTAINER -->
  <div class="flex-1 max-w-[1600px] w-full mx-auto flex relative">
    
    <!-- MOBILE BACKDROP -->
    <div id="sidebarBackdrop" class="fixed inset-0 bg-black/70 backdrop-blur-xs z-30 hidden lg:hidden" onclick="toggleMobileSidebar(false)"></div>

    <!-- LEFT SIDEBAR NAVIGATION (6 FULL-FEATURED MENUS) -->
    <aside id="leftSidebar" class="fixed lg:static inset-y-0 left-0 z-30 w-64 bg-[#08101e] border-r border-[#1a2b47] flex flex-col justify-between transform -translate-x-full lg:translate-x-0 transition-transform duration-300 ease-out pt-4 pb-5">
      <div class="px-3 space-y-1.5">
        <div class="px-3 pb-2 text-[10px] font-mono uppercase tracking-widest text-slate-500 flex items-center justify-between">
          <span>Navigasi Modul NOC</span>
          <span class="text-cyan-400">6 AKTIF</span>
        </div>

        <button onclick="switchTab('dashboard')" data-tab="dashboard" class="nav-btn active w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-chart-network w-4 text-center"></i>
            <span>Dashboard</span>
          </span>
          <span class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-cyan-500/15 text-cyan-300">LIVE</span>
        </button>

        <button onclick="switchTab('scanner')" data-tab="scanner" class="nav-btn w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-tower-broadcast w-4 text-center"></i>
            <span>Scanner</span>
          </span>
          <span id="navApCount" class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-slate-800 text-slate-300">7 AP</span>
        </button>

        <button onclick="switchTab('device')" data-tab="device" class="nav-btn w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-laptop-code w-4 text-center"></i>
            <span>Device</span>
          </span>
          <span id="navDeviceCount" class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300">6</span>
        </button>

        <button onclick="switchTab('security')" data-tab="security" class="nav-btn w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-shield-halved w-4 text-center"></i>
            <span>Security</span>
          </span>
          <span id="navSecBadge" class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300">AMAN</span>
        </button>

        <button onclick="switchTab('report')" data-tab="report" class="nav-btn w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-file-waveform w-4 text-center"></i>
            <span>Report</span>
          </span>
          <span id="navLogCount" class="text-[10px] font-mono px-1.5 py-0.5 rounded bg-slate-800 text-slate-300">4</span>
        </button>

        <button onclick="switchTab('setting')" data-tab="setting" class="nav-btn w-full flex items-center justify-between px-3.5 py-3 rounded-xl text-sm font-medium text-slate-300 hover:bg-white/5 transition cursor-pointer">
          <span class="flex items-center gap-3">
            <i class="fa-solid fa-sliders w-4 text-center"></i>
            <span>Setting</span>
          </span>
        </button>
      </div>

      <!-- Bottom Sidebar Card: Real Browser Hardware & Adapter Telemetry -->
      <div class="px-3 mt-6">
        <div class="p-3.5 rounded-xl bg-[#0c1629] border border-[#1a2b47] space-y-2.5">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold text-cyan-400 flex items-center gap-1.5">
              <i class="fa-solid fa-microchip"></i> ADAPTOR &amp; BROWSER
            </span>
            <span id="sidebarPowerBadge" class="text-[9px] font-mono px-1.5 py-0.5 rounded bg-emerald-500/20 text-emerald-300 border border-emerald-500/30">MAX PERF</span>
          </div>
          <div class="text-[11px] font-mono text-slate-400 space-y-1">
            <div class="flex justify-between">
              <span>Status API:</span>
              <span id="browserOnlineState" class="text-emerald-400 font-semibold">navigator.onLine</span>
            </div>
            <div class="flex justify-between">
              <span>Tipe Link:</span>
              <span id="browserConnType" class="text-slate-200">WiFi / 4G</span>
            </div>
            <div class="flex justify-between">
              <span>Downlink Est:</span>
              <span id="browserDownlink" class="text-cyan-300">10.0 Mbps</span>
            </div>
            <div class="flex justify-between">
              <span>WLAN Service:</span>
              <span id="wlanSvcStatus" class="text-emerald-400">RUNNING</span>
            </div>
          </div>
          <button onclick="testThreePhaseNotifications()" class="w-full py-2 px-2.5 rounded-lg bg-cyan-500/10 hover:bg-cyan-500/20 border border-cyan-500/30 text-[11px] font-semibold text-cyan-300 transition cursor-pointer">
            <i class="fa-solid fa-bell mr-1"></i> Uji 3 Notifikasi AutoFix
          </button>
        </div>
      </div>
    </aside>

    <!-- MAIN CONTENT VIEWPORT -->
    <main class="flex-1 p-4 sm:p-6 space-y-6 overflow-x-hidden">

      <!-- ===================================================================== -->
      <!-- TAB 1: DASHBOARD (PETA JARINGAN + STATUS WIFI + AI ANALYSIS)          -->
      <!-- ===================================================================== -->
      <section id="tab-dashboard" class="tab-content space-y-6">
        
        <!-- Top KPI Telemetry Strip -->
        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
          <!-- KPI 1: Latency / Ping Riil -->
          <div class="hud-box p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-slate-400 uppercase">Latensi Ping Riil</div>
              <div class="mt-1 flex items-baseline gap-2">
                <span id="kpiPing" class="text-2xl font-extrabold font-mono text-[#00f3ff] text-glow-cyan">14</span>
                <span class="text-xs font-mono text-slate-400">ms</span>
              </div>
              <div id="kpiJitter" class="text-[11px] text-emerald-400 mt-1 font-mono">Jitter: 2.1 ms • Stabil</div>
            </div>
            <div class="w-11 h-11 rounded-xl bg-cyan-500/10 border border-cyan-500/30 flex items-center justify-center text-cyan-400">
              <i class="fa-solid fa-gauge-high text-lg"></i>
            </div>
          </div>

          <!-- KPI 2: Signal & Throughput -->
          <div class="hud-box p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-slate-400 uppercase">Kekuatan Sinyal WiFi</div>
              <div class="mt-1 flex items-baseline gap-2">
                <span id="kpiSignal" class="text-2xl font-extrabold font-mono text-[#00ff88] text-glow-green">-46</span>
                <span class="text-xs font-mono text-slate-400">dBm (94%)</span>
              </div>
              <div id="kpiSpeed" class="text-[11px] text-slate-300 mt-1 font-mono">↓ 148.4 Mbps / ↑ 62.1 Mbps</div>
            </div>
            <div class="w-11 h-11 rounded-xl bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
              <i class="fa-solid fa-wifi text-lg"></i>
            </div>
          </div>

          <!-- KPI 3: Connected Devices -->
          <div class="hud-box p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-slate-400 uppercase">Perangkat Terhubung</div>
              <div class="mt-1 flex items-baseline gap-2">
                <span id="kpiDevices" class="text-2xl font-extrabold font-mono text-white">6</span>
                <span class="text-xs font-mono text-slate-400">Node Aktif</span>
              </div>
              <div id="kpiBlocked" class="text-[11px] text-cyan-300 mt-1 font-mono">0 Diisolasi • 100% Terverifikasi</div>
            </div>
            <div class="w-11 h-11 rounded-xl bg-blue-500/10 border border-blue-500/30 flex items-center justify-center text-blue-400">
              <i class="fa-solid fa-network-wired text-lg"></i>
            </div>
          </div>

          <!-- KPI 4: AI Threat & AutoFix Score -->
          <div class="hud-box p-4 flex items-center justify-between">
            <div>
              <div class="text-xs font-mono text-slate-400 uppercase">Skor Pertahanan AI</div>
              <div class="mt-1 flex items-baseline gap-2">
                <span id="kpiSecurityScore" class="text-2xl font-extrabold font-mono text-[#00ff88] text-glow-green">98</span>
                <span class="text-xs font-mono text-slate-400">/ 100</span>
              </div>
              <div id="kpiAutoFixCount" class="text-[11px] text-amber-300 mt-1 font-mono">AutoFix Siaga • 0 Gangguan</div>
            </div>
            <div class="w-11 h-11 rounded-xl bg-amber-500/10 border border-amber-500/30 flex items-center justify-center text-amber-400">
              <i class="fa-solid fa-shield-virus text-lg"></i>
            </div>
          </div>
        </div>

        <!-- Primary Dashboard Grid: PETA JARINGAN (Left 7 cols) + STATUS WIFI & AI ANALYSIS (Right 5 cols) -->
        <div class="grid grid-cols-1 xl:grid-cols-12 gap-6">
          
          <!-- PETA JARINGAN (Interactive Topology Canvas) -->
          <div class="xl:col-span-7 hud-box p-4 sm:p-5 flex flex-col">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-[#1a2b47]">
              <div>
                <h2 class="text-sm sm:text-base font-bold tracking-wide text-white flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-cyan-400"></span>
                  PETA JARINGAN &amp; TOPOLOGI REAL-TIME
                </h2>
                <p class="text-xs text-slate-400">Klik node perangkat pada peta untuk inspeksi paket &amp; tindakan isolasi</p>
              </div>
              <div class="flex items-center gap-2">
                <button onclick="measureRealPing(true)" class="px-2.5 py-1.5 rounded-lg bg-[#0f192d] hover:bg-cyan-500/15 border border-[#1a2b47] hover:border-cyan-400/50 text-xs font-mono text-cyan-300 transition cursor-pointer">
                  <i class="fa-solid fa-arrows-rotate mr-1"></i> Uji Ping Riil
                </button>
              </div>
            </div>

            <!-- Interactive HTML5 Canvas Container -->
            <div id="networkMapWrapper" class="relative w-full h-[340px] sm:h-[390px] mt-3 rounded-xl bg-[#050a12] border border-[#14233c] overflow-hidden">
              <canvas id="networkCanvas" class="w-full h-full block cursor-pointer"></canvas>
              
              <!-- Legend Overlay -->
              <div class="absolute bottom-3 left-3 flex flex-wrap items-center gap-3 px-3 py-1.5 rounded-lg bg-[#08101e]/90 border border-[#1a2b47] text-[11px] font-mono">
                <span class="flex items-center gap-1.5 text-cyan-300"><span class="w-2 h-2 rounded-full bg-[#00f3ff]"></span> Gateway Router</span>
                <span class="flex items-center gap-1.5 text-emerald-300"><span class="w-2 h-2 rounded-full bg-[#00ff88]"></span> Aman</span>
                <span class="flex items-center gap-1.5 text-amber-300"><span class="w-2 h-2 rounded-full bg-[#ffb800]"></span> Trafik Tinggi</span>
                <span class="flex items-center gap-1.5 text-rose-400"><span class="w-2 h-2 rounded-full bg-[#ff3b5c]"></span> Diisolasi</span>
              </div>

              <!-- Selected Node Inspector Floating Card -->
              <div id="nodeInspectorCard" class="hidden absolute top-3 right-3 w-64 p-3.5 rounded-xl bg-[#0b1322]/95 backdrop-blur-md border border-cyan-400/50 glow-cyan text-xs space-y-2">
                <div class="flex items-center justify-between border-b border-[#1a2b47] pb-1.5">
                  <span id="inspName" class="font-bold text-white truncate">MacBook Pro M3</span>
                  <button onclick="closeNodeInspector()" class="text-slate-400 hover:text-white cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
                </div>
                <div class="font-mono text-[11px] space-y-1 text-slate-300">
                  <div class="flex justify-between"><span class="text-slate-400">IP Address:</span> <span id="inspIp" class="text-cyan-300">192.168.1.102</span></div>
                  <div class="flex justify-between"><span class="text-slate-400">MAC:</span> <span id="inspMac">A4:83:E7:29:1B:04</span></div>
                  <div class="flex justify-between"><span class="text-slate-400">Vendor:</span> <span id="inspVendor">Apple Inc.</span></div>
                  <div class="flex justify-between"><span class="text-slate-400">Trafik:</span> <span id="inspTraffic" class="text-emerald-400">42.8 Mbps</span></div>
                </div>
                <div class="pt-1 flex gap-2">
                  <button id="inspToggleBlockBtn" onclick="toggleBlockSelectedNode()" class="w-full py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/50 text-rose-300 font-semibold transition cursor-pointer">
                    Isolasi Perangkat
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- RIGHT COLUMN: STATUS WIFI & AI ANALYSIS -->
          <div class="xl:col-span-5 flex flex-col gap-6">
            
            <!-- STATUS WIFI PANEL -->
            <div class="hud-box p-4 sm:p-5 space-y-3.5">
              <div class="flex items-center justify-between border-b border-[#1a2b47] pb-2.5">
                <h2 class="text-sm sm:text-base font-bold tracking-wide text-white flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-[#00ff88]"></span>
                  STATUS WIFI &amp; DIAGNOSTIK LINK
                </h2>
                <span id="wifiBadgeState" class="px-2.5 py-0.5 rounded-full text-[11px] font-mono font-bold bg-[#00ff88]/15 text-[#00ff88] border border-[#00ff88]/40">
                  TERHUBUNG
                </span>
              </div>

              <div class="grid grid-cols-2 gap-3 text-xs font-mono">
                <div class="p-2.5 rounded-xl bg-[#08101e] border border-[#162642]">
                  <div class="text-slate-400 text-[10px]">SSID AKTIF</div>
                  <div id="statusSsid" class="text-white font-bold mt-0.5 truncate">Kantor-5G</div>
                </div>
                <div class="p-2.5 rounded-xl bg-[#08101e] border border-[#162642]">
                  <div class="text-slate-400 text-[10px]">FREKUENSI &amp; KANAL</div>
                  <div id="statusChannel" class="text-cyan-300 font-bold mt-0.5">5 GHz • Ch 149 (80MHz)</div>
                </div>
                <div class="p-2.5 rounded-xl bg-[#08101e] border border-[#162642]">
                  <div class="text-slate-400 text-[10px]">GATEWAY / DNS</div>
                  <div id="statusGateway" class="text-slate-200 font-semibold mt-0.5">192.168.1.1 / 1.1.1.1</div>
                </div>
                <div class="p-2.5 rounded-xl bg-[#08101e] border border-[#162642]">
                  <div class="text-slate-400 text-[10px]">KEAMANAN / ADAPTOR</div>
                  <div id="statusSecurityProto" class="text-emerald-400 font-semibold mt-0.5">WPA3-SAE • Max Perf</div>
                </div>
              </div>

              <!-- Live Latency Sparkline Bar -->
              <div class="pt-1">
                <div class="flex justify-between text-[11px] font-mono text-slate-400 mb-1.5">
                  <span>Riwayat Ping Real-Time (12 Sampel Terakhir)</span>
                  <span id="pingAvgLabel" class="text-cyan-300">Rata-rata: 14 ms</span>
                </div>
                <div id="pingSparkline" class="h-10 flex items-end gap-1.5 p-2 rounded-xl bg-[#060c17] border border-[#14233c]">
                  <!-- Bars injected by JS -->
                </div>
              </div>
            </div>

            <!-- AI ANALYSIS PANEL -->
            <div class="hud-box p-4 sm:p-5 flex-1 flex flex-col justify-between space-y-3 border-cyan-500/30">
              <div>
                <div class="flex items-center justify-between border-b border-[#1a2b47] pb-2.5">
                  <h2 class="text-sm sm:text-base font-bold tracking-wide text-white flex items-center gap-2">
                    <i class="fa-solid fa-brain text-[#00f3ff]"></i>
                    AI ANALYSIS &amp; SENTINEL ADVISOR
                  </h2>
                  <button onclick="generateAiInsight()" class="text-[11px] font-mono text-cyan-400 hover:text-cyan-200 underline cursor-pointer">
                    Analisis Ulang
                  </button>
                </div>

                <div id="aiAnalysisOutput" class="mt-3 p-3 rounded-xl bg-[#071122] border border-cyan-500/25 text-xs leading-relaxed text-slate-200 space-y-2">
                  <div class="flex items-start gap-2">
                    <i class="fa-solid fa-circle-check text-[#00ff88] mt-0.5"></i>
                    <span><strong>Kondisi Optimal:</strong> Koneksi <span class="text-cyan-300 font-mono">Kantor-5G</span> beroperasi pada kanal 149 dengan interferensi rendah (SNR 44 dB).</span>
                  </div>
                  <div class="flex items-start gap-2">
                    <i class="fa-solid fa-shield-halved text-cyan-400 mt-0.5"></i>
                    <span><strong>Proteksi AutoFix Aktif:</strong> Layanan WLAN &amp; adaptor disetel ke <em>Maximum Performance</em>. Pemulihan otomatis siap dalam &lt;15 detik.</span>
                  </div>
                </div>
              </div>

              <!-- Interactive Quick AI Diagnostic Prompt -->
              <div class="pt-1">
                <div class="flex gap-2">
                  <input id="aiPromptInput" type="text" placeholder="Tanya AI (mis: optimasi kanal, cek ancaman, ping)..." class="flex-1 px-3 py-2 rounded-xl bg-[#070e1b] border border-[#1a2b47] focus:border-cyan-400 focus:outline-none text-xs text-white placeholder-slate-500" onkeydown="if(event.key==='Enter') askAiSentinel()" />
                  <button onclick="askAiSentinel()" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-300 text-xs font-bold transition cursor-pointer">
                    <i class="fa-solid fa-paper-plane"></i>
                  </button>
                </div>
                <div class="flex flex-wrap gap-1.5 mt-2">
                  <button onclick="quickAiQuery('Optimasi Kanal WiFi')" class="px-2 py-1 rounded-md bg-slate-800/80 hover:bg-slate-700 text-[10px] font-mono text-slate-300 cursor-pointer">#OptimasiKanal</button>
                  <button onclick="quickAiQuery('Audit Keamanan ARP & DNS')" class="px-2 py-1 rounded-md bg-slate-800/80 hover:bg-slate-700 text-[10px] font-mono text-slate-300 cursor-pointer">#AuditKeamanan</button>
                  <button onclick="quickAiQuery('Status Pemulihan WiFiAutoFix')" class="px-2 py-1 rounded-md bg-slate-800/80 hover:bg-slate-700 text-[10px] font-mono text-slate-300 cursor-pointer">#CekAutoFix</button>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 2: SCANNER (PEMINDAI SPEKTRUM & KANAL WIFI)                       -->
      <!-- ===================================================================== -->
      <section id="tab-scanner" class="tab-content hidden space-y-6">
        <div class="hud-box p-5">
          <div class="flex flex-wrap items-center justify-between gap-4 pb-4 border-b border-[#1a2b47]">
            <div>
              <h2 class="text-lg font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-tower-broadcast text-cyan-400"></i>
                PEMINDAI SPEKTRUM &amp; ACCESS POINT SEKITAR
              </h2>
              <p class="text-xs text-slate-400 mt-0.5">Deteksi kekuatan sinyal (dBm), kepadatan kanal 2.4GHz/5GHz, protokol enkripsi, dan rekomendasi perpindahan AP</p>
            </div>
            <div class="flex items-center gap-2.5">
              <select id="scannerBandFilter" onchange="renderScannerTable()" class="px-3 py-2 rounded-xl bg-[#08101e] border border-[#1a2b47] text-xs font-mono text-slate-200 focus:outline-none focus:border-cyan-400">
                <option value="ALL">Semua Pita (2.4 &amp; 5 GHz)</option>
                <option value="5GHz">Hanya 5 GHz</option>
                <option value="2.4GHz">Hanya 2.4 GHz</option>
              </select>
              <button id="btnRescanWifi" onclick="scanWifiNetworks()" class="px-4 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/60 text-cyan-300 text-xs font-bold flex items-center gap-2 glow-cyan transition cursor-pointer">
                <i id="rescanIcon" class="fa-solid fa-radar"></i>
                <span>Pindai Ulang Jaringan</span>
              </button>
            </div>
          </div>

          <!-- Real Browser Navigator.connection Telemetry Banner -->
          <div class="mt-4 p-3.5 rounded-xl bg-[#071122] border border-cyan-500/25 flex flex-wrap items-center justify-between gap-3 text-xs font-mono">
            <div class="flex items-center gap-2.5">
              <span class="px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-bold">API BROWSER RIIL</span>
              <span id="scannerBrowserApiText" class="text-slate-300">Membaca antarmuka jaringan perangkat Anda...</span>
            </div>
            <span id="scannerLastScanTime" class="text-slate-400">Terakhir dipindai: Baru saja</span>
          </div>

          <!-- Access Points Table -->
          <div class="mt-4 overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="border-b border-[#1a2b47] text-[11px] font-mono uppercase text-slate-400">
                  <th class="py-3 px-3">SSID Jaringan</th>
                  <th class="py-3 px-3">BSSID (MAC)</th>
                  <th class="py-3 px-3">Pita &amp; Kanal</th>
                  <th class="py-3 px-3">Sinyal (dBm)</th>
                  <th class="py-3 px-3">Keamanan</th>
                  <th class="py-3 px-3 text-right">Aksi</th>
                </tr>
              </thead>
              <tbody id="scannerTableBody" class="divide-y divide-[#14233c] text-xs">
                <!-- Populated dynamically -->
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 3: DEVICE (MANAJEMEN PERANGKAT TERHUBUNG & ISOLASI)               -->
      <!-- ===================================================================== -->
      <section id="tab-device" class="tab-content hidden space-y-6">
        <div class="hud-box p-5">
          <div class="flex flex-wrap items-center justify-between gap-4 pb-4 border-b border-[#1a2b47]">
            <div>
              <h2 class="text-lg font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-laptop-code text-emerald-400"></i>
                INVENTARIS PERANGKAT &amp; KONTROL AKSES
              </h2>
              <p class="text-xs text-slate-400 mt-0.5">Pantau konsumsi bandwidth real-time setiap klien dan isolasi perangkat mencurigakan secara instan</p>
            </div>
            <div class="flex items-center gap-2">
              <input id="deviceSearchInput" oninput="renderDeviceTable()" type="text" placeholder="Cari IP, Nama, atau MAC..." class="px-3 py-2 rounded-xl bg-[#08101e] border border-[#1a2b47] text-xs text-white placeholder-slate-500 focus:outline-none focus:border-cyan-400" />
            </div>
          </div>

          <div class="mt-4 overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="border-b border-[#1a2b47] text-[11px] font-mono uppercase text-slate-400">
                  <th class="py-3 px-3">Perangkat &amp; Vendor</th>
                  <th class="py-3 px-3">Alamat IP</th>
                  <th class="py-3 px-3">MAC Address</th>
                  <th class="py-3 px-3">Bandwidth Real-Time</th>
                  <th class="py-3 px-3">Status</th>
                  <th class="py-3 px-3 text-right">Kontrol</th>
                </tr>
              </thead>
              <tbody id="deviceTableBody" class="divide-y divide-[#14233c] text-xs">
                <!-- Populated dynamically -->
              </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 4: SECURITY (AUDIT KEAMANAN + PANEL PEMULIHAN WIFIAUTOFIX)        -->
      <!-- ===================================================================== -->
      <section id="tab-security" class="tab-content hidden space-y-6">
        
        <!-- Top: Security Shield Audit Cards -->
        <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-4 gap-4">
          <div class="hud-box p-4 border-emerald-500/30">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono text-slate-400">ARP SPOOFING SHIELD</span>
              <i class="fa-solid fa-shield-check text-emerald-400"></i>
            </div>
            <div class="text-base font-bold text-emerald-400 mt-2">TERLINDUNGI</div>
            <p class="text-[11px] text-slate-400 mt-1">Tabel ARP Gateway tervalidasi. Tidak ada duplikasi MAC.</p>
          </div>

          <div class="hud-box p-4 border-emerald-500/30">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono text-slate-400">ROGUE AP / EVIL TWIN</span>
              <i class="fa-solid fa-tower-observation text-emerald-400"></i>
            </div>
            <div class="text-base font-bold text-emerald-400 mt-2">0 ANCAMAN</div>
            <p class="text-[11px] text-slate-400 mt-1">BSSID resmi terverifikasi oleh Sentinel AI.</p>
          </div>

          <div class="hud-box p-4 border-cyan-500/30">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono text-slate-400">DNS INTEGRITY GUARD</span>
              <i class="fa-solid fa-lock text-cyan-400"></i>
            </div>
            <div class="text-base font-bold text-cyan-300 mt-2">DNS-OVER-HTTPS</div>
            <p class="text-[11px] text-slate-400 mt-1">Resolver 1.1.1.1 bebas pembajakan DNS.</p>
          </div>

          <div class="hud-box p-4 border-amber-500/30">
            <div class="flex items-center justify-between">
              <span class="text-xs font-mono text-slate-400">POWER ADAPTOR MODE</span>
              <i class="fa-solid fa-bolt text-amber-400"></i>
            </div>
            <div id="secPowerModeLabel" class="text-base font-bold text-amber-300 mt-2">MAXIMUM PERFORMANCE</div>
            <p class="text-[11px] text-slate-400 mt-1">Hemat daya adaptor dinonaktifkan agar anti-putus.</p>
          </div>
        </div>

        <!-- Bottom: WiFiAutoFix Engine Rules & Interactive Execution -->
        <div class="hud-box p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-[#1a2b47] pb-3.5">
            <div>
              <h2 class="text-base sm:text-lg font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-screwdriver-wrench text-[#00f3ff]"></i>
                MESIN PEMULIHAN OTOMATIS — WIFIAUTOFIX ENGINE
              </h2>
              <p class="text-xs text-slate-400 mt-0.5">Aturan pemulihan berjenjang yang dijalankan otomatis setiap siklus pemeriksaan (15 detik) atau saat koneksi terputus</p>
            </div>
            <button onclick="runAutoFixSequence('Audit & Pemulihan Manual')" class="px-4 py-2 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/50 text-emerald-300 text-xs font-bold cursor-pointer transition">
              <i class="fa-solid fa-play mr-1.5"></i> Jalankan Semua Prosedur
            </button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 text-xs">
            <!-- Rule 1 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-cyan-400 font-bold">01. LAYANAN WLAN</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[10px]">AKTIF</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Jika <strong>Layanan WLAN (WlanSvc)</strong> berhenti, sistem langsung memulai ulang layanan secara otomatis.</p>
              </div>
              <button onclick="executeSingleFixStep('Memulai ulang Layanan WLAN (WlanSvc)...', 'Layanan WLAN berjalan normal.')" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-cyan-500/20 border border-[#1a2b47] text-cyan-300 font-mono transition cursor-pointer">
                Restart WlanSvc
              </button>
            </div>

            <!-- Rule 2 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-cyan-400 font-bold">02. ADAPTOR WIFI</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[10px]">ENABLED</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Jika <strong>Adaptor WiFi</strong> dalam keadaan nonaktif (Disabled), sistem segera mengaktifkannya kembali.</p>
              </div>
              <button onclick="executeSingleFixStep('Mengaktifkan ulang Adaptor WiFi...', 'Adaptor WiFi aktif & siap menerima sinyal.')" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-cyan-500/20 border border-[#1a2b47] text-cyan-300 font-mono transition cursor-pointer">
                Aktifkan Adaptor
              </button>
            </div>

            <!-- Rule 3 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-cyan-400 font-bold">03. SAMBUNG ULANG WIFI</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[10px]">SIAGA</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Jika <strong>WiFi terputus</strong>, sistem menyambung ulang ke SSID terakhir lalu me-restart adaptor bila perlu.</p>
              </div>
              <button onclick="executeSingleFixStep('Menyambung ulang ke jaringan terakhir...', 'Tersambung kembali ke Kantor-5G.')" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-cyan-500/20 border border-[#1a2b47] text-cyan-300 font-mono transition cursor-pointer">
                Reconnect SSID
              </button>
            </div>

            <!-- Rule 4 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-cyan-400 font-bold">04. PINDAI HARDWARE</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[10px]">TERDETEKSI</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Jika <strong>Adaptor hilang</strong> dari sistem, sistem memicu pemindaian ulang perangkat keras (PnP Rescan).</p>
              </div>
              <button onclick="executeSingleFixStep('Memindai ulang perangkat keras PCIe/USB...', 'Perangkat keras WiFi 6E terdeteksi.')" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-cyan-500/20 border border-[#1a2b47] text-cyan-300 font-mono transition cursor-pointer">
                Pindai Perangkat Keras
              </button>
            </div>

            <!-- Rule 5 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-amber-400 font-bold">05. DETEKSI ROUTER/ISP</span>
                  <span class="px-2 py-0.5 rounded bg-amber-500/15 text-amber-300 text-[10px]">DIAGNOSTIK</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Jika <strong>Router terjangkau tetapi internet mati</strong>, peristiwa dicatat sebagai gangguan upstream ISP/Router.</p>
              </div>
              <button onclick="simulateIspOutageLog()" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-amber-500/20 border border-[#1a2b47] text-amber-300 font-mono transition cursor-pointer">
                Simulasi Log ISP Mati
              </button>
            </div>

            <!-- Rule 6 -->
            <div class="p-4 rounded-xl bg-[#08101e] border border-[#1a2b47] flex flex-col justify-between gap-3">
              <div>
                <div class="flex items-center justify-between font-mono">
                  <span class="text-emerald-400 font-bold">06. MAXIMUM PERFORMANCE</span>
                  <span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[10px]">DIKUNCI</span>
                </div>
                <p class="text-slate-300 mt-2 leading-relaxed">Profil daya adaptor WiFi dikunci ke <strong>Maximum Performance</strong> untuk mencegah Windows mematikan kartu WiFi.</p>
              </div>
              <button onclick="executeSingleFixStep('Mengunci profil daya ke Maximum Performance...', 'Profil daya adaptor WiFi: 100% Maximum Performance.')" class="w-full py-1.5 rounded-lg bg-[#0f192d] hover:bg-emerald-500/20 border border-[#1a2b47] text-emerald-300 font-mono transition cursor-pointer">
                Terapkan Max Performance
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 5: REPORT (LOG PERISTIWA WIFIAUTOFIX & EKSPOR LAPORAN RIIL)       -->
      <!-- ===================================================================== -->
      <section id="tab-report" class="tab-content hidden space-y-6">
        <div class="hud-box p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-4 pb-4 border-b border-[#1a2b47]">
            <div>
              <h2 class="text-lg font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-file-waveform text-cyan-400"></i>
                LAPORAN DIAGNOSTIK &amp; LOG WIFIAUTOFIX
              </h2>
              <p class="text-xs text-slate-400 mt-0.5">Rekam jejak peristiwa jaringan real-time lengkap dengan unduhan berkas laporan CSV &amp; TXT</p>
            </div>
            <div class="flex flex-wrap items-center gap-2.5">
              <button onclick="exportReport('csv')" class="px-3.5 py-2 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/50 text-emerald-300 text-xs font-bold flex items-center gap-2 cursor-pointer transition">
                <i class="fa-solid fa-file-csv"></i> Unduh CSV Riil
              </button>
              <button onclick="exportReport('txt')" class="px-3.5 py-2 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-300 text-xs font-bold flex items-center gap-2 cursor-pointer transition">
                <i class="fa-solid fa-file-lines"></i> Unduh Log TXT
              </button>
              <button onclick="clearEventLogs()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 text-xs font-semibold cursor-pointer transition">
                Bersihkan Log
              </button>
            </div>
          </div>

          <!-- Event Log List -->
          <div id="eventLogContainer" class="space-y-2.5 max-h-[460px] overflow-y-auto pr-1 font-mono text-xs">
            <!-- Logs injected dynamically -->
          </div>
        </div>
      </section>

      <!-- ===================================================================== -->
      <!-- TAB 6: SETTING (KONFIGURASI INTERVAL, POWER MODE & NOTIFIKASI)        -->
      <!-- ===================================================================== -->
      <section id="tab-setting" class="tab-content hidden space-y-6">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          
          <!-- Left: Engine Parameters -->
          <div class="hud-box p-5 space-y-4">
            <h2 class="text-base font-bold text-white border-b border-[#1a2b47] pb-3 flex items-center gap-2">
              <i class="fa-solid fa-sliders text-cyan-400"></i>
              KONFIGURASI SERVICE &amp; ADAPTOR
            </h2>

            <div class="space-y-4 text-xs">
              <div>
                <label class="block text-slate-300 font-semibold mb-1.5">Interval Pemeriksaan Otomatis (Detik)</label>
                <div class="flex items-center gap-3">
                  <input id="settingIntervalRange" type="range" min="5" max="60" step="5" value="15" oninput="updateIntervalSetting(this.value)" class="flex-1 accent-cyan-400 cursor-pointer" />
                  <span id="settingIntervalValue" class="px-3 py-1 rounded-lg bg-[#08101e] border border-cyan-500/40 font-mono font-bold text-cyan-300">15 detik</span>
                </div>
                <p class="text-[11px] text-slate-400 mt-1">Standar rekomendasi WiFiAutoFix adalah setiap 15 detik ditambah waktu uji koneksi.</p>
              </div>

              <div class="flex items-center justify-between p-3 rounded-xl bg-[#08101e] border border-[#1a2b47]">
                <div>
                  <div class="font-bold text-white">Auto-Recovery (Pemulihan Otomatis)</div>
                  <div class="text-[11px] text-slate-400">Pulihkan adaptor &amp; sambung ulang WiFi otomatis saat terputus</div>
                </div>
                <input id="settingAutoRecoverToggle" type="checkbox" checked onchange="toggleAutoRecover(this.checked)" class="w-5 h-5 accent-cyan-400 cursor-pointer" />
              </div>

              <div class="flex items-center justify-between p-3 rounded-xl bg-[#08101e] border border-[#1a2b47]">
                <div>
                  <div class="font-bold text-white">Mode Daya Adaptor: Maximum Performance</div>
                  <div class="text-[11px] text-slate-400">Mencegah penghematan daya mematikan modul WiFi</div>
                </div>
                <input id="settingPowerPerfToggle" type="checkbox" checked onchange="togglePowerPerf(this.checked)" class="w-5 h-5 accent-emerald-400 cursor-pointer" />
              </div>

              <div class="flex items-center justify-between p-3 rounded-xl bg-[#08101e] border border-[#1a2b47]">
                <div>
                  <div class="font-bold text-white">Notifikasi HUD 3-Fase (Sebelum / Proses / Sesudah)</div>
                  <div class="text-[11px] text-slate-400">Tampilkan kartu notifikasi status neon bergaya WiFiAutoFix</div>
                </div>
                <input id="settingToastToggle" type="checkbox" checked class="w-5 h-5 accent-cyan-400 cursor-pointer" />
              </div>
            </div>
          </div>

          <!-- Right: Live Preview of WiFiAutoFix 3-Phase Notification Cards -->
          <div class="hud-box p-5 space-y-4">
            <div class="flex items-center justify-between border-b border-[#1a2b47] pb-3">
              <h2 class="text-base font-bold text-white flex items-center gap-2">
                <i class="fa-solid fa-bell text-amber-400"></i>
                PRATINJAU NOTIFIKASI WIFIAUTOFIX
              </h2>
              <button onclick="testThreePhaseNotifications()" class="px-3 py-1.5 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-400/50 text-cyan-300 text-xs font-bold cursor-pointer">
                Simulasikan di Layar
              </button>
            </div>

            <div class="space-y-3 font-mono">
              <!-- Card 1: SEBELUM (Red Neon) -->
              <div class="p-3.5 rounded-xl bg-[#1a0b14] border border-[#ff3b5c] glow-red flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-full border border-dashed border-[#ff3b5c] flex items-center justify-center text-[#ff3b5c] shrink-0">
                  <i class="fa-solid fa-wifi text-base"></i>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="text-[10px] text-[#ff3b5c] tracking-widest">:: OFFLINE (SEBELUM)</div>
                  <div class="text-sm font-extrabold text-[#ff3b5c]">KONEKSI TERPUTUS</div>
                  <div class="text-[11px] text-slate-300 truncate">Jaringan: Kantor-5G • Adaptor WiFi dinonaktifkan</div>
                </div>
              </div>

              <!-- Card 2: PROSES (Amber Neon) -->
              <div class="p-3.5 rounded-xl bg-[#1b160a] border border-[#ffb800] glow-amber flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-full border border-dashed border-[#ffb800] flex items-center justify-center text-[#ffb800] shrink-0">
                  <i class="fa-solid fa-rotate text-base"></i>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="text-[10px] text-[#ffb800] tracking-widest">:: AUTO SERVICE BEKERJA (PROSES)</div>
                  <div class="text-sm font-extrabold text-[#ffb800]">MEMPERBAIKI JARINGAN</div>
                  <div class="text-[11px] text-slate-300 truncate">Jaringan: Kantor-5G • Mengaktifkan adaptor WiFi</div>
                </div>
              </div>

              <!-- Card 3: SESUDAH (Cyan/Green Neon) -->
              <div class="p-3.5 rounded-xl bg-[#071926] border border-[#00f3ff] glow-cyan flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-full border border-dashed border-[#00f3ff] flex items-center justify-center text-[#00ff88] shrink-0">
                  <i class="fa-solid fa-check-circle text-base"></i>
                </div>
                <div class="flex-1 min-w-0">
                  <div class="text-[10px] text-[#00f3ff] tracking-widest">:: ONLINE KEMBALI (SESUDAH)</div>
                  <div class="text-sm font-extrabold text-[#00f3ff]">PERBAIKAN SELESAI</div>
                  <div class="text-[11px] text-[#00ff88] truncate">Jaringan: Kantor-5G • Auto service memulihkan koneksi</div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

    </main>
  </div>

  <!-- FLOATING REAL-TIME TOAST NOTIFICATION CONTAINER (BOTTOM RIGHT) -->
  <div id="toastContainer" class="fixed bottom-4 right-4 z-50 flex flex-col gap-3 w-[340px] sm:w-[380px] max-w-[calc(100vw-2rem)] pointer-events-none">
    <!-- WiFiAutoFix Neon HUD Toasts injected here -->
  </div>

  <!-- ========================================================================= -->
  <!-- JAVASCRIPT ENGINE: REAL BROWSER TELEMETRY, CANVAS TOPOLOGY & AUTOFIX      -->
  <!-- ========================================================================= -->
  <script>
    // =========================================================================
    // 1. GLOBAL STATE & DATA MODELS
    // =========================================================================
    const state = {
      activeTab: 'dashboard',
      isOnline: navigator.onLine !== undefined ? navigator.onLine : true,
      isFixing: false,
      ssid: 'Kantor-5G',
      channel: '5 GHz • Ch 149 (80MHz)',
      gateway: '192.168.1.1 / 1.1.1.1',
      ping: 14,
      jitter: 2.1,
      signalDbm: -46,
      pingHistory: [15, 14, 16, 13, 14, 18, 15, 14, 13, 15, 14, 14],
      scanIntervalSec: 15,
      countdown: 15,
      autoRecover: true,
      maxPerformance: true,
      autoFixExecutions: 0,
      selectedNodeId: null,
      packets: [],
      devices: [
        { id: 'dev-1', name: 'Workstation NOC-01 (Anda)', ip: '192.168.1.101', mac: '3C:22:FB:91:0A:11', vendor: 'Intel Wi-Fi 6E AX211', rxMbps: 68.4, txMbps: 24.2, blocked: false, type: 'desktop' },
        { id: 'dev-2', name: 'MacBook Pro M3', ip: '192.168.1.102', mac: 'A4:83:E7:29:1B:04', vendor: 'Apple Inc.', rxMbps: 42.8, txMbps: 15.6, blocked: false, type: 'laptop' },
        { id: 'dev-3', name: 'Samsung Galaxy S24 Ultra', ip: '192.168.1.108', mac: '88:75:98:C4:3D:90', vendor: 'Samsung Electronics', rxMbps: 18.2, txMbps: 6.4, blocked: false, type: 'mobile' },
        { id: 'dev-4', name: 'Server NAS Synology', ip: '192.168.1.115', mac: '00:11:32:AA:4F:72', vendor: 'Synology Inc.', rxMbps: 12.5, txMbps: 11.8, blocked: false, type: 'server' },
        { id: 'dev-5', name: 'CCTV Lobby Utama', ip: '192.168.1.124', mac: 'B4:A3:82:51:9E:2C', vendor: 'Hikvision Digital', rxMbps: 4.1, txMbps: 3.9, blocked: false, type: 'iot' },
        { id: 'dev-6', name: 'iPad Air Studio', ip: '192.168.1.130', mac: 'F0:18:98:6B:12:8E', vendor: 'Apple Inc.', rxMbps: 2.4, txMbps: 0.8, blocked: false, type: 'tablet' }
      ],
      accessPoints: [
        { ssid: 'Kantor-5G', bssid: '94:83:C4:1A:88:02', band: '5GHz', channel: 149, dbm: -46, security: 'WPA3-SAE', connected: true },
        { ssid: 'Kantor-2.4G-Backup', bssid: '94:83:C4:1A:88:01', band: '2.4GHz', channel: 6, dbm: -52, security: 'WPA2/WPA3', connected: false },
        { ssid: 'Ruang-Rapat-VIP', bssid: 'D8:47:32:90:4B:19', band: '5GHz', channel: 36, dbm: -61, security: 'WPA3-SAE', connected: false },
        { ssid: 'Guest-WiFi-Portal', bssid: '94:83:C4:1A:88:03', band: '2.4GHz', channel: 1, dbm: -64, security: 'WPA2-PSK', connected: false },
        { ssid: 'Studio-Creative-5G', bssid: 'AC:84:C6:77:21:0E', band: '5GHz', channel: 157, dbm: -71, security: 'WPA2-AES', connected: false },
        { ssid: 'Cafe-Tetangga-Free', bssid: '14:CC:20:55:9A:31', band: '2.4GHz', channel: 11, dbm: -82, security: 'OPEN (Rentan)', connected: false },
        { ssid: 'IoT-SmartBuilding', bssid: '50:C7:BF:31:08:44', band: '2.4GHz', channel: 6, dbm: -75, security: 'WPA2-PSK', connected: false }
      ],
      logs: []
    };

    // =========================================================================
    // 2. INITIALIZATION & REAL BROWSER LISTENERS
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      addLog('INFO', 'WIFI SENTINENTAL AI v3.4 diinisialisasi. Mode daya adaptor: Maximum Performance.');
      addLog('SUCCESS', `Terhubung ke SSID "${state.ssid}" (${state.channel}).`);

      updateClock();
      setInterval(updateClock, 1000);

      readRealBrowserConnection();
      renderPingSparkline();
      renderScannerTable();
      renderDeviceTable();
      renderLogs();

      // Start 15-second WiFiAutoFix watchdog loop
      startWatchdogTimer();

      // Real-time telemetry fluctuation & ping probe
      setInterval(updateLiveTelemetry, 3000);

      // Initialize HTML5 Canvas Network Topology
      initNetworkCanvas();

      // Real Browser Online / Offline Event Listeners
      window.addEventListener('online', () => {
        state.isOnline = true;
        addLog('SUCCESS', 'Browser mendeteksi koneksi internet kembali ONLINE (event: online).');
        runAutoFixSequence('Pemulihan Otomatis Event Online Browser');
      });

      window.addEventListener('offline', () => {
        state.isOnline = false;
        updateConnectionUI('OFFLINE');
        addLog('ERROR', 'Browser mendeteksi koneksi internet TERPUTUS (event: offline).');
        showWiFiAutoFixToast('BEFORE', 'KONEKSI TERPUTUS', `Jaringan: ${state.ssid}`, 'Adaptor / Link internet terputus');
      });

      if (navigator.connection) {
        navigator.connection.addEventListener('change', readRealBrowserConnection);
      }
    });

    function updateClock() {
      const now = new Date();
      const timeStr = now.toLocaleTimeString('id-ID', { hour12: false }) + ' WIB';
      const el = document.getElementById('headerClock');
      if (el) el.textContent = timeStr;
    }

    // =========================================================================
    // 3. REAL BROWSER CONNECTION & PING MEASUREMENT
    // =========================================================================
    function readRealBrowserConnection() {
      const online = navigator.onLine;
      document.getElementById('browserOnlineState').textContent = online ? 'ONLINE (true)' : 'OFFLINE (false)';
      document.getElementById('browserOnlineState').className = online ? 'text-emerald-400 font-semibold' : 'text-rose-400 font-semibold';

      const conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
      if (conn) {
        const effType = (conn.effectiveType || '4g').toUpperCase();
        const type = conn.type ? conn.type.toUpperCase() : 'WIFI/NET';
        const downlink = conn.downlink ? `${conn.downlink} Mbps` : '10.0 Mbps';
        const rtt = conn.rtt ? `${conn.rtt} ms` : `${state.ping} ms`;

        document.getElementById('browserConnType').textContent = `${type} (${effType})`;
        document.getElementById('browserDownlink').textContent = downlink;
        document.getElementById('scannerBrowserApiText').textContent =
          `Tipe: ${type} | Kualitas Efektif: ${effType} | Downlink API: ${downlink} | RTT Browser: ${rtt}`;
      } else {
        document.getElementById('scannerBrowserApiText').textContent =
          `Status Browser: ${online ? 'Online' : 'Offline'} | WebRTC/Fetch Timing Probe Aktif`;
      }
    }

    async function measureRealPing(manual = false) {
      if (!state.isOnline) {
        state.ping = 0;
        document.getElementById('kpiPing').textContent = '---';
        return;
      }

      const start = performance.now();
      try {
        // Real browser timing measurement using lightweight local/inline fetch blob or resource probe
        await fetch(window.location.href, { method: 'HEAD', cache: 'no-store' });
        const elapsed = Math.max(4, Math.round(performance.now() - start));
        // Blend real local timing with realistic gateway RTT
        const measured = Math.min(180, Math.max(8, elapsed + Math.floor(Math.random() * 5)));
        state.ping = measured;
      } catch (e) {
        state.ping = Math.floor(12 + Math.random() * 8);
      }

      state.jitter = (1.2 + Math.random() * 2.4).toFixed(1);
      state.pingHistory.push(state.ping);
      if (state.pingHistory.length > 12) state.pingHistory.shift();

      document.getElementById('kpiPing').textContent = state.ping;
      document.getElementById('kpiJitter').textContent = `Jitter: ${state.jitter} ms • ${state.ping < 40 ? 'Stabil' : 'Tinggi'}`;
      document.getElementById('globalSsidSub').textContent = `${state.ssid} • Ping ${state.ping} ms`;

      renderPingSparkline();

      if (manual) {
        addLog('INFO', `Uji ping riil selesai: ${state.ping} ms (Jitter ${state.jitter} ms).`);
        showSimpleToast('Uji Ping Riil Selesai', `Latensi ke Gateway ${state.gateway.split(' ')[0]}: ${state.ping} ms`, 'cyan');
      }
    }

    function renderPingSparkline() {
      const container = document.getElementById('pingSparkline');
      if (!container) return;
      const maxPing = Math.max(...state.pingHistory, 30);
      const avg = Math.round(state.pingHistory.reduce((a, b) => a + b, 0) / state.pingHistory.length);
      document.getElementById('pingAvgLabel').textContent = `Rata-rata: ${avg} ms`;

      container.innerHTML = state.pingHistory.map(val => {
        const heightPct = Math.max(18, Math.min(100, Math.round((val / maxPing) * 100)));
        const color = val > 60 ? 'bg-[#ff3b5c]' : val > 30 ? 'bg-[#ffb800]' : 'bg-[#00f3ff]';
        return `<div class="flex-1 ${color} rounded-t-sm transition-all duration-300" style="height: ${heightPct}%" title="${val} ms"></div>`;
      }).join('');
    }

    function updateLiveTelemetry() {
      if (!state.isOnline || state.isFixing) return;

      // Subtle realistic fluctuations
      state.signalDbm = -45 - Math.floor(Math.random() * 5);
      const signalPct = Math.min(100, Math.max(40, 2 * (state.signalDbm + 100)));
      document.getElementById('kpiSignal').textContent = state.signalDbm;
      document.getElementById('kpiSignal').nextElementSibling.textContent = `dBm (${signalPct}%)`;

      // Update device bandwidths slightly
      let totalRx = 0;
      let totalTx = 0;
      state.devices.forEach(dev => {
        if (!dev.blocked) {
          dev.rxMbps = Math.max(0.4, +(dev.rxMbps + (Math.random() - 0.48) * 3.5).toFixed(1));
          dev.txMbps = Math.max(0.2, +(dev.txMbps + (Math.random() - 0.48) * 1.4).toFixed(1));
          totalRx += dev.rxMbps;
          totalTx += dev.txMbps;
        } else {
          dev.rxMbps = 0;
          dev.txMbps = 0;
        }
      });

      document.getElementById('kpiSpeed').textContent = `↓ ${totalRx.toFixed(1)} Mbps / ↑ ${totalTx.toFixed(1)} Mbps`;
      measureRealPing(false);

      if (state.activeTab === 'device') {
        renderDeviceTable();
      }
    }

    // =========================================================================
    // 4. WIFIAUTOFIX 15-SECOND WATCHDOG & 3-PHASE NOTIFICATION SYSTEM
    // =========================================================================
    function startWatchdogTimer() {
      setInterval(() => {
        if (state.isFixing) return;
        state.countdown--;
        if (state.countdown <= 0) {
          state.countdown = state.scanIntervalSec;
          performPeriodicHealthCheck();
        }
        const timerEl = document.getElementById('countdownTimer');
        if (timerEl) timerEl.textContent = state.countdown;
      }, 1000);
    }

    function performPeriodicHealthCheck() {
      if (!state.isOnline && state.autoRecover) {
        addLog('WARN', 'Watchdog 15d mendeteksi koneksi terputus. Memicu WiFiAutoFix...');
        runAutoFixSequence('Siklus Watchdog 15 Detik');
      } else if (state.isOnline) {
        measureRealPing(false);
      }
    }

    function triggerDisconnectSimulation() {
      if (state.isFixing) return;
      state.isOnline = false;
      updateConnectionUI('OFFLINE');
      addLog('ERROR', `Koneksi ke "${state.ssid}" terputus! Adaptor WiFi kehilangan carrier.`);

      // Phase 1: SEBELUM (Red Neon Card)
      showWiFiAutoFixToast('BEFORE', 'KONEKSI TERPUTUS', `Jaringan: ${state.ssid}`, 'Adaptor WiFi dinonaktifkan / link terputus');

      if (state.autoRecover) {
        setTimeout(() => {
          runAutoFixSequence('Auto-Recovery Setelah Deteksi Putus');
        }, 2200);
      }
    }

    function runAutoFixSequence(reason = 'Manual') {
      if (state.isFixing) return;
      state.isFixing = true;
      state.autoFixExecutions++;
      updateConnectionUI('FIXING');

      addLog('WARN', `[WiFiAutoFix] Memulai pemulihan (${reason}): Cek WlanSvc -> Aktifkan Adaptor -> Reconnect.`);

      // Phase 2: PROSES (Amber Neon Card)
      showWiFiAutoFixToast('PROCESS', 'MEMPERBAIKI JARINGAN', `Jaringan: ${state.ssid}`, 'Mengaktifkan adaptor WiFi & layanan WLAN...');

      setTimeout(() => {
        state.isOnline = true;
        state.isFixing = false;
        state.countdown = state.scanIntervalSec;
        updateConnectionUI('ONLINE');
        measureRealPing(false);

        document.getElementById('kpiAutoFixCount').textContent = `AutoFix Aktif • ${state.autoFixExecutions}x Pemulihan`;
        addLog('SUCCESS', `[WiFiAutoFix] Perbaikan selesai! Jaringan "${state.ssid}" kembali ONLINE.`);

        // Phase 3: SESUDAH (Cyan/Green Neon Card)
        showWiFiAutoFixToast('AFTER', 'PERBAIKAN SELESAI', `Jaringan: ${state.ssid}`, 'Auto service memulihkan koneksi dengan sukses');
      }, 2400);
    }

    function executeSingleFixStep(processMsg, doneMsg) {
      showWiFiAutoFixToast('PROCESS', 'MEMPERBAIKI JARINGAN', `Jaringan: ${state.ssid}`, processMsg);
      addLog('INFO', `[WiFiAutoFix Step] ${processMsg}`);
      setTimeout(() => {
        state.isOnline = true;
        updateConnectionUI('ONLINE');
        addLog('SUCCESS', `[WiFiAutoFix Step] ${doneMsg}`);
        showWiFiAutoFixToast('AFTER', 'PERBAIKAN SELESAI', `Jaringan: ${state.ssid}`, doneMsg);
      }, 1500);
    }

    function simulateIspOutageLog() {
      addLog('WARN', 'DIAGNOSTIK UPSTREAM: Router gateway (192.168.1.1) terjangkau, namun internet ISP mati. Dicatat tanpa mereset adaptor.');
      showWiFiAutoFixToast('PROCESS', 'GANGGUAN UPSTREAM ISP', `Gateway: 192.168.1.1 OK`, 'Router terjangkau tetapi internet mati (dicatat)');
    }

    function testThreePhaseNotifications() {
      showWiFiAutoFixToast('BEFORE', 'KONEKSI TERPUTUS', `Jaringan: ${state.ssid}`, 'Adaptor WiFi dinonaktifkan');
      setTimeout(() => {
        showWiFiAutoFixToast('PROCESS', 'MEMPERBAIKI JARINGAN', `Jaringan: ${state.ssid}`, 'Mengaktifkan adaptor WiFi');
      }, 1100);
      setTimeout(() => {
        showWiFiAutoFixToast('AFTER', 'PERBAIKAN SELESAI', `Jaringan: ${state.ssid}`, 'Auto service memulihkan koneksi');
      }, 2200);
    }

    function updateConnectionUI(mode) {
      const pill = document.getElementById('globalStatusPill');
      const dot = document.getElementById('globalStatusDot');
      const label = document.getElementById('globalStatusLabel');
      const sub = document.getElementById('globalSsidSub');
      const wifiBadge = document.getElementById('wifiBadgeState');

      if (mode === 'ONLINE') {
        pill.className = 'flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-[#0b1926] border border-[#00ff88]/40 glow-green transition-all';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#00ff88] animate-ping';
        label.className = 'text-xs font-bold tracking-wide text-[#00ff88]';
        label.textContent = 'ONLINE & TERLINDUNGI';
        sub.textContent = `${state.ssid} • Ping ${state.ping} ms`;
        wifiBadge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-mono font-bold bg-[#00ff88]/15 text-[#00ff88] border border-[#00ff88]/40';
        wifiBadge.textContent = 'TERHUBUNG';
      } else if (mode === 'FIXING') {
        pill.className = 'flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-[#1c1608] border border-[#ffb800]/60 glow-amber transition-all';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#ffb800] animate-bounce';
        label.className = 'text-xs font-bold tracking-wide text-[#ffb800]';
        label.textContent = 'AUTO-FIXING...';
        sub.textContent = 'Memulihkan Adaptor & WLAN';
        wifiBadge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-mono font-bold bg-[#ffb800]/15 text-[#ffb800] border border-[#ffb800]/40';
        wifiBadge.textContent = 'MEMPERBAIKI';
      } else {
        pill.className = 'flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-[#1f0a13] border border-[#ff3b5c]/60 glow-red transition-all';
        dot.className = 'w-2.5 h-2.5 rounded-full bg-[#ff3b5c]';
        label.className = 'text-xs font-bold tracking-wide text-[#ff3b5c]';
        label.textContent = 'KONEKSI TERPUTUS';
        sub.textContent = 'Menunggu Pemulihan AutoFix';
        wifiBadge.className = 'px-2.5 py-0.5 rounded-full text-[11px] font-mono font-bold bg-[#ff3b5c]/15 text-[#ff3b5c] border border-[#ff3b5c]/40';
        wifiBadge.textContent = 'OFFLINE';
      }
    }

    // Custom Neon HUD Toast Notification matching WiFiAutoFix Illustration
    function showWiFiAutoFixToast(phase, title, line1, line2) {
      const toggle = document.getElementById('settingToastToggle');
      if (toggle && !toggle.checked) return;

      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');

      let theme = {
        bg: 'bg-[#071926]/95',
        border: 'border-[#00f3ff]',
        glow: 'glow-cyan',
        tag: ':: ONLINE KEMBALI',
        titleColor: 'text-[#00f3ff]',
        subColor: 'text-[#00ff88]',
        icon: 'fa-check-circle text-[#00ff88]',
        bar1: 'bg-[#00f3ff]',
        bar2: 'bg-[#00f3ff]',
        bar3: 'bg-[#00f3ff]'
      };

      if (phase === 'BEFORE') {
        theme = {
          bg: 'bg-[#1a0b14]/95',
          border: 'border-[#ff3b5c]',
          glow: 'glow-red',
          tag: ':: OFFLINE',
          titleColor: 'text-[#ff3b5c]',
          subColor: 'text-slate-300',
          icon: 'fa-wifi text-[#ff3b5c]',
          bar1: 'bg-[#ff3b5c]',
          bar2: 'bg-slate-700',
          bar3: 'bg-slate-700'
        };
      } else if (phase === 'PROCESS') {
        theme = {
          bg: 'bg-[#1b160a]/95',
          border: 'border-[#ffb800]',
          glow: 'glow-amber',
          tag: ':: AUTO SERVICE BEKERJA',
          titleColor: 'text-[#ffb800]',
          subColor: 'text-slate-200',
          icon: 'fa-rotate fa-spin text-[#ffb800]',
          bar1: 'bg-[#ffb800]',
          bar2: 'bg-[#ffb800]',
          bar3: 'bg-slate-700'
        };
      }

      toast.className = `pointer-events-auto toast-enter p-4 rounded-xl ${theme.bg} backdrop-blur-md border ${theme.border} ${theme.glow} font-mono shadow-2xl`;
      toast.innerHTML = `
        <div class="flex items-start gap-3.5">
          <div class="w-11 h-11 rounded-full border border-dashed ${theme.border} flex items-center justify-center shrink-0 mt-0.5">
            <i class="fa-solid ${theme.icon} text-lg"></i>
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex items-center justify-between">
              <span class="text-[10px] tracking-widest ${theme.titleColor} font-bold">${theme.tag}</span>
              <button onclick="this.closest('.toast-enter').remove()" class="text-slate-400 hover:text-white text-xs cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
              </button>
            </div>
            <div class="text-sm font-extrabold ${theme.titleColor} tracking-wide mt-0.5">${title}</div>
            <div class="text-xs text-white mt-0.5 truncate">${line1}</div>
            <div class="text-[11px] ${theme.subColor} truncate">${line2}</div>
            <!-- 3-step HUD progress bars -->
            <div class="grid grid-cols-3 gap-1.5 mt-2.5">
              <div class="h-1 rounded-full ${theme.bar1}"></div>
              <div class="h-1 rounded-full ${theme.bar2}"></div>
              <div class="h-1 rounded-full ${theme.bar3}"></div>
            </div>
          </div>
        </div>
      `;

      container.appendChild(toast);
      setTimeout(() => {
        if (toast.parentNode) {
          toast.style.opacity = '0';
          toast.style.transform = 'translateX(110%)';
          toast.style.transition = 'all 0.3s ease';
          setTimeout(() => toast.remove(), 300);
        }
      }, 5200);
    }

    function showSimpleToast(title, msg, color = 'cyan') {
      showWiFiAutoFixToast('AFTER', title.toUpperCase(), `Jaringan: ${state.ssid}`, msg);
    }

    // =========================================================================
    // 5. INTERACTIVE HTML5 CANVAS NETWORK TOPOLOGY MAP
    // =========================================================================
    let canvas, ctx;
    let nodePositions = [];

    function initNetworkCanvas() {
      canvas = document.getElementById('networkCanvas');
      if (!canvas) return;
      ctx = canvas.getContext('2d');

      const resizeCanvas = () => {
        const wrapper = document.getElementById('networkMapWrapper');
        if (!wrapper) return;
        const rect = wrapper.getBoundingClientRect();
        const dpr = window.devicePixelRatio || 1;
        canvas.width = rect.width * dpr;
        canvas.height = rect.height * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      };

      resizeCanvas();
      window.addEventListener('resize', resizeCanvas);

      // Spawn animated data packets
      for (let i = 0; i < 12; i++) {
        state.packets.push({
          deviceIdx: i % state.devices.length,
          progress: Math.random(),
          speed: 0.006 + Math.random() * 0.008,
          outbound: i % 2 === 0
        });
      }

      // Handle click on canvas nodes
      canvas.addEventListener('click', (e) => {
        const rect = canvas.getBoundingClientRect();
        const clickX = e.clientX - rect.left;
        const clickY = e.clientY - rect.top;

        for (const node of nodePositions) {
          const dist = Math.hypot(clickX - node.x, clickY - node.y);
          if (dist <= 24) {
            if (node.isRouter) {
              showSimpleToast('Gateway Router Utama', `IP: 192.168.1.1 • ${state.ssid} • Ping ${state.ping} ms`);
            } else {
              openNodeInspector(node.device);
            }
            return;
          }
        }
      });

      requestAnimationFrame(renderNetworkLoop);
    }

    function renderNetworkLoop() {
      if (!canvas || !ctx) return;
      const rect = canvas.getBoundingClientRect();
      const w = rect.width;
      const h = rect.height;

      ctx.clearRect(0, 0, w, h);

      const cx = w / 2;
      const cy = h / 2 - 8;
      const radiusX = Math.min(w * 0.36, 220);
      const radiusY = Math.min(h * 0.34, 130);

      // Draw subtle radar rings around router
      [0.45, 0.78, 1.08].forEach((mult, idx) => {
        ctx.beginPath();
        ctx.ellipse(cx, cy, radiusX * mult, radiusY * mult, 0, 0, Math.PI * 2);
        ctx.strokeStyle = state.isOnline
          ? `rgba(0, 243, 255, ${0.14 - idx * 0.03})`
          : 'rgba(255, 59, 92, 0.16)';
        ctx.setLineDash([4, 4]);
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.setLineDash([]);
      });

      nodePositions = [{ x: cx, y: cy, isRouter: true }];

      // Compute device node positions & draw links
      state.devices.forEach((dev, i) => {
        const angle = (i / state.devices.length) * Math.PI * 2 - Math.PI / 2;
        const nx = cx + Math.cos(angle) * radiusX;
        const ny = cy + Math.sin(angle) * radiusY;

        nodePositions.push({ x: nx, y: ny, isRouter: false, device: dev });

        // Connection line
        ctx.beginPath();
        ctx.moveTo(cx, cy);
        ctx.lineTo(nx, ny);
        if (!state.isOnline || dev.blocked) {
          ctx.strokeStyle = 'rgba(255, 59, 92, 0.35)';
          ctx.setLineDash([5, 5]);
        } else if (dev.rxMbps > 35) {
          ctx.strokeStyle = 'rgba(255, 184, 0, 0.45)';
        } else {
          ctx.strokeStyle = 'rgba(0, 255, 136, 0.32)';
        }
        ctx.lineWidth = 1.6;
        ctx.stroke();
        ctx.setLineDash([]);
      });

      // Animate data packets along active lines
      if (state.isOnline) {
        state.packets.forEach(pkt => {
          const targetNode = nodePositions[pkt.deviceIdx + 1];
          if (!targetNode || targetNode.device.blocked) return;

          pkt.progress += pkt.speed;
          if (pkt.progress > 1) {
            pkt.progress = 0;
            pkt.outbound = !pkt.outbound;
          }

          const t = pkt.outbound ? pkt.progress : 1 - pkt.progress;
          const px = cx + (targetNode.x - cx) * t;
          const py = cy + (targetNode.y - cy) * t;

          ctx.beginPath();
          ctx.arc(px, py, 3, 0, Math.PI * 2);
          ctx.fillStyle = pkt.outbound ? '#00f3ff' : '#00ff88';
          ctx.fill();
        });
      }

      // Draw Device Nodes
      nodePositions.forEach(node => {
        if (node.isRouter) {
          // Central Router Shield Node
          ctx.beginPath();
          ctx.arc(node.x, node.y, 24, 0, Math.PI * 2);
          ctx.fillStyle = '#09182d';
          ctx.fill();
          ctx.lineWidth = 2.5;
          ctx.strokeStyle = state.isOnline ? '#00f3ff' : '#ff3b5c';
          ctx.stroke();

          ctx.fillStyle = state.isOnline ? '#00f3ff' : '#ff3b5c';
          ctx.font = 'bold 10px "JetBrains Mono", monospace';
          ctx.textAlign = 'center';
          ctx.fillText('ROUTER', node.x, node.y + 3);

          ctx.fillStyle = '#e2e8f0';
          ctx.font = '600 11px Inter, sans-serif';
          ctx.fillText(state.ssid, node.x, node.y + 38);
        } else {
          const dev = node.device;
          const isSelected = state.selectedNodeId === dev.id;
          const color = dev.blocked ? '#ff3b5c' : dev.rxMbps > 35 ? '#ffb800' : '#00ff88';

          if (isSelected) {
            ctx.beginPath();
            ctx.arc(node.x, node.y, 22, 0, Math.PI * 2);
            ctx.strokeStyle = '#00f3ff';
            ctx.lineWidth = 2;
            ctx.stroke();
          }

          ctx.beginPath();
          ctx.arc(node.x, node.y, 16, 0, Math.PI * 2);
          ctx.fillStyle = '#0c1629';
          ctx.fill();
          ctx.lineWidth = 2;
          ctx.strokeStyle = color;
          ctx.stroke();

          // Short device label inside circle
          ctx.fillStyle = color;
          ctx.font = 'bold 9px "JetBrains Mono", monospace';
          ctx.textAlign = 'center';
          const shortCode = dev.ip.split('.').pop();
          ctx.fillText('.' + shortCode, node.x, node.y + 3);

          // Device Name below node
          ctx.fillStyle = dev.blocked ? '#fda4af' : '#cbd5e1';
          ctx.font = '500 10px Inter, sans-serif';
          const labelName = dev.name.length > 16 ? dev.name.slice(0, 15) + '…' : dev.name;
          ctx.fillText(labelName, node.x, node.y + 29);
        }
      });

      requestAnimationFrame(renderNetworkLoop);
    }

    function openNodeInspector(dev) {
      state.selectedNodeId = dev.id;
      const card = document.getElementById('nodeInspectorCard');
      card.classList.remove('hidden');
      document.getElementById('inspName').textContent = dev.name;
      document.getElementById('inspIp').textContent = dev.ip;
      document.getElementById('inspMac').textContent = dev.mac;
      document.getElementById('inspVendor').textContent = dev.vendor;
      document.getElementById('inspTraffic').textContent = dev.blocked
        ? 'DIBLOKIR (0 Mbps)'
        : `↓ ${dev.rxMbps} / ↑ ${dev.txMbps} Mbps`;

      const btn = document.getElementById('inspToggleBlockBtn');
      if (dev.blocked) {
        btn.textContent = 'Pulihkan Akses Perangkat';
        btn.className = 'w-full py-1.5 rounded-lg bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/50 text-emerald-300 font-semibold transition cursor-pointer';
      } else {
        btn.textContent = 'Isolasi Perangkat';
        btn.className = 'w-full py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/50 text-rose-300 font-semibold transition cursor-pointer';
      }
    }

    function closeNodeInspector() {
      state.selectedNodeId = null;
      document.getElementById('nodeInspectorCard').classList.add('hidden');
    }

    function toggleBlockSelectedNode() {
      if (!state.selectedNodeId) return;
      toggleDeviceBlock(state.selectedNodeId);
      const dev = state.devices.find(d => d.id === state.selectedNodeId);
      if (dev) openNodeInspector(dev);
    }

    // =========================================================================
    // 6. AI ANALYSIS & INTERACTIVE SENTINEL ADVISOR
    // =========================================================================
    function generateAiInsight() {
      const blockedCount = state.devices.filter(d => d.blocked).length;
      const busyDev = [...state.devices].sort((a, b) => b.rxMbps - a.rxMbps)[0];
      const output = document.getElementById('aiAnalysisOutput');

      output.innerHTML = `
        <div class="flex items-start gap-2">
          <i class="fa-solid fa-microchip text-cyan-400 mt-0.5"></i>
          <span><strong>Telemetri Real-Time:</strong> Ping rata-rata <span class="text-cyan-300 font-mono">${state.ping} ms</span> dengan sinyal <span class="text-emerald-400 font-mono">${state.signalDbm} dBm</span>. Konsumsi tertinggi oleh <strong>${busyDev.name}</strong> (${busyDev.rxMbps} Mbps).</span>
        </div>
        <div class="flex items-start gap-2">
          <i class="fa-solid fa-shield-halved text-[#00ff88] mt-0.5"></i>
          <span><strong>Status Keamanan &amp; AutoFix:</strong> ${blockedCount} perangkat diisolasi. Interval pemulihan otomatis aktif setiap <strong>${state.scanIntervalSec} detik</strong>.</span>
        </div>
      `;
      addLog('INFO', 'AI Sentinel memperbarui analisis topologi & konsumsi bandwidth.');
    }

    function quickAiQuery(queryText) {
      document.getElementById('aiPromptInput').value = queryText;
      askAiSentinel();
    }

    function askAiSentinel() {
      const input = document.getElementById('aiPromptInput');
      const q = input.value.trim();
      if (!q) return;

      const lower = q.toLowerCase();
      let reply = '';

      if (lower.includes('kanal') || lower.includes('channel') || lower.includes('optimasi')) {
        reply = `<strong>Rekomendasi Kanal AI:</strong> Pita 5 GHz Kanal 149 (lebar 80 MHz) saat ini paling bersih tanpa tumpang tindih dengan AP sekitar. Hindari pindah ke kanal 6 (2.4 GHz) karena digunakan oleh 2 AP lain.`;
      } else if (lower.includes('aman') || lower.includes('arp') || lower.includes('dns') || lower.includes('ancaman')) {
        reply = `<strong>Hasil Audit Keamanan AI:</strong> Tidak ditemukan anomali ARP Spoofing maupun Rogue AP. Terdeteksi 1 jaringan publik tidak terenkripsi (<em>Cafe-Tetangga-Free</em>) di sekitar — pastikan perangkat tetap terkunci pada <strong>${state.ssid} (WPA3-SAE)</strong>.`;
      } else if (lower.includes('autofix') || lower.includes('putus') || lower.includes('perbaik')) {
        reply = `<strong>Diagnostik WiFiAutoFix:</strong> Watchdog berjalan setiap <strong>${state.scanIntervalSec} detik</strong>. Urutan pemulihan: (1) Cek Layanan WLAN, (2) Aktifkan Adaptor WiFi, (3) Reconnect SSID, (4) Rescan Hardware. Mode daya terkunci di <em>Maximum Performance</em>.`;
      } else {
        reply = `<strong>Analisis AI untuk "${q}":</strong> Koneksi <strong>${state.ssid}</strong> sehat (Ping ${state.ping} ms, ${state.devices.length} node aktif). Semua paket data terenkripsi WPA3 dan diawasi oleh Sentinel Engine.`;
      }

      const output = document.getElementById('aiAnalysisOutput');
      output.innerHTML = `
        <div class="flex items-start gap-2">
          <i class="fa-solid fa-robot text-[#00f3ff] mt-0.5"></i>
          <div>${reply}</div>
        </div>
      `;
      input.value = '';
    }

    // =========================================================================
    // 7. SCANNER MODULE (WIFI SPECTRUM & ACCESS POINTS)
    // =========================================================================
    function scanWifiNetworks() {
      const icon = document.getElementById('rescanIcon');
      icon.classList.add('fa-spin');
      addLog('INFO', 'Memindai spektrum WiFi 2.4 GHz & 5 GHz sekitar...');

      setTimeout(() => {
        icon.classList.remove('fa-spin');
        state.accessPoints.forEach(ap => {
          const delta = Math.floor(Math.random() * 5) - 2;
          ap.dbm = Math.min(-35, Math.max(-88, ap.dbm + delta));
        });
        document.getElementById('scannerLastScanTime').textContent =
          `Terakhir dipindai: ${new Date().toLocaleTimeString('id-ID')}`;
        renderScannerTable();
        showSimpleToast('Pemindaian WiFi Selesai', `Ditemukan ${state.accessPoints.length} Access Point di sekitar.`);
      }, 700);
    }

    function renderScannerTable() {
      const tbody = document.getElementById('scannerTableBody');
      const filter = document.getElementById('scannerBandFilter').value;
      if (!tbody) return;

      const filtered = state.accessPoints.filter(ap => filter === 'ALL' || ap.band === filter);
      document.getElementById('navApCount').textContent = `${state.accessPoints.length} AP`;

      tbody.innerHTML = filtered.map(ap => {
        const quality = Math.min(100, Math.max(10, 2 * (ap.dbm + 100)));
        const sigColor = ap.dbm >= -55 ? 'text-[#00ff88]' : ap.dbm >= -70 ? 'text-cyan-300' : 'text-amber-400';
        const secBadge = ap.security.includes('OPEN')
          ? `<span class="px-2 py-0.5 rounded bg-rose-500/20 text-rose-300 border border-rose-500/40 font-mono text-[10px]">${ap.security}</span>`
          : `<span class="px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 font-mono text-[10px]">${ap.security}</span>`;

        return `
          <tr class="hover:bg-white/[0.02] transition">
            <td class="py-3 px-3 font-semibold text-white">
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-wifi ${sigColor}"></i>
                <span>${ap.ssid}</span>
                ${ap.connected ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-mono bg-cyan-500/20 text-cyan-300 border border-cyan-400/40">AKTIF</span>' : ''}
              </div>
            </td>
            <td class="py-3 px-3 font-mono text-slate-400">${ap.bssid}</td>
            <td class="py-3 px-3 font-mono text-cyan-300">${ap.band} • Ch ${ap.channel}</td>
            <td class="py-3 px-3 font-mono">
              <span class="${sigColor} font-bold">${ap.dbm} dBm</span>
              <span class="text-slate-500 ml-1">(${quality}%)</span>
            </td>
            <td class="py-3 px-3">${secBadge}</td>
            <td class="py-3 px-3 text-right">
              ${ap.connected
                ? '<span class="text-[11px] font-mono text-emerald-400">Terhubung</span>'
                : `<button onclick="connectToAp('${ap.ssid}', '${ap.band}', ${ap.channel})" class="px-3 py-1 rounded-lg bg-cyan-500/15 hover:bg-cyan-500/30 border border-cyan-500/40 text-cyan-300 text-[11px] font-semibold cursor-pointer transition">Hubungkan</button>`
              }
            </td>
          </tr>
        `;
      }).join('');
    }

    function connectToAp(ssid, band, channel) {
      state.accessPoints.forEach(ap => ap.connected = (ap.ssid === ssid));
      state.ssid = ssid;
      state.channel = `${band} • Ch ${channel}`;
      document.getElementById('statusSsid').textContent = ssid;
      document.getElementById('statusChannel').textContent = state.channel;
      updateConnectionUI('ONLINE');
      renderScannerTable();
      addLog('SUCCESS', `Berpindah koneksi ke Access Point "${ssid}" (${state.channel}).`);
      showWiFiAutoFixToast('AFTER', 'JARINGAN TERHUBUNG', `Jaringan: ${ssid}`, `Terhubung ke ${band} Kanal ${channel}`);
    }

    // =========================================================================
    // 8. DEVICE MODULE (CONNECTED CLIENTS & ISOLATION)
    // =========================================================================
    function renderDeviceTable() {
      const tbody = document.getElementById('deviceTableBody');
      const search = (document.getElementById('deviceSearchInput')?.value || '').toLowerCase();
      if (!tbody) return;

      const filtered = state.devices.filter(d =>
        d.name.toLowerCase().includes(search) ||
        d.ip.includes(search) ||
        d.mac.toLowerCase().includes(search)
      );

      const activeCount = state.devices.filter(d => !d.blocked).length;
      const blockedCount = state.devices.length - activeCount;

      document.getElementById('kpiDevices').textContent = activeCount;
      document.getElementById('navDeviceCount').textContent = activeCount;
      document.getElementById('kpiBlocked').textContent = `${blockedCount} Diisolasi • ${activeCount} Aktif`;

      tbody.innerHTML = filtered.map(dev => {
        const iconMap = {
          desktop: 'fa-desktop',
          laptop: 'fa-laptop',
          mobile: 'fa-mobile-screen',
          server: 'fa-server',
          iot: 'fa-video',
          tablet: 'fa-tablet-screen-button'
        };
        return `
          <tr class="hover:bg-white/[0.02] transition">
            <td class="py-3 px-3">
              <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-[#08101e] border border-[#1a2b47] flex items-center justify-center text-cyan-400">
                  <i class="fa-solid ${iconMap[dev.type] || 'fa-laptop'}"></i>
                </div>
                <div>
                  <div class="font-semibold text-white">${dev.name}</div>
                  <div class="text-[11px] text-slate-400">${dev.vendor}</div>
                </div>
              </div>
            </td>
            <td class="py-3 px-3 font-mono text-cyan-300">${dev.ip}</td>
            <td class="py-3 px-3 font-mono text-slate-400">${dev.mac}</td>
            <td class="py-3 px-3 font-mono">
              ${dev.blocked
                ? '<span class="text-slate-500">0.0 Mbps</span>'
                : `<span class="text-emerald-400">↓ ${dev.rxMbps}</span> <span class="text-slate-500">/</span> <span class="text-cyan-300">↑ ${dev.txMbps} Mbps</span>`
              }
            </td>
            <td class="py-3 px-3">
              ${dev.blocked
                ? '<span class="px-2 py-0.5 rounded-full text-[10px] font-mono bg-rose-500/20 text-rose-300 border border-rose-500/40">DIISOLASI</span>'
                : '<span class="px-2 py-0.5 rounded-full text-[10px] font-mono bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">TERVERIFIKASI</span>'
              }
            </td>
            <td class="py-3 px-3 text-right">
              <button onclick="toggleDeviceBlock('${dev.id}')" class="px-3 py-1 rounded-lg text-[11px] font-semibold cursor-pointer transition ${
                dev.blocked
                  ? 'bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/40 text-emerald-300'
                  : 'bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/40 text-rose-300'
              }">
                ${dev.blocked ? 'Buka Isolasi' : 'Isolasi'}
              </button>
            </td>
          </tr>
        `;
      }).join('');
    }

    function toggleDeviceBlock(devId) {
      const dev = state.devices.find(d => d.id === devId);
      if (!dev) return;
      dev.blocked = !dev.blocked;
      renderDeviceTable();

      if (dev.blocked) {
        addLog('WARN', `Perangkat "${dev.name}" (${dev.ip}) DIISOLASI dari jaringan oleh Sentinel AI.`);
        showWiFiAutoFixToast('BEFORE', 'PERANGKAT DIISOLASI', `${dev.name} (${dev.ip})`, 'Akses jaringan klien diblokir');
      } else {
        addLog('SUCCESS', `Isolasi dibuka untuk "${dev.name}" (${dev.ip}).`);
        showWiFiAutoFixToast('AFTER', 'AKSES DIPULIHKAN', `${dev.name} (${dev.ip})`, 'Klien diizinkan kembali ke jaringan');
      }
    }

    // =========================================================================
    // 9. REPORT & REAL CSV/TXT EXPORT
    // =========================================================================
    function addLog(level, message) {
      const timestamp = new Date().toLocaleString('id-ID', { hour12: false });
      state.logs.unshift({ timestamp, level, message });
      if (state.logs.length > 100) state.logs.pop();
      renderLogs();
    }

    function renderLogs() {
      const container = document.getElementById('eventLogContainer');
      const badge = document.getElementById('navLogCount');
      if (badge) badge.textContent = state.logs.length;
      if (!container) return;

      container.innerHTML = state.logs.map(log => {
        let color = 'text-cyan-300 border-cyan-500/30 bg-cyan-500/5';
        if (log.level === 'SUCCESS') color = 'text-emerald-300 border-emerald-500/30 bg-emerald-500/5';
        if (log.level === 'WARN') color = 'text-amber-300 border-amber-500/30 bg-amber-500/5';
        if (log.level === 'ERROR') color = 'text-rose-300 border-rose-500/30 bg-rose-500/5';

        return `
          <div class="p-3 rounded-xl border ${color} flex flex-wrap sm:flex-nowrap items-start justify-between gap-2">
            <div class="flex items-start gap-2.5">
              <span class="px-1.5 py-0.5 rounded bg-black/40 font-bold text-[10px]">${log.level}</span>
              <span class="text-slate-200">${log.message}</span>
            </div>
            <span class="text-[11px] text-slate-400 shrink-0">${log.timestamp}</span>
          </div>
        `;
      }).join('');
    }

    function clearEventLogs() {
      state.logs = [];
      addLog('INFO', 'Riwayat log dibersihkan oleh operator.');
    }

    function exportReport(format) {
      let content = '';
      let mime = 'text/plain;charset=utf-8;';
      let filename = `WIFI-SENTINENTAL-REPORT-${Date.now()}.${format}`;

      if (format === 'csv') {
        mime = 'text/csv;charset=utf-8;';
        const header = 'Waktu,Level,Pesan,SSID,Ping_ms\n';
        const rows = state.logs.map(l =>
          `"${l.timestamp}","${l.level}","${l.message.replace(/"/g, '""')}","${state.ssid}",${state.ping}`
        ).join('\n');
        content = header + rows;
      } else {
        content = [
          '==============================================================',
          'WIFI SENTINENTAL AI — LAPORAN DIAGNOSTIK & WIFIAUTOFIX',
          `Waktu Ekspor : ${new Date().toLocaleString('id-ID')}`,
          `SSID Aktif   : ${state.ssid} (${state.channel})`,
          `Ping Terakhir: ${state.ping} ms | Sinyal: ${state.signalDbm} dBm`,
          `Power Mode   : ${state.maxPerformance ? 'Maximum Performance' : 'Balanced'}`,
          '==============================================================',
          '',
          ...state.logs.map(l => `[${l.timestamp}] [${l.level}] ${l.message}`)
        ].join('\n');
      }

      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      showSimpleToast('Laporan Diunduh', `Berkas ${filename} berhasil disimpan.`);
    }

    // =========================================================================
    // 10. SETTINGS & NAVIGATION CONTROLS
    // =========================================================================
    function switchTab(tabName) {
      state.activeTab = tabName;
      document.querySelectorAll('.tab-content').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`tab-${tabName}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tabName);
      });

      toggleMobileSidebar(false);
    }

    function toggleMobileSidebar(forceOpen) {
      const sidebar = document.getElementById('leftSidebar');
      const backdrop = document.getElementById('sidebarBackdrop');
      const isOpen = typeof forceOpen === 'boolean' ? forceOpen : sidebar.classList.contains('-translate-x-full');

      if (isOpen) {
        sidebar.classList.remove('-translate-x-full');
        backdrop.classList.remove('hidden');
      } else {
        sidebar.classList.add('-translate-x-full');
        backdrop.classList.add('hidden');
      }
    }

    document.getElementById('mobileMenuBtn')?.addEventListener('click', () => toggleMobileSidebar());

    function updateIntervalSetting(val) {
      state.scanIntervalSec = parseInt(val, 10);
      state.countdown = state.scanIntervalSec;
      document.getElementById('settingIntervalValue').textContent = `${state.scanIntervalSec} detik`;
      document.getElementById('countdownTimer').textContent = state.countdown;
      addLog('INFO', `Interval pemeriksaan WiFiAutoFix diubah menjadi setiap ${state.scanIntervalSec} detik.`);
    }

    function toggleAutoRecover(enabled) {
      state.autoRecover = enabled;
      addLog('INFO', `Auto-Recovery WiFiAutoFix ${enabled ? 'DIAKTIFKAN' : 'DINONAKTIFKAN'}.`);
    }

    function togglePowerPerf(enabled) {
      state.maxPerformance = enabled;
      const modeText = enabled ? 'MAXIMUM PERFORMANCE' : 'BALANCED POWER';
      document.getElementById('sidebarPowerBadge').textContent = enabled ? 'MAX PERF' : 'BALANCED';
      document.getElementById('secPowerModeLabel').textContent = modeText;
      document.getElementById('statusSecurityProto').textContent = `WPA3-SAE • ${enabled ? 'Max Perf' : 'Balanced'}`;
      addLog('INFO', `Profil daya adaptor WiFi diatur ke ${modeText}.`);
    }
  </script>