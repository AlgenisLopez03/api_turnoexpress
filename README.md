<h1>Gestor de Turnos</h1>
<p>
    La aplicación <strong>Gestor de Turnos</strong> se compone de dos componentes principales: 
    la interfaz de usuario (Front-end) y la lógica del negocio (Back-end). Este sistema está diseñado 
    para gestionar citas, usuarios, establecimientos, empleados y servicios, ofreciendo una solución 
    eficiente y adaptable.
</p>

<h2>Componentes del Sistema</h2>

<h3>1. Front-end</h3>
<p>
    <strong>Web</strong>: Implementado con <code>React.js</code> para la interfaz de usuario en navegadores. 
    Esto proporciona una experiencia de usuario moderna, rápida y adaptable.
</p>
<p>
    <strong>Móvil</strong>: Desarrollado en <code>Flutter</code> para garantizar que la aplicación sea accesible 
    desde dispositivos móviles, con una interfaz coherente en distintas plataformas.
</p>

<h3>2. Back-end</h3>
<p>
    Desarrollado en <code>C#</code> utilizando <code>.NET 8 API</code>, el back-end maneja toda la lógica del negocio 
    y la gestión de datos. Utiliza una arquitectura basada en servicios, lo que asegura una estructura modular 
    y escalable.
</p>

<h3>Base de Datos</h3>
<p>
    Se emplea una base de datos relacional que almacena toda la información clave, como:
</p>
<ul>
    <li>Usuarios</li>
    <li>Establecimientos</li>
    <li>Servicios</li>
    <li>Empleados</li>
    <li>Citas</li>
</ul>
<p>
    La estructura está optimizada para gestionar de manera eficiente las relaciones entre estas entidades.
</p>

<h2>Justificación de la Propuesta</h2>
<p>
    La solución fue elegida debido a su capacidad para integrar un sistema de gestión de citas completo, que puede ser 
    usado en diversas plataformas. Las tecnologías empleadas proporcionan varias ventajas:
</p>
<ul>
    <li><code>React.js</code> y <code>Flutter</code> permiten un desarrollo ágil y adaptable a distintos dispositivos.</li>
    <li><code>.NET 8 API</code> ofrece un rendimiento robusto, confiable y escalable, asegurando que la aplicación pueda 
        crecer sin comprometer el rendimiento.</li>
    <li>La base de datos relacional garantiza que las relaciones entre los usuarios, servicios y citas se gestionen de 
        manera eficiente, proporcionando datos actualizados en todo momento.</li>
</ul>

<h2>Tecnologías Utilizadas</h2>
<ul>
    <li>React.js</li>
    <li>Flutter</li>
    <li>.NET 8 API</li>
    <li>C#</li>
    <li>SQL Server (Base de datos relacional)</li>
</ul>



Video Demostrativo del Back-end

Puedes ver una demostración del back-end de la aplicación en el siguiente video:
![image](https://github.com/user-attachments/assets/2c46ef91-c569-4bd7-99eb-29f66e304853)


https://github.com/user-attachments/assets/2ad4d0ad-9898-4fea-acde-42f6236d3c7b

## Configuración

Las credenciales no se guardan en el repositorio. Antes de ejecutar la API, configura la cadena de conexión y la clave JWT con *user secrets* o variables de entorno:

```bash
cd src/Presentation/GestorDeTurnos.API
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:GDTConnection" "<tu cadena de conexión>"
dotnet user-secrets set "ConnectionStrings:GDTIdentityConnection" "<tu cadena de conexión>"
dotnet user-secrets set "JwtConfig:Key" "<clave secreta de 32 caracteres o más>"
```

En desarrollo, `appsettings.Development.json` usa SQL Server LocalDB.
