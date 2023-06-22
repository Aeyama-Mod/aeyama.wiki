<!DOCTYPE html>
<html>
<head>
  <title>Popup Button</title>
  <script>
    function showPopup() {
      var popup = window.open("", "Popup", "width=200,height=200");
      popup.document.write("<html><head><title>Popup</title></head><body>");
      popup.document.write("<h1>Popup Button</h1>");
      popup.document.write("<button onclick=\"alert('Popup button clicked!');\">Click Me</button>");
      popup.document.write("</body></html>");
    }
  </script>
</head>
<body>
  <h1>Click the button to open a popup</h1>
  <p>JS work? time to see</p>
  <button onclick="showPopup();">Open Popup</button>
</body>
</html>
