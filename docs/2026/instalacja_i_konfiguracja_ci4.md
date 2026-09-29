# Ściągawka: CodeIgniter 4 - Instalacja i Konfiguracja (Windows 11 + XAMPP)

Ten poradnik pomoże Ci przygotować komputer do pracy z frameworkiem CodeIgniter 4 (CI4), wykorzystując zainstalowane narzędzia: Windows 11, XAMPP i edytor Visual Studio Code (VS Code).

## 1. Konfiguracja PHP w terminalu VS Code (bez uprawnień administratora)

Domyślnie terminal w VS Code nie wie, gdzie znajduje się program `php`. Zamiast zmieniać ustawienia systemu, skonfigurujemy sam edytor.

1. Otwórz Visual Studio Code.

2. Wciśnij skrót klawiszowy `Ctrl + Shift + P`, aby otworzyć paletę poleceń.

3. Wpisz i wybierz opcję: **Preferences: Open User Settings (JSON)** (Preferencje: Otwórz ustawienia użytkownika (JSON)).

4. W otwartym pliku `settings.json`, przed ostatnią zamykającą klamrą `}`, dopisz poniższy kod (pamiętaj o przecinku w poprzedniej linijce, jeśli coś tam już było!):

   ```
   "terminal.integrated.env.windows": {
       "PATH": "C:\\xampp\\php;${env:PATH}"
   }
   
   ```

5. Zapisz plik (`Ctrl + S`) i zamknij go.

6. Otwórz nowy terminal w VS Code (`Ctrl` + `~` lub z menu `Terminal -> New Terminal`).

7. Sprawdź, czy konfiguracja działa, wpisując:

   ```
   php -v
   
   ```

   *(Powinieneś zobaczyć informację o wersji PHP).*

## 2. Pobranie Composera za pomocą PHP

Composer to menedżer pakietów dla PHP – bez niego nie zainstalujemy frameworka CodeIgniter 4. Pobierzemy go prosto z terminala VS Code.

1. W terminalu VS Code upewnij się, że jesteś w folderze, w którym chcesz tworzyć swoje projekty.

2. Wklej po kolei poniższe komendy i zatwierdzaj je klawiszem Enter:

   Pobranie instalatora:

   ```
   php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
   
   ```

   Uruchomienie instalatora (pobierze plik composer.phar):

   ```
   php composer-setup.php
   
   ```

   Usunięcie pliku instalacyjnego (sprzątanie):

   ```
   php -r "unlink('composer-setup.php');"
   
   ```

3. W Twoim folderze pojawił się plik `composer.phar`. Od teraz, aby użyć Composera, będziesz wpisywać komendę `php composer.phar` zamiast samego `composer`.

4. Sprawdź, czy działa:

   ```
   php composer.phar -V
   
   ```

## 3. Weryfikacja modułów PHP (php.ini)

CodeIgniter 4 do poprawnego działania wymaga pewnych dodatkowych modułów. Najważniejszym z nich, który zazwyczaj w XAMPP jest domyślnie wyłączony, to moduł `intl`.

1. Otwórz aplikację **XAMPP Control Panel**.

2. W wierszu z modułem **Apache** kliknij przycisk **Config** i z listy wybierz **PHP (php.ini)**. Plik tekstowy otworzy się w Notatniku.

3. Wciśnij `Ctrl + F` (Szukaj) i wpisz: `extension=intl`.

4. Najprawdopodobniej przed tym wpisem znajduje się średnik `;`. **Usuń ten średnik**.
   *Zamiast:* `;extension=intl`
   *Ma być:* `extension=intl`

5. Przy okazji upewnij się, że rozszerzenia `extension=mbstring` oraz `extension=mysqli` również nie mają średnika z przodu (zazwyczaj są włączone domyślnie).

6. Zapisz plik (`Ctrl + S`) i zamknij notatnik.

7. W panelu XAMPP zatrzymaj Apache klikając **Stop**, po czym kliknij **Start**, aby załadować nową konfigurację.

## 4. Instalacja projektu CodeIgniter 4

1. W terminalu VS Code (w folderze, w którym znajduje się pobrany wcześniej plik `composer.phar`) wpisz komendę pobierającą szkielet projektu CI4. Folder z aplikacją nazwiemy `katalog_gier`:

   ```
   php composer.phar create-project codeigniter4/appstarter katalog_gier
   
   ```

2. Kiedy instalacja się zakończy, wejdź w nowo utworzony katalog komendą:

   ```
   cd katalog_gier
   
   ```

Najlepiej w tym momencie dopiero uruchomić VS Code, aby nie zmieniać folderu głównego na katalog_gier.


## 5. Przygotowanie bazy danych i pliku .env

Należy utworzyć nową bazę danych np. pod nazwą *katalog_gier*.

W katalogu głównym aplikacji znajduje się przykładowy plik `env`. Należy go przekopiować pod nową nazwą `.env` i odkomentować linie odpowiedzialne za konfigurację z bazą danych,
zaczynające się od znaków `#` oraz ustawić wg swoich preferencji.

```
database.default.hostname = localhost
database.default.database = katalog_gier
database.default.username = root

```

Uwaga! Nie trzeba tworzyć tabel w bazie danych. Zostaną utworzone z poziomy aplikacji CI4.

## 6. Uruchomienie lokalnego serwera (php spark serve)

Aby sprawdzić jak wygląda nasza strona, użyjemy wbudowanego, wirtualnego serwera deweloperskiego.

1. Będąc wewnątrz katalogu `katalog_gier` w terminalu, wpisz:

   ```
   php spark serve
   
   ```

2. Powinieneś zobaczyć informację, że serwer wstał i nasłuchuje.

3. Otwórz przeglądarkę internetową i wejdź pod adres:
   **http://localhost:8080**

4. Zobaczysz "Welcome to CodeIgniter 4!" – oznacza to, że wszystko postawiłeś prawidłowo!
   *(Uwaga: aby zatrzymać serwer, kliknij w okno terminala i wciśnij `Ctrl + C`)*.

## 7. Aplikacja "Katalog gier" - przydatne komendy Spark

Podczas budowania aplikacji webowej będziesz tworzyć poszczególne elementy wzorca MVC. Narzędzie **Spark** pozwala szybko generować potrzebne pliki. Poniższe komendy wykonuj wewnątrz folderu `katalog_gier`.

**1. Generowanie kontrolera (obsługa logiki gier):**

```
php spark make:controller GamesController

```

**2. Generowanie modelu (obsługa tabeli z grami w bazie danych):**

```
php spark make:model GameModel

```

**3. Generowanie migracji (struktura tabeli gier w MySQL):**

```
php spark make:migration CreateGamesTable

```

*Gdy już wyedytujesz wygenerowany plik, wrzucasz tabelę do bazy komendą:*

```
php spark migrate

```

**4. Generowanie "Seeder'a" (wstawianie przykładowych danych):**

```
php spark make:seeder GameSeeder

```

*Gdy wypełnisz Seeder danymi, wysyłasz je do bazy wpisując:*

```
php spark db:seed GameSeeder

```

**Podpowiedź:** Wpisz w terminalu po prostu `php spark`, aby otrzymać pełną listę dostępnych instrukcji!
