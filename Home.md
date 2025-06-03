Welcome to the Mi-pagina-web wiki!
 <!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Tienda de Frutas</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f9f9f9;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #4CAF50;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      padding: 1rem;
    }
    .fruit-card {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      padding: 1rem;
      text-align: center;
    }
    .fruit-card img {
      width: 100%;
      height: auto;
      border-radius: 10px;
    }
    .fruit-card h3 {
      margin: 0.5rem 0;
    }
    .fruit-card p {
      color: #444;
      margin: 0.5rem 0;
    }
    .buy-button {
      background-color: #4CAF50;
      color: white;
      padding: 0.5rem 1rem;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .buy-button:hover {
      background-color: #45a049;
    }
  </style>
</head>
<body>

<header>
  <h1>Tienda de Frutas</h1>
  <p>Las frutas más frescas al mejor precio</p>
</header>

<main class="container">
  <div class="fruit-card">
    <img src="
        
        " alt="Manzana">
    <h3>Manzana</h3>
    <p>$1.00 cada una</p>
    <button class="buy-button">Comprar</button>
  </div>

  <div class="fruit-card">
    <img src="https://via.placeholder.com/200?text=Banana" alt="Banana">
    <h3>Banana</h3>
    <p>$0.50 cada una</p>
    <button class="buy-button">Comprar</button>
  </div>

  <div class="fruit-card">
    <img src="https://www.bing.com/images/search?view=detailV2&ccid=SWOmvNFP&id=AB5C119AEF0F2A7CABD091D0C5FF9F81E6A504C7&thid=OIP.SWOmvNFPsaFiIZDVgCceZwHaD4&mediaurl=https%3a%2f%2fnaranjasluna.es%2fwp-content%2fuploads%2f2023%2f01%2fbeneficios-de-las-naranjas-de-valencia.jpg&cdnurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR.4963a6bcd14fb1a1622190d580271e67%3frik%3dxwSl5oGf%252f8XQkQ%26pid%3dImgRaw%26r%3d0&exph=630&expw=1200&q=naranja&simid=608043224221427033&FORM=IRPRST&ck=73418FF260D382C7C71A98D56A5E9997&selectedIndex=1&itb=0
        " alt="Naranja">
    <h3>Naranja</h3>
    <p>$0.75 cada una</p>
    <button class="buy-button">Comprar</button>
  </div>
</main>
 <title>Código QR en HTML</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 2rem;
    }
    #qrcode {
      margin-top: 20px;
    }
  </style>
</head>
<body>