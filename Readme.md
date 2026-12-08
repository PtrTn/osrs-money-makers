# About
Calculates profit margins for [Oldschool Runescape](https://oldschool.runescape.com/) money makers that can be configured in a CMS back-end

## Example overview for money makers
The overview screen shows all configured recipes and their calculated profit per hour.
These are sorted by most to least profit and have special markers indicating high-fluctuation or low trade volume warnings.

![Profit overview](docs/images/profit-overview.png)

## Admin dashboard
Shows all configured recipes for which profit per hour will be calculated based on finished products, ingredients en throughput per hour

![Admin overview](docs/images/admin-overview.png)

## Recipe edit screen
A recipe consists of a combination ingredients and their respective quantity, a finished product and a throughput per hour which can be edited

![Recipe edit](docs/images/admin-edit-recipe.png)

# Usage

## Commands
This app contains multiple commands used for refreshing item information, images, prices and price history.

```shell
## Downloads images for each item from [oldschool wiki](https://oldschool.runescape.wiki/)
bin/console app:update:images

## Adds and updates item data (id, name and description) from [oldschool wiki](https://oldschool.runescape.wiki/)
bin/console app:update:items

## Fetches a 7-day price history from [oldschool wiki](https://oldschool.runescape.wiki/) for any item used in a recipe, used for calculating volume and price fluctuation warnings
bin/console app:update:history

# Fetches price data for all items from [oldschool wiki](https://oldschool.runescape.wiki/) and stores those used in any recipes
bin/console app:update:prices
```

# Installation
To run the project yourself, follow these steps

1. Clone (your fork of) the github repo
```shell
git clone git@github.com:PtrTn/osrs-money-makers.git
```
2. Install php packages
```shell
cd osrs-money-makers
composer install
```
3. Configure a database matching `.env` credentials (or overwrite its details with a `.env.local` file)

4. Initiliaze the database and its schema
```bash
bin/console doctrine:database:create
bin/console doctrine:migrations:migrate
```
5. Download item and image data
```shell
bin/console app:update:items
bin/console app:update:prices
bin/console app:update:images
```
6. Setup example recipes (or configure some yourself in the `/admin` screen)
```shell
bin/console doctrine:fixtures:load
```
7. Populate historic data for example recipes
```shell
bin/console app:update:history
```
8. Run symfony server (or another webserver of your choice)
```shell
symfony server:start --no-tls -d
```
9. Open the [recipe overview](http://127.0.0.1:8000) or [admin page](http://127.0.0.1:8000/admin) and explore