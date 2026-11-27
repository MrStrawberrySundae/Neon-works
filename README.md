<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cyberpunk Nebula & Starfield</title>
    <!-- Tailwind CSS for crisp, responsive HUD typography and layout -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Orbitron for cybernetic display & JetBrains Mono for telemetry -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500&family=Orbitron:wght@500;700;900&display=swap" rel="stylesheet">
    <style>
        /* Custom styling for deep void atmosphere, subtle CRT scanlines, and typography */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #03030a;
            font-family: 'JetBrains Mono', monospace;
            user-select: none;
            -webkit-user-select: none;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
            position: fixed;
            top: 0;
            left: 0;
            z-index: 1;
        }

        /* Subtle cinematic film grain & scanline vignette overlay */
        .cinematic-overlay {
            position: fixed;
            inset: 0;
            z-index: 2;
            pointer-events: none;
            background: 
                radial-gradient(circle at center, transparent 45%, rgba(2, 2, 8, 0.78) 100%),
                repeating-linear-gradient(
                    0deg,
                    rgba(0, 240, 255, 0.015) 0px,
                    rgba(0, 240, 255, 0.015) 1px,
                    transparent 1px,
                    transparent 3px
                );
        }

        .font-cyber {
            font-family: 'Orbitron', sans-serif;
        }

        /* Glowing text accents */
        .glow-cyan {
            text-shadow: 0 0 12px rgba(0, 240, 255, 0.65), 0 0 28px rgba(0, 240, 255, 0.3);
        }

        .glow-magenta {
            text-shadow: 0 0 12px rgba(255, 0, 127, 0.65), 0 0 28px rgba(255, 0, 127, 0.3);
        }

        /* Glassmorphism Task Card Styling */
        .glass-card {
            background: linear-gradient(145deg, rgba(10, 14, 32, 0.62) 0%, rgba(6, 9, 22, 0.48) 100%);
            backdrop-filter: blur(18px) saturate(140%);
            -webkit-backdrop-filter: blur(18px) saturate(140%);
            border: 1px solid rgba(0, 240, 255, 0.24);
            box-shadow:
                0 24px 60px rgba(0, 0, 0, 0.65),
                0 0 35px rgba(0, 240, 255, 0.08),
                inset 0 1px 1px rgba(255, 255, 255, 0.14),
                inset 0 0 24px rgba(0, 240, 255, 0.04);
        }

        /* Custom sleek scrollbar inside the task list */
        .cyber-scroll::-webkit-scrollbar {
            width: 5px;
        }
        .cyber-scroll::-webkit-scrollbar-track {
            background: rgba(3, 6, 18, 0.35);
            border-radius: 9999px;
        }
        .cyber-scroll::-webkit-scrollbar-thumb {
            background: rgba(0, 240, 255, 0.28);
            border-radius: 9999px;
        }
        .cyber-scroll::-webkit-scrollbar-thumb:hover {
            background: rgba(0, 240, 255, 0.52);
        }

        /* Priority Select Dropdown Styling */
        .cyber-select {
            appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%2300f0ff'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M19 9l-7 7-7-7'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 0.65rem center;
            background-size: 0.9rem;
        }
    </style>
</head>
<body class="text-slate-200 antialiased">

    <!-- High-DPI Interactive Space Canvas -->
    <canvas id="spaceCanvas"></canvas>

    <!-- Cinematic Vignette & Scanline Overlay -->
    <div class="cinematic-overlay"></div>

    <!-- Centered Glassmorphism Orbital Task Matrix -->
    <main id="taskCenterWrapper" class="fixed inset-0 z-30 pointer-events-none flex items-center justify-center p-4 sm:p-6">
        <section id="taskGlassCard" class="glass-card pointer-events-auto w-full max-w-lg rounded-3xl transition-all duration-300 overflow-hidden flex flex-col max-h-[84vh]">
            
            <!-- Card Header -->
            <div class="px-5 sm:px-6 pt-5 pb-4 border-b border-cyan-500/15 flex items-center justify-between gap-3">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-fuchsia-500 shadow-[0_0_8px_#ff007f]"></span>
                        <span class="text-[10px] tracking-[0.26em] text-cyan-300/80 uppercase">Celestial Sync // Active</span>
                    </div>
                    <h2 class="font-cyber text-base sm:text-lg font-bold tracking-wider text-white mt-0.5">
                        ORBITAL <span class="text-cyan-400">TASK MATRIX</span>
                    </h2>
                </div>

                <div class="flex items-center gap-2">
                    <!-- Live Task / Planet Counter Pill -->
                    <div class="bg-slate-950/60 border border-cyan-400/25 rounded-full px-3 py-1 text-[11px] tracking-wider text-cyan-200 flex items-center gap-1.5" title="Active Planets / Total Tasks">
                        <span class="w-1.5 h-1.5 rounded-full bg-cyan-400 animate-ping"></span>
                        <span id="planetCounterBadge">0 / 0 ORBITS</span>
                    </div>

                    <!-- Reset Sample Tasks Button -->
                    <button id="resetDemoBtn" title="Restore Sample Tasks" class="p-2 rounded-xl bg-slate-900/50 hover:bg-cyan-500/15 border border-slate-700/60 hover:border-cyan-400/40 text-slate-400 hover:text-cyan-300 transition-all cursor-pointer">
                        <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
                        </svg>
                    </button>

                    <!-- Collapse / Minimize Card Button -->
                    <button id="collapseCardBtn" title="Hide Task Matrix (M)" class="p-2 rounded-xl bg-slate-900/50 hover:bg-fuchsia-500/15 border border-slate-700/60 hover:border-fuchsia-400/40 text-slate-300 hover:text-fuchsia-300 transition-all cursor-pointer">
                        <svg id="collapseIcon" class="w-3.5 h-3.5 transition-transform duration-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21" />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Collapsible Body (Input Form + Task List) -->
            <div id="taskCardBody" class="flex flex-col flex-1 overflow-hidden transition-all duration-300" style="max-height: 75vh; opacity: 1;">
                
                <!-- Input Controls Form -->
                <form id="taskForm" class="p-4 sm:px-6 sm:pt-4 sm:pb-3 flex flex-col sm:flex-row gap-2.5 bg-slate-950/35 border-b border-cyan-500/15 shrink-0">
                    <input
                        id="taskInput"
                        type="text"
                        maxlength="64"
                        placeholder="Type a new task & press Add..."
                        autocomplete="off"
                        required
                        class="flex-1 bg-slate-950/80 border border-cyan-400/35 focus:border-cyan-400 focus:outline-none focus:ring-2 focus:ring-cyan-400/25 rounded-xl px-3.5 py-2.5 text-xs sm:text-sm text-white placeholder-slate-400 transition-all"
                    />

                    <div class="flex gap-2 shrink-0">
                        <select
                            id="prioritySelect"
                            aria-label="Task Priority"
                            class="cyber-select bg-slate-950/85 border border-cyan-400/35 focus:border-cyan-400 focus:outline-none rounded-xl pl-3 pr-8 py-2.5 text-xs tracking-wider uppercase text-cyan-200 cursor-pointer transition-all"
                        >
                            <option value="low">Low</option>
                            <option value="medium" selected>Medium</option>
                            <option value="high">High</option>
                        </select>

                        <button
                            type="submit"
                            class="bg-gradient-to-r from-cyan-500 to-fuchsia-600 hover:from-cyan-400 hover:to-fuchsia-500 active:scale-95 text-slate-950 font-cyber font-bold text-xs tracking-wider uppercase px-4 py-2.5 rounded-xl shadow-[0_0_18px_rgba(0,240,255,0.38)] transition-all cursor-pointer flex items-center gap-1.5"
                        >
                            <span>Add</span>
                            <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
                            </svg>
                        </button>
                    </div>
                </form>

                <!-- Interactive Task List -->
                <div id="taskListContainer" class="cyber-scroll overflow-y-auto px-4 sm:px-6 pb-5 pt-3 space-y-2 max-h-[42vh]">
                    <!-- Tasks dynamically injected here -->
                </div>
            </div>
        </section>
    </main>

    <!-- Floating Quick-Open Pill when Task Card is Hidden -->
    <button id="expandCardPill" type="button" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-40 bg-slate-950/90 hover:bg-slate-900 backdrop-blur-md border border-cyan-400/60 hover:border-cyan-300 text-cyan-200 hover:text-white font-cyber text-xs tracking-wider uppercase px-5 py-2.5 rounded-full shadow-[0_0_24px_rgba(0,240,255,0.4)] transition-all cursor-pointer flex items-center gap-2.5">
        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-ping"></span>
        <span>Show Task Matrix</span>
    </button>

    <!-- Minimalist Cybernetic HUD Overlay (Non-intrusive, pointer-events-none except controls) -->
    <div id="hudLayer" class="fixed inset-0 z-10 pointer-events-none flex flex-col justify-between p-6 sm:p-10 transition-opacity duration-500">
        
        <!-- Top Bar: System Status & Coordinates -->
        <header class="flex justify-between items-start gap-4">
            <div class="space-y-1">
                <div class="flex items-center gap-2.5">
                    <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse shadow-[0_0_10px_#00f0ff]"></span>
                    <span class="text-[11px] tracking-[0.28em] text-cyan-400/90 uppercase">Sector 09 // Deep Void</span>
                </div>
                <h1 class="font-cyber text-xl sm:text-3xl font-bold tracking-wider text-white glow-cyan">
                    NEON<span class="text-fuchsia-500 glow-magenta">DRIFT</span>
                </h1>
            </div>

            <!-- Interactive Minimal Control Pill -->
            <div class="pointer-events-auto flex items-center gap-2 bg-slate-950/60 backdrop-blur-md border border-cyan-500/25 rounded-full px-3.5 py-1.5 shadow-[0_0_20px_rgba(0,240,255,0.08)]">
                <button id="pulseBtn" title="Trigger Gravitational Pulse (or Click Space)" class="text-xs tracking-wider uppercase text-cyan-300 hover:text-white transition-colors px-2 py-1 rounded-full hover:bg-cyan-500/20 flex items-center gap-1.5 cursor-pointer">
                    <svg class="w-3.5 h-3.5 text-fuchsia-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                    </svg>
                    <span>Pulse</span>
                </button>
                <span class="h-3.5 w-[1px] bg-slate-700/80"></span>
                <button id="toggleHudBtn" title="Toggle HUD Visibility (H)" class="text-xs tracking-wider uppercase text-slate-400 hover:text-cyan-300 transition-colors px-2 py-1 rounded-full cursor-pointer">
                    Hide UI
                </button>
            </div>
        </header>

        <!-- Center Subtle Prompt (Fades out smoothly after first interaction) -->
        <div id="introHint" class="self-center text-center transition-opacity duration-1000 opacity-0 pointer-events-none">
            <p class="text-xs sm:text-sm tracking-[0.35em] uppercase text-cyan-200/70 font-light">
                Move cursor to bend gravity &bull; Click to emit shockwave
            </p>
        </div>

        <!-- Bottom Telemetry Bar -->
        <footer class="flex flex-col sm:flex-row justify-between items-start sm:items-end gap-3 text-[11px] tracking-widest text-slate-400/80 uppercase">
            <div class="flex items-center gap-4">
                <div>
                    <span class="text-cyan-400/70">VECTOR:</span>
                    <span id="coordReadout" class="text-slate-200">000.0 , 000.0</span>
                </div>
                <div class="hidden sm:block">
                    <span class="text-fuchsia-400/70">ENTITIES:</span>
                    <span id="starCountReadout" class="text-slate-200">0</span>
                </div>
            </div>
            <div class="text-[10px] text-slate-500 tracking-[0.2em]">
                HOVER PLANETS FOR TELEMETRY // CLICK SPACE FOR PULSE
            </div>
        </footer>
    </div>

    <!-- Floating Restore Button when HUD is hidden -->
    <button id="restoreHudBtn" class="fixed top-6 right-6 z-20 hidden bg-slate-950/70 backdrop-blur-md border border-cyan-500/30 text-cyan-300 hover:text-white text-xs tracking-widest uppercase px-4 py-2 rounded-full shadow-[0_0_15px_rgba(0,240,255,0.2)] transition-all cursor-pointer">
        Show UI
    </button>

    <script>
        /**
         * NEON DRIFT + ORBITAL TASK MATRIX
         * Architecture:
         * - High-DPI (devicePixelRatio) responsive 2D canvas
         * - Multi-layered parallax depth (3 distinct Z-layers for foreground, midground, deep space)
         * - Smooth spring/inertia cursor tracking with velocity decay
         * - Gravitational attraction when cursor moves + gentle ambient drift
         * - Dynamic constellation tethers & light trails near active cursor gravity well
         * - Interactive shockwave ripple pulse on click/tap
         * - 1-to-1 Task-to-Planet celestial bodies with priority visual styles, hover tooltips,
         *   completion state metamorphosis, and implosion/spawn animations.
         */
        (() => {
            'use strict';

            const canvas = document.getElementById('spaceCanvas');
            const ctx = canvas.getContext('2d', { alpha: false });

            // HUD Elements
            const hudLayer = document.getElementById('hudLayer');
            const toggleHudBtn = document.getElementById('toggleHudBtn');
            const restoreHudBtn = document.getElementById('restoreHudBtn');
            const pulseBtn = document.getElementById('pulseBtn');
            const introHint = document.getElementById('introHint');
            const coordReadout = document.getElementById('coordReadout');
            const starCountReadout = document.getElementById('starCountReadout');

            // Task Manager UI Elements
            const taskGlassCard = document.getElementById('taskGlassCard');
            const taskCardBody = document.getElementById('taskCardBody');
            const collapseCardBtn = document.getElementById('collapseCardBtn');
            const collapseIcon = document.getElementById('collapseIcon');
            const expandCardPill = document.getElementById('expandCardPill');
            const resetDemoBtn = document.getElementById('resetDemoBtn');
            const taskForm = document.getElementById('taskForm');
            const taskInput = document.getElementById('taskInput');
            const prioritySelect = document.getElementById('prioritySelect');
            const taskListContainer = document.getElementById('taskListContainer');
            const planetCounterBadge = document.getElementById('planetCounterBadge');

            // Configuration & Cybernetic Palette
            const CONFIG = {
                bgColor: '#03030b',
                starDensityDivisor: 4200, // Lower = more stars, scales smoothly with viewport area
                minStars: 140,
                maxStars: 520,
                gravityRadius: 270,       // Radius within which stars feel cursor pull
                constellationRadius: 155, // Radius within which stars form glowing tethers to cursor
                starLinkRadius: 85,       // Radius for subtle star-to-star micro-constellations near cursor
                attractionStrength: 0.042,
                damping: 0.92,            // Smooth velocity inertia damping
                parallaxStrength: 38,     // Max pixel shift for depth parallax
                storageKey: 'neondrift_orbital_tasks_v1',
                colors: [
                    { hex: '#00f0ff', rgb: '0, 240, 255', weight: 0.44 },   // Electric Cyan
                    { hex: '#ff007f', rgb: '255, 0, 127', weight: 0.28 },   // Neon Magenta
                    { hex: '#8a2be2', rgb: '138, 43, 226', weight: 0.14 },  // Cyber Violet
                    { hex: '#e0f7ff', rgb: '224, 247, 255', weight: 0.14 }  // Cold Starlight White
                ]
            };

            // Priority Visual Presets for Planets & UI Badges
            const PRIORITY_STYLES = {
                low: {
                    label: 'LOW',
                    radius: 15,
                    coreLight: '#a5f3fc',
                    coreMid: '#00f0ff',
                    coreDark: '#0369a1',
                    glowRgb: '0, 240, 255',
                    ringColor: 'rgba(0, 240, 255, 0.45)',
                    hasRing: false,
                    hasMoon: false,
                    badgeClass: 'bg-cyan-500/15 text-cyan-300 border-cyan-400/35'
                },
                medium: {
                    label: 'MED',
                    radius: 21,
                    coreLight: '#fef08a',
                    coreMid: '#f59e0b',
                    coreDark: '#78350f',
                    glowRgb: '245, 158, 11',
                    ringColor: 'rgba(251, 191, 36, 0.55)',
                    hasRing: true,
                    hasMoon: false,
                    badgeClass: 'bg-amber-500/15 text-amber-300 border-amber-400/35'
                },
                high: {
                    label: 'HIGH',
                    radius: 27,
                    coreLight: '#fbcfe8',
                    coreMid: '#ff007f',
                    coreDark: '#581c87',
                    glowRgb: '255, 0, 127',
                    ringColor: 'rgba(255, 0, 127, 0.65)',
                    hasRing: true,
                    hasMoon: true,
                    badgeClass: 'bg-fuchsia-500/15 text-fuchsia-300 border-fuchsia-400/40'
                }
            };

            const SAMPLE_TASKS = [
                { id: 't-1', title: 'Calibrate Quantum Thrusters', priority: 'high', completed: false },
                { id: 't-2', title: 'Scan Nebula Sector 09', priority: 'medium', completed: false },
                { id: 't-3', title: 'Sync Deep-Space Telemetry', priority: 'low', completed: false },
                { id: 't-4', title: 'Anchor Relay Beacon Alpha', priority: 'medium', completed: true }
            ];

            // Viewport & State
            let width = 0;
            let height = 0;
            let dpr = 1;
            let stars = [];
            let nebulae = [];
            let shockwaves = [];
            let planets = [];
            let explosionParticles = [];
            let tasks = [];
            let hoveredPlanet = null;
            let isCardCollapsed = false;
            let hasInteracted = false;

            // Pointer & Parallax State
            const pointer = {
                x: 0,
                y: 0,
                targetX: 0,
                targetY: 0,
                vx: 0,
                vy: 0,
                speed: 0,
                activity: 0,
                isPresent: false
            };

            const parallax = {
                x: 0,
                y: 0
            };

            function pickWeightedColor() {
                const r = Math.random();
                let acc = 0;
                for (const c of CONFIG.colors) {
                    acc += c.weight;
                    if (r <= acc) return c;
                }
                return CONFIG.colors[0];
            }

            /**
             * NebulaCloud Class: Soft, breathing radial neon clouds in deep space
             */
            class NebulaCloud {
                constructor(nx, ny, radiusRatio, rgb, maxAlpha, speed) {
                    this.nx = nx;
                    this.ny = ny;
                    this.radiusRatio = radiusRatio;
                    this.rgb = rgb;
                    this.maxAlpha = maxAlpha;
                    this.speed = speed;
                    this.phase = Math.random() * Math.PI * 2;
                    this.x = 0;
                    this.y = 0;
                    this.radius = 100;
                    this.alpha = maxAlpha;
                }

                update(now) {
                    const t = now * this.speed + this.phase;
                    this.alpha = this.maxAlpha * (0.78 + 0.22 * Math.sin(t));
                }

                draw(ctx, w, h, px, py) {
                    this.x = w * this.nx + Math.cos(this.phase) * 18 + px * 0.25;
                    this.y = h * this.ny + Math.sin(this.phase) * 18 + py * 0.25;
                    this.radius = Math.max(w, h) * this.radiusRatio;

                    const grad = ctx.createRadialGradient(
                        this.x, this.y, 0,
                        this.x, this.y, this.radius
                    );
                    grad.addColorStop(0, `rgba(${this.rgb}, ${this.alpha})`);
                    grad.addColorStop(0.55, `rgba(${this.rgb}, ${this.alpha * 0.35})`);
                    grad.addColorStop(1, `rgba(${this.rgb}, 0)`);

                    ctx.fillStyle = grad;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            /**
             * Star Class: Multi-layered parallax star with cursor gravity attraction & shockwave response
             */
            class Star {
                constructor(w, h) {
                    this.reset(w, h);
                }

                reset(w, h) {
                    this.x = Math.random() * w;
                    this.y = Math.random() * h;
                    // Z-depth layer: 0.25 (distant) to 1.0 (foreground)
                    const layerRoll = Math.random();
                    this.z = layerRoll < 0.5 ? 0.28 + Math.random() * 0.25
                           : layerRoll < 0.85 ? 0.55 + Math.random() * 0.25
                           : 0.82 + Math.random() * 0.18;

                    this.baseRadius = 0.6 + this.z * 1.45;
                    this.vx = (Math.random() - 0.5) * 0.22 * this.z;
                    this.vy = (Math.random() - 0.5) * 0.22 * this.z;
                    this.driftVx = this.vx;
                    this.driftVy = this.vy;

                    this.color = pickWeightedColor();
                    this.twinklePhase = Math.random() * Math.PI * 2;
                    this.twinkleSpeed = 0.02 + Math.random() * 0.04;
                    this.baseAlpha = 0.35 + this.z * 0.55;
                    this.screenX = this.x;
                    this.screenY = this.y;
                }

                update(w, h) {
                    this.twinklePhase += this.twinkleSpeed;

                    // Gentle ambient drift restoration
                    this.vx += (this.driftVx - this.vx) * 0.02;
                    this.vy += (this.driftVy - this.vy) * 0.02;

                    // Cursor gravity well attraction when pointer is moving/present
                    if (pointer.isPresent) {
                        const dx = pointer.x - this.screenX;
                        const dy = pointer.y - this.screenY;
                        const distSq = dx * dx + dy * dy;
                        const maxR = CONFIG.gravityRadius;

                        if (distSq > 4 && distSq < maxR * maxR) {
                            const dist = Math.sqrt(distSq);
                            const falloff = 1 - dist / maxR;
                            const pull = falloff * falloff * CONFIG.attractionStrength * (0.35 + pointer.activity * 0.85) * this.z;

                            // Slight orbital tangential swirl + inward gravitational pull
                            const nx = dx / dist;
                            const ny = dy / dist;
                            this.vx += (nx - ny * 0.22) * pull;
                            this.vy += (ny + nx * 0.22) * pull;
                        }
                    }

                    // Shockwave ripple impulse
                    for (let i = 0; i < shockwaves.length; i++) {
                        const sw = shockwaves[i];
                        const dx = this.screenX - sw.x;
                        const dy = this.screenY - sw.y;
                        const dist = Math.hypot(dx, dy);
                        const band = Math.abs(dist - sw.radius);
                        if (band < 28 && dist > 1) {
                            const push = (1 - band / 28) * sw.strength * 0.22 * this.z;
                            this.vx += (dx / dist) * push;
                            this.vy += (dy / dist) * push;
                        }
                    }

                    // Apply velocity & smooth inertia damping
                    this.x += this.vx;
                    this.y += this.vy;
                    this.vx *= CONFIG.damping;
                    this.vy *= CONFIG.damping;

                    // Seamless toroidal wrap around screen edges
                    const pad = 20;
                    if (this.x < -pad) this.x = w + pad;
                    if (this.x > w + pad) this.x = -pad;
                    if (this.y < -pad) this.y = h + pad;
                    if (this.y > h + pad) this.y = -pad;

                    this.screenX = this.x + parallax.x * this.z;
                    this.screenY = this.y + parallax.y * this.z;
                }

                draw(ctx) {
                    const twinkle = 0.72 + 0.28 * Math.sin(this.twinklePhase);
                    const alpha = Math.min(1, this.baseAlpha * twinkle);
                    const r = this.baseRadius * (0.9 + 0.15 * twinkle);

                    // Subtle neon halo on brighter foreground stars
                    if (this.z > 0.72) {
                        const glowR = r * 3.4;
                        const grad = ctx.createRadialGradient(
                            this.screenX, this.screenY, 0,
                            this.screenX, this.screenY, glowR
                        );
                        grad.addColorStop(0, `rgba(${this.color.rgb}, ${alpha * 0.45})`);
                        grad.addColorStop(1, `rgba(${this.color.rgb}, 0)`);
                        ctx.fillStyle = grad;
                        ctx.beginPath();
                        ctx.arc(this.screenX, this.screenY, glowR, 0, Math.PI * 2);
                        ctx.fill();
                    }

                    ctx.fillStyle = `rgba(${this.color.rgb}, ${alpha})`;
                    ctx.beginPath();
                    ctx.arc(this.screenX, this.screenY, r, 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            /**
             * TaskPlanet Class: Celestial body orbiting the central glass card for each active task
             */
            class TaskPlanet {
                constructor(task, index, total) {
                    this.id = task.id;
                    this.title = task.title;
                    this.priority = task.priority;
                    this.completed = task.completed;

                    const angleStep = (Math.PI * 2) / Math.max(1, total);
                    this.orbitAngle = index * angleStep + (Math.random() - 0.5) * 0.4;
                    this.orbitSpeed = (0.0014 + Math.random() * 0.0012) * (index % 2 === 0 ? 1 : -1);
                    this.bobPhase = Math.random() * Math.PI * 2;
                    this.bobSpeed = 0.015 + Math.random() * 0.01;
                    this.moonAngle = Math.random() * Math.PI * 2;
                    this.ringTilt = -0.32 + (Math.random() - 0.5) * 0.24;
                    this.z = 0.75 + Math.random() * 0.25;

                    // Smooth spawn & completion interpolation states
                    this.scale = 0.01;
                    this.targetScale = 1;
                    this.completedBlend = task.completed ? 1 : 0;
                    this.deleting = false;
                    this.screenX = width / 2;
                    this.screenY = height / 2;
                    this.currentRadius = PRIORITY_STYLES[this.priority].radius;
                    this.isHovered = false;
                    this.hoverIntensity = 0;
                    this.hoverPulsePhase = Math.random() * Math.PI * 2;
                }

                syncTask(task) {
                    this.title = task.title;
                    this.priority = task.priority;
                    this.completed = task.completed;
                }

                startDelete() {
                    this.deleting = true;
                    this.targetScale = 0;
                }

                update(w, h) {
                    // Smooth scale animation (elastic spawn or implosion on delete)
                    this.scale += (this.targetScale - this.scale) * (this.deleting ? 0.18 : 0.1);

                    // Smooth hover transition & gentle rhythmic breathing pulse
                    const targetHover = this.isHovered && !this.deleting ? 1 : 0;
                    this.hoverIntensity += (targetHover - this.hoverIntensity) * 0.14;
                    this.hoverPulsePhase += 0.075;

                    // Smooth transition between active vibrant planet and tranquil completed state
                    const targetComp = this.completed ? 1 : 0;
                    this.completedBlend += (targetComp - this.completedBlend) * 0.08;

                    // Orbital drift around elliptical perimeter outside the central card
                    this.orbitAngle += this.orbitSpeed;
                    this.bobPhase += this.bobSpeed;
                    this.moonAngle += 0.025;

                    const rx = Math.max(160, w * 0.37);
                    const ry = Math.max(140, h * 0.35);

                    const baseX = w / 2 + Math.cos(this.orbitAngle) * rx + Math.cos(this.bobPhase) * 10;
                    const baseY = h / 2 + Math.sin(this.orbitAngle) * ry + Math.sin(this.bobPhase * 0.8) * 10;

                    // Apply subtle parallax matching starfield depth
                    this.screenX = baseX + parallax.x * this.z * 0.85;
                    this.screenY = baseY + parallax.y * this.z * 0.85;

                    const style = PRIORITY_STYLES[this.priority] || PRIORITY_STYLES.medium;
                    const pulseWave = Math.sin(this.hoverPulsePhase) * 0.5 + 0.5; // 0..1 smooth oscillation
                    const hoverScaleMod = 1 + this.hoverIntensity * (0.09 + pulseWave * 0.13);
                    this.currentRadius = style.radius * (1 - this.completedBlend * 0.18) * this.scale * hoverScaleMod;
                }

                draw(ctx) {
                    if (this.scale <= 0.02) return;

                    const style = PRIORITY_STYLES[this.priority] || PRIORITY_STYLES.medium;
                    const r = this.currentRadius;
                    const x = this.screenX;
                    const y = this.screenY;
                    const comp = this.completedBlend;
                    const pulseWave = Math.sin(this.hoverPulsePhase) * 0.5 + 0.5;
                    const hoverBoost = 1 + this.hoverIntensity * (0.28 + pulseWave * 0.32);

                    ctx.save();
                    ctx.translate(x, y);

                    // 1. Atmospheric Outer Halo (pulses gently in size & luminosity on hover)
                    const haloRadius = r * (2.6 * hoverBoost);
                    const haloGrad = ctx.createRadialGradient(0, 0, r * 0.35, 0, 0, haloRadius);
                    const glowAlpha = Math.min(
                        0.92,
                        0.38 * (1 - comp * 0.65) * (1 + this.hoverIntensity * (0.45 + pulseWave * 0.5))
                    );
                    const activeRgb = comp > 0.5 ? '148, 163, 184' : style.glowRgb;

                    haloGrad.addColorStop(0, `rgba(${activeRgb}, ${glowAlpha})`);
                    haloGrad.addColorStop(0.55, `rgba(${activeRgb}, ${glowAlpha * 0.35})`);
                    haloGrad.addColorStop(1, `rgba(${activeRgb}, 0)`);
                    ctx.fillStyle = haloGrad;
                    ctx.beginPath();
                    ctx.arc(0, 0, haloRadius, 0, Math.PI * 2);
                    ctx.fill();

                    // 2. Back Half of Planetary Ring (with hover luminosity boost)
                    const showRing = style.hasRing || comp > 0.35;
                    const ringLuminosityBoost = this.hoverIntensity * (0.22 + pulseWave * 0.25);
                    if (showRing) {
                        ctx.save();
                        ctx.rotate(this.ringTilt);
                        ctx.beginPath();
                        ctx.ellipse(0, 0, r * 2.05, r * 0.52, 0, Math.PI, Math.PI * 2);
                        ctx.strokeStyle = comp > 0.5
                            ? 'rgba(148, 163, 184, 0.35)'
                            : `rgba(${style.glowRgb}, ${Math.min(0.95, 0.52 + ringLuminosityBoost)})`;
                        ctx.lineWidth = r * (0.16 + this.hoverIntensity * 0.04);
                        ctx.stroke();
                        ctx.restore();
                    }

                    // 3. Planet Sphere Body with 3D Crescent Shading
                    const sphereGrad = ctx.createRadialGradient(
                        -r * 0.35, -r * 0.35, r * 0.1,
                        0, 0, r
                    );

                    if (comp > 0.6) {
                        // Tranquil silver-slate moon palette when completed
                        sphereGrad.addColorStop(0, '#cbd5e1');
                        sphereGrad.addColorStop(0.55, '#64748b');
                        sphereGrad.addColorStop(1, '#1e293b');
                    } else {
                        sphereGrad.addColorStop(0, style.coreLight);
                        sphereGrad.addColorStop(0.5, style.coreMid);
                        sphereGrad.addColorStop(1, style.coreDark);
                    }

                    ctx.fillStyle = sphereGrad;
                    ctx.beginPath();
                    ctx.arc(0, 0, r, 0, Math.PI * 2);
                    ctx.fill();

                    // Subtle cybernetic equatorial band
                    ctx.strokeStyle = `rgba(255, 255, 255, ${0.14 * (1 - comp * 0.6) + this.hoverIntensity * 0.18})`;
                    ctx.lineWidth = 1;
                    ctx.beginPath();
                    ctx.ellipse(0, 0, r * 0.96, r * 0.25, this.ringTilt * 0.5, 0, Math.PI);
                    ctx.stroke();

                    // 4. Front Half of Planetary Ring (wraps in front of sphere)
                    if (showRing) {
                        ctx.save();
                        ctx.rotate(this.ringTilt);
                        ctx.beginPath();
                        ctx.ellipse(0, 0, r * 2.05, r * 0.52, 0, 0, Math.PI);
                        ctx.strokeStyle = comp > 0.5
                            ? 'rgba(203, 213, 225, 0.42)'
                            : `rgba(${style.glowRgb}, ${Math.min(0.98, 0.6 + ringLuminosityBoost)})`;
                        ctx.lineWidth = r * (0.16 + this.hoverIntensity * 0.04);
                        ctx.stroke();
                        ctx.restore();
                    }

                    // 5. Orbiting Satellite Moon for High-Priority Planets
                    if (style.hasMoon && comp < 0.7) {
                        const mx = Math.cos(this.moonAngle) * (r * 1.55);
                        const my = Math.sin(this.moonAngle) * (r * 0.65);
                        ctx.fillStyle = '#e0f7ff';
                        ctx.shadowColor = '#00f0ff';
                        ctx.shadowBlur = 8;
                        ctx.beginPath();
                        ctx.arc(mx, my, Math.max(2.2, r * 0.14), 0, Math.PI * 2);
                        ctx.fill();
                        ctx.shadowBlur = 0;
                    }

                    // 6. Breathing Hover Selection Reticle
                    if (this.hoverIntensity > 0.04 && !this.deleting) {
                        const reticleRadius = r * (1.38 + pulseWave * 0.16);
                        ctx.strokeStyle = `rgba(${style.glowRgb}, ${this.hoverIntensity * (0.55 + pulseWave * 0.35)})`;
                        ctx.lineWidth = 1.3;
                        ctx.setLineDash([5, 4]);
                        ctx.beginPath();
                        ctx.arc(0, 0, reticleRadius, 0, Math.PI * 2);
                        ctx.stroke();
                        ctx.setLineDash([]);
                    }

                    ctx.restore();
                }

                drawTooltip(ctx) {
                    if (!this.isHovered || this.deleting) return;

                    const style = PRIORITY_STYLES[this.priority] || PRIORITY_STYLES.medium;
                    const statusText = this.completed
                        ? 'COMPLETED'
                        : `${style.label} PRIORITY // CLICK TO COMPLETE`;
                    const titleText = this.title;

                    ctx.save();
                    ctx.font = '500 11px "JetBrains Mono", monospace';
                    const titleWidth = ctx.measureText(titleText).width;
                    ctx.font = '400 9px "JetBrains Mono", monospace';
                    const statusWidth = ctx.measureText(statusText).width;

                    const boxW = Math.max(titleWidth, statusWidth) + 24;
                    const boxH = 42;
                    let tx = this.screenX - boxW / 2;
                    let ty = this.screenY - this.currentRadius - boxH - 14;

                    // Keep tooltip inside viewport edges
                    tx = Math.max(12, Math.min(width - boxW - 12, tx));
                    if (ty < 12) ty = this.screenY + this.currentRadius + 14;

                    // Glass tooltip background
                    ctx.fillStyle = 'rgba(6, 10, 26, 0.88)';
                    ctx.strokeStyle = this.completed ? 'rgba(148, 163, 184, 0.5)' : `rgba(${style.glowRgb}, 0.7)`;
                    ctx.lineWidth = 1;
                    ctx.beginPath();
                    ctx.roundRect(tx, ty, boxW, boxH, 10);
                    ctx.fill();
                    ctx.stroke();

                    // Status label
                    ctx.fillStyle = this.completed ? '#94a3b8' : style.coreMid;
                    ctx.font = '500 9px "JetBrains Mono", monospace';
                    ctx.fillText(statusText, tx + 12, ty + 16);

                    // Task title
                    ctx.fillStyle = '#f8fafc';
                    ctx.font = '500 11px "JetBrains Mono", monospace';
                    ctx.fillText(titleText, tx + 12, ty + 32);

                    ctx.restore();
                }
            }

            /**
             * PlanetExplosionParticle Class: Multi-layered glowing debris, core sparks,
             * and micro-shrapnel trails spawned when a task planet is completed.
             */
            class PlanetExplosionParticle {
                constructor(x, y, style, type) {
                    this.x = x;
                    this.y = y;
                    this.prevX = x;
                    this.prevY = y;
                    this.type = type; // 'core' | 'plasma' | 'shrapnel'

                    const angle = Math.random() * Math.PI * 2;
                    let speed = 2 + Math.random() * 6;
                    if (type === 'core') speed = 1.2 + Math.random() * 4.5;
                    if (type === 'shrapnel') speed = 4.5 + Math.random() * 8.5;

                    this.vx = Math.cos(angle) * speed;
                    this.vy = Math.sin(angle) * speed;
                    this.drag = type === 'shrapnel' ? 0.945 : 0.925;
                    this.alpha = 1;
                    this.decay = type === 'core'
                        ? 0.024 + Math.random() * 0.016
                        : 0.015 + Math.random() * 0.014;

                    if (type === 'core') {
                        this.radius = 2.2 + Math.random() * 2.8;
                        this.rgb = '255, 255, 255';
                        this.coreHex = style.coreLight;
                    } else if (type === 'plasma') {
                        this.radius = 2.5 + Math.random() * 4.2;
                        this.rgb = style.glowRgb;
                        this.coreHex = style.coreMid;
                    } else {
                        this.radius = 1.1 + Math.random() * 1.6;
                        this.rgb = Math.random() > 0.35 ? style.glowRgb : '224, 247, 255';
                        this.coreHex = '#ffffff';
                    }
                }

                update() {
                    this.prevX = this.x;
                    this.prevY = this.y;

                    this.x += this.vx;
                    this.y += this.vy;
                    this.vx *= this.drag;
                    this.vy *= this.drag;
                    this.alpha -= this.decay;
                }

                draw(ctx) {
                    if (this.alpha <= 0.01) return;

                    // Luminous motion trail for shrapnel and fast plasma chunks
                    if (this.type === 'shrapnel' || this.type === 'plasma') {
                        ctx.strokeStyle = `rgba(${this.rgb}, ${this.alpha * 0.72})`;
                        ctx.lineWidth = this.type === 'shrapnel' ? this.radius * 1.15 : this.radius * 0.85;
                        ctx.lineCap = 'round';
                        ctx.beginPath();
                        ctx.moveTo(this.prevX, this.prevY);
                        ctx.lineTo(this.x, this.y);
                        ctx.stroke();
                    }

                    // Soft radial neon plasma halo
                    const haloR = this.radius * (this.type === 'core' ? 3.4 : 2.8);
                    const grad = ctx.createRadialGradient(this.x, this.y, 0, this.x, this.y, haloR);
                    grad.addColorStop(0, `rgba(${this.rgb}, ${this.alpha * 0.85})`);
                    grad.addColorStop(1, `rgba(${this.rgb}, 0)`);

                    ctx.fillStyle = grad;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, haloR, 0, Math.PI * 2);
                    ctx.fill();

                    // Hot particle center
                    ctx.fillStyle = this.type === 'core'
                        ? `rgba(255, 255, 255, ${this.alpha})`
                        : `rgba(${this.rgb}, ${this.alpha})`;
                    ctx.beginPath();
                    ctx.arc(this.x, this.y, this.radius * (0.5 + this.alpha * 0.5), 0, Math.PI * 2);
                    ctx.fill();
                }
            }

            /**
             * Trigger a high-FPS multi-layered Canvas particle explosion at a planet's coordinates
             */
            function triggerPlanetExplosion(x, y, priority) {
                const style = PRIORITY_STYLES[priority] || PRIORITY_STYLES.medium;

                // 1. Primary expanding priority-colored shockwave ring
                shockwaves.push({
                    x,
                    y,
                    radius: 6,
                    maxRadius: Math.max(200, Math.min(width, height) * 0.32),
                    speed: 8.5,
                    strength: 4.2,
                    alpha: 0.92,
                    rgb: style.glowRgb
                });

                // 2. Secondary inner white-hot flash ring
                shockwaves.push({
                    x,
                    y,
                    radius: 2,
                    maxRadius: Math.max(120, Math.min(width, height) * 0.18),
                    speed: 6.2,
                    strength: 2.2,
                    alpha: 0.85,
                    rgb: '255, 255, 255'
                });

                // 3. Emit 56 multi-layered particles (14 white-hot core sparks, 24 plasma debris, 18 shrapnel streaks)
                for (let i = 0; i < 14; i++) {
                    explosionParticles.push(new PlanetExplosionParticle(x, y, style, 'core'));
                }
                for (let i = 0; i < 24; i++) {
                    explosionParticles.push(new PlanetExplosionParticle(x, y, style, 'plasma'));
                }
                for (let i = 0; i < 18; i++) {
                    explosionParticles.push(new PlanetExplosionParticle(x, y, style, 'shrapnel'));
                }
            }

            /**
             * Task Persistence & Synchronization Helpers
             */
            function loadTasks() {
                try {
                    const raw = localStorage.getItem(CONFIG.storageKey);
                    if (raw) {
                        const parsed = JSON.parse(raw);
                        if (Array.isArray(parsed)) {
                            tasks = parsed;
                            return;
                        }
                    }
                } catch (err) {
                    // Fallback to sample tasks if storage unavailable
                }
                tasks = SAMPLE_TASKS.map((t) => ({ ...t }));
                saveTasks();
            }

            function saveTasks() {
                try {
                    localStorage.setItem(CONFIG.storageKey, JSON.stringify(tasks));
                } catch (err) {
                    // Ignore storage quota errors
                }
            }

            function syncPlanetsWithTasks() {
                // Only active (incomplete) tasks exist as orbiting planets on the canvas
                const activeTasks = tasks.filter((t) => !t.completed);
                const activeMap = new Map(activeTasks.map((t) => [t.id, t]));

                // Remove or implode planets whose tasks were deleted or completed
                for (const p of planets) {
                    if (!activeMap.has(p.id) && !p.deleting) {
                        p.startDelete();
                    }
                }

                // Add new planets or update existing active ones
                activeTasks.forEach((task, idx) => {
                    const existing = planets.find((p) => p.id === task.id && !p.deleting);
                    if (existing) {
                        existing.syncTask(task);
                    } else {
                        const newPlanet = new TaskPlanet(task, idx, activeTasks.length);
                        planets.push(newPlanet);
                    }
                });
            }

            function escapeHtml(str) {
                const div = document.createElement('div');
                div.textContent = str;
                return div.innerHTML;
            }

            function renderTaskList() {
                const activeCount = tasks.filter((t) => !t.completed).length;
                planetCounterBadge.textContent = `${activeCount} / ${tasks.length} ORBITS`;

                if (tasks.length === 0) {
                    taskListContainer.innerHTML = `
                        <div class="text-center py-8 px-4 border border-dashed border-cyan-500/20 rounded-2xl bg-slate-950/30">
                            <p class="text-xs tracking-widest uppercase text-cyan-300/70">Void Sector Empty</p>
                            <p class="text-[11px] text-slate-400 mt-1">Add a task above to launch a new planet into orbit.</p>
                        </div>
                    `;
                    return;
                }

                taskListContainer.innerHTML = tasks.map((task) => {
                    const style = PRIORITY_STYLES[task.priority] || PRIORITY_STYLES.medium;
                    return `
                        <div data-id="${task.id}" class="group flex items-center justify-between gap-3 px-3.5 py-2.5 rounded-2xl border transition-all duration-200 ${
                            task.completed
                                ? 'bg-slate-950/30 border-slate-800/60 opacity-65'
                                : 'bg-slate-900/50 hover:bg-slate-900/75 border-cyan-500/15 hover:border-cyan-400/35'
                        }">
                            <button type="button" data-action="toggle" data-id="${task.id}" class="flex items-center gap-3 flex-1 text-left cursor-pointer min-w-0">
                                <span class="w-4 h-4 rounded-md border flex items-center justify-center shrink-0 transition-all ${
                                    task.completed
                                        ? 'bg-cyan-500/30 border-cyan-400 text-cyan-200'
                                        : 'border-slate-500 group-hover:border-cyan-400 bg-slate-950/60'
                                }">
                                    ${task.completed ? '<svg class="w-3 h-3" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>' : ''}
                                </span>
                                <span class="text-xs sm:text-[13px] truncate transition-all ${
                                    task.completed ? 'line-through text-slate-400' : 'text-slate-100'
                                }">
                                    ${escapeHtml(task.title)}
                                </span>
                            </button>

                            <div class="flex items-center gap-2 shrink-0">
                                <span class="text-[10px] tracking-wider uppercase px-2 py-0.5 rounded-full border ${style.badgeClass}">
                                    ${style.label}
                                </span>
                                <button type="button" data-action="delete" data-id="${task.id}" title="Deorbit Task" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-400 hover:bg-rose-500/15 transition-colors cursor-pointer">
                                    <svg class="w-3.5 h-3.5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                                    </svg>
                                </button>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            function addTask(title, priority) {
                const cleanTitle = title.trim();
                if (!cleanTitle) return;

                const newTask = {
                    id: 't-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                    title: cleanTitle,
                    priority: PRIORITY_STYLES[priority] ? priority : 'medium',
                    completed: false
                };

                tasks.unshift(newTask);
                saveTasks();
                syncPlanetsWithTasks();
                renderTaskList();

                // Emit celebratory shockwave at the newly spawned planet's orbital angle
                const createdPlanet = planets.find((p) => p.id === newTask.id);
                if (createdPlanet && width > 0 && height > 0) {
                    createdPlanet.update(width, height);
                    triggerShockwave(createdPlanet.screenX, createdPlanet.screenY);
                }
            }

            function toggleTask(id) {
                const task = tasks.find((t) => t.id === id);
                if (!task) return;

                const wasCompleted = task.completed;
                task.completed = !task.completed;

                // When completing a task, detonate its corresponding planet immediately
                if (!wasCompleted && task.completed) {
                    const planetIdx = planets.findIndex((p) => p.id === id && !p.deleting);
                    if (planetIdx !== -1) {
                        const targetPlanet = planets[planetIdx];
                        triggerPlanetExplosion(targetPlanet.screenX, targetPlanet.screenY, task.priority);
                        if (hoveredPlanet && hoveredPlanet.id === id) {
                            hoveredPlanet = null;
                            canvas.style.cursor = 'default';
                        }
                        // Remove planet immediately upon explosion
                        planets.splice(planetIdx, 1);
                    }
                }

                saveTasks();
                syncPlanetsWithTasks();
                renderTaskList();
            }

            function deleteTask(id) {
                const planet = planets.find((p) => p.id === id && !p.deleting);
                if (planet) {
                    triggerShockwave(planet.screenX, planet.screenY);
                }
                tasks = tasks.filter((t) => t.id !== id);
                saveTasks();
                syncPlanetsWithTasks();
                renderTaskList();
            }

            // Form & List Event Listeners
            taskForm.addEventListener('submit', (e) => {
                e.preventDefault();
                addTask(taskInput.value, prioritySelect.value);
                taskInput.value = '';
                taskInput.focus();
            });

            taskListContainer.addEventListener('click', (e) => {
                const actionBtn = e.target.closest('[data-action]');
                if (!actionBtn) return;

                const id = actionBtn.getAttribute('data-id');
                const action = actionBtn.getAttribute('data-action');
                if (action === 'toggle') {
                    toggleTask(id);
                } else if (action === 'delete') {
                    deleteTask(id);
                }
            });

            function setCardCollapsed(collapsed) {
                isCardCollapsed = collapsed;
                if (isCardCollapsed) {
                    taskGlassCard.classList.add('opacity-0', 'scale-95', 'pointer-events-none');
                    taskGlassCard.classList.remove('pointer-events-auto');
                    expandCardPill.classList.remove('hidden');
                } else {
                    taskGlassCard.classList.remove('opacity-0', 'scale-95', 'pointer-events-none');
                    taskGlassCard.classList.add('pointer-events-auto');
                    expandCardPill.classList.add('hidden');
                    setTimeout(() => taskInput.focus(), 120);
                }
            }

            collapseCardBtn.addEventListener('click', () => {
                setCardCollapsed(true);
            });

            expandCardPill.addEventListener('click', () => {
                setCardCollapsed(false);
            });

            resetDemoBtn.addEventListener('click', () => {
                tasks = SAMPLE_TASKS.map((t, i) => ({
                    ...t,
                    id: 't-' + Date.now() + '-' + i
                }));
                saveTasks();
                syncPlanetsWithTasks();
                renderTaskList();
                triggerShockwave(width / 2, height / 2);
            });

            /**
             * Initialize Nebula Clouds
             */
            function initNebulae() {
                nebulae = [
                    // Deep Void Blue/Indigo upper left nebula
                    new NebulaCloud(0.22, 0.28, 0.48, '14, 32, 96', 0.28, 0.0025),
                    // Cyber Magenta right-center nebula
                    new NebulaCloud(0.78, 0.35, 0.44, '165, 12, 98', 0.16, 0.0032),
                    // Electric Cyan lower-center atmospheric glow
                    new NebulaCloud(0.48, 0.78, 0.52, '0, 145, 195', 0.15, 0.0020),
                    // Deep Violet core accent
                    new NebulaCloud(0.65, 0.65, 0.38, '76, 18, 140', 0.18, 0.0028)
                ];
            }

            /**
             * Populate or adjust star count cleanly on resize
             */
            function initStars() {
                const area = width * height;
                const targetCount = Math.max(
                    CONFIG.minStars,
                    Math.min(CONFIG.maxStars, Math.floor(area / CONFIG.starDensityDivisor))
                );

                stars = [];
                for (let i = 0; i < targetCount; i++) {
                    stars.push(new Star(width, height));
                }

                if (starCountReadout) {
                    starCountReadout.textContent = stars.length;
                }
            }

            /**
             * Responsive High-DPI Canvas Resize Handler
             */
            function resizeCanvas() {
                dpr = Math.min(window.devicePixelRatio || 1, 2); // Cap at 2x for silky 60/120fps performance
                width = window.innerWidth;
                height = window.innerHeight;

                canvas.width = Math.floor(width * dpr);
                canvas.height = Math.floor(height * dpr);
                canvas.style.width = `${width}px`;
                canvas.style.height = `${height}px`;

                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

                if (stars.length === 0) {
                    initStars();
                } else {
                    // Redistribute out-of-bounds stars gracefully without jarring reset
                    const area = width * height;
                    const desired = Math.max(
                        CONFIG.minStars,
                        Math.min(CONFIG.maxStars, Math.floor(area / CONFIG.starDensityDivisor))
                    );

                    while (stars.length < desired) {
                        stars.push(new Star(width, height));
                    }
                    if (stars.length > desired) {
                        stars.length = desired;
                    }
                    for (const s of stars) {
                        if (s.x > width) s.x = Math.random() * width;
                        if (s.y > height) s.y = Math.random() * height;
                    }
                    if (starCountReadout) {
                        starCountReadout.textContent = stars.length;
                    }
                }
            }

            /**
             * Trigger an expanding neon shockwave pulse at (x, y)
             */
            function triggerShockwave(x, y) {
                shockwaves.push({
                    x,
                    y,
                    radius: 8,
                    maxRadius: Math.max(width, height) * 0.45,
                    speed: 9.5,
                    strength: 3.4,
                    alpha: 0.75
                });
            }

            /**
             * Render Cursor Gravity Well Aura & Cybernetic Constellation Tethers
             */
            function drawCursorField(ctx) {
                if (!pointer.isPresent) return;

                const energy = 0.25 + pointer.activity * 0.75;

                // 1. Subtle ambient gravity well glow around cursor
                const wellRadius = CONFIG.constellationRadius * (0.9 + pointer.activity * 0.25);
                const grad = ctx.createRadialGradient(
                    pointer.x, pointer.y, 0,
                    pointer.x, pointer.y, wellRadius
                );
                grad.addColorStop(0, `rgba(0, 240, 255, ${0.14 * energy})`);
                grad.addColorStop(0.45, `rgba(255, 0, 127, ${0.06 * energy})`);
                grad.addColorStop(1, 'rgba(0, 240, 255, 0)');

                ctx.fillStyle = grad;
                ctx.beginPath();
                ctx.arc(pointer.x, pointer.y, wellRadius, 0, Math.PI * 2);
                ctx.fill();

                // 2. Collect nearby stars for constellation links
                const nearStars = [];
                const linkRadSq = CONFIG.constellationRadius * CONFIG.constellationRadius;

                for (let i = 0; i < stars.length; i++) {
                    const s = stars[i];
                    const dx = pointer.x - s.screenX;
                    const dy = pointer.y - s.screenY;
                    const dSq = dx * dx + dy * dy;
                    if (dSq < linkRadSq) {
                        nearStars.push({ star: s, dist: Math.sqrt(dSq) });
                    }
                }

                // 3. Draw luminous tethers from cursor to nearby stars
                ctx.lineWidth = 0.85;
                for (let i = 0; i < nearStars.length; i++) {
                    const { star, dist } = nearStars[i];
                    const ratio = 1 - dist / CONFIG.constellationRadius;
                    const lineAlpha = ratio * ratio * (0.28 + pointer.activity * 0.38);

                    const lineGrad = ctx.createLinearGradient(
                        pointer.x, pointer.y,
                        star.screenX, star.screenY
                    );
                    lineGrad.addColorStop(0, `rgba(0, 240, 255, ${lineAlpha})`);
                    lineGrad.addColorStop(1, `rgba(${star.color.rgb}, ${lineAlpha * 0.45})`);

                    ctx.strokeStyle = lineGrad;
                    ctx.beginPath();
                    ctx.moveTo(pointer.x, pointer.y);
                    ctx.lineTo(star.screenX, star.screenY);
                    ctx.stroke();

                    // 4. Subtle star-to-star web links inside the cursor field
                    for (let j = i + 1; j < nearStars.length; j++) {
                        const other = nearStars[j].star;
                        const sdx = star.screenX - other.screenX;
                        const sdy = star.screenY - other.screenY;
                        const sDist = Math.hypot(sdx, sdy);
                        if (sDist < CONFIG.starLinkRadius) {
                            const webAlpha = (1 - sDist / CONFIG.starLinkRadius) * ratio * 0.22;
                            ctx.strokeStyle = `rgba(255, 0, 127, ${webAlpha})`;
                            ctx.beginPath();
                            ctx.moveTo(star.screenX, star.screenY);
                            ctx.lineTo(other.screenX, other.screenY);
                            ctx.stroke();
                        }
                    }
                }

                // 5. Minimalist cybernetic reticle ring at cursor center
                ctx.strokeStyle = `rgba(0, 240, 255, ${0.35 + pointer.activity * 0.45})`;
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.arc(pointer.x, pointer.y, 4 + pointer.activity * 4, 0, Math.PI * 2);
                ctx.stroke();
            }

            /**
             * Update & Draw Expanding Shockwave Rings
             */
            function updateAndDrawShockwaves(ctx) {
                for (let i = shockwaves.length - 1; i >= 0; i--) {
                    const sw = shockwaves[i];
                    sw.radius += sw.speed;
                    sw.alpha *= 0.962;
                    sw.strength *= 0.95;

                    if (sw.radius >= sw.maxRadius || sw.alpha < 0.01) {
                        shockwaves.splice(i, 1);
                        continue;
                    }

                    ctx.save();
                    const primaryRgb = sw.rgb || '0, 240, 255';
                    ctx.strokeStyle = `rgba(${primaryRgb}, ${sw.alpha * 0.68})`;
                    ctx.lineWidth = 1.8;
                    ctx.shadowColor = `rgb(${primaryRgb})`;
                    ctx.shadowBlur = 14;
                    ctx.beginPath();
                    ctx.arc(sw.x, sw.y, sw.radius, 0, Math.PI * 2);
                    ctx.stroke();

                    // Inner harmonic ring
                    if (sw.radius > 18) {
                        ctx.strokeStyle = `rgba(255, 0, 127, ${sw.alpha * 0.42})`;
                        ctx.lineWidth = 1;
                        ctx.beginPath();
                        ctx.arc(sw.x, sw.y, sw.radius * 0.86, 0, Math.PI * 2);
                        ctx.stroke();
                    }
                    ctx.restore();
                }
            }

            /**
             * Update & Draw Active Planet Explosion Particles with Additive Glow Blending
             */
            function updateAndDrawExplosionParticles(ctx) {
                if (explosionParticles.length === 0) return;

                ctx.save();
                ctx.globalCompositeOperation = 'lighter';
                for (let i = explosionParticles.length - 1; i >= 0; i--) {
                    const pt = explosionParticles[i];
                    pt.update();
                    if (pt.alpha <= 0.01) {
                        explosionParticles.splice(i, 1);
                        continue;
                    }
                    pt.draw(ctx);
                }
                ctx.restore();
            }

            /**
             * Main Animation Loop
             */
            let lastTime = performance.now();
            function animate(now) {
                const dt = Math.min((now - lastTime) / 16.667, 2); // Normalized to 60fps
                lastTime = now;

                // 1. Smoothly interpolate pointer position with spring inertia
                const prevX = pointer.x;
                const prevY = pointer.y;
                pointer.x += (pointer.targetX - pointer.x) * 0.16 * dt;
                pointer.y += (pointer.targetY - pointer.y) * 0.16 * dt;

                pointer.vx = pointer.x - prevX;
                pointer.vy = pointer.y - prevY;
                pointer.speed = Math.hypot(pointer.vx, pointer.vy);

                // Smooth decay of pointer movement activity
                const instantActivity = Math.min(1, pointer.speed / 14);
                pointer.activity = Math.max(instantActivity, pointer.activity * 0.94);

                // 2. Smoothly update depth parallax based on normalized pointer screen position
                if (pointer.isPresent && width > 0 && height > 0) {
                    const normX = (pointer.x / width - 0.5) * 2;  // -1 to +1
                    const normY = (pointer.y / height - 0.5) * 2; // -1 to +1
                    const targetPx = -normX * CONFIG.parallaxStrength;
                    const targetPy = -normY * CONFIG.parallaxStrength;
                    parallax.x += (targetPx - parallax.x) * 0.05 * dt;
                    parallax.y += (targetPy - parallax.y) * 0.05 * dt;
                } else {
                    // Gentle autonomous breathing parallax when idle
                    const idleT = now * 0.0003;
                    parallax.x += (Math.cos(idleT) * 12 - parallax.x) * 0.02 * dt;
                    parallax.y += (Math.sin(idleT * 0.8) * 12 - parallax.y) * 0.02 * dt;
                }

                // 3. Clear background with deep cybernetic void
                ctx.fillStyle = CONFIG.bgColor;
                ctx.fillRect(0, 0, width, height);

                // 4. Render drifting neon nebula clouds (additive-like screen blend)
                ctx.save();
                ctx.globalCompositeOperation = 'screen';
                for (let i = 0; i < nebulae.length; i++) {
                    nebulae[i].update(now);
                    nebulae[i].draw(ctx, width, height, parallax.x, parallax.y);
                }
                ctx.restore();

                // 5. Update & draw multi-layered stars
                for (let i = 0; i < stars.length; i++) {
                    stars[i].update(width, height);
                    stars[i].draw(ctx);
                }

                // 6. Render cursor gravity well & constellation lines
                ctx.save();
                ctx.globalCompositeOperation = 'lighter';
                drawCursorField(ctx);
                updateAndDrawShockwaves(ctx);
                ctx.restore();

                // 7. Update & Render Task Planets + Hover Detection
                hoveredPlanet = null;
                for (let i = planets.length - 1; i >= 0; i--) {
                    const p = planets[i];
                    p.update(width, height);

                    if (p.deleting && p.scale <= 0.03) {
                        planets.splice(i, 1);
                        continue;
                    }

                    if (pointer.isPresent && !p.deleting) {
                        const dist = Math.hypot(pointer.x - p.screenX, pointer.y - p.screenY);
                        p.isHovered = dist <= Math.max(26, p.currentRadius * 1.5);
                        if (p.isHovered) hoveredPlanet = p;
                    } else {
                        p.isHovered = false;
                    }

                    p.draw(ctx);
                }

                // Update cursor pointer state cleanly based on planet hover
                canvas.style.cursor = hoveredPlanet ? 'pointer' : 'default';

                // 8. Update & Render High-FPS Planet Explosion Particles
                updateAndDrawExplosionParticles(ctx);

                // Draw hovered planet tooltip on top of all celestial bodies
                if (hoveredPlanet) {
                    hoveredPlanet.drawTooltip(ctx);
                }

                requestAnimationFrame(animate);
            }

            /**
             * Pointer & Touch Event Listeners
             */
            function handlePointerMove(x, y) {
                pointer.targetX = x;
                pointer.targetY = y;
                if (!pointer.isPresent) {
                    pointer.x = x;
                    pointer.y = y;
                    pointer.isPresent = true;
                }

                if (!hasInteracted) {
                    hasInteracted = true;
                    if (introHint) introHint.style.opacity = '0';
                }

                if (coordReadout) {
                    coordReadout.textContent = `${x.toFixed(1).padStart(5, '0')} , ${y.toFixed(1).padStart(5, '0')}`;
                }
            }

            window.addEventListener('mousemove', (e) => {
                handlePointerMove(e.clientX, e.clientY);
            }, { passive: true });

            window.addEventListener('mouseleave', () => {
                pointer.isPresent = false;
            });

            window.addEventListener('mousedown', (e) => {
                // Ignore clicks inside the glass card or HUD buttons
                if (e.target.closest('button, input, select, #taskGlassCard')) return;
                handlePointerMove(e.clientX, e.clientY);

                // Allow clicking directly on a hovering planet to complete & detonate it
                if (hoveredPlanet && !hoveredPlanet.deleting) {
                    toggleTask(hoveredPlanet.id);
                    return;
                }

                triggerShockwave(e.clientX, e.clientY);
            });

            window.addEventListener('touchstart', (e) => {
                if (e.target.closest('button, input, select, #taskGlassCard')) return;
                if (e.touches.length > 0) {
                    const t = e.touches[0];
                    handlePointerMove(t.clientX, t.clientY);

                    // Check if user tapped directly on a task planet
                    const tappedPlanet = planets.find(
                        (p) => !p.deleting && Math.hypot(t.clientX - p.screenX, t.clientY - p.screenY) <= Math.max(30, p.currentRadius * 1.6)
                    );
                    if (tappedPlanet) {
                        toggleTask(tappedPlanet.id);
                        return;
                    }

                    triggerShockwave(t.clientX, t.clientY);
                }
            }, { passive: true });

            window.addEventListener('touchmove', (e) => {
                if (e.touches.length > 0) {
                    const t = e.touches[0];
                    handlePointerMove(t.clientX, t.clientY);
                }
            }, { passive: true });

            window.addEventListener('touchend', () => {
                pointer.isPresent = false;
            });

            // HUD Controls
            pulseBtn.addEventListener('click', () => {
                const px = pointer.isPresent ? pointer.x : width / 2;
                const py = pointer.isPresent ? pointer.y : height / 2;
                triggerShockwave(px, py);
            });

            function setHudVisibility(visible) {
                if (visible) {
                    hudLayer.classList.remove('opacity-0', 'pointer-events-none');
                    restoreHudBtn.classList.add('hidden');
                } else {
                    hudLayer.classList.add('opacity-0');
                    restoreHudBtn.classList.remove('hidden');
                }
            }

            toggleHudBtn.addEventListener('click', () => setHudVisibility(false));
            restoreHudBtn.addEventListener('click', () => setHudVisibility(true));

            window.addEventListener('keydown', (e) => {
                // Avoid triggering global shortcuts while typing in the task input
                if (document.activeElement === taskInput) return;

                if (e.key.toLowerCase() === 'h') {
                    const isHidden = hudLayer.classList.contains('opacity-0');
                    setHudVisibility(isHidden);
                } else if (e.key.toLowerCase() === 'm') {
                    setCardCollapsed(!isCardCollapsed);
                } else if (e.code === 'Space') {
                    const px = pointer.isPresent ? pointer.x : width / 2;
                    const py = pointer.isPresent ? pointer.y : height / 2;
                    triggerShockwave(px, py);
                }
            });

            window.addEventListener('resize', resizeCanvas);

            // Bootstrap on window load
            window.addEventListener('load', () => {
                initNebulae();
                resizeCanvas();
                loadTasks();
                syncPlanetsWithTasks();
                renderTaskList();
                requestAnimationFrame(animate);
            });
        })();
    </script>
</body>
</html>
