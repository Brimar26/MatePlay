
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"/>
  <meta name="theme-color" content="#2962FF">
  <title>MateVida Digital PRO</title>

  <!-- PWA Support -->
  <link rel="manifest" href="data:application/manifest+json,{%22name%22:%22MateVida%20Digital%22,%22short_name%22:%22MateVida%22,%22start_url%22:%22.%22,%22display%22:%22standalone%22,%22background_color%22:%22%230f1115%22,%22theme_color%22:%22%232962FF%22,%22icons%22:[{%22src%22:%22https://cdn-icons-png.flaticon.com/512/3048/3048122.png%22,%22sizes%22:%22512x512%22,%22type%22:%22image/png%22}]}"/>

  <style>
    :root {
      --amarillo: #FFD600;
      --azul: #2962FF;
      --azul-claro: #E3F2FD;
      --naranja: #FF6D00;
      --verde: #00C853;
      --blanco: #FFFFFF;
      --texto: #263238;
      --negro: #0f1115;
      --gris-borde: #E2E8F0;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Roboto, sans-serif; }
    
    body { 
      background-color: #F8FAFC; 
      color: var(--texto); 
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* =========================
    MENU SUPERIOR (RESPONSIVE)
    ========================= */
    header {
      position: fixed; top: 0; width: 100%; 
      background: var(--azul);
      display: flex; justify-content: center;
      align-items: center; padding: 10px; z-index: 1000; gap: 8px; flex-wrap: wrap;
      box-shadow: 0 4px 15px rgba(0,0,0,0.15);
    }
    header div {
      cursor: pointer; font-weight: 700; padding: 8px 12px; border-radius: 10px;
      transition: 0.3s; font-size: 14px; white-space: nowrap;
      color: white; display: flex; align-items: center; gap: 5px;
    }
    header div:hover { background: rgba(255,255,255,0.2); }
    header div.active { background: white; color: var(--azul); }

    @media (max-width: 600px) {
      header { padding: 5px; gap: 2px; justify-content: space-around; }
      header div { font-size: 10px; padding: 6px 5px; border-radius: 6px; }
    }

    /* =========================
    PANTALLA DE BIENVENIDA
    ========================= */
    #viral-landing {
      position: fixed; top: 0; left: 0; width: 100%; height: 100%; 
      background: var(--blanco); z-index: 5000; display: none;
      flex-direction: column; align-items: center; justify-content: center; text-align: center;
      padding: 20px;
    }
    .viral-box {
      width: 100%; max-width: 400px; padding: 30px; border-radius: 25px; 
      background: #fff; border: 4px solid var(--verde);
      box-shadow: 0 20px 50px rgba(0,0,0,0.1);
    }

    /* =========================
    CONTENIDO PRINCIPAL
    ========================= */
    main { 
      margin-top: 110px; padding: 15px; 
      max-width: 1200px; margin-left: auto; margin-right: auto; 
      min-height: 80vh;
    }
    @media (max-width: 600px) { main { margin-top: 90px; padding: 10px; } }

    .pantalla { display: none; animation: fadeIn 0.4s ease; }
    .activa { display: block; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

    /* =========================
    INICIO - PORTADA
    ========================= */
    .hero-portada {
      background: white; padding: clamp(20px, 5vw, 40px); border-radius: 25px; 
      box-shadow: 0 10px 30px rgba(0,0,0,0.05); border: 1px solid #eee; margin-bottom: 20px;
    }
    .hero-portada h1 { color: var(--azul); font-size: clamp(24px, 6vw, 36px); font-weight: 900; margin-bottom: 15px; text-align: center; }
    .hero-content { display: flex; flex-wrap: wrap; gap: 20px; align-items: center; justify-content: center; }
    
    @media (max-width: 768px) {
        .hero-content { flex-direction: column; text-align: center; }
    }

    /* =========================
    JUEGOS (GRID RESPONSIVO)
    ========================= */
    .netflix-row h2 { font-size: 24px; margin-bottom: 20px; color: var(--azul); font-weight: 900; border-left: 6px solid var(--naranja); padding-left: 15px; }
    
    .juegos-container { 
      display: grid; 
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); 
      gap: 20px; 
      padding: 10px 0;
    }
    
    @media (max-width: 480px) {
      .juegos-container { grid-template-columns: repeat(2, 1fr); gap: 10px; }
      .card { height: 160px !important; padding: 10px !important; }
      .card .emoji { font-size: 40px !important; }
      .card .title { font-size: 12px !important; padding: 5px !important; }
    }
    
    .card {
      height: 250px; background: var(--azul); border-radius: 18px;
      position: relative; overflow: hidden; transition: 0.3s; cursor: pointer;
      display: flex; flex-direction: column; justify-content: flex-end; padding: 20px;
      box-shadow: 0 8px 20px rgba(41, 98, 255, 0.2);
      border: 2px solid rgba(255,255,255,0.1);
    }
    .card:hover { transform: translateY(-5px); }
    .card:active { transform: scale(0.95); }
    .card .emoji { font-size: 60px; position: absolute; top: 40%; left: 50%; transform: translate(-50%, -50%); transition: 0.3s; }
    .card .title { font-weight: 800; font-size: 14px; text-align: center; background: white; color: var(--azul); padding: 8px; border-radius: 10px; z-index: 2; }
    
    .card.locked { opacity: 0.8; filter: grayscale(0.8); }
    .card.locked::after { content: '🔒'; position: absolute; top: 10px; right: 10px; font-size: 18px; background: white; border-radius: 50%; padding: 5px; width: 30px; height: 30px; display: flex; align-items: center; justify-content: center; }

    /* =========================
    BOTÓN DESARROLLADOR Oculto
    ========================= */
    .dev-secret {
        position: absolute; bottom: 5px; right: 5px; 
        opacity: 0.1; font-size: 12px; cursor: pointer; color: var(--azul);
    }
    .dev-secret:hover { opacity: 1; }

    /* =========================
    FORMULARIOS Y MODALES
    ========================= */
    .form-box { 
      background: var(--blanco); padding: 25px; border-radius: 20px; 
      width: 100%; max-width: 500px; margin: 10px auto;
      box-shadow: 0 10px 30px rgba(0,0,0,0.05);
      border: 1px solid var(--gris-borde);
    }
    .form-group { text-align: left; margin-bottom: 15px; }
    .form-group label { display: block; margin-bottom: 5px; font-weight: 800; color: var(--azul); font-size: 15px; }
    
    input, select { 
      width: 100%; padding: 12px; border-radius: 10px; 
      border: 2px solid #F1F5F9; background: #F8FAFC; font-size: 16px; outline: none;
    }

    button { 
      width: 100%; padding: 15px; border: none; border-radius: 12px; 
      cursor: pointer; font-weight: 800; font-size: 16px; transition: 0.2s;
    }
    .btn-azul { background: var(--azul); color: white; }
    .btn-verde { background: var(--verde); color: white; }
    .btn-naranja { background: var(--naranja); color: white; }

    #game-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: white; z-index: 2500; display: none; flex-direction: column; }
    .game-header { background: var(--azul); padding: 10px 15px; display: flex; justify-content: space-between; align-items: center; color: white; }
    iframe { flex: 1; border: none; width: 100%; height: 100%; }

    .avatar {
      width: 80px; height: 80px; background: var(--azul-claro);
      border-radius: 50%; border: 3px solid var(--azul);
      display: flex; align-items: center; justify-content: center;
      font-size: 30px; margin: 0 auto 15px; color: var(--azul); font-weight: 900;
    }

    #install-btn {
      position: fixed; bottom: 20px; right: 20px; background: var(--verde);
      color: white; padding: 12px 20px; border-radius: 50px; font-weight: bold;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2); z-index: 999; display: none; cursor: pointer;
    }
  </style>
</head>
<body>

<div id="install-btn" onclick="installPWA()">📲 Instalar App</div>

<!-- BIENVENIDA -->
<div id="viral-landing">
  <div class="viral-box">
    <img src="https://cdn-icons-png.flaticon.com/512/3048/3048122.png" width="80">
    <h2 style="color:var(--azul); margin:15px 0;">¡Hola! Bienvenido</h2>
    <p style="margin-bottom:15px; color:#666;">Ingresa tu nombre para comenzar tu aventura matemática:</p>
    <input id="nombre-viral" placeholder="Escribe tu nombre aquí...">
    <button class="btn-verde" style="margin-top:15px;" onclick="comenzarDesdeViral()">▶ COMENZAR</button>
  </div>
</div>

<header>
  <div onclick="mostrar('inicio')" class="active">🏠 Inicio</div>
  <div onclick="mostrar('perfil')">👤 Perfil</div>
  <div onclick="mostrar('juegos')">🎮 Juegos</div>
  <div onclick="mostrar('fichas')">📄 Fichas</div>
  <div onclick="mostrar('premium')">💳 Premium</div>
  <div onclick="mostrar('admin')" id="nav-admin" style="display:none; background:var(--naranja)">👨‍🏫 Admin</div>
</header>

<main>
  <!-- SECCIÓN INICIO -->
  <section id="inicio" class="pantalla activa">
    <div class="hero-portada">
      <h1>MateVida Digital PRO</h1>
      <div class="hero-content">
        <div style="flex:2; min-width:280px;">
          <h2 style="color:var(--naranja); font-size:22px;">Aprende jugando</h2>
          <p style="margin-top:10px; line-height:1.6; font-size:16px; color:#444;">Transformamos las matemáticas en una experiencia interactiva y divertida para todas las edades.</p>
          <button class="btn-azul" style="margin-top:20px; width:auto; padding:12px 30px;" onclick="mostrar('juegos')">🚀 ¡Jugar Ahora!</button>
        </div>
        <div style="flex:1; text-align:center;">
            <img src="https://cdn-icons-png.flaticon.com/512/3048/3048122.png" style="width: 100%; max-width: 150px;">
        </div>
      </div>
    </div>
  </section>

  <!-- SECCIÓN PERFIL -->
  <section id="perfil" class="pantalla">
    <div class="form-box" style="position:relative;">
      <div class="avatar" id="user-avatar">👤</div>
      <h2 style="text-align:center; margin-bottom:20px; color:var(--azul);">Mi Perfil</h2>
      <div class="form-group"><label>Nombre:</label><input id="p-nombre" placeholder="Tu nombre"></div>
      <div class="form-group"><label>Correo:</label><input id="p-correo" placeholder="Tu correo"></div>
      <div class="form-group">
        <label>Tipo de Cuenta:</label>
        <select id="p-tipo" onchange="toggleAdmin(this.value)">
          <option value="Estudiante">Estudiante</option>
          <option value="Docente">Docente</option>
          <option value="Tutor">Tutor</option>
        </select>
      </div>
      <div style="background:var(--azul-claro); padding:15px; border-radius:12px; margin:15px 0; text-align:center; border:2px solid var(--azul);">
        ID Alumno: <span id="p-codigo" style="font-weight:900; color:var(--azul); font-size:20px;">Mate----</span>
      </div>
      <button class="btn-azul" onclick="guardarPerfil()">✅ Guardar Cambios</button>
      
      <!-- BOTÓN SECRETO DESARROLLADOR -->
      <div class="dev-secret" onclick="accesoDesarrollador()">⚙️ Mod</div>
    </div>
  </section>

  <!-- SECCIÓN JUEGOS -->
  <section id="juegos" class="pantalla">
    <div class="netflix-row">
      <h2>🎮 Biblioteca de Juegos</h2>
      <div class="juegos-container" id="juegos-grid"></div>
    </div>
  </section>

  <!-- SECCIÓN PREMIUM -->
  <section id="premium" class="pantalla">
    <div class="form-box">
        <div style="background: linear-gradient(135deg, var(--amarillo), var(--naranja)); padding: 20px; border-radius: 15px; text-align: center; margin-bottom: 20px;">
            <h2 style="margin:0">💎 Acceso Total</h2>
            <p>Desbloquea contenido exclusivo</p>
        </div>
      <h3 style="color:var(--azul); margin-bottom:15px; text-align:center;">Formulario de Activación</h3>
      <div class="form-group"><label>Nombre del Alumno:</label><input id="pay-nombre" placeholder="Nombre completo"></div>
      <div class="form-group"><label>Monto:</label><input id="pay-monto" placeholder="Ej: 10.00"></div>
      <div class="form-group"><label>Nº Referencia:</label><input id="pay-ref" placeholder="Código de comprobante"></div>
      <button class="btn-verde" onclick="enviarPagoWhatsApp()">🚀 Enviar por WhatsApp</button>
    </div>
  </section>

  <!-- SECCIÓN ADMIN -->
  <section id="admin" class="pantalla">
    <h2 style="color:var(--azul);">👨‍🏫 Panel de Control</h2>
    <div id="admin-pagos" style="margin-top:20px;">
        <p style="color:#666; font-style:italic;">No hay solicitudes pendientes en este dispositivo.</p>
    </div>
  </section>

  <!-- SECCIÓN FICHAS -->
  <section id="fichas" class="pantalla">
    <h2>📄 Recursos Didácticos</h2>
    <div style="display:grid; grid-template-columns:repeat(auto-fit, minmax(280px, 1fr)); gap:20px; margin-top:20px;">
      <div style="background:white; padding:20px; border-radius:15px; border:1px solid #ddd; text-align:center; box-shadow: 0 4px 10px rgba(0,0,0,0.05);">
        <h3 style="color:var(--azul)">Guía de Refuerzo #1</h3>
        <p style="margin:10px 0; font-size:14px;">Operaciones básicas y lógica.</p>
        <button class="btn-azul" style="width:auto; padding:10px 20px;" onclick="compartirFicha()">🔗 Compartir</button>
      </div>
    </div>
  </section>
</main>

<!-- MODAL DE JUEGO -->
<div id="game-modal">
  <div class="game-header">
    <div id="game-name" style="font-weight:900; font-size:16px;">CARGANDO...</div>
    <div style="display:flex; gap:8px;">
      <button class="btn-verde" onclick="resetGame()" style="width:40px; height:40px; padding:0;">🔄</button>
      <button class="btn-azul" onclick="cerrarJuego()" style="background:#F44336; width:40px; height:40px; padding:0;">❌</button>
    </div>
  </div>
  <iframe id="game-frame" allow="autoplay"></iframe>
</div>

<script>
  // CONFIGURACIÓN
  const MI_TELEFONO = "5491122334455"; // Cambia por tu número real
  const PASS_DEV = "admin123"; // CONTRASEÑA PARA ACTIVARTE PREMIUM

  let user = JSON.parse(localStorage.getItem('mv_pro_v8')) || { 
      nombre: '', 
      estado: 'Free', 
      codigo: 'Mate----', 
      tipo: 'Estudiante' 
  };

  const juegos = [
    { n: 'Carrera Sumas', e: '🏎️', u: 'https://brimar26.github.io/Carrera-de-Operaciones/' },
    { n: 'Mundo Mate', e: '➕', u: 'https://brimar26.github.io/Operaciones-Matem-ticas/' },
    { n: 'Dados Mágicos', e: '🎲', u: 'https://brimar26.github.io/DADOS-M-GICOS/' },
    { n: 'Matecarrera', e: '🏁', u: 'https://brimar26.github.io/Matecarrera/' },
    { n: 'La Escuela', e: '🏫', u: 'https://brimar26.github.io/La-escuela/' },
    { n: 'Ruleta Tablas', e: '🎡', u: 'https://brimar26.github.io/Ruleta-Tablas-y-DIvisiones/' },
    { n: 'Aventura Espacial', e: '🚀', u: 'https://brimar26.github.io/Mate-Aventura-Espacial-/' },
    { n: 'El Mercado', e: '🛍️', u: 'https://brimar26.github.io/El-Mercado/' },
    { n: 'Mateblas Bot', e: '🤖', u: 'https://brimar26.github.io/tablas-de-multiplicar/' }
  ];

  function init() {
    if(!user.nombre) {
        document.getElementById('viral-landing').style.display = 'flex';
    }
    renderJuegos();
    updateUI();
    setupPWA();
  }

  function renderJuegos() {
    const container = document.getElementById('juegos-grid');
    container.innerHTML = juegos.map((j, i) => {
      const isLocked = (i >= 3 && user.estado !== 'Premium');
      return `
        <div class="card ${isLocked ? 'locked' : ''}" onclick="abrirJuego('${j.u}', '${j.n}', ${i})">
          <div class="emoji">${j.e}</div>
          <div class="title">${j.n}</div>
        </div>
      `;
    }).join('');
  }

  function mostrar(id) {
    document.querySelectorAll('.pantalla').forEach(p => p.classList.remove('activa'));
    document.querySelectorAll('header div').forEach(d => d.classList.remove('active'));
    
    document.getElementById(id).classList.add('activa');
    
    const navItems = document.querySelectorAll('header div');
    navItems.forEach(item => {
        if(item.innerText.toLowerCase().includes(id)) item.classList.add('active');
    });
    window.scrollTo(0,0);
  }

  function guardarPerfil() {
    const n = document.getElementById('p-nombre').value;
    if(!n) return alert("Por favor, ingresa un nombre.");
    
    user.nombre = n;
    user.tipo = document.getElementById('p-tipo').value;
    
    if(user.codigo === 'Mate----') {
      let count = parseInt(localStorage.getItem('mate_count_v8')) || 0;
      count++;
      localStorage.setItem('mate_count_v8', count);
      user.codigo = 'Mate' + count.toString().padStart(4, '0');
    }
    
    saveUser();
    alert("¡Perfil actualizado con éxito!");
    updateUI();
    renderJuegos();
  }

  function accesoDesarrollador() {
      const pass = prompt("Contraseña de desarrollador:");
      if(pass === PASS_DEV) {
          user.estado = 'Premium';
          user.tipo = 'Docente';
          saveUser();
          alert("✅ MODO DESARROLLADOR ACTIVADO: Ahora eres Premium.");
          location.reload();
      } else {
          alert("❌ Contraseña incorrecta");
      }
  }

  function updateUI() {
    document.getElementById('p-nombre').value = user.nombre;
    document.getElementById('p-codigo').innerText = user.codigo;
    document.getElementById('p-tipo').value = user.tipo;
    if(user.nombre) {
        document.getElementById('user-avatar').innerText = user.nombre[0].toUpperCase();
        document.getElementById('pay-nombre').value = user.nombre;
    }
    toggleAdmin(user.tipo);
  }

  function toggleAdmin(t) { 
      document.getElementById('nav-admin').style.display = (t === 'Docente' || t === 'Tutor') ? 'block' : 'none'; 
  }

  function abrirJuego(url, nombre, i) {
    if(i >= 3 && user.estado !== 'Premium') { 
        alert("💎 Este juego requiere cuenta Premium."); 
        mostrar('premium'); 
        return; 
    }
    document.getElementById('game-name').innerText = nombre;
    document.getElementById('game-frame').src = url;
    document.getElementById('game-modal').style.display = 'flex';
    document.body.style.overflow = 'hidden'; // Bloquear scroll
  }

  function cerrarJuego() { 
      document.getElementById('game-modal').style.display = 'none'; 
      document.getElementById('game-frame').src = ''; 
      document.body.style.overflow = 'auto';
  }
  
  function resetGame() { 
      const frame = document.getElementById('game-frame');
      const src = frame.src;
      frame.src = '';
      setTimeout(() => frame.src = src, 100);
  }

  function enviarPagoWhatsApp() {
    const ref = document.getElementById('pay-ref').value;
    const nombre = document.getElementById('pay-nombre').value;
    const monto = document.getElementById('pay-monto').value;
    
    if(!ref || !nombre) return alert("Completa los datos del pago.");

    const mensaje = `🚀 *SOLICITUD PREMIUM*%0A👤 *Alumno:* ${nombre}%0A🆔 *ID:* ${user.codigo}%0A🔢 *Ref:* ${ref}%0A💰 *Monto:* ${monto}`;
    window.open(`https://wa.me/${MI_TELEFONO}?text=${mensaje}`, '_blank');
    
    // Simular solicitud en panel admin local
    document.getElementById('admin-pagos').innerHTML = `
      <div style="background:white; padding:15px; border-radius:15px; border:2px solid var(--verde); margin-top:10px;">
        <b>${nombre}</b> (${user.codigo})<br><small>Ref: ${ref}</small><br>
        <button class="btn-verde" onclick="activarProManual()" style="height:auto; padding:8px; margin-top:10px; font-size:12px;">✅ Activar Ahora</button>
      </div>
    `;
  }

  function activarProManual() {
    user.estado = 'Premium';
    saveUser();
    alert("¡Cuenta activada como Premium!");
    location.reload();
  }

  function comenzarDesdeViral() {
    const n = document.getElementById('nombre-viral').value;
    if(!n) return alert("Por favor escribe tu nombre.");
    user.nombre = n;
    user.codigo = 'Mate' + Math.floor(1000 + Math.random() * 9000);
    saveUser();
    document.getElementById('viral-landing').style.display = 'none';
    updateUI();
    mostrar('inicio');
  }

  function saveUser() {
      localStorage.setItem('mv_pro_v8', JSON.stringify(user));
  }

  function compartirFicha() { 
      if(user.estado !== 'Premium') return alert("🔒 Solo disponible para usuarios Premium."); 
      alert("✅ Enlace de ficha copiado al portapapeles."); 
  }

  // PWA
  let deferredPrompt;
  function setupPWA() {
    window.addEventListener('beforeinstallprompt', (e) => {
      e.preventDefault();
      deferredPrompt = e;
      document.getElementById('install-btn').style.display = 'block';
    });
  }

  function installPWA() {
    if (deferredPrompt) {
      deferredPrompt.prompt();
      deferredPrompt.userChoice.then((choiceResult) => {
        if (choiceResult.outcome === 'accepted') document.getElementById('install-btn').style.display = 'none';
        deferredPrompt = null;
      });
    }
  }

  window.onload = init;
</script>

</body>
</html>

