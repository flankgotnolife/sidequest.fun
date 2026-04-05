[sidequest_index_html.html](https://github.com/user-attachments/files/26485635/sidequest_index_html.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SideQuest Website</title>
    <link rel="stylesheet" href="src/index.css">
</head>[sidequest_src_files.js](https://github.com/user-attachments/files/26485637/sidequest_src_files.js){
  "main.js": "import React from 'react';\nimport ReactDOM from 'react-dom/client';\nimport './index.css';\n\nfunction App() {\n  return (\n    <div className='app'>\n      <h1>Welcome to SideQuest</h1>\n      <p>This is your GitHub Pages static version.</p>\n    </div>\n  );\n}\n\nconst root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);",

  "index.css": "body {\n  margin: 0;\n  font-family: Arial, sans-serif;\n  background-color: #f5f5f5;\n  color: #333;\n}\n\n.app {\n  text-align: center;\n  padding: 50px;\n}\n\nh1 {\n  color: #222;\n}\n\np {\n  font-size: 18px;\n  color: #555;\n}"  
}


<body>
    <div id="root"></div>
[sidequest_public_files.json](https://github.com/user-attachments/files/26485636/sidequest_public_files.json){
  "manifest.json": {
    "name": "SideQuest Website",
    "short_name": "SideQuest",
    "start_url": "/",
    "display": "standalone",
    "background_color": "#ffffff",
    "theme_color": "#000000",
    "icons": [
      {
        "src": "icon-192.png",
        "sizes": "192x192",
        "type": "image/png"
      },
      {
        "src": "icon-512.png",
        "sizes": "512x512",
        "type": "image/png"
      }
    ]
  },

  "offline.html": "<!DOCTYPE html>\n<html lang='en'>\n<head>\n<meta charset='UTF-8'>\n<meta name='viewport' content='width=device-width, initial-scale=1.0'>\n<title>Offline</title>\n<link rel='stylesheet' href='../src/index.css'>\n</head>\n<body>\n<h1>You are offline</h1>\n<p>Please check your internet connection.</p>\n</body>\n</html>",

  "sw.js": "self.addEventListener('install', event => {\n  event.waitUntil(caches.open('sidequest-cache').then(cache => cache.addAll([\n    '/',\n    '/index.html',\n    '/src/index.css',\n    '/offline.html'\n  ])));\n});\n\nself.addEventListener('fetch', event => {\n  event.respondWith(caches.match(event.request).then(response => response || fetch(event.request)).catch(() => caches.match('/offline.html')));\n});"
}

    <!-- Include React and ReactDOM from CDN -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

    <!-- Main JS file -->
    <script type="module" src="src/main.js"></script>
</body>
</html>
