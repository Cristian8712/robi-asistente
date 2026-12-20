<div align="center">

<h1>🤖 Robi</h1>
<p><b>Asistente de voz con cara de robot animada</b><br>que da una segunda vida a una tablet Android vieja</p>

<img src="robi.png" alt="La cara de Robi" width="80%" />

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white" />
</p>

<a href="https://cristian8712.github.io/robi-asistente/"><img src="https://img.shields.io/badge/▶_Pruébalo_en_vivo-5ff3ff?style=for-the-badge&logoColor=black" alt="Pruébalo en vivo" /></a>

<sub>Ábrelo en Chrome (móvil, tablet u ordenador) y toca la cara para hablarle.</sub>

</div>

## 💡 La idea

Tenía en casa una tablet con **Android 8** que ya no servía para casi nada. Los asistentes existentes no funcionaban en una versión tan antigua o no tenían una cara que reaccionara, así que hice el mío: un asistente tipo Alexa, pensado sobre todo para que lo usen niños, con una cara de robot que escucha, piensa y habla.

## ✨ Qué hace

- 👀 **Cara animada**: parpadea y mira a los lados; se pone **verde** al escuchar, **amarilla** al pensar y mueve la boca al hablar.
- 🎙️ **Toca la cara para hablarle.** Tras responder vuelve a escuchar para seguir la conversación (se puede desactivar).
- ⏰ **Sin IA**: dice la hora y el día, pone temporizadores («pon un temporizador de 5 minutos») y cuenta chistes.
- 🎵 **Música**: «pon música de…» muestra un botón para abrirla en YouTube.
- 🧠 **Con Gemini**: responde a cualquier pregunta y cuenta cuentos, con respuestas cortas, alegres y adaptadas a niños.
- 🛡️ **Robusto**: si un modelo de Gemini está saturado prueba automáticamente con otro, muestra el error real en pantalla y tiene un botón **«Probar cerebro»** para diagnosticar.

## 🛠️ Cómo está hecho

| Parte | Tecnología |
|---|---|
| App | Un único `index.html` con HTML, CSS y JavaScript, sin dependencias |
| Oído y voz | Web Speech API (`SpeechRecognition` y `speechSynthesis`) |
| Cerebro | API de Google Gemini, con varios modelos de respaldo |
| Publicación | GitHub Pages / Netlify (hace falta HTTPS para usar el micrófono) |

## 🚀 Cómo usarlo

1. Abre la [demo en vivo](https://cristian8712.github.io/robi-asistente/) en Chrome, o publica `index.html` en cualquier hosting con **HTTPS**.
2. Acepta el permiso del micrófono y toca la cara para hablarle.
3. Para las preguntas libres, consigue una clave gratuita en [Google AI Studio](https://aistudio.google.com/apikey) y pégala en ⚙️.
4. En el menú de Chrome, elige **«Añadir a pantalla de inicio»** para usarlo como una app.

> 🔐 La clave de Gemini se guarda **solo en el dispositivo** (`localStorage`); no va en el código. Sin clave, Robi sigue diciendo la hora, poniendo temporizadores y contando chistes.

## 🚧 Próximos pasos

- [ ] App Android (APK) con palabra de activación, sin tener que tocar la pantalla
- [ ] Más expresiones en la cara
- [ ] Recordatorios y rutinas

---

<div align="center"><sub>Hecho por <a href="https://github.com/Cristian8712">Cristian Martínez</a> 🔧➡️💻</sub></div>
