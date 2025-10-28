---
# NIEZAWODNA INSTRUKCJA: Firefly III lokalnie + import danych
# Wymagania: Docker Desktop (darmowy, działa na Windows 10/11, macOS, Linux)
# Czas: ~10 minut
---

===============================================================================
1. INSTALACJA DOCKER DESKTOP (jeśli nie masz)
===============================================================================
1. Pobierz Docker Desktop:
   - Windows/macOS: https://www.docker.com/products/docker-desktop/
   - Linux: https://docs.docker.com/engine/install/
2. Zainstaluj i uruchom Docker Desktop.
3. Upewnij się, że ikona Dockera jest aktywna (w zasobniku systemowym lub terminalu).

---

===============================================================================
2. UTWÓRZ FOLDER I PLIKI (kopiuj i wklej komendy)
===============================================================================
1. Otwórz Terminal (Windows: `Win + R` → `cmd`; macOS/Linux: `Terminal`).
2. Wklej poniższe komendy (po kolei):

---
# Komendy dla Windows:
mkdir %USERPROFILE%\Desktop\firefly-iii
cd %USERPROFILE%\Desktop\firefly-iii

# Komendy dla macOS/Linux:
mkdir ~/Desktop/firefly-iii
cd ~/Desktop/firefly-iii
---

3. Utwórz plik `docker-compose.yml` — wklej poniższą zawartość:
---
version: '3.8'

services:
  firefly:
    image: fireflyiii/core:latest
    ports:
      - "8080:8080"
    volumes:
      - firefly_upload:/var/www/html/storage/upload
    environment:
      - APP_KEY=base64:YourAppKeyWillGoHere123  # Zostaw na razie
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=firefly
      - DB_USERNAME=firefly
      - DB_PASSWORD=firefly_password
    depends_on:
      - db

  db:
    image: mariadb:10.11
    environment:
      - MYSQL_RANDOM_ROOT_PASSWORD=true
      - MYSQL_USER=firefly
      - MYSQL_PASSWORD=firefly_password
      - MYSQL_DATABASE=firefly
    volumes:
      - firefly_db:/var/lib/mysql

volumes:
  firefly_upload:
  firefly_db:
---
Zapisz plik.

---

===============================================================================
3. WYGENERUJ KLUCZ APLIKACJI (kopiuj i wklej)
===============================================================================
1. W terminalu (w folderze `firefly-iii`) wklej:
---
docker run --rm fireflyiii/core:latest php artisan key:generate --no-interaction --force > app_key.txt
---

2. Otwórz plik `app_key.txt` i skopiuj jego zawartość (np. `base64:abc123...`).
3. Zastąp `YourAppKeyWillGoHere123` w pliku `docker-compose.yml` skopiowanym kluczem.

---

===============================================================================
4. URUCHOM FIREFLY III (kopiuj i wklej)
===============================================================================
1. W terminalu wklej:
---
docker compose up -d
---
2. Poczekaj, aż pobiorą się obrazy (może potrwać 2-5 minut).
3. Otwórz przeglądarkę i wejdź na:
   👉 http://localhost:8080

---

===============================================================================
5. PIERWSZE LOGOWANIE
===============================================================================
1. Zaloguj się:
   - Email: demo@firefly-iii.org
   - Hasło: demo
2. Zmień hasło:
   - Kliknij ikonę koła zębatego (ustawienia) → "Profile" → "Change password".

---

===============================================================================
6. IMPORT DANYCH Z PLIKU CSV (przykład)
===============================================================================
1. Utwórz plik `transakcje.csv` — wklej poniższą zawartość:
---
Date,Description,Amount,Category
2023-10-01,Sklep spożywczy,-120.50,Jedzenie
2023-10-02,Opłata za prąd,-180.00,Rachunki
2023-10-03,Wpłata z pracy,3500.00,Przychód
---

2. W Firefly III:
   - Przejdź do "Import" (górne menu).
   - Kliknij "New import" → "Upload file" → wybierz `transakcje.csv`.
   - Dopasuj kolumny:
     - Date → Data
     - Description → Opis
     - Amount → Kwota
     - Category → Kategoria
   - Kliknij "Store new transactions".

---

===============================================================================
7. ROZWIĄZYWANIE PROBLEMÓW
===============================================================================
1. **Strona nie ładuje się?**
   - Sprawdź, czy Docker Desktop działa.
   - W terminalu wklej:
     ---
     docker ps
     ---
     Jeśli kontenery nie działają, uruchom:
     ---
     docker compose down && docker compose up -d
     ---

2. **Błąd bazy danych?**
   - W terminalu wklej:
     ---
     docker logs firefly-iii-db-1
     ---
     Jeśli widzisz błędy, uruchom ponownie:
     ---
     docker compose restart
     ---

3. **Port 8080 zajęty?**
   - Zmień port w `docker-compose.yml` z `8080:8080` na `8081:8080`, zapisz i uruchom ponownie:
     ---
     docker compose down && docker compose up -d
     ---
     Wejdź na: http://localhost:8081

---

===============================================================================
8. ZATRZYMANIE I URUCHOMIENIE
===============================================================================
1. Zatrzymaj Firefly III:
   ---
   docker compose down
   ---
2. Uruchom ponownie:
   ---
   docker compose up -d
   ---

---

===============================================================================
9. KOPIA ZAPASOWA
===============================================================================
1. Zatrzymaj kontenery (`docker compose down`).
2. Skopiuj folder `firefly-iii` (zawiera dane).

---

===============================================================================
10. DODATKOWE WSPARCIE
===============================================================================
- Jeśli Twój bank eksportuje pliki w formacie **PDF/Excel**, użyj tego skryptu Python do konwersji do CSV:
  ---
  import pandas as pd
  df = pd.read_excel('wyciag.xlsx')  # lub read_csv('wyciag.csv')
  df.to_csv('wyciag_do_importu.csv', index=False)
  ---
  Zapisz jako `konwertuj.py` i uruchom:
  ---
  python3 konwertuj.py
  ---
