# 📚 Biblioteca MariCarmen - Grupo 1

> Documentación oficial del diseño y experiencia de usuario para el proyecto de gestión bibliotecaria

## 📋 Índice de contenidos

- [Introducción](#introducción)
- [Look & Feel](#-look--feel)
  - [Objetivo Visual](#objetivo-visual)
  - [Paleta de Colores](#paleta-de-colores)
  - [Tipografía](#tipografía)
- [Wireframes](#wireframes)
  - [Dashboard Principal](#dashboard-principal)
  - [Importación CSV](#importación-csv)
  - [Búsqueda de Documentos](#búsqueda-de-documentos)
  - [Pantalla de Login](#pantalla-de-login)
  - [Edición de Perfil](#edición-de-perfil)
  - [Error 403](#error-403)
  - [Error 404](#error-404)
- [Iniciar Sesión](#-iniciar-sesión)
- [Importar Usuarios](#-importación-masiva-de-usuarios-csv)
- [Búsqueda Automática de Libros por ISBN](#-búsqueda-automática-de-libros-por-isbn)




## 📝 Introducción

Bienvenidos a la documentación oficial del diseño y experiencia de usuario para el proyecto **Biblioteca MariCarmen - Grupo 1**. Este documento presenta la identidad visual y los wireframes que guiarán el desarrollo de nuestra plataforma de gestión bibliotecaria, asegurando una experiencia coherente, intuitiva y funcional para todos los usuarios.

## 🎨 Look & Feel

### Objetivo Visual

Nuestra biblioteca digital está diseñada para proporcionar una experiencia:

- **Coherente**: Manteniendo elementos consistentes en toda la plataforma
- **Intuitiva**: Facilitando la navegación y uso para usuarios de todos los niveles
- **Agradable**: Con una estética moderna que invite a la exploración
- **Adaptativa**: Ajustada a diferentes niveles de permisos y roles de usuario

El enfoque estético combina un diseño minimalista con toques de color estratégicos, priorizando la funcionalidad y legibilidad para una óptima experiencia de usuario.

### Paleta de Colores

<div align="center">
  <img src="https://github.com/user-attachments/assets/0cce3645-e62a-43c2-acbf-e38a1d59a458" alt="Paleta de colores" style="width: 80%; max-width: 800px;" />
</div>

#### Aplicación de colores

| Color | Código HEX | Uso principal |
|-------|------------|--------------|
| Azul oscuro | `#2C4391` | Cabeceras, títulos principales |
| Azul medio | `#4158A3` | Títulos secundarios y énfasis |
| Azul claro | `#A8AFD8` | Énfasis en los títulos |
| Blanco | `#FAFAFA` | Elementos principales, fondo |
| Negro | `#232323` | Texto |

Esta paleta ha sido cuidadosamente seleccionada para:
- Optimizar la legibilidad con alto contraste
- Establecer jerarquía visual clara
- Diferenciar áreas funcionales
- Mantener accesibilidad visual para usuarios con distintas capacidades

### Tipografía

<div align="center">
  <img src="https://github.com/user-attachments/assets/e8da417f-9874-46ad-943e-48b611b997de" alt="Tipografía Inter" style="width: 60%; max-width: 600px;" />
</div>

#### Fuente principal: "Inter", sans-serif

Elegimos **Inter** por sus características excepcionales:
- Alta legibilidad en pantallas de cualquier tamaño
- Diseño moderno y neutral
- Amplia variedad de pesos para establecer jerarquía
- Excelente soporte de caracteres especiales
- Rendimiento optimizado para web

#### Usos específicos:

| Estilo | Tamaño | Peso | Uso |
|--------|--------|------|-----|
| Título principal | 32px | 700 (Bold) | Encabezado de página |
| Subtítulos | 28px | 600 (Semibold) | Encabezados principales |
| Secciones | 24px | 600 (Semibold) | Secciones dentro de la página |
| Cuerpo de texto | 16px | 400 (Regular) | Contenido general |

## 📐 Wireframes

### Página principal del dashboard

<div align="center">
  <img width="90%" alt="Dashboard Principal" src="https://github.com/user-attachments/assets/d52619f3-d391-4199-8cd8-0a15035a0570" />
</div>

### Dashboard con permisos para importar CSV

<div align="center">
  <img width="90%" alt="Importación CSV" src="https://github.com/user-attachments/assets/a5e0e75c-8305-4cf9-8d21-e15ce255c1e2" />
</div>

### Dashboard búsqueda de documentos

<div align="center">
  <img width="90%" alt="Búsqueda de Documentos" src="https://github.com/user-attachments/assets/9b704719-daf3-4893-b827-faf139f86816" />
</div>

### Dashboard Login

<div align="center">
  <img width="90%" alt="Pantalla de Login" src="https://github.com/user-attachments/assets/c6d28bf0-916b-49de-b294-d1392b42edaa" />
</div>

### Dashboard Editar Perfil

<div align="center">
  <img width="90%" alt="Edición de Perfil" src="https://github.com/user-attachments/assets/15571615-32cc-489a-9547-67637295c1cc" />
</div>

### Error 403
<div align="center">
  <img width="90%" alt="Error 403" src="https://github.com/user-attachments/assets/bbe3c543-28df-4e06-9973-1b1ea18c229d" />
</div>

### Error 404
<div align="center">
  <img width="90%" alt="Error 404" src="https://github.com/user-attachments/assets/1caefe47-d4a2-4457-a105-78115a320b02" />
</div>

# 🔐 **Iniciar Sesión**

Esta aplicación permite iniciar sesión con tres roles distintos: **Usuario**, **Bibliotecario** y **Administrador**. Cada rol tiene diferentes permisos dentro del sistema:

- **Usuario:** Puede consultar el catálogo y editar su perfil.  
- **Bibliotecario:** Puede añadir ejemplares para su centro.  
- **Administrador:** Tiene permisos para editar cualquier información del sistema.


# 📝 **Importación Masiva de Usuarios (CSV)**

Para realizar la importación masiva de usuarios, es necesario contar con un archivo CSV con las siguientes cabeceras:

| **Campo**   | **Descripción**                |
|-------------|--------------------------------|
| `nom`       | Nombre del usuario.            |
| `cognom1`   | Primer apellido del usuario.   |
| `cognom2`   | Segundo apellido del usuario.  |
| `email`     | Correo electrónico del usuario.|
| `telefon`   | Teléfono de contacto del usuario.|
| `centre`    | Centro al que pertenece el usuario.|
| `grup`     | Grupo al que pertenece el usuario. |

## **Requisitos Importantes:**
- **Campos Completos:** Todos los campos deben estar completos. Si alguna columna está vacía, el usuario no será importado.
- **Validación de Datos:** Si se detecta algún error en una fila (como un formato incorrecto en el email o un número de teléfono mal ingresado), esa fila no se importará.

Asegúrate de que todos los usuarios en el archivo cumplan con estos requisitos para evitar errores durante la importación.


# 📚 Búsqueda Automática de Libros por ISBN

## Introducción

En el panel de administración de la Biblioteca, se ha implementado una nueva funcionalidad que permite **buscar automáticamente información editorial** de un libro a partir de su ISBN.  
Esta herramienta tiene como objetivo **agilizar el proceso de catalogación** y **reducir errores** al rellenar datos manualmente.


## Funcionalidad

Cuando un bibliotecario introduce un ISBN en el sistema, este:

1. **Consulta primero la API de Open Library**.
2. Si la búsqueda falla o el libro no existe en Open Library, **usa Google Books como fuente secundaria (fallback)**.
3. Si alguna de las APIs devuelve datos, el sistema:
   - Completa automáticamente:
     - Título
     - Autor(es)
     - Editorial
     - Número de páginas
     - Año de publicación
     - Descripción (si existe)
     - URLs (si existe)
4. Si ninguna API encuentra el ISBN, se notifica al usuario para la carga manual de datos.
