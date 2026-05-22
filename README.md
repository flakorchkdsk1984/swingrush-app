# SWINGRUSH — Ionic/Capacitor App

Wrapper nativo para iOS y Android del juego HTML5 SWINGRUSH: Chains of the Wasteland.

## Requisitos previos

- Node.js 18+
- npm 9+
- Android Studio (para Android)
- Xcode 14+ (para iOS, solo en Mac)

## Instalación

```bash
npm install
```

## Build Android

```bash
# Primera vez: agregar plataforma
npm run cap:add:android

# Sincronizar código web → nativo
npm run cap:sync

# Abrir en Android Studio
npm run cap:open:android
# Desde Android Studio: Run → Run app
```

## Build iOS (solo Mac)

```bash
npm run cap:add:ios
npm run cap:sync
npm run cap:open:ios
# Desde Xcode: Product → Run
```

## Workflow de desarrollo

Cada vez que actualices `www/index.html`:

```bash
npm run cap:sync
# Luego rebuildeá desde Android Studio / Xcode
```

## Publicar actualización del juego

```bash
# Copiar nueva versión del juego
cp ../swingrush/index.html www/index.html

# Sincronizar con plataformas nativas
npm run cap:sync
```

## App ID

`com.swingrush.game` — cambiá en `capacitor.config.json` si necesitás otro bundle ID.
