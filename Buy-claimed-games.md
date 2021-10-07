If you claimed a Stadia Pro game in the past, or are currently subscribed to a service like Ubisoft+, the option to actually purchase the game won't be available on the store page anymore.

![GRID Claimed](https://i.imgur.com/rTaQOjP.png)

This usually isn't an issue, since you already "own" the game and you are free to play it. The issue comes up when a game is currently for example on sale and you would like to drop your subscription, but can't do so before the sale is already over - which results in you having to pay full price, after the game lost it's claimed status.

A (hopefully temporarily) solution to this is effectively copying the buy option from a different account (any account that can still purchase the game), which allows you to trigger the normal purchase dialog for a game, despite it currently being claimed - this includes sales and other aspects.

## How-To

On the account that can still buy the game, view the store page of the specific game you want to purchase and open up the console (F12). The following code will automatically copy the needed element and prepare it:
```
"document.querySelector('.Dim3Z').outerHTML = '" + document.querySelector('.Dim3Z').outerHTML + "'"
```
This will generate a bigger block of text - copy it entirely, except the ``` encasing it.

On the account you want to buy the game on, open the exact same store page, refresh the page (F5) and paste the text you just copied into the console. The same purchase options you had available on the account that used the code above, are now available on the account you already claimed the game with.

**Update:**

Due to changes to Chrome and TrustedHTML, this no longer works in Google Chrome - Edge still works.

![enter image description here](https://i.imgur.com/pQB9Ms1.png)

## Limitations & Possibilities
The only limitations to this are;

1. You need a second account, that can purchase the game.
2. Pro deals are only available, if the secondary account currently has Stadia Pro (including a trial) active.


The secondary account used to copy the buy options from, doesn't need to use the same language and it doesn't need to be logged in at the same time either. You *can* get a friend to generate the code for you, to avoid having to make a second account with the free trial, especially in cases where a game has a deal only for Pro members.