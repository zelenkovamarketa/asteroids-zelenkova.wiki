# 1 Úvod

## 1.1 Účel
Vytvoření aplikace WPF která bude sbírat informace z webových stránek NASA pomocí JSON a bude sloužit pro účel vzdělávání o tělesech Sluneční soustavy.

## 1.2 Konvence dokumentu
Dokument slouží k vymezení požadavků a vlastností programu, mezi programátorem a veřejností.

## 1.3 Pro koho je dokument určený
Dokument je určený pro tvůrce programu a pro všechny, kteří chtějí program použít.

# 2 Scénáře

Návrh aplikace je dostupný [zde](https://www.figma.com/file/HfhtHGfWwUq1tcrTiIhsLU/Untitled?node-id=0%3A1).

## 2.1 Všechny reálné způsoby použití
Aplikace je určena pro vzdělávací účely, nejčastější způsob využití bude tedy spuštění aplikace, zvolení požadovaného tělesa a zobrazení informací o daném tělesu. V případě, že zařízení nebude připojeno k internetu, vyskočí upozornění, jelikož aplikace ke správné funkci potřebuje připojení.

## 2.2 Typy uživatelských rolí
Vzhledem k vlastnostem programu bude pouze jeden typ uživatelských rolí a tou je uživatel.

## 2.3 Detaily, motivace, „živé“ příklady
Motivací k vytvoření programu je shrnutí hlavních dat o tělesech Sluneční soustavy, které budou jednoduše přístupné a srozumitelné.

## 2.4 Vymezení rozsahu
Software nebude ukládat historii vyhledávání těles, nebude obsahovat informace o všech tělesech Sluneční soustavy a nebude možné přizpůsobit vzhled aplikace.

## 2.5 Na co se nebude klást důraz
Menší důraz bude kladen na rychlost aplikace a složitý design. Vzhled aplikace bude hlavně jednoduchý se zaměřením na čitelnost.

# 3 Celková hrubá architektura

## 3.1 Pracovní tok
Pracovní postup začne u připojení NASA API do mého kódu, následně vytvořím uživatelskou interface a propojím ji s kódem. UI bude složena z několika drop-down menu, které umožní vybrat požadované těleso a několika tlačítek. Následně budu pracovat na formátování.

## 3.2 Hlavní moduly
Aplikace bude v jednom okně, kde bude několik drop-down menu a tlačítek, k tomu bude hlavní okno pro výpis informací.

## 3.3 Všechny detaily: obrazovky, okna, tisky, chybové zprávy, logování
Aplikace bude napsána ve WPF (Windows Presentation Foundation) v jazyce C#, bude se skládat z jednoho hlavního okna a message boxů pro výpis chyb.

## 3.4 Všechny možné toky programu a jejich projevy
Program by měl být relativně jednoduchý, bude se skládat hlavně z jednoho proudu, tím bude zvolení tělesa a zobrazení informací o něm. Další možný tok je v případě, že zařízení není připojeno k internetu, v tom případě vyskočí upozornění a v tom případě se očekává vypnutí aplikace.