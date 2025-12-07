# Etsy Coupon Creator

A script to automate the creation of coupon codes for an Etsy shop.

## English

### Description
This script automates the creation of coupon codes for an Etsy shop. It uses a configuration file generated from a cURL command to authenticate with the Etsy API and creates a schedule of coupons with varying discounts.

### Workflow: Getting Your Authentication Details

To use this script, you first need to provide it with your authentication credentials. The script uses `curl.txt` to automatically generate the required `etsy_api_config.json`. Follow these steps carefully:

1.  **Log In**: Open your web browser and log into your Etsy account.
2.  **Navigate to Create Sale Page**: Go to the following URL:
    [https://www.etsy.com/your/shops/me/sales-discounts/step/createSale?ref=seller-platform-mcnav](https://www.etsy.com/your/shops/me/sales-discounts/step/createSale?ref=seller-platform-mcnav)
3.  **Open Developer Tools**: Press `F12` on your keyboard to open the browser's developer tools.
4.  **Go to Network Tab**: Click on the "Network" tab within the developer tools.
5.  **Trigger the 'create' Request**: On the Etsy page, proceed to create a sample coupon. Fill in the details and when you click the final button to create it, you will see a new network request named `create` appear in the Network tab.
6.  **Copy as cURL**: Find the `create` request in the list, right-click on it, select **Copy**, and then choose **Copy as cURL (bash)**.
7.  **Paste into `curl.txt`**: Open the `curl.txt` file in the project directory, delete any existing content, and paste the command you just copied. Save the file.

### How to Run the Script

Once `curl.txt` is ready, you can run the script.

1.  **Initial Run & Test Mode**:
    The script is designed to run in test mode first, which simulates the coupon creation without making any real changes to your shop.
    ```bash
    python3 etsy_cupons.py
    ```
    The script will first update its configuration from `curl.txt`. Then, it will run in "test mode". You will see the coupons it *would* create.

2.  **Live Mode**:
    After the test run is complete, the script will ask if you want to run for real.
    ```
    🚀 Run for real? (y/N):
    ```
    Type `y` and press Enter to proceed. The script will then execute the same schedule, but this time it will actually create the coupons in your Etsy shop.

### Coupon Generation Details

The script generates a schedule of coupons based on configurable parameters in `coupon_config.json`.

*   **Duration:** Each coupon will have a random duration between `coupon_duration_hours_min` and `coupon_duration_hours_max` hours (defaulting to 2 to 7 hours if not specified).
*   **Discounts:** The percentage discount for each coupon is randomly selected from the `discounts` list defined in `coupon_config.json`.
*   **Frequency:** Coupons are created for a period of `days_of_coupons` days (defaulting to 10 days if not specified).
*   **Interval:** After a coupon expires, the script waits for 30 minutes (this is currently hardcoded and not configurable) before scheduling the next one.

### Command-Line Options
*   `--version`, `-v`: Display the script's version and last update date.
    ```bash
    python3 etsy_cupons.py --version
    ```

---

## Español

### Descripción
Este script automatiza la creación de códigos de cupón para una tienda de Etsy. Utiliza un archivo de configuración generado a partir de un comando cURL para autenticarse con la API de Etsy y crea un calendario de cupones con diferentes descuentos.

### Flujo de Trabajo: Obtener tus Credenciales de Autenticación

Para usar este script, primero necesitas proporcionarle tus credenciales de autenticación. El script usa el archivo `curl.txt` para generar automáticamente el fichero `etsy_api_config.json`. Sigue estos pasos con atención:

1.  **Inicia Sesión**: Abre tu navegador web e inicia sesión en tu cuenta de Etsy.
2.  **Navega a la Página de Crear Oferta**: Ve a la siguiente URL:
    [https://www.etsy.com/your/shops/me/sales-discounts/step/createSale?ref=seller-platform-mcnav](https://www.etsy.com/your/shops/me/sales-discounts/step/createSale?ref=seller-platform-mcnav)
3.  **Abre las Herramientas de Desarrollador**: Presiona `F12` en tu teclado para abrir las herramientas de desarrollador del navegador.
4.  **Ve a la Pestaña "Network" (Red)**: Haz clic en la pestaña "Network" (o "Red") dentro de las herramientas de desarrollador.
5.  **Activa la Petición 'create'**: En la página de Etsy, procede a crear un cupón de ejemplo. Rellena los detalles y, cuando hagas clic en el botón final para crearlo, verás aparecer una nueva petición de red llamada `create` en la pestaña Network.
6.  **Copia como cURL**: Busca la petición `create` en la lista, haz clic derecho sobre ella, selecciona **Copiar** y luego elige **Copiar como cURL (bash)**.
7.  **Pega en `curl.txt`**: Abre el archivo `curl.txt` en el directorio del proyecto, borra cualquier contenido existente y pega el comando que acabas de copiar. Guarda el archivo.

### Cómo Ejecutar el Script

Una vez que `curl.txt` esté listo, puedes ejecutar el script.

1.  **Ejecución Inicial y Modo de Prueba**:
    El script está diseñado para ejecutarse primero en modo de prueba, que simula la creación de cupones sin realizar cambios reales en tu tienda.
    ```bash
    python3 etsy_cupons.py
    ```
    El script primero actualizará su configuración desde `curl.txt`. Luego, se ejecutará en "modo de prueba". Verás los cupones que se *crearían*.

2.  **Modo Real (Live)**:
    Después de que la prueba termine, el script te preguntará si deseas ejecutarlo de verdad.
    ```
    🚀 Run for real? (y/N):
    ```
    Escribe `y` y presiona Enter para proceder. El script ejecutará el mismo calendario, pero esta vez creará realmente los cupones en tu tienda de Etsy.

### Detalles de Generación de Cupones

El script genera un calendario de cupones basándose en parámetros configurables en `coupon_config.json`.

*   **Duración:** Cada cupón tendrá una duración aleatoria entre `coupon_duration_hours_min` y `coupon_duration_hours_max` horas (por defecto, entre 2 y 7 horas si no se especifica).
*   **Descuentos:** El porcentaje de descuento para cada cupón se selecciona aleatoriamente de la lista `discounts` definida en `coupon_config.json`.
*   **Frecuencia:** Se crean cupones para un período de `days_of_coupons` días (por defecto, 10 días si no se especifica).
*   **Intervalo:** Después de que un cupón expira, el script espera 30 minutos (esto está codificado y no es configurable actualmente) antes de programar el siguiente.

### Opciones de Línea de Comandos
*   `--version`, `-v`: Muestra la versión del script y la fecha de la última actualización.
    ```bash
    python3 etsy_cupons.py --version
    ```
