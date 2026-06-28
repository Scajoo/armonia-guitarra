# 🎸 Armonía para Guitarra

Aplicación web para **crear progresiones de acordes interesantes** y verlas/tocarlas directamente sobre la guitarra. Traslada los recursos de un método de armonía visual (basado en colores y emojis) al mástil: eliges qué quieres transmitir, la app construye la progresión, te la muestra en **diapasón y tablatura**, te deja escucharla y luego la tocas tú.

Es **un único archivo `index.html`**, sin dependencias externas y con el audio sintetizado en el navegador, así que funciona sin conexión y se publica en GitHub Pages tal cual.

---

## ✨ Qué hace

- **💭 Qué transmitir** — eliges una intención (luminoso, épico, melancólico, soñador, tensión→reposo…) y se genera una progresión con los recursos del método.
- **🎹 Acordes de la tonalidad** — los 7 grados coloreados por su **función** (tónica, subdominante, dominante) con los iconos del método.
- **🌶️ Recursos** — dominantes secundarias (y su **cadena** apilada), segundos secundarios, sus4, préstamos de la tonalidad extendida (bIII, bVI, bVII)… con guía de cómo y dónde usarlos.
- **📊 Tabla** — tabla interactiva de dominantes secundarias.
- **🎓 Maestros** — una amplia colección de progresiones **explicadas por analistas de música**, además de progresiones características de distintos **grupos de música** y de **compositores de bandas sonoras de cine**, cada una con su teoría y referencias. (La base de datos está en `maestros.md`.)
- **Modos griegos** — Lidio, Jónico (Mayor), Mixolidio, Dórico, Eólico (menor), Frigio y Locrio, con la **nota característica** resaltada en el diapasón.
- **Círculo de quintas** — con tu tonalidad iluminada y el **recorrido** de la progresión dibujado encima. Incluye herramienta de **modulación** (sugiere acorde pivote → dominante → nueva tónica).
- **Tablero de progresión** — todos los acordes dibujados a la vez (**diapasón + tablatura**), con **conectores** que explican la relación entre cada par (cadencia con nombre, movimiento de la fundamental en el círculo, notas en común).
- **Estrategias de voicing** — Auto, Misma zona, Cejilla, Abiertos + capo, y **shell chords** (raíz en 6ª/5ª/4ª o misma zona).
- **Reproducción** — rasgueo o **arpegios** (ascendente, descendente, vaivén, bajo+acorde) con velocidad ajustable, **8 timbres** (guitarra, nylon, piano, rhodes, cuerdas, órgano, campana, sinte), tempo y duración por acorde.
- **Editor de acordes** — cambias la **base** (mayor/menor/dim/aug/sus) y **añades extensiones combinables** (6, 7, maj7, 9, 11), eliges **en qué cuerda va la tónica**, y puedes **volver al original**.
- **Extras** — overlay de la escala alrededor del acorde, toggle **dedos / notas + grados**, nombres en **ES/EN**, **arrastrar para reordenar**, y **exportar/importar** la progresión como **texto plano** (sin que la app guarde nada).

---

## ▶️ Cómo usar

1. Abre la app en el navegador.
2. Elige una intención o ve añadiendo acordes; aparecerán en el tablero con su diagrama.
3. Pulsa **▶ Tocar** para escucharla (el sonido arranca con el primer toque, por la política de los navegadores).
4. Toca el ✎ de un acorde para editarlo o elegir cómo tocarlo en el mástil.
5. Con **📋 Exportar** copias la progresión a una nota; con **📥 Importar** la recuperas en otra sesión.

---

## 🌐 Publicar en GitHub Pages

Al ser un sitio estático no hace falta compilar nada:

1. Sube `index.html` (y opcionalmente `maestros.md`) al repositorio.
2. En **Settings → Pages**, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)` y guarda.
3. A los pocos segundos tendrás la URL `https://TU-USUARIO.github.io/armonia-guitarra/`.
4. Ábrela en el iPad y usa **Compartir → Añadir a pantalla de inicio** para tenerla como una app a pantalla completa.

---

## 🛠️ Tecnología

- HTML + CSS + JavaScript *vanilla*, en un solo archivo.
- Audio generado en tiempo real con la **Web Audio API** (sin samples ni CDNs).
- Afinación estándar EADGBe.

---

## 📄 Notas

- Las digitaciones son orientativas.
- Inspirada en un **método de armonía visual** que usa colores y emojis para representar las funciones armónicas.
- Proyecto personal de aprendizaje.
