# Add (or edit) a new journal article to the database

## Add a new paper
When you want to add a new paper to the journal article database, navigate to `content/publication`. Then you have to create a new folder with a sensible name (like in author-topic-year) and, at least, an `index.md` file. Click in tne "Add file" button and then "Create new file".

<br>

![add new file](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/publication-create-new-file.png)

<br><br>

Then you will have to add the folder name, and when you add a final `/` a new field will open to add the new file name. The new file name MUST be `index.md` (or `cite.bib` as we'll see later):  

<br>

![new folder](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/publication-add-folder.png)

<br><br>

![new file](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/publication-add-index.png)

<br><br>

Then add the information following the [publication template](https://github.com/pablo-icm/emm/wiki/journal/_edit#publication-template) and [commit](commitChanges) changes. 

### The `cite.bib` file
You may add a `cite.bib` file for each one of your papers. This step is optional, but will add a "Cite" button below your paper reference that users can click and download a bibtex record of your paper for their bibliography manager programs (Zotero, Mendeley...). This file can be obtained from your reference manager program.

## Edit an existing paper  

Just navigate to the `index.md` or `cite.bib` file that you want to edit and click the "Edit" button at the upper right corner (pencil icon). After following the [publication template](https://github.com/pablo-icm/emm/wiki/journal/_edit#publication-template) guidelines, just click [commit](commitChanges) changes.  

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





