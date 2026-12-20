# ARA 2636 — Meteorologist · Snow: detailed usage guide

## English

### What this agent is for
ARA 2636 is a local-first, trilingual (EN/PT/ES) earth & climate agent page themed on **Snow** and voiced as a **Meteorologist**. Where a forecast gives you raw numbers — temperature, wind, expected snowfall — this page helps you translate them into impacts: how cold exposed skin will feel in the wind, and how much liquid water a snowpack actually stores. That translation is the meteorologist's daily craft: turning observations into decisions about clothing, travel, roofs, rivers and reservoirs. Everything runs in your browser from a single `index.html`, with no account, tracking or network call, so it works at a weather station, in a classroom or offline in the field.

### Opening the page
Open the published GitHub Pages site, or download the repository and open `index.html` in any modern browser. No build step or install is needed. Switch language (EN / PT / ES) in the header; the choice is stored locally and every label, hint and result sentence is translated.

### The tools, one by one
1. **Wind chill estimator.** Enter air temperature (°C) and wind speed (km/h) from a station observation or forecast. The agent reports the felt temperature and a risk band in plain language. A meteorologist uses this to word a cold-weather advisory: −8 °C sounds mild until 50 km/h wind makes it feel near −20 °C, which changes the advice from “dress warmly” to “cover exposed skin; frostbite is possible in minutes”.
2. **Snow water equivalent (SWE).** Enter snow depth (cm) and density if measured. The agent estimates the millimetres of liquid water in the pack. This is the number hydrologists care about: 40 cm of fresh powder may hold only ~40 mm of water, while 40 cm of ripe spring snow can hold three times more, with direct consequences for meltwater runoff and flood outlooks.
3. **Guided checks.** Prompts help you sanity-check inputs the way an observer would: Is the wind a sustained value or a gust? Was depth measured on a board in a sheltered spot or in a drift? Each check nudges you toward representative measurements before you trust the result.

### A recommended workflow
- **Morning observation:** enter the 07:00 temperature, wind and new-snow depth; record felt temperature and SWE alongside the raw values.
- **Forecast briefing:** run the expected afternoon wind against the morning temperature to see whether conditions worsen even if temperature rises.
- **Melt season:** track SWE weekly; a falling SWE with warm nights signals ripening snowpack and rising runoff.
- **Verification:** after an event, compare what the tools suggested with observed impacts (frostbite reports, runoff peaks) and note the bias for next time.

### Reading results like a meteorologist
Treat outputs as estimates with uncertainty, not measurements. Wind chill assumes a walking person and exposed skin; shelter, sun and clothing change the real risk. SWE depends strongly on density, which varies layer by layer; a single density is a simplification. Always pair this page with official forecasts and warnings — it explains impacts, it does not replace a meteorological service.

### Your data
Inputs and language preference stay in local browser storage. Nothing is uploaded; clearing site data resets defaults.

### Troubleshooting
- *Wind in m/s?* Multiply by 3.6 to get km/h before entering.
- *Felt temperature equals air temperature:* expected in calm or warm conditions, where wind chill is not defined.
- *SWE seems low for deep snow:* fresh powder is mostly air; check the density you assumed.

### Verifying the project
Run `node tests/run.mjs` (Node 20). Tests check the trilingual strings, snow tools and banner reference.

---

## Português (pt-BR)

### Para que serve este agente
O ARA 2636 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), com tema **Neve** e voz de **Meteorologista**. Onde a previsão entrega números brutos — temperatura, vento, neve esperada — esta página ajuda a traduzi-los em impactos: quanto frio a pele exposta sente no vento e quanta água líquida um manto de neve realmente guarda. Essa tradução é o ofício diário do meteorologista: transformar observações em decisões sobre roupa, deslocamento, telhados, rios e reservatórios. Tudo roda no navegador a partir de um único `index.html`, sem conta, rastreamento ou rede, numa estação meteorológica, numa sala de aula ou offline em campo.

### Abrindo a página
Abra o site publicado no GitHub Pages ou baixe o repositório e abra `index.html` em qualquer navegador moderno. Sem build ou instalação. Troque o idioma (EN / PT / ES) no cabeçalho; a escolha fica guardada localmente e cada rótulo, dica e frase de resultado é traduzida.

### As ferramentas, uma a uma
1. **Estimador de sensação térmica pelo vento.** Informe temperatura do ar (°C) e velocidade do vento (km/h) de uma observação ou previsão. O agente mostra a temperatura sentida e uma faixa de risco em linguagem simples. O meteorologista usa isso para redigir um aviso de frio: −8 °C parece ameno até que vento de 50 km/h faça sentir perto de −20 °C, mudando o conselho de “vista-se bem” para “cubra a pele exposta; congelamento é possível em minutos”.
2. **Equivalente em água da neve (SWE).** Informe profundidade (cm) e densidade, se medida. O agente estima os milímetros de água líquida no manto. É o número que interessa aos hidrólogos: 40 cm de neve fresca podem guardar só ~40 mm de água, enquanto 40 cm de neve madura de primavera guardam três vezes mais, com consequências diretas para escoamento de degelo e risco de cheia.
3. **Verificações guiadas.** Perguntas ajudam a conferir as entradas como um observador: o vento é sustentado ou rajada? A profundidade foi medida numa tábua abrigada ou numa acumulação? Cada verificação orienta para medições representativas antes de confiar no resultado.

### Fluxo recomendado
- **Observação da manhã:** informe temperatura, vento e neve nova das 07:00; registre temperatura sentida e SWE junto aos valores brutos.
- **Briefing de previsão:** combine o vento esperado da tarde com a temperatura da manhã para ver se as condições pioram mesmo com aquecimento.
- **Época de degelo:** acompanhe o SWE semanalmente; SWE caindo com noites quentes indica manto amadurecendo e escoamento subindo.
- **Verificação:** depois de um evento, compare as sugestões das ferramentas com impactos observados e anote o viés para a próxima vez.

### Lendo resultados como meteorologista
Trate as saídas como estimativas com incerteza, não medições. O wind chill supõe pessoa caminhando e pele exposta; abrigo, sol e roupa mudam o risco real. O SWE depende fortemente da densidade, que varia camada a camada; uma densidade única é simplificação. Combine sempre com previsões e avisos oficiais — a página explica impactos, não substitui um serviço meteorológico.

### Seus dados
Entradas e idioma ficam no armazenamento local do navegador. Nada é enviado; limpar os dados do site restaura os padrões.

### Solução de problemas
- *Vento em m/s?* Multiplique por 3,6 para obter km/h.
- *Temperatura sentida igual à do ar:* esperado com calma ou calor, onde o wind chill não se define.
- *SWE baixo para neve profunda:* neve fresca é quase só ar; confira a densidade assumida.

### Verificando o projeto
Execute `node tests/run.mjs` (Node 20). Os testes conferem strings trilíngues, ferramentas de neve e o banner.

---

## Español

### Para qué sirve este agente
ARA 2636 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), con tema **Nieve** y voz de **Meteorólogo**. Donde el pronóstico entrega números brutos — temperatura, viento, nieve esperada — esta página ayuda a traducirlos en impactos: cuánto frío siente la piel expuesta con el viento y cuánta agua líquida guarda realmente un manto de nieve. Esa traducción es el oficio diario del meteorólogo: convertir observaciones en decisiones sobre ropa, desplazamientos, techos, ríos y embalses. Todo funciona en el navegador desde un único `index.html`, sin cuenta, rastreo ni red, en una estación meteorológica, un aula o sin conexión en el campo.

### Abrir la página
Abre el sitio publicado en GitHub Pages o descarga el repositorio y abre `index.html` en cualquier navegador moderno. Sin compilación ni instalación. Cambia el idioma (EN / PT / ES) en el encabezado; la elección se guarda localmente y cada etiqueta, ayuda y frase de resultado está traducida.

### Las herramientas, una a una
1. **Estimador de sensación térmica por viento.** Ingresa temperatura del aire (°C) y velocidad del viento (km/h) de una observación o pronóstico. El agente muestra la temperatura sentida y una banda de riesgo en lenguaje sencillo. El meteorólogo lo usa para redactar un aviso de frío: −8 °C parece suave hasta que un viento de 50 km/h hace sentir cerca de −20 °C, cambiando el consejo de “abrígate” a “cubre la piel expuesta; la congelación es posible en minutos”.
2. **Equivalente en agua de la nieve (SWE).** Ingresa profundidad (cm) y densidad si se midió. El agente estima los milímetros de agua líquida en el manto. Es el número que importa a los hidrólogos: 40 cm de nieve fresca pueden guardar solo ~40 mm de agua, mientras que 40 cm de nieve madura de primavera guardan tres veces más, con consecuencias directas para la escorrentía de deshielo y el riesgo de crecidas.
3. **Comprobaciones guiadas.** Preguntas ayudan a revisar las entradas como un observador: ¿el viento es sostenido o racha? ¿La profundidad se midió en una tabla resguardada o en una acumulación? Cada comprobación orienta hacia mediciones representativas antes de confiar en el resultado.

### Flujo recomendado
- **Observación de la mañana:** ingresa temperatura, viento y nieve nueva de las 07:00; registra temperatura sentida y SWE junto a los valores brutos.
- **Briefing de pronóstico:** combina el viento esperado de la tarde con la temperatura de la mañana para ver si las condiciones empeoran aunque suba la temperatura.
- **Época de deshielo:** sigue el SWE semanalmente; un SWE en descenso con noches cálidas indica manto madurando y escorrentía en aumento.
- **Verificación:** después de un evento, compara las sugerencias con los impactos observados y anota el sesgo para la próxima vez.

### Leer resultados como meteorólogo
Trata las salidas como estimaciones con incertidumbre, no mediciones. El wind chill supone una persona caminando y piel expuesta; refugio, sol y ropa cambian el riesgo real. El SWE depende mucho de la densidad, que varía capa a capa; una sola densidad es una simplificación. Combínalo siempre con pronósticos y avisos oficiales: la página explica impactos, no sustituye a un servicio meteorológico.

### Tus datos
Las entradas y el idioma quedan en el almacenamiento local del navegador. Nada se sube; borrar los datos del sitio restaura los valores por defecto.

### Solución de problemas
- *¿Viento en m/s?* Multiplica por 3,6 para obtener km/h.
- *Temperatura sentida igual a la del aire:* esperado con calma o calor, donde el wind chill no se define.
- *SWE bajo para nieve profunda:* la nieve fresca es casi solo aire; revisa la densidad supuesta.

### Verificar el proyecto
Ejecuta `node tests/run.mjs` (Node 20). Las pruebas comprueban las cadenas trilingües, las herramientas de nieve y el banner.
