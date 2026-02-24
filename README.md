# Lab 20 – Shared Access Signature (SAS) – Acceso temporal a un blob

## Objetivo
Compartir un archivo almacenado en Azure Storage de forma temporal y con permisos limitados, sin exponer las claves de la cuenta.

La idea es poder enviar una URL a un tercero (cliente, proveedor, usuario externo) que solo funcione durante un tiempo concreto y con los permisos mínimos necesarios.

---

## Qué he hecho en este laboratorio

1. He creado (o reutilizado) un contenedor en un Storage Account y he subido una imagen como blob.
2. He generado un SAS para ese blob con permisos mínimos (lectura) y caducidad corta (1 hora).
3. He validado el acceso abriendo la URL con token SAS en una ventana de incógnito.

---

## Arquitectura y concepto

Un SAS (Shared Access Signature) es un token que se añade a una URL y que delega acceso a un recurso concreto (por ejemplo, un blob) con:
- permisos limitados (por ejemplo, solo lectura),
- un intervalo de tiempo definido (inicio/expiración),
- y sin necesidad de compartir claves de la cuenta.

Es una forma habitual de compartir ficheros de forma controlada cuando no quieres dar acceso completo al Storage.

---

## Configuración utilizada

- Recurso: Blob (imagen)
- Permisos: Read (solo lectura)
- Caducidad: 1 hora
- Acceso: mediante URL con token SAS (`?sv=...&sig=...`)

---

## Validación funcional

Se ha abierto la URL generada con SAS en una ventana de incógnito y se ha comprobado que el archivo se muestra correctamente en el navegador.

Esto confirma que el acceso al blob está delegado y controlado por tiempo y permisos, sin utilizar claves de la cuenta.

---

## Evidencias

### 01 – Configuración del SAS (permisos y caducidad)
<img src="images/01-sas-config.png" width="800">

Se muestra la configuración del SAS, incluyendo permisos (lectura) y la fecha/hora de expiración.

---

### 02 – Acceso validado por URL (token SAS visible)
<img src="images/02-sas-url-browser.png" width="800">

Se muestra el blob cargando en el navegador y la URL contiene el token SAS como parámetros (`sv`, `se`, `sp`, `sig`).

### 03 – Validación negativa (SAS expirado)
<img src="images/03-sas-expired.png" width="800">

Se muestra el error de autenticación indicando que la firma ya no es válida porque el SAS ha quedado fuera del intervalo de tiempo (expirado). Esto confirma que el acceso es temporal y se revoca automáticamente.

---

## Checklist de verificación

- [x] Imagen subida correctamente al contenedor
- [x] SAS generado con permisos mínimos (Read)
- [x] Caducidad configurada a 1 hora
- [x] Acceso validado desde incógnito usando la URL con token
- [x] Se verifica que al expirar el SAS la URL deja de funcionar

---

## Qué le diría a un cliente o en entrevista

“El SAS es una forma segura de compartir un archivo sin dar acceso a toda la cuenta. Le doy permisos mínimos y una caducidad corta. Así, aunque alguien copie la URL, el acceso está limitado y se revoca automáticamente cuando expira.”

---

