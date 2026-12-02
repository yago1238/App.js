# E se a Lua chegasse perto da Terra? (vídeo 3D)

Animação em three.js, renderizada quadro a quadro em MP4.

- Ver ao vivo: sirva a pasta (ex.: `npx serve .`) e abra `index.html`.
- Gerar o vídeo: `npm install` (instala o Playwright e baixa o Chromium) e depois `npm run render`. Precisa do ffmpeg instalado.
  - Padrão: 1080x1920 vertical, pronto para Shorts/Reels/TikTok, salvo em `out/lua.mp4`.
  - Horizontal: `node render.mjs out/lua.mp4 30 1920 1080`.
  - Já tem um Chromium? Use `CHROMIUM_PATH=/caminho/do/chrome npm run render`.
- Ao vivo, a cena se ajusta sozinha: janela mais alta que larga usa o enquadramento vertical.

Cenas em `src/scenes.js`. Texturas da Terra e da Lua são geradas no código (`src/textures.js`).
Escala: 1 unidade = raio da Terra; a distância da Lua é comprimida na imagem e o valor real aparece no texto.
