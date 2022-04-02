| Symbol | Function |
| --- | --- |
| `A` or `a` | Activate Letter mode. When a number is outputted, it outputs the letter value of the number(0 = a, 1 = b, 2 = c). To output a space, the number should be 26(`A` for uppercase, `a` for lowercase). |
| `0` | Restore number mode. |
| `>` |  Move to the next cell. |
| `<` |  Move to the previous cell. |
| `/` | Move to the 20th cell. |
| `\` | Move to the first cell. |
| `+` | Increase the current cell's value. This can only be used in number mode. |
| `-` | Decrease the current cell's value. This can only be used in number mode. |
| `O` or `o` | Explode the current cell(Restore the value to 0). |
| `=` | Output current cell value. |
| `^` | Output current cell key. |
| `?` | Get input from user. The value is stored in the 21st cell. |
| `&` | Increase multiplication/division number. |
| `!` | Decrease multiplication/division number. |
| `*` | Multiply cell value by multiplication/division number. |
| `` ` `` | Floor Divide cell value by multiplication/division number. |
| `#` | Make the next cell this cell's value. If the cell is the 20th, then the 1st cell will have the value. |
| `(..._#)` | A Loop. The `#` is a number which is how many times to repeat the loop, and `...` is the code. Ex: `(a=0_4)`. This would output `a` 4 times. |

