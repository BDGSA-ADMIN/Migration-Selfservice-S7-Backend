# Análisis Completo del Flujo de Login - S7MobileApp

## Índice
1. [🎯 FLUJO SIMPLIFICADO: Login con Usuario y Contraseña](#-flujo-simplificado-login-con-usuario-y-contraseña)
2. [Descripción General](#descripción-general)
3. [Tipos de Tokens](#tipos-de-tokens)
4. [Endpoints Consumidos](#endpoints-consumidos)
5. [Flujo de Login Normal](#flujo-de-login-normal)
6. [Flujo de Login Biométrico](#flujo-de-login-biométrico)
7. [Gestión de Dispositivos](#gestión-de-dispositivos)
8. [Manejo de Estado](#manejo-de-estado)
9. [Manejo de Errores](#manejo-de-errores)
10. [Almacenamiento Local](#almacenamiento-local)

---

## 🎯 FLUJO SIMPLIFICADO: Login con Usuario y Contraseña

Esta sección describe **únicamente** el flujo de autenticación tradicional con usuario y contraseña, sin incluir biometría ni otros métodos.

---

### Resumen Ejecutivo

El login con usuario y contraseña es un proceso de **2 pasos**:
1. **Obtener la URL base** de la instancia
2. **Autenticar** al usuario con sus credenciales

Al finalizar, se recibe un **token JWT** que se usa para todas las peticiones subsecuentes.

---

### Datos de Entrada (Formulario)

El usuario debe proporcionar **3 campos**:

| Campo | Tipo | Ejemplo | Descripción |
|-------|------|---------|-------------|
| `instance` | String | "BDG-QA" | Código de la instancia/ambiente |
| `user` | String | "usuario@example.com" | Usuario o email |
| `password` | String | "Bdgsa.2024" | Contraseña del usuario |

**Archivo**: `LoginScreen.js:115-134`

---

### Paso 1: Obtener Base Address (URL de la Instancia)

#### Endpoint
```
POST /instance/general/baseaddress
```

#### Request Headers
```http
Content-Type: application/json; charset=UTF-8
Authorization: {SHA256_HASH}
```

**Nota**: El header `Authorization` se calcula como:
```javascript
SHA256(SECRET_KEY_VALUE + instance).toString()
```

#### Request Body
```json
{
  "instance": "BDG-QA"
}
```

#### Response Exitoso (200)
```json
{
  "data": {
    "baseAddress": "https://api.sigma7.example.com"
  },
  "error": null
}
```

#### ¿Qué hace la aplicación con la respuesta?
1. Extrae `baseAddress` del response
2. Lo guarda en **Redux** → `state.auth.baseAddress`
3. Lo guarda en **AsyncStorage** → `'baseAddress'` (para uso posterior)

**Código**: `useLogin.js:108-120`

```javascript
const baseAddressResult = await getBaseAddressQueryRTK({ instance }).unwrap();
const baseAddress = baseAddressResult.data.baseAddress;
dispatch(setBaseAddress(baseAddress));
await AsyncStorage.setItem('baseAddress', baseAddress);
```

---

### Paso 2: Autenticar Usuario

#### Endpoint
```
POST {baseAddress}/api/SecurityExternalApp/Login
```

**Nota**: El `{baseAddress}` es la URL obtenida en el Paso 1.

#### Request Headers
```http
Content-Type: application/json; charset=UTF-8
Accept: application/json
Accept-Language: es-GT
```

**Nota**: El idioma (`es-GT` o `en-US`) depende de la configuración del usuario.

#### Request Body
```json
{
  "baseAddress": "https://api.sigma7.example.com",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "Bdgsa.2024"
}
```

**Código**: `useLogin.js:126-133`

```javascript
const payload = {
  baseAddress: baseAddress,
  instance: instance,
  user: user,
  password: password,
};
const result = await loginRTK(payload).unwrap();
```

#### Response Exitoso (200)
```json
{
  "data": {
    "email": "usuario@example.com",
    "fullName": "Juan Pérez",
    "logo": "https://api.sigma7.example.com/logos/company-logo.png",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c",
    "uploadLSize": 5242880
  }
}
```

#### Campos de la Respuesta

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `email` | String | Email del usuario |
| `fullName` | String | Nombre completo del usuario |
| `logo` | String | URL del logo de la empresa/instancia |
| `role` | String | Nombre del rol del usuario |
| `roleCode` | String | Código del rol (ej: "ADMIN", "USER") |
| `token` | String | **Token JWT** para autenticación |
| `uploadLSize` | Number | Tamaño máximo de carga en bytes |

#### ¿Qué hace la aplicación con la respuesta?

La respuesta se procesa automáticamente mediante un **matcher de Redux** que actualiza el estado global.

**Código**: `authSlice.js:64-80`

```javascript
state.status = 'authenticated';           // Marca como autenticado
state.errorMessage = '';                   // Limpia errores previos
state.token = payload.token;               // Guarda el token JWT
state.user = {                             // Guarda datos del usuario
  email: payload.email,
  fullName: payload.fullName,
  logo: payload.logo,
  role: payload.role,
  roleCode: payload.roleCode,
  uploadLSize: payload.uploadLSize,
};
```

---

### Diagrama de Flujo Secuencial

```
┌─────────────────────────────────────────────────┐
│  1. Usuario ingresa credenciales en formulario  │
│     - instance: "BDG-QA"                        │
│     - user: "usuario@example.com"               │
│     - password: "Bdgsa.2024"                    │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  2. Validar formulario                          │
│     - instance.length >= 1 ✓                    │
│     - user.length >= 1 ✓                        │
│     - password.length >= 1 ✓                    │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  3. Verificar conexión a Internet               │
│     NetInfo.fetch() → isConnected?              │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  PASO 1: Obtener Base Address                   │
│                                                  │
│  POST /instance/general/baseaddress             │
│  Body: { "instance": "BDG-QA" }                 │
│                                                  │
│  Response:                                       │
│  {                                               │
│    "data": {                                     │
│      "baseAddress": "https://api.example.com"   │
│    }                                             │
│  }                                               │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  4. Guardar Base Address                        │
│     - Redux: dispatch(setBaseAddress(...))      │
│     - AsyncStorage.setItem('baseAddress', ...)  │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  5. Obtener información del dispositivo         │
│     const { uuid, alias } = await deviceInfo()  │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  6. Guardar usuario en Redux                    │
│     dispatch(saveSigmaUser(user))               │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  7. Verificar si dispositivo está vinculado     │
│     GET {baseAddress}/api/.../{uuid}            │
│     (Opcional - solo para registro)             │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  PASO 2: Realizar Login                         │
│                                                  │
│  POST {baseAddress}/api/SecurityExternalApp/... │
│  Body: {                                         │
│    "baseAddress": "https://api.example.com",    │
│    "instance": "BDG-QA",                        │
│    "user": "usuario@example.com",               │
│    "password": "Bdgsa.2024"                     │
│  }                                               │
│                                                  │
│  Response:                                       │
│  {                                               │
│    "data": {                                     │
│      "token": "eyJhbG...",                       │
│      "email": "usuario@example.com",            │
│      "fullName": "Juan Pérez",                  │
│      "role": "Administrador",                   │
│      "roleCode": "ADMIN",                       │
│      ...                                         │
│    }                                             │
│  }                                               │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  8. Actualizar Estado Redux (Automático)        │
│     - state.auth.status = 'authenticated'       │
│     - state.auth.token = "eyJhbG..."            │
│     - state.auth.user = { email, fullName, ...} │
└────────────────────┬────────────────────────────┘
                     │
                     ↓
┌─────────────────────────────────────────────────┐
│  9. ✅ USUARIO AUTENTICADO                      │
│     Navega a pantalla principal                 │
└─────────────────────────────────────────────────┘
```

---

### Uso del Token JWT en Peticiones Subsecuentes

Una vez autenticado, **todas** las peticiones a la API incluyen el token JWT en el header `Authorization`.

#### Configuración Automática
**Archivo**: `sigma7Api.js:11-16`

```javascript
prepareHeaders: (headers, { getState }) => {
  const token = getState().auth.token;

  if (token) {
    headers.set('Authorization', `Bearer ${token}`);
  }

  return headers;
}
```

#### Ejemplo de Petición Autenticada
```http
GET https://api.sigma7.example.com/api/cases/123
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
Accept-Language: es-GT
```

---

### Manejo de Errores Específicos

#### Error: Instancia Inválida
Si la instancia no existe o es incorrecta:

```javascript
// Paso 1 falla
alert('El valor de la instancia no es válido. Por favor introduce una instancia válida.');
```

**Código**: `useLogin.js:143`

#### Error: Credenciales Incorrectas (401)
```json
{
  "status": 401,
  "data": {
    "message": "Usuario o contraseña incorrectos"
  }
}
```

La aplicación muestra el mensaje de error y limpia el estado:
```javascript
state.status = 'not-authenticated';
state.token = null;
state.user = null;
state.errorMessage = "Usuario o contraseña incorrectos";
```

**Código**: `handleHttpErros.js:14-23` y `authSlice.js:53-58`

#### Error: Sin Conexión a Internet
```javascript
const netInfo = await NetInfo.fetch();
if (!netInfo.isConnected) {
  alert('No tienes conexión a Internet.');
  return;
}
```

**Código**: `useLogin.js:88-93`

#### Error: Servidor No Disponible (500)
```json
{
  "status": 500,
  "data": {
    "message": "Error interno del servidor"
  }
}
```

---

### Estado Redux Completo Después del Login

```javascript
{
  auth: {
    sigmaUser: "usuario@example.com",
    user: {
      email: "usuario@example.com",
      fullName: "Juan Pérez",
      logo: "https://api.sigma7.example.com/logos/company-logo.png",
      role: "Administrador",
      roleCode: "ADMIN",
      uploadLSize: 5242880
    },
    instance: "BDG-QA",
    token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    status: "authenticated",
    errorMessage: "",
    isDeviceLinked: true,
    baseAddress: "https://api.sigma7.example.com"
  }
}
```

---

### Archivos Involucrados (Solo Login Usuario/Contraseña)

| Archivo | Líneas | Responsabilidad |
|---------|--------|-----------------|
| `LoginScreen.js` | 115-167 | UI del formulario y botón de login |
| `useLogin.js` | 86-146 | Lógica completa del login |
| `authApi.js` | 10-23, 88-105 | Definición de endpoints (login y baseAddress) |
| `authSlice.js` | 64-80 | Actualización del estado Redux al login exitoso |
| `sigma7Api.js` | 4-31 | Configuración base de RTK Query y headers |
| `deviceInfo.js` | 3-21 | Obtención del UUID del dispositivo |
| `handleHttpErros.js` | 1-55 | Manejo centralizado de errores |

---

### Resumen de Endpoints (Solo Login Usuario/Contraseña)

#### 1️⃣ Obtener Base Address
```
POST /instance/general/baseaddress

Request:
{
  "instance": "BDG-QA"
}

Response:
{
  "data": {
    "baseAddress": "https://api.sigma7.example.com"
  }
}
```

#### 2️⃣ Login
```
POST {baseAddress}/api/SecurityExternalApp/Login

Request:
{
  "baseAddress": "https://api.sigma7.example.com",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "Bdgsa.2024"
}

Response:
{
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "email": "usuario@example.com",
    "fullName": "Juan Pérez",
    "logo": "https://...",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "uploadLSize": 5242880
  }
}
```

---

### Validaciones del Formulario

Antes de enviar el request, se valida:

```javascript
const formValidations = {
  instance: [value => value.length >= 1, 'Campo requerido'],
  user: [value => value.length >= 1, 'Campo requerido'],
  password: [value => value.length >= 1, 'Campo requerido'],
};
```

**Código**: `useLogin.js:29-33`

Si alguna validación falla:
- Se muestra el mensaje de error debajo del campo
- No se envía el request
- `isLoading` se establece en `false`

---

### Indicador de Carga (Loading)

Durante el proceso de login:

```javascript
setIsLoading(true);  // Inicia
// ... proceso de login ...
setIsLoading(false); // Finaliza
```

La UI muestra un `ActivityIndicator` mientras `isLoading === true`.

**Código**: `LoginScreen.js:151-157`

---

### Variables de Entorno Requeridas

| Variable | Uso | Ejemplo |
|----------|-----|---------|
| `SECRET_KEY_VALUE` | Generar hash de autorización para baseAddress | "mi-clave-secreta-123" |
| `API_BASE_URL` | URL base por defecto (antes de obtener baseAddress) | "https://api-global.sigma7.com" |
| `SIGMA7_USER_LOGIN` | Usuario por defecto (solo para testing/dev) | "test@example.com" |

**Archivo**: `.env` (no incluido en el repositorio)

---

### Flujo Simplificado en Pseudocódigo

```javascript
async function loginConUsuarioYContraseña(instance, user, password) {
  // 1. Validar campos
  if (!instance || !user || !password) {
    mostrarError("Todos los campos son requeridos");
    return;
  }

  // 2. Verificar Internet
  if (!hayInternet()) {
    mostrarError("No tienes conexión a Internet");
    return;
  }

  // 3. Obtener Base Address
  const baseAddress = await obtenerBaseAddress(instance);
  guardarBaseAddress(baseAddress); // Redux + AsyncStorage

  // 4. Hacer Login
  const response = await loginAPI({
    baseAddress,
    instance,
    user,
    password
  });

  // 5. Guardar datos en Redux (automático via matcher)
  // state.auth.token = response.token
  // state.auth.user = response.user
  // state.auth.status = 'authenticated'

  // 6. Navegar a pantalla principal
  navegarAPantallaPrincipal();
}
```

---

### Notas Importantes

1. ✅ **El token NO se guarda en AsyncStorage** - Solo en memoria (Redux) por seguridad
2. ✅ **El baseAddress SÍ se guarda en AsyncStorage** - Para reutilizar en próximos logins
3. ✅ **Cada instancia tiene su propia URL** - Por eso se obtiene dinámicamente
4. ✅ **El token JWT caduca** - El backend controla la expiración (no el frontend)
5. ✅ **El idioma se envía en cada request** - Via header `Accept-Language`
6. ✅ **Redux actualiza automáticamente** - Via matchers de RTK Query

---

## Descripción General

La aplicación implementa un sistema de autenticación dual:
- **Login tradicional**: Usuario, contraseña e instancia
- **Login biométrico**: Autenticación mediante huella digital/Face ID

El sistema utiliza **Redux Toolkit Query (RTK Query)** para el manejo de las peticiones HTTP y **Redux** para el estado global de autenticación.

---

## Tipos de Tokens

### 1. Token de Autenticación (Bearer Token)
- **Tipo**: JWT (JSON Web Token)
- **Ubicación en respuesta**: `response.data.token`
- **Almacenamiento**: Redux store (`state.auth.token`)
- **Uso**: Se incluye en todas las peticiones autenticadas mediante header:
  ```javascript
  headers.set('Authorization', `Bearer ${token}`);
  ```

### 2. Token Biométrico (BTP)
- **Tipo**: Hash SHA256
- **Generación**:
  ```javascript
  SHA256(uuid + username).toString()
  ```
- **Componentes**:
  - `uuid`: ID único del dispositivo
  - `username`: Nombre de usuario
- **Uso**: Solo para login biométrico

### 3. Token de Autorización de Instancia
- **Tipo**: Hash SHA256
- **Generación**:
  ```javascript
  SHA256(SECRET_KEY_VALUE + instance).toString()
  ```
- **Uso**: Header `authorization` para obtener la URL base de la instancia

---

## Endpoints Consumidos

### 1. Obtener Base Address
**Endpoint**: `/instance/general/baseaddress`

**Método**: `POST`

**Headers**:
```javascript
{
  "authorization": SHA256(SECRET_KEY_VALUE + instance).toString(),
  "Content-type": "application/json; charset=UTF-8"
}
```

**Request Body**:
```json
{
  "instance": "BDG-QA"
}
```

**Response**:
```json
{
  "data": {
    "baseAddress": "https://api.example.com"
  },
  "error": null
}
```

**Archivo**: `authApi.js:88-105`

---

### 2. Login Normal
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/Login`

**Método**: `POST`

**Headers**:
```javascript
{
  "Content-type": "application/json; charset=UTF-8",
  "Accept": "application/json",
  "Accept-Language": "es-GT" // o "en-US"
}
```

**Request Body**:
```json
{
  "baseAddress": "https://api.example.com",
  "instance": "BDG-QA",
  "user": "usuario@example.com",
  "password": "password123"
}
```

**Response Exitoso**:
```json
{
  "data": {
    "email": "usuario@example.com",
    "fullName": "Nombre Completo",
    "logo": "url_del_logo",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "uploadLSize": 5242880
  }
}
```

**Archivo**: `authApi.js:10-23`

---

### 3. Login Biométrico
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/auth/biometric`

**Método**: `POST`

**Headers**:
```javascript
{
  "Content-type": "application/json; charset=UTF-8",
  "Accept": "application/json",
  "Accept-Language": "es-GT" // o "en-US"
}
```

**Request Body**:
```json
{
  "baseAddress": "https://api.example.com",
  "btp": "hash_sha256_de_uuid_y_username",
  "uuid": "unique-device-id-12345"
}
```

**Cálculo del BTP**:
```javascript
// btp = SHA256(uuid + username)
const btp = crypto.SHA256(uuid + username).toString();
```

**Response Exitoso**:
```json
{
  "data": {
    "email": "usuario@example.com",
    "fullName": "Nombre Completo",
    "logo": "url_del_logo",
    "role": "Administrador",
    "roleCode": "ADMIN",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "uploadLSize": 5242880
  }
}
```

**Archivo**: `authApi.js:24-35`

---

### 4. Configuración de Login Biométrico
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/deviceSettings`

**Método**: `POST`

**Headers**:
```javascript
{
  "Content-type": "application/json; charset=UTF-8",
  "Accept": "application/json"
}
```

**Request Body**:
```json
{
  "baseAddress": "https://api.example.com",
  // Datos adicionales de configuración del dispositivo
}
```

**Response**:
```json
{
  "data": {
    // Datos de configuración
  }
}
```

**Archivo**: `authApi.js:36-48`

---

### 5. Verificar si Dispositivo está Vinculado
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/userDevice/{uuid}`

**Método**: `GET`

**Headers**:
```javascript
{
  "Content-type": "application/json; charset=UTF-8",
  "Accept": "application/json"
}
```

**Parámetros URL**:
- `uuid`: ID único del dispositivo

**Request Example**:
```
GET https://api.example.com/api/SecurityExternalApp/userDevice/unique-device-id-12345
```

**Response**:
```json
{
  "data": {
    "linked": true
  }
}
```

**Archivo**: `authApi.js:78-86`

---

### 6. Agregar Dispositivo de Usuario
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/userDevice`

**Método**: `POST`

**Request Body**:
```json
{
  "baseAddress": "https://api.example.com",
  "uuid": "unique-device-id-12345",
  "alias": "Mi iPhone 13",
  "user": "usuario@example.com"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Dispositivo agregado correctamente"
}
```

**Archivo**: `authApi.js:54-65`

---

### 7. Eliminar Dispositivo de Usuario
**Endpoint**: `{baseAddress}/api/SecurityExternalApp/userDevice/{user}/{uuid}`

**Método**: `DELETE`

**Parámetros URL**:
- `user`: Nombre de usuario
- `uuid`: ID del dispositivo

**Request Example**:
```
DELETE https://api.example.com/api/SecurityExternalApp/userDevice/usuario@example.com/unique-device-id-12345
```

**Response**:
```json
{
  "data": {
    "success": true,
    "message": "Dispositivo eliminado"
  }
}
```

**Archivo**: `authApi.js:67-77`

---

## Flujo de Login Normal

### Diagrama de Flujo
```
[Usuario ingresa credenciales]
         ↓
[Verificar conexión a Internet]
         ↓
[Validar formulario]
         ↓
[Obtener baseAddress de la instancia]
         ↓
[Guardar baseAddress en AsyncStorage]
         ↓
[Obtener información del dispositivo (UUID)]
         ↓
[Guardar usuario en Redux (sigmaUser)]
         ↓
[Verificar si dispositivo está vinculado]
         ↓
[Realizar petición de login]
         ↓
[Guardar token y datos de usuario en Redux]
         ↓
[Cambiar status a 'authenticated']
         ↓
[Navegar a pantalla principal]
```

### Paso a Paso Detallado

#### 1. Usuario Ingresa Datos
**Archivo**: `LoginScreen.js:115-135`

Campos del formulario:
- `instance`: Código de instancia (ej: "BDG-QA")
- `user`: Usuario/email
- `password`: Contraseña

#### 2. Validación del Formulario
**Archivo**: `useLogin.js:29-33`

```javascript
const formValidations = {
  instance: [value => value.length >= 1, 'Mensaje de error'],
  user: [value => value.length >= 1, 'Mensaje de error'],
  password: [value => value.length >= 1, 'Mensaje de error'],
};
```

#### 3. Verificación de Conexión a Internet
**Archivo**: `useLogin.js:87-93`

```javascript
const netInfo = await NetInfo.fetch();
if (!netInfo.isConnected) {
  alert('No tienes conexión a Internet.');
  return;
}
```

#### 4. Obtener Base Address
**Archivo**: `useLogin.js:108-120`

```javascript
const baseAddressResult = await getBaseAddressQueryRTK({ instance }).unwrap();
const baseAddress = baseAddressResult.data.baseAddress;
dispatch(setBaseAddress(baseAddress));
await AsyncStorage.setItem('baseAddress', baseAddress);
```

#### 5. Obtener Información del Dispositivo
**Archivo**: `useLogin.js:122-124` + `deviceInfo.js:3-21`

```javascript
const { objectDevice } = await deviceInfo();
// objectDevice = {
//   uuid: "unique-id",
//   alias: "Device Name"
// }
```

#### 6. Guardar Usuario y Verificar Dispositivo
**Archivo**: `useLogin.js:124-125`

```javascript
dispatch(saveSigmaUser(user));
await checkIfDeviceIsLinkedQuery({ uuid, baseAddress });
```

#### 7. Realizar Login
**Archivo**: `useLogin.js:126-139`

```javascript
const payload = {
  baseAddress: baseAddress,
  instance: instance,
  user: user,
  password: password,
};
const result = await loginRTK(payload).unwrap();
```

#### 8. Actualizar Estado Redux
**Archivo**: `authSlice.js:64-80`

Cuando el login es exitoso, se dispara el matcher `loginRTK.matchFulfilled`:

```javascript
state.status = 'authenticated';
state.errorMessage = '';
state.token = payload.token;
state.user = {
  email: payload.email,
  fullName: payload.fullName,
  logo: payload.logo,
  role: payload.role,
  roleCode: payload.roleCode,
  uploadLSize: payload.uploadLSize,
};
```

---

## Flujo de Login Biométrico

### Diagrama de Flujo
```
[Usuario presiona botón biométrico]
         ↓
[Obtener baseAddress de AsyncStorage]
         ↓
[Solicitar autenticación biométrica (huella/Face ID)]
         ↓
[Obtener información del dispositivo (UUID)]
         ↓
[Obtener información biométrica guardada (username)]
         ↓
[Generar BTP = SHA256(uuid + username)]
         ↓
[Guardar username en Redux]
         ↓
[Verificar si dispositivo está vinculado]
         ↓
[Realizar petición de login biométrico]
         ↓
[Guardar token y datos de usuario en Redux]
         ↓
[Cambiar status a 'authenticated']
         ↓
[Navegar a pantalla principal]
```

### Paso a Paso Detallado

#### 1. Verificar Si Hay Biometría Configurada
**Archivo**: `LoginScreen.js:49-58`

```javascript
const { ok, biometricInfo, error } = await getBiometricInfoSaved();
if (ok) {
  setRegisteredBiometryInfo({ ok, biometricInfo, error });
  setIsBiometric(true);
}
```

#### 2. Usuario Presiona Botón Biométrico
**Archivo**: `LoginScreen.js:100-103`

```javascript
await onBiometricsLogin(registeredBiometryInfo, requestBiometrics);
```

#### 3. Obtener BaseAddress
**Archivo**: `useLogin.js:150-156`

```javascript
const baseAddressFromState = await AsyncStorage.getItem('baseAddress');
```

#### 4. Solicitar Autenticación Biométrica
**Archivo**: `useLogin.js:163-165`

```javascript
const { success } = await requestBiometrics();
if (success) {
  // Continuar con el flujo
}
```

#### 5. Generar Token Biométrico (BTP)
**Archivo**: `useLogin.js:166-170` + `biometricsLogin.js:3-6`

```javascript
const { objectDevice } = await deviceInfo();
const uuid = objectDevice.uuid;
const userName = registeredBiometryInfo.biometricInfo.user;
const btp = biometricsLogin(objectDevice.uuid, userName);
// btp = SHA256(uuid + userName)
```

#### 6. Verificar Dispositivo y Realizar Login
**Archivo**: `useLogin.js:171-176`

```javascript
dispatch(saveSigmaUser(userName));
await checkIfDeviceIsLinkedQuery({ uuid, baseAddress: baseAddressFromState });

const payload = { baseAddress: baseAddressFromState, btp, uuid };
await loginBiometryRTK(payload);
```

#### 7. Actualizar Estado Redux
**Archivo**: `authSlice.js:82-99`

Similar al login normal, se dispara el matcher `loginBiometryRTK.matchFulfilled`.

---

## Gestión de Dispositivos

### Información del Dispositivo
**Archivo**: `deviceInfo.js`

La aplicación obtiene la siguiente información del dispositivo:

```javascript
{
  uuid: "unique-device-identifier",  // ID único del dispositivo
  alias: "Device Name"                // Nombre del dispositivo
}
```

### Vinculación de Dispositivos
- Se verifica si el dispositivo está vinculado en cada login
- Endpoint: `GET /api/SecurityExternalApp/userDevice/{uuid}`
- El estado se guarda en Redux: `state.auth.isDeviceLinked`

### Agregar/Eliminar Dispositivos
- Los dispositivos se pueden agregar o eliminar mediante los endpoints correspondientes
- Útil para gestionar dispositivos autorizados por usuario

---

## Manejo de Estado

### Estado Inicial
**Archivo**: `authSlice.js:6-22`

```javascript
{
  sigmaUser: '',           // Usuario actual
  user: {
    email: '',
    fullName: '',
    logo: '',
    role: '',
    roleCode: '',
    uploadLSize: 0
  },
  instance: '',            // Instancia actual
  token: null,            // Token JWT
  status: 'not-authenticated', // Estado de autenticación
  errorMessage: '',       // Mensaje de error
  isDeviceLinked: false,  // Si el dispositivo está vinculado
  baseAddress: '',        // URL base de la API
}
```

### Estados de Autenticación
1. **'not-authenticated'**: Usuario no autenticado
2. **'authenticated'**: Usuario autenticado correctamente

### Acciones Redux

#### 1. saveSigmaUser
```javascript
dispatch(saveSigmaUser('usuario@example.com'));
```

#### 2. setInstance
```javascript
dispatch(setInstance('BDG-QA'));
```

#### 3. setBaseAddress
```javascript
dispatch(setBaseAddress('https://api.example.com'));
```

#### 4. setAuthToken
```javascript
dispatch(setAuthToken('eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'));
```

#### 5. logout
**Archivo**: `authSlice.js:36-52`

```javascript
dispatch(logout());
// Limpia todo el estado de autenticación
```

#### 6. addError
```javascript
dispatch(addError('Mensaje de error'));
```

#### 7. removeError
```javascript
dispatch(removeError());
```

---

## Manejo de Errores

### Función handleHttpErrors
**Archivo**: `handleHttpErros.js`

La aplicación maneja los siguientes códigos de error:

#### 1. FETCH_ERROR
```javascript
// Error de red o conexión
dispatch(addError(messages[0])); // "Error de conexión"
```

#### 2. Error 401 (No Autorizado)
```javascript
// Credenciales inválidas o token expirado
dispatch(addError(errorDeviceRTK?.data.message));
// Si es login biométrico, elimina la configuración biométrica
if (isAuthBiometric) {
  removeBiometric();
}
// Si hay sesión activa, cierra sesión
if (logout !== null) {
  dispatch(resetStore());
  dispatch(logout());
}
```

#### 3. Error 404 (No Encontrado)
```javascript
// Recurso no encontrado
dispatch(addError(messages[2])); // "Recurso no encontrado"
```

#### 4. Error 500 (Error del Servidor)
```javascript
// Error interno del servidor
dispatch(addError(messages[3])); // "Error del servidor"
```

#### 5. Errores Personalizados
```javascript
// Errores con mensajes específicos del backend
const { error, message, errors } = errorDeviceRTK.data;
if (error) {
  dispatch(addError(message));
}
if (errors) {
  dispatch(addError(errors[0].errors[0]));
}
```

### Mensajes de Error Traducidos
**Archivo**: `useLogin.js:56-61`

```javascript
const messages = [
  'Error de conexión al servidor',           // FETCH_ERROR
  'Usuario o contraseña incorrectos',        // 401
  'Recurso no encontrado',                   // 404
  'Error interno del servidor',              // 500
];
```

---

## Almacenamiento Local

### AsyncStorage
La aplicación utiliza AsyncStorage para persistir:

#### 1. Base Address
**Archivo**: `useLogin.js:117-120`

```javascript
// Guardar
await AsyncStorage.setItem('baseAddress', baseAddress);

// Leer
const storedBaseAddress = await AsyncStorage.getItem('baseAddress');
```

**Archivo**: `LoginScreen.js:63-74`

Se carga el baseAddress al montar el componente LoginScreen.

#### 2. Información Biométrica
Se guarda mediante la función `saveBiometric()` de `storageHelper.js`

---

## Configuración de la API

### Base Query Dinámica
**Archivo**: `sigma7Api.js:4-25`

La aplicación usa una configuración dinámica para las peticiones:

```javascript
const dynamicBaseQuery = (args, api, extraOptions) => {
  // Determina si el usuario está autenticado
  const isAuthenticated = api.getState().auth.status === 'authenticated';

  // Usa baseAddress si está autenticado, sino usa API_BASE_URL
  const baseAddress = isAuthenticated ? api.getState().auth.baseAddress : null;
  const baseUrl = baseAddress ? baseAddress : API_BASE_URL;

  return fetchBaseQuery({
    baseUrl,
    prepareHeaders: (headers, { getState }) => {
      const token = getState().auth.token;
      const language = getState().language.language;

      // Agregar token de autenticación
      if (token) {
        headers.set('Authorization', `Bearer ${token}`);
      }

      // Headers comunes
      headers.set('Content-type', 'application/json; charset=UTF-8');
      headers.set('Accept-Language', language === 'es' ? 'es-GT' : 'en-US');
      headers.set('Accept', 'application/json');

      return headers;
    },
  })(args, api, extraOptions);
};
```

### Variables de Entorno
La aplicación utiliza las siguientes variables de entorno (definidas en `.env`):

1. **SECRET_KEY_VALUE**: Clave secreta para generar el hash de autorización de instancia
2. **SIGMA7_USER_LOGIN**: Usuario por defecto para testing
3. **API_BASE_URL**: URL base de la API principal

---

## Resumen de Flujos

### Login Normal
```
Usuario → Validación → Internet Check → Get BaseAddress →
Save BaseAddress → Get Device Info → Save User →
Check Device Linked → Login Request → Update Redux → Authenticated
```

### Login Biométrico
```
Usuario → Get BaseAddress (AsyncStorage) → Biometric Auth →
Get Device Info → Get Saved Bio Info → Generate BTP →
Save User → Check Device Linked → Biometric Login Request →
Update Redux → Authenticated
```

### Logout
```
Dispatch logout() → Reset auth state → Remove token →
Clear user data → Status = 'not-authenticated'
```

---

## Archivos Principales

| Archivo | Descripción |
|---------|-------------|
| `authApi.js` | Definición de todos los endpoints de autenticación |
| `authSlice.js` | Estado Redux y reducers para autenticación |
| `LoginScreen.js` | Componente de pantalla de login |
| `useLogin.js` | Hook con la lógica de login |
| `useCheckAuth.js` | Hook para verificar estado de autenticación |
| `biometricsLogin.js` | Generación del token biométrico (BTP) |
| `deviceInfo.js` | Obtención de información del dispositivo |
| `sigma7Api.js` | Configuración base de la API con RTK Query |
| `handleHttpErros.js` | Manejo centralizado de errores HTTP |

---

## Notas Importantes

1. **Seguridad**: El token JWT se guarda en Redux (memoria), no en AsyncStorage, por seguridad.

2. **BaseAddress Dinámico**: Cada instancia tiene su propia URL base, obtenida dinámicamente.

3. **Biometría**: El hash biométrico (BTP) se genera combinando UUID del dispositivo + username.

4. **Internacionalización**: Los headers incluyen `Accept-Language` basado en el idioma del usuario.

5. **Gestión de Dispositivos**: Se verifica en cada login si el dispositivo está vinculado.

6. **Error Handling**: Sistema robusto de manejo de errores HTTP con mensajes traducidos.

7. **Persistencia**: Solo el baseAddress se persiste en AsyncStorage para facilitar logins futuros.

8. **Redux Matchers**: Se utilizan matchers de RTK Query para actualizar el estado automáticamente cuando los endpoints tienen éxito.

---

## Diagrama Completo de Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                      LoginScreen.js                          │
│  (UI - Formulario de Login / Botón Biométrico)              │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                       useLogin.js                            │
│  (Lógica de negocio - Validación - Llamadas API)           │
└──────────────────────┬──────────────────────────────────────┘
                       │
       ┌───────────────┼───────────────┐
       ↓               ↓               ↓
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  authApi.js │ │ deviceInfo  │ │biometricsLgn│
│  (RTK Query)│ │             │ │             │
└──────┬──────┘ └─────────────┘ └─────────────┘
       │
       ↓
┌─────────────────────────────────────────────────────────────┐
│                    sigma7Api.js                              │
│  (Configuración Base Query - Headers - BaseURL)             │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
              ┌────────────────┐
              │   API Backend  │
              └────────┬───────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    authSlice.js                              │
│  (Redux State - Matchers - Actions)                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
              ┌────────────────┐
              │  Redux Store   │
              │  state.auth    │
              └────────────────┘
```

---

**Fecha de Análisis**: 2026-03-13
**Versión de la Aplicación**: S7MobileApp v2
**Tecnologías**: React Native, Redux Toolkit, RTK Query, AsyncStorage
