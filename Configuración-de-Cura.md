<div align="middle"><figure class="image image_resized" style="width:100%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Imagenes/Cura/1.png" sizes="1000vw" width="770"></figure></div>

<div align="middle"><figure class="image image_resized" style="width:100%;"><img src="https://github.com/AlessandroKlein/Impresora-3D/blob/main/Imagenes/Cura/2.png" sizes="1000vw" width="770"></figure></div>

# Iniciar Gcode
    ;----------------------------------------
    G21 ;metric values
    G90 ;absolute positioning

    M82 ;configurar la extrusora en modo absoluto
    M107 ;empezar con el ventilador apagado


    G92 E0 ;cero la longitud extruida
    M104 S170 T0; iniciar precalentamiento hotend_0
    M140 S{material_bed_temperature_layer_0} ; empieza a precalentar la cama
    M190 S{material_bed_temperature_layer_0} ; calentar a la configuración de la cama Cura
    G28
    G12 P1 S2 T3
    G34
    G29
    G1 X0 Y0 Z1 F9000
    M109 S{material_print_temperature_layer_0} T0
    G1 X100 Y0 Z{layer_height_0} E30 F500 ;línea de introducción
    ;----------------------------------------
    G1 Z2.0 F3000 ;Mover el eje Z hacia arriba
    G1 X10.1 Y20 Z0.00 F5000.0 ;Mover a la posición inicial
    G1 X10.1 Y200.0 Z0.00 F1500.0 E15 ;Dibujar la primera línea
    G1 X10.4 Y200.0 Z0.00 F5000.0 ;Mover a un lado un poco
    G1 X10.4 Y20 Z0.00 F1500.0 E30 ;Dibujar la segunda línea
    G92 E0 ;cero la longitud extruida
    G1 Z2.0 F3000 ;Move Z Axis up
    ;----------------------------------------
    M117 Imprimiendo...


***
# Finalizar Gcode

    G91 ;posicionamiento relativo
    ;----------------------------------------
    G1 Z5 F500; mover la boquilla en relación con la posición
    ;----------------------------------------
    G1 E-20.0 F2700 ;Retraer filamento
    G1 E-2 F2700 ;retraerse un poco
    G1 E-2 Z0.2 F2400 ;Retraer y subir Z
    G1 X5 Y5 F3000 ;Limpiar
    G1 Z10 ;Sube Z más
    G90 ;Posicionamiento absoluto
    ;----------------------------------------
    G1 X0 Y{machine_depth}
    G12 P1 T3
    M104 S0
    M140 S0
    G92 E0
    M84
    M109 S50
    M81
    ;----------------------------------------
    G1 X0 Y0 ;impresión presente
    M106 S0 ;ventilador de apagado
    M104 S0 ;Hotend de apagado
    M140 S0 ;cama abatible

    M84 X Y E ;Deshabilitar todos los motores de pasos excepto Z