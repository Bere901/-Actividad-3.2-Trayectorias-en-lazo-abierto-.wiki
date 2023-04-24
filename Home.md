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

Utilizamos el siguiente loop para generar el modelo que nos debería de regresar la velocidad lineal y angular para cada muestra que existe dentro de vector N que tiene las muestras dentro del tiempo delimitado en los primeros pasos del código

``` matlab
for k=1:N 

    phi(k+1)=phi(k)+w(k)*ts; 

   %%%%%%%%%%%%%%%%%%%%% MODELO CINEMATICO %%%%%%%%%%%%%%%%%%%%%%%%%
    
    xp1=v(k)*cos(phi(k)); 
    yp1=v(k)*sin(phi(k));
 
    %Aplico la integral a la velocidad lineal para obtener las cordenadas
    %"x1" y "y1" de la posición
    x1(k+1)=x1(k)+ ts*xp1; % Integral numérica (método de Euler)
    y1(k+1)=y1(k)+ ts*yp1; % Integral numérica (método de Euler)

    % Posicion del robot con respecto al punto de control
    hx(k+1)=x1(k+1); 
    hy(k+1)=y1(k+1);

end
```

Se realiza la configuración para la simulación donde "creamos" al carrito y delimitamos la zona en la cual va a avanzar

``` matlab
scene=figure;  % Crear figura (Escena)
set(scene,'Color','white'); % Color del fondo de la escena
set(gca,'FontWeight','bold') ;% Negrilla en los ejes y etiquetas
sizeScreen=get(0,'ScreenSize'); % Retorna el tamaño de la pantalla del computador
set(scene,'position',sizeScreen); % Configurar tamaño de la figura
camlight('headlight'); % Luz para la escena
axis equal; % Establece la relación de aspecto para que las unidades de datos sean las mismas en todas las direcciones.
grid on; % Mostrar líneas de cuadrícula en los ejes
box on; % Mostrar contorno de ejes
xlabel('x(m)'); ylabel('y(m)'); zlabel('z(m)'); % Etiqueta de los eje

view([135 35]); % Orientacion de la figura
axis([-10 10 -10 10 0 5]); % Ingresar limites minimos y maximos en los ejes x y z [minX maxX minY maxY minZ maxZ]

% b) Graficar robots en la posicion inicial
scale = 4;
MobileRobot;
H1=MobilePlot(x1(1),y1(1),phi(1),scale);hold on;

% c) Graficar Trayectorias
H2=plot3(hx(1),hy(1),0,'r','lineWidth',2);
```

Finalmente se realiza el loop para generar la simulación del movimiento recorriendo en pasos unitarios el vector N y reasignamos valores para H1 y H2 que se encargan de graficar al carrito y la trayectoria que va recorriendo respectivamente

``` matlab
step=1; % pasos para simulacion

for k=1:step:N
    delete(H1);    
    delete(H2);

    H1=MobilePlot(x1(k),y1(k),phi(k),scale);
    H2=plot3(hx(1:k),hy(1:k),zeros(1,k),'r','lineWidth',2);
    
    pause(ts);
       
end
```

## Resultados de cada trayectoria
### Gato
### Murciélago
![image](https://user-images.githubusercontent.com/100874942/234132059-7308f7a0-3c97-449c-93d4-9a3fdb801761.png)

### Mariposa
![image](https://user-images.githubusercontent.com/100874942/234132086-213808d1-967a-4e12-88ad-0ac68afb07e0.png)
