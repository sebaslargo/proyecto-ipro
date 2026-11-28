# NutriFit

Aplicación de escritorio en Python que calcula las calorías diarias que necesita una persona según sus datos y su objetivo, y le permite llevar el control de lo que come durante el día. Solo se puede usar después de iniciar sesión con una cuenta de Gmail.

Proyecto Final de IPRO 66 (2026-2), Escuela Colombiana de Ingeniería Julio Garavito.

## Integrantes

- Alejandro Sánchez
- Freddy Pineda
- Sebastián Largo

## Qué hace

- **Guía inicial:** antes de entrar, muestra las reglas para llenar los datos sin errores.
- **Registro e inicio de sesión:** solo con correo Gmail (`@gmail.com`). Sin sesión activa no se puede entrar al apartado de calorías.
- **Calculadora de calorías:** calcula el metabolismo basal (fórmula de Mifflin-St Jeor), el gasto diario, la meta según el objetivo y los macronutrientes (proteína, carbohidratos y grasa).
- **Registro de comidas:** suma las calorías del día, muestra "consumido / meta" con una barra de progreso y avisa en rojo si el usuario se pasa de la meta.
- **Cerrar sesión:** borra la sesión activa y las comidas del día, y regresa al login.

## Requisitos

- Python 3.10 o superior
- La librería `customtkinter`

## Cómo ejecutarlo

```bash
pip install customtkinter
python nutrifit.py
```

La primera vez no hay usuarios: en la pantalla de login entra a la pestaña **Crear cuenta** y registra uno.

## Reglas para llenar los datos

**Cuenta**

- Correo Gmail terminado en `@gmail.com`, con 6 a 30 caracteres antes del `@` (letras, números o puntos).
- Contraseña de mínimo 8 caracteres, con una mayúscula, una minúscula y un número, y sin espacios.
- Al crear la cuenta se repite la contraseña.

**Datos personales**

| Dato   | Unidad | Rango permitido |
|--------|--------|-----------------|
| Peso   | kg     | 30 a 300        |
| Altura | cm     | 100 a 250       |
| Edad   | años   | 12 a 100        |

**Comidas:** el nombre es opcional y las calorías deben ser un número mayor que 0.

## Cómo se calculan las calorías

- Hombre: `TMB = 10 × peso + 6,25 × altura − 5 × edad + 5`
- Mujer: `TMB = 10 × peso + 6,25 × altura − 5 × edad − 161`
- Gasto diario = TMB × factor de actividad.
- Meta = gasto diario + ajuste del objetivo. Nunca baja de 1500 kcal en hombres ni de 1200 kcal en mujeres.
- Proteína según el peso, grasa como el 25 % de la meta y carbohidratos con lo que sobra.

| Nivel de actividad  | Factor |
|---------------------|--------|
| Sedentario          | 1.2    |
| Ligero (1-3 días)   | 1.375  |
| Moderado (3-5 días) | 1.55   |
| Alto (6-7 días)     | 1.725  |

| Objetivo      | Ajuste a las calorías | Proteína (g por kg) |
|---------------|-----------------------|---------------------|
| Bajar de peso | -20 %                 | 2.0                 |
| Ganar masa    | +12 %                 | 1.8                 |
| Definir       | -10 %                 | 2.2                 |

## Seguridad de las contraseñas

La contraseña nunca se guarda en texto plano:

1. Al registrarse se genera una **sal** aleatoria con `secrets.token_hex(8)`.
2. Se calcula un **hash** con `hashlib.pbkdf2_hmac` (PBKDF2-SHA256, 100 000 repeticiones).
3. Se guardan solo la sal y el hash, en tres vectores paralelos (`correos`, `sales` y `hashes`) y en el archivo `usuarios.txt` con el formato `correo,sal,hash`.
4. Al iniciar sesión se calcula el hash de lo que escribió el usuario con la sal de esa cuenta y se compara con el guardado.

El correo y la contraseña se validan con expresiones regulares (`re`).

> `usuarios.txt` se crea solo cuando alguien se registra y no debe subirse al repositorio (está en `.gitignore`).

## Estructura del programa

Todo el código está en `nutrifit.py`, dividido en secciones:

| Sección           | Contenido                                                                                  |
|-------------------|--------------------------------------------------------------------------------------------|
| Datos             | Vectores fijos: objetivos, ajustes, proteínas, actividades, factores y rangos de los campos |
| Cálculos          | `buscar_posicion`, `leer_numero`, `calcular_tmb`, `calcular_meta` y `calcular_macros`       |
| Comidas           | Vectores `nombres` y `calorias`; agregar, borrar, reiniciar y sumar                         |
| Usuarios          | Cargar y guardar `usuarios.txt`, validar Gmail y contraseña, registrar, iniciar y cerrar sesión |
| Pantalla guía     | `crear_guia`                                                                               |
| Pantalla login    | `crear_login`, con pestañas "Iniciar sesión" y "Crear cuenta"                               |
| Pantalla calorías | `crear_app`, con pestañas "Mis datos" y "Mis comidas"                                       |
| Programa principal | `main`: crea la ventana y cambia de pantalla                                               |

Flujo del programa: **guía → inicio de sesión → calorías**. Si no hay sesión activa, el programa devuelve al login.

## Temas de programación aplicados

- Listas, vectores paralelos y listas de listas (matrices)
- Modularidad con funciones
- Ciclos `for` con `range` y condicionales
- Manejo de archivos (`usuarios.txt`)
- Validación de entradas y expresiones regulares
- Cifrado de contraseñas con `hashlib`
- Interfaz gráfica con `customtkinter`
