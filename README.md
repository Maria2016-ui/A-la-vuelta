# A-la-vuelta
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A la Vuelta - Intercambios</title>
<style>
  body {font-family: Arial, sans-serif; margin:0; padding:0; background:#f0f4f8;}
  header {background:#0077b6; color:white; padding:15px 0; text-align:center;}
  nav {display:flex; justify-content:center; gap:20px; background:#023e8a; padding:10px 0;}
  nav a {color:white; text-decoration:none; font-weight:bold;}
  section {padding:20px; max-width:900px; margin:auto;}
  h2 {color:#023e8a;}
  .card {background:white; padding:15px; margin:10px 0; border-radius:10px; box-shadow:0 2px 5px rgba(0,0,0,0.2);}
  .member-card {border:2px solid #0077b6; padding:15px; border-radius:10px; display:inline-block; margin:10px 0;}
  input, select, textarea {width:100%; padding:8px; margin:5px 0; border-radius:5px; border:1px solid #ccc;}
  button {background:#0077b6; color:white; padding:10px; border:none; border-radius:5px; cursor:pointer;}
  button:hover {background:#023e8a;}
  .product {border:1px solid #ccc; padding:10px; border-radius:10px; margin:10px 0; display:flex; gap:15px;}
  .product img {width:100px; height:100px; object-fit:cover; border-radius:5px;}
  .calendar {display:grid; grid-template-columns:repeat(7,1fr); gap:5px; text-align:center;}
  .calendar div {background:white; padding:10px; border-radius:5px; box-shadow:0 1px 3px rgba(0,0,0,0.2);}
</style>
</head>
<body>

<header>
  <h1>A la Vuelta - Intercambios y Segunda Mano</h1>
</header>

<nav>
  <a href="#inicio">Inicio</a>
  <a href="#catalogo">Catálogo</a>
  <a href="#registro">Registro / Membresía</a>
  <a href="#calendario">Calendario</a>
  <a href="#impacto">Impacto Estimado</a>
</nav>

<section id="inicio">
  <h2>Bienvenido a A la Vuelta</h2>
  <p>Esta página te permite intercambiar, vender o donar productos de segunda mano. Regístrate y empieza a formar parte de nuestra comunidad.</p>
</section>

<section id="registro">
  <h2>Registro de Usuario</h2>
  <form id="formRegistro">
    <input type="text" id="nombre" placeholder="Nombre completo" required>
    <input type="email" id="email" placeholder="Correo electrónico" required>
    <input type="password" id="password" placeholder="Contraseña" required>
    <select id="tipoUsuario">
      <option value="socio">Socio Demo</option>
      <option value="visitante">Visitante</option>
    </select>
    <button type="submit">Registrarse</button>
  </form>
  <div id="tarjetaMiembro" class="member-card" style="display:none;"></div>
</section>

<section id="subirProducto">
  <h2>Subir Producto o Servicio</h2>
  <form id="formProducto">
    <input type="text" id="nombreProducto" placeholder="Nombre del producto/servicio" required>
    <textarea id="descProducto" placeholder="Descripción"></textarea>
    <select id="tipoProducto">
      <option value="venta">Venta</option>
      <option value="donacion">Donación</option>
      <option value="intercambio">Intercambio</option>
    </select>
    <input type="file" id="imagenProducto" accept="image/*" required>
    <button type="submit">Subir Producto</button>
  </form>
</section>

<section id="catalogo">
  <h2>Catálogo</h2>
  <div id="productos"></div>
</section>

<section id="calendario">
  <h2>Calendario de Promociones y Eventos</h2>
  <div class="calendar" id="calendar"></div>
</section>

<section id="impacto">
  <h2>Impacto Estimado</h2>
  <p>Mantener la sección tal como está actualmente.</p>
</section>

<script>
  // Registro de usuario
  const formRegistro = document.getElementById('formRegistro');
  const tarjetaMiembro = document.getElementById('tarjetaMiembro');
  
  formRegistro.addEventListener('submit', e => {
    e.preventDefault();
    const nombre = document.getElementById('nombre').value;
    const email = document.getElementById('email').value;
    const tipo = document.getElementById('tipoUsuario').value;
    const usuario = {nombre,email,tipo};
    localStorage.setItem('usuario', JSON.stringify(usuario));
    mostrarTarjeta(usuario);
    formRegistro.reset();
  });

  function mostrarTarjeta(usuario){
    tarjetaMiembro.style.display='block';
    tarjetaMiembro.innerHTML = `<h3>Tarjeta de Miembro</h3>
      <p>Nombre: ${usuario.nombre}</p>
      <p>Tipo: ${usuario.tipo}</p>`;
  }

  // Subir productos
  const formProducto = document.getElementById('formProducto');
  const productosDiv = document.getElementById('productos');

  let productos = [];

  formProducto.addEventListener('submit', e => {
    e.preventDefault();
    const nombre = document.getElementById('nombreProducto').value;
    const desc = document.getElementById('descProducto').value;
    const tipo = document.getElementById('tipoProducto').value;
    const imagenFile = document.getElementById('imagenProducto').files[0];
    
    const reader = new FileReader();
    reader.onload = function(){
      const imagen = reader.result;
      const producto = {nombre,desc,tipo,imagen};
      productos.push(producto);
      mostrarProductos();
      formProducto.reset();
    }
    reader.readAsDataURL(imagenFile);
  });

  function mostrarProductos(){
    productosDiv.innerHTML = '';
    productos.forEach(p => {
      const div = document.createElement('div');
      div.className='product';
      div.innerHTML = `<img src="${p.imagen}" alt="${p.nombre}"><div>
        <h4>${p.nombre}</h4>
        <p>${p.desc}</p>
        <p>Tipo: ${p.tipo}</p>
      </div>`;
      productosDiv.appendChild(div);
    });
  }

  // Calendario básico
  const calendar = document.getElementById('calendar');
  const dias = ['Lun','Mar','Mié','Jue','Vie','Sáb','Dom'];
  for(let i=1;i<=30;i++){
    const dia = document.createElement('div');
    dia.textContent = i;
    calendar.appendChild(dia);
  }

</script>

</body>
</html>
