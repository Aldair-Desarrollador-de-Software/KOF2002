# 🥊 KOF2002 (NeoGeoKOF) para Android

Proyecto Android desarrollado en **Android Studio** para jugar **The King of Fighters 2002** en el celular, con controles táctiles en pantalla y un núcleo nativo (NDK) para ARM.

> ⚠️ **Aviso:** este repositorio **no incluye la ROM**. Debes usar tu propio archivo `kf2k2mp2.zip`, sin descomprimir.

---

## 📱 Capturas de pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc9e2cc9-bf8d-4f75-9ab6-279511abc627" width="260" alt="Captura 1">
  <img src="https://github.com/user-attachments/assets/1634e39f-2fa6-4d2c-b7c8-66240d2ba4b6" width="260" alt="Captura 2">
  <img src="https://github.com/user-attachments/assets/49a87cfb-2dcd-4146-bf8e-121c589e55c8" width="260" alt="Captura 3">
</p>

---

## 📥 Descargas

GitHub no permite subir archivos grandes, así que el proyecto se subió a Google Drive:

| Archivo | Enlace |
|---|---|
| 📦 APK (para instalar directamente) | [Descargar APK](https://drive.google.com/file/d/16-3peE6F0Oaaa4M45SEUzHzuDxnFbFpo/view?usp=sharing) |
| 🧩 Proyecto completo (Android Studio) | [Descargar proyecto](https://drive.google.com/file/d/1BscNB8aUNkhy52WWXlUgV3FEqmRYcVQ2/view?usp=sharing) |

---

## 📋 Requisitos

- **Android Studio Flamingo (2022.2.1)**, que incluye JDK 17
- **Android SDK Platform 33** (Android 13)
- **NDK (Side by side) 25.1.8937393** y **CMake 3.22.1**
- Un **teléfono Android real con CPU ARM** (Android 5.0 o superior)
- ❌ **No funciona en emuladores x86**
- Tu propio archivo de ROM **`kf2k2mp2.zip`**, sin descomprimir

---

## 🛠️ Pasos para compilar

1. **Descarga el proyecto.** Clónalo con `git clone` o descarga el ZIP desde el enlace de Drive y descomprímelo.
2. **Ábrelo en Android Studio.** Usa **File → Open** y selecciona la carpeta `NeoGeoKOF`.
3. **Instala los componentes del SDK.** Abre **Tools → SDK Manager**:
   - En **SDK Platforms**, marca **Android 13.0 (API 33)**.
   - En **SDK Tools**, marca **Show Package Details** y luego **NDK (Side by side) 25.1.8937393**, **CMake 3.22.1** y **Android SDK Build-Tools**.
   - Pulsa **Apply**, acepta las licencias y espera la descarga.
4. **Sincroniza Gradle.** Usa **File → Sync Project with Gradle Files** y espera a que termine sin errores en la pestaña **Build**.
5. **Agrega la ROM.** Copia `kf2k2mp2.zip` a:
   ```
   app/src/main/assets/roms/
   ```
   Si no la incluyes en el proyecto, también puedes cargarla desde la app con el botón **CARGAR ROM (.zip)**.
6. **Prepara el teléfono.**
   - Activa las **Opciones de desarrollador** (toca 7 veces el número de compilación en Ajustes).
   - Activa la **Depuración USB** y conéctalo por USB.
   - Acepta el aviso de depuración en el teléfono.
7. **Ejecuta.** Elige tu teléfono en la barra superior y pulsa **Run ▶**.

### Generar un APK

Usa **Build → Build Bundle(s) / APK(s) → Build APK(s)**. El archivo queda en:

```
app/build/outputs/apk/debug/app-debug.apk
```

---

## 🎮 Cómo jugar

1. Pulsa **COIN** y luego **START**.
2. El botón **≡** de arriba a la derecha abre el menú, donde puedes:
   - Guardar o cargar estado
   - Ocultar los botones
   - Cambiar el sonido

---

## 🧩 Problemas comunes

| Problema | Solución |
|---|---|
| `NDK not configured` | Instala el NDK 25.1.8937393 desde el SDK Manager y sincroniza. |
| `SDK location not found` | Crea `local.properties` en la raíz con `sdk.dir=C:\Users\TU_USUARIO\AppData\Local\Android\Sdk`. |
| La app se cierra en el emulador | El núcleo solo existe para ARM. Usa un teléfono real. |
| Aparece "La app se cerró la vez anterior" | Es un reporte de fallo interno de la app. Revisa el texto o abre un *issue* con una captura. |

---

## 📤 Consejos para subir el proyecto a GitHub

- Agrega un `.gitignore` con al menos `local.properties`, `build/`, `.gradle/` y `.idea/`.
- GitHub rechaza archivos de más de **100 MB** y avisa con más de **50 MB**.
- En este proyecto, `kf2k2mp2.zip` pesa unos 83 MB y el núcleo `arm64-v8a` unos 63 MB. Usa **Git LFS** para esos archivos.

---

## 🧰 Tecnologías

- Android Studio, Gradle
- Android SDK 33, NDK 25.1.8937393, CMake 3.22.1
- Lenguaje de la app: Java / Kotlin (TODO: indicar cuál)
- Núcleo del emulador: (TODO: indicar cuál usas)

---

## 👤 Autor

**Aldair** – Desarrollador de Software
GitHub: [@Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software)

---

## ⚖️ Aviso legal y licencia

*The King of Fighters* es una marca registrada de sus respectivos propietarios. Este proyecto es independiente, sin fines comerciales y **no distribuye ROMs ni material con derechos de autor**. Usa únicamente copias legítimas que poseas.

Licencia: (TODO: agregar, según la licencia del núcleo de emulación que uses)
