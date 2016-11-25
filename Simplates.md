Simplates are a combined file format that describe how a page works. They're self inclusive so everything that page does is inside the simplate. For example, this simplate will Log some data to the terminal, and display a page with their favorite random number.

``` elixir
require Logger

:page

Logger.info("Page loaded")
rand_num = :rand.uniform(10)

:page

My favorite random number is <%= rand_num %>
```