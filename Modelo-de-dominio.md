_Operaciones principales:_
1. Configurar perfil y preferencias alimentarias: Administrar alérgenos e ingredientes a vigilar.  
2. Buscar productos: Consultar información en el catálogo público / Open Food Facts por código de barras o texto, mostrando el detalle completo cuando este disponible.  
3. Guardar producto: Persistir un producto externo en la base interna evitando duplicados por código de barras.  
4. Administrar despensa: Agregar, editar, marcar como consumidos o eliminar ítems con cantidad, unidad, vencimiento y notas.  
5. Verificar advertencias e incompatibilidades: Evaluar coincidencias entre los productos de la despensa/búsqueda y las preferencias configuradas. 
6. Panel de administración: los administradores pueden listar usuarios, modificar roles o deshabilitar cuentas y consultar métricas de uso.

_Diagrama conceptual de clases (DDD)_

```mermaid
classDiagram
    %% Agregado de Preferencias de Usuario
    namespace Aggregate PreferenciaUsuario {
        class PreferenciaUsuario {
            <<AggregateRoot>>
            +Guid IdUsuario
            +string NombreVisible
            +bool MostrarAlertasEnPantalla
        }
        class IngredienteMonitoreado {
            <<ValueObject>>
            +string Nombre
            +string Categoria
        }
    }

    %% Agregado de Catalogo de Productos
    namespace AgregadoProducto {
        class Producto {
            <<AggregateRoot>>
            +Guid Id
            +string Nombre
            +string Marca
+string Categoria
            +string UrlImagen
        }
        class CodigoBarras {
            <<ValueObject>>
            +string Valor
        }
        class InformacionNutricional {
            <<ValueObject>>
            +string NutriScore
            +string GrupoNova
            +List~string~ Ingredientes
            +List~string~ Alergenos
        }
    }

    %% Agregado de Despensa
    namespace AgregadoDespensa {
        class Despensa {
            <<AggregateRoot>>
            +Guid Id
            +Guid IdUsuario
        }
        class ItemDespensa {
            <<Entity>>
            +Guid Id
            +Guid IdProducto
            +bool EstaConsumido
        }
        class Cantidad {
            <<ValueObject>>
            +decimal Monto
            +string Unidad
        }
        class FechaVencimiento {
            <<ValueObject>>
            +DateTime FechaVenc
        }
        class Nota {
            <<ValueObject>>
            +string Texto
        }
    }

    %% Servicios de Dominio
    class VerificacionAlergias {
        <<DomainService>>
    }

    %% Servicios de Aplicacion
    class AplicacionPerfilUsuario {
        <<ApplicationService>>
    }
    class AplicacionCatalogo {
        <<ApplicationService>>
    }
    class AplicacionDespensa {
        <<ApplicationService>>
    }

    %% Repositorios
    class IRepositorioProducto {
        <<Repository>>
    }
    class IRepositorioDespensa {
        <<Repository>>
    }

    %% Relaciones del Dominio
    PreferenciaUsuario "1" *-- "0..*" IngredienteMonitoreado
    Producto "1" *-- "1" CodigoBarras
    Producto "1" *-- "1" InformacionNutricional
    Despensa "1" *-- "0..*" ItemDespensa
    ItemDespensa "1" *-- "1" Cantidad
    ItemDespensa "1" *-- "0..1" FechaVencimiento
    ItemDespensa "1" *-- "0..1" Nota
```
_Invariantes del dominio:_
1. Unicidad de código de barras: Un producto registrado internamente se identifica de manera única por su código de barras externo; no pueden existir dos productos guardados con el mismo código.  
2. Aislamiento de despensa: Cada despensa e ítem pertenece a un único usuario; ningún usuario puede consultar o modificar la despensa de otro.  
3. Consistencia de cantidades: La cantidad asociada a un ítem de la despensa no puede ser un valor negativo.  
4. Verificabilidad de advertencias: Una advertencia solo se genera con información disponible del producto. Si faltan ingredientes o alérgenos en la fuente externa, el resultado debe indicarse como no verificable. 
5. Ciclo de vida de un ítem: un producto consumido no se elimina automáticamente de la base de datos. Se debe decidir si eliminarlo definitivamente o si lo desea conservar como historial de consumo. 
6. Datos no disponibles: el sistema nunca inventa datos. Si Open Food Facts no tiene información sobre ingredientes o alérgenos, la pantalla debe mostrar "No disponible".

### Descripción de los Aggregates identificados

**AggregatePreferenciaUsuario**
- Gestiona las preferencias alimentarias de cada usuario.
- Permite definir ingredientes a monitorear y configurar la visualización de alertas.

**AgregadoProducto**
- Representa los productos consultados en Open Food Facts y almacenados internamente.
- Garantiza la identificación única mediante el código de barras y concentra la información nutricional asociada.

**AgregadoDespensa**
- Gestiona los ítems almacenados por cada usuario en su despensa.
- Controla cantidades, fechas de vencimiento, notas y estado de consumo de los productos.