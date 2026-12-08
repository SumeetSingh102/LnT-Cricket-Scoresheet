<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>L&T Premier Cricket Championship | Official Scoresheet</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Oswald for Stadium Scoreboard Headers & Inter for crisp UI -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Oswald:wght@500;600;700&family=JetBrains+Mono:wght@600;700&display=swap" rel="stylesheet">
  
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Oswald', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            stadium: {
              950: '#0F172A',
              900: '#1E293B',
              800: '#334155',
              700: '#475569',
              100: '#EAF3EE',
              50:  '#F4F7F5',
            },
            turf: {
              700: '#0F5132',
              600: '#15803D',
              500: '#198754',
              400: '#22C55E',
              100: '#DCFCE7',
            },
            leather: {
              700: '#991B1B',
              600: '#C81E1E',
              500: '#DC2626',
              100: '#FEE2E2',
            },
            trophy: {
              700: '#B45309',
              600: '#D97706',
              500: '#F59E0B',
              100: '#FEF3C7',
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Daytime Championship Pitch & Stadium Styling */
    body {
      background-color: #F4F7F5;
      background-image: 
        radial-gradient(circle at 12% 0%, rgba(25, 135, 84, 0.09) 0%, transparent 45%),
        radial-gradient(circle at 88% 0%, rgba(200, 30, 30, 0.06) 0%, transparent 45%),
        repeating-linear-gradient(90deg, rgba(15, 81, 50, 0.025) 0px, rgba(15, 81, 50, 0.025) 1px, transparent 1px, transparent 48px);
      color: #0F172A;
    }

    .leather-seam-border {
      border-bottom: 2px dashed rgba(200, 30, 30, 0.35);
    }

    .card-stadium {
      background: #FFFFFF;
      border: 1px solid #CBD5E1;
      box-shadow: 0 4px 20px -4px rgba(15, 23, 42, 0.06), 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #EAF3EE;
    }
    ::-webkit-scrollbar-thumb {
      background: #94A3B8;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #198754;
    }

    @media print {
      body {
        background: #ffffff !important;
        color: #000000 !important;
      }
      .no-print {
        display: none !important;
      }
      .card-stadium {
        background: #ffffff !important;
        border: 1px solid #cccccc !important;
        box-shadow: none !important;
        color: #000000 !important;
      }
    }
  </style>
</head>
<body class="min-h-screen antialiased selection:bg-turf-600 selection:text-white">

  <!-- Toast Notification Banner -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">
    <div class="flex items-center gap-3 bg-stadium-950 border border-turf-500 text-white px-4 py-3 rounded-xl shadow-2xl">
      <span class="w-2.5 h-2.5 rounded-full bg-turf-400 animate-ping"></span>
      <span id="toast-msg" class="text-sm font-semibold tracking-wide">Action Saved</span>
    </div>
  </div>

  <!-- Confirmation Modal -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
    <div class="card-stadium max-w-md w-full rounded-2xl p-6 border-2 border-leather-600/30">
      <div class="flex items-center gap-3 text-leather-600 mb-3">
        <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
        <h3 id="confirm-title" class="font-display text-xl uppercase tracking-wider text-slate-900">Confirm Action</h3>
      </div>
      <p id="confirm-desc" class="text-slate-600 text-sm mb-6 leading-relaxed">Are you sure you want to proceed?</p>
      <div class="flex justify-end gap-3">
        <button onclick="closeConfirmModal()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition">Cancel</button>
        <button id="confirm-yes-btn" class="px-4 py-2.5 rounded-xl bg-leather-600 hover:bg-leather-700 text-white text-sm font-bold uppercase tracking-wider transition shadow-md shadow-leather-600/20">Confirm</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- TOP DAYTIME STADIUM HEADER                                            -->
  <!-- ===================================================================== -->
  <header class="relative overflow-hidden border-b border-slate-200 bg-white shadow-sm">
    <!-- Top Accent Bar -->
    <div class="h-1.5 w-full bg-gradient-to-r from-leather-600 via-trophy-600 to-turf-700"></div>

    <!-- Live Multi-User Tournament Code Sync Bar -->
    <div class="bg-stadium-100 border-b border-slate-200 px-4 sm:px-6 lg:px-8 py-2.5 no-print">
      <div class="max-w-7xl mx-auto flex flex-col md:flex-row md:items-center justify-between gap-2.5">
        <div class="flex flex-wrap items-center gap-2">
          <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-white border border-slate-300 text-xs font-display uppercase tracking-wider font-bold text-slate-800 shadow-sm">
            <svg class="w-3.5 h-3.5 text-turf-700" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M8.111 16.404a5.5 5.5 0 017.778 0M12 20h.01m-7.08-7.071c3.904-3.905 10.236-3.905 14.141 0M1.394 9.393c5.857-5.857 15.355-5.857 21.213 0"/></svg>
            Live Room Sync
          </span>

          <div class="flex items-center bg-white border border-slate-300 rounded-xl overflow-hidden shadow-sm focus-within:border-turf-600">
            <span class="pl-3 pr-1.5 text-[11px] font-bold uppercase tracking-wider text-slate-400">CODE:</span>
            <input id="room-code-input" type="text" maxlength="20" placeholder="LNT-CUP-2026"
              onkeydown="if(event.key==='Enter') joinTournamentRoom()"
              class="py-1.5 px-1.5 font-mono text-xs sm:text-sm font-bold uppercase text-slate-900 w-32 sm:w-40 focus:outline-none" />
            <button onclick="joinTournamentRoom()" class="px-3 py-2 bg-turf-700 hover:bg-emerald-900 text-white font-display text-xs font-bold uppercase tracking-wider transition">
              Join / Sync
            </button>
          </div>

          <button onclick="generateNewRoomCode()" class="px-3 py-2 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 text-xs font-bold transition shadow-sm flex items-center gap-1.5" title="Create a fresh 6-character room code">
            <svg class="w-3.5 h-3.5 text-trophy-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 4v16m8-8H4"/></svg>
            New Code
          </button>

          <button onclick="copyRoomShareLink()" class="px-3 py-2 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 text-xs font-bold transition shadow-sm flex items-center gap-1.5" title="Copy direct link with #CODE so colleagues auto-join">
            <svg class="w-3.5 h-3.5 text-sky-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/></svg>
            Copy Share Link
          </button>
        </div>

        <!-- Live Connection Status Pill -->
        <div class="flex items-center justify-between md:justify-end gap-2.5 text-xs">
          <div id="sync-status-badge" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white border border-slate-300 font-semibold text-slate-700 shadow-sm">
            <span id="sync-status-dot" class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse"></span>
            <span id="sync-status-text">Connecting Cloud Room...</span>
          </div>
          <span id="sync-last-updated" class="text-[11px] font-mono text-slate-500 hidden sm:inline"></span>
        </div>
      </div>
    </div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-5">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-5">
        
        <!-- Brand & Editable Tournament Title -->
        <div class="flex items-start sm:items-center gap-4">
          <!-- Custom SVG Cricket Crest -->
          <div class="relative flex-shrink-0 w-16 h-16 sm:w-20 sm:h-20 rounded-2xl bg-gradient-to-br from-turf-700 to-emerald-950 border-2 border-trophy-500 flex items-center justify-center shadow-md">
            <svg class="w-12 h-12 sm:w-14 sm:h-14" viewBox="0 0 64 64" fill="none">
              <!-- Crossed Cricket Bats -->
              <path d="M16 48L44 20L48 24L20 52L16 48Z" fill="#D97706" stroke="#FEF3C7" stroke-width="1.5"/>
              <path d="M44 20L52 12L54 14L46 22" stroke="#FFFFFF" stroke-width="3" stroke-linecap="round"/>
              <path d="M48 48L20 20L16 24L44 52L48 48Z" fill="#B45309" stroke="#FEF3C7" stroke-width="1.5"/>
              <path d="M20 20L12 12L10 14L18 22" stroke="#FFFFFF" stroke-width="3" stroke-linecap="round"/>
              <!-- Leather Cricket Ball -->
              <circle cx="32" cy="36" r="11" fill="#C81E1E" stroke="#FECACA" stroke-width="1.5"/>
              <path d="M24 30C28 34 36 34 40 30" stroke="#FFFFFF" stroke-width="1.5" stroke-dasharray="2 2"/>
              <path d="M24 42C28 38 36 38 40 42" stroke="#FFFFFF" stroke-width="1.5" stroke-dasharray="2 2"/>
              <!-- Crown / Trophy Star -->
              <path d="M32 7L34.5 12.5L40.5 13L36 17L37.5 23L32 19.8L26.5 23L28 17L23.5 13L29.5 12.5L32 7Z" fill="#FACC15"/>
            </svg>
          </div>

          <div>
            <div class="flex flex-wrap items-center gap-2 mb-1">
              <span class="px-2.5 py-0.5 rounded-md bg-trophy-100 border border-trophy-500/40 text-trophy-700 font-display text-xs uppercase tracking-widest font-bold">
                L&amp;T Corporate Edition
              </span>
              <span class="px-2.5 py-0.5 rounded-md bg-turf-100 border border-turf-600/30 text-turf-700 text-xs font-bold">
                4 Teams • 6 League + 1 Grand Finale
              </span>
            </div>
            
            <!-- Inline Editable Tournament Title -->
            <div class="flex items-center gap-2 group">
              <input id="tournament-title-input" type="text" value="L&T CHAMPIONS TROPHY 2026" 
                onchange="updateTournamentMeta()"
                class="bg-transparent font-display text-2xl sm:text-4xl font-bold uppercase tracking-wide text-slate-900 focus:outline-none focus:border-b-2 focus:border-turf-700 w-full max-w-xl" 
                title="Click to edit tournament name" />
              <svg class="w-4 h-4 text-slate-400 group-hover:text-turf-700 transition flex-shrink-0 no-print" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z"/></svg>
            </div>

            <div class="flex flex-wrap items-center gap-4 mt-1 text-xs sm:text-sm text-slate-600">
              <label class="flex items-center gap-1.5">
                <span class="text-slate-500 font-bold uppercase">Venue:</span>
                <input id="tournament-venue-input" type="text" value="L&T Turf Arena • Main Cricket Ground" 
                  onchange="updateTournamentMeta()"
                  class="bg-transparent text-slate-800 font-semibold focus:outline-none focus:text-turf-700 border-b border-transparent focus:border-turf-600 w-60" />
              </label>
              <label class="flex items-center gap-1.5">
                <span class="text-slate-500 font-bold uppercase">Overs/Innings:</span>
                <input id="tournament-overs-input" type="number" min="1" max="50" value="8" 
                  onchange="updateTournamentOvers(this.value)"
                  class="bg-stadium-100 text-turf-700 font-mono font-bold text-center rounded-md px-2 py-0.5 w-14 border border-slate-300 focus:outline-none focus:border-turf-600" />
              </label>
            </div>
          </div>
        </div>

        <!-- Action Toolbar -->
        <div class="flex flex-wrap items-center gap-2.5 no-print">
          <button onclick="loadDemoDataPrompt()" class="px-3.5 py-2.5 rounded-xl bg-trophy-100 hover:bg-amber-200/80 border border-trophy-500/40 text-trophy-700 text-xs sm:text-sm font-bold uppercase tracking-wider transition flex items-center gap-2 shadow-sm">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/></svg>
            Load Demo Data
          </button>
          <button onclick="exportTournamentCSV()" class="px-3.5 py-2.5 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 text-xs sm:text-sm font-semibold transition flex items-center gap-2 shadow-sm">
            <svg class="w-4 h-4 text-turf-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
            Export CSV
          </button>
          <button onclick="window.print()" class="px-3.5 py-2.5 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 text-xs sm:text-sm font-semibold transition flex items-center gap-2 shadow-sm">
            <svg class="w-4 h-4 text-sky-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"/></svg>
            Print Sheet
          </button>
          <button onclick="resetTournamentPrompt()" class="px-3.5 py-2.5 rounded-xl bg-leather-100 hover:bg-red-200/80 border border-leather-600/30 text-leather-600 text-xs sm:text-sm font-semibold transition flex items-center gap-2 shadow-sm">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/></svg>
            Reset
          </button>
        </div>

      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN DASHBOARD CONTAINER                                              -->
  <!-- ===================================================================== -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-8">

    <!-- 1. TOURNAMENT PULSE / KPI STRIP -->
    <section class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4" id="kpi-strip">
      <!-- Populated dynamically via JS -->
    </section>

    <!-- 2. FOUR FRANCHISE SQUADS (EDITABLE TEAM CARDS) -->
    <section>
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-4">
        <div class="flex items-center gap-2.5">
          <span class="w-2 h-6 rounded-full bg-turf-700"></span>
          <h2 class="font-display text-xl sm:text-2xl uppercase tracking-wider font-bold text-slate-900">
            L&amp;T Competing Squads <span class="text-slate-500 text-base font-sans font-normal normal-case">(Click name or captain to customize)</span>
          </h2>
        </div>
      </div>
      <div id="teams-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- 3. POINTS TABLE & GRAND FINALE QUALIFICATION -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- League Standings Table (8 cols) -->
      <div class="lg:col-span-8 card-stadium rounded-2xl overflow-hidden flex flex-col">
        <div class="px-5 py-4 bg-stadium-100 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-2.5">
            <svg class="w-6 h-6 text-trophy-600" fill="currentColor" viewBox="0 0 24 24"><path d="M5 3h14v2h2v4c0 2.76-2.24 5-5 5h-.35c-.74 1.66-2.29 2.88-4.15 3.16V19h4v2H8.5v-2h4v-1.84c-1.86-.28-3.41-1.5-4.15-3.16H8c-2.76 0-5-2.24-5-5V5h2V3zm0 4v2c0 1.66 1.34 3 3 3h.1C8.04 11.35 8 10.68 8 10V7H5zm14 0h-3v3c0 .68-.04 1.35-.1 2H16c1.66 0 3-1.34 3-3V7z"/></svg>
            <h2 class="font-display text-xl uppercase tracking-wider font-bold text-slate-900">League Standings &amp; NRR</h2>
          </div>
          <div class="flex items-center gap-3 text-xs">
            <span class="flex items-center gap-1.5 text-turf-700 font-bold">
              <span class="w-2.5 h-2.5 rounded-full bg-turf-600"></span> Top 2 Qualify for Grand Finale
            </span>
            <span class="text-slate-600 font-medium hidden sm:inline">Win: 2 Pts • Tie/NR: 1 Pt</span>
          </div>
        </div>

        <div class="overflow-x-auto flex-1">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50 text-slate-600 font-display uppercase text-xs tracking-wider border-b border-slate-200">
                <th class="py-3.5 px-4">Pos</th>
                <th class="py-3.5 px-4">Team</th>
                <th class="py-3.5 px-3 text-center">P</th>
                <th class="py-3.5 px-3 text-center">W</th>
                <th class="py-3.5 px-3 text-center">L</th>
                <th class="py-3.5 px-3 text-center">T/NR</th>
                <th class="py-3.5 px-3 text-center text-trophy-700">PTS</th>
                <th class="py-3.5 px-4 text-right">NRR</th>
                <th class="py-3.5 px-4 text-center">Form</th>
              </tr>
            </thead>
            <tbody id="points-table-body" class="divide-y divide-slate-200 text-sm">
              <!-- Populated dynamically via JS -->
            </tbody>
          </table>
        </div>

        <div class="px-5 py-3 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 flex flex-wrap justify-between gap-2">
          <span>* NRR = (Total Runs Scored / Total Overs Faced) − (Total Runs Conceded / Total Overs Bowled).</span>
          <span>All-out innings count full quota of overs.</span>
        </div>
      </div>

      <!-- Grand Finale Spotlight Card (4 cols) -->
      <div class="lg:col-span-4 card-stadium rounded-2xl overflow-hidden border-2 border-trophy-500/60 flex flex-col justify-between relative bg-gradient-to-b from-amber-50/70 via-white to-emerald-50/40">
        <div class="p-5 relative z-10">
          <div class="flex items-center justify-between mb-3">
            <span class="px-3 py-1 rounded-full bg-trophy-600 text-white font-display text-xs font-bold uppercase tracking-widest shadow-sm">
              Match #7 • Championship Final
            </span>
            <span id="final-status-badge" class="px-2.5 py-0.5 rounded-md bg-slate-100 border border-slate-300 text-xs font-semibold text-slate-700">
              Upcoming
            </span>
          </div>

          <h3 class="font-display text-2xl uppercase tracking-wide font-bold text-slate-900 mb-1">
            The Grand Finale
          </h3>
          <p class="text-xs text-slate-600 mb-5">Auto-seeded from Top 2 League Teams (or override inside)</p>

          <!-- Finalists Display -->
          <div id="finale-matchup-box" class="space-y-3 bg-white p-4 rounded-xl border border-slate-200 shadow-sm">
            <!-- Populated dynamically via JS -->
          </div>
        </div>

        <div class="p-5 pt-0 relative z-10">
          <button onclick="openMatchScorer(6)" class="w-full py-3.5 px-4 rounded-xl bg-gradient-to-r from-trophy-600 to-amber-600 hover:from-trophy-700 hover:to-amber-700 text-white font-display text-base font-bold uppercase tracking-wider shadow-md shadow-amber-600/20 transition flex items-center justify-center gap-2">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
            <span id="finale-cta-text">Score Grand Finale</span>
          </button>
        </div>
      </div>

    </section>

    <!-- 4. SEVEN-MATCH FIXTURE & SCORECARD HUB -->
    <section>
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <div class="flex items-center gap-2.5">
          <span class="w-2 h-6 rounded-full bg-leather-600"></span>
          <h2 class="font-display text-xl sm:text-2xl uppercase tracking-wider font-bold text-slate-900">
            7-Match Official Fixtures &amp; Live Scoresheets
          </h2>
        </div>
        <div class="flex items-center gap-2 text-xs text-slate-600">
          <span class="px-3 py-1 rounded-lg bg-white border border-slate-300 font-medium shadow-sm">Click any match card to open Ball-by-Ball / Full Scorecard</span>
        </div>
      </div>

      <div id="matches-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- 5. CRICKET INFOGRAPHICS & HONOUR ROLL (ORANGE CAP / PURPLE CAP / CHARTS) -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- Team Firepower & Run Rate Infographic (6 cols) -->
      <div class="lg:col-span-6 card-stadium rounded-2xl p-5 flex flex-col justify-between">
        <div>
          <div class="flex items-center justify-between mb-4">
            <div class="flex items-center gap-2.5">
              <span class="w-2 h-6 rounded-full bg-sky-600"></span>
              <h3 class="font-display text-xl uppercase tracking-wider font-bold text-slate-900">Team Firepower &amp; Run Rate Analytics</h3>
            </div>
            <span class="text-xs text-slate-500 font-mono font-semibold">CRR &amp; Boundaries</span>
          </div>
          
          <div id="infographic-bars" class="space-y-4">
            <!-- Populated dynamically via JS -->
          </div>
        </div>

        <!-- Pitch Legend / Cricket Seam Divider -->
        <div class="mt-6 pt-4 leather-seam-border flex items-center justify-between text-xs text-slate-600 font-medium">
          <span>Scoring Rate (Runs/Over)</span>
          <span class="flex items-center gap-3">
            <span class="inline-flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-sm bg-turf-600"></span> 4s</span>
            <span class="inline-flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-sm bg-trophy-600"></span> 6s</span>
          </span>
        </div>
      </div>

      <!-- Orange Cap, Purple Cap & Tournament MVP (6 cols) -->
      <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
        
        <!-- ORANGE CAP (Top Run Scorer) -->
        <div class="card-stadium rounded-2xl p-5 border-2 border-orange-400/50 bg-gradient-to-br from-orange-50/80 via-white to-white relative overflow-hidden flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-orange-100 border border-orange-300 text-orange-700 font-display text-xs font-bold uppercase tracking-wider">
                Orange Cap • Top Batter
              </span>
              <!-- Cap SVG -->
              <svg class="w-7 h-7 text-orange-600" viewBox="0 0 24 24" fill="currentColor"><path d="M12 4C7.58 4 4 7.58 4 12v3h16v-3c0-4.42-3.58-8-8-8zm9 11H3c-.55 0-1 .45-1 1s.45 1 1 1h18c.55 0 1-.45 1-1s-.45-1-1-1z"/></svg>
            </div>
            <div id="orange-cap-leader" class="mt-2">
              <!-- Populated dynamically -->
            </div>
          </div>
          <div id="orange-cap-runners" class="mt-4 pt-3 border-t border-slate-200 space-y-1.5 text-xs">
            <!-- Top 3 batters -->
          </div>
        </div>

        <!-- PURPLE CAP (Top Wicket Taker) -->
        <div class="card-stadium rounded-2xl p-5 border-2 border-purple-400/50 bg-gradient-to-br from-purple-50/80 via-white to-white relative overflow-hidden flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-purple-100 border border-purple-300 text-purple-700 font-display text-xs font-bold uppercase tracking-wider">
                Purple Cap • Top Bowler
              </span>
              <!-- Cricket Ball / Stumps SVG -->
              <svg class="w-7 h-7 text-purple-600" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8 0-1.12.23-2.18.65-3.15C6.8 11.4 9.25 13 12 13s5.2-1.6 7.35-4.15c.42.97.65 2.03.65 3.15 0 4.41-3.59 8-8 8z"/></svg>
            </div>
            <div id="purple-cap-leader" class="mt-2">
              <!-- Populated dynamically -->
            </div>
          </div>
          <div id="purple-cap-runners" class="mt-4 pt-3 border-t border-slate-200 space-y-1.5 text-xs">
            <!-- Top 3 bowlers -->
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- INTERACTIVE MATCH SCORESHEET MODAL (LIVE BALL-BY-BALL + FULL CARD)    -->
  <!-- ===================================================================== -->
  <div id="scorer-modal" class="fixed inset-0 z-40 hidden bg-slate-900/65 backdrop-blur-sm overflow-y-auto">
    <div class="min-h-screen px-2 sm:px-4 py-4 sm:py-8 flex items-start justify-center">
      <div class="bg-white w-full max-w-5xl rounded-2xl border border-slate-300 overflow-hidden shadow-2xl">
        
        <!-- Modal Header -->
        <div class="px-5 py-4 bg-stadium-100 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <span id="modal-match-badge" class="px-3 py-1 rounded-lg bg-leather-600 text-white font-display text-xs font-bold uppercase tracking-wider">
              Match #1
            </span>
            <h2 id="modal-match-title" class="font-display text-xl sm:text-2xl uppercase tracking-wide font-bold text-slate-900">
              Team A vs Team B
            </h2>
          </div>

          <div class="flex items-center gap-2">
            <select id="modal-match-status" onchange="updateMatchMetaFromModal()" class="bg-white border border-slate-300 rounded-xl px-3 py-2 text-xs sm:text-sm font-bold text-turf-700 focus:outline-none">
              <option value="upcoming">Upcoming</option>
              <option value="live">LIVE Now</option>
              <option value="completed">Completed</option>
              <option value="tied">Tied / No Result</option>
            </select>
            <button onclick="closeMatchScorer()" class="p-2 rounded-xl bg-white hover:bg-leather-600 border border-slate-300 text-slate-700 hover:text-white transition" title="Close Scoresheet">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
          </div>
        </div>

        <!-- Match Setup Bar (Team Selector for Final + Toss Info) -->
        <div class="px-5 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3 text-xs sm:text-sm">
          <div id="final-team-override" class="hidden flex-wrap items-center gap-2">
            <span class="text-trophy-700 font-bold uppercase">Finalists:</span>
            <select id="final-team1-select" onchange="overrideFinalTeams()" class="bg-white border border-slate-300 rounded-lg px-2.5 py-1.5 text-slate-900 font-semibold"></select>
            <span class="text-slate-500 font-bold">VS</span>
            <select id="final-team2-select" onchange="overrideFinalTeams()" class="bg-white border border-slate-300 rounded-lg px-2.5 py-1.5 text-slate-900 font-semibold"></select>
          </div>

          <div class="flex flex-wrap items-center gap-3">
            <label class="flex items-center gap-2 text-slate-700">
              <span class="text-slate-500 font-bold">Toss / Note:</span>
              <input id="modal-toss-note" type="text" placeholder="e.g. Heavyweights won toss & batted" onchange="updateMatchMetaFromModal()"
                class="bg-white border border-slate-300 rounded-lg px-3 py-1.5 text-slate-900 w-64 focus:outline-none focus:border-turf-600" />
            </label>
            <label class="flex items-center gap-2 text-slate-700">
              <span class="text-trophy-700 font-bold">Man of the Match:</span>
              <input id="modal-motm-input" type="text" placeholder="Player Name (Team)" onchange="updateMatchMetaFromModal()"
                class="bg-white border border-trophy-500/50 rounded-lg px-3 py-1.5 text-trophy-700 font-bold w-48 focus:outline-none focus:border-trophy-600" />
            </label>
          </div>
        </div>

        <!-- Innings Switcher Tabs -->
        <div class="px-5 pt-4 flex flex-wrap items-center justify-between gap-3 border-b border-slate-200 bg-slate-50/70">
          <div class="flex gap-2">
            <button id="tab-inn-1" onclick="switchInningsTab(0)" class="px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-slate-300 bg-white text-turf-700">
              1st Innings
            </button>
            <button id="tab-inn-2" onclick="switchInningsTab(1)" class="px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-transparent text-slate-500 hover:text-slate-900">
              2nd Innings (Chase)
            </button>
          </div>

          <!-- Swap Batting First Button -->
          <button onclick="swapInningsOrder()" class="mb-2 px-3 py-1.5 rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-xs text-slate-700 font-semibold flex items-center gap-1.5 transition shadow-sm">
            <svg class="w-3.5 h-3.5 text-sky-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4"/></svg>
            Swap Batting Order
          </button>
        </div>

        <!-- Active Innings Workspace -->
        <div class="p-5 space-y-6">
          
          <!-- Live Scoreboard Banner + Direct Score Override -->
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 items-center bg-stadium-100 p-4 rounded-2xl border border-slate-300">
            
            <!-- Crisp Score Display (5 cols) -->
            <div class="lg:col-span-5">
              <div class="text-xs font-bold uppercase tracking-wider text-turf-700 mb-1" id="inn-batting-label">
                BATTING: TEAM A
              </div>
              <div class="flex items-baseline gap-3">
                <span id="inn-led-score" class="font-display text-4xl sm:text-5xl font-bold text-slate-900">0/0</span>
                <span id="inn-led-overs" class="font-mono text-lg sm:text-xl text-turf-700 font-bold">(0.0 / 8 Ov)</span>
              </div>
              <div class="flex flex-wrap items-center gap-3 mt-1.5 text-xs font-mono font-semibold text-slate-700">
                <span id="inn-crr">CRR: 0.00</span>
                <span id="inn-rrr" class="text-trophy-700 hidden">RRR: 0.00</span>
                <span id="inn-target-info" class="text-sky-700 hidden">Target: 0</span>
              </div>
            </div>

            <!-- Direct Score Entry Inputs (4 cols) -->
            <div class="lg:col-span-4 grid grid-cols-3 gap-2 bg-white p-3 rounded-xl border border-slate-200 shadow-sm">
              <div>
                <label class="block text-[10px] uppercase tracking-wider text-slate-500 font-bold mb-1">Runs</label>
                <input id="direct-runs" type="number" min="0" onchange="applyDirectScore()" class="w-full bg-slate-50 border border-slate-300 rounded-lg px-2.5 py-1.5 font-mono text-base font-bold text-slate-900 focus:border-turf-600 focus:outline-none" />
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider text-slate-500 font-bold mb-1">Wickets</label>
                <input id="direct-wickets" type="number" min="0" max="10" onchange="applyDirectScore()" class="w-full bg-slate-50 border border-slate-300 rounded-lg px-2.5 py-1.5 font-mono text-base font-bold text-leather-600 focus:border-leather-600 focus:outline-none" />
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider text-slate-500 font-bold mb-1">Overs (e.g. 7.4)</label>
                <input id="direct-overs" type="text" onchange="applyDirectScore()" class="w-full bg-slate-50 border border-slate-300 rounded-lg px-2.5 py-1.5 font-mono text-base font-bold text-turf-700 focus:border-turf-600 focus:outline-none" />
              </div>
              <div class="col-span-3 flex items-center justify-between pt-1">
                <label class="inline-flex items-center gap-2 text-xs text-slate-700 font-medium cursor-pointer">
                  <input id="direct-allout" type="checkbox" onchange="applyDirectScore()" class="rounded border-slate-300 text-leather-600 focus:ring-0" />
                  <span>Team All-Out (Counts full quota for NRR)</span>
                </label>
              </div>
            </div>

            <!-- Quick Ball-by-Ball Scorer Buttons (3 cols) -->
            <div class="lg:col-span-3 bg-white p-3 rounded-xl border border-turf-600/30 shadow-sm">
              <div class="flex items-center justify-between mb-2">
                <span class="text-[11px] font-bold uppercase tracking-wider text-turf-700">Ball-by-Ball Tap</span>
                <button onclick="undoLastBall()" class="text-xs text-slate-600 hover:text-slate-900 font-bold underline py-1 px-1">Undo Ball</button>
              </div>
              <div class="grid grid-cols-5 gap-2">
                <button onclick="recordBall(0, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 active:scale-95 font-mono font-bold text-base text-slate-800 border border-slate-300 transition">0</button>
                <button onclick="recordBall(1, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 active:scale-95 font-mono font-bold text-base text-slate-900 border border-slate-300 transition">1</button>
                <button onclick="recordBall(2, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 active:scale-95 font-mono font-bold text-base text-slate-900 border border-slate-300 transition">2</button>
                <button onclick="recordBall(3, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 active:scale-95 font-mono font-bold text-base text-slate-900 border border-slate-300 transition">3</button>
                <button onclick="recordBall(4, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-turf-600 hover:bg-turf-700 active:scale-95 font-mono font-bold text-base text-white shadow-sm transition">4</button>
                <button onclick="recordBall(6, 'legal')" class="min-h-[44px] py-2.5 rounded-xl bg-trophy-600 hover:bg-trophy-700 active:scale-95 font-mono font-bold text-base text-white shadow-sm transition">6</button>
                <button onclick="recordBall(0, 'wicket')" class="min-h-[44px] py-2.5 rounded-xl bg-leather-600 hover:bg-leather-700 active:scale-95 font-mono font-bold text-base text-white shadow-sm transition">W</button>
                <button onclick="recordBall(1, 'wide')" class="min-h-[44px] py-2.5 rounded-xl bg-sky-100 hover:bg-sky-200 active:scale-95 font-mono font-bold text-xs text-sky-800 border border-sky-300 transition">WD</button>
                <button onclick="recordBall(1, 'noball')" class="min-h-[44px] py-2.5 rounded-xl bg-sky-100 hover:bg-sky-200 active:scale-95 font-mono font-bold text-xs text-sky-800 border border-sky-300 transition">NB</button>
                <button onclick="clearBallLog()" class="min-h-[44px] py-2.5 rounded-xl bg-slate-50 hover:bg-slate-200 active:scale-95 font-mono text-[11px] font-bold text-slate-600 border border-slate-300 transition" title="Clear Timeline">CLR</button>
              </div>
            </div>

          </div>

          <!-- Recent Balls Timeline Strip -->
          <div class="flex items-center gap-2 overflow-x-auto pb-1">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-600 flex-shrink-0">Ball Timeline:</span>
            <div id="ball-timeline-strip" class="flex items-center gap-1.5 min-h-[28px]">
              <span class="text-xs text-slate-400 italic">Tap ball buttons above to log over-by-over events...</span>
            </div>
          </div>

          <!-- BATTING & BOWLING PLAYER SCORECARDS (Feeds Orange & Purple Caps) -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
            
            <!-- Batting Scorecard -->
            <div class="bg-white rounded-xl border border-slate-300 overflow-hidden shadow-sm">
              <div class="px-4 py-2.5 bg-orange-50 border-b border-orange-200 flex items-center justify-between">
                <h4 class="font-display uppercase tracking-wider text-sm font-bold text-orange-800">Batting Scorecard (Orange Cap Stats)</h4>
                <button onclick="addBatterRow()" class="px-2.5 py-1 rounded-lg bg-turf-600 hover:bg-turf-700 text-white text-xs font-bold shadow-sm">+ Add Batter</button>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-xs text-left">
                  <thead class="bg-slate-50 text-slate-600 uppercase font-display border-b border-slate-200">
                    <tr>
                      <th class="py-2 px-3">Batter Name</th>
                      <th class="py-2 px-2 text-center">R</th>
                      <th class="py-2 px-2 text-center">B</th>
                      <th class="py-2 px-2 text-center">4s</th>
                      <th class="py-2 px-2 text-center">6s</th>
                      <th class="py-2 px-2 text-right">SR</th>
                      <th class="py-2 px-2"></th>
                    </tr>
                  </thead>
                  <tbody id="batting-card-body" class="divide-y divide-slate-200">
                    <!-- Dynamic rows -->
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Bowling Scorecard -->
            <div class="bg-white rounded-xl border border-slate-300 overflow-hidden shadow-sm">
              <div class="px-4 py-2.5 bg-purple-50 border-b border-purple-200 flex items-center justify-between">
                <h4 class="font-display uppercase tracking-wider text-sm font-bold text-purple-800">Bowling Scorecard (Purple Cap Stats)</h4>
                <button onclick="addBowlerRow()" class="px-2.5 py-1 rounded-lg bg-purple-700 hover:bg-purple-800 text-white text-xs font-bold shadow-sm">+ Add Bowler</button>
              </div>
              <div class="overflow-x-auto">
                <table class="w-full text-xs text-left">
                  <thead class="bg-slate-50 text-slate-600 uppercase font-display border-b border-slate-200">
                    <tr>
                      <th class="py-2 px-3">Bowler Name</th>
                      <th class="py-2 px-2 text-center">O</th>
                      <th class="py-2 px-2 text-center">R</th>
                      <th class="py-2 px-2 text-center">W</th>
                      <th class="py-2 px-2 text-right">ECON</th>
                      <th class="py-2 px-2"></th>
                    </tr>
                  </thead>
                  <tbody id="bowling-card-body" class="divide-y divide-slate-200">
                    <!-- Dynamic rows -->
                  </tbody>
                </table>
              </div>
            </div>

          </div>

          <!-- Modal Footer Actions -->
          <div class="pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <div id="modal-result-preview" class="text-sm font-bold text-trophy-700">
              Result: Match in progress
            </div>
            <div class="flex items-center gap-3">
              <button onclick="markMatchCompleted()" class="px-5 py-2.5 rounded-xl bg-turf-700 hover:bg-emerald-900 text-white font-display text-sm font-bold uppercase tracking-wider shadow-md transition">
                Save &amp; Finalize Result
              </button>
              <button onclick="closeMatchScorer()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 text-sm font-semibold transition">
                Done
              </button>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- FIREBASE REAL-TIME CLOUD SYNC MODULE (MULTI-DEVICE ROOM ENGINE)       -->
  <!-- ===================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, getDoc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    window.__cloudSync = {
      enabled: false,
      db: null,
      auth: null,
      user: null,
      appId: typeof __app_id !== 'undefined' ? __app_id : 'lt-cricket-live',
      unsubscribe: null,
      lastSyncedAt: 0
    };

    async function initCloudSync() {
      try {
        if (typeof __firebase_config === 'undefined' || !__firebase_config) {
          window.updateSyncIndicator('offline', 'Offline Local Mode');
          return;
        }
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }

        window.__cloudSync.db = db;
        window.__cloudSync.auth = auth;
        window.__cloudSync.user = auth.currentUser;
        window.__cloudSync.enabled = true;

        if (window.subscribeToRoom) {
          window.subscribeToRoom(window.currentRoomCode, false);
        }
      } catch (err) {
        console.warn('Cloud sync unavailable, using local storage:', err);
        if (window.updateSyncIndicator) {
          window.updateSyncIndicator('offline', 'Local Mode (Offline)');
        }
      }
    }

    window.subscribeToRoom = async function(rawCode, isUserInitiated = false) {
      const code = window.normalizeRoomCode(rawCode);
      window.currentRoomCode = code;
      window.location.hash = code;
      const inputEl = document.getElementById('room-code-input');
      if (inputEl) inputEl.value = code;

      if (!window.__cloudSync.enabled || !window.__cloudSync.user || !window.__cloudSync.db) {
        window.state = window.loadLocalState(code);
        window.renderAll();
        window.updateSyncIndicator('offline', `Local Room: ${code}`);
        return;
      }

      if (window.__cloudSync.unsubscribe) {
        window.__cloudSync.unsubscribe();
        window.__cloudSync.unsubscribe = null;
      }

      window.updateSyncIndicator('connecting', `Syncing ${code}...`);

      const docRef = doc(
        window.__cloudSync.db,
        'artifacts',
        window.__cloudSync.appId,
        'public',
        'data',
        'cricket_rooms',
        code
      );

      try {
        const snap = await getDoc(docRef);
        if (!snap.exists()) {
          // Initialize room in cloud with current or fresh state
          const initialPayload = isUserInitiated ? window.createInitialState() : window.loadLocalState(code);
          initialPayload.updatedAt = Date.now();
          initialPayload.updatedBy = window.__cloudSync.user.uid;
          window.state = initialPayload;
          window.saveLocalState(code, window.state);
          await setDoc(docRef, {
            code,
            payload: JSON.stringify(window.state),
            updatedAt: window.state.updatedAt
          });
        }
      } catch (e) {
        console.error('Error checking room doc:', e);
      }

      window.__cloudSync.unsubscribe = onSnapshot(
        docRef,
        (snapshot) => {
          if (!snapshot.exists()) return;
          const data = snapshot.data();
          if (!data || !data.payload) return;

          try {
            const incoming = JSON.parse(data.payload);
            const incomingTs = incoming.updatedAt || data.updatedAt || 0;

            // Apply remote snapshot if newer or initial load
            if (incomingTs >= (window.state.updatedAt || 0)) {
              window.state = incoming;
              saveLocalState(code, window.state);
              renderAll();
              if (!document.getElementById('scorer-modal').classList.contains('hidden')) {
                renderScorerModal();
              }
            }

            const timeStr = new Date(incomingTs || Date.now()).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            window.updateSyncIndicator('synced', `Live Synced • ${code}`, `Updated ${timeStr}`);
          } catch (parseErr) {
            console.error('Failed to parse synced state:', parseErr);
          }
        },
        (error) => {
          console.error('Firestore listener error:', error);
          window.updateSyncIndicator('offline', `Sync Paused (${code})`);
        }
      );
    };

    window.pushStateToCloud = async function(code, stateObj) {
      if (!window.__cloudSync.enabled || !window.__cloudSync.user || !window.__cloudSync.db) return;
      try {
        const docRef = doc(
          window.__cloudSync.db,
          'artifacts',
          window.__cloudSync.appId,
          'public',
          'data',
          'cricket_rooms',
          code
        );
        await setDoc(docRef, {
          code,
          payload: JSON.stringify(stateObj),
          updatedAt: stateObj.updatedAt || Date.now()
        });
      } catch (err) {
        console.error('Cloud push failed:', err);
        window.updateSyncIndicator('offline', 'Sync Retry Pending...');
      }
    };

    initCloudSync();
  </script>

  <!-- ===================================================================== -->
  <!-- JAVASCRIPT TOURNAMENT ENGINE & REAL-TIME NRR CALCULATOR               -->
  <!-- ===================================================================== -->
  <script>
    const STORAGE_KEY_PREFIX = 'lt_cricket_room_';
    const DEFAULT_ROOM_CODE = 'LNT-CUP-2026';

    function normalizeRoomCode(raw) {
      const cleaned = String(raw || '').toUpperCase().replace(/[^A-Z0-9-]/g, '').slice(0, 20);
      return cleaned || DEFAULT_ROOM_CODE;
    }

    function getInitialRoomCode() {
      const hashCode = window.location.hash ? window.location.hash.replace('#', '') : '';
      if (hashCode) return normalizeRoomCode(hashCode);
      const lastRoom = localStorage.getItem('lt_cricket_last_room');
      return normalizeRoomCode(lastRoom || DEFAULT_ROOM_CODE);
    }

    let currentRoomCode = getInitialRoomCode();

    // Default 4 L&T Corporate Teams (Daylight Palette)
    const DEFAULT_TEAMS = [
      { id: 't1', name: 'L&T Heavyweights', short: 'LTH', captain: 'Vikram Deshmukh', color: '#D97706', badgeBg: 'from-amber-50 to-white', border: 'border-amber-300' },
      { id: 't2', name: 'L&T Infra Strikers', short: 'LTI', captain: 'Rohan Kulkarni', color: '#15803D', badgeBg: 'from-emerald-50 to-white', border: 'border-emerald-300' },
      { id: 't3', name: 'L&T Tech Mavericks', short: 'LTM', captain: 'Aditya Sharma', color: '#0284C7', badgeBg: 'from-sky-50 to-white', border: 'border-sky-300' },
      { id: 't4', name: 'L&T Power Warriors', short: 'LPW', captain: 'Siddharth Nair', color: '#C81E1E', badgeBg: 'from-red-50 to-white', border: 'border-red-300' }
    ];

    function createEmptyMatch(id, stage, label, team1Id, team2Id, timeSlot) {
      return {
        id,
        stage,
        label,
        timeSlot,
        team1Id,
        team2Id,
        status: 'upcoming',
        tossNote: '',
        motm: '',
        innings: [
          { battingTeamId: team1Id, bowlingTeamId: team2Id, runs: 0, wickets: 0, overs: 0, allOut: false, ballsLog: [], batters: [], bowlers: [] },
          { battingTeamId: team2Id, bowlingTeamId: team1Id, runs: 0, wickets: 0, overs: 0, allOut: false, ballsLog: [], batters: [], bowlers: [] }
        ]
      };
    }

    function createInitialState() {
      return {
        title: 'L&T CHAMPIONS TROPHY 2026',
        venue: 'L&T Turf Arena • Main Cricket Ground',
        maxOvers: 8,
        updatedAt: Date.now(),
        teams: JSON.parse(JSON.stringify(DEFAULT_TEAMS)),
        matches: [
          createEmptyMatch(1, 'league', 'Match 1 • League Opener', 't1', 't2', '09:00 AM'),
          createEmptyMatch(2, 'league', 'Match 2 • League Stage', 't3', 't4', '10:15 AM'),
          createEmptyMatch(3, 'league', 'Match 3 • League Stage', 't1', 't3', '11:30 AM'),
          createEmptyMatch(4, 'league', 'Match 4 • League Stage', 't2', 't4', '01:30 PM'),
          createEmptyMatch(5, 'league', 'Match 5 • League Stage', 't1', 't4', '02:45 PM'),
          createEmptyMatch(6, 'league', 'Match 6 • Virtual Semi-Final', 't2', 't3', '04:00 PM'),
          createEmptyMatch(7, 'final',  'Match 7 • GRAND FINALE', 't1', 't2', '05:30 PM')
        ]
      };
    }

    function loadLocalState(code) {
      try {
        const saved = localStorage.getItem(STORAGE_KEY_PREFIX + code);
        if (saved) {
          return JSON.parse(saved);
        }
      } catch (e) {
        console.error('Failed to load local state:', e);
      }
      return createInitialState();
    }

    function saveLocalState(code, stateObj) {
      try {
        localStorage.setItem(STORAGE_KEY_PREFIX + code, JSON.stringify(stateObj));
        localStorage.setItem('lt_cricket_last_room', code);
      } catch (e) {
        console.error('Failed to save local state:', e);
      }
    }

    window.state = loadLocalState(currentRoomCode);
    let activeMatchIndex = 0;
    let activeInningsIndex = 0;

    function saveState() {
      window.state.updatedAt = Date.now();
      saveLocalState(currentRoomCode, window.state);
      if (window.pushStateToCloud) {
        window.pushStateToCloud(currentRoomCode, window.state);
      }
    }

    function updateSyncIndicator(mode, label, timeLabel = '') {
      const dot = document.getElementById('sync-status-dot');
      const text = document.getElementById('sync-status-text');
      const timeEl = document.getElementById('sync-last-updated');
      if (!dot || !text) return;

      text.textContent = label;
      if (timeEl && timeLabel) timeEl.textContent = timeLabel;

      if (mode === 'synced') {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-turf-500 animate-ping';
      } else if (mode === 'connecting') {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-500 animate-pulse';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-slate-400';
      }
    }

    function joinTournamentRoom() {
      const raw = document.getElementById('room-code-input').value;
      const code = normalizeRoomCode(raw);
      if (window.subscribeToRoom) {
        window.subscribeToRoom(code, false);
      }
      showToast(`Joined Tournament Room: ${code}`);
    }

    function generateNewRoomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let rand = '';
      for (let i = 0; i < 6; i++) {
        rand += chars[Math.floor(Math.random() * chars.length)];
      }
      const newCode = `LNT-${rand}`;
      document.getElementById('room-code-input').value = newCode;
      if (window.subscribeToRoom) {
        window.subscribeToRoom(newCode, true);
      }
      showToast(`Created New Live Room: ${newCode}`);
    }

    function copyRoomShareLink() {
      const code = normalizeRoomCode(document.getElementById('room-code-input').value || currentRoomCode);
      const baseUrl = window.location.href.split('#')[0];
      const shareUrl = `${baseUrl}#${code}`;

      const tempInput = document.createElement('input');
      tempInput.value = shareUrl;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand('copy');
        showToast(`Copied invite link for room ${code}!`);
      } catch (err) {
        showToast(`Room Code: ${code}`);
      }
      document.body.removeChild(tempInput);
    }

    window.addEventListener('hashchange', () => {
      const newCode = getInitialRoomCode();
      if (newCode !== currentRoomCode && window.subscribeToRoom) {
        window.subscribeToRoom(newCode, false);
      }
    });

    // Cricket Overs Math Utilities
    function oversToBalls(oversFloat) {
      const str = String(oversFloat || 0);
      const parts = str.split('.');
      const wholeOvers = parseInt(parts[0], 10) || 0;
      const remBalls = parts[1] ? Math.min(5, parseInt(parts[1][0], 10) || 0) : 0;
      return wholeOvers * 6 + remBalls;
    }

    function ballsToOversFloat(totalBalls) {
      const w = Math.floor(totalBalls / 6);
      const r = totalBalls % 6;
      return parseFloat(`${w}.${r}`);
    }

    function oversToDecimal(oversFloat) {
      return oversToBalls(oversFloat) / 6;
    }

    function getTeamById(id) {
      return state.teams.find(t => t.id === id) || state.teams[0];
    }

    // =========================================================================
    // POINTS TABLE & NRR CALCULATION ENGINE
    // =========================================================================
    function calculateStandings() {
      const table = {};
      window.state.teams.forEach(t => {
        table[t.id] = {
          team: t,
          played: 0,
          won: 0,
          lost: 0,
          tied: 0,
          points: 0,
          runsFor: 0,
          oversFacedDec: 0,
          runsAgainst: 0,
          oversBowledDec: 0,
          nrr: 0,
          form: [],
          fours: 0,
          sixes: 0
        };
      });

      window.state.matches.forEach(match => {
        match.innings.forEach(inn => {
          const batRow = table[inn.battingTeamId];
          if (batRow && inn.batters) {
            inn.batters.forEach(b => {
              batRow.fours += (parseInt(b.fours, 10) || 0);
              batRow.sixes += (parseInt(b.sixes, 10) || 0);
            });
          }
        });

        if (match.stage !== 'league') return;
        if (match.status !== 'completed' && match.status !== 'tied') return;

        const inn1 = match.innings[0];
        const inn2 = match.innings[1];
        const row1 = table[inn1.battingTeamId];
        const row2 = table[inn2.battingTeamId];
        if (!row1 || !row2) return;

        row1.played += 1;
        row2.played += 1;

        const maxOv = parseFloat(window.state.maxOvers) || 8;
        const inn1EffectiveOv = (inn1.allOut || inn1.wickets >= 10) ? maxOv : Math.min(maxOv, oversToDecimal(inn1.overs));
        const inn2EffectiveOv = (inn2.allOut || inn2.wickets >= 10) ? maxOv : Math.min(maxOv, oversToDecimal(inn2.overs));

        row1.runsFor += (parseInt(inn1.runs, 10) || 0);
        row1.oversFacedDec += inn1EffectiveOv;
        row1.runsAgainst += (parseInt(inn2.runs, 10) || 0);
        row1.oversBowledDec += inn2EffectiveOv;

        row2.runsFor += (parseInt(inn2.runs, 10) || 0);
        row2.oversFacedDec += inn2EffectiveOv;
        row2.runsAgainst += (parseInt(inn1.runs, 10) || 0);
        row2.oversBowledDec += inn1EffectiveOv;

        const r1 = parseInt(inn1.runs, 10) || 0;
        const r2 = parseInt(inn2.runs, 10) || 0;

        if (match.status === 'tied' || r1 === r2) {
          row1.tied += 1;
          row2.tied += 1;
          row1.points += 1;
          row2.points += 1;
          row1.form.push('T');
          row2.form.push('T');
        } else if (r1 > r2) {
          row1.won += 1;
          row1.points += 2;
          row1.form.push('W');
          row2.lost += 1;
          row2.form.push('L');
        } else {
          row2.won += 1;
          row2.points += 2;
          row2.form.push('W');
          row1.lost += 1;
          row1.form.push('L');
        }
      });

      const standings = Object.values(table).map(row => {
        const forRate = row.oversFacedDec > 0 ? (row.runsFor / row.oversFacedDec) : 0;
        const againstRate = row.oversBowledDec > 0 ? (row.runsAgainst / row.oversBowledDec) : 0;
        row.nrr = (row.oversFacedDec > 0 || row.oversBowledDec > 0) ? (forRate - againstRate) : 0;
        row.scoringRate = forRate;
        return row;
      });

      standings.sort((a, b) => {
        if (b.points !== a.points) return b.points - a.points;
        if (b.won !== a.won) return b.won - a.won;
        return b.nrr - a.nrr;
      });

      return standings;
    }

    // =========================================================================
    // PLAYER LEADERBOARDS (ORANGE CAP & PURPLE CAP)
    // =========================================================================
    function calculatePlayerLeaders() {
      const battersMap = {};
      const bowlersMap = {};

      window.state.matches.forEach(match => {
        match.innings.forEach(inn => {
          const batTeam = getTeamById(inn.battingTeamId);
          const bowlTeam = getTeamById(inn.bowlingTeamId);

          (inn.batters || []).forEach(b => {
            const name = (b.name || '').trim();
            if (!name) return;
            const key = `${name.toLowerCase()}_${batTeam.id}`;
            if (!battersMap[key]) {
              battersMap[key] = { name, team: batTeam, runs: 0, balls: 0, fours: 0, sixes: 0, innings: 0 };
            }
            battersMap[key].runs += (parseInt(b.runs, 10) || 0);
            battersMap[key].balls += (parseInt(b.balls, 10) || 0);
            battersMap[key].fours += (parseInt(b.fours, 10) || 0);
            battersMap[key].sixes += (parseInt(b.sixes, 10) || 0);
            battersMap[key].innings += 1;
          });

          (inn.bowlers || []).forEach(bw => {
            const name = (bw.name || '').trim();
            if (!name) return;
            const key = `${name.toLowerCase()}_${bowlTeam.id}`;
            if (!bowlersMap[key]) {
              bowlersMap[key] = { name, team: bowlTeam, wickets: 0, runs: 0, oversDec: 0 };
            }
            bowlersMap[key].wickets += (parseInt(bw.wickets, 10) || 0);
            bowlersMap[key].runs += (parseInt(bw.runs, 10) || 0);
            bowlersMap[key].oversDec += oversToDecimal(bw.overs || 0);
          });
        });
      });

      const topBatters = Object.values(battersMap).sort((a, b) => b.runs - a.runs || a.balls - b.balls);
      const topBowlers = Object.values(bowlersMap).sort((a, b) => b.wickets - a.wickets || (a.runs / (a.oversDec || 1)) - (b.runs / (b.oversDec || 1)));

      return { topBatters, topBowlers };
    }

    function getMatchResultText(match) {
      const t1 = getTeamById(match.innings[0].battingTeamId);
      const t2 = getTeamById(match.innings[1].battingTeamId);
      const r1 = parseInt(match.innings[0].runs, 10) || 0;
      const r2 = parseInt(match.innings[1].runs, 10) || 0;
      const w2 = parseInt(match.innings[1].wickets, 10) || 0;

      if (match.status === 'upcoming') return `Scheduled • ${match.timeSlot}`;
      if (match.status === 'live') {
        if (r2 > 0 || match.innings[1].overs > 0) {
          const need = (r1 + 1) - r2;
          return need > 0 ? `LIVE: ${t2.short} need ${need} runs to win` : `LIVE: ${t2.short} crossed target!`;
        }
        return `LIVE: ${t1.short} batting first (${r1}/${match.innings[0].wickets})`;
      }
      if (match.status === 'tied' || r1 === r2) {
        return `Match Tied (${r1} all)`;
      }
      if (r1 > r2) {
        return `${t1.name} won by ${r1 - r2} runs`;
      } else {
        const wicketsLeft = Math.max(1, 10 - w2);
        return `${t2.name} won by ${wicketsLeft} wicket${wicketsLeft > 1 ? 's' : ''}`;
      }
    }

    // =========================================================================
    // RENDER ALL DASHBOARD SECTIONS
    // =========================================================================
    function renderAll() {
      document.getElementById('tournament-title-input').value = window.state.title;
      document.getElementById('tournament-venue-input').value = window.state.venue;
      document.getElementById('tournament-overs-input').value = window.state.maxOvers;

      const standings = calculateStandings();
      const { topBatters, topBowlers } = calculatePlayerLeaders();

      const finalMatch = window.state.matches[6];
      if (finalMatch && finalMatch.status === 'upcoming' && !finalMatch.manualTeams) {
        finalMatch.team1Id = standings[0].team.id;
        finalMatch.team2Id = standings[1].team.id;
        finalMatch.innings[0].battingTeamId = standings[0].team.id;
        finalMatch.innings[0].bowlingTeamId = standings[1].team.id;
        finalMatch.innings[1].battingTeamId = standings[1].team.id;
        finalMatch.innings[1].bowlingTeamId = standings[0].team.id;
      }

      renderKPIStrip(standings, topBatters, topBowlers);
      renderTeamsGrid(standings);
      renderPointsTable(standings);
      renderGrandFinaleCard(standings);
      renderMatchesGrid();
      renderInfographics(standings, topBatters, topBowlers);
    }

    function renderKPIStrip(standings, topBatters, topBowlers) {
      const completedCount = window.state.matches.filter(m => m.status === 'completed' || m.status === 'tied').length;
      let totalRuns = 0;
      let totalWickets = 0;
      let totalSixes = 0;

      window.state.matches.forEach(m => {
        m.innings.forEach(inn => {
          totalRuns += (parseInt(inn.runs, 10) || 0);
          totalWickets += (parseInt(inn.wickets, 10) || 0);
          (inn.batters || []).forEach(b => totalSixes += (parseInt(b.sixes, 10) || 0));
        });
      });

      const kpis = [
        { label: 'Matches Completed', val: `${completedCount} / 7`, sub: `${7 - completedCount} Remaining`, accent: 'text-turf-700', border: 'border-turf-600/30', bg: 'bg-emerald-50/40' },
        { label: 'Tournament Runs', val: totalRuns, sub: `${totalSixes} Massive Sixes`, accent: 'text-trophy-700', border: 'border-trophy-500/40', bg: 'bg-amber-50/40' },
        { label: 'Wickets Fallen', val: totalWickets, sub: `${window.state.maxOvers} Overs Format`, accent: 'text-leather-600', border: 'border-leather-600/30', bg: 'bg-red-50/40' },
        { label: 'Table Topper', val: standings[0].team.short, sub: `${standings[0].points} Pts • NRR ${standings[0].nrr >= 0 ? '+' : ''}${standings[0].nrr.toFixed(3)}`, accent: 'text-sky-700', border: 'border-sky-600/30', bg: 'bg-sky-50/40' }
      ];

      document.getElementById('kpi-strip').innerHTML = kpis.map(k => `
        <div class="card-stadium rounded-2xl p-4 border ${k.border} ${k.bg}">
          <div class="text-[11px] font-bold uppercase tracking-wider text-slate-500">${k.label}</div>
          <div class="font-display text-2xl sm:text-3xl font-bold ${k.accent} mt-1">${k.val}</div>
          <div class="text-xs text-slate-600 font-medium mt-0.5">${k.sub}</div>
        </div>
      `).join('');
    }

    function renderTeamsGrid(standings) {
      const rankMap = {};
      standings.forEach((s, idx) => rankMap[s.team.id] = idx + 1);

      document.getElementById('teams-grid').innerHTML = window.state.teams.map(team => {
        const rank = rankMap[team.id];
        return `
          <div class="card-stadium rounded-2xl p-4 border ${team.border} bg-gradient-to-br ${team.badgeBg} relative overflow-hidden">
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2.5">
                <span class="w-9 h-9 rounded-xl flex items-center justify-center font-display font-bold text-sm text-white shadow-sm" style="background-color: ${team.color}">
                  ${team.short}
                </span>
                <span class="px-2.5 py-0.5 rounded-md bg-white text-[11px] font-mono font-bold text-slate-700 border border-slate-200 shadow-sm">
                  Rank #${rank}
                </span>
              </div>
              <input type="color" value="${team.color}" onchange="updateTeamField('${team.id}', 'color', this.value)" class="w-6 h-6 rounded cursor-pointer bg-transparent border-0 no-print" title="Team Color" />
            </div>

            <input type="text" value="${team.name}" onchange="updateTeamField('${team.id}', 'name', this.value)"
              class="w-full bg-transparent font-display text-xl uppercase font-bold text-slate-900 tracking-wide focus:outline-none focus:border-b-2 focus:border-slate-400 mb-1" />

            <div class="flex items-center gap-1.5 text-xs text-slate-600">
              <span class="text-slate-500 font-bold">Capt:</span>
              <input type="text" value="${team.captain}" onchange="updateTeamField('${team.id}', 'captain', this.value)"
                class="bg-transparent text-slate-800 font-semibold focus:outline-none focus:border-b focus:border-slate-400 w-full" />
            </div>
          </div>
        `;
      }).join('');
    }

    function renderPointsTable(standings) {
      document.getElementById('points-table-body').innerHTML = standings.map((row, idx) => {
        const isQualified = idx < 2;
        const nrrStr = `${row.nrr >= 0 ? '+' : ''}${row.nrr.toFixed(3)}`;
        const formBadges = row.form.length > 0
          ? row.form.map(f => {
              const cls = f === 'W' ? 'bg-turf-600 text-white' : f === 'L' ? 'bg-leather-600 text-white' : 'bg-slate-500 text-white';
              return `<span class="w-5 h-5 rounded-md inline-flex items-center justify-center font-mono text-[10px] font-bold ${cls}">${f}</span>`;
            }).join(' ')
          : '<span class="text-xs text-slate-400">-</span>';

        return `
          <tr class="${isQualified ? 'bg-emerald-50/70' : 'hover:bg-slate-50'} transition">
            <td class="py-3.5 px-4 font-display font-bold text-base">
              <span class="inline-flex items-center justify-center w-7 h-7 rounded-lg ${isQualified ? 'bg-trophy-600 text-white shadow-sm' : 'bg-slate-100 text-slate-700 border border-slate-200'}">
                ${idx + 1}
              </span>
            </td>
            <td class="py-3.5 px-4">
              <div class="flex items-center gap-2.5">
                <span class="w-3 h-3 rounded-full flex-shrink-0" style="background-color: ${row.team.color}"></span>
                <div>
                  <div class="font-bold text-slate-900 flex items-center gap-1.5">
                    ${row.team.name}
                    ${isQualified ? '<span class="px-1.5 py-0.2 rounded text-[10px] font-display uppercase bg-turf-100 text-turf-700 border border-turf-600/30 font-bold">Q</span>' : ''}
                  </div>
                  <div class="text-[11px] text-slate-500">Capt: ${row.team.captain}</div>
                </div>
              </div>
            </td>
            <td class="py-3.5 px-3 text-center font-mono font-semibold text-slate-700">${row.played}</td>
            <td class="py-3.5 px-3 text-center font-mono font-bold text-turf-700">${row.won}</td>
            <td class="py-3.5 px-3 text-center font-mono font-semibold text-leather-600">${row.lost}</td>
            <td class="py-3.5 px-3 text-center font-mono text-slate-500">${row.tied}</td>
            <td class="py-3.5 px-3 text-center font-display text-lg font-bold text-trophy-700">${row.points}</td>
            <td class="py-3.5 px-4 text-right font-mono font-bold ${row.nrr >= 0 ? 'text-turf-700' : 'text-leather-600'}">${nrrStr}</td>
            <td class="py-3.5 px-4 text-center whitespace-nowrap">${formBadges}</td>
          </tr>
        `;
      }).join('');
    }

    function renderGrandFinaleCard(standings) {
      const finalMatch = window.state.matches[6];
      const t1 = getTeamById(finalMatch.innings[0].battingTeamId);
      const t2 = getTeamById(finalMatch.innings[1].battingTeamId);
      const inn1 = finalMatch.innings[0];
      const inn2 = finalMatch.innings[1];

      const badge = document.getElementById('final-status-badge');
      badge.textContent = finalMatch.status.toUpperCase();
      badge.className = finalMatch.status === 'completed'
        ? 'px-2.5 py-0.5 rounded-md bg-turf-100 border border-turf-600/30 text-xs font-bold text-turf-700'
        : finalMatch.status === 'live'
        ? 'px-2.5 py-0.5 rounded-md bg-leather-600 text-xs font-bold text-white animate-pulse'
        : 'px-2.5 py-0.5 rounded-md bg-white border border-slate-300 text-xs font-semibold text-slate-700';

      const resultText = getMatchResultText(finalMatch);

      document.getElementById('finale-matchup-box').innerHTML = `
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-lg flex items-center justify-center font-display font-bold text-xs text-white" style="background-color: ${t1.color}">${t1.short}</span>
            <div>
              <div class="font-bold text-slate-900 text-sm">${t1.name}</div>
              <div class="text-[11px] text-slate-500">League #1 Seed</div>
            </div>
          </div>
          <div class="font-mono font-bold text-base text-slate-900">
            ${finalMatch.status === 'upcoming' ? '--/--' : `${inn1.runs}/${inn1.wickets} <span class="text-xs text-slate-500">(${inn1.overs})</span>`}
          </div>
        </div>

        <div class="flex items-center gap-2">
          <div class="h-px flex-1 bg-slate-200"></div>
          <span class="font-display text-xs font-bold uppercase tracking-widest text-trophy-700">VS</span>
          <div class="h-px flex-1 bg-slate-200"></div>
        </div>

        <div class="flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-lg flex items-center justify-center font-display font-bold text-xs text-white" style="background-color: ${t2.color}">${t2.short}</span>
            <div>
              <div class="font-bold text-slate-900 text-sm">${t2.name}</div>
              <div class="text-[11px] text-slate-500">League #2 Seed</div>
            </div>
          </div>
          <div class="font-mono font-bold text-base text-slate-900">
            ${finalMatch.status === 'upcoming' ? '--/--' : `${inn2.runs}/${inn2.wickets} <span class="text-xs text-slate-500">(${inn2.overs})</span>`}
          </div>
        </div>

        <div class="pt-2.5 border-t border-slate-200 text-center">
          <div class="text-xs font-bold ${finalMatch.status === 'completed' ? 'text-trophy-700' : 'text-slate-600'}">
            ${finalMatch.status === 'completed' ? '🏆 ' + resultText : resultText}
          </div>
          ${finalMatch.motm ? `<div class="text-[11px] text-turf-700 font-semibold mt-1">★ POTM: ${finalMatch.motm}</div>` : ''}
        </div>
      `;

      document.getElementById('finale-cta-text').textContent =
        finalMatch.status === 'completed' ? 'View Final Scorecard' : 'Score Grand Finale';
    }

    function renderMatchesGrid() {
      document.getElementById('matches-grid').innerHTML = window.state.matches.map((match, idx) => {
        const t1 = getTeamById(match.innings[0].battingTeamId);
        const t2 = getTeamById(match.innings[1].battingTeamId);
        const inn1 = match.innings[0];
        const inn2 = match.innings[1];
        const isFinal = match.stage === 'final';

        const statusBadge = match.status === 'live'
          ? '<span class="px-2 py-0.5 rounded bg-leather-600 text-white font-display text-[11px] uppercase tracking-wider font-bold animate-pulse">LIVE</span>'
          : match.status === 'completed' || match.status === 'tied'
          ? '<span class="px-2 py-0.5 rounded bg-turf-100 text-turf-700 border border-turf-600/30 font-display text-[11px] uppercase tracking-wider font-bold">FINAL</span>'
          : '<span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 border border-slate-200 font-display text-[11px] uppercase tracking-wider font-semibold">UPCOMING</span>';

        return `
          <div onclick="openMatchScorer(${idx})" class="card-stadium rounded-2xl p-4 cursor-pointer hover:border-turf-600 hover:shadow-md transition group ${isFinal ? 'border-2 border-trophy-500/70 md:col-span-2 lg:col-span-3 bg-gradient-to-r from-amber-50/70 via-white to-emerald-50/50' : ''}">
            <div class="flex items-center justify-between gap-2 mb-3">
              <div class="flex items-center gap-2">
                <span class="font-display text-xs uppercase tracking-wider font-bold ${isFinal ? 'text-trophy-700' : 'text-slate-500'}">
                  ${match.label}
                </span>
              </div>
              <div class="flex items-center gap-2">
                ${statusBadge}
                <span class="text-xs text-turf-700 font-bold group-hover:translate-x-0.5 transition">Scorecard →</span>
              </div>
            </div>

            <div class="space-y-2.5">
              <!-- Innings 1 Team -->
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                  <span class="w-7 h-7 rounded-lg flex items-center justify-center font-display font-bold text-xs text-white" style="background-color: ${t1.color}">${t1.short}</span>
                  <span class="font-bold text-sm sm:text-base text-slate-900">${t1.name}</span>
                </div>
                <div class="font-mono font-bold text-sm sm:text-base text-slate-900">
                  ${match.status === 'upcoming' ? '<span class="text-slate-400 text-xs font-sans font-normal">Yet to bat</span>' : `${inn1.runs}/${inn1.wickets} <span class="text-xs text-slate-500">(${inn1.overs} Ov)</span>`}
                </div>
              </div>

              <!-- Innings 2 Team -->
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-2.5">
                  <span class="w-7 h-7 rounded-lg flex items-center justify-center font-display font-bold text-xs text-white" style="background-color: ${t2.color}">${t2.short}</span>
                  <span class="font-bold text-sm sm:text-base text-slate-900">${t2.name}</span>
                </div>
                <div class="font-mono font-bold text-sm sm:text-base text-slate-900">
                  ${match.status === 'upcoming' ? '<span class="text-slate-400 text-xs font-sans font-normal">Yet to bat</span>' : `${inn2.runs}/${inn2.wickets} <span class="text-xs text-slate-500">(${inn2.overs} Ov)</span>`}
                </div>
              </div>
            </div>

            <div class="mt-3 pt-2.5 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs">
              <span class="font-bold ${match.status === 'completed' ? 'text-trophy-700' : 'text-slate-600'}">
                ${getMatchResultText(match)}
              </span>
              ${match.motm ? `<span class="text-turf-700 font-semibold">★ MOTM: ${match.motm}</span>` : `<span class="text-slate-500">${match.timeSlot}</span>`}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderInfographics(standings, topBatters, topBowlers) {
      // 1. Run Rate & Boundary Bars
      const maxRate = Math.max(12, ...standings.map(s => s.scoringRate));
      document.getElementById('infographic-bars').innerHTML = standings.map(s => {
        const pct = Math.min(100, Math.round((s.scoringRate / maxRate) * 100));
        return `
          <div>
            <div class="flex items-center justify-between text-xs mb-1">
              <div class="flex items-center gap-2">
                <span class="w-2.5 h-2.5 rounded-full" style="background-color: ${s.team.color}"></span>
                <span class="font-bold text-slate-900">${s.team.name}</span>
              </div>
              <div class="flex items-center gap-3 font-mono font-semibold">
                <span class="text-turf-700">${s.fours}×4s</span>
                <span class="text-trophy-700">${s.sixes}×6s</span>
                <span class="text-slate-900 font-bold">${s.scoringRate.toFixed(2)} RPO</span>
              </div>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden border border-slate-200">
              <div class="h-full rounded-full transition-all duration-500" style="width: ${pct}%; background-color: ${s.team.color}"></div>
            </div>
          </div>
        `;
      }).join('');

      // 2. Orange Cap
      if (topBatters.length > 0) {
        const lead = topBatters[0];
        const sr = lead.balls > 0 ? ((lead.runs / lead.balls) * 100).toFixed(1) : '0.0';
        document.getElementById('orange-cap-leader').innerHTML = `
          <div class="font-display text-2xl font-bold text-slate-900 uppercase tracking-wide">${lead.name}</div>
          <div class="text-xs font-bold mb-2" style="color: ${lead.team.color}">${lead.team.name}</div>
          <div class="flex items-baseline gap-3">
            <span class="font-display text-4xl font-bold text-orange-600">${lead.runs}</span>
            <span class="text-xs text-slate-600 font-mono font-semibold">Runs (${lead.balls}b • SR ${sr})</span>
          </div>
        `;
        document.getElementById('orange-cap-runners').innerHTML = topBatters.slice(1, 3).map((b, i) => `
          <div class="flex items-center justify-between text-slate-700">
            <span>#${i + 2} ${b.name} <span class="text-slate-500">(${b.team.short})</span></span>
            <span class="font-mono font-bold text-orange-700">${b.runs} (${b.balls})</span>
          </div>
        `).join('') || '<div class="text-slate-500 italic">Log player scorecards to rank batters</div>';
      } else {
        document.getElementById('orange-cap-leader').innerHTML = `
          <div class="text-sm text-slate-600 mt-2">No batting stats recorded yet. Open any match scorecard to add batters!</div>
        `;
        document.getElementById('orange-cap-runners').innerHTML = '';
      }

      // 3. Purple Cap
      if (topBowlers.length > 0) {
        const lead = topBowlers[0];
        const econ = lead.oversDec > 0 ? (lead.runs / lead.oversDec).toFixed(2) : '0.00';
        document.getElementById('purple-cap-leader').innerHTML = `
          <div class="font-display text-2xl font-bold text-slate-900 uppercase tracking-wide">${lead.name}</div>
          <div class="text-xs font-bold mb-2" style="color: ${lead.team.color}">${lead.team.name}</div>
          <div class="flex items-baseline gap-3">
            <span class="font-display text-4xl font-bold text-purple-700">${lead.wickets}</span>
            <span class="text-xs text-slate-600 font-mono font-semibold">Wickets (Econ ${econ})</span>
          </div>
        `;
        document.getElementById('purple-cap-runners').innerHTML = topBowlers.slice(1, 3).map((bw, i) => `
          <div class="flex items-center justify-between text-slate-700">
            <span>#${i + 2} ${bw.name} <span class="text-slate-500">(${bw.team.short})</span></span>
            <span class="font-mono font-bold text-purple-700">${bw.wickets} Wkts (${bw.runs}r)</span>
          </div>
        `).join('') || '<div class="text-slate-500 italic">Log bowling figures to rank bowlers</div>';
      } else {
        document.getElementById('purple-cap-leader').innerHTML = `
          <div class="text-sm text-slate-600 mt-2">No bowling stats recorded yet. Open any match scorecard to add bowlers!</div>
        `;
        document.getElementById('purple-cap-runners').innerHTML = '';
      }
    }

    // =========================================================================
    // TOURNAMENT & TEAM INLINE UPDATES
    // =========================================================================
    function updateTournamentMeta() {
      window.state.title = document.getElementById('tournament-title-input').value.trim() || 'L&T CHAMPIONS TROPHY 2026';
      window.state.venue = document.getElementById('tournament-venue-input').value.trim() || 'L&T Turf Arena';
      saveState();
      showToast('Tournament details updated');
    }

    function updateTournamentOvers(val) {
      const n = Math.max(1, Math.min(50, parseInt(val, 10) || 8));
      window.state.maxOvers = n;
      saveState();
      renderAll();
      showToast(`Match format set to ${n} Overs/Innings`);
    }

    function updateTeamField(teamId, field, value) {
      const team = window.state.teams.find(t => t.id === teamId);
      if (!team) return;
      team[field] = value.trim() || team[field];
      if (field === 'name') {
        const words = team.name.replace(/L&T/i, '').trim().split(/\s+/);
        team.short = ('LT' + (words[0] ? words[0][0] : 'X')).toUpperCase().slice(0, 3);
      }
      saveState();
      renderAll();
      showToast('Squad details updated');
    }

    // =========================================================================
    // MATCH SCORER MODAL LOGIC
    // =========================================================================
    function openMatchScorer(matchIdx) {
      activeMatchIndex = matchIdx;
      activeInningsIndex = 0;
      const modal = document.getElementById('scorer-modal');
      modal.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
      renderScorerModal();
    }

    function closeMatchScorer() {
      document.getElementById('scorer-modal').classList.add('hidden');
      document.body.style.overflow = '';
      saveState();
      renderAll();
    }

    function switchInningsTab(innIdx) {
      activeInningsIndex = innIdx;
      renderScorerModal();
    }

    function swapInningsOrder() {
      const match = window.state.matches[activeMatchIndex];
      const temp = match.innings[0];
      match.innings[0] = match.innings[1];
      match.innings[1] = temp;
      saveState();
      renderScorerModal();
      showToast('Batting order swapped');
    }

    function overrideFinalTeams() {
      const match = window.state.matches[6];
      const t1Id = document.getElementById('final-team1-select').value;
      const t2Id = document.getElementById('final-team2-select').value;
      match.manualTeams = true;
      match.team1Id = t1Id;
      match.team2Id = t2Id;
      match.innings[0].battingTeamId = t1Id;
      match.innings[0].bowlingTeamId = t2Id;
      match.innings[1].battingTeamId = t2Id;
      match.innings[1].bowlingTeamId = t1Id;
      saveState();
      renderScorerModal();
    }

    function updateMatchMetaFromModal() {
      const match = window.state.matches[activeMatchIndex];
      match.status = document.getElementById('modal-match-status').value;
      match.tossNote = document.getElementById('modal-toss-note').value;
      match.motm = document.getElementById('modal-motm-input').value;
      saveState();
      renderScorerModal();
    }

    function renderScorerModal() {
      const match = window.state.matches[activeMatchIndex];
      const t1 = getTeamById(match.innings[0].battingTeamId);
      const t2 = getTeamById(match.innings[1].battingTeamId);
      const inn = match.innings[activeInningsIndex];
      const batTeam = getTeamById(inn.battingTeamId);

      document.getElementById('modal-match-badge').textContent = match.label;
      document.getElementById('modal-match-title').textContent = `${t1.name} vs ${t2.name}`;
      document.getElementById('modal-match-status').value = match.status;
      document.getElementById('modal-toss-note').value = match.tossNote || '';
      document.getElementById('modal-motm-input').value = match.motm || '';

      const finalOverride = document.getElementById('final-team-override');
      if (match.stage === 'final') {
        finalOverride.classList.remove('hidden');
        finalOverride.classList.add('flex');
        const optionsHtml = window.state.teams.map(t => `<option value="${t.id}">${t.name}</option>`).join('');
        const s1 = document.getElementById('final-team1-select');
        const s2 = document.getElementById('final-team2-select');
        s1.innerHTML = optionsHtml;
        s2.innerHTML = optionsHtml;
        s1.value = match.innings[0].battingTeamId;
        s2.value = match.innings[1].battingTeamId;
      } else {
        finalOverride.classList.add('hidden');
        finalOverride.classList.remove('flex');
      }

      const tab1 = document.getElementById('tab-inn-1');
      const tab2 = document.getElementById('tab-inn-2');
      tab1.textContent = `1st Innings (${t1.short})`;
      tab2.textContent = `2nd Innings (${t2.short})`;

      if (activeInningsIndex === 0) {
        tab1.className = 'px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-slate-300 bg-white text-turf-700';
        tab2.className = 'px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-transparent text-slate-500 hover:text-slate-900';
      } else {
        tab2.className = 'px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-slate-300 bg-white text-turf-700';
        tab1.className = 'px-4 py-2.5 rounded-t-xl font-display uppercase tracking-wider text-sm font-bold border-t border-x border-transparent text-slate-500 hover:text-slate-900';
      }

      document.getElementById('inn-batting-label').textContent = `BATTING: ${batTeam.name.toUpperCase()}`;
      document.getElementById('inn-led-score').textContent = `${inn.runs}/${inn.wickets}`;
      document.getElementById('inn-led-overs').textContent = `(${inn.overs} / ${window.state.maxOvers} Ov)`;

      const ovDec = oversToDecimal(inn.overs);
      const crr = ovDec > 0 ? (inn.runs / ovDec).toFixed(2) : '0.00';
      document.getElementById('inn-crr').textContent = `CRR: ${crr}`;

      const rrrEl = document.getElementById('inn-rrr');
      const targetEl = document.getElementById('inn-target-info');
      if (activeInningsIndex === 1) {
        const target = (parseInt(match.innings[0].runs, 10) || 0) + 1;
        const runsNeeded = Math.max(0, target - inn.runs);
        const ballsLeft = Math.max(0, (window.state.maxOvers * 6) - oversToBalls(inn.overs));
        const rrr = ballsLeft > 0 ? ((runsNeeded / ballsLeft) * 6).toFixed(2) : '0.00';
        targetEl.textContent = `Target: ${target} (Need ${runsNeeded} off ${ballsLeft}b)`;
        rrrEl.textContent = `RRR: ${rrr}`;
        targetEl.classList.remove('hidden');
        rrrEl.classList.remove('hidden');
      } else {
        targetEl.classList.add('hidden');
        rrrEl.classList.add('hidden');
      }

      document.getElementById('direct-runs').value = inn.runs;
      document.getElementById('direct-wickets').value = inn.wickets;
      document.getElementById('direct-overs').value = inn.overs;
      document.getElementById('direct-allout').checked = !!inn.allOut;

      const timeline = document.getElementById('ball-timeline-strip');
      if (inn.ballsLog && inn.ballsLog.length > 0) {
        timeline.innerHTML = inn.ballsLog.map(b => {
          let cls = 'bg-slate-100 text-slate-800 border-slate-300';
          if (b.label === '4') cls = 'bg-turf-600 text-white font-bold border-turf-700';
          else if (b.label === '6') cls = 'bg-trophy-600 text-white font-bold border-trophy-700';
          else if (b.label === 'W') cls = 'bg-leather-600 text-white font-bold border-leather-700';
          else if (b.label === 'WD' || b.label === 'NB') cls = 'bg-sky-100 text-sky-800 border-sky-300 font-bold';
          return `<span class="px-2 py-0.5 rounded-md font-mono text-xs border ${cls}">${b.label}</span>`;
        }).join('');
      } else {
        timeline.innerHTML = '<span class="text-xs text-slate-400 italic">Tap ball buttons above to log over-by-over events...</span>';
      }

      document.getElementById('batting-card-body').innerHTML = (inn.batters || []).map((b, bIdx) => {
        const sr = b.balls > 0 ? ((b.runs / b.balls) * 100).toFixed(1) : '0.0';
        return `
          <tr>
            <td class="py-1.5 px-3">
              <input type="text" value="${b.name}" placeholder="Batter name" onchange="updateBatter(${bIdx}, 'name', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-2 py-1 text-slate-900 font-medium w-full focus:border-orange-500 focus:outline-none" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" value="${b.runs}" onchange="updateBatter(${bIdx}, 'runs', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono font-bold text-slate-900 w-12" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" value="${b.balls}" onchange="updateBatter(${bIdx}, 'balls', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono text-slate-700 w-12" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" value="${b.fours}" onchange="updateBatter(${bIdx}, 'fours', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono text-turf-700 font-bold w-11" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" value="${b.sixes}" onchange="updateBatter(${bIdx}, 'sixes', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono text-trophy-700 font-bold w-11" />
            </td>
            <td class="py-1.5 px-2 text-right font-mono text-slate-600">${sr}</td>
            <td class="py-1.5 px-2 text-right">
              <button onclick="removeBatter(${bIdx})" class="text-slate-400 hover:text-leather-600 font-bold text-base">×</button>
            </td>
          </tr>
        `;
      }).join('') || '<tr><td colspan="7" class="py-4 text-center text-slate-400 italic">Click "+ Add Batter" to log individual batting scores</td></tr>';

      document.getElementById('bowling-card-body').innerHTML = (inn.bowlers || []).map((bw, bwIdx) => {
        const dec = oversToDecimal(bw.overs || 0);
        const econ = dec > 0 ? (bw.runs / dec).toFixed(2) : '0.00';
        return `
          <tr>
            <td class="py-1.5 px-3">
              <input type="text" value="${bw.name}" placeholder="Bowler name" onchange="updateBowler(${bwIdx}, 'name', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-2 py-1 text-slate-900 font-medium w-full focus:border-purple-500 focus:outline-none" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="text" value="${bw.overs}" onchange="updateBowler(${bwIdx}, 'overs', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono text-slate-800 w-12" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" value="${bw.runs}" onchange="updateBowler(${bwIdx}, 'runs', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono text-slate-700 w-12" />
            </td>
            <td class="py-1.5 px-1.5 text-center">
              <input type="number" min="0" max="10" value="${bw.wickets}" onchange="updateBowler(${bwIdx}, 'wickets', this.value)"
                class="bg-slate-50 border border-slate-300 rounded px-1.5 py-1 text-center font-mono font-bold text-purple-700 w-12" />
            </td>
            <td class="py-1.5 px-2 text-right font-mono text-slate-600">${econ}</td>
            <td class="py-1.5 px-2 text-right">
              <button onclick="removeBowler(${bwIdx})" class="text-slate-400 hover:text-leather-600 font-bold text-base">×</button>
            </td>
          </tr>
        `;
      }).join('') || '<tr><td colspan="6" class="py-4 text-center text-slate-400 italic">Click "+ Add Bowler" to log bowling figures</td></tr>';

      document.getElementById('modal-result-preview').textContent = `Status: ${getMatchResultText(match)}`;
    }

    // Ball-by-Ball Tap Handlers
    function recordBall(runs, type) {
      const match = window.state.matches[activeMatchIndex];
      const inn = match.innings[activeInningsIndex];

      if (match.status === 'upcoming') {
        match.status = 'live';
      }

      const isLegal = (type === 'legal' || type === 'wicket');
      let label = String(runs);
      if (type === 'wicket') label = 'W';
      else if (type === 'wide') label = 'WD';
      else if (type === 'noball') label = 'NB';

      inn.runs = (parseInt(inn.runs, 10) || 0) + runs;
      if (type === 'wicket') {
        inn.wickets = Math.min(10, (parseInt(inn.wickets, 10) || 0) + 1);
        if (inn.wickets >= 10) inn.allOut = true;
      }

      if (isLegal) {
        const currentBalls = oversToBalls(inn.overs);
        inn.overs = ballsToOversFloat(currentBalls + 1);
      }

      inn.ballsLog = inn.ballsLog || [];
      inn.ballsLog.push({ runs, isLegal, isWicket: type === 'wicket', label });

      saveState();
      renderScorerModal();
    }

    function undoLastBall() {
      const match = window.state.matches[activeMatchIndex];
      const inn = match.innings[activeInningsIndex];
      if (!inn.ballsLog || inn.ballsLog.length === 0) return;

      const last = inn.ballsLog.pop();
      inn.runs = Math.max(0, (parseInt(inn.runs, 10) || 0) - last.runs);
      if (last.isWicket) {
        inn.wickets = Math.max(0, (parseInt(inn.wickets, 10) || 0) - 1);
        inn.allOut = false;
      }
      if (last.isLegal) {
        const currentBalls = oversToBalls(inn.overs);
        inn.overs = ballsToOversFloat(Math.max(0, currentBalls - 1));
      }

      saveState();
      renderScorerModal();
    }

    function clearBallLog() {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      inn.ballsLog = [];
      saveState();
      renderScorerModal();
    }

    function applyDirectScore() {
      const match = window.state.matches[activeMatchIndex];
      const inn = match.innings[activeInningsIndex];
      inn.runs = Math.max(0, parseInt(document.getElementById('direct-runs').value, 10) || 0);
      inn.wickets = Math.max(0, Math.min(10, parseInt(document.getElementById('direct-wickets').value, 10) || 0));
      const ovRaw = parseFloat(document.getElementById('direct-overs').value) || 0;
      inn.overs = ballsToOversFloat(oversToBalls(ovRaw));
      inn.allOut = document.getElementById('direct-allout').checked || inn.wickets >= 10;

      if (match.status === 'upcoming' && (inn.runs > 0 || inn.overs > 0)) {
        match.status = 'live';
      }

      saveState();
      renderScorerModal();
    }

    function markMatchCompleted() {
      const match = window.state.matches[activeMatchIndex];
      const r1 = parseInt(match.innings[0].runs, 10) || 0;
      const r2 = parseInt(match.innings[1].runs, 10) || 0;
      match.status = (r1 === r2) ? 'tied' : 'completed';
      saveState();
      closeMatchScorer();
      showToast(`${match.label} finalized & Points Table updated!`);
    }

    // Batter & Bowler Scorecard Row CRUD
    function addBatterRow() {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      inn.batters = inn.batters || [];
      inn.batters.push({ name: '', runs: 0, balls: 0, fours: 0, sixes: 0 });
      saveState();
      renderScorerModal();
    }

    function updateBatter(idx, field, val) {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      if (!inn.batters[idx]) return;
      inn.batters[idx][field] = (field === 'name') ? val : (parseInt(val, 10) || 0);
      saveState();
      renderScorerModal();
    }

    function removeBatter(idx) {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      inn.batters.splice(idx, 1);
      saveState();
      renderScorerModal();
    }

    function addBowlerRow() {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      inn.bowlers = inn.bowlers || [];
      inn.bowlers.push({ name: '', overs: 1.0, runs: 0, wickets: 0 });
      saveState();
      renderScorerModal();
    }

    function updateBowler(idx, field, val) {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      if (!inn.bowlers[idx]) return;
      if (field === 'name') inn.bowlers[idx].name = val;
      else if (field === 'overs') inn.bowlers[idx].overs = ballsToOversFloat(oversToBalls(parseFloat(val) || 0));
      else inn.bowlers[idx][field] = parseInt(val, 10) || 0;
      saveState();
      renderScorerModal();
    }

    function removeBowler(idx) {
      const inn = window.state.matches[activeMatchIndex].innings[activeInningsIndex];
      inn.bowlers.splice(idx, 1);
      saveState();
      renderScorerModal();
    }

    // =========================================================================
    // DEMO DATA GENERATOR, CSV EXPORT & RESET
    // =========================================================================
    function loadDemoDataPrompt() {
      openConfirmModal(
        'Load Sample Tournament Data?',
        'This will populate 5 completed league matches, 1 live match, realistic player batting/bowling scorecards, and live NRR calculations so you can preview the full tournament dashboard.',
        () => {
          const demo = createInitialState();
          demo.maxOvers = 8;

          demo.matches[0].status = 'completed';
          demo.matches[0].tossNote = 'L&T Heavyweights won toss & batted';
          demo.matches[0].motm = 'Vikram Deshmukh (LTH)';
          demo.matches[0].innings[0] = {
            battingTeamId: 't1', bowlingTeamId: 't2', runs: 94, wickets: 4, overs: 8.0, allOut: false, ballsLog: [],
            batters: [
              { name: 'Vikram Deshmukh', runs: 46, balls: 21, fours: 4, sixes: 3 },
              { name: 'Pranav Joshi', runs: 28, balls: 16, fours: 3, sixes: 1 }
            ],
            bowlers: [
              { name: 'Rohan Kulkarni', overs: 2.0, runs: 18, wickets: 2 },
              { name: 'Karan Mehta', overs: 2.0, runs: 24, wickets: 1 }
            ]
          };
          demo.matches[0].innings[1] = {
            battingTeamId: 't2', bowlingTeamId: 't1', runs: 82, wickets: 6, overs: 8.0, allOut: false, ballsLog: [],
            batters: [
              { name: 'Rohan Kulkarni', runs: 34, balls: 19, fours: 3, sixes: 2 },
              { name: 'Nikhil Patil', runs: 22, balls: 14, fours: 2, sixes: 1 }
            ],
            bowlers: [
              { name: 'Suresh Iyer', overs: 2.0, runs: 15, wickets: 3 },
              { name: 'Vikram Deshmukh', overs: 2.0, runs: 21, wickets: 2 }
            ]
          };

          demo.matches[1].status = 'completed';
          demo.matches[1].motm = 'Aditya Sharma (LTM)';
          demo.matches[1].innings[0] = {
            battingTeamId: 't3', bowlingTeamId: 't4', runs: 102, wickets: 3, overs: 8.0, allOut: false, ballsLog: [],
            batters: [
              { name: 'Aditya Sharma', runs: 54, balls: 24, fours: 5, sixes: 4 },
              { name: 'Deepak Nair', runs: 31, balls: 17, fours: 3, sixes: 1 }
            ],
            bowlers: [
              { name: 'Siddharth Nair', overs: 2.0, runs: 22, wickets: 2 }
            ]
          };
          demo.matches[1].innings[1] = {
            battingTeamId: 't4', bowlingTeamId: 't3', runs: 88, wickets: 7, overs: 8.0, allOut: false, ballsLog: [],
            batters: [
              { name: 'Siddharth Nair', runs: 39, balls: 18, fours: 4, sixes: 2 }
            ],
            bowlers: [
              { name: 'Manish Verma', overs: 2.0, runs: 16, wickets: 3 }
            ]
          };

          demo.matches[2].status = 'completed';
          demo.matches[2].motm = 'Manish Verma (LTM)';
          demo.matches[2].innings[0] = {
            battingTeamId: 't1', bowlingTeamId: 't3', runs: 86, wickets: 5, overs: 8.0, allOut: false, ballsLog: [],
            batters: [{ name: 'Vikram Deshmukh', runs: 38, balls: 20, fours: 4, sixes: 2 }],
            bowlers: [{ name: 'Manish Verma', overs: 2.0, runs: 14, wickets: 3 }]
          };
          demo.matches[2].innings[1] = {
            battingTeamId: 't3', bowlingTeamId: 't1', runs: 89, wickets: 4, overs: 7.3, allOut: false, ballsLog: [],
            batters: [{ name: 'Aditya Sharma', runs: 42, balls: 21, fours: 4, sixes: 2 }],
            bowlers: [{ name: 'Suresh Iyer', overs: 2.0, runs: 19, wickets: 2 }]
          };

          demo.matches[3].status = 'completed';
          demo.matches[3].motm = 'Rohan Kulkarni (LTI)';
          demo.matches[3].innings[0] = {
            battingTeamId: 't2', bowlingTeamId: 't4', runs: 96, wickets: 2, overs: 8.0, allOut: false, ballsLog: [],
            batters: [{ name: 'Rohan Kulkarni', runs: 51, balls: 23, fours: 5, sixes: 3 }],
            bowlers: [{ name: 'Siddharth Nair', overs: 2.0, runs: 20, wickets: 1 }]
          };
          demo.matches[3].innings[1] = {
            battingTeamId: 't4', bowlingTeamId: 't2', runs: 79, wickets: 8, overs: 8.0, allOut: false, ballsLog: [],
            batters: [{ name: 'Siddharth Nair', runs: 29, balls: 16, fours: 2, sixes: 2 }],
            bowlers: [{ name: 'Rohan Kulkarni', overs: 2.0, runs: 12, wickets: 3 }]
          };

          demo.matches[4].status = 'completed';
          demo.matches[4].motm = 'Pranav Joshi (LTH)';
          demo.matches[4].innings[0] = {
            battingTeamId: 't4', bowlingTeamId: 't1', runs: 88, wickets: 6, overs: 8.0, allOut: false, ballsLog: [],
            batters: [{ name: 'Amitabh Rao', runs: 36, balls: 19, fours: 3, sixes: 2 }],
            bowlers: [{ name: 'Suresh Iyer', overs: 2.0, runs: 17, wickets: 2 }]
          };
          demo.matches[4].innings[1] = {
            battingTeamId: 't1', bowlingTeamId: 't4', runs: 91, wickets: 3, overs: 7.2, allOut: false, ballsLog: [],
            batters: [{ name: 'Pranav Joshi', runs: 44, balls: 19, fours: 4, sixes: 3 }],
            bowlers: [{ name: 'Siddharth Nair', overs: 2.0, runs: 21, wickets: 2 }]
          };

          demo.matches[5].status = 'live';
          demo.matches[5].tossNote = 'L&T Tech Mavericks elected to bat';
          demo.matches[5].innings[0] = {
            battingTeamId: 't3', bowlingTeamId: 't2', runs: 92, wickets: 5, overs: 8.0, allOut: false, ballsLog: [],
            batters: [{ name: 'Aditya Sharma', runs: 35, balls: 18, fours: 3, sixes: 2 }],
            bowlers: [{ name: 'Rohan Kulkarni', overs: 2.0, runs: 19, wickets: 2 }]
          };
          demo.matches[5].innings[1] = {
            battingTeamId: 't2', bowlingTeamId: 't3', runs: 64, wickets: 2, overs: 5.2, allOut: false,
            ballsLog: [
              { runs: 1, isLegal: true, isWicket: false, label: '1' },
              { runs: 4, isLegal: true, isWicket: false, label: '4' },
              { runs: 6, isLegal: true, isWicket: false, label: '6' },
              { runs: 0, isLegal: true, isWicket: false, label: '0' },
              { runs: 2, isLegal: true, isWicket: false, label: '2' }
            ],
            batters: [{ name: 'Rohan Kulkarni', runs: 31, balls: 15, fours: 3, sixes: 2 }],
            bowlers: [{ name: 'Manish Verma', overs: 1.2, runs: 14, wickets: 1 }]
          };

          state = demo;
          saveState();
          renderAll();
          showToast('Sample L&T tournament data loaded!');
        }
      );
    }

    function resetTournamentPrompt() {
      openConfirmModal(
        'Reset Entire Scoresheet?',
        'This will clear all 7 match scores, player statistics, and reset the points table to zero. This cannot be undone.',
        () => {
          window.state = createInitialState();
          saveState();
          renderAll();
          showToast('Tournament reset to clean slate');
        }
      );
    }

    function exportTournamentCSV() {
      const standings = calculateStandings();
      let csv = `${window.state.title} - Official Standings & Results\n\n`;
      csv += 'Pos,Team,Captain,Played,Won,Lost,Tied,Points,NRR\n';
      standings.forEach((s, i) => {
        csv += `${i + 1},"${s.team.name}","${s.team.captain}",${s.played},${s.won},${s.lost},${s.tied},${s.points},${s.nrr.toFixed(3)}\n`;
      });

      csv += '\nMatch Schedule & Results\n';
      csv += 'Match,Stage,Team 1,Score 1,Team 2,Score 2,Status,Result,Man of the Match\n';
      window.state.matches.forEach(m => {
        const t1 = getTeamById(m.innings[0].battingTeamId);
        const t2 = getTeamById(m.innings[1].battingTeamId);
        const s1 = `${m.innings[0].runs}/${m.innings[0].wickets} (${m.innings[0].overs} ov)`;
        const s2 = `${m.innings[1].runs}/${m.innings[1].wickets} (${m.innings[1].overs} ov)`;
        csv += `"${m.label}",${m.stage},"${t1.name}","${s1}","${t2.name}","${s2}",${m.status},"${getMatchResultText(m)}","${m.motm || '-'}"\n`;
      });

      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'LT_Cricket_Championship_Scoresheet.csv';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('CSV Scoresheet downloaded!');
    }

    window.addEventListener('DOMContentLoaded', () => {
      const roomInput = document.getElementById('room-code-input');
      if (roomInput) roomInput.value = currentRoomCode;
      renderAll();
    });

    // Toast notification helper
    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toast-msg');
      if (!toast || !toastMsg) return;
      toastMsg.textContent = msg;
      toast.classList.remove('translate-y-24', 'opacity-0');
      toast.classList.add('translate-y-0', 'opacity-100');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove('translate-y-0', 'opacity-100');
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 2800);
    }

    // Confirmation modal helpers
    let pendingConfirmCallback = null;
    function openConfirmModal(title, desc, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      const titleEl = document.getElementById('confirm-title');
      const descEl = document.getElementById('confirm-desc');
      const yesBtn = document.getElementById('confirm-yes-btn');
      if (!modal || !titleEl || !descEl || !yesBtn) {
        if (typeof onConfirm === 'function') onConfirm();
        return;
      }
      titleEl.textContent = title;
      descEl.textContent = desc;
      pendingConfirmCallback = onConfirm;
      yesBtn.onclick = () => {
        const cb = pendingConfirmCallback;
        closeConfirmModal();
        if (typeof cb === 'function') cb();
      };
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      pendingConfirmCallback = null;
    }
  </script>
</body>
</html>
