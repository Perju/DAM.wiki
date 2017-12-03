# Programación de Servicios y Procesos

Pagina dedicada a explicar ejemplos sobre como crear servicios y procesos en java, como ejemplos de programación concurrente.

## Ejercicio Banco
Dos clientes extrae dinero mientras un pagador ingresa dinero en la cuenta, el enunciado exige que los clientes tarden cierto tiempo entre extracciones y que el pagador haga lo mismo. En el siguiente esquema  muestro el flujo en la toma de decisiones que yo he elegido.

![Diagrama Flujo Banco](https://drive.google.com/file/d/16G41911B0Skb4VQPRET3PspERatlbzTs/view?usp=sharing)

Lo que se ve en rojo explica que cuando los usuarios o el pagador entran en la cuenta y se la encuentra bloqueada esta ala espera hasta que la desbloquean, entonces devuelve true porque aunque otro proceso modifique esa variable, el proceso que esta esperando tiene su copia local sin actualizar, hasta que sale y vuelve a entrar.