# Cais e Porto Camboinhas — protótipo de site (MC Consultoria em TI)

Protótipo de proposta comercial. Não é o site oficial.

## Arquivos
- `index.html` — site completo (CSS e JS inline, sem framework)
- `images/` — logo e fotos capturadas do Instagram @caiseportocamboinhas em resolução de tela; trocar pelos originais em alta
- `images/hero.mp4` e `images/hero-poster.jpg` — trecho de 12 s (sem som, em loop) cortado do vídeo enviado pelo Magnun, com a marca @caiseportocamboinhas da própria casa; só cenas sem rostos (drone, pratos, drink, pôr do sol). No celular usa `hero.mp4` (vertical); no computador usa `images/hero-wide.mp4`, a mesma sequência recortada na horizontal (1280×720). Os dois ficam como fundo do topo inteiro
- `robots.txt` — bloqueia indexação enquanto for protótipo

## Fontes
Instagram @caiseportocamboinhas (bio, legendas e arte de horário), linktr.ee/caiseportocamboinhas e o PDF "Menu Completo" (versão 28/11/26).
Paleta do logo: marrom #51302b e creme #fbf6e6; azul-petróleo #1f7f8c tirado da fachada. Títulos em Playfair Display, corpo em Lato (a fonte do cardápio).

## A confirmar com o cliente
- Endereço completo (rua, número, CEP): o Instagram só diz "Camboinhas - Niterói"
- Almoço executivo: a arte de horário diz segundas, quartas, quintas e sextas; as legendas dizem segunda, quinta e sexta
- Linha do tempo: data do soft opening e o que foi a "reabertura" de 22 de maio
- Domínio (o canonical usa caiseportocamboinhas.com.br como suposição) e e-mail de contato
- Preços e pratos (transcritos do PDF de 28/11) e se querem os menus Zero Glúten, Executivo, Café da Manhã e Bebidas também em versão interativa
- Regras de pet (áreas permitidas), funcionamento do transfer e política de reservas
- Arquivo original do vídeo (ou um voo horizontal de drone) para o topo no computador
- Fotos originais e autorização de uso de imagens com clientes

## Antes de publicar de verdade
- Remover a faixa "Protótipo", o `noindex` e liberar o `robots.txt`
- Ajustar canonical, `og:image` (URL absoluta) e JSON-LD com endereço e geolocalização
- Trocar os links qrco.de pelos PDFs hospedados no próprio domínio
