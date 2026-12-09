# Práctica Tema 8 · TechStore (Odoo)

**Empresa:** TechStore - MartinBlanco

---

## Capturas de la práctica

### 1. Productos importados en el PdV
![Productos importados en el PdV](capturasOdoo/captura1.png)

### 2. Ticket de la devolución
![Ticket de la devolución](capturasOdoo/captura2.png)

### 3. Sesión del PdV cerrada
![Sesión del PdV cerrada](capturasOdoo/captura3.png)

### 4. LdM del PC Oficina con su ruta
![LdM del PC Oficina con su ruta](capturasOdoo/captura4.png)

### 5. Orden de producción en estado Hecho
![Orden de producción en estado Hecho](capturasOdoo/captura5.png)

### 6. Informe Estructura y costo
![Informe Estructura y costo](capturasOdoo/captura6.png)

---

## Parte C · Preguntas de reflexión

1. **¿Por qué la devolución se hace en el frontend del PdV y no en el backend?**  
   Porque así la devolución queda registrada dentro de la sesión de caja que está abierta en ese momento, descontando el dinero del efectivo que tiene que haber al cerrar y sacando el ticket para el cliente. Si se hiciera desde el backend, ese reembolso no se restaría de la caja actual y al hacer el arqueo final no cuadrarían las cuentas.

2. **Si faltan componentes para fabricar, ¿qué módulos intervienen hasta tener el PC a la venta en la tienda?**  
   Primero interviene **Compras** para pedir las piezas que faltan a los proveedores y luego **Inventario** para dar entrada a ese material en el almacén. Después **Fabricación** consume esos componentes para montar el ordenador, vuelve a quedar registrado en **Inventario** como producto terminado y ya se puede vender en el **Punto de venta**.

3. **¿Qué aporta usar una ruta con centros de trabajo frente a fabricar sin ruta?**  
   Permite dividir el montaje en pasos ordenados y repartir el trabajo por zonas (*Taller Hardware* y *Taller Software*) en lugar de tratar la fabricación como un bloque único. Además, facilita controlar cuánto tiempo se tarda en cada fase y sumar automáticamente el coste de la mano de obra al coste final del PC.
