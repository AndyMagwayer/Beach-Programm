# Beach-Programm

## Why the overlay does not render

The gradient in [style.css](style.css) uses `rgba(12,3,51,0,3)` for both stops. The old comma-separated `rgba()` syntax takes four components, so the five-component stop invalidates the gradient. Inspect `.hero` in DevTools: its sizing and centering rules still apply even when the browser discards that background declaration.
