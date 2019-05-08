You don't need to modify any template or Django code. 

You can either locate the following line and set Google Analytics ID in settings/base.py

```
# Google Analytics ID
GA_ID = ''
```

**Or**, better still, add/replace this line in settings/local.py on the live website instance (requires ssh access to the live server):

```
# Google Analytics ID
GA_ID = ''
```

Make sure you test the request to Google from the live home page. Open your browser debugging tools and looks at the network tab, you should see a request to Google analytics.