# LCD_I2C biblioteka

LCD_I2C biblioteka je Arduino biblioteka koja omogućava jednostavno upravljanje LCD-om 16x2 preko I2C komunikacije. Biblioteka pruža funkcionalnosti kao što su inicijalizacija LCD-a, brisanje ekrana, postavljanje kursora, pisanje teksta, prikazivanje celobrojnih i decimalnih vrednosti, scroll funkcije i definisanje korisničkih karaktera.

## Instalacija

1. Preuzmite ZIP arhivu biblioteke sa GitHub stranice.
2. Otvorite Arduino IDE.
3. Izaberite opciju "Sketch" u meniju, zatim "Include Library" i na kraju "Add .ZIP Library...".
4. Izaberite preuzetu ZIP arhivu biblioteke i kliknite na "OK".
5. Sada je biblioteka instalirana i spremna za upotrebu.


## Korišćenje biblioteke

Da biste koristili LCD_I2C biblioteku, sledite sledeće korake:

1. Uključite biblioteku u svoj Arduino projekat dodavanjem sledeće linije na početak programa:

```cpp
#include <lcd1602i2c.h>
```

2. Instancirajte objekat klase LCD_I2C sa odgovarajućim brojem kolona i redova na LCD-u:

```cpp
LCD_I2C lcd(16, 2); // LCD sa 16 kolona i 2 reda
```

3. Inicijalizujte LCD pozivom funkcije `begin()`:

```cpp
lcd.begin();
```

4. Koristite dostupne metode za upravljanje LCD-om, na primer:

```cpp
lcd.clear(); // Briše ekran
lcd.setCursor(0, 0); // Postavlja kursor na prvu kolonu prvog reda
lcd.print("Hello, World!"); // Ispisuje tekst na LCD
```

## Metode

Ova biblioteka sadrži sledeće metode:

- `begin()`: Inicijalizuje LCD.
- `clear()`: Briše ekran.
- `setCursor(col, row)`: Postavlja kursor na određenu poziciju (kolonu i red).
- `write(value)`: Ispisuje jedan karakter na LCD.
- `print(str)`: Ispisuje string na LCD.
- `printAt(col, row, str)`: Ispisuje string na određenoj poziciji (kolona i red).
- `printInt(value)`: Ispisuje celobrojnu vrednost na LCD.
- `printFloat(value, decimalPlaces)`: Ispisuje decimalnu vrednost na LCD sa određenim brojem decimalnih mesta.
- `scrollDisplayLeft()`: Pomeranje teksta na LCD-u ulevo.
- `scrollDisplayRight()`: Pomeranje teksta na LCD-u udesno.
- `createChar(location, charmap)`: Definiše korisnički karakter na LCD-u.

## Primer koda

```cpp
#include <Wire.h>
#include <lcd1602i2c.h>

LCD_I2C lcd(16, 2); // LCD sa 16 kolona i 2 reda

void setup() {
  lcd.begin();
  lcd.print("Hello, World!");
}

void loop() {
  // Glavna petlja
}
```

Ovaj primer koda inicijalizuje LCD sa 16 kolona i 2 reda, a zatim ispisuje "Hello, World!" na LCD.

## Zaključak

LCD_I2C biblioteka olakšava upravljanje LCD-om 16x2 preko I2C komunikacije. Uz pomoć ove biblioteke, možete jednostavno kontrolisati LCD i prikazivati različite informacije na ekranu. Slobodno je proširite i prilagodite prema svojim potrebama.

Napomena: Ova biblioteka je implementirana za Arduino platformu.