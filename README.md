![libft-dark](https://github.com/user-attachments/assets/6d092f7c-995b-43e3-ae39-6fb372bd08b9)

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![42 School](https://img.shields.io/badge/42-Project-black?style=for-the-badge&logo=42&logoColor=white)
![Makefile](https://img.shields.io/badge/Make-GNU-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)

# libft

> Implementación propia de funciones esenciales de la biblioteca estándar de C. Es el primer proyecto del *common
> core* de la 42 School y la base sobre la que se apoyan los proyectos posteriores.

## ᴅᴇꜱᴄʀɪᴘᴄɪᴏ́ɴ

**libft** reimplementa desde cero funciones habituales de `<string.h>`, `<ctype.h>`, `<stdlib.h>` y otras,
empaquetándolas en una biblioteca estática `libft.a`. El objetivo es afianzar el manejo de memoria, punteros,
cadenas y estructuras de datos en C.

## ᴏʙᴊᴇᴛɪᴠᴏꜱ ᴅᴇʟ ᴘʀᴏʏᴇᴄᴛᴏ

- Implementar un conjunto de funciones básicas de C sin usar la libc.
- Entender a fondo la manipulación de memoria, las operaciones con cadenas y algunos algoritmos.
- Practicar el trabajo con punteros y con listas enlazadas (parte bonus).
- Construir una base sólida y reutilizable para el resto del cursus.

> [!IMPORTANT]
> En la carpeta [**ReadmeFirst**](ReadmeFirst) hay apuntes y diagramas función a función (incluida la carpeta
> [BONUS](ReadmeFirst/BONUS)); en [**diagramas**](diagramas) hay esquemas de las funciones de lista.

## ꜰᴜɴᴄɪᴏɴᴇꜱ ɪɴᴄʟᴜɪᴅᴀꜱ

### Manipulación de cadenas

- [**ft_strlen**](libft/ft_strlen.c): longitud de una cadena.
- [**ft_strchr**](libft/ft_strchr.c): primera aparición de un carácter.
- [**ft_strrchr**](libft/ft_strrchr.c): última aparición de un carácter.
- [**ft_strlcat**](libft/ft_strlcat.c): concatena dos cadenas respetando un tamaño máximo.
- [**ft_strlcpy**](libft/ft_strlcpy.c): copia una cadena con límite de tamaño.
- [**ft_strncmp**](libft/ft_strncmp.c): compara dos cadenas hasta n caracteres.
- [**ft_strdup**](libft/ft_strdup.c): duplica una cadena.
- [**ft_strnstr**](libft/ft_strnstr.c): busca una subcadena dentro de otra.
- [**ft_strjoin**](libft/ft_strjoin.c): une dos cadenas en una nueva.
- [**ft_strtrim**](libft/ft_strtrim.c): recorta caracteres del principio y del final.
- [**ft_substr**](libft/ft_substr.c): extrae una subcadena.
- [**ft_split**](libft/ft_split.c): divide una cadena en un array según un delimitador.
- [**ft_strmapi**](libft/ft_strmapi.c): aplica una función a cada carácter devolviendo una cadena nueva.
- [**ft_striteri**](libft/ft_striteri.c): aplica una función a cada carácter in situ.

### Comprobación y conversión de caracteres

- [**ft_isalpha**](libft/ft_isalpha.c): ¿es alfabético?
- [**ft_isdigit**](libft/ft_isdigit.c): ¿es un dígito?
- [**ft_isalnum**](libft/ft_isalnum.c): ¿es alfanumérico?
- [**ft_isascii**](libft/ft_isascii.c): ¿está en la tabla ASCII?
- [**ft_isprint**](libft/ft_isprint.c): ¿es imprimible?
- [**ft_toupper**](libft/ft_toupper.c): pasa a mayúscula.
- [**ft_tolower**](libft/ft_tolower.c): pasa a minúscula.

### Gestión de memoria

- [**ft_memset**](libft/ft_memset.c): rellena un bloque de memoria con un valor.
- [**ft_bzero**](libft/ft_bzero.c): pone a cero un bloque de memoria.
- [**ft_memcpy**](libft/ft_memcpy.c): copia memoria de un sitio a otro.
- [**ft_memmove**](libft/ft_memmove.c): como memcpy, pero gestiona solapamientos.
- [**ft_memchr**](libft/ft_memchr.c): busca un byte en un bloque de memoria.
- [**ft_memcmp**](libft/ft_memcmp.c): compara dos bloques de memoria.
- [**ft_calloc**](libft/ft_calloc.c): reserva memoria e inicializa a cero.

### Entrada / salida sobre descriptores

- [**ft_putchar_fd**](libft/ft_putchar_fd.c): escribe un carácter en un fd.
- [**ft_putstr_fd**](libft/ft_putstr_fd.c): escribe una cadena en un fd.
- [**ft_putendl_fd**](libft/ft_putendl_fd.c): escribe una cadena y un salto de línea.
- [**ft_putnbr_fd**](libft/ft_putnbr_fd.c): escribe un entero en un fd.

### Conversión

- [**ft_atoi**](libft/ft_atoi.c): convierte una cadena en un entero.
- [**ft_itoa**](libft/ft_itoa.c): convierte un entero en una cadena.

### Bonus: listas enlazadas

- [**ft_lstnew**](libft/ft_lstnew_BONUS.c): crea un nuevo nodo.
- [**ft_lstadd_front**](libft/ft_lstadd_front_BONUS.c): añade un nodo al principio.
- [**ft_lstsize**](libft/ft_lstsize_BONUS.c): cuenta los nodos.
- [**ft_lstlast**](libft/ft_lstlast_BONUS.c): devuelve el último nodo.
- [**ft_lstadd_back**](libft/ft_lstadd_back_BONUS.c): añade un nodo al final.
- [**ft_lstdelone**](libft/ft_lstdelone_BONUS.c): libera un nodo.
- [**ft_lstclear**](libft/ft_lstclear_BONUS.c): libera la lista completa.
- [**ft_lstiter**](libft/ft_lstiter_BONUS.c): aplica una función a cada nodo.
- [**ft_lstmap**](libft/ft_lstmap_BONUS.c): crea una lista nueva aplicando una función.

### Cabecera y Makefile

- [**libft.h**](libft/libft.h): prototipos e includes.
- [**Makefile**](libft/Makefile): automatiza la compilación de la biblioteca.

## ᴄᴏᴍᴘɪʟᴀᴄɪᴏ́ɴ

Los fuentes y el `Makefile` están en la carpeta `libft/`:

```bash
cd libft
make         # genera libft.a con las funciones obligatorias
make bonus   # añade a libft.a las funciones de lista enlazada
make clean   # borra los .o
make fclean  # borra los .o y libft.a
make re      # fclean + all
```

## ᴜꜱᴏ

Enlaza la biblioteca al compilar tu programa e incluye la cabecera:

```c
#include "libft.h"
```

```bash
cc main.c -L. -lft -o programa   # con libft.a y libft.h accesibles
```

## ᴇꜱᴛʀᴜᴄᴛᴜʀᴀ

```
libft/
├── libft/          # fuentes (.c), libft.h y Makefile
├── ReadmeFirst/    # apuntes y diagramas por función (+ carpeta BONUS)
├── diagramas/      # esquemas de las funciones de lista
└── README.md
```

## ᴀᴜᴛᴏʀ

Ariel Arcos — [@0xARCOS](https://github.com/0xARCOS)
