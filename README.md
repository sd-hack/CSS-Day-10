# CSS-Day-10
<!DOCTYPE html>
<html>
<head>
  <title>Flexbox Layout</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f2f2f2;
    }

    /* Header & Footer */
    .header, .footer {
      display: flex;
      justify-content: center;   /* horizontal center */
      align-items: center;       /* vertical center */
      height: 70px;
      background: #333;
      color: white;
      font-size: 20px;
    }

    /* Flex Container */
    .container {
      display: flex;
      justify-content: space-around; /* space between boxes */
      align-items: center;           /* vertical center */
      min-height: 300px;
      padding: 20px;
      background: #ddd;
      flex-wrap: wrap; /* responsive */
    }

    /* Boxes */
    .box {
      background: #4caf50;
      color: white;
      margin: 10px;
      padding: 20px;
      text-align: center;

      flex-basis: 150px;  /* initial width */
      flex-shrink: 1;     /* allow shrink */
    }

    .box1 { flex-grow: 1; background: #e91e63; }
    .box2 { flex-grow: 2; background: #3f51b5; }
    .box3 { flex-grow: 1; background: #009688; }

  </style>
</head>

<body>

  <div class="header">My Flexbox Header</div>

  <div class="container">
    <div class="box box1">Box 1</div>
    <div class="box box2">Box 2</div>
    <div class="box box3">Box 3</div>
  </div>

  <div class="footer">My Flexbox Footer</div>

</body>
</html>

