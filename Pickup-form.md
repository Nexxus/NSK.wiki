Pickup objects are purchase orders that should be picked up by your organisation. When an order is a Pickup, extra details, like a logistics planning, can be added. In your corporate website, you can include the pickup form which can process pickup requests into Nexxus. The minimal settup for this is:

```html
<!DOCTYPE html>
<html lang="nl">
  <head>
    <title>Nexxus pickup form test</title>
  </head>
  <body>
  
    <div id="pickupform"></div>
  
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>
    <script src="https://nexxus.eco/nsk/js/jquery.nexxus-pickup.js"></script>
    <script>
        $("#pickupform").nexxusPickup({
            recaptchaKey: 'YOURRECAPTCHAKEYASSUPPLIEDBYRECAPTCHA'
        });
    </script>
  </body>
</html>
```

All possible options and its default settings are:

```javascript
{
    recaptchaKey: '6LdzW4QUAAAAANRAfkgl8Cz4-QNUcNEJomOj5wgX',
    orderStatusName: "To plan and pickup",
    maxAddresses: 10,
    locationId: 1,
    origin: null
}
```

The form is styled by Bootstrap 3.3. The Bootstrap library is loaded if not done yet by your parent page. Please feel free to override the standard Bootstrap styling as you like.