# Newbie Guide To Puppeteer / Playwright
This is a brief guide intended to help new developers get up and running with `Puppeteer` and `Puppeteer-Extra`. Additionally any good off-site guides can be linked to as recommended reading.

Although learning a new language can be intimidating for a new developer, try not to get overwhelmed and tap out looking for a silver bullet. Anything "off the shelf" in regards to automation are notoriously poorly written, are unlikely to achieve your specific goals, and are much easier to detect than a custom solution. 

#### Tip
> Whenever it gets hard, think about this; when you're reflecting on your life 30 years from now, would you have preferred to have learned an incredibly valuable skill, or used that time playing video games / binge watching tv?

<img src="https://media.giphy.com/media/ZIqbJ5Tbm6N0I/giphy.gif" height="200" />


## 🎭 Why Puppeteer / Playwright? (or _"Why Selenium Won't Work"_)
Many new developers to Puppeteer come from a Python/Selenium background. Unfortunately Selenium post-2019 is notoriously easy to detect _`(TODO: Add sources)`_, and most operators facing off against advanced anti-bot vendors have migrated. 

## 🕵‍♂ Why am I being detected?
If you've found this repo, it's safe to assume your use-case for Puppeteer / automation is not for browser-testing your own website. This means you've already encountered anti-bot detection countermeasures, or are about to _(lol)_. 

<img src="https://media.giphy.com/media/2mG3TDbUTFY5UznyjS/giphy.gif" height="200" />

This is a much longer topic than can be adequately described here, but one blog that provides very well-articulated descriptions of just how easy it is to detect un-hardened automation tools is Antoine Vastel's blog which can be found here: https://antoinevastel.com

Although (for obvious reasons, given his position) he can't describe most current detection methods, I would consider absorbing every post as "required reading" as an introduction to understanding what you are up against.


## 👨‍🔧 Setting up your environment

Ok, enough talk, let's get started...

#### Installing Node
First up you'll need to install Node:
- [With Node Version Manager (NVM)](https://itnext.io/nvm-the-easiest-way-to-switch-node-js-environments-on-your-machine-in-a-flash-17babb7d5f1b)
- [With Direct Installation](https://nodejs.org/en/download/)
- [Beginners Guide To Node](https://itnext.io/introduction-to-node-js-a-beginners-guide-to-node-js-and-npm-eca9c408f9fe)

#### Choosing An IDE
Then you'll need an good TypeScript friendly IDE:
- [VS Code (Free) (Popular)](https://code.visualstudio.com/)
- [WebStorm (Paid $5.90/m)](https://www.jetbrains.com/webstorm/)

<img src="https://media.giphy.com/media/mBCTckh8N3YKfrNDqm/giphy.gif" height="200" />


## 🧠 Understanding Modern JavaScript 
If you've never worked with Node-based JavaScript or your prior experience is with old-school web-based JS, there's a lot to learn. But remember; every hour you spend learning this part pays 10x dividends down the line.

### Async/Await/Promises
- https://javascript.info/async-await
- https://alligator.io/js/async-functions/
- https://medium.com/javascript-in-plain-english/async-await-javascript-5038668ec6eb

### Classes
- https://thecodebarbarian.com/an-overview-of-es6-classes
- https://www.javascriptjanuary.com/blog/es6-classes
- https://www.digitalocean.com/community/tutorials/understanding-classes-in-javascript

### Arrow Functions
- https://codeburst.io/javascript-arrow-functions-for-beginners-926947fc0cdc
- https://medium.com/beginners-guide-to-mobile-web-development/everything-you-need-to-know-about-es6-arrow-functions-and-lexical-this-19cce1a49bdf

## 🛡 TypeScript
Given the `Puppeteer` and `Puppeteer-Extra` projects are written in TypeScript its recommend you start developing in TypeScript from the start to become familiar with the patterns and avoid learning bad habits (with vanilla JavaScript is prone to due to lack of strong typing / rules).

<img src="https://media.giphy.com/media/o37e1VlwzOvFS/giphy.gif" height="200" />


Below are some good introductory guides which you should read before starting your first project:
- https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html
- https://dev.to/mlittle17/a-simple-introduction-to-typescript-5051
- https://dev.to/wpreble1/introduction-to-typescript-32k
- https://medium.com/javascript-in-plain-english/introduction-to-typescript-7-types-interface-21caf1758f1b
- https://medium.com/javascript-in-plain-english/typescript-in-a-few-words-d9f24647ee49
- https://serokell.io/blog/why-typescript

## 👶 First Project
Use the guides above to develop a basic app that does some "Hello World" type stuff into your console. 
Here's another one to get you started: https://code.visualstudio.com/docs/typescript/typescript-tutorial

#### Tip
> A lot of the information published around modern JavaScript is targeted at browser. For automation, you need to focus entirely on Node guides for now - don't bother making anything web-based, you won't be using that skill-set, so trying to absorb this additional context is just going to lead to confusion.

Now you've gotten your head around the basics of a Node-based script, start looking at very simple demo projects of `Puppeteer`. 

Here's some resources to get you going:
- https://www.aymen-loukil.com/en/blog-en/google-puppeteer-tutorial-with-examples/
- https://github.com/checkly/puppeteer-examples

Broadly speaking, your first code should look something like this (extra points for using ES6 syntax):

```typescript
// We'll only need to import one package for this, make sure you've installed it with `npm install puppeteer/puppeteer`...
import Puppeteer from "puppeteer"

// We'll start with a self-executing async function.
(async () => { 
  // First let's create a new Browser instance.
  const browser: Puppeteer.Browser = await Puppeteer.launch({headless: false})
  // Then we need to instantiate a new Page.
  const page: Puppeteer.Page = await browser.newPage()
  // How about we take a quick screenshot of Google?
  await page.setViewport({ width: 1280, height: 800 })
  await page.goto('https://www.google.com')
  await page.screenshot({ path: 'myscreenshot.png', fullPage: true })
  // Always clean up your browser after use.
  await browser.close()
})()

```


After you've mastered that, then move on to making your own stealth-enabled project based on `Puppeteer Extra` (this library!).

## 🌿 Expanding Your Project
As your project grows, you'll find you need to start abstracting components out of your single `demo.ts` file you've been working on to avoid a huge file that is impossible to follow.

There isn't really any common project structure enforced by default, but you will typically have an `app.ts` or `index.ts` file that bootstraps your app and responds to commands.

`// TODO: Would be great if someone can describe a typical Puppeteer project structure in more detail here`

## More to come! 
Feel free to contribute / edit!

<img src="https://media.giphy.com/media/11ZG6rpSpmMBfa/giphy.gif" height="200" />
