# Actividad-3.2-Trayectorias-en-lazo-abierto

Dana Marian Rivera Oropeza - A00830027 \
Daniela Berenice Hernández de Vicente - A01735346 \
Alejandro Armenta Arellano - A01734879

Iniciamos limpiando la pantalla y eliminando las variables de códigos anteriores
``` matlab
clear all
close all
clc
```

Para inicial el códio consideramos los puntos por los que va a atravesar el carrito para cumplir con la trayectoria, a partir de eso ponemos un tiempo estimado para la duración total de la simulación y el tiempo del muestreo, es decir, que tan seguido van a realizarse las muestras en este tiempo y generamos el vector de muestras totales.
``` matlab
tf=6.6;           
ts=.01;           
t=0:ts:tf;        
N= length(t);     
```

Designamos las condiciones iniciales, posición y orientación del centro del carrito, los valores iniciales de la posición y orientación inicial.
Finalmente iniciamos el punto de control e igualamos el punto de control en sus ejes X y Y

``` matlab
x1= zeros (1, N+1);      
y1= zeros (1, N+1);      
phi= zeros (1, N+1);     

x1(1)=0;  
y1(1)=0;  
phi(1)=pi;

hx= zeros (1, N+1);       
hy= zeros (1, N+1);       

hx(1)= x1(1);      
hy(1)= y1(1);
```

Creamos los vectores de velocidades lineales y angulares, para que recorran las trayectorias presentadas, es decir estos vectores moldean el movimiento que va a tener el carrito y se les da una duración de diez muestras para cada movimimento y así generar la trayectoria, en este caso son los vectores de velocidad para la trayectoria con forma de gato

``` matlab
v = [0*ones(1,10)    4*ones(1,10)  0*ones(1,10)        5.6568*ones(1,10)  0*ones(1,10)         2*ones(1,10)      0*ones(1,10)         1*ones(1,10)    0*ones(1,10)        4.2426*ones(1,10)   0*ones(1,10)           1*ones(1,10)     0*ones(1,10)          3*ones(1,10)      0*ones(1,10)          2.8284*ones(1,10)  0*ones(1,10)         2*ones(1,10)   0*ones(1,10)         2.8284*ones(1,10)  0*ones(1,10)         4*ones(1,10)    0*ones(1,10)         2.8284*ones(1,10)  0*ones(1,10)       1.4142*ones(1,10)  0*ones(1,10)           2*ones(1,10)     0*ones(1,10)         2*ones(1,10)  0*ones(1,10)        2*ones(1,10)   0*ones(1,10)         2*ones(1,10)     0*ones(1,10)        1.4142*ones(1,10)  0*ones(1,10)         4*ones(1,10)    0*ones(1,10)         1.4142*ones(1,10)   0*ones(1,10)         2*ones(1,10)    0*ones(1,10)         2*ones(1,10)    0*ones(1,10)         2*ones(1,10)      0*ones(1,10)     1*ones(1,10)     0*ones(1,10)          1.4142*ones(1,10)   0*ones(1,10)         2*ones(1,10)    0*ones(1,10)      2*ones(1,10)   0*ones(1,10)        1.4142*ones(1,10)  0*ones(1,10)         1*ones(1,10)   0*ones(1,10)       2*ones(1,10)  0*ones(1,10)        1.4142*ones(1,10)  0*ones(1,10) 2.8284*ones(1,10)  0*ones(1,10)        6*ones(1,10)  0*ones(1,10)          1.4142*ones(1,10)   0*ones(1,10)           2.2361*ones(1,10)  0*ones(1,10)           2*ones(1,10)   0*ones(1,10)           2.2361*ones(1,10)  0*ones(1,10)          1.4142*ones(1,10) 0*ones(1,10)        3*ones(1,10)    0*ones(1,10)         1*ones(1,10)   0*ones(1,10)         2*ones(1,10)   0*ones(1,10)         3*ones(1,10)    0*ones(1,10)         4*ones(1,10)    0*ones(1,10)         2*ones(1,10)  0*ones(1,10)        1.4142*ones(1,10)  0*ones(1,10)        1*ones(1,10)   0*pi*ones(1,10)    2*ones(1,10)       0*pi*ones(1,10)     2*ones(1,10)   0*pi*ones(1,10)     0*ones(1,10)       0.25*pi*ones(1,10)  0*ones(1,10)]; 

w = [pi/2*ones(1,10) 0*ones(1,10)  -0.25*pi*ones(1,10) 0*ones(1,10)       -0.25*pi*ones(1,10)  0*ones(1,10)      -0.5*pi*ones(1,10)   0*ones(1,10)   -0.25*pi*ones(1,10)  0*ones(1,10)        -0.25*pi*ones(1,10)    0*ones(1,10)     0.5*pi*ones(1,10)     0*ones(1,10)      0.75*pi*ones(1,10)    0*ones(1,10)       -0.25*pi*ones(1,10)  0*ones(1,10)   -0.25*pi*ones(1,10)  0*ones(1,10)       0.75*pi*ones(1,10)   0*ones(1,10)    -0.75*pi*ones(1,10)  0*ones(1,10)       0*pi*ones(1,10)    0*ones(1,10)        -0.25*pi*ones(1,10)   0*ones(1,10)     -0.5*pi*ones(1,10)   0*ones(1,10)  -0.5*pi*ones(1,10)  0*ones(1,10)   -0.5*pi*ones(1,10)   0*ones(1,10)     0.75*pi*ones(1,10)  0*ones(1,10)       -0.75*pi*ones(1,10)  0*ones(1,10)    -0.75*pi*ones(1,10)  0*ones(1,10)        0.75*pi*ones(1,10)   0*ones(1,10)    -0.5*pi*ones(1,10)   0*ones(1,10)    -0.5*pi*ones(1,10)   0*ones(1,10)      0*pi*ones(1,10)  0*ones(1,10)     0.75*pi*ones(1,10)    0*ones(1,10)        -0.75*pi*ones(1,10)  0*ones(1,10)    1*pi*ones(1,10)   0*ones(1,10)   0.75*pi*ones(1,10)  0*ones(1,10)       -0.75*pi*ones(1,10)  0*ones(1,10)   0.5*pi*ones(1,10)  0*ones(1,10)  -0.25*pi*ones(1,10) 0*ones(1,10)       0*ones(1,10) 0*ones(1,10)       -0.75*pi*ones(1,10) 0*ones(1,10)  -1*(pi/4)*ones(1,10)  0*ones(1,10)        -0.1024*pi*ones(1,10)  0*ones(1,10)       -0.1476*pi*ones(1,10)  0*ones(1,10)   -0.1476*pi*ones(1,10)  0*ones(1,10)       -0.1024*pi*ones(1,10) 0*ones(1,10)      0.75*pi*ones(1,10)  0*ones(1,10)    0.5*pi*ones(1,10)    0*ones(1,10)   -0.5*pi*ones(1,10)   0*ones(1,10)   -0.5*pi*ones(1,10)   0*ones(1,10)    -0.5*pi*ones(1,10)   0*ones(1,10)    0.5*pi*ones(1,10)    0*ones(1,10)  0.25*pi*ones(1,10)  0*ones(1,10)       0.25*pi*ones(1,10)  0*ones(1,10)   0.5*pi*ones(1,10)  0*ones(1,10)       -0.5*pi*ones(1,10)  0*ones(1,10)   -0.5*pi*ones(1,10)  -0.5*pi*ones(1,10)       0.25*pi*ones(1,10)  0*ones(1,10)]; 
```

## Resultados de cada trayectoria
### Gato
### Murciélago
### Mariposa