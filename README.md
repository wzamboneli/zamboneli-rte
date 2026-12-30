# Zamboneli RTE

**Zamboneli RTE** is a free real-time editor for Championship Manager 01/02. It changes players, contracts, clubs and prize money while the game is running, and it brings something new to the game: the **Coach Room**. In English or Portuguese, with a full instruction manual.

**Version 2.0 is a stable release. The project is still active: more fixes and updates will come.**

[Website](https://wzamboneli.github.io/zamboneli-rte/) | [Download](https://github.com/wzamboneli/zamboneli-rte/releases/latest) | [Instruction manual](https://wzamboneli.github.io/zamboneli-rte/tutorial-en.html)

**BACK UP FIRST:** this tool changes the running game's memory, and those changes go into your save when you save the game. Always save under another name before using it. It does not modify cm0102.exe or the original database files.

## The Coach Room

The Coach Room is what sets Zamboneli RTE apart. As far as we know, no other CM 01/02 tool has anything like it: a complete staff room for your club, in its own window, reading your save while you play. It answers the questions the game leaves to you:

- Who should I loan out, and to which club?
- Would this player actually come to my club?
- Which of my tactics suits this squad best?
- Is my youngster still improving, and is his training right?
- Which players could I sign because they are not protected?

It has 11 pages: dashboard, season, contracts, offers, player, compare, training, tactics, market, scouts and loan out. It only reads the game, so it never changes your save, and potential stays hidden unless you ask for it.

![Coach Room: season](images/coach-season.png)

![Coach Room: who to loan out](images/coach-loan-out.png)

![Coach Room: offers](images/coach-offers.png)

## What the editor does

- **Players and staff:** CA, PA, attributes, positions, nationality, injuries, condition, morale and reputation
- **Contracts:** wages, value, dates, release clauses, renewals, immediate transfers and signing players without a club
- **Loans:** loan a player to any club you choose, for up to 5 years, using the game's own loan routine; end, extend or change a loan
- **Status and unhappiness:** squad role, transfer listing, and the reasons a player is unhappy, which you can clear
- **Clubs:** balance, reputation, facilities, stadium and whole-squad actions
- **Scout and Best XI:** worldwide player search with filters, and the best line-up for a chosen formation
- **Analyser:** shows whether a player suits your club and division, or compares two players
- **Feelings:** see and change the clubs and people a player likes or dislikes
- **Foreign player limits:** set them by country, per match and in the squad
- **Wage ceiling:** set the most a club can offer to players and staff
- **Prizes:** TV money, league prize money and cup prize money
- **Regens:** shows which retired player each regen comes from
- **Maintenance:** finds and fixes database errors in the current game, such as duplicates or a player in two squads
- Automatic fix for the ghost goal shown in the 91st minute
- Game speed control, and amounts in GBP, EUR, USD or BRL

## Screenshots of the editor

![Worldwide player search](images/scout.png)

![Player analyser](images/analyzer.png)

![TV, league and cup prize money](images/prizes.png)

![Player attributes](images/player.png)

## Requirements

- Championship Manager 01/02, version 3.9.68, or the Coalizão patch (CLZ V6.1)
- 64-bit Windows 10 or 11
- Administrator permission, needed to access the running game
- It does not work with cm0102_GDI.exe. In the Bosman Edition, loans and foreign player limits are blocked

There is nothing to install.

## How to use

1. Extract the whole ZIP to a folder. Keep the program next to its _internal folder.
1. Open CM 01/02, load your save, and save it under another name.
1. Open Zamboneli-RTE.exe and accept the administrator prompt.
1. Click Connect / Reload.
1. Make your changes, click that tab's save button, then save the game.

## Instruction manual

A full illustrated instruction manual comes with the program, in English and Portuguese. Open `Tutorial-EN.html` in the program folder, or [read it online](https://wzamboneli.github.io/zamboneli-rte/tutorial-en.html).

## Updating

Extract the new version to a new folder. Copy the `.json` files next to the old program and the `ct_fotos` folder, if there is one, to keep your choices and progress charts.

## Download

https://github.com/wzamboneli/zamboneli-rte/releases

## Good to know

- Growth, training and "worth selling" are estimates. The game draws player progress at random.
- League prize money by final position and cup prizes have not been confirmed in a full season yet. TV money has been confirmed in game.
- The program has no paid digital signature and edits another program's memory, so Windows or your antivirus may show a warning. Scan it first if you are unsure.

To report a bug, please tell me the tab, what you did and what you expected, and add a screenshot with the bottom bar visible.

## Credits

- Inspired by CMRTE 0.1.11 by AnoXic, the Save Game Editor by Graeme Kelly, and CM Scout
- Loan function addresses: CM 01/02 function map by maxevans60 (CC BY 4.0), https://github.com/maxevans60/cm0102-function-map
- Analyser weights based on the PlayerBenchmarker study by Agevak

This is a free fan project, not affiliated with Sports Interactive or the owners of the Championship Manager brand.

## Changelog

**2.0**

- New: Coach Room, a separate window that only reads the game. Dashboard, season, contracts, offers, player progress, player comparison, training suggestions, tactics that suit your squad, market, scouts and who to loan out.
- New: the market and offers show whether a player would come to your club, using the game's own rule.
- New: sign players without a club, end a loan, extend it, or move the player to another club.
- New: Feelings, foreign player limits and wage ceilings.
- New: automatic fix for the ghost goal shown in the 91st minute.
- New: the Connect / Reload button turns yellow when the game date has moved on.
- New: works with the Brazilian Coalizão patch, including its own exchange rates.
- Fixed: squads filled with the game's virtual players were counted as full.
- Fixed: the Regens tab refused the database when two people shared a name and birth date.
- The tutorial was rewritten with new pictures.

**1.2**

- New: 100% Condition button for a single player (General tab).

**1.1**

- Fixed: nationality changes were not saved. Both nationality fields now show the game's list of nations and filter as you type.
- New: Heal Injury button for a single player (General tab). Before, you could only heal the whole squad.

**1.0**

- First public test version
