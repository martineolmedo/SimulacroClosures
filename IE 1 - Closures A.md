### Ejercicio: Gestión de Inventario

**Contexto:** En JavaScript, antes de la introducción de la sintaxis de `class` (ES6), los patrones basados en closures eran una forma común de lograr encapsulación y crear objetos con estado y comportamiento "privado". Este ejercicio te pide que conviertas una clase moderna a este patrón clásico.

**Tarea:**
Analiza la siguiente clase `ArticuloInventario` que representa un artículo en un inventario. Tu tarea es crear una **función factory** llamada `crearArticuloInventario` que, utilizando closures, produzca objetos con la misma funcionalidad que las instancias de `ArticuloInventario`.

**Clase Original `ArticuloInventario`:**

```javascript
class ArticuloInventario {
  constructor(id, nombre, stockInicial) {
    if (typeof id !== 'string' || id.trim() === '') {
      throw new Error("El ID del artículo es obligatorio y debe ser un string.");
    }
    if (typeof nombre !== 'string' || nombre.trim() === '') {
      throw new Error("El nombre del artículo es obligatorio y debe ser un string.");
    }
    if (typeof stockInicial !== 'number' || stockInicial < 0 || !Number.isInteger(stockInicial)) {
      throw new Error("El stock inicial debe ser un número entero no negativo.");
    }

    this.id = id;
    this.nombre = nombre;
    this.stock = stockInicial;
    this.ultimaActualizacion = Date.now();
  }

  obtenerStock() {
    return `Artículo: ${this.nombre} (ID: ${this.id}), Stock: ${this.stock}`;
  }

  agregarStock(cantidad) {
    if (typeof cantidad !== 'number' || cantidad <= 0 || !Number.isInteger(cantidad)) {
      console.warn("La cantidad a añadir debe ser un número entero positivo.");
      return false;
    }
    this.stock += cantidad;
    this.ultimaActualizacion = Date.now();
    console.log(`${cantidad} unidades añadidas. Nuevo stock de ${this.nombre}: ${this.stock}`);
    return true;
  }

  removerStock(cantidad) {
    if (typeof cantidad !== 'number' || cantidad <= 0 || !Number.isInteger(cantidad)) {
      console.warn("La cantidad a remover debe ser un número entero positivo.");
      return false;
    }
    if (cantidad > this.stock) {
      console.error(`No se puede remover ${cantidad} unidades de ${this.nombre}. Stock insuficiente: ${this.stock}`);
      return false;
    }
    this.stock -= cantidad;
    this.ultimaActualizacion = Date.now();
    console.log(`${cantidad} unidades removidas. Nuevo stock de ${this.nombre}: ${this.stock}`);
    return true;
  }

  obtenerUltimaActualizacion() {
    return this.ultimaActualizacion;
  }
}
```

**Tu Implementación con Closures:**

Debes crear la función `crearArticuloInventario(id, nombre, stockInicial)`:
1.  Esta función debe replicar la lógica de validación del constructor de la clase. Si la validación falla, debe lanzar un error con un mensaje similar.
2.  Debe devolver un objeto. Este objeto expondrá los siguientes métodos, que deben tener un comportamiento idéntico a los de la clase `ArticuloInventario`:
    *   `obtenerStock()`
    *   `agregarStock(cantidad)`
    *   `removerStock(cantidad)`
    *   `obtenerUltimaActualizacion()`
3.  El estado interno (`id`, `nombre`, `stock`, `ultimaActualizacion`) debe ser gestionado mediante variables dentro del ámbito del closure, haciéndolo inaccesible directamente desde fuera del objeto devuelto.

**Espacio para tu solución:**
```javascript
function crearArticuloInventario(id, nombre, stockInicial) {
  // Tu código aquí
}
```

**Comportamiento Esperado (Ejemplo de uso):**
```javascript

try {
  const articulo1 = crearArticuloInventario('ART-001', 'Laptop Modelo X', 10);
  console.log(articulo1.obtenerStock()); // Artículo: Laptop Modelo X (ID: ART-001), Stock: 10
  articulo1.agregarStock(5);             // 5 unidades añadidas. Nuevo stock de Laptop Modelo X: 15
  articulo1.removerStock(2);             // 2 unidades removidas. Nuevo stock de Laptop Modelo X: 13
  console.log(articulo1.obtenerStock()); // Artículo: Laptop Modelo X (ID: ART-001), Stock: 13
  console.log("Última actualización:", new Date(articulo1.obtenerUltimaActualizacion()).toLocaleTimeString());

  articulo1.removerStock(15);            // No se puede remover 15 unidades de Laptop Modelo X. Stock insuficiente: 13
  articulo1.agregarStock(0.5);           // La cantidad a añadir debe ser un número entero positivo.
  
  // console.log(articulo1.stock); // Debería ser undefined

  // const articuloError = crearArticuloInventario('', 'Silla', 5); // Lanzaría error
} catch (e) {
  console.error("Error al crear/operar artículo:", e.message);
}

```

---