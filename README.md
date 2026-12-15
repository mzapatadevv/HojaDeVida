# 💼 Hoja de Vida Web: Miguel Zapata

Mi hoja de vida en formato web interactivo, con formulario de contacto que envía correos mediante una función serverless.

![Pug](https://img.shields.io/badge/Pug-A86454?logo=pug&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-serverless-000000?logo=vercel&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Static%20Web%20Apps-0078D4?logo=microsoftazure&logoColor=white)

## ✨ Características

- Interfaz renderizada desde `src/script.js` sobre una plantilla **Pug**
- Formulario de contacto con validación de campos
- Endpoint `api/send.js` con **Nodemailer**, CORS y control de métodos HTTP
- Pipeline de despliegue con GitHub Actions hacia Azure Static Web Apps

## 🗂️ Estructura

```
src/    Plantilla Pug, script y estilos
dist/   Sitio compilado listo para publicar
api/    Función serverless para el formulario de contacto
```

## 🔐 Configuración

El envío de correos usa variables de entorno en el proveedor de despliegue. No se guardan credenciales en el repositorio.

## 🛠️ Stack

`Pug` · `JavaScript` · `CSS` · `Node.js` · `Nodemailer` · `Vercel` · `GitHub Actions`

---

Hecho por **Miguel Zapata Jiménez** · [@mzapatadevv](https://github.com/mzapatadevv)
