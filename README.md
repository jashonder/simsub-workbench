```markdown
# Simple Substitution Cipher Workbench

The Workbench helps you solve simple substitution ciphers by hand. Paste a cryptogram, try letter substitutions, and see your guesses update throughout the message.

## Load and solve a cipher

1. Paste your cryptogram into **Ciphertext** and click **Load cipher**. The Workbench uses A–Z and collapses pasted line breaks and extra spaces into single spaces.
2. In **Working text**, click a cipher letter and type your guess. The guess appears beneath every occurrence of that cipher letter.
3. Keep typing to enter consecutive guesses. After each guess, the input moves forward to the next unknown letter, skipping spaces, punctuation, and letters that already have a guess. For example, you can type `THAT` straight through when the first `T` fills in the second.
4. To revise a guess, click the letter again and type a replacement. Press **Space** in the open input box to clear the guess. **Show letter counts** displays how often each cipher letter appears.

## Read or edit the keys

Both key boxes update as you solve. You can also edit a substitution by clicking a letter in either box’s top row.

- **K1** shows ciphertext → plaintext (`CT:` above `pt:`). If cipher letter `Q` stands for plaintext `e`, click `Q` and type `e`.
- **K2** shows plaintext → ciphertext (`pt:` above `CT:`). To enter the same guess here, click `e` and type `q`. K2 displays `Q` in uppercase.

## Copy, save, or start over

- **Copy solution** copies the full working plaintext at any stage. Unknown letters become dashes (`-`). Spaces and punctuation are preserved.
- **Copy excerpt** becomes available once every cipher letter in the message has a guess. It copies as many whole words from the start as fit within 50 characters, including spaces and punctuation.
- **Copy alphabet** copies the key from its own box as exactly 26 uppercase letters or dashes, with no spaces.
- **Save work** stores the current cipher and guesses in your browser. Use **Restore saved work** on the same page in the same browser to resume. Each save replaces the previous one.
- **Reset guesses** clears your substitutions so you can start the same puzzle again. **Clear cipher** empties the Workbench for a new puzzle.

Inspired by the American Cryptogram Association’s [Solve a Cipher!](https://www.cryptogram.org/resource-area/solve-a-cipher/).
```
