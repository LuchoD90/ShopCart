# ShopCart

Tienda online hecha con React: muestra productos de una API pública, permite iniciar sesión, armar un carrito y completar una compra simulada con validación de tarjeta.

Proyecto integrador de la Comisión 5 del programa Ministerio de Trabajo y Alkemy.

## Funciones

- Catálogo de productos en tarjetas, con imagen, título, descripción y precio, tomados de [Fake Store API](https://fakestoreapi.com/).
- Detalle de cada producto.
- Inicio de sesión: el carrito se habilita solo con un usuario logueado.
- Carrito con cantidades por producto y cálculo del total.
- Checkout con dos medios de pago:
  - **Efectivo:** pide correo y dirección y confirma la compra.
  - **Tarjeta:** valida el número según el tipo de tarjeta antes de confirmar.

## Tecnologías

React 18 · Vite · React Router · React Bootstrap / Bootstrap 5 · SweetAlert2 · card-validator · ESLint

## Cómo correrlo

```bash
npm install
npm run dev
```

La app queda en http://localhost:5173/ShopCart/.

Para publicarla en GitHub Pages:

```bash
npm run build
npm run deploy
```

## Usuarios de prueba

| Usuario | Contraseña |
|---|---|
| user1 | password1 |
| user2 | password2 |

Son usuarios fijos de demostración, sin datos reales.

## Estructura

```
src/
├── App.jsx
├── components/
│   ├── Cart.jsx
│   ├── CartDetails.jsx
│   ├── Checkout.jsx
│   ├── Login.jsx
│   ├── ProductDetail.jsx
│   └── ProductList.jsx
└── styles.css
```

## Autor

Luis Dick · [GitHub](https://github.com/LuchoD90)
