Do you have a Twitter account? A GitHub account? Then it's easy to set up Web Sign In.

It's as simple as connecting your website and your Twitter account with links. Add a link on your bio pointing to your homepage, and then add a link on your homepage pointing to your Twitter profile.

One more thing. The Twitter link on your homepage will require to have an additional attribute in the HTML code: rel="me". This is very important because it's what tells that the linked Twitter account is **yours**. So, for instance, if your Twitter account handle is @danirod93, you can add Web Sign In by adding the following link to your homepage:

    <a href="https://twitter.com/danirod93" rel="me">My Twitter profile</a>

And that's it. Make sure you add a link to your homepage on your Twitter bio as well.

Same thing can be done with GitHub:

    <a href="https://github.com/danirod" rel="me">My GitHub profile</a>

Once again, make sure you don't forget to add rel="me" to the link!

Then, [use DummyAuth](How-to-use) or another web sign in form such as [IndieAuth.com](https://indieauth.com) or [IndieLogin.com](https://indielogin.com) to test that you can log in using your homepage and that you can validate your identity using your Twitter account or your GitHub account.