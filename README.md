# Culteditznani-
Hello guys this is the best and ever editing series and best developer of web support us 
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CULTEDITZNANI | Nani Yadav</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@500;700&family=Poppins:wght@300;400;600;800&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --fire-color-1: #ffb800;
            --fire-color-2: #ff5e00;
            --fire-color-3: #e60000;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: #050505;
            color: #ffffff;
            overflow-x: hidden;
        }

        .font-display {
            font-family: 'Oswald', sans-serif;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 10px;
        }
        ::-webkit-scrollbar-track {
            background: #111;
        }
        ::-webkit-scrollbar-thumb {
            background: #ff5e00;
            border-radius: 5px;
        }

        /* Grid Background for Hero */
        .hero-bg {
            background-size: 40px 40px;
            background-image: 
                linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
            mask-image: linear-gradient(to bottom, black 40%, transparent 100%);
            -webkit-mask-image: linear-gradient(to bottom, black 40%, transparent 100%);
        }

        /* The Fire Text Effect */
        .fire-text-container {
            position: relative;
            display: inline-block;
        }

        .fire-text {
            font-size: clamp(3rem, 10vw, 10rem);
            color: transparent;
            -webkit-text-stroke: 2px #333;
            text-transform: uppercase;
            letter-spacing: 5px;
            transition: all 0.5s ease-out;
            position: relative;
            z-index: 10;
        }

        /* Base flickering animation */
        @keyframes flicker {
            0%, 100% {
                text-shadow: 
                    0 -2px 4px #fff, 
                    0 -6px 10px var(--fire-color-1), 
                    0 -10px 20px var(--fire-color-2), 
                    0 -18px 40px var(--fire-color-3);
            }
            25% {
                text-shadow: 
                    0 -3px 5px #fff, 
                    0 -8px 12px var(--fire-color-1), 
                    0 -12px 22px var(--fire-color-2), 
                    0 -20px 45px var(--fire-color-3);
            }
            50% {
                text-shadow: 
                    0 -1px 3px #fff, 
                    0 -5px 8px var(--fire-color-1), 
                    0 -14px 25px var(--fire-color-2), 
                    0 -22px 50px var(--fire-color-3);
            }
            75% {
                text-shadow: 
                    0 -4px 6px #fff, 
                    0 -7px 14px var(--fire-color-1), 
                    0 -9px 18px var(--fire-color-2), 
                    0 -16px 35px var(--fire-color-3);
            }
        }

        /* Classes added by JS on scroll */
        .fire-text.ignited {
            color: #fff;
            -webkit-text-stroke: 0px transparent;
            animation: flicker 0.15s infinite alternate;
        }

        /* Glowing backdrop for the fire */
        .fire-glow {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, rgba(255,94,0,0.4) 0%, rgba(0,0,0,0) 70%);
            filter: blur(40px);
            opacity: 0;
            transition: opacity 1s ease;
            z-index: 1;
            pointer-events: none;
        }

        .fire-text.ignited ~ .fire-glow {
            opacity: 1;
        }

        /* Scroll Reveal Utility */
        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 0.8s ease-out;
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Crazy Glitch effect for CULTEDITZNANI */
        .glitch-wrapper {
            position: relative;
        }
        .glitch {
            position: relative;
            color: white;
            z-index: 1;
        }
        .glitch::before, .glitch::after {
            content: attr(data-text);
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #050505;
        }
        .glitch::before {
            left: 3px;
            text-shadow: -2px 0 red;
            clip: rect(24px, 550px, 90px, 0);
            animation: glitch-anim-2 3s infinite linear alternate-reverse;
            z-index: -1;
        }
        .glitch::after {
            left: -3px;
            text-shadow: -2px 0 blue;
            clip: rect(85px, 550px, 140px, 0);
            animation: glitch-anim 2.5s infinite linear alternate-reverse;
            z-index: -2;
        }
        @keyframes glitch-anim {
            0% { clip: rect(10px, 9999px, 44px, 0); }
            20% { clip: rect(66px, 9999px, 88px, 0); }
            40% { clip: rect(15px, 9999px, 95px, 0); }
            60% { clip: rect(89px, 9999px, 20px, 0); }
            80% { clip: rect(33px, 9999px, 77px, 0); }
            100% { clip: rect(50px, 9999px, 12px, 0); }
        }
        @keyframes glitch-anim-2 {
            0% { clip: rect(65px, 9999px, 100px, 0); }
            20% { clip: rect(12px, 9999px, 55px, 0); }
            40% { clip: rect(88px, 9999px, 33px, 0); }
            60% { clip: rect(22px, 9999px, 77px, 0); }
            80% { clip: rect(99px, 9999px, 11px, 0); }
            100% { clip: rect(44px, 9999px, 88px, 0); }
        }
        
        /* Floating animation for the image */
        .float-anim {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }

        /* AI Chat Styles */
        .chat-container {
            scrollbar-width: thin;
            scrollbar-color: #ff5e00 #111;
        }
        .user-message {
            background: rgba(255, 94, 0, 0.1);
            border: 1px solid rgba(255, 94, 0, 0.3);
            border-radius: 12px 12px 0 12px;
            align-self: flex-end;
            margin-left: auto;
        }
        .ai-message {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 12px 12px 12px 0;
            align-self: flex-start;
            margin-right: auto;
        }
        .typing-indicator span {
            display: inline-block;
            width: 6px;
            height: 6px;
            background-color: #ff5e00;
            border-radius: 50%;
            margin: 0 2px;
            animation: bounce 1.4s infinite ease-in-out both;
        }
        .typing-indicator span:nth-child(1) { animation-delay: -0.32s; }
        .typing-indicator span:nth-child(2) { animation-delay: -0.16s; }
        @keyframes bounce {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }
    </style>
</head>
<body class="antialiased">

    <!-- Hero Section -->
    <section class="relative min-h-screen flex flex-col items-center justify-center overflow-hidden">
        <div class="absolute inset-0 hero-bg z-0"></div>
        
        <!-- Animated Particles / Stars placeholder (CSS driven) -->
        <div class="absolute w-2 h-2 bg-orange-500 rounded-full blur-[2px] top-1/4 left-1/4 animate-ping"></div>
        <div class="absolute w-3 h-3 bg-red-600 rounded-full blur-[3px] top-3/4 left-2/3 animate-ping" style="animation-duration: 3s;"></div>
        
        <div class="relative z-10 text-center px-4 flex flex-col items-center">
            <p class="text-gray-400 uppercase tracking-[0.3em] mb-4 text-sm md:text-base reveal font-semibold">Welcome to the realm of</p>
            
            <div class="glitch-wrapper mb-6 reveal" style="transition-delay: 200ms;">
                <h1 class="font-display text-5xl md:text-7xl lg:text-9xl font-bold glitch" data-text="CULTEDITZNANI">
                    CULTEDITZNANI
                </h1>
            </div>
            
            <p class="text-zinc-500 text-lg md:text-xl max-w-2xl mx-auto mt-6 reveal" style="transition-delay: 400ms;">
                Unleashing the crazy feeling of creating extraordinary things.
            </p>
            
            <a href="#fire-section" class="mt-16 reveal inline-flex flex-col items-center text-zinc-600 hover:text-orange-500 transition-colors duration-300" style="transition-delay: 600ms;">
                <span class="text-sm uppercase tracking-widest mb-2">Scroll to Ignite</span>
                <svg class="w-6 h-6 animate-bounce" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path></svg>
            </a>
        </div>
        
        <!-- Gradient fade to next section -->
        <div class="absolute bottom-0 w-full h-32 bg-gradient-to-t from-[#050505] to-transparent z-10"></div>
    </section>

    <!-- Fire Scroll Section -->
    <section id="fire-section" class="py-40 min-h-screen flex items-center justify-center relative bg-[#050505] border-y border-zinc-900">
        <div class="text-center px-4 w-full">
            <p class="text-zinc-600 mb-8 font-mono text-sm reveal">>> WARNING: HIGH HEAT AHEAD <<</p>
            
            <!-- This container will hold the fire text triggered by JS -->
            <div class="fire-text-container" id="fireContainer">
                <h2 class="font-display font-bold fire-text" id="naniEditzText">
                    NANI EDITZ
                </h2>
                <div class="fire-glow"></div>
            </div>
            
            <p class="mt-12 text-gray-400 max-w-xl mx-auto text-lg md:text-2xl reveal font-light leading-relaxed">
                When passion meets pixels, <span class="text-orange-500 font-semibold">creativity catches fire.</span>
            </p>
        </div>
    </section>

    <!-- About Section -->
    <section class="py-24 md:py-32 relative bg-[#0a0a0a] overflow-hidden">
        <div class="container mx-auto px-6 lg:px-12 relative z-10">
            <div class="flex flex-col lg:flex-row items-center gap-16">
                
                <!-- Photo Area -->
                <div class="w-full lg:w-5/12 reveal flex justify-center">
                    <div class="relative group float-anim">
                        <!-- Decorative back ring -->
                        <div class="absolute inset-0 bg-gradient-to-tr from-orange-600 to-red-600 rounded-2xl blur-xl opacity-50 group-hover:opacity-100 transition-opacity duration-500 -z-10 scale-105"></div>
                        
                        <!-- Image Container -->
                        <div class="relative w-72 h-72 md:w-96 md:h-96 rounded-2xl overflow-hidden border-2 border-zinc-800 bg-zinc-900 shadow-2xl">
                            <!-- Using the provided image file -->
                            <img src="IMG_20260202_201906.jpg" alt="Nani Yadav" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110 grayscale group-hover:grayscale-0" onerror="this.onerror=null; this.src='https://placehold.co/800x800/111111/ff5e00?text=Image+Not+Found';">
                            
                            <!-- Overlay -->
                            <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent opacity-100"></div>
                            
                            <div class="absolute bottom-4 left-4 right-4">
                                <h3 class="font-display text-3xl font-bold text-white tracking-wide">NANI YADAV</h3>
                                <p class="text-orange-500 text-sm font-semibold tracking-wider">CREATOR & DEVELOPER</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Details Area -->
                <div class="w-full lg:w-7/12 flex flex-col justify-center">
                    <div class="reveal">
                        <h2 class="text-4xl md:text-5xl font-display font-bold mb-6 text-white">
                            THE <span class="text-transparent bg-clip-text bg-gradient-to-r from-orange-500 to-red-600">CRAZY FEELING</span>
                        </h2>
                        
                        <div class="space-y-6 text-zinc-400 text-lg md:text-xl leading-relaxed">
                            <p>
                                Hi, I am <strong class="text-white">Nani Yadav</strong>. I am currently a 2nd-year Diploma student at <strong class="text-orange-400">Brilliant College of Engineering and Technology</strong>.
                            </p>
                            <p>
                                I am driven by a relentless, <span class="text-white italic">crazy feeling</span>—a burning desire to create mind-blowing, innovative things. Every line of code I write and every edit I make under <strong class="text-white">CULTEDITZNANI</strong> is fueled by this energy.
                            </p>
                            <p>
                                It's not just about building; it's about making people feel the impact of the art and tech combined. Let's create something extraordinary.
                            </p>
                        </div>

                        <!-- Stats / Chips -->
                        <div class="mt-10 flex flex-wrap gap-4">
                            <div class="px-6 py-3 bg-zinc-900 border border-zinc-800 rounded-full shadow-lg flex items-center gap-2">
                                <div class="w-2 h-2 rounded-full bg-orange-500 animate-pulse"></div>
                                <span class="text-sm font-semibold text-zinc-300">Diploma Student</span>
                            </div>
                            <div class="px-6 py-3 bg-zinc-900 border border-zinc-800 rounded-full shadow-lg flex items-center gap-2">
                                <div class="w-2 h-2 rounded-full bg-red-500 animate-pulse"></div>
                                <span class="text-sm font-semibold text-zinc-300">Developer</span>
                            </div>
                            <div class="px-6 py-3 bg-zinc-900 border border-zinc-800 rounded-full shadow-lg flex items-center gap-2">
                                <div class="w-2 h-2 rounded-full bg-yellow-500 animate-pulse"></div>
                                <span class="text-sm font-semibold text-zinc-300">Pro Editor</span>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </section>

    <!-- AI Oracle Section -->
    <section class="py-24 relative bg-[#050505] border-t border-zinc-900 overflow-hidden">
        <!-- Background Glow -->
        <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_center,_var(--tw-gradient-stops))] from-orange-900/10 via-[#050505] to-[#050505] z-0 pointer-events-none"></div>
        
        <div class="container mx-auto px-6 relative z-10 max-w-4xl">
            <div class="text-center mb-12 reveal">
                <h2 class="text-3xl md:text-5xl font-display font-bold text-white mb-4">THE <span class="text-orange-500">CULT AI</span> ORACLE</h2>
                <p class="text-zinc-500">Need inspiration? Ask the AI about Nani's editing style, tech stack, or get a crazy edit idea.</p>
            </div>
            
            <div class="bg-zinc-900/80 backdrop-blur-md border border-zinc-800 rounded-2xl overflow-hidden shadow-[0_0_30px_rgba(255,94,0,0.05)] reveal" style="transition-delay: 200ms;">
                
                <!-- Chat Window -->
                <div id="chatWindow" class="h-80 md:h-96 p-6 overflow-y-auto flex flex-col gap-4 chat-container">
                    <div class="ai-message p-4 text-zinc-300 text-sm md:text-base max-w-[85%] shadow-md">
                        <strong class="text-orange-500 font-display tracking-wider block mb-1">CULT AI:</strong>
                        Welcome to the Cult. I am Nani's AI hype-man and creative assistant. What crazy thing are we conceptualizing today?
                    </div>
                </div>
                
                <!-- Input Area -->
                <div class="p-4 bg-zinc-950 border-t border-zinc-800 flex gap-2">
                    <input type="text" id="aiInput" placeholder="Initialize query..." class="flex-1 bg-zinc-900 border border-zinc-700 text-white px-4 py-3 rounded-xl focus:outline-none focus:border-orange-500 focus:ring-1 focus:ring-orange-500 transition-all font-mono text-sm placeholder-zinc-600">
                    <button id="aiSubmit" class="bg-gradient-to-r from-orange-600 to-red-600 hover:from-orange-500 hover:to-red-500 text-white px-6 py-3 rounded-xl font-bold font-display tracking-wider transition-all transform hover:scale-105 shadow-[0_0_15px_rgba(255,94,0,0.4)] flex items-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed disabled:transform-none">
                        <span>SEND</span>
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 5l7 7m0 0l-7 7m7-7H3"></path></svg>
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact & Footer Section -->
    <section class="py-20 relative bg-[#020202] border-t border-zinc-900">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto bg-zinc-950 border border-zinc-800/50 rounded-3xl p-8 md:p-16 text-center reveal shadow-[0_0_50px_rgba(255,94,0,0.05)] relative overflow-hidden">
                
                <!-- Decorative background elements inside contact card -->
                <div class="absolute top-0 right-0 w-64 h-64 bg-orange-600/10 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2"></div>
                <div class="absolute bottom-0 left-0 w-64 h-64 bg-red-600/10 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2"></div>

                <h2 class="text-3xl md:text-5xl font-display font-bold mb-4 relative z-10">CONNECT WITH THE CULT</h2>
                <p class="text-zinc-500 mb-12 relative z-10">Ready to build crazy things together? Reach out directly.</p>

                <div class="flex flex-col md:flex-row items-center justify-center gap-6 relative z-10">
                    <!-- Phone -->
                    <a href="tel:+918096216893" class="group flex items-center gap-4 bg-zinc-900/80 hover:bg-zinc-800 border border-zinc-800 px-8 py-4 rounded-2xl transition-all duration-300 w-full md:w-auto backdrop-blur-sm">
                        <div class="w-12 h-12 bg-zinc-800 group-hover:bg-orange-500 text-white rounded-full flex items-center justify-center transition-colors duration-300">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13

https://github.com/user-attachments/assets/3156a2c4-7266-4142-8deb-cd620296ef6b

