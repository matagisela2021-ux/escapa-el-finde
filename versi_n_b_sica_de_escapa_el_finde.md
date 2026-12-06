<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escapa el Finde - Versión Básica</title>
    <style>
        :root {
            --primary-color: #2e7d32;
            --primary-dark: #1b5e20;
            --secondary-color: #f4f6f8;
            --card-bg: #ffffff;
            --text-color: #333333;
            --accent-color: #ff9800;
            --border-color: #e0e0e0;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--secondary-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        .container {
            max-width: 900px;
            margin: 1.5rem auto;
            padding: 0 1rem;
        }

        header {
            background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
            color: white;
            border-radius: 12px;
            padding: 1.5rem;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 1.5rem;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            margin-bottom: 1.5rem;
        }

        .header-map {
            flex: 1;
            min-width: 180px;
            height: 140px;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            background: white;
        }

        .header-map img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .header-info {
            flex: 2;
            min-width: 260px;
            text-align: center;
        }

        .header-info h1 {
            margin: 0 0 0.4rem 0;
            font-size: 2.2rem;
            letter-spacing: 1px;
        }

        .header-info p {
            margin: 0 0 1rem 0;
            font-size: 1.1rem;
            opacity: 0.95;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 1.5rem;
            box-shadow: 0 2px 5px rgba(0,0,0,0.08);
            margin-bottom: 1.5rem;
        }

        h2 {
            color: var(--primary-color);
            margin-top: 0;
            border-bottom: 2px solid var(--secondary-color);
            padding-bottom: 0.5rem;
        }

        nav {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 10px;
            padding-bottom: 1rem;
            border-bottom: 2px solid var(--secondary-color);
            margin-bottom: 1.2rem;
        }

        nav a {
            color: var(--primary-color);
            text-decoration: none;
            font-weight: 700;
            padding: 0.4rem 0.8rem;
            border-radius: 6px;
            transition: background-color 0.2s;
        }

        nav a:hover {
            background-color: #e8f5e9;
        }

        .btn-advanced {
            color: #e65100 !important;
        }
        .btn-advanced:hover {
            background-color: #fff3e0 !important;
        }

        footer {
            text-align: center;
            padding: 1.2rem;
            background-color: #263238;
            color: white;
            border-radius: 12px;
            margin-top: 1.5rem;
            font-weight: 500;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <div class="header-map">
                <img src="mapa-Aragon.jpg" alt="Mapa geográfico de Aragón">
            </div>
            <div class="header-info">
                <h1>ESCAPA EL FINDE</h1>
                <p>Tu próxima ruta en Aragón, a un clic y al día.</p>
            </div>
        </header>

        <div class="card">
            <nav>
                <a href="#buscador">Buscador de rutas</a>
                <a href="#estado">Estado del camino</a>
                <a href="#ficha">Ficha y Calendario</a>
                <a href="index-ia.html" class="btn-advanced">Ver versión avanzada</a>
            </nav>
            <div style="text-align: center; max-width: 700px; margin: 0 auto;">
                <p><strong>Planifica tu escapada de un día por Aragón (Versión Básica).</strong></p>
                <p>Página principal informativa dirigida a senderistas y familias para descubrir rutas de interés natural en las tres provincias aragonesas.</p>
            </div>
        </div>

        <div class="card" id="buscador">
            <h2>Buscador y filtro de rutas</h2>
            <p>Selecciona la provincia deseada para consultar las excursiones disponibles:</p>
            <ul>
                <li><strong>Huesca:</strong> Rutas de alta montaña y Pirineos.</li>
                <li><strong>Zaragoza:</strong> Senderos de ribera, estepas y prepirineo.</li>
                <li><strong>Teruel:</strong> Excursiones por la sierra de Albarracín y Maestrazgo.</li>
            </ul>
        </div>

        <div class="card" id="estado">
            <h2>Estado del camino</h2>
            <p>Consulta las últimas valoraciones de la comunidad sobre las condiciones de los senderos, presencia de agua en fuentes y estado general de las rutas.</p>
        </div>

        <div class="card" id="ficha">
            <h2>Ficha detallada y calendario</h2>
            <p>Información de distancia, duración estimada, perfil de desnivel y predicción meteorológica para planificar con seguridad tu jornada al aire libre.</p>
        </div>

        <footer>
            Gisela - B2H | Escapa el Finde (Versión Básica)
        </footer>
    </div>

</body>
</html>