# Project records

Project records follow the same logic and procedure as a [journal article](journal). There are 2 different project pages. One page shows the current projects and another one shows the project archive.  

To add (or edit) a new project navigate to `content/project` and either add a new folder or edit the `index.md` file of the project record that you want to create/modify.  

## The current project template to use is: 

```
---
title: "Project title here"
summary: "A brief description of the project that will be highlighted in the project card"
tags:  
- "microbiome"
- "Metagenomics  "
- "Metatranscriptomics"  
- "Mercury " 

date: "2016-04-27T00:00:00Z"
show_date: "false"  
share: "false"  

# Optional external URL for project (replaces project detail page).
external_link: ""

image:
  caption: "Photo by XXXX"
  focal_point: "Smart"

links:
#- icon: twitter
#  icon_pack: fab
#  name: Follow
#  url: "https://twitter.com/your-project-twitter-handle"
url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides: ""

# After the following line (---) there is a free markdown block where you can use all formatting options needed to showcase your project information. This information will be displayed when clicking either in the project image or the project title in the maiun projects page.
---

## The project
A pilot study will be performed in the facilities of AFESA Medio Ambiente S.A. using dregded Hg contaminated sediments as a proof of concept of the developed MER-CLUB technology.

## Main objetives

MER-CLUB will target the largely unexplored diversity of marine Hg detoxifiers, the isolation of novel detoxifying marine strains, and their application in a clean-up system based on immobilized bacteria able to operate in dredged marine sediments.
Combined bioaugmentation and biostimulation strategies will be evaluated and scaled up, from experimental microcosms to a bioreactor pilot study. The clean-up system will serve as a proof of concept for further development and commercial implementation facilitated by strong stakeholder involvement.   


## Results and Impacts

MER-CLUB will enhance the cooperation of six international high-level research groups and an enterprise to build a multidisciplinary partnership towards the objective of designing a novel, pre-marketable Hg clean-up system for restoring Hg-impacted marine environments.
Up to 4 jobs will be created for specialization in Hg bioremediation, and stakeholders and the general public will be engaged by active strategies of dissemination.

## Pilot study

A pilot study will be performed in the facilities of AFESA Medio Amiente S.A. using dregded Hg contaminated sediments as a proof of concept of the developed MER-CLUB technology.
These areas of expertise and their large experience will support the implementation of the scientific knowledge generated in MER-CLUB:

- Disassembly, demolition, scrapping and selective valorisation of industrial facilities (such as chlor-alkali plants),  
- Research and treatment of contaminated soils, aquifers and industrial ruins,  
- Integrated waste management and emergency response.  


```

## Project archive

Older projects have their own page at [content/project-archive](https://github.com/pablo-icm/emm/tree/main/content/project-archive). Older projects have a different template that you can edit following the same logic as before: A folder for each project with an `index.md` file:  

```
---
title: "Title of your project"
authors:
- "Name1 lastName1"
- "Name2 lastName2"
date: "2021-01-01"
publishDate: "2021-01-01"
publication_types:
- "project"
funding: "Funding agency name/acronym"
start: "Start year"
end: "End year"
abstract: "Markdown text with your project abstract. This information will be showed when clicking in the project title at the main page"
--- 

```



## Things that may break the project record or project-archive record (and even the website)

- The file begins and ends with a line that has 3 hyphens: `---`.
- Add as many authors as you like, BUT they have to have each their own line.  
- Always use quotes `"` in the title and in the summary/abstract. Sometimes, markdown formatting codes can break the page when they are at the start or end of a line. You can use them in all the fields as a good practice.   
- `publishDate` refers to the date when a particular record was published in the website. Dates in the future will not be shown in the website until that date.  
- If your project doesn't have a particular field you can leave it empty (between "").  



