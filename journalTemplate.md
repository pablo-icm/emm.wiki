# Publication template

The publication record MUST be named `index.md` and be located in a subfolder at the `content/publication` folder. This subfolder has to have a sensible name such as `author-topic-year`.  

The journal article template is quite robust, but some things can break it. Please, follow this format: 

```
---
title: "Add your title here, between quotes. You can use markdown format for *italics* or **bold** typeface"
authors:
- "Name1 lastName1"
- "Name2 lastName2"
- "Name3 lastName3"
date: "2017-06-01"
publishDate: "2024-08-05T15:04:46.505775Z"
publication_types:
- "article-journal"
publication: "*The ISME Journal*"
doi: "10.1038/ismej.2017.7"
abstract: "Paste your abstract here, markdown format is allowed"
links:
- name: "URL"
  url: "https://nature.com/URL-to-your-paper"
pages: "1372-1385"
volume: "11"
number: "6"
---
```

## Things that may break the publication record (and even the website)

- The file begins and ends with a line that has 3 hyphens: `---`.
- Add as many authors as you like, BUT they have to have each their own line, and have to be formatted exactly as their author profile name. At the moment, middle name or last name initials SHOULD NOT have a dot (`.`), it will be added automatically, but the dot in the publication record breaks the filtering option. It needs fixing some time.  For instance, you have to write
```
- Andrea G Bravo
```
and the website will ist her as `Andrea G. Bravo`. 
- Always use quotes `"` in the title and in the abstract. Sometimes, markdown formatting codes can break the page when they are at the start or end of a line. You can use them in all the fields as a good practice.   
- Publication type should always be "article-journal"  
- `publishDate` refers to the date when a particular record was published in the website. Dates in the future will not be shown in the website until that date.  
- If your publication doesn't have a particular field (i.e. number), you can leave it empty (between "").  




