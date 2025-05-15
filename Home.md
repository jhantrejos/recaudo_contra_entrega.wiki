Welcome to the recaudo_contra_entrega wiki!

Hecho por: Jhan Karlo Trejos Lerma

**Reto Técnico (Ingeniero de Automatización)**

**Descripción del problema**

El sistema debe permitir la creación de una guía con el servicio "Recaudo Contra Entrega", lo cual facilitará la gestión de los envíos para los usuarios. Al crear una guía con este servicio, el sistema debe realizar varias validaciones y guardar información relevante. En primer lugar, debe almacenar el servicio elegido, la referencia del recaudo y el valor a recaudar. La referencia no debe exceder el límite máximo de caracteres permitidos y el valor a recaudar debe estar entre $1 y $16'000.000. Además, los campos "Referencia de recaudo" y "Valor a recaudar" son obligatorios.

El sistema debe manejar los siguientes casos:
1. Cuando un usuario envía una solicitud con los datos válidos, el sistema debe guardar correctamente toda la información (servicio, referencia y valor a
recaudar).
2. Si el campo "Referencia" excede el límite de caracteres permitido, el sistema debe mostrar un mensaje de error.
3. Si el valor a recaudar está fuera del rango permitido (menor a $1 o mayor a $16'000.000), el sistema debe mostrar un mensaje de error.
4. Si los campos "Referencia de recaudo" o "Valor a recaudar" están vacíos, el sistema debe mostrar un mensaje de error indicando que son obligatorios.
5. Si el valor a recaudar está en el límite permitido (ya sea $1 o $16'000.000), el sistema debe aceptar estos valores y guardar correctamente la guía