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



#### Code Quality (or _"Tidying Up Your Crappy Code with Marie Kondo"_)

You'll want to enforce some code style as well to avoid your code becoming a mess...

<img src="https://media.giphy.com/media/mBCTckh8N3YKfrNDqm/giphy.gif" height="200" />

For this, we'll use ESLint and Prettier:

- **Prettier** 
  - https://prettier.io/
  - https://github.com/prettier/prettier
  - https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode

- **ESLint** 
  - https://eslint.org/
  - https://github.com/eslint/eslint
  - https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint
  - https://www.digitalocean.com/community/tutorials/linting-and-formatting-with-eslint-in-vs-code


##### Installation
```shell
$ npm i -D typescript eslint  prettier 
$ npm i -D eslint-config-prettier eslint-plugin-prettier @typescript-eslint/parser  @typescript-eslint prettier/@typescript-eslint
```

There's lots of ways to configure Prettier and ESLint, but here's a few example files to get you started. Create each one of these files in the root of your project and configure your IDE to use them.

##### .eslintrc.json
```json
{
  "parser":  "@typescript-eslint/parser",
  "extends": [
	"plugin:@typescript-eslint/recommended",
	"plugin:prettier/recommended",
	"prettier/@typescript-eslint"
  ],
  "plugins": [
	"@typescript-eslint",
	"prettier"
  ],
  "rules":   {
	"semi":                               [
	  "error",
	  "never"
	],
	"no-debugger":                        "off",
	"no-console":                         0
  }
}
```
##### .prettierrc.json
```json
{
  "semi": false
}

```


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

#### Vanilla Puppeteer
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

#### Puppeteer Extra
Vanilla Puppeteer is nice and all, but how do I make it _...stealthy?_ 🕵‍♂

<img src="https://user-images.githubusercontent.com/65471523/97958057-94c98480-1e00-11eb-9e18-3b2a80211a7d.png" height="300" />


Here's a basic demo using `Puppeteer Extra` with the `Stealth` plugin. As an exercise, see if you can convert this vanilla ES6 JavaScript to TypeScript!

```js
// Import our required tooling.
import puppeteer from "puppeteer-extra"
import stealth from "puppeteer-extra-plugin-stealth"

// Let's use some commonly used defaults to help us "hide" in the crowd...
const options = {
  headless: false,
  ignoreHTTPSErrors: true,
  args: [
    "--no-sandbox",
    "--disable-setuid-sandbox",
    "--disable-sync",
    "--ignore-certificate-errors",
    "--lang=en-US,en;q=0.9",
  ],
  defaultViewport: { width: 1366, height: 768 },
}

;(async () => {
  // Before we start, let's enable the Stealth plugin.
  // In practice, you'd generally enable a bunch of specific evasions you require, but for now the defaults will be fine.
  puppeteer.use(stealth())

  // Create a new browser and initialize a page.
  const browser = await puppeteer.launch(options)
  const page = await browser.newPage()

  // Let's scrape some data from a "scrape-friendly" site!
  // We'll generally want to wait for the page to fully load which is acheived by waiting for the networkidle2 event.
  await page.goto("https://scrapethissite.com/", { waitUntil: `networkidle2` })

  // On the homepage, we want to find the button that links to the list of lessons.
  const exploreSandboxButton = await page.$(`section#hero a[href="/pages/"]`)

  // If we can't find the button, it means something went wrong!
  if (!exploreSandboxButton) {
    throw new Error(`Could not find sandbox button!`)
  }

  // Click the button with a delay between mousedown and mouseup events. In practice you would randomise this.
  await exploreSandboxButton.click({ delay: 5 })

  // Once we click the button the browser will start navigation to the next page, so let's wait for that.
  await page.waitForNavigation({ waitUntil: "networkidle2" })

  // Unfortunately the way Puppeteer (currently) scrolls is very easy to detect, so we'll need to send a raw CDP command.
  // This is a just a bit of fun for the demo. In practice you would loop this with random distances util you reach your target Y position.
  await page._client.send("Input.synthesizeScrollGesture", {
    x: 0,
    y: 0,
    xDistance: 0,
    yDistance: -100,
  })

  // If the element we are looking for doesn't exist, there's no point continuing.
  const pagesDiv = await page.$("div#pages")
  if (!pagesDiv) {
    throw new Error(`Could not find pages container!`)
  }

  // Normally we'd avoid executing on-page JS where possible, but this is a good way to demonstrate how to execute a script within the page.
  const lessonList = await page.evaluate(async () => {
    let results = []

    // Get all the divs with the class "page", this is our list of Lessons.
    const lessons = document.querySelectorAll("div.page")

    // Parse the important information from each div.
    lessons.forEach((lesson) => {
      results.push({
        title: lesson.querySelector("h3.page-title").innerText,
        description: lesson.querySelector("p.lead").innerText,
      })
    })

    // Return the results we have scraped.
    return results
  })

  // If everything worked on-page, we should have a collection of lessons!
  console.log("Lessons: ", lessonList)

  // Clean up
  await page.close()

  // Exit!
  process.exit()
})()

```

## 🌿 Expanding Your Project
As your project grows, you'll find you need to start abstracting components out of your single `demo.ts` file you've been working on to avoid a huge file that is impossible to follow.

There isn't really any common project structure enforced by default, but you will typically have an `app.ts` or `index.ts` file that bootstraps your app and responds to commands.

`// TODO: Would be great if someone can describe a typical Puppeteer project structure in more detail here`

## More to come! 
Feel free to contribute / edit!

<img src="https://media.giphy.com/media/11ZG6rpSpmMBfa/giphy.gif" height="200" />
