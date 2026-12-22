# wexoq

Clock page CLK2612221230A, published 2026-12-22 12:30 UTC.

wexoq rescales a recipe written in plain text. Give it a new number of servings or a target weight for one main ingredient, and it multiplies every quantity, converts awkward units into ones that are easier to measure, and leaves the method untouched. It knows cups, tablespoons, teaspoons, grams, millilitres, ounces and pounds, and it writes fractions the way a cook would say them, so 0.333 cups comes out as one third of a cup rather than a decimal.

Installing

The tool is one Python 3 file with no third-party packages. Place it in any directory listed in PATH and give it execute permission. It needs Python 3.7 or newer. Recipes are read as UTF-8, and the scaled version is printed to standard output so you can redirect it wherever you like.

Recipe format

Each ingredient goes on its own line, starting with a quantity and a unit, then the name. Anything that does not begin with a number is treated as method text and copied through unchanged. A line ending in a colon is kept as a section heading.

    Dough:
    500 g plain flour
    1 1/2 tsp salt
    2 tbsp olive oil
    325 ml warm water
    Cook for 25 minutes at 220 C.

Examples

Double a recipe that was written for four people:

    $ wexoq --servings 8 pizza.txt
    Dough:
    1 kg plain flour
    3 tsp salt
    4 tbsp olive oil
    650 ml warm water
    Cook for 25 minutes at 220 C.

Scale from the weight of one ingredient, which is handy for bread:

    $ wexoq --scale-by "plain flour=750g" bread.txt
    scale factor 1.5 from plain flour

Convert volumes into grams for a particular ingredient:

    $ wexoq --to-metric --density "caster sugar=200" cake.txt

Keep fractions instead of decimals:

    $ wexoq --servings 3 --fractions soup.txt
    1 1/2 cups stock
    2/3 cup cream

Settings

    --servings N      scale to this many servings
    --factor X        multiply every quantity by X
    --scale-by SPEC   scale from one named ingredient and its new amount
    --to-metric       replace cups and spoons with grams or millilitres
    --density SPEC    grams per cup for a named ingredient
    --fractions       write quantities as fractions where possible
    --round STEP      round to a measuring step, such as 0.25

Outcome codes

0 means the recipe scaled successfully. 1 means an ingredient had no usable quantity; that line was copied unchanged and a warning went to standard error. 2 means the file was missing or an option was invalid.

Known gaps

wexoq does not know about baking chemistry. Scaling a cake tin or a loaf pan, adjusting cooking times, or changing yeast quantities for a longer rise are all left to you. Volume-to-weight conversion depends on the density you supply, and the built-in defaults are only rough. Ingredients written as "a pinch" or "to taste" are copied through without changes.

Common questions

Why did a quantity come out as 0.9 instead of a fraction? Fractions are only written when --fractions is set, and only when the value is close to a common measure. Otherwise a decimal is printed.

Does it change the original file? No. Output goes to standard output, so redirect it to a new file if you want to keep the result.

Can it work with metric weights only? Yes. If every line already uses grams, --servings still works and the units stay in grams.
