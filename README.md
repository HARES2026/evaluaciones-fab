[CONCEPTO HORIZONTAL EDRON PRIMARIO.html](https://github.com/user-attachments/files/28325518/CONCEPTO.HORIZONTAL.EDRON.PRIMARIO.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>FAB - GAE "21" | Evaluación Curso Primario - ANEXO FOXTROT</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #1e3c2c 0%, #2a4a35 100%); min-height: 100vh; padding: 20px; position: relative; }
        body::before { content: "SISTEMA HARES"; position: fixed; bottom: 20px; right: 20px; font-size: 0.8rem; color: rgba(255,255,255,0.15); font-weight: bold; letter-spacing: 2px; z-index: 999; pointer-events: none; }
        body::after { content: "✈️"; position: fixed; bottom: 50px; right: 20px; font-size: 2rem; color: rgba(255,255,255,0.08); z-index: 999; pointer-events: none; }
        .container { max-width: 1400px; margin: 0 auto; }
        
        /* Login */
        .login-overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.95); z-index: 2000; display: flex; align-items: center; justify-content: center; }
        .login-card { background: white; padding: 40px; border-radius: 20px; width: 90%; max-width: 500px; text-align: center; }
        .login-card h2 { color: #1e3c2c; margin-bottom: 5px; }
        .login-card .fab-logo { font-size: 0.8rem; color: #8b0000; margin-bottom: 25px; letter-spacing: 2px; }
        .login-opcion { border: 1px solid #ddd; border-radius: 12px; padding: 20px; margin: 15px 0; text-align: left; }
        .login-opcion h3 { color: #1e3c2c; margin-bottom: 15px; border-left: 4px solid #d4a000; padding-left: 10px; }
        .login-opcion input, .login-opcion select { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ccc; border-radius: 8px; font-size: 1rem; }
        .login-opcion button { width: 100%; padding: 12px; background: #1e3c2c; color: white; border: none; border-radius: 8px; font-size: 1rem; cursor: pointer; margin-top: 10px; }
        .login-opcion button:hover { background: #0a2f1f; }
        .error-msg { color: #8b0000; font-size: 0.8rem; margin-top: 5px; }
        
        /* Header */
        .header-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; flex-wrap: wrap; gap: 15px; background: rgba(255,255,255,0.1); padding: 12px 20px; border-radius: 12px; }
        .user-info { background: white; padding: 8px 18px; border-radius: 20px; font-weight: bold; color: #1e3c2c; }
        .btn { padding: 8px 20px; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; transition: 0.2s; }
        .btn-primary { background: #1e3c2c; color: white; }
        .btn-primary:hover { background: #0a2f1f; }
        .btn-danger { background: #8b0000; color: white; }
        .btn-danger:hover { background: #6b0000; }
        .btn-secondary { background: #8b0000; color: white; }
        .btn-print { background: #d4a000; color: #1e3c2c; }
        .btn-excel { background: #1a5a8a; color: white; }
        .btn-word { background: #1a5a8a; color: white; }
        .btn-edit { background: #2a6b2a; color: white; }
        .btn-edit:hover { background: #1e5a1e; }
        .btn-sync { background: #d4a000; color: #1e3c2c; }
        
        /* Pestañas Evaluador */
        .tabs { display: flex; gap: 5px; margin-bottom: 20px; flex-wrap: wrap; }
        .tab-btn { background: #2a5a3a; color: #ffd700; border: none; padding: 12px 30px; font-size: 1rem; font-weight: bold; cursor: pointer; border-radius: 12px 12px 0 0; transition: all 0.3s; }
        .tab-btn.active { background: #ffd700; color: #1e3c2c; }
        
        /* Tarjetas evaluación */
        .evaluation-card { background: white; border-radius: 0 16px 16px 16px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); overflow: hidden; margin-bottom: 30px; display: none; }
        .evaluation-card.active { display: block; }
        .confidential-header { background: #8b0000; color: #ffd700; text-align: center; padding: 12px; font-weight: bold; letter-spacing: 2px; }
        .institutional-header { background: linear-gradient(135deg, #0a2f1f 0%, #1a4a2a 100%); color: #ffd700; text-align: center; padding: 20px; }
        .institutional-header h1 { font-size: 1.6rem; }
        .institutional-header h2 { font-size: 1.2rem; font-weight: normal; }
        .institutional-header h3 { font-size: 1rem; margin-top: 8px; border-top: 1px solid #ffd700; display: inline-block; padding-top: 6px; }
        .form-section { padding: 20px; }
        
        /* ECHO */
        .echo-section { background: #f0f4f0; padding: 20px; border-radius: 12px; margin-bottom: 25px; }
        .echo-title { font-size: 1.2rem; font-weight: bold; color: #1e3c2c; border-left: 4px solid #8b0000; padding-left: 12px; margin-bottom: 15px; }
        .echo-question { display: flex; flex-wrap: wrap; align-items: center; gap: 15px; padding: 12px; background: white; border-bottom: 1px solid #ddd; }
        .echo-question:hover { background: #fff8e7; }
        .echo-num { background: #1e3c2c; color: white; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; border-radius: 50%; font-size: 0.85rem; font-weight: bold; flex-shrink: 0; }
        .echo-text { flex: 1; font-size: 0.85rem; line-height: 1.3; }
        .echo-options { display: flex; gap: 20px; flex-shrink: 0; }
        .echo-options label { display: flex; align-items: center; gap: 5px; cursor: pointer; }
        
        /* FOXTROT - CON DEFINICIONES COMPLETAS */
        .foxtrot-container { margin: 20px 0; }
        .atributo-block { margin-bottom: 30px; border: 1px solid #1e3c2c; border-radius: 8px; overflow: hidden; background: white; }
        .atributo-header { background: #1e3c2c; color: white; padding: 12px 15px; font-weight: bold; font-size: 1.1rem; }
        .atributo-definicion { background: #faf0d7; padding: 12px 15px; font-size: 0.8rem; color: #3a2a0a; border-bottom: 1px solid #ddd; line-height: 1.4; }
        .rasgo-card { border-bottom: 1px solid #ddd; padding: 15px; }
        .rasgo-card:last-child { border-bottom: none; }
        .rasgo-header { background: #e0e8e0; margin: -15px -15px 10px -15px; padding: 10px 15px; font-weight: bold; font-size: 0.95rem; color: #1e3c2c; }
        .rasgo-definicion { font-size: 0.75rem; color: #333; margin-bottom: 15px; line-height: 1.4; background: #f5f5f0; padding: 10px; border-radius: 6px; }
        .escala-grid { display: flex; flex-wrap: wrap; gap: 0; margin-top: 10px; }
        .escala-item { flex: 1; min-width: 160px; padding: 10px; background: #f9f9f9; border-right: 1px solid #ddd; border-bottom: 1px solid #ddd; }
        .escala-item:last-child { border-right: none; }
        .escala-grado { font-weight: bold; text-align: center; font-size: 1rem; color: #1e3c2c; margin-bottom: 8px; }
        .escala-texto { font-size: 0.68rem; line-height: 1.3; margin-bottom: 10px; min-height: 60px; }
        .radio-opcion { text-align: center; padding-top: 5px; }
        .radio-opcion input { transform: scale(1.2); cursor: pointer; }
        
        .comment-section textarea { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 10px; resize: vertical; font-family: inherit; margin-top: 10px; }
        .buttons-bar { display: flex; gap: 15px; justify-content: flex-end; margin-top: 20px; flex-wrap: wrap; }
        
        /* Admin */
        .admin-panel { background: white; border-radius: 16px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); overflow: hidden; }
        .admin-header { background: linear-gradient(135deg, #0a2f1f 0%, #1a4a2a 100%); color: #ffd700; padding: 20px; text-align: center; }
        .admin-content { padding: 25px; }
        .admin-table { width: 100%; border-collapse: collapse; font-size: 0.75rem; }
        .admin-table th, .admin-table td { border: 1px solid #ccc; padding: 10px; text-align: left; vertical-align: top; }
        .admin-table th { background: #1e3c2c; color: white; }
   .rangos-table {
    width: 100%;
    border-collapse: collapse;
    margin: 20px 0;
    font-size: 0.9rem;
}
.rangos-table th, .rangos-table td {
    border: 1px solid #1e3c2c;
    padding: 10px;
    text-align: center;
    vertical-align: middle;
}
.rangos-table th {
    background: #1e3c2c;
    color: #ffd700;
    font-weight: bold;
}
/* Colores de fondo para cada celda de número */
.rangos-table td:nth-child(1) { background: #8b0000; color: white; }  /* Deficiente */
.rangos-table td:nth-child(2) { background: #e67e22; color: white; }  /* Debajo de lo Normal */
.rangos-table td:nth-child(3) { background: #27ae60; color: white; }  /* Normal */
.rangos-table td:nth-child(4) { background: #2980b9; color: white; }  /* Bueno */
.rangos-table td:nth-child(5) { background: #f1c40f; color: white; } /* Excelente */
        .btn-group { display: flex; gap: 10px; margin-bottom: 20px; flex-wrap: wrap; justify-content: flex-end; }
        .delete-btn { background: #8b0000; color: white; border: none; padding: 4px 8px; border-radius: 4px; cursor: pointer; font-size: 0.7rem; }
        
        /* Delta Table */
        .delta-container {
            border: 2px solid #1e3c2c;
            border-radius: 12px;
            overflow-x: auto;
            margin: 20px 0;
            background: white;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        .delta-title {
            background: #1e3c2c;
            color: #ffd700;
            padding: 12px;
            text-align: center;
            font-weight: bold;
            font-size: 1.1rem;
        }
        .delta-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.7rem;
        }
        .delta-table th, .delta-table td {
            border: 1px solid #333;
            padding: 8px;
            text-align: center;
            vertical-align: middle;
        }
        .delta-table th { background: #e8f0e8; font-weight: bold; }
        .grado-col { min-width: 50px; }
        .peso-col, .promedio-col { min-width: 70px; }
        
        .echo-consolidado-container {
            margin: 20px 0;
            padding: 15px;
            background: #f0f4f0;
            border-radius: 12px;
            border: 1px solid #1e3c2c;
        }
        .echo-consolidado-item {
            display: flex; flex-wrap: wrap; align-items: center; gap: 15px; padding: 10px;
            border-bottom: 1px solid #ddd; background: white; margin-bottom: 4px; border-radius: 6px;
        }
        .respuesta-badge { display: inline-block; padding: 4px 12px; border-radius: 20px; font-weight: bold; }
        .badge-si { background: #2a6b2a; color: white; }
        .badge-no { background: #8b0000; color: white; }
        .badge-nob { background: #cc7000; color: white; }
        
        .comentarios-container { margin: 20px 0; padding: 15px; background: #f5f5f0; border-radius: 12px; border: 1px solid #1e3c2c; }
        .comentario-item { padding: 8px; border-bottom: 1px solid #ddd; }
        
        .sub-tabs { display: flex; gap: 5px; margin: 15px 0; flex-wrap: wrap; }
        .sub-tab-btn { background: #2a5a3a; color: #ffd700; border: none; padding: 8px 20px; font-size: 0.9rem; font-weight: bold; cursor: pointer; border-radius: 8px 8px 0 0; }
        .sub-tab-btn.active { background: #ffd700; color: #1e3c2c; }
        .sub-content { display: none; }
        .sub-content.active { display: block; }
        
        /* ECHO Individual - formato corregido */
        .echo-individual-card {
            margin: 20px 0;
            padding: 15px;
            background: #f9f9f9;
            border-radius: 12px;
            border: 1px solid #1e3c2c;
        }
        .echo-individual-card h4 {
            color: #1e3c2c;
            margin-bottom: 10px;
            background: #e8f0e8;
            padding: 10px;
            border-radius: 6px;
        }
        .echo-individual-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.7rem;
        }
        .echo-individual-table th, .echo-individual-table td {
            border: 1px solid #333;
            padding: 8px;
            text-align: left;
            vertical-align: top;
        }
        .echo-individual-table th {
            background: #1e3c2c;
            color: white;
        }
        
        .sync-panel { background: #f0f4f0; padding: 10px 15px; border-radius: 8px; margin-bottom: 15px; display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
        
        @media (max-width: 768px) { .escala-grid { flex-direction: column; } .admin-table { font-size: 0.6rem; } .delta-table { font-size: 0.6rem; } }
        @media print { body { background: white; } .header-bar, .tabs, .btn, .btn-group, .delete-btn, .btn-edit, .modal-edit, .sub-tabs, .sync-panel { display: none; } }
    </style>
</head>
<body>
    <!-- LOGIN -->
    <div id="loginOverlay" class="login-overlay">
        <div class="login-card">
            <h2>✈️ FUERZA AÉREA BOLIVIANA ✈️</h2>
            <div class="fab-logo">GRUPO AÉREO DE ENTRENAMIENTO "21"</div>
            <div class="login-opcion">
                <h3>📝 EVALUADOR</h3>
                <select id="selectEvaluador"><option value="">-- SELECCIONE EVALUADOR --</option></select>
                <button onclick="ingresarComoEvaluador()">Ingresar como Evaluador</button>
                <div id="errorEvaluador" class="error-msg"></div>
            </div>
            <div class="login-opcion">
                <h3>✈️ ADMINISTRADOR ✈️</h3>
                <input type="password" id="passAdmin" placeholder="Contraseña">
                <button onclick="ingresarComoAdmin()">Ingresar como Administrador</button>
                <div id="errorAdmin" class="error-msg"></div>
            </div>
        </div>
    </div>

    <!-- ADMINISTRADOR -->
    <div id="adminContent" style="display: none;">
        <div class="container">
            <div class="header-bar">
                <div class="user-info">✈️ Administrador - HARES</div>
                <div><button class="btn btn-print" onclick="imprimirPanelAdmin()">🖨️ Imprimir</button><button class="btn btn-primary" onclick="exportarExcelGeneral()">📊 Exportar Excel</button><button class="btn btn-word" onclick="exportarWord()">📄 Exportar Word</button><button class="btn btn-danger" onclick="eliminarTodasEvaluaciones()">🗑️ Eliminar Todas</button><button class="btn btn-secondary" onclick="logout()">🚪 Salir</button></div>
            </div>
            <div class="sync-panel">
                <button class="btn btn-sync" onclick="exportarDatos()">📤 Exportar Datos (Backup)</button>
                <button class="btn btn-primary" onclick="importarDatos()">📥 Importar Datos (Restaurar)</button>
                <span>💡 Usa estos botones para transferir datos entre dispositivos</span>
            </div>
            <div class="admin-panel">
                <div class="admin-header"><h1>✈️ FUERZA AÉREA BOLIVIANA ✈️</h1><h2>GRUPO AÉREO DE ENTRENAMIENTO "21"</h2><h3>NOTAS FINALES - CURSO PRIMARIO (ANEXO BRAVO)</h3></div>
                <div class="admin-content"><div id="adminPanelContainer"></div></div>
            </div>
        </div>
    </div>

    <!-- MODAL DE EDICIÓN -->
    <div id="modalEdit" class="modal-edit">
        <div class="modal-edit-content">
            <div class="modal-edit-header"><h2>✏️ EDITAR EVALUACIÓN</h2><button class="btn btn-secondary" onclick="cerrarModalEdit()">Cerrar</button></div>
            <div id="modalEditBody"></div>
            <div style="display: flex; justify-content: flex-end; gap: 15px; margin-top: 20px;">
                <button class="btn btn-secondary" onclick="cerrarModalEdit()">Cancelar</button>
                <button class="btn btn-save" onclick="guardarEdicion()">💾 Guardar Cambios</button>
            </div>
        </div>
    </div>

    <!-- EVALUADOR -->
    <div id="evaluadorContent" style="display: none;">
        <div class="container">
            <div class="header-bar">
                <div class="user-info" id="userInfoDisplay"></div>
                <div><button class="btn btn-print" onclick="imprimirEvaluaciones()">🖨️ Imprimir</button><button class="btn btn-secondary" onclick="logout()">🚪 Salir</button></div>
            </div>
            <div class="tabs">
                <button class="tab-btn active" onclick="mostrarEvaluacion(1)">📋 EVALUACIÓN 1</button>
                <button class="tab-btn" onclick="mostrarEvaluacion(2)">📋 EVALUACIÓN 2</button>
                <button class="tab-btn" onclick="mostrarEvaluacion(3)">📋 EVALUACIÓN 3</button>
            </div>
            <div id="evaluacionesContainer"></div>
            <div style="text-align: center; margin: 20px 0;"><button class="btn btn-primary" onclick="guardarTresEvaluaciones()">💾 GUARDAR Y FINALIZAR (3 EVALUACIONES)</button></div>
        </div>
    </div>

    <script>
        // LISTA DE EVALUADOS
        const LISTA_EVALUADOS = [
            "SBTTE. A. AV. DIEGO YAMIL MONTES PARRADO", "SBTTE. A. AV. JULIO CESAR LACA MURRILLO",
            "SBTTE. A. AV. ADHEMAR ALVAREZ ZELAYA", "SBTTE. A. AV. DIEGO CHARLTON GUARAYO MOLINA",
            "SBTTE. A. AV. ISAAC CHOQUE MENDEZ", "SBTTE. A. AV. ALEX ORLANDO PEREZ CHOQUE",
            "SBTTE. A. AV. ISRAEL ABRAHAN ALARCON VARGAS", "SBTTE. A. AV. HELEN SHIRLEY MONTAÑO CASTELLON",
            "SBTTE. A. AV. RODRIGO JHAMIL SANTOS BOTELLO", "SBTTE. A. AV. ELIÁN FERNANDO JAQUE GRASS",
            "SBTTE. A. AV. BRIAN FELIX NINA CHAMBI", "SBTTE. A. AV. MARIO FERNANDO ALBERTO ALEGRIA",
            "SBTTE. A. AV. ALBERT MONTAÑO GUILARTE", "SBTTE. A. AV. LUIS DIEGO CONDORI GUTIERRES",
            "SBTTE. A. AV. JHON MAYOL QUIROGA CHINCHE", "SBTTE. A. AV. ARIEL SEGURA HUANCA",
            "SBTTE. A. AV. RICHARD ESPINOZA ROJAS", "SBTTE. A. AV. LISBET ALEJANDRA LIZARAZU VASQUEZ",
            "SBTTE. A. AV. JHON ARTURO CHACON TICONA", "SBTTE. A. AV. ANGI MELANI PATTY ROMERO",
            "SBTTE. A. AV. BETO DARIO PACO AVILA", "SBTTE. A. AV. ROGER RODRIGO SORIA ESCOBAR",
            "SBTTE. A. AV. JACQUELINE ADRIANA ROJAS FLORES", "SBTTE. A. AV. MARIO VALENCIA RAMIREZ",
            "SBTTE. A. AV. FRANKLIN JHAMYL CUEVAS ESPADA", "SBTTE. A. AV. IVELY UGARTE TEJERINA"
        ];

        const LISTA_EVALUADORES = [...LISTA_EVALUADOS];
        const selectEval = document.getElementById("selectEvaluador");
        LISTA_EVALUADORES.forEach(evaluador => { let opt = document.createElement("option"); opt.value = evaluador; opt.textContent = evaluador; selectEval.appendChild(opt); });

        // PREGUNTAS ECHO
        const PREGUNTAS_ECHO = [
            "¿El evaluado muestra algún comportamiento diferente cuando no es observado por oficiales instructores?",
            "¿El evaluado tiende a excederse en el consumo de bebidas alcohólicas en eventos programados dentro la unidad, o incluso fuera de la unidad, discotecas, bares, etc.?",
            "¿El evaluado tiene interés por actividades extracurriculares como clubes deportivos, intelectuales, tecnológicos, trabajando desinteresadamente en beneficio de la Unidad?",
            "¿Cuándo el evaluado no está siendo observado, con frecuencia habla mal de la Unidad y/o Fuerza Aérea, de sus superiores, criticando o censurando actos y órdenes emanadas de las autoridades competentes?",
            "¿El evaluado no respeta a sus compañeros, fuma en lugares cerrados (lugares no establecidos), escucha música en alto volumen, perjudicando el estudio de los demás o no respeta el silencio?",
            "¿Cuándo se le coloca en un lugar destacado, como ser al mando del curso, o como más antiguo en diversas situaciones, ¿el evaluado tiene actitudes firmes, actuando con determinación e iniciativa?",
            "¿El evaluado muestra interés por asuntos de la actualidad, manteniéndose informado a través de periódicos, libros, internet, buscando siempre elevar su nivel de cultura general?",
            "¿El evaluado acostumbra ir a lugares que no concuerdan con su condición de oficial de la Fuerza Aérea?",
            "¿Usted lo elegiría para una función de responsabilidad, que también exige iniciativa, decisión, madurez y capacidad de organización?",
            "¿El Evaluado asume fácilmente sus errores, ante cualquier situación?",
            "¿El Evaluado mantiene una correcta postura militar durante las formaciones (inmovilidad, desplazamiento con marcialidad, etc.)?",
            "¿El Evaluado demuestra un espíritu de cuerpo, estando dispuesto a ayudar a sus compañeros en cualquier situación?",
            "¿El Evaluado incumple con sus obligaciones económicas, contrayendo deudas fuera de sus posibilidades (ej: cantina, prestamos con instituciones o personales) y de esta manera comprometiendo el buen nombre de la Fuerza Aérea?",
            "¿El evaluado dice o demuestra claramente que llegó al Grupo Aéreo de Entrenamiento \"21\" buscando una profesión para luego irse de la institución?",
            "¿El Evaluado se preocupa por mantener y desarrollar su salud física, dedicándose intensamente a las actividades físicas y deportivas?"
        ];

        const RASGOS_ORDER = [
            "Conducta militar", "Presentación personal", "Camaradería",
            "Conducta moral", "Firmeza de actitudes", "Adaptabilidad",
            "Capacidad de liderazgo", "Planificación y organización", "Capacidad de comunicación", "Iniciativa"
        ];
        
        const ATRIBUTO_MAP = {
            "Conducta militar": "Espíritu militar", "Presentación personal": "Espíritu militar", "Camaradería": "Espíritu militar",
            "Conducta moral": "Carácter", "Firmeza de actitudes": "Carácter", "Adaptabilidad": "Carácter",
            "Capacidad de liderazgo": "Aptitud para el Mando", "Planificación y organización": "Aptitud para el Mando",
            "Capacidad de comunicación": "Aptitud para el Mando", "Iniciativa": "Aptitud para el Mando"
        };

        const PESOS = { "Conducta militar":4, "Presentación personal":2, "Camaradería":2, "Conducta moral":4, "Firmeza de actitudes":1, "Adaptabilidad":2, "Capacidad de liderazgo":2, "Planificación y organización":1, "Capacidad de comunicación":1, "Iniciativa":1 };
        const MAX_PUNTAJE = 100;
        function calcularPuntaje(rasgos) { let total=0; for(let [rasgo,valor] of Object.entries(rasgos)) if(valor && PESOS[rasgo]) total+=valor*PESOS[rasgo]; return total; }
        function getEvalGlobal(punt) { if(punt<=38) return "DEFICIENTE"; if(punt<=59) return "DEBAJO_LO_NORMAL"; if(punt<=79) return "NORMAL"; if(punt<=96) return "BUENO"; return "EXCELENTE"; }

        // Estado evaluador
        let evaluacionesData = [
            { id: 1, alumno: "", fecha: new Date().toISOString().slice(0,10), rasgos: {}, echo: {}, comentario: "" },
            { id: 2, alumno: "", fecha: new Date().toISOString().slice(0,10), rasgos: {}, echo: {}, comentario: "" },
            { id: 3, alumno: "", fecha: new Date().toISOString().slice(0,10), rasgos: {}, echo: {}, comentario: "" }
        ];
        let todasEvaluaciones = [];
        let evaluadorSeleccionado = "";
        let usuarioActual = { nombre: "", esAdmin: false };
        let editIndex = null;

        // FUNCIONES DE SINCRONIZACIÓN
        window.exportarDatos = function() {
            const datos = localStorage.getItem('foxtrot_evaluaciones_primario');
            if (!datos || datos === '[]') { alert("No hay datos para exportar"); return; }
            const blob = new Blob([datos], {type: "application/json"});
            const a = document.createElement("a");
            a.href = URL.createObjectURL(blob);
            a.download = `evaluaciones_backup_${new Date().toISOString().slice(0,10)}.json`;
            a.click();
            URL.revokeObjectURL(a.href);
            alert("✅ Datos exportados correctamente");
        };
        
        window.importarDatos = function() {
            const input = document.createElement('input');
            input.type = 'file';
            input.accept = '.json';
            input.onchange = (e) => {
                const file = e.target.files[0];
                const reader = new FileReader();
                reader.onload = (ev) => {
                    try {
                        const datos = JSON.parse(ev.target.result);
                        localStorage.setItem('foxtrot_evaluaciones_primario', JSON.stringify(datos));
                        alert("✅ Datos importados correctamente. Recargando página...");
                        location.reload();
                    } catch(err) { alert("❌ Error al importar: Archivo inválido"); }
                };
                reader.readAsText(file);
            };
            input.click();
        };

        function initEvaluacionData(i) {
            for(let rasgo of RASGOS_ORDER) evaluacionesData[i].rasgos[rasgo]=null;
            for(let j=1;j<=15;j++) evaluacionesData[i].echo[`p${j}`]=null;
        }

        function generarSelectEvaluados(evalId, valorActual) {
            let html=`<select id="alumno_${evalId}" style="width:100%; padding:8px; border-radius:6px; border:1px solid #ccc;" onchange="actualizarAlumno(${evalId}, this.value)"><option value="">-- SELECCIONE UN EVALUADO --</option>`;
            LISTA_EVALUADOS.forEach(a=>{html+=`<option value="${a.replace(/"/g,'&quot;')}" ${valorActual===a?'selected':''}>${a}</option>`});
            html+=`</select>`;
            return html;
        }

        // DATOS FOXTROT CON DEFINICIONES COMPLETAS
        const DATOS_FOXTROT = {
            "Espíritu militar": {
                definicion: "Conjunto de características que demuestran el grado de adaptación del individuo a la carrera militar.",
                rasgos: {
                    "Conducta militar": { definicion: "Manera de proceder y actuar, de acuerdo con los estándares ético-militares exigidos por la Institución, así como la observación y obediencia de las leyes, reglamentos, normas y disposiciones que fundamentan a la Organización Militar. Se deben considerar los siguientes parámetros: disciplina, respeto a la jerarquía (superior e inferior jerárquico), estricto cumplimiento de las leyes, reglamentos y órdenes; respeto y obediencia a los valores, ética militar, grado de entusiasmo y corrección de actitudes durante la formación, instrucción, revistas, actividad aérea, etc.", 
                        escala: {1:"Se guía, frecuentemente de modo inadecuado, por no cumplir las normas institucionales y decisiones superiores.",2:"Se guía, eventualmente de modo inadecuado, por no cumplir las normas institucionales y decisiones superiores.",3:"Cumple normalmente las normas institucionales y las decisiones superiores, actuando con lealtad y honestidad.",4:"Cumple con empeño y constancia, las normas institucionales y las decisiones superiores, actuando con lealtad y honestidad.",5:"Cumple y hace cumplir las normas institucionales, acepta conscientemente las decisiones superiores con lealtad, honestidad y valor moral. Es un ejemplo para los demás."} },
                    "Presentación personal": { definicion: "Grado de precisión en cuanto a apariencia personal (corte de pelo, barba, etc.), postura, acondicionamiento físico y uso del uniforme.", escala: {1:"Se muestra negligente en su presentación personal.",2:"Presenta algunas fallas que perjudican su presentación personal.",3:"Su presentación personal está dentro de los estándares requeridos.",4:"Se muestra cuidadoso con su presentación personal, ubicándose por encima de los estándares requeridos.",5:"Muestra cuidado con detalles de su presentación personal, sirviendo de ejemplo a los demás."} },
                    "Camaradería": { definicion: "Calidad de proceder, tratando a los camaradas del Curso de Vuelo al que pertenece con amabilidad, respeto y amistad. Espíritu de solidaridad con los superiores, compañeros y subordinados.", escala: {1:"Es difícil de tratar con él, siendo evidente el desinterés por sus camaradas del Curso de Vuelo al que pertenece. Muy egoísta, no duda en hacerles daño para poderse beneficiar.",2:"Sus actitudes muestran poco espíritu de camaradería. Coopera solo en raras ocasiones. Su círculo de amigos es reducido.",3:"Es bien aceptado por los camaradas del Curso de Vuelo al que pertenece, con los que colabora habitualmente.",4:"Muestra un fuerte espíritu de camaradería, siempre dispuesto a cooperar con sus camaradas del Curso de Vuelo al que pertenece.",5:"Se destaca por su camaradería sana y espontánea. Ayuda o colabora sin prejuicios y con devoción, sea quien sea."} }
                }
            },
            "Carácter": {
                definicion: "Conjunto de disposiciones psíquicas que condicionan el comportamiento frente a las acciones externas.",
                rasgos: {
                    "Conducta moral": { definicion: "Manera de proceder ante la sociedad, de acuerdo al carácter del individuo, observando un conjunto sistemático de leyes, normas y reglamentos. Se deben considerar parámetros como: honestidad, honradez, dignidad, lealtad, sentido de justicia e integridad.", escala: {1:"A menudo presenta una conducta inapropiada, no responde por sus acciones, utilizando la falta de verdad para esconderse o disfrutar de ventajas personales.",2:"Ocasionalmente actúa de manera inapropiada ante situaciones insólitas, especialmente cuando es parcial en un juicio u omite la veracidad de los hechos.",3:"Normalmente sigue los preceptos sociales y éticos para cumplir con sus deberes y compromisos.",4:"Presenta una conducta moral coherente, sin constancia de ofensa alguna a las buenas costumbres y principios éticos y morales.",5:"Tiene una conducta moral irreprochable en cualquier circunstancia, siendo referente entre sus camaradas del Curso de Vuelo al que pertenece."} },
                    "Firmeza de actitudes": { definicion: "Cualidad de proceder con actitudes definidas y constantes, siempre que las circunstancias lo exijan, aunque no sean favorables.", escala: {1:"Es vacilante y débil en sus actitudes. Rara vez forma una opinión.",2:"No asume actitudes definidas. No tiene opinión propia, siempre intentando seguir a la mayoría o de sus superiores.",3:"Suele asumir sus propias actitudes ante las situaciones que se presentan.",4:"Sus actitudes son firmes y consistentes.",5:"Se destaca por sus actitudes claras y firmes, mostrando gran consistencia en su procedimiento."} },
                    "Adaptabilidad": { definicion: "Capacidad de ajustar su desempeño frente a nuevas condiciones y situaciones. Deberán ser considerados los siguientes parámetros: flexibilidad; receptibilidad; autocontrol; reacción a los cambios; aceptabilidad; versatilidad y motivación.", escala: {1:"Reacciona fuertemente a los cambios en su rutina, presentando una caída notable en el rendimiento incluso con orientación para adaptarse.",2:"Reacciona a determinas modificaciones en su rutina, necesitando de constantes orientaciones para adaptarse.",3:"Ante cambios en su rutina, reacciona de modo que se adapta con necesidad de una mínima orientación.",4:"Reacciona favorablemente a los cambios en su rutina, manteniendo elevado su estándar de desempeño.",5:"Reacciona con prontitud y receptividad ante cambios significativos en su rutina, consolidando y mejorando el proceso de cambio."} }
                }
            },
            "Aptitud para el Mando": {
                definicion: "Capacidad para influir en el comportamiento humano y liderar a los hombres.",
                rasgos: {
                    "Capacidad de liderazgo": { definicion: "Capacidad para obtener la confianza, el respeto y la cooperación de los miembros de un grupo para alcanzar las metas propuestas.", escala: {1:"Inhibido y confuso, duda en cómo dirigir el grupo, no logrando movilizarlo para lograr los objetivos propuestos.",2:"Con frecuencia moviliza al grupo de manera inapropiada, dificultando el logro de los objetivos propuestos.",3:"Moviliza al grupo, obteniendo cooperación para lograr las metas propuestas.",4:"Moviliza al grupo de manera armónica, facilitando el logro de las metas propuestas.",5:"Se destaca por su capacidad para liderar grupos, distribuyendo órdenes y tareas a sus subordinados de manera coordinada y segura, logrando eficientemente las metas propuestas."} },
                    "Planificación y organización": { definicion: "Capacidad de identificar problemas, anticipar situaciones, diseñar soluciones y establecer procedimientos sistemáticos para lograr los objetivos establecidos y organizar el tiempo de cara a distintas tareas, así como a las pertenencias personales.", escala: {1:"No ejecuta regularmente planes de rutina, lo que perjudica el logro de los objetivos.",2:"Concibe algunos planes de rutina con fallas manejables mediante ajustes u orientación de los superiores.",3:"Concibe adecuadamente toda la planificación rutinaria necesaria.",4:"Desarrolla adecuadamente todos los planes de rutina y con orientación previa, los planes no rutinarios o relacionados con situaciones complejas.",5:"Se destaca por su facilidad para crear, de forma independiente, planes no rutinarios, relacionados con situaciones complejas."} },
                    "Capacidad de comunicación": { definicion: "Capacidad para expresar sus ideas, de forma oral o escrita, de forma clara, lógica y concisa.", escala: {1:"Se comunica con dificultad, lo que hace difícil la comprensión de lo que quiere transmitir.",2:"Solamente con esfuerzo y orientación, supera sus dificultades, pudiendo entonces exponer sus ideas y hacerse entender.",3:"Por lo general, organiza y expresa sus ideas de manera clara y concisa.",4:"Se expresa con facilidad, siendo capaz de comunicarse con mucha claridad.",5:"Se destaca por su extrema facilidad de comunicación, expresándose fluidamente con lógica, claridad y concisión."} },
                    "Iniciativa": { definicion: "Capacidad de anticipar y adoptar las medidas que sean necesarias, independientemente de órdenes o procedimientos previamente establecidos. Parámetros a considerar: vista previa de posibles problemas; sentido de oportunidad; visión; adecuación; independencia y grado de consecuencia.", escala: {1:"Tiene dificultad para identificar y adoptar las medidas necesarias para situaciones de rutina, dependiendo de órdenes y/o instrucciones detalladas.",2:"En ocasiones identifica y adopta las medidas necesarias para situaciones de rutina.",3:"Identifica y adopta siempre las medidas necesarias para situaciones de rutina.",4:"Identifica con anticipación y adopta siempre las medidas necesarias para situaciones de rutina, así como, en ocasiones de situaciones inesperadas.",5:"Se destaca por anticiparse a los problemas y por adoptar siempre las medidas necesarias, incluso en situaciones inesperadas o que van más allá de su responsabilidad directa."} }
                }
            }
        };

        function generarFOXTROTHTML(rasgosActuales, evalId) {
            let html = `<div class="foxtrot-container">`;
            let currentAttr = "";
            for(let rasgo of RASGOS_ORDER) {
                let attr = ATRIBUTO_MAP[rasgo];
                if(currentAttr !== attr) {
                    if(currentAttr !== "") html += `</div>`;
                    html += `<div class="atributo-block"><div class="atributo-header">${attr}</div><div class="atributo-definicion"><strong>Definición:</strong> ${DATOS_FOXTROT[attr].definicion}</div>`;
                    currentAttr = attr;
                }
                let valorActual = rasgosActuales[rasgo];
                html += `<div class="rasgo-card"><div class="rasgo-header">${rasgo}</div><div class="rasgo-definicion"><strong>Definición:</strong> ${DATOS_FOXTROT[attr].rasgos[rasgo].definicion}</div><div class="escala-grid">`;
                for(let grado=1; grado<=5; grado++) {
                    let checked = (valorActual === grado) ? 'checked' : '';
                    html += `<div class="escala-item"><div class="escala-grado"><strong>Grado ${grado}</strong></div><div class="escala-texto">${DATOS_FOXTROT[attr].rasgos[rasgo].escala[grado]}</div><div class="radio-opcion"><input type="radio" name="rasgo_${rasgo}_${evalId}" value="${grado}" ${checked} onchange="actualizarRasgo(${evalId},'${rasgo}',${grado})"></div></div>`;
                }
                html += `</div></div>`;
            }
            html += `</div></div>`;
            return html;
        }

        function generarECHOHTML(echoActual, evalId) {
            let html = `<div class="echo-section"><div class="echo-title">ANEXO ECHO</div>`;
            for(let i=1;i<=15;i++){ let val=echoActual[`p${i}`]; html+=`<div class="echo-question"><div class="echo-num">${i}</div><div class="echo-text">${PREGUNTAS_ECHO[i-1]}</div><div class="echo-options"><label><input type="radio" name="echo_${i}_${evalId}" value="SI" ${val==='SI'?'checked':''} onchange="actualizarEcho(${evalId},${i},'SI')"> SI</label><label><input type="radio" name="echo_${i}_${evalId}" value="NO" ${val==='NO'?'checked':''} onchange="actualizarEcho(${evalId},${i},'NO')"> NO</label><label><input type="radio" name="echo_${i}_${evalId}" value="NOB" ${val==='NOB'?'checked':''} onchange="actualizarEcho(${evalId},${i},'NOB')"> NO OBSERVADO</label></div></div>`; }
            html += `</div>`;
            return html;
        }

        function generarCardHTML(evalId) {
            let data = evaluacionesData[evalId-1];
            return `<div class="evaluation-card ${evalId===1?'active':''}" id="evaluacion_${evalId}">
                <div class="confidential-header">⚡ CONFIDENCIAL ⚡</div>
                <div class="institutional-header"><h1>✈️ FUERZA AÉREA BOLIVIANA ✈️</h1><h2>GRUPO AÉREO DE ENTRENAMIENTO "21"</h2><h3>EVALUACIÓN N° ${evalId}</h3></div>
                <div class="form-section">
                    <div style="display:flex; gap:20px; margin-bottom:20px; flex-wrap:wrap;">
                        <div style="flex:2;"><label>📌 EVALUADO:</label>${generarSelectEvaluados(evalId, data.alumno)}</div>
                        <div style="flex:1;"><label>📅 FECHA:</label><input type="date" id="fechaEvaluacion_${evalId}" value="${data.fecha}" style="width:100%; padding:8px; border-radius:6px; border:1px solid #ccc;" onchange="actualizarFecha(${evalId}, this.value)"></div>
                    </div>
                    ${generarECHOHTML(data.echo, evalId)}
                    ${generarFOXTROTHTML(data.rasgos, evalId)}
                    <div class="comment-section"><label>✍️ COMENTARIO DEL EVALUADOR</label><textarea id="comentario_${evalId}" rows="3" placeholder="Escriba aquí sus observaciones..." onchange="actualizarComentario(${evalId}, this.value)">${(data.comentario||'').replace(/</g,'&lt;')}</textarea></div>
                </div>
            </div>`;
        }

        function renderizarEvaluaciones() { let container=document.getElementById('evaluacionesContainer'); if(!container) return; container.innerHTML=''; for(let i=1;i<=3;i++) container.innerHTML+=generarCardHTML(i); }
        
        window.actualizarRasgo=function(evalId,rasgoNombre,valor){ evaluacionesData[evalId-1].rasgos[rasgoNombre]=valor; };
        window.actualizarEcho=function(evalId,preguntaNum,valor){ evaluacionesData[evalId-1].echo[`p${preguntaNum}`]=valor; };
        window.actualizarAlumno=function(evalId,valor){ evaluacionesData[evalId-1].alumno=valor; };
        window.actualizarFecha=function(evalId,valor){ evaluacionesData[evalId-1].fecha=valor; };
        window.actualizarComentario=function(evalId,valor){ evaluacionesData[evalId-1].comentario=valor; };
        window.mostrarEvaluacion=function(num){ document.querySelectorAll('.evaluation-card').forEach((c,i)=>c.classList.toggle('active',i+1===num)); document.querySelectorAll('.tab-btn').forEach((b,i)=>b.classList.toggle('active',i+1===num)); };

        window.guardarTresEvaluaciones = function() {
            let incompletas = [];
            for(let i=0;i<3;i++){ let ev=evaluacionesData[i]; if(!ev.alumno) incompletas.push(`Evaluación ${i+1}: Falta seleccionar evaluado`); for(let v of Object.values(ev.rasgos)) if(v===null){ incompletas.push(`Evaluación ${i+1}: Faltan seleccionar grados`); break; } }
            if(incompletas.length>0){ alert("⚠️ "+incompletas.slice(0,6).join("\n")); return; }
            for(let i=0;i<3;i++){ let ev=evaluacionesData[i]; let puntaje=calcularPuntaje(ev.rasgos); let evaluacion={ id:Date.now()+i, fechaRegistro:new Date().toLocaleString(), evaluador:evaluadorSeleccionado, alumno:ev.alumno, fechaEvaluacion:ev.fecha, rasgos:{...ev.rasgos}, echo:{...ev.echo}, comentario:ev.comentario, puntaje:puntaje, puntajeMaximo:MAX_PUNTAJE, porcentaje:Math.round(puntaje/MAX_PUNTAJE*100), evaluacionGlobal:getEvalGlobal(puntaje) }; todasEvaluaciones.push(evaluacion); }
            localStorage.setItem('foxtrot_evaluaciones_primario', JSON.stringify(todasEvaluaciones));
            alert("✅ Las 3 evaluaciones han sido guardadas exitosamente.");
            for(let i=0;i<3;i++){ initEvaluacionData(i); evaluacionesData[i].alumno=""; evaluacionesData[i].fecha=new Date().toISOString().slice(0,10); evaluacionesData[i].comentario=""; } renderizarEvaluaciones();
        };

        function cargarDatosStorage() { const data = localStorage.getItem('foxtrot_evaluaciones_primario'); if(data) { todasEvaluaciones = JSON.parse(data); } else { todasEvaluaciones = []; } }
        function guardarDatosStorage() { localStorage.setItem('foxtrot_evaluaciones_primario', JSON.stringify(todasEvaluaciones)); }

        window.eliminarEvaluacion = function(index) { if(confirm("¿Eliminar evaluación?")) { todasEvaluaciones.splice(index,1); guardarDatosStorage(); renderizarPanelAdmin(); alert("✅ Eliminada"); } };
        window.eliminarTodasEvaluaciones = function() { if(confirm("¿ELIMINAR TODAS?")) { todasEvaluaciones = []; guardarDatosStorage(); renderizarPanelAdmin(); alert("✅ Todas eliminadas"); } };

        function generarTablaRangos() { 
    return `<table class="rangos-table" style="width: 100%; border-collapse: collapse; margin: 20px 0;">
                <thead>
                    <tr style="background: #1e3c2c; color: #ffd700;">
                        <th style="border: 1px solid #1e3c2c; padding: 10px; text-align: center;">Deficiente</th>
                        <th style="border: 1px solid #1e3c2c; padding: 10px; text-align: center;">Debajo de lo Normal</th>
                        <th style="border: 1px solid #1e3c2c; padding: 10px; text-align: center;">Normal</th>
                        <th style="border: 1px solid #1e3c2c; padding: 10px; text-align: center;">Bueno</th>
                        <th style="border: 1px solid #1e3c2c; padding: 10px; text-align: center;">Excelente</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td style="border: 1px solid #1e3c2c; padding: 10px; text-align: center; background: #8b0000; color: white;">20 a 38</td>
                        <td style="border: 1px solid #1e3c2c; padding: 10px; text-align: center; background: #e67e22; color: white;">39 a 59</td>
                        <td style="border: 1px solid #1e3c2c; padding: 10px; text-align: center; background: #27ae60; color: white;">60 a 79</td>
                        <td style="border: 1px solid #1e3c2c; padding: 10px; text-align: center; background: #2980b9; color: white;">80 a 96</td>
                        <td style="border: 1px solid #1e3c2c; padding: 10px; text-align: center; background: #f1c40f; color: #1e3c2c;">97 a 100</td>
                    </tr>
                </tbody>
            </table>`;
}

        // Generar tabla consolidada con TOTAL PROMEDIO CORREGIDO (suma de columna PROMEDIO)
        function generarTablaConsolidada(evaluaciones) {
            let evaluadores = [...new Set(evaluaciones.map(ev => ev.evaluador))];
            let html = `<div class="delta-container"><div class="delta-title">✈️ ANEXO "DELTA" - HOJA 4 - HOJA DEL EVALUADO ✈️</div>
                        <table class="delta-table" style="min-width: 800px;"><thead><tr><th rowspan="2">ATRIBUTOS</th><th rowspan="2">RASGOS</th><th colspan="${evaluadores.length}">GRADOS</th><th rowspan="2">PESO</th><th rowspan="2">PROMEDIO</th></tr><tr>`;
            for(let ev of evaluadores) { let nombreCorto = ev.length > 25 ? ev.substring(0, 22) + "..." : ev; html += `<th class="grado-col">${nombreCorto}</th>`; }
            html += `</thead><tbody>`;
            
            let totalPromedioGeneral = 0;
            let currentAtributo = "";
            const atributosList = [...new Set(RASGOS_ORDER.map(r => ATRIBUTO_MAP[r]))];
            
            for(let atributo of atributosList) {
                let rasgosDeAtributo = RASGOS_ORDER.filter(r => ATRIBUTO_MAP[r] === atributo);
                for(let i=0; i<rasgosDeAtributo.length; i++) {
                    let rasgo = rasgosDeAtributo[i];
                    let peso = PESOS[rasgo];
                    html += `<tr>`;
                    if(i === 0) html += `<td rowspan="${rasgosDeAtributo.length}" style="background:#e8f0e8; text-align:center; vertical-align:middle;"><strong>${atributo}</strong></td>`;
                    html += `<td style="text-align:left;"><strong>${rasgo}</strong></td>`;
                    
                    let sumaGrados = 0, countGrados = 0;
                    for(let ev of evaluadores) {
                        let evData = evaluaciones.find(e => e.evaluador === ev);
                        let grado = evData ? (evData.rasgos[rasgo] || "-") : "-";
                        if(grado !== "-" && grado !== null) { sumaGrados += grado; countGrados++; }
                        html += `<td class="grado-col">${grado}${(grado !== "-" && grado !== null) ? '' : ''}</td>`;
                    }
                    let promedioRasgo = countGrados > 0 ? (sumaGrados / countGrados) : 0;
                    let promedioPonderado = promedioRasgo * peso;
                    totalPromedioGeneral += promedioPonderado;
                    html += `<td class="peso-col">${peso}</td><td class="promedio-col"><strong>${Math.round(promedioPonderado)}</strong></td></tr>`;
                }
            }
            
            html += `<tr style="background:#e8f0e8; font-weight:bold;"><td colspan="${2 + evaluadores.length}" style="text-align:right;"><strong>TOTAL PROMEDIO</strong></td><td colspan="2" style="text-align:center;"><strong>${Math.round(totalPromedioGeneral)} / ${MAX_PUNTAJE}</strong></td></tr>`;
            html += `</tbody></table></div>`;
            return html;
        }

        function generarComentariosConsolidados(evaluaciones) {
            let html = `<div class="comentarios-container"><h3>💬 COMENTARIOS DE LOS EVALUADORES</h3>`;
            for(let ev of evaluaciones) {
                let comentario = ev.comentario && ev.comentario.trim() !== "" ? ev.comentario : "Sin comentario";
                html += `<div class="comentario-item"><strong>${ev.evaluador || "Anónimo"}:</strong> ${comentario}</div>`;
            }
            html += `</div>`;
            return html;
        }

        function generarEchoConsolidado(evaluaciones) {
            let html = `<div class="echo-consolidado-container"><h3>📋 ANEXO ECHO - RESPUESTAS CONSOLIDADAS</h3>`;
            for(let i=1; i<=15; i++) {
                let siCount = 0, noCount = 0, nobCount = 0;
                evaluaciones.forEach(ev => { let resp = ev.echo[`p${i}`] || "NOB";
                    if(resp === "SI") siCount++; else if(resp === "NO") noCount++; else nobCount++; });
                html += `<div class="echo-consolidado-item"><div style="font-weight:bold; width:30px;">${i}.</div><div style="flex:1;">${PREGUNTAS_ECHO[i-1]}</div><div style="display:flex; gap:10px;"><span class="respuesta-badge badge-si">( ${siCount} ) SI</span><span class="respuesta-badge badge-no">( ${noCount} ) NO</span><span class="respuesta-badge badge-nob">( ${nobCount} ) NO OBSERB</span></div></div>`;
            }
            html += `</div>`;
            return html;
        }

        // ECHO Individual - UN NOMBRE Y DEBAJO SUS RESPUESTAS
        function generarEchoIndividual(evaluaciones) {
            let html = `<div style="margin: 20px 0;"><h3>📋 ANEXO ECHO - RESPUESTAS INDIVIDUALES POR EVALUADOR</h3>`;
            for(let ev of evaluaciones) {
                html += `<div class="echo-individual-card">
                            <h4>✈️ Evaluador: ${ev.evaluador || "N/A"} (${ev.fechaRegistro})</h4>
                            <table class="echo-individual-table"><thead><tr><th>#</th><th>PREGUNTA</th><th>RESPUESTA</th></tr></thead><tbody>`;
                for(let i=1; i<=15; i++) {
                    let resp = ev.echo[`p${i}`] || "NOB";
                    let clase = resp==="SI"?"badge-si":(resp==="NO"?"badge-no":"badge-nob");
                    html += `<tr><td style="width:40px; text-align:center;">${i}</td><td style="text-align:left;">${PREGUNTAS_ECHO[i-1]}</td><td style="width:120px; text-align:center;"><span class="respuesta-badge ${clase}">${resp}</span></td></tr>`;
                }
                html += `</tbody></table></div>`;
            }
            html += `</div>`;
            return html;
        }

        function calcularMediaPorEvaluado() {
            const media = {};
            todasEvaluaciones.forEach(ev => { if(!ev.alumno) return; if(!media[ev.alumno]) media[ev.alumno]={sum:0,count:0, evaluaciones: [], evaluadores: []}; media[ev.alumno].sum+=ev.puntaje; media[ev.alumno].count++; media[ev.alumno].evaluaciones.push(ev); if(ev.evaluador) media[ev.alumno].evaluadores.push(ev.evaluador); });
            return Object.entries(media).map(([alumno,data])=>({ alumno, media:data.sum/data.count, mediaRedondeada:Math.round(data.sum/data.count), evaluacionGlobal:getEvalGlobal(Math.round(data.sum/data.count)), cantidadEvaluaciones:data.count, evaluaciones:data.evaluaciones, evaluadores: data.evaluadores })).sort((a,b)=>b.media-a.media);
        }

        function renderizarPanelAdmin() {
            cargarDatosStorage();
            const container = document.getElementById('adminPanelContainer');
            if(!container) return;
            const mediaEvaluados = calcularMediaPorEvaluado();
            if(todasEvaluaciones.length===0){ container.innerHTML='<p>📭 No hay evaluaciones guardadas.</p>'+generarTablaRangos(); return; }
            let html = `<div class="btn-group"><button class="btn btn-primary" onclick="exportarExcelGeneral()">📊 Exportar Excel General</button><button class="btn btn-word" onclick="exportarWord()">📄 Exportar Word</button><button class="btn btn-danger" onclick="eliminarTodasEvaluaciones()">🗑️ Eliminar Todas</button></div>
                        <h3>📊 RESUMEN DE NOTAS POR EVALUADO (MEDIA DE EVALUACIONES)</h3>
                        <table class="admin-table"><thead>汽<th>N°</th><th>EVALUADO</th><th>EVALUADOR(ES)</th><th>MEDIA PUNTAJE</th><th>EVALUACIÓN GLOBAL</th><th># EVAL</th><th>DETALLE</th><th>EDITAR</th>--</thead><tbody>`;
            mediaEvaluados.forEach((item,idx)=>{ let bgColor=item.evaluacionGlobal==="EXCELENTE"?"#d4a000":item.evaluacionGlobal==="DEFICIENTE"?"#8b0000":"#1e3c2c"; let evaluadoresList = item.evaluadores.join(", ") || "N/A"; html += `<tr><td>${idx+1}</td><td><strong>${item.alumno}</strong></td><td>${evaluadoresList}</td><td>${Math.round(item.media)}/${MAX_PUNTAJE}</td><td style="background:${bgColor};color:white;">${item.evaluacionGlobal}</td><td>${item.cantidadEvaluaciones}</td><td><button onclick="verDetalleEvaluado('${item.alumno.replace(/'/g,"\\'")}')" class="btn-primary">📋 Ver Detalle</button></td><td><button onclick="abrirEdicion(${item.evaluaciones[0] ? todasEvaluaciones.findIndex(e => e.id === item.evaluaciones[0].id) : -1})" class="btn-edit">✏️ Editar</button></td></tr>`; });
            html += `</tbody></table>${generarTablaRangos()}`;
            container.innerHTML = html;
        }

        window.verDetalleEvaluado = function(evaluado) {
            const evs = todasEvaluaciones.filter(ev => ev.alumno === evaluado);
            let html = `<div class="btn-group"><button onclick="renderizarPanelAdmin()" class="btn-primary">← Volver al Resumen</button></div>
                        <div style="margin: 15px 0; padding: 10px; background: #f0f4f0; border-radius: 8px;"><strong>EVALUADO:</strong> ${evaluado}<br><strong>EVALUADORES:</strong> ${evs.map(ev => ev.evaluador).join(", ")}</div>
                        ${generarTablaConsolidada(evs)}
                        ${generarComentariosConsolidados(evs)}
                        ${generarEchoConsolidado(evs)}`;
            html += `<div class="sub-tabs"><button class="sub-tab-btn active" onclick="mostrarSubTab('consolidado')">📊 Resumen Consolidado</button><button class="sub-tab-btn" onclick="mostrarSubTab('individual')">📋 Respuestas Individuales</button></div>
                    <div id="sub-consolidado" class="sub-content active"><div class="echo-consolidado-container"><h3>📋 ANEXO ECHO - RESUMEN CONSOLIDADO</h3></div></div>
                    <div id="sub-individual" class="sub-content">${generarEchoIndividual(evs)}</div>`;
            setTimeout(() => {
                const consolidadoDiv = document.querySelector('#sub-consolidado .echo-consolidado-container');
                if(consolidadoDiv) {
                    let consolidadoHtml = `<h3>📋 ANEXO ECHO - RESPUESTAS CONSOLIDADAS</h3>`;
                    for(let i=1; i<=15; i++) {
                        let siCount = 0, noCount = 0, nobCount = 0;
                        evs.forEach(ev => { let resp = ev.echo[`p${i}`] || "NOB";
                            if(resp === "SI") siCount++; else if(resp === "NO") noCount++; else nobCount++; });
                        consolidadoHtml += `<div class="echo-consolidado-item"><div style="font-weight:bold; width:30px;">${i}.</div><div style="flex:1;">${PREGUNTAS_ECHO[i-1]}</div><div style="display:flex; gap:10px;"><span class="respuesta-badge badge-si">( ${siCount} ) SI</span><span class="respuesta-badge badge-no">( ${noCount} ) NO</span><span class="respuesta-badge badge-nob">( ${nobCount} ) NO OBSERB</span></div></div>`;
                    }
                    consolidadoDiv.innerHTML = consolidadoHtml;
                }
            }, 10);
            html += generarTablaRangos();
            document.getElementById('adminPanelContainer').innerHTML = html;
        };

        window.mostrarSubTab = function(tab) {
            document.querySelectorAll('.sub-content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.sub-tab-btn').forEach(el => el.classList.remove('active'));
            document.getElementById(`sub-${tab}`).classList.add('active');
            event.target.classList.add('active');
        };

        window.exportarWord = function() {
            const contenido = document.getElementById('adminPanelContainer').cloneNode(true);
            const btns = contenido.querySelectorAll('.btn, .btn-group, .delete-btn, .btn-edit, .sub-tabs, .sync-panel');
            btns.forEach(btn => btn.remove());
            const htmlContent = `<!DOCTYPE html><html><head><meta charset="UTF-8"><title>Evaluaciones FAB</title><style>body{font-family:Arial;margin:40px;}table{border-collapse:collapse;width:100%;}th,td{border:1px solid #333;padding:8px;}th{background:#e8f0e8;}</style></head><body>${contenido.innerHTML}</body></html>`;
            const blob = new Blob([htmlContent], {type: "application/msword"});
            const a = document.createElement("a");
            a.href = URL.createObjectURL(blob);
            a.download = `EVALUACIONES_FAB_${new Date().toISOString().slice(0,10)}.doc`;
            a.click();
            URL.revokeObjectURL(a.href);
        };

        window.abrirEdicion = function(index) {
            const ev = todasEvaluaciones[index];
            if (!ev) return;
            editIndex = index;
            let html = `<div style="margin-bottom:20px;"><label><strong>EVALUADO:</strong></label><br><input type="text" id="edit_alumno" value="${ev.alumno}" style="width:100%; padding:8px;" readonly></div>
                        <div style="margin-bottom:20px;"><label><strong>EVALUADOR:</strong></label><br><input type="text" id="edit_evaluador" value="${ev.evaluador || ''}" style="width:100%; padding:8px;"></div>
                        <div style="margin-bottom:20px;"><label><strong>FECHA EVALUACIÓN:</strong></label><br><input type="date" id="edit_fecha" value="${ev.fechaEvaluacion}" style="width:100%; padding:8px;"></div>
                        <h3>📊 EVALUACIÓN POR RASGOS (ANEXO FOXTROT)</h3>`;
            let currentAttr = "";
            for(let rasgo of RASGOS_ORDER) {
                let attr = ATRIBUTO_MAP[rasgo];
                if(currentAttr !== attr) { if(currentAttr !== "") html += `</div>`; html += `<div style="border:1px solid #1e3c2c; margin-bottom:15px; border-radius:8px;"><div style="background:#1e3c2c; color:white; padding:10px;">${attr}</div>`; currentAttr = attr; }
                let valorActual = ev.rasgos[rasgo];
                html += `<div style="padding:10px;"><strong>${rasgo}</strong><br><div style="display:flex; flex-wrap:wrap; gap:10px; margin-top:10px;">`;
                for(let grado=1; grado<=5; grado++) { let checked = (valorActual === grado) ? 'checked' : ''; html += `<label style="display:flex; align-items:center; gap:5px; padding:5px; border:1px solid #ccc; border-radius:5px;"><input type="radio" name="edit_rasgo_${rasgo}" value="${grado}" ${checked}><strong>${grado}</strong></label>`; }
                html += `</div></div>`;
            }
            html += `</div><h3>📋 ANEXO ECHO</h3>`;
            for(let i=1;i<=15;i++) { let val = ev.echo[`p${i}`] || "NOB"; html += `<div style="margin-bottom:10px; padding:8px; background:#f9f9f9; border-radius:6px;"><strong>${i}. ${PREGUNTAS_ECHO[i-1].substring(0, 80)}...</strong><br><label style="margin-right:15px;"><input type="radio" name="edit_echo_${i}" value="SI" ${val==='SI'?'checked':''}> SI</label><label style="margin-right:15px;"><input type="radio" name="edit_echo_${i}" value="NO" ${val==='NO'?'checked':''}> NO</label><label><input type="radio" name="edit_echo_${i}" value="NOB" ${val==='NOB'?'checked':''}> NO OBSERVADO</label></div>`; }
            html += `<div style="margin-top:20px;"><label><strong>COMENTARIO DEL EVALUADOR:</strong></label><br><textarea id="edit_comentario" rows="4" style="width:100%; padding:8px;">${ev.comentario || ''}</textarea></div>`;
            document.getElementById('modalEditBody').innerHTML = html;
            document.getElementById('modalEdit').style.display = 'block';
        };

        window.cerrarModalEdit = function() { document.getElementById('modalEdit').style.display = 'none'; editIndex = null; };
        window.guardarEdicion = function() {
            if (editIndex === null) return;
            let ev = todasEvaluaciones[editIndex];
            ev.evaluador = document.getElementById('edit_evaluador')?.value || ev.evaluador;
            ev.fechaEvaluacion = document.getElementById('edit_fecha')?.value || ev.fechaEvaluacion;
            ev.comentario = document.getElementById('edit_comentario')?.value || '';
            for(let rasgo of RASGOS_ORDER) { let radioValue = document.querySelector(`input[name="edit_rasgo_${rasgo}"]:checked`); if (radioValue) ev.rasgos[rasgo] = parseInt(radioValue.value); }
            for(let i=1; i<=15; i++) { let radioValue = document.querySelector(`input[name="edit_echo_${i}"]:checked`); if (radioValue) ev.echo[`p${i}`] = radioValue.value; }
            ev.puntaje = calcularPuntaje(ev.rasgos);
            ev.porcentaje = Math.round((ev.puntaje / MAX_PUNTAJE) * 100);
            ev.evaluacionGlobal = getEvalGlobal(ev.puntaje);
            guardarDatosStorage();
            cerrarModalEdit();
            renderizarPanelAdmin();
            alert("✅ Evaluación actualizada correctamente");
        };

        window.imprimirPanelAdmin = function() { window.print(); };
        window.imprimirEvaluaciones = function() { window.print(); };
        
       window.exportarExcelGeneral = function() {
    if(todasEvaluaciones.length === 0) return alert("No hay datos");
    
    // Calcular media por evaluado
    const mediaPorEvaluado = {};
    todasEvaluaciones.forEach(ev => {
        if(!ev.alumno) return;
        if(!mediaPorEvaluado[ev.alumno]) {
            mediaPorEvaluado[ev.alumno] = {
                suma: 0,
                count: 0,
                evaluadores: [],
                comentarios: []
            };
        }
        mediaPorEvaluado[ev.alumno].suma += ev.puntaje;
        mediaPorEvaluado[ev.alumno].count++;
        // Agregar evaluador (uno por cada evaluación)
        mediaPorEvaluado[ev.alumno].evaluadores.push(ev.evaluador || "Anónimo");
        
        // Agregar comentario con el evaluador
        if(ev.comentario && ev.comentario.trim() !== "") {
            mediaPorEvaluado[ev.alumno].comentarios.push(`${ev.comentario} (${ev.evaluador || "Anónimo"})`);
        } else {
            mediaPorEvaluado[ev.alumno].comentarios.push(`Sin comentario (${ev.evaluador || "Anónimo"})`);
        }
    });
    
    // Crear array con los datos y calcular promedio
    const datosParaExportar = [];
    for(const [evaluado, data] of Object.entries(mediaPorEvaluado)) {
        const notaPromedio = Math.round(data.suma / data.count);
        datosParaExportar.push({
            evaluado: evaluado,
            notaPromedio: notaPromedio,
            evaluacionGlobal: getEvalGlobal(notaPromedio),
            cantidadEvaluaciones: data.count,
            evaluadores: data.evaluadores,
            comentarios: data.comentarios
        });
    }
    
    // Ordenar del más alto al más bajo por nota
    datosParaExportar.sort((a, b) => b.notaPromedio - a.notaPromedio);
    
    // Crear filas del Excel
    const filas = [["N°", "EVALUADO", "EVALUADORES", "NOTA", "EVALUACIÓN GLOBAL", "# EVAL", "COMENTARIOS"]];
    let nro = 1;
    
    for(const item of datosParaExportar) {
        // EVALUADORES: uno debajo del otro (con salto de línea)
        const evaluadoresList = item.evaluadores.join("\n");
        
        // COMENTARIOS: enumerados y uno debajo del otro
        let comentariosList = "";
        item.comentarios.forEach((comentario, idx) => {
            comentariosList += `${idx + 1}. ${comentario}`;
            if(idx < item.comentarios.length - 1) comentariosList += "\n";
        });
        
        filas.push([
            nro,
            item.evaluado,
            evaluadoresList,
            `${item.notaPromedio} / ${MAX_PUNTAJE}`,
            item.evaluacionGlobal,
            item.cantidadEvaluaciones,
            comentariosList
        ]);
        nro++;
    }
    
    // Generar CSV
    const csv = filas.map(fila => fila.map(celda => `"${String(celda).replace(/"/g, '""')}"`).join(",")).join("\n");
    const blob = new Blob(["\uFEFF" + csv], {type: "text/csv;charset=utf-8;"});
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = `NOTAS_CURSO_PRIMARIO_${new Date().toISOString().slice(0,10)}.csv`;
    a.click();
    URL.revokeObjectURL(a.href);
};

        window.ingresarComoAdmin = function() {
            const pass = document.getElementById("passAdmin").value;
            if(pass !== "HARES"){ document.getElementById("errorAdmin").innerText = "Contraseña incorrecta"; return; }
            usuarioActual = { nombre: "Administrador", esAdmin: true };
            cargarDatosStorage();
            document.getElementById("loginOverlay").style.display = "none";
            document.getElementById("adminContent").style.display = "block";
            document.getElementById("evaluadorContent").style.display = "none";
            renderizarPanelAdmin();
        };

        window.ingresarComoEvaluador = function() {
            const evaluador = document.getElementById("selectEvaluador").value;
            if(!evaluador){ document.getElementById("errorEvaluador").innerText = "Seleccione un evaluador"; return; }
            evaluadorSeleccionado = evaluador;
            usuarioActual = { nombre: evaluador, esAdmin: false };
            cargarDatosStorage();
            document.getElementById("loginOverlay").style.display = "none";
            document.getElementById("evaluadorContent").style.display = "block";
            document.getElementById("adminContent").style.display = "none";
            document.getElementById("userInfoDisplay").innerHTML = `✈️ Evaluador: ${usuarioActual.nombre}`;
            for(let i=0;i<3;i++){ initEvaluacionData(i); evaluacionesData[i].alumno=""; evaluacionesData[i].fecha=new Date().toISOString().slice(0,10); evaluacionesData[i].comentario=""; } renderizarEvaluaciones();
        };

        window.logout = function() {
            document.getElementById("loginOverlay").style.display = "flex";
            document.getElementById("adminContent").style.display = "none";
            document.getElementById("evaluadorContent").style.display = "none";
            document.getElementById("selectEvaluador").value = "";
            document.getElementById("passAdmin").value = "";
            evaluadorSeleccionado = "";
            usuarioActual = { nombre: "", esAdmin: false };
        };
    </script>
</body>
</html>
