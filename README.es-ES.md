

# 🌌 Arabianuxt — Kit de Panel de Control (Dashboard) Moderno Nuxt 4 + Tailwind v4

**Autor:** [Abdallah Samy](https://www.linkedin.com/in/abdallah-samy/)  
**GitHub:** [@abdallhsamy](https://github.com/abdallhsamy)

---

## 🚀 Descripción general

Arabianuxt es una **plantilla de panel de control Nuxt 4 moderna, elegante y lista para producción** construida con:

- ⚡ **Nuxt 4**, TypeScript y Vite
- 🎨 **Tailwind CSS v4** con degradados glassmórficos
- 🧩 **Pinia** con setup stores
- 🧠 **Editor Tiptap Pro** con comandos slash de IA
- 🔒 **Nuxt-Security + CSP** para entornos empresariales
- 💅 Soporte nativo para **modo oscuro / claro / RTL**

Perfecto para SaaS, paneles de administración, herramientas internas y dashboards para startups.

---

## ✨ Características

| Categoría           | Descripción                                                                         |
| ------------------- | ----------------------------------------------------------------------------------- |
| **Sistema UI**      | Componentes reutilizables: botones, modales, tablas, dicas, alertas, insignias, formularios, etc. |
| **Editor IA**       | Comandos slash `/rewrite`, `/summarize`, `/translate`, controles de tono y longitud   |
| **Diseño**          | Tokens atómicos de Tailwind v4, degradados y glassmorfismo                            |
| **Seguridad**       | Encabezados Nuxt-Security, CSP, protección contra XSS                                |
| **Rendimiento**     | Rutas con carga diferida (lazy-loaded), SSR híbrido Vite + Nuxt                       |
| **Experiencia DX**  | TypeScript estricto, ESLint + Prettier, Vitest + Vue Test Utils                       |
| **Accesibilidad**   | Componentes semánticos con soporte de teclado                                        |

---

## 🧰 Pila Tecnológica

- **Nuxt 4**
- **TypeScript**
- **Tailwind CSS v4**
- **Pinia (setup syntax)**
- **Tiptap v3**
- **Lucide Icons**
- **Vitest + Vue Test Utils**
- **Nuxt Security**
- **ESLint + Prettier**

---

## 🧑‍💻 Cómo empezar

```bash
# 1. Clonar el repositorio
git clone https://github.com/abdallhsamy/arabianuxt.git
cd arabianuxt

# 2. Instalar dependencias
yarn install

# 3. Ejecutar servidor de desarrollo
yarn dev
```

Abre [http://localhost:3000](http://localhost:3000)

---

## 🧩 Estructura

```bash
app/
 ├─ components/Ui/
 │   ├─ Form/
 │   ├─ Dashboard/
 │   ├─ Common/
 │   └─ Editor/
 ├─ layouts/
 │   ├─ default.vue
 │   ├─ auth.vue
 ├─ pages/
 │   ├─ index.vue        # Landing
 │   ├─ dashboard/
 │   └─ auth/
 ├─ store/
 │   └─ useUserStore.ts
 ├─ assets/
 │   └─ css/main.css
```

---

## 🧠 Integración con IA

El editor enriquecido incluye un controlador de IA extensible:

```ts
const aiHandler = async ({ action, text }) => {
  const res = await $fetch("/api/ai", { method: "POST", body: { action, text } });
  return res.result;
};
```

Conéctalo a:

- OpenAI / Anthropic

- Ollama local

- Tu backend personalizado

---

## 🧪 Pruebas

```bash
yarn test
```

---

## 🤝 Contribuir

1.  Haz un fork de este repositorio

2.  Crea tu rama de funcionalidad:  
    `git checkout -b feature/awesome-feature`

3.  Realiza commit de los cambios:  
    `git commit -m "feat: add awesome feature"`

4.  Sube (push) la rama:  
    `git push origin feature/awesome-feature`

5.  Abre un Pull Request

Todas las contribuciones son bienvenidas: correcciones de UI, documentación, nuevos componentes o mejoras de IA.

---

## 🧭 Hoja de ruta

- Sitio de documentación con playground de componentes

- i18n (árabe / inglés)

- Generador por CLI (`npx create-arabianuxt`)

- Constructor de temas (paletas de marcas/claro/oscuro)

- Extensión de snippets para VS Code

- Plugin de asistente de IA (módulo para Nuxt)

---

## 🧑‍🚀 Autor

**Abdallah Samy** — Consultor Técnico e Ingeniero de Software

- 🌐 [LinkedIn](https://www.linkedin.com/in/abdallah-samy/)

- 💻 [GitHub](https://github.com/abdallhsamy)

---

## 🪄 Licencia

MIT © Abdallah Samy
