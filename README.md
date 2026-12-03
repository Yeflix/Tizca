# 🦖 Misión Cretácico: Ankylosaurus magniventris

Exposición interactiva, épica y con humor, sobre *Ankylosaurus magniventris*, el "tanque" del Cretácico Superior. Es un solo archivo HTML con un Ankylosaurus 3D animado en WebGL (motor propio, sin librerías). Funciona sin internet, salvo el modo de celulares del duelo. Se adapta a celulares y pide girar la pantalla donde hace falta.

**▶ Pruébalo:** `https://TU-USUARIO.github.io/mision-cretacico/`

## Escenas

| # | Escena | Qué pasa |
|---|---|---|
| 1 | Portada | Título con el Ankylosaurus 3D girando de fondo |
| 2 | Viaje en el tiempo | Un contador retrocede de 2026 a hace 68 millones de años, cruzando el límite K-Pg |
| 3 | Inspección del tanque | Modelo 3D que se puede girar, con 7 puntos interactivos (osteodermos, garrote, nariz…) |
| 4 | ¿Qué tan grande? | Comparación a escala con una persona y un carro; un deslizador ajusta la longitud estimada |
| 5 | Vecindario de Hell Creek | Tarjetas que se voltean: T. rex, Triceratops, Edmontosaurus… y una "especie nueva" |
| 6 | **Duelo de garrotes** | Al mejor de 3 rondas (atardecer, atardecer rojo y noche), con combos, contraataque, un especial por dinosaurio y repetición del K.O. Eliges entre Ankylosaurus, Zuul o Euoplocephalus; 6 movimientos, parada perfecta, cámara lenta, K.O., narrador con voz, bombas del volcán y un T. rex. Dos equipos en un teclado, contra la computadora o con celulares como control |
| 7 | Quiz por equipos | 9 preguntas con marcador; el ganador del duelo empieza con 3 puntos |
| 8 | Final | Impacto del asteroide, informe médico del Dr. Tizca y fiesta con el dino de gorrito, globos y fuegos artificiales |

## Controles

| Tecla | Acción |
|---|---|
| `→` / `Espacio` / `PageDown` | Avanzar (también funciona con un clicker de presentaciones) |
| `←` / `PageUp` | Volver |
| `F` | Pantalla completa |
| `S` | Activar o quitar el sonido |
| `C` | Configurar: nombre, estatura, foto y enlace |
| `A` `S` `D` `W` · `Q` `E` · `R` | Duelo, Equipo Rojo: garrotazo, coletazo, coraza, súper · alejarse, acercarse · especial |
| `J` `K` `L` `I` · `O` `U` · `P` | Duelo, Equipo Azul: garrotazo, coletazo, coraza, súper · alejarse, acercarse · especial |
| `Q` `E` / `U` `O` | Al elegir luchador: cambiar de dinosaurio |
| `A` / `L` | Quiz: un punto para Rojo / Azul |
| `1`–`4` | Marcar una respuesta del quiz |
| `R` | Repetir la escena (viaje, duelo, final) |
| `B` | En el final: más confeti y la canción otra vez |

## Jugar con celulares (misma red Wi-Fi)

1. Abre la versión publicada en GitHub Pages en la computadora conectada a la TV (no el archivo local).
2. Conecta la computadora y todos los celulares **al mismo Wi-Fi**. La computadora necesita internet solo para crear la sala.
3. En el duelo elige **📱 Con celulares**. Aparecen un código QR y un código de sala de 4 dígitos.
4. Cada persona escanea el QR (o abre `…/?ctrl` y escribe el código) y elige **Rojo**, **Azul** o **Público**.
   - **Jugadores:** el celular es el control con los 7 movimientos. Pueden activar *agitar para cargar el súper*, y el celular vibra cuando les pegan.
   - **Público:** toca para animar. Al llenar la barra, ese equipo se cura o recibe energía. También puede lanzar bombas (una cada 15 s por persona).
5. Arriba a la derecha del celular se ve la señal en milisegundos. Si se corta, se reconecta solo.

Cómo funciona: la computadora de la TV calcula toda la partida y los celulares solo envían botones (conexión directa WebRTC con PeerJS). El garrotazo compensa el retraso de la red usando la señal medida.

## Personalizar

Pulsa `C` y cambia el nombre del cumpleañero, su estatura (sirve para comparar tamaños) y su foto. La foto se pone en los garrotes del duelo, en la comparación de tamaños y en el final. **La foto se queda en el navegador de quien la sube (localStorage) y no se sube al repositorio ni a ningún servidor.**

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub llamado `mision-cretacico`.
2. Sube `index.html` y este `README.md` (con **Add file → Upload files**, o por `git push`).
3. Ve a **Settings → Pages**, en *Source* elige **Deploy from a branch**, y luego la rama `main` con la carpeta `/ (root)`. Pulsa **Save**.
4. En uno o dos minutos la web queda en `https://TU-USUARIO.github.io/mision-cretacico/`.

## Fuentes

- Arbour, V. M. y Mallon, J. C. (2017). *Unusual cranial and postcranial anatomy in the archetypal ankylosaur Ankylosaurus magniventris*. FACETS 2: 764–794. Datos de tamaño, masa, número de ejemplares, narinas, osteodermos y garrote.
- Arbour, V. M., Zanno, L. E. y Evans, D. C. (2022). Paleopathological evidence for intraspecific combat in ankylosaurid dinosaurs. *Biology Letters* 18: 20220404. Las lesiones de *Zuul crurivastator*.
- Bourke, J. M., Porter, W. R. y Witmer, L. M. (2018). Convoluted nasal passages function as efficient heat exchangers in ankylosaurs (Dinosauria: Ornithischia: Thyreophora). *PLOS ONE* 13(12): e0207381.
- Brown, B. (1908). The Ankylosauridae, a new family of armored dinosaurs from the Upper Cretaceous. *Bulletin of the AMNH* 24.

Las bromas son responsabilidad exclusiva del expositor. 🎂
