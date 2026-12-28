# 🎲 Lucky Number Game

A small, fun JavaScript game with a desi Hinglish twist. Enter your name, get a random number, and see what you've won!

## How It Works

1. The game asks for your name.
2. It picks a random number from 0 to 12.
3. It prints your name, your number and your prize in the console.

## Prize Table

| Lucky Number | Prize |
|:---:|---|
| 12 | 1000 rupees |
| 10 | 150 rupees |
| 9 | 2 rupee wala chocolate |
| 7 | Ek chai at Global canteen ☕ |
| 2 | 5000 rupees (jackpot!) |
| 1 | 100 rupees |
| 0 | Ek chocolate 🍫 |
| Any other | Kuch nahi mila, phir se try kar! |

Each number is equally likely, so you have a 7 in 13 (about 54%) chance of winning something.

> This game is just for fun. No real money or prizes are involved.

## How to Run

Save the code as `script.js`. The game uses `prompt()`, so it runs in a web browser, not directly in Node.js.

1. Create an `index.html` file in the same folder:

   ```html
   <!DOCTYPE html>
   <html>
     <body>
       <script src="script.js"></script>
     </body>
   </html>
   ```

2. Open `index.html` in your browser and enter your name.
3. Press `F12` and open the **Console** tab to see your result.
4. Refresh the page to play again.

## Sample Output

```
Juwari Name : RAHUL
Lucky Num: 7
Global ke canteen mai ek chaiiiiii
```

## Concepts Used

- Variables (`const`, `let`)
- Arrays
- `if...else if` conditions
- `Math.random()` and `Math.floor()`
- `prompt()` and `console.log()`
- String method `toUpperCase()`

## Future Improvements

- Show the result on the web page instead of the console
- Handle the case where the user cancels the name prompt
- Add a "Play Again" button
- Store prizes with their numbers to replace the long `if...else` chain
