# Tempo que importa — exemplo de clone com roteiro novo

Roteiro inventado (`assets/roteiro.txt`) na mesma estrutura do vídeo de referência
`references/proposito-de-deus`: gancho no cartão branco → explicação → crescendo em três →
frase-eco no cartão preto em serifa itálica → ordens → gancho repetido no fechamento.

- **Voz:** narração sintética local (Piper, voz pt_BR "faber"), não a voz do pregador.
- **Imagem:** filmagem do palco do vídeo de referência, sem som, recortada para evitar os grafismos
  gravados ("Dívida", "DEUS") e ampliada para esconder as legendas gravadas.
- **Tempo:** WhisperX local alinha o roteiro à narração; legendas, cartões e estilos seguem as palavras.

Refazer o recorte do palco (arquivo não versionado):

    npx hypit media cut references/proposito-de-deus/source.mp4 --keep 5.4:18.1 --keep 20.6:26.6 --keep 29.2:53.0 --to palco.mp4
    ffmpeg -i palco.mp4 -an -c:v copy productions/tempo-que-importa/assets/palco.mp4

Renderizar:

    npx hypit build productions/tempo-que-importa/runs/final.svrun --runtime ./hypit.runtime.json --follow
