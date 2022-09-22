[# Wiki RRF de la placa BTT Octopus Pro V1.0](https://teamgloomy.github.io/btt_octopus_pro_1.0_f429_general.html)


# Configuraciones físicas en la placa
***

<figure class="table">
    <table>
        <tbody>
            <tr>
                <td><span style="background-color:hsl(0, 75%, 60%);">Hay dos tipos de BTT Octopus Pro v1.0. Uno usa un STM32F446ZET6 y el otro usa un STM32F429ZGT6. Team Gloomy y este puerto solo son compatibles con las placas basadas en STM32F429ZGT6.</span></td>
            </tr>
        </tbody>
    </table>
</figure>

## Driver Jumpers
Los puentes deben instalarse como se indica a continuación. La "interpolación de modo SPI" es compatible con los controladores TMC5160. Se debe usar la "interpolación de modo UART" cuando se usan controladores inteligentes (es decir, TMC2208, TMC2209, TMC2225 y TMC2226)

<div align="middle">Ubicaciones de los puentes del controlador BTT Octopus Pro v1.0 UART</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/1.png" sizes="100vw" width="512"></figure></div>


<div align="middle">Ubicaciones de los puentes del controlador BTT Octopus Pro v1.0 SPI</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/2.png" sizes="100vw" width="512"></figure><div align="middle"></div>

## Pin de diagnóstico del conductor (Driver Diag Pin)
Si desea utilizar la búsqueda de referencia sin sensor, debe agregar un puente al lado de cada final de carrera apropiado, como se muestra a continuación.

<div align="middle">BTT Octopus Pro v1.0 Pro v1.0 F429 Versión Sensorless Homing Jumper Ubicaciones</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/3.png" sizes="100vw" width="512"></figure><div align="middle"></div>

## Voltaje de los drivers
Los puentes para cada controlador deben configurarse como se muestra a continuación si desea alimentarlos desde VIN (12/24v).


<div align="middle">Ubicaciones de los puentes del controlador BTT Octopus Pro v1.0 12/24v</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/4.png" sizes="100vw" width="512"></figure><div align="middle"></div>

Los puentes para cada controlador deben configurarse como se muestra a continuación si desea alimentarlos desde la entrada MOT-PWR (hasta 60v).

<div align="middle">Ubicaciones de los puentes del controlador BTT Octopus Pro v1.0 60v</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/5.png" sizes="100vw" width="512"></figure><div align="middle"></div>


## Voltaje de los Fan
Las salidas de los ventiladores se pueden configurar en 5v, 12v o VCC.
Para configurarlos en 5v, configure los puentes como se muestra a continuación.

<div align="middle">Ubicaciones de puentes de ventiladores BTT Octopus Pro v1.0 5v</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/6.png" sizes="100vw" width="512"></figure><div align="middle">


Para establecerlos 12v, configure los puentes como se muestra a continuación.
<div align="middle">Ubicaciones de puentes de ventiladores BTT Octopus Pro v1.0 12v</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/7.png" sizes="100vw" width="512"></figure><div align="middle"></div>


Para configurarlos VCC, configure los puentes como se muestra a continuación.

<div align="middle">Ubicaciones de puentes de ventiladores BTT Octopus Pro v1.0 VCC</div>
<div align="middle"><figure class="image image_resized" style="width:20%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Placa%20madre/Imagenes/Wiki/8.png" sizes="100vw" width="512"></figure><div align="middle"></div>
