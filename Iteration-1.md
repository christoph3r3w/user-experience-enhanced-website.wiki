# Design

## UI-states & UML diagram
a visualization of the ui-states and the UML diagram for the posting of the share and like data

![Screenshot 2024-04-18 232553](https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/9079f05c-adb5-4ff9-8704-76661148d749)


# Build
I started by refactoring my code 
this entailed reducing redundant node code, streamlining my HTML by adding components with partials, adding width and height to my Img elements to reduce layout-shifting, and removing clutter CSS code.


 


## Node & Express 


  

> Show with partial commits your progression

## HTML
I made my like and share buttons into partials, allowing them to work as components that can be rendered on the client side.
> [like/share commit](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/bf8feefac6e35df5815d1f2e8e916d0dd17a8cee)


### Layout-shift
Layout shifting refers to the phenomenon where elements on a webpage move unexpectedly during the loading process. This occurs when content loads dynamically or changes size after the initial render

to prevent this we give the asset a defined width and height. 
> I did the following here : [commit ](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/ef2934f57fbc3a03c939e2339cd622e2c4f50731)

### responsive image
To ensure responsive images on your site, you should provide multiple formats and file sizes for your `<img>` or/and `<picture>` tags.
I have done this like this: 


## CSS
The client wanted us to integrate our concepts into the general design. so tried adding the following
* a change to the latest articles 
<img width="418" alt="layout update" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/d0ae1bd1-0bf4-4299-9dc8-ada165f3622c">

> [ experimental feature](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/4d17602faa7f40bef3fdb0575b5f536889d900cf) and [styling for experimental feature ](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/b4b15616a31e33783a37c4f6650c1dabfa35998a)






## Principles and conventions

### CLS

### PE

### Core web vitals


# Test

## HTML validation
I validated my HTML and these were the results:

![validation post HTML ](https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/9cdc819c-e2a0-4d49-8008-63b8d7882769)

most of the issues had to do with nesting principles. for example, you can not nest a `<p>` element in a `<span>` or `<h3>`.
 which can be fixed in my next iteration. 



## Performace

I did the following to test the performance of the site

* **First lighthouse test**

![Screenshot 2024-04-18 234740](https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/8c42ad29-a0d8-47d5-bfba-5953f35fba4e)

> AND MORE...

> * Multiple device test
> * accesibility
> * User test with classmate issues



