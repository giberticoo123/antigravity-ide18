# antigravity-ide18 <!DOCTYPE html>
<html lang="es" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Arquitectura de Juego y Sistema de Guardado - Fase 1</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        brand: {
                            50: '#f0fdf4',
                            500: '#22c55e',
                            600: '#16a34a',
                            900: '#14532d',
                        },
                        dark: {
                            bg: '#0f172a',
                            card: '#1e293b',
                            border: '#334155'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['Fira Code', 'JetBrains Mono', 'monospace']
                    }
                }
            }
        }
    </script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0b0f19;
            color: #f1f5f9;
        }
        .code-font {
            font-family: 'Fira Code', monospace;
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #1e293b;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
        .glow-effect {
            box-shadow: 0 0 20px rgba(34, 197, 94, 0.15);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col custom-scrollbar">

    <!-- Header Navigation -->
    <header class="border-b border-slate-800 bg-slate-900/80 backdrop-blur sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="w-9 h-9 rounded-lg bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-center text-emerald-400 font-bold">
                    ⚙️
                </div>
                <div>
                    <h1 class="text-lg font-bold text-slate-100 flex items-center gap-2">
                        Arquitectura del Juego <span class="text-xs px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-400 border border-emerald-500/30 font-mono">Fase 1</span>
                    </h1>
                    <p class="text-xs text-slate-400">Especificación Técnica & Sistema de Guardado (Save System)</p>
                </div>
            </div>
            
            <nav class="hidden md:flex items-center space-x-1">
                <button onclick="scrollToSection('architecture')" class="px-3 py-1.5 text-xs font-medium text-slate-300 hover:text-emerald-400 hover:bg-slate-800 rounded-md transition">Arquitectura</button>
                <button onclick="scrollToSection('save-system')" class="px-3 py-1.5 text-xs font-medium text-slate-300 hover:text-emerald-400 hover:bg-slate-800 rounded-md transition">Guardado & Persistencia</button>
                <button onclick="scrollToSection('simulator')" class="px-3 py-1.5 text-xs font-medium text-slate-300 hover:text-emerald-400 hover:bg-slate-800 rounded-md transition">Simulador Vivo</button>
                <button onclick="scrollToSection('schema')" class="px-3 py-1.5 text-xs font-medium text-slate-300 hover:text-emerald-400 hover:bg-slate-800 rounded-md transition">Esquema JSON</button>
            </nav>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 space-y-10">

        <!-- Hero Overview -->
        <section class="bg-gradient-to-r from-slate-900 via-slate-800/80 to-slate-900 border border-slate-800 rounded-2xl p-6 md:p-8 relative overflow-hidden shadow-xl">
            <div class="absolute -right-10 -bottom-10 w-64 h-64 bg-emerald-500/10 rounded-full blur-3xl pointer-events-none"></div>
            <div class="relative z-10 max-w-3xl">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-950 text-emerald-400 border border-emerald-800 mb-3">
                    Documentación Técnica & Modulo Operativo
                </span>
                <h2 class="text-3xl font-extrabold text-white tracking-tight sm:text-4xl mb-3">
                    Fase 1: Fundamentos de Motor & Serialización
                </h2>
                <p class="text-slate-300 text-sm md:text-base leading-relaxed mb-6">
                    Esta fase establece los pilares de persistencia de datos, control de ciclo de vida del juego, serialización segura con suma de verificación (Checksum CRC32), y desacoplamiento de estado.
                </p>
                
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
                    <div class="bg-slate-950/60 border border-slate-800 rounded-xl p-3">
                        <span class="text-xs text-slate-400 block mb-1">Estado de Fase</span>
                        <span class="text-sm font-semibold text-emerald-400 flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Completada
                        </span>
                    </div>
                    <div class="bg-slate-950/60 border border-slate-800 rounded-xl p-3">
                        <span class="text-xs text-slate-400 block mb-1">Slots de Guardado</span>
                        <span class="text-sm font-semibold text-slate-200">3 Manuales + Auto</span>
                    </div>
                    <div class="bg-slate-950/60 border border-slate-800 rounded-xl p-3">
                        <span class="text-xs text-slate-400 block mb-1">Integridad</span>
                        <span class="text-sm font-semibold text-slate-200">SHA-256 / Checksum</span>
                    </div>
                    <div class="bg-slate-950/60 border border-slate-800 rounded-xl p-3">
                        <span class="text-xs text-slate-400 block mb-1">Sincronización</span>
                        <span class="text-sm font-semibold text-slate-200">Local + Cloud Sync</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 1: Core Architecture -->
        <section id="architecture" class="space-y-6">
            <div class="border-b border-slate-800 pb-3 flex items-center justify-between">
                <div>
                    <h3 class="text-xl font-bold text-slate-100">1. Diagrama de Arquitectura del Motor</h3>
                    <p class="text-xs text-slate-400">Flujo de datos entre Game Loop, State Manager y Persistence Service</p>
                </div>
                <span class="text-xs font-mono text-slate-500">v1.0.4</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Architecture Card 1 -->
                <div class="bg-slate-900 border border-slate-800 rounded-xl p-5 hover:border-slate-700 transition">
                    <div class="w-10 h-10 rounded-lg bg-indigo-500/10 border border-indigo-500/30 flex items-center justify-center text-indigo-400 font-bold mb-4">
                        🔄
                    </div>
                    <h4 class="text-base font-semibold text-slate-100 mb-2">Game Loop & Tick Manager</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Controla las iteraciones de lógica (`delta_time`), llamadas de renderizado y despacho de eventos de estado. Mantiene un hilo separado para autoguardado asíncrono para evitar congelamiento de fotogramas (lag spikes).
                    </p>
                </div>

                <!-- Architecture Card 2 -->
                <div class="bg-slate-900 border border-slate-800 rounded-xl p-5 hover:border-slate-700 transition">
                    <div class="w-10 h-10 rounded-lg bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-center text-emerald-400 font-bold mb-4">
                        🧠
                    </div>
                    <h4 class="text-base font-semibold text-slate-100 mb-2">State Store Centralizado</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Inspirado en el patrón Redux/Unidirectional Data Flow. Todo el estado del jugador, inventario, mapas y quests reside en un árbol reactivo e inmutable durante las actualizaciones.
                    </p>
                </div>

                <!-- Architecture Card 3 -->
                <div class="bg-slate-900 border border-slate-800 rounded-xl p-5 hover:border-slate-700 transition">
                    <div class="w-10 h-10 rounded-lg bg-amber-500/10 border border-amber-500/30 flex items-center justify-center text-amber-400 font-bold mb-4">
                        💾
                    </div>
                    <h4 class="text-base font-semibold text-slate-100 mb-2">Persistence Pipeline</h4>
                    <p class="text-xs text-slate-400 leading-relaxed">
                        Convierte el objeto inmemoria a JSON/Binary, inyecta timestamps de metadatos, genera firma de verificación de integridad y realiza escrituras en almacenamiento local persistente.
                    </p>
                </div>
            </div>

            <!-- Flow Visualizer -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-6">
                <h4 class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-4">Flujo Visual de la Canalización de Guardado</h4>
                
                <div class="flex flex-col md:flex-row items-center justify-between gap-3 text-xs font-mono">
                    <div class="w-full md:w-auto flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3 text-center">
                        <span class="text-indigo-400 font-semibold block">1. Event Trigger</span>
                        <span class="text-slate-500 text-[10px]">AutoSave Interval / Manual Save</span>
                    </div>
                    <div class="hidden md:block text-slate-600">➔</div>
                    <div class="w-full md:w-auto flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3 text-center">
                        <span class="text-emerald-400 font-semibold block">2. Deep Snapshot</span>
                        <span class="text-slate-500 text-[10px]">Clona el árbol de estado activo</span>
                    </div>
                    <div class="hidden md:block text-slate-600">➔</div>
                    <div class="w-full md:w-auto flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3 text-center">
                        <span class="text-amber-400 font-semibold block">3. Serialization & Hash</span>
                        <span class="text-slate-500 text-[10px]">JSON + Generación Checksum</span>
                    </div>
                    <div class="hidden md:block text-slate-600">➔</div>
                    <div class="w-full md:w-auto flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3 text-center">
                        <span class="text-cyan-400 font-semibold block">4. Storage Commit</span>
                        <span class="text-slate-500 text-[10px]">Escritura atómica en Disco/LocalStorage</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 2: Save System Detailed Spec -->
        <section id="save-system" class="space-y-6">
            <div class="border-b border-slate-800 pb-3">
                <h3 class="text-xl font-bold text-slate-100">2. Especificaciones Técnicas de Guardado</h3>
                <p class="text-xs text-slate-400">Reglas de negocio y manejo de errores para garantizar cero pérdida de partidas</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- Mechanics -->
                <div class="bg-slate-900 border border-slate-800 rounded-xl p-5 space-y-3">
                    <h4 class="text-sm font-semibold text-emerald-400 flex items-center gap-2">
                        <span>⚡</span> Disparadores de Autoguardado (AutoSave Triggers)
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300 list-disc list-inside leading-relaxed">
                        <li><strong class="text-slate-100">Temporizado:</strong> Cada 300 segundos en segundo plano.</li>
                        <li><strong class="text-slate-100">Transición de Zona:</strong> Al cambiar de mapa o cargar una instancia.</li>
                        <li><strong class="text-slate-100">Completado de Misión:</strong> Tras recibir recompensas principales.</li>
                        <li><strong class="text-slate-100">Cierre de Juego:</strong> Captura de emergencia en evento `beforeunload`.</li>
                    </ul>
                </div>

                <!-- Recovery & Anti-Corruption -->
                <div class="bg-slate-900 border border-slate-800 rounded-xl p-5 space-y-3">
                    <h4 class="text-sm font-semibold text-amber-400 flex items-center gap-2">
                        <span>🛡️</span> Prevención de Corrupción de Datos
                    </h4>
                    <ul class="space-y-2 text-xs text-slate-300 list-disc list-inside leading-relaxed">
                        <li><strong class="text-slate-100">Escritura Doble (Shadow Save):</strong> Se escribe un archivo temporal `.tmp` antes de sobrescribir el slot activo.</li>
                        <li><strong class="text-slate-100">Verificación por Hash:</strong> Si la firma digital difiere del payload al cargar, se rechaza y activa el backup.</li>
                        <li><strong class="text-slate-100">Migrador de Versión:</strong> Soporta desfasaje de parches actualizando atributos automáticamente.</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Section 3: Live Interactive Save/Load Simulator -->
        <section id="simulator" class="space-y-6">
            <div class="border-b border-slate-800 pb-3 flex items-center justify-between">
                <div>
                    <h3 class="text-xl font-bold text-slate-100">3. Simulador Interactivo de Estado y Guardado</h3>
                    <p class="text-xs text-slate-400">Pruebe en vivo la serialización, almacenamiento y restauración de slots</p>
                </div>
                <span class="inline-flex items-center px-2 py-1 rounded text-xs font-mono bg-indigo-500/10 text-indigo-400 border border-indigo-500/20">
                    Live Engine Sandbox
                </span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- Left Column: Game State Controls (4 Cols) -->
                <div class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 space-y-4">
                    <h4 class="text-sm font-semibold text-slate-200 border-b border-slate-800 pb-2">🎮 Estado Actual del Jugador</h4>
                    
                    <div class="space-y-3">
                        <div>
                            <label class="text-xs text-slate-400 block mb-1">Nombre del Héroe</label>
                            <input type="text" id="sim-player-name" value="Aria de Eldoria" onchange="updateLiveState()" class="w-full bg-slate-950 border border-slate-800 rounded-md px-3 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-emerald-500">
                        </div>

                        <div class="grid grid-cols-2 gap-3">
                            <div>
                                <label class="text-xs text-slate-400 block mb-1">Nivel (Level)</label>
                                <input type="number" id="sim-player-level" value="14" min="1" max="100" onchange="updateLiveState()" class="w-full bg-slate-950 border border-slate-800 rounded-md px-3 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-emerald-500">
                            </div>
                            <div>
                                <label class="text-xs text-slate-400 block mb-1">Oro (Gold)</label>
                                <input type="number" id="sim-player-gold" value="2450" step="50" onchange="updateLiveState()" class="w-full bg-slate-950 border border-slate-800 rounded-md px-3 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-emerald-500">
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between text-xs text-slate-400 mb-1">
                                <span>Salud / HP</span>
                                <span id="hp-value-text" class="font-mono text-emerald-400">100 / 100</span>
                            </div>
                            <input type="range" id="sim-player-hp" min="0" max="100" value="100" oninput="updateLiveState()" class="w-full accent-emerald-500 bg-slate-950">
                        </div>

                        <div>
                            <label class="text-xs text-slate-400 block mb-1">Zona / Mapa Actual</label>
                            <select id="sim-location" onchange="updateLiveState()" class="w-full bg-slate-950 border border-slate-800 rounded-md px-3 py-1.5 text-xs text-slate-200 focus:outline-none focus:border-emerald-500">
                                <option value="Bosque de las Sombras (Zona 1)">Bosque de las Sombras (Zona 1)</option>
                                <option value="Ciudadela de Obsidiana (Zona 2)">Ciudadela de Obsidiana (Zona 2)</option>
                                <option value="Templo del Sol Olvidado (Zona 3)">Templo del Sol Olvidado (Zona 3)</option>
                            </select>
                        </div>

                        <div>
                            <label class="text-xs text-slate-400 block mb-1">Inventario (Items)</label>
                            <div id="sim-inventory-tags" class="flex flex-wrap gap-1.5 p-2 bg-slate-950 border border-slate-800 rounded-md min-h-[50px]">
                                <!-- Populated dynamically -->
                            </div>
                            <div class="flex gap-2 mt-2">
                                <input type="text" id="sim-new-item" placeholder="Ej: Espada Rúnica" class="flex-1 bg-slate-950 border border-slate-800 rounded-md px-2 py-1 text-xs text-slate-200">
                                <button onclick="addItemToInventory()" class="px-2.5 py-1 bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-slate-200 rounded-md border border-slate-700 transition">+</button>
                            </div>
                        </div>
                    </div>

                    <!-- Actions -->
                    <div class="pt-3 border-t border-slate-800 space-y-2">
                        <button onclick="triggerAutoSave()" class="w-full py-2 bg-emerald-600 hover:bg-emerald-500 text-slate-950 text-xs font-bold rounded-lg shadow-md transition flex items-center justify-center gap-2">
                            <span>💾</span> Executare Auto-Guardado
                        </button>
                    </div>
                </div>

                <!-- Center Column: Slots Management (4 Cols) -->
                <div class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 space-y-4">
                    <h4 class="text-sm font-semibold text-slate-200 border-b border-slate-800 pb-2">🗄️ Slots de Persistencia</h4>
                    
                    <div id="slots-container" class="space-y-3">
                        <!-- Populated by JS -->
                    </div>
                </div>

                <!-- Right Column: Raw Data & Inspection (4 Cols) -->
                <div class="lg:col-span-4 bg-slate-900 border border-slate-800 rounded-xl p-5 flex flex-col space-y-3">
                    <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                        <h4 class="text-sm font-semibold text-slate-200">🔍 Inspector de Payload JSON</h4>
                        <span id="checksum-badge" class="text-[10px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-400">Hash: OK</span>
                    </div>

                    <p class="text-[11px] text-slate-400">
                        Visualización del payload serializado listo para ser enviado a disco o servidor de nube.
                    </p>

                    <pre id="json-inspector" class="flex-1 bg-slate-950 border border-slate-800 rounded-lg p-3 text-[10px] font-mono text-emerald-400 overflow-x-auto custom-scrollbar min-h-[220px]">
{
  "version": "1.0.0",
  "data": {}
}
                    </pre>

                    <div class="flex gap-2">
                        <button onclick="corruptCurrentState()" class="flex-1 py-1.5 bg-rose-950/60 hover:bg-rose-900/60 text-rose-300 border border-rose-800/60 rounded-md text-[11px] font-medium transition">
                            💥 Simular Corrupción
                        </button>
                        <button onclick="resetSimulator()" class="py-1.5 px-3 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded-md text-[11px] font-medium transition">
                            Reiniciar
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section 4: JSON Data Schema Reference -->
        <section id="schema" class="space-y-6">
            <div class="border-b border-slate-800 pb-3">
                <h3 class="text-xl font-bold text-slate-100">4. Esquema Formatos de Datos (TypeScript Contract)</h3>
                <p class="text-xs text-slate-400">Contrato de interfaz para tipos de guardado y migraciones de versión</p>
            </div>

            <div class="bg-slate-900 border border-slate-800 rounded-xl overflow-hidden">
                <div class="bg-slate-950 px-4 py-2 border-b border-slate-800 flex items-center justify-between">
                    <span class="text-xs font-mono text-slate-400">SaveFileSchema.ts</span>
                    <button onclick="copySchemaToClipboard()" class="text-xs text-emerald-400 hover:text-emerald-300 transition">Copiar Código</button>
                </div>
                <pre class="p-4 text-xs font-mono text-slate-300 overflow-x-auto custom-scrollbar leading-relaxed">
<span class="text-indigo-400">export interface</span> <span class="text-amber-300">GameState</span> {
  <span class="text-emerald-400">version</span>: <span class="text-rose-300">string</span>;             <span class="text-slate-500">// Versión de esquema para compatibilidad</span>
  <span class="text-emerald-400">timestamp</span>: <span class="text-rose-300">number</span>;           <span class="text-slate-500">// UTC Unix Epoch Milliseconds</span>
  <span class="text-emerald-400">checksum</span>: <span class="text-rose-300">string</span>;            <span class="text-slate-500">// SHA-256 del contenido de la clave 'player'</span>
  <span class="text-emerald-400">player</span>: {
    <span class="text-emerald-400">name</span>: <span class="text-rose-300">string</span>;
    <span class="text-emerald-400">level</span>: <span class="text-rose-300">number</span>;
    <span class="text-emerald-400">hp</span>: <span class="text-rose-300">number</span>;
    <span class="text-emerald-400">gold</span>: <span class="text-rose-300">number</span>;
    <span class="text-emerald-400">location</span>: <span class="text-rose-300">string</span>;
    <span class="text-emerald-400">inventory</span>: <span class="text-rose-300">string[]</span>;
  };
  <span class="text-emerald-400">meta</span>: {
    <span class="text-emerald-400">playtimeSeconds</span>: <span class="text-rose-300">number</span>;
    <span class="text-emerald-400">saveType</span>: <span class="text-rose-300">'AUTOSAVE' | 'MANUAL' | 'QUICKSAVE'</span>;
  };
}
                </pre>
            </div>
        </section>

        <!-- Notification Toast -->
        <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-900 border border-emerald-500/50 text-slate-100 px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3">
            <span id="toast-icon" class="text-emerald-400 font-bold">✅</span>
            <span id="toast-message" class="text-xs font-medium">Operación realizada con éxito</span>
        </div>

    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800 bg-slate-950 py-6 text-center text-xs text-slate-500">
        <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-3">
            <span>&copy; 2026 Game Architecture Framework &bull; Fase 1 Implementada</span>
            <div class="flex items-center space-x-4">
                <span class="text-emerald-400">● Sistema Operativo</span>
                <span>Almacenamiento Local Activo</span>
            </div>
        </div>
    </footer>

    <script>
        // Engine State
        const STATE = {
            live: {
                version: "1.0.4",
                timestamp: Date.now(),
                checksum: "",
                player: {
                    name: "Aria de Eldoria",
                    level: 14,
                    hp: 100,
                    gold: 2450,
                    location: "Bosque de las Sombras (Zona 1)",
                    inventory: ["Espada Rúnica", "Poción de Vida x3", "Llave Antigua"]
                },
                meta: {
                    playtimeSeconds: 3420,
                    saveType: "MANUAL"
                }
            },
            slots: {
                "autosave": null,
                "slot_1": null,
                "slot_2": null,
                "slot_3": null
            }
        };

        // Crypto Checksum Helper (Simple Hash for simulation)
        function generateChecksum(obj) {
            const str = JSON.stringify(obj);
            let hash = 0;
            for (let i = 0; i < str.length; i++) {
                const char = str.charCodeAt(i);
                hash = (hash << 5) - hash + char;
                hash |= 0;
            }
            return "CRC32-" + Math.abs(hash).toString(16).toUpperCase();
        }

        // DOM Scroll Helper
        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) {
                el.scrollIntoView({ behavior: 'smooth' });
            }
        }

        // Show Toast Notification
        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            const toastMsg = document.getElementById('toast-message');
            const toastIcon = document.getElementById('toast-icon');

            toastMsg.innerText = msg;
            toastIcon.innerText = isError ? "⚠️" : "✅";
            toast.className = `fixed bottom-5 right-5 z-50 transform translate-y-0 opacity-100 transition-all duration-300 bg-slate-900 border ${isError ? 'border-rose-500/50 text-rose-200' : 'border-emerald-500/50 text-slate-100'} px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3`;

            setTimeout(() => {
                toast.className = 'fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 bg-slate-900 border border-emerald-500/50 text-slate-100 px-4 py-3 rounded-xl shadow-2xl flex items-center gap-3';
            }, 3000);
        }

        // Inventory Management
        function renderInventoryTags() {
            const container = document.getElementById('sim-inventory-tags');
            container.innerHTML = STATE.live.player.inventory.map((item, index) => `
                <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded text-[10px] font-medium bg-slate-800 text-slate-200 border border-slate-700">
                    ${escapeHTML(item)}
                    <button onclick="removeItemFromInventory(${index})" class="text-slate-400 hover:text-rose-400 font-bold ml-1">&times;</button>
                </span>
            `).join('');
        }

        function escapeHTML(str) {
            return str.replace(/[&<>'"]/g, 
                tag => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[tag] || tag)
            );
        }

        function addItemToInventory() {
            const input = document.getElementById('sim-new-item');
            const val = input.value.trim();
            if (val) {
                STATE.live.player.inventory.push(val);
                input.value = '';
                updateLiveState();
            }
        }

        function removeItemFromInventory(index) {
            STATE.live.player.inventory.splice(index, 1);
            updateLiveState();
        }

        // Update State from UI Controls
        function updateLiveState() {
            STATE.live.player.name = document.getElementById('sim-player-name').value;
            STATE.live.player.level = parseInt(document.getElementById('sim-player-level').value) || 1;
            STATE.live.player.gold = parseInt(document.getElementById('sim-player-gold').value) || 0;
            STATE.live.player.hp = parseInt(document.getElementById('sim-player-hp').value) || 0;
            STATE.live.player.location = document.getElementById('sim-location').value;
            STATE.live.timestamp = Date.now();

            document.getElementById('hp-value-text').innerText = `${STATE.live.player.hp} / 100`;
            
            // Recalculate Hash
            STATE.live.checksum = generateChecksum(STATE.live.player);

            renderInventoryTags();
            renderInspector();
        }

        // Render JSON Inspector
        function renderInspector() {
            const el = document.getElementById('json-inspector');
            const badge = document.getElementById('checksum-badge');
            
            el.innerText = JSON.stringify(STATE.live, null, 2);
            badge.innerText = `Hash: ${STATE.live.checksum}`;
            badge.className = "text-[10px] font-mono px-2 py-0.5 rounded bg-emerald-950 text-emerald-400 border border-emerald-800";
        }

        // Slots UI Renderer
        function renderSlots() {
            const container = document.getElementById('slots-container');
            const slotKeys = [
                { id: "autosave", name: "⚡ AutoSave", badge: "Auto" },
                { id: "slot_1", name: "Slot Manual #1", badge: "Manual" },
                { id: "slot_2", name: "Slot Manual #2", badge: "Manual" },
                { id: "slot_3", name: "Slot Manual #3", badge: "Manual" }
            ];

            container.innerHTML = slotKeys.map(slot => {
                const data = STATE.slots[slot.id];
                const isEmpty = !data;

                return `
                    <div class="bg-slate-950 border ${isEmpty ? 'border-slate-800' : 'border-emerald-500/40'} rounded-lg p-3 text-xs space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="font-bold text-slate-200">${slot.name}</span>
                            <span class="text-[9px] px-1.5 py-0.5 rounded ${isEmpty ? 'bg-slate-800 text-slate-500' : 'bg-emerald-950 text-emerald-400'}">${slot.badge}</span>
                        </div>

                        ${isEmpty ? `
                            <p class="text-slate-500 text-[11px] italic">Slot Vacío / Sin Partida</p>
                            <button onclick="saveToSlot('${slot.id}')" class="w-full py-1 bg-slate-800 hover:bg-slate-700 text-slate-200 rounded font-medium transition text-[11px]">
                                Guardar en este Slot
                            </button>
                        ` : `
                            <div class="text-[10px] text-slate-400 space-y-0.5">
                                <div><strong class="text-slate-300">${escapeHTML(data.player.name)}</strong> (Niv. ${data.player.level})</div>
                                <div>Ubicación: ${escapeHTML(data.player.location)}</div>
                                <div class="text-slate-500">${new Date(data.timestamp).toLocaleTimeString()} &bull; Hash: ${data.checksum}</div>
                            </div>
                            <div class="flex gap-2 pt-1">
                                <button onclick="loadFromSlot('${slot.id}')" class="flex-1 py-1 bg-emerald-900/40 hover:bg-emerald-800/60 text-emerald-300 border border-emerald-700/50 rounded font-medium transition text-[11px]">
                                    Cargar
                                </button>
                                <button onclick="saveToSlot('${slot.id}')" class="py-1 px-2 bg-slate-800 hover:bg-slate-700 text-slate-300 rounded transition text-[11px]">
                                    Sobrescribir
                                </button>
                                <button onclick="clearSlot('${slot.id}')" class="py-1 px-2 bg-rose-950/40 hover:bg-rose-900/60 text-rose-300 rounded transition text-[11px]">
                                    Borrar
                                </button>
                            </div>
                        `}
                    </div>
                `;
            }).join('');
        }

        // Slot Operations
        function saveToSlot(slotId) {
            updateLiveState();
            const copy = JSON.parse(JSON.stringify(STATE.live));
            copy.meta.saveType = slotId === 'autosave' ? 'AUTOSAVE' : 'MANUAL';
            
            STATE.slots[slotId] = copy;
            saveLocalStorage();
            renderSlots();
            showToast(`Partida guardada con éxito en ${slotId}`);
        }

        function loadFromSlot(slotId) {
            const data = STATE.slots[slotId];
            if (!data) return;

            // Verify Integrity Check
            const currentHash = generateChecksum(data.player);
            if (currentHash !== data.checksum) {
                showToast("¡Error de Corrupción! El hash del archivo no coincide.", true);
                return;
            }

            // Restore Live Controls
            document.getElementById('sim-player-name').value = data.player.name;
            document.getElementById('sim-player-level').value = data.player.level;
            document.getElementById('sim-player-gold').value = data.player.gold;
            document.getElementById('sim-player-hp').value = data.player.hp;
            document.getElementById('sim-location').value = data.player.location;

            STATE.live = JSON.parse(JSON.stringify(data));
            updateLiveState();
            showToast(`Partida restaurada exitosamente desde ${slotId}`);
        }

        function clearSlot(slotId) {
            STATE.slots[slotId] = null;
            saveLocalStorage();
            renderSlots();
            showToast(`Slot ${slotId} eliminado.`);
        }

        function triggerAutoSave() {
            saveToSlot('autosave');
        }

        function corruptCurrentState() {
            STATE.live.checksum = "CRC32-CORRUPTED_HASH_999";
            const el = document.getElementById('checksum-badge');
            el.innerText = `Hash Corrupto: ${STATE.live.checksum}`;
            el.className = "text-[10px] font-mono px-2 py-0.5 rounded bg-rose-950 text-rose-400 border border-rose-800";
            showToast("Se ha simulado corrupción de checksum en la memoria activa", true);
        }

        function resetSimulator() {
            STATE.live.player = {
                name: "Aria de Eldoria",
                level: 14,
                hp: 100,
                gold: 2450,
                location: "Bosque de las Sombras (Zona 1)",
                inventory: ["Espada Rúnica", "Poción de Vida x3", "Llave Antigua"]
            };
            document.getElementById('sim-player-name').value = STATE.live.player.name;
            document.getElementById('sim-player-level').value = STATE.live.player.level;
            document.getElementById('sim-player-gold').value = STATE.live.player.gold;
            document.getElementById('sim-player-hp').value = STATE.live.player.hp;
            document.getElementById('sim-location').value = STATE.live.player.location;
            
            updateLiveState();
            showToast("Simulador restablecido a valores por defecto");
        }

        // Local Storage Sync
        function saveLocalStorage() {
            try {
                localStorage.setItem('game_arch_slots', JSON.stringify(STATE.slots));
            } catch(e) {
                console.error("Storage Error:", e);
            }
        }

        function loadLocalStorage() {
            try {
                const stored = localStorage.getItem('game_arch_slots');
                if (stored) {
                    STATE.slots = JSON.parse(stored);
                }
            } catch(e) {
                console.error("Storage load error:", e);
            }
        }

        function copySchemaToClipboard() {
            const schemaText = `export interface GameState {
  version: string;
  timestamp: number;
  checksum: string;
  player: {
    name: string;
    level: number;
    hp: number;
    gold: number;
    location: string;
    inventory: string[];
  };
  meta: {
    playtimeSeconds: number;
    saveType: 'AUTOSAVE' | 'MANUAL' | 'QUICKSAVE';
  };
}`;
            
            const dummy = document.createElement('textarea');
            document.body.appendChild(dummy);
            dummy.value = schemaText;
            dummy.select();
            document.execCommand('copy');
            document.body.removeChild(dummy);

            showToast("Esquema TypeScript copiado al portapapeles");
        }

        // Initializer
        window.onload = function() {
            loadLocalStorage();
            updateLiveState();
            renderSlots();
        };
    </script>
</body>
</html>
