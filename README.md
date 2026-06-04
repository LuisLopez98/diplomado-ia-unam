# 🎓 Diplomado en Inteligencia Artificial y Ciencia de Datos | FI UNAM

Página web estática (Landing Page) desarrollada para la Facultad de Ingeniería de la Universidad Nacional Autónoma de México (UNAM). Su propósito es brindar información detallada y gestionar el pre-registro de los aspirantes al diplomado.

## 🚀 Características Principales

* **Diseño Responsivo:** Interfaz adaptable a dispositivos móviles, tablets y escritorio.
* **Componentes Modulares:** Estructura de archivos escalable separando HTML, CSS y fragmentos de código (componentes).
* **Formulario Integrado:** Gestión de pre-registros automatizada y conectada vía [FormSubmit](https://formsubmit.co/) sin necesidad de backend.
* **Recursos Descargables:** Acceso directo al temario oficial (PDF) y material promocional.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica.
* **CSS3 & Bulma Framework:** Estilos personalizados y sistema de grillas moderno.
* **Vanilla JavaScript:** Interactividad para modales, acordeón de temarios y carga dinámica del formulario.
* **FontAwesome:** Iconografía vectorial.

## 📂 Estructura del Proyecto

El proyecto sigue una arquitectura limpia para facilitar su mantenimiento:

```text
diplomado-ia-unam/
│
├── index.html                 # Página principal
├── README.md                  # Documentación del proyecto
│
└── assets/                    # Recursos estáticos
    ├── css/
    │   └── style.css          # Hoja de estilos principal
    │
    ├── components/
    │   └── modal-registro.html # Formulario cargado dinámicamente
    │
    ├── img/                   # Fotografías de instructores y promocionales
    │   └── ...
    │
    └── docs/                  # Documentos descargables
        └── Temario_Diplomado_AI.pdf
