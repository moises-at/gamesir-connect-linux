# 🎮 GameSir Connect en Linux con GNOME Boxes

Guía paso a paso para usar **GameSir Connect** (la app oficial para configurar, calibrar y actualizar controles GameSir) en Linux, mediante una máquina virtual de Windows en **GNOME Boxes**.

> ⚠️ Proyecto de la comunidad. No está afiliado ni respaldado por GameSir, Microsoft ni GNOME.

---

## 👋 ¿Para quién es esta guía?

- Si eres **nuevo en Linux** y compraste un control GameSir, y no sabes cómo configurarlo porque la app solo existe para Windows.
- Si estás buscando **cómo usar GameSir Connect desde tu distro Linux** (remapear botones, ajustar sticks y gatillos, cambiar la iluminación, etc.).
- Si ya tienes experiencia con máquinas virtuales y solo quieres una forma **ligera y rápida** de usar esta app sin hacer dual boot.

## ❓ ¿Por qué hace falta una máquina virtual?

GameSir Connect **no tiene soporte nativo en Linux**. La solución más práctica es ejecutarla dentro de una máquina virtual (VM) con Windows y pasarle el control por USB.

Para esto hay varias opciones:

| Opción | Ventajas | Desventajas |
|---|---|---|
| **GNOME Boxes** (esta guía) | Ligera, interfaz muy simple, ideal si solo quieres usar *una* app | Menos opciones avanzadas que otras herramientas |
| [WinBoat](https://github.com/TibixDev/winboat) | Integra las apps de Windows como ventanas en tu escritorio Linux | Más pesada de instalar y mantener (usa contenedores + VM) |
| virt-manager / VirtualBox | Muy configurables | Más complejas para este caso de uso |

👉 **Mi opinión:** si lo único que quieres es abrir GameSir Connect de vez en cuando para configurar tu control, **GNOME Boxes es más simple y liviana**. WinBoat también funciona, pero es más pesada para una sola aplicación.

## 🐧 ¿En qué distros funciona?

Este método funciona en **cualquier distro donde puedas instalar GNOME Boxes** (usa QEMU/KVM y libvirt por debajo). Probado en:

- ✅ **Ubuntu 24.04 LTS** (Noble) con GNOME Boxes 46.0

Debería funcionar igual en Debian, Fedora, Arch, openSUSE y derivadas (Linux Mint, Pop!_OS, Manjaro, etc.), aunque no las he probado todas. Si lo pruebas en otra, ¡abre un *issue* o *pull request* para añadirla a la lista!

## 📋 Requisitos

- Un PC con **virtualización activada en la BIOS/UEFI** (Intel VT-x o AMD-V / SVM).
- Mínimo recomendado para la VM: **2–4 GB de RAM** y **30–40 GB de disco** libres.
- Una **ISO de Windows** (ver [más abajo](#-paso-1-conseguir-una-iso-de-windows)).
- Tu **control GameSir** y su **cable USB**.

Para comprobar si tu CPU soporta virtualización:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
```

Si devuelve un número mayor que `0`, tu CPU la soporta (aún así, revisa que esté activada en la BIOS).

---

## 🛠️ Guía

### 🪟 Paso 1: Conseguir una ISO de Windows

Necesitas una imagen ISO de Windows para instalar dentro de la VM. Como solo vas a usar una app, **conviene una versión ligera**.

- **Opción recomendada (oficial):** descarga la ISO de Windows 10 u 11 directamente desde la [página de Microsoft](https://www.microsoft.com/es-es/software-download). Es lo más seguro y legal.
- **Opción ligera (no oficial):** existen ISOs modificadas y aligeradas de la comunidad. En mi caso personal usé **Windows X-Lite Optimus**, que funciona bien para esto. Ten en cuenta que son **modificaciones de terceros**: no puedo garantizar su seguridad ni su licencia. Úsalas bajo tu propio criterio y riesgo.

> 💡 Nota: Windows 11 oficial exige TPM y Secure Boot, lo que puede complicar la instalación en una VM. Si tienes problemas, Windows 10 o una ISO aligerada suelen ser más fáciles.

<!-- 📷 Espacio para imagen: captura de la ISO descargada -->
<!-- ![ISO de Windows descargada](imagenes/01-iso-windows.png) -->

---

### 📦 Paso 2: Instalar GNOME Boxes

Elige el comando según tu distro:

**Ubuntu / Debian / Linux Mint / Pop!_OS**
```bash
sudo apt update
sudo apt install gnome-boxes
```

**Fedora**
```bash
sudo dnf install gnome-boxes
```

**Arch Linux / Manjaro**
```bash
sudo pacman -S gnome-boxes
```

**openSUSE**
```bash
sudo zypper install gnome-boxes
```

**Flatpak (cualquier distro, desde Flathub)**
```bash
flatpak install flathub org.gnome.Boxes
```

> ℹ️ En mi caso uso la versión de `apt` en Ubuntu 24.04 (`gnome-boxes 46.0-1build1`, repositorio `universe`). Puedes verificar qué versión tienes con:
> ```bash
> apt policy gnome-boxes
> flatpak list | grep -i boxes
> ```
> Si usas la versión Flatpak y tienes problemas con el USB, prueba con la versión nativa de tu distro.

<!-- 📷 Espacio para imagen: GNOME Boxes recién instalado -->
<!-- ![GNOME Boxes abierto](imagenes/02-gnome-boxes.png) -->

---

### 💻 Paso 3: Crear la máquina virtual de Windows

1. Abre **GNOME Boxes**.
2. Pulsa el botón **`+`** y elige **Crear una máquina virtual**.
3. Selecciona la **ISO de Windows** que descargaste.
4. Ajusta los recursos (RAM y disco). Con 2–4 GB de RAM y 30–40 GB de disco basta.
5. Completa la instalación de Windows como en cualquier PC.

<!-- 📷 Espacio para imagen: asistente de creación de la VM -->
<!-- ![Creando la VM](imagenes/03-crear-vm.png) -->

---

### ⬇️ Paso 4: Descargar e instalar GameSir Connect (dentro de la VM)

Con Windows ya instalado y funcionando:

1. **Dentro de la VM**, abre el navegador y entra a la página oficial de descargas:
   👉 https://gamesir.com/es/support/downloads
2. Descarga el instalador `.exe` de **GameSir Connect** para Windows.
3. Ejecútalo e instálalo como cualquier programa.

> 💡 No hace falta descargar el `.exe` en Linux y copiarlo a la VM: **descargarlo directamente desde dentro de la VM** es lo más simple (así lo hice yo).

<!-- 📷 Espacio para imagen: página de descargas de GameSir -->
<!-- ![Página de descargas](imagenes/04-descarga-gamesir.png) -->

---

### 🎮 Paso 5: Poner el control en modo XInput

GameSir Connect necesita que el control esté en **modo XInput** para reconocerlo.

La forma de cambiar de modo **depende del modelo de tu control** (normalmente es una combinación de botones al encenderlo). Consulta el manual de tu modelo aquí:
👉 https://gamesir.com/es/support/manuals

> ⚠️ **Hazlo antes de conectarlo a la VM.** Al cambiar de modo, el control se reconecta como un dispositivo USB distinto, y puede que tengas que volver a seleccionarlo en el Paso 6.

---

### 🔌 Paso 6: Conectar el control y activar el USB passthrough

1. Conecta el control a tu PC **con el cable USB**.
2. Con la VM de Windows abierta en GNOME Boxes, abre el menú de la VM (el ícono **⋮** o la opción de **Preferencias** de la máquina).
3. Entra a **Dispositivos y recursos compartidos** (*Devices & Shares*).
4. En la lista de **Dispositivos USB**, **activa el interruptor de tu control**.

> El nombre exacto del menú puede variar un poco según la versión de GNOME Boxes.

Cuando el control está asignado a la VM, **Linux deja de verlo** mientras tanto (es normal: el dispositivo "pertenece" a la VM). Dentro de Windows debería aparecer como un dispositivo nuevo.

<!-- 📷 Espacio para imagen: menú de dispositivos USB en Boxes -->
<!-- ![USB passthrough](imagenes/05-usb-passthrough.png) -->

---

### ✅ Paso 7: Abrir GameSir Connect y configurar tu control

Abre **GameSir Connect** dentro de Windows. Si todo salió bien, la app detectará tu control y podrás configurarlo, calibrarlo y personalizarlo.

<!-- 📷 Espacio para imagen: GameSir Connect detectando el control -->
<!-- ![GameSir Connect funcionando](imagenes/06-gamesir-connect.png) -->

---

## 🧯 Solución de problemas

**La app no detecta mi control**
- Verifica que el control esté en **modo XInput** (Paso 5).
- Desactiva y vuelve a activar el control en la lista de dispositivos USB de Boxes.
- Prueba otro cable USB o otro puerto (algunos cables solo cargan, no transmiten datos).

**No aparece mi control en la lista de USB de Boxes**
- Comprueba que Linux lo ve con `lsusb`.
- Si usas Flatpak, prueba con la versión nativa de tu distro.

**La VM va lenta o no inicia**
- Revisa que la virtualización esté activada en la BIOS.
- Asegúrate de que tu usuario tiene acceso a KVM: `ls -l /dev/kvm`.

**Antes de actualizar el firmware del control**
- Haz la actualización con el cable **bien conectado y sin moverlo**. Si la conexión se corta a mitad de una actualización, podrías dejar el control inutilizable. Hazlo bajo tu propio riesgo.

---

## 🤝 Contribuir

¿Lo probaste en otra distro o con otro modelo de control? ¿Encontraste algún error en la guía? Los *issues* y *pull requests* son bienvenidos.

## 📄 Licencia

Esta guía se distribuye bajo licencia [MIT](LICENSE) (puedes cambiarla por la que prefieras).

---

*Hecho por la comunidad, para la comunidad Linux. Si te sirvió, ¡deja una ⭐ en el repo!*
