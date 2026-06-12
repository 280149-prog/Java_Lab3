# Lab3 Java - JHipster Library Application

## Opis
Aplikacja monolityczna wygenerowana przy użyciu JHipster, implementująca system biblioteczny.

## Struktura bazy danych
Baza danych zawiera następujące encje:
- **Book** - książka (tytuł, ISBN, cena)
- **Author** - autor (imię, nazwisko, email)
- **Genre** - gatunek literacki
- **Member** - członek biblioteki (imię, nazwisko, email, daty wypożyczenia)

## Relacje
- **OneToOne** - Member posiada jedną Book
- **OneToMany** - Author posiada wiele Books
- **ManyToMany** - Book posiada wiele Genres

## Screeny
*Diagram ERD bazy danych*

<img width="535" height="434" alt="image" src="https://github.com/user-attachments/assets/e62458bb-408c-4066-9ecc-300ff2b22ccd" />

*Panel admina*

<img width="1446" height="590" alt="image" src="https://github.com/user-attachments/assets/ed65927c-01f4-4bc9-938c-b48b743e697f" />

*Zawartość przykładowej tabeli*

<img width="1464" height="575" alt="image" src="https://github.com/user-attachments/assets/58c7cae0-21df-414e-9afb-bc23ab2ba144" />
