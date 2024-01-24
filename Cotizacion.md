# Cotización Premier Fitnes Club App

![image](https://github.com/Premier-Fitness-Club/.github/assets/7370358/ce8107cf-3193-49df-a71a-6a645714d001)

Antes de iniciar la cotización el equipo de Servisofts realizó un breve investigación para la integracion con el Sistema Premier. Puedes verla [Aquí](Investigacion)

Tambien le recordamos que todas las imágenes y el diseño que ve en esta presentación serán modificados y mejorados en el desarrollo de la app.

## Módulos

- Diseño de ventanas. `*`
- Usuarios. `*` 
- Sucursales. `*`
- Servicios y paquetes. `*`
- PagoQR GanaNet. `*`
- Asistencias.
- Historial de desarrollo físico.
- Rutinas.


( Los módulos con `*` son requeridos para el funcionamiento de la app )





## Características de la aplicación.

### Ingreso a la app.
Al abrir la aplicación, los usuarios son recibidos por una pantalla de inicio (splash screen) que generalmente muestra el logo o el nombre de la app. Esta pantalla sirve como una introducción visual mientras se cargan los recursos necesarios para la aplicación. El splash screen suele ser minimalista y está diseñado para mantener la atención del usuario durante el breve tiempo de carga.

![ezgif-2-9747031a8d](https://github.com/Premier-Fitness-Club/.github/assets/35882906/644f8649-288a-4a51-a702-676860121829)

### Pantalla Principal.
Es la primer pantalla de la aplicación luego de la carga. Esta pantalla cambiará su forma según el estado y los roles de cada usuario.

![Screenshot from 2024-01-23 22-29-08](https://github.com/Premier-Fitness-Club/.github/assets/7370358/06eed429-240c-45ac-b8d4-712608acbbc7)


### Inicio de sesión.
Los usuarios suelen ser dirigidos a una pantalla de inicio de sesión o registro. Aquí, pueden ingresar utilizando su correo electrónico, número de teléfono o mediante integraciones con redes sociales como Facebook, Google, etc. Para los usuarios que ya tienen una cuenta, la opción de iniciar sesión estará disponible, mientras que los nuevos usuarios pueden registrarse.

### Registro.
Se obtiene toda la información necesaria de la manera más simple para el usuario.

![ezgif-2-94afb98963](https://github.com/Premier-Fitness-Club/.github/assets/35882906/eacfe157-55e7-4c1a-a86e-a09310e75e87)
![ezgif-2-05531bab54](https://github.com/Premier-Fitness-Club/.github/assets/35882906/19d854b3-9b7c-4277-a467-640da4e028b0)

### Lista de servicios con precios. ( integración sistema premier )
Se refiere a una sección o funcionalidad donde se detallan los diferentes niveles de suscripción o paquetes de servicios que ofrece la aplicación, junto con sus respectivos precios. Esta lista es crucial para que los usuarios comprendan qué pueden obtener a cambio de su pago y para ayudarles a elegir el plan que mejor se adapte a sus necesidades. 

### Lista de sucursales ( integración sistema premier )
Se refiere a una sección donde se muestran todas las ubicaciones físicas o puntos de contacto de una empresa o servicio. Esta lista es especialmente importante para negocios que tienen presencia en múltiples lugares.

![Screenshot from 2024-01-23 22-29-57](https://github.com/Premier-Fitness-Club/.github/assets/7370358/79b456dc-e938-42f0-95ba-3184d3b76bd9)


### Lista de publicidad.
Inventario o catálogo de espacios o formatos publicitarios disponibles para que los anunciantes los utilicen. Esta lista es crucial para las empresas o individuos que buscan promocionar sus productos o servicios a través de la plataforma. 

### Realizar registro de una compra ( integración sistema premier ).

![Screenshot from 2024-01-23 22-37-22](https://github.com/Premier-Fitness-Club/.github/assets/7370358/da2e7586-21d8-4689-99e2-a00490135e17)



### Generar QR con el banco ganadero ( integración con gananet ).
Genera un código QR que esté vinculado a una cuenta bancaria, el proceso implica el uso de una integración con el banco. 
Recuerde, el dinero pagado en este QR irá directamente a la cuenta del Gimnasio Premier y Registrará automáticamente una venta, para habilitar al cliente.


![Screenshot from 2024-01-23 22-35-44](https://github.com/Premier-Fitness-Club/.github/assets/7370358/30f2d211-d7b6-4ba8-b2b5-5aae45a66a92)

![Screenshot from 2024-01-23 22-49-37](https://github.com/Premier-Fitness-Club/.github/assets/7370358/ba2f7022-3ec0-4235-8f15-cdf7133a6ba9)


### Notificaciones dinámicas.
Las aplicaciones suelen solicitar permiso para enviar notificaciones push. Esto permite a la aplicación alertar a los usuarios sobre nuevas características, mensajes, actualizaciones o cualquier otra información relevante incluso cuando no están activamente usando la app. Incluyendo la opción de paramétrizar tipos de notificaciones a un sector específico de clientes.



## Tiempo y precios

La aplicación tiene un costo de `$us 10.000` divididos en 5 etapas, un pago por etapa.

Cada etapa demora aproximadamente 1 mes.

La pasarela tiene un costo de 1% por cada venta exitosa.

### Primer etapa

- Se inicia el diseño de la app.
- Todo el código generado para el funcionamiento de esta app podrá encontrarlo en este mismo repositorio.
- Se realiza la integración con el sistema Premier (Robot Servisofts).
- Se inicia la gestión con el banco Ganadero.

`$us. 2.000`

### Segunda etapa

- Desarrollo del Inicio de la app y registro de usuario.
- Se realiza el CI/CD para subir a las tiendas.
- Creación de plataforma de rutinas con videos.


`$us. 2.000`

### Tercer etapa

- Se finaliza la integración con el qr.
- Se consume la API para registrar la compra de paquetes en el sistema Premier.
- Se realiza el calendario de asistencias consumiendo la api del sistema Premier.


`$us. 2.000`

### Cuarta etapa

- Inicio del testing, en esta etapa tanto Servisofts como Premier deberán realizar diferentes pruebas hasta que la aplicación funcione correctamente.

`$us. 2.000`


### Quinta etapa

- Finalización del proyecto e inicio de la garantía de 3 meses.
- Se enviá la app a los servidores de Premier.
- La garantía la brindamos para ayudar al Gimnacio a arrancar con la app, ya que siempre es necesario adecuaciones Post pase a producción.

`$us. 2.000`


## Descripción detallada de cada módulo:

1. **Diseño de Ventanas** *(Requerido)*:
   - Este módulo se enfoca en la interfaz de usuario de la aplicación. Incluye el diseño y la disposición de las ventanas, menús, y elementos interactivos para asegurar una experiencia de usuario intuitiva y atractiva. 
   - Es esencial para la accesibilidad y la facilidad de uso, impactando directamente en cómo los usuarios interactúan con la aplicación.

2. **Usuarios** *(Requerido)*:
   - Gestiona la información y las cuentas de los usuarios del gimnasio. Esto incluye el registro de nuevos miembros, la administración de perfiles de usuario, la asignación de roles (como miembro, entrenador, administrador), y el seguimiento de la actividad de los usuarios.
   - Es fundamental para personalizar la experiencia del usuario y para la seguridad de los datos.

3. **Sucursales** *(Requerido)*:
   - Si el gimnasio opera en múltiples ubicaciones, este módulo ayuda a gestionar cada sucursal. Puede incluir detalles como la dirección, los horarios de operación, el personal asignado a cada sucursal, y los servicios disponibles en cada lugar.
   - Es crucial para la administración eficiente de múltiples ubicaciones y para ofrecer a los usuarios información relevante sobre cada sucursal.

4. **Servicios y Paquetes** *(Requerido)*:
   - Este módulo permite la creación y gestión de los diferentes servicios y paquetes que ofrece el gimnasio, como clases de fitness, entrenamiento personal, acceso a instalaciones especiales, etc. 
   - Facilita a los usuarios la compra y reserva de estos servicios, y es esencial para la gestión de ingresos del gimnasio.

5. **PagoQR GanaNet** *(Requerido)*:
   - Proporciona una solución de pago integrada que permite a los usuarios realizar pagos mediante códigos QR, probablemente a través de una pasarela de pago o un sistema bancario específico.
   - Este módulo es importante para simplificar las transacciones financieras y mejorar la experiencia de pago del cliente.

6. **Asistencias**:
   - Registra y monitorea la asistencia de los miembros a las instalaciones del gimnasio o a clases específicas. Puede incluir el seguimiento de entradas y salidas, así como la integración con sistemas de acceso.
   - Es útil para mantener registros de asistencia y para la planificación de recursos y personal.

7. **Historial de Desarrollo Físico**:
   - Permite a los usuarios y a sus entrenadores hacer seguimiento del progreso físico, incluyendo medidas como el peso, la masa muscular, el porcentaje de grasa corporal, y otros indicadores de salud y fitness.
   - Es una herramienta clave para motivar a los usuarios y para ajustar programas de entrenamiento y dietas.

8. **Rutinas**:
   - Este módulo facilita la creación, gestión y seguimiento de rutinas de ejercicio personalizadas para los usuarios. Puede incluir recomendaciones de ejercicios, vídeos instructivos, y la capacidad de ajustar las rutinas según el progreso del usuario.
   - Esencial para proporcionar una experiencia de entrenamiento personalizada y efectiva.

Cada uno de estos módulos juega un papel importante en el funcionamiento integral de una aplicación de gimnasio, asegurando que tanto los administradores como los usuarios tengan una experiencia completa y eficiente. Los módulos marcados como requeridos son cruciales para las operaciones básicas y el funcionamiento de la aplicación.

## Inicio de desarrollo.

### Para iniciar con la Primer etapa, depositar el monto en esta cuenta.

![QR_20240123_232319](https://github.com/Premier-Fitness-Club/.github/assets/35882906/96aec68a-dd61-4b38-a5ab-daf2e866a09d)

Servisofts Srl.