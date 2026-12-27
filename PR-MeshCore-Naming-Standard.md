# Propuesta: Estándar de nombres para repetidores y room servers MeshCore en Puerto Rico y las Islas Vírgenes Estadounidenses

**Versión:** borrador 0.2
**Basado en:** el Naming Standard v2.1 de Denver MeshCore (https://denvermc.netlify.app/guides/naming-standard), adaptado a Puerto Rico.

## Por qué

- Los nombres consistentes permiten identificar un repetidor de un vistazo: dónde está, qué rol tiene y cuál es su clave.
- Incluir los primeros caracteres de la clave pública en el nombre ayuda a detectar colisiones de prefijo entre repetidores.
- Un patrón común facilita mapas, analizadores y coordinación entre operadores.

## Patrón

```
[REGIÓN]-[CIUDAD]-[LUGAR]-[TIPO]-[PUBKEY]
```

Máximo: **23 caracteres**.

## Componentes

### REGIÓN (obligatorio)

Código IATA del aeropuerto comercial más cercano.

| Código | Zona aproximada |
|--------|-----------------|
| SJU | Área metro, norte y este de Puerto Rico |
| BQN | Noroeste (Aguadilla) |
| MAZ | Oeste (Mayagüez) |
| PSE | Sur y centro (Ponce) |
| RVR | Este (Ceiba) |
| CPX | Culebra |
| VQS | Vieques |
| STT | St. Thomas y St. John |
| STX | St. Croix |

RVR es el identificador FAA del aeropuerto José Aponte de la Torre en Ceiba (IATA: NRR, ICAO: TJRV). Es una excepción deliberada a la regla de usar el código IATA.

La región configurada en el repetidor debe coincidir con este código. El comando exacto debe verificarse en la documentación oficial de MeshCore antes de publicarlo.

El aeropuerto de Isla Grande (SIG) no se incluye, para mantener corta la lista. San Juan usa SJU. Las islas menores (Mona, Desecheo, Caja de Muertos y otras) se agrupan con la zona más cercana por ahora.

### CIUDAD (opcional)

De 1 a 5 letras. Se puede omitir si el lugar ya identifica el sitio.

Códigos sugeridos: `SJ` (San Juan), `BAY` (Bayamón), `CAG` (Caguas), `PON` (Ponce), `MAY` (Mayagüez), `AGU` (Aguadilla), `ARE` (Arecibo), `JYA` (Jayuya), `JUN` (Juncos), `RGR` (Río Grande).

**St. John:** no tiene aeropuerto y comparte STT con St. Thomas. Como el nombre no lleva un segmento de isla, la propuesta es hacer obligatorio CIUDAD en la región STT y reservar un código para St. John (por ejemplo `CRB`, Cruz Bay). Evitar `SJ`, que es San Juan. Los códigos de USVI están por definir.

### LUGAR (obligatorio)

De 1 a 5 caracteres: `A-Z`, `a-z`, `0-9` y los símbolos `+ . _ |`. Se permiten mayúsculas y minúsculas para legibilidad.

Ejemplos: `YUNQ` (El Yunque), `CPUNT` (Cerro de Punta), `GUILA` (Monte Guilarte), `MARAV` (Cerro Maravilla), `PEST` (Pico del Este).

### TIPO (obligatorio)

| Código | Descripción |
|--------|-------------|
| RC | Repetidor core: backbone, montaña o torre, con batería de respaldo |
| RD | Repetidor de distribución: conecta el core con el borde, en zona elevada |
| RE | Repetidor edge: azotea o residencial, con corriente de la red |
| RM | Repetidor móvil: vehículo o temporal |
| TS | Room server fijo |
| TM | Room server móvil |
| TR | Room server con repetición activada |

### PUBKEY (obligatorio)

Los primeros 4 caracteres hexadecimales (`0-9`, `A-F`) de la clave pública del nodo. Se conocen después de generar las llaves, por lo que el nombre se define al final.

## Ejemplos

| Nombre | Significado |
|--------|-------------|
| `SJU-RGR-YUNQ-RC-XXXX` | Core en El Yunque, Río Grande |
| `PSE-JYA-CPUNT-RC-XXXX` | Core en Cerro de Punta, Jayuya |
| `SJU-SJ-CASA-RE-XXXX` | Edge residencial en San Juan |
| `SJU-SJ-MYRM-TS-XXXX` | Room server fijo en San Juan |

`XXXX` es un marcador: se sustituye por los 4 caracteres reales de la clave.

## Reglas adicionales

- No usar emojis en nombres de repetidores.
- Configurar la región del repetidor igual a su código IATA.
- Revisar que el prefijo de la clave no esté en uso por otro repetidor antes de desplegar.
- Si hay colisión, regenerar las llaves en lugar de renombrar.

## Puntos a decidir en comunidad

1. Lista oficial de códigos de ciudad y de lugar, incluidos los de USVI.
2. Código reservado para St. John.
3. Dónde se mantiene el registro de nombres y prefijos en uso.
4. Si más adelante se reconsidera SIG o se agregan las islas menores.

## Nota

Los códigos de ciudad y de lugar de este documento son propuestas iniciales, no un estándar establecido. Se esperan correcciones de la comunidad.
