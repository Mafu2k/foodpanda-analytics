# FoodPanda Analytics

Dashboard do analizy zamówień z bazy wzorowanej na serwisie FoodPanda. Backend we Flasku wystawia kilkanaście
endpointów z gotowymi zestawieniami SQL, a frontend w Reakcie pokazuje je w zakładkach:
zamówienia, klienci, restauracje, dostawy, oceny i program lojalnościowy.

<img width="1845" alt="Dashboard" src="https://github.com/user-attachments/assets/2ea47b1e-d1e8-4a73-a552-f4476f55419a" />

## Baza danych

Dump bazy nie jest częścią repozytorium. Aplikacja oczekuje bazy MySQL/MariaDB `foodpanda_db`
z tabelami:

| Tabela | Kolumny używane w zapytaniach |
|--------|-------------------------------|
| `orders` | `id`, `customer_id`, `restaurant_id`, `dish_id`, `price`, `quantity`, `payment_method`, `order_date`, `delivery_status` |
| `customers` | `id`, `gender`, `age_group`, `city` |
| `restaurants` | `id`, `name` |
| `dishes` | `id`, `name`, `category` |
| `ratings` | `id`, `order_id`, `rating` |
| `loyalty` | `customer_id`, `loyalty_points`, `order_frequency`, `churned` |

## Uruchomienie

Backend (Python 3.10+):

```bash
cd backend
pip install -r requirements.txt
python app.py              # http://127.0.0.1:5000
```

Połączenie z bazą ustawia się zmiennymi `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`
i `DB_NAME`. Bez nich backend łączy się z `root@localhost/foodpanda_db` bez hasła, co odpowiada
domyślnej konfiguracji XAMPP. Tryb debug włącza `FLASK_DEBUG=1`.

Frontend:

```bash
cd frontend
npm install
npm start                  # http://localhost:3000
```

Adres API można zmienić przez `REACT_APP_API_URL`.

## Endpointy

Wszystkie są typu `GET` i zwracają JSON:

- `/api/statystyki-ogolne`
- `/api/zamowienia/{najdrozsze, platnosci, daty, popularne-dania}`
- `/api/klienci/{top, plec, wiek, miasto}`
- `/api/restauracje/{liczba, wartosc, srednia}`
- `/api/dostawy/statusy`
- `/api/oceny/{restauracje, rozklad, dania}`
- `/api/lojalnosc/{statystyki, top-klienci, aktywnosc}`

## Licencja

MIT
