# Design

During this sprint, I focused on the design for the UI states and some general design aspects

<br>

## UI-states & UML diagram
A visualization of the ui-states and the UML diagram for the posting of the share and like data

<img width="800" alt="UI-states & UML diagram" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/9079f05c-adb5-4ff9-8704-76661148d749">

<br>
<br>
<br>


# Build
I started by refactoring my code 
this entailed reducing redundant node code, streamlining my HTML by adding components with partials, adding width and height to my `<Img>` elements to reduce layout-shifting, and removing clutter CSS code.

<br>

## Node & Express 

for the cleint-side, I learned and implemented an `if-else` statement that checks if it's possible to fetch the needed API data to the client. and if that doesn't succeed, for example, if javascript is turned off, it will switch and fetch the data through the server side.

```node
if (request.body.enhanced) {
						
	res.render(`./partials/like.ejs`, 
         {
	  post: {id:request.params.id},
	  direct: {likes:newLikes}
         })
 } else {
         res.redirect(301, `/posts/${request.params.id}`);
					}

 ```

> server-side :  [general server side changes](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/b6b2e67b4a4b6d203246a2aebcb66b1ff0606891)

> client-side : [client side fetching](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/e5e54a4f2c9820e5a1e85e9b5e8453291f0c7e9a) and [ cleint-side fetching 2](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/ec395d35a310d44510e1d8bba2e477475578559e)

<br>

## HTML

### like and share
I made my like and share buttons into partials, allowing them to work as components that can be rendered/updated on the client side.
```HTML
<form method="post" action="/post/<%= post.id %>/likes">
	<p>Aantal keer liked: <span id="like_count"><%= direct.likes %></span></p>

	<input type="hidden" name="like" value="like">

	<button type="submit">
		<svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  ....  0 0 1 2 2l-1 5a2 3 0 0 1 -2 2h-7a3 3 0 0 1 -3 -3" /></svg>
	</button>
	
</form>

```
> [like/share commit](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/bf8feefac6e35df5815d1f2e8e916d0dd17a8cee)


### Layout-shift
Layout shifting refers to the phenomenon where elements on a webpage move unexpectedly during the loading process. This occurs when content loads dynamically or changes size after the initial render

to prevent this we give the asset a defined width and height. 
> layout shift : [commit ](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/ef2934f57fbc3a03c939e2339cd622e2c4f50731)

### responsive image
To ensure responsive images on your site, you should provide multiple formats and file sizes for your `<img>` or/and `<picture>` tags.
I have done this like this: 

### loading optimization 

> need to be documented 

<br>

## CSS
The client wanted us to integrate our concepts into the general design. so i tried adding the following
* A change to the latest articles 
<img width="600" alt="layout update" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/d0ae1bd1-0bf4-4299-9dc8-ada165f3622c">

> [ experimental feature](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/4d17602faa7f40bef3fdb0575b5f536889d900cf) and [styling for experimental feature ](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/b4b15616a31e33783a37c4f6650c1dabfa35998a)

<br>

* A new header idea 

<img width="600" alt="header update" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/11767839-72ab-4806-9b73-ac274cbac7e3">

> [Dynamic header commits](https://github.com/christoph3r3w/user-experience-enhanced-website/commit/84a070795c15584f107ad9b005ba984955690c93)

<br>
<br>
<br>

## Principles and conventions

### CLS

### PE

### Core web vitals

<br>
<br>
<br>

# Test

## HTML validation
I validated my HTML and these were the results:

most of the issues had to do with nesting principles. for example, you can not nest a `<p>` element in a `<span>` or `<h3>`.
 which can be fixed in my next iteration. 

<img width="800" alt="validation post HTML" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/9cdc819c-e2a0-4d49-8008-63b8d7882769">

<br>

## Performace

I did the following to test the performance of the site

<br>

* **First lighthouse test performace**

when doing a desktop performance test most of the pages of the site scored 92.

It scored low for the total block time, and I tried to mitigate this by removing clutter JS code 

![Screenshot 2024-04-18 234740](https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/8c42ad29-a0d8-47d5-bfba-5953f35fba4e)

when doing a mobile performance test most of the pages of the site scored 99.

It scored low for the total block time, and I tried to mitigate this by removing clutter JS code 

<img width="800" alt="performace 2" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/8d5e4188-b923-4c69-863a-471441ea1748">

<br>
<br>

* **First lighthouse test accessibility**

when doing a desktop accessibility test most of the pages of the site scored 81.

<img width="800" alt="accessibility" src="https://github.com/christoph3r3w/user-experience-enhanced-website/assets/144007933/3d176718-2c0b-4e20-809d-2f692994bef0">




> AND MORE...

> * Multiple device test
> * User test with classmate issues



