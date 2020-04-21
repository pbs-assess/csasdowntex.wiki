1. CSAS formatting rules dictates that numbers be right-justified so as to more easily distinguish between small and large numbers. Text columns can either be centered or left-justified.

2. When R reads in a CSV file, anything that is not strictly numeric will be read in as a character string, with the consequence that it will be left-justified by default when generating a table.

3. Use the simplest table format possible unless you are comfortable with thew intricacies of LaTeX. Use the function `csas_table()` to create your tables. 