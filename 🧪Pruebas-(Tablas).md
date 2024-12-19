# TRABAJO TEÓRICO PARTE 1

### Identificación de variables para probar el método de interés

1. **Edad**:
   - **Uso en el método**: Se calcula con `LocalDate.now().getYear() - fechaNacimiento.getYear()` y se verifica si es menor de 18.
   - **Variable relevante**: `fechaNacimiento`.

2. **Titulación**:
   - **Uso en el método**: Se verifica si es `"Máster"` o `"Doctorado"`.
   - **Variable relevante**: `titulacion`.

3. **Nacionalidad**:
   - **Uso en el método**: Se verifica si es `"España"`, `"Francia"` o `"Alemania"`.
   - **Variable relevante**: `nacionalidad`.

4. **Número de Teléfono**:
   - **Uso en el método**: Validado con una expresión regular `\d{9}`.
   - **Variable relevante**: `numeroTelefono`.

5. **Correo Electrónico**:
   - **Uso en el método**: Validado con una expresión regular.
   - **Variable relevante**: `correoElectronico`.

---

### Valores de prueba para cada variable

#### Edad
- **Técnica aplicada**: Valores límite.
- **Dominio de entrada**: Edad calculada a partir de `fechaNacimiento`.
- **Valores seleccionados**:
  - Menores de edad: `17` (límite inferior).
  - Justo en el límite: `18`.
  - Adultos jóvenes: `25` (límite superior).
  - Más allá del límite: `26`.

**Valores finales**: `{17, 18, 25, 26}`.

#### Titulación
- **Técnica aplicada**: Clases de Equivalencia.
- **Dominio de entrada**: String.
- **Clases válidas**:
  - `"Máster"`.
  - `"Doctorado"`.
- **Clases inválidas**:
  - `"Licenciatura"` (otra titulación).
  - `null` (valor nulo).
  - `""` (cadena vacía).
  - `"master"` (variación en minúsculas).

**Valores finales**: `{"Máster", "Doctorado", "Licenciatura", null, "", "master"}`.

#### Nacionalidad
- **Técnica aplicada**: Clases de Equivalencia y Conjetura de Errores.
- **Dominio de entrada**: String.
- **Clases válidas**:
  - `"España"`.
  - `"Francia"`.
  - `"Alemania"`.
- **Clases inválidas**:
  - `"Italia"` (otra nacionalidad).
  - `null` (valor nulo).
  - `""` (cadena vacía).
  - `"espana"` (variación en minúsculas).

**Valores finales**: `{"España", "Francia", "Alemania", "Italia", null, "", "espana"}`.

#### Número de Teléfono
- **Técnica aplicada**: Clases de Equivalencia y Conjetura de Errores.
- **Dominio de entrada**: String.
- **Clases válidas**:
  - Cadena de 9 dígitos: `"123456789"`.
- **Clases inválidas**:
  - `null` (valor nulo).
  - `""` (cadena vacía).
  - `"12345"` (longitud corta).
  - `"1234567890"` (longitud larga).
  - `"abcdefghij"` (caracteres no numéricos).

**Valores finales**: `{"123456789", null, "", "12345", "1234567890", "abcdefghij"}`.

#### Correo Electrónico
- **Técnica aplicada**: Clases de Equivalencia y Conjetura de Errores.
- **Dominio de entrada**: String.
- **Clases válidas**:
  - Formato estándar: `"test@example.com"`.
  - Variaciones válidas: `"user.name+tag@domain.co"`.
- **Clases inválidas**:
  - `null` (valor nulo).
  - `""` (cadena vacía).
  - `"invalid-email@"` (sin dominio).
  - `"@example.com"` (sin usuario).
  - `"user@.com"` (sin nombre de dominio).

**Valores finales**: `{"test@example.com", "user.name+tag@domain.co", null, "", "invalid-email@", "@example.com", "user@.com"}`.

---

### Combinatoria: Número máximo de casos de prueba

| Variable            | Valores de Prueba                                      | Cantidad |
|---------------------|-------------------------------------------------------|----------|
| **Edad**            | `{17, 18, 25, 26}`                                    | 4        |
| **Titulación**      | `{"Máster", "Doctorado", "Licenciatura", null, "", "master"}` | 6        |
| **Nacionalidad**    | `{"España", "Francia", "Alemania", "Italia", null, "", "espana"}` | 7        |
| **Número Teléfono** | `{"123456789", null, "", "12345", "1234567890", "abcdefghij"}` | 6        |
| **Correo Electrónico** | `{"test@example.com", "user.name+tag@domain.co", null, "", "invalid-email@", "@example.com", "user@.com"}` | 7        |

**Cálculo total**: `4 × 6 × 7 × 6 × 7 = 7056` casos.

---

### Conjunto de casos de prueba: Each Use

#### Valores seleccionados por variable:
- **Edad**: `{17, 18, 25, 26}`
- **Titulación**: `{"Máster", "Doctorado", "Licenciatura", null, "", "master"}`
- **Nacionalidad**: `{"España", "Francia", "Alemania", "Italia", null, "", "espana"}`
- **Número Teléfono**: `{"123456789", null, "", "12345", "1234567890", "abcdefghij"}`
- **Correo Electrónico**: `{"test@example.com", "user.name+tag@domain.co", null, "", "invalid-email@", "@example.com", "user@.com"}`

#### Casos de prueba:

| Caso  | Edad | Titulación | Nacionalidad | Número Teléfono | Correo Electrónico   |
|-------|------|------------|--------------|------------------|-----------------------|
| 1     | 17   | Máster     | España       | 123456789        | test@example.com      |
| 2     | 18   | Doctorado  | Francia      | null             | user.name+tag@domain.co |
| 3     | 25   | Licenciatura | Alemania   | ""               | null                  |
| 4     | 26   | null       | Italia       | 12345            | ""                    |
| 5     | 18   | ""         | null         | 1234567890       | invalid-email@        |
| 6     | 17   | master     | espana       | abcdefghij       | @example.com          |
| 7     | 25   | Máster     | Francia      | 12345            | user@.com             |

---
