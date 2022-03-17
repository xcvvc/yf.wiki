Welcome to the yf wiki!

The quarterly or annual process is:

identify the equity symbol lists (currently about 2600)
reduce the list into a cleaned up ticker symbol file
for each category on the web community portal
     for each symbol
          
grab the page from the webpage
keep either line 19 or 21 of the page

after all the pages are collected (about 20 thousand of them)

for each category
     for each symbol

look through the page and parse out the html tags, keeping only enough to identify the content between the tags.

Current issues for 2022:

The web portal continues to change the format regularly, three major changes in the past year.
the symbol list sources are mixed between unix and windows end of line
the finance community portal uses some -a and some .a for different classes of stock.
about 300 companies have no analysis reporting on the finance portal, making them a priority to look at first.

future development

translate the parsed information into table form for sql.

   