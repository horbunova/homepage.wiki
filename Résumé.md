***

This document explains how HTML & CSS were used to create a web page with a résumé in it. A witty tiny text that I removed from here told about what we paid attention to while creating our layout. But we will rather go right to the point. Okay, go — start with index.html. It's allowed to have one `<head>` element, followed by one `<body>` element, everyone knows that.

## `<head>`

It includes `<meta>` and `<link>` tags that can be better understood by looking at the source code of **[index.html](https://github.com/horbunova/homepage/blob/master/index.html)** 

&#128029; `<base>` tag fetches the external resources relative to the path defined in the `<base>` tag, even if the website is being served from the local development machine.

&#128029; [base.css](https://volodymyrkushnir.com/assets/stylesheets/base.css) can be included on any webpage using the following string:
```
<link rel="stylesheet" href="https://volodymyrkushnir.com/assets/stylesheets/base.css"> 
```

## `<body>`

Since the only `<main>` tag is required for the `<body>`, let's take a closer look into it.

### `<main>`

It all starts with the `<main>` container which wraps the `<article>` block that is positioned in the center of the screen so that left, right, and top margins are equal. The very page has a frame of a specific color - `MediumVioletRed` because its style attribute includes border-color property. 

Pages will reduce their width and padding relative to the browser viewport width - the page has **an adaptive** layout. It snaps into place because the page is serving something different because of the browser or device it is viewed on.

### Content 

Content is structured using the `.grid`, which is based on the 16 column grid implementation from the excellent Semantic UI framework. The following fragment of the stylesheet file **`base.css`** divides our page into `/* Rows */`:

```css
.grid > .row {
  position: relative;
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: inherit;
  align-items: stretch;
  width: 100% !important;
  padding: 0rem;
  padding-top: 1rem;
  padding-bottom: 1rem;
}
```

and the following - into `/* Columns */`:

```css
.grid > .column:not(.row),
.grid > .row > .column {
  position: relative;
  display: inline-block;
  width: 6.25%;
  padding-left: 1rem;
  padding-right: 1rem;
  vertical-align: top;
}
```

All columns in a grid must specify their width as the proportion of the total available row width, e.g. `.four.wide`, `.eleven.wide, etc`. Initial **`index.html`** file determines the page with the following structure: 

```html
<div class="stackable grid">
  <div class="row">
    <div class="three wide center aligned column">
      <!-- Avatar -->
    </div>
    <div class="thirteen wide column">
      <div class="stackable grid">
        <div class="sixteen wide column">
          <!-- Name, job, contacts -->
        </div>
        <div class="sixteen wide mobile only column">
          <div class="divider"></div>
        </div>
        <div class="sixteen wide column">
          <!-- Intro -->
        </div>
      </div>
    </div>
  </div>
  <div class="row">
    <div class="sixteen wide column">
      <div class="fat divider"></div>
    </div>
  </div>
  <div class="row">
    <div class="ten wide column">
      <!-- Experience -->
    </div>
    <div class="six wide column">
      <!-- Languages -->
      <!-- Skills -->
      <!-- any other secondary info -->
    </div>
  </div>
</div>
```