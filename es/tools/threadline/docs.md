---
layout: default
title: "Guía de Usuario de Threadline y Documentación del Protocolo CPU"
subtitle: "La capa CPU de The Engineering Protocol Stack"
description: "Guía completa y referencia de Threadline v1.4.1: captura, decide, prioriza, planifica tu día y gestiona tu capacidad como líder de ingeniería."
needs_tools: true
permalink: /es/tools/threadline/docs/
lang: es
alt_lang_url: /tools/threadline/docs/
---

<div class="docs-wrap">
  <header class="docs-header">
    <div class="docs-meta">
      <span class="badge">App v1.4.1</span>
      <span class="badge">Arquitectura de la capa CPU</span>
      <span>Publicado para <a href="https://engineeringprotocolstack.com">The Engineering Protocol Stack</a></span>
    </div>
    <h1>Guía de Usuario y Documentación de Threadline</h1>
    <div class="docs-subtitle">Gestionar la atención, la capacidad y la ejecución como líder de ingeniería</div>
    <p>Threadline es la <strong>capa CPU</strong> de <em>The Engineering Protocol Stack</em> hecha software. Convierte los protocolos personales del libro (la recopilación, el procesado de la bandeja de entrada, la Matriz de Eisenhower, la agrupación por contexto, los bloques de enfoque y las revisiones periódicas) en una aplicación de escritorio rápida y local-first.</p>
    <p><em>Threadline está disponible en español, inglés y catalán y sigue el idioma del sistema; puedes cambiarlo en Ajustes → General → Idioma. Esta guía cita las etiquetas de la interfaz en español. Las capturas de pantalla muestran la interfaz en inglés. Los títulos de los capítulos del libro se conservan en su idioma original.</em></p>
  </header>

  <div class="docs-layout">
    <!-- Sticky Navigation Sidebar -->
    <aside class="docs-sidebar">
      <div class="docs-nav-group">
        <div class="docs-nav-title">Fundamentos</div>
        <ul class="docs-nav-list">
          <li><a href="#the-cpu-layer">El modelo de la capa CPU</a></li>
          <li><a href="#trustline">Threadline y Trustline</a></li>
          <li><a href="#layer-check">Diagnóstico de la capa CPU</a></li>
          <li><a href="#first-run">Primer arranque e incorporación</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Captura y navegación</div>
        <ul class="docs-nav-list">
          <li><a href="#capture">Captura rápida desde cualquier lugar</a></li>
          <li><a href="#command-palette">Paleta de comandos</a></li>
          <li><a href="#tray">Panel de la bandeja del sistema</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Ejecución diaria</div>
        <ul class="docs-nav-list">
          <li><a href="#today">Hoy y prioridades diarias</a></li>
          <li><a href="#daily-kickoff">Arranque del día</a></li>
          <li><a href="#plan-your-day">Planifica tu día</a></li>
          <li><a href="#focus-blocks">Bloques de enfoque (Pomodoro)</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Procesado y enrutado</div>
        <ul class="docs-nav-list">
          <li><a href="#inbox">Entradas y modo de proceso</a></li>
          <li><a href="#connectors">Conectores: fuentes de carpeta</a></li>
          <li><a href="#process-suggestions">Procesar con sugerencias</a></li>
          <li><a href="#decision-flow">El flujo de decisión del libro</a></li>
          <li><a href="#calendar-handoff">Trabajo con fecha y el calendario</a></li>
          <li><a href="#matrix">La Matriz de Eisenhower</a></li>
          <li><a href="#next-actions">Próximas acciones y contextos</a></li>
          <li><a href="#waiting-for">En espera y seguimientos</a></li>
          <li><a href="#projects">Proyectos</a></li>
          <li><a href="#scheduled">Vista Programado</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Revisiones y mantenimiento</div>
        <ul class="docs-nav-list">
          <li><a href="#review-daily">Revisión diaria (cierre)</a></li>
          <li><a href="#review-weekly">Revisión semanal (puesta a punto)</a></li>
          <li><a href="#review-monthly">Migración mensual</a></li>
          <li><a href="#stats">Estadísticas</a></li>
          <li><a href="#trash">Papelera y recuperación</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Coach de IA y ediciones</div>
        <ul class="docs-nav-list">
          <li><a href="#coach">El coach de IA</a></li>
          <li><a href="#editions">Free, Pro y prueba</a></li>
        </ul>
      </div>

      <div class="docs-nav-group">
        <div class="docs-nav-title">Referencia del sistema</div>
        <ul class="docs-nav-list">
          <li><a href="#settings">Referencia de ajustes</a></li>
          <li><a href="#calendar-feeds">Feeds de calendario</a></li>
          <li><a href="#data-backup">Datos, copias e importación</a></li>
          <li><a href="#journal">Diario de planificación</a></li>
          <li><a href="#updates">Actualizaciones</a></li>
          <li><a href="#keyboard-shortcuts">Atajos de teclado</a></li>
        </ul>
      </div>
    </aside>

    <!-- Main Content Area -->
    <article class="docs-body">

      <!-- SECTION: THE CPU LAYER -->
      <section id="the-cpu-layer" class="docs-section">
        <h2>🧠 La capa CPU: gestionarte a ti mismo</h2>
        <p>En <em>The Engineering Protocol Stack</em>, el lado humano del liderazgo de ingeniería se organiza en tres capas: <strong>CPU</strong> (gestionarte a ti mismo), <strong>LAN</strong> (gestionar a tu equipo y tus relaciones cercanas) y <strong>WAN</strong> (gestionar a través de la organización, con directivos y socios externos). Threadline cubre la primera.</p>

        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Task Switching</div>
          <p><em>"You can't multitask because you have only one processor, your brain."</em></p>
          <p><em>"Our mind is for having ideas, not holding them."</em> — David Allen, citado en <em>Task Manager</em>, Collection.</p>
        </div>

        <p>Tres ideas de la Parte I dan forma al funcionamiento de la aplicación:</p>

        <ol>
          <li><strong>Cambiar de tarea tiene un coste.</strong> El libro cita un estudio de la Universidad de California, Irvine: <em>"it takes 23 minutes and 15 seconds to get back to a task after an interruption on average."</em> (<em>Task Manager</em>, Divide your time into slices.) Threadline mantiene separadas la captura y la ejecución para que una idea nueva nunca te obligue a cambiar de tarea.</li>
          <li><strong>La memoria de trabajo es un mal almacén.</strong> El capítulo <em>RAM, Your Memory</em> recorre seis ilusiones de la memoria: la atención, la memoria, la confianza, el conocimiento, la causa y el potencial. La respuesta es un lugar externo y fiable para cada compromiso. Threadline es ese lugar.</li>
          <li><strong>El tiempo es finito.</strong> <em>Process Organization</em> arranca con unos 30.000 lingotes de oro, uno gastado cada día. Su lección: <em>"it is never about the amount of time, but the quality of the time"</em>. Las revisiones, la Matriz y los bloques de enfoque existen para proteger esa calidad.</li>
        </ol>

        <p>Threadline es una herramienta construida sobre el libro, no un sustituto de él. Cuando la aplicación hace algo que el libro no describe, esta guía lo dice. Cuando el libro y la aplicación difieren, el libro enuncia la idea y la guía describe lo que la aplicación hace en realidad.</p>

        <h3 id="trustline">Cómo se relaciona Threadline con Trustline</h3>
        <p>Threadline cubre la capa CPU; su compañera, <a href="{{ '/es/tools/trustline/' | relative_url }}">Trustline</a>, cubre la capa LAN: one-to-ones, confianza, carreras profesionales y equipos. Threadline protege tu atención; Trustline protege tus relaciones. Las dos aplicaciones no comparten proceso, base de datos ni llamada de red. Su único puente es una carpeta: Trustline escribe allí las tareas que asumes en los one-to-ones como archivos Markdown sencillos, y Threadline lee esa carpeta como un <a href="#connectors-setup">conector de carpeta</a>, de modo que cada compromiso llega a tus Entradas listo para el modo Process. Un compromiso hecho en la capa LAN se cumple en la capa CPU. Consulta <a href="{{ '/es/tools/trustline/docs/#settings-handoff' | relative_url }}">Threadline hand-off</a> en la guía de Trustline.</p>

        <h3 id="layer-check">El diagnóstico de la capa CPU</h3>
        <p>El capítulo <em>Layer check: CPU</em> ofrece ocho afirmaciones como <em>"a quick diagnostic, not as a scorecard."</em> Úsalas para valorar la salud de tu sistema operativo personal. (Las afirmaciones se reproducen tal como aparecen en el libro, en inglés.)</p>

        <ul class="check-list">
          <li>I have one trusted place where I capture tasks before they compete for my attention.</li>
          <li>I can explain how I choose what to work on today, this week, and later.</li>
          <li>I protect uninterrupted time for work that requires concentration.</li>
          <li>I do not rely on working memory to remember commitments, decisions, or follow-ups.</li>
          <li>I have a simple review routine that keeps my task system current.</li>
          <li>I know which information I need to learn now and what I can deliberately ignore.</li>
          <li>I have a way to turn useful notes, decisions, and lessons into material I can find again.</li>
          <li>My personal system reduces friction instead of becoming another job to maintain.</li>
        </ul>
        <p>Si varias respuestas son "todavía no", el libro aconseja: <em>"start with the smallest useful protocol: capture tasks in one place, protect one focus block, or establish a weekly review."</em> Esos tres protocolos se corresponden con la Captura rápida, un bloque de enfoque y la Revisión semanal que se describen más abajo.</p>
      </section>

      <!-- SECTION: FIRST RUN & ONBOARDING -->
      <section id="first-run" class="docs-section">
        <h2>🚀 Primer arranque e incorporación</h2>
        <p>Threadline es <strong>local-first</strong>. No hay cuenta, ni inicio de sesión, ni telemetría. Tus elementos, notas, planes y revisiones viven en un archivo SQLite en tu ordenador. La aplicación accede a la red solo para las funciones que activas: la búsqueda de actualizaciones, los feeds de calendario, el coach de IA y las comprobaciones de licencia. La lista completa está en la política de privacidad, en Ajustes → Acerca de.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Legal-eula-Max.png' | relative_url }}" alt="Acuerdo de licencia de Threadline mostrado en el primer arranque">
          <figcaption>El acuerdo de licencia del primer arranque. Pulsa Aceptar para continuar; Salir cierra sin usar la aplicación.</figcaption>
        </figure>

        <h3>El recorrido de incorporación en 4 pasos</h3>
        <p>Tras el acuerdo, un breve recorrido presenta el ciclo de trabajo. <kbd>Enter</kbd> avanza, las teclas de flecha se mueven entre las tres primeras pantallas y <kbd>Esc</kbd> omite el resto y termina con los ajustes por defecto.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Onboarding-step-1-capture-Max.png' | relative_url }}" alt="Incorporación, paso 1: Captura todo">
          <figcaption>Paso 1 — Captura todo: nada se pierde. En el momento en que surge una idea, captúrala y ya la ordenarás después.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Onboarding-step-2-decide-once-Max.png' | relative_url }}" alt="Incorporación, paso 2: Decide una vez">
          <figcaption>Paso 2 — Decide una vez: cada elemento se convierte en una acción: Hacer, Delegar, Programar, Referencia o Descartar. Decide una vez y sigue adelante.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Onboarding-step-3-plan-three-Max.png' | relative_url }}" alt="Incorporación, paso 3: Planifica tres">
          <figcaption>Paso 3 — Planifica tres: elige tres prioridades cada mañana. Esa es tu señal entre el ruido.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Onboarding-step-4-setup-Max.png' | relative_url }}" alt="Incorporación, paso 4: Configura Threadline">
          <figcaption>Paso 4 — Configura Threadline: confirma el atajo de captura, el horario laboral, el idioma y el tema. Una casilla opcional añade cinco elementos de ejemplo para que practiques el procesado de inmediato.</figcaption>
        </figure>
      </section>

      <!-- SECTION: FAST CAPTURE & COMMAND PALETTE -->
      <section id="capture" class="docs-section">
        <h2>⚡ Captura rápida desde cualquier lugar</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Step Four; Personal Knowledge Management — Capture without friction</div>
          <p><em>"The separation between collect and process is crucial."</em></p>
          <p><em>"A capture system you have to think about while using it is a capture system you'll stop using within a week. Optimize for zero friction first, structure second."</em></p>
        </div>

        <p>El atajo global es <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> en macOS y <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd> en Windows y Linux. Puedes cambiarlo en Ajustes → Captura. Si otra aplicación ya usa esa combinación, Threadline abre esa pestaña con un aviso para que elijas otra. El atajo hace flotar una pequeña ventana de captura sobre lo que estés usando y después te devuelve a ello.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Quick-Capture-empty-input-Max.png' | relative_url }}" alt="Ventana flotante de Captura rápida lista para escribir">
          <figcaption>La ventana de Captura rápida: un solo campo, nada que decidir. Escribe la idea.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Quick-Capture-typed-thought-Max.png' | relative_url }}" alt="Captura rápida con una idea escrita lista para guardar">
          <figcaption>Pulsa <kbd>Enter</kbd> para guardar y cerrar. <kbd>Shift</kbd> + <kbd>Enter</kbd> abre un campo de notas opcional. <kbd>Esc</kbd> cancela.</figcaption>
        </figure>

        <p>Dentro de la ventana principal, el botón <strong>Capturar</strong> de la barra lateral y la tecla <kbd>N</kbd> abren una barra de captura de una línea en la parte superior de la pantalla. En macOS, si concedes acceso de Accesibilidad, la ventana de captura puede rellenar de antemano el texto que tenías seleccionado en la otra aplicación. Cada captura llega a Entradas y registra de dónde procede: Manual, Atajo, Bandeja del sistema o Importado. Nada se clasifica en el momento de capturar.</p>

        <h3 id="command-palette">Paleta de comandos y búsqueda (<kbd>Cmd/Ctrl+K</kbd>)</h3>
        <p>Desde cualquier punto de la aplicación, <kbd>Cmd/Ctrl</kbd> + <kbd>K</kbd> abre la paleta. Hace dos cosas:</p>
        <ul>
          <li><strong>Diez comandos de navegación:</strong> Ir a Hoy, a las entradas, a la matriz, a siguiente, a en espera, a proyectos, a programado, a la papelera, a Algún día y a estadísticas. Revisión y Ajustes no están en la paleta; tienen los atajos <kbd>Cmd/Ctrl+R</kbd> y <kbd>Cmd/Ctrl+,</kbd>, y la barra lateral. Si pulsas un atajo de navegación con la paleta abierta, la paleta se cierra.</li>
          <li><strong>Búsqueda de elementos:</strong> escribe para buscar en títulos y notas en cualquier estado salvo descartado, de modo que también se encuentran los elementos terminados, de referencia y los del calendario.</li>
        </ul>
        <p>Usa <kbd>↑</kbd> / <kbd>↓</kbd> para moverte, <kbd>Enter</kbd> para ejecutar la entrada resaltada y <kbd>Esc</kbd> para cerrar. Al elegir un elemento, la aplicación salta a la pantalla que lo contiene: Entradas, Matriz (para las tareas activas), En espera o Programado. Un elemento en el calendario abre un pequeño panel en el mismo lugar (consulta <a href="#calendar-handoff">Trabajo con fecha y el calendario</a>). Los elementos terminados y de referencia no tienen pantalla propia, así que la paleta simplemente se cierra.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Command-palette-open.png' | relative_url }}" alt="Paleta de comandos abierta con los comandos de navegación">
          <figcaption>La paleta de comandos: los comandos de navegación, listos antes de que escribas.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Command-palette-search-results.png' | relative_url }}" alt="Resultados de búsqueda de la paleta de comandos con los elementos coincidentes">
          <figcaption>Resultados de búsqueda: primero los comandos coincidentes, después los elementos coincidentes.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Search-calendared-item.png' | relative_url }}" alt="Paleta de comandos mostrando un elemento en el calendario con Enviar de nuevo y Volver a la lista">
          <figcaption>Un elemento en el calendario hallado mediante la búsqueda: su franja horaria, Enviar de nuevo y, durante 24 horas, Volver a la lista.</figcaption>
        </figure>

        <h3>Ayuda</h3>
        <p>La barra fija de atajos de la parte inferior de la ventana muestra las teclas de la pantalla actual. En su extremo derecho, <strong>Ayuda</strong> (o la tecla <kbd>?</kbd>) abre esta guía en tu navegador.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Shell-keyboard-hint-bar.png' | relative_url }}" alt="Barra fija de atajos de teclado con el control Ayuda en su extremo derecho">
          <figcaption>La barra de atajos: las teclas que funcionan en esta pantalla, y Ayuda.</figcaption>
        </figure>

        <h3 id="tray">Panel de la bandeja del sistema</h3>
        <p>Haz clic en el icono de Threadline en la barra de menús de macOS o en la bandeja del sistema para abrir un pequeño panel. Ofrece Captura rápida (con tu atajo), Entradas con un contador en vivo, Big 3 de hoy, Iniciar bloque de enfoque (con tu duración por defecto), Abrir ventana principal, Preferencias, Buscar actualizaciones y Salir de Threadline. Con el panel abierto, <kbd>N</kbd>, <kbd>1</kbd>, <kbd>O</kbd>, <kbd>,</kbd> y <kbd>Q</kbd> ejecutan Captura rápida, Big 3 de hoy, Abrir ventana principal, Preferencias y Salir de Threadline. <kbd>Esc</kbd> lo cierra.</p>

        {% comment %}Tray popover figure hidden until it can be captured (the menu-bar icon was off screen during the 1.2 capture).{% endcomment %}
        {% comment %}
        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Tray-popover.png' | relative_url }}" alt="Tray popover listing capture, inbox, today, focus block and window actions">
          <figcaption>The tray popover: capture, inbox, focus and updates without opening the main window.</figcaption>
        </figure>
        {% endcomment %}
      </section>

      <!-- SECTION: TODAY & DAILY EXECUTION -->
      <section id="today" class="docs-section">
        <h2>☀️ Hoy y prioridades diarias</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Daily Planning</div>
          <p><em>"Spend time in preparation, and your time will have double value."</em></p>
          <p><em>"Every morning, spend a few minutes preparing your day. This is your Daily Log: a fresh entry for the current date, listing the tasks you plan to work on today."</em></p>
        </div>

        <p>La vista <strong>Hoy</strong> es tu cabina de mando. En la primera visita de un día sin plan, abre <a href="#plan-your-day">Planifica tu día</a>. Después muestra el plan: tu intención para el día, hasta tres prioridades, los seguimientos que vencen, los elementos programados para hoy, las victorias rápidas y los eventos de tu calendario de hoy en un panel lateral.</p>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: "Big 3"</div>
          <p>"Big 3" es el nombre propio que Threadline da a las prioridades del día, y el límite de tres es una decisión de diseño de la aplicación. No está en el libro, que pide un plan diario pero no fija ningún número. El razonamiento de la propia aplicación aparece en pantalla cuando eliges una cuarta: <em>Tres es un plan. Diez es una lista de deseos.</em> El límite del plan diario no es configurable.</p>
        </div>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-Max.png' | relative_url }}" alt="Vista Hoy con las prioridades Big 3, los seguimientos, las victorias rápidas y los eventos de hoy">
          <figcaption>La cabina Hoy: el Big 3 con su progreso, los seguimientos, el trabajo programado y los eventos de hoy de tus feeds de calendario.</figcaption>
        </figure>

        <p>Cada fila de prioridad ofrece <strong>Iniciar enfoque</strong>, <strong>Hecho</strong> y <strong>Quitar</strong>. Haz doble clic en una fila para editarla; haz clic derecho para abrir el menú del elemento. Cuando las tres están hechas, la aplicación sugiere la revisión diaria. La cabecera contiene los accesos a <strong>Arranque del día</strong> (<kbd>K</kbd>), <strong>Capturar</strong>, <strong>Cerrar el día</strong> (la Revisión diaria) y, mientras Entradas tenga elementos, <strong>Procesar</strong>.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-capture-bar-Max.png' | relative_url }}" alt="Barra de captura dentro de la aplicación en la vista Hoy">
          <figcaption>La barra de captura de la aplicación: añade una idea sin salir de la pantalla.</figcaption>
        </figure>

        <h3 id="daily-kickoff">El arranque del día</h3>
        <p>Pulsa <kbd>K</kbd> en Hoy, o usa el botón <strong>Arranque del día</strong>, para abrir un panel que lee la carga del día. Es una sugerencia, y <em>nada cambia hasta que decidas</em>. Muestra:</p>
        <ul>
          <li><strong>Capacidad:</strong> minutos planificados frente a minutos de tiempo libre, reuniones, elementos sin estimación y cuán fragmentado está el tiempo libre.</li>
          <li><strong>Big 3 sugerido:</strong> tomado solo del trabajo importante (Q1 y Q2). <strong>Usar como Big 3</strong> lo aplica; <kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd> hace lo mismo.</li>
          <li><strong>Orden sugerido</strong>, <strong>Podría salir de hoy</strong> (pasar a mañana, descartar o delegar), <strong>Elementos atascados</strong> y <strong>Victorias rápidas</strong>.</li>
        </ul>
        <p>Sin un coach Pro, el panel dice <em>Sugerencia basada en reglas</em>; con uno, dice <em>Escrito por tu coach de IA</em>. Consulta <a href="#coach">El coach de IA</a>.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-daily-kickoff.png' | relative_url }}" alt="Panel del arranque del día comparando el tiempo planificado con el tiempo libre">
          <figcaption>El arranque del día: los minutos planificados frente al tiempo libre que deja tu calendario. Si el plan no cabe, indica por cuánto.</figcaption>
        </figure>

        <h3 id="plan-your-day">Planifica tu día</h3>
        <p>Planifica tu día se abre solo la primera vez que visitas Hoy en un día determinado, y de nuevo desde <strong>Editar el plan</strong>. Tiene cinco pasos. <kbd>Enter</kbd> avanza, <kbd>Esc</kbd> retrocede y <strong>Omitir hoy</strong> deja el día sin planificar. El libro concede <em>"15-20 minutes"</em> a la planificación diaria (<em>Process Organization</em>, Daily Planning), y el flujo está pensado para terminar con holgura dentro de ese margen.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-your-day-step-1-unfinished.png' | relative_url }}" alt="Planifica tu día, paso 1: las tareas sin terminar de ayer">
          <figcaption>Paso 1 — Tareas sin terminar de ayer: reprograma cada una o déjala donde está.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-your-day-step-2-due-today.png' | relative_url }}" alt="Planifica tu día, paso 2: elementos que vencen hoy">
          <figcaption>Paso 2 — Vence hoy: los elementos programados para hoy y los seguimientos que han madurado. Con un coach, los seguimientos llegan en un orden sugerido.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-your-day-step-3-pick-priorities.png' | relative_url }}" alt="Planifica tu día, paso 3: elige hasta tres prioridades">
          <figcaption>Paso 3 — Elige hasta 3 prioridades. Aparece un aviso cuando el plan supera tu tiempo de concentración libre. Si no hay tareas activas entre las que elegir, el paso ofrece Procesar bandeja.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-your-day-step-4-focus-blocks.png' | relative_url }}" alt="Planifica tu día, paso 4: reserva bloques de enfoque y añádelos al calendario">
          <figcaption>Paso 4 — Bloques de concentración: las reuniones de hoy, una hora de inicio y una duración para cada prioridad, un aviso de solapamiento y <strong>Añadir al calendario</strong> para los bloques que reservaste.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-plan-your-day-step-5-intention.png' | relative_url }}" alt="Planifica tu día, paso 5: define una intención">
          <figcaption>Paso 5 — Define una intención: una línea para el día. Un coach puede sugerir una; <strong>Usar</strong> la copia, y no se guarda nada hasta que pulsas Finalizar.</figcaption>
        </figure>

        <p><strong>Añadir al calendario</strong> sigue lo definido en Ajustes → Calendarios. Con el calendario del sistema, abre en tu app de calendario predeterminada un único archivo <code>.ics</code> con los bloques de enfoque del día. Con Google Calendar o Outlook en la web, abre una página de evento rellenada de antemano por cada bloque reservado.</p>

        <h3 id="focus-blocks">Bloques de enfoque (el protocolo Pomodoro)</h3>
        <div class="protocol-box amber">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Divide your time into slices</div>
          <p><em>"In a nutshell, this technique proposes using a timer to break down work into intervals of around twenty minutes in length, at the end of which you take a five-minute break; the duration in minutes can vary, but these are the standard values."</em></p>
          <p><em>"There is nothing that urgent that can't wait for twenty minutes, and if there is, people will find a way to let you know."</em></p>
        </div>

        <p>Inicia un bloque con <strong>Iniciar enfoque</strong> en una prioridad, o con <strong>Iniciar bloque de enfoque</strong> en la bandeja del sistema. Mientras corre, una barra con la tarea y los minutos restantes permanece visible en todas las pantallas. Su duración es la estimación de la tarea o, si no tiene, tu valor por defecto.</p>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: duración del bloque</div>
          <p>El intervalo estándar del libro es de unos veinte minutos, y dice que la duración puede variar. El valor por defecto de Threadline es de 50 minutos, con un descanso de 10 minutos y un paso de extensión de 5 minutos. Los tres se ajustan en Ajustes → Planificación. Elige el ritmo que mejor encaje con tu trabajo, como sugiere el libro.</p>
        </div>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Today-focus-block-running-Max.png' | relative_url }}" alt="Bloque de enfoque en marcha con el tiempo restante y los botones Interrumpido y Abandonar">
          <figcaption>Un bloque de enfoque en marcha: la tarea, los minutos restantes, <strong>Interrumpido</strong> y <strong>Abandonar</strong>.</figcaption>
        </figure>

        <ul>
          <li><strong>Interrumpido</strong> (<kbd>I</kbd>) abre Captura rápida para que anotes la interrupción y después te devuelve al bloque. No pausa ni detiene el temporizador. Esto sigue al libro: los descansos <em>"are the times you need to use to attend to these interruptions."</em> (<em>Task Manager</em>.)</li>
          <li><strong>Abandonar</strong> (<kbd>A</kbd>) termina el bloque antes de tiempo.</li>
          <li>Cuando el temporizador termina, un diálogo ofrece <strong>Marcar como hecho</strong>, <strong>Continuar</strong> (<kbd>C</kbd>), <strong>Ampliar 5 min</strong> (<kbd>E</kbd>) y <strong>Detener</strong>. No tiene ninguna otra salida.</li>
          <li>En macOS, Ajustes → Planificación puede activar No molestar durante un bloque, mediante dos atajos que creas en la app Atajos. El libro te pide <em>"put your phone in Not Disturb mode"</em> por la misma razón.</li>
        </ul>
      </section>

      <!-- SECTION: INBOX & PROCESS MODE -->
      <section id="inbox" class="docs-section">
        <h2>📥 Entradas y modo de proceso</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Step Three: Process your InBoxes</div>
          <p><em>"Processing is different from collecting. Collecting means capturing — getting things out of your head and into a trusted place. Processing means deciding what each item actually is and what should happen to it."</em></p>
        </div>

        <p>La vista <strong>Entradas</strong> contiene todas las capturas sin procesar. Selecciona un elemento con <kbd>J</kbd> / <kbd>K</kbd> o con las teclas de flecha para verlo en el inspector, donde <kbd>Enter</kbd> (o el botón Editar) edita el título y las notas en el mismo lugar. Pulsa <kbd>P</kbd> desde cualquier punto de la aplicación para iniciar el <strong>modo de proceso</strong>. Con Pro y un coach de IA elegido, <kbd>Shift</kbd> + <kbd>P</kbd> lo inicia con sugerencias (consulta <a href="#process-suggestions">Procesar con sugerencias</a>).</p>
        <p>Las tareas importadas de tus notas pueden mostrar tarjetas en la parte superior de Entradas que proponen archivarlas en un proyecto o crear un proyecto a partir del encabezado de la nota. Consulta <a href="#connectors-headings">Los encabezados sugieren un proyecto</a>.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-list-Max.png' | relative_url }}" alt="Entradas de Threadline con la lista de capturas sin procesar">
          <figcaption>Entradas: las capturas sin procesar con su origen y su antigüedad.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-item-edit-form-Max.png' | relative_url }}" alt="Edición del título y las notas de un elemento en el inspector de Entradas">
          <figcaption>Edición en el mismo lugar: afina el título y añade notas en Markdown antes de decidir.</figcaption>
        </figure>

        <h3>El modo de proceso y las seis disposiciones</h3>
        <p>El modo de proceso muestra un elemento cada vez, el más antiguo primero, con un contador de progreso. A cada elemento le das una disposición. Un interruptor <strong>Lleva menos de 2 min</strong> sobre los botones convierte la elección en <strong>Hazlo ahora</strong>, que marca el elemento como hecho. <kbd>Esc</kbd> sale de un formulario y, después, abandona el modo de proceso. Un resumen final cuenta los elementos por disposición.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-process-mode.png' | relative_url }}" alt="Modo de proceso mostrando un elemento con los botones Hacer, Delegar, Programar, Calendario, Referencia y Descartar">
          <figcaption>El modo de proceso: un elemento, seis disposiciones y el interruptor de los dos minutos.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-process-do-Max.png' | relative_url }}" alt="Disposición Hacer: cuadrante, contexto, estimación y proyecto">
          <figcaption>1. Hacer (<kbd>D</kbd>): lo harás tú. Elige un cuadrante y un grupo de contexto; añade una estimación y un proyecto existente si procede. El elemento se convierte en una tarea activa.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-process-delegate.png' | relative_url }}" alt="Disposición Delegar: quién se encarga y la fecha de seguimiento">
          <figcaption>2. Delegar (<kbd>G</kbd>): indica quién se encarga ahora y una fecha de seguimiento. El elemento pasa a En espera.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-process-schedule.png' | relative_url }}" alt="Disposición Programar: la fecha en que vuelve el elemento">
          <figcaption>3. Programar (<kbd>S</kbd>): no por ahora. Elige hoy o una fecha posterior; el elemento duerme hasta ese día y entonces vuelve como tarea activa.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-process-calendar.png' | relative_url }}" alt="Disposición Calendario: fecha, hora de inicio y minutos">
          <figcaption>4. Calendario (<kbd>C</kbd>): el elemento tiene fecha y hora. Fija la fecha, la hora de inicio y los minutos; pasa a tu calendario y sale de tus listas.</figcaption>
        </figure>

        <ul>
          <li><strong>5. Referencia (<kbd>R</kbd>):</strong> información útil que no requiere acción. Actúa al instante y sigue pudiéndose encontrar mediante la búsqueda.</li>
          <li><strong>6. Descartar (<kbd>X</kbd>):</strong> no merece la pena hacerlo. Actúa al instante y mueve el elemento a la papelera.</li>
        </ul>

        <p>Una tarea importada por un <a href="#connectors">conector de carpeta</a> muestra de dónde viene, por ejemplo <em>De payments.md › Payments migration</em>. Si la nota indicaba una prioridad o fechas, a continuación aparece una línea de pistas: <em>Prioridad máxima · Programada el 5 dic · Vence el 10 dic</em>. Consulta <a href="#connectors-metadata">Fechas y prioridad de Obsidian Tasks</a>.</p>

        <h3 id="process-suggestions">Procesar con sugerencias (Pro)</h3>
        <p>Con Pro (o la prueba) y un coach de IA elegido en Ajustes → Coach, el modo de proceso puede preguntar al coach qué hacer con un elemento. El coach propone; tú decides. No se aplica nada hasta que confirmas el formulario.</p>
        <ul>
          <li><strong>Sugerir (<kbd>H</kbd>):</strong> pregunta por el elemento que tienes en pantalla. El formulario de la disposición sugerida se abre ya relleno, con un motivo de una línea, y todos los campos siguen siendo editables. Para Referencia o Descartar, el foco pasa a ese botón y eres tú quien lo pulsa. Si la primera palabra de la tarea nombra uno de tus grupos de contexto, Sugerir elige ese contexto, pero solo cuando coincide exactamente un grupo. La coincidencia sigue las formas del inglés: «Call John…» da Calls, «Write the…» da Writing, y cuentan los plurales y las formas en -ing. En Free, Sugerir muestra una nota breve y no envía nada.</li>
          <li><strong>Procesar con sugerencias (<kbd>Shift</kbd> + <kbd>P</kbd>):</strong> un segundo botón en la cabecera de Entradas. Inicia el modo de proceso y pregunta al coach por cada elemento a medida que llega, con un elemento de adelanto, así que la sugerencia suele estar lista cuando llegas a él. Una sugerencia lista abre su formulario ya relleno. Si ya has empezado otra acción con ese elemento, la sugerencia espera y la aplicación indica <em>Sugerencia lista, pulsa H</em>.</li>
          <li><strong>Si el coach no responde:</strong> tras dos fallos seguidos, la sesión deja de preguntar y lo indica; <kbd>H</kbd> lo vuelve a intentar. El formulario Hacer sigue empezando con el contexto o el proyecto que el título deja claro.</li>
          <li><strong>Tus datos:</strong> con un proveedor en la nube, la sesión pregunta una vez antes de enviar ningún elemento. Después, el título de cada elemento va a tu proveedor, con los nombres de personas, proyectos y contextos que Threadline ya conoce sustituidos por marcadores. Con un modelo local (Ollama), nada sale de tu ordenador y no hay pregunta.</li>
        </ul>

        <h3 id="decision-flow">El flujo de decisión del libro, rama por rama</h3>
        <p>El libro da un único flujo para cada elemento de la bandeja de entrada (<em>Task Manager</em>, Processing; <em>Process Organization</em>, Step Three). El modo de proceso lo sigue de cerca, con algunas diferencias que conviene conocer:</p>

        <table class="shortcuts-table">
          <thead>
            <tr>
              <th>El libro pregunta</th>
              <th>En Threadline</th>
              <th>Dónde difiere la aplicación</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Does this require action?</strong> <em>"If no, there are two options: keep it as reference material, or discard it."</em></td>
              <td><strong>Referencia</strong> (<kbd>R</kbd>) lo conserva. <strong>Descartar</strong> (<kbd>X</kbd>) lo descarta a la papelera.</td>
              <td>Un elemento de referencia no tiene pantalla propia. Lo vuelves a encontrar mediante la búsqueda (<kbd>Cmd/Ctrl+K</kbd>). La carpeta de archivo del libro queda fuera de la aplicación.</td>
            </tr>
            <tr>
              <td><strong>Is it one action or more than one?</strong> <em>"If it requires several steps, it is a project"</em></td>
              <td>Crea el proyecto en <strong>Proyectos</strong>. En el formulario de Hacer puedes asociar el elemento a un proyecto existente; más tarde, <strong>Mover a proyecto</strong> en el menú del elemento hace lo mismo.</td>
              <td><strong>Sin equivalente directo.</strong> El modo de proceso no puede crear un proyecto ni convertir un elemento en uno. En las tareas importadas de tus notas, el encabezado de la nota puede proponer un proyecto desde Entradas (consulta <a href="#connectors-headings">Los encabezados sugieren un proyecto</a>).</td>
            </tr>
            <tr>
              <td><strong>Can someone else do it?</strong> <em>"If yes, delegate it and add a brief reminder to follow up."</em></td>
              <td><strong>Delegar</strong> (<kbd>G</kbd>): un nombre y una fecha de seguimiento, ambos obligatorios. El elemento pasa a En espera.</td>
              <td>Coincide por completo. La fecha de seguimiento es el recordatorio del libro.</td>
            </tr>
            <tr>
              <td><strong>Can it be done in under two minutes?</strong> <em>"If yes, do it now."</em></td>
              <td>El interruptor <strong>Lleva menos de 2 min</strong>, y después <strong>Hazlo ahora</strong>.</td>
              <td>El interruptor está sobre todos los botones, así que puedes usarlo antes de cualquier rama, no solo después de la pregunta sobre delegar.</td>
            </tr>
            <tr>
              <td><strong>Does it have a fixed date or deadline?</strong> <em>"If it belongs to a specific date, it goes on your calendar."</em></td>
              <td><strong>Calendario</strong> (<kbd>C</kbd>) entrega el elemento a tu app de calendario o a tu navegador. Consulta <a href="#calendar-handoff">Trabajo con fecha y el calendario</a>.</td>
              <td>La entrega es de un solo sentido. Threadline no puede editar ni eliminar el evento después.</td>
            </tr>
            <tr>
              <td><em>"If it needs to happen sometime this month, it goes into your Monthly Log. If it is further away, it goes into your Future Log."</em></td>
              <td><strong>Programar</strong> (<kbd>S</kbd>) retiene el elemento hasta la fecha que elijas.</td>
              <td>Es lo más parecido, pero no es lo mismo. No hay páginas de Monthly Log ni de Future Log, y Programar funciona por día, no por mes.</td>
            </tr>
            <tr>
              <td>Todo lo demás: lo haces tú, por orden de prioridad.</td>
              <td><strong>Hacer</strong> (<kbd>D</kbd>): cuadrante, grupo de contexto, estimación y proyecto opcional. La tarea aparece en la Matriz y en Siguiente.</td>
              <td>Los pasos de priorizar y agrupar del libro ocurren en el mismo formulario.</td>
            </tr>
          </tbody>
        </table>
        <p>El objetivo, con las palabras del libro: <em>"Inbox Zero — not as a daily obsession, but as a reliable state you return to regularly."</em> (<em>Process Organization</em>, Step Three.)</p>
      </section>

      <!-- SECTION: CONNECTORS -->
      <section id="connectors" class="docs-section">
        <h2>🔌 Conectores: fuentes de carpeta</h2>
        <p>Un conector lleva trabajo a las <a href="#inbox">Entradas</a> desde una fuente que ya mantienes. El conector de carpeta lee listas de tareas en texto plano y notas en Markdown, así que sirve igual para un vault de Obsidian que para un simple archivo de pendientes. Threadline lee los archivos y nunca escribe, mueve, renombra ni borra ninguno. Los conectores forman parte de Free, incluidas las fechas, las pistas de prioridad y las propuestas de proyecto que se describen más abajo.</p>

        <h3 id="connectors-setup">Añadir una carpeta</h3>
        <p>Abre <strong>Ajustes → Conectores</strong>, elige <strong>Añadir carpeta</strong> y selecciona la carpeta. Threadline lee los archivos <code>.txt</code> y <code>.md</code> de su primer nivel. No lee las subcarpetas, y omite los archivos ocultos, los de más de 1&nbsp;MiB y los que no son UTF-8. Las tareas llegan a Entradas marcadas como <strong>Conector</strong>, listas para el <a href="#inbox">modo de proceso</a>.</p>
        <p>Cada conector tiene un interruptor de activación, <strong>Sincronizar ahora</strong> y un botón para eliminarlo. Mientras la app está abierta se sincroniza solo cada 15 minutos. Tras un error espera más entre intentos, hasta 4 horas. La pantalla muestra <em>Última sincronización: …</em> o el error: <em>Threadline no pudo leer esta fuente. Lo intentará de nuevo en breve.</em></p>
        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-connectors.png' | relative_url }}" alt="Ajustes, pestaña Conectores, con un conector de carpeta sincronizado y otro con un error de lectura">
          <figcaption>Ajustes → Conectores: una carpeta sincronizada y otra que Threadline no pudo leer y volverá a intentar.</figcaption>
        </figure>

        <h3 id="connectors-rules">Qué se importa</h3>
        <p>Cada línea se importa una sola vez, y el flujo es en un único sentido. Editar una línea en el archivo crea una tarea nueva. Borrar una línea, o marcarla como hecha en el archivo, no cambia nada en Threadline. La misma línea en dos archivos da dos tareas. Una línea de más de 500 caracteres se recorta para el título, y el texto completo se conserva en las notas de la tarea.</p>

        <div class="services-grid">
          <div class="service-card">
            <h4>Texto plano (.txt)</h4>
            <p>Cada línea no vacía es una tarea. Se elimina un <code>- </code>, <code>* </code>, <code>+ </code>, <code>1. </code> o <code>1) </code> inicial y una casilla abierta <code>[ ]</code>. Las líneas con <code>[x]</code> están hechas y se omiten. Las líneas que empiezan por <code>#</code> son comentarios y se omiten.</p>
          </div>
          <div class="service-card">
            <h4>Markdown (.md)</h4>
            <p>Solo los elementos de lista pueden ser tareas. Los encabezados, párrafos, citas, bloques de código, tablas, líneas horizontales, el front matter y los comentarios nunca se importan. Si un archivo usa casillas, solo se importan las abiertas (<code>[ ]</code>, y <code>[/]</code> en curso) y las viñetas simples se tratan como notas. <code>[x]</code> y <code>[-]</code> (cancelada) se omiten.</p>
            <p>El formato básico (negrita, cursiva, código, enlaces) se elimina del título. También los metadatos de Obsidian Tasks al final de la línea: 📅 ⏳ 🛫 ✅ ➕ ❌ 🔁 y los emojis de prioridad. Antes se leen las fechas y la prioridad; consulta más abajo.</p>
          </div>
        </div>

        <h3 id="connectors-metadata">Fechas y prioridad de Obsidian Tasks</h3>
        <p>Threadline lee parte de los metadatos de una tarea antes de quitarlos del título:</p>
        <ul>
          <li><strong>Fechas:</strong> 📅 fecha de vencimiento y ⏳ fecha programada, o las formas de Dataview <code>[due:: 2026-12-10]</code> y <code>[scheduled:: 2026-12-05]</code>. Una fecha no válida se ignora. 🛫 (fecha de inicio) se quita y se ignora.</li>
          <li><strong>Prioridad:</strong> 🔺 máxima, ⏫ alta, 🔼 media, 🔽 baja y ⏬ mínima, o la forma de Dataview <code>[priority:: high]</code>.</li>
        </ul>
        <p>No se aplica nada hasta que confirmas un formulario en el <a href="#inbox">modo de proceso</a>, donde la tarea muestra su origen y una línea de pistas como <em>Prioridad máxima · Programada el 5 dic · Vence el 10 dic</em>.</p>
        <ul>
          <li><strong>Programar</strong> empieza en la fecha ⏳, o en la fecha 📅 si no hay ⏳.</li>
          <li><strong>Hacer</strong> muestra la prioridad como pista junto al cuadrante, y el cuadrante empieza vacío para que lo elijas tú. Threadline nunca convierte la prioridad de una nota en un cuadrante: la urgencia y la importancia las decides tú.</li>
        </ul>
        <p>Los metadatos se leen una sola vez, al importar la tarea. Editar los metadatos de una tarea en la nota es editar la línea, así que la línea se vuelve a importar como una tarea nueva.</p>

        <h3 id="connectors-examples">Dos ejemplos</h3>
        <p>Una nota de reunión en Markdown que usa casillas:</p>
<pre><code class="language-markdown"># Staff sync 26 Nov                          ← omitida: encabezado
Attendees: Priya, Tomás                      ← omitida: párrafo
- Budget looks fine for Q1                   ← omitida: este archivo usa casillas, así que las viñetas son notas
- [ ] Share the capacity plan with Priya     ← importada
- [ ] Ask Tomás to schedule the **game day** ← importada como "Ask Tomás to schedule the game day"
- [x] Send the agenda                        ← omitida: hecha</code></pre>
        <p>Una lista en texto plano:</p>
<pre><code class="language-text">Share the capacity plan with Priya           ← importada
Ask Tomás to schedule the game day           ← importada
# ideas for later                            ← omitida: comentario</code></pre>

        <h3 id="connectors-headings">Los encabezados sugieren un proyecto</h3>
        <p>Una tarea importada recuerda el encabezado de nivel 1 (<code># Encabezado</code>) más cercano por encima de ella en la nota; los encabezados <code>##</code> y de niveles inferiores se ignoran. Entradas usa esos encabezados para mostrar tarjetas en la parte superior de la lista:</p>
        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Inbox-heading-project-offer.png' | relative_url }}" alt="Entradas con una tarjeta Make it a project para tres tareas bajo el encabezado Payments migration, sobre cinco elementos marcados como Connector">
          <figcaption>Tres tareas comparten el encabezado «Payments migration», que no coincide con ningún proyecto, así que Entradas ofrece crearlo.</figcaption>
        </figure>
        <ul>
          <li><strong>¿Añadir estas 3 tareas a Plan de contratación Q1?</strong> aparece cuando el encabezado coincide con el nombre de un proyecto activo. Se ignoran las mayúsculas, los acentos, el énfasis y los espacios. Al aceptar, las tareas se archivan en ese proyecto. Siguen en Entradas para que las proceses, y el formulario Hacer empieza con el proyecto ya elegido.</li>
          <li><strong>¿Convertirlo en proyecto?</strong> aparece cuando dos o más tareas abiertas de Entradas comparten un encabezado que no coincide con ningún proyecto. <strong>Convertirlo en proyecto</strong> abre el formulario de nuevo proyecto con el nombre ya escrito y el resultado esperado vacío, para que lo escribas tú.</li>
        </ul>
        <p>Cada tarjeta enumera las tareas que abarca: las tres primeras y después <em>y N más</em>. <strong>Descartar</strong> y <strong>No es un proyecto</strong> ocultan la tarjeta para esas tareas; una tarea nueva que llegue después bajo el mismo encabezado puede hacerla volver. Los encabezados propios de las notas de reunión nunca generan <em>¿Convertirlo en proyecto?</em>: Acciones, Tareas, Pendientes, Notas, Próximos pasos, Seguimiento, sus equivalentes en inglés y catalán (Actions, Action items, To do, Agenda, Next steps, Follow-ups…).</p>

        <div class="protocol-box amber">
          <div class="protocol-box__title">En un solo sentido, por diseño</div>
          <p>Tus archivos siguen siendo la fuente de lo que escribiste, y las Entradas de Threadline siguen siendo el lugar donde decides. Una vez importada una tarea, procésala en Threadline. Completarla allí no marca la línea en tu archivo.</p>
        </div>
      </section>

      <!-- SECTION: DATED WORK & THE CALENDAR -->
      <section id="calendar-handoff" class="docs-section">
        <h2>🗓️ Trabajo con fecha y el calendario</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Does it have a date?</div>
          <p><em>"The rule here is that we have a calendar for tasks that should happen on a particular date."</em></p>
          <p><em>"It makes no sense to do a task before or after the exact time it needs to be done, so the calendar is where tasks with specific dates should be, not in our system."</em></p>
        </div>

        <p>El libro es claro: una tarea con fecha fija pertenece a tu calendario. Threadline sigue esa regla con <strong>Enviar al calendario</strong>. Puedes usarlo en dos lugares: la disposición <strong>Calendario</strong> (<kbd>C</kbd>) del modo de proceso, y <strong>Enviar al calendario</strong> en el menú de clic derecho de una tarea activa. Ambos piden una fecha, una hora de inicio y los minutos. La duración por defecto es la estimación de la tarea o, si no tiene, 30 minutos.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Next-context-menu.png' | relative_url }}" alt="Menú del elemento en una tarea activa con Editar, Eliminar, Mover a proyecto y Enviar al calendario">
          <figcaption>El menú del elemento en una tarea activa: Editar, Eliminar, Mover a proyecto y Enviar al calendario.</figcaption>
        </figure>

        <p>Qué ocurre después:</p>
        <ul>
          <li>El elemento pasa a ser un <strong>elemento en el calendario</strong>. Sale de Entradas, Siguiente, Hoy y la Matriz. Tampoco está en la vista Programado; la búsqueda sigue encontrándolo.</li>
          <li>Ajustes → Calendarios → <strong>Enviar al calendario</strong> elige cómo se entrega. <em>App de calendario</em> abre un archivo de evento en tu app de calendario predeterminada, y nada sale de tu dispositivo. <em>Google Calendar</em> y <em>Outlook en la web</em> abren una página rellenada de antemano en tu navegador; el título y la hora van a Google o a Microsoft.</li>
          <li>Desde la búsqueda, un elemento en el calendario ofrece <strong>Enviar de nuevo</strong> y, durante 24 horas, <strong>Volver a la lista</strong>. El aviso de deshacer también funciona dentro de esa ventana.</li>
          <li>La entrega es de un solo sentido. Si devuelves el elemento a la lista, elimina tú mismo el evento de tu calendario. Threadline lo indica junto al botón.</li>
        </ul>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: qué es la vista Programado</div>
          <p>La vista Programado <strong>no</strong> es el calendario que describe el libro. Es una línea de tiempo día a día de dos cosas: los elementos que procesaste con <strong>Programar</strong>, que Threadline retiene hasta su día, y, en solo lectura, los eventos de tus feeds de calendario. Usa <strong>Calendario</strong> para el trabajo que tiene hora; usa <strong>Programar</strong> para el trabajo que tiene un día en el que volver. Consulta <a href="#scheduled">Vista Programado</a>.</p>
        </div>
      </section>

      <!-- SECTION: THE EISENHOWER MATRIX -->
      <section id="matrix" class="docs-section">
        <h2>🗂️ La Matriz de Eisenhower</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Eisenhower Matrix</div>
          <p><em>"Dwight D. Eisenhower never claimed this method, but it is attributed to him because he said: 'I have two kinds of problems, the urgent and the important. The urgent are not important, and the important are never urgent.'"</em></p>
          <p><em>"This method is the first filter you can apply."</em></p>
        </div>

        <p>Cuando procesas un elemento con <strong>Hacer</strong>, lo colocas en uno de cuatro cuadrantes. La vista Matriz muestra cada tarea activa por cuadrante. Mueve una tarjeta arrastrándola, o selecciónala con <kbd>J</kbd> / <kbd>K</kbd> y pulsa <kbd>1</kbd> a <kbd>4</kbd>. Aparece un aviso cuando la mayor parte de tu trabajo es urgente: <em>Protege tiempo para Q2.</em></p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Matrix-quadrants-Max.png' | relative_url }}" alt="Los cuatro cuadrantes de Eisenhower en Threadline">
          <figcaption>La Matriz: Hacer primero, Programar, Delegar y Eliminar.</figcaption>
        </figure>

        <table class="shortcuts-table">
          <thead>
            <tr>
              <th>Cuadrante</th>
              <th>Lo que dice el libro</th>
              <th>En Threadline</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><strong>Q1: Importante y urgente</strong></td>
              <td><em>"Anything vital to our activity that we can't postpone."</em></td>
              <td><strong>Hacer primero.</strong> Ejecútalo ya.</td>
            </tr>
            <tr>
              <td><strong>Q2: Importante, no urgente</strong></td>
              <td><em>"We can take our time to execute those critical things."</em> Si lo pospones, <em>"we can schedule it and execute it at the ideal time."</em></td>
              <td><strong>Programar.</strong> Reserva un bloque de enfoque para ello en Planifica tu día.</td>
            </tr>
            <tr>
              <td><strong>Q3: Urgente, no importante</strong></td>
              <td><em>"Any task that we can't postpone but won't significantly impact our activity."</em> El consejo del libro: <em>"delegate tasks to someone who can do it as soon as possible."</em></td>
              <td><strong>Delegar.</strong> <kbd>G</kbd> entrega la tarjeta a alguien y la mueve a En espera.</td>
            </tr>
            <tr>
              <td><strong>Q4: Ni importante ni urgente</strong></td>
              <td><em>"These things are not vital to us and can be delayed."</em> El consejo del libro: <em>"if it's not important and not urgent, delete it."</em></td>
              <td><strong>Eliminar.</strong> <kbd>X</kbd> descarta la tarjeta a la papelera.</td>
            </tr>
          </tbody>
        </table>
        <p>La Matriz es también donde más fácil se ve la regla de la aplicación para el trabajo importante. El arranque del día sugiere prioridades solo de Q1 y Q2.</p>
      </section>

      <!-- SECTION: NEXT ACTIONS & CONTEXTS -->
      <section id="next-actions" class="docs-section">
        <h2>📋 Próximas acciones y grupos de contexto</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Grouping</div>
          <p><em>"Sometimes efficiency can be achieved by grouping tasks meaningfully."</em></p>
          <p><em>"The number of groups and their type depend on each person, circumstance, or mood. You need to make this decision, but do so in a way that minimizes context switching as much as possible."</em></p>
        </div>

        <p>La vista <strong>Siguiente</strong> lista todas las tareas activas que son tuyas, agrupadas por contexto. Filtra por cuadrante o por proyecto, elige una píldora de contexto para ver un solo grupo y usa <strong>Lote</strong> para despachar un único grupo de una sentada. La cabecera muestra el número de acciones y el tiempo estimado total.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Next-next-actions-Max.png' | relative_url }}" alt="Vista Siguiente con las tareas activas agrupadas por contexto">
          <figcaption>Siguiente: las tareas activas por grupo de contexto, con filtros de cuadrante, estimación y proyecto.</figcaption>
        </figure>

        <h3>Los grupos de contexto por defecto</h3>
        <p>Los ejemplos de contexto del propio libro son el lugar, el momento, el soporte, las personas y la aplicación. Threadline te da de partida siete grupos basados en el tipo de trabajo. Son tuyos para cambiarlos: renómbralos, reordénalos, añade otros o quítalos en Ajustes → Captura.</p>

        <div class="services-grid">
          <div class="service-card">
            <h4>📞 Llamadas</h4>
            <p>Llamadas telefónicas, sincronizaciones con proveedores, seguimientos.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-calls-Max.png' | relative_url }}" alt="Pestaña Llamadas">
          </div>
          <div class="service-card">
            <h4>🔍 Revisiones</h4>
            <p>Pull requests, RFC, documentos de diseño, especificaciones.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-reviews-Max.png' | relative_url }}" alt="Pestaña Revisiones">
          </div>
          <div class="service-card">
            <h4>✍️ Escritura</h4>
            <p>Postmortems, documentación, comunicados.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-writing-Max.png' | relative_url }}" alt="Pestaña Escritura">
          </div>
          <div class="service-card">
            <h4>📋 Administración</h4>
            <p>Aprobación de gastos, tickets de RR. HH., logística.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-admin-Max.png' | relative_url }}" alt="Pestaña Administración">
          </div>
          <div class="service-card">
            <h4>🧠 Trabajo profundo</h4>
            <p>Arquitectura de sistemas, programación, modelado de datos.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-deep-work-Max.png' | relative_url }}" alt="Pestaña Trabajo profundo">
          </div>
          <div class="service-card">
            <h4>👥 Personas</h4>
            <p>Temas de one-to-ones, feedback, conversaciones de carrera.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-people-Max.png' | relative_url }}" alt="Pestaña Personas">
          </div>
        </div>

        <figure class="docs-figure" style="margin-top: 1.5rem;">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Next-tab-other-Max.png' | relative_url }}" alt="Pestaña de contexto Otro">
          <figcaption>Otro: tareas generales que no encajan en ninguno de los seis grupos anteriores.</figcaption>
        </figure>
      </section>

      <!-- SECTION: WAITING FOR & DELEGATION -->
      <section id="waiting-for" class="docs-section">
        <h2>⏳ En espera y seguimientos</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Step Three</div>
          <p><em>"If yes, delegate it and add a brief reminder to follow up."</em></p>
        </div>

        <p>La vista <strong>En espera</strong> contiene todo lo que has delegado, agrupado por persona. Una insignia <em>Seguimiento</em> marca un elemento cuya fecha ha llegado. Ese día aparece además en Seguimientos, dentro de Hoy, y en el paso 2 de Planifica tu día.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Waiting-list.png' | relative_url }}" alt="Vista En espera agrupada por persona con las fechas de seguimiento">
          <figcaption>En espera: cada persona con lo que te debe. Usa Tab para enfocar una fila y después <kbd>D</kbd> para Hecho, <kbd>T</kbd> para Recuperar o <kbd>S</kbd> para Posponer 3 días.</figcaption>
        </figure>

        <p>Cuando una delegación no trae una fecha propia, como en la Migración mensual, el seguimiento cae por defecto tres días laborables después. Ajustes → Revisiones → Seguimiento de delegadas cambia ese plazo.</p>
      </section>

      <!-- SECTION: PROJECTS -->
      <section id="projects" class="docs-section">
        <h2>🏗️ Proyectos</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — One or more actions?; Process Organization — SMART</div>
          <p><em>"If we need to perform more than one task to complete this item, that is what we call a project."</em></p>
          <p><em>"Once you create a project, you must treat it as a new inbox containing only the next task."</em></p>
          <p><em>"Include items that are SMART."</em> — Specific, Measurable, Achievable, Relevant, Time-bound. Sobre la última letra: <em>"Each task should have a rough sense of how long it will take."</em></p>
        </div>

        <p>Los proyectos son ligeros. Un proyecto tiene un nombre, un resultado esperado y una fecha de revisión opcional. Cada proyecto activo muestra una <strong>próxima acción</strong> que eliges entre sus tareas; un proyecto sin ella muestra <em>Sin próxima acción</em>, y la Revisión semanal lo señala. La pantalla Proyectos tiene tres pestañas: Activos, Algún día y Cerrados.</p>

        <p>La aplicación no comprueba si una tarea es SMART. El campo de estimación del formulario de Hacer es el empujón hacia el <em>Time-bound</em> del libro.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Projects-tab-active-Max.png' | relative_url }}" alt="Proyectos activos con sus próximas acciones">
          <figcaption>Proyectos activos: el resultado y la única próxima acción de cada uno.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Projects-new-project-form.png' | relative_url }}" alt="Formulario de nuevo proyecto con nombre, resultado esperado y fecha de revisión">
          <figcaption>Nuevo proyecto: un nombre, un resultado esperado y una fecha de revisión opcional.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Projects-tab-someday-Max.png' | relative_url }}" alt="Pestaña de proyectos Algún día">
          <figcaption>Algún día: proyectos aparcados para más adelante. <strong>Reactivar</strong> trae uno de vuelta.</figcaption>
        </figure>

        <h3>Cerrar, aparcar y descartar un proyecto</h3>
        <p>Un proyecto puede terminar de tres maneras, y cada una pregunta qué debe ocurrir con sus tareas abiertas:</p>
        <ul>
          <li><strong>Cerrar proyecto:</strong> <em>Completarlas</em>, <em>Descartarlas</em> o <em>Desvincularlas</em>. Desvincularlas conserva las tareas como tareas corrientes.</li>
          <li><strong>Descartar proyecto:</strong> las mismas tres opciones.</li>
          <li><strong>Aparcar para algún día:</strong> solo <em>Descartarlas</em> o <em>Desvincularlas</em>. Un proyecto aparcado no está terminado, así que sus tareas nunca se dan por completadas.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Projects-close-project-dispositions.png' | relative_url }}" alt="Aviso de cerrar proyecto preguntando qué debe pasar con sus tareas abiertas">
          <figcaption>Cerrar un proyecto: completar, descartar o desvincular sus tareas abiertas.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Projects-tab-closed-Max.png' | relative_url }}" alt="Pestaña de proyectos Cerrados">
          <figcaption>Cerrados: los proyectos terminados y descartados, los más recientes primero, en solo lectura.</figcaption>
        </figure>
      </section>

      <!-- SECTION: SCHEDULED VIEW -->
      <section id="scheduled" class="docs-section">
        <h2>📅 Vista Programado</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Step Three</div>
          <p><em>"If it belongs to a specific date, it goes on your calendar. If it needs to happen sometime this month, it goes into your Monthly Log. If it is further away, it goes into your Future Log."</em></p>
        </div>

        <p>La vista Programado es una línea de tiempo por día, de lo más próximo a lo más lejano. Lista los elementos que procesaste con <strong>Programar</strong>, que vuelven a tu lista activa en su día, y los eventos de solo lectura de tus <a href="#calendar-feeds">feeds de calendario</a>, durante tantos días futuros como permita Ajustes → Insights. Es el equivalente más cercano de la aplicación a los Monthly y Future Logs del libro, llevado por días. No es un calendario.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Scheduled-list-Max.png' | relative_url }}" alt="Vista Programado con los días que tienen elementos programados y eventos del calendario">
          <figcaption>Programado: los elementos que esperan su día, con los eventos de los feeds a su lado.</figcaption>
        </figure>

        <p>Selecciona una fila con <kbd>J</kbd> / <kbd>K</kbd>, pulsa <kbd>E</kbd> para editar un elemento o <kbd>R</kbd> para reprogramarlo. Los eventos del calendario son de solo lectura.</p>
      </section>

      <!-- SECTION: REVIEWS & MAINTENANCE -->
      <section id="review-daily" class="docs-section">
        <h2>🔄 Rituales de revisión: mantener el sistema fiable</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Process Organization — Planning and Review</div>
          <p><em>"The journal only works if you use it consistently. That means building a small set of regular rituals — brief, focused, and predictable."</em></p>
        </div>

        <p>La pantalla Revisión tiene tres pestañas: Diaria, Semanal y Mensual. El libro enseña los rituales en un diario de papel; Threadline da a cada uno una pantalla.</p>

        <h3>1. Revisión diaria (cierre de la tarde, 10–15 minutos)</h3>
        <p>El libro fija el tiempo: <em>"This process shouldn't take more than 10-15 minutes."</em> Enumera dos tareas, <em>"Process inboxes"</em> y <em>"Process the daily log"</em>. La Revisión diaria tiene cuatro pasos para ellas:</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-daily-step-1-completed-Max.png' | relative_url }}" alt="Revisión diaria, paso 1: qué se completó hoy">
          <figcaption>Paso 1 — Qué se completó hoy: el trabajo terminado, cuánto del Big 3 se cerró, el tiempo de enfoque y tus cambios de tarea frente a la media de 7 días.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-daily-step-2-unfinished-Max.png' | relative_url }}" alt="Revisión diaria, paso 2: prioridades sin terminar">
          <figcaption>Paso 2 — Prioridades sin terminar: pasa a <strong>Mañana</strong> (<kbd>T</kbd>), <strong>Descartar</strong> (<kbd>X</kbd>), edita (<kbd>E</kbd>) o reprograma (<kbd>S</kbd>). Una tarea movida más de dos veces queda señalada.</figcaption>
        </figure>

        <p>La señal sigue la advertencia del libro: <em>"When you migrate a task more than twice, you should consider deleting it."</em> (<em>Process Organization</em>, Daily review.) O bien no es importante, o no tienes motivación para hacerla, o debería encargarse otra persona.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-daily-step-3-inbox-Max.png' | relative_url }}" alt="Revisión diaria, paso 3: revisión de la bandeja">
          <figcaption>Paso 3 — Revisión de la bandeja: el objetivo es la bandeja a cero. <kbd>P</kbd> abre el modo de proceso.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-daily-step-4-close.png' | relative_url }}" alt="Revisión diaria, paso 4: bloqueos, un aprendizaje, la energía y la línea de cierre">
          <figcaption>Paso 4 — Cierre: bloqueos opcionales, un aprendizaje y tu energía del 1 al 5, y después una línea de cierre tranquila sobre el esfuerzo frente a los resultados.</figcaption>
        </figure>

        <p>La línea de cierre resume cuatro cifras: las prioridades planificadas y cerradas, los minutos de enfoque y los minutos de reuniones. Sin un coach Pro dice, por ejemplo, <em>2 de 3 prioridades cerradas, con 95 minutos de foco frente a 240 minutos de reuniones.</em> Con uno, un modelo la redacta a partir de las mismas cifras. La línea nunca se guarda.</p>

        <h3 id="review-weekly">2. Revisión semanal (puesta a punto semanal)</h3>
        <p>El libro llama a la revisión semanal <em>"a housekeeping process"</em> y le da cuatro tareas: revisar el registro del mes, revisar los registros diarios de la semana pasada, limpiar las tareas obsoletas o irrelevantes y seleccionar las tareas de la semana. Su presupuesto de tiempo: <em>"This process shouldn't take more than 10-15 minutes."</em></p>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: duración de la revisión semanal</div>
          <p>El libro concede 10–15 minutos. La Revisión semanal de Threadline tiene siete pasos, y su propia introducción dice <em>unos 20 minutos</em>. Los pasos extra cubren En espera, los proyectos y el calendario de la semana siguiente, que el diario de papel no registra. Cada paso muestra el tiempo que le has dedicado. Si los siete pasos se te hacen pesados, la versión del libro es un objetivo razonable: más corto es mejor que omitido. El progreso se guarda sobre la marcha.</p>
        </div>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-start-Max.png' | relative_url }}" alt="Pantalla de inicio de la revisión semanal">
          <figcaption>Inicio de la Revisión semanal: tu racha de semanas consecutivas y el botón Empezar la revisión semanal.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-1-empty-inboxes-Max.png' | relative_url }}" alt="Revisión semanal, paso 1: vacía tus bandejas de entrada">
          <figcaption>Paso 1 — Vacía tus bandejas de entrada: procesa todo lo que capturaste esta semana.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-2-review-waiting-Max.png' | relative_url }}" alt="Revisión semanal, paso 2: revisa Esperando a">
          <figcaption>Paso 2 — Revisa Esperando a: haz seguimiento de lo que otros te deben.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-3-review-projects-Max.png' | relative_url }}" alt="Revisión semanal, paso 3: revisa los proyectos">
          <figcaption>Paso 3 — Revisa los proyectos: los que necesitan atención van primero; los que no tienen próxima acción quedan señalados.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-4-review-next-actions-Max.png' | relative_url }}" alt="Revisión semanal, paso 4: revisa las próximas acciones">
          <figcaption>Paso 4 — Revisa las próximas acciones: ¿sigue siendo la correcta cada una?</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-5-next-week-calendar-Max.png' | relative_url }}" alt="Revisión semanal, paso 5: el calendario de la semana que viene">
          <figcaption>Paso 5 — Mira el calendario de la semana que viene: detecta los choques antes de que lleguen.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-6-next-week-focus-Max.png' | relative_url }}" alt="Revisión semanal, paso 6: elige el foco de la semana que viene">
          <figcaption>Paso 6 — Elige el foco de la semana que viene: ¿qué única cosa haría que la semana fuera un éxito?</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-step-7-wins-and-lessons-Max.png' | relative_url }}" alt="Revisión semanal, paso 7: logros y lecciones">
          <figcaption>Paso 7 — Logros y lecciones: con una línea de cada uno basta.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-weekly-complete-Max.png' | relative_url }}" alt="Revisión semanal completada">
          <figcaption>Revisión completada: el tiempo total y la racha actualizada.</figcaption>
        </figure>

        <p>Cada paso lleva una breve pista. Con un coach Pro, las seis primeras pistas las escribe el modelo y nombran las tareas implicadas. Sin él, se mantiene una pista basada en reglas. <kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd> confirma un paso y pasa al siguiente. El recordatorio semanal es por defecto el viernes a las 16:00 y se fija en Ajustes → Revisiones.</p>

        <h3 id="review-monthly">3. Migración mensual</h3>
        <p>La descripción del libro: <em>"At the end of the month, you need to perform what we call 'Month Migration'."</em> Su objetivo es <em>"to review any pending tasks you left over from the previous month, evaluate whether they are still worthwhile, and decide whether to move or delete them."</em></p>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: cuándo y qué</div>
          <p><strong>Cuándo.</strong> El libro la sitúa al final del mes. Threadline la sitúa el <strong>primer día laborable del mes siguiente</strong> (de lunes a viernes, sin calendario de festivos), cuando un banner de la pantalla Revisión y una notificación avisan de que toca la migración del mes que acaba de terminar. El banner solo aparece ese día; la pestaña Mensual siempre está disponible.</p>
          <p><strong>Qué.</strong> La migración del libro también crea el registro del mes siguiente y traslada el Future Log. Threadline no tiene registros que crear. Lista las tareas que no has tocado en más de 30 días (ajustable en Ajustes → Revisiones) y pide una decisión para cada una.</p>
        </div>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-monthly-start-Max.png' | relative_url }}" alt="Pantalla de inicio de la migración mensual">
          <figcaption>Inicio de la Migración mensual: cuántas tareas necesitan una decisión en el mes.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-monthly-decide-tasks-Max.png' | relative_url }}" alt="Decidir cada tarea durante la migración mensual">
          <figcaption>Decide cada tarea: <strong>Conservar</strong> (<kbd>K</kbd>), <strong>Delegar</strong> (<kbd>D</kbd>) o <strong>Descartar</strong> (<kbd>X</kbd>).</figcaption>
        </figure>

        <ul>
          <li><strong>Conservar</strong> mueve una tarea activa al siguiente día laborable (o a una fecha que elijas); una tarea delegada se queda como está.</li>
          <li><strong>Delegar</strong> entrega una tarea activa a alguien, o cambia el responsable y el seguimiento de una que está en espera.</li>
          <li><strong>Descartar</strong> mueve la tarea a la papelera, donde sigue pudiéndose restaurar.</li>
          <li>Cada tarea necesita una decisión antes de que puedas terminar. Las decisiones se guardan sobre la marcha y no forman parte del deshacer con <kbd>Cmd/Ctrl+Z</kbd>.</li>
          <li>Para una tarea movida tres veces o más, la aplicación ofrece liberarla o reescribirla como un paso más pequeño. Con un coach Pro añade una breve sugerencia, marcada como escrita por tu coach.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Review-monthly-nothing-to-migrate-Max.png' | relative_url }}" alt="Migración mensual sin nada que migrar">
          <figcaption>Nada que migrar: aun así puedes registrar el mes como revisado.</figcaption>
        </figure>
      </section>

      <!-- SECTION: STATS -->
      <section id="stats" class="docs-section">
        <h2>📊 Estadísticas</h2>
        <div class="protocol-box">
          <div class="protocol-box__title">📖 Referencia del libro: Task Manager — Key ideas</div>
          <p><em>"What we often call multitasking is usually task switching, and task switching has a cost."</em></p>
        </div>

        <p>Estadísticas mira atrás sobre una ventana de días (28 por defecto; se fija en Ajustes → Insights). Todo se calcula en tu dispositivo con tus propios datos. Muestra seis cifras: los planes diarios creados frente a los días laborables, el cumplimiento del Big 3, la racha de revisión semanal, los días con bandeja a cero, el tiempo de enfoque con la parte dedicada a Q2, y la media de cambios de tarea por día laborable. Dos paneles muestran tus tareas abiertas y tus tareas completadas por cuadrante.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Stats-overview-Max.png' | relative_url }}" alt="Resumen de Estadísticas con seis tarjetas de métricas y desgloses por cuadrante">
          <figcaption>Estadísticas: seis cifras y dos paneles por cuadrante. Úsalos como retroalimentación sobre dónde va tu atención, no como un cuadro de mando de calificaciones.</figcaption>
        </figure>
      </section>

      <!-- SECTION: TRASH & RECOVERY -->
      <section id="trash" class="docs-section">
        <h2>🗑️ Papelera y red de seguridad</h2>
        <p>Descartar una tarea es una decisión, y Threadline te permite revertirla durante un tiempo. Los elementos descartados permanecen en la papelera 30 días por defecto y después se eliminan para siempre. Puedes cambiar ese plazo (de 1 a 365 días) en Ajustes → Datos → Retención de la papelera. Cada fila muestra los días que quedan. Al restaurar un elemento, vuelve a la vista de la que procedía.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Trash-list-Max.png' | relative_url }}" alt="Lista de la papelera con los días restantes y las acciones de restaurar">
          <figcaption>Papelera: selecciona una fila y pulsa <kbd>U</kbd> para restaurarla. <strong>Purgar la papelera</strong> elimina todo de forma permanente tras una confirmación.</figcaption>
        </figure>

        <p>Para un error inmediato, pulsa <kbd>Cmd/Ctrl+Z</kbd> o elige Deshacer en el aviso que sigue a cada cambio. La página Ajustes → Datos tiene además un botón <strong>Vaciar papelera</strong>.</p>
      </section>

      <!-- SECTION: THE AI COACH -->
      <section id="coach" class="docs-section">
        <h2>🧭 El coach de IA</h2>
        <p>El coach es una función de Threadline, no forma parte del método del libro. Nunca sustituye tu decisión: todo lo que produce el coach está rotulado como sugerencia, y <em>nada cambia hasta que decidas</em>. Sin un coach Pro, los mismos lugares muestran en su lugar una sugerencia basada en reglas, de modo que las pantallas funcionan igual en Free.</p>

        <h3>Dónde aparece el coach</h3>
        <ul>
          <li><strong>Arranque del día y Planifica tu día:</strong> un briefing con un Big 3 sugerido de Q1 y Q2, un orden sugerido, los elementos que podrían salir de hoy, los elementos atascados, hasta tres victorias rápidas, los seguimientos ordenados por urgencia y una intención de una línea que puedes aceptar con <strong>Usar</strong>.</li>
          <li><strong>Revisión diaria:</strong> notas sobre las prioridades sin terminar y la línea de cierre.</li>
          <li><strong>Revisión semanal:</strong> una frase sobre cada uno de los seis primeros pasos.</li>
          <li><strong>Migración mensual:</strong> una sugerencia de liberar, reescribir o conservar una tarea que sigues moviendo.</li>
          <li><strong>Modo de proceso:</strong> Sugerir (<kbd>H</kbd>) y Procesar con sugerencias (<kbd>Shift</kbd> + <kbd>P</kbd>) proponen qué hacer con un elemento de Entradas. Consulta <a href="#process-suggestions">Procesar con sugerencias</a>.</li>
          <li><strong>"¿Por qué está atascada?"</strong> en el diálogo Editar elemento de un elemento que sigue volviendo. Los contadores (antigüedad, movida a mañana, reprogramada) son gratuitos; el diagnóstico escrito forma parte de Pro.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Item-edit-why-stuck.png' | relative_url }}" alt="Diálogo de edición de un elemento en una instalación Free: el panel Por qué sigue volviendo con la antigüedad, los movimientos y las reprogramaciones">
          <figcaption>Los contadores de fricción que muestra toda edición: antigüedad, movimientos y reprogramaciones. En Free, el panel indica que el diagnóstico escrito forma parte de Pro; con Pro o con la prueba, "¿Por qué está atascada?" se lo pide al coach.</figcaption>
        </figure>

        <h3>Proveedores y tus datos</h3>
        <p>Ajustes → Coach elige de dónde proceden las respuestas: <strong>Ninguno</strong>, <strong>Ollama (en este ordenador)</strong>, <strong>Anthropic</strong>, <strong>OpenAI</strong> o <strong>Google Gemini</strong>. Tú indicas el nombre exacto del modelo. No se envía nada hasta que eliges un proveedor.</p>
        <ul>
          <li><strong>Local (Ollama):</strong> <em>Probar conexión</em> comprueba que Ollama se ejecuta en tu ordenador y tiene el modelo. Nada sale de tu equipo.</li>
          <li><strong>Proveedores en la nube:</strong> usas tu propia clave de API. Se guarda en el llavero de tu sistema operativo y no se vuelve a mostrar. Si el sistema no tiene llavero, la clave dura solo hasta que cierras la aplicación.</li>
          <li><strong>Primero el consentimiento:</strong> antes de la primera petición a la nube, un diálogo enumera lo que se enviaría y lo que nunca se envía, y ofrece <em>Mostrar la petición exacta</em>. Eliges <strong>Enviar</strong> o <strong>Cancelar</strong>. <em>Ver qué se envió</em> muestra la última petición, y Ajustes → Coach te permite retirar el consentimiento.</li>
          <li><strong>Qué se envía:</strong> los títulos, cuadrantes y estimaciones de los elementos activos; los títulos y fechas de los seguimientos que vencen; el tiempo libre, el tiempo de reuniones y las cifras de capacidad. <strong>Nunca se envía:</strong> tus notas; los nombres de proyectos, contextos y delegados; los títulos de los eventos del calendario. Las sugerencias del modo de proceso envían solo el título del elemento, con esos nombres sustituidos por marcadores, y el idioma de la app.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Kickoff-cloud-consent.png' | relative_url }}" alt="Diálogo de consentimiento que lista lo que se envía y lo que nunca se envía al proveedor">
          <figcaption>El diálogo de consentimiento: lo que se envía, lo que nunca se envía y la petición exacta cuando la pides.</figcaption>
        </figure>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-coach-Max.png' | relative_url }}" alt="Ajustes: pestaña Coach con las tarjetas de proveedor, modelo, clave y licencia">
          <figcaption>Ajustes → Coach: proveedor, modelo, clave, consentimiento y estado de la licencia.</figcaption>
        </figure>
      </section>

      <!-- SECTION: EDITIONS -->
      <section id="editions" class="docs-section">
        <h2>🪪 Free, Pro y prueba</h2>
        <p>Threadline tiene dos ediciones, y una sola regla las separa: <strong>Pro es el coach de IA</strong>. Todo lo demás de esta guía forma parte de Free, incluidas todas las vías de captura, las revisiones, los feeds de calendario, enviar al calendario, la exportación y el diario de planificación. Free también conserva las sugerencias basadas en reglas.</p>
        {% assign plans = site.data.tools.es.threadline.plans %}
        {% include components/plan-comparison.html plans=plans page="/es/tools/threadline/" %}
        <ul>
          <li><strong>Free:</strong> la aplicación completa y las sugerencias basadas en reglas. No hace falta ninguna clave.</li>
          <li><strong>Prueba:</strong> desde Ajustes → Coach, <strong>Empezar prueba de 14 días</strong> activa el coach de IA durante 14 días. La barra lateral muestra <em>PRUEBA</em> con los días que quedan.</li>
          <li><strong>Pro:</strong> introduce una clave de licencia en Ajustes → Coach y elige <strong>Activar</strong>. La barra lateral muestra <em>PRO</em>. Threadline contacta con el servicio de licencias cuando activas y, después, aproximadamente cada 14 días, enviando la clave y un identificador de dispositivo aleatorio.</li>
          <li><strong>Si una licencia caduca,</strong> Pro sigue activo durante un breve periodo de gracia y después la aplicación vuelve a Free. Tus elementos, planes y revisiones nunca se tocan; solo se desactivan las sugerencias escritas por el modelo.</li>
        </ul>
        <p>La misma comparación, con precios, está en la <a href="{{ '/es/tools/threadline/#gratis-y-pro' | relative_url }}">página de Threadline</a>. Los precios pueden cambiar; el pago siempre muestra el vigente. Los términos de la licencia están en el acuerdo que aceptaste en el primer arranque.</p>
      </section>

      <!-- SECTION: SETTINGS REFERENCE -->
      <section id="settings" class="docs-section">
        <h2>⚙️ Referencia de ajustes y personalización</h2>
        <p>Ajustes tiene once pestañas. Los cambios se guardan automáticamente.</p>

        <div class="services-grid">
          <div class="service-card">
            <h4>1. General</h4>
            <p>Idioma, tema (Sistema, Oscuro, Claro), iniciar al iniciar sesión, cuánto tiempo permanece el aviso de deshacer, horario laboral y días laborables.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-general-Max.png' | relative_url }}" alt="Ajustes: pestaña General">
          </div>
          <div class="service-card">
            <h4>2. Captura</h4>
            <p>El atajo global de captura, las estimaciones rápidas, el umbral de victoria rápida y tus grupos de contexto (renombrar, reordenar, añadir, quitar).</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-capture-Max.png' | relative_url }}" alt="Ajustes: pestaña Captura">
          </div>
          <div class="service-card">
            <h4>3. Planificación</h4>
            <p>La duración por defecto del bloque de enfoque, el paso de extensión, el descanso por defecto, la reserva más larga y No molestar durante los bloques de enfoque (macOS).</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-planning-Max.png' | relative_url }}" alt="Ajustes: pestaña Planificación">
          </div>
          <div class="service-card">
            <h4>4. Revisiones</h4>
            <p>El día y la hora de la revisión semanal, la ventana del recordatorio de la revisión diaria, la ventana de la media de cambios de tarea, la antigüedad de una tarea parada y el plazo del seguimiento de delegadas.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-reviews-Max.png' | relative_url }}" alt="Ajustes: pestaña Revisiones">
          </div>
          <div class="service-card">
            <h4>5. Notificaciones</h4>
            <p>Cada recordatorio de Threadline activado o desactivado: revisión diaria, revisión semanal, migración mensual, el bloque de enfoque empieza pronto y el bloque de enfoque ha terminado. Estos ajustes controlan solo los recordatorios propios de Threadline.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-notifications-Max.png' | relative_url }}" alt="Ajustes: pestaña Notificaciones">
          </div>
          <div class="service-card">
            <h4>6. Calendarios</h4>
            <p>La entrega de enviar al calendario, los feeds de calendario de solo lectura y cada cuánto se sincronizan.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-calendars.png' | relative_url }}" alt="Ajustes: pestaña Calendarios">
          </div>
          <div class="service-card">
            <h4>7. Conectores</h4>
            <p>Fuentes de carpeta que alimentan las Entradas por sí solas: añade una carpeta, activa o desactiva cada conector, sincroniza ahora o elimínalo. Consulta <a href="#connectors">Conectores: fuentes de carpeta</a>.</p>
          </div>
          <div class="service-card">
            <h4>8. Insights</h4>
            <p>Las ventanas que hay detrás de tus cifras: cuántos días atrás mira Estadísticas y cuántos días por delante lista Programado los eventos del calendario.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-insights-Max.png' | relative_url }}" alt="Ajustes: pestaña Insights">
          </div>
          <div class="service-card">
            <h4>9. Coach</h4>
            <p>Proveedor del coach de IA, modelo, clave de API, prueba de Ollama local, consentimiento en la nube y el estado de tu licencia o prueba.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-coach-Max.png' | relative_url }}" alt="Ajustes: pestaña Coach">
          </div>
          <div class="service-card">
            <h4>10. Datos</h4>
            <p>Exportación a JSON, copias de seguridad, restauración, pegar una lista de tareas, retención de la papelera, vaciar la papelera y el diario de planificación.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-data.png' | relative_url }}" alt="Ajustes: pestaña Datos">
          </div>
          <div class="service-card">
            <h4>11. Acerca de</h4>
            <p>La versión, la plataforma y la edición, las licencias y los avisos de terceros, la política de privacidad y la búsqueda automática de actualizaciones.</p>
            <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-about.png' | relative_url }}" alt="Ajustes: pestaña Acerca de">
          </div>
        </div>

        <div class="protocol-box amber">
          <div class="protocol-box__title">Libro frente a aplicación: la pestaña Notificaciones</div>
          <p>El Exercise 3.1 del libro (<em>Process Organization</em>, Before You Start Organizing Your Time) es una auditoría manual: enumera todas las notificaciones activas de tu teléfono, tu portátil y tu tableta, y desactiva las que no necesites en tiempo real. La pestaña Notificaciones no hace esa auditoría. Solo controla los recordatorios propios de Threadline. Haz el ejercicio en tus dispositivos y después deja los recordatorios de Threadline en los pocos que quieras.</p>
        </div>
      </section>

      <!-- SECTION: CALENDAR FEEDS -->
      <section id="calendar-feeds" class="docs-section">
        <h2>🔗 Feeds de calendario</h2>
        <p>Threadline lee tu calendario para que la capacidad sea honesta. Un feed es la dirección de un calendario publicado; Threadline lo descarga y nunca lo modifica. En Ajustes → Calendarios, ponle un nombre al feed, pega su dirección y elige un color. Funcionan el <em>Secret address in iCal format</em> de Google, el enlace <em>Publish a calendar</em> de Office 365 y el enlace <em>Public Calendar</em> de iCloud. Solo se aceptan direcciones <code>https://</code> y <code>webcal://</code>. <strong>Comprobar</strong> te dice si un feed es accesible.</p>
        <p>Los eventos aparecen en Hoy, en la capacidad del arranque del día, en el paso 4 de Planifica tu día (para avisar de solapamientos), en la vista Programado y en el paso 5 de la Revisión semanal. En Avanzado puedes fijar el intervalo de sincronización, cuántos días hacia atrás y hacia delante conservar y el tiempo máximo de descarga. Los feeds son opcionales; sin ninguno, la única acción de calendario es Enviar al calendario, de un solo sentido.</p>
        <p>Algunos eventos recurrentes no se pueden expandir, por ejemplo una serie que se repite cada 30 minutos, a horas fijas del día o en una zona horaria desconocida. Si la última sincronización correcta de un feed omitió alguno, Ajustes → Calendarios muestra <em>N eventos recurrentes no se muestran</em> bajo ese feed. No aparece nada cuando se expandieron todas las series ni cuando el feed está desactivado.</p>
        <p><strong>Sincronizar ahora</strong>, junto a Comprobar, sincroniza al momento todos los calendarios activos y anuncia <em>Calendarios sincronizados</em>; mientras tanto el botón muestra <em>Sincronizando…</em> y no se puede volver a pulsar. Un calendario también se sincroniza en cuanto lo añades. Una sincronización manual reinicia el intervalo automático, así que el servidor del calendario no recibe dos peticiones seguidas.</p>
      </section>

      <!-- SECTION: DATA, BACKUP & IMPORT -->
      <section id="data-backup" class="docs-section">
        <h2>💾 Datos, copias e importación</h2>
        <p>Todo esto vive en Ajustes → Datos.</p>
        <ul>
          <li><strong>Exportar como JSON</strong> escribe tus datos en un archivo que eliges.</li>
          <li><strong>Copias de seguridad:</strong> <em>Hacer una copia ahora</em>, una carpeta de copias a tu elección, una frecuencia (cada 30 días por defecto, comprobada al iniciar la aplicación y mientras funciona) y un modo: <em>Instantánea (historial)</em>, un archivo nuevo cada vez que conserva los últimos 12, o <em>Archivo único</em>, sobrescrito cada vez.</li>
          <li><strong>Antes de que una actualización cambie la base de datos,</strong> Threadline guarda una copia junto a ella, con el nombre de la versión de la aplicación y del esquema que contiene (por ejemplo <code>threadline.db.bak-1.4.1-m0026</code>). Una copia nunca se sobrescribe y se conservan las cinco más recientes. Si la actualización falla, la copia se restaura sola.</li>
          <li><strong>Restaurar desde una exportación:</strong> <em>Importar copia</em> lee una exportación y muestra su fecha, la versión de la aplicación y el número de filas. <strong>Sustituir mis datos</strong> lo reemplaza todo, tras guardar antes una copia de tus datos actuales. La ruta de esa copia se muestra cuando termina.</li>
          <li><strong>Pega una lista de tareas:</strong> una tarea por línea y después <em>Añadir a la bandeja</em>. La aplicación informa de cuántas añadió y cuántas omitió.</li>
          <li><strong>Retención de la papelera</strong> y <strong>Vaciar papelera</strong>, descritos en <a href="#trash">Papelera y recuperación</a>.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-tab-data.png' | relative_url }}" alt="Ajustes: pestaña Datos con las tarjetas de exportación, copia, restauración, pegar una lista, papelera y diario">
          <figcaption>Ajustes → Datos: exportación, copia, restauración, pegar una lista, papelera y el diario de planificación.</figcaption>
        </figure>
      </section>

      <!-- SECTION: PLANNING JOURNAL -->
      <section id="journal" class="docs-section">
        <h2>📓 Diario de planificación</h2>
        <p>El diario de planificación es un registro diario opcional de cómo planificaste. Está <strong>desactivado</strong> por defecto, también después de una actualización. Actívalo con <em>Llevar un diario de planificación</em> en Ajustes → Datos.</p>
        <ul>
          <li><strong>Qué contiene un registro:</strong> el día de la semana y si planificaste por la mañana, por la tarde o por la noche; el tiempo de trabajo, libre y de reuniones en cuartos de hora; y, para cada tarea, su cuadrante, estimación, antigüedad, rango de vencimiento, tipo de contexto, origen y resultado. Cada tarea lleva una referencia aleatoria en lugar de su título.</li>
          <li><strong>Qué nunca contiene:</strong> títulos ni notas de tareas; nombres de proyectos, personas o grupos de contexto; detalles de eventos del calendario.</li>
          <li><strong>Cuándo se escribe:</strong> cuando el día local pasa del último día en que la aplicación estuvo abierta. No se registra nada mientras el diario está desactivado, y no se rellena ningún día pasado.</li>
          <li><strong>Dónde se queda:</strong> en este dispositivo, incluido en tus copias y en la exportación a JSON. Los registros de más de 400 días se eliminan.</li>
        </ul>
        <p><strong>Abrir el diario</strong> muestra cuántos días están registrados y qué incluye y qué nunca incluye un registro. Cada día aparece como una tabla o como su JSON almacenado, y puedes borrar un día tras una confirmación. <em>Buscar mis palabras</em> busca en los valores de texto libre de todos los registros las palabras que introduces, e informa <em>Encontrado</em> con el campo y el número de días, o <em>No encontrado</em>. Al desactivar el diario se ofrece borrarlo; nada se borra sin tu confirmación.</p>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Settings-journal-viewer.png' | relative_url }}" alt="Visor del diario de planificación con los días registrados, el resumen de privacidad y el botón Exportar como JSONL">
          <figcaption>El visor del diario: los días registrados, lo que un registro incluye y nunca incluye, y <strong>Exportar como JSONL</strong>.</figcaption>
        </figure>

        <p><strong>Exportar como JSONL</strong> escribe un registro por línea, del más antiguo al más reciente, mediante el diálogo de guardado. Cada exportación genera referencias nuevas, de modo que dos exportaciones nunca comparten ninguna entre sí ni con el dispositivo. Los días escritos por una versión más reciente de Threadline se dejan fuera y se cuentan en la línea de estado.</p>
      </section>

      <!-- SECTION: UPDATES -->
      <section id="updates" class="docs-section">
        <h2>⬆️ Actualizaciones</h2>
        <p>Una vez al día, Threadline pregunta a GitHub si hay publicada una versión más reciente. La petición envía la versión de tu aplicación y la plataforma, nada sobre ti. Ajustes → Acerca de tiene un interruptor para desactivar la comprobación, y la bandeja del sistema ofrece <strong>Buscar actualizaciones</strong>. Threadline nunca instala nada por sí solo.</p>
        <p>Cuando existe una versión más reciente, un aviso discreto dice <em>Threadline X está disponible</em> y ofrece tres opciones:</p>
        <ul>
          <li><strong>Instalar ahora:</strong> descarga la actualización, la verifica con la clave de firma integrada en la aplicación, la instala y se reinicia. Una actualización que no supera la verificación se rechaza. Aparece en macOS, Windows y el AppImage de Linux; donde la instalación no puede actualizarse sola, solo se muestra <strong>Descargar</strong>.</li>
          <li><strong>Descargar:</strong> abre la página de la versión en tu navegador.</li>
          <li><strong>Más tarde:</strong> oculta el aviso para esa versión.</li>
        </ul>

        <figure class="docs-figure">
          <img src="{{ '/assets/images/threadline/docs/Threadline-Shell-update-notice.png' | relative_url }}" alt="Aviso de actualización con los botones Instalar ahora, Descargar y Más tarde">
          <figcaption>El aviso de actualización: Instalar ahora, Descargar o Más tarde.</figcaption>
        </figure>
      </section>

      <!-- SECTION: KEYBOARD SHORTCUTS -->
      <section id="keyboard-shortcuts" class="docs-section">
        <h2>⌨️ Referencia completa de atajos de teclado</h2>
        <p>Cada acción de una pantalla principal tiene una tecla. Las teclas de una sola letra funcionan solo fuera de los campos de texto, de modo que escribir nunca se interrumpe. La barra fija de la parte inferior de la ventana muestra las teclas de la pantalla en la que estás.</p>

        <table class="shortcuts-table">
          <thead>
            <tr>
              <th>Atajo</th>
              <th>Acción</th>
              <th>Contexto</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Space</kbd></td>
              <td>Abrir la ventana de Captura rápida (se puede cambiar en Ajustes → Captura)</td>
              <td>En todo el sistema</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>K</kbd></td>
              <td>Abrir la paleta de comandos</td>
              <td>En toda la aplicación, también al escribir</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>1</kbd> – <kbd>6</kbd></td>
              <td>Ir a Hoy, Entradas, Matriz, Siguiente, En espera, Proyectos</td>
              <td>En toda la aplicación, también al escribir</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>R</kbd> / <kbd>Cmd/Ctrl</kbd> + <kbd>,</kbd></td>
              <td>Ir a Revisión / ir a Ajustes</td>
              <td>En toda la aplicación, también al escribir</td>
            </tr>
            <tr>
              <td><kbd>P</kbd></td>
              <td>Iniciar el modo de proceso (necesita al menos un elemento en Entradas; cambia a Entradas)</td>
              <td>En toda la aplicación</td>
            </tr>
            <tr>
              <td><kbd>Shift</kbd> + <kbd>P</kbd></td>
              <td>Iniciar el modo de proceso con sugerencias (Pro, con un coach de IA elegido)</td>
              <td>En toda la aplicación</td>
            </tr>
            <tr>
              <td><kbd>N</kbd></td>
              <td>Abrir la barra de captura de la aplicación</td>
              <td>Ventana principal</td>
            </tr>
            <tr>
              <td><kbd>?</kbd></td>
              <td>Abrir esta guía en tu navegador</td>
              <td>En toda la aplicación</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>Z</kbd></td>
              <td>Deshacer el último cambio</td>
              <td>En toda la aplicación</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Shift</kbd> + <kbd>Enter</kbd> / <kbd>Esc</kbd></td>
              <td>Guardar la captura / mostrar el campo de notas / cancelar</td>
              <td>Ventana de Captura rápida</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd></td>
              <td>Guardar la captura, desde el título o desde las notas</td>
              <td>Ventana de Captura rápida</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Esc</kbd></td>
              <td>Guardar la línea / cerrar la barra</td>
              <td>Barra de captura de la aplicación</td>
            </tr>
            <tr>
              <td><kbd>↑</kbd> / <kbd>↓</kbd>, <kbd>Enter</kbd>, <kbd>Esc</kbd></td>
              <td>Moverse por los resultados, ejecutar la entrada resaltada, cerrar</td>
              <td>Paleta de comandos</td>
            </tr>
            <tr>
              <td><kbd>K</kbd></td>
              <td>Abrir el arranque del día</td>
              <td>Hoy, una vez que existe el plan</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd></td>
              <td>Usar el Big 3 sugerido</td>
              <td>Arranque del día</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Esc</kbd></td>
              <td>Paso siguiente (Finalizar en el paso 5) / paso anterior</td>
              <td>Planifica tu día (<kbd>Enter</kbd> se ignora en los campos de texto y en un botón con el foco)</td>
            </tr>
            <tr>
              <td><kbd>I</kbd> / <kbd>A</kbd></td>
              <td>Anotar una interrupción (abre Captura rápida) / abandonar el bloque</td>
              <td>Mientras corre un bloque de enfoque, en cualquier pantalla</td>
            </tr>
            <tr>
              <td><kbd>C</kbd> / <kbd>E</kbd></td>
              <td>Continuar / ampliar 5 minutos</td>
              <td>Diálogo de fin del bloque de enfoque</td>
            </tr>
            <tr>
              <td><kbd>J</kbd> / <kbd>↓</kbd>, <kbd>K</kbd> / <kbd>↑</kbd></td>
              <td>Seleccionar el elemento siguiente / anterior</td>
              <td>Entradas, Papelera</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Esc</kbd></td>
              <td>Editar el elemento seleccionado en el mismo lugar / cancelar la edición</td>
              <td>Entradas, con el inspector enfocado</td>
            </tr>
            <tr>
              <td><kbd>D</kbd>, <kbd>G</kbd>, <kbd>S</kbd>, <kbd>C</kbd></td>
              <td>Hacer, Delegar, Programar, Calendario. Cada una abre su formulario</td>
              <td>Modo de proceso</td>
            </tr>
            <tr>
              <td><kbd>R</kbd>, <kbd>X</kbd></td>
              <td>Referencia, Descartar. Cada una actúa al instante</td>
              <td>Modo de proceso</td>
            </tr>
            <tr>
              <td><kbd>H</kbd></td>
              <td>Sugerir: preguntar al coach por este elemento, o abrir una sugerencia que ya está lista</td>
              <td>Modo de proceso</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Esc</kbd></td>
              <td>Confirmar el campo del formulario en el que estás / cerrar el formulario y después salir del modo de proceso</td>
              <td>Modo de proceso</td>
            </tr>
            <tr>
              <td><kbd>J</kbd> / <kbd>K</kbd></td>
              <td>Seleccionar la tarjeta siguiente / anterior (solo letras; las teclas de flecha no funcionan aquí)</td>
              <td>Matriz</td>
            </tr>
            <tr>
              <td><kbd>1</kbd> – <kbd>4</kbd>, <kbd>D</kbd>, <kbd>G</kbd>, <kbd>X</kbd></td>
              <td>Mover la tarjeta a Q1–Q4, marcar como hecha, delegar, descartar</td>
              <td>Matriz, con una tarjeta seleccionada</td>
            </tr>
            <tr>
              <td><kbd>←</kbd> / <kbd>→</kbd> y <kbd>↑</kbd> / <kbd>↓</kbd>, <kbd>Home</kbd>, <kbd>End</kbd></td>
              <td>Moverse entre las píldoras de contexto</td>
              <td>Siguiente</td>
            </tr>
            <tr>
              <td><kbd>D</kbd>, <kbd>T</kbd>, <kbd>S</kbd></td>
              <td>Hecho, Recuperar, Posponer 3 días</td>
              <td>En espera, con una fila enfocada (<kbd>Tab</kbd>)</td>
            </tr>
            <tr>
              <td><kbd>J</kbd> / <kbd>K</kbd>, <kbd>E</kbd>, <kbd>R</kbd></td>
              <td>Seleccionar una fila, editar el elemento, reprogramar el elemento</td>
              <td>Programado</td>
            </tr>
            <tr>
              <td><kbd>U</kbd>, <kbd>Alt</kbd> + <kbd>Backspace</kbd>, <kbd>Esc</kbd></td>
              <td>Restaurar el elemento seleccionado, iniciar Purgar la papelera (pide confirmación), borrar la selección</td>
              <td>Papelera</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd></td>
              <td>Paso siguiente (Terminar en el paso 4). <kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd> también funciona al escribir</td>
              <td>Revisión diaria</td>
            </tr>
            <tr>
              <td><kbd>Esc</kbd></td>
              <td>Salir del campo, retroceder un paso o salir de la revisión</td>
              <td>Revisión diaria</td>
            </tr>
            <tr>
              <td><kbd>J</kbd> / <kbd>↓</kbd>, <kbd>K</kbd> / <kbd>↑</kbd>; <kbd>T</kbd>, <kbd>X</kbd>, <kbd>E</kbd>, <kbd>S</kbd></td>
              <td>Seleccionar una tarea; pasar a mañana, descartar, editar, reprogramar</td>
              <td>Revisión diaria, paso 2</td>
            </tr>
            <tr>
              <td><kbd>J</kbd> / <kbd>↓</kbd>, <kbd>K</kbd> / <kbd>↑</kbd>; <kbd>P</kbd>, <kbd>D</kbd>, <kbd>S</kbd></td>
              <td>Seleccionar una captura; procesar la bandeja, descartar, reprogramar</td>
              <td>Revisión diaria, paso 3</td>
            </tr>
            <tr>
              <td><kbd>1</kbd> – <kbd>5</kbd>, <kbd>Alt</kbd> + <kbd>B</kbd>, <kbd>Alt</kbd> + <kbd>L</kbd></td>
              <td>Fijar tu energía; saltar al campo Bloqueos o al del aprendizaje</td>
              <td>Revisión diaria, paso 4</td>
            </tr>
            <tr>
              <td><kbd>Cmd/Ctrl</kbd> + <kbd>Enter</kbd></td>
              <td>Confirmar el paso y seguir (terminar en el último paso cuando todos estén hechos)</td>
              <td>Revisión semanal</td>
            </tr>
            <tr>
              <td><kbd>↑</kbd> / <kbd>↓</kbd>, <kbd>K</kbd>, <kbd>D</kbd>, <kbd>X</kbd>, <kbd>Esc</kbd></td>
              <td>Seleccionar una tarea; conservar, delegar (<kbd>Enter</kbd> confirma el nombre), descartar; cancelar o salir</td>
              <td>Migración mensual</td>
            </tr>
            <tr>
              <td><kbd>←</kbd> / <kbd>→</kbd>, <kbd>Home</kbd>, <kbd>End</kbd></td>
              <td>Moverse entre las pestañas</td>
              <td>Ajustes</td>
            </tr>
            <tr>
              <td><kbd>Esc</kbd></td>
              <td>Cancelar la grabación de un nuevo atajo de captura</td>
              <td>Ajustes → Captura</td>
            </tr>
            <tr>
              <td><kbd>Enter</kbd> / <kbd>←</kbd> / <kbd>→</kbd> / <kbd>Esc</kbd></td>
              <td>Siguiente o Finalizar / pantalla explicativa anterior o siguiente / omitir</td>
              <td>Incorporación</td>
            </tr>
            <tr>
              <td><kbd>↑</kbd> / <kbd>↓</kbd>, <kbd>Esc</kbd></td>
              <td>Moverse por las entradas / cerrar el menú</td>
              <td>Menú del elemento (clic derecho)</td>
            </tr>
            <tr>
              <td><kbd>Esc</kbd></td>
              <td>Cerrar el diálogo, el panel o el menú emergente</td>
              <td>Diálogo de edición, arranque del día, panel de la bandeja del sistema</td>
            </tr>
            <tr>
              <td><kbd>N</kbd> / <kbd>1</kbd> / <kbd>O</kbd> / <kbd>,</kbd> / <kbd>Q</kbd></td>
              <td>Captura rápida / Big 3 de hoy / Abrir ventana principal / Preferencias / Salir de Threadline</td>
              <td>Panel de la bandeja del sistema</td>
            </tr>
          </tbody>
        </table>
      </section>

    </article>
  </div>
</div>
