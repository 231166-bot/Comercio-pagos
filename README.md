# Nova Academy — avance con API y MySQL

Este proyecto integra React, Express y MySQL con roles de administrador y estudiante. Los datos se guardan en MySQL; no contiene un modo independiente en memoria para entregar la versión 2 por separado. El backend incluye estudiantes, ciclos, cuotas, pagos parciales y revisión manual de comprobantes. Las imágenes se guardan en `backend/uploads`.

## Importante

Este proyecto no fue probado con Node, MySQL y navegador en conjunto en el entorno donde se preparó. Es un avance para instalar y probar antes de presentar; no debe emplearse con datos de una empresa hasta completar las pruebas y la revisión de seguridad. El procesamiento de Yape/Plin es manual. No hay pasarela de pago.

## Requisitos

Node.js 20 o superior, MySQL 8 y npm. El usuario MySQL necesita permisos para crear la base de datos y las tablas.

## Instalar

1. Ejecuta `backend/schema.sql` en MySQL Workbench o desde la consola de MySQL.
2. En `backend`, copia `.env.example` a `.env` y configura usuario, contraseña, base de datos y una clave larga y única en JWT_SECRET. No compartas el archivo `.env`.
3. Abre una terminal en `backend` y ejecuta:

```bash
npm install
npm run seed
npm run dev
```

4. En otra terminal abre `frontend` y ejecuta:

```bash
npm install
npm run dev
```

5. Abre la dirección indicada por Vite (normalmente http://localhost:5173). Si Vite usa otro puerto, actualiza FRONTEND_URL en backend/.env y reinicia el servidor.

## Usuarios de demostración

- Administrador: `admin@nova.com` / `demo123`
- Estudiante: `estudiante@nova.com` / `demo123`

Solo son cuentas de prueba. `npm run seed` crea los registros iniciales si no existen y no cambia contraseñas existentes. El administrador puede crear estudiantes con contraseña inicial. El inicio de sesión se pierde al recargar la página y se debe volver a ingresar.

## Comprobaciones sugeridas

Accede como administrador y crea un estudiante, un ciclo y una inscripción. Registra un pago parcial. Entra con la cuenta de ese estudiante, envía un comprobante y vuelve como administrador para revisarlo. Comprueba que solo se suma al aprobar y que no se permite superar el saldo. Reinicia ambos servidores y comprueba que los datos continúan. Prueba los filtros e impresión en Reportes.

## Límites de este avance

- No se implementaron todas las operaciones CRUD para pagos, cuotas, inscripciones o comprobantes; se evita editar o eliminar movimientos financieros sin una regla de anulación y auditoría.
- No hay recuperación de contraseña, auditoría de movimientos ni descarga de constancias individuales.
- La validación de imágenes revisa tipo declarado y tamaño, pero requiere endurecimiento adicional para despliegue.
- MySQL guarda las referencias de las imágenes; conserva y respalda también `backend/uploads`.
- El entorno y las contraseñas de demostración deben reemplazarse antes de cualquier uso real.
