**Arquitectura adoptada:**

La solución adopta una arquitectura monolítica en capas basada en el marco ABP Framework (Application Layered).

_Características principales:_
* Presentación (UI): Desarrollada en Angular, responsable de la interfaz gráfica e interacción con el usuario.  
* API REST / Host (HttpApi/Host): Expone los controladores e hipervínculos para comunicar el frontend con el backend mediante HTTP/JSON.  
* Aplicación (Application): Coordina los casos de uso del sistema, realiza validaciones de entrada, maneja la seguridad y expone DTOs sin contener lógica de negocio pura. 
* Dominio (Domain): Alberga las entidades, agregados, objetos de valor, servicios de dominio y las interfaces de los repositorios. Es el corazón del sistema y no depende de la infraestructura.  
* Infraestructura (EntityFrameworkCore): Implementa el acceso a datos y la persistencia relacional en SQL Server utilizando Entity Framework Core. 
* Integración Externa: Detrás de un servicio propio en el backend se encuentra la comunicación con la API de Open Food Facts v3.

_Evaluaciones de la arquitectura:_
* Ventaja principal: Ofrece menor complejidad operativa para desarrollar, probar y desplegar durante el desarrollo de la cursada, evitando la sobrecarga de mantener microservicios o infraestructura distribuida.  
* Riesgo principal: Posible acoplamiento interno si no se respetan rigurosamente los límites y responsabilidades entre capas (por ejemplo, invocar lógica de persistencia directamente desde los controladores o capa de aplicación).  

Diagrama UML
```mermaid
flowchart TD
    subgraph Cliente["Cliente (Navegador)"]
        UI["Angular UI"]
    end

    subgraph Backend["Backend (ASP.NET Core / ABP)"]
        Host["HttpApi.Host"]
        App["Application Layer"]
        Domain["Domain Layer"]
        EFCore["EntityFrameworkCore Layer"]
    end

    DB[("SQL Server DB")]
    OFF["Open Food Facts API v3"]

    UI -->|HTTPS / JSON| Host
    Host -->|Casos de uso| App
    App -->|Lógica de negocio| Domain
    App -->|Persistencia| EFCore
    EFCore -.->|Implementa IRepository| Domain
    EFCore -->|SQL| DB
    Domain -->|HTTP REST| OFF
```

Diagrama UML de despliegue conceptual

```mermaid
flowchart LR
    subgraph Dispositivo["Dispositivo / Navegador del Usuario"]
        subgraph Navegador["Navegador Web"]
            SPA["Aplicación Single Page (Angular)"]
        end
    end

    subgraph ServidorApp["Servidor de Aplicaciones"]
        subgraph EntornoNet["Entorno .NET Core / ABP"]
            API["API Service (ASP.NET Core)"]
        end
    end

    subgraph ServidorBD["Servidor de Base de Datos"]
        SqlDB[("SQL Server DB")]
    end

    subgraph ServidorExt["Servicios Externos (Terceros)"]
        subgraph OFFCloud["Open Food Facts Cloud"]
            OFF_API["Open Food Facts API"]
        end
    end

    SPA -->|HTTPS REST / JSON| API
    API -->|Conexión SQL / TCP| SqlDB
    API -->|HTTPS REST| OFF_API
```