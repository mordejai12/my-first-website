html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tuti Regalos | Regalos Corporativos y Promocionales</title>

<style>
html
<!-- AGREGA ESTO DENTRO DE <style> -->

.descripcion-btn{
    width:100%;
    border:none;
    background:#007bff;
    color:white;
    padding:15px;
    cursor:pointer;
}

.descripcion-btn:hover{
    background:#0056b3;
}

.descripcion{
    display:none;
    padding:10px;
    background:#eef5ff;
    text-align:left;
}



<!-- REEMPLAZA TODA TU SECCIÓN <section class="catalogo"> POR ESTA -->

<section class="catalogo">

    <div class="card">
        <img src="producto1.jpg" alt="Mug Corporativo">
        <h3>Mug Corporativo</h3>
        <p>Personalizable con logo.</p>

        <button class="descripcion-btn" onclick="mostrarDescripcion('desc1')">
            Ver Descripción
        </button>

        <div class="descripcion" id="desc1">
            Mug corporativo ideal para empresas, eventos y regalos promocionales.
            Puede personalizarse con logos, nombres o diseños exclusivos.
        </div>

        <button>Solicitar Cotización</button>
    </div>

    <div class="card">
        <img src="botella1.jpeg" alt="Botella Térmica">
        <h3>Botella Térmica</h3>
        <p>Ideal para empresas y eventos.</p>

        <button class="descripcion-btn" onclick="mostrarDescripcion('desc2')">
            Ver Descripción
        </button>

        <div class="descripcion" id="desc2">
            Botella térmica reutilizable que mantiene bebidas calientes o frías
            durante varias horas. Perfecta para regalos corporativos.
        </div>

        <button>Solicitar Cotización</button>
    </div>

    <div class="card">
        <img src="producto3.jpg" alt="Agenda Ejecutiva">
        <h3>Agenda Ejecutiva</h3>
        <p>Personalización premium.</p>

        <button class="descripcion-btn" onclick="mostrarDescripcion('desc3')">
            Ver Descripción
        </button>

        <div class="descripcion" id="desc3">
            Agenda de alta calidad para ejecutivos y profesionales.
            Disponible con impresión o grabado personalizado.
        </div>

        <button>Solicitar Cotización</button>
    </div>

    <div class="card">
        <img src="producto4.jpg" alt="Bolso Promocional">
        <h3>Bolso Promocional</h3>
        <p>Diversos colores y tamaños.</p>

        <button class="descripcion-btn" onclick="mostrarDescripcion('desc4')">
            Ver Descripción
        </button>

        <div class="descripcion" id="desc4">
            Bolso promocional resistente y reutilizable, ideal para eventos,
            campañas publicitarias y regalos corporativos.
        </div>

        <button>Solicitar Cotización</button>
    </div>

    <div class="card">
        <img src="producto5.jpg" alt="Producto Promocional">
        <h3>Producto Promocional</h3>
        <p>Excelente opción para empresas.</p>

        <button class="descripcion-btn" onclick="mostrarDescripcion('desc5')">
            Ver Descripción
        </button>

        <div class="descripcion" id="desc5">
            Producto promocional personalizable para fortalecer la imagen de tu
            empresa y sorprender a clientes y colaboradores.
        </div>

        <button>Solicitar Cotización</button>
    </div>

</section>



<!-- PEGA ESTO JUSTO ANTES DE </body> -->

<script>

function mostrarDescripcion(id){

    let texto = document.getElementById(id);

    if(texto.style.display === "block"){
        texto.style.display = "none";
    }
    else{
        texto.style.display = "block";
    }

}

</script>


*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background-image:
    linear-gradient(rgba(255,255,255,0.7),
    rgba(255,255,255,0.7)),
    url("logo.png");

    background-repeat:no-repeat;
    background-size:cover;
    background-position:center;
    background-attachment:fixed;
}

header{
    position:fixed;
    top:0;
    width:100%;
    background:white;
    box-shadow:0 2px 10px rgba(0,0,0,.2);
    z-index:1000;
    padding:15px;
    text-align:center;
}

header h1{
    color:#d62828;
}

nav{
    margin-top:10px;
}

nav a{
    text-decoration:none;
    color:black;
    margin:0 15px;
    font-weight:bold;
}

.hero{
    height:90vh;
    background:url("banner.jpg");
    background-size:cover;
    background-position:center;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    color:white;
}

.hero div{
    background:rgba(0,0,0,.6);
    padding:30px;
    border-radius:15px;
}

.hero h2{
    font-size:50px;
}

.hero p{
    font-size:24px;
}

main{
    margin-top:80px;
}

.section-title{
    text-align:center;
    margin:50px 0 20px;
    color:#d62828;
}

.catalogo{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:25px;
    padding:20px;
}

.card{
    background:white;
    width:300px;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 0 10px rgba(0,0,0,.2);
    transition:.3s;
}

.card:hover{
    transform:scale(1.03);
}

.card img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.card h3{
    padding:10px;
}

.card p{
    padding:0 10px 10px;
}

.card button{
    width:100%;
    border:none;
    background:#007bff;
    color:white;
    padding:15px;
    cursor:pointer;
}


.contacto{
    background:white;
    width:80%;
    margin:50px auto;
    padding:30px;
    text-align:center;
    border-radius:15px;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:20px;
}

</style>
</head>

<body>

<header>
    <h1>TUTI REGALOS</h1>

    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#catalogo">Catálogo</a>
        <a href="#contacto">Contacto</a>
    </nav>
</header>

<section class="hero" id="inicio">
    <div>
        <h2>Tuti Regalos</h2>
        <p>Regalos corporativos, promocionales y personalizados</p>
    </div>
</section>

<main>

<h2 class="section-title" id="catalogo">Catálogo Destacado</h2>

<section class="catalogo">

    <div class="card">
        <img src=mug.jpeg alt="Mug Corporativo">
        <h3>Mug Corporativo</h3>
        <p>Personalizable con logo.</p>

        <button>Más información</button>

        <p style="padding:10px;">
            Mug corporativo ideal para empresas, ferias y eventos. Puede
            personalizarse con logos, nombres y diseños exclusivos para tu marca.
        </p>
    </div>

    <div class="card">
        <img src="botella1.jpeg" alt="Botella Térmica">
        <h3>Botella Térmica</h3>
        <p>Ideal para empresas y eventos.</p>

        <button>Más información</button>

        <p style="padding:10px;">
            Mantiene bebidas calientes o frías durante horas. Perfecta para
            regalos corporativos y promociones empresariales.
        </p>
    </div>


    <div class="card">
        <img src=bolso.jpeg alt="Bolso Promocional">
        <h3>Bolso Promocional</h3>
        <p>Diversos colores y tamaños.</p>

        <button>Más información</button>

        <p style="padding:10px;">
            Bolso resistente y reutilizable para campañas promocionales,
            eventos corporativos y publicidad de marca.
        </p>
    </div>



</section>

<section class="contacto" id="contacto">

    <h2>Contacto</h2>

    <p>📞 +56 9 6307 3744</p>
    <p>📧 laurazelen@gmail.com</p>
    <p>📍 Ñuñoa, Santiago de Chile</p>

</section>
</main>

<footer>
    © 2026 Tuti Regalos - Todos los derechos reservados.
</footer>

</body>
</html>
