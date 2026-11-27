# 🚀 Terminal Setup

### Tu terminal de Windows lista en un minuto · PowerShell · Oh My Posh

[![Terminal Setup](https://angeltarcaya.vercel.app/assets/img/projects/terminal-setup.jpg)](https://github.com/angeltarcayadev/Terminal-Setup)

[![Stars](https://img.shields.io/github/stars/angeltarcayadev/Terminal-Setup?label=estrellas&style=flat-square)](https://github.com/angeltarcayadev/Terminal-Setup)
[![Licencia](https://img.shields.io/github/license/angeltarcayadev/Terminal-Setup?label=licencia&style=flat-square)](https://github.com/angeltarcayadev/Terminal-Setup/blob/main/LICENSE)
![PowerShell](https://img.shields.io/badge/PowerShell-5%2B-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white)

Script de PowerShell que transforma la consola de Windows en una terminal moderna, rápida y con estilo: instala y configura **Oh My Posh**, **Terminal-Icons** y la fuente **FiraCode Nerd Font Mono** con un solo comando.

> ⚡ Un solo comando, sin permisos de administrador: todo se instala en tu usuario.

> 🎨 ¿Usás VS Code? La extensión **[Terminal Setup Style](https://github.com/angeltarcayadev/terminal-setup-style)** aplica estos estilos (27 temas) a la terminal integrada.

## Instalalo

[![Instalación](https://img.shields.io/badge/Instalaci%C3%B3n-un_comando-5391FE?style=for-the-badge&logo=powershell&logoColor=white&labelColor=101010)](#-instalación-rápida)
[![Extensión VS Code](https://img.shields.io/badge/Extensi%C3%B3n-VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=101010)](https://github.com/angeltarcayadev/terminal-setup-style)

## 📸 Vistazo a la Terminal

**Banner de bienvenida y estructura de línea de comandos:**
<img width="1851" height="655" alt="Terminal principal" src="https://github.com/user-attachments/assets/758f9b1d-58a1-45d0-83cf-fa9b6c78c5b1" />

**Módulos en acción (Rutas, Git y lenguajes):**
<img width="1851" height="584" alt="Terminal en proyecto" src="https://github.com/user-attachments/assets/f9b9adee-50f7-45a1-89f4-295af79246b7" />

---

## 🚀 Próximas Actualizaciones y Feedback

Este proyecto se mantendrá en **desarrollo activo**. Más adelante vendrán nuevas cosas, como esquemas de colores alternativos, soporte para más módulos de programación y optimizaciones de rendimiento.

¿Tienes alguna sugerencia genial o te gustaría ver alguna función nueva? 
* 💡 Abre un [Issue](https://github.com/angeltarcayadev/Terminal-Setup/issues) para dejar tus ideas.
* 🛠️ ¡Todo feedback, idea o *Pull Request* de la comunidad es súper bienvenido!


---

## ✨ Características

- 🎨 **Arte ASCII Dinámico:** Un banner impactante cada vez que abres tu consola.
- ⚡ **Instalación One-Liner:** Se instala con un solo comando, configurando permisos y dependencias.
- 📥 **Descarga Automática de Fuentes**: Instala *FiraCode Nerd Font Mono* en tu usuario, sin pedir permisos de administrador.
- ☁️ **Temas siempre al día**: Los temas se descargan desde este repositorio al instalar, así siempre tenés la última versión.
- 🧠 **Módulos Inteligentes:** Los indicadores de Git, Node.js y Python solo aparecen cuando estás dentro de un proyecto que los necesita.
- 🎛️ **Altamente Personalizable:** Cambia temas y arte ASCII con facilidad.
  *(Tip: Puedes generar tu propio arte ASCII gigante en [TAAG Generator](https://patorjk.com/software/taag/#p=display&f=ANSI%20Shadow))*

---

## ⚡ Instalación Rápida

Abre **PowerShell** (no hace falta abrirlo como administrador: todo se instala en tu usuario), copia este comando, pégalo y presiona **Enter**. ¡Eso es todo!

> 🔒 El comando descarga y ejecuta [`install.ps1`](install.ps1). Como con cualquier script de internet, podés leerlo antes de correrlo.

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force; irm "https://raw.githubusercontent.com/angeltarcayadev/Terminal-Setup/main/install.ps1" | iex
```

---

## 🛠️ Cómo Personalizarlo para ti

Si quieres clonar este estilo pero usar tu propio nombre y colores:

1. Clona o descarga este repositorio.
2. Abre `install.ps1` en tu editor de código favorito.
3. Modifica la **ZONA DE CONFIGURACIÓN** en las primeras líneas:

```powershell
$MiNombre = "Tu Nombre"
$temaElegido = "dracula"
$ColorArteAscii = "Magenta"
```

4. Ejecuta el script localmente:

```powershell
.\install.ps1
```

---

## 🔤 Fuentes Nerd Fonts (Automático)

Para que los iconos de carpetas y herramientas se rendericen correctamente, es obligatorio usar una fuente parcheada.

¡Buenas noticias! El script instalador ahora **descarga e instala automáticamente** la fuente necesaria (*FiraCode Nerd Font Mono*) en tu perfil, sin requerir permisos de administrador.

*Nota: Solo si experimentas algún fallo en la descarga automática, puedes instalarlas manualmente desde la página de [Nerd Fonts](https://www.nerdfonts.com/).*

### ¿Qué pasa si no veo los iconos? (Configuración manual en VS Code)
Si instalaste las fuentes pero VS Code aún no muestra los iconos correctamente, sigue estos pasos:
1. Abre VS Code y ve a **Configuración** (`Ctrl + ,` o `Cmd + ,`).
2. Escribe **terminal font** en el buscador.
3. En la opción **Terminal > Integrated: Font Family**, escribe exactamente:
```json
'FiraCode Nerd Font Mono'
```

### Configuración en Windows Terminal
Si usas la aplicación *Windows Terminal* de Microsoft Store:
1. Abre *Windows Terminal* y ve a **Configuración** (`Ctrl + ,`).
2. Selecciona **Predeterminados** (o el perfil de PowerShell).
3. Ve a la pestaña **Apariencia**.
4. En **Fuente** (*Font Face*), selecciona:
> FiraCode Nerd Font Mono

5. Haz clic en **Guardar**.

---

## Autor

**Angel Eduardo Tarcaya** · Desarrollador web · Datos e IA · Jujuy, Argentina

[![Portafolio](https://img.shields.io/badge/Portafolio-angeltarcaya.vercel.app-E02D2D?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=101010)](https://angeltarcaya.vercel.app/proyectos/terminal-setup/)
[![GitHub](https://img.shields.io/badge/GitHub-angeltarcayadev-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=101010)](https://github.com/angeltarcayadev)
[![Email](https://img.shields.io/badge/Email-angeltarcaya.dev@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=101010)](mailto:angeltarcaya.dev@gmail.com)

Licencia [MIT](LICENSE).
