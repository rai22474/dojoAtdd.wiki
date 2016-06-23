## Lista precios de los artículo

| Artículo         | Precio unitario | Precio especial  |
| ------------- |:-------------:| -----:|
|  Paquete pañales   | 12.3 EUR |  |
|  Detergente    | 16.2 EUR     |    |
|  Aceite  | 5.23 EUR     |    |
|  Leche |  1 EUR    | 4.6 EUR 6 Unidades |
| Coca cola | 0.55 EUR     | 2 EUR 6 Unidades   |

## Añadir un nuevo artículo a la cuenta

```
Feature: Add item to a checkout
  In order to sell an item to a customer
  As a clerk
  I want to add new item 

  Scenario: Add item to an empty checkout
    Given an existing checkout with code "1"
    When a supermarket clerk want add a "Aceite"
    Then the checkout has "5.23 EUR" in the total value
```

## Añadir un artículo a la cuenta con otro existente

```
Feature: Add item to a checkout with items added
  In order to sell an item to a customer
  As a clerk
  I want to add a second item to existing account with items

  Scenario: Add item to checkout with an item added
    Given an existing checkout with code "1"
    And has "Aceite" added
    When a supermarket clerk want add a "Leche"
    Then the checkout has "6.23 EUR" in the total value
```

## Añadir un artículo con un precio especial

```
Feature: Add quantity of items to a checkout
  In order to sell an item to a customer 
  As a clerk
  I want to apply an special price

  Scenario: Apply special price when multiple articles are sold
    Given an existing checkout with code "1"
    When a supermarket clerk want add a "6" unit of "Leche"
    Then the checkout has "4.6 EUR" in the total value
```