# Design & build
<br>

In this iteration, I focused on the principle and convention that could be applied. and the overall addition of features and design elements.
<br>

## Principles and conventions

### perceived perspective 

it takes between 245 and 748 ms for a like or share to register so I decided to add a loader 
<br>
<img width="400" alt="loader" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/e08c45ff-b4d3-4df1-b3ab-548842cfe384">
<br>
<img width="400" alt="loader" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/0c3a4809-eeb6-41c0-b3ab-b97c8eb2b7a4">
<br>
 <img width="600" alt="loader" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/8badcd8d-fe6e-4d18-bf85-076a219d6a02">

```Javascript

        // add loader
	this.classList.add('loader');

	// loading state done
	this.classList.remove('loader');

```




> [loader commit](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/f16b5dac44469513529ddc88c763a224fa28c145)

### responsive images 

adding responsive images was not possible, there were no alternative formats of the images in the database. its possible to add a plugin to do the converrtion but that has not come to fruition since we do not have control of the api  

### PE

we had to test if our website for sprint 10 was progressively enhanced

Due to us being taught that we need to start with the contents of the website `HTML` and then work on the styling, it was relatively easy to show how progressively enhanced the website was.


> CSS and javascript disabled 

![Untitled video](https://github.com/christoph3r3w/progressive-enhancement/assets/144007933/2f0f0f83-4fb8-4811-9069-9124af8a2599)


> CSS and javascript enabled 

![redpers css](https://github.com/christoph3r3w/progressive-enhancement/assets/144007933/25cd582a-72bf-4c32-aee8-d63e999e74c8)

### Core web vitals



> server-side :  [general server side changes](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/b6b2e67b4a4b6d203246a2aebcb66b1ff0606891)

> client-side : [client side fetching](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/e5e54a4f2c9820e5a1e85e9b5e8453291f0c7e9a) and [ cleint-side fetching 2](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/ec395d35a310d44510e1d8bba2e477475578559e)

<br>

## HTML

### like and share
 I made my like and share buttons into partials, allowing them to work as components that can be rendered/updated on the client side.

> [like/share commit](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/bf8feefac6e35df5815d1f2e8e916d0dd17a8cee)




### responsive image
To ensure responsive images on your site, you should provide multiple formats and file sizes for your `<img>` or/and `<picture>` tags.
I have done this like this: 

<br>

## CSS
> The client wanted us to integrate our concepts into the general design. so i tried adding the following
> * A change to the latest articles 
> <img width="600" alt="layout update" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/d0ae1bd1-0bf4-4299-9dc8-ada165f3622c">

> > [ experimental feature](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/4d17602faa7f40bef3fdb0575b5f536889d900cf) and [styling for experimental feature ](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/b4b15616a31e33783a37c4f6650c1dabfa35998a)

> * A new header idea 

> <img width="600" alt="header update" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/11767839-72ab-4806-9b73-ac274cbac7e3">

> > commit here

<br>
<br>
<br>

## Client-side JS

### view transition
I applied view transition 

<img width="400" alt="" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/0ca70177-c301-4f2a-9c3c-503605b9f403">
<img width="400" alt="" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/e8966e7a-9880-4f71-898c-cc6c7edf487c">


[view Transition commit](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/ecc62409d53939052cd522fc70dd62882df9ca8d)

```JS
// view transition for form
			if(!document.startViewTransition){
				//remove loader
				form.classList.remove('loader');
			}else{
				document.startViewTransition(() => {
				form.classList.remove('loader');

				})
			}

					form.innerHTML = text;


```
<br>
<br>
<br>

# Test

## HTML validation
I validated my HTML and these were the results:

> most of the issues had to do with nesting principles. for example, you can not nest a `<p>` element in a `<span>` or `<h3>`.
 which can be fixed in my next iteration. 



<br>

## Performace

I did the following to test the performance of the site

* **Second lighthouse test**


> AND MORE...

> * Multiple device test
> * accesibility
> * User test with classmate issues



