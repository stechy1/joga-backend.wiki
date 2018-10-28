# Směrování stránek

O směrování stránek v aplikaci se bude starat Angular. Na straně PHP se bude směrovat pouze API.

## Struktura dotazu
- standartní api: `/api/controller/action/data`
- admin api: `/api/admin/controller/action/data`

## Metoda dotazu
API podporuje všechny metody dotazu:
- GET - získání dat
- POST - vytvoření dat
- PUT - pouze aktualizace dat
- DELETE - smazání dat