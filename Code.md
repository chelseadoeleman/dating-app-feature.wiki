## Packages
* [Express](https://expressjs.com/)
* [Express session](https://www.npmjs.com/package/express-session)
* [Ejs](https://ejs.co/)
   * Templating engine
* [Bodyparser](https://www.npmjs.com/package/body-parser)
   * Requesting form input values
* [Slug](https://www.npmjs.com/package/slug)
   * This package I actually never used before, but it's very useful in my opinion! You definitely wouldn't want anyone injecting Javascript into your application. 
* [Dotenv](https://www.npmjs.com/package/dotenv)
* [MongoDB](https://www.mongodb.com/)
* [Nodemon](https://nodemon.io/)
   * This devDependency package just saves you a lot of time during development. 
* Babel-eslint
* Eslint
* Eslint-config-wesbos
* Eslint-plugin-html
* Eslint-plugin-import
* Eslint-plugin-prettier
* Eslint-plugin-react
* Eslint-plugin-react-hooks
* Prettier
  * Used these packages after following [Wesbos](https://github.com/wesbos/eslint-config-wesbos) tutorial on linting. The only thing I changed was using "semi": false, because I don't like to use semicolons at the end of my script. 

Something I didn't get into was [mongoose](https://www.npmjs.com/package/mongoose) this is a package I want to try out in the future to set up my database.

## Linters

## Template engine

### EJS

I chose EJS as an templating engine, because I'm most familiar with it. EJS let's you render HTML with Javascript templates. It's quite easy to implement and has the ability to work component based using the ```<%- includes %>``` function. Here is some example code from my application.

```js
<% if (data) { %>
            <section class="dog-wrapper">
                <% data.forEach(dog => { %> 
                    <article class="dog-container">
                        <a href="/<%= dog._id %>" class="view-more">
                            <div class="image-wrapper">
                                <div class="image-cropper">
                                    <img src="<%= dog.images[0] %>" alt="<%= dog.name %>">
                                </div>
                            </div>
                            <div class="content-intro">
                                <h1><%= dog.name %></h1>
                                <p>
                                    <span class="pin"></span>
                                    <%= dog.location %>
                                </p>
                            </div>
                            <ul class="content-list">
                                <% if (dog.age == 1) { %>
                                    <li><%= dog.age %> Year old</li>
                                <% } else { %>
                                    <li><%= dog.age %> Years old</li>
                                <% } %>
                                <li><%= dog.characteristics %></li>
                                <li>"<%= dog.bio %>"</li>
                            </ul>
                        </a>
                        <form action="/setlike" method="post" class="button-wrapper">
                            <button type="submit" value="dislike" class="dislike" name="likeButton"></button>
                            <button type="submit" value="<%= dog._id %>" class="like" name="likeButton"></button>
                        </form>
                    </article>
                <%  }) %>
            </section>
        <% } %>
```

Another template engine I would like to have a look at in the future is [Nunjucks](https://mozilla.github.io/nunjucks/). @Menno is very passionate about this templating engine so it would be interesting to look at in the future. When starting this project I'd never heard of it before. In the end I realised I could've done more research about templating engines. I only tried *handlebars* once, but it just wasn't working out for me. 

