# HashMapper

[English](README.md)

HashMapper transforma arrays asociativos de PHP mediante reglas reutilizables.
Por ejemplo, puedes seleccionar y renombrar los campos de la respuesta de una
API antes de pasar los datos a una plantilla de Twig.

## Instalación

Instala el paquete con Composer.

```bash
composer require apantle/hashmapper
```

Para probar los ejemplos, crea un archivo `ejemplo.php` junto al directorio
`vendor` y empieza con estas líneas.

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use function Apantle\HashMapper\hashMapper;
use function Apantle\HashMapper\collection;
```

Copia debajo cualquiera de los ejemplos y ejecuta
`php -d zend.assertions=1 -d assert.exception=1 ejemplo.php`.
Si las comprobaciones pasan, el programa termina sin imprimir nada.

## Seleccionar y renombrar claves

Cada regla asocia una clave de origen con una transformación. Si el valor de
la regla es una cadena, esa cadena pasa a ser la clave de destino.
Por defecto se omiten los campos que no tienen regla.

```php
$origen = ['origin' => 'África', 'id' => 7];
$mapear = hashMapper(['origin' => 'roots']);

assert($mapear($origen) === ['roots' => 'África']);
assert($mapear->apply($origen) === ['roots' => 'África']);
```

Puedes pasar opciones como segundo argumento de `hashMapper`. Por ejemplo,
`['passNotMatchedKeys' => true]` conservaría también el campo `id`.

## Transformar un valor con una función

Usa un par `[clave de destino, función]` para calcular el nuevo valor.
La función recibe el valor del campo y puede consultar el array de origen
como segundo argumento. Aquí basta con los componentes de la fecha.

```php
$mapear = hashMapper([
    'place' => 'Caso CIDH',
    'date' => ['fecha', function ($fecha) {
        return sprintf('%04d-%02d-%02d', $fecha['year'], $fecha['month'], $fecha['day']);
    }],
]);

$origen = [
    'date' => ['year' => 2006, 'month' => 5, 'day' => 4],
    'place' => 'San Salvador Atenco',
];

assert($mapear($origen) === [
    'Caso CIDH' => 'San Salvador Atenco',
    'fecha' => '2006-05-04',
]);
```

## Transformar un array anidado

En lugar de una función puedes pasar otro objeto creado con `hashMapper`.
El primer elemento del par indica dónde guardar el resultado anidado.

```php
$mapear = hashMapper([
    'sourceKey' => ['detalle', hashMapper(['value' => 'leyenda'])],
]);

$origen = ['sourceKey' => ['value' => 'Ejemplo', 'ignored' => 'Se omite']];

assert($mapear($origen) === ['detalle' => ['leyenda' => 'Ejemplo']]);
```

## Incorporar campos al nivel superior

Si la clave de destino es la cadena `'...'`, los pares de claves y valores
que devuelve la función se incorporan directamente al resultado. En este
ejemplo desaparece el nivel `wp:term`.

```php
$mapear = hashMapper([
    'wp:term' => ['...', function ($termino) {
        return $termino;
    }],
]);

$termino = ['id' => 31925, 'name' => 'Noticias', 'slug' => 'noticias'];
assert($mapear(['wp:term' => $termino, 'ignored' => 1]) === $termino);
```

### Expansión implícita

Con `implicitSpread` puedes usar una función directamente como regla, sin
escribir el par con `'...'`. Aquí la función selecciona el primer término
de una lista y sus campos pasan al nivel superior.

```php
$mapear = hashMapper([
    'wp:term' => function ($terminos) {
        return $terminos[0];
    },
], ['implicitSpread' => true]);

$origen = ['wp:term' => [
    ['id' => 31925, 'name' => 'Noticias'],
    ['id' => 31926, 'name' => 'Opinión'],
]];

assert($mapear($origen) === ['id' => 31925, 'name' => 'Noticias']);
```

## Reutilizar las reglas en una colección

Gracias al método `__invoke`, el objeto que devuelve `hashMapper` se puede
llamar como una función y pasar a `array_map`. También puedes usar
`collection` para crear otro objeto que aplique las mismas reglas a cada
elemento de la colección.

```php
$mapear = hashMapper(['name' => 'nombre']);
$filas = [
    ['name' => 'Ana', 'id' => 1],
    ['name' => 'Luis', 'id' => 2],
];
$esperado = [['nombre' => 'Ana'], ['nombre' => 'Luis']];

assert(array_map($mapear, $filas) === $esperado);
assert(collection($mapear)($filas) === $esperado);
```

Puedes consultar más ejemplos en las [pruebas de colecciones](tests/FunctionsTest.php)
y en la [discusión del caso #1](https://github.com/apantle/hashmapper/issues/1).
