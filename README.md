# subscriptions

## Project setup
```
npm ci
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

The app uses Vite with Vue 3 and Dart Sass. It requires Node.js 20.19+ or
22.12+. `npm` and `package-lock.json` are the supported install path.

Firebase web configuration in `src/firebaseDb.js` identifies the Firebase
project; it is not an administrative credential. Firestore access is enforced
by rules deployed in Firebase, which are not contained in this repository.
Verify those rules before using this demo for private subscription data.
