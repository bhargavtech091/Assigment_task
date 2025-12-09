# Task 3 — Make (Integromat) Automation

Form HTML:
```html
<!doctype html>
<html>
  <body>
    <form id="leadForm" action="https://hook.integromat.com/YOUR_UNIQUE_WEBHOOK" method="POST">
      <label>Name: <input name="name" required></label><br>
      <label>Email: <input name="email" type="email" required></label><br>
      <button type="submit">Submit</button>
    </form>
  </body>
</html>
```
