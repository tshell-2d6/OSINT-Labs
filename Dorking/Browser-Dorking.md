# Summary
Dorking is the simple method of using a web browser with specific search operators, to narrow down results within a search engine to achieve a higher percentage of accuracy. What is unique is 
that each browser can utilize the same dorking terms. Some terms are more complex than others, but each one have their own unique use case depending on what you're searching for. For this lab, 
we aregoing to use 4 web browsers: Google Chrome, Mozilla Firefox, Microsoft Bing, and Yandex. 
## Google
The more familiar of all 3 web browsers. The simplest way of dorking on Google is to put your search term in between quotation marks. The quotes tell the search engine to only look for webpages that include the text within them. For example, let's say we want to do research on google dorking. To use the quotes would look like this: 

```
"Google Dorking"
```
Under the tools tab on chrome, we can see the number of search results go down by a lot. As of 12/2026 the number of results unquoted is 18.4 million, and quoted is only 88,000. That is a 99.6% decrease from the unquoted search. 

To narrow it down even more, we'll add in the AND modifier to add another word to our search. For better results, we'll insert that 2nd search term within quotes as well. Going back to our example, we can add *OSINT* to our search: 

```
"Google Dorking" AND "OSINT"
```
As of 12/2026, the number of results went from 88,000 to 41,600, or over half of the original refined search.
## Attachments
Let's change gears for a second. Now let's say that we want to find websites that include attachments like a .xlsx, .pdf, .docx .pptx, etc. We can add the variable *filetype* to the search. Along with that, to add to the type of website to search, we will also add the *site* variable. When we return to our example, it should look like this: 
```
"Google Dorking" AND "OSINT" site:.com filetype:pdf
```

As of 12/2026, this search narrows the number of our results down to just 666. Feel free to try these searches yourselves and see how many results you come up with.

Now, there are many more variables to use to dork your Google searches. You can find more terms and variables for dorking on Google Chrome [here](https://cybelangel.com/blog/google-dorks-cheat-sheet-2026/).
## Bing
To access Microsoft Bing, you can use any regular browser you want. You just have to change the search engine it uses. However, for this example we're
going to use Mozilla Firefox. To change the search engine in Firefox, enter the search engine settings by going to ** Settings > Search** and select Bing as the search engine. While a lot of the search variables are similar to those in google, some may vary in terms of sysntax. An example would be like this: 
```
"Google Dorking" AND "OSINT" (Security)
```
This search format will pull results that include the *Google Dorking* and *OSINT* terms, but leave out any webpages that have the word *Security*. There are plenty of other modifiers to use, and more to explore. You can find more keywords for bing [here](https://support.microsoft.com/en-us/bing/advanced-search-keywords), and more search options [here](https://support.microsoft.com/en-us/bing/advanced-search-options). 

## Yandex

<!--https://www.exploit-db.com/google-hacking-database 
https://support.google.com/websearch/answer/2466433?hl=en
https://seosly.com/blog/yandex-search-operators/--> 


