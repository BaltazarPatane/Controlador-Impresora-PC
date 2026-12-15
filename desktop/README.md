# Controlador Impresora PC para Windows

**[Descargar Controlador-Impresora-PC-Windows-x64.exe](https://github.com/BaltazarPatane/Controlador-Impresora-PC/releases/download/v1.0.1/Controlador-Impresora-PC-Windows-x64.exe)**

La descarga es pública y no requiere iniciar sesión en GitHub. También podés
entrar a [Releases](https://github.com/BaltazarPatane/Controlador-Impresora-PC/releases/tag/v1.0.1) y elegir el instalador en **Assets**.

## Instalar y conectar

1. Descargá el instalador desde la PC donde vas a usarlo, o copialo con un pendrive.
2. Ejecutalo y abrí **Controlador Impresora PC** desde el escritorio o el menú Inicio.
3. Conectá la Arduino Mega por USB, pulsá **Conectar USB** y seleccioná su puerto COM.
   Cerrá antes cualquier otro programa que esté usando ese puerto.

Es para **Windows de 64 bits**. Incluye la aplicación y todos sus recursos:
funciona sin internet ni Wi-Fi y no necesita Python, Node.js ni Arduino IDE.
Si Windows no reconoce la Mega, instalá el driver USB correspondiente a la placa.

Al volver a abrir la aplicación, seleccioná nuevamente el puerto USB. Mientras
la aplicación sigue abierta se usa la lógica de reconexión del controlador.
El cierre de la ventana pide confirmación durante un trabajo enviado por USB.

## Compilar en Windows

Usá Node.js 24. Desde la raíz del repositorio, con internet durante la
compilación, ejecutá:

```powershell
npm ci
npm run build
npm --prefix desktop install
npm --prefix desktop test
npm --prefix desktop run dist:win
```

El instalador se genera en `dist-desktop/Controlador-Impresora-PC-Windows-x64.exe`.
Para ejecutar la app de desarrollo a partir del mismo `out/`, usá
`npm --prefix desktop start`.
