<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>星辰圣诞树 · 粒子风暴与璀璨星河</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Three.js ES Module Import Map -->
    <script type="importmap">
        {
            "imports": {
                "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
                "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
            }
        }
    </script>
    <!-- MediaPipe Hands (按需启用，不影响 3D 主场景) -->
    <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", -apple-system, BlinkMacSystemFont, sans-serif;
            color: #f8fafc;
            user-select: none;
            background: radial-gradient(ellipse at 50% 35%, #121236 0%, #080a20 50%, #020410 100%);
            transition: background 0.9s ease;
        }

        body.theme-aurora {
            background: radial-gradient(ellipse at 50% 35%, #0a2536 0%, #061424 50%, #020710 100%);
        }

        body.theme-gold {
            background: radial-gradient(ellipse at 50% 35%, #23180f 0%, #130d0a 50%, #060405 100%);
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            cursor: grab;
        }

        #canvas-container:active {
            cursor: grabbing;
        }

        .star-title-glow {
            text-shadow:
                0 0 12px var(--glow-primary, rgba(125, 211, 252, 0.78)),
                0 0 28px var(--glow-secondary, rgba(192, 132, 252, 0.45));
            transition: text-shadow 0.6s ease;
        }

        .greeting-glow {
            text-shadow:
                0 0 10px var(--glow-primary, rgba(125, 211, 252, 0.85)),
                0 0 24px var(--glow-secondary, rgba(192, 132, 252, 0.55)),
                0 0 44px var(--glow-secondary, rgba(192, 132, 252, 0.3));
            transition: text-shadow 0.6s ease, color 0.6s ease;
        }

        .glass-panel {
            background: rgba(10, 14, 32, 0.56);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.14);
            box-shadow: 0 12px 42px rgba(0, 0, 0, 0.52), inset 0 1px 0 rgba(255, 255, 255, 0.08);
        }

        .glass-btn {
            background: rgba(255, 255, 255, 0.06);
            border: 1px solid rgba(255, 255, 255, 0.12);
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .glass-btn:hover {
            background: rgba(255, 255, 255, 0.14);
            border-color: rgba(255, 255, 255, 0.28);
        }

        .glass-btn.active {
            background: rgba(125, 211, 252, 0.22);
            border-color: rgba(125, 211, 252, 0.72);
            box-shadow: 0 0 16px rgba(125, 211, 252, 0.25);
            color: #ffffff;
        }

        #panel-body {
            transition: max-height 0.38s cubic-bezier(0.4, 0, 0.2, 1), opacity 0.28s ease, margin 0.28s ease;
            overflow-y: auto;
            overflow-x: hidden;
            scrollbar-width: thin;
            scrollbar-color: rgba(255, 255, 255, 0.2) transparent;
        }

        #panel-body.collapsed {
            max-height: 0 !important;
            opacity: 0;
            margin-top: 0 !important;
            pointer-events: none;
        }

        .toggle-track {
            transition: background-color 0.25s ease;
        }
        .toggle-thumb {
            transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* 照片全屏星光展示窗 */
        #photo-modal {
            transition: opacity 0.38s ease, visibility 0.38s ease;
        }
        #photo-modal.hidden-modal {
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
        }
        #photo-modal-card {
            transition: transform 0.42s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease;
            box-shadow:
                0 0 32px rgba(125, 211, 252, 0.35),
                0 0 68px rgba(192, 132, 252, 0.25),
                0 20px 50px rgba(0, 0, 0, 0.72);
        }
        #photo-modal.hidden-modal #photo-modal-card {
            transform: scale(0.84) translateY(18px);
            opacity: 0;
        }

        /* 左下角镜像摄像头预览窗 */
        #camera-preview-box {
            transition: opacity 0.35s ease, transform 0.35s ease;
        }
        #camera-preview-box.hidden-cam {
            opacity: 0;
            transform: translateY(16px) scale(0.94);
            pointer-events: none;
        }
        #webcam-video, #hand-canvas {
            transform: scaleX(-1);
        }

        /* 顶部轻提示 Toast */
        #toast-container {
            transition: opacity 0.35s ease, transform 0.35s ease;
        }
        #toast-container.hidden-toast {
            opacity: 0;
            transform: translate(-50%, -12px);
            pointer-events: none;
        }
    </style>
</head>
<body>
    <!-- 3D 星河画布 -->
    <div id="canvas-container"></div>

    <!-- 顶部轻提示 -->
    <div id="toast-container" class="hidden-toast fixed top-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none">
        <div class="glass-panel rounded-full px-4 py-2 text-xs sm:text-sm text-sky-100 flex items-center gap-2 whitespace-nowrap">
            <span class="w-2 h-2 rounded-full bg-sky-300 animate-pulse"></span>
            <span id="toast-text">提示信息</span>
        </div>
    </div>

    <!-- 左上角标题 -->
    <header class="fixed top-4 left-4 sm:top-6 sm:left-6 z-20 pointer-events-none max-w-[60vw]">
        <h1 class="star-title-glow text-xl sm:text-2xl md:text-3xl font-semibold tracking-widest text-white">
            星辰圣诞树
        </h1>
        <p id="subtitle-display" class="mt-1 text-xs sm:text-sm text-sky-200/80 tracking-wider font-light">
            星河长明 · 圣诞快乐
        </p>
    </header>

    <!-- 右上角可折叠毛玻璃控制台 -->
    <aside class="fixed top-4 right-4 sm:top-6 sm:right-6 z-30 w-72 sm:w-80 max-w-[calc(100vw-2rem)]">
        <div class="glass-panel rounded-2xl p-3.5 text-sm">
            <!-- 顶栏 -->
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-2 font-medium text-white/95">
                    <svg class="w-4 h-4 text-sky-300" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
                        <path d="M12 2l2.2 6.8L21 11l-6.8 2.2L12 20l-2.2-6.8L3 11l6.8-2.2L12 2z"/>
                    </svg>
                    <span class="tracking-wide">星河控制台</span>
                </div>
                <div class="flex items-center gap-1">
                    <button id="fullscreen-btn" type="button" title="切换全屏"
                        class="p-1.5 rounded-xl hover:bg-white/10 active:scale-95 transition text-slate-200">
                        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M8 3H5a2 2 0 0 0-2 2v3m18 0V5a2 2 0 0 0-2-2h-3m0 18h3a2 2 0 0 0 2-2v-3M3 16v3a2 2 0 0 0 2 2h3"/>
                        </svg>
                    </button>
                    <button id="toggle-panel-btn" type="button" title="展开或收起面板"
                        class="p-1.5 rounded-xl hover:bg-white/10 active:scale-95 transition text-slate-200">
                        <svg id="chevron-icon" class="w-4 h-4 transition-transform duration-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="18 15 12 9 6 15"></polyline>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- 折叠内容区 -->
            <div id="panel-body" class="mt-3.5 space-y-3.5" style="max-height: 76vh;">
                <!-- 1. 粒子风暴转场重播 -->
                <div>
                    <button id="replay-intro-btn" type="button"
                        class="w-full glass-btn rounded-xl py-2.5 px-3 text-xs font-medium flex items-center justify-center gap-2 text-sky-100 hover:text-white">
                        <svg class="w-4 h-4 text-sky-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="1 4 1 10 7 10"></polyline>
                            <path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10"></path>
                        </svg>
                        <span>重播风暴转场</span>
                    </button>
                </div>

                <!-- 2. 主题配色 -->
                <div class="pt-2.5 border-t border-white/10">
                    <div class="text-xs text-slate-300/80 mb-2">星系主题</div>
                    <div class="grid grid-cols-3 gap-1.5">
                        <button type="button" data-theme="galaxy"
                            class="theme-btn glass-btn active rounded-xl py-2 px-1 text-xs font-medium flex flex-col items-center gap-1">
                            <span class="w-3.5 h-3.5 rounded-full bg-gradient-to-tr from-sky-300 via-purple-400 to-amber-200 shadow"></span>
                            <span>璀璨星河</span>
                        </button>
                        <button type="button" data-theme="aurora"
                            class="theme-btn glass-btn rounded-xl py-2 px-1 text-xs font-medium flex flex-col items-center gap-1">
                            <span class="w-3.5 h-3.5 rounded-full bg-gradient-to-tr from-teal-300 via-sky-400 to-purple-500 shadow"></span>
                            <span>极光幻境</span>
                        </button>
                        <button type="button" data-theme="gold"
                            class="theme-btn glass-btn rounded-xl py-2 px-1 text-xs font-medium flex flex-col items-center gap-1">
                            <span class="w-3.5 h-3.5 rounded-full bg-gradient-to-tr from-amber-500 via-amber-200 to-amber-50 shadow"></span>
                            <span>暖金星尘</span>
                        </button>
                    </div>
                </div>

                <!-- 3. 摄像头手势控制 -->
                <div class="pt-2.5 border-t border-white/10">
                    <div class="flex items-center justify-between mb-1.5">
                        <span class="text-xs text-slate-300/80">AI 隔空手势</span>
                        <span id="cam-status-badge" class="text-[11px] text-slate-400">未开启</span>
                    </div>
                    <button id="toggle-gesture-btn" type="button"
                        class="w-full glass-btn rounded-xl py-2 px-3 text-xs font-medium flex items-center justify-center gap-2 text-sky-100">
                        <svg class="w-4 h-4 text-sky-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M23 7l-7 5 7 5V7z"></path>
                            <rect x="1" y="5" width="15" height="14" rx="2" ry="2"></rect>
                        </svg>
                        <span id="gesture-btn-label">开启手势控制</span>
                    </button>
                    <p class="mt-1.5 text-[11px] text-slate-300/70 text-center tracking-wide">
                        张掌散开 · 握拳聚合 · 捏合赏图 · 移掌旋转
                    </p>
                </div>

                <!-- 4. 上传照片（4张） -->
                <div class="pt-2.5 border-t border-white/10">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs text-slate-300/80">悬浮回忆照片</span>
                        <span id="photo-count-label" class="text-[11px] text-sky-300/90">固定 4 张</span>
                    </div>
                    <div class="grid grid-cols-2 gap-1.5">
                        <label for="photo-upload-input"
                            class="glass-btn rounded-xl py-2 px-2 text-xs font-medium text-center cursor-pointer flex items-center justify-center gap-1.5">
                            <svg class="w-3.5 h-3.5 text-sky-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                                <polyline points="17 8 12 3 7 8"></polyline>
                                <line x1="12" y1="3" x2="12" y2="15"></line>
                            </svg>
                            <span>上传照片 (4张)</span>
                        </label>
                        <input id="photo-upload-input" type="file" accept="image/*" multiple class="hidden">
                        <button id="reset-photos-btn" type="button" class="glass-btn rounded-xl py-2 px-2 text-xs font-medium">
                            恢复默认
                        </button>
                    </div>
                </div>

                <!-- 5. 飘雪星尘 & 自动旋转开关 -->
                <div class="pt-2.5 border-t border-white/10 space-y-2.5">
                    <div class="flex items-center justify-between">
                        <span class="text-xs text-slate-200">飘雪星尘</span>
                        <button id="toggle-snow-btn" type="button" role="switch" aria-checked="true"
                            class="toggle-track relative inline-flex h-5 w-10 items-center rounded-full bg-sky-400/80 p-0.5 cursor-pointer">
                            <span class="toggle-thumb inline-block h-4 w-4 transform rounded-full bg-white shadow translate-x-5"></span>
                        </button>
                    </div>
                    <div class="flex items-center justify-between">
                        <span class="text-xs text-slate-200">自动旋转</span>
                        <button id="toggle-rotate-btn" type="button" role="switch" aria-checked="true"
                            class="toggle-track relative inline-flex h-5 w-10 items-center rounded-full bg-sky-400/80 p-0.5 cursor-pointer">
                            <span class="toggle-thumb inline-block h-4 w-4 transform rounded-full bg-white shadow translate-x-5"></span>
                        </button>
                    </div>
                </div>

                <!-- 6. 自定义底部祝福语 -->
                <div class="pt-2.5 border-t border-white/10">
                    <label for="greeting-input" class="block text-xs text-slate-300/80 mb-1.5">底部星光祝福语</label>
                    <input id="greeting-input" type="text" maxlength="32" value="星河长明 · 圣诞快乐"
                        placeholder="输入你的星辰祝福..."
                        class="w-full rounded-xl bg-white/10 border border-white/15 px-3 py-2 text-xs text-white placeholder-slate-400 focus:outline-none focus:border-sky-300/70 focus:bg-white/15 transition">
                </div>
            </div>
        </div>
    </aside>

    <!-- 底部居中发光祝福语 -->
    <div class="fixed bottom-5 sm:bottom-7 inset-x-0 z-10 pointer-events-none flex flex-col items-center px-4">
        <p id="greeting-display"
            class="greeting-glow text-xl sm:text-2xl md:text-3xl font-light tracking-[0.22em] text-sky-100 text-center break-words max-w-full">
            星河长明 · 圣诞快乐
        </p>
        <span class="mt-1.5 text-[11px] text-slate-300/55 tracking-widest">
            拖拽 360° 旋转星河 · 点击任意悬浮照片赏图
        </span>
    </div>

    <!-- 左下角：镜像摄像头预览窗（仅开启手势控制时显示） -->
    <div id="camera-preview-box" class="hidden-cam fixed bottom-4 left-4 z-30 w-40 sm:w-48 glass-panel rounded-2xl p-2">
        <div class="relative w-full aspect-[4/3] rounded-xl overflow-hidden bg-slate-950/80">
            <video id="webcam-video" autoplay playsinline muted class="absolute inset-0 w-full h-full object-cover opacity-80"></video>
            <canvas id="hand-canvas" class="absolute inset-0 w-full h-full object-cover"></canvas>
        </div>
        <div class="mt-1.5 flex items-center justify-between px-1">
            <span class="text-[11px] text-slate-300/80">手势状态</span>
            <span id="gesture-label" class="text-[11px] font-medium text-sky-300">等待手势...</span>
        </div>
    </div>

    <!-- 照片全屏星光展示层 -->
    <div id="photo-modal" class="hidden-modal fixed inset-0 z-40 flex items-center justify-center p-5 bg-slate-950/65 backdrop-blur-md">
        <div id="photo-modal-card" class="relative max-w-sm sm:max-w-md w-full rounded-2xl p-3 bg-gradient-to-b from-slate-900/95 to-indigo-950/95 border border-sky-200/40">
            <button id="close-modal-btn" type="button" aria-label="关闭赏图"
                class="absolute -top-3 -right-3 w-8 h-8 rounded-full glass-panel flex items-center justify-center text-white hover:bg-white/20 transition cursor-pointer">
                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="18" y1="6" x2="6" y2="18"></line>
                    <line x1="6" y1="6" x2="18" y2="18"></line>
                </svg>
            </button>
            <div class="rounded-xl overflow-hidden bg-slate-950 border border-white/15">
                <img id="modal-photo-img" src="" alt="星海回忆" class="w-full max-h-[62vh] object-contain mx-auto block">
            </div>
            <div class="mt-3 text-center">
                <p id="modal-photo-caption" class="text-sm sm:text-base tracking-widest text-sky-100 font-light">星河璀璨</p>
                <p class="mt-1 text-[11px] text-slate-400">点击空白处或松开捏合手指返回星河</p>
            </div>
        </div>
    </div>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

        // =========================================================================
        // 1. 主题配置与默认 4 张星河卡片
        // =========================================================================
        const THEMES = {
            galaxy: {
                name: '璀璨星河',
                bodyClass: '',
                foliage: [0x7dd3fc, 0xc084fc, 0xffd97d, 0xffffff, 0x60a5fa],
                contour: [0xe0f2fe, 0xfef08a, 0xe9d5ff, 0xffffff],
                ribbon: [0xffffff, 0x7dd3fc, 0xffd97d, 0xe9d5ff],
                baseColor: 0x7dd3fc,
                nebulaColor: 0x6366f1,
                glowPrimary: 'rgba(125, 211, 252, 0.85)',
                glowSecondary: 'rgba(192, 132, 252, 0.5)',
                accentBg: 'bg-sky-400/80'
            },
            aurora: {
                name: '极光幻境',
                bodyClass: 'theme-aurora',
                foliage: [0x2dd4bf, 0x38bdf8, 0xa855f7, 0x99f6e4, 0x0ea5e9],
                contour: [0xccfbf1, 0xe0f2fe, 0xf3e8ff, 0xffffff],
                ribbon: [0x5eead4, 0x7dd3fc, 0xd8b4fe, 0xffffff],
                baseColor: 0x2dd4bf,
                nebulaColor: 0x0d9488,
                glowPrimary: 'rgba(45, 212, 191, 0.85)',
                glowSecondary: 'rgba(168, 85, 247, 0.5)',
                accentBg: 'bg-teal-400/80'
            },
            gold: {
                name: '暖金星尘',
                bodyClass: 'theme-gold',
                foliage: [0xfde68a, 0xf59e0b, 0xfffbeb, 0xfbbf24, 0xd97706],
                contour: [0xfffbeb, 0xfef08a, 0xfde68a, 0xffffff],
                ribbon: [0xfffbeb, 0xfde68a, 0xfbbf24],
                baseColor: 0xfbbf24,
                nebulaColor: 0xb45309,
                glowPrimary: 'rgba(253, 230, 138, 0.9)',
                glowSecondary: 'rgba(245, 158, 11, 0.55)',
                accentBg: 'bg-amber-400/85'
            }
        };

        // 树顶星梦幻渐变色序列：暖金 -> 冰蓝 -> 极光青 -> 星云紫 -> 玫瑰金 -> 暖金
        const STAR_COLOR_CYCLE = [
            new THREE.Color(0xffd97d), // 暖金
            new THREE.Color(0x7dd3fc), // 冰蓝
            new THREE.Color(0x2dd4bf), // 极光青
            new THREE.Color(0xc084fc), // 星云紫
            new THREE.Color(0xf9a8d4)  // 玫瑰金
        ];

        // 默认 4 张诗意中文星空画框
        const DEFAULT_CARDS = [
            { title: '星河璀璨', sub: '抬头见星河，低头皆温柔', c1: '#1e1b4b', c2: '#3b82f6' },
            { title: '冬夜来信', sub: '雪落星海，岁末安暖', c1: '#172554', c2: '#8b5cf6' },
            { title: '极光之约', sub: '凛冬散尽，星河长明', c1: '#0f2942', c2: '#2dd4bf' },
            { title: '岁末欢愉', sub: '万事顺意，满目星辰', c1: '#2e1d0d', c2: '#f59e0b' }
        ];

        // =========================================================================
        // 2. 核心状态与常量
        // =========================================================================
        const TREE_HEIGHT = 13.0;
        const TREE_BASE_Y = -6.0;
        const TREE_MAX_RADIUS = 4.8;
        const INTRO_DURATION = 6.2; // 粒子风暴转场总时长（秒）

        // 最终全景英雄机位
        const HERO_CAM_POS = new THREE.Vector3(0, 1.4, 19.8);
        const HERO_CAM_TARGET = new THREE.Vector3(0, 0.4, 0);

        let currentThemeKey = 'galaxy';
        let snowEnabled = true;
        let autoRotateEnabled = true;
        let targetMorph = 0;   // 0 = 圣诞树, 1 = 手势散开星云
        let currentMorph = 0;

        // 转场动画状态
        let introActive = true;
        let introElapsed = 0;
        let photoRevealAlpha = 0; // 照片渐显缩放系数 (0 -> 1)

        // Three.js 对象
        let scene, camera, renderer, controls, clock;
        let treeGroup, photoGroup;
        let foliagePoints, contourPoints, ribbonPoints, basePoints;
        let starGroup, starMesh, starHalo, starRing1, starRing2, starPointLight;
        let snowPoints, skyStars, nebulaGroup;
        let shootingStars = [];

        // 粒子形态与风暴参数缓存
        let foliageData = null;
        let contourData = null;
        let ribbonData = null;
        let contourBaseColors = [];
        let contourPhases = [];
        let snowVelocities = [];

        // 4 张照片数据
        let photoMeshes = [];
        let photoDataList = [];
        let modalOpen = false;
        let modalOpenedByPinch = false;

        // 射线拾取
        const raycaster = new THREE.Raycaster();
        const pointer = new THREE.Vector2();
        let pointerDownPos = { x: 0, y: 0 };

        // =========================================================================
        // 3. 轻提示工具
        // =========================================================================
        let toastTimer = null;
        function showToast(msg, duration = 2600) {
            const container = document.getElementById('toast-container');
            document.getElementById('toast-text').textContent = msg;
            container.classList.remove('hidden-toast');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => container.classList.add('hidden-toast'), duration);
        }

        // 缓动函数
        function easeOutCubic(x) {
            return 1 - Math.pow(1 - Math.max(0, Math.min(1, x)), 3);
        }
        function easeInOutCubic(x) {
            const t = Math.max(0, Math.min(1, x));
            return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
        }

        // =========================================================================
        // 4. 程序化柔和光晕与十字星芒贴图
        // =========================================================================
        function createGlowTexture(size = 64, innerStop = 0.14, midStop = 0.42) {
            const canvas = document.createElement('canvas');
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
            const half = size / 2;

            const grad = ctx.createRadialGradient(half, half, 0, half, half, half);
            grad.addColorStop(0, 'rgba(255, 255, 255, 1)');
            grad.addColorStop(innerStop, 'rgba(255, 255, 255, 0.88)');
            grad.addColorStop(midStop, 'rgba(255, 255, 255, 0.24)');
            grad.addColorStop(1, 'rgba(255, 255, 255, 0)');

            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, size, size);
            const tex = new THREE.CanvasTexture(canvas);
            tex.needsUpdate = true;
            return tex;
        }

        function createStarburstTexture(size = 128) {
            const canvas = document.createElement('canvas');
            canvas.width = size;
            canvas.height = size;
            const ctx = canvas.getContext('2d');
            const half = size / 2;

            const grad = ctx.createRadialGradient(half, half, 0, half, half, half);
            grad.addColorStop(0, 'rgba(255,255,255,1)');
            grad.addColorStop(0.16, 'rgba(255,255,255,0.82)');
            grad.addColorStop(0.42, 'rgba(255,255,255,0.18)');
            grad.addColorStop(1, 'rgba(255,255,255,0)');
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, size, size);

            ctx.save();
            ctx.translate(half, half);
            for (let i = 0; i < 2; i++) {
                ctx.rotate(Math.PI / 2);
                const rayGrad = ctx.createLinearGradient(-half, 0, half, 0);
                rayGrad.addColorStop(0, 'rgba(255,255,255,0)');
                rayGrad.addColorStop(0.5, 'rgba(255,255,255,0.92)');
                rayGrad.addColorStop(1, 'rgba(255,255,255,0)');
                ctx.fillStyle = rayGrad;
                ctx.fillRect(-half, -1.5, size, 3);
            }
            ctx.restore();

            const tex = new THREE.CanvasTexture(canvas);
            tex.needsUpdate = true;
            return tex;
        }

        // =========================================================================
        // 5. 初始化 3D 场景
        // =========================================================================
        function initScene() {
            const container = document.getElementById('canvas-container');
            const width = container.clientWidth || window.innerWidth;
            const height = container.clientHeight || window.innerHeight;
            const theme = THEMES[currentThemeKey];

            scene = new THREE.Scene();

            camera = new THREE.PerspectiveCamera(48, width / height, 0.1, 260);
            camera.position.copy(HERO_CAM_POS);

            renderer = new THREE.WebGLRenderer({
                antialias: true,
                alpha: true,
                powerPreference: 'high-performance'
            });
            renderer.setSize(width, height);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.setClearColor(0x000000, 0);
            container.appendChild(renderer.domElement);

            // 轨道控制器（转场期间禁用，结束后无缝接管）
            controls = new OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.055;
            controls.enablePan = false;
            controls.minDistance = 8;
            controls.maxDistance = 36;
            controls.maxPolarAngle = Math.PI * 0.62;
            controls.minPolarAngle = Math.PI * 0.1;
            controls.autoRotate = autoRotateEnabled;
            controls.autoRotateSpeed = 0.65;
            controls.target.copy(HERO_CAM_TARGET);
            controls.enabled = false;

            clock = new THREE.Clock();

            const softTex = createGlowTexture(64, 0.14, 0.42);
            const contourTex = createGlowTexture(96, 0.18, 0.46);
            const starTex = createStarburstTexture(128);

            treeGroup = new THREE.Group();
            scene.add(treeGroup);

            photoGroup = new THREE.Group();
            scene.add(photoGroup);

            // 创建各层粒子与元素
            createFoliageParticles(softTex, theme);
            createContourHighlightParticles(contourTex, theme);
            createGalaxyRibbons(softTex, theme);
            createTreeBaseGlow(softTex, theme);
            createColorChangingTopStar(starTex);
            createStarrySky(softTex);
            createNebulaGlow(softTex, theme);
            createSnowSystem(softTex);
            initDefaultPhotos();

            // 启动粒子风暴转场
            startParticleStormIntro();

            window.addEventListener('resize', onWindowResize);
            renderer.domElement.addEventListener('pointerdown', onCanvasPointerDown);
            renderer.domElement.addEventListener('pointerup', onCanvasPointerUp);
        }

        // =========================================================================
        // 6. 精细星尘树冠（5,500 颗）
        // =========================================================================
        function createFoliageParticles(texture, theme) {
            const count = 5500;
            const positions = new Float32Array(count * 3);
            const treePos = new Float32Array(count * 3);
            const nebulaPos = new Float32Array(count * 3);
            const stormAngle = new Float32Array(count);
            const stormRadius = new Float32Array(count);
            const heightNorm = new Float32Array(count);
            const colors = new Float32Array(count * 3);
            const tempColor = new THREE.Color();

            for (let i = 0; i < count; i++) {
                const t = Math.pow(Math.random(), 0.72); // 0 = 底部, 1 = 顶部
                const y = TREE_BASE_Y + t * TREE_HEIGHT;
                const tierWave = 1 + 0.13 * Math.sin(t * Math.PI * 10);
                const maxR = (1 - t) * TREE_MAX_RADIUS * tierWave;
                const angle = t * Math.PI * 2 * 15 + (Math.random() - 0.5) * 2.4;
                const radius = maxR * (0.28 + 0.72 * Math.pow(Math.random(), 0.48));

                treePos[i * 3] = Math.cos(angle) * radius;
                treePos[i * 3 + 1] = y + (Math.random() - 0.5) * 0.24;
                treePos[i * 3 + 2] = Math.sin(angle) * radius;

                // 初始低位漩涡参数
                heightNorm[i] = t;
                stormAngle[i] = Math.random() * Math.PI * 2;
                stormRadius[i] = 2.0 + Math.random() * 8.5;

                // 手势散开星云坐标
                const nr = 5.5 + Math.pow(Math.random(), 0.65) * 14.5;
                const nt = Math.random() * Math.PI * 2;
                const np = Math.acos(2 * Math.random() - 1);
                nebulaPos[i * 3] = nr * Math.sin(np) * Math.cos(nt);
                nebulaPos[i * 3 + 1] = nr * Math.cos(np) * 0.68;
                nebulaPos[i * 3 + 2] = nr * Math.sin(np) * Math.sin(nt);

                tempColor.setHex(theme.foliage[i % theme.foliage.length]);
                colors[i * 3] = tempColor.r;
                colors[i * 3 + 1] = tempColor.g;
                colors[i * 3 + 2] = tempColor.b;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            const material = new THREE.PointsMaterial({
                size: 0.21,
                map: texture,
                vertexColors: true,
                transparent: true,
                opacity: 0.88,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            foliagePoints = new THREE.Points(geometry, material);
            treeGroup.add(foliagePoints);

            foliageData = { count, treePos, nebulaPos, stormAngle, stormRadius, heightNorm };
        }

        // =========================================================================
        // 7. 轮廓星光亮点层（~420 颗，比细尘略大略亮，柔和勾勒树形轮廓）
        // =========================================================================
        function createContourHighlightParticles(texture, theme) {
            const count = 420;
            const positions = new Float32Array(count * 3);
            const treePos = new Float32Array(count * 3);
            const nebulaPos = new Float32Array(count * 3);
            const stormAngle = new Float32Array(count);
            const stormRadius = new Float32Array(count);
            const heightNorm = new Float32Array(count);
            const colors = new Float32Array(count * 3);

            contourBaseColors = [];
            contourPhases = [];

            for (let i = 0; i < count; i++) {
                let t, angle, radius;

                if (i < 240) {
                    // 精确分布在外轮廓主螺旋线上，清晰勾勒圆锥边界
                    const frac = i / 240;
                    t = 0.02 + frac * 0.96;
                    const tierWave = 1 + 0.13 * Math.sin(t * Math.PI * 10);
                    radius = (1 - t) * (TREE_MAX_RADIUS + 0.08) * tierWave;
                    angle = frac * Math.PI * 2 * 7.5 + (i % 2) * Math.PI;
                } else {
                    // 分布在树冠各层枝桠脊线边缘，强化层次感
                    const tierIdx = (i - 240) % 9;
                    t = 0.08 + (tierIdx / 9) * 0.85 + (Math.random() - 0.5) * 0.02;
                    const tierWave = 1 + 0.13 * Math.sin(t * Math.PI * 10);
                    radius = (1 - t) * (TREE_MAX_RADIUS + 0.12) * tierWave;
                    angle = ((i - 240) / 180) * Math.PI * 2 * 5 + Math.random() * 0.4;
                }

                const y = TREE_BASE_Y + t * TREE_HEIGHT;
                treePos[i * 3] = Math.cos(angle) * radius;
                treePos[i * 3 + 1] = y;
                treePos[i * 3 + 2] = Math.sin(angle) * radius;

                heightNorm[i] = t;
                stormAngle[i] = Math.random() * Math.PI * 2;
                stormRadius[i] = 2.5 + Math.random() * 8.0;

                // 星云绽放位置
                const nr = 6.5 + Math.random() * 12.5;
                const nt = Math.random() * Math.PI * 2;
                const np = Math.acos(2 * Math.random() - 1);
                nebulaPos[i * 3] = nr * Math.sin(np) * Math.cos(nt);
                nebulaPos[i * 3 + 1] = nr * Math.cos(np) * 0.72;
                nebulaPos[i * 3 + 2] = nr * Math.sin(np) * Math.sin(nt);

                const c = new THREE.Color(theme.contour[i % theme.contour.length]);
                contourBaseColors.push(c);
                contourPhases.push(Math.random() * Math.PI * 2);

                colors[i * 3] = c.r;
                colors[i * 3 + 1] = c.g;
                colors[i * 3 + 2] = c.b;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            // 尺寸约为细星尘的 1.85 倍，柔和发光不突兀
            const material = new THREE.PointsMaterial({
                size: 0.39,
                map: texture,
                vertexColors: true,
                transparent: true,
                opacity: 0.95,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            contourPoints = new THREE.Points(geometry, material);
            treeGroup.add(contourPoints);

            contourData = { count, treePos, nebulaPos, stormAngle, stormRadius, heightNorm };
        }

        // =========================================================================
        // 8. 双螺旋璀璨银河光带
        // =========================================================================
        function createGalaxyRibbons(texture, theme) {
            const count = 1400;
            const positions = new Float32Array(count * 3);
            const treePos = new Float32Array(count * 3);
            const nebulaPos = new Float32Array(count * 3);
            const stormAngle = new Float32Array(count);
            const stormRadius = new Float32Array(count);
            const heightNorm = new Float32Array(count);
            const colors = new Float32Array(count * 3);
            const tempColor = new THREE.Color();

            for (let i = 0; i < count; i++) {
                const strand = i % 2;
                const t = i / count;
                const y = TREE_BASE_Y + t * TREE_HEIGHT;
                const radius = (1 - t) * (TREE_MAX_RADIUS + 0.25) + 0.08;
                const angle = t * Math.PI * 2 * 6.0 + strand * Math.PI;
                const spread = 0.14 * (1 - t * 0.45);

                treePos[i * 3] = Math.cos(angle) * radius + (Math.random() - 0.5) * spread;
                treePos[i * 3 + 1] = y + (Math.random() - 0.5) * spread;
                treePos[i * 3 + 2] = Math.sin(angle) * radius + (Math.random() - 0.5) * spread;

                heightNorm[i] = t;
                stormAngle[i] = angle;
                stormRadius[i] = 3.0 + Math.random() * 7.0;

                const nAngle = t * Math.PI * 4 + strand * Math.PI;
                const nR = 7.5 + t * 10.0;
                nebulaPos[i * 3] = Math.cos(nAngle) * nR;
                nebulaPos[i * 3 + 1] = (Math.random() - 0.5) * 4.5;
                nebulaPos[i * 3 + 2] = Math.sin(nAngle) * nR;

                tempColor.setHex(theme.ribbon[i % theme.ribbon.length]);
                colors[i * 3] = tempColor.r;
                colors[i * 3 + 1] = tempColor.g;
                colors[i * 3 + 2] = tempColor.b;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            const material = new THREE.PointsMaterial({
                size: 0.25,
                map: texture,
                vertexColors: true,
                transparent: true,
                opacity: 0.9,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            ribbonPoints = new THREE.Points(geometry, material);
            treeGroup.add(ribbonPoints);

            ribbonData = { count, treePos, nebulaPos, stormAngle, stormRadius, heightNorm };
        }

        // =========================================================================
        // 9. 树底星光涟漪
        // =========================================================================
        function createTreeBaseGlow(texture, theme) {
            const count = 650;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);
            const baseCol = new THREE.Color(theme.baseColor);

            for (let i = 0; i < count; i++) {
                const angle = Math.random() * Math.PI * 2;
                const r = 1.0 + Math.pow(Math.random(), 0.6) * 5.6;
                positions[i * 3] = Math.cos(angle) * r;
                positions[i * 3 + 1] = TREE_BASE_Y - 0.15 + (Math.random() - 0.5) * 0.12;
                positions[i * 3 + 2] = Math.sin(angle) * r;

                const fade = Math.max(0.12, 1 - r / 6.8);
                colors[i * 3] = baseCol.r * fade;
                colors[i * 3 + 1] = baseCol.g * fade;
                colors[i * 3 + 2] = baseCol.b * fade;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            basePoints = new THREE.Points(
                geometry,
                new THREE.PointsMaterial({
                    size: 0.22,
                    map: texture,
                    vertexColors: true,
                    transparent: true,
                    opacity: 0.58,
                    blending: THREE.AdditiveBlending,
                    depthWrite: false
                })
            );
            treeGroup.add(basePoints);
        }

        // =========================================================================
        // 10. 梦幻变色 3D 树顶星（带双层反向旋转光环、星芒与动态点光源）
        // =========================================================================
        function createColorChangingTopStar(starburstTex) {
            const topY = TREE_BASE_Y + TREE_HEIGHT + 0.55;
            starGroup = new THREE.Group();
            starGroup.position.set(0, topY, 0);

            // 精致八芒星立体几何体
            const shape = new THREE.Shape();
            const spikes = 4;
            const outerR = 0.86;
            const innerR = 0.23;
            for (let i = 0; i < spikes * 2; i++) {
                const r = i % 2 === 0 ? outerR : innerR;
                const a = (i / (spikes * 2)) * Math.PI * 2 + Math.PI / 2;
                const x = Math.cos(a) * r;
                const y = Math.sin(a) * r;
                if (i === 0) shape.moveTo(x, y);
                else shape.lineTo(x, y);
            }
            shape.closePath();

            const starGeo = new THREE.ExtrudeGeometry(shape, {
                depth: 0.15,
                bevelEnabled: true,
                bevelSegments: 2,
                steps: 1,
                bevelSize: 0.05,
                bevelThickness: 0.05
            });
            starGeo.center();

            starMesh = new THREE.Mesh(
                starGeo,
                new THREE.MeshStandardMaterial({
                    color: 0xffffff,
                    emissive: 0xffd97d,
                    emissiveIntensity: 1.4,
                    roughness: 0.2,
                    metalness: 0.3
                })
            );
            starGroup.add(starMesh);

            // 双层反向旋转星环
            starRing1 = new THREE.Mesh(
                new THREE.TorusGeometry(1.16, 0.018, 8, 64),
                new THREE.MeshBasicMaterial({
                    color: 0xffd97d,
                    transparent: true,
                    opacity: 0.72,
                    blending: THREE.AdditiveBlending
                })
            );
            starRing1.rotation.x = Math.PI * 0.35;
            starGroup.add(starRing1);

            starRing2 = new THREE.Mesh(
                new THREE.TorusGeometry(1.48, 0.014, 8, 64),
                new THREE.MeshBasicMaterial({
                    color: 0x7dd3fc,
                    transparent: true,
                    opacity: 0.56,
                    blending: THREE.AdditiveBlending
                })
            );
            starRing2.rotation.y = Math.PI * 0.35;
            starGroup.add(starRing2);

            // 星芒光晕精灵
            starHalo = new THREE.Sprite(
                new THREE.SpriteMaterial({
                    map: starburstTex,
                    color: 0xffd97d,
                    transparent: true,
                    opacity: 0.95,
                    blending: THREE.AdditiveBlending,
                    depthWrite: false
                })
            );
            starHalo.scale.set(4.8, 4.8, 1);
            starGroup.add(starHalo);

            // 动态点光源
            starPointLight = new THREE.PointLight(0xffd97d, 2.2, 24);
            starGroup.add(starPointLight);

            // 微弱环境光照亮树顶星立体倒角
            const ambient = new THREE.AmbientLight(0xffffff, 0.45);
            scene.add(ambient);

            treeGroup.add(starGroup);
        }

        // =========================================================================
        // 11. 远景星空、星云、飘雪与流星
        // =========================================================================
        function createStarrySky(texture) {
            const count = 1400;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);
            const c = new THREE.Color();

            for (let i = 0; i < count; i++) {
                const r = 45 + Math.random() * 85;
                const theta = Math.random() * Math.PI * 2;
                const phi = Math.acos(2 * Math.random() - 1);

                positions[i * 3] = r * Math.sin(phi) * Math.cos(theta);
                positions[i * 3 + 1] = r * Math.cos(phi);
                positions[i * 3 + 2] = r * Math.sin(phi) * Math.sin(theta);

                c.setHSL(0.56 + Math.random() * 0.22, 0.45, 0.72 + Math.random() * 0.28);
                colors[i * 3] = c.r;
                colors[i * 3 + 1] = c.g;
                colors[i * 3 + 2] = c.b;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            skyStars = new THREE.Points(
                geometry,
                new THREE.PointsMaterial({
                    size: 0.62,
                    map: texture,
                    vertexColors: true,
                    transparent: true,
                    opacity: 0.82,
                    blending: THREE.AdditiveBlending,
                    depthWrite: false
                })
            );
            scene.add(skyStars);
        }

        function createNebulaGlow(texture, theme) {
            nebulaGroup = new THREE.Group();
            [[-16, 8, -28], [18, -4, -30], [0, 12, -35]].forEach(pos => {
                const sprite = new THREE.Sprite(
                    new THREE.SpriteMaterial({
                        map: texture,
                        color: theme.nebulaColor,
                        transparent: true,
                        opacity: 0.15,
                        blending: THREE.AdditiveBlending,
                        depthWrite: false
                    })
                );
                sprite.position.set(pos[0], pos[1], pos[2]);
                sprite.scale.set(28, 22, 1);
                nebulaGroup.add(sprite);
            });
            scene.add(nebulaGroup);
        }

        function createSnowSystem(texture) {
            const count = 1200;
            const positions = new Float32Array(count * 3);
            snowVelocities = [];

            for (let i = 0; i < count; i++) {
                positions[i * 3] = (Math.random() - 0.5) * 44;
                positions[i * 3 + 1] = (Math.random() - 0.5) * 30;
                positions[i * 3 + 2] = (Math.random() - 0.5) * 44;
                snowVelocities.push({
                    y: 0.55 + Math.random() * 0.85,
                    swaySpeed: 0.4 + Math.random() * 0.8,
                    swayAmp: 0.2 + Math.random() * 0.35,
                    phase: Math.random() * Math.PI * 2
                });
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

            snowPoints = new THREE.Points(
                geometry,
                new THREE.PointsMaterial({
                    size: 0.2,
                    map: texture,
                    color: 0xe0f2fe,
                    transparent: true,
                    opacity: 0.72,
                    blending: THREE.AdditiveBlending,
                    depthWrite: false
                })
            );
            scene.add(snowPoints);
        }

        function spawnShootingStar() {
            const startX = (Math.random() - 0.2) * 36;
            const startY = 10 + Math.random() * 14;
            const startZ = -18 - Math.random() * 20;
            const dir = new THREE.Vector3(-0.75 - Math.random() * 0.4, -0.45 - Math.random() * 0.35, 0.15).normalize();
            const length = 4.5 + Math.random() * 3.5;
            const end = new THREE.Vector3(startX, startY, startZ).addScaledVector(dir, -length);

            const geometry = new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(startX, startY, startZ), end]);
            const material = new THREE.LineBasicMaterial({
                color: 0xe0f2fe,
                transparent: true,
                opacity: 0.95,
                blending: THREE.AdditiveBlending
            });
            const line = new THREE.Line(geometry, material);
            scene.add(line);

            shootingStars.push({ mesh: line, dir, speed: 28 + Math.random() * 14, life: 0, maxLife: 1.1 + Math.random() * 0.5 });
        }

        // =========================================================================
        // 12. 精准 4 张 3D 悬浮回忆照片（90° 均匀分布 + 错落高度）
        // =========================================================================
        function createStarryCardDataUrl(card) {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 640;
            const ctx = canvas.getContext('2d');

            const grad = ctx.createLinearGradient(0, 0, 512, 640);
            grad.addColorStop(0, card.c1);
            grad.addColorStop(1, card.c2);
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, 512, 640);

            for (let i = 0; i < 85; i++) {
                ctx.fillStyle = `rgba(255,255,255,${0.3 + Math.random() * 0.7})`;
                ctx.beginPath();
                ctx.arc(Math.random() * 512, Math.random() * 520, Math.random() * 2.2, 0, Math.PI * 2);
                ctx.fill();
            }

            ctx.strokeStyle = 'rgba(255, 245, 220, 0.8)';
            ctx.lineWidth = 6;
            ctx.strokeRect(20, 20, 472, 600);
            ctx.strokeStyle = 'rgba(125, 211, 252, 0.45)';
            ctx.lineWidth = 2;
            ctx.strokeRect(30, 30, 452, 580);

            ctx.save();
            ctx.translate(256, 235);
            ctx.fillStyle = 'rgba(255, 255, 255, 0.92)';
            ctx.beginPath();
            for (let i = 0; i < 8; i++) {
                const r = i % 2 === 0 ? 44 : 11;
                const a = (i * Math.PI) / 4;
                if (i === 0) ctx.moveTo(Math.cos(a) * r, Math.sin(a) * r);
                else ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r);
            }
            ctx.closePath();
            ctx.fill();
            ctx.restore();

            ctx.fillStyle = '#ffffff';
            ctx.font = '600 54px "PingFang SC", "Microsoft YaHei", sans-serif';
            ctx.textAlign = 'center';
            ctx.shadowColor = 'rgba(125, 211, 252, 0.85)';
            ctx.shadowBlur = 18;
            ctx.fillText(card.title, 256, 415);

            ctx.shadowBlur = 0;
            ctx.fillStyle = 'rgba(226, 232, 240, 0.9)';
            ctx.font = '300 24px "PingFang SC", "Microsoft YaHei", sans-serif';
            ctx.fillText(card.sub, 256, 475);

            return canvas.toDataURL('image/png');
        }

        function createFramedPhotoTexture(img, caption) {
            const canvas = document.createElement('canvas');
            canvas.width = 512;
            canvas.height = 640;
            const ctx = canvas.getContext('2d');

            const bg = ctx.createLinearGradient(0, 0, 512, 640);
            bg.addColorStop(0, '#0f172a');
            bg.addColorStop(1, '#1e1b4b');
            ctx.fillStyle = bg;
            ctx.fillRect(0, 0, 512, 640);

            const pad = 28;
            const imgW = 512 - pad * 2;
            const imgH = 480;
            const scale = Math.max(imgW / img.width, imgH / img.height);
            const sw = imgW / scale;
            const sh = imgH / scale;
            const sx = (img.width - sw) / 2;
            const sy = (img.height - sh) / 2;

            ctx.save();
            ctx.beginPath();
            ctx.rect(pad, pad, imgW, imgH);
            ctx.clip();
            ctx.drawImage(img, sx, sy, sw, sh, pad, pad, imgW, imgH);
            ctx.restore();

            ctx.strokeStyle = 'rgba(253, 230, 138, 0.85)';
            ctx.lineWidth = 6;
            ctx.strokeRect(10, 10, 492, 620);
            ctx.strokeStyle = 'rgba(125, 211, 252, 0.5)';
            ctx.lineWidth = 2;
            ctx.strokeRect(pad, pad, imgW, imgH);

            ctx.fillStyle = '#e0f2fe';
            ctx.font = '400 26px "PingFang SC", "Microsoft YaHei", sans-serif';
            ctx.textAlign = 'center';
            ctx.fillText(caption || '星海回忆', 256, 576);

            const tex = new THREE.CanvasTexture(canvas);
            tex.needsUpdate = true;
            return tex;
        }

        function clearPhotoMeshes() {
            photoMeshes.forEach(mesh => {
                if (mesh.geometry) mesh.geometry.dispose();
                if (mesh.material) {
                    if (mesh.material.map) mesh.material.map.dispose();
                    mesh.material.dispose();
                }
                photoGroup.remove(mesh);
            });
            photoMeshes = [];
        }

        function rebuildPhotoMeshes() {
            clearPhotoMeshes();
            // 始终保持 4 张照片，90° 均匀分布 + 错落高度
            const heights = [0.22, 0.44, 0.64, 0.34];
            const cardGeo = new THREE.PlaneGeometry(1.75, 2.18);

            photoDataList.slice(0, 4).forEach((item, idx) => {
                const img = new Image();
                img.onload = () => {
                    const tex = item.isDefault
                        ? new THREE.CanvasTexture(img)
                        : createFramedPhotoTexture(img, item.caption);

                    const mat = new THREE.MeshBasicMaterial({
                        map: tex,
                        side: THREE.DoubleSide,
                        transparent: true,
                        opacity: 0.94 * photoRevealAlpha
                    });

                    const mesh = new THREE.Mesh(cardGeo, mat);
                    const t = heights[idx % 4];
                    const angle = idx * (Math.PI / 2) + Math.PI / 4; // 90° 均匀间隔
                    const treeRadius = (1 - t) * TREE_MAX_RADIUS + 2.05;
                    const treeY = TREE_BASE_Y + t * TREE_HEIGHT;

                    mesh.userData = {
                        index: idx,
                        caption: item.caption,
                        dataUrl: item.dataUrl,
                        baseAngle: angle,
                        treeRadius,
                        treeY,
                        nebulaRadius: 9.2 + (idx % 2) * 2.0,
                        nebulaY: (idx % 2 === 0 ? 1 : -1) * (1.5 + idx * 0.6),
                        floatPhase: idx * 1.5
                    };

                    const s = Math.max(0.001, photoRevealAlpha);
                    mesh.scale.set(s, s, s);
                    photoGroup.add(mesh);
                    photoMeshes.push(mesh);
                };
                img.src = item.dataUrl;
            });
        }

        function initDefaultPhotos() {
            photoDataList = DEFAULT_CARDS.map(card => ({
                dataUrl: createStarryCardDataUrl(card),
                caption: card.title,
                isDefault: true
            }));
            rebuildPhotoMeshes();
        }

        // =========================================================================
        // 13. 粒子风暴转场 & 镜头从下到上跟随运镜
        // =========================================================================
        function startParticleStormIntro() {
            introActive = true;
            introElapsed = 0;
            photoRevealAlpha = 0;
            targetMorph = 0;
            currentMorph = 0;
            controls.enabled = false;
            treeGroup.rotation.y = 0;
            photoGroup.rotation.y = 0;
        }

        function updateParticleStormLayer(pointsObj, data, waveProgress, elapsed) {
            const pos = pointsObj.geometry.attributes.position.array;
            const { count, treePos, stormAngle, stormRadius, heightNorm } = data;

            for (let i = 0; i < count; i++) {
                const h = heightNorm[i];
                // 波前从下到上扫过，每颗粒子根据自身高度依次螺旋锁定到位
                const localP = Math.max(0, Math.min(1, (waveProgress - h * 0.68) / 0.32));
                const settle = easeOutCubic(localP);

                const tx = treePos[i * 3];
                const ty = treePos[i * 3 + 1];
                const tz = treePos[i * 3 + 2];

                if (settle >= 0.999) {
                    pos[i * 3] = tx;
                    pos[i * 3 + 1] = ty;
                    pos[i * 3 + 2] = tz;
                } else {
                    // 低位湍流粒子风暴漩涡，随波前急速螺旋攀升
                    const spin = stormAngle[i] + elapsed * 3.8 + (1 - settle) * 8.5;
                    const swirlR = stormRadius[i] * (1 - settle * 0.85);
                    const stormX = Math.cos(spin) * swirlR;
                    const stormZ = Math.sin(spin) * swirlR;
                    const stormY = TREE_BASE_Y - 1.2 + Math.sin(spin * 0.7) * 0.9 + waveProgress * TREE_HEIGHT * 0.45 * localP;

                    pos[i * 3] = stormX + (tx - stormX) * settle;
                    pos[i * 3 + 1] = stormY + (ty - stormY) * settle;
                    pos[i * 3 + 2] = stormZ + (tz - stormZ) * settle;
                }
            }
            pointsObj.geometry.attributes.position.needsUpdate = true;
        }

        function updateIntroAnimation(delta, elapsed) {
            introElapsed += delta;
            const p = Math.min(1, introElapsed / INTRO_DURATION);

            // 1. 粒子风暴波前（0s -> 4.3s 从底部扫到树顶）
            const waveProgress = Math.min(1, introElapsed / 4.3);
            updateParticleStormLayer(foliagePoints, foliageData, waveProgress, elapsed);
            updateParticleStormLayer(contourPoints, contourData, waveProgress, elapsed);
            updateParticleStormLayer(ribbonPoints, ribbonData, waveProgress, elapsed);

            // 2. 树顶星在波前抵达顶端时璀璨点亮 (3.6s -> 4.8s)
            const starIgnite = easeOutCubic((introElapsed - 3.6) / 1.2);
            const starScale = Math.max(0.001, starIgnite);
            starGroup.scale.set(starScale, starScale, starScale);
            starPointLight.intensity = 2.4 * starIgnite;

            // 3. 4 张悬浮照片优雅渐显放大 (4.1s -> 5.5s)
            photoRevealAlpha = easeOutCubic((introElapsed - 4.1) / 1.4);

            // 4. 镜头运镜：从树底低位近景仰视 -> 跟随风暴螺旋上升 -> 后撤定格全景英雄机位
            if (p < 0.68) {
                const sub = easeInOutCubic(p / 0.68);
                const camAngle = -Math.PI * 0.45 + sub * Math.PI * 0.65;
                const camRadius = 9.2 + sub * 2.8;
                const camY = -4.8 + sub * 11.8;

                camera.position.set(Math.sin(camAngle) * camRadius, camY, Math.cos(camAngle) * camRadius);
                const lookY = -3.8 + sub * 10.6;
                camera.lookAt(0, lookY, 0);
            } else {
                const sub = easeInOutCubic((p - 0.68) / 0.32);
                const startAngle = -Math.PI * 0.45 + Math.PI * 0.65;
                const startPos = new THREE.Vector3(Math.sin(startAngle) * 12.0, 7.0, Math.cos(startAngle) * 12.0);
                const startLook = new THREE.Vector3(0, 6.8, 0);

                camera.position.lerpVectors(startPos, HERO_CAM_POS, sub);
                const curLook = new THREE.Vector3().lerpVectors(startLook, HERO_CAM_TARGET, sub);
                camera.lookAt(curLook);
            }

            // 转场结束，无缝移交 OrbitControls
            if (p >= 1) {
                introActive = false;
                photoRevealAlpha = 1;
                starGroup.scale.set(1, 1, 1);
                camera.position.copy(HERO_CAM_POS);
                controls.target.copy(HERO_CAM_TARGET);
                controls.enabled = true;
                controls.update();
            }
        }

        // =========================================================================
        // 14. 照片弹窗与点击交互
        // =========================================================================
        function openPhotoModal(index, byPinch = false) {
            if (!photoDataList.length) return;
            const safeIdx = ((index % 4) + 4) % Math.min(4, photoDataList.length);
            const item = photoDataList[safeIdx];
            document.getElementById('modal-photo-img').src = item.dataUrl;
            document.getElementById('modal-photo-caption').textContent = item.caption || '星海回忆';
            document.getElementById('photo-modal').classList.remove('hidden-modal');
            modalOpen = true;
            modalOpenedByPinch = byPinch;
        }

        function closePhotoModal() {
            document.getElementById('photo-modal').classList.add('hidden-modal');
            modalOpen = false;
            modalOpenedByPinch = false;
        }

        function onCanvasPointerDown(e) {
            pointerDownPos.x = e.clientX;
            pointerDownPos.y = e.clientY;
        }

        function onCanvasPointerUp(e) {
            if (introActive || modalOpen) return;
            if (Math.hypot(e.clientX - pointerDownPos.x, e.clientY - pointerDownPos.y) > 8) return;

            const rect = renderer.domElement.getBoundingClientRect();
            pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
            pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;

            raycaster.setFromCamera(pointer, camera);
            const hits = raycaster.intersectObjects(photoMeshes, false);
            if (hits.length > 0) {
                openPhotoModal(hits[0].object.userData.index, false);
            }
        }

        // =========================================================================
        // 15. 实时主题切换
        // =========================================================================
        function applyTheme(themeKey) {
            const theme = THEMES[themeKey];
            if (!theme) return;
            currentThemeKey = themeKey;

            document.body.classList.remove('theme-aurora', 'theme-gold');
            if (theme.bodyClass) document.body.classList.add(theme.bodyClass);

            const tempColor = new THREE.Color();

            const fCols = foliagePoints.geometry.attributes.color.array;
            for (let i = 0; i < fCols.length / 3; i++) {
                tempColor.setHex(theme.foliage[i % theme.foliage.length]);
                fCols[i * 3] = tempColor.r;
                fCols[i * 3 + 1] = tempColor.g;
                fCols[i * 3 + 2] = tempColor.b;
            }
            foliagePoints.geometry.attributes.color.needsUpdate = true;

            for (let i = 0; i < contourBaseColors.length; i++) {
                contourBaseColors[i].setHex(theme.contour[i % theme.contour.length]);
            }

            const rCols = ribbonPoints.geometry.attributes.color.array;
            for (let i = 0; i < rCols.length / 3; i++) {
                tempColor.setHex(theme.ribbon[i % theme.ribbon.length]);
                rCols[i * 3] = tempColor.r;
                rCols[i * 3 + 1] = tempColor.g;
                rCols[i * 3 + 2] = tempColor.b;
            }
            ribbonPoints.geometry.attributes.color.needsUpdate = true;

            const bPos = basePoints.geometry.attributes.position.array;
            const bCols = basePoints.geometry.attributes.color.array;
            const baseCol = new THREE.Color(theme.baseColor);
            for (let i = 0; i < bCols.length / 3; i++) {
                const r = Math.hypot(bPos[i * 3], bPos[i * 3 + 2]);
                const fade = Math.max(0.12, 1 - r / 6.8);
                bCols[i * 3] = baseCol.r * fade;
                bCols[i * 3 + 1] = baseCol.g * fade;
                bCols[i * 3 + 2] = baseCol.b * fade;
            }
            basePoints.geometry.attributes.color.needsUpdate = true;

            nebulaGroup.children.forEach(s => s.material.color.setHex(theme.nebulaColor));

            document.documentElement.style.setProperty('--glow-primary', theme.glowPrimary);
            document.documentElement.style.setProperty('--glow-secondary', theme.glowSecondary);

            updateToggleStyles();
            showToast(`已切换至「${theme.name}」`);
        }

        // =========================================================================
        // 16. AI 摄像头手势识别（MediaPipe Hands，温和降级）
        // =========================================================================
        let gestureActive = false;
        let mediaStream = null;
        let handsInstance = null;
        let gestureLoopId = null;
        let lastHandX = null;
        let pinchHoldFrames = 0;
        let pinchReleaseFrames = 0;

        async function startGestureControl() {
            const statusBadge = document.getElementById('cam-status-badge');
            const btnLabel = document.getElementById('gesture-btn-label');
            const previewBox = document.getElementById('camera-preview-box');
            const videoEl = document.getElementById('webcam-video');
            const handCanvas = document.getElementById('hand-canvas');
            const handCtx = handCanvas.getContext('2d');

            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                showToast('当前浏览器不支持摄像头，您仍可自由拖拽浏览', 3500);
                return;
            }
            if (typeof window.Hands !== 'function') {
                showToast('手势识别组件加载受限，请稍后重试', 3500);
                return;
            }

            statusBadge.textContent = '启动中...';
            try {
                mediaStream = await navigator.mediaDevices.getUserMedia({
                    video: { width: 320, height: 240, facingMode: 'user' },
                    audio: false
                });
                videoEl.srcObject = mediaStream;
                await videoEl.play();

                handCanvas.width = 320;
                handCanvas.height = 240;

                if (!handsInstance) {
                    handsInstance = new window.Hands({
                        locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
                    });
                    handsInstance.setOptions({
                        maxNumHands: 1,
                        modelComplexity: 0,
                        minDetectionConfidence: 0.65,
                        minTrackingConfidence: 0.6
                    });
                    handsInstance.onResults((res) => handleHandResults(res, handCtx, handCanvas));
                }

                gestureActive = true;
                previewBox.classList.remove('hidden-cam');
                statusBadge.textContent = '已开启';
                statusBadge.className = 'text-[11px] text-emerald-300';
                btnLabel.textContent = '关闭手势控制';
                document.getElementById('toggle-gesture-btn').classList.add('active');
                showToast('手势控制已开启：张掌散开 · 握拳聚合 · 捏合赏图');

                const processFrame = async () => {
                    if (!gestureActive) return;
                    try {
                        if (videoEl.readyState >= 2) await handsInstance.send({ image: videoEl });
                    } catch (_) {}
                    gestureLoopId = requestAnimationFrame(processFrame);
                };
                processFrame();
            } catch (_) {
                statusBadge.textContent = '未开启';
                showToast('未能获取摄像头权限，请使用鼠标或触屏互动', 3500);
                stopGestureControl(true);
            }
        }

        function stopGestureControl(silent = false) {
            gestureActive = false;
            if (gestureLoopId) cancelAnimationFrame(gestureLoopId);
            if (mediaStream) {
                mediaStream.getTracks().forEach(t => t.stop());
                mediaStream = null;
            }
            document.getElementById('webcam-video').srcObject = null;
            document.getElementById('camera-preview-box').classList.add('hidden-cam');
            const statusBadge = document.getElementById('cam-status-badge');
            statusBadge.textContent = '未开启';
            statusBadge.className = 'text-[11px] text-slate-400';
            document.getElementById('gesture-btn-label').textContent = '开启手势控制';
            document.getElementById('toggle-gesture-btn').classList.remove('active');
            document.getElementById('gesture-label').textContent = '等待手势...';
            lastHandX = null;
            if (!silent) showToast('已关闭手势控制');
        }

        function handleHandResults(results, ctx, canvas) {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            const labelEl = document.getElementById('gesture-label');

            if (!results.multiHandLandmarks || results.multiHandLandmarks.length === 0) {
                labelEl.textContent = '等待手势...';
                lastHandX = null;
                if (modalOpenedByPinch) {
                    pinchReleaseFrames++;
                    if (pinchReleaseFrames > 8) closePhotoModal();
                }
                return;
            }

            const lm = results.multiHandLandmarks[0];
            drawHandSkeleton(ctx, canvas, lm);

            if (introActive) return;

            const handX = lm[9].x;
            if (lastHandX !== null && !modalOpen) {
                const deltaX = handX - lastHandX;
                if (Math.abs(deltaX) > 0.004) {
                    treeGroup.rotation.y -= deltaX * 5.0;
                    photoGroup.rotation.y -= deltaX * 5.0;
                }
            }
            lastHandX = handX;

            const pinchDist = Math.hypot(lm[4].x - lm[8].x, lm[4].y - lm[8].y);
            const tips = [8, 12, 16, 20], pips = [6, 10, 14, 18];
            let extended = 0;
            for (let i = 0; i < 4; i++) {
                const td = Math.hypot(lm[tips[i]].x - lm[0].x, lm[tips[i]].y - lm[0].y);
                const pd = Math.hypot(lm[pips[i]].x - lm[0].x, lm[pips[i]].y - lm[0].y);
                if (td > pd * 1.12) extended++;
            }

            if (pinchDist < 0.055) {
                pinchHoldFrames++;
                pinchReleaseFrames = 0;
                labelEl.textContent = '捏合赏图';
                if (pinchHoldFrames === 5 && !modalOpen) {
                    openPhotoModal(Math.floor(Math.random() * 4), true);
                }
                return;
            } else {
                pinchHoldFrames = 0;
                if (modalOpenedByPinch) {
                    pinchReleaseFrames++;
                    if (pinchReleaseFrames > 6) closePhotoModal();
                }
            }

            if (extended >= 4) {
                labelEl.textContent = '星云散开';
                targetMorph = 1;
            } else if (extended <= 1) {
                labelEl.textContent = '星辰聚合';
                targetMorph = 0;
            } else {
                labelEl.textContent = '旋转视角';
            }
        }

        function drawHandSkeleton(ctx, canvas, lm) {
            const conns = [[0,1],[1,2],[2,3],[3,4],[0,5],[5,6],[6,7],[7,8],[5,9],[9,10],[10,11],[11,12],[9,13],[13,14],[14,15],[15,16],[13,17],[17,18],[18,19],[19,20],[0,17]];
            ctx.strokeStyle = 'rgba(125, 211, 252, 0.72)';
            ctx.lineWidth = 1.6;
            ctx.beginPath();
            conns.forEach(([a, b]) => {
                ctx.moveTo(lm[a].x * canvas.width, lm[a].y * canvas.height);
                ctx.lineTo(lm[b].x * canvas.width, lm[b].y * canvas.height);
            });
            ctx.stroke();

            ctx.fillStyle = '#ffffff';
            lm.forEach(pt => {
                ctx.beginPath();
                ctx.arc(pt.x * canvas.width, pt.y * canvas.height, 2.2, 0, Math.PI * 2);
                ctx.fill();
            });
        }

        // =========================================================================
        // 17. 主渲染循环（60fps）
        // =========================================================================
        let meteorTimer = 0;
        const currentStarColor = new THREE.Color();
        const secondaryStarColor = new THREE.Color();

        function animate() {
            requestAnimationFrame(animate);

            const delta = Math.min(clock.getDelta(), 0.05);
            const elapsed = clock.getElapsedTime();

            // 1. 粒子风暴转场 vs 常态手势散开/聚合
            if (introActive) {
                updateIntroAnimation(delta, elapsed);
            } else {
                controls.autoRotate = autoRotateEnabled;
                controls.update();

                const prevMorph = currentMorph;
                currentMorph += (targetMorph - currentMorph) * Math.min(1, delta * 3.2);
                if (Math.abs(currentMorph - prevMorph) > 0.0002) {
                    const morphLayer = (pts, data) => {
                        const arr = pts.geometry.attributes.position.array;
                        for (let i = 0; i < arr.length; i++) {
                            arr[i] = data.treePos[i] + (data.nebulaPos[i] - data.treePos[i]) * currentMorph;
                        }
                        pts.geometry.attributes.position.needsUpdate = true;
                    };
                    morphLayer(foliagePoints, foliageData);
                    morphLayer(contourPoints, contourData);
                    morphLayer(ribbonPoints, ribbonData);
                    basePoints.material.opacity = 0.58 * (1 - currentMorph * 0.85);
                }
            }

            // 2. 轮廓星光粒子柔和呼吸闪烁
            if (contourPoints) {
                const cCols = contourPoints.geometry.attributes.color.array;
                for (let i = 0; i < contourBaseColors.length; i++) {
                    const twinkle = 0.65 + 0.35 * Math.sin(elapsed * 2.2 + contourPhases[i]);
                    const base = contourBaseColors[i];
                    cCols[i * 3] = base.r * twinkle;
                    cCols[i * 3 + 1] = base.g * twinkle;
                    cCols[i * 3 + 2] = base.b * twinkle;
                }
                contourPoints.geometry.attributes.color.needsUpdate = true;
            }

            // 3. 树顶星平滑循环变色（暖金 -> 冰蓝 -> 极光青 -> 星云紫 -> 玫瑰金）
            if (starGroup) {
                const cycleSpeed = 0.22;
                const pos = (elapsed * cycleSpeed) % STAR_COLOR_CYCLE.length;
                const idxA = Math.floor(pos);
                const idxB = (idxA + 1) % STAR_COLOR_CYCLE.length;
                const frac = pos - idxA;

                currentStarColor.copy(STAR_COLOR_CYCLE[idxA]).lerp(STAR_COLOR_CYCLE[idxB], frac);
                const idxC = (idxB + 1) % STAR_COLOR_CYCLE.length;
                secondaryStarColor.copy(STAR_COLOR_CYCLE[idxB]).lerp(STAR_COLOR_CYCLE[idxC], frac);

                starMesh.material.emissive.copy(currentStarColor);
                starHalo.material.color.copy(currentStarColor);
                starRing1.material.color.copy(currentStarColor);
                starRing2.material.color.copy(secondaryStarColor);
                starPointLight.color.copy(currentStarColor);

                starMesh.rotation.y = elapsed * 0.8;
                starRing1.rotation.z = elapsed * 0.58;
                starRing2.rotation.x = -elapsed * 0.44;
                const pulse = 4.6 + Math.sin(elapsed * 2.4) * 0.5;
                starHalo.scale.set(pulse, pulse, 1);
            }

            // 4. 4 张悬浮照片公转、渐显与面向相机
            photoMeshes.forEach(mesh => {
                const d = mesh.userData;
                const orbitAngle = d.baseAngle + elapsed * 0.15;
                const r = d.treeRadius + (d.nebulaRadius - d.treeRadius) * currentMorph;
                const y = d.treeY + (d.nebulaY - d.treeY) * currentMorph + Math.sin(elapsed * 1.35 + d.floatPhase) * 0.22;

                mesh.position.set(Math.cos(orbitAngle) * r, y, Math.sin(orbitAngle) * r);
                mesh.lookAt(camera.position);

                const s = Math.max(0.001, photoRevealAlpha);
                mesh.scale.set(s, s, s);
                mesh.material.opacity = 0.94 * photoRevealAlpha;
            });

            // 5. 飘雪星尘
            if (snowPoints) {
                snowPoints.visible = snowEnabled;
                if (snowEnabled) {
                    const sPos = snowPoints.geometry.attributes.position.array;
                    for (let i = 0; i < snowVelocities.length; i++) {
                        const v = snowVelocities[i];
                        sPos[i * 3 + 1] -= v.y * delta;
                        sPos[i * 3] += Math.sin(elapsed * v.swaySpeed + v.phase) * v.swayAmp * delta;
                        if (sPos[i * 3 + 1] < -15) {
                            sPos[i * 3 + 1] = 15;
                            sPos[i * 3] = (Math.random() - 0.5) * 44;
                            sPos[i * 3 + 2] = (Math.random() - 0.5) * 44;
                        }
                    }
                    snowPoints.geometry.attributes.position.needsUpdate = true;
                }
            }

            // 6. 定时流星
            meteorTimer += delta;
            if (meteorTimer > 2.8) {
                meteorTimer = 0;
                if (Math.random() < 0.7) spawnShootingStar();
            }
            for (let i = shootingStars.length - 1; i >= 0; i--) {
                const m = shootingStars[i];
                m.life += delta;
                m.mesh.position.addScaledVector(m.dir, m.speed * delta);
                m.mesh.material.opacity = Math.max(0, 1 - m.life / m.maxLife);
                if (m.life >= m.maxLife) {
                    scene.remove(m.mesh);
                    m.mesh.geometry.dispose();
                    m.mesh.material.dispose();
                    shootingStars.splice(i, 1);
                }
            }

            if (skyStars) skyStars.rotation.y = elapsed * 0.012;

            renderer.render(scene, camera);
        }

        // =========================================================================
        // 18. 响应式适配与 UI 绑定
        // =========================================================================
        function onWindowResize() {
            const container = document.getElementById('canvas-container');
            const width = container.clientWidth || window.innerWidth;
            const height = container.clientHeight || window.innerHeight;
            camera.aspect = width / height;
            camera.updateProjectionMatrix();
            renderer.setSize(width, height);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        }

        function updateToggleStyles() {
            const accent = THEMES[currentThemeKey].accentBg;
            const allAccents = ['bg-sky-400/80', 'bg-teal-400/80', 'bg-amber-400/85'];

            const sBtn = document.getElementById('toggle-snow-btn');
            sBtn.classList.remove(...allAccents, 'bg-white/20');
            sBtn.classList.add(snowEnabled ? accent : 'bg-white/20');
            sBtn.querySelector('.toggle-thumb').style.transform = snowEnabled ? 'translateX(1.25rem)' : 'translateX(0)';

            const rBtn = document.getElementById('toggle-rotate-btn');
            rBtn.classList.remove(...allAccents, 'bg-white/20');
            rBtn.classList.add(autoRotateEnabled ? accent : 'bg-white/20');
            rBtn.querySelector('.toggle-thumb').style.transform = autoRotateEnabled ? 'translateX(1.25rem)' : 'translateX(0)';
        }

        function initUI() {
            const panelBody = document.getElementById('panel-body');
            const chevron = document.getElementById('chevron-icon');
            let isCollapsed = window.innerWidth < 640;
            if (isCollapsed) {
                panelBody.classList.add('collapsed');
                chevron.style.transform = 'rotate(180deg)';
            }

            document.getElementById('toggle-panel-btn').addEventListener('click', () => {
                isCollapsed = !isCollapsed;
                panelBody.classList.toggle('collapsed', isCollapsed);
                chevron.style.transform = isCollapsed ? 'rotate(180deg)' : 'rotate(0deg)';
            });

            document.getElementById('fullscreen-btn').addEventListener('click', () => {
                if (!document.fullscreenElement) document.documentElement.requestFullscreen?.().catch(() => {});
                else document.exitFullscreen?.().catch(() => {});
            });

            // 重播粒子风暴转场
            document.getElementById('replay-intro-btn').addEventListener('click', () => {
                startParticleStormIntro();
                showToast('正在重播粒子风暴转场...');
            });

            // 主题切换
            const themeBtns = document.querySelectorAll('.theme-btn');
            themeBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    themeBtns.forEach(b => b.classList.remove('active'));
                    btn.classList.add('active');
                    applyTheme(btn.dataset.theme);
                });
            });

            // 手势控制
            document.getElementById('toggle-gesture-btn').addEventListener('click', () => {
                if (gestureActive) stopGestureControl();
                else startGestureControl();
            });

            // 上传 1~4 张本地照片替换 4 个画框
            document.getElementById('photo-upload-input').addEventListener('change', (e) => {
                const files = Array.from(e.target.files || []).filter(f => f.type.startsWith('image/')).slice(0, 4);
                if (!files.length) return;

                const readers = files.map(file => new Promise(resolve => {
                    const reader = new FileReader();
                    reader.onload = ev => {
                        const cleanName = file.name.replace(/\.[^/.]+$/, '').slice(0, 14) || '星海回忆';
                        resolve({ dataUrl: ev.target.result, caption: cleanName, isDefault: false });
                    };
                    reader.readAsDataURL(file);
                }));

                Promise.all(readers).then(uploaded => {
                    // 若少于 4 张，用新上传的图片顺序替换前 N 个画框，保持总数始终为 4 张
                    uploaded.forEach((item, idx) => {
                        photoDataList[idx] = item;
                    });
                    rebuildPhotoMeshes();
                    showToast(`已替换 ${uploaded.length} 张星海照片`);
                });
                e.target.value = '';
            });

            document.getElementById('reset-photos-btn').addEventListener('click', () => {
                initDefaultPhotos();
                showToast('已恢复 4 张默认星河画框');
            });

            // 飘雪星尘 & 自动旋转
            document.getElementById('toggle-snow-btn').addEventListener('click', () => {
                snowEnabled = !snowEnabled;
                updateToggleStyles();
            });
            document.getElementById('toggle-rotate-btn').addEventListener('click', () => {
                autoRotateEnabled = !autoRotateEnabled;
                updateToggleStyles();
            });

            // 自定义底部祝福语
            const greetingInput = document.getElementById('greeting-input');
            const greetingDisplay = document.getElementById('greeting-display');
            const subtitleDisplay = document.getElementById('subtitle-display');
            greetingInput.addEventListener('input', (e) => {
                const val = e.target.value.trim();
                greetingDisplay.textContent = val || ' ';
                subtitleDisplay.textContent = val || '星河长明 · 圣诞快乐';
            });

            document.getElementById('close-modal-btn').addEventListener('click', closePhotoModal);
            document.getElementById('photo-modal').addEventListener('click', (e) => {
                if (e.target.id === 'photo-modal') closePhotoModal();
            });

            updateToggleStyles();
        }

        // =========================================================================
        // 19. 启动应用
        // =========================================================================
        window.addEventListener('load', () => {
            try {
                initScene();
                initUI();
                animate();
            } catch (err) {
                console.error('星辰圣诞树初始化失败:', err);
            }
        });
    </script>
</body>
</html>
