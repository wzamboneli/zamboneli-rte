# Zamboneli RTE

**Zamboneli RTE** is a free real-time editor for Championship Manager 01/02. It changes players, contracts, clubs and prize money while the game is running, in English or Portuguese.

**BACK UP FIRST:** this tool changes the running game's memory, and those changes go into your save when you save the game. Always save under another name before using it. It does not modify cm0102.exe or the original database files.

## What it does

- **Players and staff:** CA, PA, attributes, positions, nationality, injuries, condition, morale and reputation
- **Contracts:** wages, value, dates, release clauses, renewals and immediate transfers
- **Loans:** loan a player to any club you choose, for up to 5 years, using the game's own loan routine
- **Status and unhappiness:** squad role, transfer listing, and the reasons a player is unhappy, which you can clear
- **Clubs:** balance, reputation, facilities, stadium and whole-squad actions
- **Scout and Best XI:** worldwide player search with filters, and the best line-up for a chosen formation
- **Analyser:** shows whether a player suits your club and division, or compares two players
- **Prizes:** TV money, league prize money and cup prize money
- **Regens:** shows which retired player each regen comes from
- **Maintenance:** finds and fixes database errors in the current game, such as duplicates or a player in two squads
- Game speed control, and amounts in GBP, EUR, USD or BRL

## Screenshots

![Worldwide player search](images/scout.png)

![Player analyser](images/analyzer.png)

![TV, league and cup prize money](images/prizes.png)

![Player attributes](images/player.png)

## Requirements

- Championship Manager 01/02, version 3.9.68
- 64-bit Windows 10 or 11
- Administrator permission, needed to access the running game
- Loans need the original 3.9.68 cm0102.exe; they do not work with cm0102_GDI.exe

There is nothing to install.

## How to use

1. Extract the whole ZIP to a folder. Keep the program next to its _internal folder.
1. Open CM 01/02, load your save, and save it under another name.
1. Open Zamboneli-RTE.exe and accept the administrator prompt.
1. Click Connect / Reload.
1. Make your changes, click that tab's save button, then save the game.

The ZIP includes a full tutorial with pictures (Tutorial-EN.html).

## Download

https://github.com/wzamboneli/zamboneli-rte/releases

## Please help test

- League prize money by final position and cup prizes have not been confirmed in a full season yet. TV money has been confirmed in game.
- The program has no paid digital signature and edits another program's memory, so Windows or your antivirus may show a warning. Scan it first if you are unsure.

To report a bug, please tell me the tab, what you did and what you expected, and add a screenshot with the bottom bar visible.

## Credits

- Inspired by CMRTE 0.1.11 by AnoXic, the Save Game Editor by Graeme Kelly, and CM Scout
- Loan function addresses: CM 01/02 function map by maxevans60 (CC BY 4.0), https://github.com/maxevans60/cm0102-function-map
- Analyser weights based on the PlayerBenchmarker study by Agevak

This is a free fan project, not affiliated with Sports Interactive or the owners of the Championship Manager brand.

## Changelog

**1.2**

- New: 100% Condition button for a single player (General tab).

**1.1**

- Fixed: nationality changes were not saved. Both nationality fields now show the game's list of nations and filter as you type.
- New: Heal Injury button for a single player (General tab). Before, you could only heal the whole squad.

**1.0**

- First public test version
