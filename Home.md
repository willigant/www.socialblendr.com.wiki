We took down the Social Blendr servers, but still wanted to keep the landing page up. We did a quick 

```
wget --mirror -p --convert-links -D static.socialblendr.com,www.socialblendr.com,socialblendr.com -H -P ./socialblendr http://www.socialblendr.com
```

to download the site locally and now we're hosting it on Github Pages