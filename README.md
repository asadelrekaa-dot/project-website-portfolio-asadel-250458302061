01. Buat File HTML
Bikin file baru misalnya index.html, lalu isi dengan kode berikut:

<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tailwind CDN Example</title>
  <!-- Load Tailwind CSS from CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen">
  <div class="text-center">
    <h1 class="text-4xl font-bold text-primary mb-4">
      Hello world! 👋
    </h1>
    <p class="text-lg text-gray-700">
      Ini versi Tailwind <span class="text-secondary font-semibold">CDN</span> — tanpa instalasi.
    </p>
  </div>

</body>
</html>
