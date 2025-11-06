API Tarjeta Joven Digital

Este documento describe la estructura y requisitos de una API para la App Tarjeta Joven. Está pensado para guiar el desarrollo del backend que consumirá la aplicación frontend escrita en React. A lo largo de este documento se detallan consideraciones generales, el esquema de la base de datos de prueba, tecnologías sugeridas y la documentación de cada endpoint.

Consideraciones generales
CORS y dominios

Durante el desarrollo el frontend se ejecuta en http://localhost:3000 y el backend en http://localhost:8080, por lo tanto el backend debe habilitar CORS. La configuración mínima incluye:

Permitir solicitudes GET y POST desde el dominio del cliente.

Permitir cabeceras Authorization y Content‑Type.

Habilitar el envío de credenciales (credentials: true) porque el frontend envía cookies de sesión. En Express esto suele implementarse mediante el paquete cors.

Formato de datos

La API utiliza JSON como formato de intercambio de información. Todos los endpoints excepto el de registro esperan y devuelven Content‑Type: application/json. El endpoint de registro acepta multipart/form-data para permitir la carga de archivos (documentos en PDF/JPG/PNG).

Autenticación y autorización

Las rutas protegidas utilizan tokens JWT. Los clientes deben enviar un encabezado Authorization con el formato Bearer &lt;token&gt;. El backend debe verificar la firma y la validez temporal del token antes de permitir el acceso. Para crear y verificar tokens se recomienda el paquete jsonwebtoken. La ruta de cierre de sesión (/auth/logout) puede invalidar el token mediante listas negras o bien delegar la revocación al lado del cliente.

Manejo de errores

Los códigos de estado HTTP deben reflejar el resultado de cada operación. Por ejemplo:

200 OK para respuestas exitosas.

201 Created o 202 Accepted cuando se crea un recurso (por ejemplo, en el registro de usuarios).

400 Bad Request cuando la petición es inválida; el cuerpo de la respuesta debe incluir un JSON con una propiedad message describiendo el error.

401 Unauthorized cuando el token es inválido o ha expirado. El frontend limpiará la sesión localmente en este caso.

404 Not Found cuando no existe el recurso solicitado.

Tecnologías sugeridas

Node.js LTS y npm para el desarrollo del backend.

Express.js como framework HTTP ligero.

mysql2/promise o sequelize para conectarse a la base de datos SQL alojada en Kamatera.

bcryptjs para el hash seguro de contraseñas.

jsonwebtoken para generación y verificación de tokens JWT.

multer para gestionar la carga de archivos en el endpoint de registro.

nodemailer o integración con un proveedor de SMS para el envío de códigos OTP.

Configuración inicial del proyecto

Asegúrate de tener Node.js LTS instalado.

Inicializa el proyecto y crea el árbol de carpetas:

mkdir api-tarjeta-joven && cd api-tarjeta-joven
npm init -y
npm install express cors jsonwebtoken bcryptjs mysql2 multer dotenv


Crea un archivo .env con las variables de entorno necesarias:

PORT=8080
DB_HOST=localhost
DB_PORT=3306
DB_USER=usuario
DB_PASSWORD=contraseña
DB_NAME=tarjeta_joven
JWT_SECRET=un_secreto_seguro
JWT_EXPIRATION=1h
OTP_EXPIRATION_MINUTES=10
FRONTEND_ORIGIN=http://localhost:3000


Crea un archivo db.js que configure un pool de conexiones a MySQL usando mysql2/promise y exporte funciones para ejecutar consultas.

Configura el servidor Express en server.js o app.js, incluyendo:

Habilitación de CORS usando cors({ origin: process.env.FRONTEND_ORIGIN, credentials: true }).

Análisis de cuerpo JSON (express.json()) y multipart (multer).

Middleware para validar tokens JWT en rutas protegidas.

Rutas agrupadas por módulos: /auth, /me, /catalog, /register, etc.

Esquema de la base de datos

La aplicación utiliza una base de datos SQL (por ejemplo, MySQL) con el siguiente esquema simplificado para la prueba. Las tablas principales son:

Tabla	Descripción resumida
beneficiarios	Registro central de personas o jóvenes beneficiarios. Almacena datos personales (nombre, apellidos, CURP único, email, teléfono, colonia, municipio, fecha de nacimiento) y marcas de actividad.
auth_users	Contiene credenciales de acceso para la app; relaciona cada usuario con un beneficiario (beneficiario_id), almacena correo electrónico y hash de contraseña.
push_subscriptions	Mantiene las suscripciones de dispositivos para notificaciones push.
merchants	Comercios afiliados a Tarjeta Joven. Almacena nombre, categoría, municipio, dirección, contacto y logo.
discounts	Descuentos o promociones vinculadas a cada comercio (merchant_id), con descripción, porcentaje y vigencia.
visits	Registro opcional para métricas; almacena cada consulta o redención de un beneficio por un usuario.

Las relaciones importantes son:

Un beneficiario puede tener una cuenta de autenticación (auth_users) asociada (relación uno a uno).

Un usuario de autenticación puede tener varias suscripciones push (relación uno a muchos).

Un comercio puede tener múltiples descuentos.

Un usuario de autenticación puede registrar múltiples visitas a comercios.

Revisa las declaraciones CREATE TABLE incluidas en la descripción del esquema para conocer los tipos y restricciones de cada campo.

Documentación de endpoints
Módulo de autenticación (/auth)
POST /auth/login

Descripción: autentica a un usuario mediante su CURP y contraseña. Si las credenciales son correctas devuelve un token de acceso (accessToken) y un token de refresco (refreshToken).

Cuerpo de petición: JSON con las claves curp y password.

Proceso sugerido:

Buscar en la tabla beneficiarios un registro con la CURP proporcionada. Si no existe, devolver 401 Unauthorized.

Obtener el correspondiente registro en auth_users y comprobar la contraseña usando bcrypt.compare contra password_hash.

Si es correcta, generar un JWT firmado con JWT_SECRET que incluya userId y beneficiarioId en el payload. Opcionalmente genera también un token de refresco (puede guardarse en base de datos para revocación).

Respuesta exitosa: JSON con accessToken y refreshToken.

POST /auth/logout

Descripción: invalida la sesión del usuario. Puede implementarse eliminando o marcando como inválido el token de refresco y devolviendo 204 No Content.

Autenticación: requiere cabecera Authorization con un token válido.

Cuerpo de petición: vacío.

Respuesta: sin cuerpo. Utiliza códigos 200 o 204 para indicar éxito.

POST /auth/otp/send

Descripción: envía un código de un solo uso (OTP) al usuario para recuperación de cuenta o verificación. La entrega puede realizarse por correo electrónico o SMS.

Cuerpo de petición: JSON con curp.

Proceso sugerido:

Validar que la CURP exista en beneficiarios.

Generar un código aleatorio de 6 dígitos y almacenar un hash temporal del OTP con tiempo de expiración (OTP_EXPIRATION_MINUTES) en memoria o en una tabla auxiliar.

Enviar el código al canal de comunicación disponible (email o teléfono) usando nodemailer o un servicio SMS.

Respuesta: 200 OK sin cuerpo.

POST /auth/otp/verify

Descripción: verifica el código OTP. Si es válido, genera y devuelve tokens de autenticación.

Cuerpo de petición: JSON con curp y otp.

Proceso sugerido:

Recuperar el hash y la fecha de expiración del OTP asociado a la CURP.

Verificar que el OTP no haya expirado y que el código recibido coincida.

Generar los tokens de autenticación como en /auth/login y devolverlos en la respuesta.

Módulo de perfil de usuario (/me)
GET /me

Descripción: devuelve la información del beneficiario autenticado.

Autenticación: requiere cabecera Authorization. Un middleware debe decodificar el JWT, obtener el beneficiarioId y buscar en la tabla beneficiarios los campos: id, nombre, apellidos, curp, email, municipio, y telefono.

Respuesta: objeto JSON con los datos del perfil.

Módulo de catálogo (/catalog)
GET /catalog

Descripción: devuelve una lista de comercios y sus descuentos. Este endpoint puede ser público; si el usuario está autenticado se puede personalizar la respuesta.

Parámetros de consulta (opcionales):

q: cadena para búsqueda textual por nombre de comercio.

categoria: filtrar por categoría de comercio.

municipio: filtrar por municipio.

page: número de página (por defecto 1).

pageSize: tamaño de página (por defecto 10 o 20).

Proceso sugerido: realizar una consulta con JOIN entre merchants y discounts, aplicar filtros y paginación, y devolver un objeto JSON con items, total, page, pageSize y totalPages.

Módulo de registro (/register)
POST /register

Descripción: procesa una solicitud de registro de un nuevo beneficiario. Se espera que el cliente envíe datos personales y tres documentos adjuntos (INE, comprobante de domicilio y CURP digitalizada) como multipart/form-data.

Campos esperados:

nombres, apellidos, fechaNacimiento (formato DD/MM/AAAA), curp, colonia, password.

Archivos ine, comprobante y curpDoc (formatos PDF/JPG/PNG). Se recomienda almacenar los archivos en un directorio uploads/ y guardar sus rutas en la base de datos.

Proceso sugerido:

Validar que la CURP no exista previamente en beneficiarios. Si ya existe, responder con 400 Bad Request.

Crear un registro en beneficiarios con los datos proporcionados.

Generar un hash de la contraseña usando bcrypt.hash y crear un registro en auth_users vinculando con beneficiario_id.

Guardar las rutas de los archivos subidos. Se pueden añadir columnas adicionales para las rutas en la tabla beneficiarios o una tabla separada.

Devolver un estado 201 Created o 202 Accepted con un mensaje indicando que la solicitud está en proceso de validación.

Endpoint adicional: verificación de CURP

Para mejorar la experiencia de registro se propone un endpoint adicional que verifique si una CURP ya está registrada en la base de datos. La ruta puede ser POST /curp/check.

Descripción: recibe una CURP, busca en la tabla beneficiarios y devuelve un indicador de existencia. Si no se encuentra, devuelve una URL de registro.

Cuerpo de petición: JSON { "curp": "string" }.

Respuesta:

Si la CURP existe: { "exists": 1 }.

Si no existe: { "exists": 0, "redirectUrl": "https://grand-zuccutto-8d6b4e.netlify.app/registro" }.

Autorización y middleware

Crea un middleware de autenticación que lea la cabecera Authorization, extraiga el token, verifique su firma con JWT_SECRET y, si es válido, agregue el objeto req.user con los identificadores del usuario. Este middleware debe aplicarse a las rutas protegidas (/auth/logout, /auth/otp/send, /auth/otp/verify, /me).

Envío de códigos OTP

Los códigos de un solo uso deben ser aleatorios y tener un tiempo de expiración limitado (por ejemplo, 10 minutos). Puedes generar un código de 6 dígitos usando crypto.randomInt(100000, 999999). Almacenarlo junto con un sello de tiempo y la CURP asociada en una tabla otp_codes(curp, otp_hash, expires_at) o en memoria si solo se trata de pruebas. Para comparar el OTP recibido utiliza bcrypt.compare o una comparación constante. Cuando el código haya expirado debe eliminarse. Una vez verificado el OTP, borra el registro y emite los tokens JWT.

Seguridad y buenas prácticas

Nunca almacenes contraseñas en texto plano; utiliza hashes con sal (bcrypt) y define un factor de costo razonable (por ejemplo, 10 rondas).

Protege la clave de firma de JWT (JWT_SECRET) en variables de entorno y rota la clave periódicamente si es necesario.

Valida y normaliza los datos de entrada para evitar inyecciones SQL y otros ataques; utiliza consultas preparadas con mysql2/promise.

Limita el tamaño de los archivos subidos y valida su tipo mime para prevenir cargas maliciosas.

Implementa HTTPS en entornos de producción para asegurar la confidencialidad de los tokens y credenciales.

Ejemplos de uso con cURL

Los siguientes ejemplos suponen que el servidor se ejecuta en http://localhost:8080 y que tienes configurada la variable TOKEN con un token válido.

Autenticación
# Iniciar sesión
curl -X POST http://localhost:8080/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"curp":"CURP123456","password":"secreta"}'

# Cerrar sesión
curl -X POST http://localhost:8080/auth/logout \
  -H "Authorization: Bearer $TOKEN"

# Enviar OTP
curl -X POST http://localhost:8080/auth/otp/send \
  -H 'Content-Type: application/json' \
  -d '{"curp":"CURP123456"}'

# Verificar OTP
curl -X POST http://localhost:8080/auth/otp/verify \
  -H 'Content-Type: application/json' \
  -d '{"curp":"CURP123456","otp":"123456"}'

Perfil de usuario
curl -X GET http://localhost:8080/me \
  -H "Authorization: Bearer $TOKEN"

Catálogo
curl -X GET 'http://localhost:8080/catalog?q=helado&municipio=San%20Luis&page=1&pageSize=10'

Verificación de CURP
curl -X POST http://localhost:8080/curp/check \
  -H 'Content-Type: application/json' \
  -d '{"curp":"CURP123456"}'

Registro de usuario
curl -X POST http://localhost:8080/register \
  -H "Content-Type: multipart/form-data" \
  -F nombres=Juan \
  -F apellidos=Pérez \
  -F fechaNacimiento=01/01/2000 \
  -F curp=CURP123456 \
  -F colonia=Centro \
  -F password=mipassword \
  -F ine=@/ruta/al/ine.pdf \
  -F comprobante=@/ruta/al/comprobante.pdf \
  -F curpDoc=@/ruta/al/curp.pdf


Este README proporciona una visión integral de la API necesaria para la App Tarjeta Joven. Sírvelo como punto de partida para implementar el backend utilizando las tecnologías y prácticas recomendadas.
