# Definición de flujo de trabajo

A continuación se evidencia el flujo de trabajo elegido por el equipo, además de los acuerdos para gestionar estos flujos.


## Repositorios
| Nombre   | Ubicación (url/directorio)                                                           | Propósito                                                                          |
|----------|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Wiki | https://github.com/Miso-Code/sportapp | Repositorio que contiene todo lo relacionado con la documentación del proyecto  |
| Móvil | https://github.com/Miso-Code/sportapp-mobile | Repositorio que contiene todo lo relacionado con el proyecto para la aplicación móvil  |
| Web | https://github.com/Miso-Code/sportapp-web | Repositorio que contiene todo lo relacionado con el proyecto para la aplicación web  |

## Ramas
| Nombre rama  | Propósito                                                                                |
|--------------|------------------------------------------------------------------------------------------|
| main         | Esta rama contiene el paquete de funcionalidades entregadas al cliente.                  |
| develop      | En esta rama se integran los cambios desarrollados en cada feature.                      |
| feature/\<hu\> | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |
| bugfix/\<name\> | Cada rama que contiene arreglos a los errores que se puedan encontrar después de que la historia haya sido trabajada. |
| refactor/\<name\> | Cada rama que contiene refactors hechos al código para su mejora. |

## Flujo


![Untitled Diagram drawio](https://user-images.githubusercontent.com/17348387/218222799-0d5abc4a-54f9-4bd1-9daf-ec81b87fb5c0.png)


## Acuerdos

| Acción             | Quién            | Cuándo                  |Dónde                    |
|--------------------|------------------|-------------------------|-------------------------|  
| Crear branch feature/\<hu\> | Encargado del feature | Cuando se requiera realizar un feature, se creará la rama feature/\<hu\> basándose en la rama develop | En el repositorio |
| Crear branch bugfix/\<name\> | Encargado del bugfix | Cuando se requiera realizar un bugfix, se creará la rama bugfix/\<name\> basándose en la rama develop | En el repositorio |
| Crear branch refactor/\<name\> | Encargado del refactor | Cuando se requiera realizar un refactor/edit al código, se creará la rama refactor/\<name\> basándose en la rama develop | En el repositorio |
| Nuevo release | Encargado de la historia de release | Cuando se cumpla el milestone para realizar un release (objetivo) | En el repositorio. Se creará un nuevo Pull Request de develop a main. |