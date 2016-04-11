Here are some example configuration files that I tested on some websites :+1: 

[WuxiaWorld](http://www.wuxiaworld.com) :

```json
[
  {
    "Parser": "XPath",
    "BaseAddress": "http://www.wuxiaworld.com/tdg-index/tdg-chapter-1/",
    "NextButtonSelector": "//@href[text() = 'Next Chapter']",
    "ChapterTitleSelector": "//article//strong",
    "ChapterContentSelector": "//*[@class='entry-content']//p[position() > 2 and position() < last()]",
    "Author": "Unknown",
    "Date": "2016-03-18T13:24:36.2855417+01:00",
    "Title": "Tales of Demons And Gods",
    "Description": "Translated by Thyaeria"
  }
]
```
THe only thing that hould change between the different stories on wuxiaworld should be the `BaseAddress`
