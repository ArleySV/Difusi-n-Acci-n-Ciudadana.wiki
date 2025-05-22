
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Acción Ciudadana</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f4f8; /* Light blue-gray background */
        }
        .card {
            background-color: #ffffff;
            border-radius: 1.5rem; /* More rounded corners */
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08); /* Stronger shadow */
            padding: 1.5rem;
            margin: 1rem;
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            transition: transform 0.2s ease-in-out;
        }
        .card:hover {
            transform: translateY(-5px);
        }
        .icon-container {
            background-color: #e0f2fe; /* Lighter blue for icon background */
            border-radius: 9999px; /* Full circle */
            padding: 1rem;
            margin-bottom: 1rem;
            display: flex;
            justify-content: center;
            align-items: center;
            width: 4rem; /* Fixed size for icons */
            height: 4rem;
        }
        .icon-container svg {
            width: 2.5rem;
            height: 2.5rem;
            color: #2563eb; /* Blue color for icons */
        }
        .section-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: #1e3a8a; /* Darker blue for titles */
            margin-bottom: 1rem;
        }
        .section-text {
            color: #374151; /* Dark gray for text */
            font-size: 1rem;
            line-height: 1.6;
        }
    </style>
</head>
<body class="p-4 md:p-8">

    <div class="max-w-6xl mx-auto bg-white rounded-3xl shadow-xl p-6 md:p-10 lg:p-12">
        <h1 class="text-3xl md:text-4xl font-extrabold text-center text-blue-800 mb-8 md:mb-12">
            Infografía: Acción Ciudadana para Mejorar Vías en Arauquita
        </h1>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.305 3.254 1.907 3.254h12.18c1.602 0 2.773-1.754 1.907-3.254L13.18 2.25c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z" />
                    </svg>
                </div>
                <h2 class="section-title">Problema Identificado</h2>
                <p class="section-text">Mal estado de las vías e infraestructura vial en las veredas Filipinas y El Camping, Arauquita, Arauca.</p>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3.001.543M12 6.042V3.75m0 2.292c0 1.123.389 2.228 1.093 3.112m-6.235 9.291A8.962 8.962 0 0112 18a8.962 8.962 0 005.145-1.897M12 18v3.75m0-3.75c-1.123 0-2.228-.389-3.112-1.093m0 0a3.75 3.75 0 10-4.244-4.243m4.243 4.243L9.885 10.61M14.09 10.61L9.885 14.815m10.243-.243a3.75 3.75 0 10-4.243-4.244m4.244 4.243L14.09 10.61M14.09 10.61a3.75 3.75 0 00-4.243 4.243M1.5 10.5h16.5M7.5 14.25h7.5" />
                    </svg>
                </div>
                <h2 class="section-title">ODS Afectados</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>ODS 9: Industria, innovación e infraestructura (meta 9.1)</li>
                    <li>ODS 11: Ciudades y comunidades sostenibles (meta 11.2)</li>
                    <li>ODS 16: Paz, justicia e instituciones sólidas (meta 16.5)</li>
                </ul>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9.004 9.004 0 008.716-6.747M12 21a9.004 9.004 0 01-8.716-6.747M12 21v-4.75m0 0V7.5m0 4.75a2.25 2.25 0 00-2.25 2.25H9.75m0 0a2.25 2.25 0 01-2.25-2.25V7.5m0 0a2.25 2.25 0 00-2.25-2.25H3.75m0 0A2.25 2.25 0 016 3h12c1.006 0 1.933.52 2.416 1.328m-4.685 1.547a2.25 2.25 0 00-2.25 2.25v2.25m0 0a2.25 2.25 0 01-2.25 2.25H9.75m0 0a2.25 2.25 0 00-2.25 2.25v2.25m0 0a2.25 2.25 0 01-2.25 2.25H3.75" />
                    </svg>
                </div>
                <h2 class="section-title">Contexto</h2>
                <p class="section-text">La problemática se agrava en invierno, dificultando el transporte de ganado y queso, afectando el desarrollo económico y social de la región.</p>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M18 18.75c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM12 18.75c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM6 18.75c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM18 10.5c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM12 10.5c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM6 10.5c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM18 3c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM12 3c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999zM6 3c-.276 0-.5-.447-.5-.999 0-.553.224-1 .5-1s.5.447.5 1c0 .552-.224.999-.5.999z" />
                    </svg>
                </div>
                <h2 class="section-title">Actores Afectados</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>Comunidad rural (finqueros, ganaderos, quesera)</li>
                    <li>Familias y pequeños comerciantes</li>
                </ul>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17L17.25 21A2.25 2.25 0 0021 17.25l-5.82-5.82m-.997-5.997L10.5 2.25H2.25c-.621 0-1.125.504-1.125 1.125v11.25c0 .621.504 1.125 1.125 1.125h9.438c.376 0 .747-.116 1.06-.34l.322-.23c.414-.292.895-.44 1.38-.34l.2.045 2.12.472a.75.75 0 00.98-.53l.546-2.178a.75.75 0 00-.53-.98l-2.178-.546Z" />
                    </svg>
                </div>
                <h2 class="section-title">Acción Ciudadana Realizada</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>Mantenimiento de vías: limpieza de cunetas, relleno de puntos críticos, reparación de puente.</li>
                    <li>Socialización.</li>
                    <li>Herramientas: guadaña, pala y machetes.</li>
                </ul>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                </div>
                <h2 class="section-title">Desarrollo de la Acción</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>Limpieza de cunetas (aprox. 2.20 km).</li>
                    <li>Relleno con piedra de tramos inundados.</li>
                    <li>Relleno de piedra a estructura del puente descubieta.</li>
                </ul>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125l.325 1.353L7.5 15.75m0 0l-.75 1.087C6.109 17.75 4.996 19.25 3 19.25H2.25c-1.03 0-1.9.9-1.9 2s.87 2 1.9 2h.75c2.004 0 3.117-1.5 3.75-2.563l.75-1.087zM12 15.75l-.75 1.087C10.891 17.75 9.778 19.25 7.75 19.25H6.25c-1.03 0-1.9.9-1.9 2s.87 2 1.9 2h1.5c2.004 0 3.117-1.5 3.75-2.563l.75-1.087zM21 15.75l-.75 1.087C19.891 17.75 18.778 19.25 16.75 19.25H15.25c-1.03 0-1.9.9-1.9 2s.87 2 1.9 2h1.5c2.004 0 3.117-1.5 3.75-2.563l.75-1.087zM12 3.125l.325 1.353L16.5 5.75m0 0l-.75 1.087C15.109 7.75 13.996 9.25 12 9.25H11.25c-1.03 0-1.9.9-1.9 2s.87 2 1.9 2h.75c2.004 0 3.117-1.5 3.75-2.563l.75-1.087zM21 3.125l.325 1.353L25.5 5.75m0 0l-.75 1.087C24.109 7.75 22.996 9.25 21 9.25H20.25c-1.03 0-1.9.9-1.9 2s.87 2 1.9 2h.75c2.004 0 3.117-1.5 3.75-2.563l.75-1.087z" />
                    </svg>
                </div>
                <h2 class="section-title">Resultados y Conclusiones</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>Acción positiva que motiva a tratar el tema en la junta de acción comunal.</li>
                    <li>Fomenta la participación ciudadana.</li>
                    <li>La iniciativa, aunque pequeña, es una manifestación de ciudadanía activa.</li>
                </ul>
            </div>

            <div class="card">
                <div class="icon-container">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                    </svg>
                </div>
                <h2 class="section-title">Valores Éticos</h2>
                <ul class="list-disc list-inside text-left section-text">
                    <li>Transparencia y honestidad.</li>
                    <li>Solidaridad y cooperación.</li>
                    <li>Responsabilidad (estado y ciudadanía).</li>
                </ul>
            </div>

        </div>

        <div class="mt-12 text-center">
            <h2 class="section-title text-blue-800">Reflexión Final</h2>
            <p class="section-text max-w-2xl mx-auto">
                “No podemos permitir que la indiferencia o el miedo nos paralicen.”Este esfuerzo es una muestra de participación ciudadana activa, desde lo local, construyendo dignidad comunitaria, porque la transformación empieza por nosotros..
            </p>
        </div>

    </div>

</body>
</html>