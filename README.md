# OOP Bank System

A console bank program in C++, built with classes: clients, users with permissions, deposits, withdrawals, transfers and currency exchange.

## What is where

| Folder | What is in it |
|---|---|
| `src/` | The program. It starts in `oopBank Project +Extensions.cpp` |
| `src/screens/` | One file for each screen the user sees |
| `src/core/` | The main classes: person, client, user, currency |
| `src/lib/` | Helpers: dates, text, input checks |
| `data/` | The text files the program reads and writes |

## Run it

Open `oopBank Project +Extensions.vcxproj` in Visual Studio on Windows and press F5. If it asks to retarget the project, accept.

The code uses a Visual Studio feature (`__declspec(property)`), so g++ does not build it.

## Data files

One record on each line, with `#//#` between the fields. `Users.txt` holds the people who can sign in, `Clients.txt` the bank clients, `Currencies.txt` the exchange rates. The program adds to `LoginRegister.txt` and `TransferLog.txt` as it runs.

The people and numbers in these files are made up. To sign in, use one of the users in `Users.txt`.
