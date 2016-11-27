Simplates are a combined file format that describe how a page works. They're self inclusive so everything that page does is inside the simplate. For example, this simplate will Log some data to the terminal, and display a page with their favorite random number.

``` elixir
# Once
require Logger

[----]

# Every
Logger.info("Page loaded")
rand_num = :rand.uniform(10)

[----]

My favorite random number is <%= rand_num %>
```

Simplates follow an easy format, pages are seperated by `[----]` and the first two pages are Elixir code, anything after those two pages is a template. In the example above `require Logger` is executed once when the server is started, it's context is saved and whenever a user visits the page, it executes the second page. 

## File Extension
Simplates normally have a .spt extension, 

## Automatic Negotiation
Simplate file names can also end in a extension that describes their primary type. If a simplate has an extension only one template page is allowed. And will automatically be served up via it's mime type.

## Simplate Negotiation
Inside each template in a simplate, you can define a specific "mime type" that the page will be served with.

-- Coming Soon --
