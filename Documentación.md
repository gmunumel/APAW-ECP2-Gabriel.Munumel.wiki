# Introducción
> Gestión de los taxis de una ciudad dado sus conductores y los vehículos
>
>Esta aplicación permitirá tener un registro centralizado de los conductores de taxis y sus vehículos para una ciudad.

## Entities
A continuación presentamos el diagrama de clases del paquete de entidades:  
![api-architecture-simulation-theme-entities](https://github.com/miw-upm/APAW-api-themes/blob/develop/docs/api-architecture-simulation-theme-entities.png)

# API Rest
## Crear un nuevo conductor `POST /drivers` 
> Admite varias veces la misma referencia y teléfono, pero no llamadas sin referencia o con referencia vacía. El teléfono puede ser vacío.

Ejemplo: `POST /drivers  {1234XYZ:666666666}`

 Entrada | Respuesta | Respuesta sin tema
--|--|--
`reference: String` Referencia del conductor <br> `phone: String` Teléfono del conductor | `CREATED (201)` | `BAD_REQUEST(400)`<br> `{"error":"ReferenceFieldInvalidException"}`<br> `{"error":"PhoneFieldInvalidException"}`

## Obtiene el detalle de un conductor `GET /drivers/{id}`
> Consulta los conductores por `id`. El `id` debe pertenecer a un conductor y debe ser un entero.
  
Ejemplo: `GET /drivers/2`

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200) {"id":2,"referencia":"1234XYZ","phone":"666666666"}` | `BAD_REQUEST(400)`<br> `{"error":"DriverIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

## Actualización de la información de un conductor `PATCH /drivers/{id}`  
> Admite varias veces la misma referencia y teléfono. No admite referencia vacía. Pero el teléfono puede ser vacío. En caso de ser vacío se actualiza a vacío el valor. Por ejemplo, para el cuerpo `{1234XYZ:}` como no se específica el teléfono entonces se actualiza en vacío. Si se tiene el cuerpo `{1234XYZ}` no se modifica el teléfono dado que no se define. 

Ejemplo: `PATCH /drivers/2  {1234XYZ:666666666}` 

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200)` | `BAD_REQUEST(400)`<br> `{"error":"ReferenceFieldInvalidException"}`<br> `{"error":"PhoneFieldInvalidException"}`

## Lista de los votos de un tema `GET /themes/{id}/votes`  
Ejemplo: `GET /themes/2/votes`

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200) {{"id":2,"name":"Informática"},[3,5,7]}}` | `BAD_REQUEST(400)`<br> `{"error":"ThemeIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`

## Vota un tema `POST /votes`  
Ejemplo: `POST /votes  {1:4}`

Entrada | Respuesta | Respuesta si<br>_themeId_ no existe<br>_vote_<0 o _vote_>10
--|--|--
`themeId: int` id del tema <br>`vote: int` voto | `CREATED (201)`|`BAD_REQUEST(400)`<br> `{"error":"ThemeIdNotFoundException"}`<br>` {"error":"VoteInvalidException"}`

## Lista de los votos `GET /votes`  

Parámetros| Respuesta 
--|--
-- | `OK (200) [{"themeName":"Informática","voteValue":3},{"themeName":"Ocio","voteValue":10}]`