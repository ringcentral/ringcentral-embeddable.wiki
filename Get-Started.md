## Get Started

there are two ways to integrate this widget to a web application:

### Adapter way

Just add following the following codes to a website's header. It will create a iframe in your website.

```
<script>
  (function() {
    var rcs = document.createElement("script");
    rcs.src = "https://ringcentral.github.io/ringcentral-web-widget/adapter.js";
    var rcs0 = document.getElementsByTagName("script")[0];
    rcs0.parentNode.insertBefore(rcs, rcs0);
  })();
</script>
```

### Iframe way

Create a iframe with the following codes:

```
<iframe width="300" height="500" id="rc-widget" allow="microphone" src="https://ringcentral.github.io/ringcentral-web-widget/app.html">
</iframe>
```
