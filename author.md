# Editing your personal page

The staff personal pages are in the `content/authors` folder. Each EMM member has 2 files, and `_index.md` file and a profile picture that **must** be named `avatar.jpg` (or `.png`). If you want to add a new member see here how to create a new folder and a new `_index.md` file.   
 
<br>

![authors-folder](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/author-general-view.png)

<br>

## Change your profile information

The default view is to see the different fields of the `_index.md` file in a table. You can see the raw code clicking on the `raw` button. If you want to edit an author profile you need to delete the `_index.md` file and click on the "Edit" button (a pencil in the upper right corner). 

<br>

![edit buttons](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/author-select-index-file.png)

<br><br>

Add or edit the content of the file following the [author template guide](https://github.com/pablo-icm/emm/wiki/author#author-template) and when you are done, click on [Commit changes](commitChanges) (green button) to make changes permanent.  

<br>

![edit profile](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/author-edit-index-file.png)

<br><br>


## Changing your profile picture

First you need to delete your `avatar.jpg` picture (if you had one). 

<br>

![delete picture](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/delete-file.png)

<br><br>

[Commit](commitChanges) changes and now upload a new picture (remember that the picture name has to be "avatar.jpg" or "avatar.png"):  
<br>
![upload picture](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/upload-file.png)

<br><br>

Drag and drop the file:  
<br>

![upload picture](https://github.com/pablo-icm/emm/blob/main/static/images/wiki/upload-file-2.png)

<br><br>

And [commit changes](commitChanges).


# Author template

Here you have a fairly self-explanatory template for your author profile. Things to note: 

- Be aware of the spelling of your name if it has a middle name initial. Be consistent with your name spellin, mainly if you have a middle name or an initial followed with a period.  
- The "weight" field is only to sort the user profiles alphabetically within their organizational group (see below). If you are adding a new profile, check the weigth of the profile that should be displayed before and add a higher number. At the moment, there's a gap of 10 numbers between all members, so as this parameter can be edited without having to change all the profile weights when adding someone new.   
- You can add as many interest or Education lines following the format of the template, but try to write no more than 5 for each category.  
- There is a "selected papers" section. This is a Markdown(markdown) section that you can use to highlight some of your more relevant contributions. It says selected papers, but it colud be something else, as it is somewhat a free text field. Nevertheless, try to keep it for your relevant scientific contributions that have no place in the full bio section (see below). You can remove this section if you want.  
- You can remove as many social icons and links as you want. Please leave the mail icon at least.  

```
---
# Display name. This is how your name will be displayed. Although it may differ from your name in the database, it is encouraged that you use the same spelling everywhere. 
title: "Name I. lastName"

# Full Name (for SEO)
first_name: "Name I."
last_name: "Lastname"
weight: "80"

# Username (this should match the folder name)
authors:
- "name-i-lastname"

# Pronouns (optional). This will appear under your role/position section. Use `*` to show italics.
pronouns: "*(they/them)*"

# Is this the primary user of the site? 
# Don't touch
superuser: "false"

# Role/position (See below for possible options)
role: "Staff scientist"

# Organizations/Affiliations (Add another one besides ICM if you have more than one)
organizations:
  - name: "Institut de Ciències del Mar (ICM-CSIC)"
    url: "https://www.icm.csic.es/"

# Short bio (displayed in user profile after expanding journal articles, thesis, etc...)
bio: "I am an EMM member"

interests:
  - "Interest 1"
  - "Interest 2"
  - "... "
  - "Interest N"


education:
  courses:
    - course: "PhD" 
      institution: "University Name"
      year: "2020"
    - course: "BsC"
      institution: "University Name"
      year: "2015"

# Free section to highlight some contributions (not only papers). Edit at will but keep within the scope.
selected_papers: |
   ### Selected papers
   - Wallace, Alfred Russel. 1855. On the law which has regulated the Introduction of New Species. Annals and Magazine of Natural History, including Zoology, Botany, and Geology 16: (September): 184-196.
   - Watson, J., Crick, F. Molecular Structure of Nucleic Acids: A Structure for Deoxyribose Nucleic Acid. Nature 171, 737–738 (1953). https://doi.org/10.1038/171737a0

# Social/Academic Networking
social:
  - icon: envelope
    icon_pack: fas
    link: "mailto:yourName@icm.csic.es"
  - icon: twitter
    icon_pack: fab
    link: "https://twitter.com/yourTwitterHandle"
  - icon: google-scholar
    icon_pack: ai
    link: "https://scholar.google.com/your-scholar-URL"
  - icon: orcid
    icon_pack: ai
    link: "https://orcid.org/your-ORCID"
  - icon: researchgate
    icon_pack: ai
    link: "https://your-research-gate"
  - icon: github
    icon_pack: fab
    link: "https://github.com/your-github"
  - icon: instagram
    icon_pack: fab
    link: "https://www.instagram.com/your-insta"
  - icon: linkedin
    icon_pack: fab
    link: "https://www.linkedin.com/in/yourLinkedIn/"
  - icon: globe
    icon_pack: fas
    link: "https://www.your-personal-website"

# Organizational groups that you belong to (for People widget)
#   Possible values: "Staff scientists", "Technicians", "Postdoctoral scientists", "Predoctoral scientists"
user_groups:
  - "Staff scientists"
---

Use the end of the file (note that this text is below the 3 `---`) You can add your full bio, 
research interests, etc... Note that you don't have to use quotes ("") here and that you 
can make use of all the markdown formatting for typeface, links, images, etc... 
```

