If you claimed a Stadia Pro game in the past, or are currently subscribed to a service like Ubisoft+, the option to actually purchase the game won't be available on the store page anymore.

![Before](https://i.imgur.com/fYIvh0v.jpg)

This usually isn't an issue, since you already "own" the game and you are free to play it. The issue comes up when a game is currently for example on sale and you would like to drop your subscription, but can't do so before the sale is already over — which results in you having to pay full price, after the game lost it's claimed status. The same goes for games you previously purchased, where you can't claim a second copy (you effectively paid for), because you already "own" the game.

A (hopefully temporarily) solution to this is effectively copying the buy/claim option from a different account (any account that still has the needed buy/claim option available), which allows you to i.e. trigger the normal purchase dialog for a game, despite it currently being claimed - this includes sales and other aspects.

## How-To

### Copying the purchase/claim option
On the account that still has the option available, view the store page of the specific game you want to purchase/claim and open up the console (Rightclick -> Inspect -> Console tab). The following code will automatically copy the needed code:
```
document.getElementsByClassName('xPDr9b HgPG2b')[document.getElementsByClassName('xPDr9b HgPG2b').length - 1].outerHTML
```
This will generate a bigger block of text - copy it entirely, except the ``` encasing it. This is the code for the purchase/claim option you need later on - you can store it in a text file, send it to a friend (if you generate this option for him) and more.

### Inserting the purchase/claim option
On the account you want to buy the game on, open the exact same store page the code was generated for, refresh the page (F5) and again using the console, execute the following command:
```
document.getElementsByClassName('xPDr9b HgPG2b')[document.getElementsByClassName('xPDr9b HgPG2b').length - 1]
```
This will display a `div` element in the console. Copy the entire code you (or a friend) generated previously and then right-click the new `div` element in the console, selecting "Edit as HTML". This will switch from the console to the elements tab, with your cursor being in a selected text box. Hit `Ctrl+A` to select everything in it, followed by `Ctrl+V` to paste the previously copied code into it, replacing the existing code. When done, click anywhere in the window, outside of the text box, to apply the changes.

You can now close the console/elements window itself and the purchase/claim option you copied will be visible on the current account.

![After](https://i.imgur.com/Q6tQUoY.jpg)

## Limitations & Possibilities
The only limitations to this are;

1. You need a second account, that can purchase/claim the game.
2. Pro deals are only available, if the secondary account currently has Stadia Pro (including a trial) active.
3. The offer has to be theoretically available for your account — you can't i.e. purchase a game with a Pro deal, that isn't available in your country.

## Issues

1. Leaving the page open for too long can render the newly copied purchase/claim option to be non functional
2. Copying a claim option results in a option to claim the game, but clicking it only displays a spinner-type animation. This doesn't mean that the process didn't work, claiming a game just lacks a visual notification, due to Stadia normally replacing/removing the button after claiming a game.


The secondary account used to copy the buy/claim options from, doesn't need to use the same language and it doesn't need to be logged in at the same time either. You *can* get a friend to generate the code for you, to avoid having to make a second account with the free trial, especially in cases where a game has a deal only for Pro members, or you want to claim a currently available but already purchased game.