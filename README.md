# Rastro by PRESIONLAB · instalador para PC

Escáner de red y cámaras: encuentra equipos aunque estén en otro rango. Versión para computadora (Windows y Linux): se abre en su propia ventana y no necesita permisos de administrador.

Necesitas el **código de acceso** que te entrega PRESIONLAB. El asistente lo pide, lo comprueba e instala Rastro.
Si ya está instalado, te ofrece actualizarlo, repararlo o desinstalarlo.

## Windows 10 y 11

Abre **PowerShell** (no hace falta como administrador) y pega:

```powershell
irm https://raw.githubusercontent.com/indigo2121/rastro-instalar/main/windows.ps1 | iex
```

Queda en el menú Inicio y en el escritorio.

## Debian, Ubuntu, Arch y derivados

En una terminal, como tu usuario (sin `sudo`), pega:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/rastro-instalar/main/linux.sh)"
```

Queda en el menú de aplicaciones.

---

Para actualizar: en Rastro → **Ajustes → Actualizaciones** (también avisa sola cuando hay versión nueva), o pega la
misma línea otra vez. Al actualizar, reparar o desinstalar, tus datos se quedan en la computadora.

Uso solo con autorización de PRESIONLAB. © 2026 PRESIONLAB. Todos los derechos reservados.
