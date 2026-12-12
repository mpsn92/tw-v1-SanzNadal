# TW-V1 · Página de un festival

Página web promocional para un festival de música, desarrollada con **Vue 3** (Composition API) y **Tailwind CSS**. Incluye una cabecera a pantalla completa con fondo degradado, una cuenta atrás en tiempo real, el cartel de artistas, la programación por días y tarjetas de precios con la opción recomendada destacada.

**Autor/a:** Mari Paz Sanz Nadal
**Asignatura:** Diseño de interfaces
**Curso:** DAW
**Código del ejercicio:** TW-V1

---

## 🧰 Tecnologías utilizadas

- [Vue 3](https://vuejs.org/) con Composition API y `<script setup>`.
- [Vite](https://vitejs.dev/) como bundler y servidor de desarrollo.
- [Tailwind CSS v4](https://tailwindcss.com/) integrado mediante el plugin oficial `@tailwindcss/vite`.
- JavaScript moderno (`ref`, `onMounted`, `onUnmounted`, `setInterval`, clases dinámicas con `:class`).
- **Sin archivos CSS propios**: todo el diseño se ha maquetado con clases de utilidad de Tailwind.

---

## ✅ Requisitos previos

- **Node.js** en versión LTS (≥ 18) y **npm** instalados.
- Editor recomendado: Visual Studio Code.
- Git configurado y cuenta en GitHub o GitLab.

---

## 🚀 Instalación y ejecución

1. Clona el repositorio:

   ```bash
   git clone https://github.com/[tu-usuario]/tw-v1-[apellido].git
   cd tw-v1-[apellido]
   ```

2. Instala las dependencias:

   bash
   npm install`

3. Arranca el servidor de desarrollo:

   **bash**

   ```
   npm run dev
   ```

4. Genera la build de producción (opcional):

```
npm run build
npm run preview
```

tw-v1-[apellido]/
├── src/
│ ├── components/
│ │ ├── Header.vue # Cabecera a pantalla completa con degradado
│ │ ├── Countdown.vue # Cuenta atrás en tiempo real
│ │ ├── Lineup.vue # Cartel de artistas
│ │ ├── Schedule.vue # Programación por días (con pestañas)
│ │ ├── Tickets.vue # Tarjetas de precios
│ │ └── Footer.vue # Pie de página con redes sociales
│ ├── App.vue # Composición principal
│ ├── style.css # Solo contiene @import "tailwindcss";
│ └── main.js
├── vite.config.js # Configuración del plugin de Tailwind
├── package.json
└── README.md

---

### 🚀 ¿Qué hacemos ahora?

1. **Verifica en local**: Arranca el servidor con `npm run dev` y comprueba que:
   - La cuenta atrás avanza segundo a segundo.
   - Al hacer clic en las pestañas de los días, los eventos cambian.
   - La tarjeta VIP está más alta y tiene un borde rosa.
2. **Sube a GitHub**: Crea el repo vacío en GitHub (`tw-v1-apellido`), haz los 5 commits progresivos (como te expliqué en ejercicios anteriores) y haz `git push`.
