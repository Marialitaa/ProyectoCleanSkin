# CleanSkin Firebase + Flutter

Proyecto para venta de productos faciales CleanSkin: Agua Miscelar, Exfoliante Facial e Hidratante Facial.

## Incluye
- Firebase Authentication: login, registro y recuperación de contraseña.
- Firestore: colección `products`, `sales` y `mail`.
- Cloud Functions HTTP para Postman:
  - `seedProducts`: carga inicial de los 3 productos.
  - `productsApi`: CRUD de productos.
  - `purchaseApi`: compra, valida stock, rebaja inventario, registra venta y crea correo.
- Flutter app móvil con diseño basado en widgets reutilizables.
- Buscador, filtro por categorías, detalle de producto, carrito, quitar productos y comprar.

## Firebase
1. Firebase Console.
2. Activar Authentication > Email/Password.
3. Crear Firestore Database.
4. CLI:
```bash
npm install -g firebase-tools
firebase login
firebase init functions firestore
```
5. Firebase.
6. Instalar dependencias:
```bash
cd functions
npm install
cd ..
firebase deploy --only functions,firestore:rules
```
7. **Trigger Email from Firestore** configurar `mail`.

## Postman
Base URL ejemplo: `https://REGION-PROJECT_ID.cloudfunctions.net`

### Cargar productos
POST `/seedProducts`

### Listar productos
GET `/productsApi`

### Crear producto
POST `/productsApi`
```json
{"name":"Serum CleanSkin","category":"Hidratantes","price":12990,"stock":10,"description":"Serum facial","imageUrl":""}
```

### Editar producto
PUT `/productsApi?id=ID_PRODUCTO`
```json
{"name":"Agua Miscelar CleanSkin","category":"Aguas","price":6990,"stock":30,"description":"Limpia el rostro","imageUrl":""}
```

### Eliminar producto
DELETE `/productsApi?id=ID_PRODUCTO`

### Comprar
POST `/purchaseApi`
```json
{"uid":"UID_CLIENTE","email":"cliente@mail.com","items":[{"productId":"agua-miscelar","quantity":2}]}
```

## Flutter
```bash
cd flutter_app
flutter pub get
dart pub global activate flutterfire_cli
flutterfire configure
flutter run
```

`lib/services/purchase_service.dart` `purchaseUrl` `purchaseApi`.

## GitHub
```bash
git init
git add .
git commit -m "Proyecto CleanSkin Firebase Flutter"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/cleanskin-app.git
git push -u origin main
```

