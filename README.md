# Baética Web Playbook

Guía práctica interna de Baética para aprender a crear, publicar y mantener webs sencillas con autonomía.

## Estado actual
El propio Playbook se utiliza como proyecto de aprendizaje real.

- Repositorio: `em942/CREAR-WEB-CON-CHATGPT`
- Rama principal: `main`
- Hosting y despliegue: Vercel Pro
- Proyecto Vercel: `baetica-web-playbook`
- Dominio público: `https://playbook.tresmes.es`
- DNS del dominio: IONOS

## Flujo habitual
1. Se solicita el cambio a ChatGPT.
2. ChatGPT lee la versión actual del repositorio.
3. Modifica los archivos necesarios.
4. Hace el commit en GitHub.
5. Vercel detecta el commit y despliega automáticamente.
6. Se revisa el resultado en la URL pública.

El flujo manual con GitHub y github.dev se mantiene documentado porque ya lo hemos practicado y sirve para comprender y controlar el proceso.

## Estructura
- index.html
- curso.html
- github.html
- vercel.html
- ionos.html
- publicar-web.html
- checklist.html
- seguridad.html
- glosario.html
- branding.html
- assets/styles.css
- assets/main.js
- branding/baetica-brand.css
- branding/ejemplo-proyecto.html
- branding/README.md

## Alcance del curso
Incluye definición, diseño, ChatGPT, HTML/CSS/JS básicos, GitHub, Vercel, dominio/DNS, SEO, Analytics, accesibilidad, legal, rendimiento, monitorización, formularios, archivos, diagnóstico y criterios para saber cuándo escalar.

## Política de copias de seguridad
- Los commits de GitHub sirven como historial de versiones, no como único backup.
- Los deployments de Vercel sirven para rollback mientras estén retenidos, no como única copia de respaldo.
- Mantener una copia independiente del repositorio al menos mensualmente y antes de cambios importantes.
- Documentar también DNS, dominios, variables de entorno, servicios externos y configuraciones necesarias para reconstruir el proyecto.
