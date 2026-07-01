# Log de Deployment

## Creación del Repositorio

**Fecha:** 1 de julio de 2025
**Nombre del repositorio:** galeria-fotos
**URL del repositorio:** https://github.com/lucasandres3793/galeria-fotos

### Decisiones tomadas:
- Elegí este nombre porque describe claramente el contenido del proyecto
- Es un proyecto visual completo con HTML, CSS Grid y Flexbox

---

## Subida a GitHub

**Fecha:** 1 de julio de 2025

### Comandos ejecutados:
1. git init
2. git add .
3. git commit -m "feat: agrega galería de perros con CSS Grid y Flexbox"
4. git remote add origin https://github.com/lucasandres3793/galeria-fotos.git
5. git push -u origin main

### Problemas encontrados:
- Autenticación con personal access token en lugar de contraseña

### Estado actual:
- ¿Los archivos están en GitHub? Sí
- Archivos subidos: index.html, css/styles.css, README.md

---

## Activación de GitHub Pages

**Fecha:** 1 de julio de 2025
**URL del sitio publicado:** https://lucasandres3793.github.io/galeria-fotos/

### Configuración:
- Branch: main
- Carpeta: / (root)

### Primera visita:
- ¿Funcionó a la primera? Sí
- Tiempo en aparecer: ~2 minutos
- ¿Qué vi? La galería completa con imágenes y estilos correctos

---

## Verificación

- [x] Página carga correctamente
- [x] CSS funciona
- [x] No hay errores en consola
- [x] Imágenes cargan

---

## Reflexión Final

### ¿Qué aprendí?
1. La diferencia entre desarrollo local y producción
2. Cómo configurar GitHub Pages desde Settings
3. Que GitHub tarda unos minutos en procesar el deployment
4. Cómo verificar errores con DevTools en producción
5. Que las rutas relativas son clave para que CSS e imágenes funcionen online

### ¿Qué fue lo más difícil?
Entender que el sitio no aparece instantáneamente y esperar el proceso de build.

### ¿Qué sentí al ver mi sitio online?
Ver el proyecto publicado con una URL real fue el momento en que todo el trabajo cobró sentido.

### Diferencias clave entre local y producción:
1. Local solo lo ves vos; en producción cualquiera puede acceder
2. En producción las rutas deben ser relativas, no absolutas
3. Los cambios en producción requieren commit + push + esperar el build