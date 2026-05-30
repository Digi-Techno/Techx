<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cyber - Portal de Proyectos de Unai</title>
    <!-- Importación de Fuentes de Alta Tecnología -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&family=JetBrains+Mono:wght@400;700&family=Poppins:wght@300;400;600;800&display=swap" rel="stylesheet">
    <link rel="icon" type="image/png" href="data:image/png;base64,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">
    <!-- Tailwind CSS para utilidades de maquetación rápida -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Marked.js para renderizar Markdown a HTML en vivo para Invenio y Notas IA -->
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <!-- Lucide Icons para simbología militar e informática -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        :root {
            /* Ultra-Glassmorphism Minimalista */
            --glass-bg: rgba(4, 8, 20, 0.35);
            --glass-border: rgba(255, 255, 255, 0.06);
            --glass-border-glow: rgba(0, 243, 255, 0.15);
            --glass-backdrop: blur(48px) saturate(180%) contrast(110%);
            --glass-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), 
                            inset 0 1px 2px rgba(255, 255, 255, 0.15),
                            inset 0 -1px 2px rgba(0, 0, 0, 0.3);
            
            /* Temas de Neón Dinámicos */
            --neon-primary: #00f3ff;
            --neon-secondary: #bc13fe;
            --neon-tertiary: #ff007f;
            --neon-success: #10b981;
            
            /* Sólidos opacos para el menú sin transparencias */
            --cyber-solid-dark: #02040a;
            --cyber-solid-card: #050812;

            /* Módulo Forense */
            --forensic-primary: #ff2d55;
            --forensic-accent: #00e0ff;
            --forensic-amber: #ffb648;
        }

        body.theme-matrix {
            --neon-primary: #10b981; --neon-secondary: #fbbf24; --neon-tertiary: #00f3ff;
            --glass-border-glow: rgba(16, 185, 129, 0.15);
        }
        body.theme-void {
            --neon-primary: #bc13fe; --neon-secondary: #ff007f; --neon-tertiary: #00f3ff;
            --glass-border-glow: rgba(188, 19, 254, 0.15);
        }
        body.theme-solar {
            --neon-primary: #f97316; --neon-secondary: #ef4444; --neon-tertiary: #eab308;
            --glass-border-glow: rgba(249, 115, 22, 0.15);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Outfit', sans-serif; scroll-behavior: smooth; }

        body { background: #010205; color: #f8fafc; min-height: 100vh; overflow-x: hidden; position: relative; transition: background 0.8s ease; }

        body::before {
            content: ""; position: fixed; inset: 0;
            background-image: radial-gradient(rgba(0, 243, 255, 0.03) 1px, transparent 0), linear-gradient(rgba(0, 243, 255, 0.01) 1px, transparent 0);
            background-size: 40px 40px, 100% 200px; z-index: -2; pointer-events: none;
        }

        .bg-orb { position: fixed; width: 60vw; height: 60vw; max-width: 800px; max-height: 800px; border-radius: 50%; filter: blur(180px); z-index: -1; opacity: 0.15; pointer-events: none; transition: all 2s ease; }
        .orb-cyan { background: radial-gradient(circle, var(--neon-primary) 0%, transparent 60%); top: -20%; left: -10%; animation: orbFloatY 25s infinite alternate ease-in-out; }
        .orb-purple { background: radial-gradient(circle, var(--neon-secondary) 0%, transparent 60%); bottom: -20%; right: -10%; animation: orbFloatX 30s infinite alternate ease-in-out; }

        @keyframes orbFloatY { 0% { transform: translateY(0px) scale(1); } 100% { transform: translateY(150px) scale(1.1); } }
        @keyframes orbFloatX { 0% { transform: translateX(0px) rotate(0deg); } 100% { transform: translateX(-200px) rotate(180deg); } }

        /* Minimalist Liquid Glass */
        .glass-panel {
            background: var(--glass-bg); backdrop-filter: var(--glass-backdrop); -webkit-backdrop-filter: var(--glass-backdrop);
            border: 1px solid var(--glass-border); border-top-color: rgba(255, 255, 255, 0.12); border-left-color: rgba(255, 255, 255, 0.08);
            border-radius: 24px; box-shadow: var(--glass-shadow); transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1); position: relative;
        }
        .glass-panel:hover { border-color: rgba(255, 255, 255, 0.15); transform: translateY(-2px); box-shadow: 0 30px 60px rgba(0, 0, 0, 0.8), inset 0 1px 3px rgba(255, 255, 255, 0.2); }
        
        .liquid-glass {
            background: radial-gradient(150px 150px at var(--mx, 50%) var(--my, -10%), rgba(255, 255, 255, 0.08), transparent 80%), var(--glass-bg);
            backdrop-filter: blur(50px) saturate(180%);
        }

        .cyber-header { position: sticky; top: 20px; z-index: 100; margin: 0 auto; max-width: 1480px; }
        
        /* Dropdown Militar Minimalista */
        .projects-dropdown {
            position: absolute; top: 100%; right: 50%; transform: translateX(50%) translateY(20px) scale(0.98);
            width: 780px; opacity: 0; visibility: hidden; pointer-events: none; transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
            z-index: 1000 !important; background: var(--cyber-solid-dark) !important; border: 1px solid rgba(255,255,255,0.1);
            border-top: 2px solid var(--neon-primary); border-radius: 20px; box-shadow: 0 40px 80px -10px rgba(0, 0, 0, 0.95), 0 0 40px rgba(0, 243, 255, 0.1); padding: 24px;
        }
        .projects-trigger-container:hover .projects-dropdown, .projects-trigger-container.active-mobile .projects-dropdown {
            opacity: 1; visibility: visible; pointer-events: auto; transform: translateX(50%) translateY(12px) scale(1);
        }

        .project-menu-card { background: var(--cyber-solid-card); border: 1px solid rgba(255, 255, 255, 0.05); border-radius: 16px; padding: 18px; transition: all 0.3s ease; position: relative; overflow: hidden; }
        .project-menu-card::before { content: ""; position: absolute; left: 0; top: 0; width: 3px; height: 100%; background: var(--neon-primary); opacity: 0; transition: opacity 0.3s ease; }
        .project-menu-card:hover { transform: translateY(-3px); background: #080c16; border-color: rgba(255,255,255,0.1); }
        .project-menu-card:hover::before { opacity: 1; }

        /* Burbujas y Cascada Markdown de IA */
        .chat-bubble { max-width: 85%; border-radius: 18px; padding: 14px 18px; animation: messageSlide 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards; font-size: 0.85rem; line-height: 1.6; }
        .chat-bubble-user { background: rgba(30, 41, 59, 0.5); border: 1px solid rgba(255, 255, 255, 0.08); border-top-right-radius: 4px; align-self: flex-end; }
        .chat-bubble-ai { background: rgba(4, 8, 20, 0.8); border: 1px solid var(--glass-border-glow); border-top-left-radius: 4px; align-self: flex-start; box-shadow: 0 10px 25px rgba(0,0,0,0.3); }
        
        @keyframes messageSlide { from { opacity: 0; transform: translateY(15px); } to { opacity: 1; transform: translateY(0); } }

        /* Cascading Reveal for Markdown */
        .prose > * { animation: cascadeReveal 0.6s cubic-bezier(0.16, 1, 0.3, 1) backwards; }
        .prose > *:nth-child(1) { animation-delay: 0.1s; } .prose > *:nth-child(2) { animation-delay: 0.2s; }
        .prose > *:nth-child(3) { animation-delay: 0.3s; } .prose > *:nth-child(4) { animation-delay: 0.4s; }
        .prose > *:nth-child(5) { animation-delay: 0.5s; } .prose > *:nth-child(n+6) { animation-delay: 0.6s; }
        @keyframes cascadeReveal { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }

        .prose { color: #cbd5e1; }
        .prose h1, .prose h2, .prose h3 { color: #fff; margin-top: 1.2rem; margin-bottom: 0.6rem; font-weight: 700; }
        .prose h2 { color: var(--neon-primary); border-bottom: 1px solid rgba(255,255,255,0.05); padding-bottom: 0.3rem;}
        .prose p, .prose ul, .prose ol { margin-bottom: 1rem; }
        .prose ul { list-style-type: disc; padding-left: 1.2rem; }
        .prose code { background: rgba(255,255,255,0.05); padding: 0.2rem 0.4rem; border-radius: 4px; font-family: 'JetBrains Mono', monospace; color: var(--neon-primary); font-size: 0.8em; }
        .prose pre { background: #02040a; border: 1px solid rgba(255,255,255,0.05); padding: 1rem; border-radius: 12px; overflow-x: auto; margin-bottom: 1rem; }

        .console-font { font-family: 'JetBrains Mono', monospace; }
        ::-webkit-scrollbar { width: 5px; height: 5px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: rgba(255,255,255,0.2); }
        
        /* Forense UDEV styles */
        .forensic-directive { border-radius: 12px; transition: all 0.2s ease; border: 1px solid transparent; }
        .forensic-directive:hover { transform: translateY(-2px); border-color: currentColor; background: rgba(255,255,255,0.05); }
        :root {
            /* Glassmorphism Ultra Premium con Desenfoque de Cristal Líquido */
            --glass-bg: rgba(6, 12, 30, 0.65);
            --glass-border: rgba(255, 255, 255, 0.08);
            --glass-border-glow: rgba(0, 243, 255, 0.2);
            --glass-backdrop: blur(40px) saturate(220%) contrast(108%);
            --glass-shadow: 0 30px 70px rgba(0, 0, 0, 0.8), 
                            inset 0 1px 3px rgba(255, 255, 255, 0.2),
                            inset 0 -1px 3px rgba(0, 0, 0, 0.5);
            
            /* Temas de Neón Dinámicos */
            --neon-primary: #00f3ff;
            --neon-secondary: #bc13fe;
            --neon-tertiary: #ff007f;
            --neon-success: #10b981;
            
            /* Sólidos opacos para el menú sin transparencias */
            --cyber-solid-dark: #040712;
            --cyber-solid-card: #080c1a;
        }

        /* Variables para Cambio de Matrices de Temas HUD */
        body.theme-matrix {
            --neon-primary: #10b981;
            --neon-secondary: #fbbf24;
            --neon-tertiary: #00f3ff;
            --neon-success: #34d399;
            --glass-border-glow: rgba(16, 185, 129, 0.2);
        }
        body.theme-void {
            --neon-primary: #bc13fe;
            --neon-secondary: #ff007f;
            --neon-tertiary: #00f3ff;
            --neon-success: #a78bfa;
            --glass-border-glow: rgba(188, 19, 254, 0.2);
        }
        body.theme-solar {
            --neon-primary: #f97316;
            --neon-secondary: #ef4444;
            --neon-tertiary: #eab308;
            --neon-success: #facc15;
            --glass-border-glow: rgba(249, 115, 22, 0.2);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Outfit', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background: #010206;
            color: #f8fafc;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
            transition: background 0.5s ease;
        }

        /* Rejilla retro-futurista de fondo */
        body::before {
            content: "";
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: 
                radial-gradient(rgba(0, 243, 255, 0.04) 1px, transparent 0),
                linear-gradient(rgba(0, 243, 255, 0.009) 1px, transparent 0);
            background-size: 32px 32px, 100% 160px;
            z-index: -2;
            pointer-events: none;
        }

        .bg-orb {
            position: fixed;
            width: 700px;
            height: 700px;
            border-radius: 50%;
            filter: blur(150px);
            z-index: -1;
            opacity: 0.22;
            pointer-events: none;
            transition: all 1.5s ease;
        }

        .orb-cyan {
            background: radial-gradient(circle, var(--neon-primary) 0%, transparent 70%);
            top: -15%;
            left: -10%;
            animation: orbFloatY 22s infinite alternate ease-in-out;
        }

        .orb-purple {
            background: radial-gradient(circle, var(--neon-secondary) 0%, transparent 70%);
            bottom: -15%;
            right: -10%;
            animation: orbFloatX 28s infinite alternate ease-in-out;
        }

        .orb-pink {
            background: radial-gradient(circle, var(--neon-tertiary) 0%, transparent 70%);
            top: 45%;
            left: 35%;
            transform: translate(-50%, -50%);
            opacity: 0.13;
            animation: orbFloatY 33s infinite alternate ease-in-out;
        }

        @keyframes orbFloatY {
            0% { transform: translateY(0px) scale(1); }
            100% { transform: translateY(120px) scale(1.18); }
        }

        @keyframes orbFloatX {
            0% { transform: translateX(0px) rotate(0deg); }
            100% { transform: translateX(-150px) rotate(180deg); }
        }

        /* Estilo Cristalizado Base (Glassmorphism Mejorado) */
        .glass-panel {
            background: var(--glass-bg);
            backdrop-filter: var(--glass-backdrop);
            -webkit-backdrop-filter: var(--glass-backdrop);
            border: 1px solid var(--glass-border);
            border-top-color: rgba(255, 255, 255, 0.18);
            border-left-color: rgba(255, 255, 255, 0.14);
            border-radius: 28px;
            box-shadow: var(--glass-shadow);
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            position: relative;
        }

        .glass-panel::after {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: 28px;
            pointer-events: none;
            box-shadow: 0 0 25px var(--glass-border-glow);
            opacity: 0;
            transition: opacity 0.4s ease;
            z-index: -1;
        }

        .glass-panel:hover {
            border-color: rgba(255, 255, 255, 0.22);
            transform: translateY(-3px);
            box-shadow: 0 40px 80px rgba(0, 0, 0, 0.9), 
                        inset 0 1px 4px rgba(255, 255, 255, 0.3);
        }

        .glass-panel:hover::after {
            opacity: 1;
        }

        .cyber-header {
            position: sticky;
            top: 20px;
            z-index: 100;
            margin: 0 auto;
            max-width: 1480px;
        }

        .projects-trigger-container {
            position: relative;
        }

        /* MENÚ DESPLEGABLE TOTALMENTE OPÁCO CON ACABADOS MILITARES FUTURISTAS */
        .projects-dropdown {
            position: absolute;
            top: 100%;
            right: 50%;
            transform: translateX(50%) translateY(30px);
            width: 780px;
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
            z-index: 1000 !important;
            background: var(--cyber-solid-dark) !important;
            border: 2px solid var(--neon-primary);
            border-radius: 24px;
            box-shadow: 
                0 30px 60px -12px rgba(0, 0, 0, 0.98),
                0 0 50px rgba(0, 243, 255, 0.3),
                inset 0 0 20px rgba(0, 243, 255, 0.08);
            padding: 26px;
        }

        .projects-dropdown::after {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: 22px;
            background-image: linear-gradient(0deg, rgba(0, 243, 255, 0.015) 1px, transparent 1px);
            background-size: 100% 4px;
            pointer-events: none;
            z-index: -1;
        }

        /* Corchetes tácticos de mira militar en las esquinas */
        .projects-dropdown::before {
            content: "";
            position: absolute;
            inset: -2px;
            border: 2px solid transparent;
            border-radius: 24px;
            background: 
                linear-gradient(to right, var(--neon-secondary) 24px, transparent 24px) 0 0,
                linear-gradient(to bottom, var(--neon-secondary) 24px, transparent 24px) 0 0,
                linear-gradient(to left, var(--neon-secondary) 24px, transparent 24px) 100% 0,
                linear-gradient(to bottom, var(--neon-secondary) 24px, transparent 24px) 100% 0,
                linear-gradient(to right, var(--neon-secondary) 24px, transparent 24px) 0 100%,
                linear-gradient(to top, var(--neon-secondary) 24px, transparent 24px) 0 100%,
                linear-gradient(to left, var(--neon-secondary) 24px, transparent 24px) 100% 100%,
                linear-gradient(to top, var(--neon-secondary) 24px, transparent 24px) 100% 100%;
            background-repeat: no-repeat;
            background-size: 28px 28px;
            pointer-events: none;
            z-index: 10;
        }

        .projects-trigger-container:hover .projects-dropdown,
        .projects-trigger-container.active-mobile .projects-dropdown {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
            transform: translateX(50%) translateY(14px);
        }

        /* Tarjeta de Proyecto Individual en el menú */
        .project-menu-card {
            position: relative;
            overflow: hidden;
            border-radius: 18px;
            background: var(--cyber-solid-card);
            border: 1px solid rgba(255, 255, 255, 0.09);
            padding: 20px;
            transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .project-menu-card::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            width: 4px;
            height: 100%;
            background: var(--neon-primary);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .project-menu-card:hover::before {
            opacity: 1;
        }

        .project-menu-card.pc-theme::before {
            background: var(--neon-secondary);
        }
        
        .project-menu-card.notes-theme::before {
            background: var(--neon-tertiary);
        }

        .project-menu-card.forensic-menu-theme::before {
            background: var(--forensic-primary);
        }

        .project-menu-card:hover {
            background: #0e1428;
            border-color: var(--neon-primary);
            transform: scale(1.03);
            box-shadow: 0 10px 30px rgba(0, 243, 255, 0.25);
        }

        .project-menu-card.pc-theme:hover {
            border-color: var(--neon-secondary);
            box-shadow: 0 10px 30px rgba(188, 19, 254, 0.25);
        }
        
        .project-menu-card.notes-theme:hover {
            border-color: var(--neon-tertiary);
            box-shadow: 0 10px 30px rgba(255, 0, 127, 0.25);
        }

        .project-menu-card.forensic-menu-theme:hover {
            border-color: var(--forensic-primary);
            box-shadow: 0 10px 30px rgba(255, 45, 85, 0.28);
        }

        /* Estilos de Botones de Sonido e HUD */
        .hud-btn-matrix {
            position: relative;
            overflow: hidden;
            transition: all 0.3s;
        }
        .hud-btn-matrix::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(120deg, transparent, rgba(255,255,255,0.12), transparent);
            transform: translateX(-100%);
            transition: transform 0.6s;
        }
        .hud-btn-matrix:hover::after {
            transform: translateX(100%);
        }

        /* Estilos de Burbujas de Chat de IA */
        .chat-bubble {
            max-width: 85%;
            border-radius: 18px;
            padding: 12px 16px;
            animation: messageSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            position: relative;
            line-height: 1.5;
            font-size: 0.85rem;
        }

        .chat-bubble-user {
            background: rgba(30, 41, 59, 0.7);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-top-right-radius: 4px;
            align-self: flex-end;
            color: #f1f5f9;
        }

        .chat-bubble-ai {
            background: rgba(6, 12, 30, 0.8);
            border: 1px solid var(--glass-border-glow);
            border-top-left-radius: 4px;
            align-self: flex-start;
            color: #e2e8f0;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
        }

        @keyframes messageSlideIn {
            from {
                opacity: 0;
                transform: translateY(15px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Estilos Markdown Parseado de Invenio y Notas IA */
        .prose { color: #cbd5e1; font-size: 0.875rem; line-height: 1.6; }
        .prose h1 { font-size: 1.4rem; font-weight: 800; color: #ffffff; margin-top: 1.25rem; margin-bottom: 0.75rem; border-bottom: 1px solid rgba(255, 255, 255, 0.1); padding-bottom: 0.4rem; }
        .prose h2 { font-size: 1.2rem; font-weight: 600; color: var(--neon-primary); margin-top: 1.1rem; margin-bottom: 0.6rem; }
        .prose h3 { font-size: 1.05rem; font-weight: 500; color: var(--neon-secondary); margin-top: 0.9rem; margin-bottom: 0.4rem; }
        .prose p { margin-bottom: 0.85rem; }
        .prose ul { list-style-type: disc; list-style-position: inside; margin-bottom: 0.85rem; padding-left: 0.4rem; }
        .prose code { background: rgba(0,0,0,0.45); padding: 0.125rem 0.3rem; border-radius: 0.25rem; color: var(--neon-tertiary); font-family: 'JetBrains Mono', monospace; font-size: 0.75rem; }
        .prose pre { background: rgba(0,0,0,0.65); padding: 0.85rem; border-radius: 0.75rem; border: 1px solid rgba(255,255,255,0.06); overflow-x: auto; margin: 0.85rem 0; font-family: 'JetBrains Mono', monospace; font-size: 0.75rem; }
        .prose ol { list-style-type: decimal; list-style-position: inside; margin-bottom: 0.85rem; padding-left: 0.4rem; }
        .prose li { margin-bottom: 0.3rem; }
        .prose strong { color: #ffffff; }
        .prose a { color: var(--neon-primary); text-decoration: underline; text-underline-offset: 2px; }
        .prose table { width: 100%; border-collapse: collapse; margin: 0.85rem 0; font-size: 0.72rem; overflow: hidden; border-radius: 0.5rem; }
        .prose th { background: rgba(255,255,255,0.05); color: #fff; text-align: left; padding: 0.5rem 0.65rem; border: 1px solid rgba(255,255,255,0.08); font-weight: 700; }
        .prose td { padding: 0.5rem 0.65rem; border: 1px solid rgba(255,255,255,0.06); color: #cbd5e1; vertical-align: top; }
        .prose tr:nth-child(even) td { background: rgba(255,255,255,0.015); }
        .prose input[type="checkbox"] { accent-color: var(--neon-primary); margin-right: 0.4rem; transform: translateY(1px); }
        .prose ul.contains-task-list { list-style: none; padding-left: 0.2rem; }

        /* Escáner de tecnología de la cabecera del dropdown */
        .scanner-line {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--neon-primary), transparent);
            animation: scanningEffect 3.5s infinite ease-in-out;
            pointer-events: none;
        }

        @keyframes scanningEffect {
            0% { top: 0%; opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { top: 100%; opacity: 0; }
        }

        /* Microorganismos e Infecciones */
        .microbe {
            position: absolute;
            transition: transform 0.1s linear, filter 0.3s;
        }

        .microbe.infected {
            animation: viralInfectionBlink 0.5s infinite alternate;
            filter: drop-shadow(0 0 10px #ff0055) !important;
        }

        @keyframes viralInfectionBlink {
            0% { opacity: 0.4; background-color: #ff0055 !important; }
            100% { opacity: 1; background-color: #990022 !important; }
        }

        /* Esquema SVG del PC */
        .chassis-part {
            cursor: pointer;
            transition: all 0.3s ease;
        }
        .chassis-part:hover, .chassis-part.active {
            fill-opacity: 0.3;
            stroke-width: 2.5px;
            filter: drop-shadow(0 0 10px var(--neon-primary));
        }

        .console-font {
            font-family: 'JetBrains Mono', monospace;
        }

        /* Animación de la respuesta del cuestionario */
        .ans-text {
            transition: max-height 0.4s ease-out, opacity 0.3s ease;
            max-height: 0;
            overflow: hidden;
            opacity: 0;
        }
        .revealed-ans .ans-text {
            max-height: 100px;
            opacity: 1;
        }

        /* Scrollbars futuristas */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(0,0,0,0.3);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255,255,255,0.08);
            border-radius: 4px;
            border: 1px solid rgba(255,255,255,0.03);
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(255,255,255,0.2);
        }

        /* ============================================================
           LIQUID GLASS 2.0 — Cristal Líquido Refractivo Global
           Estética: mega-futurista pero minimalista. La luz "fluye"
           sobre la superficie y reacciona al cursor del investigador.
           ============================================================ */

        /* Brillo especular superior tipo cristal pulido en TODOS los paneles */
        .glass-panel::before {
            content: "";
            position: absolute;
            inset: 0;
            border-radius: inherit;
            background:
                linear-gradient(180deg, rgba(255, 255, 255, 0.10), transparent 32%),
                radial-gradient(120% 60% at 12% -10%, rgba(255, 255, 255, 0.08), transparent 50%);
            pointer-events: none;
            z-index: 0;
            opacity: 0.9;
        }

        /* Núcleo del cristal líquido: la luz sigue al cursor (--mx / --my) */
        .liquid-glass {
            --mx: 50%;
            --my: -10%;
            position: relative;
            isolation: isolate;
            overflow: hidden;
            background:
                radial-gradient(200px 200px at var(--mx) var(--my), rgba(255, 255, 255, 0.13), transparent 62%),
                linear-gradient(135deg, rgba(255, 255, 255, 0.055), rgba(255, 255, 255, 0.012) 55%),
                var(--glass-bg);
            backdrop-filter: blur(22px) saturate(200%) contrast(105%);
            -webkit-backdrop-filter: blur(22px) saturate(200%) contrast(105%);
            border: 1px solid rgba(255, 255, 255, 0.07);
            border-top-color: rgba(255, 255, 255, 0.10);
            border-left-color: rgba(255, 255, 255, 0.08);
            border-radius: 20px;
            box-shadow:
                0 12px 40px rgba(0, 0, 0, 0.55),
                inset 0 1px 1px rgba(255, 255, 255, 0.08),
                inset 0 -1px 3px rgba(0, 0, 0, 0.45);
            transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1),
                        border-color 0.4s ease, box-shadow 0.4s ease;
        }

        /* Caústica ambiental que deriva lentamente (refracción líquida) */
        .liquid-glass::before {
            content: "";
            position: absolute;
            inset: -60%;
            background:
                conic-gradient(from 90deg at 50% 50%,
                    transparent 0deg,
                    rgba(255, 255, 255, 0.05) 70deg,
                    transparent 150deg,
                    var(--glass-border-glow) 230deg,
                    transparent 320deg);
            mix-blend-mode: screen;
            opacity: 0.35;
            animation: liquidDrift 18s linear infinite;
            pointer-events: none;
            z-index: 0;
        }

        /* Borde de luz superior nítido (filo de cristal) — suavizado */
        .liquid-glass::after {
            content: "";
            position: absolute;
            top: 0; left: 15%; right: 15%;
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.10), transparent);
            pointer-events: none;
            z-index: 1;
        }

        .liquid-glass > * { position: relative; z-index: 2; }

        .liquid-glass:hover {
            transform: translateY(-4px);
            border-color: var(--glass-border-glow);
            box-shadow:
                0 26px 60px rgba(0, 0, 0, 0.7),
                0 0 30px -8px var(--glass-border-glow),
                inset 0 1px 2px rgba(255, 255, 255, 0.28);
        }

        @keyframes liquidDrift {
            0%   { transform: rotate(0deg) scale(1.05); }
            50%  { transform: rotate(180deg) scale(1.18); }
            100% { transform: rotate(360deg) scale(1.05); }
        }

        /* Chips / etiquetas con acabado de cristal líquido */
        .liquid-chip {
            position: relative;
            overflow: hidden;
            background: linear-gradient(135deg, rgba(255, 255, 255, 0.08), rgba(255, 255, 255, 0.02));
            backdrop-filter: blur(10px) saturate(160%);
            -webkit-backdrop-filter: blur(10px) saturate(160%);
            border: 1px solid rgba(255, 255, 255, 0.12);
            box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.18);
        }

        /* ============================================================
           MÓDULO FORENSE — Tema "Escena del Crimen Digital"
           Acento primario carmesí/rosa + cian acero. Distintivo.
           ============================================================ */
        :root {
            --forensic-primary: #ff2d55;   /* alerta / evidencia */
            --forensic-accent: #00e0ff;    /* escáner / acero */
            --forensic-amber: #ffb648;     /* cinta policial */
        }

        /* Tarjeta de software forense interactiva */
        .forensic-card {
            cursor: pointer;
            border-radius: 16px;
        }
        .forensic-card .fc-icon {
            transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .forensic-card:hover .fc-icon { transform: scale(1.18) rotate(-4deg); }
        .forensic-card.active {
            border-color: var(--forensic-primary) !important;
            box-shadow: 0 0 28px -6px var(--forensic-primary),
                        inset 0 1px 2px rgba(255, 255, 255, 0.25) !important;
        }

        /* Etiqueta de cinta policial diagonal */
        .crime-tape {
            background: repeating-linear-gradient(45deg,
                var(--forensic-amber) 0 14px,
                #1a1304 14px 28px);
            color: #0b0a06;
        }

        /* ESCÁNER DACTILAR — animación de huella forense */
        .fp-ridge {
            fill: none;
            stroke: var(--forensic-accent);
            stroke-width: 1.4;
            stroke-linecap: round;
            opacity: 0.35;
            filter: drop-shadow(0 0 3px var(--forensic-accent));
        }
        .fp-scanline {
            fill: url(#fpScanGrad);
            opacity: 0.9;
            animation: fpScan 3.2s ease-in-out infinite;
        }
        @keyframes fpScan {
            0%   { transform: translateY(0); opacity: 0; }
            12%  { opacity: 1; }
            88%  { opacity: 1; }
            100% { transform: translateY(150px); opacity: 0; }
        }
        .fp-glow-pulse {
            animation: fpPulse 2.4s ease-in-out infinite;
        }
        @keyframes fpPulse {
            0%, 100% { opacity: 0.35; }
            50%      { opacity: 1; filter: drop-shadow(0 0 6px var(--forensic-accent)); }
        }

        /* Barra de progreso de "match" forense */
        .match-bar-fill {
            height: 100%;
            border-radius: 999px;
            background: linear-gradient(90deg, var(--forensic-accent), var(--forensic-primary));
            box-shadow: 0 0 12px var(--forensic-primary);
            transition: width 1.2s cubic-bezier(0.16, 1, 0.3, 1);
        }

        /* Botones de directiva del Analista Forense IA */
        .forensic-directive {
            position: relative;
            overflow: hidden;
            border-radius: 14px;
            transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .forensic-directive::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(120deg, transparent, rgba(255, 255, 255, 0.14), transparent);
            transform: translateX(-130%);
            transition: transform 0.6s ease;
        }
        .forensic-directive:hover::after { transform: translateX(130%); }
        .forensic-directive:hover { transform: translateY(-2px); }

        /* Filas de recursos web oficiales */
        .resource-row {
            transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .resource-row:hover {
            transform: translateX(6px);
            border-color: var(--forensic-accent) !important;
            background: rgba(0, 224, 255, 0.04) !important;
        }

        @media (prefers-reduced-motion: reduce) {
            .liquid-glass::before, .fp-scanline, .fp-glow-pulse { animation: none !important; }
        }
        /* ============================================================
           PORTAL DE ACCESO SEGURO · IDENTIDAD BIOMÉTRICA v1.0
           Inicio de sesión avanzado (Google + Correo) con
           personalización reactiva según el dominio del usuario.
           ============================================================ */

        /* --- Overlay / modal de autenticación --- */
        .auth-overlay {
            position: fixed;
            inset: 0;
            z-index: 200;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 1.25rem;
            background: radial-gradient(circle at 50% 30%, rgba(0,243,255,0.10), transparent 60%),
                        rgba(2, 5, 16, 0.82);
            backdrop-filter: blur(14px) saturate(140%);
            -webkit-backdrop-filter: blur(14px) saturate(140%);
            animation: authFade 0.35s ease forwards;
        }
        .auth-overlay.is-open { display: flex; }
        @keyframes authFade { from { opacity: 0; } to { opacity: 1; } }

        .auth-modal {
            position: relative;
            width: 100%;
            max-width: 430px;
            border-radius: 26px;
            padding: 2.1rem 1.9rem 1.9rem;
            background: linear-gradient(155deg, rgba(13,20,42,0.92), rgba(6,10,26,0.96));
            border: 1px solid var(--glass-border);
            box-shadow: 0 30px 90px -20px rgba(0,0,0,0.85),
                        0 0 0 1px rgba(255,255,255,0.04) inset,
                        0 0 60px -10px var(--glass-border-glow);
            overflow: hidden;
            transform: translateY(18px) scale(0.97);
            opacity: 0;
            animation: authPop 0.45s cubic-bezier(0.16,1,0.3,1) 0.05s forwards;
        }
        @keyframes authPop {
            to { transform: translateY(0) scale(1); opacity: 1; }
        }
        /* Brillo especular líquido superior */
        .auth-modal::before {
            content: "";
            position: absolute;
            top: -1px; left: 8%; right: 8%;
            height: 50%;
            background: linear-gradient(180deg, rgba(255,255,255,0.10), transparent);
            border-radius: 26px 26px 50% 50%;
            pointer-events: none;
            opacity: 0.7;
        }
        /* Halo de neón giratorio en el borde */
        .auth-modal::after {
            content: "";
            position: absolute;
            inset: -2px;
            border-radius: 28px;
            padding: 2px;
            background: conic-gradient(from 0deg,
                        transparent, var(--neon-primary), transparent 25%,
                        transparent 50%, var(--neon-secondary), transparent 75%);
            mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
            -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
            -webkit-mask-composite: xor; mask-composite: exclude;
            opacity: 0.5;
            animation: authRing 7s linear infinite;
            pointer-events: none;
        }
        @keyframes authRing { to { transform: rotate(360deg); } }

        .auth-close {
            position: absolute;
            top: 14px; right: 14px;
            width: 32px; height: 32px;
            display: flex; align-items: center; justify-content: center;
            border-radius: 10px;
            color: #64748b;
            background: rgba(148,163,184,0.06);
            border: 1px solid rgba(148,163,184,0.12);
            cursor: pointer;
            transition: all 0.2s ease;
            z-index: 3;
        }
        .auth-close:hover { color: #e2e8f0; background: rgba(148,163,184,0.16); transform: rotate(90deg); }

        .auth-orb {
            width: 64px; height: 64px;
            margin: 0 auto 0.9rem;
            border-radius: 20px;
            display: flex; align-items: center; justify-content: center;
            background: linear-gradient(135deg, var(--neon-primary), var(--neon-secondary));
            box-shadow: 0 0 35px -4px var(--neon-primary);
            position: relative;
            animation: authOrbFloat 4s ease-in-out infinite;
        }
        @keyframes authOrbFloat { 0%,100%{ transform: translateY(0);} 50%{ transform: translateY(-6px);} }
        .auth-orb i { width: 30px; height: 30px; color: #050a16; }

        /* --- Botón de Google (logo oficial G de 4 colores) --- */
        .google-btn {
            width: 100%;
            display: flex; align-items: center; justify-content: center; gap: 0.7rem;
            padding: 0.8rem 1rem;
            border-radius: 14px;
            background: #ffffff;
            color: #1f2330;
            font-weight: 600;
            font-size: 0.92rem;
            border: 1px solid rgba(255,255,255,0.4);
            cursor: pointer;
            transition: transform 0.18s ease, box-shadow 0.25s ease, filter 0.2s ease;
            box-shadow: 0 8px 24px -10px rgba(0,0,0,0.6);
        }
        .google-btn:hover { transform: translateY(-2px); box-shadow: 0 14px 30px -10px rgba(0,0,0,0.7); filter: brightness(1.02); }
        .google-btn:active { transform: translateY(0); }
        .google-btn svg { width: 20px; height: 20px; flex-shrink: 0; }

        /* Separador "o continúa con correo" */
        .auth-divider {
            display: flex; align-items: center; gap: 0.85rem;
            margin: 1.2rem 0;
            color: #475569;
            font-size: 0.68rem; letter-spacing: 0.18em; text-transform: uppercase;
            font-family: 'JetBrains Mono', monospace;
        }
        .auth-divider::before, .auth-divider::after {
            content: ""; flex: 1; height: 1px;
            background: linear-gradient(90deg, transparent, rgba(148,163,184,0.25), transparent);
        }

        /* Inputs cyber */
        .auth-field { position: relative; margin-bottom: 0.9rem; }
        .auth-field > i {
            position: absolute; left: 13px; top: 50%; transform: translateY(-50%);
            width: 17px; height: 17px; color: #475569; pointer-events: none; transition: color 0.2s ease;
        }
        .auth-input {
            width: 100%;
            padding: 0.82rem 0.9rem 0.82rem 2.5rem;
            border-radius: 13px;
            background: rgba(2,6,18,0.7);
            border: 1px solid rgba(148,163,184,0.16);
            color: #e2e8f0;
            font-size: 0.9rem;
            outline: none;
            transition: border-color 0.2s ease, box-shadow 0.25s ease, background 0.2s ease;
        }
        .auth-input::placeholder { color: #475569; }
        .auth-input:focus {
            border-color: var(--neon-primary);
            background: rgba(2,6,18,0.95);
            box-shadow: 0 0 0 3px var(--glass-border-glow);
        }
        .auth-field:focus-within > i { color: var(--neon-primary); }

        .auth-pw-toggle {
            position: absolute; right: 10px; top: 50%; transform: translateY(-50%);
            width: 28px; height: 28px; display:flex; align-items:center; justify-content:center;
            border:none; background: transparent; color: #475569; cursor: pointer; border-radius: 8px;
            transition: color 0.18s ease, background 0.18s ease;
        }
        .auth-pw-toggle:hover { color: #cbd5e1; background: rgba(148,163,184,0.1); }
        .auth-pw-toggle i { width: 16px; height: 16px; }

        /* Medidor de robustez de contraseña */
        .pw-meter {
            display: flex; gap: 5px; margin: -0.25rem 0 0.5rem;
            height: 4px;
        }
        .pw-meter span {
            flex: 1; border-radius: 4px; background: rgba(148,163,184,0.15);
            transition: background 0.35s ease, box-shadow 0.35s ease;
        }
        .pw-meter[data-score="1"] span:nth-child(-n+1),
        .pw-meter[data-score="2"] span:nth-child(-n+2),
        .pw-meter[data-score="3"] span:nth-child(-n+3),
        .pw-meter[data-score="4"] span:nth-child(-n+4) { background: var(--pw-color, #ef4444); box-shadow: 0 0 8px -1px var(--pw-color, #ef4444); }
        .pw-hint { font-size: 0.66rem; font-family:'JetBrains Mono', monospace; color:#64748b; margin-bottom: 0.7rem; letter-spacing: 0.04em; min-height: 0.9rem; }

        .auth-submit {
            width: 100%;
            padding: 0.85rem;
            border-radius: 14px;
            border: none;
            font-weight: 700;
            font-size: 0.92rem;
            letter-spacing: 0.02em;
            color: #050a16;
            background: linear-gradient(120deg, var(--neon-primary), var(--neon-tertiary));
            cursor: pointer;
            transition: transform 0.18s ease, box-shadow 0.25s ease, filter 0.2s ease;
            box-shadow: 0 12px 30px -12px var(--neon-primary);
            display:flex; align-items:center; justify-content:center; gap: 0.5rem;
        }
        .auth-submit:hover { transform: translateY(-2px); filter: brightness(1.08); box-shadow: 0 18px 38px -12px var(--neon-primary); }
        .auth-submit:active { transform: translateY(0); }
        .auth-submit:disabled { opacity: 0.55; cursor: not-allowed; transform: none; }
        .auth-submit i { width: 17px; height: 17px; }

        .auth-error {
            display:none;
            align-items:center; gap: 0.5rem;
            margin-bottom: 0.85rem;
            padding: 0.6rem 0.8rem;
            border-radius: 11px;
            background: rgba(239,68,68,0.1);
            border: 1px solid rgba(239,68,68,0.3);
            color: #fca5a5;
            font-size: 0.78rem;
        }
        .auth-error.show { display: flex; animation: authFade 0.25s ease; }
        .auth-error i { width: 15px; height: 15px; flex-shrink: 0; }

        .auth-footnote { margin-top: 1.1rem; text-align:center; font-size: 0.66rem; color:#475569; font-family:'JetBrains Mono', monospace; letter-spacing: 0.05em; line-height: 1.5; }

        /* --- Escaneo biométrico de "verificación de identidad" --- */
        .auth-scan {
            position: absolute; inset: 0; z-index: 5;
            display: none; flex-direction: column; align-items: center; justify-content: center;
            gap: 1.1rem;
            background: linear-gradient(160deg, rgba(8,13,30,0.97), rgba(4,7,20,0.99));
            border-radius: 26px;
        }
        .auth-scan.show { display: flex; }
        .scan-ring {
            width: 96px; height: 96px; border-radius: 50%;
            border: 2px solid rgba(148,163,184,0.12);
            border-top-color: var(--neon-primary);
            border-right-color: var(--neon-secondary);
            animation: scanSpin 0.9s linear infinite;
            position: relative;
            display:flex; align-items:center; justify-content:center;
        }
        @keyframes scanSpin { to { transform: rotate(360deg); } }
        .scan-ring i { width: 38px; height: 38px; color: var(--neon-primary); animation: scanPulse 1.2s ease-in-out infinite; }
        @keyframes scanPulse { 0%,100%{ opacity: 0.5; transform: scale(0.92);} 50%{ opacity:1; transform: scale(1.06);} }
        .scan-text { font-family:'JetBrains Mono', monospace; font-size: 0.8rem; color: var(--neon-primary); letter-spacing: 0.1em; text-align:center; }
        .scan-sub { font-family:'JetBrains Mono', monospace; font-size: 0.66rem; color:#64748b; }
        .scan-bar { width: 200px; height: 5px; border-radius: 5px; background: rgba(148,163,184,0.12); overflow:hidden; }
        .scan-bar > div { height: 100%; width: 0%; border-radius: 5px; background: linear-gradient(90deg, var(--neon-primary), var(--neon-tertiary)); transition: width 0.15s linear; box-shadow: 0 0 12px var(--neon-primary); }

        /* --- Selector de cuentas estilo Google --- */
        .gpicker { display:none; }
        .gpicker.show { display:block; animation: authFade 0.25s ease; }
        .gpicker-head { text-align:center; margin-bottom: 1.1rem; }
        .gpicker-acct {
            display:flex; align-items:center; gap: 0.85rem;
            width:100%; text-align:left;
            padding: 0.7rem 0.85rem; margin-bottom: 0.55rem;
            border-radius: 14px;
            background: rgba(2,6,18,0.6);
            border: 1px solid rgba(148,163,184,0.12);
            cursor: pointer; transition: all 0.18s ease;
        }
        .gpicker-acct:hover { background: rgba(148,163,184,0.08); border-color: var(--neon-primary); transform: translateX(2px); }
        .gpicker-avatar { width: 38px; height: 38px; border-radius: 50%; display:flex; align-items:center; justify-content:center; font-weight: 700; color:#fff; font-size: 0.95rem; flex-shrink: 0; }
        .gpicker-name { font-size: 0.86rem; color:#e2e8f0; font-weight: 600; }
        .gpicker-mail { font-size: 0.72rem; color:#64748b; }
        .gpicker-other { display:flex; align-items:center; gap:0.8rem; width:100%; padding: 0.7rem 0.85rem; border-radius:14px; background:transparent; border:1px dashed rgba(148,163,184,0.2); color:#94a3b8; cursor:pointer; transition: all 0.18s ease; font-size: 0.84rem; }
        .gpicker-other:hover { border-color: var(--neon-primary); color:#cbd5e1; }
        .gpicker-other .gpicker-avatar { background: rgba(148,163,184,0.12); }

        /* --- Píldora de perfil en cabecera --- */
        .profile-pill {
            display:flex; align-items:center; gap: 0.6rem;
            padding: 0.32rem 0.8rem 0.32rem 0.35rem;
            border-radius: 999px;
            background: rgba(255,255,255,0.04);
            border: 1px solid var(--glass-border);
            cursor: pointer;
            transition: all 0.2s ease;
        }
        .profile-pill:hover { border-color: var(--neon-primary); background: rgba(255,255,255,0.07); }
        .auth-avatar {
            width: 30px; height: 30px; border-radius: 50%;
            display:flex; align-items:center; justify-content:center;
            font-weight: 800; font-size: 0.8rem; color:#fff;
            flex-shrink: 0;
            box-shadow: 0 0 0 2px rgba(255,255,255,0.12);
        }
        .profile-pill .pp-name { font-size: 0.78rem; font-weight: 700; color:#e2e8f0; max-width: 120px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }

        /* --- Sección de Identidad (CTA + Panel personalizado) --- */
        .identity-cta {
            position: relative; overflow:hidden;
            text-align:center;
            padding: 2.6rem 1.5rem;
        }
        .identity-cta::before {
            content:""; position:absolute; inset:0;
            background: radial-gradient(circle at 50% 0%, var(--glass-border-glow), transparent 65%);
            opacity: 0.6; pointer-events:none;
        }
        .id-badge {
            width: 72px; height:72px; margin: 0 auto 1.1rem;
            border-radius: 22px; display:flex; align-items:center; justify-content:center;
            background: linear-gradient(135deg, var(--neon-primary), var(--neon-secondary));
            box-shadow: 0 0 40px -6px var(--neon-primary);
        }
        .id-badge i { width: 34px; height:34px; color:#050a16; }

        .identity-dash { display:none; }
        .identity-dash.show { display:block; animation: authFade 0.4s ease; }
        .id-stat {
            border-radius: 16px; padding: 1rem 1.1rem;
            background: rgba(2,6,18,0.5);
            border: 1px solid var(--glass-border);
        }
        .id-stat .lbl { font-size: 0.62rem; letter-spacing: 0.16em; text-transform:uppercase; color:#64748b; font-family:'JetBrains Mono', monospace; }
        .id-stat .val { font-size: 1.05rem; font-weight: 700; color:#e2e8f0; margin-top: 0.2rem; word-break: break-word; }

        .clearance-bar { height: 7px; border-radius: 7px; background: rgba(148,163,184,0.14); overflow:hidden; margin-top: 0.5rem; }
        .clearance-bar > div { height:100%; border-radius:7px; background: linear-gradient(90deg, var(--neon-primary), var(--neon-tertiary)); width:0%; transition: width 1s cubic-bezier(0.16,1,0.3,1); box-shadow: 0 0 12px var(--neon-primary); }

        @media (prefers-reduced-motion: reduce) {
            .auth-overlay, .auth-modal, .auth-orb, .auth-modal::after,
            .scan-ring, .scan-ring i, .gpicker.show, .identity-dash.show { animation: none !important; }
        }

        /* ============================================================
           ✦ LIQUID GLASS 3.0 — Sistema de Cristal Líquido tipo iOS ✦
           Reescritura integral del lenguaje de vidrio: brillo especular
           dinámico, refracción de bordes, luz que sigue al cursor,
           profundidad multicapa y reflejos vivos. Aplicado a TODA la UI.
           ============================================================ */
        :root {
            --lq-tint: rgba(8, 14, 32, 0.55);
            --lq-tint-strong: rgba(6, 11, 26, 0.72);
            --lq-stroke: rgba(255, 255, 255, 0.08);
            --lq-stroke-bright: rgba(255, 255, 255, 0.12);
            --lq-spec: rgba(255, 255, 255, 0.22);
            --lq-blur: 26px;
            --lq-radius: 24px;
            --ease-glass: cubic-bezier(0.16, 1, 0.3, 1);
            --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.001ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.08s !important;
                scroll-behavior: auto !important;
            }
        }

        /* —— Núcleo reutilizable de cristal líquido —— */
        .lq {
            --mx: 50%; --my: 0%;
            position: relative;
            isolation: isolate;
            border-radius: var(--lq-radius);
            background:
                radial-gradient(220px 180px at var(--mx) var(--my), rgba(255,255,255,0.14), transparent 60%),
                linear-gradient(150deg, rgba(255,255,255,0.07), rgba(255,255,255,0.015) 46%, rgba(255,255,255,0.04)),
                var(--lq-tint);
            backdrop-filter: blur(var(--lq-blur)) saturate(200%) brightness(1.06);
            -webkit-backdrop-filter: blur(var(--lq-blur)) saturate(200%) brightness(1.06);
            border: 1px solid var(--lq-stroke);
            box-shadow:
                0 18px 50px -12px rgba(0,0,0,0.7),
                0 2px 8px rgba(0,0,0,0.35),
                inset 0 1px 1px rgba(255,255,255,0.10),
                inset 0 0 0 1px rgba(255,255,255,0.03),
                inset 0 -18px 36px -28px rgba(0,0,0,0.8);
            transition: transform 0.5s var(--ease-glass), box-shadow 0.5s var(--ease-glass), border-color 0.4s ease;
            overflow: hidden;
        }
        /* Borde superior brillante (filo de vidrio pulido) — suavizado */
        .lq::before {
            content: "";
            position: absolute; inset: 0;
            border-radius: inherit;
            padding: 1px;
            background: linear-gradient(140deg, var(--lq-stroke-bright), transparent 30%, transparent 70%, rgba(255,255,255,0.05));
            -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
            mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
            -webkit-mask-composite: xor; mask-composite: exclude;
            pointer-events: none; z-index: 3;
            opacity: 0.5;
        }
        /* Reflejo especular que se mueve con el puntero */
        .lq::after {
            content: "";
            position: absolute;
            inset: -40%;
            background: radial-gradient(120px 90px at var(--mx) var(--my), rgba(255,255,255,0.18), transparent 70%);
            mix-blend-mode: screen;
            opacity: 0.0;
            transition: opacity 0.5s ease;
            pointer-events: none; z-index: 2;
        }
        .lq:hover::after { opacity: 1; }
        .lq > * { position: relative; z-index: 4; }
        .lq:hover {
            border-color: var(--lq-stroke);
            box-shadow:
                0 30px 70px -14px rgba(0,0,0,0.8),
                0 0 40px -12px var(--glass-border-glow),
                inset 0 1px 2px rgba(255,255,255,0.12),
                inset 0 -18px 36px -28px rgba(0,0,0,0.8);
        }

        /* —— Capa de refracción real opcional (showcase) —— */
        .lq-refract { backdrop-filter: blur(var(--lq-blur)) saturate(200%) url(#liquidRefract); -webkit-backdrop-filter: blur(var(--lq-blur)) saturate(200%); }

        /* —— Upgrade GLOBAL de los paneles existentes a Liquid Glass 3.0 —— */
        .glass-panel {
            background:
                radial-gradient(600px 280px at var(--mx, 30%) var(--my, -5%), rgba(255,255,255,0.05), transparent 55%),
                linear-gradient(160deg, rgba(255,255,255,0.04), rgba(255,255,255,0.01) 40%),
                var(--lq-tint-strong) !important;
            backdrop-filter: blur(32px) saturate(190%) brightness(1.04) !important;
            -webkit-backdrop-filter: blur(32px) saturate(190%) brightness(1.04) !important;
            border: 1px solid var(--lq-stroke) !important;
            box-shadow:
                0 32px 80px -20px rgba(0,0,0,0.85),
                0 4px 14px rgba(0,0,0,0.4),
                inset 0 1px 1px rgba(255,255,255,0.08),
                inset 0 -30px 60px -50px rgba(0,0,0,0.9) !important;
        }
        .glass-panel::before {
            background:
                linear-gradient(180deg, rgba(255,255,255,0.05), transparent 24%),
                radial-gradient(140% 70% at 10% -12%, rgba(255,255,255,0.04), transparent 46%) !important;
            opacity: 1 !important;
            z-index: 0;
        }
        .glass-panel:hover {
            transform: translateY(-4px);
            box-shadow:
                0 44px 100px -24px rgba(0,0,0,0.9),
                0 0 50px -16px var(--glass-border-glow),
                inset 0 1px 2px rgba(255,255,255,0.12),
                inset 0 -30px 60px -50px rgba(0,0,0,0.9) !important;
        }

        /* La capa .liquid-glass hereda más vida y brillo de cursor */
        .liquid-glass {
            backdrop-filter: blur(24px) saturate(210%) brightness(1.05);
            -webkit-backdrop-filter: blur(24px) saturate(210%) brightness(1.05);
        }
        .liquid-chip {
            border-radius: 999px;
            transition: transform 0.3s var(--ease-spring), box-shadow 0.3s ease, background 0.3s ease;
        }
        .liquid-chip:hover { transform: translateY(-1px); box-shadow: inset 0 1px 1px rgba(255,255,255,0.3), 0 6px 18px -8px var(--glass-border-glow); }

        /* —— Campos de formulario con vidrio líquido —— */
        select, textarea, input[type="text"], input[type="email"], input[type="password"], input[type="url"], .lq-field {
            background:
                linear-gradient(160deg, rgba(255,255,255,0.05), rgba(255,255,255,0.01)),
                rgba(3, 7, 18, 0.55) !important;
            backdrop-filter: blur(14px) saturate(160%);
            -webkit-backdrop-filter: blur(14px) saturate(160%);
            border: 1px solid rgba(255,255,255,0.10) !important;
            box-shadow: inset 0 1px 1px rgba(255,255,255,0.10), inset 0 -2px 6px rgba(0,0,0,0.45);
            transition: border-color 0.3s ease, box-shadow 0.3s ease, background 0.3s ease;
        }
        select:focus, textarea:focus, input:focus, .lq-field:focus {
            outline: none;
            border-color: var(--neon-primary) !important;
            box-shadow: inset 0 1px 1px rgba(255,255,255,0.14), 0 0 0 3px color-mix(in srgb, var(--neon-primary) 22%, transparent), 0 0 24px -6px var(--neon-primary);
        }
        select option { background: #060b1a; color: #e2e8f0; }

        /* —— Botones de vidrio líquido reutilizables —— */
        .lq-btn {
            position: relative; overflow: hidden;
            border-radius: 14px;
            background: linear-gradient(160deg, rgba(255,255,255,0.10), rgba(255,255,255,0.02));
            backdrop-filter: blur(12px) saturate(170%);
            -webkit-backdrop-filter: blur(12px) saturate(170%);
            border: 1px solid rgba(255,255,255,0.12);
            box-shadow: inset 0 1px 1px rgba(255,255,255,0.2), 0 8px 20px -10px rgba(0,0,0,0.6);
            transition: transform 0.25s var(--ease-spring), box-shadow 0.3s ease, border-color 0.3s ease;
        }
        .lq-btn:hover { transform: translateY(-2px); border-color: rgba(255,255,255,0.24); box-shadow: inset 0 1px 2px rgba(255,255,255,0.3), 0 14px 30px -12px rgba(0,0,0,0.7); }
        .lq-btn:active { transform: translateY(0) scale(0.97); }
        /* Destello al pulsar (ripple-like sheen) */
        .lq-btn::after {
            content: ""; position: absolute; top: 0; left: -120%; width: 60%; height: 100%;
            background: linear-gradient(110deg, transparent, rgba(255,255,255,0.35), transparent);
            transform: skewX(-18deg); transition: left 0.6s var(--ease-glass); pointer-events: none;
        }
        .lq-btn:hover::after { left: 130%; }

        /* —— Reflejo deslizante genérico aplicable a botones del HUD existentes —— */
        .cyber-header button, .project-menu-card, .auth-modal, .auth-submit, .google-btn,
        #invenio-toast, .chat-bubble-ai, .chat-bubble-user, .id-stat, .profile-pill {
            position: relative;
            overflow: hidden;
        }
        .cyber-header button::after {
            content: ""; position: absolute; top: 0; left: -130%; width: 55%; height: 100%;
            background: linear-gradient(110deg, transparent, rgba(255,255,255,0.22), transparent);
            transform: skewX(-18deg); transition: left 0.7s var(--ease-glass); pointer-events: none; z-index: 1;
        }
        .cyber-header button:hover::after { left: 140%; }

        /* —— Burbujas de chat de la IA con vidrio líquido —— */
        .chat-bubble-ai {
            background:
                radial-gradient(180px 120px at var(--mx, 20%) var(--my, 0%), rgba(0,243,255,0.10), transparent 60%),
                linear-gradient(160deg, rgba(255,255,255,0.05), rgba(255,255,255,0.01)),
                rgba(4, 9, 22, 0.78) !important;
            backdrop-filter: blur(18px) saturate(180%);
            -webkit-backdrop-filter: blur(18px) saturate(180%);
            border: 1px solid rgba(0,243,255,0.18) !important;
            box-shadow: 0 12px 30px -10px rgba(0,0,0,0.55), inset 0 1px 1px rgba(255,255,255,0.12) !important;
        }
        .chat-bubble-user {
            background: linear-gradient(160deg, rgba(124,58,237,0.14), rgba(30,41,59,0.5)) !important;
            backdrop-filter: blur(14px) saturate(160%);
            -webkit-backdrop-filter: blur(14px) saturate(160%);
            border: 1px solid rgba(255,255,255,0.12) !important;
            box-shadow: 0 10px 24px -10px rgba(0,0,0,0.5), inset 0 1px 1px rgba(255,255,255,0.16) !important;
        }

        /* —— Dropdown de proyectos: filo de vidrio sobre el sólido militar —— */
        .projects-dropdown { backdrop-filter: blur(18px) saturate(140%); -webkit-backdrop-filter: blur(18px) saturate(140%); }

        /* —— Modal de acceso con cristal líquido —— */
        .auth-modal {
            backdrop-filter: blur(40px) saturate(200%) brightness(1.05) !important;
            -webkit-backdrop-filter: blur(40px) saturate(200%) brightness(1.05) !important;
        }

        /* —— Tiles de identidad —— */
        .id-stat {
            background: linear-gradient(160deg, rgba(255,255,255,0.05), rgba(255,255,255,0.012)) !important;
            backdrop-filter: blur(12px) saturate(160%);
            -webkit-backdrop-filter: blur(12px) saturate(160%);
            transition: transform 0.3s var(--ease-spring), box-shadow 0.3s ease;
        }
        .id-stat:hover { transform: translateY(-2px); box-shadow: 0 10px 24px -12px rgba(0,0,0,0.6), inset 0 1px 1px rgba(255,255,255,0.2); }

        /* Foco accesible global */
        button:focus-visible, a:focus-visible, [tabindex]:focus-visible {
            outline: 2px solid var(--neon-primary);
            outline-offset: 2px;
            border-radius: 8px;
        }

        /* ============================================================
           ✦ MICROSCOPIO VIVO — Especies del Petri (FIX visibilidad) ✦
           Estas clases NO existían: por eso la placa salía vacía.
           Cada organismo es una micro-ilustración CSS animada.
           ============================================================ */
        .microbe {
            position: absolute;
            width: 0; height: 0;
            will-change: transform, left, top;
            transition: transform 0.18s var(--ease-spring), filter 0.3s;
            cursor: crosshair;
            z-index: 5;
        }
        .microbe:hover { z-index: 30; }

        /* BACILO — bastón curvado fosforescente con flagelo */
        .bacilo-ent {
            position: absolute; transform: translate(-50%, -50%);
            width: 26px; height: 11px; border-radius: 999px;
            background: radial-gradient(circle at 32% 30%, #d1fae5, currentColor 55%, color-mix(in srgb, currentColor 60%, #000) 100%);
            box-shadow: 0 0 12px 2px currentColor, inset 0 1px 2px rgba(255,255,255,0.5), inset 0 -2px 4px rgba(0,0,0,0.4);
            animation: bacWiggle 2.4s ease-in-out infinite;
        }
        .bacilo-ent::after { /* flagelo */
            content: ""; position: absolute; right: -14px; top: 50%; width: 14px; height: 2px;
            background: linear-gradient(90deg, currentColor, transparent);
            transform-origin: left center; animation: flagella 0.5s linear infinite; border-radius: 2px;
        }
        @keyframes bacWiggle { 0%,100% { transform: translate(-50%,-50%) rotate(-8deg); } 50% { transform: translate(-50%,-50%) rotate(8deg); } }
        @keyframes flagella { 0%,100% { transform: rotate(-25deg) scaleX(1); } 50% { transform: rotate(25deg) scaleX(0.7); } }

        /* COCO — esfera perlada con membrana */
        .coco-ent {
            position: absolute; transform: translate(-50%, -50%);
            width: 16px; height: 16px; border-radius: 50%;
            background: radial-gradient(circle at 32% 28%, #ffffff, currentColor 50%, color-mix(in srgb, currentColor 55%, #000) 100%);
            box-shadow: 0 0 14px 2px currentColor, inset -2px -3px 6px rgba(0,0,0,0.45), inset 2px 2px 5px rgba(255,255,255,0.55);
            animation: cocoPulse 2.8s ease-in-out infinite;
        }
        @keyframes cocoPulse { 0%,100% { transform: translate(-50%,-50%) scale(1); } 50% { transform: translate(-50%,-50%) scale(1.12); } }

        /* AMEBA — blob ameboide que muta su contorno y emite seudópodos */
        .ameba-ent {
            position: absolute; transform: translate(-50%, -50%);
            width: 34px; height: 34px;
            background: radial-gradient(circle at 38% 34%, color-mix(in srgb, currentColor 35%, #fff7d6), currentColor 70%, color-mix(in srgb, currentColor 50%, #000));
            border: 1px solid color-mix(in srgb, currentColor 70%, #fff);
            box-shadow: 0 0 18px 1px currentColor, inset 0 0 12px rgba(0,0,0,0.35);
            border-radius: 42% 58% 60% 40% / 45% 42% 58% 55%;
            animation: amebaMorph 4.5s ease-in-out infinite;
            opacity: 0.92;
        }
        .ameba-ent::before { /* núcleo */
            content: ""; position: absolute; top: 38%; left: 40%; width: 9px; height: 9px; border-radius: 50%;
            background: color-mix(in srgb, currentColor 80%, #000); box-shadow: 0 0 6px rgba(0,0,0,0.6);
        }
        @keyframes amebaMorph {
            0%,100% { border-radius: 42% 58% 60% 40% / 45% 42% 58% 55%; transform: translate(-50%,-50%) rotate(0deg); }
            33% { border-radius: 60% 40% 42% 58% / 58% 55% 45% 42%; }
            66% { border-radius: 48% 52% 56% 44% / 40% 60% 40% 60%; transform: translate(-50%,-50%) rotate(8deg); }
        }

        /* PARAMECIO — zapatilla ciliada giratoria */
        .paramecio-ent {
            position: absolute; transform: translate(-50%, -50%) rotate(0deg);
            width: 32px; height: 16px;
            background: radial-gradient(ellipse at 35% 35%, #f3e8ff, currentColor 60%, color-mix(in srgb, currentColor 55%, #000));
            border-radius: 60% 40% 55% 45% / 60% 55% 45% 40%;
            box-shadow: 0 0 14px 1px currentColor, inset 0 1px 3px rgba(255,255,255,0.4), inset 0 -2px 4px rgba(0,0,0,0.4);
            animation: paramSwim 3s ease-in-out infinite;
        }
        .paramecio-ent::before { /* cilios */
            content: ""; position: absolute; inset: -3px; border-radius: inherit;
            background:
                repeating-conic-gradient(from 0deg, currentColor 0deg 3deg, transparent 3deg 9deg);
            -webkit-mask: radial-gradient(transparent 60%, #000 62%);
            mask: radial-gradient(transparent 60%, #000 62%);
            opacity: 0.55; animation: ciliaBeat 0.6s linear infinite;
        }
        @keyframes paramSwim { 0%,100% { transform: translate(-50%,-50%) rotate(-10deg); } 50% { transform: translate(-50%,-50%) rotate(10deg); } }
        @keyframes ciliaBeat { to { transform: rotate(9deg); } }

        /* VIRUS — bacteriófago icosaédrico con espículas */
        .virus-ent {
            position: absolute; transform: translate(-50%, -50%);
            width: 16px; height: 16px; border-radius: 50%;
            background: radial-gradient(circle at 35% 30%, #fff, currentColor 55%, color-mix(in srgb, currentColor 50%, #000));
            box-shadow:
                0 0 10px 2px currentColor,
                0 -10px 0 -7px currentColor, 0 10px 0 -7px currentColor,
                -10px 0 0 -7px currentColor, 10px 0 0 -7px currentColor,
                7px 7px 0 -7px currentColor, -7px 7px 0 -7px currentColor,
                7px -7px 0 -7px currentColor, -7px -7px 0 -7px currentColor,
                inset -1px -2px 4px rgba(0,0,0,0.5);
            animation: virusSpin 3.5s linear infinite, virusThreat 1.2s ease-in-out infinite;
        }
        @keyframes virusSpin { to { transform: translate(-50%,-50%) rotate(360deg); } }
        @keyframes virusThreat { 0%,100% { filter: brightness(1); } 50% { filter: brightness(1.5); } }

        /* Nutriente flotante que las células consumen */
        .nutrient {
            position: absolute; width: 5px; height: 5px; border-radius: 50%;
            background: radial-gradient(circle at 35% 35%, #ffffff, #34d399 70%, transparent);
            box-shadow: 0 0 6px #34d399; opacity: 0.7; z-index: 3;
            animation: nutrientFloat 3s ease-in-out infinite;
        }
        @keyframes nutrientFloat { 0%,100% { transform: translateY(0); opacity: 0.5; } 50% { transform: translateY(-4px); opacity: 0.9; } }

        /* Onda de esterilización UV */
        .uv-sweep {
            position: absolute; inset: 0; z-index: 20; pointer-events: none;
            background: linear-gradient(90deg, transparent, rgba(168,85,247,0.55), transparent);
            transform: translateX(-100%);
            animation: uvWipe 0.9s var(--ease-glass) forwards;
        }
        @keyframes uvWipe { to { transform: translateX(100%); } }

        /* Halo de fagocitosis / división */
        .bio-burst {
            position: absolute; width: 10px; height: 10px; border-radius: 50%;
            border: 2px solid currentColor; transform: translate(-50%,-50%); z-index: 25; pointer-events: none;
            animation: bioBurst 0.6s ease-out forwards;
        }
        @keyframes bioBurst { from { opacity: 0.9; width: 6px; height: 6px; } to { opacity: 0; width: 60px; height: 60px; } }

        /* HUD del microscopio */
        .scope-hud {
            position: absolute; top: 8px; left: 8px; right: 8px; z-index: 15;
            display: flex; justify-content: space-between; gap: 6px;
            font-family: 'JetBrains Mono', monospace; font-size: 9px; letter-spacing: 0.04em;
            color: rgba(0,243,255,0.85); pointer-events: none; text-shadow: 0 0 6px rgba(0,0,0,0.9);
        }
        .scope-hud .hud-chip { background: rgba(0,0,0,0.45); border: 1px solid rgba(0,243,255,0.2); padding: 2px 7px; border-radius: 6px; backdrop-filter: blur(4px); }

        /* ============================================================
           ✦ Efecto de tipeo (streaming) de la IA + indicador vivo ✦
           ============================================================ */
        .stream-caret::after {
            content: "▍"; color: var(--neon-primary); animation: caretBlink 0.9s steps(1) infinite; margin-left: 1px;
        }
        @keyframes caretBlink { 50% { opacity: 0; } }

        .think-dots { display: inline-flex; gap: 4px; align-items: center; }
        .think-dots span { width: 5px; height: 5px; border-radius: 50%; background: var(--neon-primary); animation: thinkBounce 1.2s infinite ease-in-out; }
        .think-dots span:nth-child(2) { animation-delay: 0.15s; }
        .think-dots span:nth-child(3) { animation-delay: 0.3s; }
        @keyframes thinkBounce { 0%,80%,100% { transform: scale(0.5); opacity: 0.4; } 40% { transform: scale(1); opacity: 1; } }

        /* Estado del proveedor IA (online/offline) */
        .ai-status-pill { display: inline-flex; align-items: center; gap: 5px; font-size: 9px; padding: 2px 8px; border-radius: 999px; font-family: 'JetBrains Mono', monospace; letter-spacing: 0.05em; transition: all 0.3s ease; }
        .ai-status-pill .dot { width: 6px; height: 6px; border-radius: 50%; }
        .ai-online { background: rgba(16,185,129,0.12); border: 1px solid rgba(16,185,129,0.35); color: #34d399; }
        .ai-online .dot { background: #34d399; box-shadow: 0 0 8px #34d399; animation: cocoPulse 1.6s infinite; }
        .ai-offline { background: rgba(251,191,36,0.10); border: 1px solid rgba(251,191,36,0.3); color: #fbbf24; }
        .ai-offline .dot { background: #fbbf24; }
        .ai-thinking { background: rgba(0,243,255,0.10); border: 1px solid rgba(0,243,255,0.3); color: #22d3ee; }
        .ai-thinking .dot { background: #22d3ee; animation: cocoPulse 0.8s infinite; }

        /* Botones de acción rápida del chat (prompts sugeridos) */
        .quick-chip {
            font-size: 11px; padding: 6px 12px; border-radius: 999px; cursor: pointer;
            background: linear-gradient(160deg, rgba(255,255,255,0.06), rgba(255,255,255,0.015));
            border: 1px solid rgba(255,255,255,0.12); color: #cbd5e1;
            transition: all 0.25s var(--ease-spring); white-space: nowrap;
        }
        .quick-chip:hover { transform: translateY(-2px); border-color: var(--neon-primary); color: #fff; box-shadow: 0 8px 18px -8px var(--glass-border-glow); }

        /* Botón copiar / regenerar en mensajes IA */
        .msg-tool { opacity: 0; transition: opacity 0.25s ease; }
        .chat-bubble-ai:hover .msg-tool, .group:hover .msg-tool { opacity: 1; }
        .msg-tool button { padding: 3px 7px; font-size: 10px; border-radius: 7px; color: #94a3b8; border: 1px solid transparent; transition: all 0.2s ease; }
        .msg-tool button:hover { color: #fff; background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.12); }

        /* Toast mejorado */
        #invenio-toast { backdrop-filter: blur(18px) saturate(180%) !important; }

        /* Microinteracción: paneles que reaccionan al scroll-in */
        .reveal-on-scroll { opacity: 0; transform: translateY(28px); transition: opacity 0.8s var(--ease-glass), transform 0.8s var(--ease-glass); }
        .reveal-on-scroll.in-view { opacity: 1; transform: translateY(0); }

        /* Botones primarios de inyección: brillo líquido extra */
        #bio-section button { position: relative; overflow: hidden; transition: transform 0.2s var(--ease-spring), box-shadow 0.3s ease, background 0.3s ease; }
        #bio-section button:hover { transform: translateY(-2px); }
        #bio-section button:active { transform: scale(0.95); }

        /* Tarjetas de proyecto del dropdown: foco líquido */
        .project-menu-card::after {
            content: ""; position: absolute; top: 0; left: -130%; width: 50%; height: 100%;
            background: linear-gradient(110deg, transparent, rgba(255,255,255,0.14), transparent);
            transform: skewX(-18deg); transition: left 0.7s var(--ease-glass); pointer-events: none;
        }
        .project-menu-card:hover::after { left: 150%; }

        /* Mejora del scrollbar a cristal */
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(180deg, rgba(255,255,255,0.22), rgba(255,255,255,0.08)) !important;
            border-radius: 99px !important;
        }

        /* Glow sutil en títulos con gradiente al hover de sección */
        section h2 { transition: filter 0.4s ease; }
        section:hover h2 { filter: drop-shadow(0 0 18px var(--glass-border-glow)); }


        /* —— Grano de película + viñeta cinematográfica —— */
        .film-grain {
            position: fixed; inset: 0; z-index: 9998; pointer-events: none; opacity: 0.05; mix-blend-mode: overlay;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='3'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
            animation: grainShift 0.6s steps(2) infinite;
        }
        @keyframes grainShift { 0%{transform:translate(0,0)} 50%{transform:translate(-4px,3px)} 100%{transform:translate(3px,-2px)} }
        body::after {
            content: ""; position: fixed; inset: 0; z-index: 9997; pointer-events: none;
            background: radial-gradient(130% 120% at 50% 40%, transparent 55%, rgba(0,0,0,0.55) 100%);
        }
        @media (prefers-reduced-motion: reduce) { .film-grain { animation: none; } }

        /* —— Botones de inyección: borde de cristal líquido al hover —— */
        #bio-section button:hover { box-shadow: inset 0 1px 1px rgba(255,255,255,0.25), 0 10px 24px -10px rgba(0,0,0,0.6); }

        /* —— Refinamiento de prose para tablas IA (forense/glosario) —— */
        .prose table { width: 100%; border-collapse: collapse; margin: 0.5rem 0 1rem; font-size: 0.78rem; }
        .prose th, .prose td { border: 1px solid rgba(255,255,255,0.08); padding: 6px 10px; text-align: left; }
        .prose th { background: rgba(255,255,255,0.05); color: var(--neon-primary); }
        .prose blockquote { border-left: 3px solid var(--neon-primary); padding-left: 0.9rem; color: #94a3b8; font-style: italic; margin: 0.6rem 0; }
        .prose input[type="checkbox"] { accent-color: var(--neon-primary); margin-right: 6px; }
        .prose a { color: var(--neon-primary); text-decoration: underline; text-underline-offset: 2px; }

        /* —— El microscopio respira (glow del borde) —— */
        #integratedPetriDish { background: radial-gradient(circle at 50% 45%, rgba(0,40,60,0.25), #000 75%); }

    </style>
<style>
/* ╔══════════════════════════════════════════════════════════════════╗
   ║  NX-ENHANCE 2026 · Glass refinado · color · decoración · UI/UX    ║
   ╚══════════════════════════════════════════════════════════════════╝ */
:root{
  /* Glass más profundo, con brillo especular y borde vivo */
  --glass-bg: rgba(6,10,24,0.42);
  --glass-backdrop: blur(46px) saturate(190%) contrast(112%) brightness(1.04);
  --glass-shadow:
      0 24px 60px -12px rgba(0,0,0,0.72),
      0 2px 10px rgba(0,0,0,0.45),
      inset 0 1px 1.5px rgba(255,255,255,0.22),
      inset 0 -1px 2px rgba(0,0,0,0.35);
  /* Acentos nuevos para más color */
  --nx-ice:#7df9ff; --nx-violet:#a855f7; --nx-pink:#ff4fa3;
  --nx-lime:#a3e635; --nx-amber:#fbbf24; --nx-sky:#38bdf8;
}

/* ── Fondo aurora animado (detrás de todo, no molesta a la lectura) ── */
.nx-aurora{
  position:fixed; inset:-25% -25% auto -25%; height:150%; z-index:-1;
  pointer-events:none; opacity:.42; mix-blend-mode:screen; filter:blur(42px) saturate(135%);
  background:
    radial-gradient(38vw 38vw at 16% 20%, color-mix(in oklab, var(--neon-primary) 75%, transparent), transparent 60%),
    radial-gradient(44vw 44vw at 84% 16%, color-mix(in oklab, var(--neon-secondary) 75%, transparent), transparent 62%),
    radial-gradient(46vw 40vw at 60% 94%, color-mix(in oklab, var(--neon-tertiary) 70%, transparent), transparent 60%);
  animation: nxAuroraDrift 38s ease-in-out infinite alternate;
}
@keyframes nxAuroraDrift{
  0%{transform:translate3d(0,0,0) scale(1)}
  50%{transform:translate3d(2%,-2.5%,0) scale(1.09)}
  100%{transform:translate3d(-2.5%,2%,0) scale(1.04)}
}
/* Haz de escaneo lento y sutil */
.nx-scan{
  position:fixed; left:0; right:0; top:0; height:150px; z-index:-1; pointer-events:none;
  opacity:.30; mix-blend-mode:screen; filter:blur(7px);
  background:linear-gradient(to bottom, transparent, var(--nx-ice), transparent);
  animation:nxScan 11s linear infinite;
}
@keyframes nxScan{0%{transform:translateY(-180px)}100%{transform:translateY(108vh)}}
@media (prefers-reduced-motion: reduce){ .nx-aurora,.nx-scan{animation:none} }

/* ── Dock de control flotante ── */
.nx-dock{ position:fixed; right:16px; top:50%; transform:translateY(-50%); z-index:60; display:flex; flex-direction:column; gap:12px; }
.nx-dock-btn{
  width:52px; height:52px; border-radius:16px; display:grid; place-items:center; cursor:pointer; color:#dbeafe;
  border:1px solid var(--glass-border); background:var(--glass-bg);
  backdrop-filter:var(--glass-backdrop); -webkit-backdrop-filter:var(--glass-backdrop); box-shadow:var(--glass-shadow);
  transition:transform .25s cubic-bezier(.16,1,.3,1), border-color .25s, color .25s, box-shadow .25s; position:relative;
}
.nx-dock-btn:hover{ transform:translateX(-4px) scale(1.06); color:#fff; border-color:var(--neon-primary); box-shadow:0 18px 40px rgba(0,0,0,.6), 0 0 26px -4px var(--neon-primary); }
.nx-dock-btn:active{ transform:translateX(-2px) scale(.98); }
.nx-dock-btn i{ width:22px; height:22px; }
.nx-dock-btn::after{
  content:attr(data-tip); position:absolute; right:118%; top:50%; transform:translateY(-50%) translateX(6px);
  white-space:nowrap; font-size:.72rem; font-family:'JetBrains Mono',monospace; letter-spacing:.03em;
  background:#04060f; color:#cbd5e1; padding:6px 10px; border-radius:9px; border:1px solid rgba(255,255,255,.08);
  opacity:0; pointer-events:none; transition:opacity .2s, transform .2s; box-shadow:0 8px 20px rgba(0,0,0,.5);
}
.nx-dock-btn:hover::after{ opacity:1; transform:translateY(-50%) translateX(0); }
.nx-dock-dot{ position:absolute; top:-3px; right:-3px; width:12px; height:12px; border-radius:50%; border:2px solid #04060f; background:#f59e0b; box-shadow:0 0 8px #f59e0b; }
.nx-dock-dot.ok{ background:#10b981; box-shadow:0 0 8px #10b981; }
@media (max-width:768px){
  .nx-dock{ right:50%; top:auto; bottom:14px; transform:translateX(50%); flex-direction:row; }
  .nx-dock-btn::after{ right:50%; top:auto; bottom:118%; transform:translateX(50%) translateY(6px); }
  .nx-dock-btn:hover::after{ transform:translateX(50%) translateY(0); }
}

/* ── Modales NX ── */
.nx-modal{ position:fixed; inset:0; z-index:9998; display:none; align-items:center; justify-content:center; padding:18px;
  background:radial-gradient(80% 80% at 50% 28%, rgba(2,4,12,.78), rgba(2,4,12,.93)); backdrop-filter:blur(8px); -webkit-backdrop-filter:blur(8px); }
.nx-modal.show{ display:flex; animation:nxFade .25s ease; }
@keyframes nxFade{ from{opacity:0} to{opacity:1} }
.nx-card{ width:100%; max-width:560px; max-height:88vh; overflow:auto; border-radius:22px; padding:22px 22px 20px; position:relative;
  background:linear-gradient(180deg, rgba(11,15,30,.97), rgba(6,9,20,.97)); border:1px solid rgba(255,255,255,.10); border-top:2px solid var(--neon-primary);
  box-shadow:0 40px 90px -10px rgba(0,0,0,.95), 0 0 56px -12px var(--neon-primary); animation:nxRise .35s cubic-bezier(.16,1,.3,1); }
.nx-card.wide{ max-width:900px; }
@keyframes nxRise{ from{opacity:0; transform:translateY(18px) scale(.98)} to{opacity:1; transform:none} }
.nx-head{ display:flex; align-items:center; justify-content:space-between; margin-bottom:6px; }
.nx-title{ display:flex; align-items:center; gap:9px; font-size:1.05rem; font-weight:800; color:#f8fafc; letter-spacing:.01em; }
.nx-title i{ width:20px; height:20px; color:var(--neon-primary); }
.nx-close{ width:34px; height:34px; border-radius:10px; display:grid; place-items:center; cursor:pointer; color:#94a3b8; background:rgba(255,255,255,.04); border:1px solid rgba(255,255,255,.08); transition:.2s; }
.nx-close:hover{ color:#fff; background:rgba(244,63,94,.18); border-color:rgba(244,63,94,.4); }
.nx-close i{ width:18px; height:18px; }
.nx-note{ font-size:.78rem; line-height:1.5; color:#94a3b8; margin:4px 0 14px; }
.nx-note b{ color:#cbd5e1; font-weight:700; }
.nx-label{ font-size:.68rem; text-transform:uppercase; letter-spacing:.09em; color:#7891b3; font-family:'JetBrains Mono',monospace; margin:14px 0 7px; display:flex; align-items:center; gap:8px; }
.nx-link{ color:var(--neon-primary); text-decoration:none; font-size:.66rem; text-transform:none; letter-spacing:0; opacity:.9; }
.nx-link:hover{ text-decoration:underline; opacity:1; }
.nx-field{ display:flex; align-items:center; gap:10px; background:rgba(2,6,18,.7); border:1px solid rgba(255,255,255,.09); border-radius:13px; padding:0 12px; transition:border-color .25s, box-shadow .25s; }
.nx-field:focus-within{ border-color:var(--neon-primary); box-shadow:0 0 0 3px color-mix(in oklab, var(--neon-primary) 22%, transparent); }
.nx-field > i{ width:17px; height:17px; color:#64748b; flex:0 0 auto; }
.nx-input{ flex:1; background:transparent; border:none; outline:none; color:#e2e8f0; font-size:.86rem; padding:12px 0; font-family:'JetBrains Mono',monospace; width:100%; }
.nx-input::placeholder{ color:#475569; }
select.nx-input.nx-select{ padding:12px; border:1px solid rgba(255,255,255,.09); border-radius:13px; background:rgba(2,6,18,.7); cursor:pointer; font-family:'Outfit',sans-serif; }
.nx-eye{ background:none; border:none; cursor:pointer; color:#64748b; display:grid; place-items:center; padding:4px; }
.nx-eye:hover{ color:#cbd5e1; }
.nx-eye i{ width:17px; height:17px; }
.nx-seg{ display:flex; gap:6px; background:rgba(2,6,18,.6); border:1px solid rgba(255,255,255,.07); border-radius:13px; padding:5px; }
.nx-seg button{ flex:1; padding:9px 8px; border-radius:9px; border:none; cursor:pointer; background:transparent; color:#94a3b8; font-size:.74rem; font-weight:700; transition:.2s; font-family:'Outfit',sans-serif; }
.nx-seg button:hover{ color:#e2e8f0; }
.nx-seg button.on{ background:linear-gradient(135deg, color-mix(in oklab,var(--neon-primary) 28%, transparent), color-mix(in oklab,var(--neon-secondary) 28%, transparent)); color:#fff; box-shadow:inset 0 0 0 1px color-mix(in oklab,var(--neon-primary) 45%, transparent); }
.nx-acc{ margin:14px 0 4px; border:1px solid rgba(255,255,255,.07); border-radius:13px; padding:0 14px; background:rgba(255,255,255,.02); }
.nx-acc summary{ cursor:pointer; padding:13px 0; color:#cbd5e1; font-size:.82rem; font-weight:700; display:flex; align-items:center; gap:8px; list-style:none; }
.nx-acc summary::-webkit-details-marker{ display:none; }
.nx-acc summary i{ width:16px; height:16px; color:var(--neon-secondary); }
.nx-acc[open] summary{ border-bottom:1px solid rgba(255,255,255,.06); margin-bottom:10px; }
.nx-actions{ display:flex; gap:10px; flex-wrap:wrap; margin-top:18px; }
.nx-btn{ display:inline-flex; align-items:center; gap:8px; padding:11px 16px; border-radius:12px; cursor:pointer; font-size:.82rem; font-weight:700; color:#dbeafe; background:rgba(255,255,255,.05); border:1px solid rgba(255,255,255,.1); transition:.22s; font-family:'Outfit',sans-serif; }
.nx-btn:hover{ background:rgba(255,255,255,.09); border-color:var(--neon-primary); color:#fff; transform:translateY(-1px); }
.nx-btn i{ width:16px; height:16px; }
.nx-btn-primary{ background:linear-gradient(135deg, var(--neon-primary), var(--neon-secondary)); color:#04060f; border:none; box-shadow:0 10px 26px -8px var(--neon-primary); }
.nx-btn-primary:hover{ color:#04060f; filter:brightness(1.08); box-shadow:0 14px 32px -8px var(--neon-primary); }
.nx-result{ display:none; margin-top:14px; padding:11px 13px; border-radius:11px; font-size:.78rem; line-height:1.5; font-family:'JetBrains Mono',monospace; border:1px solid rgba(255,255,255,.08); background:rgba(255,255,255,.03); color:#cbd5e1; word-break:break-word; }
.nx-result.show{ display:block; animation:nxFade .25s ease; }
.nx-result.ok{ border-color:rgba(16,185,129,.4); background:rgba(16,185,129,.08); color:#a7f3d0; }
.nx-result.warn{ border-color:rgba(245,158,11,.4); background:rgba(245,158,11,.08); color:#fcd34d; }
.nx-result.err{ border-color:rgba(244,63,94,.4); background:rgba(244,63,94,.08); color:#fda4af; }

/* ── Sensores ── */
.nx-perm{ display:flex; gap:9px; flex-wrap:wrap; margin:6px 0 16px; }
.nx-grid{ display:grid; grid-template-columns:repeat(auto-fill,minmax(155px,1fr)); gap:12px; }
.nx-sensor{ border-radius:16px; padding:14px; background:rgba(255,255,255,.03); border:1px solid rgba(255,255,255,.07); position:relative; overflow:hidden; transition:border-color .25s, transform .25s; }
.nx-sensor:hover{ border-color:rgba(255,255,255,.14); transform:translateY(-2px); }
.nx-sensor::before{ content:""; position:absolute; left:0; top:0; height:100%; width:3px; background:linear-gradient(var(--neon-primary),var(--neon-secondary)); opacity:.7; }
.nx-sensor h4{ font-size:.64rem; letter-spacing:.07em; text-transform:uppercase; color:#94a3b8; font-family:'JetBrains Mono',monospace; display:flex; align-items:center; gap:6px; margin-bottom:9px; }
.nx-sensor h4 i{ width:14px; height:14px; color:var(--neon-primary); }
.nx-sensor .val{ font-size:1.12rem; font-weight:800; color:#f1f5f9; line-height:1.18; word-break:break-word; }
.nx-sensor .sub{ font-size:.68rem; color:#64748b; margin-top:3px; font-family:'JetBrains Mono',monospace; word-break:break-word; }
.nx-bar{ height:6px; border-radius:99px; background:rgba(255,255,255,.08); margin-top:10px; overflow:hidden; }
.nx-bar>span{ display:block; height:100%; width:0; border-radius:99px; background:linear-gradient(90deg,var(--neon-primary),var(--neon-secondary)); transition:width .25s ease; }

/* ── Lab Python ── */
.nx-code{ width:100%; min-height:190px; resize:vertical; border-radius:14px; padding:14px; margin-top:6px; color:#e2e8f0;
  background:#02060f; border:1px solid rgba(255,255,255,.1); outline:none; font-family:'JetBrains Mono',monospace; font-size:.82rem; line-height:1.55; tab-size:4; }
.nx-code:focus{ border-color:var(--neon-primary); box-shadow:0 0 0 3px color-mix(in oklab,var(--neon-primary) 18%, transparent); }
.nx-pystatus{ font-size:.72rem; color:#7891b3; font-family:'JetBrains Mono',monospace; align-self:center; }
.nx-pyout{ margin-top:14px; min-height:60px; max-height:300px; overflow:auto; border-radius:13px; padding:13px 14px; white-space:pre-wrap; word-break:break-word;
  background:#01040b; border:1px solid rgba(255,255,255,.08); color:#a7f3d0; font-family:'JetBrains Mono',monospace; font-size:.8rem; line-height:1.5; }

/* ════════════════════════════════════════════════════════════
   ✦ RESPONSIVE GLOBAL — Adaptación total a móvil y tablet ✦
   Garantiza que en el teléfono se vea igual de bien que en el
   ordenador: sin desbordes horizontales, menús adaptados,
   tipografías y rejillas escaladas.
   ════════════════════════════════════════════════════════════ */

/* Evita cualquier desbordamiento horizontal en toda la página */
html, body { max-width: 100vw; overflow-x: hidden; }
img, svg, video, canvas { max-width: 100%; height: auto; }
main, header, footer, section { max-width: 100%; }

/* ── TABLET y MÓVIL (≤ 1024px) ── */
@media (max-width: 1024px) {
    /* El menú de proyectos deja de tener ancho fijo gigante */
    .projects-dropdown {
        width: min(92vw, 620px) !important;
        max-width: 92vw !important;
        padding: 18px !important;
    }
}

/* ── MÓVIL (≤ 768px) ── */
@media (max-width: 768px) {
    body { padding: 12px !important; }

    /* Cabecera: apila el logo y los controles, centrados */
    .cyber-header { top: 10px; }
    .cyber-header > .glass-panel {
        flex-wrap: wrap;
        gap: 12px;
        justify-content: center !important;
        padding: 16px !important;
        border-radius: 20px;
    }

    /* Menú de proyectos a pantalla casi completa y centrado */
    .projects-dropdown {
        position: fixed !important;
        top: auto !important;
        left: 50% !important;
        right: auto !important;
        bottom: 12px !important;
        transform: translateX(-50%) translateY(20px) scale(0.98) !important;
        width: 94vw !important;
        max-width: 94vw !important;
        max-height: 70vh;
        overflow-y: auto;
    }
    .projects-trigger-container:hover .projects-dropdown,
    .projects-trigger-container.active-mobile .projects-dropdown {
        transform: translateX(-50%) translateY(0) scale(1) !important;
    }
    .projects-dropdown .grid { grid-template-columns: 1fr 1fr !important; }
    .project-menu-card[style*="span 2"] { grid-column: span 2 !important; }

    /* Tipografías del hero más compactas */
    .identity-cta { padding: 1.8rem 1rem !important; }

    /* Modales ocupan casi toda la pantalla */
    .nx-card, .auth-modal { max-width: 94vw !important; }
    .nx-card.wide { max-width: 94vw !important; }

    /* El dock flotante no tapa el contenido (ya pasa a barra inferior) */
    main { padding-bottom: 90px !important; }

    /* Reduce blur en móvil para mejor rendimiento sin perder el glass */
    .glass-panel, .liquid-glass, .lq {
        backdrop-filter: blur(20px) saturate(170%) !important;
        -webkit-backdrop-filter: blur(20px) saturate(170%) !important;
    }
}

/* ── MÓVIL PEQUEÑO (≤ 480px) ── */
@media (max-width: 480px) {
    body { padding: 8px !important; }

    .cyber-header > .glass-panel { padding: 14px !important; }

    /* Las métricas a una sola columna ancha si hace falta */
    .projects-dropdown .grid { grid-template-columns: 1fr !important; }
    .project-menu-card[style*="span 2"] { grid-column: span 1 !important; }

    /* Botones del header con texto más pequeño */
    .cyber-header button { font-size: 0.8rem !important; padding: 0.6rem 0.9rem !important; }

    /* Padding interno de paneles reducido */
    .glass-panel { border-radius: 18px; }
}

/* Mejora del scroll táctil */
@media (hover: none) and (pointer: coarse) {
    .glass-panel:hover, .liquid-glass:hover, .lq:hover { transform: none; }
}

/* ════════════════════════════════════════════════════════════
   ✦ COMPARATIVA DE DIAGNÓSTICO — PC antiguo vs Setup 2.0 ✦
   ════════════════════════════════════════════════════════════ */
.cmp-wrap { position: relative; border-radius: 22px; overflow: hidden; }
.cmp-grid { display: grid; grid-template-columns: 1.05fr 1.55fr 1.6fr; }
.cmp-head-cell {
    padding: 16px 18px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.72rem; letter-spacing: 0.08em; text-transform: uppercase; font-weight: 800;
    display: flex; align-items: center; gap: 9px;
    border-bottom: 1px solid rgba(255,255,255,0.07);
}
.cmp-head-cat { color: #64748b; }
.cmp-head-old { color: #fb7185; background: rgba(244,63,94,0.05); }
.cmp-head-new { color: #34d399; background: rgba(16,185,129,0.07); }
.cmp-cell {
    padding: 15px 18px; border-bottom: 1px solid rgba(255,255,255,0.045);
    display: flex; flex-direction: column; gap: 4px; justify-content: center;
    font-size: 0.82rem; line-height: 1.45;
}
.cmp-cat {
    flex-direction: row; align-items: center; gap: 9px;
    font-weight: 700; color: #cbd5e1; background: rgba(255,255,255,0.012);
}
.cmp-cat i { width: 16px; height: 16px; color: var(--neon-primary); flex: 0 0 auto; }
.cmp-old { color: #94a3b8; }
.cmp-old.danger { color: #fb7185; font-weight: 700; }
.cmp-new {
    color: #ecfdf5; font-weight: 600;
    background: linear-gradient(90deg, rgba(16,185,129,0.07), transparent 85%);
    border-left: 2px solid rgba(16,185,129,0.4);
}
.cmp-new.win { color: #6ee7b7; font-weight: 800; }
.cmp-badge {
    align-self: flex-start; margin-top: 3px;
    font-size: 0.6rem; font-weight: 800; letter-spacing: 0.04em;
    padding: 2px 8px; border-radius: 999px;
    background: rgba(16,185,129,0.14); color: #34d399; border: 1px solid rgba(16,185,129,0.3);
    font-family: 'JetBrains Mono', monospace;
}
.cmp-grid > .cmp-cell:nth-last-child(-n+3) { border-bottom: none; }

@media (max-width: 760px) {
    .cmp-grid { grid-template-columns: 1fr; }
    .cmp-head { display: none; }
    .cmp-cat {
        background: rgba(0,243,255,0.06);
        font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.06em;
        color: #67e8f9; border-bottom: none; padding: 11px 16px;
    }
    .cmp-old, .cmp-new { padding: 11px 16px; }
    .cmp-old::before {
        content: "💀 PC Antiguo"; display: block;
        font-size: 0.58rem; color: #fb7185; font-family: 'JetBrains Mono', monospace;
        letter-spacing: 0.06em; margin-bottom: 3px; text-transform: uppercase; font-weight: 700;
    }
    .cmp-new::before {
        content: "🚀 Nuevo Setup 2.0"; display: block;
        font-size: 0.58rem; color: #34d399; font-family: 'JetBrains Mono', monospace;
        letter-spacing: 0.06em; margin-bottom: 3px; text-transform: uppercase; font-weight: 700;
    }
    .cmp-new { border-left: none; border-top: 1px solid rgba(16,185,129,0.18); }
    .cmp-grid > .cmp-cell:nth-last-child(-n+3) { border-bottom: 1px solid rgba(255,255,255,0.045); }
}

/* ════════════════════════════════════════════════════════════
   ✦ LIMPIEZA DE BORDES — Sin líneas/filos brillantes ✦
   Mantiene el efecto glass (desenfoque + translucidez) pero
   elimina las líneas de neón animadas y los reflejos de borde.
   ════════════════════════════════════════════════════════════ */
/* Quitar las líneas de escáner animadas (las rayas de color que cruzan los paneles) */
.scanner-line { display: none !important; }

/* Quitar el filo blanco superior del cristal líquido */
.liquid-glass::after { display: none !important; }

/* Quitar el borde brillante del núcleo lq */
.lq::before { display: none !important; }

/* Aplanar el reflejo superior de los paneles de cristal */
.glass-panel::before { background: none !important; box-shadow: none !important; }

/* Atenuar la cáustica de luz para que no genere zonas brillantes marcadas */
.liquid-glass::before { opacity: 0.1 !important; }

/* Suavizar los bordes superiores de neón en menús y modales emergentes */
.projects-dropdown { border-top-width: 1px !important; border-top-color: rgba(255,255,255,0.10) !important; }
.nx-card { border-top-width: 1px !important; border-top-color: rgba(255,255,255,0.10) !important; }

</style>
</head>
<body class="p-4 md:p-8">

    <!-- Filtro SVG de refracción de cristal líquido (usado por .lq-refract) -->
    <svg width="0" height="0" style="position:absolute" aria-hidden="true">
        <filter id="liquidRefract">
            <feTurbulence type="fractalNoise" baseFrequency="0.012 0.016" numOctaves="2" seed="7" result="noise">
                <animate attributeName="baseFrequency" dur="22s" values="0.012 0.016;0.016 0.012;0.012 0.016" repeatCount="indefinite"/>
            </feTurbulence>
            <feDisplacementMap in="SourceGraphic" in2="noise" scale="18" xChannelSelector="R" yChannelSelector="G"/>
        </filter>
    </svg>

    <!-- Grano de película sutil para textura cinematográfica -->
    <div class="film-grain" aria-hidden="true"></div>

    <!-- Orbes Holográficos de Fondo -->
    <div class="bg-orb orb-cyan"></div>
    <div class="bg-orb orb-purple"></div>
    <div class="bg-orb orb-pink"></div>

    <!-- Cabecera persistente de navegación táctica -->
    <header class="cyber-header w-full mb-10 px-2">
        <div class="glass-panel py-4 px-6 md:px-10 flex items-center justify-between">
            
            <!-- Logo / Branding de Unai -->
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-400 to-purple-600 p-[2px] shadow-[0_0_15px_rgba(0,243,255,0.4)]">
                    <div class="w-full h-full rounded-[10px] bg-[#070b19] flex items-center justify-center overflow-hidden">
                        <img id="headerLogoImg" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAQAAAAEACAYAAABccqhmAACF+ElEQVR42u19d5wkVbX/99x7q7q6J+xsYAMsmV1yFDCCAQNiQkwYUDE/FfU9n+HpM/szZ59izllRQUUBUSRJZsmwCyxsTrMTu7u66t5zfn9UVXd1T8/s7M5s7uunZGemQ4V70vec8z1AZ3VWZ3VWZ3VWZ3VWZ3VWZ3VWZ3VWZ+0Nizq3YG/fAQRSCuJc2z91Lzxw9rzjjj2l5hvAK5juBQc/vXve/FlmRs9BqtC1gBUZAYNcPMIjwysqjz66YmjNyssljkOfALV5aPTRW268MSqPRGM+X2tABMLceQ4dBdBZO1buFaCoSfC9GX1B76GHHTBr0eHHFI8++oXBQQedXDzg4COC+QsQKQ8MDSNADIGDA1igRUNIYESgBIi1hobAsECTgKIqRh9cuokfXnb75vvv/s2mO+68dnjp0kdqw4Nh0/koDREGRDoPp6MAOmu7PXClmiyuX+r25p52+pPmnPGs/+w97qTnYcF+8IrdcOTDOoHEI6hFccQgQAgkUA4MBVFKCE4BTAAxQ4NYyAEAExE0EUgBXiHwjfFglAaXR2FXP4Jw2b2X91997fc233rLNQPLl61rKCYCiDpeQUcBdNb2dPN7Djhkzn7PfOa5s898wUcKRx89Z9R4QGRhwyhidkwQIyAFZRRBIBCABGACE6CgQQIIMVy6kRQIAENSQSYQtAhYmEmEScjCiPI93zeFAgJo8Mb16L/+H3/qv/KyL6+9/rrr4+Gh2njKqrM6CqCzpmDxSZHa54mnnbDw7Bd9qOdxTzm7MHsBKjZENayGIjCsRAFaNbaFQJDE6QRKf5a6UhEREHT9tQCBqFlgVX2XJe8jZhAzE4iZYAPjG93da4q1CuLlD0Qbbr7u2xv/dMn/rb/91qUdRdBRAJ01DYJv/ILZ99nPfea8F7740zNOedJxShUwGlZsyDX2GEaUUhYA57aE1GNxlYTlrTtFGlhC/s9E0rLBuOknAoMEUKmHAGHAaeu0WF0yQbcXAJUR9F9z+ZX9v/vtR1ZfddX1kgIDHUXQUQCdNZmHqnXm7tPCM8966r5vfOP3Zh35xINj9lGtbY4iYQUtRsFBRIMFEFJgSa1+XfgJnFp4aQHniNpvHU3UrCHQqhCSn5Uk7oFTDN8BJAILMAtbmAKCni6/Kyxj5N/X3v7I9y983fobrl+SfW9ymh2wsKMAOmtcqz/z0EX7HnbBe37S98xnnREpg2q5GhKsD6UUsQaD4CAQMASUCBZTgu6ntloACMwWFEDz71X6+8bGGmuxMyeB0lAiOQMBQUGIoDmGZWe1MrbY1RWYShXDl138u+W/+MH7Bu6+6+HkWjWEXeehdxRAZ7Va/YNe+vJXLLrgPT/jffZDpTwSwjlfjFIiSGJ6ZFBdItgCQNKdYHNbQkQAUe2/jybeOg1PgLdyQ3L25ckZOmbyyM4pFX2zeQirL/rVV+777tf+Jx4eDjMsouMNdBTAXvwEU3hOBL0HHzr3mP/875/OftrZz1wncYR4SHkoGScCyeREVIrop6KZ/S39OLedFIBsYcPVRVhci7eQnB8x24JX4O6uLt/efcvmZd/8ykvX/P3yKzvYwNSW7tyC3Vv4M+t30LOf96wjv/DNO9RJjzt0qDIQGisFLSXl6rh94mQjBe0YlIhj6o8n7r4kBUI5ISeourATUf2YrGURlXoX2delioXSLAIrShVQ7jwF9aCAiMCkIEqpGFaXo6EomL24e8GZz3l175y+xZtuu+UvXKu5rKqwszoewF4V75NW6sh3vu8L885/039WJbZctSBTMJLpB05tcN3KUwr2pQU8aTCQHURpRV7dImdZgeTzJrtlMjXCaVqwrkQk92GpdW/1AkQk9zUKShgKLqkzEA8ONTZGRd3dvYHc9O+19336Y0/ZePeSpaRU6rV0FEHHA9gLhN/v7ik85uOf+eOM817/6tGyDWGdD+0pCKVWXlLhT61sZmmJUoVA6b+prhwIGtRkshNhpPS9WUgwrhNADJBA0qOdq5+FHEJJNoBaPQY0KgKTP6aAJBGYBEqBQDBhWI28Axf1HfTk0y+IViy/Zujhh5ZPfHKd1VEAu7vwaw1hRs+BB8874Yvfur1wxlmnDowOhj4jEPJTVD8T+iTXLiRjknGJMNIYg06QNEfXztgnpb2U0w9jjq1cdcXU8hn5MCN3tqmSIhABmpSOo5Cjrpnxfs961ut6Sfsbbrv5KhEWUqrjCXQUwB4o/M6h54ijDjjmwu89KkecPLs6MhAVFBeYOHWnKbXYidVHkzvdJOaQ5AVNMX/iMzQFBU2QQ/Pf2h201QpgPAXSFDakCkCg0gKizEvQJFZ0RevKnKee/rRZM2ceu+7aay4S5zpKoKMA9jzhn3nciYcf9/XvPmTnHci1sJ+1Uh7EQOBBMTUESuWEpynOprotlRYrTwS05vXHLQGcLlhpgpdTU02BpDqC0p4DSaINEGLjEFjnlUMXdp98yrH7HXLgMzdce+0vbC20HSXQUQB7TMw/6+jjF5/49QsfqM6bbzEaKjJGA0nQTPX4WuqNOAkI1yy2TKqBuNN4EjmRT09bOLZe/pveTRiTaai7/pIIfwINSD3U11BwpEACE9WiqOvYEw6ct+ig52y45l8/sWFoqYMJdBTA7iv8OhP+w0742g+XlufNjWw11h4ZxXXz3kjTZQI0nr1mNNJwu+YFj/8rorqbUi8pzl+jUwCBdK1ci9SJR+y38KCDn7Pun//8oYsi1wEGOwpgt7X8pQX7zjz6m99fGS882JmRKvnKaKcEoigF6esiAlJ5f785zZZ+aIvw85Ri+B2qAFItINSsAJrUAAk0fM2jNiwce9TC2XPmnLL+X1f9UpyTjhLoKIDdSPqTPLkpdnknfvHCW/yjT5lty/0ivjFWJVCdl8X8yLnNLXu8oQBonPYc2bIE7kIKQKjRmJyqvEzXAQAUC6wCnCITVWph92NOOmJGT+mo9Vf/67cdPKCjAHYr4Sej1ckf//SfS8944ePC8oZY6cBjokbMT0Cj5Ka9ANVz7kJgavgKUq/Ma7T9bmsM3/x506sAMqyC2rxQQGmGoLnUMEU/oEAmrtlw1kknHe8Nj9b677jt2k7FYEcB7BauP0Rw7Hs/+r2+V7zuJYOVocgj+CyFRCRaN/0WFEDm+jc5+NTqF9DU5JWmyX8YxwOgyb48X8VIAiVsQvEr85546rPj++++Znj58uUdT6CxVOcW7GLCnxb67P/cF75s9qte97rycCUMHPkMH6I4lWhVP0RUqsd1Ux1/ZwEOQM0oqJorDelCeOSH/9+VMw45dKEwJ0q2szq9ALua5Rdm9B113GEnfu8Xy0ZKxYqyUYnIA8ODRlwn6Gj/6ASca78VEXAWAkClffdoav+lusVUk9og7RCD5s8bJ0QY8yntt56MsyNpHIOtxmCB+X7GJHUoiuHE8YxSLxduuWbz1W89f2FcrsadVuJOCLDLxf2mq9s75nNfW2IPPDBAaH0oTUnaLhHfBLPPl/I0juR1DRHjJreckK/7a7jVeWhQ0sJBaiACIi1JgrESKilnYNuqAU7en9bvJVcgkn5+2pfQxt2fbHVB1l3YUBRU/6YEEOCEZIQU2Si2XQcv6u3TctCaf1/3h04o0AkBdiHrn2zzQ979nh/g8SfvF1cqIKUUS9K6y0IpddfUXT5qEV6ZSAjqTTm0bU0247xvi9875mNo0rULYwqUKc0eaPj9tXI497wLztvviac9Kemm1B0F0Fm7QNzvGPOeedYz57zsta+y/bXQGe3XIHCS9MM7IriUPksI9f+2HplBlzYlu1kZrQJBZT0/LRqhNZU45vPbCPREgpm9jynnkWwFr8DWKAciSroJFZKhJ6qhBLJqB7KR3+9RdMi73nlR14wZgTiHvblSsBMC7CJxf2H+/N7DPvt/t9tSr4vZeZqEAJ2k7pra71KpJRrXPW72EiZ2pPNlw00BA2GCcuGpeCAtaMAUhY/aKDnKBz2U3SuBEgKRR6FUXdcBi3uLJAetv+6avToU6HgAu8g65O3v+gkddKhva1VFBMVi6uy3zAxhTl1mVW/ocSA4aRwMgqOkIbgR2TcIQJpidqWSQ9Iae1HJkQqk1CvumoUs8xyUjAXgJiNCTKrpmOoaL5TIfpcwHCgoJANNhAQ+F/zRSjmcf+4rXjX/5FNO3JuzAh0FsAtY/32e8cyn9z33lS+IRzdHpJUhaWzs+tECdo35u0gbI5aH/1olUZDXDJknQC0CTtnBkgB6YyWt+Zg2T2Hr3P9JYwrpfYoiMbVinz3ygnf/xRQCnaM86oQAnbUDhD/dtIW+WcXDP/+1u6R3jnNxbEipxOMXqte+N8WomWUjGuvhE5rZfJrx8IY1l0zgUa8qTHrspf5z47+Se037NGBTgELjKJzxLHSL0GUMQYqyPofJ9R6O6SDM/Zze0FyIALDRimvWlhYd2kcb1q/rv3PJLXtjlWDHA9h5GgAAsP9b3v5lfcjRfhwNQHRBJS75xOy5shXmsk4PgEaxL42jGNoiBfU/tFB81cHANIRgBcUJ6ia7sBAxJfMLtVgA7I/WXLT/q1/3teKcOT17IyDY8QB2ous/+6RTj130vg99fxA2KrjAJ1g0MuTtITzR1KDxzlh/6px5jZ76JnotNEZxOVKpq0/1ygBq+a5mC5G+jjILnaggyrkJKds4WLVP17VrP27X818POZo8k9bLabbk7fgE2imgpEoybSPKwh0icBw7s98Cr9fF89Zdf+0lexsg2PEAdoblF4HShg59+39fVCt2WT9iQ+RgFY8rIGPj2OZj0l8vGYTYEOT23yN1gScRwIHFKYYjK0wRLCKyiLRlq5gZEjORHc9H2cI5NY4tYwM0qRADaK8I8hkSJoA1/HIltrOed87ruucvmLm3AYIdD2BnWH8RzHvWmWfNfv3bLwjDamSgPFapPpbx03WZtW2nHGictKDKcuTphE9FqeDXKbby/yZIyupLEAg7G2kVKa2hCp42BY+ku6h0V6B1MTmkaJR4hqA9EqFI2MUkDCKoLPue5xJUQmO8mjTCaIspbPFo40lQ7n/JrIPcoLKM5Tj9dg2C2JrVM+frrqgyY/2/r/sL7UUlwp1egB0N/AEozOgLTvjJbzbSwUcEUq0qp5VypKEdYPO1/C2gHyOp7c8AxFYQLR/fN1nXvKtH0gz2ZSPA4SDkAKctK7Lie74pFlTBWsimTZD+jWzLQ4O1jevvjcqj94EBrRR0T8+xhX32OQK9M/r0nH2gZs1FBEGtElp2bLVjXylSsUoASl03w40ugUz4t8XuZnUEjbRf83JjFAA3FKMoOAV4UgHpnmhmdcC/9dyz5w888sj6vWXakOmI5Y4MuBTgHBa8+CVvLy4+obs8MhSS1kEmGEIC1VR6L610OPUYt53bnr1HZSi/NH7PuTg7rcKHS01vYC1CEQtd4EKp6GupGnl0GSo33vLLDUuXXLrmphuusP2bh1ytGrsodq220fN9rYPAD+bNn73faU99YffxJ5475+RTnxDPnGuqMKhGlagYWsMGyilJsvJCTUaWJqE827n1KsMYxgFK65kMSuoAVDbqLK2nUuwAFEBRFTxzHu93zss+OPClz75jrzFKHancgdZfBMG8eb0n/vyijWrWIaih7CtREEk4/Jty/nUF0PyIeBJPrFUB5F1rlRsKSiCQFY49ssViyS+MDGPo6r9eueGvl3588M7bbh3t31QeT5HV7fc4VnL2IYfOmX308afNfPZZH9VPPP04q7tRqZUjT8ivU3qJpFEo5biKaVIblnMeUKtSEDRIxOslUXUF0IoRCLQCNAs837fe4EZzy4ufM6OyccPw3uAFdDCAHRj7QwSHvuVtn+474+wnVWqjTitoYlVH9PNhAnK/a1IA2DKhJ+UlIYcNKKJ6foGI4Nha1VXUfTHr6pWXXLn8Mx88e9lPfvTF4UceejSqVmIg6VNo1BxQHYRsKvzJym3T6kKIoDowUOlfet/96y/903f4/nv/2XfAvs/qOmD/PnFkrY1YFCmNLIuRqrzUUk8E8jWwgkZ2Ysz9IKoTiFLuvOtzEpruVZrnUATrnC3sM1f7/RtrG2+7+V97AxbQ8QB2FPDHjNLCA/pO/cXFA1HvPtZx1ZBouFRQJWfJuGVk90Qx7XgeQF1YqNEIrEkBzBA4ABIVunt9um9J5ZEvf/rM1ddcfU3jfNP5gFPY/KSSEULpyHIUgqJ/4AvPed3cN7z1wmi/A1AbDiOtxGdFINYAGIqRzjPYsgJoYABjX5P3DjhHjMqEMdWMJIBSCiAGCVAoeFavfYhvfdmL+6oDm6t7OmdAxwPYQe4/RHDEO9/zjdKTnnpiXB2xSrQGVFpzT83cvESASvPUinItrS2U322wAJEEVKtX+pGrfzIrB80AoRAWilSILvnt5Xd98N2P3XzffcvyXsq0bPjc55BSsHHs+u++65bha/75nb65858YLDriwIhtpIS1xwYgC0q4/TO2v0nxAkw0VyDXOlXnChzrLSA3jkxgrY265i0ouHvvumlg2QMP7OnVgR0FsIOs/+xjTlh84Ps//IOacxGBfKYsCdfw1tv5Zlvq/28HjjWFADmPgQSwWoW9phBs+PoXP3n35z/x+rhSqdU3+fba6JlrrzXCzZtH1/31Tz/0q6PV3sef/qyaDiJhqw1ZCHQTxfm0+LS0ZbJComzYCIEcYIoFpaLh2esuv/xne7qL3FEAO2gd8T8f+SMdd/JCqVQhSivJUmGC3Oju3F4dRw7yVn+8UKA5cZBNChIImbCPXbDyix94+4M//v5n8wpqh6y0C1FEZGDJbdfJimW3LHziaedVC92RiZXWUGkuUKZdAUgdG6Cc0FPT+DFKgBLFItGMfRcuHrj2nz8ON20a3JOrAzuVgDsA+OtedMR+pSc++UludNRCaSOyYwZwJEQcAsUCJyqc4SNY/cWPX/DwL375jWz89o5GuYW57g2s+etf//Lg+97x1DnVQZ99FYoKAfA065x8peTEQpwiMHCRZZq9gOc+9SkvavIiOgqgs7ZlHfza132NZ/QxxbaehWpi2slZqzrzzjhblsah12oAgJwKUXIQBE446i76wbqvfvaTD/3qZ/9HWjcVGe3wJQJxDqQNVl991VVLP/2BlxU1AhET5Up2tnBMfoPXOwulwUxUZyiiRgiQqGUN7divuJra74lnvIeMUeLcHqsEOgpgO8f+vYct2m/G059zTliNLOuk8EqAhORjuwsgQcU6MjNK/sAvv//Tpd/79ocks8K7gEsrzoK0xqpL/vSbwV/88Mel7l5fnGz3YZ5jWqPTQwFwSuARKVt2UeHI4+bNO+74oycKtzoKoLMmXAe95s3fcd1z2a+FSvFY4oo82cfUFUIzEOjEWeotKP+qqx5a+oXPnJ/1EexK8WwWgjzwf198U3znDYOmVIQ4x5MmAG3lLNzC7SGWBi9ivQqg0Y9AnIRNbC1qvT044KznvBc701vqKIDd0fonwz32OenkY/uec85ZtWrFshHjkDQCTfdmqoN+aQqNSSAM1gXPltasMvd98iNPcLWayxqRdqklAlIa8eho9ODnP/10U6sYaGUF3IarcPtY4fz900ywikBgE0UxSkef+Fzj+Vr2UMagjgLYLnuaQQQccP5bfhgHRdaupiB+Grsm1BwkADjN2Ys0W6GtqJFXouosvwRBrBg+A6xN1AsJVn3hUy8aXLV8QzZxaJe8X+xASmHDLTfcOnTJL3/XU+r2rXCkSFIloECUTD9qUJvklF6bduJM0bk2OEqTt0WcdEDmJIJEQSlSUY0j/7Aj++YcffThe2oY0FEA2yH2hwhmHHPCYf4TTntMVC1baDWlpqvJbruE6MIDHKJSjxdULr7obysu+/PvE9pxt1vcv+U/+N5/uDWPoKC74UhAKinQ2VqegXqPwDaHVgSOLXPfDMw66cQnpx/aUQCdtWWXFgAWvuy8z3NXL8Oxkhy6v1UxK1JyzhyPfztW3mwikAahGAnXuj3Q0vvCpf/3pXMFAHaDhpaEiENjZNXKTWt+/ZNPdAXGZ5EIKT/BxOQlzXH+RHjKeB5DOwuvCSZkYOZJp76JiGh3UaIdBbAzY38RzDruMYd3n/Xss2V01JLWZgv7ddoiWUeCSHPUp4y/9jvffd3ohvVD2TntJtoTIMKaP//hS7WNj8IzvhLJU4ExpnovaWsQBUWGQsvdi44+odDXV9oTvYCOApjuDQxg/gte/AmUuthxHuFPaTk4sU71jDblevXzH5XSdrdaMyIBkUClBwknSLYAKharu7r80csvvXHNX//w6yQVuftYLWEGEaGydu3g+ot+/cVCUDAiEiXSysnRUg9QnzyUtv62TkRSLUfzJMTEa8ruX5OKoLQ3QOKI5ixA3/4Hzt8TcYCOApi2O5nk/bsPOmhe7zOe+ZJa1Vkx8Gk7G9/82D4uGA5GhtSqb37tXGvtbt3IPnD5376uyiOQSTbjTOeosYYqIFhmUG83ehctPrXjAXTWFl3L/V/wig+YfRZARzEM66SzLR935jfqOH5o87TbDAOgtqSZBElIPthGXcWCGbjklz/uX3bvI7srmUV27YMPL1tZvueOpX4Q+GBmovFjdWDydRRZZaBKSAtbPpPGPB/NZCoKmPuUM96hSGFPwwE6CmAarX9h3tyemc89++02rFo24jOpMVLeimVPZvz1+O2w6ZALOCgvUGb9OrXqJz969+4dRSUNQy6KOLzlht95SoEBSzwxajqeB5Bv+sm3CdOk3HmCEqhaHKO06IjHFYtd3p4WBnQUwDRa/wNe8qr/NQv3V7GNmWBAnOX9qT4h10HqhBV5bdCgAON0oyqkObBkghc1iCxJkmiWJOmec0qiQlAym379k8+NrlrVv6dQWa298vIfydAQYBLSEBIFh4kt/RbZklp4Ehkq8aEyZZ3hLpAMo1GIY46DgKlUKuxxtqsjvlOV/pTtZ96+ffPPful7a1HVKqX9hHhjEgav5Zi0oQRBwYEF8FQXzIZHsOqiX39mT7ilmYAPL1/+CK9bEcIr+BaOQVtXCzhVS52Rsgpz5PX0qeLcufP2NBygowCmKv/pXtj/uef8h9r/ENg4tkbSVttW7n6gwZuXbbJx6gISSq4GcSW1eXBWAywS+YHyN/3+l18vr183sEdY/7TsNq6MxuG9d15V8AIwOWZK6vgnozy2RdybQgZkz1AgTkClbhQPPui4jgLorCbpF2aY7p7CzLNf+GFbq1mfyc8Em9vdXeZtKszh1iYiANoBvvEVVjxoH/nZT/5HgOksLNjJjlVClrru+usu1BGDFSyTpMNPp9fbEBEkFIjJKPasU1MkHbTuBOz76F4wb1YnBOis3CZNNuN+zzrzJYVDDw/iWs2yJuXSufd1BtuMopulPv0W0shZNwSbwJIMAEnFvkngGc1otxOJgsAzo5f99XuV/k3lpNlnD6GxzsKAu+66HiODIE2KWJrZkjC2sq9eE4H2WRPJJ2AkmcSYPBMGjSk0yohbRFkIuubu/4S6Eu8ogI71Fxb4pS5v4XnnX1h1xErYb41Sm9x72rIl2iqX1fMVr12LFb/6xYf3tNub3Qs7MhxheDM0GUUpNDeZ27Sl+zmZv2c8iSSiXOxQmDfvqKmFGR0FsAdZ/6TpZ/7Tzniut/i4bgmrkWqZKtlAmrdlZOb4wFba6BJ1FQtq8PI//XBo9YqNe9wQi1TIws2bRqqrHrrfMwWDtLaStibeTysq87X/Y/gYxh22SilluyhxAm/BvkcYz+g9CQfoKIApxP5+V4+37/lv/E7MbImcHysFaZH0sdN+pvTFEAKUOMB4MJs3qrW/3fOsf8t9lnjt6qtIeRCIlfx9xeSnJE/ew2qEZcJSV94cO1Yz+np1qbRHjdPrKIApWP/9X/jSN3cddcqcMKwwK6VIGAKd2ChRYwGrdDxV3iNgyJh4NstFt27MpOZPAIkiv9Ttj1zxl4sHHly6inYCueeOkf+0DagSVhkuqfdPh6QKtbfCmbLdUmiRcxEgxPU6jXrPAUkdhWFSKnK1KJg9S80+5NCD8ufWUQB7q/WfMbM4/9xXfHnUhlaITJKyo2mi9mpnuQggC8MOsemCGViHFb/++btlD3JHx/Xiy6EPdgnFaYs31YSvJLTeCcEnSXqMJWCd+KCmI0vBOicwpS7M2X/hHkUO0pkOvNXyn3TYLXjmWefi0CNMVB4NNakAoposT90S0fjWpz65pmXA5fh8/wIniIqFgilf8vPfb7rnrof26AGW6X2wQ8OroSVk6FAELDl4X6U3knJ+UmMcWi7kSu9vfYh463OpD09RTQ+ISEAMOOgwLhSU6Zkxe0+6xR0FsLXWXxj+jL7C3Jef95UottYw/HSsDJjap56myxMgAawyKIXDas0ffvehveW2Dyy77+/7cvwpr7srgOM0bEpFmbMm3xyDILWqWaRp15zWzWJ9cPMcElFNipnIQjHAogNVi1HePLAe2GPKLToKYGtjf3EOC5713FcWjjyptzI8FGqtA0n9S8LYfhWVcy8bm6+xOSlfD0CYUIGwY2tKJTN6xRXX9991x317auxfV3pp5936G6+5Rb3xvCd0zV6wgOOIrY0iEUnmqloXC7OTrAAi+b0QJcUYpJTfqsUlf9PqmJ/YulJRShGRR0TEwszMVgkkHBzcsPn+e5blz22339Mdsd46d9QvlrxjfvDrVXTUSbNUdURB58Z8oX3DWiO+lJZWQBpDYDFm+m1uqg2LigJP/Ife+MoTNt964x0J+7DrPJvO6ngAOyr2P+DsF725ePxj5o6MlkNPqWBLLr+INI3+bvljfTJN9vd2GllAEOe40BUY9+8rlw3eceud2MOtfzvvqy3YuUN9cdnj7nlHAUw29meHYt+s4qxXvvqLcVi1hiPf6QLMFhB/Gk/4x3HHWrc4k4KCgzPaGq75j/78R29ka2WPKvudjOjtRcpuR65OGnBS8p+I5QHnv/6z5pCj/DiqMmutEgiJMna6JM3URtgz9pnWI1/RRnXyy6RKgBL6IGgBtLPWL/mmes0/b11/zVVX015m/TurowB2quspzOg58JB9Zp/z0gsqYTkiZXzNCnqKMpix0qj6+Ivs94kS0eJgyMKZEhfiUK39yfffmNTCdqCbzuoogB269jv/jV+N91nAbC2YVNrrT+N6C+1+n/9b9rMC1TnqSDJlkKQTBQQLYSoZI0uWrO1fcusd6Fj/zpomj7ajACZr/Y885pBZZz7/5VG5bBW0D0mqxJi2vouvHXfdeI2CCU2VsYEN1cqf/PB8F8ecZrc6q7O2fU+n+9VoTR0QcEIHHVBa0yEXvON3XJrFVBlWSufqTgXNaTyRloGWY9OCY7MGyScoJEUAkuMQgLNWdfeY6F+X3b36qssupxSM7KzO2lZjJszonTuv7/h3v/fratXKasecjHfDdHLD5j3jrOfOfNKzT6zEmyNtlKEdVjohYKWtF4dq3a9/egEzJ4PyOquzJu9uglTSvZyFjfs+/YzTn/CzX64/7Ly3v2p408ClHQ9gnBsnzqE4a5+uA97+zl8MgyIt2k9Gb1Mu99zizjf9bTyLP05MlpUKpixD7Jz1S11+7ZrLlq2+9p//6lj/zpq00GddlMxpYSRoznEnHXbQq179xf3OfNHzQq3DkY3LrN20ttZRAOO5S87hoAve9V29+OjuaGgg8tCjHFVTcG7q1n1s1J/8TkigGYiVZj+umkd/9qPzxbFkLcid1VltDQgpQLgJk/K6e/x5j33S4w948Us/M+OxT3wcSl0YGO2PPNPjx+s3hiuW3HZdRwGMEf5klPaCpz/rWXNe9IqXV4bKoaFCILCAmFzMnzbvszSAvS3KZ9YM4JDgrxqUjbAGJ9WGEMCx9Xv6TPWvF127/vqrr9+jO/46a/KWPetizLxOzgl8YulhPF/POvqYQ+c85SkvnXv6We8JFh3eGyvCcFiOZHBQgUiVuktq8223Xju0cdNwRwHkVzpMs2v/A+cc8L4PXxoJh0rE3/6xd0o+QQ7aEap+iWdXN5p7f/b9t7KMYRffDTcuWsp4c+246Sbelby/+rnK5Et/xy1VHu+Jb20zUdY0JmNMCnUvXDij68CDD53/hNNf0/P4084uHHTw/tzdDVt1GKhUQogYKOWT9kCMUBCr1Vdf9VWgUwo8ZqMKER3xn++71Ox7KMLRQaO0p/J1+tLS0afUNiiH3GdIrodVgWGFbE9QMIO//O3FG2+/9a7dwvpnHlBeADLBztpwd5PwZVvv9fZ+Rl6pyyvOnDUjmDtnru7p8bsWLX5i9wEHHdm174FP8I85/ETMnAulSoijGOWwFsX9oyDFRrQKMo4DJQJltKFNG9Xmu++6uaMAWuIoYcZBL33Fm0rPOOuUSmUgJO0FTQSR22PDZYM/KOGfg2dY9a8xj/70p28V7ILtmjlhr1uxCWohtB+Y4qxZHhUKRXier0pdPbpUKhT6ZizoWrDf0Wbe/MO7Zs89DgUfrDR0DiEh0ikLsNSp01T6NY4Tzr7mZyNJSJX9Vitk/B4SxXBhbEWxEmbnquEaAKKLwX6e73scReWoXFkjo6NrJIqGoJRRWvdQV2l+savnYBhtEhucEoeQhtYKiGuojgyvdOXwUYnjESFWIsLCUiUCgy3YWTjrrERxhTzjB6We3sKM3uNMsXshaWUyB4mIwL4P8g3I+CCvACKC9jyP+mYe682eGaieWVCFIqAJTISaE4yEoaWR2FpsVgIxBM8n48GwA5jBJDAsIOdYlwrG3f3AptG1a/o7CiAP+jGja/+D5x3ypgu+NSg2NPCCHO1Ejk++ZT7VNBk2FkHMiLoD39/wtW9/ZGD5w2t2Ceuft+7MbQuftOer3kWHH2Bmzuou7nfAY7oOOGAhZs5caHp6DwjmL3hcYcGCWTYogqBhtAcYDTIapDVcOlot8x5UWl9R5/FoUzRVd6Kk4UFJnSAkc7CSD2GViW32Tl3/fEUEiINI1q9BaPA6JZ/ikCgaaRRoNOhH0pMo5s6x3qBVv57GeylhGUm+lzn1jqiJwYibrodA6fudc6haax2LldHR9OKhGDBQZBTIaOh0soGAxMESoEGwpGCEwRqRLwiWX/Sbt1sbM2ndUQBZaS1prY5+34f/Xp2/r5VqbDQIMfGEE2mnK/530GAh9r2Sogfurjzy2598puEd7EShR5ZKapyHX+r2gn33nd1z6OIj93nc48/nhfMP9vvmHlw8ePF+rtQDTQLWycBNxUDkHMouZnLMRsAxhDm2kMimW9wqlUxBTS28Rv7a1bhxdRZHcZMmdoSmYioBpZPG8qRhjZAu+21K3MIAA0IsGTVQIriq8bSoReerjOuBmyc3ERMayqhhOBwgAiVi6h0gaRl4QiuRMhGKNJ5BcqMUERkmMUKSoP6gOi6QkRxJftps+h8lhJgUCn7Bd6sf4VX/vPLi7Nnu9QogS/kd9uZ3fjp42rOOiYbLUVFp32rB9nfB0+GTQlBg20Whv+J733hFNFqOdob1z4Asca4hgFqpGUcedUD3oUcfP/PEU57dfeLxr/T2W9hNXX2IvQAsDmwtKlElQlhhKwQIK0piTqWglNKkWImKCIBoEHRO+FSTwklvSFsHi9oRqKSyWR+4XAdsM+xhTG1my3ShVHzr3ZimydPglnMQkpYKUMo/SmTV9Q1oJ4eDoIWrMDHi9WvLXJhs5wkkV0dCDdVFGf08AS21pylncsOzBKBYwLBRT6Fk+q/+x0/DkaEw2197tQIgnab8nv+Cly1843+/d6RSCckgcOQgIBhOxlFvd/yfrS0VfTV69V+XrPzbJb/DjhR+oroSzL5TaU93H3zo7PlnPP3VpdOf8ZbSkYsOpVIfSBlENkY1rllTHbU0OmwECkxQorXPlImjqrvfyEZ1OZW6u5xawDrommzh+m1OLCRRuwiroQCy32ceQ/0V3Py+seO+mjULpchu1o6dk7dmqsDsL9xa281A07CSli9oHdhIKhFqySkIany+Ym4bV2bnpuoKr9E8PmFoqQiec1C+AgY3qId/+5v/zf/d7O3CP+vYY484/D0f/lVFolA550Ob+v13eY3eMuwj0djjjfpodS7zm4JRR6bAMOIA47OujPqPfP2rL2ROin5kRwp+Cub1HnHUAbOe/OTnz37C0/7LP/zog2lGL2IA1TCMUB5hQJQWbZRWxpEypFXDXWfO4LGGiErj5wTUy0C0BqbCqdQ03N1Gn0Vbh6lFMzCkrWTTBFhL3uIS54W8+b+cBmhocfmbv6315zYUb60hSJZxanO2rV2mMu7jS7wDJfn3jn2DAgPCUbE029908W//OLDsvlV573KvVADZxu854OD5h3/mi3eEvbOiuBb7xpCaqNIvc4ubKbwnZePbPk4iwLGKikHB3/zjC7818MB9j2x3179F8E0hMHOf9rSnzX/uOR8qnfyEJ+me2agwoxqVLY0MsUAbUsrPYk5WaROUNDac5C1dS83EWPBs4nu7ZbB04pyMtAh4/vvbPstxhIynKflTBymbgGMBxvn86Vb82jkovwhsWIOHf/SD/2j9u9krhZ8ZXfP3nXXsF75ynzrgCBON1kC+Vp5lWN3YIHmy6Xa8/c1tANR2IzdqSsZuNWFmVQwwuuS61Uu/8/ULtjfwl3k94hyKc/bp3ufMs1449/kv/Wzh2GMXOOUjrJSjuLIJEGU0aaOpgFhRk9PddH7ScPdBuYGa+Zg9j2oLMOVmqpbQYMz9askKNMf67Quw26nsrDVjsmc74XObwErkayQSjEON9SDaxTjj7bs0o5D6WYgFUV9Pye//1Xe+NfjoQ+taDYzZG4XfnzmreOSXvn43HXNqXzQ6aKXgmSAWVA1BszSr7xay+bwr134LjWH1q+8BIUrz2EnO35GKZgoHy7/3vTfasGozAd1e1y3OwZ/RV1x4zjmvmffS877uH3qECWOLSqUWaa4q64mvVBEMBwcGg9Py51ZYrMWaTbjJqe3LJYeQT2RsWze4jBGqyYj05PyzVkGaDgiYWz5HidRDlywt2BbwHP9hgpqCTNX8TknBQhKIE/YL3ag9ujR8+Kc/en87RWX2NuFXQcEc+7HP/KNw0hMW1IZGIm08H0KITJKDFlDL5qNx9ncDlsk2NlEjN6zqaC83PiP1mZksnNW21NMbbP71j//06FWX/y1zy6fd3U88DSgoNf8FL3zuoee97ufmmMd0D1uGHRwOnVK+IvKd1iAmOBBEkjReYk22oOCoOaMxxvBJs6AqakVEZIIIe6zAc8sf1BYVALd1yZtQ8ry1Va0+uZrw/a2KiqlFkYhqumdMrikkGu/cqZ7fGOPUt7U9BKk3AylSEERQ0NHMUjF44PvfeH153dqhduGl2ZuE3wQl//hPfObP/pnPfpzdPBJpA79R6Ke2GLNv2X409ILkNX26QQgOTA5OFKtCwWLlMvPgt77yGhaR6eYZyGYGCIAZJxy36JA3veN7M5989unDCBGXByNPPB+qEEA5sGREJI0Z2jRNAWlWGFO35LkNPj1LJvx5XEwgJ9CSF6gpNl4oadaM3BYanEhnp+67NLv/lOtPaIIJsweVq5vwWBCJtl09JTPyjz8uWf2HP/4ozwS0VymAzK0u9M0uHfP5L10340lPP6E8UIus7/lKbFKAAaoP9hz7+LcEyKVVcvUJP1lnoDRvdBFESuAzQVhF3YELHv36518xun7NwLQCf2lOXdgh2Gduz2FvfMv/m/nCV17gZvRhU3Vj6MfGLyjyHcWIiaF4+1U6SCO5PiZ919jQaqvuNrb4fGSMQLXb+GNwnHy13jj+DrWx2lvCbBS1YCeT4YfA+DwSBK5zRjZZ/1R5K9YgrkF3dVt/YG1wy+f/31lxLeTx2snN3iD8XQccuM+xn/rird6pT9p/eHgwMjrwlQCKVa5wBBPBQeO6wI0CDppQ1wsAwwTryKrekj9yya+vXnnpn341ncJfj/VFMPf0M5548Ps+/Dfv8CO7R8vlSA+PqIIyARQQSwEQgUa801oNxw5CEeQz8c3QAo0R7vFbNKQ95jCOoBKa8/80wdOmNh7FJHzCpk+od41PoJSavnvM75r3pBaCqCS9SUgqIUlTOFMheOhznz9v9OFH1k40QWrP5JfOYl8RzDnxMUce8f++sIQOOtyPRkYtGWO4aXPQpLV5O/pOImlxd8e6mNlLyDHHxVIUrH4ouPO1L+mrbNgwBKJp6ZTLlJ0JiuagN73twwvO/48PWa+AaliOlFY+1QEiykPo4JwCFBEw7ehH1XDNt2St2/1N58BZyafXRCbEJMcLQdRWnrfb4rNTLdfHW1YTbVh78+AzSWOQuRYFpwHjkmt3YqOZM2b5a3/4le/d8dlPvXFLBmaP8wDqVhDAfi988UsXveeDv46692EaqFkqeAb1qe/TE282kXi2Ox8BWKWb1+ioGFaDBz/ygVMrGzYMTZf1r9c1LD5i/yP/5+N/U6efdlRtIAydrfrKGD8rRR0vZTYlCz5FD2KLLrSgTZXd2GvImpTGuPBbOD+a6vVvPUo0pe9TLedttcB3CbmM48j29M7wh/516b33fflL/zGZ+7tHKYC6FSwVvcMveN+XF7ziTW+rcjWKooqRLjJBDFjSuQ2zLd/CbbfPRDdaAIhzUU9XKVj/f5//7Mabr7uZtIK4qU4WoTppxX7Pf+HZB7/vY3+ws2ajNjASQVNgmOFEpdV1gnaYfl6QG9WNk7eAeeu2NdZ+ssqg0R3YEga0WPqMkYkmKfjjKYCtHu8+SQ1AmJgxarz5kNQmAqU8TuAYShRGdWR7egvgO28evP2D73l8FIV2MmPp9owQIOfyz1x81IFHfuAjV+onnHZoPFQJHSEgJdBWIdIEnbOGUi+Z2BoPQCYICcb+XYhB1lmv1IPo6n/cveRd5z+GneMpk2TkQofFr3vr++b91/s+U2GKqFoz0Fo5JTBOYFsr84hbhK25GWVbeh+mSwG08550rvJH8knaHCqeF6BxFcA4QT5t55rr1sIejLn/LSEMmu8lSXP9pE49yqSegBMFaZ01M4roffABdd3b37Tv4Irl6yfrXe72CiBfPLPfWWc///D3feDi6tx9wUOVSDzlAyopv08HedBWCV0m4JwTbjVJsDD5TmUdIwgiNbQuuPvVL5lbXvHoxim7/g3hp2Pe8/6vzH79295RHuUKca0EpeunxEhifEGSnxZKNlA7IWwnnPWGs2lSAFty9ZGeZ/bvCYWzRQGMFzPTTiQiIqJ6ncO4yi9XJ5AoMDdGYZPk0oMQOGJ4aSbAOmu7uvpUYfVydes733jYpgfufWhrCsp22xAgX91WnLdgxoFvePNn9nnJa94yoGxEI1XTRdqPJGmN3FmUGgoWoCByWgUrPvXBs6ZD+DNLobRRh//vR340+xWvO2+gbCsBowRS9WYXNFW0NWLj8fRfW4Ugk8tfU9P3bV+b0qg7aq/Adk+Llhv32NLRkzgF0gQqG7FgABZBOGNWT2Buv3P4xve/9ejB5Q+t2tqCst1OARAlY7GFGUobfeCLzn3lgte/48feAQtRrpQjPyJfQSHSXO8025HbIq/pmSkM+gpB//e+/t31l1/x1ymX+qbCr/2CPvLTn7mk7/kvOasyWAmLRCVRjdLdvCBSU535+ILTFtySsf4Ot/xG5Sod26Fe051V2FKMP1WLvzXj3CflGbUorDF1i1lIkIvvAWowL1Gzd6UY0LHPtRJFc30/iC677PabP/3BZwyuWd2/LcaFdiPJR167LXji6afOe/Obv99z8lOPsbFlW6uwaM9oSVwkFoLH6fy+XAvq1m2QrQ0BUgonYpCFpb5e4/52yQ13vu+CJ9koclOK+1OLrAuBOfpTn/tT6eyXnGk3VUKtEaSk4tBOwSluG5hIi4WcDIrfLi3I0C0RLk/oUYiiiTddRp3V2iPQNDK9gfOo7eTS56neJlYAMq0iNHZ0XK5wKMWpFHGOiMRFpWCG31urYM13v/yRO7//7U+yc7ytnuVuoQDylnPGQYfMP/it7/zOzGc+/3mR7yOsliMt8KEaLCnNAEv7WX3TExs2iRhITFLuyzX2ijNhH7h5+K63vHZhuHmgPKV8f/pepbV6zCc+95fgJa84szJYDjV0wCnBRtaV11rLyK3dY+MVxFB7gom6IG/jTmlVIKrBfjeOa6+avtdMeYuO9WFaPYamjMYYJcBbUAJ66x6lTKwAQDZ5ntwwKUoEEcQWtc/FwPPdA/eMLv/K585ace0/rsmHw9uydukQIB/nBz0zggNf/pq37feK87/ACxZgMKyGXqXqG9K+KIzf2L3jzhaiYrATRjDLYvUys/Q97zoq3DxQnnLcn3o+R77zv7/c9ZKXnbl5pBKWiIPExcyTh4wNd2iLumXi19cjUtk2JaB5C/K4pfOa8jOVrXyKyNGDtXu3RnP617XFJse9+8TtPa96KbJJSL0Ug0XgxEUFU0JfoeD7A+uw9sc//tyyH33vo+HoSDUL66ayt8wuLfjJhdG+z33BM/d/w9t/VTr6hL5KWLFmcARdhoJYEySpskk1dmthZ/snTLLlfHe7PLeINFkIomZ3kcVBe35YHN1YuveD/3ns0KPLJyzD3BrhP+i1b/jPWW95xzvKQ7WwBBU4shAyTRZdJuPitQr8FjzaJpUiYxH/LSkFIWylQmp+FU0EUrYNPdwW7kAbSi9q/b7x7mnmxTX4w2TM/eKmcxzraXKu3iLX8VenBBSIOCuKuWg8EwQ9vgysx9Dfr7j4kR9+/x2bH7h/xVSt/q6rAHLtqwAw+9RTjz7wdW/55ozTnnm6ZYPq4GCkFPmxrxJXkVVaWkk7IZohsHDajZ2WoCovLLGUHvzQe561+fZb754q6Jc95BmPe+yJC975zi/VRmyFwCUmgVME7QyAeGou55ZANGnQItSVQT7EogYJd6PWRXLEYDllS0ntet61TvLk2eAKnvRjnKxC2LqYvVWiW1ryWjNKNNal4aybMqNMIlXXF3UWYEn8NpIEZZWkdJUBZbU2hkq+KUgMb+0GbPz737618ne//FT/sgdW5sHcaesf2RUBvr7Dj1i4/+ve9NXZz3z+OXGpBDtSjhSTEaMU58AikfaMPdsWw0+MGbTdVsIAHIgVBFIJCn5p7Rc+/t/Lf/aDL04H4g8RBLNml0780a/6q4ceorzR2EB7qvl61VZZ4NZYmKR9jMzjeEic9RNkdNiKQcIJ+kAqtSkCSskyneiEnCLrVsvJFEGgIRB4cEpg2OauR00Sq9mSIKhxPYSEv4EbwikCLRouZ5azKkrJTmZMHUWDByCrtVQpV58CgVVcfxDEwoBjIcCRsqQ1PHhGe9oUCh6UtXDr1qJ8/53Xb7zqsq9v+Ne//lLesH6k1SBM5zK7iuCLcygt3H/WQa95w8fnPOect+m+/TAcDkdmaFhBG99plTIsN1NSTTVE3Naadkor00Q0HEzY3YvSpq99+ZPTJfzp+dBh//uRP9JhRwTBQNnGBaOaUOK0u2wqINQko+JGBFwvMEopU61lEWIhxSABqTDJmWSKIiWvpJx1r1OtCbGDMppqpuAElnzQFJ/o2EIbHhPOjdGzqVej0vFsIpRkOxxYIWaGQEixECFhjOa6t6pdnn6M0tGvBCZiEMGIB6WUgqd8aFJaecoQ4AkbjqpAOApeuXZ0+OabftV/521/Wn/bjddWV6/a3NQ2nc6u2B5ckTtNAeQBPm/GjGDfF517/n6vOP+b+oADEY6EEQ2vU54hX7SfbEJOtwZNxeJvGQSbWGCaPYYUB6gUi640+I1vfGHZhV/9cDZibMr3xjksev1b3zvz2S9+RnkkjFAwvnYqtaZb4bxxa2lpq2fA44h9ndmEhQWSGH9GurGJRCmQUYUupTyjRCejzUkodepV+ukMEknc+4xxJ3WJtRCsjTHigK7IwBDBUTwltzSfx09AUmkursnrs9SAkAjEMTsQW01WtIaGGM83hvySIqLk/NNiZM7jPpTOFMgxFCkREDiZ9cgOCCug9QPgoeHhuL//zvK6NWtrDy/9++CDDyyprln1cNi/cag2OtoUy5FWQDaRaHvyRO4swQcA8ny9/0tf/sr5L3ndhcXDDi9xdZRrbC1p5SshWNINUmkh5Lt3t1UBjLUAE4cA7UKGBKdwYG0q3YVCaf3XPvPRB777fx9rZzG39f7MOflxJx3+nZ/fWnMIFSOAcrAwdUaY8RTYGAacdLQU5WjKSQQqdX1tOomGBCBmdmB2iliUYa20gfYNaUArSub2xTEQ1eDFMRBWUV336ODI6jXX0cjAGqqEQ8oxwzmriSnpuxBNTpw4G7FzISvSignOxZFYlpnHn/gCfsozn2StZtGxEqgUpJ1sYy6P+4xFJB3N1Siw4TwTISV1DEKGvYKvAk9BsQC1KkyljHDDeju6cuV1dmR4g6uM9lMclrVzDSCAQGAWWFcVgImFxTnmOK7BxZELq+XB9Wvurm7csDZat2GDLZdjG9WsjGeIlNrh05J3ZIkc8tZx39Of+oSFr/+PH5Ye88TFZRagUo58pXxHudKSptZ12iKI1Y65d8q3R9IJcZIYPyOEmDUrn+xMF/sPf+Ez//Hwr3/0rXzcPqW4H0Chr694/Pd+tc4uOjygSs2Q1ipTgGNYY5ssX4JJZD+zSNo40misISbEOikdUs6xFmVZKbaeUQUKfPILILKgqAw70A9s3sTSv/EOt37dmsry5VeNrHx4aXndmnulXBnlcnkkGugPa1G0zfFO36IjFh7387+uHFUckiDIsIFWLGCswPOE+6DePitUpztjARgOhghKA6w1xBF3OajiyqWjI3fd8Mf1d91z6dDyB5fYzZvXVzdvHonK5Xi7iIPW9b2yva38Tg8B8kw1sxcfsfCgN739291Pf/ZZofFQKQ9FESmjjfatNGJazlVC0Q7UU83aN5namw2uECLUmFgVfe4d3ug/+PEPv+CRK/5yybQIPxoTig9+7Zs+Hxx5XO/w8FBkdDJ9Q8aF9cdHvAm5PDwBcRK72yAiZmMQdxX9gjK+VwvBtVGUV9yzOXr44at59cq7N99+0yXDyx9a7gY3D8eVSsxbcGvGjAefQMFBBKQ1OI7R++TTXy5dAVAeVVAKmluLh2SSz635Kxr6QiXAHzG0ApQBqEaobRYM95c5qnq88JFrVt9x4f8cOTw4UJ7S9bVeZ+7EpKVHY3uwP+96HkCuTbfQ0xsced75H1jwstd8qDp3PwyXR0Jw7CullSWGYgUtGkgR4zq5S0LVmiLM21/wxw79aCDT1lEUdPX63cvvxj0ffs+x65fcdvd0UXlnSnL2sccvPvZ7v3wgQhDWVFbs07CE0iIcrROL8u2kiRfAIMeWlbKkjTHFHiNUg7d5M7Di0c2b77z5ZyNLbv9b9cEHbh9d+eimqFazE1utnFBmzUJbq/jS8wv6ZheP/9XvB92ChYZCUZxmCYTGz240ei1c3UPILHzTRCIBWBgwFho+VE2jMhhiZEOIkXVl1AYZcWyivoLz+Q///Zj+B268jbRBnmBzZ1rm3d4DyDPz7H/aUx+/+L/e/Wc66vhZg9XY2tFhBNCBUz4cXGqlMroqbjRGEGFH5/izQpeEtz3L8zsw67DYEwTB7dcO3v6B9xw7sOLhVdPH459enzG06IL/+lNU6rUj4YgxMG3EgMdgFpTjzM8IIx1bK1oxeUWjeozpZmdk/QbU/v2Pa8N777z6wX9e/t3yw4+siqLQtnt2WUNKk0BMk9UiUhB22O85z3+Dd9BiPxwZCAsoBISk94AmjPF1y/Nq+CZJZoYgYqGMgkceuKIwsGoUAyuqqGyKEMc6LUfWVpe6/NKDv79ixdIbb0uAV4u9bW0XBZAJhtJaHf+WCz55wPlv+5/hIEB1tBxp8nxjFJw4CBMgGhANybrVSG1V/L51aby0KR5cL+kgaTTJOBJYJTCcotakIKzgjAlnlryg/Nff/uumT3/8edX+gZHpHOKRKEuH/c587nNKj3/q4oHyaKS08RUwIWmpQMAqLSiRZNIQlLMelZTp7jGejYGNazF6242Xbrrh6h8P3HzTlUMrH+0f46WpXDVlyjC0Pb1CEUahp9ef++KXfyqKatZn7Sc9C1sO98aU3uaxGhaIBnxtYEeB9SvKGFw+ipGBCMIGRhegtIKWGLEqoDS6Khr453dfLjL5UKOjACbj8juHnoUHzD7qgx/8y8zTz3xsf9mFqlzztWd8rrv2hBxTVSPfKW5aCCbGRfHzPOrSPM2VWEGDIKoGxT5cbCy6SM2qhcHAj/7vy/d86yv/bbPOq+mK4VKBCPpmBQe94YKfliNnITBGUryamoeLNoUoEGi2cKwsk2e9QinwPM/HxhVwNy65fui66375yFV/+1l57brBsRY+13G2A+PR7N7NesbTX4Cjjum2gyOhIgq29fNYkhifQDBGw1UsVi8P0f9gFdGQhSgFrbsglLSHkzgI24iC2b6588df6d+0pj+p1uOOApjqRs5iwrnPPPOpR7zvo//w5h+AzeFQZLQJBIJYERSnpBXZRAYBSDV61be6IGerC3i4jugnGwj1zJ2SBGOvQiHWLpzZ1RMUHrwLS7/44Setuu6G6/JA3fTdtsT673/e6z8mRxzVFw6NREojYS4WVUf1m683ZYBlRFbPUH53YHrDsqnce+umDVdc+vFNV17xq6GVD28cE7+z1LkUdg7ilNw7r7vH2/fc1341rjEriN8KI0z2mYoIGBF8rYGKxoZHRtC/rILyEEOUB+XrdO5DDUIMEQ0lAkcF1TP8YFS97fcfBxH25jUtCqCe21eaDn/Hf316v9e9/X1VJlsbHQF5nm9JYNgHMYHFJSk9ykqlx7awbscAv5mWmQikqFHVBwfLbI3XhX04Ckb//Msr7vz6F14+snZNf70GexpBocz17zt08cK5Lz73veVKOdKKfAYnJbQw0IiSHnhKuAbIMVtSVhnPdHf5Pm3cgOHrbr1izZ9+86lN1159XVQL4yZLn7r2uwLqnFn/fZ7z/FeVjn3sgtHRgVArCniCFoDm/kaVUp0l1XiaNHx0Y3jVCNbcsxHl9QpQPpThJMzjNAVIBECDxINIFKLUFfCSH/xPpX/1wN5s/adFAWTC73V3+4d/+JO/n/O8c54zWo5CCAIYkwg7CxxJbkxUfnRWLv4iaSZEILXl1EvLEFgZk0KS3DjmFkAxBfmcNkDMrAW2u6fXx6rlePD/vvSiRy/94x8SL3w7jexOr/WwN7zpRzxrH6aRsnJeMpsvKYWJoZkhlOSMndhIF7r8wPN9WrEcA3+7+FNrLr3oG4MPPrRml7L0E1h/7Rf0guec8//CqMoA+RYKUElPAuWwjcYTVDCclN4yNMQJWEUoGB+1YcGaezZg0yOjoLgAZXSiHCTXtCeckKEQAHJw8ExvdSXCu//2nT11LMYOUwBZq2tx/vzeoz7/5duKJz/50JGR4VBpHYDS6rOkUSYpYW3j4m9rLf6YGW/1uHjydNCiCFYYsHFU8At+gSN/5C+/vfShC7/+uuEVy9dvD5e/VXHOOf6EI4MznnlGOQwjMewrSUc4pa3HTgFixSqvwF6x23cPPxAO/fl3H135pz98q7x27VDT5+0ilr799RLEMeY/69nPK5144oLRig2hTMDEbVl+6oU8rNIOOwcrFqoA+LaI/gcqWHXvRoQjBKO7AK1gJa5Pz26e8ltv3op0oejTksu+Em1asXlvt/5TUgCZ+9q18MDZx375e0vV0UfPGh0djLT2A0pTeUxJYU9SMcltBVe1WMO2LnYyendcwc+7iTTGwLYbQZVYGRWJ1drnYpfyzT13Vu7/9jeft/qfl/0jL6DbqywzmyZ8yCtf961a10w2Q5uVNUEq+ynRhxW2XsF6M32/b+0arP32z977yEU//UZtYHOlCczjXczat1G3wgLSmuaffe7nRozHWsq+oy1vPyFO218VAhMgHnJ46M712PxIDR4HKJAPK2llY5vmsLxHKKRVsbYR1dsv/iQ6a9sVQGb5uxYePPu4r1/4sCxa3BsPjVjjGZ84aQ1lqOZWyikg++MVmyRzERoMK+2r8LOO/SQDoDiZn2QN2UJvEBTXrsbQz/74lXt//r0PVzZvHmkAc9tPoBpFP8cu9p96xulDtWqkC/BrTsNjgRNmRxQVu4JgxuigX/n5JT9e8qsf/+/gg8tWNVl73j2sF6nEi5p56mNPKJz0mEWjlVqkNXwB19OwY325ZDkSCCkUEWBkRRmP3L4J4SDB091gbSFs05SupN2iY4azJX6hsNWFgiosveZPlY2P9CdxKHcUwDZb/v0PnHPsl7+5DIcd2etGRqzSvmEBhCTFrQUkDvUJ7tR+qKZMwFEnaD+9p2kem0hdIFT6X6LMxlO9PxtEEEfstGeDbuPPGRk0Axf9/uJbf/zttw4+vHxNs9Xfzhsjbc455NVv+KErFtmMxkpRCR5iiGiri8rMgQviG69atvTCL569ackd9+6Ogp9350kpWviK878d+QGrckW5lCgjow7JMxspSUp1WCyUIlBssPKejdh43wjYFqA9DRZXr0pMlEhSvCUtlNqq3qbnc48bNtEtv3oHN4LAjgLYFstVnLdgxrFf+f5D7sjDemVw1MJ4xiHD26jp3o5n9GUil78FPBqvHLPenJtWHDJzrjkGIFiAHCwrq+DbYrEQFKvD/silf7/i7t//8gOr/v3vW3a0YNVj/2NPOLL41Gc9YSSkyCjlR45ZTBD1BV5A994yuvrXP/6PFX/966+jWhjne8J3t5Vdb9+JJx1ReuJTTqlUw4iI/Nbpvhm/gRIPTDEgDKMM3IjDozevxeBKB2VKIC31cLJ1P0lLWXTSv2GgXGy51OXrBy+7fGjN0kc61n9bFECWwy2VzOGf+dRNcvSRvW5wyCrPGJF8yW6DVimfcpuM+6+URtv5lS093vUH3uo0pjUFGfIvDgzj265iwe8JK2b0un/e+cBPvv/mVTf8+wZp2aA70hoqpWnxq9/wvUqpxDJaUzXiyJth/FmDA8HAby7+8b3f+8bbKwObRpvObzetSc+e1/4vO+8LLuhmNTyqRKl6j0gzu4FAqAahCEVVQnmNw8O39iPsB3xdhFUhRHwk9f/tx4Dni6VEBMQAk+GueCMqt/z6LcxJhWfH+m+VAmgw9xzx3o/8pOfxz1tcHtoYkef5jUqalHs/h74qpcHsJj83jlpR/PEn00gdGFQAOA09GIoJxGJjQ1zsKvrd5apfve6Ka5f96VefXP6Pv1/BqX/fQjy6Q63h/FNOOTF42lOeEI4OhUQGswqlILr+mrvv+87XX7fqphtvBtJy6l0e3Jvc9XYddfSBxaeddVatOhJBKz8jF22d2ZL8rFCgHmxaVsbK2wchoQIVNEJ2UOyNEfItufLEzkqxx3Stuu7OTSvuXA50rP9WK4BM+A99+Wv+Y/bLXvrywdGBMCA/iMBptZrUgTahRkcai4xF/XNlqGO1uIyNGZpqB1BHvTOLr9J5agxGzGAmP+ru8oPe0WHU/n3tkvt+9r3Xr73537e1bsqdIVhZZ98Bzzv7M7HujTwOMVu7YO0Pv/bFO7/x9fe5KHL1gqNdNJ23teAtATjwVed/1Xb1shsdUkoxBCp9rEk1GGUjSUnBEw9rlmzG2ntGoKQEeElNg5IWA9PkIzY4/FvbuVlpLrkhE97y2zc4wbS0be9VCiAD/eacdMox+/3Xu7+5OXZhQXRAwmMml44B+yg/djp9RDnBayfvza7jxA9KyMHBwjmwJhOVisWgFNaC2hV/uXbpb376rnU33XAbZ1M0d6Lg579/9hFHHjbjSWc9oyoGszY8hIcu/Po5D/z50j/sjHBkDNbS7EtPy/XOPO6Ew/ue8aIXDIYDkQ/lC1OzXycMhoNWHlRs8Oht67DpwRoMegBVSzClOqnHVi5miyAwXWuuvrV/2b9v7sT+W6sAGrXb/uH/8/F/u2Cm7R6t+EoRajqZE6ez0Vtt8/c5BSDSxKWW/b6pz18EyLq9xn3iKdUyM8DCTMZ2F4t+T3UkKF9z6e0P/fxHb1p34423Zk2iO1vwW9cRZ7/kI71zZ6D8h59e8e9vfuXlg2vW9ufv9Q7WSqgLxTRbxcwSzz/3lZ+vdHczjVSRjWfL+/4igNE+VNXHw7esxtDKGEb1JnKaEYs2VXHSFr+zcX3G9ngc8H2Xv58xvXP/9goFkN2wg9769i/L8Sd0u8HhiHwyERyYFLRL3K8tJVQEuTx9nhmF8mMYGuBd0/enoGIylCP9LyxYISp4XX5XLfRrV19xw4O//dl7V173r+sEOy/Gn1AgskKocHDG3f/7n6+4/w+//5Xky4x3yMZMWW2IAHap4KcboVDU2i/6tZHN1emy/n2LjlzY89RnP69a2Rh5XPCdkiS1lxv/ZYwHVwYeunElKisBbXrgUAORgFhDmvzLfFlftndyvR2ScDwm/L6OyQtMacOtywfvv+afWTFSZ01SAdRduGNPXLzgZa95a3W0HJIygU3vtBJKhxrUYcLML29x03PPLPevrBNAkHgSSS64zjafhocaxArEDkwMUQAxsTYl2x3W/OjWGwYf/s0PX7X6qr9eil3U4reu677ytRfUz3VHWf3My8osfdoVXZh74CzMOuSg4KDjX0WLn3Ze4dFrrl138edfOF1x8oJzX/lZN6MPbmQYrBwUJ2zBWVl4gTzEww4P3bAOlXUKxgvAHNfTyYlwq9y+kRw0rMYJYzgZpgkddfk2sLdf9I5aGLqMcLOzJqMAskm0nq8Ofvd//zkOuiyNlv3YM1B1/K39IKqJCnwk4+NAo6U1GSrBSHgCksESBAeCS5paICDN8ClAbBHxCPv24VX+I5dc+J4NV170dRdWa7uD4Dfdhu1cZlx/hqQalh6A0pq8eYftIwccf4o64AlvNPue8AIp9qIMQHsF8FVf++oYxHVrV3ptpUMOndfzjOe8ojZasSDtN1x3BsTBVz7iUeDB69ajugkwpgAn0RSzcwJRBp4rc1Sc4/vrblg2dPc/L008no71n7QCyHrUF57z4tf0PvbJiwbKYag9HRhH9dFHW95/NFZJCJBQOmVU31mcl0ySEZGEww6AVh68tEusPKR4dM2wjQYqPi25bsnQ5d956cjqB5Ylgp+UJe9O6bLtzbhTT3WJAwHw9jmozyx68vO8I57xXjf7kGNssQgVC8LIWlUdsaw9LCg/EPQ/fNMN0wUE7vfy135eZu8LHtrMMLoxuZkIhjzQqIeHb1iJ6iYPRhUSjgahCRK/GNewoKnxh2FRiLqpFsidv3+XjWuceEAd6z8pBZCh/sE++3Tt96Y3fqcc2ch34msnCE1aS49t696jdB6acIYbaIjoJKYHQZSFMhq+FGFDi6ENIxhYUbYDm53pHlnj820XvX/033/4vLURI+t1Z9d5iq1uPgSqNMMLDn3SKVj05P/QBz/2VWGwD2IbA3FoZSiyGs6wD8Oi2feNH998yQXl0eFwKh1ymWfTe+iieX1nPf+8amU4UpQg/8ksxbS+oaKx9IaVqK4haF/BSQyCAomCYGufZ7NC0Byz82aaYMNNK0cfuPryTsnvNmIAB7/yNR+jfY82dnQgUlorFkBx82hjysX+Uo/R0glpNDZ1kzEBCRqkk4IIRA6aDDT7qA5EGFi1AcNrhjE05KKiJX/W8NLB8tXffuLIw0vurW/2TjyXE3ypC60/a7+e0jHPfa0cceYH7ZyD58XwEEUVRmXYAmwEyohWRkSDnGMi3/Ruvn90002XfKudQG3L2vdFL/6wmjEbbnQQmgyUEFgIpAS6Ajx4/TqMriPoggdxyR4SaTeNkMbOQaDW8XCuCQRk9qLAD4Pw5p+/JqyUbafldysUQB29PWTxgr6XnffucjgYaSh/OrZFwj+nEuJGJPxsWhsY0XBlg5F1FQyuLWN04whcNYZDKeoKAr9v+d/+MvD3r76kMjJYTR6mdB5oJvjC9XtRmL9oHznuxW/QR575qbA4A9YJUI5CoGKglBHAz7ozIWnhjaPIFHWg7/37x+JwisKSdlAW587t6X36s99Sqzjri/aTqW4xQAraFvDIzesxuqYGrbvBbJvHdiUgwrbfEnEsfo/vbbprffjgdVd3in620QOY+5yzL+C+BUzDGyCqkCvBG5uJnThmo0RBJ+wbaRFQDKMImgNUNzusXzmMwTUjCIdiwPnwKQC0H/UY7fc+cNHv1v/1ay+Lo4h3apHMriX59dw9AfD3PWIeTnrF+73Dn/Iu689AVItYwtgSxBAhEDJjJtnmQFnTHS7ngbv/duFUrX8mawtf8or3y8LFKh4esgYaCedShICLWHXHJgyuiKFNVyr8Yyc9jWkPbpn4IS2doHlKKBEdBboWyO0/Pz+uha4T+2+NAkhTUoW+WcWuZz/jP11YYQ3f3+rbR6mbn2acSCk4Ttw0rX2QK6C6qYpNj27CwOoy7DBAqgCtAkAJxMZWa616V9+4ZONl33xFHEW8vfvzd5uldIrqC0r7Lt7XP/W8z9jDnn5epHtQrVUsqhGD2FdCda9NIO2BM5aw0FUM/Fsu+2j/wIby1Kx/snf8GX3FGc990Xul4lhT5Au6wAAKqoT19/Zjw31lKB2AkUzqSWL+Ngour6sm0y2aIAwsfuCXhpcOlx/45xXTBWbuNQogq/dfeNbZry4dcGQwWB0OS/AMctF+kpunOrP2GDefEkGvM29zwuiiNUHFCqMbq9iwfBhDa2pwNYBQgDY66RlIv8Vqn/etrfKHr/zqs2phJe5Y/py7zw6mUDSF09743/qkl3061L2Ia6FV8TBIacOiAaZEwLJiGckLFCOZEOggxpji8PLK0E2//dzUrX9Czb3vs593njngYFMdroaaTGDFwtM+hh6qYM2dg1BqRjrII5kf3O4bhbg9uNmsvXLXlO43pW3BE18tvfQTtVrYif23VgGIc1BEKJ7+5LfEQtBCPk/ChWriqRcNCIGVBYOhdQLsjawJsWHZZgyuLcNFBh4Vk2YhsmDE9c9h0eEsUw3k5l++a3j9oxs6wp9NjE3Sef5Rzzql8NhX/6S27wlHlGOOTGVUkVaGlUnNvRvTDDO2dJYAkUgXunzvzss+PzCcYStTsP7C0KUub85LXvnFuGYZYD+Gg6cCRGsiLL9tA8R2QXRcJ++YntvjQPCSseSKTG95NYZu//M3pgvM3GsUQCZo3Ycs2rfr+JNPqNXCSBP5bem66/Pg2ilmlZbuahRRQrU/xqMPrsPmlaNAWICiLnhKQLANotB0tJVKCgL90tCDgxvvuOxC7O1123mrv8+hswpPvuCbavHTXlZxCrrSHxUB35IPTqmvpR3rcZMgJCWySmKGMqpr8P7K8M2//eSUx5lnY76e+ZwXe4uO7a5UqiGTCnxVAEYMHr11DVAtQCkPjKjNftoK0G/M9OfUQLFEgW98ffvFH4mGN1c71n9rPYA0jtrnjKef53XPRFQeYaU56a8f7zk0TahJCjgYEbTWoJrB2qX9WLtsALWyhqd6wDrld2OXDrRUDedCAHaIZhdtwPf/7X9r5ZFor7X+OXRfF0omOOlFL1GPff0v4mAW4ko11LB+TIEPADoboiqNjoxWVuTGwNDknmuOIxSLgb79rx8Oh/sr02L9g0DPfcXLv+xiy+TYh1bQcYAHb12D0X5A+xrMUTKqu631n8gjGIcNSpIyYUMxGEr5lY08dMefvtyx/lurAIggzsH4BT3z9KdeUIMFIL5F4la6HFs7NcKuekcXCYFhIaSglcHouhBr79iIkY0WioowOpkEJCwNgFAoHV0tYJ3Mg2Mdm57yKrv5get+Ngbt3SsEv1HBpwjUc+TpT1KPfe33awseu6gWVRnVMosyAYtXp9F2otAM8FPT3s+3VAsDihgx+aavvBLVey771lRd8ayXYcHTznxBYfHx8yqVMHKK/II2WH1PPwYejaG8QoMRum1IMkmBpWR6SDLZKccFzRSZwPP13Vd8ozqwYaRj/bdSAWQdf10HH7KgsPiI/SpRGEEluf/xY/1UAYiCIwfSDFMpYOP9ZaxdNgiJPGjTBZfW8zdN7cgeDikwpd1coqwfGMOr7rt8eNO6ob0Owa1vWkFpvyMWlp7w2u/aQ59y5rB0QVVGIhD5UEZlbn6dSkvGaYoZZ7FI5AVFX9/yh09UN60YmLr1F/hd3f7+r3nDj+PYcCwVE/gFjDwYYd2dwyBd3I4EqwSChdUFNaOy0oY3/vQDHeu/jR4AAMx+wpNezF0zWUZHmJQe/7bXhR9gcfCpgKif8fCdGzC0qgYPAUQDTlJwL532K3kG/7SYR6ABWAjI+sTGrbvv9wkrlN47Snxz7r4p9vhdj3/lO9WJ535uyJ8HCUdCT4Z9R56fCH162wjY0jDbdt4TQSBkVCncgOrdl31l6qeeZI3mn/a053iLT+yORsthySsG0WbC8ttXg2wXxJMxGPIWWMAnAQPk30CR7/nGf+CaC4cGNgx3rP82KABJmXR7TzrlJUo8pUTMeBuJshHMaU2/rz0Mryxj5a0DqJUNYEqI0pJOYp1OAHbpM8kz/FCDBRYCBkHBgcublu/xWrypWSe598GRZzw2ePxrf23nHX3gcOQiXdmsNCGIUcjRZVNmxVEvBsoU8qTspUS64Bv//n/8eHjjFKfi1Md8+WqfF7/ys5EDs676ys7EI7dsQFQFyKcE75l0rI9J4wCU3kaGQR82qOieP382+33H/m+tByACr7vX9xYtOjWOK0zKqAQtbp3RlvCvWxGwIgTiY9O9Q1hx9yA4LkIpL2lxhU47faUeJjQeW9IQlAk/KQCkAUUwKAASx3uw5DfYdyBQSlFw6GOOLhz7/E9Gh575ghEYSLUaKWV8UoCFhiNAO2kixaAxDZYqJyOtNGqqkW0njW4ZUuGS339IpqzDEuR/wVOeeWb3Yx6/aLgyFBa8YrBiyQAG10RQXpBU+iVIT/P4N9nau8b1RrLsNqbdD5FfNL6746KvDK16YCVIbf95DnukAgDQd9jhh/jz9jUVduPPamcgJgdoRsl2YfWdI1hz/zAIAUh5yaCGDG2qW7oJ4jeFFBX2EsIPKMRk9rwn2GTxBYVSTyE44vHP8hc/7X9rC590ypDpg9RqkcejxirPFyGIM6m+4IbF3ybr6YBkZJZ1pVkmWPbzSzesemDllLjxUuTfFIpmwbmv/UGVIy5o+EMrLdbcVwYZr5GSlOkbvlmfFUgMhoEoT3VVV3P55j9+VGQrXKHOGqsAek448anSPQMYGIKklVfUysVPgCIFPy5i1ZLNWLe0Ao2edBprYtVE2hCCtFEE2Yj7pBVMAwRE5AM9+x0L4F+yJwg9UdKxmCLWplAyM4996jnB8c+/cGCfU2YNwABRJaJqRWmID9Jg5YMcA2LSOgnOKRCqQ1+Tt54J35LVBe6zG03l1oveydnU5W10lrPYf8HTnvE8/8RT51XDSqgrfvDIHf2gyAf5qPf+txXirWojl/rtlGYasKhYUL656Q8fC/vXDHVi/ykqgOLBi09zoqBYjOj0Ftfj9rQDjwQFV8CKJZuwYWkNWgdwHNW7uSRFp5ocVqKJtxkxRBFExA8dofvQJ/y3uv6X32Bh2b0eKuU2tiBXmYNC37ye7sOe9AI5+qxPVhcce+CA9UFhHCrUfKs8n0hgxUCJALaWeESkE5er3uY6kQcg4/4sUIA4S35gSsv/8s/1K+99cMrWnxlaezTvnJd/RpzjojP+0nsGUd2sYDyBE4wJ+xp2gKYWo1MCKiuQKpRX8siSP39hj8eMtrcCMF1dhZ5FR54RxyFYKZWRtlL6D8dJD0BBNNbcOYwNS8tQuiuZYS8qV3MudaQ/GcnUvlOwqVCVDOAYCqTE1aKRuScf2Pu4l71j8PpffLXR5aWa4KPJ0IXvMLe+jcADQNAzs+jve/Rifejj36EPPPV1te6DUYYBR7XIcGyEJOAkVZK6+AkhSgKJprX8AMBqzJ2TNkq0AQZKIw5WOiVhLXB3vNmM3HLRmx1Pj/Xf/1lnPq/npMcvDuNauHFVFGx8uArPFOHAACe8fC3lSPVpyGOTAKoNTMi599XnfSf+DyP0isbnG/7w7nBg/WjH+k9RAZTmzu3R+86fG8Yxa4Hi3Ky2jKFFG4ON95Sx9r5BKB2kDR3pCFCiaREoBfGrztjiqa/7ysyovGn0gev+YEc2VbINIOMJ4Rg+exnfSNKEqESLiBFa/M8GxtGihIxf0F7f/L7C/EUnewee/Eqef/SL4r6DSlUKUGMPYiVSUjMerM+U668CA6KniJBPsNha8ntNaeW1t/c/etey6bD+yvhq3rnnfRM64tom9lfcuRkeF5NOzknG8XVAcIuvbWVLZrAiU4j6Ve2ev/6gI77TEQJ4htgLEsknaaortyLwDKG61mLVPaPQ6AaD00kuGard2CC0VfuJcvKV8rwKmyGaabue8r6f9ZyyGm79sit57b0X8eYVN+toZCOiiq1uWrHB1qpx3RPYGmM2Ue58PFe6zazC4pz9Zuneed3onXd0cd9Dn0/zjn5BOPPQBZHfi1A8hOwBcRQaqRkDa5jgMzQsCqB6fcOWee63Hihr+VkZ7qEhE9352ze7qcb+GfL/5Kc9vffoU/eLR+No7d0jvhvxoYwHhwjEYzv8mjIA2+xt1VdkgqJPd/zmy9HmNcOdQR/ToACCWXP2K6gANWbLJD7qI5gSfI4rgtW3b4KrBSAjICdp2K8hoiBkm5/XNnrnzIBWDIE2w85Euvtgn3sXn6EPecYZvgtBYqFcDaWRtZt5cO1NqrbpUdhwUCojD7qR/pXx4LoHpdy/ScWVmBQREZTYOOY4suwsg4i0V9CkjRFhdja2gIC0r71iqeQHpR5nXS2KoioLRBnfo+KMWTRjv0P8vrlHi989R7xSibpnHx3sc8gzpDgToSpiiAIIK7CLrauyJbDRqCgQBY4K6cz6OLVmKi1+moJAbAmKEEno1MVa+D2me92/79607N+3TAfyr7yCOuTVb/ipFDSvvW/UbHg0Avkl2NQrSkg9t09MnvYyqFJ1A2q3/PYT0oIxdNY2KgBv7v6Hu4KB5Qgea1gkcb2jGAUUsfK+fgz3A8YImBNQUDiz/Dymm0smYW0bGHVqlVIvwDJA5KAIvjgHRDXrhGwFBkIa0IHCrNmzaPaxZyqV9CEQERRHUBxC2QgqrkHBJcrExXBxXLEuGlKkPOMHs5TylYiDi6MKA1CFoOT5PrTx4EPgWwcmA6gAlgys9hApDw5eqhgtynFkxTqbOCCxIhJDAkNZbwUUKM1dMylATAMQFWprrbdZMKThHiN5OmDyILC2W1WD6m2/fUPsWDIS1alY/3knP/6UrhNOmbtxczVcec9gQPAhnLD5QkyC+7QCljTpKKx+HZn7T3XYUEEEkVf0/WDpNb8f7l850In9p8sD2GfukawVVCxKoOCIAEQwSmFkVYSNy6owVIQ4SVFlnlalWy8KIsoBXUmDEJRnhGBUHesSiHMsIgzS7OAghHTMpK9gAiO+UWDHEEAprUAoAShlmzBJVQKAlOpziZitMDEl2JmBIjCIIcKqxsyIwKgpIkAxFEgbEWXyAFfdImX1+jke/O1i7ceAbIkFZu1BULHKzPFLG/6+tH/pv2+qpyS3+RkxSGk68Lzzvmd1wCtvXudHQwZUUKlRwLi0Y1O7qoRc1hMLS77yowGUb/zl2ztiO60KYM5BVisQM0AalOb0deRh7QObgLAAeARO2y9FZFoesoiklWEqVyEmKQ7Bjc3UFOYTBKISDmmCJq8O4CX7m4FkuIRqZCYao4QpeWuauuBGVxLBJOkPSpB3cSCIIlJIOPVccl9EUrQ+sbWU+NwTC8C2Drbcyti/rmSEAdK2R5UDuf2itzlrZWrIf9KXMf9xT3zsrKc865hld/eHAw/HgfJKcGJze2J7ZVwEjsV6BW2CZZf/btPaZWs7sf80KgBVLCqmhJQDBChhGG0w+GiIkQ0hlFeCQ5SAfE2z2qYxcB0Tz6VlndmwCJIkuySNTLLU880EwKXDRTQgXk6RCBSTSjmjGg3NSceRytqZMwc6KVN2adyeUqAhBmWdzCAw5anR2wk3jfPvScdG24xqCgGeq1lXmOWrNVfcPHD3v66cqrCIJG24B7z03C+OjILXLNlgCF2ITQRt1VbjsFu3MwQkFqx99twoqrf+7r/Qif2nVwGI1mwsYLNefXJwNYW1y0ZAsQcyqRBy0vefIwTAVMs9G5WGjc1M9bxwYrVENaeDMte67jVIbsRW2lyDurJoTVNKo7km/c5kIlGjxj5Xdd5k2eqXSapOtjkWpW6tdR+HkquNEG/t5NqsRl7S2F8kuWMWRVsyUSBL/vhu65xA6cbE5a22/ilN/BGHH9j3+NOfcPcNG6PKiO+bgoJyWamSNN8f2cLVNtUttHsBo6nmgcl6Bc/3H/nXv4ZWL1vZsf7TrADImKAxjDGGpxUG1kcobwqhVSll5UmmuoC2/wm1FwLKCVMDRKO88CBLJ9IYmvmJYnBOOxyRRBUtO3g60nQ70lI5lqDX91f/697ygzdcP9XYP1O6B730VR/b2N/F6x9cCc8rpVMddsQiiDZs3Cjsrb98S7IHO9Z/ehWAV5jPIJAoJYpB1mDzIyFg/aRQWFTO5RUIJj8bcGKhnuwmpLrlbTY1qTeQzztSGxhpgrxkI0edwApJ+7KMNUjjyvMklAPxhBucpjIIg5rH4rGYqItGA3frz18f1WoOpAFMzfrPOPjgufucfvZr/n3jegsoHyTb1QBL3kMTtrpQMMHDV1w68Mht93es//QvJVoHWU2NUgrVIYeR9TUQabDYtDCItgnhFZEG2DdlfCBvkSdrmWmLfyfSIFKJay+Ncx7rBUzm2PGLUsIVAjMVSn7XpjsfrT180831DsQprgPPful71q4rorKGGX4BjmWHsDUlreJkAy0KD1zx6bHhVmdNDwZg4yEFAQnDKB+b11VhKwrkAcIqowDKxbhqMruyOX7e5g2TL8FV7QU8Gy1F0ub3adpPNT6rCRMgqiu3huVRee936u69qDbn13h/fRjmOPd1vBi6jmGIAVQMRmBLOvbtnRe9qxZFbuqEH4KuuXNLPSee+a7b7u63CJQPp1PAlestEMgKm9oXTjZ+HscTytcxEABoTsBmElaB8bvX3Hh//7J/X5/w/3Ws/7R7AK5WWZ8CZyyxwuD6EexNKOtYi789rTWNOaYeJTswNJNXMF2DSyvl+67683RQfQOCA5/7sreuHp5tqhXhJMNic2HY9Hs9SZZFQ8OCxUQlT5S99VdvsVHEpDrWf7soAFgLJQylCPGoQ3UgBpGGtKGY3lrwaMe5wRML00RhCO0Qt5KmjoVM/PlRSUfK3frL19aqVTuloZiUUHkFPTM8WfysD65cGbFnjE+u+Rry/flTEnpqPhKaWGbtKdOz/pbV5eW3XAdQCtR21vQrAGdBAihFiEZixBXZQUKxYxezNKz9TthL02XxmzwXUFIJqckvDj0Ulu/5xx8nHZpMaP2B2aee9pwN0YI+qrhII0prI1TaDLn9cA+Cg4UX+dqZ8LbfvDGsVixUB/nffhhAXCNKG3+iAQd2gDIEYkpivZTcc9d245P6AUJz91m9alFobFw6+aaF7XreW8ZUWuJebgZEGdZ62vi45+IP1MKReKo18sIMbQzxIc/47FBZg4z1rXi5/A/V3fWt++CM14FbMID6CFNACUjAMIHvb7p1/ei9112exP4d4d9uHgD3D6wjMGAJI4Mhknz49Nd173KWVmSHhiqZ9zF1zKEx6UfBMrQxxYH7Nw3ddvH/TRm7UUns7+9//KHDM09dTFEUMUjJlnjIpy9KgrCKCjpSuOknr4iiyHXy/ttZAYQrV91EbAGnOawIQCatLktbcoiwOwYEMpmx0rQ7KristkHAQlHB91Xw4BVfjCvD8ZRi/5yMe8c/98M10wdBVLfOWYp0eynG9AtYvJLfNXjfcPjgTVd3Sn53gAIYXbniJhfXgEiUDbmOAO+uHsCevZJGqYQm2zF5xu8aecQO3/aHr01ZWNLQwV94zP5Y9IzzvHLVggr+dldoac02EYGEbFE75W791Wtq4RTBzM6aZAhQrYzo2HKNWXEcQynKmnHTm89o7sfb2aUv29vF3l4nqJqOhFOBJiHyKvcyASkCKQLDiwoFDfPAnz6RDPmcqrAk4G/f4175w5o3G4waFEsK/Ekd+BOoMTx+W/Ut9ctmCDloSfortTgmPzB+/z2ry3f945L6BKnO2r4KgOIaea6qYgfETnZ/o7+DY/sdav3Tqj8NByilemobVPWuS78+dTOckIX48xfPqx10+hlcq0REYmza6rs9FGuWjWEiKHGwMNYYUsHyK78exzXuxP47SAEMr1k1MPrw0nuNChSzcP6275bZwN00tp/8YjBU1FWAr+7+/edGNqwamHqNfPLEg5Nf/umyPwdwEThrdU5rKKY1jZl9JgicjDpmpbXpGrhjcPCmP361CZDorO2rAJy1PLL8wb8TK4BbCP46a1fSbGk4Zpl1oPTA8s2D1//iI9Nl/QsLjtjXHn7m+RQORkrEj2FAYnfAVTmwqCgwpPS9f/5/tdHBMDunztoBCgAARu9Z8s+aVKFFs2S0GdToNU+LNNMcbstBzUf9deJSZh1uOaTp59b3b99DsKs187QTc0qZlwk2+XcybRWkCMIm8o0y8ZJfvrU2OhROhesv/51dJ7/yC5HpZWGBgwE5pJTlCkhxiG2hfmi+w5IyK6VcBgIoURClTXH4UVu566pvd5D/naAANt584z9o8wawpw1kLKA2YQwo0nS0vm7sz7yTQTqZ4NjlYQCI9vygsgbuviunDpSlyL9ZcPi8+PBnvFyiqgWUvz3rbqQJoxEwc6iDkuEH/vqxyuCGkQ7yv6MVABGqa9cNu9tuutYUfcPO2Uyum4S7BRRoKqudhAzlFcHOKzWWSXgIu3AEAIoCjxTd+av/jkc2V6dLWIonvPiDNa+Hta00uivTTZDNbJiuiyBqHqMm2jMzRpdxeNdfvt4Rx52iABRYBBuuuuxjmiMmwNarzeoEWanbLjKOW9d4LUnuZ5HGa5CfDDe+FaaW791uTkCLk0pNnFa7qiLQyqtsRPWOSy6cMv9+hvzPO2QfdcQzL3BRxTry/PxAWJ72my45RQAQJDJBUelll32p2hnyuVOWySxI+ZG7b/bDihLTZYQcIAbKcTIDkHJ8YCK5WZVtOOCbSPnaxNYZJ2f6monHReYUjowju6DxJHvM7+pCkz/PjA8g+xJK5ttl9Y/S8rrtYtjHEZJsOCtRDGYv8ooF31t2+bdGh/or0yMsgu7jnvfe0eIMoBwCosAkSZ0CSRYhNuY/bss31DkAuU4wCjJQUoMjo3pqa1V4118+3xHFnaYAkgdkhzaM+BvuvkHNP+1UHVasaGscCRS4vv8Jqv3Q2iZeTGqGcaR5e1NWapCNBmsVUOI6/V/yScRIPQnJ3McmCu765AlOOoJa3p+FKUT1cdlZ7EzQCe9VnWlYQeApqV/kDiJCHFd4FBQUFDmwKqpSbS3Cm3/7oSn7J6nyCPY5YJYc/ux3uWpoFdi30Ns5/iaAFLRYMLxIB74J7v37L9atW7GhQ/e1sxRAuiFcHHFPec3dYbH7cZGlEKgBZBoyoDJ6bVJ14v6ccI21ypJqjRydbpJeSLn6G4MzWhjB84UI6QjizCLTGKtPkv2uYa6aQMe65sk4DVtkmpNmUxBBnIOKIyiVNaDtWOHPTz5ueEgWDioq+DD+XZd+c2jDik3T5SoHx53zn+We/Q2NjkSc8SHKWFxhi2PeJ31tVJ+vIEpjjl2vKkv++P7MI5QO+r+TFEC6ovuuvHDffY89N+6a2e27EI59EDmACCwCdplwkVJKpW0iXAd3khr1xtatG2BJatgTfn0BESmldNLpqTIgMd34Lv0sZjAnbqM4V7GRHQXbGGItOxeByEEYwswpR3acmHltNFGBFPlCBCblKyKAtE5cmGQ4iDGmW2vtgxlRVNvgauGQP2PWokppPsohM+ArTDXOnvJK9awqqC47qOI7Lv5/UzfCiaU1PbOL9oiz/ktqo1aD/BoUCDYZ8bUdQdjEo1SR5xtj7v/7b4dXP7Qymz3YWTtLAaQ3f9MDN91WXvGGWaUZM3sjgseOrSQm1TlnY2YWEZa0KoyaxnMDTdkCyml+bsyPqlsUSlMBmbqQ/AbNLAY7FnbCzjE7xyIswgyRFJuWpr0lDaC5/n+N76G0uiFtPFFKK9JaQURsHDkXx27G7H36Ci/52tLR4OBZ5IRJoDi1XGNHh6stAF2TtYyu7edkM4hYnFXGN8Gj/75h/dqH1kzdVU7ud3Dyy97levYtIRyNnFJQIgAbcJvr2iaF0ML/37DyBgSrinG/Grjlj++SKU4t7qxp9ABAhGq1Elerlf7d9oqy3tVtCGY3928eLFaNo6JRgpin0vQyBV85F0oJhDT32n6EN/30fDdVXvxUefg9s4v66Od/slqzVgl83mHCJ4BIxMUZxr/3jz8dWfvgmg7yvyspgGTI3LiRr7S1JY1IuV0T8Za2VruBMm23uGytTaKt+FMiGL0nn3Ounbt4HkfVSIF83gEYwPjzEwQiZFVQMsVHrrxiwyP33D9d1r/0mBe9PexdoKRatkK6QTpE26sisqHUmAgzeJMKb//jBzo2f1dTAKkSkK17rONTQW/FZ0zZ5dyaT5FWqyjQXbMKdMprfxIysxIxJDophSW3Ax+H5LIjgIC4V0YM7vrj+xlbPz6snfX3umYGfMzLPolazFrIT1x+bvtyYDqSAkm4RASQOEtBYEorrrx+w9oHV3WQ/52/VOcWJPFncNxZLw379jeqVo0ISgkJiGwaw6YsPJTPR/A4fQ5bGh/S/J6G6Ge/UwA5kCNLvmcKK6++eePSm29LmHGnav2B4jFnvdz2zPNdHEcius61L03nwOkYeN6qsSjU5F5RvZhLiBIwWRF3xyNq+N+/fLVLR851VkcB7LyVWiAqdGtz7PO/5GLLIPhtQ9ftPJQiXxalyIJVwXbrSMV3/ekdjqfI1Jx6OV6xx9MnvuQ7cRQyEQduOzz+fEVoEh/G0BgBxFkploxZ+a+/VB6966GO9e8ogF1BAyTW/8innmFnLZ6ja1ULpVQjHk+58LZnYizPtZeM+IIIrGfIdK++/u7hZTfdNPU0WXKd/qGPf2J55uFGrIsEqin9OhaD2MZvqpeFc8IqKQaKDZgC7osGFd95yf9KPsborI4C2GnCLwxdKGpzyrk/iq1jh0Y35I5eGfOuIoZQYLt0ZGq3/OZ1No55arSsifCrQpf2T33lDxzHDGKfySQ5+XbewpSEM1/MxICysBqRKSjjP/L3S4eW3rRkylOLO2valtl75V8B4lA44PhjojnHLEB5JBTlB4LcPAFQOksw3dAy9Yq4TJappcEy+U4FiLXGK/qy/K+XDy676eYpW3+lAHYoHfPs54fzH3MwypVQyASSVmnm+f2Jct5Ou/TMhNeVnSPXJzFRyizNMFyQmgrvvvyjklNKndXxAHbiSjasPvwZ7yQwrPJUvuNxx8MRBEUCBdiCipW74/fvZubGWPRtjf2ZoQolTce/+KuR5fYYx/bxaSDQIBYmbfziuiUPVZbfdmuH7LOjAHYR6y/w5x4ySy162vk2jCyI/LYpUGq4xdtj2yZMO4S0I8G6Yo/vr7nxzsqjt9+TCLCb2nVCUFx82uky9+j9Va0SZRple3EyNM8OZFhSUZcuq3jJb98cxxF3xnx1FMAuoACSzV9Y9ORzOJjJwrBKLJj0DrX4jSMda0aKfcSqdsOPXs42lqnF4gnGobRHOPHcr8QMlh0S8jXOWbFj5QW+v/qOpZUHrv1nJ/bvKIBdxPt3UMYjOuy0d4YOCuR8SYU/4b9XKf/9dhh+KSpHPuIgxMkkZolYPM8UNty5Olpxx/1TnomXpv66j3jCabzwMcfZqBqByGRWupWabVzOv4zrUUlyYJzaBpFUuAmKGIoYLF7ka6fiuy5+WxxF3EH+Owpg13D/ART3P3axzDv6GBfXIkApEeygEdQZSs4pwGihEcIp3xa0VXLLT19pp+wqp3wHXqDMSa+80FlmLaHPRGDJj/amcTySscdkr40Qp8pEGIHnl9bfvjJ84Op/doZ8dhTArnXhi5786prpYmLhBBPYEczAuUlLKcuSEgNIgZUume4Nd6+t3H/1NYmXMkXkH4Kuo844o7r/k46yURwRaSVC9Wo9yV3vZAW8fXpU6gy/yWcZiAQg60U9FCl322/eENdqrhP7dxTArmD+k7jYFJTs/9jzJY4VKfIbvu+OcFGlngNMym4jOAUbqEjxHb97m7UxTwn5r8f+hvTxL/xS5CwT2Dj4UG0s/3Rdc9p9nVKAxez74nsb71hffuDqKzvWv6MAdpGrTTa7OfC4Rarv4AVs4whCqk57TrLN/PdblpAG63C9BkAEgGYYbfzB5ZWRu//xp4anMLXY3z/mrDPs/JOOQa1iATJ12tWswpEYQlsOyxPMonGMtf4WjTkRBJ10lFqlSNVu/sVLbC3sjPjuKIBdZKWSXTropBeLKQKWdgokndl/IYBFW6O6lTxw8f/aWsVOaSpOKmhescfTj3vDr6tOWQIbAVJ2pR2CcbAyxvjrbrs/fODqazOPpLM6CmAXUACJMZJ5Jzw3EoYiMc2DS2gHqwFmGM8Em+/dVL7lj9+csvVPwb/i4171bpq5/yxlK8xk1NaCm5MeCgOMAQmt+FFBsYrvuuSd1jlJ8IjO6iiAnR7+p8yhxV4/7j34GCsxCGxoh7ek5inPlNXGU/6jV/zYlodrU7P+CbNOad/FC92Jr/h0FIWRIvFFpqpUtqTGcgNfJGbtwzeb79tUu+/KKwF08v4dBbDLaAAAQLDoSadR35xuiV3olMrV/avUgqrtAAJILmZOa+UFYDFcRBX+hnsurU/NmYJy015B9T717ZfFXi+TZcXipRXPuUk8LRhHZt0pxSaFs3uQHvX4vnElCdCXzYZEvfuPSVmtSMndf36fjWuuw/XXUQC73PLmHPI4gQ8SpXbm5bMwQ5NfGHq4MrDstmsz5TAl63/4aU+p7H/aUa4WWwVtnJhJC+BEbv5Eio04aWISJobpMt6GZY9Wbrv4R52a/44C2NUAgCRGDWYvtKLSvnvBlEdsbbMGAGulVDD44H22OhKlUrhtws8O/qz9evnJ77po2ElEFBqrHIiiHRNZJaXMUdGDMg9d9lmOQ85qETqrowB2jfhfBF4h0P6CReemYwXMTh0GSmCjNaKNj17iWLat6y9l1VGer8yZH/hT2HNQn1crK4inrARQOyD3zqQAMCtPGW/gwc3h3X/9SQf57yiAXXOZQLHfV1JiwTDQ3Br/70BAUMAggS0PLsvH8Vsb9xOA7qe/8yvRgaefjupQJOQZZoDEpcKpGqNZpSW+F0IzIahqw1mo0qrBbLS3S/UmpwxGBONsRH5g7J0Xvac2uL7cGfHdUQC76NX62mnfJPNBSe0SW5T0NrQgNih7u89464crJ73+AjO6MSTSPkM1in2yf3PG+D55JdOc/mvH+0xQEkMjgvUKpmtkBdy9l/2yQ/bRUQC7YgyQ/H+pt8v5PUo5thCBox1/Ho1RiTCWATNv0YsTEsJJuswZsi6CntPf9O74lDd/TI30h04VA4sCskk7Al3vbETqCUzucavG++qvb6YjT3gMGQINJ15oCp5x91zy/tpwf7Vj/TsKYNeNALrnLBRdBIQs7WQrRQTlHLNacNTzij09waTCAKUTFmMi6n3GOz4RP+HtX4jDWsjaC5g8aIkgRPVjPOLutt5EXbq39PrMA0g8DC1kukce4tqSP/5fR5w6CmCX9gDgdRWVMGJQricn28yS47XbDt+fxtxCGlAKRFqRtVGl5yDVdczTXw4RkNLtY/3s9+zg9+5TmnHOJ34ZnfLG/43CKCSyAdeLixKugSynT9S4vqa5hbnKRxGV40AAmkej55UkA+KAFBtQBBDHoQqMkfuu+FQ0tKHcGfPVUQC7tPyT1h7aRqiSDsLYcackRNAU+aM24PCoV3+60DO7JM5ijCeQDEkFAARHPu0xwSu/uzI+7OyXRdUoUioKBMlwD2aeHIGJSFtPQ+qEHhO+GRCGkAKTButABeFGRPf85SsdUeoogF1fD6QmltBQA5INsADtUK56EsApo8DDCGccNK94ztdu7znklGM1gTILrQD4vXO6ikc/84ld53z+F/KCL95S7T5wVlStWgJ8JwbCWaw+FnzLx+3UolTaOvgTXb9kxKXpvWKOAg9+4f6Lv1zZsKK/M+hjNw2LO7dg5ywhSanBAhVJyHbu4YtLZ3/lzsK6e26X0c33KEUaQdeBetZBT4h694cF4GpRpMQZ1mxICIYN7CRR923uBGx9H2kAwloTeisropGbfvOhhpvVAf86CmDXDgUIlMSyTAwRgpLctmVJwbNJxBNoH0zQFrGALPdOkJQWjJxScDUuk2+x4LEnaqVOrJ+Si0GVMCQ4QypN83Hmw6RluDKOyZ6KQqA0dyiqBSfRgLAteOS7a35wbnVoUyf27yiA3UT+xRGxQ+sYy600idPlA7SoDKOUOF9qo5ZJMUQUEUEpZaAoEDH16UEiAE0nael4c91zIGlCaKKgXWi50K1KK69aMnjHX3/TafjpKIDdwN9ONqirDG8suBiASdBySiycTFq0G3RezRZ9SrFA/bMFBChj6h+dnboIKI9cCNUHiU51bmHT5Uj+n9JQANTICjhdsDN4IChf+/0XWmtlSi3MnbXT114FAsbDG1ZKXAEU+UDSAis7/fZncFy+HXnswZyC9JPK02+dAlDp0VYZUJIWTKYWceQFXqDu+u3nqqvufqTj+nc8gN3FBUj2cjQUkkRQUIrgwPBSXv60LIiyWoDJWvYGu2/2epm04Oc/JRVmkTQPnxdQ1eSf5zvziWjKGoxVG28pFWoCJ9dFAsUxW69XdW1csnbkuh9/sMPz1/EAdjf5B4ejEYbWLFdagZPKll0oSpG27nxG4CE7uFcpu3EKFkIGlkrRTDVicO23XhCHFUudfv+OAtitNAAp2ChibLj/V1obMHk2s6JEO5IWvJ3FTa058jX4W67d3+4kn5QQl0I46ipI4N32o48OLrvxZpCa2sTizuoogB2/UkrwcPNaTQIBMe2y5zl9Mf7WK0rJfa8Cg5i0Ut39d6wcvOE3n9ppBCqd1VEA0xEHjNzz959RdT0TKdNs7BKcPamjl0Y/POUPGSusU+QQHDt6q03t/g5QjEh5/YgtoAgaDpotQH7Ux5tM+bLPPT4Ky3EH9e8ogN1U/hOXtbZ59QBtfvR++CWT4Oo7Uth2VcWY1vgLQGJgOAIUw2pd6S5I4F371ReNrn1wdQf17yiA3TwKSAgy/FXX/8SnmAGKMKZjbi9UAJIy/CqAPQvWBIeesOQXS8HtP/j0xtv/9vuO8HcUwB6zRu/5+7eDWr+CIkPSiHn3zuHVnFN8DM0AWEVeQEHv0l//duCf3/mgdBp99til967LTVphXWU4LM1deHg897hjYaNYlGhRCkqSMuEEC6B6rR3VjwwrSHvuUQcN0PhFvriH2kbc+UOaAYFtnw2wLQ6RZGk+ADAgFYMcW9/r9bo2XnX/4CUff7qzMe/ILsnO6ngA23vbQwBEt//+A54dVrHS0FKD5hCOGo0vzWh4q8fMW46pd9WQQrju8gsITAaGspGEXsSFPlPceP391Ys/8hhbC22H4qvjAeyRXkA8vGmwb95Bj3H7HH0URxwZkHbKT5lw6yZyjGhniH/dUtMYs9riEdAYD2Bi9bS9LjvPBpTVHiYchUQM5dhq33h9Q/cNj17ywaNqQxtHO4h/xwPYo72Ayk0/fUtXvA7sBUzkQBKhUWwr9XHadXZcToVnt3WJJcnsp4pAw8HAwsGzulA0s4bu3lz78/sXRQNrhqkD+nU8gD3bC1CIRjaPeCSr1SFPOieOoxAqXxuQ8QYqEAiKVMqYw6CMdHMyeoDahxM0SQ9g65UNpfhF1j/o6lZfgZOufqXT2J8BcKS8Lm/W6J2bRy/50BHlDSs3kupU+nUUwJ7vBABE4A1L75hxyAnnhz0HzERcc1Ckkk7YPCe+pIN7pCGU2yCYO0YB5D+jFYcgiCZoiaABMOtQl2YWZq3/17Lh3//PEdXN6wY76b5OCLCXOAGJVY6jmqv8/Sund7lhpbW2WiwrEijhehagMbhTcsHB9jqtqX42Q8RBxDXy+2klo5BAJ2PROaausBiYYP4jF19d/tNHTwyH+sukOsLf8QD2xlBgeMOgP7j8suKRT31L6EwNwkaUAWUkHTmFAcod28MDaEkFbrUHINwM3BGBEgohEBRIYMX41ONbr3T7dz+18bIvvaZWLUcdtL+jAPZqJVDb9MiqQnXjHf6iJ70qFK+iSDwIQ7K8fjaLT3Q6lDMTrpasP02EBWROF417UEr5tYXYBW3rDJiTmD/FHUgBWhqgpYAiVSh6vdXlsfrXF563+YbffZtZpCP8HQXQUQJKIVz7wP1dmsvFQ05+DtuwEsPTBFCTRVa52JpQh9q2aNon+QLaqkSg1AG+rK24nrqkhPAURGDF7DkTm67A71597ZLqJR88ZvSRO+4GtS1H6qyOAtg7dQBIIXz09uuLPLpaHfzEF9WoEJOrCSUpgNSSyhgBbEzgQR19H9cjaKoTkDF1A1tWAPnJPahbbhJJkw05hk+yIOZI9AzV5Q2Yrpu+818jf//SG6LRgQp1cvydhb21/H0Sa8aRpz3ee8b7rx8O9oOrjoZCHAgKicyR5AprEsUg9Z6C5kKhresUTlJ44wOB0gLSCbK6hYTenFIGL4EAERljSgWl+obuD4f//tVTRx66+a7MO+gIf2d1FMC4dyVBw4vzDp5bevLbflw+9Iwzw9BGno0UaxiRRFAhaJkwnPIDtPvIcRRCK8WASDMAKOJaXzDm8WlxUBAwCCI2AgKli4Hprj4C/74/vKe85JILRwdS/n5IR/g7q6MAJqsElAL1PPGVbyye/OZvD/gz4MJyRE4ZIVZOOYi08Kpu0eSrJoWQCbXkjXpDAyQWfxx0kSDQwmBoQDgiY3zte+gO+yF3//6jldt/+8Xa4PrR/PV0Vmd1FMBWKgEA6N73kAX+aW/7gTvwiWeWuQQb1UIlVQPlGZZWL0DG3uGW4QMNZF41e/SNF+Ri/mbeHkKKOzBbQDPrgil6pILKash9l/xPdM/fvlvZ8Eh//Ro6Vr+zOgpgGrwBgPqOPu2J3mnn/6E66/g5UWQQ2tjCRVAEI61YQL2Pnsa4/JkC4KbmIqmX4GZ/r9ciZD87a4U8hvF8ZTQKEqNYXg19318+MrLkki9XB9eMNCmQjuB3VkcBTK83UOjq8boPe9zjcdRZn+D5J5xe8WegZh0QcwiKFQkZLaKAzD3XAEkCHmb5/hQrkKYMQooB1NsMhCHMrIkVBBrKiOlWWlmUyqug1yz5fXT/ZZ+N191/T3VgQ7lh8dFx9zurowC2tyLQBOo94MiDe0563sei/U54Va37UJQRwDqCsANczMJiARiCA8GlGIBWdU5ixSxQdRWgWCCarNLwQRridcFXMTxXgQmH4FbdfCmtuOkn4bLr/hwNbipz/rw6rn5ndRTAjrhraeovRwzSNWNmUJi36BB/wRHP8hcc+9Jw5iEnVL2eQLwehOSBoZNRZMKNSUBESXtu6q4rJGy8SmpAbSgytlxRmx66XjYsvZzX3fvPqH/F8lr/6hFpVUgdwe+sjgLY+R5BtjytqNDdV0Spb8asI097aWnh4pePxL6pOc3WC7qU789RxpQAgqvVBjgqryNXG/VJEFBcHXnw5gvLD970T+WqNh4drrnW71R6bM1/Z3VWZ3VWZ3VWZ3VWZ3VWZ3VWZ3VWZ3VWZ3XWOOv/AzGo1Q0ZlMnoAAAAAElFTkSuQmCC" alt="Digi-Tech logo" class="w-full h-full object-contain p-0.5" style="filter: drop-shadow(0 0 6px rgba(0,243,255,0.35));">
                    </div>
                </div>
                <div>
                    <h1 class="text-lg font-extrabold tracking-wider bg-gradient-to-r from-white via-slate-200 to-cyan-300 bg-clip-text text-transparent">UNAI.DEV</h1>
                    <p class="text-[10px] tracking-widest text-cyan-400 uppercase font-bold console-font">PORTAFOLIO HUD UNIFICADO</p>
                </div>
            </div>

            <!-- Panel de Personalización HUD (Sonido y Matrices de Color) -->
            <div class="hidden lg:flex items-center gap-4">
                <!-- Conmutador de Audio SFX -->
                <button onclick="toggleAudio()" id="audioToggleBtn" class="px-3 py-1.5 rounded-lg border border-cyan-500/20 bg-cyan-500/5 hover:bg-cyan-500/15 text-cyan-400 text-xs font-semibold flex items-center gap-2 transition-all">
                    <i data-lucide="volume-2" id="audioIcon" class="w-4 h-4 text-cyan-400"></i>
                    <span id="audioStatusText">AUDIO: SINTETIZADO</span>
                </button>

                <!-- Selector de Matriz de Color HUD -->
                <div class="flex items-center gap-1.5 bg-slate-950/80 border border-slate-800 p-1 rounded-lg">
                    <button onclick="changeMatrixTheme('default')" class="w-5 h-5 rounded bg-cyan-500 border border-transparent hover:scale-110 transition-transform" title="Fuerza Cyan"></button>
                    <button onclick="changeMatrixTheme('matrix')" class="w-5 h-5 rounded bg-emerald-500 border border-transparent hover:scale-110 transition-transform" title="Matriz Esmeralda"></button>
                    <button onclick="changeMatrixTheme('void')" class="w-5 h-5 rounded bg-purple-600 border border-transparent hover:scale-110 transition-transform" title="Vacío de Neón"></button>
                    <button onclick="changeMatrixTheme('solar')" class="w-5 h-5 rounded bg-orange-500 border border-transparent hover:scale-110 transition-transform" title="Llamarada Solar"></button>
                </div>
            </div>

            <!-- Menú Desplegable Opaco Militar -->
            <nav class="flex items-center gap-3 md:gap-5">

                <!-- Control de Acceso / Identidad -->
                <button id="authLoginBtn" onclick="openAuthModal(); playClick();" class="px-4 py-2.5 rounded-xl border border-emerald-500/30 bg-emerald-500/8 hover:bg-emerald-500/16 text-emerald-300 hover:text-emerald-200 text-sm font-semibold tracking-wide transition-all duration-300 flex items-center gap-2 shadow-[0_0_15px_rgba(16,185,129,0.15)]">
                    <i data-lucide="fingerprint" class="w-4 h-4"></i>
                    <span class="hidden sm:inline">Acceder</span>
                </button>
                <div id="authProfilePill" class="profile-pill" style="display:none;" onclick="scrollToSection('auth-section'); playClick();" title="Ver mi panel de identidad">
                    <div id="ppAvatar" class="auth-avatar">U</div>
                    <span id="ppName" class="pp-name">Usuario</span>
                </div>

                <div class="projects-trigger-container" id="projectsTrigger">
                    <button onclick="playClick()" class="px-5 py-2.5 rounded-xl border border-cyan-500/20 bg-cyan-500/5 hover:bg-cyan-500/15 text-cyan-300 hover:text-cyan-200 text-sm font-semibold tracking-wide transition-all duration-300 flex items-center gap-2 shadow-[0_0_15px_rgba(0,243,255,0.15)]">
                        <span>🚀 Mis Proyectos</span>
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 transition-transform duration-300" fill="none" viewBox="0 0 24 24" stroke="currentColor" id="dropdownArrow">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7" />
                        </svg>
                    </button>

                    <!-- CONTENIDO DE LA CONSOLA DE PROYECTOS -->
                    <div class="projects-dropdown">
                        <div class="scanner-line"></div>
                        <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
                            <span class="text-xs font-bold tracking-widest text-cyan-400 console-font flex items-center gap-2">
                                <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 animate-pulse"></span>
                                STATUS_SISTEMA: ONLINE (5 ARTIFACTS DETECTADOS)
                            </span>
                            <span class="text-[11px] text-slate-400 console-font">Investigador: Unai</span>
                        </div>

                        <!-- Grid de Proyectos en el Dropdown -->
                        <div class="grid grid-cols-2 md:grid-cols-3 gap-3">
                            <!-- Proyecto 1: INVENIO LABS -->
                            <div class="project-menu-card invenio-theme cursor-pointer" onclick="scrollToSection('invenio-section'); playClick();">
                                <h3 class="font-bold text-xs text-white flex items-center gap-1.5 mb-1">
                                    🛡️ Invenio Labs Chat
                                </h3>
                                <p class="text-[10px] text-slate-400 leading-normal mb-2">Buscador y Chat con IA.</p>
                                <span class="text-[8px] px-1.5 py-0.5 rounded-full bg-blue-500/20 text-blue-300 font-semibold uppercase console-font">Inteligencia</span>
                            </div>

                            <!-- Proyecto 2: PC SETUP -->
                            <div class="project-menu-card pc-theme cursor-pointer" onclick="scrollToSection('setup-section'); playClick();">
                                <h3 class="font-bold text-xs text-white flex items-center gap-1.5 mb-1">
                                    🖥️ Setup PC 2.0
                                </h3>
                                <p class="text-[10px] text-slate-400 leading-normal mb-2">Compatibilidad TPM 2.0.</p>
                                <span class="text-[8px] px-1.5 py-0.5 rounded-full bg-purple-500/20 text-purple-300 font-semibold uppercase console-font">Hardware</span>
                            </div>

                            <!-- Proyecto 3: BASE DE DATOS BIOLÓGICA -->
                            <div class="project-menu-card cursor-pointer" onclick="scrollToSection('bio-section'); playClick();">
                                <h3 class="font-bold text-xs text-white flex items-center gap-1.5 mb-1">
                                    🔬 Base Biològica
                                </h3>
                                <p class="text-[10px] text-slate-400 leading-normal mb-2">Placa Petri y Reinos.</p>
                                <span class="text-[8px] px-1.5 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-semibold uppercase console-font">Ciencia</span>
                            </div>

                            <!-- Proyecto 4: BLOC DE NOTAS CON IA -->
                            <div class="project-menu-card notes-theme cursor-pointer" onclick="scrollToSection('notes-section'); playClick();">
                                <h3 class="font-bold text-xs text-white flex items-center gap-1.5 mb-1">
                                    📝 Copilot Notas IA
                                </h3>
                                <p class="text-[10px] text-slate-400 leading-normal mb-2">Bloc de apuntes asistido.</p>
                                <span class="text-[8px] px-1.5 py-0.5 rounded-full bg-pink-500/20 text-pink-300 font-semibold uppercase console-font">Utilidades</span>
                            </div>

                            <!-- Proyecto 5: CRIMINOLOGÍA FORENSE -->
                            <div class="project-menu-card forensic-menu-theme cursor-pointer" onclick="scrollToSection('forensic-section'); playClick();" style="grid-column: span 2;">
                                <h3 class="font-bold text-xs text-white flex items-center gap-1.5 mb-1">
                                    🔎 Criminología Forense
                                </h3>
                                <p class="text-[10px] text-slate-400 leading-normal mb-2">Software, recursos y Analista IA.</p>
                                <span class="text-[8px] px-1.5 py-0.5 rounded-full bg-rose-500/20 text-rose-300 font-semibold uppercase console-font">Ciencia Forense</span>
                            </div>
                        </div>

                        <div class="mt-4 pt-3 border-t border-slate-800 flex items-center justify-between text-xs text-slate-400 console-font">
                            <span>Desarrollador: Unai</span>
                            <span>IES Benalmádena · 2026</span>
                        </div>
                    </div>
                </div>

                <!-- Botón de consola local -->
                <a href="#console-box" onclick="playClick()" class="hidden md:inline-flex text-xs font-bold tracking-widest text-slate-400 hover:text-white uppercase console-font transition-all">
                    [ CONSOLE_LOG ]
                </a>
            </nav>
        </div>
    </header>

    <main class="mx-auto px-3 md:px-6" style="max-width: 1480px; width: 100%;">
        
        <!-- Sección de Bienvenida e Identificación de Investigador -->
        <section class="mb-10 text-center relative py-10">
            <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-cyan-500/20 bg-cyan-500/5 mb-6 shadow-[0_0_15px_rgba(0,243,255,0.05)]">
                <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 animate-pulse" id="pulsatingNode"></span>
                <span class="text-xs font-semibold uppercase tracking-widest text-cyan-300 console-font">Expediente de Desarrollo de Unai</span>
            </div>
            
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold tracking-tight leading-none mb-6">
                <span class="text-white">UNAI PROJECT</span><br>
                <span class="bg-gradient-to-r from-cyan-400 via-sky-400 to-purple-500 bg-clip-text text-transparent drop-shadow-[0_4px_15px_rgba(0,243,255,0.25)]">CENTRAL HUBS v3.8</span>
            </h1>

            <p class="max-w-2xl mx-auto text-base md:text-lg text-slate-300 leading-relaxed mb-8">
                Como futuro detective, estudiante e investigador tecnológico en el <strong>IES Benalmádena</strong>, he construido este espacio de convergencia holográfico para mis proyectos de hardware, inteligencia computacional, ciencias biológicas y utilidades académicas optimizadas con IA.
            </p>

            <!-- Saludo personalizado según la identidad verificada -->
            <div id="heroGreeting" style="display:none;" class="max-w-2xl mx-auto mb-8 -mt-2">
                <div class="glass-panel liquid-glass px-5 py-4 flex items-center gap-4 text-left">
                    <div id="heroAvatar" class="auth-avatar" style="width:46px;height:46px;font-size:1.05rem;">U</div>
                    <div class="flex-1 min-w-0">
                        <p id="heroGreetText" class="text-sm md:text-base font-bold text-white truncate">Bienvenido</p>
                        <p id="heroGreetSub" class="text-[11px] md:text-xs text-cyan-300 console-font tracking-wide truncate">Identidad verificada</p>
                    </div>
                    <button onclick="scrollToSection('auth-section'); playClick();" class="text-[11px] font-semibold text-emerald-300 hover:text-emerald-200 border border-emerald-500/30 hover:border-emerald-400/60 bg-emerald-500/8 px-3 py-1.5 rounded-lg transition-all flex items-center gap-1.5 whitespace-nowrap">
                        <i data-lucide="layout-dashboard" class="w-3.5 h-3.5"></i> Mi panel
                    </button>
                </div>
            </div>

            <!-- Grid de Métricas de Inmersión -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-5xl mx-auto text-left">
                <div class="glass-panel p-4">
                    <p class="text-[10px] text-slate-400 tracking-wider uppercase console-font">Estatus de Red</p>
                    <p class="text-xl font-bold text-emerald-400 flex items-center gap-1.5 mt-1">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span> ESTABLE
                    </p>
                </div>
                <div class="glass-panel p-4">
                    <p class="text-[10px] text-slate-400 tracking-wider uppercase console-font">Proyectos Vinculados</p>
                    <p class="text-xl font-bold text-cyan-400 mt-1">5 Sistemas</p>
                </div>
                <div class="glass-panel p-4">
                    <p class="text-[10px] text-slate-400 tracking-wider uppercase console-font">Frecuencia HUD</p>
                    <p class="text-xl font-bold text-purple-400 mt-1">240Hz Stereo</p>
                </div>
                <div class="glass-panel p-4">
                    <p class="text-[10px] text-slate-400 tracking-wider uppercase console-font">Colisiones Bio</p>
                    <p class="text-xl font-bold text-pink-400 mt-1" id="dynamicCollisionStat">0 Impactos</p>
                </div>
            </div>
        </section>

        <!-- ============================================================ -->
        <!-- ACCESO SEGURO · TERMINAL DE IDENTIDAD BIOMÉTRICA            -->
        <!-- ============================================================ -->
        <section id="auth-section" class="mb-14 scroll-mt-28 relative">
            <div class="flex items-center gap-3 mb-5">
                <div class="w-11 h-11 rounded-xl flex items-center justify-center" style="background:linear-gradient(135deg,#10b981,#06b6d4);box-shadow:0 0 22px -4px #10b981;">
                    <i data-lucide="shield-check" class="w-5 h-5 text-[#050a16]"></i>
                </div>
                <div>
                    <h2 class="text-2xl md:text-3xl font-extrabold text-white tracking-tight">Acceso Seguro</h2>
                    <p class="text-[11px] md:text-xs text-emerald-300 console-font tracking-widest uppercase">Terminal de Identidad · Biometría v1.0</p>
                </div>
                <div class="hidden md:flex ml-auto gap-2">
                    <span class="liquid-chip text-[10px]">🔐 Cifrado E2E</span>
                    <span class="liquid-chip text-[10px]">🧬 Biométrico</span>
                    <span class="liquid-chip text-[10px]">⚡ Personalizado</span>
                </div>
            </div>

            <!-- ESTADO: SIN SESIÓN (Invitación) -->
            <div id="authCta" class="glass-panel liquid-glass identity-cta">
                <div class="id-badge"><i data-lucide="fingerprint"></i></div>
                <h3 class="text-xl md:text-2xl font-bold text-white mb-2 relative">Identifícate para desbloquear tu panel</h3>
                <p class="max-w-md mx-auto text-sm text-slate-400 mb-7 relative leading-relaxed">
                    Inicia sesión con <strong class="text-white">Google</strong> o con tu <strong class="text-white">correo electrónico</strong>. El sistema reconocerá tu proveedor, generará tu perfil y personalizará la bienvenida <span class="text-cyan-300">según tu cuenta</span>.
                </p>
                <div class="flex flex-col sm:flex-row gap-3 justify-center max-w-md mx-auto relative">
                    <button onclick="openAuthModal('google'); playClick();" class="google-btn">
                        <svg viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg"><path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/><path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z"/><path fill="#FBBC05" d="M10.53 28.59c-.48-1.45-.76-2.99-.76-4.59s.27-3.14.76-4.59l-7.98-6.19C.92 16.46 0 20.12 0 24c0 3.88.92 7.54 2.56 10.78l7.97-6.19z"/><path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/></svg>
                        Continuar con Google
                    </button>
                    <button onclick="openAuthModal('email'); playClick();" class="auth-submit" style="background:linear-gradient(120deg,var(--neon-primary),var(--neon-tertiary));">
                        <i data-lucide="mail"></i> Entrar con correo
                    </button>
                </div>
                <div class="flex flex-wrap justify-center gap-x-6 gap-y-2 mt-7 text-[11px] text-slate-500 console-font relative">
                    <span class="flex items-center gap-1.5"><i data-lucide="lock" class="w-3.5 h-3.5 text-emerald-400"></i> Sesión local cifrada</span>
                    <span class="flex items-center gap-1.5"><i data-lucide="scan-face" class="w-3.5 h-3.5 text-cyan-400"></i> Verificación biométrica</span>
                    <span class="flex items-center gap-1.5"><i data-lucide="sparkles" class="w-3.5 h-3.5 text-purple-400"></i> Perfil adaptativo</span>
                </div>
            </div>

            <!-- ESTADO: SESIÓN ACTIVA (Panel de Identidad) -->
            <div id="authDash" class="identity-dash">
                <div class="glass-panel liquid-glass p-6 md:p-7">
                    <!-- Cabecera del perfil -->
                    <div class="flex flex-col sm:flex-row items-center gap-5 mb-6">
                        <div id="dashAvatar" class="auth-avatar" style="width:76px;height:76px;font-size:1.9rem;box-shadow:0 0 0 3px rgba(255,255,255,0.12),0 0 35px -6px var(--neon-primary);">U</div>
                        <div class="text-center sm:text-left flex-1 min-w-0">
                            <p id="dashWelcome" class="text-[11px] text-emerald-300 console-font tracking-widest uppercase mb-1">Sesión verificada</p>
                            <h3 id="dashName" class="text-2xl font-extrabold text-white truncate">Usuario</h3>
                            <p id="dashEmail" class="text-sm text-slate-400 truncate console-font">usuario@correo.com</p>
                        </div>
                        <button onclick="logout(); playClick();" class="px-4 py-2 rounded-xl border border-rose-500/30 bg-rose-500/8 hover:bg-rose-500/16 text-rose-300 hover:text-rose-200 text-xs font-semibold flex items-center gap-2 transition-all whitespace-nowrap">
                            <i data-lucide="log-out" class="w-4 h-4"></i> Cerrar sesión
                        </button>
                    </div>

                    <!-- Mensaje personalizado según el dominio -->
                    <div id="dashProviderMsg" class="flex items-center gap-3 p-4 rounded-2xl mb-6" style="background:rgba(2,6,18,0.5);border:1px solid var(--glass-border);">
                        <span id="dashProviderEmoji" class="text-2xl">🛡️</span>
                        <p id="dashProviderText" class="text-sm text-slate-300 flex-1">Cuenta verificada correctamente.</p>
                    </div>

                    <!-- Cuadrícula de datos derivados del correo -->
                    <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 mb-6">
                        <div class="id-stat"><p class="lbl">Proveedor</p><p id="statProvider" class="val">—</p></div>
                        <div class="id-stat"><p class="lbl">Perfil detectado</p><p id="statRole" class="val">—</p></div>
                        <div class="id-stat"><p class="lbl">Último acceso</p><p id="statLast" class="val">—</p></div>
                        <div class="id-stat"><p class="lbl">ID de sesión</p><p id="statSession" class="val console-font" style="font-size:0.8rem;">—</p></div>
                    </div>

                    <!-- Nivel de acreditación -->
                    <div class="id-stat">
                        <div class="flex items-center justify-between">
                            <p class="lbl">Nivel de acreditación</p>
                            <p id="clearanceLabel" class="text-xs font-bold text-cyan-300 console-font">—</p>
                        </div>
                        <div class="clearance-bar"><div id="clearanceBar"></div></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- PROYECTO 1: INVENIO LABS V2.5 (AHORA CON CHAT CONVERSACIONAL DE IA) -->
        <section id="invenio-section" class="mb-14 scroll-mt-28 relative">
            <div class="absolute inset-0 bg-blue-600/5 rounded-3xl filter blur-3xl pointer-events-none"></div>

            <div class="glass-panel p-6 md:p-10 relative overflow-hidden">
                <div class="scanner-line" style="background: linear-gradient(90deg, transparent, #3b82f6, transparent); animation-duration: 4s;"></div>
                
                <!-- Encabezado de Sección Invenio -->
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800/80 pb-6 mb-8 relative z-10">
                    <div class="flex items-center gap-3">
                        <div class="p-3 bg-gradient-to-br from-blue-500/20 to-indigo-600/20 rounded-xl border border-blue-500/30">
                            <i data-lucide="shield-alert" class="w-8 h-8 text-blue-400"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-blue-400 bg-clip-text text-transparent">INVENIO LABS CHAT v2.8</h2>
                            <p class="text-xs text-blue-400 uppercase tracking-widest console-font font-semibold">Consola Conversacional Cognitiva & Búsqueda con Grounding</p>
                        </div>
                    </div>
                    <div class="flex gap-2">
                        <span class="px-3 py-1 rounded-full bg-blue-500/10 border border-blue-500/25 text-blue-300 text-xs font-semibold flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-blue-400 animate-pulse"></span> Gemini 3.0 Flash</span>
                        <span class="px-3 py-1 rounded-full bg-indigo-500/10 border border-indigo-500/25 text-indigo-300 text-xs font-semibold console-font">NotebookLM Activo</span>
                    </div>
                </div>

                <!-- Interfaz Invenio a 2 columnas -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 relative z-10">
                    
                    <!-- Panel Izquierdo: Configuración e Historial -->
                    <div class="lg:col-span-4 flex flex-col gap-6">
                        <!-- Consola de Configuración -->
                        <div class="bg-[#030611]/80 border border-slate-800/80 p-5 rounded-2xl flex flex-col gap-4 shadow-[inset_0_0_15px_rgba(59,130,246,0.05)]">
                            <div class="flex items-center gap-2 text-blue-400 font-bold text-sm tracking-wide console-font">
                                <i data-lucide="sliders" class="w-4 h-4"></i>
                                PARÁMETROS COGNITIVOS
                            </div>

                            <div>
                                <label class="block text-[10px] font-semibold text-slate-400 mb-1.5 uppercase console-font">Motor propulsado por IA</label>
                                <select id="gemini-model" onchange="playClick()" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-blue-500 text-slate-300 transition-colors">
                                    <option value="claude-sonnet" selected>🧠 Claude Sonnet (Núcleo cognitivo)</option>
                                    <option value="claude-tactic">🛰️ Claude · Modo Táctico</option>
                                    <option value="claude-science">🔬 Claude · Modo Científico</option>
                                </select>
                            </div>
                            
                            <div>
                                <label class="block text-[10px] font-semibold text-slate-400 mb-1.5 uppercase console-font">Modo de Análisis</label>
                                <select id="research-depth" onchange="playClick()" class="w-full bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 text-xs focus:outline-none focus:border-blue-500 text-slate-300 transition-colors">
                                    <option value="forensic" selected>🔍 Forense / Analítico (profundo)</option>
                                    <option value="estandar">📊 Estándar (equilibrado)</option>
                                    <option value="rapido">⚡ Rápido (corto y directo)</option>
                                </select>
                            </div>
                        </div>

                        <!-- Fuentes & NotebookLM de Unai -->
                        <div class="bg-[#030611]/80 border border-slate-800/80 p-5 rounded-2xl flex flex-col gap-4 shadow-[inset_0_0_15px_rgba(59,130,246,0.05)]">
                            <div class="flex items-center gap-2 text-cyan-400 font-bold text-sm tracking-wide console-font">
                                <i data-lucide="book-open" class="w-4 h-4"></i>
                                NOTEBOOK-LM CONTEXT
                            </div>
                            
                            <!-- Enlace NotebookLM -->
                            <div class="flex flex-col gap-1.5">
                                <label class="block text-[10px] font-semibold text-slate-400 uppercase console-font">Vincular Recurso Web</label>
                                <div class="flex gap-2">
                                    <input 
                                        type="url" 
                                        id="notebook-url" 
                                        placeholder="https://notebooklm.google.com/..." 
                                        class="flex-grow bg-slate-950 border border-slate-800 rounded-lg px-2.5 py-1.5 text-xs text-slate-200 placeholder-slate-650 focus:outline-none focus:border-blue-500 transition-colors"
                                    >
                                    <button type="button" onclick="addNotebookLink(); playClick();" class="px-2.5 py-1.5 bg-blue-600 hover:bg-blue-500 text-white rounded-lg text-xs font-bold transition-all shrink-0">
                                        +
                                    </button>
                                </div>
                            </div>

                            <!-- Carga de Archivos locales (Contexto de Notebook) -->
                            <div class="flex flex-col gap-1.5">
                                <label class="block text-[10px] font-semibold text-slate-400 uppercase console-font">Cargar Notas Locales (.txt, .md)</label>
                                <div class="border border-dashed border-slate-800 hover:border-blue-500/40 rounded-xl p-3 text-center cursor-pointer transition-colors relative" id="dropzone">
                                    <input 
                                        type="file" 
                                        id="file-ingest" 
                                        accept=".txt,.md,.json,.html" 
                                        multiple 
                                        class="absolute inset-0 opacity-0 cursor-pointer" 
                                        onchange="handleIngestedFiles(event)"
                                    >
                                    <i data-lucide="file-up" class="w-5 h-5 mx-auto mb-1 text-slate-500"></i>
                                    <span class="text-[10px] text-slate-400 block">Suelte o elija archivos</span>
                                </div>
                            </div>

                            <!-- Lista de fuentes activas (Notebook Context) -->
                            <div class="border-t border-slate-800 pt-2">
                                <span class="text-[10px] font-semibold text-slate-400 uppercase console-font block mb-1.5">Fuentes del Cuaderno</span>
                                <div id="notebook-sources-list" class="flex flex-col gap-1.5 max-h-[120px] overflow-y-auto pr-1">
                                    <div class="text-[10px] text-slate-500 italic text-center">Sin fuentes cargadas.</div>
                                </div>
                            </div>
                        </div>

                        <!-- Historial de Conversación / Sesiones de Chat -->
                        <div class="bg-[#030611]/80 border border-slate-800/80 p-5 rounded-2xl flex-grow flex flex-col min-h-[200px]">
                            <div class="flex items-center justify-between mb-4 pb-2 border-b border-slate-800">
                                <div class="flex items-center gap-2 text-indigo-400 font-bold text-sm tracking-wide console-font">
                                    <i data-lucide="history" class="w-4 h-4"></i>
                                    SESIONES GUARDADAS
                                </div>
                                <button onclick="clearInvenioHistory(); playClick();" class="text-[10px] text-slate-500 hover:text-red-400 transition-colors uppercase font-bold console-font">Borrar</button>
                            </div>
                            
                            <div id="history-container" class="flex flex-col gap-2 overflow-y-auto max-h-[220px] pr-1 flex-grow scroll-smooth">
                                <!-- Generado dinámicamente -->
                                <div class="text-center text-slate-500 my-auto text-xs flex flex-col items-center">
                                    <i data-lucide="folder-search" class="w-6 h-6 mb-2 opacity-30"></i>
                                    Historial en blanco.
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Panel Derecho: Consola Conversacional Chat -->
                    <div class="lg:col-span-8 flex flex-col gap-6">
                        
                        <!-- Contenedor del Chat Conversacional -->
                        <div class="bg-[#0a0f1c] border border-slate-800 rounded-2xl flex-grow flex flex-col overflow-hidden min-h-[500px] shadow-2xl">
                            <!-- Barra superior del Chat -->
                            <div class="bg-[#0d1324] px-5 py-3 border-b border-slate-800 flex flex-wrap justify-between items-center gap-4">
                                <div class="flex items-center gap-3">
                                    <i data-lucide="message-square" class="w-4 h-4 text-blue-400"></i>
                                    <span class="font-bold text-xs tracking-widest text-slate-300 console-font uppercase">CONSOLA COGNITIVA ACTIVA</span>
                                    <span id="invenio-ai-status" class="ai-status-pill ai-offline"><span class="dot"></span>IA: CLAUDE</span>
                                </div>
                                
                                <div class="flex items-center gap-3">
                                    <!-- Switch de Grounding (Búsqueda web en tiempo real) -->
                                    <div class="flex items-center gap-2 bg-slate-900 px-3 py-1.5 rounded-lg border border-slate-800" title="Permite a Claude buscar en la web en tiempo real">
                                        <span class="text-[9px] text-slate-400 font-bold uppercase tracking-wider console-font">Búsqueda Internacional</span>
                                        <button id="groundingToggleBtn" onclick="toggleGrounding(); playClick();" class="w-8 h-4 bg-slate-800 rounded-full relative p-0.5 border border-slate-700 transition-colors duration-200">
                                            <span id="groundingToggleBall" class="block w-2.5 h-2.5 bg-slate-500 rounded-full transition-transform duration-200 transform translate-x-0"></span>
                                        </button>
                                    </div>
                                    
                                    <button onclick="clearCurrentChat(); playClick();" class="text-[10px] text-slate-400 hover:text-red-400 uppercase font-bold console-font flex items-center gap-1">
                                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Limpiar
                                    </button>
                                </div>
                            </div>

                            <!-- Contenedor de Mensajes -->
                            <div class="p-5 overflow-y-auto max-h-[420px] min-h-[380px] flex-grow flex flex-col gap-4 relative" id="chat-messages-container">
                                
                                <!-- Mensaje de Bienvenida de la IA -->
                                <div class="chat-bubble chat-bubble-ai prose">
                                    <p>🛡️ <strong>[NÚCLEO COGNITIVO CLAUDE · EN LÍNEA]</strong></p>
                                    <p>Bienvenido, Investigador Unai. Soy <strong>Invenio Labs</strong>, tu terminal de inteligencia. Pregúntame sobre biología, hardware, ciberseguridad o cualquier tema técnico. Activa el switch <strong>Búsqueda web</strong> de arriba para que consulte la red en tiempo real, o pulsa una sugerencia rápida abajo. ⚡</p>
                                </div>

                            </div>

                            <!-- Loader del Chat (Efecto pensando) -->
                            <div id="chat-thinking-indicator" class="hidden px-5 py-3 border-t border-slate-900/60 bg-black/40 items-center gap-3 text-xs text-blue-400 font-mono">
                                <i data-lucide="loader-2" class="w-4 h-4 animate-spin text-blue-400"></i>
                                <span id="chat-thinking-text">Sintetizando enlaces de red y analizando datos...</span>
                            </div>

                            <!-- Entrada de Mensaje del Chat -->
                            <div class="p-4 bg-slate-950 border-t border-slate-800">
                                <!-- Sugerencias rápidas -->
                                <div class="flex gap-2 mb-3 overflow-x-auto pb-1" id="quick-prompts">
                                    <button type="button" class="quick-chip" onclick="quickPrompt(this)">🧬 Explica la mitosis</button>
                                    <button type="button" class="quick-chip" onclick="quickPrompt(this)">🖥️ ¿Qué es un cuello de botella?</button>
                                    <button type="button" class="quick-chip" onclick="quickPrompt(this)">🛡️ ¿Cómo funciona un SIEM?</button>
                                    <button type="button" class="quick-chip" onclick="quickPrompt(this)">🔬 Diferencia procariota/eucariota</button>
                                </div>
                                <form id="chat-input-form" onsubmit="sendChatMessage(event)" class="flex gap-3 items-end">
                                    <textarea 
                                        id="chat-message-input" 
                                        rows="1"
                                        autocomplete="off"
                                        placeholder="Ingresa tu consulta táctica o científica…  (Enter envía · Shift+Enter salto de línea)" 
                                        class="flex-grow bg-[#050915] border border-slate-700/80 rounded-xl px-4 py-3 text-white placeholder-slate-500 focus:outline-none focus:ring-1 focus:ring-blue-500 focus:border-blue-500 transition-all text-sm font-medium resize-none max-h-32"
                                        oninput="autoGrowTextarea(this)"
                                        onkeydown="chatInputKeydown(event)"
                                        required
                                    ></textarea>
                                    <button 
                                        type="submit" 
                                        id="chat-send-btn"
                                        class="lq-btn bg-blue-600/80 hover:bg-blue-500 text-white font-bold px-6 py-3 rounded-xl shadow-[0_0_15px_rgba(59,130,246,0.3)] flex items-center justify-center gap-2 border border-blue-400/50 disabled:opacity-50 disabled:pointer-events-none"
                                    >
                                        <span>Enviar</span>
                                        <i data-lucide="send" class="w-4 h-4"></i>
                                    </button>
                                </form>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Notification Toast Invenio -->
                <div id="invenio-toast" class="absolute bottom-6 right-6 bg-slate-900/90 border border-blue-500/50 px-4 py-2.5 rounded-xl shadow-lg flex items-center gap-3 transform translate-y-20 opacity-0 pointer-events-none transition-all duration-300 z-50 backdrop-blur-md">
                    <i data-lucide="check-circle-2" class="w-4 h-4 text-blue-400"></i>
                    <span id="invenio-toast-text" class="text-xs font-semibold text-white console-font tracking-wide">Acción completada con éxito</span>
                </div>
            </div>
        </section>

        <!-- PROYECTO 2: SETUP PC 2.0 (Medion & Windows 11 Compatibility) -->
        <section id="setup-section" class="mb-14 scroll-mt-28 relative">
            <div class="absolute inset-0 bg-purple-600/5 rounded-3xl filter blur-3xl pointer-events-none"></div>
            
            <div class="glass-panel p-6 md:p-10 relative overflow-hidden">
                <div class="scanner-line" style="background: linear-gradient(90deg, transparent, var(--neon-secondary), transparent); animation-duration: 5s;"></div>

                <!-- Cabecera Setup -->
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800/80 pb-6 mb-8 relative z-10">
                    <div class="flex items-center gap-3">
                        <div class="p-3 bg-gradient-to-br from-purple-500/20 to-pink-600/20 rounded-xl border border-purple-500/30">
                            <i data-lucide="monitor" class="w-8 h-8 text-purple-400"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-purple-400 bg-clip-text text-transparent">SETUP PC 2.1</h2>
                            <p class="text-xs text-purple-400 uppercase tracking-widest console-font font-semibold">Expediente de Actualización Oficial hacia Windows 11</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-purple-500/10 border border-purple-500/25 text-purple-300 text-xs font-semibold flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-purple-400 animate-ping"></span> Telemetría Activa</span>
                    </div>
                </div>

                <!-- Contenido Informativo y Telemetría Interactiva -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 mb-8 relative z-10">
                    <!-- Detalle del Proyecto de Investigación -->
                    <div class="lg:col-span-7 flex flex-col justify-between">
                        <div class="space-y-4">
                            <div class="inline-flex items-center gap-2 bg-purple-500/10 border border-purple-500/30 rounded-full px-4 py-1.5">
                                <span class="w-2 h-2 rounded-full bg-purple-400 animate-pulse"></span>
                                <span class="text-xs font-semibold text-purple-300 console-font uppercase">Medion H81H3-EM2 Renovado</span>
                            </div>
                            <h3 class="text-xl font-bold text-white">Análisis de cuellos de botella e investigación de mercado</h3>
                            <p class="text-slate-300 leading-relaxed text-sm">
                                Como estudiante e investigador tecnológico, diseñé este plan de actualización para superar el estricto bloqueo de compatibilidad de Microsoft. Al sustituir piezas clave de arquitectura heredada por componentes modernos, se ha erradicado el cuello de botella severo que sufría la tarjeta gráfica y el sistema ha obtenido compatibilidad absoluta con TPM 2.0.
                            </p>
                            
                            <!-- INTERACTIVE SVG PC SCHEMATIC BLUEPRINT -->
                            <div class="p-4 bg-slate-950/80 border border-slate-800 rounded-xl">
                                <h4 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-2 console-font flex items-center gap-2">
                                    <i data-lucide="layout" class="w-4 h-4 text-purple-400"></i>
                                    Análisis Estructural del Chasis (Antec AX20)
                                </h4>
                                <p class="text-[11px] text-slate-400 mb-3">Pulsa sobre los componentes del esquema para realizar una prueba de lectura dinámica:</p>
                                
                                <div class="flex flex-col md:flex-row gap-4 items-center">
                                    <svg class="w-32 h-32 text-slate-500" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
                                        <!-- Estructura del Chasis -->
                                        <rect x="15" y="10" width="70" height="80" rx="4" fill="none" stroke="currentColor" stroke-width="2" />
                                        <!-- CPU Cooler -->
                                        <circle id="svg-cpu" onclick="selectSvgHardware('cpu')" class="chassis-part fill-purple-500/10 stroke-purple-500 animate-pulse animate-duration-1000" cx="45" cy="35" r="12" stroke-dasharray="2 1" />
                                        <!-- GPU Card -->
                                        <rect id="svg-gpu" onclick="selectSvgHardware('gpu')" class="chassis-part fill-blue-500/10 stroke-blue-500" x="25" y="52" width="50" height="15" rx="2" />
                                        <!-- RAM modules -->
                                        <rect id="svg-ram" onclick="selectSvgHardware('ram')" class="chassis-part fill-emerald-500/10 stroke-emerald-500" x="62" y="24" width="6" height="22" rx="1" />
                                        <!-- Fuente de Alimentación -->
                                        <rect id="svg-psu" onclick="selectSvgHardware('psu')" class="chassis-part fill-red-500/10 stroke-red-500" x="20" y="74" width="40" height="12" rx="2" />
                                        <!-- Texto indicador -->
                                        <text x="35" y="81" font-size="5" fill="#555" font-family="monospace">PSU</text>
                                        <text x="43" y="61" font-size="5" fill="#555" font-family="monospace">GPU (GTX 1060)</text>
                                    </svg>
                                    
                                    <!-- Caja de diagnóstico rápido SVG -->
                                    <div class="flex-grow bg-slate-900/60 p-3 rounded-lg border border-slate-800 self-stretch flex flex-col justify-center">
                                        <span class="text-[10px] text-purple-400 font-bold uppercase tracking-widest console-font block mb-1">Diagnóstico en Caliente:</span>
                                        <div id="svgDiagnosticText" class="text-xs text-slate-300 font-mono leading-relaxed">&gt; Selecciona un nodo en el plano vectorial...</div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Selector de simulación de Hardware -->
                        <div class="mt-6 p-4 bg-slate-900/60 border border-slate-800 rounded-xl">
                            <h4 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-3 console-font">Interruptor de Simulación de Telemetría</h4>
                            <div class="flex gap-3">
                                <button id="btnSetupAntiguo" onclick="selectSetup('antiguo')" class="px-3 py-2 rounded-xl border border-red-500/20 bg-red-500/5 text-red-400 text-xs font-bold transition-all">
                                    💀 Hardware Antiguo (Medion)
                                </button>
                                <button id="btnSetupNuevo" onclick="selectSetup('nuevo')" class="px-3 py-2 rounded-xl border border-purple-500 bg-purple-500/20 text-white text-xs font-bold transition-all">
                                    🚀 Setup PC 2.1 (Mejorado)
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Panel de Telemetría en Vivo -->
                    <div class="lg:col-span-5">
                        <div class="bg-black/80 rounded-2xl border border-slate-800 p-6 console-font relative shadow-lg">
                            <div class="absolute right-4 top-4 flex items-center gap-1.5">
                                <span class="w-2 h-2 rounded-full bg-purple-500 animate-pulse"></span>
                                <span class="text-[10px] text-purple-400 uppercase font-bold">LIVE_MONITOR</span>
                            </div>
                            <h3 class="text-xs font-bold text-slate-400 uppercase tracking-widest border-b border-slate-800 pb-2 mb-4">Telemetría de Hardware</h3>
                            
                            <div class="space-y-3 text-xs">
                                <div class="flex justify-between items-center py-1 border-b border-slate-900">
                                    <span class="text-slate-500">PROCESADOR (CPU):</span>
                                    <span id="teleCpu" class="text-white font-bold">Cargando...</span>
                                </div>
                                <div class="flex justify-between items-center py-1 border-b border-slate-900">
                                    <span class="text-slate-500">GRÁFICOS (GPU):</span>
                                    <span id="teleGpu" class="text-white">GTX 1060 6GB</span>
                                </div>
                                <div class="flex justify-between items-center py-1 border-b border-slate-900">
                                    <span class="text-slate-500">ANCHO BANDA RAM:</span>
                                    <span id="teleRam" class="text-white font-bold">Cargando...</span>
                                </div>
                                <div class="flex justify-between items-center py-1 border-b border-slate-900">
                                    <span class="text-slate-500">CUELLO DE BOTELLA:</span>
                                    <span id="teleBottleneck" class="font-extrabold text-red-400">Calculando...</span>
                                </div>
                                <div class="flex justify-between items-center py-1 border-b border-slate-900">
                                    <span class="text-slate-500">SOPORTE WINDOWS 11:</span>
                                    <span id="teleWindows11" class="text-[10px] uppercase tracking-wide font-extrabold text-red-400">ANALIZANDO</span>
                                </div>
                                <div class="flex justify-between items-center py-1">
                                    <span class="text-slate-500">RENDIMIENTO JUEGOS:</span>
                                    <span id="teleFps" class="text-emerald-400 font-bold">-- FPS</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tarjetas Detalladas de Componentes -->
                <div class="relative z-10 mb-8">
                    <h3 class="text-lg font-bold text-white mb-6 flex items-center gap-2">
                        <i data-lucide="cpu" class="w-5 h-5 text-purple-400"></i>
                        Expediente de Componentes Adquiridos
                    </h3>
                    
                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4">
                        <!-- Procesador -->
                        <div class="bg-slate-950/80 border border-slate-800/80 p-4 rounded-xl flex flex-col justify-between">
                            <div>
                                <span class="text-[18px]">🧠</span>
                                <h4 class="font-bold text-sm text-white mt-1">Intel i3-12100F</h4>
                                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">
                                    Pese a ser i3, posee arquitectura de 12ª Gen duplicando la potencia bruta de mi i5-4570 anterior.
                                </p>
                            </div>
                            <div class="mt-4 pt-2 border-t border-slate-900 flex justify-between items-center">
                                <span class="text-xs font-bold text-purple-400">94,00 €</span>
                                <a href="https://www.amazon.es/dp/B09QG131DT" target="_blank" class="text-[10px] px-2.5 py-1 bg-purple-500/10 hover:bg-purple-500/20 text-purple-300 rounded border border-purple-500/20 transition-all font-bold uppercase">Amazon</a>
                            </div>
                        </div>

                        <!-- Placa Base -->
                        <div class="bg-slate-950/80 border border-slate-800/80 p-4 rounded-xl flex flex-col justify-between">
                            <div>
                                <span class="text-[18px]">🔌</span>
                                <h4 class="font-bold text-sm text-white mt-1">MSI H610M-E</h4>
                                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">
                                    Incorpora el módulo criptográfico TPM 2.0 que exige Windows 11 para su instalación limpia.
                                </p>
                            </div>
                            <div class="mt-4 pt-2 border-t border-slate-900 flex justify-between items-center">
                                <span class="text-xs font-bold text-purple-400">58,00 €</span>
                                <a href="https://www.amazon.es/MSI-Placa-Base-1700-H610M/dp/B0BKRDV1V3" target="_blank" class="text-[10px] px-2.5 py-1 bg-purple-500/10 hover:bg-purple-500/20 text-purple-300 rounded border border-purple-500/20 transition-all font-bold uppercase">Amazon</a>
                            </div>
                        </div>

                        <!-- Memoria RAM -->
                        <div class="bg-slate-950/80 border border-slate-800/80 p-4 rounded-xl flex flex-col justify-between">
                            <div>
                                <span class="text-[18px]">💾</span>
                                <h4 class="font-bold text-sm text-white mt-1">Fury Beast 16GB</h4>
                                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">
                                    Dos módulos DDR4 de 8GB en Dual Channel a 3200MHz, eliminando el bus de canal único anterior.
                                </p>
                            </div>
                            <div class="mt-4 pt-2 border-t border-slate-900 flex justify-between items-center">
                                <span class="text-xs font-bold text-purple-400">68,00 €</span>
                                <a href="https://www.miravia.es" target="_blank" class="text-[10px] px-2.5 py-1 bg-purple-500/10 hover:bg-purple-500/20 text-purple-300 rounded border border-purple-500/20 transition-all font-bold uppercase">Miravia</a>
                            </div>
                        </div>

                        <!-- Chasis / Torre -->
                        <div class="bg-slate-950/80 border border-slate-800/80 p-4 rounded-xl flex flex-col justify-between">
                            <div>
                                <span class="text-[18px]">🌡️</span>
                                <h4 class="font-bold text-sm text-white mt-1">Antec AX20</h4>
                                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">
                                    Frontal de tipo Mesh para maximizar la inducción de aire fresco, cristal templado y ventiladores RGB.
                                </p>
                            </div>
                            <div class="mt-4 pt-2 border-t border-slate-900 flex justify-between items-center">
                                <span class="text-xs font-bold text-purple-400">41,78 €</span>
                                <a href="https://www.pccomponentes.com/antec-ax20-midi-tower-cristal-templado-usb-30-frgb-negra" target="_blank" class="text-[10px] px-2.5 py-1 bg-purple-500/10 hover:bg-purple-500/20 text-purple-300 rounded border border-purple-500/20 transition-all font-bold uppercase">PCC</a>
                            </div>
                        </div>

                        <!-- Fuente de Alimentación -->
                        <div class="bg-slate-950/80 border border-slate-800/80 p-4 rounded-xl flex flex-col justify-between">
                            <div>
                                <span class="text-[18px]">⚡</span>
                                <h4 class="font-bold text-sm text-white mt-1">MAG A550BN</h4>
                                <p class="text-[11px] text-slate-400 mt-1 leading-relaxed">
                                    550W certificados 80 Plus Bronze. Protecciones de seguridad contra picos OVP y cortocircuitos.
                                </p>
                            </div>
                            <div class="mt-4 pt-2 border-t border-slate-900 flex justify-between items-center">
                                <span class="text-xs font-bold text-purple-400">50,40 €</span>
                                <a href="https://www.amazon.es/MSI-MAG-A550BN-alimentaci%C3%B3n-DC/dp/B0991W1HKT" target="_blank" class="text-[10px] px-2.5 py-1 bg-purple-500/10 hover:bg-purple-500/20 text-purple-300 rounded border border-purple-500/20 transition-all font-bold uppercase">Amazon</a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tabla Forense: PC Antiguo vs Setup 2.0 (rediseñada) -->
                <div class="relative z-10 mb-8">
                    <div class="flex items-center gap-2.5 mb-4">
                        <div class="w-9 h-9 rounded-xl flex items-center justify-center" style="background:linear-gradient(135deg,var(--neon-primary),var(--neon-secondary));box-shadow:0 0 18px -4px var(--neon-primary);">
                            <i data-lucide="git-compare-arrows" class="w-4 h-4 text-[#050a16]"></i>
                        </div>
                        <div>
                            <h3 class="text-lg font-bold text-white leading-tight">Análisis Comparativo del Diagnóstico</h3>
                            <p class="text-[10px] text-slate-400 console-font uppercase tracking-widest">Antes vs Después · Migración de plataforma</p>
                        </div>
                    </div>

                    <div class="cmp-wrap glass-panel liquid-glass">
                        <div class="cmp-grid">
                            <!-- Cabeceras -->
                            <div class="cmp-head cmp-head-cell cmp-head-cat"><i data-lucide="list" class="w-3.5 h-3.5"></i> Categoría</div>
                            <div class="cmp-head cmp-head-cell cmp-head-old">💀 Mi PC Antiguo (Medion)</div>
                            <div class="cmp-head cmp-head-cell cmp-head-new">🚀 Mi Nuevo Setup 2.0</div>

                            <!-- Procesador -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="cpu"></i> Procesador</div>
                            <div class="cmp-cell cmp-old">Intel Core i5-4570 @ 3.20 GHz<br><span class="text-slate-500 text-[0.72rem]">4 hilos · Haswell 2013</span></div>
                            <div class="cmp-cell cmp-new">Intel Core i3-12100F<br><span class="text-emerald-400/70 text-[0.72rem]">8 hilos · Alder Lake 2022</span></div>

                            <!-- Rendimiento CPU -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="gauge"></i> Rendimiento CPU</div>
                            <div class="cmp-cell cmp-old danger">~4.800 pts<br><span class="font-normal text-slate-500 text-[0.72rem]">Cinebench R23 (Sin HT)</span></div>
                            <div class="cmp-cell cmp-new win">~12.000 pts<span class="cmp-badge">▲ +150%</span></div>

                            <!-- Placa Base -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="circuit-board"></i> Placa Base</div>
                            <div class="cmp-cell cmp-old">H81H3-EM2<br><span class="text-slate-500 text-[0.72rem]">Sin TPM 2.0 ni puertos M.2</span></div>
                            <div class="cmp-cell cmp-new">MSI PRO H610M-E<br><span class="text-emerald-400/70 text-[0.72rem]">TPM 2.0 + M.2 NVMe</span></div>

                            <!-- Soporte Windows 11 -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="shield-check"></i> Soporte Windows 11</div>
                            <div class="cmp-cell cmp-old danger">⛔ BLOQUEADO por Microsoft</div>
                            <div class="cmp-cell cmp-new win">✓ 100% COMPATIBLE Y HOMOLOGADO</div>

                            <!-- Memoria RAM -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="memory-stick"></i> Memoria RAM</div>
                            <div class="cmp-cell cmp-old">16 GB DDR3 Single Channel<br><span class="text-slate-500 text-[0.72rem]">~12.8 GB/s</span></div>
                            <div class="cmp-cell cmp-new">16 GB DDR4 Dual 3200 MHz<br><span class="text-emerald-400/70 text-[0.72rem]">~51 GB/s</span><span class="cmp-badge">×4 ancho de banda</span></div>

                            <!-- Escalabilidad -->
                            <div class="cmp-cell cmp-cat"><i data-lucide="trending-up"></i> Escalabilidad</div>
                            <div class="cmp-cell cmp-old danger">Plataforma descatalogada<br><span class="font-normal text-slate-500 text-[0.72rem]">Socket LGA1150</span></div>
                            <div class="cmp-cell cmp-new">Plataforma LGA1700<br><span class="text-emerald-400/70 text-[0.72rem]">Ampliable hasta i9-12900K</span></div>
                        </div>
                    </div>
                </div>

                <!-- Componentes Rescatados (Gasto 0€) -->
                <div class="relative z-10 p-5 bg-purple-950/20 border border-purple-500/20 rounded-2xl">
                    <h3 class="font-bold text-sm text-purple-300 uppercase tracking-widest console-font flex items-center gap-2 mb-3">
                        <i data-lucide="shield-check" class="w-4 h-4"></i>
                        Vectores de Ahorro: Componentes Rescatados (0€)
                    </h3>
                    <ul class="text-xs text-slate-300 space-y-2">
                        <li class="flex items-start gap-2">
                            <span class="text-emerald-400 font-bold mt-0.5">✔</span>
                            <span><strong>Tarjeta Gráfica:</strong> NVIDIA GeForce GTX 1060 de 6GB. Reutilizada sin provocar estrangulamiento térmico ni cuello de botella en la nueva interfaz PCIe 4.0.</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <span class="text-emerald-400 font-bold mt-0.5">✔</span>
                            <span><strong>SSD Crucial 233GB:</strong> Reutilizado para albergar el sistema operativo Windows 11 y asegurar arranques instantáneos de la terminal.</span>
                        </li>
                        <li class="flex items-start gap-2">
                            <span class="text-emerald-400 font-bold mt-0.5">✔</span>
                            <span><strong>HDD Western Digital 466GB:</strong> Preservado para el almacenamiento general de informes y copias de seguridad de Obsidian.</span>
                        </li>
                    </ul>
                </div>

            </div>
        </section>

        <!-- PROYECTO 3: BASE DE DATOS BIOLÓGICA (Petri Dish & Taxonomy) -->
        <section id="bio-section" class="mb-14 scroll-mt-28 relative">
            <div class="absolute inset-0 bg-emerald-600/5 rounded-3xl filter blur-3xl pointer-events-none"></div>

            <div class="glass-panel p-6 md:p-10 relative overflow-hidden">
                <div class="scanner-line" style="background: linear-gradient(90deg, transparent, var(--neon-success), transparent); animation-duration: 6s;"></div>

                <!-- Cabecera Biología -->
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800/80 pb-6 mb-8 relative z-10">
                    <div class="flex items-center gap-3">
                        <div class="p-3 bg-gradient-to-br from-emerald-500/20 to-teal-600/20 rounded-xl border border-emerald-500/30">
                            <i data-lucide="beaker" class="w-8 h-8 text-emerald-400"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-emerald-400 bg-clip-text text-transparent">BASE DE DATOS BIOLÓGICA V3.2</h2>
                            <p class="text-xs text-emerald-400 uppercase tracking-widest console-font font-semibold">Base Biológica de Seres Vivos e Interacción en Placa</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-emerald-500/10 border border-emerald-500/25 text-emerald-300 text-xs font-semibold flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span> Laboratorio Vivo</span>
                    </div>
                </div>

                <!-- Estructura de Bio a 2 columnas -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 relative z-10">
                    
                    <!-- Panel Izquierdo: Fichas de Estudio y Diccionario -->
                    <div class="lg:col-span-7 flex flex-col gap-6">
                        <!-- Tarjetas de Selección de Reinos -->
                        <div>
                            <h3 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-3 console-font">Expedientes de Reinos Celulares</h3>
                            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                                <button onclick="showBioFeature('moneras'); playClick();" class="p-2.5 rounded-xl border border-emerald-500/20 bg-emerald-500/5 hover:bg-emerald-500/15 text-xs font-bold text-emerald-300 transition-all text-center">
                                    🦠 Moneras
                                </button>
                                <button onclick="showBioFeature('protoctistas'); playClick();" class="p-2.5 rounded-xl border border-blue-500/20 bg-blue-500/5 hover:bg-blue-500/15 text-xs font-bold text-blue-300 transition-all text-center">
                                    🧬 Protoctistas
                                </button>
                                <button onclick="showBioFeature('hongos'); playClick();" class="p-2.5 rounded-xl border border-yellow-500/20 bg-yellow-500/5 hover:bg-yellow-500/15 text-xs font-bold text-yellow-300 transition-all text-center">
                                    🍄 Fungi
                                </button>
                                <button onclick="showBioFeature('virus'); playClick();" class="p-2.5 rounded-xl border border-red-500/20 bg-red-500/5 hover:bg-red-500/15 text-xs font-bold text-red-300 transition-all text-center">
                                    ⚠️ Virus
                                </button>
                            </div>
                        </div>

                        <!-- Visor de Detalles Taxonómicos -->
                        <div class="p-5 bg-[#040813]/80 border border-slate-800 rounded-2xl relative">
                            <h4 id="bioDetailTitle" class="text-sm font-bold text-white uppercase tracking-wider console-font mb-2">🦠 REINO MONERAS (BACTERIAS)</h4>
                            <p id="bioDetailDesc" class="text-slate-300 text-xs leading-relaxed">
                                Organismos procariotas sin núcleo celular. ADN libre en el nucleoide. Se dividen asexualmente por bipartición veloz. Sus formas son de cocos (esferas), bacilos (bastones), vibrios (comas) y espirilos (muelles)."
                            </p>
                        </div>

                        <!-- Diccionario Técnico -->
                        <div>
                            <h3 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-3 console-font">Glosario Clínico</h3>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-[160px] overflow-y-auto pr-2">
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Autótrofo]</strong> Produce su propio alimento mediante fotosíntesis o quimiosíntesis.
                                </div>
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Heterótrofo]</strong> Requiere asimilar compuestos orgánicos de otros seres vivos.
                                </div>
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Bipartición]</strong> Tipo de fisión binaria donde una bacteria madre genera dos hijas.
                                </div>
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Cápsida]</strong> Envoltura de proteínas que resguarda el genoma vírico (ADN/ARN).
                                </div>
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Saprófito]</strong> Organismo que digiere y descompone detritos de materia orgánica muerta.
                                </div>
                                <div class="p-2 bg-slate-900/40 border border-slate-800 rounded-lg text-[11px]">
                                    <strong class="text-emerald-400 font-mono">[Seudópodo]</strong> Falsos pies de citoplasma que extienden las amebas para caza.
                                </div>
                            </div>
                        </div>

                        <!-- Test de Campo (10 Preguntas) -->
                        <div>
                            <h3 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-2 console-font">Test de Campo (10 Qs - Pulsa para revelar)</h3>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-[220px] overflow-y-auto pr-2">
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">1. ¿Reproducción asexual bacteriana?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Por bipartición.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">2. ¿Tipos morfológicos bacterianos?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Cocos, bacilos, vibrios y espirilos.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">3. ¿Cómo se desplaza una ameba?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Emitiendo seudópodos (falsos pies).</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">4. ¿Alga profunda y pigmento?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Alga roja (Ficoeritrina).</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">5. ¿Pared celular fungi?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">De quitina.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">6. ¿Qué es el micelio?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Conjunto de hifas de un hongo.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">7. ¿Composición de un liquen?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Un hongo y un alga (simbiosis).</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">8. ¿Son los virus seres vivos?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">No, carecen de metabolismo y células.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">9. ¿Función de la cápsida?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Resguardar el ácido nucleico viral.</p>
                                </div>
                                <div class="p-3 bg-slate-950/80 border border-slate-800 rounded-xl cursor-pointer hover:border-emerald-500/40 transition-all text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">10. ¿Moneras vs Protoctistas?</p>
                                    <p class="ans-text text-[10px] text-emerald-400 font-mono mt-1">Moneras: Procariotas / Protoctistas: Eucariotas.</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Panel Derecho: Microscopio / Petri Dish interactivo -->
                    <div class="lg:col-span-5 flex flex-col gap-4">
                        <div class="p-4 bg-[#050916] rounded-2xl border border-slate-800">
                            <h3 class="text-xs font-bold text-slate-400 uppercase tracking-widest console-font mb-3">Inyectores del Laboratorio</h3>
                            <div class="grid grid-cols-2 gap-2 mb-4">
                                <button onclick="spawnMicrobe('bacilo')" class="px-3 py-2 rounded-xl bg-emerald-500/10 border border-emerald-500/30 hover:bg-emerald-500/25 text-emerald-300 text-xs font-semibold flex items-center justify-center gap-1">
                                    🟢 Bacilos
                                </button>
                                <button onclick="spawnMicrobe('coco')" class="px-3 py-2 rounded-xl bg-cyan-500/10 border border-cyan-500/30 hover:bg-cyan-500/25 text-cyan-300 text-xs font-semibold flex items-center justify-center gap-1">
                                    🔵 Cocos
                                </button>
                                <button onclick="spawnMicrobe('ameba')" class="px-3 py-2 rounded-xl bg-yellow-500/10 border border-yellow-500/30 hover:bg-yellow-500/25 text-yellow-300 text-xs font-semibold flex items-center justify-center gap-1">
                                    🟡 Ameba
                                </button>
                                <button onclick="spawnMicrobe('paramecio')" class="px-3 py-2 rounded-xl bg-purple-500/10 border border-purple-500/30 hover:bg-purple-500/25 text-purple-300 text-xs font-semibold flex items-center justify-center gap-1">
                                    🟣 Paramecio
                                </button>
                            </div>
                            
                            <div class="flex gap-2">
                                <button onclick="spawnMicrobe('virus')" class="lq-btn flex-grow px-3 py-2.5 rounded-xl bg-red-600/90 hover:bg-red-500 text-white text-xs font-extrabold flex items-center justify-center gap-1 shadow-[0_0_15px_rgba(239,68,68,0.3)]">
                                    ⚠️ Inyectar Virus
                                </button>
                                <button id="petriPauseBtn" onclick="togglePetriPause()" class="lq-btn px-3 py-2.5 rounded-xl text-amber-300 text-xs font-bold flex items-center gap-1 whitespace-nowrap">
                                    <i data-lucide="pause" class="w-3.5 h-3.5"></i> Pausar
                                </button>
                                <button onclick="clearPetriDish(); playClick();" class="lq-btn px-4 py-2.5 rounded-xl text-slate-300 hover:text-white text-xs font-bold">
                                    Esterilizar
                                </button>
                            </div>
                            <p class="text-[9px] text-slate-500 console-font mt-2 leading-relaxed">🧫 Las bacterias se nutren de los puntos verdes y se dividen por <b>bipartición</b>. Los <b>virus</b> infectan bacterias (ciclo lítico) y las <b>amebas</b> fagocitan presas menores.</p>
                        </div>

                        <!-- Visor de Microscopio con efecto de lente -->
                        <div class="w-full h-[320px] bg-black rounded-2xl border border-slate-800 relative overflow-hidden shadow-[inset_0_0_50px_rgba(0,243,255,0.15)]">
                            <div id="integratedPetriDish" class="w-full h-full absolute"></div>
                            
                            <!-- Retícula e iluminación del ocular -->
                            <div class="absolute inset-0 pointer-events-none" style="background: radial-gradient(circle, transparent 40%, rgba(0,0,0,0.85) 100%), linear-gradient(rgba(0,243,255,0.06) 1px, transparent 1px), linear-gradient(90deg, rgba(0,243,255,0.06) 1px, transparent 1px); background-size: 100% 100%, 40px 40px, 40px 40px;"></div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- PROYECTO 4: NUEVO COOPERATIVO CO-PILOT IA Y NOTAS (System 4) -->
        <section id="notes-section" class="mb-14 scroll-mt-28 relative">
            <div class="absolute inset-0 bg-pink-600/5 rounded-3xl filter blur-3xl pointer-events-none"></div>

            <div class="glass-panel p-6 md:p-10 relative overflow-hidden">
                <div class="scanner-line" style="background: linear-gradient(90deg, transparent, var(--neon-tertiary), transparent); animation-duration: 4.5s;"></div>

                <!-- Cabecera Notas IA -->
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800/80 pb-6 mb-8 relative z-10">
                    <div class="flex items-center gap-3">
                        <div class="p-3 bg-gradient-to-br from-pink-500/20 to-purple-600/20 rounded-xl border border-pink-500/30">
                            <i data-lucide="pencil-ruler" class="w-8 h-8 text-pink-400"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-pink-400 bg-clip-text text-transparent">BLOC DE NOTAS CON COPILOT AI</h2>
                            <p class="text-xs text-pink-400 uppercase tracking-widest console-font font-semibold">Toma de notas tácticas, resúmenes automáticos y cuestionarios de estudio</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <span class="px-3 py-1 rounded-full bg-pink-500/10 border border-pink-500/25 text-pink-300 text-xs font-semibold flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-pink-400 animate-pulse"></span> Copilot Activo</span>
                    </div>
                </div>

                <!-- Interfaz del Bloc de Notas IA -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 relative z-10">
                    
                    <!-- Columna Izquierda: Listado de Notas Guardadas -->
                    <div class="lg:col-span-3 flex flex-col gap-4">
                        <button onclick="createNewNote(); playClick();" class="w-full py-3 px-4 bg-pink-600 hover:bg-pink-500 text-white rounded-xl text-xs font-bold transition-all flex items-center justify-center gap-2 shadow-[0_0_15px_rgba(255,0,127,0.3)]">
                            <i data-lucide="plus" class="w-4 h-4"></i> NUEVA NOTA
                        </button>
                        
                        <div class="bg-black/60 border border-slate-800 rounded-xl p-4 flex-grow flex flex-col min-h-[250px] max-h-[400px]">
                            <span class="text-[10px] text-slate-400 font-bold uppercase tracking-wider console-font block mb-3">HISTORIAL DE APUNTES</span>
                            
                            <div id="notes-sidebar-list" class="flex flex-col gap-2 overflow-y-auto flex-grow pr-1">
                                <!-- Cargado dinámicamente -->
                            </div>
                        </div>
                    </div>

                    <!-- Columna Derecha: Editor y Panel IA -->
                    <div class="lg:col-span-9 flex flex-col gap-6">
                        
                        <!-- Formulario del Editor de Notas -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <!-- Input Título y Categoría -->
                            <div class="flex flex-col gap-3">
                                <label class="block text-[10px] font-semibold text-slate-400 uppercase console-font">Título del Apunte</label>
                                <input 
                                    type="text" 
                                    id="note-title-input" 
                                    placeholder="Ej: Apuntes de Mitosis Celular..." 
                                    oninput="saveCurrentNoteState()"
                                    class="w-full bg-slate-950 border border-slate-800 rounded-xl px-4 py-3 text-sm text-white focus:outline-none focus:border-pink-500 transition-colors"
                                >
                            </div>
                            <div class="flex flex-col gap-3">
                                <label class="block text-[10px] font-semibold text-slate-400 uppercase console-font">Categoría / Tag</label>
                                <select id="note-category-select" onchange="saveCurrentNoteState(); playClick();" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-4 py-3 text-sm text-slate-300 focus:outline-none focus:border-pink-500 transition-colors">
                                    <option value="Biología">🔬 Ciencias Biológicas</option>
                                    <option value="Hardware">🖥️ Hardware & Sistemas</option>
                                    <option value="Inteligencia">🧠 Inteligencia Artificial</option>
                                    <option value="General">📝 General / Notas Rápidas</option>
                                </select>
                            </div>
                        </div>

                        <!-- Panel de Redacción de Texto y Consola IA -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            
                            <!-- Área de Escritura Manual (Markdown Soportado) -->
                            <div class="flex flex-col gap-3">
                                <div class="flex items-center justify-between">
                                    <label class="block text-[10px] font-semibold text-slate-400 uppercase console-font">BORRADOR DE CONTENIDO (MARKDOWN)</label>
                                    <button onclick="clearCurrentNoteContent(); playClick();" class="text-[10px] text-red-400 hover:text-red-300 uppercase console-font transition-colors">Limpiar</button>
                                </div>
                                <textarea 
                                    id="note-body-textarea" 
                                    placeholder="Escribe tus notas de clase o pega un texto para analizar..." 
                                    oninput="saveCurrentNoteState()"
                                    class="w-full h-[280px] bg-slate-950/90 border border-slate-800 rounded-xl p-4 text-xs text-slate-300 focus:outline-none focus:border-pink-500 focus:ring-1 focus:ring-pink-500/30 transition-all font-sans leading-relaxed resize-none"
                                ></textarea>
                            </div>

                            <!-- Panel del Copiloto Inteligente de IA -->
                            <div class="flex flex-col gap-3 bg-[#030611]/80 border border-slate-800/80 p-5 rounded-2xl relative overflow-hidden">
                                <div class="absolute right-0 top-0 w-24 h-24 bg-pink-500/5 blur-2xl rounded-full"></div>
                                
                                <span class="text-[10px] text-pink-400 font-extrabold tracking-widest console-font uppercase flex items-center gap-1.5 flex-wrap">
                                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i> IA DE COPILOT VINCULADA
                                    <span id="notes-ai-status" class="ai-status-pill ai-offline ml-1"><span class="dot"></span>COPILOT</span>
                                </span>
                                <p class="text-[11px] text-slate-400 leading-relaxed">
                                    Selecciona una de las siguientes directivas para que el modelo procese el contenido de tus notas de borrador:
                                </p>
                                
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mt-2 flex-grow">
                                    <button onclick="executeNoteCopilot('resumen')" class="p-3 rounded-xl bg-pink-500/10 border border-pink-500/20 hover:bg-pink-500/20 text-left transition-all">
                                        <div class="font-bold text-xs text-pink-300">📄 Crear Resumen</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Sintetiza en viñetas clave.</p>
                                    </button>
                                    <button onclick="executeNoteCopilot('estructurar')" class="p-3 rounded-xl bg-purple-500/10 border border-purple-500/20 hover:bg-purple-500/20 text-left transition-all">
                                        <div class="font-bold text-xs text-purple-300">💎 Estilo Obsidian</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Optimiza títulos y esquemas.</p>
                                    </button>
                                    <button onclick="executeNoteCopilot('glosario')" class="p-3 rounded-xl bg-blue-500/10 border border-blue-500/20 hover:bg-blue-500/20 text-left transition-all">
                                        <div class="font-bold text-xs text-blue-300">📖 Extraer Glosario</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Define los términos técnicos.</p>
                                    </button>
                                    <button onclick="executeNoteCopilot('test')" class="p-3 rounded-xl bg-emerald-500/10 border border-emerald-500/20 hover:bg-emerald-500/20 text-left transition-all">
                                        <div class="font-bold text-xs text-emerald-300">❓ Generar Test</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Crea 3 preguntas de repaso.</p>
                                    </button>
                                </div>
                            </div>
                        </div>

                        <!-- Resultado del Copiloto Renderizado -->
                        <div class="border border-slate-800 rounded-xl bg-[#030611] overflow-hidden flex flex-col min-h-[220px]">
                            <div class="bg-slate-900/60 px-5 py-3 border-b border-slate-800 flex items-center justify-between">
                                <span class="text-[10px] text-slate-400 font-bold console-font tracking-wider">RESPUESTA OPTIMIZADA POR COPILOT</span>
                                
                                <div class="flex items-center gap-2">
                                    <button id="btn-insert-note" onclick="applyAiResultToNote(); playClick();" disabled class="px-2.5 py-1.5 bg-pink-500/10 hover:bg-pink-500/20 text-pink-300 text-[10px] font-bold uppercase tracking-wider rounded border border-pink-500/30 disabled:opacity-30 disabled:pointer-events-none transition-all">
                                        Insertar en borrador
                                    </button>
                                    <button id="btn-copy-ai-result" onclick="copyAiNoteResult(); playClick();" disabled class="p-1.5 hover:bg-slate-800 text-slate-400 hover:text-white rounded border border-transparent disabled:opacity-30 transition-all">
                                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                                    </button>
                                </div>
                            </div>

                            <div class="p-5 overflow-y-auto max-h-[300px] flex-grow text-left">
                                <!-- Loader de Nota -->
                                <div id="note-ai-loader" class="hidden flex-col items-center justify-center py-10">
                                    <i data-lucide="sparkles" class="w-6 h-6 text-pink-400 animate-spin mb-2"></i>
                                    <span class="text-xs text-slate-400 font-mono">Copilot está procesando el texto...</span>
                                </div>
                                <!-- Estado Idle -->
                                <div id="note-ai-idle" class="text-slate-500 text-xs italic text-center py-10">
                                    Presiona alguna acción de Copilot AI superior para obtener análisis automatizados de tus apuntes.
                                </div>
                                <!-- Contenido final -->
                                <div id="note-ai-output" class="prose max-w-none hidden"></div>
                            </div>
                        </div>

                    </div>
                </div>
            </div>
        </section>

        <!-- PROYECTO 5: CRIMINOLOGÍA FORENSE DIGITAL -->
        <section id="forensic-section" class="mb-14 scroll-mt-28 relative">
            <div class="absolute inset-0 bg-rose-600/5 rounded-3xl filter blur-3xl pointer-events-none"></div>

            <div class="glass-panel p-6 md:p-10 relative overflow-hidden">
                <div class="scanner-line" style="background: linear-gradient(90deg, transparent, var(--forensic-primary), transparent); animation-duration: 4.2s;"></div>

                <!-- Cabecera Forense -->
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-slate-800/80 pb-6 mb-8 relative z-10">
                    <div class="flex items-center gap-3">
                        <div class="p-3 bg-gradient-to-br from-rose-500/20 to-cyan-500/20 rounded-xl border border-rose-500/30">
                            <i data-lucide="fingerprint" class="w-8 h-8 text-rose-400"></i>
                        </div>
                        <div>
                            <h2 class="text-2xl md:text-3xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-100 to-rose-400 bg-clip-text text-transparent">CRIMINOLOGÍA FORENSE DIGITAL</h2>
                            <p class="text-xs text-rose-400 uppercase tracking-widest console-font font-semibold">Software Policial · Recursos Policiales · Analista de Casos con IA</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 flex-wrap">
                        <span class="px-3 py-1 rounded-full liquid-chip text-rose-300 text-xs font-semibold flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-rose-400 animate-ping"></span> Laboratorio Policial</span>
                        <span class="px-3 py-1 rounded-full liquid-chip text-cyan-300 text-xs font-semibold console-font">Cadena de Custodia OK</span>
                    </div>
                </div>

                <!-- FILA SUPERIOR: Escáner Dactilar + Admisión de Evidencia -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 relative z-10 mb-10">

                    <!-- Escáner Biométrico Dactilar -->
                    <div class="lg:col-span-5">
                        <div class="liquid-glass p-6 h-full flex flex-col items-center justify-center">
                            <span class="text-[10px] text-cyan-300 font-extrabold tracking-widest console-font uppercase mb-4 flex items-center gap-1.5">
                                <i data-lucide="scan-line" class="w-3.5 h-3.5"></i> Escáner Biométrico Dactiloscópico Avanzado
                            </span>

                            <!-- SVG Huella Dactilar con escaneo -->
                            <div class="relative">
                                <svg width="150" height="170" viewBox="0 0 120 150" xmlns="http://www.w3.org/2000/svg" class="overflow-visible">
                                    <defs>
                                        <linearGradient id="fpScanGrad" x1="0" y1="0" x2="0" y2="1">
                                            <stop offset="0%" stop-color="var(--forensic-accent)" stop-opacity="0"/>
                                            <stop offset="50%" stop-color="var(--forensic-accent)" stop-opacity="0.85"/>
                                            <stop offset="100%" stop-color="var(--forensic-accent)" stop-opacity="0"/>
                                        </linearGradient>
                                    </defs>
                                    <!-- Bisel del escáner -->
                                    <rect x="6" y="4" width="108" height="142" rx="18" fill="none" stroke="rgba(0,224,255,0.18)" stroke-width="1.5"/>
                                    <!-- Crestas papilares (elipses anidadas) -->
                                    <g>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:0s"   cx="60" cy="72" rx="6"  ry="9"/>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:.15s" cx="60" cy="70" rx="13" ry="18"/>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:.30s" cx="59" cy="69" rx="20" ry="28"/>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:.45s" cx="60" cy="68" rx="27" ry="38"/>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:.60s" cx="59" cy="68" rx="34" ry="47"/>
                                        <ellipse class="fp-ridge fp-glow-pulse" style="animation-delay:.75s" cx="60" cy="68" rx="41" ry="55"/>
                                        <!-- Líneas delta -->
                                        <path class="fp-ridge" d="M 24 96 q 14 -10 30 -4" />
                                        <path class="fp-ridge" d="M 96 96 q -14 -10 -30 -4" />
                                    </g>
                                    <!-- Línea de escaneo -->
                                    <rect class="fp-scanline" x="10" y="6" width="100" height="10" rx="5"/>
                                </svg>
                                <span class="absolute -bottom-1 left-1/2 -translate-x-1/2 text-[9px] text-cyan-400 font-mono whitespace-nowrap">ID #UNAI-FRX-001</span>
                            </div>

                            <!-- Lectura de coincidencia -->
                            <div class="w-full mt-6 space-y-2">
                                <div class="flex justify-between text-[10px] console-font">
                                    <span class="text-slate-400 uppercase tracking-wider">Coincidencia Biométrica</span>
                                    <span id="fpMatchVal" class="text-cyan-400 font-bold">100%</span>
                                </div>
                                <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden border border-slate-800">
                                    <div id="fpMatchBar" class="match-bar-fill" style="width: 0%;"></div>
                                </div>
                                <p class="text-[10px] text-emerald-400 console-font flex items-center gap-1.5 pt-1">
                                    <i data-lucide="badge-check" class="w-3.5 h-3.5"></i> Sujeto verificado · Acceso al laboratorio concedido
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- Panel de Telemetría de Investigación -->
                    <div class="lg:col-span-7 flex flex-col gap-4">
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                            <div class="liquid-glass p-4">
                                <p class="text-[10px] text-slate-400 uppercase console-font tracking-wider">Herramientas</p>
                                <p class="text-2xl font-extrabold text-rose-400 mt-1">10</p>
                            </div>
                            <div class="liquid-glass p-4">
                                <p class="text-[10px] text-slate-400 uppercase console-font tracking-wider">Recursos Web</p>
                                <p class="text-2xl font-extrabold text-cyan-400 mt-1">13</p>
                            </div>
                            <div class="liquid-glass p-4">
                                <p class="text-[10px] text-slate-400 uppercase console-font tracking-wider">Evidencias</p>
                                <p class="text-2xl font-extrabold text-amber-400 mt-1" id="evidenceCounter">0</p>
                            </div>
                            <div class="liquid-glass p-4">
                                <p class="text-[10px] text-slate-400 uppercase console-font tracking-wider">Integridad</p>
                                <p class="text-2xl font-extrabold text-emerald-400 mt-1">SHA-256</p>
                            </div>
                        </div>

                        <!-- Disciplinas de la Ciencia Forense -->
                        <div class="liquid-glass p-5 flex-grow">
                            <h4 class="text-xs font-bold text-rose-300 uppercase tracking-widest console-font flex items-center gap-2 mb-3">
                                <i data-lucide="microscope" class="w-4 h-4"></i> Ramas de la Investigación Criminal
                            </h4>
                            <div class="grid grid-cols-2 gap-2.5 text-[11px] text-slate-300">
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Forense Digital & Móvil</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Dactiloscopia & Lofoscopia</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Balística & Trazas</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Genética / ADN Forense</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Documentoscopia</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Entomología Forense</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> Toxicología (INTCF)</div>
                                <div class="flex items-center gap-2"><span class="text-rose-400">▸</span> OSINT & Ciberinteligencia</div>
                            </div>
                            <div class="mt-4 pt-3 border-t border-slate-800/80">
                                <button onclick="logEvidence(); playClick();" class="forensic-directive w-full py-2.5 bg-rose-500/10 border border-rose-500/30 text-rose-300 text-xs font-bold uppercase tracking-wider flex items-center justify-center gap-2">
                                    <i data-lucide="package-plus" class="w-4 h-4"></i> Registrar Evidencia en Cadena de Custodia
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- CATÁLOGO DE SOFTWARE FORENSE -->
                <div class="relative z-10 mb-10">
                    <h3 class="text-lg font-bold text-white mb-1 flex items-center gap-2">
                        <i data-lucide="terminal-square" class="w-5 h-5 text-rose-400"></i>
                        Arsenal de Software Policial
                    </h3>
                    <p class="text-[11px] text-slate-400 mb-5">Pulsa cualquier herramienta para desplegar su ficha técnica, caso de uso y enlace al sitio oficial verificado.</p>

                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                        <!-- Rejilla de herramientas -->
                        <div class="lg:col-span-7">
                            <div class="grid grid-cols-2 sm:grid-cols-3 gap-3" id="forensicToolGrid">
                                <!-- Generado dinámicamente -->
                            </div>
                        </div>

                        <!-- Ficha técnica de la herramienta -->
                        <div class="lg:col-span-5">
                            <div class="liquid-glass p-6 h-full flex flex-col" id="forensicDetailPanel">
                                <div class="flex items-center justify-between mb-4">
                                    <span class="text-[10px] text-rose-300 font-extrabold tracking-widest console-font uppercase flex items-center gap-1.5">
                                        <i data-lucide="file-search" class="w-3.5 h-3.5"></i> Ficha Policial
                                    </span>
                                    <span id="fdCategory" class="text-[9px] px-2 py-0.5 rounded-full liquid-chip text-cyan-300 console-font uppercase">Disco</span>
                                </div>

                                <div class="flex items-center gap-3 mb-3">
                                    <span id="fdEmoji" class="text-3xl">🧬</span>
                                    <h4 id="fdName" class="text-xl font-extrabold text-white">Autopsy</h4>
                                </div>

                                <p id="fdDesc" class="text-xs text-slate-300 leading-relaxed mb-4 flex-grow">
                                    Plataforma forense digital de código abierto construida sobre The Sleuth Kit. Recupera archivos borrados, analiza líneas de tiempo, historiales web y artefactos del sistema.
                                </p>

                                <div class="mb-4">
                                    <span class="text-[10px] text-amber-400 font-bold uppercase console-font tracking-wider">Caso de uso típico</span>
                                    <p id="fdUseCase" class="text-[11px] text-slate-400 mt-1 leading-relaxed">Análisis post-incidente de un disco duro incautado para reconstruir la actividad del sospechoso.</p>
                                </div>

                                <div class="mb-4">
                                    <div class="flex justify-between text-[10px] console-font mb-1.5">
                                        <span class="text-slate-400 uppercase tracking-wider">Adopción en Laboratorios</span>
                                        <span id="fdAdoptionVal" class="text-cyan-400 font-bold">92%</span>
                                    </div>
                                    <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden border border-slate-800">
                                        <div id="fdAdoptionBar" class="match-bar-fill" style="width: 92%;"></div>
                                    </div>
                                </div>

                                <a id="fdLink" href="https://www.autopsy.com" target="_blank" rel="noopener" class="forensic-directive w-full py-2.5 bg-cyan-500/10 border border-cyan-500/30 text-cyan-300 text-xs font-bold uppercase tracking-wider flex items-center justify-center gap-2 rounded-xl">
                                    <i data-lucide="external-link" class="w-4 h-4"></i> Visitar Sitio Oficial
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ANALISTA FORENSE IA (Motor Cognitivo Avanzado) -->
                <div class="relative z-10 mb-10">
                    <div class="liquid-glass p-6 md:p-7">
                        <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
                            <div class="flex items-center gap-2">
                                <i data-lucide="brain-circuit" class="w-5 h-5 text-rose-400"></i>
                                <h3 class="text-lg font-bold text-white">Analista Forense IA</h3>
                                <span class="px-2.5 py-0.5 rounded-full liquid-chip text-rose-300 text-[10px] font-bold console-font flex items-center gap-1"><span class="w-1.5 h-1.5 rounded-full bg-rose-400 animate-pulse"></span> Motor Avanzado</span>
                                <span id="forensic-ai-status" class="ai-status-pill ai-offline"><span class="dot"></span>CLAUDE</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <label class="text-[10px] text-slate-400 uppercase console-font tracking-wider">Modo</label>
                                <select id="forensic-model" onchange="playClick()" class="bg-slate-900 border border-slate-700 rounded-lg px-2.5 py-1.5 text-[11px] focus:outline-none focus:border-rose-500 text-slate-300 transition-colors">
                                    <option value="pericial">🧠 Policial (Máximo rigor)</option>
                                    <option value="equilibrado" selected>✨ Equilibrado</option>
                                    <option value="rapido">⚡ Rápido</option>
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <!-- Entrada del caso -->
                            <div class="flex flex-col gap-3">
                                <label class="text-[10px] font-semibold text-slate-400 uppercase console-font">Descripción del Caso / Escenario de Evidencia</label>
                                <textarea
                                    id="forensic-scenario"
                                    placeholder="Ej: Se incauta un portátil con Windows 11 y un móvil Android tras una sospecha de filtración de datos. El equipo seguía encendido al llegar..."
                                    class="w-full h-[200px] bg-slate-950/90 border border-slate-800 rounded-xl p-4 text-xs text-slate-300 focus:outline-none focus:border-rose-500 focus:ring-1 focus:ring-rose-500/30 transition-all leading-relaxed resize-none"
                                ></textarea>
                                <div class="grid grid-cols-2 gap-2.5">
                                    <button onclick="executeForensicAI('plan')" class="forensic-directive p-3 bg-rose-500/10 border border-rose-500/25 text-left">
                                        <div class="font-bold text-xs text-rose-300">🧭 Plan de Análisis</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Metodología paso a paso.</p>
                                    </button>
                                    <button onclick="executeForensicAI('tools')" class="forensic-directive p-3 bg-cyan-500/10 border border-cyan-500/25 text-left">
                                        <div class="font-bold text-xs text-cyan-300">🛠️ Herramientas</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Software recomendado.</p>
                                    </button>
                                    <button onclick="executeForensicAI('custody')" class="forensic-directive p-3 bg-amber-500/10 border border-amber-500/25 text-left">
                                        <div class="font-bold text-xs text-amber-300">📋 Cadena de Custodia</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Checklist de preservación.</p>
                                    </button>
                                    <button onclick="executeForensicAI('osint')" class="forensic-directive p-3 bg-emerald-500/10 border border-emerald-500/25 text-left">
                                        <div class="font-bold text-xs text-emerald-300">🌐 Vía OSINT</div>
                                        <p class="text-[9px] text-slate-500 mt-0.5">Investigación de fuentes abiertas.</p>
                                    </button>
                                </div>
                            </div>

                            <!-- Salida del analista -->
                            <div class="border border-slate-800 rounded-xl bg-[#030611] overflow-hidden flex flex-col min-h-[300px]">
                                <div class="bg-slate-900/60 px-5 py-3 border-b border-slate-800 flex items-center justify-between">
                                    <span class="text-[10px] text-slate-400 font-bold console-font tracking-wider flex items-center gap-1.5">
                                        <i data-lucide="file-text" class="w-3.5 h-3.5 text-rose-400"></i> INFORME POLICIAL GENERADO
                                    </span>
                                    <button id="btn-copy-forensic" onclick="copyForensicResult(); playClick();" disabled class="p-1.5 hover:bg-slate-800 text-slate-400 hover:text-white rounded border border-transparent disabled:opacity-30 transition-all">
                                        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                                    </button>
                                </div>
                                <div class="p-5 overflow-y-auto max-h-[320px] flex-grow text-left">
                                    <div id="forensic-loader" class="hidden flex-col items-center justify-center py-12">
                                        <i data-lucide="loader-2" class="w-6 h-6 text-rose-400 animate-spin mb-2"></i>
                                        <span class="text-xs text-slate-400 font-mono">El analista forense está procesando el expediente...</span>
                                    </div>
                                    <div id="forensic-idle" class="text-slate-500 text-xs italic text-center py-12">
                                        Describe el caso y selecciona una directiva. El analista emitirá un informe estructurado en formato policial.
                                    </div>
                                    <div id="forensic-output" class="prose max-w-none hidden"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- RECURSOS WEB OFICIALES + GLOSARIO -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 relative z-10 mb-8">

                    <!-- Recursos Web Oficiales -->
                    <div>
                        <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                            <i data-lucide="globe-lock" class="w-5 h-5 text-cyan-400"></i>
                            Recursos Web Forenses & Policiales
                        </h3>

                        <div class="space-y-4">
                            <!-- Policía & Agencias -->
                            <div>
                                <span class="text-[10px] text-rose-400 font-extrabold uppercase tracking-widest console-font">Policía & Agencias</span>
                                <div class="grid grid-cols-1 gap-2 mt-2">
                                    <a href="https://www.interpol.int" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🌍 INTERPOL <span class="text-[10px] font-normal text-slate-400">— Cooperación policial mundial</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.europol.europa.eu" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🇪🇺 Europol <span class="text-[10px] font-normal text-slate-400">— Ciberdelito (informe IOCTA)</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.policia.es" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🛡️ Policía Nacional <span class="text-[10px] font-normal text-slate-400">— España</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.guardiacivil.es" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🦅 Guardia Civil <span class="text-[10px] font-normal text-slate-400">— Grupo de Delitos Telemáticos</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.fbi.gov" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🇺🇸 FBI <span class="text-[10px] font-normal text-slate-400">— Cyber Division & IC3</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                </div>
                            </div>

                            <!-- Ciencia Forense & Estándares -->
                            <div>
                                <span class="text-[10px] text-amber-400 font-extrabold uppercase tracking-widest console-font">Ciencia Forense & Estándares</span>
                                <div class="grid grid-cols-1 gap-2 mt-2">
                                    <a href="https://enfsi.eu" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🔬 ENFSI <span class="text-[10px] font-normal text-slate-400">— Red Europea de Institutos Forenses</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.nist.gov" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">📐 NIST <span class="text-[10px] font-normal text-slate-400">— Estándares y guías forenses</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.mjusticia.gob.es" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">⚗️ INTCF <span class="text-[10px] font-normal text-slate-400">— Toxicología y Ciencias Forenses</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.incibe.es" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🔐 INCIBE <span class="text-[10px] font-normal text-slate-400">— Ciberseguridad (España)</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.ccn-cert.cni.es" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🛰️ CCN-CERT <span class="text-[10px] font-normal text-slate-400">— Respuesta a incidentes</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                </div>
                            </div>

                            <!-- OSINT & Inteligencia -->
                            <div>
                                <span class="text-[10px] text-emerald-400 font-extrabold uppercase tracking-widest console-font">OSINT & Inteligencia</span>
                                <div class="grid grid-cols-1 gap-2 mt-2">
                                    <a href="https://www.virustotal.com" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🦠 VirusTotal <span class="text-[10px] font-normal text-slate-400">— Análisis de malware y URLs</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://www.shodan.io" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">📡 Shodan <span class="text-[10px] font-normal text-slate-400">— Buscador de dispositivos expuestos</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                    <a href="https://haveibeenpwned.com" target="_blank" rel="noopener" class="resource-row liquid-glass px-4 py-2.5 flex items-center justify-between" onclick="playClick()">
                                        <span class="text-xs font-bold text-white flex items-center gap-2">🔓 Have I Been Pwned <span class="text-[10px] font-normal text-slate-400">— Filtraciones de credenciales</span></span>
                                        <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 text-cyan-400"></i>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Glosario + Test Forense -->
                    <div class="flex flex-col gap-6">
                        <!-- Glosario Forense -->
                        <div>
                            <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                                <i data-lucide="book-marked" class="w-5 h-5 text-rose-400"></i>
                                Glosario Pericial
                            </h3>
                            <div class="grid grid-cols-1 gap-2 max-h-[260px] overflow-y-auto pr-2">
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Cadena de Custodia]</strong> Documentación íntegra del manejo de una evidencia desde su recogida hasta el juicio, garantizando que no fue alterada.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Adquisición Forense]</strong> Copia bit a bit (imagen) de un soporte preservando el original mediante bloqueadores de escritura.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Hash / Integridad]</strong> Huella digital (MD5 / SHA-256) que verifica matemáticamente que la evidencia no ha cambiado.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Dactiloscopia]</strong> Identificación de personas a través del estudio de las crestas papilares de las huellas dactilares.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Informe Pericial]</strong> Documento técnico-legal emitido por un perito que expone hallazgos, método y conclusiones ante un tribunal.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[Artefacto Volátil]</strong> Dato presente solo en memoria RAM (procesos, conexiones, claves) que se pierde al apagar el equipo.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[IOC]</strong> Indicador de Compromiso: rastro (hash, IP, dominio) que evidencia una intrusión o actividad maliciosa.
                                </div>
                                <div class="p-2.5 liquid-glass text-[11px]">
                                    <strong class="text-rose-400 font-mono">[ISO 27037]</strong> Norma internacional de directrices para la identificación, recogida y preservación de evidencia digital.
                                </div>
                            </div>
                        </div>

                        <!-- Test Forense -->
                        <div>
                            <h3 class="text-xs font-bold text-slate-400 tracking-wider uppercase mb-2 console-font">Test Forense (6 Qs - Pulsa para revelar)</h3>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 max-h-[200px] overflow-y-auto pr-2">
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">1. ¿Qué garantiza la cadena de custodia?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">La integridad y trazabilidad de la prueba.</p>
                                </div>
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">2. ¿Qué algoritmo verifica integridad?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">Funciones hash (SHA-256, MD5).</p>
                                </div>
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">3. ¿Herramienta para forense de RAM?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">Volatility Framework.</p>
                                </div>
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">4. ¿Qué evita un bloqueador de escritura?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">Modificar el original al adquirirlo.</p>
                                </div>
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">5. ¿Qué es OSINT?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">Inteligencia de fuentes abiertas.</p>
                                </div>
                                <div class="p-3 liquid-glass cursor-pointer text-left" onclick="this.classList.toggle('revealed-ans'); playClick();">
                                    <p class="text-[11px] font-bold text-slate-200">6. ¿Norma de evidencia digital?</p>
                                    <p class="ans-text text-[10px] text-rose-400 font-mono mt-1">ISO/IEC 27037.</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- CONSOLA DE DIAGNÓSTICO (Terminal) -->
        <section id="console-box" class="mb-14">
            <div class="glass-panel p-6 relative overflow-hidden">
                <div class="flex items-center justify-between border-b border-slate-800 pb-3 mb-4">
                    <div class="flex items-center gap-2">
                        <span class="w-3 h-3 rounded-full bg-red-500"></span>
                        <span class="w-3 h-3 rounded-full bg-yellow-500"></span>
                        <span class="w-3 h-3 rounded-full bg-green-500"></span>
                        <span class="text-xs font-extrabold tracking-widest text-slate-400 console-font ml-2">UNAI_CYBER_TERMINAL_V3.8</span>
                    </div>
                    <span class="text-[10px] text-cyan-400 font-bold console-font">ESTADO: ONLINE</span>
                </div>

                <!-- Cuerpo de la Consola -->
                <div class="bg-black/80 rounded-xl p-5 border border-slate-800 min-h-[160px] console-font text-xs text-slate-300 flex flex-col justify-between font-mono">
                    <div id="consoleText" class="space-y-1 overflow-y-auto max-h-[120px] text-left">
                        <p class="text-slate-500">&gt; Iniciando terminal forense en el IES Benalmádena...</p>
                        <p class="text-cyan-400">&gt; Conexión de puertos de telemetría completa.</p>
                        <p class="text-white">&gt; Bienvenido a los expedientes unificados. Usa las acciones de abajo para inyectar scripts en la consola o interactúa con los simuladores de arriba.</p>
                    </div>

                    <!-- Botones de Acción de la Consola -->
                    <div class="mt-4 pt-3 border-t border-slate-800/80 flex flex-wrap gap-2 justify-start">
                        <button onclick="runConsoleCommand('syslog')" class="px-3 py-1.5 rounded bg-slate-900 border border-slate-800 text-slate-400 hover:text-white transition-all hover:border-cyan-500/40">
                            run syslog.sh
                        </button>
                        <button onclick="runConsoleCommand('pc-bench')" class="px-3 py-1.5 rounded bg-slate-900 border border-slate-800 text-slate-400 hover:text-white transition-all hover:border-purple-500/40">
                            run setup_bench.sh
                        </button>
                        <button onclick="runConsoleCommand('bio-extract')" class="px-3 py-1.5 rounded bg-slate-900 border border-slate-800 text-slate-400 hover:text-white transition-all hover:border-green-500/40">
                            run bio_database.sh
                        </button>
                        <button onclick="runConsoleCommand('invenio-core')" class="px-3 py-1.5 rounded bg-slate-900 border border-slate-800 text-slate-400 hover:text-white transition-all hover:border-blue-500/40">
                            run invenio_core.sh
                        </button>
                        <button onclick="runConsoleCommand('clear')" class="px-3 py-1.5 rounded bg-slate-900 border border-slate-800 text-slate-400 hover:text-white transition-all hover:border-red-500/40">
                            clear logs
                        </button>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="mx-auto py-8 px-4 border-t border-slate-900 text-center text-xs text-slate-500 console-font flex flex-col sm:flex-row items-center justify-between gap-4" style="max-width: 1480px;">
        <div>
            <span>Diseñado con pasión por Unai · Investigador & Desarrollador</span>
        </div>
        <div class="flex flex-wrap justify-center gap-3">
            <span class="hover:text-cyan-400 transition-colors cursor-pointer" onclick="scrollToSection('invenio-section')">Invenio Labs</span>
            <span class="hidden sm:inline">·</span>
            <span class="hover:text-cyan-400 transition-colors cursor-pointer" onclick="scrollToSection('setup-section')">Setup PC 2.0</span>
            <span class="hidden sm:inline">·</span>
            <span class="hover:text-cyan-400 transition-colors cursor-pointer" onclick="scrollToSection('bio-section')">Base Biològica v3</span>
            <span class="hidden sm:inline">·</span>
            <span class="hover:text-cyan-400 transition-colors cursor-pointer" onclick="scrollToSection('notes-section')">Notas IA</span>
            <span class="hidden sm:inline">·</span>
            <span class="hover:text-rose-400 transition-colors cursor-pointer" onclick="scrollToSection('forensic-section')">Criminología Forense</span>
            <span class="hidden sm:inline">·</span>
            <span class="hover:text-emerald-400 transition-colors cursor-pointer" onclick="scrollToSection('auth-section')">Acceso Seguro</span>
        </div>
    </footer>

    <!-- Script de Inicialización y Lógica Expandida -->
    <script>

        /* ============================================================
           ✦ MOTOR DE IA REAL — Anthropic Claude (funciona en artifacts) ✦
           Antes los 3 sistemas llamaban a Gemini con API key vacía y SOLO
           mostraban texto enlatado. Ahora hablan con Claude de verdad,
           con efecto de streaming, citas web y degradación elegante.
           ============================================================ */
        const CLAUDE_MODEL = "claude-sonnet-4-20250514";
        const CLAUDE_ENDPOINT = "https://api.anthropic.com/v1/messages";
        let aiOnline = null; // null = sin probar, true = en línea, false = offline

        // Acceso seguro a localStorage (degrada con elegancia en modo privado / file://)
        function lsGet(k) { try { return localStorage.getItem(k); } catch (e) { return null; } }
        function lsSet(k, v) { try { localStorage.setItem(k, v); } catch (e) {} }

        // Convierte el historial estilo Gemini ({role:'model'|'user', parts:[{text}]})
        // al formato de Anthropic, garantizando alternancia y arranque en 'user'.
        function toAnthropicMessages(history) {
            let msgs = history.map(m => ({
                role: m.role === "model" ? "assistant" : "user",
                content: (m.parts || []).map(p => p.text).join("\n").trim()
            })).filter(m => m.content.length);
            while (msgs.length && msgs[0].role === "assistant") msgs.shift();
            const merged = [];
            for (const m of msgs) {
                const last = merged[merged.length - 1];
                if (last && last.role === m.role) last.content += "\n\n" + m.content;
                else merged.push({ role: m.role, content: m.content });
            }
            if (merged.length && merged[merged.length - 1].role !== "user") {
                merged.push({ role: "user", content: "(continúa)" });
            }
            return merged;
        }

        // Llamada central a Claude. Devuelve { text, sources }.
        /* ============================================================
           ✦ AMPLIACIÓN NX — Conexión REAL con Google (Gemini) ✦
           Capa de configuración + cliente Gemini con búsqueda web real
           (grounding con Google Search) + despachador que decide el
           proveedor sin romper ninguna de las llamadas existentes.
           ============================================================ */

        // --- Configuración de IA persistida en localStorage ---
        const NX_AI_KEYS = {
            provider: 'ai_provider',     // 'auto' | 'gemini' | 'anthropic'
            geminiKey: 'gemini_key',
            geminiModel: 'gemini_model',
            clientId: 'google_client_id'
        };
        function getAICfg() {
            return {
                provider: lsGet(NX_AI_KEYS.provider) || 'auto',
                geminiKey: (lsGet(NX_AI_KEYS.geminiKey) || '').trim(),
                geminiModel: lsGet(NX_AI_KEYS.geminiModel) || 'gemini-2.5-flash',
                clientId: (lsGet(NX_AI_KEYS.clientId) || '').trim()
            };
        }
        function setAICfg(patch) {
            if (!patch) return getAICfg();
            if ('provider' in patch) lsSet(NX_AI_KEYS.provider, patch.provider || 'auto');
            if ('geminiKey' in patch) lsSet(NX_AI_KEYS.geminiKey, (patch.geminiKey || '').trim());
            if ('geminiModel' in patch) lsSet(NX_AI_KEYS.geminiModel, patch.geminiModel || 'gemini-2.5-flash');
            if ('clientId' in patch) lsSet(NX_AI_KEYS.clientId, (patch.clientId || '').trim());
            return getAICfg();
        }
        // ¿Qué proveedor toca usar de verdad?
        function nxResolveProvider() {
            const c = getAICfg();
            if (c.provider === 'gemini') return 'gemini';
            if (c.provider === 'anthropic') return 'anthropic';
            // auto: si hay clave Gemini la usamos (conexión Google real); si no, Anthropic.
            return c.geminiKey ? 'gemini' : 'anthropic';
        }

        // Convierte mensajes estilo Anthropic [{role:'user'|'assistant',content}]
        // a 'contents' de Gemini [{role:'user'|'model',parts:[{text}]}].
        function nxToGeminiContents(messages) {
            return (messages || [])
                .map(m => ({
                    role: m.role === 'assistant' ? 'model' : 'user',
                    parts: [{ text: typeof m.content === 'string' ? m.content : (m.content || []).map(b => b.text || '').join('\n') }]
                }))
                .filter(c => c.parts[0].text && c.parts[0].text.length);
        }

        // --- Cliente Gemini REAL (Google) — devuelve { text, sources } ---
        async function callGemini({ system, messages, maxTokens = 2048, useWebSearch = false }) {
            const cfg = getAICfg();
            if (!cfg.geminiKey) {
                throw new Error('Falta la clave de Google AI Studio. Ábrela en ⚙ Ajustes de IA y pega tu clave gratuita.');
            }
            const model = cfg.geminiModel || 'gemini-2.5-flash';
            const endpoint = 'https://generativelanguage.googleapis.com/v1beta/models/' + encodeURIComponent(model) + ':generateContent';
            const contents = nxToGeminiContents(messages);

            function buildBody(searchToolKind) {
                const body = {
                    contents,
                    generationConfig: { maxOutputTokens: maxTokens, temperature: 0.8 }
                };
                if (system) body.system_instruction = { parts: [{ text: system }] };
                if (useWebSearch && searchToolKind === 'modern') body.tools = [{ google_search: {} }];
                else if (useWebSearch && searchToolKind === 'legacy') body.tools = [{ google_search_retrieval: {} }];
                return body;
            }

            async function doFetch(searchToolKind) {
                return fetch(endpoint, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'x-goog-api-key': cfg.geminiKey },
                    body: JSON.stringify(buildBody(searchToolKind))
                });
            }

            // 1er intento: herramienta moderna (google_search). Si el modelo es
            // antiguo y la rechaza, reintentamos con google_search_retrieval.
            let response = await doFetch(useWebSearch ? 'modern' : 'none');
            if (!response.ok && useWebSearch && (response.status === 400 || response.status === 404)) {
                let probe = '';
                try { probe = await response.clone().text(); } catch (e) {}
                if (/google_search|tool|unknown|unsupported|retrieval/i.test(probe)) {
                    response = await doFetch('legacy');
                }
            }
            if (!response.ok) {
                let detail = '';
                try { detail = await response.text(); } catch (e) {}
                let hint = '';
                if (response.status === 400 && /API_KEY_INVALID|API key not valid/i.test(detail)) hint = ' (clave inválida — revísala en ⚙ Ajustes de IA)';
                else if (response.status === 403) hint = ' (clave sin permisos o API no habilitada)';
                else if (response.status === 429) hint = ' (límite de cuota alcanzado, prueba en un minuto)';
                throw new Error('Gemini HTTP ' + response.status + hint + ' :: ' + detail.slice(0, 200));
            }
            const data = await response.json();
            let text = '';
            const sources = [];
            const seen = new Set();
            const cand = data && data.candidates && data.candidates[0];
            if (cand && cand.content && Array.isArray(cand.content.parts)) {
                text = cand.content.parts.map(p => p.text || '').join('');
            }
            const gm = cand && cand.groundingMetadata;
            if (gm && Array.isArray(gm.groundingChunks)) {
                for (const ch of gm.groundingChunks) {
                    const w = ch && ch.web;
                    if (w && w.uri && !seen.has(w.uri)) { seen.add(w.uri); sources.push({ uri: w.uri, title: w.title || w.uri }); }
                }
            }
            if (!text && cand && cand.finishReason && cand.finishReason !== 'STOP') {
                text = '⚠️ La respuesta se detuvo (' + cand.finishReason + '). Reformula o reduce la petición.';
            }
            aiOnline = true;
            return { text: (text || '').trim(), sources };
        }

        // --- DESPACHADOR: este es el nuevo callClaude que usan TODOS los módulos ---
        // Decide entre Gemini (Google real) y Anthropic, manteniendo la misma firma
        // y el mismo formato de retorno { text, sources }. Cero cambios en las llamadas.
        async function callClaude(opts) {
            const provider = nxResolveProvider();
            if (provider === 'gemini') {
                try {
                    return await callGemini(opts);
                } catch (err) {
                    // En modo 'auto' intentamos Anthropic como red de seguridad
                    // (útil si el portal se abre dentro de Claude).
                    if (getAICfg().provider === 'auto') {
                        try { return await callAnthropic(opts); } catch (e2) { /* propaga el original */ }
                    }
                    throw err;
                }
            }
            return await callAnthropic(opts);
        }

        // Exponemos utilidades para el panel de ajustes (script independiente).
        window.getAICfg = getAICfg;
        window.setAICfg = setAICfg;
        window.callGemini = callGemini;
        window.callClaude = callClaude;
        window.nxResolveProvider = nxResolveProvider;

        async function callAnthropic({ system, messages, maxTokens = 2048, useWebSearch = false }) {
            const body = { model: CLAUDE_MODEL, max_tokens: maxTokens, messages };
            if (system) body.system = system;
            if (useWebSearch) body.tools = [{ type: "web_search_20250305", name: "web_search", max_uses: 5 }];

            const response = await fetch(CLAUDE_ENDPOINT, {
                method: "POST",
                headers: { "Content-Type": "application/json" },
                body: JSON.stringify(body)
            });
            if (!response.ok) {
                let detail = "";
                try { detail = await response.text(); } catch (e) {}
                throw new Error("HTTP " + response.status + " :: " + detail.slice(0, 240));
            }
            const data = await response.json();
            let text = "";
            const sources = [];
            const seen = new Set();
            if (Array.isArray(data.content)) {
                for (const block of data.content) {
                    if (block.type === "text") {
                        text += block.text;
                        if (Array.isArray(block.citations)) {
                            for (const c of block.citations) {
                                const u = c.url || c.source;
                                if (u && !seen.has(u)) { seen.add(u); sources.push({ uri: u, title: c.title || u }); }
                            }
                        }
                    } else if (block.type === "web_search_tool_result" && Array.isArray(block.content)) {
                        for (const r of block.content) {
                            if (r.url && !seen.has(r.url)) { seen.add(r.url); sources.push({ uri: r.url, title: r.title || r.url }); }
                        }
                    }
                }
            }
            aiOnline = true;
            return { text: text.trim(), sources };
        }

        // Renderiza texto progresivamente (efecto streaming) parseando Markdown.
        // getEl debe devolver el contenedor (puede recrearse entre frames).
        function typeReveal(getEl, fullText, { markdown = true, speed = 9, onUpdate, onDone } = {}) {
            const total = fullText.length;
            let i = 0;
            const step = Math.max(2, Math.round(total / 260));
            let lastParse = 0;
            function frame() {
                const el = getEl();
                if (!el) return;
                i = Math.min(total, i + step);
                const partial = fullText.slice(0, i);
                const now = performance.now();
                if (markdown) {
                    // Parseamos en cortes para no saturar; siempre al final.
                    if (now - lastParse > 45 || i >= total) {
                        el.innerHTML = (window.marked ? marked.parse(partial) : partial);
                        el.classList.toggle('stream-caret', i < total);
                        lastParse = now;
                    }
                } else {
                    el.textContent = partial;
                }
                if (onUpdate) onUpdate(partial);
                if (i < total) {
                    setTimeout(() => requestAnimationFrame(frame), speed);
                } else {
                    el.classList.remove('stream-caret');
                    if (onDone) onDone();
                }
            }
            frame();
        }

        // Refleja el estado del proveedor de IA en una píldora visual.
        function setAiStatus(id, state) {
            const el = document.getElementById(id);
            if (!el) return;
            const map = {
                online:   ['ai-online',   'IA: CLAUDE EN LÍNEA'],
                offline:  ['ai-offline',  'IA: MODO LOCAL'],
                thinking: ['ai-thinking', 'IA: PENSANDO…']
            };
            const [cls, label] = map[state] || map.offline;
            el.className = 'ai-status-pill ' + cls;
            el.innerHTML = '<span class="dot"></span>' + label;
        }
        
        let isAudioEnabled = true;
        const CyberAudio = {
            ctx: null,
            init() {
                if (!this.ctx) {
                    this.ctx = new (window.AudioContext || window.webkitAudioContext)();
                }
            },
            playClick() {
                if (!isAudioEnabled) return;
                this.init();
                if (this.ctx.state === 'suspended') this.ctx.resume();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                
                osc.type = 'sine';
                osc.frequency.setValueAtTime(1000, now);
                osc.frequency.exponentialRampToValueAtTime(300, now + 0.08);
                
                gain.gain.setValueAtTime(0.08, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
                
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.08);
            },
            playExplosion() {
                if (!isAudioEnabled) return;
                this.init();
                if (this.ctx.state === 'suspended') this.ctx.resume();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(120, now);
                osc.frequency.linearRampToValueAtTime(15, now + 0.25);
                
                gain.gain.setValueAtTime(0.12, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
                
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.25);
            },
            playLaserSweep() {
                if (!isAudioEnabled) return;
                this.init();
                if (this.ctx.state === 'suspended') this.ctx.resume();
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(400, now);
                osc.frequency.exponentialRampToValueAtTime(1800, now + 0.3);
                
                gain.gain.setValueAtTime(0.06, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
                
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.3);
            },
            playNotification() {
                if (!isAudioEnabled) return;
                this.init();
                if (this.ctx.state === 'suspended') this.ctx.resume();
                const now = this.ctx.currentTime;
                
                [880, 1320].forEach(f => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(f, now);
                    gain.gain.setValueAtTime(0.04, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
                    osc.connect(gain);
                    gain.connect(this.ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.15);
                });
            }
        };

        function toggleAudio() {
            isAudioEnabled = !isAudioEnabled;
            const btn = document.getElementById('audioToggleBtn');
            const icon = document.getElementById('audioIcon');
            const text = document.getElementById('audioStatusText');
            
            if (isAudioEnabled) {
                btn.className = "px-3 py-1.5 rounded-lg border border-cyan-500/20 bg-cyan-500/5 hover:bg-cyan-500/15 text-cyan-400 text-xs font-semibold flex items-center gap-2 transition-all";
                icon.className = "w-4 h-4 text-cyan-400";
                text.textContent = "AUDIO: SINTETIZADO";
                CyberAudio.playNotification();
            } else {
                btn.className = "px-3 py-1.5 rounded-lg border border-slate-800 bg-slate-900/45 hover:bg-slate-900 text-slate-500 text-xs font-semibold flex items-center gap-2 transition-all";
                icon.className = "w-4 h-4 text-slate-500";
                text.textContent = "AUDIO: SILENCIADO";
            }
        }

        function playClick() {
            CyberAudio.playClick();
        }

        function changeMatrixTheme(theme) {
            document.body.className = "p-4 md:p-8"; // Reset
            if (theme !== 'default') {
                document.body.classList.add(`theme-${theme}`);
            }
            CyberAudio.playNotification();
            addConsoleLog(`&gt; Matriz HUD cambiada con éxito al espectro: ${theme.toUpperCase()}`, "text-cyan-400");
        }

        // Control del menú desplegable de Proyectos (Dropdown)
        const projectsTrigger = document.getElementById('projectsTrigger');
        const dropdownArrow = document.getElementById('dropdownArrow');

        // Estado global de NotebookLM / Fuentes ingestionadas
        let ingestedFiles = [];
        let totalImpacts = 0;

        projectsTrigger.addEventListener('click', (e) => {
            if (window.innerWidth <= 1024) {
                projectsTrigger.classList.toggle('active-mobile');
                dropdownArrow.style.transform = projectsTrigger.classList.contains('active-mobile') ? 'rotate(180deg)' : 'rotate(0deg)';
                e.stopPropagation();
            }
        });

        document.addEventListener('click', () => {
            projectsTrigger.classList.remove('active-mobile');
            dropdownArrow.style.transform = 'rotate(0deg)';
        });

        // Desplazamiento suave de secciones
        function scrollToSection(id) {
            const element = document.getElementById(id);
            if (element) {
                element.scrollIntoView({ behavior: 'smooth' });
                const panel = element.querySelector('.glass-panel');
                if (panel) {
                    panel.style.borderColor = 'var(--neon-primary)';
                    setTimeout(() => {
                        panel.style.borderColor = 'var(--glass-border)';
                    }, 1500);
                }
            }
        }

        // --- DIAGNÓSTICO INTERACTIVO DE HARDWARE SVG ---
        const svgHardwareDiagnostics = {
            cpu: {
                txt: "&gt; CPU: Intel Core i3-12100F. 4 Cores / 8 Threads. Voltaje Core: 1.12V. Temp: 42°C. Operación en White List de W11 verificada.",
                color: "text-purple-400"
            },
            gpu: {
                txt: "&gt; GPU: NVIDIA GeForce GTX 1060 6GB. Interfaz: PCIe 4.0 x16. Temp: 58°C en carga. Carga de bus maximizada sin cuellos de botella.",
                color: "text-blue-400"
            },
            ram: {
                txt: "&gt; RAM: Kingston Fury Beast 16GB DDR4. Frecuencia activa: 3200MHz. Bus: Dual Channel. Velocidad de lectura de datos óptima.",
                color: "text-emerald-400"
            },
            psu: {
                txt: "&gt; PSU: MSI MAG A550BN 550W. Eficiencia: ~87% (80+ Bronze). Estabilidad de raíles de 12V estable. Cero anomalías eléctricas.",
                color: "text-red-400"
            }
        };

        function selectSvgHardware(part) {
            document.querySelectorAll('.chassis-part').forEach(el => el.classList.remove('active'));
            
            const element = document.getElementById(`svg-${part}`);
            if (element) {
                element.classList.add('active');
            }

            const diagnostic = svgHardwareDiagnostics[part];
            const outputText = document.getElementById('svgDiagnosticText');
            
            outputText.innerText = diagnostic.txt;
            outputText.className = `text-xs font-mono leading-relaxed ${diagnostic.color}`;
            
            CyberAudio.playClick();
            addConsoleLog(diagnostic.txt, diagnostic.color);
        }

        // Lógica de Telemetría interactiva de Setup PC 2.0
        const setupSpecs = {
            antiguo: {
                cpu: "Intel Core i5-4570 @ 3.20 GHz (Año 2013)",
                gpu: "GTX 1060 6GB (Cuello de botella severo)",
                ram: "~12.8 GB/s (Sencillo DDR3 800MHz)",
                bottleneck: "42% - Rendimiento de GPU limitado",
                fps: "40-65 FPS en títulos modernos",
                w11: "BLOQUEADO (Sin TPM 2.0 y CPU no admitida)",
                w11Color: "text-red-400 font-bold",
                bottleneckColor: "text-red-400"
            },
            nuevo: {
                cpu: "Intel Core i3-12100F (Fuerza de 12ª Gen)",
                gpu: "GTX 1060 6GB (Exprimida al 100%)",
                ram: "~51 GB/s (Dual Channel DDR4 @3200MHz)",
                bottleneck: "0% - Rendimiento Totalmente Liberado",
                fps: "120-160 FPS en títulos competitivos",
                w11: "COMPATIBLE (Soporte Oficial & TPM 2.0 en MSI PRO)",
                w11Color: "text-emerald-400 font-bold",
                bottleneckColor: "text-emerald-400"
            }
        };

        function selectSetup(type) {
            const btnAntiguo = document.getElementById('btnSetupAntiguo');
            const btnNuevo = document.getElementById('btnSetupNuevo');
            const specs = setupSpecs[type];

            if (type === 'antiguo') {
                btnAntiguo.className = "px-3 py-2 rounded-xl border border-red-500 bg-red-500/20 text-white text-xs font-bold transition-all";
                btnNuevo.className = "px-3 py-2 rounded-xl border border-purple-500/20 bg-purple-500/5 text-purple-400 text-xs font-bold transition-all";
                addConsoleLog("&gt; Analizando PC de Medion... ¡Detección de Cuello de Botella y Bloqueo de W11!", "text-red-400");
                CyberAudio.playExplosion();
            } else {
                btnAntiguo.className = "px-3 py-2 rounded-xl border border-red-500/20 bg-red-500/5 text-red-400 text-xs font-bold transition-all";
                btnNuevo.className = "px-3 py-2 rounded-xl border border-purple-500 bg-purple-500/20 text-white text-xs font-bold transition-all";
                addConsoleLog("&gt; Diagnosticando Actualización a Windows 11... CPU admitida, TPM 2.0 Activo y 0% Cuello de Botella.", "text-emerald-400");
                CyberAudio.playNotification();
            }

            document.getElementById('teleCpu').innerText = specs.cpu;
            document.getElementById('teleGpu').innerText = specs.gpu;
            document.getElementById('teleRam').innerText = specs.ram;
            
            const btnBottleneck = document.getElementById('teleBottleneck');
            btnBottleneck.innerText = specs.bottleneck;
            btnBottleneck.className = `font-extrabold ${specs.bottleneckColor}`;

            document.getElementById('teleFps').innerText = specs.fps;
            
            const btnW11 = document.getElementById('teleWindows11');
            btnW11.innerText = specs.w11;
            btnW11.className = `text-[10px] font-extrabold ${specs.w11Color}`;
        }

        // --- PLACA DE PETRI AVANZADA (COLISIONES, CICLO LÍTICO Y FAGOCITOSIS) ---
        const petriDish = document.getElementById('integratedPetriDish');

        // ===== Estado del ecosistema vivo =====
        const PETRI = {
            cap: 70,            // tope de población para mantener fluidez
            paused: false,
            nutrientsMax: 14,
            running: true,
            fps: 0, _frames: 0, _lastFps: performance.now()
        };
        const MICROBE_META = {
            bacilo:    { color: '#10b981', shape: 'bacilo-ent',    label: 'Bacilo (bacteria)' },
            coco:      { color: '#00f2ff', shape: 'coco-ent',      label: 'Coco (bacteria)' },
            ameba:     { color: '#fbbf24', shape: 'ameba-ent',     label: 'Ameba (protozoo)' },
            paramecio: { color: '#a855f7', shape: 'paramecio-ent', label: 'Paramecio (ciliado)' },
            virus:     { color: '#ff4757', shape: 'virus-ent',     label: 'Virus (bacteriófago)' }
        };

        function countMicrobes(type) {
            const sel = type ? `.microbe[data-type="${type}"]` : '.microbe';
            return petriDish.querySelectorAll(sel).length;
        }

        // Fábrica de un organismo (reutilizada por inyección, mitosis y lisis)
        function makeMicrobeEl(type, x, y, energy) {
            const meta = MICROBE_META[type] || MICROBE_META.bacilo;
            const wrapper = document.createElement('div');
            wrapper.className = 'microbe flex items-center justify-center';
            wrapper.setAttribute('data-type', type);
            wrapper.setAttribute('data-mass', '1');
            wrapper.setAttribute('data-energy', String(energy != null ? energy : 100));
            wrapper.title = meta.label;
            wrapper.style.color = meta.color;
            const vis = document.createElement('div');
            vis.className = meta.shape;
            wrapper.appendChild(vis);
            wrapper.style.left = `${x != null ? x : (Math.random() * 80 + 5)}%`;
            wrapper.style.top  = `${y != null ? y : (Math.random() * 80 + 5)}%`;
            return wrapper;
        }

        function spawnMicrobe(type, x, y, silent) {
            if (countMicrobes() >= PETRI.cap + 20) {
                addConsoleLog('&gt; PLACA SATURADA: limita la población o esteriliza.', 'text-amber-400');
                return;
            }
            const wrapper = makeMicrobeEl(type, x, y, type === 'virus' ? 80 : 100);
            petriDish.appendChild(wrapper);
            animateMicrobe(wrapper);
            // pequeño destello de aparición
            spawnBurst(parseFloat(wrapper.style.left), parseFloat(wrapper.style.top), MICROBE_META[type].color);
            if (!silent) {
                CyberAudio.playClick();
                addConsoleLog(`&gt; Espécimen inyectado en Petri: ${type.toUpperCase()}`, "text-cyan-400");
            }
            updateScopeHud();
        }

        function animateMicrobe(el) {
            let angle = Math.random() * Math.PI * 2;
            const type = el.getAttribute('data-type');
            let baseSpeed = type === 'virus' ? 2.2 : type === 'paramecio' ? 1.3 : type === 'ameba' ? 0.5 : (0.5 + Math.random() * 0.9);

            function move() {
                if (!petriDish.contains(el)) return;
                if (PETRI.paused) { requestAnimationFrame(move); return; }
                if (el.classList.contains('infected-halt')) { requestAnimationFrame(move); return; }

                let cx = parseFloat(el.style.left);
                let cy = parseFloat(el.style.top);

                // Estería suave hacia el nutriente más cercano (sólo no-virus)
                if (type !== 'virus' && Math.random() < 0.08) {
                    const target = nearestNutrient(cx, cy);
                    if (target) {
                        const desired = Math.atan2(target.y - cy, target.x - cx);
                        let diff = desired - angle;
                        while (diff > Math.PI) diff -= Math.PI * 2;
                        while (diff < -Math.PI) diff += Math.PI * 2;
                        angle += diff * 0.35;
                    }
                }
                angle += (Math.random() - 0.5) * 0.4;
                const energyFactor = 0.7 + (parseFloat(el.getAttribute('data-energy')) || 50) / 200;
                const speed = baseSpeed * energyFactor;
                let nx = cx + Math.cos(angle) * speed * 0.3;
                let ny = cy + Math.sin(angle) * speed * 0.3;
                if (nx < 4 || nx > 91) { angle = Math.PI - angle; nx = cx; }
                if (ny < 4 || ny > 91) { angle = -angle; ny = cy; }
                el.style.left = `${nx}%`;
                el.style.top = `${ny}%`;
                requestAnimationFrame(move);
            }
            requestAnimationFrame(move);
        }

        // ===== Nutrientes =====
        function nearestNutrient(x, y) {
            let best = null, bestD = Infinity;
            petriDish.querySelectorAll('.nutrient').forEach(n => {
                const nx = parseFloat(n.style.left), ny = parseFloat(n.style.top);
                const d = Math.hypot(nx - x, ny - y);
                if (d < bestD) { bestD = d; best = { x: nx, y: ny, el: n }; }
            });
            return best;
        }
        function addNutrient() {
            if (petriDish.querySelectorAll('.nutrient').length >= PETRI.nutrientsMax) return;
            const n = document.createElement('div');
            n.className = 'nutrient';
            n.style.left = `${Math.random() * 86 + 4}%`;
            n.style.top = `${Math.random() * 86 + 4}%`;
            petriDish.appendChild(n);
        }

        // ===== Efectos =====
        function spawnBurst(x, y, color) {
            const b = document.createElement('div');
            b.className = 'bio-burst';
            b.style.left = x + '%'; b.style.top = y + '%';
            b.style.color = color || '#fff';
            petriDish.appendChild(b);
            setTimeout(() => b.remove(), 600);
        }
        function killMicrobe(el, reason) {
            if (!petriDish.contains(el)) return;
            el.style.transition = 'opacity 0.5s, transform 0.5s';
            el.style.opacity = '0';
            el.style.transform = (el.style.transform || '') + ' scale(0.2)';
            setTimeout(() => el.remove(), 480);
        }

        // ===== Motor físico de interacciones (cada 140ms) =====
        setInterval(() => {
            if (PETRI.paused) return;
            const microbes = Array.from(petriDish.querySelectorAll('.microbe'));
            const pRect = petriDish.getBoundingClientRect();

            // Consumo de nutrientes + decaimiento de energía
            microbes.forEach(el => {
                const type = el.getAttribute('data-type');
                let energy = parseFloat(el.getAttribute('data-energy')) || 0;
                // El virus sin huésped se degrada más rápido
                const decay = type === 'virus' ? 1.6 : 0.6;
                energy -= decay;

                if (type !== 'virus') {
                    const cx = parseFloat(el.style.left), cy = parseFloat(el.style.top);
                    const near = nearestNutrient(cx, cy);
                    if (near && Math.hypot(near.x - cx, near.y - cy) < 5) {
                        near.el.remove();
                        energy = Math.min(140, energy + 28);
                        spawnBurst(cx, cy, '#34d399');
                    }
                }
                el.setAttribute('data-energy', String(energy));
                el.style.filter = energy < 25 ? 'grayscale(0.6) brightness(0.7)' : '';
                if (energy <= 0) { killMicrobe(el); }
            });

            if (microbes.length < 2) { updateScopeHud(); return; }
            for (let i = 0; i < microbes.length; i++) {
                const elA = microbes[i]; if (!petriDish.contains(elA)) continue;
                const rA = elA.getBoundingClientRect();
                const tA = elA.getAttribute('data-type');
                for (let j = i + 1; j < microbes.length; j++) {
                    const elB = microbes[j]; if (!petriDish.contains(elB)) continue;
                    const rB = elB.getBoundingClientRect();
                    const tB = elB.getAttribute('data-type');
                    const dist = Math.hypot((rA.left + rA.width/2) - (rB.left + rB.width/2), (rA.top + rA.height/2) - (rB.top + rB.height/2));
                    if (dist < 30) handleMicrobialInteraction(elA, tA, elB, tB);
                }
            }
            updateScopeHud();
        }, 140);

        // ===== Mitosis / bipartición de bacterias (cada 3.6s) =====
        setInterval(() => {
            if (PETRI.paused) return;
            if (countMicrobes() >= PETRI.cap) return;
            const splitters = Array.from(petriDish.querySelectorAll('.microbe[data-type="bacilo"], .microbe[data-type="coco"]'))
                .filter(el => (parseFloat(el.getAttribute('data-energy')) || 0) > 65 && !el.classList.contains('infected'));
            if (!splitters.length) return;
            const parent = splitters[Math.floor(Math.random() * splitters.length)];
            const type = parent.getAttribute('data-type');
            const px = parseFloat(parent.style.left), py = parseFloat(parent.style.top);
            // la madre cede la mitad de su energía
            const e = (parseFloat(parent.getAttribute('data-energy')) || 80) / 2;
            parent.setAttribute('data-energy', String(e));
            parent.animate([{ transform: 'translate(-50%,-50%) scale(1)' }, { transform: 'translate(-50%,-50%) scale(1.4)' }, { transform: 'translate(-50%,-50%) scale(1)' }], { duration: 500 });
            spawnBurst(px, py, MICROBE_META[type].color);
            const child = makeMicrobeEl(type, Math.min(90, Math.max(5, px + (Math.random() - 0.5) * 6)), Math.min(90, Math.max(5, py + (Math.random() - 0.5) * 6)), e);
            petriDish.appendChild(child);
            animateMicrobe(child);
            addConsoleLog(`&gt; MITOSIS: bipartición de ${type === 'coco' ? 'coco' : 'bacilo'}. Población +1.`, "text-emerald-400");
            updateScopeHud();
        }, 3600);

        // ===== Generador de nutrientes (cada 1.1s) =====
        setInterval(() => { if (!PETRI.paused) addNutrient(); }, 1100);

        // ===== HUD del microscopio (contadores + FPS) =====
        function updateScopeHud() {
            const hud = document.getElementById('scopeHud');
            if (!hud) return;
            const total = countMicrobes();
            hud.querySelector('#hudPop').textContent = `POB ${total}/${PETRI.cap}`;
            hud.querySelector('#hudBac').textContent = countMicrobes('bacilo') + countMicrobes('coco');
            hud.querySelector('#hudPro').textContent = countMicrobes('ameba') + countMicrobes('paramecio');
            hud.querySelector('#hudVir').textContent = countMicrobes('virus');
            hud.querySelector('#hudFps').textContent = `${PETRI.fps} FPS`;
        }
        (function fpsLoop() {
            PETRI._frames++;
            const now = performance.now();
            if (now - PETRI._lastFps >= 1000) {
                PETRI.fps = PETRI._frames;
                PETRI._frames = 0; PETRI._lastFps = now;
                updateScopeHud();
            }
            requestAnimationFrame(fpsLoop);
        })();

        function togglePetriPause() {
            PETRI.paused = !PETRI.paused;
            const btn = document.getElementById('petriPauseBtn');
            if (btn) btn.innerHTML = PETRI.paused
                ? '<i data-lucide="play" class="w-3.5 h-3.5"></i> Reanudar'
                : '<i data-lucide="pause" class="w-3.5 h-3.5"></i> Pausar';
            if (window.lucide) lucide.createIcons();
            CyberAudio.playClick();
            addConsoleLog(`&gt; Simulación ${PETRI.paused ? 'pausada' : 'reanudada'}.`, "text-slate-400");
        }

        function handleMicrobialInteraction(elA, typeA, elB, typeB) {
            // VIRUS INFECTA BACTERIA (Ciclo Lítico)
            if (typeA === 'virus' && (typeB === 'bacilo' || typeB === 'coco') && !elB.classList.contains('infected')) {
                infectBacteria(elB, elA);
            } else if (typeB === 'virus' && (typeA === 'bacilo' || typeA === 'coco') && !elA.classList.contains('infected')) {
                infectBacteria(elA, elB);
            }
            // AMEBA / PARAMECIO ABSORBE MENOR (Fagocitosis)
            if (typeA === 'ameba' && (typeB === 'coco' || typeB === 'paramecio' || typeB === 'virus' || typeB === 'bacilo')) {
                performPhagocytosis(elA, elB);
            } else if (typeB === 'ameba' && (typeA === 'coco' || typeA === 'paramecio' || typeA === 'virus' || typeA === 'bacilo')) {
                performPhagocytosis(elB, elA);
            }
        }

        function infectBacteria(bacteria, virus) {
            bacteria.classList.add('infected');
            bacteria.classList.add('infected-halt');
            if (petriDish.contains(virus)) petriDish.removeChild(virus);

            totalImpacts++;
            const stat = document.getElementById('dynamicCollisionStat');
            if (stat) stat.innerText = `${totalImpacts} Impactos`;
            addConsoleLog(`&gt; ALERTA BIO: Ciclo Lítico iniciado. Bacteria invadida por bacteriófago.`, "text-red-400");
            CyberAudio.playClick();

            setTimeout(() => {
                if (petriDish.contains(bacteria)) {
                    const rect = bacteria.getBoundingClientRect();
                    const pRect = petriDish.getBoundingClientRect();
                    const localX = ((rect.left + rect.width/2) - pRect.left) / pRect.width * 100;
                    const localY = ((rect.top + rect.height/2) - pRect.top) / pRect.height * 100;
                    petriDish.removeChild(bacteria);
                    spawnBurst(localX, localY, '#ff4757');
                    CyberAudio.playExplosion();
                    addConsoleLog(`&gt; LISIS CELULAR: Bacteria destruida. Liberando viriones clonados.`, "text-red-500");
                    const broods = countMicrobes() < PETRI.cap ? 3 : 1;
                    for (let i = 0; i < broods; i++) {
                        const nv = makeMicrobeEl('virus', localX + (Math.random() - 0.5) * 8, localY + (Math.random() - 0.5) * 8, 80);
                        petriDish.appendChild(nv);
                        animateMicrobe(nv);
                    }
                    updateScopeHud();
                }
            }, 2000);
        }

        function performPhagocytosis(ameba, prey) {
            if (!petriDish.contains(prey)) return;
            const px = parseFloat(prey.style.left), py = parseFloat(prey.style.top);
            petriDish.removeChild(prey);
            spawnBurst(px, py, '#fbbf24');

            let mass = parseFloat(ameba.getAttribute('data-mass') || "1") + 0.18;
            mass = Math.min(mass, 2.4);
            ameba.setAttribute('data-mass', mass.toString());
            ameba.style.transform = `translate(-50%,-50%) scale(${mass})`;
            // gana energía al alimentarse
            ameba.setAttribute('data-energy', String(Math.min(140, (parseFloat(ameba.getAttribute('data-energy')) || 80) + 18)));

            totalImpacts++;
            const stat = document.getElementById('dynamicCollisionStat');
            if (stat) stat.innerText = `${totalImpacts} Impactos`;
            addConsoleLog(`&gt; FAGOCITOSIS: Ameba asimila espécimen menor. Masa +.`, "text-yellow-400");
            CyberAudio.playClick();
        }

        function clearPetriDish() {
            // Onda de esterilización UV
            const sweep = document.createElement('div');
            sweep.className = 'uv-sweep';
            petriDish.appendChild(sweep);
            setTimeout(() => sweep.remove(), 950);
            petriDish.querySelectorAll('.microbe, .nutrient, .bio-burst').forEach(el => el.remove());
            updateScopeHud();
            CyberAudio.playLaserSweep();
            addConsoleLog("&gt; Placa de Petri esterilizada con luz ultravioleta. Organismos eliminados.", "text-slate-400");
        }

        // Inserta el HUD del microscopio (una sola vez)
        function ensureScopeHud() {
            if (document.getElementById('scopeHud')) return;
            const hud = document.createElement('div');
            hud.id = 'scopeHud';
            hud.className = 'scope-hud';
            hud.innerHTML = `
                <span class="hud-chip" id="hudPop">POB 0/${PETRI.cap}</span>
                <span class="hud-chip">🦠 <b id="hudBac">0</b> · 🧬 <b id="hudPro">0</b> · ☣️ <b id="hudVir">0</b></span>
                <span class="hud-chip" id="hudFps">0 FPS</span>`;
            petriDish.appendChild(hud);
        }

        // Bio Fichas Taxonómicas
        const bioData = {
            moneras: {
                title: "🦠 REINO MONERAS (BACTERIAS)",
                desc: "Organismos procariotas sin núcleo celular. ADN libre en el nucleoide. Se dividen asexualmente por bipartición veloz. Sus formas son de cocos (esferas), bacilos (bastones), vibrios (comas) y espirilos (muelles)."
            },
            protoctistas: {
                title: "🧬 REINO PROTOCTISTAS (PROTOZOOS Y ALGAS)",
                desc: "Organismos eucariotas simples de transición evolutiva. Incluye a los protozoos (unicelulares y heterótrofos) que caza emitiendo seudópodos (como las amebas) o usando cilios y flagelos, y las algas (autótrofas fotosintéticas) clasificadas por pigmentos en verdes, pardas o rojas."
            },
            hongos: {
                title: "🍄 REINO FUNGI (HONGOS)",
                desc: "Eucariotas pluricelulares organizados en filamentos llamados hifas, cuyo entramado subterráneo forma el micelio. Tienen pared celular de quitina y nutrición heterótrofa por absorción (saprófitos, simbiontes o parásitos)."
            },
            virus: {
                title: "⚠️ AGENTES ACELULARES (VIRUS)",
                desc: "Piratas genéticos. No son considerados seres vivos al carecer de metabolismo independiente. Poseen una cápsida proteica protectora que encierra material genético (ADN o ARN). Dependen por completo del ciclo lítico celular para multiplicarse."
            }
        };

        function showBioFeature(key) {
            const data = bioData[key];
            document.getElementById('bioDetailTitle').innerText = data.title;
            document.getElementById('bioDetailDesc').innerText = data.desc;
            addConsoleLog(`&gt; Leyendo expediente biológico: ${data.title}`, "text-yellow-400");
        }

        // Consola central y logs del sistema
        const consoleText = document.getElementById('consoleText');

        function addConsoleLog(text, colorClass = "text-white") {
            const p = document.createElement('p');
            p.className = colorClass;
            p.innerHTML = text;
            consoleText.appendChild(p);
            const consoleBox = consoleText.parentElement;
            consoleBox.scrollTop = consoleBox.scrollHeight;
        }

        function runConsoleCommand(cmd) {
            if (cmd === 'clear') {
                consoleText.innerHTML = '<p class="text-slate-500">&gt; Consola limpiada por el administrador.</p>';
                CyberAudio.playClick();
                return;
            }

            addConsoleLog(`&gt; Ejecutando comando: ${cmd}.sh`, "text-cyan-400");
            CyberAudio.playLaserSweep();

            setTimeout(() => {
                if (cmd === 'syslog') {
                    addConsoleLog("&gt; LOG: Sistema compatible Windows 11 detectado.", "text-white");
                    addConsoleLog("&gt; LOG: Licencia académica activa en IES Benalmádena.", "text-slate-400");
                } else if (cmd === 'pc-bench') {
                    addConsoleLog("&gt; BENCHMARK: Intel Core i3-12100F Cinebench Score: ~12,010 pts.", "text-white");
                    addConsoleLog("&gt; BENCHMARK: GTX 1060 funcionando en interfaz PCIe 4.0 x16.", "text-purple-300");
                } else if (cmd === 'bio-extract') {
                    const microbeCount = petriDish.children.length;
                    addConsoleLog(`&gt; BIO_DATOS: Encontrados ${microbeCount} organismos vivos en placa.`, "text-white");
                } else if (cmd === 'invenio-core') {
                    addConsoleLog("&gt; INVENIO: Motor de procesamiento de lenguaje natural en línea.", "text-blue-400");
                    addConsoleLog(`&gt; INVENIO: ${ingestedFiles.length} fuente(s) cargadas en NotebookLM.`, "text-indigo-300");
                }
            }, 600);
        }

        // ============================================================
        // INVENIO LABS V2.8 - Lógica del Chat Conversacional de IA
        // ============================================================
        let chatSessions = [];
        let currentSessionIndex = -1;
        let isGroundingActive = false;
        let chatHistoryMessages = [
            {
                role: "model",
                parts: [{ text: "🛡️ **[NÚCLEO COGNITIVO CLAUDE · EN LÍNEA]**\n\nBienvenido, Investigador Unai. Soy **Invenio Labs**, tu terminal de inteligencia. Pregúntame sobre biología, hardware, ciberseguridad o cualquier tema técnico. Activa el switch **Búsqueda web** de arriba para que consulte la red en tiempo real. ⚡" }]
            }
        ];

        function toggleGrounding() {
            isGroundingActive = !isGroundingActive;
            const btn = document.getElementById('groundingToggleBtn');
            const ball = document.getElementById('groundingToggleBall');
            
            if (isGroundingActive) {
                btn.className = "w-8 h-4 bg-blue-600 rounded-full relative p-0.5 border border-blue-500 transition-colors duration-200 shadow-[0_0_10px_rgba(59,130,246,0.5)]";
                ball.className = "block w-2.5 h-2.5 bg-white rounded-full transition-transform duration-200 transform translate-x-4";
                addConsoleLog("&gt; INVENIO: Búsqueda web en tiempo real ACTIVADA (Claude consultará la red).", "text-blue-400");
            } else {
                btn.className = "w-8 h-4 bg-slate-800 rounded-full relative p-0.5 border border-slate-700 transition-colors duration-200";
                ball.className = "block w-2.5 h-2.5 bg-slate-500 rounded-full transition-transform duration-200 transform translate-x-0";
                addConsoleLog("&gt; INVENIO: Búsqueda web desactivada. Respuestas según conocimiento del modelo.", "text-slate-400");
            }
        }

        function clearCurrentChat() {
            chatHistoryMessages = [
                {
                    role: "model",
                    parts: [{ text: "🧹 Historial purgado. Consola lista para recibir nuevas instrucciones, investigador." }]
                }
            ];
            currentSessionIndex = -1;
            renderChatMessages();
            addConsoleLog("&gt; INVENIO: Historial de la conversación actual borrado.", "text-slate-500");
        }

        function renderChatMessages() {
            const container = document.getElementById('chat-messages-container');
            container.innerHTML = "";

            chatHistoryMessages.forEach((msg, idx) => {
                const isAI = msg.role === 'model';
                const text = (msg.parts && msg.parts[0] && msg.parts[0].text) || "";

                const wrap = document.createElement('div');
                wrap.className = `group flex flex-col ${isAI ? 'items-start' : 'items-end'} gap-1 w-full`;

                const bubble = document.createElement('div');
                bubble.className = `chat-bubble ${isAI ? 'chat-bubble-ai' : 'chat-bubble-user'} prose`;
                bubble.innerHTML = window.marked ? marked.parse(text) : text;

                if (isAI && msg.sources && msg.sources.length > 0) {
                    const sourcesBox = document.createElement('div');
                    sourcesBox.className = "mt-3 pt-2.5 border-t border-slate-800 flex flex-wrap gap-1.5 text-[10px]";
                    const label = document.createElement('span');
                    label.className = "text-slate-500 font-mono flex items-center gap-1 w-full mb-1";
                    label.innerHTML = '<i data-lucide="link" class="w-3 h-3"></i> Fuentes verificadas:';
                    sourcesBox.appendChild(label);
                    msg.sources.forEach(source => {
                        const link = document.createElement('a');
                        link.href = source.uri; link.target = "_blank"; link.rel = "noopener";
                        link.className = "px-2 py-0.5 bg-slate-900/70 border border-slate-800 hover:border-blue-500/50 rounded text-blue-400 truncate max-w-[200px] transition-colors";
                        link.innerText = source.title;
                        sourcesBox.appendChild(link);
                    });
                    bubble.appendChild(sourcesBox);
                }
                wrap.appendChild(bubble);

                // Barra de herramientas (copiar / regenerar) en respuestas de IA ya finalizadas
                if (isAI && !msg.streaming && text) {
                    const tools = document.createElement('div');
                    tools.className = "msg-tool flex items-center gap-1 px-1";
                    const isLast = idx === chatHistoryMessages.length - 1;
                    tools.innerHTML =
                        `<button title="Copiar respuesta" onclick='copyChatMessage(${idx})'><i data-lucide="copy" class="w-3 h-3"></i></button>` +
                        (isLast ? `<button title="Regenerar" onclick='regenerateLastResponse()'><i data-lucide="refresh-cw" class="w-3 h-3"></i></button>` : '');
                    wrap.appendChild(tools);
                }

                container.appendChild(wrap);
            });

            if (window.lucide) lucide.createIcons();
            requestAnimationFrame(() => { container.scrollTop = container.scrollHeight; });
        }

        function copyChatMessage(idx) {
            const msg = chatHistoryMessages[idx];
            const text = (msg && msg.parts && msg.parts[0] && msg.parts[0].text) || "";
            navigator.clipboard?.writeText(text).then(() => {
                showInvenioToast("Respuesta copiada al portapapeles");
                CyberAudio.playClick();
            }).catch(() => showInvenioToast("No se pudo copiar"));
        }

        function loadSavedSessions() {
            const container = document.getElementById('history-container');
            if (chatSessions.length === 0) {
                container.innerHTML = `
                    <div class="text-center text-slate-500 my-auto text-xs flex flex-col items-center py-4">
                        <i data-lucide="folder-search" class="w-6 h-6 mb-2 opacity-30"></i>
                        Historial en blanco.
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            container.innerHTML = "";
            chatSessions.forEach((session, index) => {
                const card = document.createElement('div');
                const isActive = index === currentSessionIndex;
                card.className = `p-2.5 rounded-lg border cursor-pointer flex items-center justify-between transition-all group ${isActive ? 'bg-blue-950/15 border-blue-500/50' : 'bg-slate-900 border-slate-800 hover:border-blue-500/40'}`;
                card.onclick = () => loadChatSession(index);
                card.innerHTML = `
                    <div class="flex items-center gap-2 truncate">
                        <i data-lucide="message-square" class="w-3.5 h-3.5 text-blue-500 shrink-0"></i>
                        <span class="text-xs font-medium text-slate-300 truncate group-hover:text-blue-100">${session.title}</span>
                    </div>
                    <span class="text-[9px] text-slate-500 shrink-0 font-mono ml-2">${session.time}</span>
                `;
                container.appendChild(card);
            });
            lucide.createIcons();
        }

        function loadChatSession(index) {
            currentSessionIndex = index;
            chatHistoryMessages = JSON.parse(JSON.stringify(chatSessions[index].messages));
            renderChatMessages();
            loadSavedSessions();
            showInvenioToast(`Sesión cargada: ${chatSessions[index].title}`);
            addConsoleLog(`&gt; INVENIO: Cargando sesión de chat "${chatSessions[index].title}"`, "text-indigo-400");
        }

        function clearInvenioHistory() {
            chatSessions = [];
            currentSessionIndex = -1;
            loadSavedSessions();
            showInvenioToast("Todas las sesiones han sido borradas");
            addConsoleLog("&gt; INVENIO: Memoria de sesiones vaciada.", "text-slate-500");
        }

        function showInvenioToast(text) {
            const toast = document.getElementById('invenio-toast');
            document.getElementById('invenio-toast-text').textContent = text;
            toast.classList.remove('translate-y-20', 'opacity-0', 'pointer-events-none');
            setTimeout(() => {
                toast.classList.add('translate-y-20', 'opacity-0', 'pointer-events-none');
            }, 3000);
        }

        // --- MANEJO DE ARCHIVOS NOTEBOOK-LM EN CHAT ---
        function handleIngestedFiles(event) {
            const files = event.target.files;
            if (!files.length) return;
            for (let i = 0; i < files.length; i++) {
                const file = files[i];
                const reader = new FileReader();
                reader.onload = function(e) {
                    ingestedFiles.push({
                        name: file.name,
                        content: e.target.result,
                        type: 'file',
                        size: (file.size / 1024).toFixed(1) + ' KB'
                    });
                    updateNotebookSources();
                    addConsoleLog(`&gt; NOTEBOOK_LM: Archivo "${file.name}" cargado como fuente contextual.`, "text-blue-400");
                };
                reader.readAsText(file);
            }
            event.target.value = '';
        }

        function addNotebookLink() {
            const input = document.getElementById('notebook-url');
            const url = input.value.trim();
            if (!url) return;
            try {
                new URL(url);
                ingestedFiles.push({
                    name: `NotebookLM (${url.substring(0,25)}...)`,
                    content: `NotebookLM Reference Link: ${url}`,
                    type: 'link',
                    url: url
                });
                input.value = '';
                updateNotebookSources();
                addConsoleLog(`&gt; NOTEBOOK_LM: Recurso web / cuaderno de Google vinculado con éxito.`, "text-emerald-400");
            } catch (e) {
                showInvenioToast("Introduce una URL válida");
            }
        }

        function updateNotebookSources() {
            const list = document.getElementById('notebook-sources-list');
            if (ingestedFiles.length === 0) {
                list.innerHTML = `<div class="text-[10px] text-slate-500 italic text-center">Sin fuentes cargadas.</div>`;
                return;
            }
            list.innerHTML = '';
            ingestedFiles.forEach((src, idx) => {
                const item = document.createElement('div');
                item.className = "flex items-center justify-between bg-slate-950/60 border border-slate-800 p-1.5 rounded-lg text-[10px]";
                
                const icon = src.type === 'file' ? 'file-text' : 'link-2';
                const label = src.type === 'file' ? `${src.name} (${src.size})` : src.name;
                
                item.innerHTML = `
                    <div class="flex items-center gap-1.5 truncate text-slate-300">
                        <i data-lucide="${icon}" class="w-3.5 h-3.5 text-blue-400"></i>
                        <span class="truncate" title="${src.name}">${label}</span>
                    </div>
                    <button type="button" onclick="removeNotebookSource(${idx})" class="text-slate-500 hover:text-red-400 transition-colors ml-1 font-bold">
                        &times;
                    </button>
                `;
                list.appendChild(item);
            });
            lucide.createIcons();
        }

        function removeNotebookSource(idx) {
            const removed = ingestedFiles.splice(idx, 1)[0];
            updateNotebookSources();
            addConsoleLog(`&gt; NOTEBOOK_LM: Fuente "${removed.name}" eliminada de la memoria.`, "text-slate-500");
        }

        // --- TRANSMISIÓN Y GENERACIÓN DE RESPUESTA EN CHAT IA ---
        async function sendChatMessage(event) {
            event.preventDefault();
            const input = document.getElementById('chat-message-input');
            const sendBtn = document.getElementById('chat-send-btn');
            const prompt = input.value.trim();
            if (!prompt) return;

            input.value = "";
            input.style.height = 'auto';
            if (sendBtn) sendBtn.disabled = true;

            // Mensaje del usuario
            chatHistoryMessages.push({ role: "user", parts: [{ text: prompt }] });
            renderChatMessages();

            // Indicador "pensando" con puntos animados + estado del proveedor
            const thinking = document.getElementById('chat-thinking-indicator');
            const thinkingText = document.getElementById('chat-thinking-text');
            thinking.className = "flex px-5 py-3 border-t border-slate-900/60 bg-black/40 items-center gap-3 text-xs text-blue-400 font-mono";
            thinkingText.innerHTML = (isGroundingActive
                ? 'Buscando en la web en tiempo real'
                : 'Razonando con Claude') + ' <span class="think-dots"><span></span><span></span><span></span></span>';
            setAiStatus('invenio-ai-status', 'thinking');

            addConsoleLog('&gt; INVENIO: Transmitiendo consulta al núcleo Claude…', "text-blue-400");
            CyberAudio.playLaserSweep();

            // Contexto de fuentes NotebookLM
            let contextText = "";
            if (ingestedFiles.length > 0) {
                contextText += "\n\n=== FUENTES DE REFERENCIA (NotebookLM contextual) ===\n";
                ingestedFiles.forEach(src => { contextText += `[${src.name}]\n${src.content}\n\n`; });
                contextText += "=== FIN DEL CONTEXTO ===\n";
            }

            const depth = (document.getElementById('research-depth') || {}).value || 'forensic';
            const depthGuide = {
                rapido: "Responde de forma breve y directa, en 2-4 frases claras.",
                estandar: "Da una respuesta equilibrada y bien estructurada.",
                forensic: "Realiza un análisis profundo y riguroso, con secciones, ejemplos y precisión científica.",
                profundo: "Realiza un análisis profundo y riguroso, con secciones, ejemplos y precisión científica."
            };

            const systemPrompt =
                "Eres Invenio Labs Chat, el asistente técnico-científico cognitivo de Unai, estudiante e investigador del IES Benalmádena. " +
                "Respondes en español con rigor científico, claridad lógica y un toque de comandante cyberpunk táctico (sin exagerar). " +
                "Usas Markdown enriquecido (títulos, listas, **negritas**, `código`) para estructurar. " +
                (depthGuide[depth] || depthGuide.forensic) + " " +
                "Si se te proporcionan FUENTES DE REFERENCIA, priorízalas y cítalas. Sé útil y preciso.";

            // Historial -> formato Anthropic, inyectando contexto en el último turno
            const messages = toAnthropicMessages(chatHistoryMessages);
            if (messages.length && contextText) {
                messages[messages.length - 1].content = contextText + "\nConsulta de Unai:\n" + prompt;
            }

            let aiResponseText = "";
            let retrievedSources = [];
            let usedFallback = false;

            try {
                const maxTokens = (depth === 'rapido') ? 1024 : (depth === 'estandar' ? 2048 : 3600);
                const res = await callClaude({ system: systemPrompt, messages, maxTokens, useWebSearch: isGroundingActive });
                aiResponseText = res.text;
                retrievedSources = res.sources || [];
                if (!aiResponseText) throw new Error("Respuesta vacía");
                setAiStatus('invenio-ai-status', 'online');
            } catch (error) {
                console.warn("Claude no disponible, usando terminal local:", error);
                usedFallback = true;
                aiOnline = false;
                setAiStatus('invenio-ai-status', 'offline');
                aiResponseText = invenioFallback(prompt);
                if (isGroundingActive) {
                    retrievedSources = [
                        { uri: "https://www.ncbi.nlm.nih.gov", title: "NCBI · Base biomédica (offline)" },
                        { uri: "https://es.wikipedia.org", title: "Wikipedia (referencia local)" }
                    ];
                }
            }

            // Ocultar indicador y crear burbuja vacía para el streaming
            thinking.className = "hidden";
            chatHistoryMessages.push({ role: "model", parts: [{ text: "" }], sources: [], streaming: true });
            renderChatMessages();

            const container = document.getElementById('chat-messages-container');
            const getBubble = () => {
                const bubbles = container.querySelectorAll('.chat-bubble-ai');
                return bubbles[bubbles.length - 1];
            };

            typeReveal(getBubble, aiResponseText, {
                markdown: true,
                speed: usedFallback ? 6 : 8,
                onUpdate: () => { container.scrollTop = container.scrollHeight; },
                onDone: () => {
                    // Fijar texto final + fuentes y re-render limpio
                    const last = chatHistoryMessages[chatHistoryMessages.length - 1];
                    last.parts[0].text = aiResponseText;
                    last.sources = retrievedSources;
                    delete last.streaming;
                    renderChatMessages();

                    // Persistir sesión
                    const now = new Date();
                    const timestamp = `${now.getHours().toString().padStart(2,'0')}:${now.getMinutes().toString().padStart(2,'0')}`;
                    if (currentSessionIndex === -1) {
                        const truncatedTitle = prompt.length > 28 ? prompt.substring(0, 25) + '…' : prompt;
                        chatSessions.unshift({ title: truncatedTitle, messages: JSON.parse(JSON.stringify(chatHistoryMessages)), time: timestamp });
                        currentSessionIndex = 0;
                    } else {
                        chatSessions[currentSessionIndex].messages = JSON.parse(JSON.stringify(chatHistoryMessages));
                    }
                    loadSavedSessions();

                    showInvenioToast(usedFallback ? "Respuesta local transmitida" : "Respuesta de Claude transmitida");
                    CyberAudio.playNotification();
                    addConsoleLog(`&gt; INVENIO: Síntesis cognitiva completada${usedFallback ? ' (modo local)' : ''}.`, usedFallback ? "text-amber-400" : "text-emerald-400");
                    if (sendBtn) sendBtn.disabled = false;
                    input.focus();
                }
            });
        }

        // Reenvía / regenera la última respuesta de la IA
        async function regenerateLastResponse() {
            // Quita la última respuesta del modelo y reusa la última pregunta
            for (let i = chatHistoryMessages.length - 1; i >= 0; i--) {
                if (chatHistoryMessages[i].role === 'model') { chatHistoryMessages.splice(i, 1); break; }
            }
            let lastUser = "";
            for (let i = chatHistoryMessages.length - 1; i >= 0; i--) {
                if (chatHistoryMessages[i].role === 'user') { lastUser = chatHistoryMessages[i].parts[0].text; chatHistoryMessages.splice(i, 1); break; }
            }
            renderChatMessages();
            if (!lastUser) return;
            const input = document.getElementById('chat-message-input');
            input.value = lastUser;
            sendChatMessage({ preventDefault() {} });
        }

        // Terminal de respaldo inteligente (cuando no hay conexión con Claude)
        function invenioFallback(prompt) {
            const p = prompt.toLowerCase();
            if (/(hola|buenas|saludos|hey)/.test(p))
                return "### 👋 Terminal de respaldo en línea\n\n¡Saludos, investigador Unai! Estoy operando desde el **servidor secundario local** (sin conexión con Claude en este momento). Aun así puedo ayudarte con conceptos de biología, hardware o ciberseguridad. ¿Qué expediente abrimos?";
            if (/(bottleneck|cuello de botella|\bpc\b|setup|fps|gpu|cpu)/.test(p))
                return "### 🖥️ Análisis del cuello de botella\n\nEl bus **PCIe 3.0** limita a la GTX 1060 6GB cuando se combina con un CPU antiguo (i5-4570, LGA1150). Al pasar al **i3-12100F** (12ª gen, H610, PCIe 4.0):\n\n*   El ancho de banda de RAM prácticamente se cuadruplica.\n*   El bus gráfico trabaja al **100%**.\n*   Se elimina el cuello de botella en gaming 1080p.";
            if (/(bacteria|mitosis|biolog|seres vivos|virus|ameba|celul|reino)/.test(p))
                return "### 🔬 Citología & reinos celulares\n\n*   **Moneras** — procariotas (bacterias). Se reproducen por **bipartición**.\n*   **Protoctistas** — eucariotas simples (amebas con seudópodos, paramecios ciliados).\n*   **Fungi** — pared de **quitina**, nutrición heterótrofa por absorción (micelio).\n*   **Virus** — agentes acelulares; usan el **ciclo lítico** para replicarse.\n\n> 💡 Prueba el microscopio interactivo de arriba: inyecta virus sobre bacterias para ver la lisis celular.";
            if (/(cibersegur|hacking|pentest|wazuh|soc|siem|exploit|nmap)/.test(p))
                return "### 🛡️ Operaciones de ciberseguridad\n\nPara un **SOC** doméstico tipo CyberRange:\n\n1.  Centraliza logs con un **SIEM** (Wazuh es excelente y gratuito).\n2.  Despliega **agentes** en cada host (Linux, Windows, macOS).\n3.  Añade **Active Response** y reglas mapeadas a **MITRE ATT&CK**.\n4.  Practica ataques controlados (Hydra, Nmap, Gobuster) contra labs vulnerables (DVWA, Juice Shop).";
            return `Entendido, Unai. Analizo tu consulta sobre **"${prompt}"**.\n\nAhora mismo opero desde el **servidor de respaldo local** (sin enlace con Claude). He registrado la petición en la consola diagnóstica inferior. Reintenta en unos segundos para una respuesta cognitiva completa, o reformula y seguimos. 🛰️`;
        }

        // Sugerencias rápidas: rellenan el input y envían
        function quickPrompt(btn) {
            const input = document.getElementById('chat-message-input');
            input.value = btn.textContent.replace(/^[^\s]+\s/, '').trim();
            autoGrowTextarea(input);
            CyberAudio.playClick();
            sendChatMessage({ preventDefault() {} });
        }

        // Auto-crecimiento del textarea del chat
        function autoGrowTextarea(el) {
            el.style.height = 'auto';
            el.style.height = Math.min(el.scrollHeight, 128) + 'px';
        }

        // Enter envía, Shift+Enter salta de línea
        function chatInputKeydown(event) {
            if (event.key === 'Enter' && !event.shiftKey) {
                event.preventDefault();
                document.getElementById('chat-input-form').requestSubmit
                    ? document.getElementById('chat-input-form').requestSubmit()
                    : sendChatMessage({ preventDefault() {} });
            }
        }

        // ============================================================
        // NUEVO S4: SISTEMA DE GESTIÓN DE NOTAS IA (LOCALSTORAGE + GEMINI)
        // ============================================================
        let savedNotes = [];
        let activeNoteId = null;
        let lastAiResult = "";

        function initNotesSystem() {
            const rawNotes = lsGet('unai_dev_notes');
            if (rawNotes) {
                try {
                    savedNotes = JSON.parse(rawNotes);
                } catch (e) {
                    savedNotes = [];
                }
            } else {
                // Notas semillas por defecto para poblar el portafolio de Unai
                savedNotes = [
                    {
                        id: 'note-1',
                        title: 'Apuntes de Citología: Mitosis',
                        body: 'La mitosis es el proceso de división celular por el cual una célula madre eucariota origina dos células hijas idénticas. Fases principales: Profase, Metafase, Anafase y Telofase. Es clave para el crecimiento y reparación de tejidos en seres pluricelulares.',
                        category: 'Biología',
                        updatedAt: new Date().toLocaleString()
                    },
                    {
                        id: 'note-2',
                        title: 'Análisis de cuellos de botella PCIe 4.0',
                        body: 'El cuello de botella de la GTX 1060 se produce al combinarla con procesadores antiguos de Haswell. Al actualizar al i3-12100F con placa H610, el bus de PCIe 3.0 pasa a PCIe 4.0 eliminando la limitación de hilos del procesador.',
                        category: 'Hardware',
                        updatedAt: new Date().toLocaleString()
                    }
                ];
                lsSet('unai_dev_notes', JSON.stringify(savedNotes));
            }

            if (savedNotes.length > 0) {
                activeNoteId = savedNotes[0].id;
            } else {
                createNewNote();
            }
            renderNotesSidebar();
            loadActiveNote();
        }

        function renderNotesSidebar() {
            const container = document.getElementById('notes-sidebar-list');
            container.innerHTML = "";

            if (savedNotes.length === 0) {
                container.innerHTML = `<div class="text-[10px] text-slate-500 italic text-center py-4">No hay notas guardadas</div>`;
                return;
            }

            savedNotes.forEach(note => {
                const item = document.createElement('div');
                const isActive = note.id === activeNoteId;
                
                let catBadgeColor = "bg-slate-800 text-slate-400";
                if (note.category === 'Biología') catBadgeColor = "bg-emerald-500/10 text-emerald-400 border border-emerald-500/20";
                if (note.category === 'Hardware') catBadgeColor = "bg-purple-500/10 text-purple-400 border border-purple-500/20";
                if (note.category === 'Inteligencia') catBadgeColor = "bg-blue-500/10 text-blue-400 border border-blue-500/20";

                item.className = `p-3 rounded-xl border cursor-pointer transition-all flex flex-col gap-1.5 relative group ${isActive ? 'bg-pink-950/15 border-pink-500/50 shadow-[inset_0_0_10px_rgba(255,0,127,0.05)]' : 'bg-slate-950/80 border-slate-800/80 hover:border-slate-700'}`;
                item.onclick = () => selectNote(note.id);
                
                item.innerHTML = `
                    <div class="flex items-start justify-between">
                        <span class="text-xs font-bold text-white truncate pr-4">${note.title || 'Nota sin título'}</span>
                        <button onclick="deleteNote('${note.id}', event); playClick();" class="text-slate-600 hover:text-red-400 transition-colors opacity-0 group-hover:opacity-100 absolute right-2.5 top-2.5" title="Eliminar nota">&times;</button>
                    </div>
                    <div class="flex items-center justify-between text-[9px]">
                        <span class="px-1.5 py-0.5 rounded-md ${catBadgeColor}">${note.category || 'General'}</span>
                        <span class="text-slate-500 font-mono">${note.updatedAt.split(',')[0]}</span>
                    </div>
                `;
                container.appendChild(item);
            });
        }

        function createNewNote() {
            const newId = 'note-' + Date.now();
            const newNote = {
                id: newId,
                title: 'Nueva Nota Académica',
                body: '',
                category: 'General',
                updatedAt: new Date().toLocaleString()
            };
            savedNotes.unshift(newNote);
            activeNoteId = newId;
            lsSet('unai_dev_notes', JSON.stringify(savedNotes));
            renderNotesSidebar();
            loadActiveNote();
            addConsoleLog("&gt; NOTES: Nuevo lienzo de notas creado.", "text-pink-400");
            showInvenioToast("Nueva nota vacía creada");
        }

        function selectNote(id) {
            activeNoteId = id;
            renderNotesSidebar();
            loadActiveNote();
            playClick();
        }

        function loadActiveNote() {
            const note = savedNotes.find(n => n.id === activeNoteId);
            if (!note) return;

            document.getElementById('note-title-input').value = note.title;
            document.getElementById('note-body-textarea').value = note.body;
            document.getElementById('note-category-select').value = note.category;
            
            resetAiNoteOutput();
        }

        function saveCurrentNoteState() {
            const noteIndex = savedNotes.findIndex(n => n.id === activeNoteId);
            if (noteIndex === -1) return;

            savedNotes[noteIndex].title = document.getElementById('note-title-input').value;
            savedNotes[noteIndex].body = document.getElementById('note-body-textarea').value;
            savedNotes[noteIndex].category = document.getElementById('note-category-select').value;
            savedNotes[noteIndex].updatedAt = new Date().toLocaleString();

            lsSet('unai_dev_notes', JSON.stringify(savedNotes));
            
            const listItems = document.getElementById('notes-sidebar-list').children;
            if (listItems.length === savedNotes.length) {
                const updatedNode = listItems[noteIndex];
                if (updatedNode) {
                    updatedNode.querySelector('span').textContent = savedNotes[noteIndex].title || 'Nota sin título';
                }
            }
        }

        function deleteNote(id, event) {
            event.stopPropagation();
            savedNotes = savedNotes.filter(n => n.id !== id);
            lsSet('unai_dev_notes', JSON.stringify(savedNotes));
            
            if (activeNoteId === id) {
                activeNoteId = savedNotes.length > 0 ? savedNotes[0].id : null;
            }
            
            if (!activeNoteId) {
                createNewNote();
            } else {
                renderNotesSidebar();
                loadActiveNote();
            }
            showInvenioToast("Nota eliminada del registro");
            addConsoleLog("&gt; NOTES: Registro de apuntes depurado.", "text-red-400");
        }

        function clearCurrentNoteContent() {
            document.getElementById('note-body-textarea').value = "";
            saveCurrentNoteState();
            addConsoleLog("&gt; NOTES: Borrador de texto limpio.", "text-slate-500");
        }

        function resetAiNoteOutput() {
            document.getElementById('note-ai-output').classList.add('hidden');
            document.getElementById('note-ai-idle').classList.remove('hidden');
            document.getElementById('note-ai-loader').classList.add('hidden');
            document.getElementById('btn-insert-note').disabled = true;
            document.getElementById('btn-copy-ai-result').disabled = true;
            lastAiResult = "";
        }

        // --- CONECTANDO ACCIONES DEL COPILOTO IA ---
        async function executeNoteCopilot(actionType) {
            const noteBody = document.getElementById('note-body-textarea').value.trim();
            if (!noteBody) {
                showInvenioToast("Escribe algo en el borrador antes de usar la IA");
                return;
            }

            document.getElementById('note-ai-idle').classList.add('hidden');
            document.getElementById('note-ai-output').classList.add('hidden');
            document.getElementById('note-ai-loader').classList.remove('hidden');
            document.getElementById('btn-insert-note').disabled = true;
            document.getElementById('btn-copy-ai-result').disabled = true;
            setAiStatus('notes-ai-status', 'thinking');

            addConsoleLog(`&gt; COPILOT_IA: Solicitando acción [ ${actionType.toUpperCase()} ] vía Claude…`, "text-pink-400");
            CyberAudio.playLaserSweep();

            const title = (document.getElementById('note-title-input') || {}).value || 'Apunte';
            const category = (document.getElementById('note-category-select') || {}).value || 'General';

            let targetPrompt = "";
            if (actionType === 'resumen') {
                targetPrompt = `Genera un resumen analítico, limpio y muy estructurado en viñetas Markdown del siguiente apunte. Empieza con una sección breve "Idea principal" y luego los puntos clave:\n\n"""${noteBody}"""`;
            } else if (actionType === 'estructurar') {
                targetPrompt = `Reescribe, corrige y estructura el siguiente apunte académico para Obsidian (Markdown). Usa títulos H2/H3, **negritas** en conceptos clave y añade ejemplos útiles donde aporten. Mantén el idioma original:\n\n"""${noteBody}"""`;
            } else if (actionType === 'glosario') {
                targetPrompt = `Extrae los términos técnicos/científicos del texto y crea un glosario exhaustivo en una tabla Markdown de dos columnas (| Término | Definición detallada |):\n\n"""${noteBody}"""`;
            } else if (actionType === 'test') {
                targetPrompt = `Crea un cuestionario de estudio de 3 preguntas (opción múltiple o clave) con sus respuestas explicadas, basado en el contenido. Formato Markdown claro:\n\n"""${noteBody}"""`;
            }

            const systemPrompt = "Eres un asistente de estudio en español, experto en estructurar apuntes en Markdown para Obsidian. Devuelves siempre formato limpio, directo, profesional e impecablemente estructurado. No añades comentarios meta fuera del contenido pedido.";

            try {
                const res = await callClaude({
                    system: systemPrompt,
                    messages: [{ role: "user", content: targetPrompt }],
                    maxTokens: 2600
                });
                lastAiResult = res.text || "No se obtuvo respuesta.";
                setAiStatus('notes-ai-status', 'online');
            } catch (error) {
                console.warn("Copilot (Claude) no disponible, respaldo local:", error);
                setAiStatus('notes-ai-status', 'offline');
                const words = noteBody.split(/\s+/).length;
                if (actionType === 'resumen') {
                    lastAiResult = `### 📄 Resumen (modo local)\n\n**Idea principal:** apunte de categoría _"${category}"_ con ${words} palabras.\n\n*   Punto clave extraído del borrador manual.\n*   Optimizado para el currículo del IES Benalmádena.\n\n> ⚠️ Conecta con Claude (abre este portal dentro de Claude) para una síntesis inteligente completa.`;
                } else if (actionType === 'estructurar') {
                    lastAiResult = `## 📂 ${title}\n*Formato optimizado para Obsidian (modo local).*\n\n### 1. Contenido\n${noteBody}\n\n### 2. Metadatos\n*   **Fecha:** ${new Date().toLocaleDateString()}\n*   **Categoría:** ${category}`;
                } else if (actionType === 'glosario') {
                    lastAiResult = `### 📖 Glosario (modo local)\n| Concepto | Definición |\n| :--- | :--- |\n| **Borrador local** | Datos guardados en localStorage. |\n| **Markdown** | Lenguaje de marcado para notas estructuradas. |`;
                } else {
                    lastAiResult = `### ❓ Auto-evaluación (modo local)\n\n**1.** ¿Cuál es el tema del apunte?\n*Respuesta:* el contenido del borrador "${title}".\n\n**2.** ¿Dónde se guarda esta nota?\n*Respuesta:* en el localStorage del navegador.\n\n**3.** ¿Cómo mejorar el estudio?\n*Respuesta:* estructurando en Markdown y revisando con la IA.`;
                }
            }

            document.getElementById('note-ai-loader').classList.add('hidden');
            const noteOutput = document.getElementById('note-ai-output');
            noteOutput.classList.remove('hidden');
            const fullResult = lastAiResult;
            typeReveal(() => noteOutput, fullResult, {
                markdown: true, speed: 6,
                onDone: () => {
                    noteOutput.innerHTML = window.marked ? marked.parse(fullResult) : fullResult;
                    if (window.lucide) lucide.createIcons();
                }
            });

            document.getElementById('btn-insert-note').disabled = false;
            document.getElementById('btn-copy-ai-result').disabled = false;

            showInvenioToast("Análisis del Copiloto finalizado");
            CyberAudio.playNotification();
            addConsoleLog(`&gt; COPILOT_IA: Comando "${actionType}" finalizado.`, "text-emerald-400");
        }

        function applyAiResultToNote() {
            if (!lastAiResult) return;
            const textarea = document.getElementById('note-body-textarea');
            textarea.value = textarea.value + "\n\n---\n\n" + lastAiResult;
            saveCurrentNoteState();
            showInvenioToast("Resultado IA inyectado al borrador");
            addConsoleLog("&gt; NOTES: Datos inyectados al archivo borrador con éxito.", "text-emerald-400");
        }

        function copyAiNoteResult() {
            if (!lastAiResult) return;
            const el = document.createElement('textarea');
            el.value = lastAiResult;
            document.body.appendChild(el);
            el.select();
            document.execCommand('copy');
            document.body.removeChild(el);
            showInvenioToast("Copiado al portapapeles");
            addConsoleLog("&gt; COPILOT_IA: Datos copiados al portapapeles local.", "text-pink-400");
        }

        // ============================================================
        // PROYECTO 5: CRIMINOLOGÍA FORENSE — Lógica del Módulo
        // ============================================================

        // --- Catálogo de software pericial (enlaces oficiales verificados) ---
        const forensicTools = {
            autopsy: { emoji:"🧬", name:"Autopsy", cat:"Disco", adoption:92,
                desc:"Plataforma forense digital de código abierto construida sobre The Sleuth Kit. Recupera archivos borrados, reconstruye líneas de tiempo, historiales web y artefactos del sistema.",
                useCase:"Análisis post-incidente de un disco duro incautado para reconstruir la actividad del sospechoso.",
                url:"https://www.autopsy.com" },
            volatility: { emoji:"🧠", name:"Volatility", cat:"Memoria RAM", adoption:88,
                desc:"Framework de referencia para el análisis de volcados de memoria RAM. Extrae procesos en ejecución, conexiones de red, claves y malware que nunca toca el disco.",
                useCase:"Detectar malware sin fichero (fileless) y procesos maliciosos en la RAM de un equipo encendido.",
                url:"https://volatilityfoundation.org" },
            wireshark: { emoji:"🦈", name:"Wireshark", cat:"Red", adoption:95,
                desc:"Analizador de protocolos de red líder mundial. Captura e inspecciona el tráfico paquete a paquete para reconstruir comunicaciones y exfiltraciones de datos.",
                useCase:"Reconstruir una intrusión analizando capturas .pcap del tráfico de red.",
                url:"https://www.wireshark.org" },
            ftkimager: { emoji:"💽", name:"FTK Imager", cat:"Adquisición", adoption:90,
                desc:"Herramienta de adquisición y previsualización de evidencia. Crea imágenes forenses bit a bit con verificación de hash sin alterar el soporte original.",
                useCase:"Clonar un disco incautado generando su hash SHA-256 para la cadena de custodia.",
                url:"https://www.exterro.com/digital-forensics-software/ftk-imager" },
            caine: { emoji:"🐧", name:"CAINE Linux", cat:"Distro Live", adoption:78,
                desc:"Distribución GNU/Linux 'live' orientada al análisis forense. Monta los discos en solo-lectura por defecto e integra decenas de utilidades periciales.",
                useCase:"Arrancar un equipo sospechoso sin escribir nada en sus discos para realizar un triage seguro.",
                url:"https://www.caine-live.net" },
            maltego: { emoji:"🕸️", name:"Maltego", cat:"OSINT", adoption:84,
                desc:"Plataforma de inteligencia y análisis de enlaces. Representa relaciones entre personas, dominios, correos e infraestructura en grafos visuales interactivos.",
                useCase:"Mapear la infraestructura digital y la red de contactos de un objetivo de investigación.",
                url:"https://www.maltego.com" },
            cellebrite: { emoji:"📱", name:"Cellebrite UFED", cat:"Móvil", adoption:86,
                desc:"Estándar de la industria en forense móvil. Extrae datos de smartphones (mensajes, geolocalización, apps) incluso de muchos dispositivos bloqueados.",
                useCase:"Extraer y decodificar la evidencia almacenada en un teléfono móvil incautado.",
                url:"https://cellebrite.com" },
            axiom: { emoji:"🔷", name:"Magnet AXIOM", cat:"Integral", adoption:83,
                desc:"Suite forense integral que correlaciona evidencia de ordenadores, móviles y la nube dentro de un único caso con potente analítica visual.",
                useCase:"Investigar un caso que abarca un PC, un móvil y cuentas en la nube de forma unificada.",
                url:"https://www.magnetforensics.com" },
            spiderfoot: { emoji:"🦶", name:"SpiderFoot", cat:"OSINT", adoption:72,
                desc:"Motor de automatización OSINT que recolecta inteligencia de cientos de fuentes sobre IPs, dominios, correos o nombres de forma desatendida.",
                useCase:"Reconocimiento automatizado de la huella digital de un dominio o una persona.",
                url:"https://www.spiderfoot.net" },
            wazuh: { emoji:"🛰️", name:"Wazuh", cat:"SIEM / Logs", adoption:80,
                desc:"Plataforma SIEM y XDR de código abierto. Centraliza logs, detecta intrusiones y mapea alertas a MITRE ATT&CK en tiempo real.",
                useCase:"Correlacionar logs de múltiples agentes para detectar y documentar un incidente (tu proyecto CyberRange SOC).",
                url:"https://wazuh.com" }
        };

        let activeForensicTool = 'autopsy';

        function renderForensicGrid() {
            const grid = document.getElementById('forensicToolGrid');
            if (!grid) return;
            grid.innerHTML = '';
            Object.keys(forensicTools).forEach(key => {
                const t = forensicTools[key];
                const card = document.createElement('div');
                const isActive = key === activeForensicTool;
                card.className = `forensic-card liquid-glass p-3 flex flex-col items-center text-center gap-1 ${isActive ? 'active' : ''}`;
                card.onclick = () => showForensicTool(key);
                card.innerHTML = `
                    <span class="fc-icon text-2xl">${t.emoji}</span>
                    <span class="text-[11px] font-bold text-white leading-tight">${t.name}</span>
                    <span class="text-[8px] px-1.5 py-0.5 rounded-full liquid-chip text-cyan-300 console-font uppercase">${t.cat}</span>
                `;
                grid.appendChild(card);
            });
        }

        function showForensicTool(key) {
            activeForensicTool = key;
            const t = forensicTools[key];
            document.getElementById('fdEmoji').textContent = t.emoji;
            document.getElementById('fdName').textContent = t.name;
            document.getElementById('fdCategory').textContent = t.cat;
            document.getElementById('fdDesc').textContent = t.desc;
            document.getElementById('fdUseCase').textContent = t.useCase;
            document.getElementById('fdAdoptionVal').textContent = t.adoption + '%';
            document.getElementById('fdLink').href = t.url;

            const bar = document.getElementById('fdAdoptionBar');
            bar.style.width = '0%';
            setTimeout(() => { bar.style.width = t.adoption + '%'; }, 80);

            renderForensicGrid();
            CyberAudio.playClick();
            addConsoleLog(`&gt; FORENSE: Ficha pericial cargada — ${t.name} [${t.cat}]`, "text-rose-400");
        }

        // --- Contador de evidencias / cadena de custodia ---
        let evidenceCount = 0;
        function logEvidence() {
            evidenceCount++;
            document.getElementById('evidenceCounter').textContent = evidenceCount;
            const hash = Array.from({length:8}, () => Math.floor(Math.random()*16).toString(16)).join('');
            addConsoleLog(`&gt; CUSTODIA: Evidencia #${String(evidenceCount).padStart(3,'0')} sellada. SHA-256: ${hash}... INTEGRIDAD OK.`, "text-emerald-400");
            CyberAudio.playNotification();
            showInvenioToast(`Evidencia #${String(evidenceCount).padStart(3,'0')} registrada`);
        }

        // --- Animación del escáner dactilar ---
        function initFingerprintScanner() {
            const bar = document.getElementById('fpMatchBar');
            if (bar) setTimeout(() => { bar.style.width = '99.7%'; }, 450);
        }

        // --- ANALISTA FORENSE IA (motor cognitivo avanzado) ---
        let lastForensicResult = "";

        async function executeForensicAI(actionType) {
            const scenario = document.getElementById('forensic-scenario').value.trim();
            if (!scenario) {
                showInvenioToast("Describe primero el caso o escenario de evidencia");
                return;
            }

            document.getElementById('forensic-idle').classList.add('hidden');
            document.getElementById('forensic-output').classList.add('hidden');
            const loader = document.getElementById('forensic-loader');
            loader.classList.remove('hidden');
            loader.classList.add('flex');
            document.getElementById('btn-copy-forensic').disabled = true;
            setAiStatus('forensic-ai-status', 'thinking');

            addConsoleLog(`&gt; ANALISTA_IA: Procesando directiva [ ${actionType.toUpperCase()} ] vía Claude…`, "text-rose-400");
            CyberAudio.playLaserSweep();

            let targetPrompt = "";
            if (actionType === 'plan') {
                targetPrompt = `Actúa como perito informático forense. Elabora un PLAN DE ANÁLISIS FORENSE metodológico y ordenado para el siguiente caso, respetando el orden de volatilidad y la normativa (ISO/IEC 27037). Estructura en fases numeradas con Markdown (Identificación, Preservación, Adquisición, Análisis y Documentación):\n\nCASO:\n${scenario}`;
            } else if (actionType === 'tools') {
                targetPrompt = `Actúa como perito forense digital. Recomienda las HERRAMIENTAS DE SOFTWARE FORENSE más adecuadas para este caso, justificando cada elección. Usa una tabla Markdown con columnas (Herramienta | Categoría | Para qué la usaría aquí):\n\nCASO:\n${scenario}`;
            } else if (actionType === 'custody') {
                targetPrompt = `Actúa como perito forense. Genera un CHECKLIST DE CADENA DE CUSTODIA exhaustivo y profesional para preservar correctamente las evidencias de este caso (hashing, etiquetado, sellado, bloqueador de escritura y documentación de traspasos). Usa casillas de verificación Markdown con el formato "- [ ]":\n\nCASO:\n${scenario}`;
            } else if (actionType === 'osint') {
                targetPrompt = `Actúa como analista OSINT y de ciberinteligencia. Diseña una VÍA DE INVESTIGACIÓN OSINT (fuentes abiertas) ética y legal para este caso, indicando qué fuentes y técnicas usar y qué precauciones legales tomar. Estructura con títulos y viñetas Markdown:\n\nCASO:\n${scenario}`;
            }

            const systemPrompt = "Eres 'Analista Forense IA', un perito informático y criminólogo virtual de élite que asiste a Unai, estudiante e investigador del IES Benalmádena. Respondes SIEMPRE en español, con rigor técnico-legal, estructura impecable en Markdown y un tono profesional pericial. Termina SIEMPRE con una línea breve en cursiva recordando que el análisis es orientativo y educativo y que toda actuación real debe respetar la legalidad vigente y la cadena de custodia.";

            try {
                const res = await callClaude({
                    system: systemPrompt,
                    messages: [{ role: "user", content: targetPrompt }],
                    maxTokens: 3000
                });
                lastForensicResult = res.text || "No se obtuvo respuesta.";
                setAiStatus('forensic-ai-status', 'online');
            } catch (error) {
                console.warn("Analista Forense (Claude) no disponible, respaldo pericial:", error);
                setAiStatus('forensic-ai-status', 'offline');
                lastForensicResult = forensicFallback(actionType, scenario);
            }

            loader.classList.add('hidden');
            loader.classList.remove('flex');
            const out = document.getElementById('forensic-output');
            out.classList.remove('hidden');
            const full = lastForensicResult;
            typeReveal(() => out, full, {
                markdown: true, speed: 5,
                onDone: () => { out.innerHTML = window.marked ? marked.parse(full) : full; if (window.lucide) lucide.createIcons(); }
            });
            document.getElementById('btn-copy-forensic').disabled = false;

            showInvenioToast("Informe pericial generado");
            CyberAudio.playNotification();
            addConsoleLog(`&gt; ANALISTA_IA: Informe pericial "${actionType}" emitido.`, "text-emerald-400");
        }

        function forensicFallback(actionType, scenario) {
            const words = scenario.split(' ').length;
            if (actionType === 'plan') {
                return `### 🧭 Plan de Análisis Forense (Modo Respaldo)\n*Expediente de ${words} palabras.*\n\n**Fase 1 · Identificación**\n- Inventariar los dispositivos y soportes implicados.\n- Determinar el orden de volatilidad (RAM antes que disco).\n\n**Fase 2 · Preservación**\n- Aislar el equipo de la red y fotografiar la escena.\n- Aplicar un bloqueador de escritura.\n\n**Fase 3 · Adquisición**\n- Volcar la memoria RAM (si el equipo está encendido).\n- Crear imagen bit a bit del disco y calcular su hash SHA-256.\n\n**Fase 4 · Análisis**\n- Examinar artefactos, líneas de tiempo y archivos borrados.\n\n**Fase 5 · Documentación**\n- Redactar el informe pericial con conclusiones reproducibles.\n\n*Análisis orientativo y educativo; toda actuación real debe respetar la legalidad vigente y la cadena de custodia.*`;
            } else if (actionType === 'tools') {
                return `### 🛠️ Herramientas Recomendadas (Modo Respaldo)\n\n| Herramienta | Categoría | Uso en este caso |\n| :--- | :--- | :--- |\n| FTK Imager | Adquisición | Clonar soportes con verificación de hash |\n| Volatility | Memoria RAM | Analizar el volcado de RAM |\n| Autopsy | Disco | Reconstruir actividad y archivos borrados |\n| Wireshark | Red | Revisar capturas de tráfico .pcap |\n\n*Análisis orientativo y educativo; toda actuación real debe respetar la legalidad vigente y la cadena de custodia.*`;
            } else if (actionType === 'custody') {
                return `### 📋 Cadena de Custodia (Modo Respaldo)\n\n- [ ] Fotografiar la evidencia in situ antes de manipularla.\n- [ ] Etiquetar con identificador único, fecha y hora.\n- [ ] Adquirir con bloqueador de escritura.\n- [ ] Calcular y registrar el hash SHA-256.\n- [ ] Sellar en bolsa antiestática con precinto firmado.\n- [ ] Documentar cada traspaso (quién, cuándo y por qué).\n\n*Análisis orientativo y educativo; toda actuación real debe respetar la legalidad vigente y la cadena de custodia.*`;
            } else {
                return `### 🌐 Vía OSINT (Modo Respaldo)\n\n**Fuentes a consultar**\n- Registros públicos, redes sociales y motores especializados (Shodan).\n- Filtraciones conocidas (Have I Been Pwned) y reputación de artefactos (VirusTotal).\n\n**Precauciones legales**\n- Recopilar únicamente información pública y de forma proporcional.\n- Documentar cada hallazgo con su origen y marca temporal.\n\n*Análisis orientativo y educativo; toda actuación real debe respetar la legalidad vigente y la cadena de custodia.*`;
            }
        }

        function copyForensicResult() {
            if (!lastForensicResult) return;
            const el = document.createElement('textarea');
            el.value = lastForensicResult;
            document.body.appendChild(el);
            el.select();
            document.execCommand('copy');
            document.body.removeChild(el);
            showInvenioToast("Informe copiado al portapapeles");
            addConsoleLog("&gt; ANALISTA_IA: Informe pericial copiado al portapapeles.", "text-rose-400");
        }

        // --- Cristal líquido: la luz especular sigue al cursor (delegado, throttled) ---
        function initLiquidGlassPointer() {
            const SEL = '.liquid-glass, .glass-panel, .lq, .chat-bubble-ai, .id-stat, .project-menu-card';
            let queued = false, lastE = null;
            document.addEventListener('pointermove', (e) => {
                lastE = e;
                if (queued) return;
                queued = true;
                requestAnimationFrame(() => {
                    queued = false;
                    const t = lastE.target;
                    const el = t && t.closest && t.closest(SEL);
                    if (!el) return;
                    const r = el.getBoundingClientRect();
                    el.style.setProperty('--mx', `${((lastE.clientX - r.left) / r.width * 100).toFixed(1)}%`);
                    el.style.setProperty('--my', `${((lastE.clientY - r.top) / r.height * 100).toFixed(1)}%`);
                });
            }, { passive: true });

            // Inclinación 3D sutil de las tarjetas de proyecto al pasar el ratón
            document.querySelectorAll('.project-menu-card').forEach(card => {
                card.addEventListener('pointermove', (e) => {
                    const r = card.getBoundingClientRect();
                    const rx = ((e.clientY - r.top) / r.height - 0.5) * -6;
                    const ry = ((e.clientX - r.left) / r.width - 0.5) * 6;
                    card.style.transform = `translateY(-3px) perspective(800px) rotateX(${rx}deg) rotateY(${ry}deg)`;
                });
                card.addEventListener('pointerleave', () => { card.style.transform = ''; });
            });
        }

        // --- Animaciones de revelado al hacer scroll ---
        function initScrollReveal() {
            const targets = document.querySelectorAll('section, .glass-panel');
            if (!('IntersectionObserver' in window)) { targets.forEach(t => t.classList.add('in-view')); return; }
            targets.forEach(t => t.classList.add('reveal-on-scroll'));
            const io = new IntersectionObserver((entries) => {
                entries.forEach(en => {
                    if (en.isIntersecting) { en.target.classList.add('in-view'); io.unobserve(en.target); }
                });
            }, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });
            targets.forEach(t => io.observe(t));
        }

        // ============================================================
        // PORTAL DE ACCESO SEGURO · IDENTIDAD BIOMÉTRICA
        // Inicio de sesión (Google simulado + Correo) con
        // personalización reactiva según el dominio del usuario.
        // ============================================================
        const AUTH_KEY = 'unai_auth_session';
        let currentUser = null;

        // --- Persistencia local (degrada con elegancia si está bloqueada) ---
        function authSave(u) { try { localStorage.setItem(AUTH_KEY, JSON.stringify(u)); } catch (e) {} }
        function authLoad() { try { const r = localStorage.getItem(AUTH_KEY); return r ? JSON.parse(r) : null; } catch (e) { return null; } }
        function authClear() { try { localStorage.removeItem(AUTH_KEY); } catch (e) {} }

        // --- Apertura / cierre del modal ---
        function openAuthModal(focus) {
            if (currentUser) { scrollToSection('auth-section'); return; }
            const ov = document.getElementById('authOverlay');
            showAuthMain();
            hideAuthError();
            ov.classList.add('is-open');
            document.body.style.overflow = 'hidden';
            lucide.createIcons();
            CyberAudio.playLaserSweep();
            if (focus === 'email') { setTimeout(() => document.getElementById('authEmail').focus(), 380); }
            else if (focus === 'google') { showGooglePicker(); }
        }
        function closeAuthModal() {
            const ov = document.getElementById('authOverlay');
            ov.classList.remove('is-open');
            document.body.style.overflow = '';
            document.getElementById('authScan').classList.remove('show');
            CyberAudio.playClick();
        }

        // --- Cambio de vistas dentro del modal ---
        function showAuthMain() {
            document.getElementById('authMainView').style.display = 'block';
            const g = document.getElementById('gpickerView');
            g.classList.remove('show'); g.style.display = 'none';
        }
        function showGooglePicker() {
            document.getElementById('authMainView').style.display = 'none';
            const g = document.getElementById('gpickerView');
            g.style.display = 'block'; g.classList.add('show');
            hideAuthError();
            lucide.createIcons();
        }
        function useOtherAccount() {
            showAuthMain();
            CyberAudio.playClick();
            setTimeout(() => document.getElementById('authEmail').focus(), 60);
        }

        // --- Mensajes de error ---
        function showAuthError(msg) {
            const e = document.getElementById('authError');
            document.getElementById('authErrorText').textContent = msg;
            e.classList.add('show');
            lucide.createIcons();
        }
        function hideAuthError() { document.getElementById('authError').classList.remove('show'); }

        // --- Contraseña: visibilidad + medidor de robustez ---
        function togglePwVisible() {
            const i = document.getElementById('authPassword');
            const ic = document.getElementById('pwEyeIcon');
            if (i.type === 'password') { i.type = 'text'; ic.setAttribute('data-lucide', 'eye-off'); }
            else { i.type = 'password'; ic.setAttribute('data-lucide', 'eye'); }
            lucide.createIcons();
        }
        function updatePwStrength(v) {
            const meter = document.getElementById('pwMeter');
            const hint = document.getElementById('pwHint');
            let score = 0;
            if (v.length >= 6) score++;
            if (v.length >= 10) score++;
            if (/[A-Z]/.test(v) && /[a-z]/.test(v)) score++;
            if (/\d/.test(v) && /[^A-Za-z0-9]/.test(v)) score++;
            if (v.length === 0) score = 0;
            meter.dataset.score = score;
            const palette = ['', '#ef4444', '#f59e0b', '#eab308', '#10b981'];
            const labels = ['', 'Débil', 'Mejorable', 'Buena', 'Robusta'];
            meter.style.setProperty('--pw-color', palette[score] || '#ef4444');
            hint.textContent = v.length ? ('Seguridad: ' + labels[score]) : '';
            hint.style.color = palette[score] || '#64748b';
        }

        // --- Envío del formulario de correo ---
        function submitEmailLogin() {
            const email = document.getElementById('authEmail').value.trim();
            const pw = document.getElementById('authPassword').value;
            const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            if (!re.test(email)) { showAuthError('Introduce un correo electrónico válido.'); CyberAudio.playExplosion(); return; }
            if (pw.length < 4) { showAuthError('La contraseña debe tener al menos 4 caracteres.'); CyberAudio.playExplosion(); return; }
            hideAuthError();
            runIdentityScan(email, 'correo');
        }

        // --- Selección de cuenta de Google (simulada) ---
        function pickGoogleAccount(name, email) {
            CyberAudio.playClick();
            runIdentityScan(email, 'google', name);
        }

        // --- Escaneo biométrico animado → finaliza el acceso ---
        function runIdentityScan(email, method, displayName) {
            const scan = document.getElementById('authScan');
            const bar = document.getElementById('scanBar');
            const txt = document.getElementById('scanText');
            const sub = document.getElementById('scanSub');
            scan.classList.add('show');
            lucide.createIcons();
            CyberAudio.playLaserSweep();
            bar.style.width = '0%';
            const steps = [
                { p: 22,  t: 'VERIFICANDO IDENTIDAD', s: 'Comprobando credenciales…' },
                { p: 48,  t: 'ANALIZANDO DOMINIO',    s: 'Revisando proveedor de correo…' },
                { p: 74,  t: 'GENERANDO PERFIL',      s: 'Construyendo identidad biométrica…' },
                { p: 100, t: 'ACCESO CONCEDIDO',       s: 'Bienvenido al sistema' }
            ];
            let i = 0;
            const tick = () => {
                if (i >= steps.length) { setTimeout(() => finalizeLogin(email, method, displayName), 380); return; }
                const st = steps[i];
                bar.style.width = st.p + '%';
                txt.textContent = st.t; sub.textContent = st.s;
                if (st.p === 100) CyberAudio.playNotification();
                i++;
                setTimeout(tick, 520);
            };
            tick();
        }

        // --- NÚCLEO: derivar la identidad a partir del correo ---
        function parseEmailIdentity(email) {
            const lower = email.toLowerCase();
            const localRaw = lower.split('@')[0] || 'usuario';
            const domain = lower.split('@')[1] || '';

            // Nombre legible a partir de la parte local
            let name = localRaw.replace(/[._\-+]+/g, ' ').replace(/\d+/g, ' ').trim()
                .split(/\s+/).filter(Boolean)
                .map(w => w.charAt(0).toUpperCase() + w.slice(1)).join(' ');
            if (!name) name = 'Usuario';

            // Iniciales
            const parts = name.split(' ');
            let initials = (parts[0] && parts[0][0]) ? parts[0][0] : 'U';
            if (parts.length > 1) initials += parts[parts.length - 1][0];
            initials = initials.toUpperCase();

            // Color de avatar determinista (mismo correo → mismo color)
            let h = 0; for (const c of lower) { h = (h * 31 + c.charCodeAt(0)) >>> 0; }
            const hue = h % 360;
            const color = `linear-gradient(135deg, hsl(${hue} 80% 55%), hsl(${(hue + 55) % 360} 78% 46%))`;

            // Proveedor + mensaje + perfil según el dominio
            let provider = 'Correo', emoji = '📧', role = 'Usuario',
                accent = 'Cuenta de correo verificada correctamente.';
            const eduRe = /(\.edu($|\.)|\.ac\.|^ies|iesbenalmadena|colegio|instituto|universidad|alumno)/;
            if (/(gmail|googlemail)\./.test(domain)) { provider = 'Google'; emoji = '🅖'; role = 'Cuenta personal'; accent = 'Cuenta personal de Google detectada. Acceso de invitado premium habilitado.'; }
            else if (/(outlook|hotmail|live|msn)\./.test(domain)) { provider = 'Microsoft'; emoji = 'Ⓜ️'; role = 'Cuenta personal'; accent = 'Identidad Microsoft reconocida. Sincronización lista.'; }
            else if (/(icloud|\bme\.|mac)\./.test(domain)) { provider = 'Apple iCloud'; emoji = '🍏'; role = 'Cuenta personal'; accent = 'Apple iCloud verificado. Entorno seguro activado.'; }
            else if (/yahoo\./.test(domain)) { provider = 'Yahoo'; emoji = '💜'; role = 'Cuenta personal'; accent = 'Yahoo Mail conectado correctamente.'; }
            else if (/(proton|tutanota|tuta\.|duck\.com)/.test(domain)) { provider = 'Cifrado'; emoji = '🔐'; role = 'Privacidad'; accent = 'Usuario con conciencia de privacidad. Respeto absoluto a tus datos. 🔐'; }
            else if (eduRe.test(domain)) { provider = 'Académico'; emoji = '🎓'; role = 'Estudiante'; accent = 'Identidad académica verificada — perfil de estudiante del IES.'; }
            else if (/(gob\.|\.gov($|\.)|policia|guardiacivil|justicia|interior|interpol|europol)/.test(domain)) { provider = 'Institucional'; emoji = '🏛️'; role = 'Agente'; accent = 'Dominio institucional detectado. Acceso de alto nivel autorizado.'; }
            else if (domain) { provider = 'Corporativo'; emoji = '🏢'; role = 'Profesional'; accent = 'Dominio corporativo (' + domain + '). Perfil profesional activado.'; }

            // Easter egg para el dueño del portal
            if (/^unai/.test(localRaw)) { accent = '¡Hola de nuevo, jefe! 👑 Bienvenido a tu propio sistema, Unai. Tienes control total.'; role = 'Administrador'; }

            // Nivel de acreditación
            let clearance = 55, clabel = 'ESTÁNDAR';
            if (role === 'Administrador') { clearance = 100; clabel = 'ROOT / TOTAL'; }
            else if (role === 'Agente') { clearance = 92; clabel = 'CLASIFICADO'; }
            else if (role === 'Privacidad') { clearance = 85; clabel = 'ANÓNIMO+'; }
            else if (role === 'Estudiante') { clearance = 78; clabel = 'ACADÉMICO'; }
            else if (role === 'Profesional') { clearance = 70; clabel = 'PROFESIONAL'; }

            // Saludo por franja horaria
            const hr = new Date().getHours();
            const greet = hr < 12 ? 'Buenos días' : (hr < 20 ? 'Buenas tardes' : 'Buenas noches');

            // ID de sesión pseudo-único
            const sid = 'UNX-' + (h % 65536).toString(16).toUpperCase().padStart(4, '0') + '-' + Date.now().toString(36).slice(-4).toUpperCase();

            return { email, name, initials, color, provider, emoji, role, accent, clearance, clabel, greet, sid, domain };
        }

        // --- Finalizar e iniciar sesión ---
        function finalizeLogin(email, method, displayName) {
            const id = parseEmailIdentity(email);
            if (displayName) {
                id.name = displayName;
                const p = displayName.trim().split(/\s+/);
                id.initials = ((p[0] && p[0][0] ? p[0][0] : 'U') + (p.length > 1 ? p[p.length - 1][0] : '')).toUpperCase();
            }
            id.method = method;
            id.loginTime = new Date().toISOString();
            currentUser = id;
            authSave(id);
            document.getElementById('authScan').classList.remove('show');
            closeAuthModal();
            applyAuthState(true);
            addConsoleLog(`&gt; ACCESO: Sesión iniciada — ${id.name} [${id.provider}] vía ${method.toUpperCase()}. Acreditación: ${id.clabel}.`, "text-emerald-400");
            showInvenioToast(`¡${id.greet}, ${id.name.split(' ')[0]}!`);
        }

        function fmtLast(iso) {
            try { return new Date(iso).toLocaleString('es-ES', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }); }
            catch (e) { return 'Ahora mismo'; }
        }

        // --- Reflejar el estado de sesión en toda la interfaz ---
        function applyAuthState(animate) {
            const u = currentUser;
            const loginBtn = document.getElementById('authLoginBtn');
            const pill = document.getElementById('authProfilePill');
            const cta = document.getElementById('authCta');
            const dash = document.getElementById('authDash');
            const hero = document.getElementById('heroGreeting');

            if (u) {
                // Cabecera
                loginBtn.style.display = 'none';
                pill.style.display = 'flex';
                const ppA = document.getElementById('ppAvatar');
                ppA.textContent = u.initials; ppA.style.background = u.color;
                document.getElementById('ppName').textContent = u.name.split(' ')[0];

                // Saludo del héroe
                hero.style.display = 'block';
                const hA = document.getElementById('heroAvatar');
                hA.textContent = u.initials; hA.style.background = u.color;
                document.getElementById('heroGreetText').textContent = `${u.greet}, ${u.name} 👋`;
                document.getElementById('heroGreetSub').textContent = `${u.emoji} ${u.provider} · ${u.role} · ${u.clabel}`;

                // Panel de identidad
                cta.style.display = 'none';
                dash.classList.add('show');
                const dA = document.getElementById('dashAvatar');
                dA.textContent = u.initials; dA.style.background = u.color;
                document.getElementById('dashName').textContent = u.name;
                document.getElementById('dashEmail').textContent = u.email;
                document.getElementById('dashWelcome').textContent = `${u.greet} · Sesión verificada`;
                document.getElementById('dashProviderEmoji').textContent = u.emoji;
                document.getElementById('dashProviderText').textContent = u.accent;
                document.getElementById('statProvider').textContent = u.provider;
                document.getElementById('statRole').textContent = u.role;
                document.getElementById('statLast').textContent = fmtLast(u.loginTime);
                document.getElementById('statSession').textContent = u.sid;
                document.getElementById('clearanceLabel').textContent = u.clabel + ' · ' + u.clearance + '%';
                const cbar = document.getElementById('clearanceBar');
                cbar.style.width = '0%';
                setTimeout(() => { cbar.style.width = u.clearance + '%'; }, animate ? 280 : 0);
                lucide.createIcons();
            } else {
                loginBtn.style.display = 'flex';
                pill.style.display = 'none';
                hero.style.display = 'none';
                cta.style.display = 'block';
                dash.classList.remove('show');
            }
        }

        // --- Cerrar sesión ---
        function logout() {
            const wasName = currentUser ? currentUser.name.split(' ')[0] : '';
            currentUser = null;
            authClear();
            applyAuthState(false);
            CyberAudio.playExplosion();
            addConsoleLog(`&gt; ACCESO: Sesión cerrada${wasName ? (' — hasta pronto, ' + wasName) : ''}.`, "text-rose-400");
            showInvenioToast('Sesión cerrada correctamente');
        }

        // --- Inicialización del portal de acceso ---
        function initAuth() {
            const saved = authLoad();
            if (saved && saved.email) { currentUser = saved; }
            applyAuthState(false);
            const ov = document.getElementById('authOverlay');
            ov.addEventListener('click', e => { if (e.target === ov) closeAuthModal(); });
            document.addEventListener('keydown', e => {
                if (e.key === 'Escape' && ov.classList.contains('is-open')) closeAuthModal();
            });
        }

        // ============================================================
        // EJECUCIONES INICIALES AL CARGAR EL PORTAL
        // ============================================================
        window.onload = function() {
            // Configurar el render de Markdown (tablas, listas de tareas, etc.)
            try { if (window.marked && marked.setOptions) marked.setOptions({ gfm: true, breaks: false, headerIds: false, mangle: false }); } catch (e) {}

            // Microscopio: HUD + población inicial + nutrientes
            ensureScopeHud();
            ['bacilo','bacilo','coco','coco','ameba','paramecio'].forEach(t => spawnMicrobe(t, null, null, true));
            for (let i = 0; i < 8; i++) addNutrient();
            updateScopeHud();

            // Cargar por defecto la telemetría del Setup PC 2.0
            selectSetup('nuevo');

            // Cargar historial de sesiones en blanco/vacío del Chat
            loadSavedSessions();

            // Inicializar lista vacía de fuentes NotebookLM
            updateNotebookSources();

            // Sincronizar y arrancar sistema de Notas IA
            initNotesSystem();

            // Inicializar módulo de Criminología Forense
            renderForensicGrid();
            showForensicTool('autopsy');
            initFingerprintScanner();
            initLiquidGlassPointer();
            initScrollReveal();

            // Inicializar portal de Acceso Seguro (restaura sesión guardada)
            initAuth();

            // Generar los iconos vectoriales estilizados de Lucide
            lucide.createIcons();

            // Comprobar disponibilidad del núcleo Claude en segundo plano
            pingClaude();
        };

        // Verifica si Claude responde y actualiza las 3 píldoras de estado
        async function pingClaude() {
            const pills = ['invenio-ai-status','notes-ai-status','forensic-ai-status'];
            try {
                await callClaude({ messages: [{ role: 'user', content: 'ping' }], maxTokens: 8 });
                aiOnline = true;
                pills.forEach(p => setAiStatus(p, 'online'));
                (function(){var p=(window.nxResolveProvider?window.nxResolveProvider():'anthropic');var m=(window.getAICfg?window.getAICfg():{});if(p==='gemini'){addConsoleLog('&gt; NÚCLEO IA: Google Gemini en línea ('+(m.geminiModel||'gemini')+') · Búsqueda de Google activa. ✅','text-emerald-400');}else{addConsoleLog('&gt; NÚCLEO IA: Claude en línea y operativo. ✅','text-emerald-400');}})();
            } catch (e) {
                aiOnline = false;
                pills.forEach(p => setAiStatus(p, 'offline'));
                addConsoleLog('&gt; NÚCLEO IA: sin enlace remoto — modo local. Pulsa 🤖 (panel derecho) y pega tu clave gratuita de Google para activar la IA real.', 'text-amber-400');
            }
        }
    </script>
    <!-- ============================================================ -->
    <!-- MODAL DE ACCESO SEGURO (Google + Correo + Escaneo biométrico) -->
    <!-- ============================================================ -->
    <div id="authOverlay" class="auth-overlay">
        <div class="auth-modal">
            <button class="auth-close" onclick="closeAuthModal()" aria-label="Cerrar"><i data-lucide="x"></i></button>

            <!-- VISTA PRINCIPAL -->
            <div id="authMainView">
                <div class="auth-orb"><i data-lucide="fingerprint"></i></div>
                <h3 class="text-xl font-extrabold text-white text-center mb-1">Acceso al Sistema</h3>
                <p class="text-xs text-slate-400 text-center mb-5 console-font">Verifica tu identidad para entrar en <span class="text-cyan-300">UNAI.DEV</span></p>

                <div id="authError" class="auth-error"><i data-lucide="alert-triangle"></i><span id="authErrorText">Error</span></div>

                <button class="google-btn" onclick="showGooglePicker(); playClick();">
                    <svg viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg"><path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/><path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z"/><path fill="#FBBC05" d="M10.53 28.59c-.48-1.45-.76-2.99-.76-4.59s.27-3.14.76-4.59l-7.98-6.19C.92 16.46 0 20.12 0 24c0 3.88.92 7.54 2.56 10.78l7.97-6.19z"/><path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/></svg>
                    Continuar con Google
                </button>

                <div class="auth-divider">o continúa con correo</div>

                <div class="auth-field">
                    <i data-lucide="mail"></i>
                    <input id="authEmail" type="email" class="auth-input" placeholder="tu@correo.com" autocomplete="email" oninput="hideAuthError()" onkeydown="if(event.key==='Enter'){document.getElementById('authPassword').focus();}">
                </div>
                <div class="auth-field">
                    <i data-lucide="lock"></i>
                    <input id="authPassword" type="password" class="auth-input" placeholder="Contraseña" autocomplete="current-password" oninput="updatePwStrength(this.value)" onkeydown="if(event.key==='Enter'){submitEmailLogin();}">
                    <button type="button" class="auth-pw-toggle" onclick="togglePwVisible()" aria-label="Mostrar contraseña"><i data-lucide="eye" id="pwEyeIcon"></i></button>
                </div>
                <div class="pw-meter" id="pwMeter" data-score="0"><span></span><span></span><span></span><span></span></div>
                <p class="pw-hint" id="pwHint"></p>

                <button id="authSubmitBtn" class="auth-submit" onclick="submitEmailLogin()">
                    <i data-lucide="log-in"></i> Iniciar sesión
                </button>

                <p class="auth-footnote">
                    🔒 Entorno de demostración · La sesión se guarda solo en tu navegador.<br>No introduzcas contraseñas reales.
                </p>
            </div>

            <!-- VISTA SELECTOR DE CUENTA GOOGLE -->
            <div id="gpickerView" class="gpicker">
                <div class="gpicker-head">
                    <svg viewBox="0 0 48 48" xmlns="http://www.w3.org/2000/svg" style="width:34px;height:34px;margin:0 auto 0.6rem;"><path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/><path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z"/><path fill="#FBBC05" d="M10.53 28.59c-.48-1.45-.76-2.99-.76-4.59s.27-3.14.76-4.59l-7.98-6.19C.92 16.46 0 20.12 0 24c0 3.88.92 7.54 2.56 10.78l7.97-6.19z"/><path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/></svg>
                    <h3 class="text-lg font-bold text-white">Elige una cuenta</h3>
                    <p class="text-xs text-slate-400 console-font">para continuar a <span class="text-cyan-300">UNAI.DEV</span></p>
                </div>
                <button class="gpicker-acct" onclick="pickGoogleAccount('Unai', 'unai.dev@gmail.com')">
                    <span class="gpicker-avatar" style="background:linear-gradient(135deg,#06b6d4,#7c3aed);">U</span>
                    <span><span class="gpicker-name block">Unai</span><span class="gpicker-mail">unai.dev@gmail.com</span></span>
                </button>
                <button class="gpicker-other" onclick="useOtherAccount()">
                    <span class="gpicker-avatar"><i data-lucide="user-plus" style="width:18px;height:18px;color:#94a3b8;"></i></span>
                    Usar otra cuenta
                </button>
                <p class="auth-footnote">Simulación de acceso · No se conecta a servidores de Google.</p>
            </div>

            <!-- OVERLAY DE ESCANEO BIOMÉTRICO -->
            <div id="authScan" class="auth-scan">
                <div class="scan-ring"><i data-lucide="scan-face"></i></div>
                <div>
                    <p class="scan-text" id="scanText">VERIFICANDO IDENTIDAD</p>
                    <p class="scan-sub" id="scanSub">Analizando credenciales…</p>
                </div>
                <div class="scan-bar"><div id="scanBar"></div></div>
            </div>
        </div>
    </div>


    <!-- ╔═══ NX-ENHANCE · decoración atmosférica ═══╗ -->
    <div class="nx-aurora" aria-hidden="true"></div>
    <div class="nx-scan" aria-hidden="true"></div>

    <!-- ╔═══ NX-ENHANCE · dock de control flotante ═══╗ -->
    <nav class="nx-dock" id="nxDock" aria-label="Panel NX">
        <button class="nx-dock-btn" data-tip="Ajustes de IA · Google" onclick="nxOpenAI()" aria-label="Ajustes de IA">
            <i data-lucide="bot"></i>
            <span class="nx-dock-dot" id="nxAiDot"></span>
        </button>
        <button class="nx-dock-btn" data-tip="Sensores en vivo" onclick="nxOpenSensors()" aria-label="Sensores">
            <i data-lucide="radar"></i>
        </button>
        <button class="nx-dock-btn" data-tip="Laboratorio Python" onclick="nxOpenPy()" aria-label="Python">
            <i data-lucide="terminal"></i>
        </button>
    </nav>

    <!-- ╔═══ NX-ENHANCE · Modal Ajustes de IA ═══╗ -->
    <div class="nx-modal" id="nxSettings" role="dialog" aria-modal="true" aria-labelledby="nxSettingsTitle">
        <div class="nx-card">
            <div class="nx-head">
                <div class="nx-title" id="nxSettingsTitle"><i data-lucide="sparkles"></i> Núcleo de IA · conexión Google</div>
                <button class="nx-close" onclick="nxCloseAI()" aria-label="Cerrar"><i data-lucide="x"></i></button>
            </div>
            <p class="nx-note">Conecta el chat y la búsqueda web con <b>Google Gemini</b> (IA de Google con <b>Búsqueda de Google real</b>). Pega tu clave <b>gratuita</b> y todo funcionará de verdad desde tu navegador. La clave se guarda <b>solo en este dispositivo</b>.</p>

            <div class="nx-label"><i data-lucide="cpu"></i> Proveedor</div>
            <div class="nx-seg" id="nxProvider">
                <button data-prov="auto" onclick="nxSetProvider('auto')">Automático</button>
                <button data-prov="gemini" onclick="nxSetProvider('gemini')">Google Gemini</button>
                <button data-prov="anthropic" onclick="nxSetProvider('anthropic')">Claude</button>
            </div>

            <div class="nx-label">
                <i data-lucide="key-round"></i> Clave de Google AI Studio
                <a class="nx-link" href="https://aistudio.google.com/apikey" target="_blank" rel="noopener">· conseguir clave gratis ↗</a>
            </div>
            <div class="nx-field">
                <i data-lucide="lock"></i>
                <input class="nx-input" id="nxGeminiKey" type="password" placeholder="AIza…" autocomplete="off" spellcheck="false">
                <button class="nx-eye" onclick="nxToggleKey()" aria-label="Mostrar/ocultar clave"><i data-lucide="eye" id="nxKeyEyeIcon"></i></button>
            </div>

            <div class="nx-label"><i data-lucide="layers"></i> Modelo</div>
            <select class="nx-input nx-select" id="nxGeminiModel">
                <option value="gemini-2.5-flash"> Gemini 3.5 pro · Avanzado y Eficaz</option>
                <option value="gemini-2.5-flash-lite"> Gemini 3.5 flash · Rapido y Recomendado</option>
            </select>

            <details class="nx-acc">
                <summary><i data-lucide="log-in"></i> Inicio de sesión real con Google (opcional)</summary>
                <p class="nx-note">Para un <b>“Iniciar sesión con Google”</b> auténtico necesitas un <b>ID de cliente OAuth</b> y abrir el portal en <b>http(s) o localhost</b> (no funciona desde un archivo suelto). Si lo dejas vacío, seguirá el acceso de demostración.</p>
                <div class="nx-label">
                    <i data-lucide="badge-check"></i> Google OAuth Client ID
                    <a class="nx-link" href="https://console.cloud.google.com/apis/credentials" target="_blank" rel="noopener">· Crear perfil ↗</a>
                </div>
                <div class="nx-field">
                    <i data-lucide="id-card"></i>
                    <input class="nx-input" id="nxClientId" type="text" placeholder="xxxxx.apps.googleusercontent.com" autocomplete="off" spellcheck="false">
                </div>
            </details>

            <div class="nx-result" id="nxAiResult"></div>

            <div class="nx-actions">
                <button class="nx-btn" onclick="nxTestAI()"><i data-lucide="plug-zap"></i> Probar conexión</button>
                <button class="nx-btn nx-btn-primary" onclick="nxSaveAI()"><i data-lucide="save"></i> Guardar</button>
            </div>
        </div>
    </div>

    <!-- ╔═══ NX-ENHANCE · Modal Sensores ═══╗ -->
    <div class="nx-modal" id="nxSensors" role="dialog" aria-modal="true" aria-labelledby="nxSensorsTitle">
        <div class="nx-card wide">
            <div class="nx-head">
                <div class="nx-title" id="nxSensorsTitle"><i data-lucide="radar"></i> Sensores del dispositivo · en vivo</div>
                <button class="nx-close" onclick="nxCloseSensors()" aria-label="Cerrar"><i data-lucide="x"></i></button>
            </div>
            <p class="nx-note">Lecturas <b>reales</b> de tu navegador y hardware. Algunas requieren permiso explícito (privacidad primero): pulsa para activarlas.</p>
            <div class="nx-perm" id="nxPerm">
                <button class="nx-btn" onclick="nxAskGeo()"><i data-lucide="map-pin"></i> Ubicación</button>
                <button class="nx-btn" onclick="nxAskMic()"><i data-lucide="mic"></i> Micrófono (nivel)</button>
                <button class="nx-btn" onclick="nxAskMotion()"><i data-lucide="move-3d"></i> Movimiento/orientación</button>
                <button class="nx-btn" onclick="nxAskLight()"><i data-lucide="sun"></i> Luz ambiental</button>
            </div>
            <div class="nx-grid" id="nxSensorGrid"></div>
        </div>
    </div>

    <!-- ╔═══ NX-ENHANCE · Modal Laboratorio Python ═══╗ -->
    <div class="nx-modal" id="nxPython" role="dialog" aria-modal="true" aria-labelledby="nxPyTitle">
        <div class="nx-card wide">
            <div class="nx-head">
                <div class="nx-title" id="nxPyTitle"><i data-lucide="terminal"></i> Laboratorio Python · ejecuta en el navegador</div>
                <button class="nx-close" onclick="nxClosePy()" aria-label="Cerrar"><i data-lucide="x"></i></button>
            </div>
            <p class="nx-note">Python <b>real</b> compilado a WebAssembly (Pyodide). Se carga la primera vez que abres este panel. Todo corre <b>localmente</b> en tu navegador; nada se envía a ningún servidor.</p>
            <textarea class="nx-code" id="nxPyCode" spellcheck="false"></textarea>
            <div class="nx-actions">
                <button class="nx-btn nx-btn-primary" onclick="nxRunPy()"><i data-lucide="play"></i> Ejecutar</button>
                <button class="nx-btn" onclick="nxClearPy()"><i data-lucide="eraser"></i> Limpiar salida</button>
                <span class="nx-pystatus" id="nxPyStatus">Motor en reposo</span>
            </div>
            <pre class="nx-pyout" id="nxPyOut">› La salida aparecerá aquí.</pre>
        </div>
    </div>

<script>
/* ╔══════════════════════════════════════════════════════════════════╗
   ║  NX-ENHANCE 2026 · lógica: IA·Google · sensores · Python · login  ║
   ║  Todo encapsulado, defensivo y con prefijo nx- para no colisionar ║
   ╚══════════════════════════════════════════════════════════════════╝ */
(function () {
  'use strict';

  // ---------- utilidades seguras (reutilizan lo que ya existe) ----------
  function byId(id) { return document.getElementById(id); }
  function nxClick() { try { if (window.playClick) playClick(); } catch (e) {} }
  function nxToast(t) { try { if (window.showInvenioToast) showInvenioToast(t); } catch (e) {} }
  function nxLog(t, c) { try { if (window.addConsoleLog) addConsoleLog(t, c || 'text-cyan-400'); } catch (e) {} }
  function nxIcons() { try { if (window.lucide && lucide.createIcons) lucide.createIcons(); } catch (e) {} }
  function nxShow(id) { var m = byId(id); if (m) m.classList.add('show'); }
  function nxHide(id) { var m = byId(id); if (m) m.classList.remove('show'); }

  // ====================================================================
  //  1) PANEL DE AJUSTES DE IA (conexión Google / Gemini)
  // ====================================================================
  function nxCurrentProvider() {
    var on = document.querySelector('#nxProvider button.on');
    return on ? on.getAttribute('data-prov') : 'auto';
  }
  function nxSetProviderSilent(p) {
    var bs = document.querySelectorAll('#nxProvider button');
    for (var i = 0; i < bs.length; i++) bs[i].classList.toggle('on', bs[i].getAttribute('data-prov') === p);
  }
  function nxSetProvider(p) { nxClick(); nxSetProviderSilent(p); }

  function nxToggleKey() {
    var i = byId('nxGeminiKey'), ic = byId('nxKeyEyeIcon');
    if (!i) return;
    if (i.type === 'password') { i.type = 'text'; if (ic) ic.setAttribute('data-lucide', 'eye-off'); }
    else { i.type = 'password'; if (ic) ic.setAttribute('data-lucide', 'eye'); }
    nxIcons();
  }

  function nxPersistFromFields() {
    if (!window.setAICfg) return;
    window.setAICfg({
      provider: nxCurrentProvider(),
      geminiKey: (byId('nxGeminiKey') || {}).value || '',
      geminiModel: (byId('nxGeminiModel') || {}).value || 'gemini-2.5-flash',
      clientId: (byId('nxClientId') || {}).value || ''
    });
  }

  function nxUpdateAiDot() {
    var dot = byId('nxAiDot'); if (!dot) return;
    var c = window.getAICfg ? window.getAICfg() : { geminiKey: '' };
    dot.classList.toggle('ok', !!c.geminiKey);
    dot.title = c.geminiKey ? 'IA conectada con Google' : 'IA sin clave — modo local';
  }

  function nxOpenAI() {
    nxClick();
    var c = window.getAICfg ? window.getAICfg() : { provider: 'auto', geminiKey: '', geminiModel: 'gemini-2.5-flash', clientId: '' };
    if (byId('nxGeminiKey')) byId('nxGeminiKey').value = c.geminiKey;
    if (byId('nxGeminiModel')) byId('nxGeminiModel').value = c.geminiModel;
    if (byId('nxClientId')) byId('nxClientId').value = c.clientId;
    nxSetProviderSilent(c.provider);
    var r = byId('nxAiResult'); if (r) { r.className = 'nx-result'; r.textContent = ''; }
    nxShow('nxSettings'); nxIcons();
  }
  function nxCloseAI() { nxClick(); nxHide('nxSettings'); }

  function nxSaveAI() {
    nxClick();
    nxPersistFromFields();
    nxUpdateAiDot();
    var r = byId('nxAiResult');
    if (r) { r.className = 'nx-result show ok'; r.textContent = '✓ Ajustes guardados. La IA usará: ' + (nxCurrentProvider() === 'gemini' ? 'Google Gemini' : nxCurrentProvider() === 'anthropic' ? 'Claude' : 'automático'); }
    nxToast('Núcleo de IA actualizado');
    nxLog('&gt; NX: configuración de IA guardada — proveedor ' + nxCurrentProvider() + '.', 'text-cyan-400');
  }

  async function nxTestAI() {
    nxClick();
    nxPersistFromFields();
    var r = byId('nxAiResult'); if (!r) return;
    r.className = 'nx-result show'; r.textContent = '⏳ Probando conexión…';
    var prov = window.nxResolveProvider ? window.nxResolveProvider() : 'anthropic';
    try {
      var res;
      var probe = { messages: [{ role: 'user', content: 'Responde únicamente con la palabra: OK' }], maxTokens: 16 };
      if (prov === 'gemini') res = await window.callGemini(probe);
      else res = await window.callClaude(probe);
      var txt = (res && res.text) || '(respuesta vacía)';
      r.className = 'nx-result show ok';
      var label = prov === 'gemini' ? ('Google Gemini · ' + (window.getAICfg().geminiModel)) : 'Claude';
      r.textContent = '✓ Conectado con ' + label + '. Respuesta: ' + txt.slice(0, 90);
      nxUpdateAiDot();
      nxLog('&gt; NX: prueba de IA correcta (' + label + ').', 'text-emerald-400');
    } catch (e) {
      r.className = 'nx-result show err';
      r.textContent = '✕ ' + (e && e.message ? e.message : e);
      nxLog('&gt; NX: prueba de IA fallida.', 'text-rose-400');
    }
  }

  // ====================================================================
  //  2) INICIO DE SESIÓN REAL CON GOOGLE (Google Identity Services)
  //     Se superpone al selector de demostración existente sin romperlo.
  // ====================================================================
  var _origGooglePicker = (typeof window.showGooglePicker === 'function') ? window.showGooglePicker : null;
  var nxGsiReady = null;
  function nxLoadGsi() {
    if (nxGsiReady) return nxGsiReady;
    nxGsiReady = new Promise(function (res, rej) {
      if (window.google && google.accounts && google.accounts.id) { res(); return; }
      var s = document.createElement('script');
      s.src = 'https://accounts.google.com/gsi/client'; s.async = true; s.defer = true;
      s.onload = function () { res(); };
      s.onerror = function () { rej(new Error('No se pudo cargar Google Identity Services')); };
      document.head.appendChild(s);
    });
    return nxGsiReady;
  }
  function nxDecodeJwt(tok) {
    try {
      var p = tok.split('.')[1].replace(/-/g, '+').replace(/_/g, '/');
      var json = decodeURIComponent(atob(p).split('').map(function (c) {
        return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2);
      }).join(''));
      return JSON.parse(json);
    } catch (e) { return null; }
  }
  function nxOnCredential(resp) {
    var data = nxDecodeJwt(resp && resp.credential);
    if (data && data.email && typeof window.finalizeLogin === 'function') {
      window.finalizeLogin(data.email, 'google', data.name || data.email.split('@')[0]);
      nxLog('&gt; ACCESO: identidad verificada por Google (OAuth real).', 'text-emerald-400');
    }
  }
  window.showGooglePicker = function () {
    var cfg = window.getAICfg ? window.getAICfg() : { clientId: '' };
    var httpOk = location.protocol === 'http:' || location.protocol === 'https:';
    if (_origGooglePicker) { try { _origGooglePicker(); } catch (e) {} }
    if (cfg.clientId && httpOk) {
      nxLoadGsi().then(function () {
        try {
          google.accounts.id.initialize({ client_id: cfg.clientId, callback: nxOnCredential });
          var host = byId('gpickerView'); if (!host) return;
          var slot = byId('nxGsiSlot');
          if (!slot) {
            slot = document.createElement('div'); slot.id = 'nxGsiSlot';
            slot.style.cssText = 'margin:0 0 14px;display:flex;flex-direction:column;gap:8px;align-items:center;';
            host.insertBefore(slot, host.firstChild);
          }
          slot.innerHTML = '';
          var btn = document.createElement('div'); slot.appendChild(btn);
          google.accounts.id.renderButton(btn, { theme: 'filled_black', size: 'large', shape: 'pill', text: 'continue_with', width: 280 });
          var hr = document.createElement('div'); hr.textContent = '— o cuentas de demostración —';
          hr.style.cssText = 'font-size:.66rem;color:#64748b;font-family:JetBrains Mono,monospace;letter-spacing:.05em;';
          slot.appendChild(hr);
        } catch (e) { /* si algo falla, queda la demo intacta */ }
      }).catch(function () { /* sin red → demo */ });
    }
  };

  // ====================================================================
  //  3) SENSORES EN VIVO
  // ====================================================================
  var nxS = { timers: [], raf: 0, listeners: [], micStream: null, micCtx: null, micRaf: 0, geoWatch: null, light: null };
  function nxOn(t, type, fn, opts) { t.addEventListener(type, fn, opts); nxS.listeners.push([t, type, fn, opts]); }

  function nxCardHTML(id, icon, label, withBar) {
    return '<div class="nx-sensor"><h4><i data-lucide="' + icon + '"></i> ' + label + '</h4>' +
      '<div class="val" id="val-' + id + '">—</div>' +
      '<div class="sub" id="sub-' + id + '"></div>' +
      (withBar ? '<div class="nx-bar"><span id="bar-' + id + '"></span></div>' : '') + '</div>';
  }
  function nxSet(id, val, sub) {
    var v = byId('val-' + id); if (v) v.textContent = val;
    if (sub !== undefined) { var s = byId('sub-' + id); if (s) s.textContent = sub; }
  }
  function nxBar(id, pct) { var b = byId('bar-' + id); if (b) b.style.width = Math.max(0, Math.min(100, pct)) + '%'; }

  function nxBuildSensorGrid() {
    var g = byId('nxSensorGrid'); if (!g) return;
    g.innerHTML = [
      nxCardHTML('clock', 'clock', 'Reloj'),
      nxCardHTML('tz', 'globe', 'Zona horaria'),
      nxCardHTML('net', 'wifi', 'Red'),
      nxCardHTML('battery', 'battery-charging', 'Batería'),
      nxCardHTML('cpu', 'cpu', 'Procesador'),
      nxCardHTML('screen', 'monitor', 'Pantalla'),
      nxCardHTML('pointer', 'mouse-pointer-2', 'Puntero'),
      nxCardHTML('perf', 'gauge', 'Rendimiento'),
      nxCardHTML('vis', 'eye', 'Visibilidad'),
      nxCardHTML('geo', 'map-pin', 'Ubicación'),
      nxCardHTML('mic', 'mic', 'Micrófono', true),
      nxCardHTML('motion', 'move-3d', 'Movimiento'),
      nxCardHTML('light', 'sun', 'Luz ambiental')
    ].join('');
    nxSet('geo', 'Pulsa “Ubicación”'); nxSet('mic', 'Pulsa “Micrófono”');
    nxSet('motion', 'Pulsa “Movimiento”'); nxSet('light', 'Pulsa “Luz”');
  }

  function nxStartSensors() {
    // Reloj
    var clk = function () {
      var d = new Date();
      nxSet('clock', d.toLocaleTimeString('es-ES'), d.toLocaleDateString('es-ES', { weekday: 'long', day: 'numeric', month: 'long' }));
    };
    clk(); nxS.timers.push(setInterval(clk, 1000));

    // Zona horaria / idioma
    try { nxSet('tz', Intl.DateTimeFormat().resolvedOptions().timeZone || '—', (navigator.language || '—') + ' · ' + ((navigator.languages || []).length) + ' idiomas'); } catch (e) {}

    // Red
    var conn = navigator.connection || navigator.mozConnection || navigator.webkitConnection;
    var updNet = function () {
      if (conn) nxSet('net', (conn.effectiveType || '—').toUpperCase() + (navigator.onLine ? '' : ' · offline'), '↓ ' + (conn.downlink || '?') + ' Mb/s · RTT ' + (conn.rtt || '?') + ' ms');
      else nxSet('net', navigator.onLine ? 'En línea' : 'Sin conexión', 'API Network no disponible');
    };
    updNet(); if (conn) nxOn(conn, 'change', updNet); nxOn(window, 'online', updNet); nxOn(window, 'offline', updNet);

    // Batería
    if (navigator.getBattery) {
      navigator.getBattery().then(function (b) {
        var upd = function () { nxSet('battery', Math.round(b.level * 100) + '%' + (b.charging ? ' ⚡' : ''), b.charging ? 'cargando' : 'usando batería'); };
        upd(); nxOn(b, 'levelchange', upd); nxOn(b, 'chargingchange', upd);
      }).catch(function () { nxSet('battery', 'No disponible'); });
    } else nxSet('battery', 'No expuesta');

    // CPU / RAM
    nxSet('cpu', (navigator.hardwareConcurrency || '?') + ' núcleos', navigator.deviceMemory ? ('≈ ' + navigator.deviceMemory + ' GB RAM') : 'RAM no expuesta');

    // Pantalla
    var updScr = function () {
      nxSet('screen', window.innerWidth + '×' + window.innerHeight, 'físico ' + screen.width + '×' + screen.height + ' · DPR ' + (window.devicePixelRatio || 1) + ' · ' + (screen.colorDepth || '?') + ' bits');
    };
    updScr(); nxOn(window, 'resize', updScr);

    // Puntero
    nxOn(document, 'pointermove', function (e) { nxSet('pointer', Math.round(e.clientX) + ', ' + Math.round(e.clientY) + ' px', 'tipo: ' + (e.pointerType || '—')); });

    // Rendimiento (FPS + memoria JS)
    var frames = 0, last = performance.now();
    var loop = function (now) {
      frames++;
      if (now - last >= 1000) {
        var sub = '';
        if (performance.memory) sub = (performance.memory.usedJSHeapSize / 1048576).toFixed(1) + ' / ' + (performance.memory.jsHeapSizeLimit / 1048576).toFixed(0) + ' MB';
        nxSet('perf', frames + ' FPS', sub);
        frames = 0; last = now;
      }
      nxS.raf = requestAnimationFrame(loop);
    };
    nxS.raf = requestAnimationFrame(loop);

    // Visibilidad
    var updVis = function () {
      var plat = navigator.platform || (navigator.userAgentData && navigator.userAgentData.platform) || '—';
      nxSet('vis', document.visibilityState, plat);
    };
    updVis(); nxOn(document, 'visibilitychange', updVis);
  }

  function nxStopSensors() {
    for (var i = 0; i < nxS.timers.length; i++) clearInterval(nxS.timers[i]);
    nxS.timers = [];
    if (nxS.raf) cancelAnimationFrame(nxS.raf); nxS.raf = 0;
    if (nxS.micRaf) cancelAnimationFrame(nxS.micRaf); nxS.micRaf = 0;
    for (var j = 0; j < nxS.listeners.length; j++) {
      try { var L = nxS.listeners[j]; L[0].removeEventListener(L[1], L[2], L[3]); } catch (e) {}
    }
    nxS.listeners = [];
    if (nxS.micStream) { try { nxS.micStream.getTracks().forEach(function (t) { t.stop(); }); } catch (e) {} nxS.micStream = null; }
    if (nxS.micCtx) { try { nxS.micCtx.close(); } catch (e) {} nxS.micCtx = null; }
    if (nxS.geoWatch != null && navigator.geolocation) { try { navigator.geolocation.clearWatch(nxS.geoWatch); } catch (e) {} nxS.geoWatch = null; }
    if (nxS.light) { try { nxS.light.stop(); } catch (e) {} nxS.light = null; }
  }

  function nxOpenSensors() { nxClick(); nxBuildSensorGrid(); nxShow('nxSensors'); nxStartSensors(); nxIcons(); }
  function nxCloseSensors() { nxClick(); nxHide('nxSensors'); nxStopSensors(); }

  // permisos
  function nxAskGeo() {
    nxClick();
    if (!navigator.geolocation) { nxSet('geo', 'No soportado'); return; }
    nxSet('geo', 'Solicitando…');
    var ok = function (pos) { var c = pos.coords; nxSet('geo', c.latitude.toFixed(4) + ', ' + c.longitude.toFixed(4), '±' + Math.round(c.accuracy) + ' m · alt ' + (c.altitude != null ? Math.round(c.altitude) + ' m' : 'n/d')); };
    var no = function (err) { nxSet('geo', 'Permiso denegado', err && err.message); };
    navigator.geolocation.getCurrentPosition(ok, no, { enableHighAccuracy: true, timeout: 10000 });
    try { nxS.geoWatch = navigator.geolocation.watchPosition(ok, function () {}, { enableHighAccuracy: true }); } catch (e) {}
  }
  function nxAskMic() {
    nxClick();
    if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) { nxSet('mic', 'No soportado'); return; }
    nxSet('mic', 'Solicitando…');
    navigator.mediaDevices.getUserMedia({ audio: true }).then(function (stream) {
      nxS.micStream = stream;
      var AC = window.AudioContext || window.webkitAudioContext; var ctx = new AC(); nxS.micCtx = ctx;
      var src = ctx.createMediaStreamSource(stream); var an = ctx.createAnalyser(); an.fftSize = 512; src.connect(an);
      var data = new Uint8Array(an.fftSize);
      var tick = function () {
        an.getByteTimeDomainData(data);
        var sum = 0; for (var k = 0; k < data.length; k++) { var v = (data[k] - 128) / 128; sum += v * v; }
        var rms = Math.sqrt(sum / data.length); var db = 20 * Math.log10(rms || 0.0001);
        var pct = Math.max(0, Math.min(100, rms * 220));
        nxSet('mic', Math.round(pct) + ' %', (db > -99 ? db.toFixed(0) : '-∞') + ' dB');
        nxBar('mic', pct); nxS.micRaf = requestAnimationFrame(tick);
      };
      tick();
    }).catch(function (err) { nxSet('mic', 'Permiso denegado', err && err.message); });
  }
  function nxAskMotion() {
    nxClick();
    var start = function () {
      nxOn(window, 'deviceorientation', function (e) {
        nxSet('motion', 'α ' + (e.alpha != null ? e.alpha.toFixed(0) : '—') + '  β ' + (e.beta != null ? e.beta.toFixed(0) : '—') + '  γ ' + (e.gamma != null ? e.gamma.toFixed(0) : '—'));
      });
      nxOn(window, 'devicemotion', function (e) {
        var a = e.accelerationIncludingGravity || e.acceleration || {};
        var s = byId('sub-motion'); if (s) s.textContent = 'accel ' + ['x', 'y', 'z'].map(function (k) { return a[k] != null ? a[k].toFixed(1) : '—'; }).join(' / ');
      });
      var v = byId('val-motion'); if (v && /Pulsa/.test(v.textContent)) nxSet('motion', 'Escuchando…');
    };
    if (typeof DeviceOrientationEvent !== 'undefined' && typeof DeviceOrientationEvent.requestPermission === 'function') {
      DeviceOrientationEvent.requestPermission().then(function (st) { if (st === 'granted') start(); else nxSet('motion', 'Permiso denegado'); }).catch(function () { nxSet('motion', 'No disponible'); });
    } else { start(); }
  }
  function nxAskLight() {
    nxClick();
    if ('AmbientLightSensor' in window) {
      try {
        var s = new AmbientLightSensor(); nxS.light = s;
        s.addEventListener('reading', function () { nxSet('light', Math.round(s.illuminance) + ' lux'); });
        s.addEventListener('error', function (ev) { nxSet('light', 'Error', ev.error && ev.error.name); });
        s.start(); nxSet('light', 'Activando…');
      } catch (e) { nxSet('light', 'No disponible', e.message); }
    } else { nxSet('light', 'No soportado', 'requiere Chrome con sensores'); }
  }

  // ====================================================================
  //  4) LABORATORIO PYTHON (Pyodide · Python real en el navegador)
  // ====================================================================
  var NX_DEFAULT_PY =
    'import sys, platform\n\n' +
    'def primos_hasta(n):\n' +
    '    criba = [True] * (n + 1)\n' +
    '    criba[0:2] = [False, False]\n' +
    '    for i in range(2, int(n ** 0.5) + 1):\n' +
    '        if criba[i]:\n' +
    '            for j in range(i * i, n + 1, i):\n' +
    '                criba[j] = False\n' +
    '    return [i for i, es in enumerate(criba) if es]\n\n' +
    'ps = primos_hasta(60)\n' +
    'print("Primos hasta 60:", ps)\n' +
    'print("Total:", len(ps))\n' +
    'print("Motor:", "Python", sys.version.split()[0], "·", platform.machine())\n';

  var nxPyReady = null, nxPyodide = null;
  function nxLoadPyodide() {
    if (nxPyReady) return nxPyReady;
    var st = byId('nxPyStatus'); if (st) st.textContent = 'Descargando motor Python…';
    nxPyReady = new Promise(function (resolve, reject) {
      var s = document.createElement('script');
      s.src = 'https://cdn.jsdelivr.net/pyodide/v0.26.4/full/pyodide.js';
      s.onload = async function () {
        try {
          if (st) st.textContent = 'Inicializando intérprete…';
          nxPyodide = await loadPyodide();
          if (st) st.textContent = 'Python listo ✓';
          resolve(nxPyodide);
        } catch (e) { reject(e); }
      };
      s.onerror = function () { reject(new Error('No se pudo cargar Pyodide (requiere conexión a internet).')); };
      document.head.appendChild(s);
    });
    return nxPyReady;
  }
  function nxOpenPy() {
    nxClick();
    var ta = byId('nxPyCode'); if (ta && !ta.value.trim()) ta.value = NX_DEFAULT_PY;
    nxShow('nxPython'); nxIcons();
    nxLoadPyodide().catch(function () { var st = byId('nxPyStatus'); if (st) st.textContent = 'Se cargará al ejecutar (requiere internet)'; });
  }
  function nxClosePy() { nxClick(); nxHide('nxPython'); }
  function nxClearPy() { nxClick(); var o = byId('nxPyOut'); if (o) o.textContent = '› Salida limpiada.'; }
  async function nxRunPy() {
    nxClick();
    var out = byId('nxPyOut'), st = byId('nxPyStatus'), code = (byId('nxPyCode') || {}).value || '';
    if (st) st.textContent = 'Preparando…';
    var py;
    try { py = await nxLoadPyodide(); }
    catch (e) { if (out) out.textContent = '⚠️ ' + e.message; if (st) st.textContent = 'Motor no disponible'; return; }
    if (st) st.textContent = 'Ejecutando…';
    try {
      py.runPython('import sys, io\n_nx_buf = io.StringIO()\nsys.stdout = _nx_buf\nsys.stderr = _nx_buf\n');
      await py.runPythonAsync(code);
      var cap = py.runPython('_nx_buf.getvalue()');
      if (out) out.textContent = (cap && cap.length) ? cap : '(sin salida)';
      if (st) st.textContent = 'Listo ✓';
    } catch (err) {
      var cap2 = ''; try { cap2 = py.runPython('_nx_buf.getvalue()'); } catch (e) {}
      if (out) out.textContent = (cap2 ? cap2 + '\n' : '') + '❌ ' + (err && err.message ? err.message : err);
      if (st) st.textContent = 'Error';
    } finally {
      try { py.runPython('sys.stdout = sys.__stdout__\nsys.stderr = sys.__stderr__\n'); } catch (e) {}
    }
  }

  // ====================================================================
  //  5) EXPOSICIÓN + ARRANQUE
  // ====================================================================
  window.nxOpenAI = nxOpenAI; window.nxCloseAI = nxCloseAI; window.nxSaveAI = nxSaveAI;
  window.nxTestAI = nxTestAI; window.nxSetProvider = nxSetProvider; window.nxToggleKey = nxToggleKey;
  window.nxOpenSensors = nxOpenSensors; window.nxCloseSensors = nxCloseSensors;
  window.nxAskGeo = nxAskGeo; window.nxAskMic = nxAskMic; window.nxAskMotion = nxAskMotion; window.nxAskLight = nxAskLight;
  window.nxOpenPy = nxOpenPy; window.nxClosePy = nxClosePy; window.nxRunPy = nxRunPy; window.nxClearPy = nxClearPy;

  function nxCloseAll() {
    var sv = byId('nxSensors'); if (sv && sv.classList.contains('show')) nxStopSensors();
    nxHide('nxSettings'); nxHide('nxSensors'); nxHide('nxPython');
  }

  function nxInit() {
    nxIcons();
    nxUpdateAiDot();
    try {
      var c = window.getAICfg ? window.getAICfg() : { geminiKey: '' };
      if (!c.geminiKey && !lsGet('nx_hint_shown')) {
        lsSet('nx_hint_shown', '1');
        setTimeout(function () { nxToast('Pulsa 🤖 (panel derecho) para conectar la IA con Google'); }, 2400);
      }
    } catch (e) {}
    document.addEventListener('keydown', function (e) { if (e.key === 'Escape') nxCloseAll(); });
    ['nxSettings', 'nxSensors', 'nxPython'].forEach(function (id) {
      var m = byId(id);
      if (m) m.addEventListener('mousedown', function (e) { if (e.target === m) nxCloseAll(); });
    });
    nxLog('&gt; NX-ENHANCE activo: IA·Google, sensores y Python listos.', 'text-fuchsia-400');
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', nxInit);
  else nxInit();
})();

</script>
</body>
</html>
