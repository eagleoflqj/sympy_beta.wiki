# Short term
## Improve web worker
Currently if a user enters a complicated expression, the web worker will hang. Although UI doesn't freeze, nothing can be computed. And if the user refreshes the page, things will get worse: reload kernel, and do exactly the same computation.
### Possible steps
* Implement a worker pool at https://github.com/LibreService/my_worker. The number of active worker and backup worker should be configurable. Backup worker is used to reduce waiting time when an active worker is killed.
* Implement UI change. Allow user to skip current computation (for a card) or all pending computations (for the page). Limit the frequency of killing, as we don't want all workers die at the same time.
## Better UI/UX
* The step card generated after clicking step button has no margin top.
* After clicking step button, the button should disappear immediately.
* Integration steps should be cached for integration card, as steps for it just redoes the same calculation.
* Revive variable choose functionality. E.g.: integrate x+y, should compute $\int x+y \mathrm{d}x$ by default but allows user to choose $\int x+y \mathrm{d}y$
* Mathlive keyboard sometimes doesn't show. This is a random behavior happens on my Firefox and Brave on Ubuntu.
## Code refactor
* `BetaCard` template is a mess.
* Upstream latex patch.
# Mid term
## Rewrite `parse_expr` with lark or something else
Better not ANTLR as it needs Java environment. SymPy Beta already needs node and Python, and I don't want to import Java at this time.

It needs rewriting as the function rely on Python's eval/compile. It also do some transformations, but based on token stream level. I want to support parsing equations, and context-sensitive parsing (to handle ambiguity smart, e.g. `i*i` should be -1 while `Sum(i, (i, 1, 5))` should be 15)
## Better integration with SciPy to provide numerical solutions
* I'm not familiar with SciPy's ability, but there must be something that is worth doing. E.g. linear programming.
## Shorten loading time
Even though the packages are cached by browser, loading time is huge, and every refresh is a pain. Is there a way to save the state of WASM to browser and restore from it after a refresh? If so, will it shorten loading time?
# Long term
## Learn more from Wolfram Alpha
Some cards of it are easy, while others aren't. Some functionalities will never be implemented though, e.g. map (no, ABSOLUTELY no politics in Open Source project) and currency (no 3rd party API).
## Deal with a huge project
We can always move dependencies to free available CDN, but we don't want to load them altogether. Better do it on-demand.
## Improve NLP
Currently, rule-based NLP is the only explainable way to translate NL to math target. I implemented the framework in an intuitive but maybe not efficient nor extensible way. Glad to see new implementations that can pass all current tests and handle more complicated cases.