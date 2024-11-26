# Thesis records

Thesis records follow the same logic and procedure as a [journal article](journal). Navigate to `content/thesis` and either add a new folder or edit the `index.md` file of the thesis record that you want to modify.  

The publication type for thesis is `phdthesis`, and there are a  different set of fields that have to be added. The URL to the thesis document can be the one in Digital CSIC. 

The Thesis template to use is: 

```
---
title: "Add your title here, between quotes. You can use markdown format for *italics* or **bold** typeface""
authors:
- "Name1 LastName1"
date: "2022-02-18"
publishDate: "2022-02-18"
publication_types:
- "thesis"
type: "phdthesis"
publication: "University Name"
supervisor:
- "Name1 LastName1"
- "Name2 LastName2"
abstract: "Paste here your abstract"
links:
- name: "URL"
  url: "http://hdl.handle.net/XXXXXXXX"
---
```

## Things that may break the thesis record (and even the website)

- The file begins and ends with a line that has 3 hyphens: `---`.
- Add as many supervisors as you like, BUT they have to have each their own line.  
- Always use quotes `"` in the title and in the abstract. Sometimes, markdown formatting codes can break the page when they are at the start or end of a line. You can use them in all the fields as a good practice.   
- Publication_types should always be "thesis"  
- Type should always be "phdthesis" (indexing issues that need to be fixed)
- `publishDate` refers to the date when a particular record was published in the website. Dates in the future will not be shown in the website until that date.  
- If your publication doesn't have a particular field you can leave it empty (between "").  




