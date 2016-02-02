reCAPTCHA
---
https://developers.google.com/recaptcha/  

Tutorial
---
https://developers.google.com/recaptcha/docs/display  

```
<html>
  <head>
    <title>reCAPTCHA demo: Explicit render after an onload callback</title>
    <script type="text/javascript">
      var widgetId1;
      var onloadCallback = function() {
        widgetId1 = grecaptcha.render('html_element', {
          'sitekey' : '6Lc9AhcTAAAAANMVrX3cYO7CwP67dmrUVGnbU5p5'
        });
      };
    </script>
  </head>
  <body>
    <form action="javascript:alert(grecaptcha.getResponse(widgetId1));" method="POST">
      <div id="html_element"></div>
      <br>
      <input type="submit" value="Submit">
    </form>
    <script src="https://www.google.com/recaptcha/api.js?onload=onloadCallback&render=explicit"
        async defer>
    </script>
  </body>
</html>
```

Samples
---
[bootstrap3-contact-form](https://github.com/jonmbake/bootstrap3-contact-form)