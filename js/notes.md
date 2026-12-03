## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | ... | 101 |
| C2 | ... | 102 |
| C3 | ... | 1 |
| C4 | ... | true |
| C5 | ... | false |
| Order of D1 to D5 | ... | ... |

## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?

G2 uses spread ({ ...record, obtained: 10 }) to create a new copy of record, so changing copy.obtained leaves record.obtained untouched (9 vs 10). G3 assigns const same = record, which creates a second reference to the exact same object in memory rather than a copy, so same.obtained = 1 changes record.obtained to 1.


2. Why is F2 undefined, and how would you fix it?

In F2, read is written as an arrow function (() => this.label), and arrow functions do not have their own this binding—they inherit this from the surrounding outer scope instead of the broken object. You fix it by writing read() as a regular shorthand method (read() { return this.label; }), so this refers to the object calling the method.


3. When is ?? better than || ?

?? (nullish coalescing) is better when 0, "" (empty string), or false are valid values you want to keep, because it only falls back on null or undefined. || treats any falsy value—including 0—as missing and replaces it with the fallback (0 || "default" evaluates to "default", while 0 ?? "default" keeps 0)

4. Which error name did JSON.parse produce for single-quoted text?

JSON.parse produces a SyntaxError because valid JSON requires double quotes around strings and property names, not single quotes ({'bad': 1}).

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?

JSON.stringify converts JavaScript objects and arrays into a JSON text string so localStorage.setItem can store them. When reading data back with localStorage.getItem, JSON.parse converts that text string back into usable JavaScript objects or arrays.