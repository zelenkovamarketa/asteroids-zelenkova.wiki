# 1 Úvod

## 1.1 Účel
Vytvoření aplikace WPF která bude sbírat informace z webových stránek NASA pomocí JSON a bude sloužit pro účel vzdělávání o tělesech Sluneční soustavy.

## 1.2 Konvence dokumentu
Dokument slouží k vymezení požadavků a vlastností programu, mezi programátorem a veřejností.

## 1.3 Pro koho je dokument určený
Dokument je určený pro tvůrce programu a pro všechny, kteří chtějí program použít.

# 2 Celkový popis

## 2.1 Produkt jako celek
Aplikace bude poskytovat aktuální informace o objektech nacházejících se ve Sluneční soustavě pomocí NASA API.

## 2.2 Funkce
Rozdělení informací o objektech Sluneční soustavy do jednotlivých celků tak, aby byly srozumitelné a intuitivní.

## 2.3 Uživatelské skupiny
Tento projekt je určen pro veřejnost.

# 3 Požadavky na rozhraní

## 3.1 Uživatelská rozhraní
Aplikace bude vytvořena ve Windows Presentation Foundation (WPF). Tato aplikace je určena pro systém Windows 7 a novější.

## 3.2 Softwarová rozhraní
Aplikace je určena pro počítače s operačním systémem Windows 7 a novější, bude využívat NASA API, tudíž pro správnou funkci programu je nutné internetové připojení.

# 4 Vlastnosti systému

## 4.1 Obecné vlastnosti
Systém bude obsahovat seřazené objekty Sluneční soustavy, ke kterým budou po kliknutí přiloženy náležité informace, které budou získány pomocí NASA  API.

## 4.2 Scénáře
Uživatel spustí aplikaci na zařízení, které je připojené k internetu, z nabídky si zvolí objekt o kterém chce informace zobrazit, program požadované informace následně vypíše. V případě, že zařízení není k internetu připojeno, v aplikaci vyskočí okno, jež toto oznámí.
