# 💌 Invitación XV Años — Kimberly Jackelin

Invitación digital lista para publicar en internet (Vercel). Aquí tienes **todo lo necesario**.

---

## 📁 ¿Qué hay en esta carpeta?

```
produccion/
├── index.html        ← La invitación (página principal)
├── support.js        ← Motor que hace funcionar la invitación (NO borrar)
├── assets/           ← Imágenes y la canción
│   ├── cancion.mp4
│   ├── kimberly-foto.png
│   ├── galeria-1.png … galeria-3.png
│   ├── artista-*.png
│   ├── iglesia.png / salon.png
└── README.md         ← Este instructivo
```

> ⚠️ **Importante:** los 3 elementos (`index.html`, `support.js` y la carpeta `assets/`) deben ir **siempre juntos**. Si separas o renombras alguno, la invitación deja de verse bien.

---

## 🖥️ Paso 1 — Abrir en Visual Studio Code

1. Abre **Visual Studio Code**.
2. Menú **Archivo → Abrir carpeta…** (File → Open Folder) y elige esta carpeta `produccion`.
3. (Recomendado) Instala la extensión **"Live Server"** para verla en tu navegador mientras editas:
   - Clic en el ícono de Extensiones (cuadritos) → busca **Live Server** → **Install**.
   - Luego, clic derecho sobre `index.html` → **"Open with Live Server"**.
   - Se abrirá en tu navegador. ✅

> 💡 No la abras con doble clic directo (file://) — algunas cosas (como la música) funcionan mejor servidas por Live Server o ya publicada en internet.

---

## 🚀 Paso 2 — Publicar en producción con Vercel

Tienes **3 formas**. La más fácil es la **A (arrastrar y soltar)**.

### Opción A — Subir la carpeta (la más sencilla, sin instalar nada)
1. Entra a **https://vercel.com** y crea tu cuenta (puedes usar tu correo o GitHub).
2. En el panel, clic en **"Add New…" → "Project"**.
3. Busca la opción de **deploy manual / "Deploy"** y **arrastra esta carpeta `produccion`** completa.
   - Si te pregunta el *Framework Preset*, elige **"Other"** (Otro).
4. Clic en **"Deploy"**. En ~30 segundos te dará un enlace tipo `https://invitacion-kimberly.vercel.app` 🎉

### Opción B — Con GitHub (recomendado si vas a hacer cambios después)
1. Sube esta carpeta a un repositorio de **GitHub**.
2. En Vercel: **"Add New… → Project" → Import** tu repositorio.
3. Framework Preset: **"Other"** → **Deploy**.
4. Cada vez que cambies algo en GitHub, Vercel publica solo. ✨

### Opción C — Con la terminal (Vercel CLI)
```bash
npm i -g vercel      # instalar una vez
cd produccion        # entrar a la carpeta
vercel               # sigue las instrucciones; elige "Other"
vercel --prod        # publicar a producción
```

---

## 🔐 Paso 3 (MUY IMPORTANTE) — Reglas de Firestore permanentes

Tu base de datos está en **modo de prueba**, que **caduca a los ~30 días**. Como tu evento es en **noviembre**, debes poner reglas permanentes o el muro de mensajes dejará de funcionar antes de la fiesta.

1. Entra a **https://console.firebase.google.com** → proyecto **Invitacion Kimberly**.
2. Menú **Firestore Database** → pestaña **"Rules"** (Reglas).
3. Borra todo y **pega exactamente esto**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /wishes/{doc} {
      allow read, write: if true;
    }
  }
}
```

4. Clic en **"Publish"** (Publicar). ✅ Listo, sin fecha de caducidad.

---

## 💛 Tu panel de administradora (muro de mensajes con aprobación)

- Los invitados escriben su mensaje → queda **pendiente** (no se publica solo).
- Para aprobarlos: en la invitación, toca el **iconito de llave** (abajo a la izquierda) → escribe tu **PIN: `1960`**.
- Ahí puedes **Aprobar / Ocultar / Borrar** cada mensaje. Lo aprobado aparece **en vivo** en el muro para todos.

> 🔒 Para cambiar el PIN: abre `index.html`, busca `_ADMIN_PIN = '1960'` y cambia el número.

---

## ❓ Dudas frecuentes

- **La música no suena al abrir en mi compu (doble clic):** ábrela con Live Server o ya publicada en Vercel. En celular funciona en cuanto el invitado toca/desliza para abrir el sobre.
- **Quiero cambiar una foto:** reemplaza el archivo dentro de `assets/` **con el mismo nombre** y vuelve a publicar.
- **El muro no muestra mensajes:** revisa que publicaste las reglas de Firestore (Paso 3) y que aprobaste el mensaje desde tu panel.

¡Felicidades por los XV de Kimberly! 🦋💛
