**Purpose**:
> `asciimoticon-core` is a library that allows users to create ASCII emoticons into their web applications with ease.

#### Author's Notes
`Asciimoticon` is name which combines the words `ASCII` and `emoticon`. I'll be using this terminology to refer to emoticons made up of letters and symbols. 

I had looked at multiple asciimoticon node modules and most of them follows a theme of having a set of predefined faces and using these mappings to replace text into an asciimoticon. For example, if you type `afraid` into a text box, the module would automatically change it to `(ㆆ _ ㆆ)`.

That's very cool, but where is the fun in that? Wouldn't it be great if you give the users power to create their custom asciimoticons instead? Wouldn't it be great if users can name their own asciimoticon creations? I then looked up an asciimoticon generator online and the closest I can get to was the [lenny face generator](https://lenny-face-generator.textsmilies.com/?cr=bW91dGh%2BNTVhX2V5ZXN%2Bdy5vMS40d19lYXJzfjE0LTE1). 

That web application gave users customisation ability; however, it lacked functionality. How does on make a *table-flip* asciimoticon in that application? How does one write text in special ASCII letters? There are no modules which allows me to do that.

I did however stumble on a web application which provided over 200 asciimoticons and allowed users to exchange words into asciimoticon. This web application is called ['Asciimoji'](http://asciimoji.com/). Version 1.0.x is based around the core functionalities of this web application. I aim to extend it into a more "developer friendly" application and add new features which developers can use to allow users in their web application freedom to customise their asciimoticon.

I started this project out of fun and interest. I hope you find it interesting as well.