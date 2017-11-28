## Assignments

Work on your final projects!

---

## Resources

* **Layouts & CSS**
  * [Bootstrap](https://getbootstrap.com/docs/3.3/) will let you setup grid structure and start with a general "reset" with available style abilities using pre-defined class names.
    * _N.B. - Bootstrap just released version 4.0-beta. Since this is very new, I would recommend using version 3.3 as there are other great tutorials online that work with version 3.* that you can Google for code examples, etc._
* **JavaScript & DOM Manipulation**
  * [jQuery](http://jquery.com/) will let you access and make changes to your HTML DOM structure. It also contains a lot of utilities and functions to do some interesting things, such as handling mouseovers, form submit events, etc.
* **Animation & Effects**
  * [three.js](http://three.js)
  * [paper.js](http://paperjs.org/)

---

## Hosting your web site online

There are many places to host your web site online depending on your needs. For the purposes of your final project, you can host them online using either GitHub Pages or Glitch.com.

Glitch.com provides an in-browser code editor & live preview combined with the ability to host a web page online. This is great to see your changes and test your code. However, unlike Github, you can't save versions of your code by code commits, so if you make a bad edit, you won't be able to revert your changes. So each provides the ability to host web site content but do so through different methods.

### Glitch.com (Recommended)

1. Goto [Glitch.com](https://glitch.com).
1. Tap on "Sign In" in the top right and signup with your Github or Facebook account. _(I recommend this so that you don't loose your code later on!)_
1. Tap on "Start a new project" and choose "Create a Website"
1. From there, start editing and adding your content.
    * Glitch will create your `index.html` file to get you started, along with a `script.js` for your JavaScript and a `styles.css` for your stylesheet. You can use these as a foundation for your project.
    * It also auto-creates a unique name. You can edit that by tapping on the name in the top left and editing it.
    * Images should be uploaded into the `assets` folder. Drag-n-drop the image, copy the URL it generates, and post that into your HTML.
    * Your edits are auto-saved like a Google doc. However, unlike Github, it does not let your revert to older changes, so be careful about how much you edit and change content. If you want to make a backup, you can
      * Tap on your project name in the top left.
      * Choose "Advanced Options", then choose "Download Project".

### GitHub Pages

With Github pages, you can code on your computer and them commit & push the changes to make them go live. But to do so, you need to follow a few steps.

1. Open Terminal and go into your code folder for your repo.
1. Create a new empty branch called `gh-pages` with the following command:
    ```
    git checkout --orphan gh-pages
    git reset -- *
    git rm -rf *
    ```
1. Create your new files (`index.html`, `styles.css`, `script.js`, etc).
1. Commit your changes and push to your repo under the `gh-pages` branch.
1. Open github.com and go to your repo.
1. Tap on "Settings" and scroll down to the section that says "Github Pages".
1. In the "Source" dropdown, choose "gh-pages" and tap "Save".
1. Scroll down again and your code should be available at the URL displayed. It might take a minute for changes to take effect.