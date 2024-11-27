# Markdown

Markdown is a lightweight markup language that you can use to add formatting elements to plaintext text documents. Created by [John Gruber](https://daringfireball.net/projects/markdown/) in 2004, Markdown is now one of the world’s most popular markup languages.

Using Markdown is different than using a [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG) editor. In an application like Microsoft Word, you click buttons to format words and phrases, and the changes are visible immediately. Markdown isn’t like that. When you create a Markdown-formatted file, you add Markdown syntax to the text to indicate which words and phrases should look different.

For example, to denote a heading, you add a number sign before it (e.g., # Heading One). Or to make a phrase bold, you add two asterisks before and after it (e.g., **this text is bold**). It may take a while to get used to seeing Markdown syntax in your text, especially if you’re accustomed to WYSIWYG applications.

You can find a full tutorial to learn markdown [here](https://www.markdownguide.org/basic-syntax/), but meanwhile you will find all you need to start editing the EMM site here: 

## Markdown elements 
### Headings
The following code produces: 

```
# Heading 1
## Heading 2
### Heading 3
```
# Heading 1
## Heading 2
### Heading 3

--- 

### Type format

- Bold characters:  
```
**This is bold**
```
produces:
**This is bold**

- Italics:  
```
*This is italics*
```
Produces: *This is italics*

- Strike through:  
```
~~This text is striked through~~
```
produces:
~~This text is striked through~~  

### Lists
#### Ordered list
```
1. item 1  
2. item 2  
3. item 3  
```
Produces:  
1. item 1  
2. item 2  
3. item 3  

#### Unrdered list
```
- item 1  
- item 2  
- item 3  
```
Produces:  
- item 1  
- item 2  
- item 3  

### Code
You can add verbatim text or code blocks:  
```
this is an `inline` code chunk
```
Produces: this is an `inline` code chunk  

Or you can add code blocks: 

    ```
    h <- "Hello world!"
    print(h)
    Hello world!
    ```
Produces: 
```
h <- "Hello world!"
print(h)
Hello world!
```
### Horizontal rulers

A set of three or more `-` or `*` produces a horizontal ruler: 

```
---
```   

Produces:  

---

### Links

You can make links like this: 

```
this is a link to the [EMM](https://emm.icm.csic.es) website  
```

that produces: this is a link to the [EMM](https://emm.icm.csic.es) website  

### Images

Similarly, you can add an image like this:  

```
![alt text to the image, that happens to be a rosette](https://github.com/pablo-icm/emm/blob/main/static/images/roseta-garcia.JPG)
```

Where image.jpg is a URL or a path in the project directory structure.

![alt text](https://github.com/pablo-icm/emm/blob/main/static/images/roseta-garcia.JPG)

