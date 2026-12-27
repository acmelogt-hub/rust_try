# rust_try

Aplicación de escritorio en Rust (eframe/egui) que genera texturas de papel y las exporta como PNG.

## Qué hace

La textura puede partir de tres bases:

- **Papel:** con cuatro estilos predefinidos (Papel, Kraft, Acuarela y Lino).
- **Imagen:** un archivo `png`, `jpg`, `jpeg` o `webp` al que se le aplica el efecto de papel.
- **Ecuación:** una función de `x` e `y` (entre 0 y 1), `r` (distancia al centro) y `pi`. Por ejemplo: `sin(x*30)*cos(y*20)+r`.

Se pueden ajustar la escala, las manchas, las fibras, el grano, el tejido, el relieve, la dirección de la luz, la semilla y el tamaño de salida.

## Instalar y ejecutar

El código está comprimido en `texturas-rust.zip`. Hace falta [Rust](https://www.rust-lang.org/tools/install) (versión reciente) y `unzip`.

```bash
git clone https://github.com/acmelogt-hub/rust_try.git
cd rust_try
unzip texturas-rust.zip -d texturas
cd texturas
cargo run --release
```

> Estas instrucciones todavía no se comprobaron compilando el proyecto desde cero.

## Uso

1. Elegir la base: Papel, Imagen o Ecuación.
2. Ajustar los controles del panel izquierdo; la vista previa se actualiza sola.
3. Indicar el ancho y el alto, y pulsar **Exportar PNG**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/firma-oscura.png">
    <img src=".github/firma-clara.png" width="240" alt="Firma del autor">
  </picture>
</p>
