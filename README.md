# **APP DE TRANSPORTE MI RUTA**

## Juan Jose Prada Contreras




### Preguntas Guía

1. **¿Qué entiendes por "endpoint" en el contexto de una API?**

    R\ Los **endpoint** en el contexto de **API**, es la dirección especifica dentro de esta misma que va dirigida
    a un recurso o un servicio en particular, dan la funcionalidad de los datos de un servicio web, permitiendo la
    cómunicación e interacción entre diferentes aplicaciones y sistemas.

2. **¿Cuál es la diferencia entre un endpoint público y uno privado?**

    R\ Los **endpoint publicos** son accecisbles a través de cualquier lugar con conexión de internet, se utilizan
    para servicios que debes estar disponibles para un público amplio y la seguridad se gestiona mediante autenticaciónes
    autorizaciones o otros mecanismos de seguridad a nivel de la aplicación, por otro lado los **enpoint privados**
    solo son accesiubles desde redes especificas y controladas, ofrecen mayor seguridad ya que el acceso esta definido
    a un grupo limitado de usuarios, son ideales para proteger datos sensibles o recursos criticos, su seguridad esta
    basada en en la infraestructura de red y en mecanismos de acceso restringido

3. **¿Qué información de un usuario consideras confidencial y no debería exponerse?**

    R\ 
       - Datos personales: nombre completo, dirección, número de teléfono, correo electrónico.

       - Información de identificación oficial (DNI, pasaporte, licencia de conducir).
       
       - Datos financieros: números de tarjeta, cuentas bancarias.
       
       - Credenciales: usuario, contraseña, tokens de sesión.
       
       - Historial de ubicación y rutas.
       
       - Cualquier dato sensible que pueda usarse para suplantar identidad o vulnerar la privacidad.

4. **¿Por qué es importante definir bien los métodos HTTP (GET, POST, PUT/PATCH, DELETE) en cada endpoint?**

    R\ Un uso incorrecto genera inseguridad (p. ej., exponer datos sensibles por GET) y confusión en el consumo de la API. Además, impacta en caché, idempotencia y auditoría.

       - GET → solo para obtener datos, sin alterar el estado del servidor.
   
       - POST → para crear nuevos recursos.
   
       - PUT/PATCH → para actualizar recursos existentes (PUT reemplaza todo, PATCH actualiza parcialmente).
   
       - DELETE → para eliminar recursos.

5. **¿Qué tipo de información requiere autenticación en este sistema?**

    R\
       - Datos de perfil y configuración de usuario.

       - Historial de viajes, pagos y facturación.

       - Ubicación en tiempo real.

       - Información de contacto de otros usuarios.

       - Cualquier endpoint que permita modificar datos o acceder a información privada.

6. **¿Cómo manejarías la seguridad de la ubicación de conductores y pasajeros?**

    R\
       - Transmitir ubicación solo mediante HTTPS para evitar interceptación.

       - Restringir acceso a la ubicación en tiempo real solo a usuarios autorizados (ej. pasajero solo ve a su conductor y viceversa).

       - No guardar historiales completos sin una razón clara (cumplir con GDPR/Ley de Protección de Datos).

       - Usar tokens temporales o WebSockets con autenticación para el tracking en vivo.

7. **¿Qué pasaría si un viaje es solicitado y no hay conductores disponibles? ¿Cómo debería responder la API?**

    R\  Responder con HTTP 200 (solicitud procesada correctamente) pero incluir un mensaje:

        ```
            {
                "success": false,
                "message": "No hay conductores disponibles en este momento."
            }
        ```

        Alternativamente, usar HTTP 404 con un código de error específico, pero la mayoría de apps optan por 200 con un estado success=false para no romper el flujo del cliente.

8. **¿Cómo identificarías los recursos principales de esta aplicación?**

    R\ 
        - Usuarios (users)

        - Viajes (rides)

        - Vehículos (vehicles)

        - Pagos (payments)

        - Calificaciones (ratings)

9. **¿Qué ventajas tendría versionar la API (por ejemplo, /v1/...) desde el inicio?**

    R\ 
        - Evita romper compatibilidad.

        - Permite cambios progresivos.

        - Mejora el mantenimiento.

10. **¿Por qué es importante documentar las respuestas de error y no solo las exitosas?**

    R\ 
        - Facilita depuración.

        - Mejora la experiencia de usuario.

        - Permite un manejo coherente en frontend.

### Roles y Permisos

| Rol               | Acciones permitidas                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Pasajero**      | Solicitar viajes, cancelar viajes, pagar, calificar conductores, ver historial.                      |
| **Conductor**     | Aceptar/rechazar viajes, actualizar ubicación, finalizar viajes, ver ganancias, calificar pasajeros. |
| **Administrador** | Gestionar usuarios, vehículos, tarifas, reportes, resolver disputas, ver estadísticas globales.      |

### Recursos Principales

- /users – Información de usuarios (pasajeros y conductores).

- /rides – Gestión de viajes.

- /vehicles – Datos de vehículos de conductores.

- /payments – Procesos de pago y facturación.

- /ratings – Calificaciones y comentarios.

- /auth – Registro, login, tokens.

- /locations – Ubicaciones en tiempo real.

### Tabla de EndPoints

| Método | Endpoint                | Descripción                      | Parámetros                         | Auth              |
| ------ | ----------------------- | -------------------------------- | ---------------------------------- | ----------------- |
| POST   | `/v1/auth/register`     | Registrar usuario                | Body: nombre, email, password, rol | Público           |
| POST   | `/v1/auth/login`        | Iniciar sesión                   | Body: email, password              | Público           |
| GET    | `/v1/users/me`          | Obtener perfil propio            | Token                              | Token             |
| PUT    | `/v1/users/me`          | Actualizar perfil                | Body: campos a actualizar          | Token             |
| GET    | `/v1/users/{id}`        | Ver perfil público de un usuario | Path: id                           | Token             |
| POST   | `/v1/rides`             | Solicitar viaje                  | Body: origen, destino, tipo        | Token (pasajero)  |
| GET    | `/v1/rides/{id}`        | Ver detalles de viaje            | Path: id                           | Token             |
| PATCH  | `/v1/rides/{id}/cancel` | Cancelar viaje                   | Path: id                           | Token             |
| PATCH  | `/v1/rides/{id}/accept` | Aceptar viaje                    | Path: id                           | Token (conductor) |
| PATCH  | `/v1/rides/{id}/finish` | Finalizar viaje                  | Path: id                           | Token (conductor) |
| GET    | `/v1/rides`             | Listar viajes activos            | Query: estado                      | Token             |
| POST   | `/v1/payments`          | Procesar pago                    | Body: viaje\_id, método            | Token             |
| GET    | `/v1/payments/{id}`     | Ver detalles de pago             | Path: id                           | Token             |
| GET    | `/v1/vehicles`          | Listar vehículos                 | Query: conductor\_id               | Token             |
| POST   | `/v1/vehicles`          | Registrar vehículo               | Body: datos del vehículo           | Token (conductor) |
| PUT    | `/v1/vehicles/{id}`     | Actualizar vehículo              | Path: id, body                     | Token (conductor) |
| DELETE | `/v1/vehicles/{id}`     | Eliminar vehículo                | Path: id                           | Token (conductor) |
| POST   | `/v1/ratings`           | Calificar viaje                  | Body: viaje\_id, score, comentario | Token             |
| GET    | `/v1/ratings`           | Ver calificaciones               | Query: usuario\_id                 | Token             |
| GET    | `/v1/locations`         | Obtener ubicación actual         | Query: usuario\_id                 | Token             |

### Flujos de uso

- Flujo 1: Solicitud, aceptación y finalización de un viaje

1. Pasajero envía solicitud (POST /rides).

2. API busca conductor cercano.

3. Conductor acepta (PATCH /rides/{id}/accept).

4. Pasajero y conductor comparten ubicación.

5. Conductor finaliza viaje (PATCH /rides/{id}/finish).

6. Sistema genera cobro (POST /payments).

- Flujo 2: Cancelación de un viaje y devolución parcial

1. Pasajero solicita viaje.

2. Antes de iniciar, pasajero cancela (PATCH /rides/{id}/cancel).

3. API calcula penalización y genera reembolso parcial.

- Flujo 3: Calificación de conductor y pasajero

1. Después de finalizar un viaje, pasajero califica conductor (POST /ratings).

2. Conductor califica pasajero.

3. API guarda las evaluaciones y actualiza promedio.

### Diseño y justificación

- Versionado: /v1/ desde el inicio para prevenir problemas futuros.

- Seguridad: JWT para autenticación; HTTPS obligatorio.

- Privacidad: ubicaciones compartidas solo durante viajes.

- Endpoints REST claros: nombres en plural, acciones extra como subrutas (/accept, /cancel).

- Errores: respuesta estándar para facilitar depuración.

### Manejo de Errores
```
{
  "error": {
    "code": "ERR_404",
    "message": "Recurso no encontrado"
  }
}
```

**Ejemplos de errores**

- 401 Unauthorized – Token inválido o ausente.

- 403 Forbidden – Rol no autorizado.

- 404 Not Found – Viaje no existe.

- 409 Conflict – Viaje ya fue aceptado por otro conductor.

- 422 Unprocessable Entity – Datos de entrada inválidos.

### Propuestas de mejora

1. Implementar estimación de tarifa antes de confirmar viaje.

2. Añadir soporte para métodos de pago internacionales.

3. Integrar un sistema de recompensas para conductores frecuentes.

4. Ofrecer viajes compartidos entre pasajeros con rutas similares.

5. Integrar notificaciones push en tiempo real.
       