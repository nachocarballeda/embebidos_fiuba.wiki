Para realizar las funciones de manejo básico de GPIOs requerida por el enunciado, bastaría con realizar un alias a las provistas por la biblioteca `esp-idf` previamente analizadas [aquí](https://github.com/nachocarballeda/embebidos_fiuba/wiki/Analisis-biblioteca-esp-idf-para-el-manejo-de-GPIOs).

Para configurar el GPIO como entrada o salida:
```c
#define gpioInit(gpio_num_t gpio_num, gpio_mode_t mode) gpio_set_direction(gpio_num_t gpio_num, gpio_mode_t mode)
```

Para setear el nivel de salida de un GPIO de salida:
```c
#define gpioWrite(gpio_num_t gpio_num, uint32_t level) gpio_set_level(gpio_num_t gpio_num, uint32_t level)
```

Para leer el valor lógico de un GPIO definido como entrada:
```c
#define gpioRead(gpio_num_t gpio_num) gpio_get_level(gpio_num_t gpio_num)
```